# TaxJar Integration — Refactor Plan

## Background

This plan covers two discussion threads:

1. **Multi-company setup** — API credentials, nexus, and accounting config should all be per-company.
2. **Tax row ownership / double-tax fix** — TaxJar must own its tax rows on the invoice rather than matching by account head, which causes double-tax when a Sales Taxes & Charges Template is already applied.

---

## Part 1 — Data Model Changes

### 1.1 Per-company Accounting Configuration (replaces single fields)

**Remove** from `TaxJar Settings`:
- `company` (single Link field)
- `tax_account_head` (single Link field)
- `shipping_account_head` (single Link field)

**Create** a new child DocType `TaxJar Company Config` with:

| Field | Type | Notes |
|---|---|---|
| `company` | Link → Company | Required, in_list_view |
| `tax_account_head` | Link → Account | Required |
| `shipping_account_head` | Link → Account | Required |

**Add** a Table field `company_config` to `TaxJar Settings` pointing to `TaxJar Company Config`.

All runtime functions (`set_sales_tax`, `create_transaction`, `get_tax_data`, `check_for_nexus`) must look up config by `doc.company` from this table.

---

### 1.2 Fix Multi-company Nexus (replace broken nested table)

**Problem**: `TaxJar Nexus Item` has a nested `nexus` Table field (table-in-table). Frappe does not support this — the inner table will not render or save.

**Remove**: `TaxJar Nexus Item` doctype and the `table_hpll` field from `TaxJar Settings`.

**Add** a `company` field (Link → Company) to the existing `TaxJar Nexus` child doctype. The flat `nexus` table in `TaxJar Settings` becomes the single source of truth, with one row per region per company.

**Update `update_nexus_list()`**: iterate each company in `company_config`, call the TaxJar API using that company's token, and populate the `nexus` table with `company` set on each row.

**Update `check_for_nexus()`**: filter by both `region_code` and `company` (from `doc.company`).

---

### 1.3 Per-company API Credentials (already partially done)

`TaxJar API Credential` child doctype with `company` + `live_token` is the right structure.

No per-company sandbox key is currently supported — sandbox is a single key. This is acceptable for now (sandbox is for testing, not production multi-company use).

---

## Part 2 — Double-Tax Fix (Tax Row Ownership)

### The Problem

`set_sales_tax()` currently identifies "its" row by matching `tax.account_head == TAX_ACCOUNT_HEAD`. Two failure modes:

1. Template uses a different account → TaxJar finds no match → appends a second row → **double-tax**.
2. Template uses the same account → TaxJar updates that row's amount, but the template row's `charge_type` and `rate` fields are left as-is, which can cause ERPNext to recalculate incorrectly.

When TaxJar is enabled it is the **authoritative source** for sales tax. Any row added by a Sales Taxes & Charges Template for the sales tax account must be removed and replaced by TaxJar's single calculated row.

### The Fix: Remove by account head, mark by description

**Constant** (in `taxjar_integration.py`):
```python
TAXJAR_ROW_DESCRIPTION = "TaxJar Sales Tax"
```

**`set_sales_tax()` new behaviour:**
1. Get `company_tax_account_head` for `doc.company` from `TaxJar Company Config`.
2. Strip ALL rows where `tax.account_head == company_tax_account_head`. This removes both template-added rows and any previously TaxJar-managed row in one pass.
3. If `amount_to_collect > 0`: append one fresh row with `charge_type="Actual"`, `description=TAXJAR_ROW_DESCRIPTION`, `account_head=company_tax_account_head`.
4. If `amount_to_collect == 0` or outside nexus: do nothing after step 2 (rows already cleared).

**Constraint on the user:** their Sales Taxes & Charges Templates must use the same account as configured in `TaxJar Company Config.tax_account_head` for that company. This is enforced naturally — with TaxJar enabled, there should be one consolidated "Sales Tax Payable" account per company; per-rate accounts are redundant.

**`check_for_nexus()` new behaviour:**
Remove rows by `tax.account_head == company_tax_account_head` (same logic, consistent with `set_sales_tax`).

