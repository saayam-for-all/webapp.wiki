**Minutes of Meeting (MOM)**

**Project:** Saayam Web App – MVP 1.0
**Project Manager:** Deepak Polemoni, Samarth
**Team Lead:** Rao

**Meeting Summary**
**Topic:** Web App Development for MVP 1.0
**Focus:** Mobile layout issues, error code standardization, task clean-up, and ownership assignments.

**Mobile Layout Issue (Rao):**

On profile page, hamburger (☰) menu takes too much screen space.

Users unable to clearly see the frame/layout in mobile view.

Action: Open new issue → resize/reframe hamburger menu to optimize space.

**MVP Priority:**

Web App first (MVP 1.0).

Mobile improvements tracked in parallel.

System Architecture & Dependencies

**Volunteer Microservice Integration:**

Rao stressed the importance of API coordination.

Samarth to follow up with API team for volunteer service integration.

**Documentation:**

Wiki is the single source of truth (error codes, layouts, integration details).

Actors in the System

Beneficiaries → Request help.

Volunteers → Provide support (e.g., transport, assistance).

Volunteer Organizations → Handle specialized requests.

Developers/PMs → Build features, maintain flow, ensure documentation.

MVP Features (Focus Areas)

Core: Login, Signup, Create Help Request.

**Must enable:**

Creating help requests.

Matching volunteers with beneficiaries.

Escalation to organizations when volunteers cannot help.

UI/UX & Coding Standards

Priya: Closed bug (Profile Sign-on tab), picked new issue.

Inconsistencies: Signup and request pages need aligned design.

**Error/Info/Warning Messages:**

Must use standard icons & codes.

Must support internationalization (English, Hindi, Urdu, Arabic).

Accessibility & Localization: Required for MVP delivery.

Error Code Standardization (Issue #881 – Meghachandra)

**Problems noted:**

No counter for new request IDs (REQ-00-00...).

Error & success messages inconsistent.

Example: Success → “New Request #REQ-00-00...”

**Actions:**

Review /docs/wiki/Error-codes-and-Messages.

Add mandatory field validation messages (e.g., “First Name is required”).

Translate all messages → store as string constants in design bundle.

Ensure msg-id & req-id are aligned across info/success/error logs.

Use Wiki to record progress (avoid duplicate ownership).

Task Clean-up & Assignments

Clean up existing issues.

Follow up with inactive contributors.

Reassign open issues to active members.

Active Members & Interests

Vinay Are – Mobile app experience → join dev tasks & learn.

Kritika Goyal – Open for assignments.

Taraka – Open for assignments.

Koushik Kumar Reddy – Open for assignments.

Parimal Ingle – Open for assignments.

Srirama Murthy – Open for assignments.

Neha S – Open for assignments.

Sneh Bhandari – Interested in Login Page.

Samrudh Uchil – Open for assignments.

Tarun Naidu – Open for assignments.

Priya – Continuing with new issue post bug closure.


**Next Steps:**
Push MVP 1.0 with focus on:

Standardized error handling.

Mobile-friendly UI.

End-to-end volunteer microservice integration.
