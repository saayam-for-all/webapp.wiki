## Create Request API Integration document

Please add all the Create Request integration documentation here.

## Section 4 — Predict Categories API and Generate Subject API

### 4.1 Overview

The **Create Help Request** page uses two GenAI APIs to assist the requester while creating a new help request:

| API | Purpose | Endpoint |
| --- | --- | --- |
| Generate Subject | Generates a concise subject from the request description | `POST v1/genai/generate_subject_api` |
| Predict Categories | Suggests relevant help categories from the request description | `POST v1/genai/predict_category_api` |

The service wrappers are defined in:

```text
src/services/requestServices.js
```

The endpoint paths are defined in:

```text
src/services/endpoints.json
```

The Create Help Request page integrates these services from:

```text
src/pages/HelpRequest/HelpRequestForm.jsx
```

Both calls use the application's shared Axios client. The Axios client uses `VITE_BASE_API_URL`, sends JSON by default, retrieves the current AWS Amplify ID token, and adds the token to the `Authorization` header when available.

---

**4.2 GenAI Flow in the Create Request Page**

```mermaid
flowchart TD
    A["User enters request description"] --> B["User clicks Submit"]
    B --> C{"Description present?"}

    C -- "No" --> D["Show Description required error"]
    D --> A

    C -- "Yes" --> E{"Create mode, subject not manually edited, and description has at least 10 characters?"}

    E -- "Yes" --> F["Call Generate Subject API"]
    E -- "No" --> G["Keep existing subject value"]

    F --> H{"Generated subject returned?"}
    H -- "Yes" --> I["Use generated subject"]
    H -- "No / API error" --> J["Continue to local subject fallback"]

    G --> K{"Resolved subject blank?"}
    I --> K
    J --> K

    K -- "Yes" --> L["Use first 70 characters of Description"]
    K -- "No" --> M["Keep resolved subject"]

    L --> N
    M --> N

    N{"Category is General and not yet confirmed?"}
    N -- "Yes" --> O["Call Predict Categories API"]
    O --> P["Build category options: General + predictions"]
    P --> Q["Open Select a Category dialog"]
    Q --> R["User confirms a category"]
    R --> S["Store display label and category identifier"]
    S --> T["User clicks Submit again"]
    T --> U["Continue to Create Request submission"]

    N -- "No" --> U
```

The two GenAI APIs are **assistive** parts of the form. Their failure is handled with fallbacks so that a temporary GenAI problem does not automatically prevent the requester from continuing.

---

### 4.3 Generate Subject API

**Purpose**

The Generate Subject API creates a concise subject from the request Description. The Subject field is still editable, so the user can provide their own subject instead.

**Service Wrapper**

```javascript
export const generateSubject = async (description) => {
  const response = await api.post(endpoints.GENERATE_SUBJECT, { description });
  return response.data;
};
```

**Endpoint**

```text
POST v1/genai/generate_subject_api
```

---

**4.4 When Generate Subject Is Called**

The current implementation does **not** call Generate Subject continuously while the user types.

A previous debounced `useEffect` remains in the file as commented-out code. The active implementation calls Generate Subject from `handleSubmit`.

The API call is attempted only when all of the following are true:

1. The form is in **Create** mode (`!isEdit`).
2. The user has **not manually edited the Subject**.
3. The trimmed Description contains **at least 10 characters**.

The active condition is equivalent to:

```javascript
if (
  !isEdit &&
  !hasUserEditedSubjectRef.current &&
  formData.description.trim().length >= 10
) {
  // Call generateSubject(...)
}
```

This avoids making a GenAI request on every Description change.

---

**4.5 Generate Subject Request**

The current frontend sends only the Description.

**Example Request**

```json
{
  "description": "I need help picking up groceries from the store."
}
```

---

**4.6 Generate Subject Response**

The frontend reads the generated value from:

```text
response.body.subject
```

A response shape used by the WebApp tests is:

```json
{
  "body": {
    "subject": "Grocery Pickup Help",
    "max_length": 70,
    "description_length": 60
  }
}
```

When `response.body.subject` is present, the value is stored in the local `resolvedSubject` variable and also written to the Subject field.

The Subject input itself has a maximum length of **70 characters**.

---

**4.7 Manually Entered Subject Takes Priority**

The Subject field is editable.

When the user manually changes the Subject input, the frontend sets:

```javascript
hasUserEditedSubjectRef.current = true;
```

Once this flag is set, the Generate Subject API is skipped for that submission flow.

Therefore the current priority is:

```text
Manually entered subject
        ↓
AI-generated subject
        ↓
Local Description fallback
```

A subject intentionally entered by the requester is not overwritten by GenAI.

---

**4.8 Edit Mode Behavior**

Generate Subject is skipped in Edit mode.

```text
Create Request → Generate Subject may run
Edit Request   → Existing subject is preserved
```

This prevents an existing request subject from being unexpectedly regenerated while another field is being edited.

---

**4.9 Subject Fallback Behavior**

The Create Request flow ensures that the resolved subject is not left blank.

After the optional Generate Subject call, the code checks:

```javascript
if (!resolvedSubject || resolvedSubject.trim() === "") {
  resolvedSubject = formData.description.trim().slice(0, 70);
}
```

Therefore the first 70 characters of the Description are used when the Subject is still blank.

This fallback applies when, for example:

- the Generate Subject API throws an error,
- the API returns no usable subject,
- the API returns an empty body,
- or Generate Subject is not called but the Subject is still blank.

**Fallback Flow**

