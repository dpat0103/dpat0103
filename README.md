<div align="center">
 
# Hi, I'm Dhruv 👋
 
Software · Identity & access · Data · IT systems
 
Rutgers CS '25 · Two internships at UPS · New Jersey
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/dpat0103)
[![Email](https://img.shields.io/badge/dpatel8825@gmail.com-6366F1?style=flat-square&logo=gmail&logoColor=white)](mailto:dpatel8825@gmail.com)
 
</div>
 
I make technology work for the people who depend on it. At UPS that meant automating how employees get access to the systems they need. On my own it means running a tool Rutgers students have relied on since 2023, and setting up Microsoft 365, Intune and Active Directory environments from scratch.
 
---
 
## 💼 Experience
 
**UPS · Information Security Intern** · 2025
 
- Built a SCIM pipeline into **Microsoft Entra ID** so employee access changes take effect in near real time instead of waiting on hourly batch syncs
- Made permission syncs much faster by processing only the records that changed, while keeping an auditable history of every change
- Led my team in an internal UPS hackathon, building heat maps and charts of UPS charitable giving: donations by region over time, where the money went, and impact like trees planted
 
**UPS · Enterprise Technology Intern** · 2024
 
- Built a Flask REST API that compares employee access in **SailPoint IIQ** against **Dayforce** and returns every user whose access needs updating or removing, ready for security teams to correct Dayforce records
- Wrote unit tests for bad data, login failures and outages, then containerized the service and deployed it to **Google Cloud Run** through a Jenkins CI/CD pipeline
- Led my team in an internal UPS hackathon, building an AI package forecasting model for last-mile delivery centers
 
---
 
## 🚀 Featured Projects
 
### 🎓 RU SnipeZ · open-seat alerts for Rutgers students
 
<img align="right" width="320" src="assets/rusnipez-preview.webp" alt="RU SnipeZ live feed and Discord alert">
 
Popular classes fill in hours and most have no waitlist. RU SnipeZ watches every section on all three campuses and messages students on Discord the moment a seat opens. Students have used it since **December 2023**, through several versions.
 
- **Free, public seat history that Rutgers doesn't offer.** Anyone can see how often a section opens, how long seats stay open, and the busiest days and hours to check
- **Solved a bad-data problem at the source.** One of Rutgers' servers sometimes sends an outdated list that makes thousands of sections look closed at once. RU SnipeZ now holds suspicious changes until they're confirmed, so students don't get false alerts
- **Alerts are never lost or sent twice**, even through a restart, and arrive about a second after a seat opens, with the registration link already filled in
- **Runs on Google Cloud for free**, with nightly off-server backups and an automatic kill switch that shuts it down before it could ever cost money
- Never asks for a login and never registers for anyone. Students stay in control of their own accounts
 
`Python` `PostgreSQL` `React` `Discord bot` `GCP: Compute Engine · Cloud Storage · Pub/Sub`
 
[![Live](https://img.shields.io/badge/Live-rusnipez.com-22C55E?style=flat-square)](https://rusnipez.com)
[![Code](https://img.shields.io/badge/Code-RUSnipeZ-181717?style=flat-square&logo=github)](https://github.com/dpat0103/RUSnipeZ)
 
<br clear="right">
 
### 🗺️ CivicLens · how is your New Jersey town changing?
 
<img align="right" width="320" src="https://raw.githubusercontent.com/dpat0103/CivicLens/main/docs/town-report.jpg" alt="CivicLens town report for Montclair">
 
Rent, income, property taxes, new housing and commute times for **all 564 NJ towns** in one place. That data normally sits scattered across Census, Labor Department and state reports. Residents can rank towns statewide or compare up to six side by side.
 
- **An AI assistant that can't make up numbers.** Ask in plain English. Every figure comes straight from the database, AI only explains the "why", and any number it writes is checked against the source before you see it
- **Caught and fixed bad data.** Found an old dataset mixing placeholder numbers with real figures, then rebuilt the pipeline to pull only from official sources and block any release that fails validation
- **Handled messy government data.** NJ towns are filed under a Census category most tools miss, and towns that didn't report housing data were being shown as zero. Both now show correctly
 
`Next.js` `FastAPI` `PostgreSQL` `Claude API` `Census & BLS data`
 
[![Live](https://img.shields.io/badge/Live-civic--lens-22C55E?style=flat-square)](https://civic-lens-khaki.vercel.app/)
[![Code](https://img.shields.io/badge/Code-CivicLens-181717?style=flat-square&logo=github)](https://github.com/dpat0103/CivicLens)
 
<br clear="right">
 
### 🔭 IntegrationOps · know when the services your app depends on break
 
<img align="right" width="320" src="assets/integrationops-preview.webp" alt="IntegrationOps monitoring dashboard">
 
A store's website can look fine while its payment provider is down. IntegrationOps checks each outside service on its own schedule, explains failures in plain language, and tracks every outage from start to recovery.
 
- **Pinpoints what went wrong.** Tells apart 8 kinds of failure, like rejected logins, rate limits, timeouts and bad data. Three failed checks in a row open an incident and two healthy ones close it
- **Tested by breaking it on purpose.** Killed a worker mid-check to prove the check is picked back up and recorded exactly once. Alerts also survive a Slack outage instead of disappearing
- **Safe to expose publicly.** Refuses to probe private network addresses, encrypts stored credentials, and gives each demo visitor an isolated session
- **Try it in a minute:** the live demo lets you cause an outage and watch the incident open and resolve, no setup needed
 
`FastAPI` `Celery` `Redis` `PostgreSQL` `Prometheus` `Grafana`
 
[![Live](https://img.shields.io/badge/Live-demo-22C55E?style=flat-square)](https://integrationops.onrender.com/)
[![Code](https://img.shields.io/badge/Code-IntegrationOps-181717?style=flat-square&logo=github)](https://github.com/dpat0103/IntegrationOps)
<sub>Free hosting: the first load can take ~40s to wake up.</sub>
 
<br clear="right">
 
---
 
## 🖥️ IT & Identity Labs
 
| [Microsoft 365 & Intune Admin Lab](https://github.com/dpat0103/Microsoft365-Intune-Administration-Lab) | [Active Directory Home Lab](https://github.com/dpat0103/ActiveDirectoryHomeLab) |
|---|---|
| Set up a small-business Microsoft 365 tenant and enrolled a Windows 11 laptop into Intune | Built a Windows Server 2022 domain with DNS, DHCP and department OUs |
| Pushed settings and security policies, then fixed a device that fell out of compliance | Locked down standard users with Group Policy on a domain-joined Windows 10 PC |
| Blocked unmanaged devices from Microsoft 365 with MFA and Conditional Access | Bulk-created users from a CSV with a PowerShell script |
| Handled help desk tasks: password resets, MFA resets, shared mailboxes, onboarding and offboarding | Ran help desk tickets end to end in osTicket |
 
---
 
## 🛠️ Toolkit
 
| | |
|---|---|
| **Languages** | Python · SQL · TypeScript · JavaScript |
| **Backend & Data** | FastAPI · Flask · REST APIs · PostgreSQL · SQLAlchemy · BigQuery · Celery · Redis |
| **Web** | React · Next.js |
| **Cloud & DevOps** | Google Cloud (Cloud Run, Compute Engine, Cloud Storage, Pub/Sub, BigQuery) · AWS EC2 · Docker · GitHub Actions · Jenkins · Vercel · Render |
| **Identity & Access** | Microsoft Entra ID · SCIM · SailPoint IIQ · RBAC · OAuth2 · MFA · Conditional Access |
| **IT & Systems** | Active Directory · Group Policy · PowerShell · Windows Server · Intune · Microsoft 365 · Exchange Online · DNS/DHCP · ServiceNow · osTicket |
| **Testing & AI** | pytest · Playwright · Claude API · RAG |
 
---
 
<div align="center">
<sub>Open to roles in software engineering, IT and systems, identity and access, solutions engineering, and data.</sub>
</div>
 
