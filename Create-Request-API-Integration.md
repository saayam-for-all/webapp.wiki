## Create Request API Integration document

Please add all the Create Request integration documentation here.

# Section 4 — Predict Categories API and Generate Subject API

## 4.1 Overview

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

## 4.2 GenAI Flow in the Create Request Page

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

## 4.3 Generate Subject API

### Purpose

The Generate Subject API creates a concise subject from the request Description. The Subject field is still editable, so the user can provide their own subject instead.

### Service Wrapper

```javascript
export const generateSubject = async (description) => {
  const response = await api.post(endpoints.GENERATE_SUBJECT, { description });
  return response.data;
};
```

### Endpoint

```text
POST v1/genai/generate_subject_api
```

---

## 4.4 When Generate Subject Is Called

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

## 4.5 Generate Subject Request

The current frontend sends only the Description.

### Example Request

```json
{
  "description": "I need help picking up groceries from the store."
}
```

---

## 4.6 Generate Subject Response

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

## 4.7 Manually Entered Subject Takes Priority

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

## 4.8 Edit Mode Behavior

Generate Subject is skipped in Edit mode.

```text
Create Request → Generate Subject may run
Edit Request   → Existing subject is preserved
```

This prevents an existing request subject from being unexpectedly regenerated while another field is being edited.

---

## 4.9 Subject Fallback Behavior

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

### Fallback Flow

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

## 4.10 Submit-Time Subject Generation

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

## 4.11 Predict Categories API

### Purpose

The Predict Categories API suggests help categories based on the request Description.

Prediction is used when the request is still under the **General** category. If the requester has already selected a specific non-General category, prediction does not interrupt submission.

### Service Wrapper

```javascript
export const predictCategories = async (request) => {
  const response = await api.post(endpoints.PREDICT_CATEGORIES, request);
  return response.data;
};
```

### Endpoint

```text
POST v1/genai/predict_category_api
```

---

## 4.12 When Category Prediction Is Triggered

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

## 4.13 Predict Categories Request

The current frontend sends only the Description.

### Example Request

```json
{
  "description": "I need help with math tutoring."
}
```

The Subject is not included in the current prediction request.

---

## 4.14 Predict Categories Response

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

## 4.15 Category Response Mapping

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

## 4.16 Human-Readable Category Display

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

## 4.17 Category Selection Dialog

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

## 4.18 Confirming a Predicted Category

The frontend keeps the user-facing display value separate from the backend category identifier.

### Display Value

```text
Education Career Support > Tutoring > Math
```

### Category Identifier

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

## 4.19 Category-Change Notification

If the user changes from General to a predicted category, the frontend displays an informational Snackbar similar to:

```text
Category updated from "General" to "Education Career Support > Tutoring > Math". Click Submit to continue.
```

The first Submit therefore acts as a prediction/confirmation step for a General-category request. The later Submit continues the actual request-creation flow.

---

## 4.20 Predict Categories Failure Handling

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

### Failure Flow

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

## 4.21 Sequence Diagram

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

## 4.22 Implementation References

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


# Section 7 — Success and Failure Handling During Request Submission

## 7.1 Overview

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

## 7.2 Submission Flow Before Create Request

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

## 7.3 Required Description Validation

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

## 7.4 Submission Loading State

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

## 7.5 Payload Mapping Before Submission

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

## 7.6 Calling Create Request

After the payload has been prepared, Create mode executes:

```javascript
response = await createRequest(payload);
```

`createRequest()` uses the shared Axios client and returns `response.data` from Axios.

In the current frontend implementation, a Create Request is treated as successful when this awaited call **resolves without throwing**.

The handler does **not** perform a separate `response.success === true` check.

If the call rejects or another exception escapes the surrounding submission `try` block, the failure path is used.

---

## 7.7 Request ID Extraction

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

## 7.8 Success Message With a Request ID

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

## 7.9 Success When No Request ID Is Returned

If `createRequest(payload)` resolves but `response.data.requestId` is not available, Create mode falls back to:

```text
Help Request submitted successfully!
```

Therefore the current frontend treats a resolved Create Request call as success even when it cannot extract a request ID from the response.

---

## 7.10 Successful Create Request Navigation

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

### Success Flow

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

## 7.11 Create Request Failure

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

## 7.12 Failure Does Not Navigate to Dashboard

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

## 7.13 Important Difference Between GenAI Failure and Create Request Failure

The form distinguishes assistive failures from final persistence failure.

### Generate Subject Failure

```text
Generate Subject fails
        ↓
Use local Subject fallback
        ↓
Continue
```

### Predict Categories Failure

```text
Predict Categories fails
        ↓
Show General as the available fallback category
        ↓
User can continue
```

### Create Request Failure

```text
Create Request rejects
        ↓
Show "Failed to submit request!"
        ↓
Do not navigate to Dashboard
```

This allows optional GenAI assistance to fail gracefully while still treating failure of the final request-creation operation as a failed submission attempt.

---

## 7.14 Submission Outcome Matrix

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

## 7.15 End-to-End Success / Failure Decision Flow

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

## 7.16 Shared Authentication and HTTP 401 Handling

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

## 7.17 Create Mode vs Edit Mode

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

## 7.18 Implementation References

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
