# Project Planning

The project planning phase established the foundation for how SkinMatch would be developed, managed, and delivered across six iterations. The goal of this phase was to align the team on the product vision, technical direction, workflow standards, and milestones before implementation began.


## 1. Project Vision & Scope
- Build a personalized skincare recommendation platform using ingredient analysis and user profiling.  
- Provide educational skincare content, discovery tools, and trustworthy guidance.  
- Deliver a complete MVP within one semester, with clear iteration milestones and feature priorities.  
- Ensure the system is scalable, maintainable, and ready for real deployment.


## 2. Planning Objectives
- Define the full user journey from onboarding to personalized recommendations.  
- Identify core MVP features and optional enhancements.  
- Establish the technology stack early to avoid rework.  
- Set up a structured development workflow (branches, PR rules, task assignments).  
- Prepare documentation infrastructure for consistent collaboration.  
- Break the project into six planned iterations with measurable outputs.


## 3. Core Components Planned
### 3.1 Functional Components
- **User Authentication** (Email login, OAuth)
- **Skin Profile Quiz** (7-step quiz flow, stored preferences)
- **Recommendation Engine** (product matching + ingredient logic)
- **Ingredient Intelligence** (search, scanner, explanations)
- **Skin Knowledge Hub** (articles, fact-check, curated content)
- **Skincare Hub** (product listings, editor picks, reviews, rankings)
- **Notifications System** (UV alerts, new recommendations)
- **Account Management** (profile, preferences, result history)
- **Admin Tools** (content publishing, product management)

### 3.2 Non-Functional Requirements
- High responsiveness across all device sizes  
- Secure authentication and strong password policy  
- Clear legal pages (TOS, Privacy)  
- API consistency and stable data contracts  
- Deployment-ready CI/CD pipeline  
- Documentation for all stacks (system, API, developer)


## 4. Technology Planning
### 4.1 Tech Stack Decision
- **Frontend:** Next.js + TypeScript + TailwindCSS  
- **Backend:** Django Ninja (REST)  
- **Database:** PostgreSQL  
- **AI Assistance:** Google Gemini (for insights, fallback ingredient analysis)  
- **OCR:** Tesseract + custom pipeline  
- **Deployment:** Vercel (FE), Render (BE), Docker Compose for local dev  
- **Documentation:** GitHub Wiki + /docs folder  

### 4.2 Initial Architecture Overview
- Modular API endpoints with schema validation  
- Clear separation between frontend UI, API services, and database models  
- State handled using client contexts and persistent sessions  
- Admin backend for content and product management  


## 5. Workflow & Collaboration Planning
### 5.1 Branching Strategy
- `main` → production-ready code  
- `dev` → integration branch  
- `feature/*` → individual tasks and components  

### 5.2 Task Management
- GitHub Projects Kanban for tracking work  
- Each task includes description, assignee, and acceptance criteria  
- Regular check-ins to reassign or divide tasks based on progress  

### 5.3 Documentation Workflow
- Early drafts created in Google Docs  
- Final content migrated into GitHub Wiki  
- `/docs` folder for API, system, developer, and user manuals


## 6. Iteration Planning Overview
The project was divided into six planned iterations:

1. **Iteration 1:** Project initialization, repo setup, core flow mapping, and database planning.  
2. **Iteration 2:** Tech stack finalization, workflow standards, documentation structure.  
3. **Iteration 3:** Core user flow development (Auth, Quiz, About, Knowledge).  
4. **Iteration 4:** Personalization, AI integration, match history, admin tools.  
5. **Iteration 5:** Trust, security, ingredient intelligence, mobile responsiveness.  
6. **Iteration 6:** Final MVP delivery (Hub, UV alert, Notifications), polish, documentation.

Each iteration includes clearly defined objectives, deliverables, and milestones to ensure the project moves forward smoothly.


## 7. Risk & Mitigation Planning
### Identified Risks
- AI dependency causing unpredictable output  
- Data inconsistency during rapid feature expansion  
- UI responsiveness issues across screen sizes  
- Authentication/OAuth configuration errors  
- Time constraints due to academic schedule

### Planned Mitigations
- Unified schemas for all AI outputs  
- Seed scripts for consistent demo data  
- Early responsive design testing  
- Shared environment variable templates  
- Tight iteration scopes and weekly reviews


## 8. Success Criteria
- Fully functional skincare recommendation platform (MVP+)  
- Fully responsive user interface across all devices  
- Clean API with stable contracts and documented endpoints  
- AI-assisted features working consistently (scanner, ingredient fallback)  
- User trust features: TOS, password rules, transparency pages  
- End-to-end documentation in `/docs`  
- Deployment on Vercel + Render with working production environment

