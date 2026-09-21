# Create Help Request — API Integration Flow

This document covers the integration of the Create Request API from the Request Microservice on the **Create Help Request** page (`src/pages/HelpRequest/HelpRequestForm.jsx`), along with the supporting reference-data APIs the form depends on to render correctly.

> **Scope of this document:** Section 1 (locally cached reference data), Section 2 (In Person vs Remote), Section 3 (For Self vs Other). Other sections (Predict Categories / Generate Subject, Speech-to-Text, file uploads, success/failure handling, i18n) are covered separately.

---

## 1. Locally Cached Reference Data (Enums, Categories, Metadata)

The Create Request form does **not** fetch its reference/lookup data (statuses, priorities, request types, help categories, dynamic "Additional Fields") on every page load. Instead, this data is fetched **once at login** and cached in the browser's `localStorage`, then read from there whenever the form renders.

### 1.1 Where the data is fetched

All three lookups are fetched inside `checkAuthStatus()` in `src/redux/features/authentication/authActions.js`, immediately after a successful login:

| Data | API called | Stored under `localStorage` key | Also loaded into Redux? |
|---|---|---|---|
| Enums | `getEnums()` → `GET_ENUMS` endpoint | `"enums"` | No — read directly from `localStorage` where needed |
| Help Categories | `getCategories()` → `GET_CATEGORIES` endpoint | `"categories"` | Yes — `dispatch(loadCategories(validCategories))` |
| Metadata (Additional Fields schema) | `getMetadata()` → `GET_METADATA` endpoint | `"metadata"` | No — read directly from `localStorage` |

Each fetch is wrapped in its own `try/catch`; if one fails (e.g., a transient network error), it's logged as a warning and the login flow continues — a failure to fetch enums/categories/metadata does **not** block login.

**Categories filtering:** the raw API response is filtered to strip out invalid/placeholder rows before storage (e.g., rows where `catName`/`catId` literally equal `"cat_name"`/`"cat_id"`, including a defensive check for BOM-corrupted variants of those same placeholder strings).

**Metadata unwrapping:** the stored value is `metadataData?.body ?? metadataData` — i.e., if the API wraps its payload in a `body` field, that's unwrapped before storing; otherwise the raw response is stored as-is.

### 1.2 Redundant/fallback fetch paths

- **`src/utils/fetchAndStoreEnums.js`** — a separate, standalone utility that also fetches and stores enums. It checks for a valid auth token in `localStorage` first (to avoid the 401-triggered infinite-reload loop that motivated its creation) before calling the same `getEnums()` API. This exists as a fallback/refresh path outside the main login flow — worth confirming with the team whether this is still actively called anywhere, or is legacy.
- **`HelpRequestForm.jsx` categories fallback** — if `categories` isn't found in `localStorage` when the Create Request page loads (e.g., login-time fetch failed, or `localStorage` was cleared), the form fetches categories fresh via `getCategories()` directly and stores the result, so the page is still usable even if the login-time fetch didn't succeed.

### 1.3 How the form consumes this cached data

- **Category dropdown**: reads `localStorage.getItem("categories")`, falls back to a live `getCategories()` call if not present (see 1.2).
- **Enums** (used for `request_for`, `request_type`, `priority` dropdowns): read via `localStorage.getItem("enums")`. If missing entirely, `HelpRequestForm.jsx` shows a console warning ("Enums not found in localStorage, please re-login") and the relevant dropdowns render with no options.
- **Additional Fields** (`DynamicAdditionalFields` component): renders form fields dynamically based on the cached `metadata` JSON, keyed by the selected category's `catId`. See the [metadata JSON schema example](https://github.com/saayam-for-all/webapp/wiki/New-metadata-JSON) on the wiki for the full reference. An example Help Categories JSON is available on the Docs repo wiki.

#### Metadata JSON schema (confirmed from live data)

The `metadata` payload is an **array of category objects**, one per `catId`:

