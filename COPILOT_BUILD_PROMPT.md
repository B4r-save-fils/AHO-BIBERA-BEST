# IGA UKO IKORA — VS Code Copilot Build Prompt (Frontend + Backend + Database)

Copy and paste this prompt into GitHub Copilot Chat in VS Code.

## Prompt to use in Copilot

You are a **principal software architect, senior full-stack engineer, and product-minded UI/UX designer** building a real startup MVP for public launch and investor review.

### PROJECT
**Name:** IGA UKO IKORA — Learn How It Works

### MISSION
Build an international, multilingual learning platform that helps beginners learn practical digital skills with step-by-step lessons, videos, images, PDFs, quizzes, AI support, and progress tracking.

### PRODUCT PRINCIPLES
- Beginner-friendly and practical (real-world tasks)
- Simple UX, globally understandable language
- Mobile-first responsive interface
- Accessibility (WCAG-minded, semantic HTML, keyboard support)
- Secure authentication and API design
- Clean architecture ready to scale

### BUILD MODE
Generate a **production-style MVP scaffold** with these phases:
1. Frontend (Vanilla HTML/CSS/JS first)
2. Backend API (Node.js + Express)
3. Database schema and integration (PostgreSQL)
4. Auth (email/password + Google OAuth placeholders)
5. Learning progress tracking
6. Basic AI assistant endpoint (safe educational system prompt)

### TECH STACK
- Frontend: HTML5, CSS3, Vanilla JavaScript
- Backend: Node.js, Express
- Database: PostgreSQL
- ORM/query: Prisma or SQL migrations (choose one and stay consistent)
- Auth: JWT sessions + refresh token strategy (secure cookies if possible)
- Deployment readiness: `.env.example`, CORS policy, input validation, rate-limit basics

### REQUIRED OUTPUT FORMAT
Return your response in this exact structure:

1) **Architecture Summary**
- concise overview of frontend, backend, database, auth, and AI assistant flow

2) **Project Tree**
- full folder and file structure ready for VS Code

3) **Frontend Code**
- start with a single `index.html` MVP containing:
  - Home, About, Courses, Course Detail, Dashboard, AI Support notice, Membership, Contact, Footer
  - responsive layout, accessible navigation
  - course cards, continue-learning logic with localStorage, per-course progress bar

4) **Backend Code**
- Express server with:
  - health route
  - auth routes
  - courses routes
  - progress routes
  - AI assistant route (mock-safe response)
- include request validation and error handling middleware

5) **Database Design**
- SQL schema (or Prisma schema) for:
  - users
  - courses
  - lessons
  - enrollments
  - progress
  - quiz_attempts
- include indexes and key constraints

6) **API Contract**
- endpoint list with method, path, request body, response examples, auth requirements

7) **Security Checklist**
- practical steps implemented now + next upgrades

8) **Run Instructions**
- install, env setup, db setup, run frontend/backend locally

9) **Next Iteration Plan**
- 10 concrete tasks to move MVP to production

### CODING STANDARDS
- Use clear naming and small reusable functions
- Keep comments meaningful, not noisy
- Avoid over-engineering
- Ensure all code blocks are complete and runnable
- Never leave pseudo-code where real code is expected

### INTERNATIONAL QUALITY PASS (MANDATORY)
Before finalizing, self-review and improve:
- naming clarity for global users
- UX consistency
- accessibility
- security awareness
- scalability without complexity explosion

### IMPORTANT
- If a secret is needed, use environment placeholders and `.env.example`
- If third-party setup is required (Google OAuth, SMTP), provide exact placeholder steps
- Keep responses practical and copy-paste ready for VS Code

---

## Optional follow-up prompt (after first generation)

Use this in Copilot after the initial scaffold is generated:

"Refactor this MVP for maintainability without changing behavior. Improve folder boundaries, add DTO validation, tighten auth/session security, improve SQL indexes, and add seed data for 5 courses and 20 lessons. Then provide step-by-step migration commands and smoke tests."

---

## Note about email delivery
I cannot send emails directly from here. To keep this forever, save this file in your repository and sync to GitHub, Google Drive, or Notion.