```mermaid
flowchart LR
    A["Resolve subject"] --> B{"Subject available?"}
    B -- "Yes" --> C["Use resolved subject"]
    B -- "No" --> D["Use Description.slice(0, 70)"]
    C --> E["Continue request flow"]
    D --> E
```

This behavior is covered by unit tests for both API failure and empty-response cases.

---

**4.10 Submit-Time Subject Generation**

Generate Subject currently runs as part of the **Submit** flow.

For a request whose category is still General, the first Submit can perform the following:

1. Validate Description.
2. Attempt Generate Subject.
3. Resolve/fallback the Subject.
4. Call Predict Categories.
5. Open the category-selection dialog.
6. Stop before the Create Request API is called.

After the requester confirms a category, they click Submit again to continue request creation.

Because the `hasUserEditedSubjectRef` flag tracks manual edits rather than AI generation, Generate Subject can be invoked again on a later qualifying Submit. This is the behavior of the current implementation.

---

### 4.11 Predict Categories API

**Purpose**

The Predict Categories API suggests help categories based on the request Description.

Prediction is used when the request is still under the **General** category. If the requester has already selected a specific non-General category, prediction does not interrupt submission.

**Service Wrapper**

```javascript
export const predictCategories = async (request) => {
  const response = await api.post(endpoints.PREDICT_CATEGORIES, request);
  return response.data;
};
```

**Endpoint**

```text
POST v1/genai/predict_category_api
```

---

**4.12 When Category Prediction Is Triggered**

Category prediction is triggered from `handleSubmit` when all of the following are true:

- the form is not in Edit mode,
- the selected category resolves to General,
- Description is not blank,
- and the category has not already been confirmed.

Conceptually:

```javascript
if (
  !isEdit &&
  categoryIsGeneral &&
  formData.description.trim() !== "" &&
  !categoryConfirmed
) {
  await fetchPredictedCategories();
  setShowModal(true);
  return;
}
```

The `return` is significant: **Create Request is not called yet**. The requester must review and confirm the category first.

---

**4.13 Predict Categories Request**

The current frontend sends only the Description.

**Example Request**

```json
{
  "description": "I need help with math tutoring."
}
```

The Subject is not included in the current prediction request.

---

**4.14 Predict Categories Response**

The frontend reads category suggestions from:

```text
response.body.categories
```

A category object can contain:

```json
{
  "category_number": "4.3.1",
  "category_name": "MATH",
  "confidence": 0.95,
  "hierarchy": "Education Career Support > Tutoring > Math"
}
```

Example response:

```json
{
  "body": {
    "categories": [
      {
        "category_number": "4.3.1",
        "category_name": "MATH",
        "confidence": 0.95,
        "hierarchy": "Education Career Support > Tutoring > Math"
      }
    ]
  }
}
```

The current selection logic consumes the `categories` array.

---

**4.15 Category Response Mapping**

Each predicted category is normalized by the frontend into a structure similar to:

```javascript
{
  id: cat.category_name,
  name: cat.category_name,
  category_number: cat.category_number,
  displayName: formatApiCategoryName(cat.category_name),
  hierarchy: cat.hierarchy,
  confidence: cat.confidence
}
```

The frontend then prepends a General option:

```json
{
  "id": "general",
  "name": "General",
  "displayName": "General"
}
```

This means the requester can keep General even when more specific categories are suggested.

---

**4.16 Human-Readable Category Display**

Raw API category names can be machine-oriented values such as:

```text
GROCERY_SHOPPING_AND_DELIVERY
```

When no hierarchy is supplied, the frontend formats the name into:

```text
Grocery Shopping And Delivery
```

When the API provides `hierarchy`, that value is preferred for display.

Example:

```text
Education Career Support > Tutoring > Math
```

---

**4.17 Category Selection Dialog**

After prediction, the frontend opens a **Select a Category** dialog.

The radio options include:

```text
General
+
Predicted categories
```

For a predicted category:

- the radio value uses `category_number` when available,
- the displayed label prefers `hierarchy`,
- then `displayName`,
- then the raw category name.

---

**4.18 Confirming a Predicted Category**

The frontend keeps the user-facing display value separate from the backend category identifier.

**Display Value**

```text
Education Career Support > Tutoring > Math
```

**Category Identifier**

```text
4.3.1
```

`category_number` is represented as a **string identifier** (for example, `"4.3.1"`).

When the category is confirmed:

- the display hierarchy/name is placed in the Category field,
- the corresponding `category_number` is stored in `selectedCategoryId`.

Later, `mapHelpRequestPayload()` uses `selectedCategoryId` for:

```text
helpCategory.catId
```

Example:

```text
Displayed in UI:
Education Career Support > Tutoring > Math

Sent as category identifier:
helpCategory.catId = "4.3.1"
```

The unit tests explicitly verify that `"4.3.1"` is used instead of the displayed hierarchy string.

If General is ultimately used, the payload mapper converts `General` / `GENERAL_CATEGORY` to the configured General category identifier:

```text
0.0.0.0.0
```

---

**4.19 Category-Change Notification**

If the user changes from General to a predicted category, the frontend displays an informational Snackbar similar to:

```text
Category updated from "General" to "Education Career Support > Tutoring > Math". Click Submit to continue.
```

The first Submit therefore acts as a prediction/confirmation step for a General-category request. The later Submit continues the actual request-creation flow.

---

### 4.20 Predict Categories Failure Handling

Predict Categories is treated as an assistive feature.

If the API call throws, the frontend logs the error and falls back to a category list containing only General:

```javascript
setSuggestedCategories([
  {
    id: "general",
    name: "General",
    displayName: "General"
  }
]);
```

**Failure Flow**