**`create_transaction()` new behaviour:**
Find the sales tax amount by filtering `tax.description == TAXJAR_ROW_DESCRIPTION`. This is reliable because TaxJar always marks its row with that description.

---

## Part 3 — Decouple Create Transactions from Tax Calculation

### The Problem

`taxjar_settings.py:validate()` throws if `taxjar_create_transactions` is enabled without `taxjar_calculate_tax`. This is an artificial restriction — `create_transaction()` doesn't read `taxjar_calculate_tax` at runtime and works fine as long as a TaxJar-owned tax row exists on the invoice.

### The Fix

**Remove** `calculate_taxes_validation_for_create_transactions()` from `TaxJar Settings`.

**Update** the `depends_on` on "Accounting Configuration" and "Nexus" sections to:
```
eval: doc.taxjar_calculate_tax || doc.taxjar_create_transactions
```
so those sections remain visible when only Create Transactions is enabled.

**Update** the `taxjar_create_transactions` field description to remove the "Requires Enable Tax Calculation" note.

---

## Part 4 — Code Bug Fixes

### 4.1 `taxjar_settings.py` — Undefined variable crash

`on_update()` references `TAXJAR_SANDBOX_MODE` which is never defined → `NameError` on every save.

**Fix**: Remove or replace with `self.api_mode == "Sandbox"`.

### 4.2 `taxjar_settings.py` — Removed field references in `validate()`

`validate()` references `self.is_sandbox`, `self.sandbox_api_key`, `self.api_key` — all removed from the schema.

**Fix**: Rewrite `validate()` to check `self.api_mode == "Sandbox"` and validate credentials from `table_hvjw` (TaxJar API Credential rows) and `sandbox_key`.

### 4.3 `taxjar_integration.py` — `get_client()` not multi-company aware

`get_client()` reads the removed single `api_key`/`sandbox_api_key` fields.

**Fix**: Change signature to `get_client(company=None)`. Look up the matching row in `TaxJar API Credential` by company. Fall back to sandbox key if `api_mode == "Sandbox"`.

### 4.4 `taxjar_integration.py` — `get_company_address_details()` ignores invoice company

Currently reads `TaxJar Settings.company` (single field, being removed).

**Fix**: Accept `doc.company` and look up the address for that company.

### 4.5 `taxjar_settings.js` — Dead references to removed fields

`is_sandbox` handler references `api_key` and `sandbox_api_key` (both removed).

**Fix**: Remove the `is_sandbox` handler. The `api_mode` Select field now controls visibility via `depends_on` on `sandbox_key` and `table_hvjw` — no JS needed.

---

## Part 5 — UX / Form Layout

### Current issues

- `api_mode` is on the main form; `sandbox_key` is in the Credentials tab — they are split across tabs inconsistently.
- "API Configuration" section sits between Features and Accounting Config — global settings mixed into a conditional area.
- Nexus is a read-only table buried in the main tab.
- The orphaned `table_hpll` field (TaxJar Nexus Item) renders as a blank unlabelled table.

### Proposed form structure

**Main Tab (default)**

| Section | Fields |
|---|---|
| Features | `taxjar_calculate_tax`, `taxjar_create_transactions` |
| General | `enable_taxjar_logging` |
| Accounting Configuration *(depends_on: calculate_tax OR create_transactions)* | `company_config` child table (company, tax_account_head, shipping_account_head) |

**Credentials Tab**

| Section | Fields |
|---|---|
| API Mode | `api_mode` |
| Live Credentials *(depends_on: api_mode == "Live")* | `table_hvjw` (TaxJar API Credential) |
| Sandbox *(depends_on: api_mode == "Sandbox")* | `sandbox_key` |

**Nexus Tab**

| Section | Fields |
|---|---|
| — | `update_nexus_list_btn` |
| — | `nexus` table (region, region_code, country, country_code, company) |

---

## Phases

