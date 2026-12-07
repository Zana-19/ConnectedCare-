# ConnectedCare: a healthcare access case study
A design case study for a healthcare concept that helps patients find independent doctors, check availability, book appointments and control who can see their health records.
**Status: Figma prototype only.** This is a clickable UI/UX prototype designed in Figma Make. There is no working code or back end yet. The stack below is planned, not built.
## Why I started it
My father was unwell and we travelled about 30 minutes to the doctor he trusted. When we arrived, the doctor was at the hospital that day. We had no way to know beforehand, and the trip was wasted. The problem is not only finding a doctor. It is having the right information at the right time.
## What the concept covers
- **Find independent doctors:** discover practitioners across specialities, especially in smaller towns and underserved areas.
- **Appointments:** see availability, book, reschedule and get reminders.
- **Patient-controlled records:** medical history, allergies, medications and documents in one place.
- **Consent-based access:** practitioners request access with a reason, and the patient grants, denies or revokes.
- **Payment options:** cash and medical aid, with clearer visibility of costs.
## Status at a glance
| Area | Status |
|---|---|
| Problem research and concept | Done |
| UI/UX design in Figma Make | Done |
| Clickable prototype | Done |
| Working code and back end | Not started |
## Privacy and security by design
Health information is special personal information under POPIA, so the concept is built around patient control. These are design intentions, not a finished or audited system.
**How the app is designed to work**
- Practitioners send an access request with a reason before opening a patient's full file.
- The patient grants access for one session or a set period, or denies it, and can revoke at any time.
- A small safety summary (allergies and current medication) is visible without a request, so practitioners can prescribe safely.
- Patients add what they know (current medication, allergies). Practitioners write the rest of the file.
- A practitioner can check a patient's medical aid funds only with the patient's consent.
- The design blocks printing and screenshots of patient files.
**What a real build would add**
- Access history, so patients can see who viewed their file and when.
- Minimum data: practitioners see only what is relevant to the appointment.
- Multi-factor authentication and a professional registration check for practitioners.
- Encryption in transit and at rest, retention limits, and a way to request deletion.
## Tools and planned stack
- Design: Figma Make (used)
- Planned front end: [e.g. React]
- Planned back end: [e.g. Python / Node]
- Planned database: [e.g. PostgreSQL]
## Roadmap
- [ ] Finalise the prototype screens
- [ ] Choose the stack and design the database
- [ ] Build patient registration and the booking flow
- [ ] Build consent and access requests
## Limitations
- Design only: no working app, back end or database exists yet.
- No real patient data is used. Any data in this repo is made up.
- This is a student concept. It has not had a legal or security review.
## Author
Makhosazana Mthembu, BSc IT (Security and Network Engineering), Eduvos. [https://zana-19.github.io/] | [https://www.linkedin.com/in/makhosazana-mthembu-882abb321/]