```mermaid
flowchart TD
    A["Category is General"] --> B["Call Predict Categories API"]
    B --> C{"API call succeeds?"}

    C -- "Yes" --> D["Show General + predicted categories"]
    C -- "No" --> E["Show General only"]

    D --> F["Open category-selection dialog"]
    E --> F

    F --> G["User confirms category"]
    G --> H["Continue request flow"]
```

A temporary prediction failure therefore does not remove the General option or permanently block the requester from continuing.

---

### 4.21 Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant UI as HelpRequestForm
    participant Subject as Generate Subject API
    participant Category as Predict Category API

    User->>UI: Enter Description
    User->>UI: Click Submit

    alt Eligible for subject generation
        UI->>Subject: POST description
        alt Subject returned
            Subject-->>UI: body.subject
            UI->>UI: Store resolved subject
        else Error or empty response
            UI->>UI: Apply local subject fallback if blank
        end
    else Generation skipped
        UI->>UI: Keep manual/existing subject or apply fallback if blank
    end

    alt Category is General and not confirmed
        UI->>Category: POST description
        alt Prediction succeeds
            Category-->>UI: body.categories
            UI->>UI: Add General + predicted categories
        else Prediction fails
            UI->>UI: Use General only
        end

        UI-->>User: Show Select a Category dialog
        User->>UI: Confirm category
        UI->>UI: Store display value + category identifier
        User->>UI: Click Submit again
    end

    UI->>UI: Continue Create Request submission
```

---

### 4.22 Implementation References

The behavior documented above is implemented and tested primarily in:

```text
src/pages/HelpRequest/HelpRequestForm.jsx
src/pages/HelpRequest/HelpRequestForm.test.jsx
src/services/requestServices.js
src/services/endpoints.json
src/services/api.js
src/utils/mapHelpRequestPayload.js
```

Key implementation history includes the merged GenAI integration and follow-up fixes that moved subject generation to Submit time and added the non-null subject fallback.


## Section 7 — Success and Failure Handling During Request Submission

### 7.1 Overview

The final Create Help Request operation uses the Request Microservice endpoint:

```text
POST v1/request/createRequest
```

The frontend calls it through:

```javascript
createRequest(payload)
```

The service wrapper is:

```javascript
export const createRequest = async (request) => {
  const response = await api.post(endpoints.CREATE_HELP_REQUEST, request);
  return response.data;
};
```

The endpoint is configured in:

```text
src/services/endpoints.json

CREATE_HELP_REQUEST -> v1/request/createRequest
```

This section documents how the Create Help Request page determines submission success or failure and what the user sees in each case.

---

### 7.2 Submission Flow

Before `createRequest(payload)` is called, the active `handleSubmit` flow:

1. prevents the browser's default form submission,
2. validates that Description is not blank,
3. enables the submitting/loading state,
4. resolves the Subject using the existing value, Generate Subject API, or local fallback,
5. pauses for category prediction/confirmation when the category is General and not yet confirmed,
6. builds the backend payload through `mapHelpRequestPayload()`,
7. calls `createRequest(payload)` in Create mode.

For a General-category request, the first Submit can stop at the category-selection dialog. The Create Request API is called only after category confirmation and a later Submit.

---

**7.3 Required Description Validation**

Description is a required field.

If it is empty or contains only whitespace, the handler stops before the Create Request API is called and opens an error Snackbar:

```text
Description is required. Please fill out the Description tab.
```

Conceptually:

```javascript
if (!formData.description || formData.description.trim() === "") {
  setSnackbar({
    open: true,
    message: "Description is required. Please fill out the Description tab.",
    severity: "error",
  });
  return;
}
```

---

**7.4 Submission Loading State**

After Description validation succeeds, the frontend immediately sets:

```javascript
setIsSubmitting(true);
```

The Submit button is disabled while `isSubmitting` is true and its label changes to the translated `SUBMITTING` text (with `"Submitting..."` as the fallback expression in the component).

A loading indicator is also rendered next to the label.

This reduces accidental repeat clicks while the current submission step is being processed.

The handler resets the state in `finally`:

```javascript
finally {
  setIsSubmitting(false);
}
```

That cleanup runs after success, failure, and the General-category prediction path that returns from inside the `try` block.

---

### 7.5 Payload Mapping

The form state is not sent directly to the Create Request endpoint.

The frontend calls:

```text
mapHelpRequestPayload(...)
```

The core payload includes fields such as:

```json
{
  "requesterId": "...",
  "requestSubject": "...",
  "requestDescription": "...",
  "isCalamity": false,
  "isLeadVolunteer": 0,
  "requestPriority": {
    "requestPriorityId": 1
  },
  "requestType": {
    "requestTypeId": 1
  },
  "helpCategory": {
    "catId": "4.3.1"
  },
  "requestFor": {
    "requestForId": 1
  }
}
```

Depending on form state, the mapper can also add:

- `requestLocation`,
- `audioRequestDescription`,
- `requestDocumentLink`,
- `guestDetails` for an `OTHER` request,
- `additionalFields`.

Enum-backed values such as request priority, request type, and request-for are converted to their corresponding IDs before submission.

---

### 7.6 Create Request API

After the payload has been prepared, Create mode executes:

```javascript
response = await createRequest(payload);
```

`createRequest()` uses the shared Axios client and returns `response.data` from Axios.

In the current frontend implementation, a Create Request is treated as successful when this awaited call **resolves without throwing**.

The handler does **not** perform a separate `response.success === true` check.

If the call rejects or another exception escapes the surrounding submission `try` block, the failure path is used.

---

**7.7 Request ID Extraction**

After a resolved Create Request call, the frontend extracts the request ID using:

```javascript
const responseRequestId = response?.data?.requestId;
```

Therefore the expected service-level response shape for displaying an ID is similar to:

```json
{
  "data": {
    "requestId": "REQ-12345"
  }
}
```

This nesting is important because `createRequest()` has already returned Axios `response.data`.

---

**7.8 Success Message With a Request ID**

When `response.data.requestId` exists in Create mode, the success message is:

```text
New Request #REQ-12345 submitted successfully!
```

The value is constructed dynamically:

```javascript
`New Request #${responseRequestId} submitted successfully!`
```

No request ID is hard-coded in the current implementation.

---

**7.9 Success When No Request ID Is Returned**

If `createRequest(payload)` resolves but `response.data.requestId` is not available, Create mode falls back to:

```text
Help Request submitted successfully!
```

Therefore the current frontend treats a resolved Create Request call as success even when it cannot extract a request ID from the response.

---

### 7.10 Success Handling

For a newly created request, the Create Help Request page does not display a local success Snackbar and wait on the same page.

Instead it navigates immediately to:

```text
/dashboard
```

and passes the success message in React Router state:

```javascript
navigate("/dashboard", {
  state: { successMessage },
});
```

The Dashboard reads:

```javascript
location.state?.successMessage
```

stores it in local state, and renders a dismissible green success banner when a message is present.

**Success Flow**

```mermaid
flowchart TD
    A["createRequest(payload)"] --> B{"Promise resolves without throwing?"}

    B -- "Yes" --> C{"response.data.requestId available?"}

    C -- "Yes" --> D["Build: New Request #ID submitted successfully!"]
    C -- "No" --> E["Build: Help Request submitted successfully!"]

    D --> F["Navigate to /dashboard with successMessage"]
    E --> F
    F --> G["Dashboard displays success banner"]
