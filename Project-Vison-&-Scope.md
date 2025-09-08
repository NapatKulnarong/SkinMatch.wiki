# SkinMatch  
**“Your Skin, Your Match, Your Best Care!”**

---

## 1. Background
Many individuals face skin irritation or undesirable results when using multiple skincare products together, often due to a lack of understanding about ingredient compatibility.  
This system is designed to empower users to make informed choices, minimizing the risk of adverse reactions and optimizing skincare routines for better results.  

**Target audience:** skincare enthusiasts and individuals with specific concerns seeking safer, more effective routines.

---

## 2. Stakeholders
- **End Users**: Individuals seeking to build safe, compatible skincare routines.  
- **Skincare Product Manufacturers**: Brands whose products may appear in analyses or recommendations.  
- **Healthcare Experts/Consultants**: Dermatologists and skincare professionals who can provide content or consultation.  

*(Removed “Project Team” since that is internal, not a stakeholder.)*

---

## 3. Objective
Provide a comprehensive, user-friendly platform for personalized skincare recommendations based on ingredient analysis.  

The system will:  
- Analyze and compare product ingredients.  
- Recommend suitable products.  
- Allow users to plan and track skincare routines.  
- Provide expert consultation resources.  
- Ensure legal/ethical compliance and disclaimers.  

---

## 4. Details of Implementation

### 4.1 Proposed Features (User Stories)

**Skin Profile Setup**  
As a user, I want to input my skin type (e.g., oily, dry, combination, sensitive) and my main concerns (e.g., acne, wrinkles, dark spots) so that the system can personalize recommendations for me.  

**Ingredient Guidance**  
As a user, I want to learn which skincare ingredients are beneficial or harmful for my skin type and concerns, so I can make informed product choices.  

**Personalized Routine Generator**  
As a user, I want the website to suggest a daily/weekly skincare routine (cleanser, toner, moisturizer, sunscreen, treatments, etc.) that fits my skin profile and concerns.  

**Product Recommendations**  
As a user, I want to see a list of skincare products that contain the recommended ingredients, so I know what to buy.  

**Similar Product Finder (Optional)**  
As a user, I want to find alternatives with similar ingredients, so I can compare prices or availability.  

**Future Affiliate Integration**  
As a user, I want product links to online shopping platforms (e.g., Shopee, Lazada, Amazon), so I can easily purchase recommended products.  

*(As developers, this also creates a future opportunity to generate revenue via affiliate programs.)*  

**Continuous Improvement**  
As a user, I want the recommendations to get smarter over time, using feedback and analytics.  

---

### 4.2 Technology Stack
- **Frontend**: Next.js + TailwindCSS  
- **Backend**: Django Ninja Extra  
  - Built on top of Django, integrates seamlessly with Django ORM, authentication, and middleware.  
  - Provides automatic API documentation (Swagger / ReDoc).  

- **Database**: PostgreSQL — use JSONB columns for flexible ingredient lists.  
  - PostgreSQL supports both structured and semi-structured data.  
  - Avoids complexity of maintaining two separate databases (PostgreSQL + MongoDB).  
  - Simpler maintenance, deployment, and backups.  

- **Deployment**:  
  - Frontend: Vercel  
  - Backend: Render (Dockerized service)  
  - Database: Self-hosted PostgreSQL on Render with daily backups  
  - CI/CD: GitHub Actions  

---

### 4.3 Legal and Ethical Considerations
- Provide clear disclaimers: recommendations are informational, not medical diagnosis.  
- Ensure data privacy for users.  
- Cite sources for expert content.  

---

## 5. Project Milestones

**Milestone 1 (Weeks 1–2): Foundations**  
- Setup repo, CI/CD, database schema.  
- Implement Ingredient & Compatibility Checker (manual entry).  
- *Deliverable*: working input form + compatibility output.  

**Milestone 2 (Weeks 3–4): Finder + Recommendations**  
- Implement Similar Product Finder.  
- Implement Personalized Recommendations (rule-based).  
- *Deliverable*: recommendations working in UI.  

**Milestone 3 (Week 5): Routine Planner + Analytics**  
- Routine planner (CRUD).  
- Feedback capture + analytics dashboard.  
- *Deliverable*: dashboard + routine demo.  

**Milestone 4 (Week 6): Upload + Experts (Optional/MVP+)**  
- Upload Ingredient List (manual text/OCR stub).  
- Expert Consultation content (FAQ + contact form).  
- *Deliverable*: end-to-end MVP with all features aligned to user stories.  

---

## 6. Conclusion
SkinMatch will empower users to build informed skincare routines by combining ingredient analysis, personalized recommendations, and routine planning.  

Optional expert content and analytics-driven improvements will make it a valuable resource for skincare enthusiasts and those with specific concerns.  

Legal and ethical safeguards ensure user safety, while the streamlined tech stack (React, Django Ninja Extra, PostgreSQL, Vercel/Render) makes the system practical to develop and deploy within the course timeline.  
