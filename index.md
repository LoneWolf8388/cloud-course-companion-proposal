# CloudCourse Companion – Class Project Proposal

## 1. Product Name

**CloudCourse Companion**  
Architecture name: **CloudCourseCompanionArc**

---

## 2. Team Members

**Individual Project**

- Pradeep Kumar Valeti

---

## 3. Application Overview (End-User Perspective)

CloudCourse Companion is a small web app to help CS students keep track of their class projects across multiple courses in one place.

Instead of digging through random links, screenshots, and DMs, the student logs in and sees a clean dashboard of all their active course projects. Each project card shows:

- Course name (e.g., *Software Architecture*, *Web Development*, *Capstone*)
- Project title
- Current sprint or status (e.g., “Sprint 3 – In Progress”)
- Quick health indicator (green / yellow / red)
- Links to the GitHub repo, deployed site, and short notes

Typical flow for a student:

1. Sign in with Google or GitHub.
2. Create a project card for a class.
3. Add the repo URL, live URL, and a short description.
4. Update the sprint status and notes as the project moves forward.
5. Quickly see which projects are on track and which ones are in trouble.

---

## 4. Technology Overview

**Frontend**

- React single-page app (SPA)
- HTML5, CSS3
- Simple dashboard UI with cards for each project

**Backend / API**

- Azure Functions (Node.js)
- HTTP-triggered endpoints for CRUD on projects and users

**Data Storage**

- Azure Cosmos DB (NoSQL) for:
  - Users (linked to OAuth identity)
  - Project metadata (course, URLs, status, notes)
- Future option: Azure SQL for reporting/analytics

**Authentication**

- Google and/or GitHub OAuth / OpenID Connect
- Frontend receives a token and attaches it to API calls
- Backend validates the token before allowing data changes

**Hosting / DevOps**

- Azure Static Web Apps to host the React SPA
- GitHub as the source of truth for code
- GitHub Actions + Azure Static Web Apps workflow for CI/CD

---

## 5. Proposal Last Updated

**Last updated:** November 29, 2025

---

## 6. Feature List (Likely to Deliver This Term)

1. **Student Project Dashboard (MVP)**  
   Authenticated students can see a list of their own projects across courses, with basic status info.

2. **Create / Edit / Archive Projects**  
   Add new projects, edit details, and archive finished ones so the dashboard doesn’t get cluttered.

3. **Authentication with Google / GitHub**  
   Students log in using Google or GitHub accounts. No local password system.

4. **GitHub + Azure Static Web Apps CI/CD**  
   Code lives in GitHub; pushes to `main` automatically build and deploy to Azure Static Web Apps.

5. **Basic Role Handling**  
   At minimum, a student role with access only to their own data.

---

## 7. Future Feature List (If There Was More Time)

- Team-shared projects (multiple students on one project card)
- Simple professor dashboard per course
- Email or in-app reminders before demos and deadlines
- Integration with GitHub API to show last commit and open issues
- Mobile-friendly PWA version so it behaves like an app on phones
- Basic analytics (e.g., projects per course, sprint completion stats)

---

## 8. Basic Technical Features (Matches Course Content)

- React SPA with component-based UI
- Static hosting on Azure Static Web Apps
- GitHub repository with CI/CD via GitHub Actions
- Simple REST API implemented with Azure Functions
- NoSQL data model in Azure Cosmos DB

---

## 9. Advanced Technical Features (Goes Beyond the Basics)

- Full OAuth2 / OpenID Connect integration with Google/GitHub
- API protection using JWT validation on the backend
- Multi-tenant friendly data model (multiple students, multiple courses)
- Use of Azure Application Insights (or similar) for logging/monitoring
- Planned SQL reporting layer for future analytics

---

## 10. Links

- **GitHub Repo (App Code):** _TBD – to be linked once the main app repo is ready_  
- **Live App (Azure Static Web Apps):** _TBD_  
- **Architecture Name:** `CloudCourseCompanionArc`