```

---

### 7.11 Failure Handling

The Create Request call runs inside the submission `try/catch/finally` flow.

If `createRequest(payload)` rejects, the catch block logs:

```javascript
console.error("Failed to process request:", error);
```

and, in Create mode, opens an error Snackbar with:

```text
Failed to submit request!
```

The Snackbar severity is:

```text
error
```

The form-level Snackbar is configured with a 3000 ms auto-hide duration.

---

**7.12 Failure Does Not Navigate to Dashboard**

On failure, the frontend does **not** call `navigate("/dashboard", ...)`.

The user remains on the Create Help Request form and receives:

```text
Failed to submit request!
```

The unit tests explicitly verify both conditions:

- the error message is rendered,
- `navigate` is not called.

This avoids presenting a failed request as successfully created.

---

**7.13 Important Difference Between GenAI Failure and Create Request Failure**

The form distinguishes assistive failures from final persistence failure.

**Generate Subject Failure**

```text
Generate Subject fails
        ↓
Use local Subject fallback
        ↓
Continue
```

**Predict Categories Failure**

```text
Predict Categories fails
        ↓
Show General as the available fallback category
        ↓
User can continue
```

**Create Request Failure**

```text
Create Request rejects
        ↓
Show "Failed to submit request!"
        ↓
Do not navigate to Dashboard
```

This allows optional GenAI assistance to fail gracefully while still treating failure of the final request-creation operation as a failed submission attempt.

---

**7.14 Submission Outcome Matrix**

| Situation | Blocks final request creation? | Current frontend behavior |
| --- | --- | --- |
| Description is blank | Yes | Shows Description-required error; Create Request is not called |
| Generate Subject succeeds | No | Uses generated subject |
| Generate Subject fails and Subject is blank | No | Uses first 70 characters of Description |
| Generate Subject returns no usable Subject | No | Uses first 70 characters of Description |
| User manually entered Subject | No | Preserves manual subject and skips Generate Subject |
| General category not yet confirmed | Temporarily | Opens category-selection dialog before Create Request |
| Predict Categories succeeds | Temporarily | Shows General + predictions for user confirmation |
| Predict Categories fails | Temporarily | Shows General fallback for confirmation |
| `createRequest(payload)` resolves with request ID | No | Navigates to Dashboard with ID-based success message |
| `createRequest(payload)` resolves without request ID | No | Navigates to Dashboard with generic success message |
| `createRequest(payload)` rejects | Yes for that attempt | Shows `Failed to submit request!` and stays on form |

---

### 7.15 End-to-End Submission Flow

```mermaid
flowchart TD
    A["User clicks Submit"] --> B{"Description valid?"}

    B -- "No" --> C["Show Description required error"]
    B -- "Yes" --> D["Set isSubmitting = true"]

    D --> E["Resolve Subject"]

    E --> F{"General category requires confirmation?"}

    F -- "Yes" --> G["Predict categories"]
    G --> H["Show category-selection dialog"]
    H --> I["Return from this submit attempt"]

    F -- "No" --> J["Map form state to API payload"]

    J --> K["Call createRequest(payload)"]

    K --> L{"Call resolves without throwing?"}

    L -- "Yes" --> M{"Request ID available?"}
    M -- "Yes" --> N["Build success message with Request ID"]
    M -- "No" --> O["Build generic success message"]

    N --> P["Navigate to Dashboard"]
    O --> P
    P --> Q["Dashboard displays success banner"]

    L -- "No" --> R["Catch error"]
    R --> S["Show Failed to submit request!"]
    S --> T["Remain on form"]

    I --> U["finally: setIsSubmitting(false)"]
    P --> U
    T --> U