### Phase 1 — Data Model + Crash Fixes
Goal: New schema in place; app can save TaxJar Settings without crashing.
- Create `TaxJar Company Config` child DocType
- Add `company` field to `TaxJar Nexus`
- Restructure `TaxJar Settings` JSON (remove old single fields, add `company_config` table, new tabs)
- Fix `taxjar_settings.py` crash bugs (`TAXJAR_SANDBOX_MODE`, `validate()` field refs)
- Update `get_client()` to use new field names (`sandbox_key`, `table_hvjw`)
- `bench migrate`
- **Tests**: settings save/validate with new structure

### Phase 2 — Multi-company Logic + Double-Tax Fix
Goal: Tax calculation and transaction creation work correctly for multi-company; no double-tax.
- Add `get_company_config(company)` helper
- Rewrite `set_sales_tax()` — remove rows by account head, add fresh TaxJar row by description
- Rewrite `get_tax_data()` — per-company account heads and address
- Rewrite `check_for_nexus()` — filter by company
- Rewrite `update_nexus_list()` — iterate companies, per-API-key fetch
- Update `create_transaction()` — find sales tax row by description
- Fix `get_company_address_details()` — use `doc.company`
- Fix `taxjar_settings.js` — remove dead field references
- **Tests**: double-tax removal, per-company nexus, transaction row detection

### Phase 3 — Decouple Create Transactions + UX
Goal: Create Transactions works independently; form layout is clean.
- Remove `calculate_taxes_validation_for_create_transactions()`
- Fix `depends_on` on Accounting Config and Nexus sections
- Update `taxjar_create_transactions` field description
- **Tests**: settings validation allows Create Transactions without Tax Calculation

---

## Summary of All Changes

| # | Area | Change | Files Affected |
|---|---|---|---|
| 1 | Data model | Create `TaxJar Company Config` child DocType | New DocType |
| 2 | Data model | Add `company_config` table to TaxJar Settings | `taxjar_settings.json` |
| 3 | Data model | Remove `company`, `tax_account_head`, `shipping_account_head` single fields | `taxjar_settings.json` |
| 4 | Data model | Add `company` field to `TaxJar Nexus` child DocType | `taxjar_nexus.json` |
| 5 | Data model | Remove `TaxJar Nexus Item` DocType | Delete doctype |
| 6 | Data model | Remove `table_hpll` field from TaxJar Settings | `taxjar_settings.json` |
| 7 | Logic | Fix double-tax: own rows by `TAXJAR_ROW_DESCRIPTION` | `taxjar_integration.py` |
| 8 | Logic | `get_client(company)` — look up credentials per company | `taxjar_integration.py` |
| 9 | Logic | `get_tax_data()` — look up account heads by `doc.company` | `taxjar_integration.py` |
| 10 | Logic | `check_for_nexus()` — filter by company + region_code | `taxjar_integration.py` |
| 11 | Logic | `update_nexus_list()` — iterate companies, fetch per API key | `taxjar_settings.py` |
| 12 | Logic | `get_company_address_details()` — use `doc.company` | `taxjar_integration.py` |
| 13 | Logic | `create_transaction()` — find sales tax row by description | `taxjar_integration.py` |
| 14 | Bug fix | Remove `TAXJAR_SANDBOX_MODE` reference in `on_update()` | `taxjar_settings.py` |
| 15 | Bug fix | Rewrite `validate()` to use new credential structure | `taxjar_settings.py` |
| 16 | Bug fix | Remove dead `is_sandbox` JS handler | `taxjar_settings.js` |
| 17 | Decouple | Remove `calculate_taxes_validation_for_create_transactions()` | `taxjar_settings.py` |
| 18 | Decouple | Fix `depends_on` on Accounting Config and Nexus sections | `taxjar_settings.json` |
| 19 | UX | Move `api_mode` + `sandbox_key` into Credentials tab | `taxjar_settings.json` |
| 20 | UX | Create Nexus tab, move nexus section there | `taxjar_settings.json` |
| 21 | UX | Add `set_query` filters for account heads in company_config table | `taxjar_settings.js` |
