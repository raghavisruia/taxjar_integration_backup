# State Code UX — Improvement Plan

## Problem

The `state` field on Frappe's `Address` DocType is a plain free-text `Data` field.
TaxJar requires a 2-letter ISO 3166-2 state code (e.g. `"CA"`, `"FL"`).

The current code in `get_iso_3166_2_state_code()` attempts to interpret whatever the
user typed via `pycountry` at **invoice save time**, which creates two problems:

1. **Late feedback** — the user finds out their address is invalid only when saving an
   invoice, not when entering the address.
2. **Fragile parsing** — slight variations like `"Calif."`, `"Washington D.C."`, or a
   missing state entirely (`None`) silently crash or throw unhelpful errors.

## Solution

Add a `taxjar_state_code` custom Select field to the `Address` DocType (installed by
TaxJar when enabled). Pair it with a desk client script that auto-fills the dropdown
when the user enters a state name, and vice versa.

The integration layer reads `taxjar_state_code` first; pycountry remains as a
backward-compatibility fallback for addresses that predate the new field.

Cannot change the `state` field's fieldtype — Custom Fields cannot override an existing
core field's type.

---

## Phase 1 — Custom field on Address

**Goal**: the `taxjar_state_code` Select field is registered as a custom field on
`Address` whenever TaxJar's `make_custom_fields()` runs.

### Changes

| File | Change |
|---|---|
| `taxjar_settings.py` | Add `"Address"` block to `make_custom_fields()` with `taxjar_state_code` Select field |

### Field spec

| Attribute | Value |
|---|---|
| `fieldname` | `taxjar_state_code` |
| `fieldtype` | `Select` |
| `label` | `State Code (US)` |
| `insert_after` | `state` |
| `depends_on` | `eval: doc.country === "United States"` |
| `options` | blank + all 51 US state/territory codes, newline-separated |
| `description` | `"2-letter US state code for TaxJar. Auto-populated when State is entered."` |

### Tests

- `test_make_custom_fields_address_definition` — the `custom_fields` dict in
  `make_custom_fields()` includes an `"Address"` key.
- `test_address_custom_field_spec` — the Address field has correct fieldname,
  fieldtype, and a non-empty options string.
- `test_taxjar_state_code_options_cover_all_supported_codes` — every code in
  `SUPPORTED_STATE_CODES` appears in the field options.

---

## Phase 2 — Prefer taxjar_state_code in state code resolution

**Goal**: `get_iso_3166_2_state_code()` reads `taxjar_state_code` first and falls back
to pycountry only when the field is absent or blank. A `None` state no longer crashes.

### Changes

| File | Change |
|---|---|
| `taxjar_integration.py` | Rewrite `get_iso_3166_2_state_code()` to check `taxjar_state_code` first; add `None` guard |

### New logic

```
get_iso_3166_2_state_code(address):
    1. code = address.get("taxjar_state_code")
    2. if code and code in SUPPORTED_STATE_CODES → return code   (fast path)
    3. state = address.get("state")
    4. if not state → throw "Please enter a valid State…"
    5. existing pycountry lookup (unchanged)
```

### Tests

- `test_prefers_taxjar_state_code_when_set` — with `taxjar_state_code="FL"`, returns
  `"FL"` without touching pycountry.
- `test_falls_back_to_state_when_taxjar_code_blank` — with `taxjar_state_code=""`
  and `state="Florida"`, returns `"FL"`.
- `test_state_code_direct_code_lookup` — `state="CA"` (≤3 chars) → `"CA"`.
- `test_state_code_full_name_lookup` — `state="New York"` → `"NY"`.
- `test_state_code_none_state_throws` — `state=None`, no `taxjar_state_code` → throws
  `ValidationError` (not `AttributeError`).
- `test_state_code_invalid_name_throws` — `state="Fla."` → throws `ValidationError`.

---

## Phase 3 — Address desk client script

**Goal**: when a user enters or changes the `state` field on an Address form with
country = "United States", `taxjar_state_code` is auto-populated. Picking from the
`taxjar_state_code` dropdown auto-fills `state` with the full name.

### Changes

| File | Change |
|---|---|
| `hooks.py` | Add `"Address": "public/js/address.js"` to `doctype_js` |
| `public/js/address.js` | New — Address form client script with `state` ↔ `taxjar_state_code` sync handlers |

### JS logic

- Static map `US_STATES` — `{ "AL": "Alabama", ... }` (51 entries).
- Derived reverse map `US_STATE_BY_NAME` — `{ "ALABAMA": "AL", ... }`.
- `state` handler: when country = US, tries code match first, then full-name match,
  sets `taxjar_state_code` if found.
- `taxjar_state_code` handler: when code selected, sets `state` to the full name
  (improves readability; user can always override).
- `country` handler: clears `taxjar_state_code` when country changes away from US.

### Tests

- `test_hooks_registers_address_js` — `doctype_js["Address"]` equals
  `"public/js/address.js"`.
- `test_address_js_file_exists` — the file exists at the expected path.
- `test_address_js_has_state_handler` — file contains `"state"` event handler.
- `test_address_js_has_taxjar_state_code_handler` — file contains
  `"taxjar_state_code"` handler.
- `test_address_js_has_all_51_state_codes` — every code in `SUPPORTED_STATE_CODES`
  appears in the JS file.

---

## Summary

| Phase | Area | Files |
|---|---|---|
| 1 | Custom field | `taxjar_settings.py` |
| 2 | State resolution logic | `taxjar_integration.py` |
| 3 | Desk UX | `hooks.py`, `public/js/address.js` |