```

---

**7.16 Shared Authentication and HTTP 401 Handling**

The Create Request service uses the shared Axios client.

Before requests are sent, the request interceptor attempts to obtain the AWS Amplify ID token and adds it to:

```text
Authorization
```

When the shared Axios client receives an HTTP `401` response and the request has not already been retried, it attempts to obtain a token again and retry the original request.

If a usable token cannot be obtained, or token recovery fails, the client redirects to:

```text
/login
```

This authentication handling occurs at the shared API-client layer before an unrecovered error reaches the form's local submission failure handling.

---

**7.17 Create Mode vs Edit Mode**

The same `handleSubmit` function also supports Edit mode, but the final API and UI behavior differ:

```text
Create mode → createRequest(payload)
Edit mode   → updateRequest(payload)
```

For Create mode:

- success navigates to Dashboard immediately with `successMessage`,
- failure shows `Failed to submit request!`.

For Edit mode:

- success first opens a success Snackbar and then closes/navigates after a delay,
- failure shows `Failed to update request!`.

The primary behavior documented in this section is the **Create Help Request** path.

---

### 7.18 Implementation References

The behavior described above is implemented and tested in:

```text
src/pages/HelpRequest/HelpRequestForm.jsx
src/pages/HelpRequest/HelpRequestForm.test.jsx
src/pages/Dashboard/Dashboard.jsx
src/services/requestServices.js
src/services/endpoints.json
src/services/api.js
src/utils/mapHelpRequestPayload.js
```

The current unit tests verify that:

- a returned request ID is included in the success message,
- a resolved response without a request ID uses the generic success message,
- Create mode navigates to `/dashboard` on success,
- the Create Request page does not show the local success Snackbar before navigation,
- a rejected Create Request call shows `Failed to submit request!`,
- Dashboard navigation does not occur after the rejected call.


<html>
<body>
<!--StartFragment--><h1><span>Section 8 — Internationalization (i18n) in Create Help Request</span></h1><h2><span>8.1 Overview</span></h2><p><span>The Saayam WebApp uses internationalization (i18n) to support multiple languages across the user interface, including the Create Help Request page.</span></p><p><span>The application uses </span><strong><span>i18next</span></strong><span> and </span><strong><span>react-i18next</span></strong><span> to retrieve translated text from locale-specific JSON resources.</span></p><p><span>The Create Help Request form uses translation keys for several field labels, dropdown options, and action buttons. However, some placeholders, explanatory messages, and validation messages are currently written directly in English.</span></p><p><span>This section documents the existing internationalization implementation, its interaction with the Create Request flow, and areas where localization coverage can be improved.</span></p><p><strong><span>Primary implementation files:</span></strong></p><ul><li><p><code><span>src/pages/HelpRequest/HelpRequestForm.jsx</span></code></p></li><li><p><code><span>src/common/i18n/i18n.js</span></code></p></li><li><p><code><span>src/common/i18n/utils.js</span></code></p></li><li><p><code><span>src/common/i18n/locales/en_US.json</span></code></p></li><li><p><code><span>src/common/i18n/locales/hi_IN.json</span></code></p></li></ul><h2><span>8.2 Internationalization Libraries and Configuration</span></h2><p><span>The application uses:</span></p><ul><li><p><strong><span>i18next:</span></strong><span> Manages translations and the active language.</span></p></li><li><p><strong><span>react-i18next:</span></strong><span> Integrates translations with React components.</span></p></li><li><p><strong><span>i18next-browser-languagedetector:</span></strong><span> Detects the user's preferred language.</span></p></li></ul><p><span>The configuration is defined in:</span></p><p><code><span>src/common/i18n/i18n.js</span></code></p><p><span>The configuration includes:</span></p><pre><code><span>fallbackLng: "en"</span></code></pre><p><span>English is configured as the fallback language.</span></p><p><span>The language detection order is:</span></p><pre><code><span>[
  "localStorage",
  "navigator",
  "htmlTag",
  "cookie",
  "path",
  "subdomain"
]</span></code></pre><p><span>The configured language caches are:</span></p><pre><code><span>["localStorage", "cookie"]</span></code></pre><p><span>The configuration includes translation resources for Bengali, German, English, Spanish, French, Hindi, Portuguese, Russian, Telugu, and Chinese.</span></p><p><span>Additional language entries also exist, but their available translation namespaces differ. Therefore, the presence of a language entry does not necessarily indicate complete translation coverage.</span></p><h2><span>8.3 Language Preferences and Switching</span></h2><p><span>Language preference handling is implemented in:</span></p><p><code><span>src/common/i18n/utils.js</span></code></p><p><span>The utility provides two functions:</span></p><pre><code><span>changeUiLanguage(personalInfo)
returnDefaultLanguage()</span></code></pre><h3><span>User language preferences</span></h3><p><span>The application reads up to three language preferences from personal information:</span></p><pre><code><span>personalInfo?.languagePreference1
personalInfo?.languagePreference2
personalInfo?.languagePreference3</span></code></pre><p><span>If personal information is not supplied, the utility attempts to retrieve saved information from local storage using the key:</span></p><pre><code><span>personalInfo</span></code></pre><p><span>The preferences are filtered to retain valid strings.</span></p><h3><span>Applying the preferred language</span></h3><p><span>The </span><code><span>changeUiLanguage()</span></code><span> function checks the first valid preference against the application's locale mapping.</span></p><p><span>If the preference is supported, the function changes the active language using:</span></p><pre><code><span>i18n.changeLanguage(targetLang)</span></code></pre><p><span>If the target language is already active, it emits a </span><code><span>languageChanged</span></code><span> event.</span></p><p><span>The current implementation does not iterate through the second and third preferences when the first valid preference is unsupported.</span></p><p><span>If no valid preference is available, the function does not explicitly select another language; the existing i18next detection and configuration remain responsible for the active language.</span></p><h3><span>Resetting the language</span></h3><p><span>The </span><code><span>returnDefaultLanguage()</span></code><span> function removes the </span><code><span>i18nextLng</span></code><span> local-storage entry and calls:</span></p><pre><code><span>i18n.changeLanguage()</span></code></pre><p><span>The resulting language should be verified in a running application because it can depend on i18next detection behavior.</span></p><h2><span>8.4 Translation Usage in the Create Help Request Form</span></h2><p><span>The Create Help Request component imports the translation hook:</span></p><pre><code><span>import { useTranslation } from "react-i18next";</span></code></pre><p><span>Inside the component:</span></p><pre><code><span>const { t } = useTranslation();</span></code></pre><p><span>The </span><code><span>t()</span></code><span> function retrieves the localized text associated with a translation key.</span></p><p><span>Examples from the form include:</span></p>
UI element | Translation expression
-- | --
Subject | t("SUBJECT")
Description | t("DESCRIPTION")
Request Type | t("REQUEST_TYPE")
Remote | t("REMOTE")
In Person | t("IN_PERSON")
Request Priority | t("Request Priority")
Low | t("Low")
Medium | t("Medium")
High | t("High")
Submit | t("SUBMIT")
Save | t("SAVE")
Cancel | t("CANCEL")
Character limit | t("MAX_CHARACTERS", { count: 70 }) or t("MAX_CHARACTERS", { count: 500 })

<p><span>A request-ID-based success message is also constructed in English:</span></p><pre><code><span>`New Request #${responseRequestId} submitted successfully!`</span></code></pre><p><span>These findings describe the inspected implementation and are not a claim that every other UI message is untranslated.</span></p><h2><span>8.11 Recommended Improvements</span></h2><p><span>The following improvements may help provide more consistent localization throughout the Create Help Request flow:</span></p><ol start="1"><li><p><span>Replace hardcoded English placeholders, tooltips, dialog labels, and submission messages with translation keys.</span></p></li><li><p><span>Ensure translation keys and values are available in the required locale resources.</span></p></li><li><p><span>Use translation interpolation for dynamic messages, such as success messages containing a request ID.</span></p></li><li><p><span>Verify whether category and subcategory data is localized before rendering.</span></p></li><li><p><span>Review the metadata schema and additional-field renderer to determine how dynamic field labels and validation messages can be translated.</span></p></li><li><p><span>Test language switching while the form is open, including conditional fields such as the In Person location field.</span></p></li><li><p><span>Verify fallback behavior when a translation key or preferred language is unavailable.</span></p></li></ol><p><span>These are recommendations for future improvement, not changes implemented as part of this documentation contribution.</span></p><h2><span>8.12 Implementation References</span></h2><p><strong><span>React form:</span></strong></p><p><code><span>src/pages/HelpRequest/HelpRequestForm.jsx</span></code></p><p><strong><span>i18next configuration:</span></strong></p><p><code><span>src/common/i18n/i18n.js</span></code></p><p><strong><span>Language preference utilities:</span></strong></p><p><code><span>src/common/i18n/utils.js</span></code></p><p><strong><span>English translations:</span></strong></p><p><code><span>src/common/i18n/locales/en_US.json</span></code></p><p><strong><span>Hindi translations:</span></strong></p><p><code><span>src/common/i18n/locales/hi_IN.json</span></code></p><p><strong><span>Request API integration:</span></strong></p><p><code><span>src/services/requestServices.js</span></code></p><p><strong><span>Related documentation:</span></strong></p><ul><li><p><a href="https://github.com/saayam-for-all/webapp/wiki/Create-Request-API-Integration"><span>Create Request API Integration</span></a></p></li><li><p><a href="https://github.com/saayam-for-all/webapp/wiki/New-metadata-JSON"><span>New Metadata JSON</span></a></p></li><li><p><a href="https://github.com/saayam-for-all/webapp/issues/1853"><span>Issue #1853</span></a></p></li></ul><h2><span>8.13 Summary</span></h2><p><span>The Create Help Request page uses i18next and react-i18next to localize several key UI elements, including field labels, request types, priority options, and action buttons.</span></p><p><span>The application supports language detection and stored language preferences, while stable internal form values allow translated labels to remain separate from request data.</span></p><p><span>The inspected implementation also contains hardcoded English text in placeholders, tooltips, category-selection dialogs, validation messages, and submission feedback.</span></p><p><span>Localization of metadata-driven additional fields and API-provided category text requires further verification.</span></p><p><span>This section documents the currently observed behavior and identifies opportunities for improving internationalization coverage in the Create Request flow.</span></p><!--EndFragment-->
</body>
</html># Section 8 — Internationalization (i18n) in Create Help Request