```json
[
  {
    "catId": "1.1",
    "fields": [
      {
        "fieldId": "1.1.A",
        "fieldNameKey": "PREFERRED_MEAL_TYPE",
        "fieldType": "list",
        "status": "active",
        "catId": "1.1",
        "listItems": [
          { "itemId": "1.1.A.1", "itemValue": "VEGETARIAN", "itemType": "radiobutton" },
          { "itemId": "1.1.A.2", "itemValue": "VEGAN", "itemType": "radiobutton" },
          { "itemId": "1.1.A.5", "itemValue": "OTHER", "itemType": "radiobutton" }
        ]
      },
      {
        "fieldId": "1.1.C",
        "fieldNameKey": "HOUSEHOLD_SIZE",
        "fieldType": "integer",
        "status": "active",
        "catId": "1.1",
        "listItems": []
      }
    ]
  }
]
```

**Field-level keys:**

| Key | Purpose |
|---|---|
| `fieldId` | Unique ID for the field, namespaced under its category (e.g. `1.1.A`) |
| `fieldNameKey` | i18n translation key used as the field's label |
| `fieldType` | Controls which input renders for this field (see table below) |
| `status` | `"active"` observed on all current fields — implies an `"inactive"` (or similar) state is filterable client-side, though no such records exist in the current dataset to confirm exact handling |
| `catId` | Redundant with the parent category's `catId`, repeated on each field |
| `listItems` | Populated only when `fieldType` is `"list"`; empty array otherwise |

**Observed `fieldType` values:** `list`, `integer`, `textbox`, `checkbox` (single boolean), `currency`, `date&time`, `time`

**`listItems` entries** (only present when `fieldType: "list"`):

| Key | Purpose |
|---|---|
| `itemId` | Unique ID for the option, namespaced under its field (e.g. `1.1.A.1`) |
| `itemValue` | i18n key / raw value representing this option's label |
| `itemType` | The **input control** rendered for this specific option — most commonly `radiobutton` or `checkbox`, but a few fields use `currency`, `integer`, or `textbox` as the `itemType` for min/max-style paired inputs (e.g. `MONTHLY_RENT_BUDGET_RANGE` uses two `currency`-typed items for min/max budget; `PREFERRED_AGE` and `GROUP_SIZE` similarly use two `integer`-typed items) |

> **Data quality note:** a small number of entries in the live dataset appear inconsistent — e.g. `SALE_TIMELINE` (category `3.10`) uses `itemType: "textbox"` for what are clearly meant to be radio-style options (`MUST_GO_IMMEDIATELY`, `WITHIN_1_MONTH`, `FLEXIBLE`), and a few `fieldNameKey`/`itemValue` strings contain typos (e.g. `PREFERRED_LANGUGAE`, `3_4_DAYS` with a stray leading space, `MONTHLY_RENT ` with a trailing space in its `fieldNameKey`). Worth flagging to whoever owns the metadata source data, since these will likely cause either broken rendering or missing i18n translations for those specific fields until corrected.

### 1.4 Default enum values (fallback shape)

If the cached `enums` object exists but a specific enum key is missing or malformed, individual dropdowns fall back to a small hardcoded default list rather than rendering empty, e.g.:

- **Priority fallback**: `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`
- **Type fallback**: `IN_PERSON`, `REMOTE`

