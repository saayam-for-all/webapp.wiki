# All Meeting Minutes
<a id="top"></a>

## Quick Links
- [31 Aug 2026 — Weekly Meeting Minutes](#2026-08-31)
- [24 Aug 2026 — Weekly Meeting Minutes](#2026-08-24)
- [17 Aug 2026 — Weekly Meeting Minutes](#2026-08-17)
- [03 Aug 2026 — Weekly Meeting Minutes](#2026-08-03)
- [27 Jul 2026 — Weekly Meeting Minutes](#2026-07-27)
- [20 Jul 2026 — Weekly Meeting Minutes](#2026-07-20)
- [29 Jun 2026 — Weekly Meeting Minutes](#2026-06-29)
- [22 Jun 2026 — Weekly Meeting Minutes](#2026-06-22)
- [15 Jun 2026 — Weekly Meeting Minutes](#2026-06-15)
- [01 Jun 2026 — Weekly Meeting Minutes](#2026-06-01)
- [18 May 2026 — Weekly Meeting Minutes](#2026-05-18)
- [11 May 2026 — Weekly Meeting Minutes](#2026-05-11)
- [04 May 2026 — Weekly Meeting Minutes](#2026-05-04)
- [27 Apr 2026 — Weekly Meeting Minutes](#2026-04-27)
- [20 Apr 2026 — Weekly Meeting Minutes](#2026-04-20)
- [13 Apr 2026 — Weekly Meeting Minutes](#2026-04-13)
- [06 Apr 2026 — Weekly Meeting Minutes](#2026-04-06)
- [30 Mar 2026 — Weekly Meeting Minutes](#2026-03-30)
- [23 Mar 2026 — Weekly Meeting Minutes](#2026-03-23)
- [16 Mar 2026 — Weekly Meeting Minutes](#2026-03-16)
- [09 Mar 2026 — Weekly Meeting Minutes](#2026-03-09)
- [02 Mar 2026 — Weekly Meeting Minutes](#2026-03-02)
- [23 Feb 2026 — Weekly Meeting Minutes](#2026-02-23)
- [09 Feb 2026 — Weekly Meeting Minutes](#2026-02-09)
- [02 Feb 2026 — Weekly Meeting Minutes](#2026-02-02)
- [26 Jan 2026 — Weekly Meeting Minutes](#2026-01-26)
- [19 Jan 2026 — Weekly Meeting Minutes](#2026-01-19)
- [12 Jan 2026 — Weekly Meeting Minutes](#2026-01-12)
- [15 Dec 2025 — Weekly Meeting Minutes](#2025-12-15)
- [08 Dec 2025 — Weekly Meeting Minutes](#2025-12-08)
- [01 Dec 2025 — Weekly Meeting Minutes](#2025-12-01)
- [24 Nov 2025 — Weekly Meeting Minutes](#2025-11-24)
- [17 Nov 2025 — Weekly Meeting Minutes](#2025-11-17)
- [10 Nov 2025 — Weekly Meeting Minutes](#2025-11-10)
- [03 Nov 2025 — Weekly Meeting Minutes](#2025-11-03)
- [29 Sep 2025 — Weekly Meeting Minutes](#2025-09-29)
- [22 Sep 2025  — Weekly Meeting Minutes](#2025-09-22)
- [15 Sep 2025  — Weekly Meeting Minutes](#2025-09-15)
- [08 Sep 2025  — Weekly Meeting Minutes](#2025-09-08)
- [25 Aug 2025  — Weekly Meeting Minutes](#2025-08-25)
- [11 Aug 2025  — Weekly Meeting Minutes](#2025-08-11)
- [04 Aug 2025  — Weekly Meeting Minutes](#2025-08-04)
- [28 July 2025 — Weekly Meeting Minutes](#2025-07-28)
- [20 July 2025 — Weekly Meeting Minutes](#2025-07-20)
- [14 July 2025 — Weekly Meeting Minutes](#2025-07-14)
- [30 June 2025 — Weekly Meeting Minutes](#2025-06-30)

<a id="2026-08-31"></a>
# WebApp Weekly Meeting – Minutes of Meeting

**Date:** August 31, 2026  
**Project:** WebApp  
**Project Manager:** Amaldev Kuttappan  

---

## Discussion / Updates

- **Admin Dashboard**
  - Nishchay Kumar Kasoju worked with Sana and Aniket on the dashboard visuals.
  - Frontend/visual work is substantially complete; remaining work includes backend API/Redux configuration and feedback from Sana.
  - Nishchay is open to a new task.
  - Aniket completed the mock dashboard with the team and sent it to Sana for review.
  - Dashboard implementation is waiting on Sana's confirmation, while the required API is still pending.

- **#1795 – Volunteer Geolocation Tracking**
  - Location check interval and minimum distance are now fetched from the API.
  - Fallback values were added for API failure scenarios and tests were updated.
  - Rashmi verified the implementation.
  - PR was raised and merged into the test branch.
  - **#1795 is complete.**
  - Rudra Sai is open to new tasks.

- **#1756 – Volunteer Wizard API Documentation**
  - Step 5 documentation has been completed.
  - Rashmi will verify the completed API documentation across all steps and close the issue if everything is complete.

- **#1656 – Steward Volunteer Review**
  - Vibha has completed most screens and is developing the prototype.
  - Additional UX concerns were identified after discussion with another UX designer.
  - An alternate flow is also being developed.
  - Target for prototype update: **Tuesday noon**.
  - After #1656, the UX team may collaborate on a broader application UI/UX audit to identify alignment, image sizing, and other consistency issues.

- **#1766 – Profile API Documentation**
  - Shruthi Chandrakumar completed the Your Profile documentation assigned by Rashmi.
  - Shruthi is open to a new task.
  - Additional Request Details tasks may become available as the recent database issues clear.

- **#1748 – Localization**
  - Aswin identified that Request Type and Request Calamity columns on the dashboard were not applying translations.
  - The translation bugs were fixed and the PR was merged into the test branch.
  - Aswin is continuing to add translation text to JSON files and is currently working on Arabic.
  - Rudra Patel also reported #1748 work and plans to merge his PR.
  - Localization work remains ongoing.

- **#1571 – Standardizing Buttons**
  - Likith self-assigned the remaining work and plans to complete it by the weekend.
  - The remaining item involves button ordering.
  - Sanya also self-assigned #1571 and is available for additional work if needed.

- **#1774 – Login Page Bug**
  - Rudra Patel worked on the login page bug and raised a PR.
  - Another PR for the same issue was also raised and the fix has now been merged.
  - Rudra is open to a new task.

- **Available Engineer – Hari Chandana**
  - Hari was unable to contribute last week due to illness.
  - She reviewed available WebApp issues but found that the relevant issues were already assigned.
  - She is now available for a new task.

- **#1743 – In the News**
  - Yamuna updated content/translations for English, Spanish, Portuguese, German, Telugu, Hindi, and French.
  - Yamuna is open to a new task.
  - In the News is moving toward production.
  - Production deployment will require a lead, as only leads can push the changes to production.

- **#1518 – Beneficiary Analytics**
  - Srushti removed the mock-data fallback following Rashmi's comments.
  - During testing, she identified an issue with the custom range selection.
  - She is working on the fix and expects to push the changes by the evening.
  - Srushti is also reviewing BA Task #17.

- **Request Details / Additional Information**
  - Request Details-related work can begin receiving new frontend tasks as database issues are being resolved.
  - The Additional Information API is still being worked on by backend.
  - The frontend error message for unavailable Additional Information needs to be revised to clearly indicate that the information could not currently be loaded.
  - Rashmi will add the required wording to the task.

- **#1798 – Executive Profiles**
  - Venkata Sai Aditya has pulled the changes for the four new executive profiles from the test branch.
  - Remaining work is arranging the executives sequentially in the web layout.
  - Once complete, the changes will proceed after review.
  - Main and Dev branch changes require **two reviews**, and the review requirement is currently affecting progress.

---

## Blockers / Dependencies

- **Admin Dashboard** – Waiting on Sana's feedback/approval and completion of the required API.
- **Request Details / Additional Information** – Backend API work is still in progress.
- **#1798** – Requires two reviews for Main/Dev branch changes.
- **API/Data Dependencies** – Recent database/API issues continue to affect some frontend functionality.
- **Organization and More Information Tabs** – These are still not functioning correctly and require API/data-related fixes.

---

## CAPA / API Guidance

- Recent database changes resulted in failures involving some APIs.
- Urgent API-related issues have been created for the Database and GenAI teams in the CAPA Kafka repository.
- Frontend engineers should **not make assumptions when an API request or response behaves differently from the expected integration**.
- Unexpected API behavior should be raised and clarified with Rashmi before frontend changes are made.
- Correct Request ID and User ID payloads need to be supplied from All Requests for affected Request Details functionality.
- My Requests is currently working, while Organization and More Information-related functionality still requires attention.

---

## Resource Availability

The following contributors reported availability for new work:

- Nishchay Kumar Kasoju
- Rudra Sai
- Shruthi Chandrakumar
- Rudra Patel
- Hari Chandana
- Yamuna
- Sanya (additional capacity)

New Request Details-related tasks may be assigned as the database/API dependencies are resolved.

---

## Action Items

- [ ] Rashmi to verify all documentation under **#1756** and close the issue if complete.
- [ ] Sana to review/confirm the Admin Dashboard mock design.
- [ ] Continue Admin Dashboard integration once API requirements are available.
- [ ] Vibha to provide the **#1656** prototype update by Tuesday noon.
- [ ] Continue **#1748** localization work and remaining language updates.
- [ ] Complete remaining work on **#1571**.
- [ ] Complete/fix custom range behavior for **#1518**.
- [ ] Update the Additional Information error message based on Rashmi's wording.
- [ ] Complete layout work and obtain required reviews for **#1798**.
- [ ] Assign new Request Details work as backend/database issues clear.
- [ ] Assign new tasks to available frontend contributors.
- [ ] Route In the News production deployment through an authorized lead.
- [ ] Frontend engineers to escalate unexpected API behavior instead of making assumptions or independently adapting the frontend contract.


---

<a id="2026-08-24"></a>
# WebApp Weekly Meeting – Minutes of Meeting

**Date:** August 24, 2026  
**Project:** WebApp  
**Project Manager:** Amaldev Kuttappan  
**Lead:** Rashmi Bilaskar

---

## Discussion / Updates

- **#1544 – Search Bar**
  - Monesh fixed the reported search bar issue.

- **Admin Dashboard**
  - Nishchay Kumar and Aniket Kumar are working on dashboard-related items involving the Data team.
  - Aniket has mock data ready and will begin implementing the Admin Dashboard with mock data, working with Sana.

- **#1743 – In the News**
  - Riya completed translations for a couple of languages and updated the COO information.
  - Yamuna worked on #1743 during the previous week.
  - Srushti Shah was working on the In the News task but had health issues.

- **#1766 – API Documentation**
  - Riya moved on to API documentation work.

- **#1749 – Localization**
  - Rudra raised PR #1790 and reported his assigned work as completed.

- **Volunteer Wizard API Documentation**
  - Shruthi completed her API documentation work during the previous week.
  - She is available for a new task.

- **#1774 – Login Bug**
  - Asmita investigated the login issue.
  - A PR had already been raised for the issue, so duplicate implementation was avoided.
  - Asmita is available for a new task.

- **Notification API**
  - Kousalya needs to coordinate with Kalpana before proceeding with the dependent work.
  - Coordination has been difficult due to the timezone difference.
  - Kousalya will also work on the notification timing API.

- **#1700 – Delete API**
  - Requires testing.

- **#1680**
  - Status/update follow-up required.

- **Profile Page**
  - Venkata Sai Aditya Nischal Dasari completed his Profile page work.
  - Currently waiting on Zameer.
  - Available for additional work.

- **Localization**
  - Aswin could not find an available issue to work on.
  - As per Rashmi's recommendation, Aswin will review available localization issues.

- **HR Tasks**
  - Likith is currently working on HR-related tasks.

- **Request Details**
  - Rao posted additional Request Details UI-related requirements.
  - The Request Details page is currently inaccessible, preventing the team from reviewing and proceeding with the requested UI work.

---

## Blockers / Dependencies

- **Notification API** – Kousalya needs to coordinate with Kalpana before proceeding with dependent work.
- **Request Details** – The team cannot currently access Request Details, preventing work on Rao's requested UI changes.
- **Profile Page** – Venkata is waiting on Zameer before further progress.

---

## Resource Availability

The following team members are available or require new tasks:

- Aswin S Vijay
- Shruthi Chandrakumar
- Asmita Sonavane
- Geetha Pavan
- Aastha Rajput
- Venkata Sai Aditya Nischal Dasari

Aastha may potentially support **#1743 – In the News**, subject to confirmation of available work.

---

## Action Items

- [ ] Complete testing for **#1700 – Delete API**.
- [ ] Follow up on the status of **#1680**.
- [ ] Kousalya to coordinate with Kalpana and proceed with Notification API / notification timing API work.
- [ ] Nishchay and Aniket to continue Admin Dashboard and Data team coordination.
- [ ] Aswin to review available localization issues.
- [ ] Assign appropriate tasks to available team members.
- [ ] Revisit Rao's Request Details UI requirements once Request Details becomes accessible.
- [ ] Continue remaining **#1743 – In the News** work.


<a id="2026-08-17"></a>
# WebApp Weekly Meeting – Minutes of Meeting (MoM)

**Date:** August 17, 2026  
**Meeting Type:** Weekly WebApp Scrum / Status Meeting  
**Meeting Leads:** Rahul Kumar Rao Kaitha

---

## Attendees

Rahul Kumar Rao Kaitha, Rashmi Bilaskar, Aastha Rajput, Aniket Mane, Asmita Sonavane, Geetha Pavan Sahasranth, Hari Chandana Kasula, Kousalya Kadimella, Likith Abhiram Jaldu, Nishchay Kumar Kasoju, Riya Shah, Rudra Patel, Rudra Sai Nag Aleti, Sameer Nagar, Santosh Chakkapalli, Sanya Kaushik, Sharvari M, Srushti Shah, Venkata Sai Aditya Nischal Dasari, Vibha Mugwe, Yamuna Garimella, Monesh Pulla, Archi Shah, Priyanka Pramod Wani

---

# Agenda

- Review progress on active GitHub/BA issues.
- Flag access/blocker items.
- Review task availability and reassign completed contributors.
- Communicate database migration and re-signup requirement to team.

---

# Discussion Summary

## Announcements

- The user database was updated/migrated. All existing user logins were deleted as part of this change. All users will need to sign up again via OTP; once signed up, they'll get access on the new database.
- New task creation is on hold for some contributors until the database migration is fully complete.

## Engineering Updates

| Issue | Status | Owner(s) |
|--------|--------|--------|
| Notifications task | Fixed/completed. | Kousalya Kadimella |
| BA #45 | In progress — requested access to O1C, pending issuance. | Sameer Nagar |
| #1756 | Documentation. In progress. | Sharvari M |
| BA #30 | Updating the button. In progress. | Sharvari M |
| #1743 | Modifying the news page. In progress. | Yamuna Garimella, Srushti Shah |
| HR task | In progress. | Likith Abhiram Jaldu (open for new task) |
| #1748 | Localization of filters. Completed. | Rudra Patel (now open for new task) |
| #1748 | Dashboard filter localization. In progress. | Priyanka Pramod Wani |
| #1658 | Rename volunteer tab. | Priyanka Pramod Wani |
| CI/CD task | Completed, now open for new task on frontend side. | Asmita Sonavane |
| #1742 | Worked on ~1 week back. | Sanya Kaushik (now open for new task) |
| #1767 | PR raised and merged. | Hari Chandana Kasula (now open for new task) |
| #1656 | Completed profile navigation; new UI ideas in progress. | Vibha Mugwe |
| #1766 | Profile tab. In progress. | Venkata Sai Aditya Nischal Dasari (now open for new task), Riya Shah, Monesh Pulla |
| #1767 | Translation. In progress. | Riya Shah |
| #1766 | API documentation. | Monesh Pulla (dropped #1767 — already completed by someone else) |
| #1742 | PRs raised and merged. | Archi Shah (now open for new task) |
| Dashboard | In progress. | Nishchay Kumar Kasoju, Aniket Mane, Sanya Kaushik |

## Other Updates (non-issue items)

- **Onboarding:** Completed for Geetha Pavan Sahasranth (new joinee) — now open for new task.
- **Beginner task:** Completed by Santosh Chakkapalli — now open for new task.

---

## Async Updates (did not attend, sent via chat)

- **Rashmi Purandare:** Unable to attend. Reviewed and approved PR #1761 — responsive ad/AdSense changes on production, verified breakpoints. Also in process of reviewing documentation about APIs needed for Volunteer Wizard #1756. Open for new issues.
- **Aswin S Vijay:** Unable to join — traveling. No tasks assigned last week; continuing to watch closely for open issues on GitHub.

---

## Task Availability

Geetha Pavan Sahasranth, Santosh Chakkapalli, Likith Abhiram Jaldu, Asmita Sonavane, Sanya Kaushik, Hari Chandana Kasula, Venkata Sai Aditya Nischal Dasari, Archi Shah, Rudra Patel, Rashmi Purandare, Aswin S Vijay

---

# Decisions

- Users need to re-signup via OTP after the DB migration; team to communicate this out.
- Contributors who completed tasks should self-assign or be assigned new issues once new task creation reopens post-migration.

---

# Action Items

| Owner | Action |
|-------|--------|
| Sameer Nagar | Follow up on O1C access request for BA #45. |
| Sharvari M | Continue #1756 documentation and BA #30 button update. |
| Yamuna Garimella & Srushti Shah | Continue #1743. |
| Priyanka Pramod Wani | Continue #1748 dashboard filter localization. |
| Nishchay Kumar Kasoju, Aniket Mane, Sanya Kaushik | Continue Dashboard work. |
| Venkata Sai Aditya Nischal Dasari, Riya Shah, Monesh Pulla | Continue #1766. |
| Riya Shah | Continue #1767 translation. |
| Geetha Pavan Sahasranth, Santosh Chakkapalli, Likith Abhiram Jaldu, Asmita Sonavane, Sanya Kaushik, Hari Chandana Kasula, Venkata Sai Aditya Nischal Dasari, Archi Shah, Rudra Patel, Rashmi Purandare, Aswin S Vijay | Self-assign a new issue once task creation reopens. |

---

# Blockers / Risks

- New task assignment paused pending completion of database migration.
- BA #45 blocked on O1C access issuance for Sameer Nagar.

---

<a id="2026-08-03"></a>
# WebApp Weekly Meeting – Minutes of Meeting (MoM)

**Date:** August 3, 2026  
**Meeting Type:** Weekly WebApp Scrum / Status Meeting  
**Meeting Leads:** Rashmi Bilaskar, Amaldev Nellayil Kuttappan, Rahul Kumar Rao Kaitha

---

## Attendees

Rahul Kumar Rao Kaitha, Rashmi Bilaskar, Amaldev Nellayil Kuttappan, Neel Suyog Harip, Aniket Kumar, Monesh Pulla, Archi Shah, Balaji Vijay, Kousalya Kadimella, Aswin Suni Vijay, Srushti Shah, Rudra Sai Nag Aleti, Hari Chandana Kasula, Yamuna Garimella, Venkata Sai Aditya Nischal Dasari, Rashmi Purandare, Nishchay Kumar Kasoju, Shruthi Chandrakumar, Sanya Kaushik, Niranjan Krishnan Jayaprakash Narayanan

---

# Agenda

- Review progress on active GitHub issues.
- Discuss QA blockers and API dependencies.
- Volunteer sign-up for API documentation effort.
- Review task availability and reassign completed contributors.

---

# Discussion Summary

## Engineering Updates

| Issue | Status | Owner(s) |
|--------|--------|--------|
| #1706 | Contact Us — donation and dropdown option, includes translation to multiple languages. Completed and merged. | Rashmi Purandare |
| #1734 | Thank You page not localized after Contact Us form submission — issue created. In progress. | Aswin Suni Vijay (raised by Hari Chandana Kasula) |
| BA #37 | Non-MVP task. Completed. | Neel Suyog Harip (now open for new task) |
| #1708 | QA bug — voice-to-text integration returns a string even with no audio during voice record in create request. In progress, pending review. | Monesh Pulla (review: Nirupama, Q18 manager, outside WebApp team) |
| BA #228 | In progress. | Aniket Kumar, Nishchay Kumar Kasoju |
| #1731 | Shortened timezone values in Availability/Preferences tabs on Profile page. Completed. | Aniket Kumar (now open for new task) |
| #1714 | Completed. | Sanya Kaushik |
| #1656 | Approve/reject button on volunteer wizard step. In progress. | Sanya Kaushik, Yamuna Garimella (Yamuna now open for new task) |
| Dashboard | In progress. | Nishchay Kumar Kasoju, Sanya Kaushik |
| #1700 | Delete API integration — success message handling. In progress. | Shruti Kherade, Venkata Sai Aditya Nischal Dasari |
| #1715 | Completed. | Archi Shah, with Aniket Kumar (Archi now open for new task) |
| #1301 | API integration work, now underway after recently receiving API access. | Kousalya Kadimella |
| BA #41 | Notification task. | Hari Chandana Kasula |
| #1590 | Translation key binding. Completed. | Hari Chandana Kasula (now open for new task) |
| BA #31 | Completed. | Hari Chandana Kasula (waiting for new task) |
| Admin Dashboard (BA task) | Assigned. | Srushti Shah |
| HR task(s) | In progress. | Likith Jaldu (open for new task) |

---

## API Documentation Initiative

Volunteers: Neel Suyog Harip, Sanya Kaushik, Archi Shah, Aswin Suni Vijay, Srushti Shah.

---

## Task Availability

Neel Suyog Harip, Aniket Kumar, Yamuna Garimella, Archi Shah, Hari Chandana Kasula, Likith Jaldu.

---

# Decisions

- Continue the volunteer-driven API documentation effort.
- Collaboration continues on #1656 and #1700 across paired owners.
- Contributors who completed their tasks should self-assign or be assigned new issues promptly.

---

# Action Items

| Owner | Action |
|-------|--------|
| Neel Suyog Harip | Self-assign a new issue. |
| Aniket Kumar | Self-assign a new issue. |
| Yamuna Garimella | Self-assign a new issue. |
| Archi Shah | Self-assign a new issue. |
| Hari Chandana Kasula | Self-assign a new issue. |
| Likith Jaldu | Self-assign a new issue. |
| Monesh Pulla | Continue #1708, coordinate with Nirupama on review. |
| Shruti Kherade & Venkata Sai Aditya Nischal Dasari | Continue #1700 success message handling. |
| Sanya Kaushik & Yamuna Garimella | Continue #1656. |
| Kousalya Kadimella | Continue #1301 API integration. |

---

# Blockers / Risks

- #1708 review depends on Nirupama, who is outside the WebApp team.
- #1301 is early-stage — API access only recently granted.

---

<a id="2026-07-27"></a>
# WebApp Weekly Meeting – Minutes of Meeting (MoM)

**Date:** July 27, 2026  
**Meeting Type:** Weekly WebApp Scrum / Status Meeting  
**Meeting Leads:** Rashmi Bilaskar, Amaldev Nellayil Kuttappan

---

## Attendees

Rahul Kumar Rao Kaitha, Rashmi Bilaskar, Amaldev Nellayil Kuttappan, Neel Suyog Harip, Aakash Ajay Singh, Aastha Rajput, Aniket Kumar, Aniket Mane, Apurva Anil Dalvi, Archi Shah, Aswin Suni Vijay, Kousalya Kadimella, Likith Abhiram Jaldu, Lohit, Monesh Pulla, Nishchay Kumar Kasoju, Pratyush Agarwal, Rudra Sai Nag Aleti, Sameer Nagar, Sanya Kaushik, Sharvari M, Shruti Kherade, Srushti Shah, Venkata Sai Aditya Nischal Dasari, Yamuna Garimella

---

# Agenda

- Introduce the Live Tracker process.
- Review progress on active GitHub issues.
- Discuss blockers and API dependencies.
- Onboard new contributors and clarify task assignment process.
- Review attendance and reporting expectations.

---

# Discussion Summary

## Live Tracker

- Introduced the Live Tracker for engineering status updates.
- Developers should update the tracker every **Monday** and **Wednesday** before the weekly scrum.
- The tracker records issue numbers worked on or completed, while blockers and comments remain optional.
- Entries are archived automatically to improve progress tracking and visibility.

---

## Project Management Updates

- Rahul Kumar Rao was introduced as a new WebApp Project Manager.
- Developers were reminded to work on **one GitHub issue at a time**.
- Contributors are encouraged to self-assign available issues and collaborate where multiple developers are already working on related functionality.

---

## Engineering Updates

| Issue | Status |
|--------|--------|
| #1707 | Donate Page CTA completed and PR raised. Developer is available for a new task. |
| #1656 | Profile Navigation / Become a Volunteer page remains in progress with collaboration between developers. |
| #1700 | Delete API integration completed on the frontend. Request ID and Requester ID are being passed successfully. Remaining work involves handling the delete reason before completion. |
| #1544 | Search bar bug fixes continue, with additional work remaining. |
| #1571 / #1575 | UI consistency and localization improvements continue. |
| #1706 | Contact Us production release continues, including translation updates. |
| #1670 | Completed. Developer is available for a new task. |
| BA #17 | Beneficiary analysis issue resolved. |

---

## Backend Dependencies

- Most remaining frontend MVP work now depends on backend API availability.
- Several frontend tasks are waiting for backend endpoints before implementation can continue.

---

## New Contributors

The following contributors joined the WebApp team this week:

- Pratyush Agarwal
- Monesh Pulla
- Sameer Nagar
- Sanya Kaushik
- Aswin S Vijay
- Likith Abhiram Jaldu

The onboarding process, GitHub workflow, Live Tracker, attendance, and timesheet expectations were explained.

---

## Task Availability

Several developers reported completing their assigned work and are available for additional issues.

Due to the limited number of remaining frontend-only tasks, contributors were encouraged to:

- Self-assign suitable issues.
- Collaborate on existing issues where appropriate.
- Avoid working on multiple issues simultaneously.

---

# Decisions

- Live Tracker updates will be submitted every Monday and Wednesday before the scrum.
- Developers should work on one issue at a time.
- Contributors may self-assign suitable GitHub issues.
- Collaboration is encouraged on shared or larger issues.
- Frontend development will continue to prioritize API integration work as backend services become available.

---

# Action Items

| Owner | Action |
|-------|--------|
| All Developers | Update the Live Tracker every Monday and Wednesday. |
| Developers awaiting work | Self-assign suitable GitHub issues where appropriate. |
| Neel Suyog Harip | Pick up a new issue following completion of #1707. |
| Apurva Anil Dalvi | Self-assign a new issue following completion of #1670. |
| Aakash Ajay Singh & Yamuna Garimella | Continue work on #1656. |
| Shruti Kherade & Venkata Sai Aditya Nischal Dasari | Continue work on #1700 and resolve delete reason handling. |
| Aastha Rajput | Continue work on #1544. |
| Sharvari M | Continue work on #1706. |
| Project Managers | Continue monitoring task availability and assign new work as issues become available. |

---

# Blockers / Risks

- Several remaining frontend MVP tasks depend on backend API availability.
- Limited frontend backlog has resulted in multiple contributors being available for new work.
- Shared ownership on some GitHub issues requires coordination to avoid duplicate effort.

---

<a id="2026-07-20"></a>
WebApp Weekly Meeting – July 20, 2026

Facilitator: Amaldev

⸻

Agenda

* Sprint updates
* Backlog management
* QA
* MVP scope
* Backend coordination
* Upcoming prioritization

⸻

Discussion Summary

Sprint Updates

* Developers requested new work after completing assigned issues.
* Several contributors found duplicate PRs already submitted for their assigned issues.
* Team advised to move affected issues to Backlog when appropriate.

Backend Coordination

* Several developers requested access to backend/Python work.
* Backend opportunities will be coordinated through engineering groups.

Analytics

Work continued on:

* KP Analytics
* Volunteer Analytics
* Organization Analytics
* Application Analytics

Some pages still depend on backend APIs.

QA

Bug fixed:

* More Info Chat displayed time limit before questions.

Merged into Test branch.

UI Updates

Additional work discussed for:

* Volunteer Review page
* Profile updates
* Dashboard cleanup
* Translation fixes
* Remove profanity API
* Dashboard internationalization

Task Management

Developers encouraged to:

* Work on already assigned issues.
* Collaborate on larger UI redesigns.
* Notify PMs before abandoning issues.

Attendance

Reminder issued:

* Missing two consecutive meetings may affect participation.

MVP Planning

PM summarized next steps:

* Wednesday meeting will focus only on P0 MVP tasks.
* Rao recently added additional ideas.
* Team intends to stabilize P0 before beginning P1 work.

⸻

Decisions

* Prioritize P0 workflow.
* Defer additional enhancements until later phases.
* Close completed issues once verified.
* Multiple contributors may collaborate on larger UI tasks.

⸻

---

<a id="2026-06-29"></a>
WebApp Weekly Meeting – June 29, 2026

Facilitator: Rashmi

⸻

Agenda

* MVP progress
* BA updates
* Repository questions
* Testing
* PM escalation items

⸻

Discussion Summary

MVP Updates

* Issue 302 completed.
* Developers encouraged to collaborate on existing issues rather than waiting for assignments.
* Multiple developers may work on larger tasks simultaneously.

UI Clarifications

Discussion regarding:

* Creator Name
* Beneficiary Name
* Request IDs
* Hyperlink behavior

Clarified that:

* My Requests shows the logged-in user as creator and beneficiary.
* Other Requests will display different beneficiary information.

BA Progress

* BA Issue 31 currently in progress.
* Issue 1610 continues.

Testing

* Developers asked about COV (coverage) checks while pushing to Test branch.
* Test cases may need to be added to satisfy repository requirements.

Repository Questions

Questions raised regarding:

* Missing login page
* Missing Volunteer Assignment page

Team clarified that contributors should use the repository linked through the project documentation.

PM Coordination

PM requested blockers before PM meeting so issues can be escalated quickly.

⸻

Decisions

* Developers may self-assign open issues.
* Collaboration on larger issues encouraged.
* PMs will continue escalating backend blockers.

---

<a id="2026-06-22"></a>
WebApp Weekly Meeting – June 22, 2026
Facilitator: Udbhav

⸻

Agenda

* Team progress updates
* MVP task progress
* Backend dependencies
* QA blockers
* New developer onboarding
* Task assignments

⸻

Discussion Summary

Development Updates

* Latitude-related request update completed.
* Issue 302 completed by a new contributor.
* Issue 1590 suggested as the next task for a new developer.
* Zoom/Delete button issue fixed.
* Filtering issue fixed.

MVP Progress

* Preference page requirements require backend support.
* Backend APIs are still under development.
* UI work should continue once backend requirements are finalized.
* PM will coordinate with backend team regarding Preferences page requirements.

QA / Testing

* Updated Date field completed.
* PR raised and merged into Test branch.
* QA unable to verify Request IDs because backend APIs currently return no request data.
* This is a backend dependency rather than a frontend defect.

Backend Dependencies

* “Other Requests” API was accidentally closed by Request Services.
* Service has been reassigned.
* ETA still unknown.

Translation / Internationalization

* Translation issue (1590) discussed.
* Translation keys already exist.
* Developer only needs to bind UI to existing translation keys.

Terms & Conditions

* Volunteer Terms & Conditions document updated.
* Additional location clause still needs to be incorporated.
* Translation keys prepared for each paragraph.

Resource Allocation

* Several frontend developers requested backend work.
* PMs asked to coordinate with backend managers for additional work.

⸻

Decisions

* Continue frontend work while backend APIs are pending.
* Translation issues are suitable for newer contributors.
* QA blockers caused by backend services should not block frontend development.
* Backend support requests will be escalated through PMs.

---

<a id="2026-06-15"></a>
## 2026-06-15 — Weekly Meeting Minutes
---
Updates by Issue

Issue #1548 – Null Subject Value in Create Request Payload

Owner: Rashmi

Status:

* Rashmi is actively working on the issue.
* Root cause appears related to payload validation.
* Estimated completion: ~2 days.

Notes:

* This issue is independent of BA#21 and BA#26.
* No edit-request dependency was discussed under this issue.

Action Item:

* Continue payload validation and testing.
* Provide updated ETA after investigation.

⸻

Issue #1500 – Integrate Edit Request API

Status:

* Edit Request API exists.
* However, integration is currently blocked because the Additional Fields Request API/data is still unavailable.
* Frontend cannot properly edit the entire request until all request fields are returned by backend.

Blocker:

* Additional Fields Request API / backend support.

Action Item:

* Follow up with backend team regarding Additional Fields API readiness.
* Complete end-to-end edit functionality once backend support is available.

⸻

BA Issues #21 and #26

Owner: Rashmi (working with Shreyas – BA Team)

Status:

* Requirements clarification ongoing.
* API behavior and expected workflow still being finalized.

Discussion:

* Once API requirements are finalized, frontend implementation for edit/change request flows can proceed.

Action Item:

* Continue coordination with BA team.
* Obtain final API contract and requirements.

⸻

Issue #1501 – Integrate “Get Requests” API for My Requests Tab

Status:

* My Requests API integration appears completed.
* Previous issues related to request ordering and refresh behavior have been fixed.
* Requests are now displaying correctly after refresh.

Action Item:

* Final validation in test branch.
* Candidate for closure after verification.

⸻

Issue #1349 – Status & Priority Translations

Status:

* Shruti reported work completed and currently under testing.
* No PR merged yet.

Discussion:

* Team waiting for final PR and validation before closure.

Action Item:

* Review PR once submitted.
* Verify translations and close if requirements are satisfied.

⸻

Issue #1550 – Move Zoom and Delete Button on Volunteers Tab

Status:

* Developer reported implementation complete.
* Recommendation was to merge changes into test branch.

Action Item:

* Verify merge status.
* Close after validation.

⸻

Issue #1571 – Standardizing Buttons

Description:

* Change Volunteer and Delete button dialogs on Request Details → Details tab do not follow standard button styling.

Discussion:

* Contributor could not locate the relevant page/workflow.
* Team advised using the test environment and navigating through the request details flow to locate the dialogs.

Action Item:

* Contributor to access correct workflow and complete styling updates.

⸻

Issue #1578 – Remove Phone/Video Icon from Profile

Status: Completed

Owner: Venkata Sai

Action:

* Ready for closure if not already closed.

⸻

Issue #1579 – Increase Allowable File Size Limits

Status: Completed

Owner: Venkata Sai

Action:

* Ready for closure if not already closed.

⸻

Issue #1566 – Coverage/Test Failures

Status:

* Contributor still working through failing test coverage checks.
* ETA: End of day.

Action Item:

* Resolve coverage failures and update PR.

⸻

Resource Planning

Developer Availability

Discussion:

* Multiple contributors requested new tasks.
* Some issues currently have several developers assigned.
* Several MVP tasks have lost contributors due to volunteer attrition.

Action Items:

* PMs to identify inactive contributors.
* Reassign active developers to understaffed MVP tasks.
* Coordinate with BA PMs regarding MVP issues needing frontend support.

⸻

Beneficiary Analysis Dashboard (#1518)

Status:

* Time selection implemented.
* Long-term option added.
* Backend clarification from Faheem still pending.

Action Item:

* Review remaining backend dependency.
* Close if no additional frontend work remains.

⸻

Request Details Date Issues

Issue #1456 – Request Details Modifications

Issue #1562 – Fix Updated Date on Details Tab

Discussion:

* Both issues appear related to displaying updated date information.
* Potential overlap identified.
* Team to verify whether both issues are required or whether one supersedes the other.

Action Item:

* Review implementation in test branch.
* Consolidate or close duplicate issue if appropriate.

⸻

PM Summary

Candidates for Closure

* #1501 – My Requests API
* #1550 – Move Zoom/Delete Button (after merge verification)
* #1578 – Remove Phone/Video Icon
* #1579 – Increase File Size Limits
* #1518 – Beneficiary Analysis Dashboard (pending final review)

Backend Blockers Requiring Follow-Up

* #1500 – Additional Fields API needed for Edit Request
* BA#21 and BA#26 requirement/API clarification
* Remaining Beneficiary Analysis backend dependency

Resource Actions

* Remove inactive contributors from crowded issues.
* Reassign available developers to MVP tasks lacking support.
* Coordinate with BA PMs to fill development gaps.
---


<a id="2026-06-01"></a>
## 2026-06-01 — Weekly Meeting Minutes
---
• Task #1522 (Volunteers Tab Modification)

* “Select All” checkbox functionality implemented.
* Volunteer names have been converted into hyperlinks.
* Current blocker: build/test failures when raising PR.
* Developers are actively debugging test issues with support from Kousalya.
* ETA: End of day.

• Task #1532

* Development completed.
* PR review identified unrelated file changes.
* Developer is reverting unnecessary changes, retesting, and updating the PR.
* ETA: Today / Tomorrow.

• Task #1349 (Status & Priority Translations)

* Development completed.
* Developer unable to raise PR due to repository access/permissions issue.
* Awaiting GitHub access resolution.

• Request Dashboard / Real Request Data

* Team discussed prioritizing display of real request data instead of mock data.
* Follow-up comments to be added on the relevant issues for developer action.

• New Contributors

* Multiple new volunteers completed onboarding (#302) and are awaiting GitHub/repository access.
* Once access is granted, they are ready to pick up available tasks and collaborate on existing issues.

• General Blockers

* GitHub access and self-assignment permissions preventing some contributors from raising PRs or claiming tasks.
* Some contributors are waiting on backend/API readiness before progressing assigned work.
---

<a id="2026-05-18"></a>
## 2026-05-18 — Weekly Meeting Minutes
---
# Meeting Minutes - WebApp Team Sync

**Lead Name:** Udbhav Bhargava

## Completed:

- [Task #1486] Added dropdown fields in request details page completed by Vinod Jaggavarupa

- [Task #1339] Added placeholder and tagline related updates completed by Sai Krishna

- [BA #21] Visibility fix for edit button completed by Neha

- [Task #302] Beginner onboarding task completed by new contributors

## In Progress:

- [Task #1457] Identity document component updates and download functionality in progress by Venkata Sai (ETA: Ongoing)

- User location related functionality picked up by Rudra Sai Nag (ETA: Ongoing)

- BA related documentation and pending frontend checks under review by Neha (ETA: Ongoing)

- Request details dropdown related PR issue investigation by Vinod Jaggavarupa (ETA: Ongoing)

## Blockers:

- Download functionality dependent on backend API availability for identity documents

- Some contributors unable to self assign tasks due to repository access restrictions

- PR creation issue faced in Task #1486 despite contributor access being available

## Action Items:

- Venkata Sai - Update identity document component to display filename and icon until API integration is available

- Neha - Update ETA and progress details for remaining BA related work

- Vinod Jaggavarupa - Resolve PR creation issue for Task #1486

- New Contributors - Continue picking up new tasks after completion of onboarding Task #302
---


<a id="2026-05-11"></a>
## 2026-05-11 — Weekly Meeting Minutes

---
# Meeting Minutes - WebApp - May 11, 2026

**Lead Name:** Udbhav Bhargava

## Completed:

- [Task #1450] Conditional rendering for edit and delete comments completed and merged into test branch

- [Task #1439] Contact page recent dropdown translations completed

- [Task #1349] Status and priority translation updates with color coding and capitalization completed locally

- [Task #1066] Volunteer page dropdown design updates completed and approved by Akshay


## In Progress:

- [Task #66] Volunteer page related updates being worked on collaboratively with Parthy and Akshay (ETA: Ongoing)

- [Task #1456] Additional frontend task picked up alongside Task #66 (ETA: Ongoing)

- [Task #194] Old pending issue under investigation by Aman (ETA: Ongoing)

- [Task #84] Self assigned by Aman and currently in development (ETA: Ongoing)

- [Task #1439] PR warning and merge issue fixes in progress (ETA: By tonight)

- Translation validation and implementation for remaining supported languages across pages (ETA: Ongoing)

- Mobile responsiveness issues investigation initiated by Soham (ETA: Ongoing)

## Blockers:

- New contributors pending completion of onboarding Task #302 before task assignment

- PR merge warnings and errors appearing for translation related tasks

- Coordination confusion due to multiple contributors working on the same translation issues

## Action Items:

- Soham - Create separate issue for identified mobile responsiveness problems

- Riya - Push latest translation and status priority changes by tonight

- Shari - Resolve PR warning and merge Task #1439 updates by tonight

- Aman - Continue reviewing and updating older pending issues

- New Contributors - Complete onboarding setup and documentation before requesting new tasks
---

<a id="2026-05-04"></a>
## 2026-05-04 — Weekly Meeting Minutes

---
## Meeting Minutes - WebApp - May 4, 2026

Lead Name: Udbhav Bhargava

### Completed:

[Task #1066] Volunteer page dropdown and UI implementation completed, approved, and pushed to test branch  
[Task #1429] Donate icon alignment, tooltip support, translation validation, and UI consistency updates completed  
[Task #1425] Updated “Requester” text to “Creator” and PR raised successfully  
[Task - Unit Testing] Added unit tests for previously merged PR and submitted PR #161  

### In Progress:

[Task #1054] Speech-to-text integration for Create Help Request updated with requested changes and pending review (ETA: Ongoing)  
[Task #391] Google AdSense issue investigation after reverted changes and flickering issue analysis (ETA: Ongoing)  
[Task #1380] BA-related task clarification and additional implementation work in progress (ETA: Ongoing)  
[Task - Notification Settings] Awaiting API/UI clarity from BA and backend team (ETA: Ongoing)  

### Blockers:

Google AdSense changes reverted due to flickering issues  
(Resolution: Investigate root cause and re-implement stable fix)

Notification settings task lacks API and UI clarity  
(Resolution: Coordinate with BA/product team for requirements and API availability)

Code coverage warning encountered during PR merge  
(Resolution: Team to validate whether issue impacts merge process)

### Action Items:

Developers - Continue updating PRs against test branch and coordinate before merge  
Rashmi / Team - Clarify BA-related tasks and provide API/UI direction where required  
Contributors - Pick available open issues and collaborate where tasks overlap  
New Contributors - Self-assign issues after onboarding completion and coordinate with task owners  
Team - Review pending PRs and validate unit test additions before merge


---


<a id="2026-04-27"></a>
## 2026-04-27 — Weekly Meeting Minutes

---
Meeting Minutes - WebApp - April 27, 2026

Lead Name: Udbhav Bhargava

### **Completed:**

[Task - Volunteer Integration] Updates completed, PR raised and merged  
[Task #1429] UI update for donate icon (text removed, icon retained) – implementation completed, pending final review  

### **In Progress:**

[Task #1349] Status and priority color coding + capitalization fixes aligned with translation keys (ETA: Ongoing)  
[Task #1150] News page translations and layout fixes (ETA: Ongoing)  
[Task #1339] Homepage “Google Touch / Human Touch” updates completed, awaiting PR review (ETA: Pending review)  
[Task #1384] Newly assigned issue under review; work to begin next week (ETA: Next week)  
[Task - French Translation] Post-login translation tested; pre-login validation pending (ETA: Ongoing)  
[Task #1429] Final UI consistency adjustments for donate icon hover/interaction (ETA: Ongoing)  

### **Blockers:**

Incomplete translations on News page (pre-login language handling inconsistency)  
(Resolution: Validate using browser language settings and complete missing translations)

Dependency on backend API clarity for upcoming work  
(Resolution: Sync with backend team in upcoming scrum; list required APIs beforehand)

Limited progress on password inspect issue due to contributor availability  
(Resolution: Assign additional contributor for support)

### **Action Items:**

Developers - Ensure translation keys follow consistent capitalization and reuse existing keys  
Team - Validate translations across all supported languages including pre-login scenarios  
Backend Coordination - Share required API list before Wednesday scrum call  
Translation Team - Complete missing language coverage and verify across pages

---


<a id="2026-04-20"></a>
## 2026-04-20 — Weekly Meeting Minutes

---
# Minutes of Meeting (MoM)

**Date:** April 20, 2026  
**Attendees:** Engineering Team (Frontend, Backend, Microservices, PMs)

---

## Key Discussion Points

### Login and Profile Integration
- API will be triggered immediately upon user login to fetch profile and identity data.
- System should support external identity providers such as Facebook.
- A database field is required to identify the authentication provider.
- Implementation team to ensure data consistency across systems.

---

### Profile Data Requirements
- Mandatory fields before creating any request:
  - First Name
  - Last Name
  - Email
  - Phone Number
  - Country
- Country dropdown needs to be enabled and expanded.
- Phone number to be made mandatory.

---

### API and Microservices Dependencies
- Current setup uses GET and POST APIs but lacks microservice consistency.
- Required APIs:
  - GET API to fetch uploaded documents
  - PUT API to update documents
- Missing APIs are blocking progress and need escalation.
- Business Analysts to coordinate and resolve API gaps.

---

### Document Upload and Management
- Current issue: Documents uploaded during onboarding cannot be modified later.
- Required enhancements:
  - Display previously uploaded document with view or download option
  - Allow uploading a new document
  - Retain old document until new document is verified
  - Replace old document only after validation

---

### Validation and Verification Flow
- Manual verification required for document updates.
- New document to be stored alongside the old document temporarily.
- Old document replaced only after successful verification.
- Success message to inform user that the new document will replace the old one after verification.

---

### Future Enhancements (Post MVP 1.2)
- Track document expiration date in the database.
- Notify users before document expiry.
- Add UI prompts for expiring documents.
- These are low priority and not part of MVP 1.2.

---

### UI Updates
- Identity Document Page should:
  - Display existing document details
  - Allow document download or viewing
  - Provide option to upload a replacement document
- UI changes required for clarity and usability.

---

### Volunteer Dashboard Enhancements
- Add a new tab: Volunteers
- Purpose:
  - Display users pending verification or promotion
  - Show cases where document updates require review
- Admin flow:
  - Review old and new documents
  - Approve replacement after validation

---

### File Storage and System Design
- All documents to be stored in AWS S3.
- Retrieval through APIs similar to profile picture flow.
- Reuse existing file upload logic for document uploads.
- Support multiple file uploads where required.

---

### Implementation Approach
- Follow existing patterns such as profile picture upload.
- Reuse logic across modules for efficiency.
- Standardize file upload and retrieval across all use cases.

---

## Action Items

| Owner | Task |
|------|------|
| Rashmi | Track UI changes and missing APIs; coordinate with teams |
| Virat Sharma | Update requirement document with document handling flow |
| P. Krishna | Ensure Business Analysts respond to blockers |
| Pavithra Mohankumar | Follow up on API and microservice gaps |
| Soraj Alluri and Team | Implement file upload, storage, and retrieval via S3 |
| BA Team | Coordinate implementation across file-related use cases |
| Development Team | Ensure consistency in authentication and data handling |

---

## Risks and Blockers
- Missing APIs from microservices team
- Delayed responses from API owners
- Inconsistent implementation across modules

---

Advanced features such as notifications and expiry tracking will be handled in future releases.

---

<a id="2026-04-13"></a>
## 2026-04-13 — Weekly Meeting Minutes

---
Meeting Minutes - WebApp - April 13, 2026

Lead Name: Amaldev Kuttappan

Completed:

[Task #1340] Critical issue resolved and merged  
[Task #1150] News page translations completed  
[Task #1341] Profile translations completed  

In Progress:

[Task #918] Accessibility improvements (ETA: Ongoing)  
[Task #1379] Translation validation for priority/status fields across pages (ETA: Ongoing)  
[Task - Profile Preferences] Frontend work mostly done; awaiting API integration (ETA: Ongoing)  
[Task #1323] Google Ads spacing issue being worked on by multiple contributors (ETA: Ongoing)  
[Task - Translations] Multi-language validation and fixes across pages (ETA: Ongoing)  
[Task - PR Updates] Multiple PRs raised and awaiting merge/validation  

Blockers:

Profile preferences dependent on backend APIs (email/phone verification, timezone sync)  
(Resolution: Proceed with frontend where possible; wait for API readiness)

Unclear or outdated task descriptions (e.g., MVP tasks, older issues)  
(Resolution: Contributors to connect with PM/BA and clarify scope before proceeding)

Branch confusion (dev vs test branch workflow)  
(Resolution: Use test branch for PRs; dev branch not actively maintained)

Action Items:

Developers - Comment on issues before starting and coordinate with existing contributors  
Astha - Continue work on accessibility task (#918)  
Team - Validate translations for priority/status fields across all languages  
Dev Team - Raise PRs against test branch and merge without waiting for formal reviews unless issues arise  
Contributors - Check Kanban board and MVP table for available/unassigned tasks  
New Contributors - Review existing tasks, coordinate with owners, and pick available issues

---

<a id="2026-04-06"></a>
## 2026-04-06 — Weekly Meeting Minutes

---
# Meeting Minutes - WebApp - April 6, 2026

**Lead Name:** Udbhav Bhargava

---

## Completed

- [Task #1342] Request page enhancements including textbox and “find by name” feature implemented, tested, and PR raised  
- [Task - Executive Profile] Profile creation and translation added; deployed to production (partial translations completed)  

---

## In Progress

- [Task #1380] Organization detail page and help text creation (ETA: Ongoing)  
- [Task #918] Accessibility improvements for website (ETA: Ongoing)  
- [Task #1379] Spring translation integration with i18n (ETA: Ongoing)  
- [Task - Dynamic Fields Integration] Backend API adjustments and frontend handling in progress (ETA: Ongoing)  
- [Task - Translations] Multi-language validation across 12 languages for profile and news pages (ETA: Ongoing)  
- [Task - Chinese Translation] News page translation nearing completion (ETA: Today)  

---

## Blockers

- Dynamic fields dependent on API updates  
  - **Resolution:** Await API changes; continue frontend prep in parallel  

- Unclear ownership on some issues (e.g., accessibility task #918)  
  - **Resolution:** Contributors to comment on issue and self-identify ownership  

- Validation messaging inconsistency across UI  
  - **Resolution:** Standardize minimal error messaging and avoid excessive display on UI  

---

## Action Items

- **Translation Team:** Complete remaining language coverage and ensure consistency across pages  
- **Dev Team:** Align validation messaging approach and avoid overloading UI with errors  
- **Rashmi / PM Team:** Share available MVP tasks and assign contributors where needed  
- **New Contributors:** Comment on issues before starting and coordinate via Slack/PM 
---

<a id="2026-03-30"></a>
## 2026-03-30 — Weekly Meeting Minutes

---

**Meeting Minutes - WebApp - March 30, 2026**

**Lead Name:** Udbhav Bhargava

**Completed:**
- [Task #302] Self-assignment onboarding completed by new contributor  
- [Task - Translation Setup] Hardcoded text replaced with translation keys and merged into test branch  

**In Progress:**
- [Task #1341] Profile-related updates in progress (Owner: VenkataSai) (ETA: Tomorrow)  
- [Task - Unit Testing] Onboarding API unit test cases in progress (ETA: End of day / Tomorrow)  
- [Task - Translations] Multi-language translation work across news and other pages (ETA: Ongoing)  
- [Task - Namespace Setup] Translation namespace creation for structured language support (ETA: Ongoing)  
- [Task #1323] Google Ads spacing issue affecting login/signup pages (ETA: Ongoing)  
- [Task #1150] Bengali and Chinese translations in progress (ETA: Ongoing)  

**Blockers:**
- Password visibility issue in login/signup forms identified (security concern)  
  (Resolution: To be raised as a formal issue and assigned for fix)  

- Task assignment overlap on Google Ads issue (#1323)  
  (Resolution: Contributors advised to coordinate and pick alternative tasks)  

**Action Items:**
- Developers → Pick open issues (#54 Login Page, #1342 Request Details Page) and update progress on Slack  
- VenkataSai → Complete Task #1341 by tomorrow  
- Aastha → Raise issue for login/signup security vulnerability  
- Translation Team → Set up namespace and standardize English keys for all languages  
- Rashmi / Team → Share task sheet links and ensure visibility across groups  
- New Contributors → Review codebase, work on test branch, and self-assign tasks  
---

<a id="2026-03-23"></a>
## 2026-03-23 — Weekly Meeting Minutes
---
**Meeting Minutes - WebApp - March 23, 2026**

**Lead Name:** Amaldev Nellayil  

---

**Completed:**  
- [Task #302] Beginner onboarding guidance provided to new contributors
- [Task #1203] Items 1,2,4 are fixed. And for item 3 there is separate task #1295

---

**In Progress:**  
- [Task #1295] Skills translation using i18n across Profile & Wizard (ETA: Ongoing) 
- [Task #1175] Waiting on Spaitial API team for updated API (ETA: Ongoing) 
- [Task #1278] Ads conditional rendering for login/signup pages (ETA: This week)  
- [Task #1150] News page layout modifications (ETA: Ongoing)  
- Homepage collaborator section development & translation (ETA: Ongoing)  
- [Task #1054] currently work on voice integration for create help request (Soham Moghe) (ETA: March 26th)  
- [Task #1323] New issue picked by contributor - pending scope clarification (ETA: TBD)  

---

**Blockers:**  
- Task #1322
  Kritthika received an error on collaborators page - Tagging Rashmi on the issue to find resolution - will update by next meeting

- Task ownership confusion due to multiple assignees  
  (Resolution: PMTeam to enforce commenting + scope definition by this week)  

---

**Action Items:**  

- VenkataSai - Complete ads conditional rendering logic by this week  
- ArchiAgrawal - Raise corrected PR from test branch by next update  
- DevTeam - Replace local storage with API for skills integration by upcoming sprint  
- PMTeam - Enforce issue ownership (comment + scope before work) immediately  
- NewContributors - Complete Task #302 and begin task assignment  
---

<a id="2026-03-16"></a>
## 2026-03-16 — Weekly Meeting Minutes

---
# WebApp Team Meeting – Minutes of Meeting (MoM)

**Date:** March 16, 2026  
**Facilitator:** Amaldev Nellayil  

---

## Agenda
1. Task progress updates
2. Volunteer Wizard updates
3. Layout / Ads spacing issue discussion
4. Developer onboarding
5. PM onboarding
6. Developer activity validation

---

## Task Updates

### Volunteer Wizard – Skills Section
**Demo:** Soham Moghe

**Updates**
- Skills section updated using the latest `test` branch implementation.
- Main categories now appear first.
- Nested categories expand dynamically.
- Only leaf-level categories can be selected.
- Multiple nested category levels supported.

**Pending**
- Layout currently consumes large vertical space.
- UI improvements required for usability.
- Further testing required.

---

### Wizard Issue Closure

The earlier **Volunteer Wizard issue** was closed with the following updates:

| Item | Status |
|-----|-----|
| Wizard header "Become a Volunteer" | Fixed |
| Next button disabled until skill selection | Fixed |
| Delete option removed for first availability row | Fixed |
| Skills translation labels | Moved to Issue #1295 |

Issue **#1295** will address translation of skill category labels using the `useTranslation` hook for all **12 supported languages**.

---

### Issue #1278 – Layout / Ads Spacing
**Owner:** Venkata Sai Aditya

**Observation**
- Layout renders left and right advertisement panels even on short pages (Login / Signup).
- This causes empty vertical space.

**Current Work**
- Investigating conditional rendering of ad panels.
- Reviewing layout-level restrictions for pages where ads should not appear.

---

### Issue Coordination
Developers working on overlapping tasks were advised to coordinate with contributors where PRs have already been merged to avoid duplication of work.

---

## Developer Onboarding

### New Volunteer

A new volunteer joined the meeting and required clarification regarding:

- GitHub repository access
- locating the project tracker
- how to start contributing
- timesheet process

**Guidance Provided**
- Complete **Issue #302** (beginner task).
- Use the project tracker to self-assign open tasks.
- Join Slack channels for communication.
- Submit weekly timesheets through HR form.

---

## PM Onboarding

A new PM joined the WebApp team.

**Overview Provided**
- Tracking tasks in the project tracker
- Facilitating weekly WebApp meetings
- Preparing and publishing MoM
- Reporting updates to Lead PM
- Coordinating developer queries and blockers

---

## Communication Update

- WhatsApp developer group has reached its capacity.
- Team communication is gradually transitioning to **Slack**.
- Important updates will be mirrored across platforms during the transition.

---

## Key Observations

- Meeting attendance was lower than usual due to prior scheduling conflicts.
- Some contributors complete tasks without updating issues, which affects tracking.
- Process improvements are being introduced to improve developer activity tracking and issue ownership.

---

## Next Steps

- Continue improvements for the Volunteer Wizard skills section.
- Resolve layout spacing issue related to ad panels.
- Monitor responses from developers tagged for task updates.
- Complete onboarding of new contributors and PM.


---

<a id="2026-03-09"></a>
## 2026-03-09 — Weekly Meeting Minutes

---

## Attendees
Amal Kuttappan, Neha Shashikumar, Ritish Dahivalkar, Rudra Sai Nag Aleti, Venkata Sai Aditya Nischal Dasari, Isha Kikani, Meghana Bonthu, Meghana Koramutla Ramesh, Preyashi Kothwala, Priyanka Wani, Rashmi Bilaskar, Rashmi Purandare, Rupa Sree Guttikonda

---

## Agenda
- Task updates across dashboard, profile, translations, and help request features
- PR status and branch handling guidance
- Review of API-related blockers
- New volunteer onboarding and task allocation
- Follow-up on standardized error messaging

---

## Key Discussions

### 1) Console Log Cleanup & Dashboard Fixes
- **Priyanka** worked on **Issue 918** to remove console logs.
- She implemented a dev-only logger and raised a PR.
- Based on feedback, the next step is to update build configuration so console statements are automatically dropped in production.

- Additional dashboard-related fixes were discussed:
  - Entire beneficiary request row should be clickable, not just the request ID
  - Managed status edit visibility needs correction
- These changes are being handled under dashboard-related work.

**Action:**
- Update build configuration for production-safe console removal.
- Continue dashboard UX fixes for clickability and managed status behavior.

---

### 2) Profile Skills Translation & Display
- Work on **Issue 1295** is in progress.
- Translation for profile skills formatting was completed and a PR was raised.
- Feedback was incorporated.
- A concern was noted that the profile skills tab is still pulling older API data, which does not match the newer Create Help Request flow.
- Current focus should remain on **display behavior** rather than save functionality, since the supporting API is not yet available.

**Decision:**
- Continue improving how skills are displayed in profile.
- Defer full save/edit behavior until updated volunteer API support is available.

---

### 3) Breadcrumbs Feature
- **Rudra Sai** is working on **Issue 1268** for breadcrumbs.
- Breadcrumbs were implemented based on task requirements.
- Test cases were added to maintain coverage.
- Feedback identified alignment problems caused by left-margin spacing and some UI overlap issues in the volunteer wizard and dashboard.

**Action:**
- Refine breadcrumb alignment and resolve related UI spacing issues this week.

---

### 4) Layout / Ad Spacing Impact on Login and Signup
- **Venkata Sai Aditya** worked on **Issue 1278** related to unnecessary space between the navigation bar and login section.
- Temporary fix was implemented and merged.
- Root cause appears to be ad containers affecting responsive layout on pages with limited vertical space.
- Ads are currently disabled on local/test in some cases, but production layout still needs a long-term solution.

**Observation:**
- The current fix addresses the symptom temporarily.
- A separate task will be needed to properly handle ad-driven layout distortion across pages.

---

### 5) In the News Page Translation
- Translation work for the **In the News** page in Spanish was completed.
- A PR was raised, though some checks were failing.
- Task is otherwise complete pending PR validation.

---

### 6) Issue 1224 and Related Request Details Work
Updates on Issue 1224 and associated items:

- A contributor completed comments and search tab updates and is preparing to take a new task.
- **Rupa Sree Guttikonda** re-implemented delete request functionality and raised a PR.
- Guidance was given to raise PRs against **Test branch**, not Main branch, since Main is treated as the release branch.
- **Vaishnavi** completed the first part of **Task 1233**, covering translations for subcategories in the Help Request form, and will continue the second part.

**Decision:**
- Contributors should continue branching from and raising PRs to **Test branch** for active development.

---

### 7) Issue 1203 Completion
- **Sathiyashivani** completed **Issue 1203**, related to delete row functionality.
- Task was completed shortly before the meeting.

---

### 8) Help Request Additional Fields & API Blockers
- A failed Create Help Request test was discussed where the form failed without a clear reason shown to the user.
- The issue is tied to backend limitations.
- Current API supports only the basic fields implemented earlier.
- Newly added additional fields are not yet supported by API/database layers.

**Observation:**
- Frontend behavior is partially implemented, but backend support is incomplete.
- This is causing failed submissions without sufficiently clear user feedback.

---

### 9) Error Messages Standardization
- The team discussed the need for clear error or warning messages when Help Request creation fails.
- Existing work under **Task 881** covers standardized informational and error messages, including mappings of error codes and translations.
- Most of that work was completed earlier, but any newly introduced error conditions may still need to be added.

**Action:**
- Revisit Task 881 and confirm whether new backend/API failure cases are covered by current standardized error messaging.

---

### 10) New Volunteer Onboarding
- A new volunteer joined and asked about getting started.
- Guidance provided:
  - Complete **Task 302** first
  - Use the project tracker to find open issues
  - Self-assign where slots are available
  - Reach out if task availability is unclear

**Decision:**
- All new volunteers should complete Task 302 before taking regular issues.

---

## Decisions
- Continue profile skills work with focus on display only until volunteer API support is ready.
- Use **Test branch** for active development PRs.
- Treat the current login/signup spacing fix as temporary and create a dedicated follow-up for ad layout behavior.
- Recheck standardized error messaging coverage for new Help Request failure scenarios.
- Require new volunteers to complete **Task 302** before self-assigning other tasks.

---

## Actions
- **Priyanka** to update build config for automatic production console removal.
- **Rudra Sai** to fix breadcrumb alignment and UI overlap issues.
- Team to create a dedicated follow-up task for ad-related layout spacing issues.
- **Rupa** to resubmit PR against Test branch.
- **Vaishnavi** to continue second part of Task 1233.
- Team to review Help Request failure messaging and align with Task 881 coverage.
- New volunteers to complete Task 302 and then use the tracker for task selection.

---

## Next Meeting
Wednesday — Scrum Call

---
<a id="2026-03-02"></a>
## 2026-03-02 — Weekly Meeting Minutes

---

## Attendees
Amal Kuttappan, Lohitha Saripalli, Abdullah Khan, Ritish Dahivalkar, Anusha Jeevan, Archi Agarwal, Jaymin, Krithika Shanmugam, Meghana Bonthu, Priyanka Wani, Rashmi Bilaskar, Rashmi Purandare, Ritika Munibabu, Rupa Sree Guttikonda, Sathiyashivani Sathish, Shridhar Vilas Shinde, Soham Moghe, Srirama Murthy Chellu, Vaishnavi Mallagundla, Venkata Sai Aditya Nischal Dasari, Yashvi Navadia

---

## Key Discussions

### 1) Volunteer Step 3 – Skills & Categories
- Test branch contains latest API updates including 3-level category structure.
- Dev branch outdated and causing inconsistencies.

**Promote to Volunteer Skills Section Page - Soham Moghe walked through line of thought**
- Replacing “Select All” button with selecting main category to auto-select subcategories.
- Need removal option for selective deselection.
- Mandatory selection of at least one subcategory per main category.
- Desktop layout can remain horizontal.
- Mobile layout should support stacked/tree structure due to limited width.

**Decision:**
- Use Test branch codebase.
- Main category checkbox should auto-select subcategories.
- Maintain flexibility for mobile layout adaptation.

---

### 2) Category APIs & Metadata

- Latest JSON link for health categories and metadata shared by Rashmi.
- Some APIs not functioning properly.
- Mocking or temporary storage being used in some areas.
- Labels and fields to be dynamically rendered.
- English key strings to be finalized first before translations.

**Action:**
- Continue rendering labels dynamically.
- Add translation keys (English first).
- Use latest API metadata from Test branch.

---

### 3) Issue 1224 – Request Details & Comment Enhancements

Work completed or in progress:
- Delete confirmation modal added (with reason input).
- Change Volunteer dialog implementation.
- Comment tab enhancements (dynamic height adjustments).
- UI restoration required after accidental element removal.
- White space issue identified in Comment tab and Login page.

**Decision:**
- Raise separate PRs for each incremental change.
- Avoid assigning multiple major tasks simultaneously.
- Resolve merge conflicts carefully, create new branch if necessary.

---

### 4) Breadcrumbs & Profile Skills Section

- New issue created for implementing breadcrumbs for navigation.
- Only one developer assigned initially.
- Encouraged collaboration due to overlap with Profile → Skills tab.
- Volunteers allowed to create related issues under proper category.

**Action:**
- Developers may collaborate by self-assigning.
- Create separate issue if working on closely related UI area.

---

### 5) New Volunteer Onboarding

Multiple new volunteers joined:
- Completed Task 302 (Beginner Task).
- Awaiting GitHub access.
- Advised to:
  - Use Project Tracker board.
  - Self-assign tasks from To-Do or In-Progress (where slots available).
  - Message lead if task capacity is full.

Reminder:
- Format display names as “FirstName LastName” in calls and chats.

---

### 6) Additional Task Updates

- Issue 918 – Removing console logs (in progress).
- Issue 1203 – UI fix for availability delete button completed.
- Issue 1223 – Create Help Request (in progress).
- Issue 1233 – Additional Create Help Request updates started.
- Voice Recording (1054) partially complete, pending Google Speech API renewal.
- In the News translation work ongoing.
- Zoom integration issue under review due to unclear ownership.

---

## Observations

- Several tasks blocked due to API limitations.
- Some issues fully assigned limiting new contributors.
- Test branch now primary reference branch.
- Need better coordination before self-assigning multiple issues.

---

## Decisions

- Standardize work on Test branch.
- Raise separate PRs for every change.
- Encourage collaboration for complex UI sections.
- Use mock APIs where backend unavailable.
- Prioritize cleanup issues before taking new feature tasks.

---

## Actions

- Volunteers to pull latest Test branch before continuing work.
- Developers to finalize dynamic label rendering and translation keys.
- Restore UI components removed during delete modal integration.
- Renew Google Speech API subscription for voice recording feature.
- Leads to monitor task assignment capacity.
- New joiners to complete Task 302 before self-assigning.

---

<a id="2026-02-23"></a>
## 2026-02-23 — Weekly Meeting Minutes

---

## Agenda
- Status of release roadmap (0.9 Release)
- In the News page updates
- Search functionality and API dependencies
- Help Request feature progress
- Task updates and PR status
- New volunteer onboarding and task allocation

---

## Key Discussions

### 1) Search Functionality & UI Updates
- Search bar sizing adjustments completed.
- Search behavior should mimic Google-style UX where applicable.
- Search currently requires API support from backend.
- Login-based search functionality not part of current production release.
- UI updates made including navbar icon removals.
- Labels added to specific sections.

**Observation**
- Search functionality will be deferred due to backend API limitations.
- Release will proceed without login-based search.

---

### 2) Help Request Feature (Create / Display / Edit)
- Additional fields need to be displayed in Help Request.
- Work delayed due to backend API not functioning.
- Plan to create mock API temporarily to unblock frontend work.
- Category APIs exist but not functioning properly.
- Some APIs from Jai may be reusable.
- Delete functionality for Issue 1224 currently being integrated.
- UI integration with delete logic ongoing.

---

### 3) In the News Page
- Styling inconsistencies identified in footer lines compared to other pages.
- UI should match formatting of “Our Mission” page.
- Minor design alignment required before release.
- In the News page targeted for 0.9 release.

---

### 4) 0.9 Status

- In the news page to be released next
- Search functionality pending - waiting on login side to be released
- Ads, our top priority has been added to the site
  

---
<a id="2026-02-09"></a>
## 2026-02-09 — Weekly Meeting Minutes

---
**Facilitator:** Amaldev Kuttappan, Ritish Dahivalkar, Abdullah Khan
## Attendees
Preyashi Kothwala, Priyanka, Archi, Chanukya Bharat, Anu, Piyush Japtag, Jaymin Shah, Rashmi, Priya Medankar, Poulomi Dey, Vaishnavi, Meghna

---

## Agenda
- New team member onboarding and introductions
- Status updates on assigned tasks
- Progress on **Master Table MVP 1.0**–related work
- Identify collaboration needs and coordination gaps

---

## Key Discussions

### 1) Team Onboarding & New Members
- **Priyanka**, **Archi**, and **Chanukya Bharat** officially joined the team.
- Initial onboarding completed and task allocations discussed.

**Observation**
- New members may require continued guidance on task scope and ownership.

---

### 2) Task Status Updates

- **Piyush Japtag**
  - Continuing work on **Task 65**
  - Discussion completed and work is progressing

- **Anu**
  - Assigned **Task 302**
  - Work scheduled to begin this week

- **Jaymin Shah**
  - Actively working on **Task 302**
  - Signed **Issue 186**
  - Progressing on the **dashboard page**

- **Rashmi & Jaymin Shah**
  - Planned collaboration on **Master Table MVP task**

- **Priya Medankar**
  - Completed first task
  - Currently working on **Task 1161**

- **Poulomi Dey**
  - Working on **LinkedIn link integration issue**

- **Vaishnavi**
  - Completed **header page**
  - Working on **translation page** for **Task 1217**

- **Meghna**
  - Needs coordination and clarification regarding previous assignment

---

## Decisions
- Continue progressing on assigned tasks within **Master Table MVP 1.0 scope**
- Encourage collaboration where task ownership overlaps

---

## Actions
- **Anu** to begin work on Task 302 this week
- **Rashmi & Jaymin Shah** to align on Master Table MVP task ownership
- **Meghna** to sync with leads for clarity on previous assignment and next steps
- Team to support new members with task context and requirements as needed

---

<a id="2026-02-02"></a>
## 2026-02-02 — Weekly Meeting Minutes

---

### Agenda
- Status updates on **Master Table (MVP 1.0)** tasks
- Progress on **Ads integration** across pages
- Updates on **News page**
- New volunteer onboarding and task assignment support
- Identify areas needing clearer requirements / descriptions

---

### Key Discussions

#### 1) Ads Integration — Status & Page Coverage
- Ads integration is being added across key pages, especially:
  - **Homepage** (left and right side placements)
  - **Contact Us**
  - **News**
- A concern was noted that some ad placements may not be appearing correctly on **mobile** yet.
- Team discussed continuing to review live behavior and decide which placements to keep based on feedback.

**Decision:**
- Continue implementing ads on the priority pages and review mobile compatibility.
- Gather feedback from live tests before finalizing ad placement patterns.

---

#### 2) News Page — Progress & Blockers
- News page work is in progress.
- A blocker was mentioned and may require support/clarification to proceed.
- The team noted potential need to provide input/assistance so the work can move forward.

**Action:**
- Identify the exact News page issue/blocker and document it clearly (what is broken, expected behavior, screenshots if possible).

---

#### 3) Master Table Updates & Ownership Checks
- Facilitator requested quick updates specifically tied to **Master Table MVP 1.0** work.
- Some contributors reported uncertainty due to lack of clear requirements or missing issue descriptions.
- It was highlighted that a few tasks still lack sufficient description, making it hard for engineers to proceed.

**Decision:**
- Issues missing clear requirements/descriptions must be updated with minimal requirement notes before assigning more engineers.

---

#### 4) New Volunteer Onboarding & Access
- New members reported they are still:
  - setting up local environment
  - completing onboarding tasks (**#302)
  - waiting for access/confirmation before taking a task
- Some volunteers have reached out to leads and are awaiting assignment direction.

**Action:**
- Volunteers should complete onboarding + environment setup first.
- Once ready, they should select tasks only from **Master Table MVP 1.0** scope (not random/old issues).

---

#### 5) Task Suggestions / Where Manpower Can Help
- Dashboard-related work was referenced again:
  - **Column order updates** (as discussed in prior meetings)
  - Validate if the order is correct and fix if needed
- Emergency contacts work was mentioned with possible backend dependency / unclear requirements.
- Request Details was discussed:
  - If user clicks a request row, details should show in request details view
  - This depends heavily on data availability from backend/APIs

**Observation:**
- Several tasks are blocked or slowed due to unclear requirements or backend data/API availability.

---

#### 6) Branching, Merge, and Release Notes
- A reminder was made that work may be completed in branches first.
- Merge into main branch will be aligned with release timing.


---
<a id="2026-01-26"></a>
## 2026-01-26 — Weekly Meeting Minutes

**Facilitator:** Amaldev Kuttappan  
**Attendees:** WebApp PMs, BAs, UI Engineers, Backend/API team members

---

### Agenda
- Updates on **Create Help Request** dynamic category implementation
- Progress and blockers on **Emergency Contacts**
- Pending work on **Dashboard column order**
- New volunteer onboarding and task-picking guidance
- Role clarity: **Product Manager vs Project Manager vs BA**

---

### Key Discussions

#### 1) Create Help Request — Dynamic Category Fields
- Discussed that multiple categories (Health, Housing, Education, Elderly, etc.) require a **dynamic form** driven by metadata.
- Approach is to render fields based on category configuration (e.g., checkbox, radio, integer, text), instead of creating separate pages per category.
- Complexity noted: some categories may have incomplete metadata, requiring validation and fallback handling.
- A potential plan was raised to create a separate coordination task to assign contributors across categories.

**Decision:**
- Proceed with **single reusable dynamic form component** for all categories.
- A coordination issue will be created to organize category-level contributions.

---

#### 2) Housing Category — Requirement / Metadata Clarification
- Housing category implementation depends on understanding field metadata and mappings.
- Indicated partial category samples were shared, but full clarity is still needed.
- It was clarified that new web pages are not required for each category; updates should occur in the dynamic framework.

**Action:**
- Share complete Housing category metadata samples and confirm expected field types and behavior.

---

#### 3) Conditional Fields — Personal vs Other
- A conditional requirement was discussed: if request is **for “Other”**, additional fields should appear.
- This is not a separate dialog-based flow, but rather **dynamic conditional rendering** within the form.

**Decision:**
- Implement conditional rendering inside the same dynamic component to avoid duplicating UI flows.

---

#### 4) Emergency Contacts — Current Progress & API Blockers
- Shared progress on Emergency Contacts, using a **temporary/mocked API** to fetch location-based emergency numbers.
- Current prototype detects location (example shown: Tennessee) and fetches emergency contacts, but this is not yet integrated into Saayam’s real APIs.
- A key gap was identified:
  - During **Create Help Request**, the system is not saving IP/location context.
  - Therefore, when opening emergency contacts from a request context, location-based mapping is not consistent.
- Working on implementing the same mock API behavior inside Saayam, but is blocked due to cloud access issues.
- Testing support mentioned and a fallback plan to keep UI ready while real API stabilizes.

**Decision:**
- Keep Emergency Contacts UI ready with mock APIs until real APIs are available.
- Evaluate whether location should be derived from:
  - user profile address OR
  - request creation context (IP / stored location)

---

#### 5) Dashboard — Column Order Still Pending
- It was reiterated that the dashboard column order should match the agreed sequence:
  - Request ID → Subject → Updated Date → Created Date → remaining columns
- This was previously discussed (Nov/Dec) and is still not implemented.

**Action:**
- Identify the current owner and track completion of dashboard column order update.

---

#### 6) New Volunteer Onboarding Confusion
- New volunteers expressed confusion about:
  - which tasks to pick
  - how to access the board
  - onboarding items  (#302)
  - how teams are organized in the Master Table
- Volunteers were guided to:
  - complete onboarding tasks first
  - then select a feature/module from the **1.0 MVP Master Table**
  - join teams (Homepage, Admin Portal, etc.) based on the master matrix

**Decision:**
- Volunteers should not wait for assignment; once access is available, they should self-assign from the board or align through the master table teams.

---

#### 7) Role Clarity — Product Manager vs Project Manager vs BA
- A recurring confusion was raised regarding whom to contact for clarity:
  - Volunteers expected “PM” to mean “manager/hiring manager” based on industry context.
- Clarification provided:
  - **Product Manager:** defines feature scope and expected behavior
  - **Business Analyst:** documents requirements/data/flow
  - **Project Manager:** tracks execution, owners, blockers, ETAs and coordination

**Decision:**
- Volunteers can continue development tasks once scoped, but requirement clarity must come from Product/BA when needed.

---

### Action Items

| Action Item | Owner |
|---|---|
| Create coordination issue for category-level dynamic form implementation | WebApp PMs |
| Share complete category metadata samples (especially Housing) | BA |
| Implement conditional rendering for “Personal vs Other” selection | UI Engineer |
| Resolve cloud access blockers to implement API in Saayam | |
| Decide and document location strategy for Emergency Contacts (profile vs request context) | Product + Backend + PM |
| Assign owner and implement Dashboard column ordering | UI Engineer / PM |
| Post onboarding + task selection guidance for new volunteers (board + master table) | WebApp PMs |
| Share short role clarification note (Product vs Project vs BA) | WebApp Leads |


---
<a id="2026-01-19"></a>
## 2026-01-19 — Weekly Meeting Minutes
**Facilitator:** Amal Kuttappan  
**Attendees:** Amal Kuttappan, Rashmi Bilaskar, Bhargav Mylavarapu, Riti Kale, Poulomi Dey, Sathiyashivani Sathish, Kritthika Shanmugam 

## Minutes of Meeting (MoM) — WebApp Team


**Facilitator:** Amaldev Kuttappan  
**Attendees:** WebApp PMs, BAs, UI Engineers, Backend/API team members

---

### Agenda
- Review of **Master Table ETAs**
- Clarification on **old vs current issues**
- Dependency between **Product → BA → Engineering**
- Guidance for new volunteers selecting tasks
- Status checks on key WebApp issues

---

### Key Discussions

#### 1) Missing ETAs in Master Table
- It was discussed that several rows in the **1.0 Master Table** still do not have ETAs.
- Executive-level expectation is that **all MVP 1.0 tabs must have ETAs**, even if tentative.
- Some pages may not realistically complete by the targeted MVP date due to dependencies, but ETAs are still required for visibility.
- As of the time of meeting, 12 WebApp-related rows in the master table are not marked as completed and do not have ETAs

**Decision:**
- PMs owning rows without ETAs will be contacted directly to update ETAs.
- ETAs can be tentative and updated later once dependencies are clearer.

---

#### 2) Dependency: Requirements before Development
- Developers raised concern that they cannot proceed without clarity on **what exactly needs to be developed**.
- Example discussed:
  - BA Issue **#42** — developers need clear requirements before implementation.
- Product Managers must clearly define scope before engineers can estimate or commit timelines.

**Key understanding:**
- Developers cannot determine ETAs without finalized requirements.
- Product Managers must clarify:
  - Page purpose
  - Required fields
  - Data dependencies
  - Expected behavior

---

#### 3) Old Issues vs Current MVP Issues
- It was observed that **new volunteers are assigning themselves to older issues** such as:
  - #66
  - #193
- These are legacy or outdated issues and **not part of current MVP scope**.
- Current MVP-related issues are newer (e.g., #1168 and similar).

**Decision:**
- Old and irrelevant issues should be reviewed and closed.
- Volunteers should focus only on issues linked to the **1.0 MVP pages**.

---

#### 4) New Volunteer Confusion
- Several new volunteers reported confusion regarding:
  - Which tasks are active
  - Which issues to pick
  - Where to see MVP-related work
- Some volunteers were unable to self-assign due to access or visibility limitations.

**Action:**
- PMs to guide new volunteers toward:
  - Master Table pages
  - Active MVP issues only
- Messaging to be shared in the group clarifying which issue numbers are valid for MVP.

---

#### 5) Backend & API Dependencies
- UI engineers highlighted that work is blocked until APIs are integrated.
- Backend team indicated APIs may be complete but pending final push.
- UI engineers can start only limited work until real data contracts are confirmed.

**Observation:**
- Many WebApp issues lack a clearly assigned backend point of contact.
- This creates uncertainty in estimating timelines.

---

#### 6) BA Involvement Required
- Several issues lack BA-level clarification.
- Without BA input, teams are unclear on:
  - What data is required
  - What fields should appear on pages
  - Expected workflows (e.g., notifications, settings)

**Decision:**
- PMs to collaborate with Product Managers and BAs to create **requirement documents** in the `prod` repo.
- Requirement docs must be hyperlinked to corresponding BA and WebApp issues.

---

### Action Items

| Action Item | Owner |
|---|---|
| Identify and follow up with PMs whose master table rows lack ETAs | WebApp PMs |
| Product Managers to clarify requirements for active MVP issues | Product Managers |
| Create lightweight requirement docs and link them to BA/WebApp issues | PMs |
| Review and close outdated issues (#66, #193, etc.) | PMs / Leads |
| Share guidance message to group on selecting only current MVP issues | WebApp PM |
| Identify backend point of contact for API-dependent issues | PMs |
| Update master table with confirmed owners and tentative ETAs | All PMs |


---
<a id="2026-01-12"></a>
## 2026-01-12 — Weekly Meeting Minutes
**Facilitator:** Amal Kuttappan  
**Attendees:** Amal Kuttappan, Rashmi Bilaskar, L Anu, Piyush Jagtap, Bhargav Mylavarapu, Neha Shashikumar  

---

- Status and blockers for **Create Help Request (Housing Support)**
- Guidance for new volunteers on **how to find issues and start work**
- Manpower gaps across WebApp pages (per master table)

---

### Key Updates

#### 1) Create Help Request — Housing Support
- Piyush Jagtap working on Housing Support Create Help Request reported being blocked due to:
  - No UI wireframe / UX guidance available yet
  - Dependencies on dynamic metadata/API to render fields
- Suggestion shared:
  - Proceed with a basic **2×2 UI layout** that can be dynamically rendered from API metadata.
  - Request team/shared docs were referenced as the source for expected data structure.
- Action agreed:
  - To share available category data sample / mapping for Housing Support to help start UI implementation.

#### 2) New Volunteer Onboarding — Where to find tasks/issues
- New volunteer (Anu) requested guidance on:
  - How to identify tasks, who to collaborate with, and how work is assigned.
- Team explained:
  - Use the **WebApp Kanban board** to search for issues and filter by issue number.
  - Start with “beginner tasks” to set up environment and understand repo flow.
- Noted issue:
  - Some users may see **404/access issues** when opening the board if GitHub access is not yet granted.
  - Access may take **1–2 days** after being added; meanwhile volunteers can read issues and prep.

#### 3) Manpower / Ownership Gaps (Master Table)
- PM noted concern that some pages may not have enough coverage:
  - Some rows appear to have single UX/UI/engineering names.
  - Unclear whether all available UI engineers have added themselves to the table or assigned to pages.
- Agreement:
  - A message will be posted to the group encouraging members to add their names and pick pages needing support.
  - Goal is to ensure each WebApp page has sufficient coverage to progress.

---

### Decisions
- Proceed with Housing Support Create Help Request UI using a **basic dynamic layout approach** while waiting for final UX, based on metadata/API-driven field rendering.
- New volunteers should begin from the Kanban board and beginner tasks; access issues will be handled after GitHub permissions are confirmed.
- A message will be posted to the group encouraging members to add their names and pick pages needing support.



---
<a id="2025-12-15"></a>
## 2025-12-15 — Weekly Meeting Minutes
**Topic: Dashboards, Ads, Navbar, Help Request Creation, Analytics** 


---
### Dashboards
1. Setting the wrong filter combinations the entire data goes missing. Whenever user selects filters the footer should not disappear.
Could write something along the lines of "Based on your filters we are not able to show any data"

2. Cascade the filter categories in the dashboards similar to the cascading shown in the Create help request page. 
Show all the new categories and upto the leaf level sub category

3. In the table, itself, the category shown should be the sub category. If space permits, write the hierarchy of categories in wrapped text form.

4. Currently the number indication on the filters selected is faulty. The number should indicate all selections made by the user. The logic should be reusable for every filter.
- If there is more than 1 filter item, an "All" item should be present in the filters.
- In the "Type" filter, "All" is missing
- In the "Type" filter, number indication is also not functioning properly
- In the "Status" filter, no number indication is shown
- Calamity Status filters to be changed to "Yes" and "No" instead of "Yes" and "None"
- In the "Priority" filter, "All" is missing


### Ads
1. All static pages restricted to the template.
2. The following page shows the template for ads.
https://github.com/saayam-for-all/ux/wiki/0.8-MVP-Mockup-with-Ads-Integration
Since the home page will be the most visited (new users), it needs the most ads.
- There needs to be an ad at the top, below the navbar.
- Add ads on the left and right of the page
- Three ads on the footer area
- Two ads in between the image section (Jnanam Vardhati Sanchayat and Food and Essentials support - Please refer to the link)

### Navbar
1. Reduce the space occupied by navbar items once logged in by introducing a strechbar that  reduces Icons + names to simply icons that shows names when user hovers over it
2. When there is a dropdown - keep it next to the icon itself

### How we Operate Page
1. Change the size of images in this section. 
2. Hyperlink the people in the images to their website.

### Create Help Request Page
1. The look and feel of the icons need to be similar. Buttons are inconsistent currently (The record and file attachment button was pointed out)
2. Need to create one help request in the database and submit it. 

### Analytics
1. Need to find how many people visited some or other pages. This will help in improving ad revenue capture.


### Action Items

| Action Items |
|---|
| Keep table footer visible and show a clear empty-state when filters return zero rows. |
| Implement cascading Category filter with full hierarchy (like Create Help Request). |
| Show the leaf subcategory (and wrapped `Category › Subcategory › Leaf` path) in table cells. |
| Unify filter-badge logic; add "All" and fix counts for all filters (Type/Status/Priority). |
| Change Calamity filter values to Yes/No (remove "None"). |
| Create a shared static-page template with defined ad slots. |
| Add Home page ads: top banner, left/right rails, two mid-page blocks, three in footer. |
| Compact logged-in navbar to icons with hover/focus labels. |
| Keep dropdown menus anchored next to their triggering icons. |
| Normalize and compress images on "How We Operate." |
| Hyperlink people on "How We Operate" to their official pages. |
| Implement Create Help Request end-to-end (FE → Request MS → DB) and return `requestId`. |
| Centralize button/icon styles via a single CSS/tokens system; remove inline styles. |
| Set up Google Analytics read-only access and document the dashboard link. |
| Expose the GA dashboard link on an internal Admin/Insights page. |

---
<a id="2025-12-08"></a>
## 2025-12-08 — Weekly Meeting Minutes
**Topic:** Request Details, Create Help Request, Super Admin Filters, Speech-to-Text, Emergency Contacts  

---

## Decisions
- **Super Admin filters:** Replace current setup where every selected filter category is displayed below the filters, with a numeric badge for selected filters; or as another option try color indication on selected filters.

- **Speech-to-Text:** The voice recording feature should ideally support these use cases: 
1. When user starts the voice recording by clicking on the mic icon. 
2. while voice is being recorded, if we can show some action, that would be great. 
3. Once user stops the recording, we should show options to play back and delete the recording and hide the record button. 
4. user can listen to the recording. If he/she does not like the recording, recording can be deleted. Then, mic icon should be shown for the next attempt. 
5. Based on the recording, we need to detect  and set the language in the language drop down. User can set the language if he/she wants to as well as an alternative. 
6. Transcribe the recording in the same language in which it was recorded..
- **Language:** Use user preference or a limited dropdown of supported locales (avoid wide auto-detect).
- **Categories/metadata:** Category tree can be multi-level; UI must render from metadata (radio/checkbox/list), not hardcoded.

---

## Status Highlights
- **Emergency Contacts (Sujith):** Emergency contact icon updated; needs DB schema + API; exploring IP→locale for localized data.
- **Metadata/Categories (Sai Vamshi):** API responding; item-type exposure still pending.
- **Countries:** “US-only” dropdown applied (Bhargav, Poulomi).
- **Comments Page:** UI blocked pending response in regards to ETA.

---
<a id="2025-12-01"></a>
## 2025-12-01 — Weekly Meeting Minutes
### Topic : Master Table, Performance, RBAC & UI Updates

### Master Table & Governance
- Ensure every row has Tags, Priority, Enhancements**, and an ETA (ASAP).
- Add a floating header in the Master Table for easier scrolling.
- In the Master Table, list names - First + Last only.
- Post updates in all relevant team channels with ETA and Backend service owners.

---

### Performance, Observability & Targets
- Add a simple timestamp and track request timing end-to-end.
- Keep all routes in the route starter file.
- If any page’s front-end request→response takes > 3 seconds, file a bug.
- Identify backend engineers and log issues against the correct owners.
- Availability target discussed: keep the app running continuously; use config reloads so the app **does not restart** for changes.

---

### Access Control (Interim Strategy vs. Final)
- Do not focus on strict Role Based Access now for MVP testing.
- Interim approach (as per Leif): create one role with full privileges.
- Other approach : Use feature flags / Commenting out code

---

### Dropdowns, Enums, Sorting & Localization
- With the new API, fix all dropdowns first; make sure all new enums are represented.
- Role selection lists should be ordered by role capability.  
- If a list has > 2 - 3 items, sort alphabetically (after language localization).
- Filters should be sorted alphabetically.

---

### Beneficiary Dashboard
- Column order updates:
  1. Request ID
  2. Beneficiary ID (not “User ID”)
  3. Subject
  4. Updated Date
  5. Creation Date
- Rename “Other’s Request” → “Others’ Requests.”
- Add a help/tooltip (?) in “Others’ Requests” explaining it lists requests filed for other people.

---

### Create Help Request — Dynamic Form & Category Path
- Render fields dynamically from metadata.
- Show selected category path (e.g., Elderly Support → Medical Help → ...) up to 4 levels.
- Use a free-flow layout (suggested two-column).
- On submit, send all selected values to backend and show a success message with the new Request ID between the buttons and table header.

---

### Communications & Profile Integration
- WhatsApp communication page: add the WhatsApp icon to the profile page, alongside call/video.
- All names shown in lists/tables should be hyperlinks to the user’s **profile (via user ID).

---



---
<a id="2025-11-24"></a>

# Saayam WebApp – Weekly Meeting Minutes (MoM)
**Topic:** Dashboard Updates and Feedback  
**Date:** 24 November 2025  

---

## 1. Team Updates

### **Raj Patel**
- Progressing on **Create Help Request**.

### **Sachin Bhardwaj**
- Dashboard discussion focused on **Infrastructure**.
- Work on **Inner Enums**:
  - Inner tabs  
  - Dashboard filters  
  - API structures

### **Sathiyashinani**
- Assigned new **beginner tasks**.

### **Bhargav**
- Suggested to join any of the below teams:
  - **Create Help Request**
  - **Namespaces**
  - **Translations**

### **Poulomi Dey**
- Working on **Issue #1058** → Request Details Page.

### **Utkarsh**
- Improvements on **Descriptions (Google UPI)**.
- Working on **Language Automation** (auto-detect user language).

### **Krithika Shanmugan**
- New joiner; completing setup and **beginner-level tasks**.

### **Priya Medankar**
- Reviewing and progressing on last week’s assigned task.

---

## 2. Current Tasks (In Progress)

### **Utkaush Kumar**
- Working on **API development**.

### **Rashmi Bilaskar**
- Dashboard UI/functional updates.
- Frontend changes based on feedback.
- Updates on **Create Help Request** page (Submit button improvements).
- Improving **Category Page** (ensuring all fields are included).
- Implementing **proper dashboard filters**.

---

## 3. Discussion Summary

- Basic UI work completed for the **Descriptions** section.
- Added functionality to **record voice** for descriptions.
- Moving toward a more modern UI approach → **icons only (no labels)**.

[↑ Back to top](#top)

---
<a id="2025-11-17"></a>

## 2025-11-17 — Weekly Meeting Minutes
## Topics: Functional Changes in Dashboards, Ad Integration, Memory Usage, and Breadcrumbs 
### Dashboards - General

- Currently the headers for each of the 5 dashboards comes under the “Create Help Request” and “Become a Volunteer” Buttons.

- Move the headers towards the center (Center Aligned) 

- Make the header slightly bigger.

- Make sure the Header is displayed below the buttons and the dashboard selection control/slider.

- The two buttons (Create Help Request” and “Become a Volunteer”) are to be left aligned The dashboard selection control/slider are to be right aligned

- The dashboard selection control/slider and the two buttons (Create Help Request” and “Become a Volunteer”) must be on the same line


- There is a confusion in distinguishing selected tab in a dashboard.

- Each dashboard has tabs (i.e., My Requests, Others Requests or Analytics). Currently when the tabs are clicked to select it the indicators to distinguish between them are with the colors grey and white, which is causing confusion.

- The tabs when selected must be indicated by the color Blue, in a manner similar to the indication that appears when an option in the left navigator of the profile section is selected.

- The Search bar and filtering options (Status, Categories, Type, etc.) are currently displayed above the tabs (i.e., My Requests, Others Requests or Analytics). 

- The search bar and the filtering options are to be displayed below those tabs and above the actual tabular data.



### Beneficiary Dashboards

- On default display “My Requests” dashboard

- The static columns/categories required for the “My Requests” tab in beneficiary dashboard are the following, numbered in the order they are to appear from left to right:

1. Request ID
2. Subject
3. Updated Date (Any sort of changes made to the Req ID, Cancellation, Deletion, Resolution, etc.)
4. Creation Date

- These columns/categories are important. 

- All other columns/categories are dynamic and optional (Type, Category, Priority, etc.) and they come after the static columns/categories. The “Closed Date” is to be removed from the dashboards.

- The “Others Requests” tab in the beneficiary dashboards is to be renamed to “Other’s Requests”

- Consequently, the static columns/categories required for the “Other’s Requests” tab in beneficiary dashboard are the following, numbered in the order they are to appear from left to right:

1. Request ID
2. User ID (The ID of the User for whom the request is being created)
3. Subject
4. Updated Date
5. Creation Date

- These columns/categories are important. 

- All other columns/categories are dynamic and optional (Type, Category, Priority, etc.) and they come after the static columns/categories. The “Closed Date” is to be removed from the dashboards



### Volunteer Dashboard

- There are two types of requests in this case: “Lead Volunteer” and “Helping Volunteer”.

- In addition to the existing filters (Status, Categories, Type, etc.), an extra filter for selecting “Lead Volunteer” and “Helping Volunteer” should be added.

- The static columns/categories required for the tabs in Volunteer dashboard are the following, numbered in the order they are to appear from left to right:

1. Request ID
2. Subject
3. Updated Date
4. Creation Date

- These columns/categories are important. 

- All other columns/categories are dynamic and optional (Type, Category, Priority, etc.) and they come after the static columns. The “Closed Date” is to be removed from the dashboards.



### Steward Dashboard

- The static columns/categories required for the tabs in Steward dashboard are the following, numbered in the order they are to appear from left to right:

1. Request ID
2. Subject
3. Updated Date
4. Creation Date

- These columns/categories are important. 

- All other columns/categories are dynamic and optional (Type, Category, Priority, etc.) and they come after the static columns. The “Closed Date” is to be removed from the dashboards.



### Admin and Super Admin Dashboards

- Admin Dashboards have two tabs and they are to be displayed in the order from left to right:

1. Analytics
2. All Requests

- Analytics Tab will have three subtabs and they are to be displayed in the order from left to right:

1. Infrastructure (summary of errors)
2. Application analytics
3. Google Analytics

- When logged in as an admin, the default opening must be the infrastructure tab to show what’s working and what’s not working.



### Dashboard Filters

- If only “1” item in a filter is chosen, then do not display that column in the dashboard.

- If “0” item is selected or more than “1” item is selected, then display that column in the dashboard

- In the Status filter dropdown, 8 statuses should appear.



### Breadcrumbs

- Breadcrumbs to be added to help user to navigate backwards from a specific page.

- Focus on breadcrumbs for when a user is logged in.



### Memory Usage

- When mouse is hovered over chrome tab of WebApp, 160MB memory usage is displayed.

- Too much data and multiple components could utilize more memory and it needs to be optimized.



### Ads Integration

- Ads should only be video not static

- Currently running google ads

- Content should only be in the center and the left and right sides must be given for ads.

- On the collaborators page as well, make the content in the center and the template change should go into production as soon as possible

- Fix the 0.8 Template changes

- Planning on showing more ads

- Bringing the same template to 1.0.



### Create Help Request Page

- The header must be displayed in the center (Center Aligned)

---

<a id="2025-11-10"></a>
# Minutes of Meeting (MoM)

**Topic:** Functional Enhancements  
**Date:** 10 November 2025

1. **Create Help Request Page**
   - When a help category is selected by the end user, show the relevant fields for that selection on the Create Help Request page.
   - The fields are defined in the **Use Case Document**.

2. **Currency Localization**
   - All monetary inputs on the Create Help Request page must be localized to the user’s locale.

3. **Voice Input (Mic Icon)**
   - Add a microphone icon so the end user can record a short description of the help required. The audio file should be stored with the request.

4. **GenAI Subject Assist**
   - For volunteer requests, generate/suggest the **Subject** line using GenAI (editable by the end user before submission).

5. **Volunteer Dashboard**
   - Volunteer dashboards require clear headers.

6. **Visibility Overview**
   - Discussed and documented the overview of what requests volunteers and stewards can see.

[↑ Back to top](#top)


***


<a id="2025-11-03"></a>

## 📝 **Minutes of Meeting (MoM)**

**Topic:** 1.0 MVP UI/UX and Functional Enhancements
<br>
**Date:** 3rd November 2025


---

### **1. Dashboard & Page Layout**

* **Page Header:**

  * A header must be added in the dashboard to display which dashboard the user is currently viewing.
  * This should be placed **below the two buttons**: *Create Help Request* and *Volunteer*.
* **Pages to be completed:**

  * Dashboard Header
  * Request Details Page (Table view)
  * Profile Page

---

### **2. Project Sign-off & Accountability**

* All team members must **sign off** on their assigned 1.0 MVP pages by the agreed date to avoid **delays or release pause**.
* Reference Page: [[1.0 MVP Pages – GitHub Wiki](https://github.com/saayam-for-all/prod/wiki/1.0-MVP-Pages)]
* Each row/page in the Wiki must be signed by **at least one WebApp UI Engineer**.

---

### **3. Breadcrumb Navigation**

* **Before Login:**
  `Home → …`
* **After Login:**

  * `Home → Dashboard → Create Help Request`
  * `Home → Dashboard → Request Details → Organizations → Organization`
    *(Note: The last breadcrumb item should **not** be hyperlinked.)*

---

### **4. Request Details Page**

* Remove the words:

  * “Volunteer” from **Volunteer Organization**
  * “Voluntary” from **Voluntary Organization**
* Add a **component** with filters for *Profit*, *Non-profit*, etc.
* The label **‘Filter By’** should be renamed to **‘Category’**.
* The **Search Bar** should have its **own row**, and the **dropdown filters** should be placed in a **separate row** (free-flow layout).

---

### **5. Super Admin Dashboard (Mobile Responsiveness)**

* Issue: Layout is cut off on mobile (Google Chrome).
* Fix: Adopt a **free-flow layout** to avoid horizontal scrolling.
* **Exception:** Tables may allow horizontal scroll.
* **Enhancement:** End-user should be able to **select which columns** are displayed in the table.

---

### **6. Accessibility & Navigation**

* **Keyboard Navigation / Tab Navigation:**

  * QA team should test all UI components for keyboard accessibility.
  * End-users must be able to navigate all actionable elements without using a mouse.
  * This feature is **not mandatory for 1.0 MVP**, but must be **considered and planned**.

---

### **7. Dashboard Enhancements**

* Display **status** of all requests on the main dashboard.
* Include an **‘All’** option in every dropdown filter.
* Show **number of selected options** for each filter on the dashboard.
* If only **one option** is selected from a dropdown, the corresponding **column should be hidden** from the dashboard table to reduce clutter.

---

### **8. UI Consistency**

* All UI components must align with **Material Design 3** standards:
  [https://m3.material.io/](https://m3.material.io/)

---

### **9. Priority Action Items**

#### **Create Help Request Page**

* **Mic Icon Feature:**

  * Add a microphone icon to start **voice recording**.
  * The app should **detect language automatically**, **transcribe speech**, and **translate to English** (similar to Google Translate).
  * The **recorded audio** should be stored and sent along with the help request.

* **Attachment Feature:**

  * Add an **‘Attach Files’ icon** allowing up to **5 file attachments per request**.

---

### ✅ **Summary of Key Deliverables**

| Area                  | Action Item                                    | Owner          | Priority | Status  |
| --------------------- | ---------------------------------------------- | -------------- | -------- | ------- |
| Dashboard             | Add header and fix layout                      | WebApp UI Team | High     | Pending |
| Breadcrumbs           | Implement logic per user state                 | Dev Team       | Medium   | Pending |
| Request Details       | Update filters, remove redundant text          | UI Team        | High     | Pending |
| Super Admin Dashboard | Fix mobile layout, enable column customization | UI/UX + QA     | High     | Pending |
| Accessibility         | Tab navigation testing                         | QA Team        | Medium   | Planned |
| Create Help Request   | Add mic + attachment features                  | UI + Backend   | Critical | Pending |


[↑ Back to top](#top)

***


<a id="2025-09-29"></a>
## 29 Sep 2025 — Weekly Meeting Minutes

**Project Manager:** Samarth, Deepak
**Team Lead:** Rao

📝 Meeting Summary

Topic: Web App Development for MVP 1.0
Focus: Mobile layout issues, error code standardization, task clean-up, and ownership assignments.

🌐 Web App vs Mobile App

* Mobile Layout Issue (Rao):
> * On profile page, hamburger (☰) menu takes too much screen space.
> * Users unable to clearly see the frame/layout in mobile view.
> * Action: Open new issue → resize/reframe hamburger menu to optimize space.

* MVP Priority:
> * Web App first (MVP 1.0).
> * Mobile improvements tracked in parallel.
> * System Architecture & Dependencies

* Volunteer Microservice Integration:
> * Rao stressed the importance of API coordination.
> * Samarth to follow up with API team for volunteer service integration.

* Documentation:
> * Wiki is the single source of truth (error codes, layouts, integration details).
> * Actors in the System
> * Beneficiaries → Request help.
> * Volunteers → Provide support (e.g., transport, assistance).
> * Volunteer Organizations → Handle specialized requests.
> * Developers/PMs → Build features, maintain flow, ensure documentation.

* 🚀 MVP Features (Focus Areas)
> * Core: Login, Signup, Create Help Request.
> * Must enable:
> * Creating help requests.
> * Matching volunteers with beneficiaries.
> * Escalation to organizations when volunteers cannot help.

* 🎨 UI/UX & Coding Standards
> * Priya: Closed bug (Profile Sign-on tab), picked new issue.
> * Inconsistencies: Signup and request pages need aligned design.

* Error/Info/Warning Messages:
> * Must use standard icons & codes.
> * Must support internationalization (English, Hindi, Urdu, Arabic).
> * Accessibility & Localization: Required for MVP delivery.

* ⚙ Error Code Standardization (Issue #881 – Meghachandra)

* Problems noted:
> * No counter for new request IDs (REQ-00-00...).
> * Error & success messages inconsistent.
> * Example: Success → “New Request #REQ-00-00...”

* Actions:
> * Review /docs/wiki/Error-codes-and-Messages.
> * Add mandatory field validation messages (e.g., “First Name is required”).
> * Translate all messages → store as string constants in design bundle.
> * Ensure msg-id & req-id are aligned across info/success/error logs.
> * Use Wiki to record progress (avoid duplicate ownership).

* 📌 Task Clean-up & Assignments

* Rao advised to:
> * Clean up existing issues.
> * Follow up with inactive contributors.
> * Reassign open issues to active members.

* 🔑 Active Members & Interests
> * Vinay Are – Mobile app experience → join dev tasks & learn.
> * Kritika Goyal – Open for assignments.
> * Taraka – Open for assignments.
> * Koushik Kumar Reddy – Open for assignments.
> * Parimal Ingle – Open for assignments.
> * Srirama Murthy – Open for assignments.
> * Neha S – Open for assignments.
> * Sneh Bhandari – Interested in Login Page.
> * Samrudh Uchil – Open for assignments.
> * Tarun Naidu – Open for assignments.
> * Priya – Continuing with new issue post bug closure.

* Additional Note:
> * Shriniketh (Issue #940): PR raised recently. Couldn’t contribute last week, but will continue work this week.

* 👤 Ongoing Team Responsibilities
> * Priya → New issue after bug closure.
> * QA (Vikrant) → Resolve status misalignment for Issue #61.
> * PMs → Follow up with Suchi on inactivity (Issue #399).
> * Megha → Standardize error codes/messages; update Wiki.
> * Samarth → API coordination for volunteer microservice.
> * All Developers → Ensure internationalization + accessibility.

* ✅ Action Items (Quick Checklist)
> * Open new issue → Fix hamburger menu layout on mobile.
> * Consolidate MOM into a Wiki page.
> * Create Error Code Documentation Page in Wiki.
> * Assign & list all MVP 1.0 pages with owners.
> * Implement error codes, localization & accessibility.
> * PMs → Clean up issue board & reassign tasks to active members.
> * Megha → Update Wiki with standardized error messages.
> * PMs → Follow up with inactive contributors (Suchi, etc.).

* ✨ Next Steps:
> * Push MVP 1.0 with focus on:
> * Standardized error handling.
> * Mobile-friendly UI.
> * End-to-end volunteer microservice integration.


[↑ Back to top](#top)

***


<a id="2025-09-22"></a>
## 22 Sep 2025 — Weekly Meeting Minutes

**Project Manager:** Adveya, Samarth
**Team Lead:** Rao

**Summary of the Meeting:**
Topic - Web App Development for 1.0 MVP (Minimum Viable Product)
* Web App vs Mobile App:
> * Web apps run in browsers and depend on browser compatibility (Chrome, Firefox, Safari, Edge).
> * Mobile apps (React Native) are compiled for iOS & Android; 95% of users will use mobile, but 1.0 MVP focuses on the web app first.
* System Architecture:
> * Domain routing: DNS → Route53 → CDN → S3 → Browser loads JavaScript → App runs.
> * Responsibility of developers to ensure compatibility across browsers.
* Actors in the System:
> * Beneficiaries: Request help.
> * Volunteers: Provide support (e.g., driving, assisting).
> * Volunteer Organizations: Handle specialized tasks (e.g., medical surgeries).
> * Donors: Provide funds (e.g., Bill & Melinda Gates Foundation).
* MVP Features:
> * Focus on Login, Signup, Create Help Request.
> * MVP enables users to:
> > * Create help requests.
> > * Match volunteers with beneficiaries.
> > * Fall back to organizations if volunteers cannot help.
* UI/UX & Coding Standards:
> * Consistency issues identified between signup and request pages.
> * Error, warning, and info messages must use standard icons and error codes.
> * Messages must support internationalization (languages: English, Hindi, Urdu, Arabic).
> * Accessibility and localization are key interview topics.
* Error Code Standardization:
> * Error messages assigned codes (e.g., SAAYAM-2000: "First name required").
> * Codes divided by type: Info (0–999), Warning (1000–1999), Error (2000+).
> * Defined in Wiki for global reference.
* Team Responsibilities:
> * Nolan: Move focus from mobile app to request microservice.
> * Adveya (Project Manager):
> > * Consolidate meeting minutes into one Wiki page.
> > * Create error code documentation page.
> > * Ensure consistent UI/UX across pages.
> * Others: Responsible for specific MVP pages, to be documented with owners.

***

* Action Items:
> * List and assign all 1.0 MVP pages.
> * Ensure error codes, internationalization, localization, and accessibility are implemented.

***

* QA to perform end-to-end automation testing once pages are complete.
[↑ Back to top](#top)


***

<a id="2025-09-15"></a>
## 15 Sep 2025 — Weekly Meeting Minutes
**Attendees:** 

* Deepak Polemoni (Meeting Lead)
* Harini Arul (Meeting Lead)
* Rashmi Bilaskar (Team Lead)
* Abhi
* Adithya Adulla
* Bhargava
* Megha Chandra
* Isha Kikani
* Padmanabha Nikhil Bhimavarpu
* Priya
* Rakshit
* Rudhra
* Rugved Raj
* Sachin
* Sameer Deshpande
* Sujith Kumar
* Sunny Raj Myson
* Mustafa
* Piyush
* Deepak
* Srini

Summary of the meeting: 

The meeting involved updates from recently onboarded team members and progress on their assigned tasks. Several new members (Abhi, Adithya, Bhargava, Isha, Rakshit, Sunny Raj Myson, and Padmanabha) joined recently and are either completing onboarding or setting up their environments. Active development work is underway on various tasks and issues: Megha is documenting error messages (task 881) and requested support, Priya and Piyush are working on task 936, Rudhra and Deepak are handling multilingual translation and notification tasks (915), while Rugved, Sachin, Sujith, Mustafa, and Srini are progressing on their respective tasks (854, 918, API/JSON, 411). Sameer completed task 302, and others are advancing in setup and testing phases. Overall, the session focused on individual task updates and identifying support needs.
[↑ Back to top](#top)


<a id="2025-09-08"></a>
## 08 Sep 2025 — Weekly Meeting Minutes
# **Discussion with Rao**
* Come up with a Site Map for the official website.
* Implement BFF (Backend for Frontend).
* Add Login button on the homepage.
* Complete all functionality on the Sign-Up page.
* Create a Wiki Page for 1.0 MVP list – include every page on the website.
* Once completed, the QA team to perform Automation testing using Selenium.
> Individual components and fields must be included.
> Testing reference: OWASP Top Ten (https://owasp.org/www-project-top-ten/).
* Test for Internationalization (Language Support) and Localization (Date, Currency).
* Help Request Integration:
> Candidate’s address should be present once logged in.
> If not available, user should be redirected to the Profile Page.
* Different databases to be used for user data storage (PII data) based on the user’s location.
* Change text from “Sign In” to “Login” on the Sign-Up page.
* Dashboard to follow a top-driven approach.
> Each navigation page (Notifications, Profile page, etc.) should be supported.
* Whenever a task is shown in the backend, it should appear as blocked.

***

# **Team Members’ Updates**
* Rudra – Issue 915: Working on notification page language support; validating translations (English check).
* Aditi – New volunteer; Task 931: Reviewing code to identify areas for changes.
* Meghachandra – Updating Information, Warning & Error messages in the Wiki folder. Creating a document labeling/numbering all messages. Profile page to include error/warning messages; standardizing across the website.
* Aditya – Task 884: Minimal progress last week; continuing this week.
* Aman Kumar – 2nd week: Completed beginner task; Task 931.
* Bharath Chandra – Task/Issue 69: Warning message updates.
* Bhuvaneshwari – Joined recently as Product Manager; awaiting project assignment.
* Gandhar – Task 917, 916: Translation work.
* Haarsh – 2nd week: Completed beginner task; waiting for GitHub access.
* Manan Shah – 1st week: Waiting to pick up Task 302.
* Neeraj – Joined last week; completed Task 302; picking up next task.
* Sameer – GitHub access pending; reviewed documentation.
* Shakti – Working on Issue 900 (Note: Google Ads not being implemented as per Rashmi).
* Sriabhinay – Worked on Internationalization (Issues 933, 935, 937).
* Yash – 2nd week: Understanding flow; Issue 702 – setting up phone number validation logic.
* Mustafa – Translating into English, Spanish, and French; restructuring category naming.
* Priya – Issue 848: Code changes failed; debugging in progress.

***

# **Action Items**
* Harini to contact DevOps team for GitHub access for Akansha and Haarsh.

***

# **Summary**
**Discussion**

Rao outlined key deliverables for the 1.0 MVP, including creating a site map, implementing Backend for Frontend (BFF), and completing sign-up functionality. A login button is to be added to the homepage, and a Wiki page will document the MVP list. QA will perform Selenium-based automation testing referencing OWASP guidelines, covering internationalization, localization, and database segregation for PII data. Additional priorities include dashboard navigation, help request integration with profile redirection, text standardization ('Sign In; → 'Login'), and ensuring backend tasks appear as blocked until resolved.

**Team Members’ Updates**

Team members provided status updates on assigned tasks. Progress was reported on translation, internationalization, notification page validation, error/warning message documentation, and phone number validation logic. Several new/junior members are still onboarding, awaiting GitHub access, or starting beginner tasks. Key blockers include failed code changes (Priya) and pending GitHub access (Sameer, Haarsh, Akansha). Harini will coordinate with DevOps for access issues.
[↑ Back to top](#top)

***

<a id="2025-08-25"></a>
## 25 Aug 2025 — Weekly Meeting Minutes
**Attendees:**

Adveya Male (Meeting Lead) Harini Arul (Meeting Lead) Rashmi Bilaskar (Team Lead) Deepak Trupti Karan Sindhu Pamidimukkala Yash Aman Kumar

Priya Medankar Rudra Enai Cathy Sri Charan Balakundhi Shakthi Mahapatro Shrinketh Dayalu Piyush Harathi Mohammad Mustafa Ahmed

Adithya Gottupati Rugved Shuchi Amith Abhi Kusuma Samarth Biswaejeet

Summary of the Meeting:

In the front-end team meeting, members shared updates on ongoing tasks and recent progress: Trupti completed environment setup 3.0 with localization, Sindhu worked on Issue 901 text box for sign-off, Yash and Sri Charan finished Issue 302 after recently gaining GitHub access, and Rudra wrapped up Issue 884 while looking for a new task. New joiners Aman, Priya, Rugved, Amith, Abhi, Biswaejeet, and Samarth (Project Manager) reported on onboarding, task setup, or initial contributions, while Shakthi, Harathi, and Shuchi advanced features like Issue 881 (messages/warnings), profile page phone number validation, and Issue 649 (sort categories). Piyush focused on repo installation and documentation, Mohammad handled German, Russian, and Spanish translations, Adithya worked on a web app issue, and Enai Cathy progressed on Task 3.0. Overall, the team is balancing environment setups, translations, and functional enhancements, with several members onboarding and others progressing toward feature completion.
[↑ Back to top](#top)


<a id="2025-08-11"></a>
## 11 Aug 2025 — Weekly Meeting Minutes
**Attendees:**

Adveya Male (Meeting Lead) Harini Arul (Meeting lead) Rashmi Bilaskar (Team Lead) Dilip Kumar Kolla Harathi Kolluru Leif Gaebler 
Shakthi Mahapatra Sreelekha Chowdhary Susmitha Samala Shrinketh Dayalu Shubham Gupta Mitali Admuthe Sonika Meka

**Discussion & Updates:**

Dilip Kumar Kolla: Completed Telugu translation last week and resolved conflicts.

Harathi Kolluru: New to the team; completed onboarding task, reviewing repository code, awaiting assignment.

Leif Gaebler: Finished code coverage and report; seeking PR feedback; will merge after approval; code coverage requirement to be enforced in test branch.

Shakthi Mahapatra: Working on issue #844, fixing tab sign display problem on issue and translation pages (self-assigned).

Sreelekha Chowdhary: Working on a task of personal importance.

Susmitha Samala: Completed Telugu privacy policy translation last week; self-assigned work on categories and subcategories.

Shrinketh Dayalu: Working on Telugu internationalization and help request page; also assigned Hindi internalization, locating placeholders for translation.

Shubham Gupta: Translated Hindi versions of terms & conditions and privacy policy; looking for new issues.

Mitali Admuthe: Working on issue #801.

Sonika Meka: Recently joined; completed onboarding task.

Other Notes:

Focus on 0.8 MVP release with addition of a few languages and design updates.
[↑ Back to top](#top)


<a id="2025-08-04"></a>
## 04 Aug 2025 — Weekly Meeting Minutes
**Attendees**: Rashmi(Project Lead), Adveya (Project Manager – documenting), Harini (Project Manager – leading), Jeshwanth, Sachin, Shakti, Shubham, Sampreeth, Shrini, Shriniketh, Shrusti, Akhila, Anuhya, Premavitha, Sindhu, Mustafa, Vaishnavi

**Summary of the Meeting:**

The team shared progress on their assigned tasks and onboarding activities. Jeshwanth completed and merged issue 834. Shrini finalized tasks 325 and 425. Sachin assisted Stuti with validation and testing. Shakti worked on task 828, uploaded the PNG page, and is now available for new assignments. Sampreet successfully completed task 302 and is also looking for the next task. Shubham contributed to the Hindi translation of the Privacy Policy.

Multiple new joiners including Akhila, Anuhya, Premavitha, Shriniketh, and Shrusti have started onboarding. Some reviewed task 302 and are ready to be assigned new responsibilities. The team continues to make steady progress, with new members integrating into the workflow and others wrapping up existing development and testing tasks.
[↑ Back to top](#top)

<a id="2025-07-28"></a>
## 28 July 2025 — Weekly Meeting Minutes

Attendees:
Adveya (Project manager leading the meeting)
Harini (Project manager taking summary)
Rashmi Bilaskar (Front-end team lead)
Amrutha
Bharath
Himanshi
Leif Gaebler
Mitali
Ramapriyan
Ramya
Sagar
Sachin
Sakthi
Sreelakha
Srirama
Stuti Pandey
Sujith, Sushmita.

Summary of the meeting
The team provided updates on various ongoing tasks, including translation efforts (French, Spanish, Telugu), privacy policy updates, code validation, and UI enhancements. Several new members (Himanshi, Ramapriyan, Ramya) were introduced and began onboarding tasks. A few members completed significant tasks like organization detail validation, dashboard updates, and PR issues. The release process involving PR creation, testing, and deployment to AWS S3 was also discussed.
[↑ Back to top](#top)



<a id="2025-07-20"></a>
## 20 July 2025 — Weekly Meeting Minutes
**Meeting Lead:** Harini, Adveya

**Attendees:** Rashmi, Amrutha, Sreelatha, Sagar, Shubham, Gadila Sai, Shakti, Sushmitha, Leif, Pranitha, Sujith, Mitali, Anmol, Srirama

**Topics Discussed (Summary):**
The team reviewed ongoing progress across various tasks and project modules. Shubham successfully completed both the design work and the Terms & Conditions page, and is now looking for new assignments—he has been advised to coordinate with Jeswanth or Naman for further work. Jeswanth completed the Bengali translation (issue #725) and has been assigned a new task under issue #756. Sushmitha expressed interest in collaborating with Jeswanth on the Terms & Conditions module. Rashmi proposed modifications to the "Contact Us" page and will create subtasks under issue #539 to support the Terms & Conditions implementation.

Leif is making gradual progress on the coverage report, and once finalized, will proceed with reviewing documentation and setting up the web application. Oscar remains engaged in QA testing. Sujith completed his assigned task but encountered issues related to resizing the volunteer agreement box. Sushmitha is also working alongside Dheeraj on Telugu language vocalization. Mitali continues to work on her previously assigned task and will be adding a hyperlink to the updated "Contact Us" page. Meanwhile, Srirama contributed to two separate areas, he ensured alignment on both the Privacy & Policy page and the Volunteer Match page.

Additionally, the team welcomed six new joiners: Amrutha, Sreelatha, Sagar, Gadila Sai, Shakti, and Anmol. They will begin by completing the designated beginner tasks as part of their onboarding process.
[↑ Back to top](#top)

<a id="2025-07-14"></a>
## 14 July 2025 — Weekly Meeting Minutes
**Meeting Lead:** Harini, Adveya

**Attendees:** Rashmi, Amrutha, Sreelatha, Sagar, Shubham, Gadila Sai, Shakti, Sushmitha, Leif, Pranitha, Sujith, Mitali, Anmol, Srirama

**Topics Discussed (Summary):**
The team reviewed ongoing progress across various tasks and project modules. Shubham successfully completed both the design work and the Terms & Conditions page, and is now looking for new assignments—he has been advised to coordinate with Jeswanth or Naman for further work. Jeswanth completed the Bengali translation (issue #725) and has been assigned a new task under issue #756. Sushmitha expressed interest in collaborating with Jeswanth on the Terms & Conditions module. Rashmi proposed modifications to the "Contact Us" page and will create subtasks under issue #539 to support the Terms & Conditions implementation.

Leif is making gradual progress on the coverage report, and once finalized, will proceed with reviewing documentation and setting up the web application. Oscar remains engaged in QA testing. Sujith completed his assigned task but encountered issues related to resizing the volunteer agreement box. Sushmitha is also working alongside Dheeraj on Telugu language vocalization. Mitali continues to work on her previously assigned task and will be adding a hyperlink to the updated "Contact Us" page. Meanwhile, Srirama contributed to two separate areas, he ensured alignment on both the Privacy & Policy page and the Volunteer Match page.

Additionally, the team welcomed six new joiners: Amrutha, Sreelatha, Sagar, Gadila Sai, Shakti, and Anmol. They will begin by completing the designated beginner tasks as part of their onboarding process.
[↑ Back to top](#top)

<a id="2025-06-30"></a>
## 30 June 2025- Weekly Meeting Mintues
Meeting – 06/30/2025
Time: 12 PM – 12:30 PM (30 minutes)

Meeting Lead:
– Harini Arul (Project Manager)
– Rashmi Bilaskar (Frontend Lead)

Attendees:
– Sow ka
– Rashmi Bilaskar
– Leif
– Kumar
– Jeswanth
– Sindhu
– Sachin
– Susti
– Swati
– Shubham
– Tirth
– Jaya Sudha

Topics Discussed:
The team reported no critical blockers and will resolve the alignment issues in today’s deployment. Shubham’s Terms & Conditions page is 50% complete with a target of tomorrow for full delivery, and Jeswanth’s beneficiary-name update (issue 678) is done and awaiting review. Susti and Sachin continue collaborating on issue 672 and other MVP tasks, while Jaya Sudha’s fixes for issues 675 and 677 are finalized pending review. Finally, Sindhu and Tirth have officially kicked off the localization pilot to enable multi-language support.
[↑ Back to top](#top)

***