## 8.1 Overview

The Saayam WebApp uses internationalization (i18n) to support multiple languages across the user interface, including the Create Help Request page.

The application uses **i18next** and **react-i18next** to retrieve translated text from locale-specific JSON resources.

The Create Help Request form uses translation keys for several field labels, dropdown options, and action buttons. However, some placeholders, explanatory messages, and validation messages are currently written directly in English.

This section documents the existing internationalization implementation, its interaction with the Create Request flow, and areas where localization coverage can be improved.

**Primary implementation files:**

- `src/pages/HelpRequest/HelpRequestForm.jsx`
- `src/common/i18n/i18n.js`
- `src/common/i18n/utils.js`
- `src/common/i18n/locales/en_US.json`
- `src/common/i18n/locales/hi_IN.json`

## 8.2 Internationalization Libraries and Configuration

The application uses:

- **i18next:** Manages translations and the active language.
- **react-i18next:** Integrates translations with React components.
- **i18next-browser-languagedetector:** Detects the user's preferred language.

The configuration is defined in:

`src/common/i18n/i18n.js`

The configuration includes:

```javascript
fallbackLng: "en"
```

English is configured as the fallback language.

The language detection order is:

```javascript
[
  "localStorage",
  "navigator",
  "htmlTag",
  "cookie",
  "path",
  "subdomain"
]
```