*(These fallback lists live in `src/utils/filterHelpers.js`, primarily used by the Dashboard's filter dropdowns rather than the Create Request form itself — worth double-checking whether `HelpRequestForm.jsx` has its own independent fallback or relies solely on the enums object being present.)*

### 1.5 Raw shape of the `enums` object

For reference, the actual `enums` object returned by the API (and cached in `localStorage`) is a set of **numeric-indexed objects**, not arrays, e.g.:

```json
{
  "requestFor": { "0": "SELF", "1": "OTHER" },
  "requestPriority": { "0": "LOW", "1": "MEDIUM", "2": "HIGH", "3": "CRITICAL" },
  "requestStatus": { "0": "CREATED", "1": "MATCHING_VOLUNTEER", "2": "IN_PROGRESS", ... },
  "requestType": { "0": "IN_PERSON", "1": "REMOTE" }
}
```

This is worth calling out explicitly in documentation because it's a common source of bugs elsewhere in the codebase — code that does `Object.keys(enums.requestPriority)` gets back the numeric index keys (`"0"`, `"1"`...) rather than the enum names, which silently breaks anything (e.g., translation lookups) that assumes the keys are the enum values themselves. Code should use `Object.values(...)` to get the actual enum name strings.

---

## 2. Request Type: "In Person" vs "Remote"

The form's `request_type` field defaults to `"REMOTE"` and is controlled by a dropdown populated from `enums.requestType` (`IN_PERSON` / `REMOTE`).

### 2.1 Remote (default)

No additional fields are shown. The request is submitted without a location.

### 2.2 In Person

Selecting "In Person" reveals an additional **Location** field with the following behavior:

- **Auto-detection**: if the request is **For Self** (see Section 3), selecting "In Person" automatically triggers browser geolocation (`navigator.geolocation.getCurrentPosition`), reverse-geocodes the coordinates via the free OpenStreetMap Nominatim API, and pre-fills the location field with the resolved address. Both the address string and raw `{ latitude, longitude }` coordinates are stored in form state.
- **Manual entry / autocomplete**: the location field also supports manual typing with live place-suggestions (via the `usePlacesSearchBox` hook), so the user can override the auto-detected address or enter one manually if geolocation is denied/unavailable.
- **For Other, one-time prefill**: if the request is **For Other** *and* the "Other" person's own location was already entered (see Section 3), switching Request Type to "In Person" auto-fills the main Location field from that Other-person location, one time only. After this one-time prefill fires, the two location fields (Other person's location, and the main In Person location) are independently editable — changing one does not affect the other afterward. Browser geolocation is **not** triggered in this case, since we already have a location to use.
- **Submission payload**: if coordinates are available, the location is sent as a formatted string (`longitude:...,latitude:...`); otherwise the typed address string is sent as-is under `requestLocation`.

---

## 3. Request For: "Self" vs "Other"

The `request_for` field is a dropdown built from `enums.requestFor` (`SELF` / `OTHER`), defaulting to `SELF`.

### 3.1 For Self

No additional requester-detail fields are shown. The logged-in user is assumed to be both the requester and the beneficiary.

### 3.2 For Other

Selecting "Other" reveals an inline panel asking for the details of the person the request is being submitted on behalf of:

- First Name, Last Name, Email, Phone, Age, Gender, Preferred Language
- A separate **Location** field specifically for the Other person's address (distinct from the main "In Person" Location field described in Section 2 — see the one-time-prefill behavior above for how the two interact)

When switching to "Other," the Preferred Language field auto-populates from the requester's own saved profile preference (`languagePreference1`) as a starting default, if one exists — this does not override a value the user has already typed.

**Submission payload:** when `request_for` resolves to the `OTHER` enum value, these fields are bundled into a `guestDetails` object in the API payload:
```
guestDetails: {
  reqFname, reqLname, reqEmail, reqPhone,
  reqAge, reqGender, reqPrefLang
}
```

### 3.3 Known issue — "For Other" is currently broken

Per current findings in the code:

- **The Other person's Location is not sent to the backend at all.** The `otherPersonLocation` / `otherPersonLocationCoordinates` state is fully captured in the UI (typed, autocompleted, and used for the one-time In-Person prefill described in Section 2), but is **intentionally excluded** from the submission payload — there is currently no backend/DB field for it. This is called out directly in the code (`NOTE (SAAYAM-1622)`), with a plan to wire it in as `other_person_location` / `other_person_location_coordinates` once the backend adds support (likely a geography column).
- The rest of the `guestDetails` fields (name, email, phone, age, gender, preferred language) **are** included in the payload today.

> **Note to team:** if there are additional known issues with the "For Other" flow beyond the missing location field, please add them here — this is the one concrete, code-confirmed gap found during this investigation.