The configured language caches are:

```javascript
["localStorage", "cookie"]
```

The configuration includes translation resources for Bengali, German, English, Spanish, French, Hindi, Portuguese, Russian, Telugu, and Chinese.

Additional language entries also exist, but their available translation namespaces differ. Therefore, the presence of a language entry does not necessarily indicate complete translation coverage.

## 8.3 Language Preferences and Switching

Language preference handling is implemented in:

`src/common/i18n/utils.js`

The utility provides two functions:

```javascript
changeUiLanguage(personalInfo)
returnDefaultLanguage()
```

### User language preferences

The application reads up to three language preferences from personal information:

```javascript
personalInfo?.languagePreference1
personalInfo?.languagePreference2
personalInfo?.languagePreference3
```

If personal information is not supplied, the utility attempts to retrieve saved information from local storage using the key:

```javascript
personalInfo
```

The preferences are filtered to retain valid strings.

### Applying the preferred language

The `changeUiLanguage()` function checks the first valid preference against the application's locale mapping.

If the preference is supported, the function changes the active language using:

```javascript
i18n.changeLanguage(targetLang)
```

If the target language is already active, it emits a `languageChanged` event.

The current implementation does not iterate through the second and third preferences when the first valid preference is unsupported.

If no valid preference is available, the function does not explicitly select another language; the existing i18next detection and configuration remain responsible for the active language.

### Resetting the language

The `returnDefaultLanguage()` function removes the `i18nextLng` local-storage entry and calls:

```javascript
i18n.changeLanguage()
```

The resulting language should be verified in a running application because it can depend on i18next detection behavior.

## 8.4 Translation Usage in the Create Help Request Form

The Create Help Request component imports the translation hook:

```javascript
import { useTranslation } from "react-i18next";
```

Inside the component:

```javascript
const { t } = useTranslation();
```

The `t()` function retrieves the localized text associated with a translation key.

Examples from the form include:

| UI element | Translation expression |
|---|---|
| Subject | `t("SUBJECT")` |
| Description | `t("DESCRIPTION")` |
| Request Type | `t("REQUEST_TYPE")` |
| Remote | `t("REMOTE")` |
| In Person | `t("IN_PERSON")` |
| Request Priority | `t("Request Priority")` |
| Low | `t("Low")` |
| Medium | `t("Medium")` |
| High | `t("High")` |
| Submit | `t("SUBMIT")` |
| Save | `t("SAVE")` |
| Cancel | `t("CANCEL")` |
| Character limit | `t("MAX_CHARACTERS", { count: 70 })` or `t("MAX_CHARACTERS", { count: 500 })` |

These expressions allow the corresponding UI text to use translations defined in the active locale's resources.

## 8.5 Translation Examples: English and Hindi

Translation values are stored in locale-specific JSON files.

**English resource:**

`src/common/i18n/locales/en_US.json`

```json
{
  "SUBMIT": "Submit"
}
```

**Hindi resource:**

`src/common/i18n/locales/hi_IN.json`

```json
{
  "SUBMIT": "प्रस्तुत",
  "SAVE": "सहेजें",
  "CANCEL": "रद्द करें"
}
```

For example, when the form renders:

```jsx
{t("SUBMIT")}
```

The displayed text depends on the active language and its translation resources.

These resource entries demonstrate the availability of Hindi translations for the form's main action buttons. They do not, by themselves, verify the behavior of every language-switching scenario at runtime.

## 8.6 Request Type and Priority Localization

### Request Type

The form provides two request types:

- Remote
- In Person

The option labels are translated using `t()`, while their underlying values remain stable.

Example:

```jsx
<option value="Remote">{t("REMOTE")}</option>
<option value="In Person">{t("IN_PERSON")}</option>
```

This separates the localized text shown to the requester from the internal value used by the form.

The selected value also affects conditional rendering. For example, choosing **In Person** causes the location field to appear.

The location label and some request-type explanatory text are currently hardcoded in English.

### Request Priority

The priority dropdown uses translated display labels while retaining fixed option values.

| Internal value | Translation expression |
|---|---|
| `LOW` | `t("Low")` |
| `MEDIUM` | `t("Medium")` |
| `HIGH` | `t("High")` |

The form defaults to `MEDIUM` when no priority has been selected:

```jsx
value={formData.priority || "MEDIUM"}
```

Using stable internal values allows the selected priority to remain independent of the language displayed to the user.

The explanatory tooltip for request priority is currently hardcoded in English.

## 8.7 Subject and Description Fields

The Subject and Description labels use translation keys:

```javascript
t("SUBJECT")
t("DESCRIPTION")
```

Their character-limit labels also use translation expressions:

```javascript
t("MAX_CHARACTERS", { count: 70 })
t("MAX_CHARACTERS", { count: 500 })
```

The form applies the following field constraints:

| Field | Maximum characters | Required |
|---|---:|---|
| Subject | 70 | Yes, at the input level |
| Description | 500 | Yes |

Both inputs use HTML's `required` attribute.

However, their placeholders are written directly in English:

**Subject placeholder:**

```text
Please give a brief description of the request
```

**Description placeholder:**

```text
Please give a detailed description of the request
```

These placeholders are not currently passed through the `t()` function at the inspected rendering locations.

### Submission-time validation

The Create Request submission flow also checks whether the Description is blank or contains only whitespace.

If validation fails, the form displays:

```text
Description is required. Please fill out the Description tab.
```

This message is currently a hardcoded English string.

The HTML `required` attribute and the custom submission validation are separate mechanisms. Browser-native validation messages may also depend on the browser's language.

## 8.8 Category and Subcategory Localization

The form renders category and subcategory names using values supplied to the component.

Examples include:

```jsx
{category.name}
{subcategory}
```

These rendering expressions do not directly call `t()`.

Therefore, localization of these names depends on whether the upstream category data has already been localized.

The Create Request flow also supports AI-assisted category prediction. Predicted categories can contain API-provided names and hierarchy descriptions.

The existing integration documentation explains that the frontend can display the category hierarchy or a formatted category name.

These displayed values are distinct from the backend category identifiers used during request submission.

**Localization consideration:** API-provided category names and hierarchy text may require localized backend data or an explicit frontend translation mapping. The inspected code does not establish that all category values are translated for every supported language.

### Category-selection dialog

The category-selection dialog includes hardcoded English text, such as:

```text
Select a Category
```

and:

```text
Select an appropriate help category so we can match the right volunteers for your request.
```

These strings are candidates for translation keys.

## 8.9 Dynamic Additional Fields and Metadata

Issue #1853 identifies locally saved Metadata API values as one of the sources used to render the Create Help Request form.

The issue also references the metadata JSON documentation:

https://github.com/saayam-for-all/webapp/wiki/New-metadata-JSON

The Create Request integration documentation identifies `additionalFields` as a possible part of the final request payload.

However, the available code inspection did not establish:

- Which component renders metadata-defined additional fields.
- Whether metadata field labels contain localized values.
- Whether additional-field validation messages use translation keys.
- Whether the form reloads or re-renders metadata-driven labels when the active language changes.

These behaviors require further verification against the metadata schema and the component responsible for rendering additional fields.

No specific localization behavior for metadata-defined fields is asserted here without implementation evidence.

## 8.10 Hardcoded English Text and Localization Gaps

The inspected Create Help Request flow contains several strings that are not translated at their rendering or message-construction locations.

| UI location | Example | Observation |
|---|---|---|
| Subject placeholder | Please give a brief description of the request | Hardcoded English |
| Description placeholder | Please give a detailed description of the request | Hardcoded English |
| In Person location label | Location | Hardcoded English |
| Request Type tooltip | Explanatory text | Hardcoded English |
| Priority tooltip | Explanatory text | Hardcoded English |
| Category dialog title | Select a Category | Hardcoded English |
| Category dialog description | Select an appropriate help category... | Hardcoded English |
| Description validation | Description is required. Please fill out the Description tab. | Hardcoded English |
| Create Request failure | Failed to submit request! | Hardcoded English |
| Create Request success | Help Request submitted successfully! | Constructed as English text |

A request-ID-based success message is also constructed in English:

```javascript
`New Request #${responseRequestId} submitted successfully!`
```

These findings describe the inspected implementation and are not a claim that every other UI message is untranslated.

## 8.11 Recommended Improvements

The following improvements may help provide more consistent localization throughout the Create Help Request flow:

1. Replace hardcoded English placeholders, tooltips, dialog labels, and submission messages with translation keys.
2. Ensure translation keys and values are available in the required locale resources.
3. Use translation interpolation for dynamic messages, such as success messages containing a request ID.
4. Verify whether category and subcategory data is localized before rendering.
5. Review the metadata schema and additional-field renderer to determine how dynamic field labels and validation messages can be translated.
6. Test language switching while the form is open, including conditional fields such as the In Person location field.
7. Verify fallback behavior when a translation key or preferred language is unavailable.

These are recommendations for future improvement, not changes implemented as part of this documentation contribution.

## 8.12 Implementation References

**React form:**

`src/pages/HelpRequest/HelpRequestForm.jsx`

**i18next configuration:**

`src/common/i18n/i18n.js`

**Language preference utilities:**

`src/common/i18n/utils.js`

**English translations:**

`src/common/i18n/locales/en_US.json`

**Hindi translations:**

`src/common/i18n/locales/hi_IN.json`

**Request API integration:**

`src/services/requestServices.js`

**Related documentation:**

- [[Create Request API Integration](https://github.com/saayam-for-all/webapp/wiki/Create-Request-API-Integration)](https://github.com/saayam-for-all/webapp/wiki/Create-Request-API-Integration)
- [[New Metadata JSON](https://github.com/saayam-for-all/webapp/wiki/New-metadata-JSON)](https://github.com/saayam-for-all/webapp/wiki/New-metadata-JSON)
- [[Issue #1853](https://github.com/saayam-for-all/webapp/issues/1853)](https://github.com/saayam-for-all/webapp/issues/1853)

## 8.13 Summary

The Create Help Request page uses i18next and react-i18next to localize several key UI elements, including field labels, request types, priority options, and action buttons.

The application supports language detection and stored language preferences, while stable internal form values allow translated labels to remain separate from request data.

The inspected implementation also contains hardcoded English text in placeholders, tooltips, category-selection dialogs, validation messages, and submission feedback.

Localization of metadata-driven additional fields and API-provided category text requires further verification.

This section documents the currently observed behavior and identifies opportunities for improving internationalization coverage in the Create Request flow.