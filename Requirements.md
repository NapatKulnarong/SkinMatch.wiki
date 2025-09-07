# Requirements  
_Last updated: Sep 8, 2025_

---

## Functional Requirements
- Graphic interface for visitors to explore features and learn about the platform.  
- User authentication with email/password (with optional future Google OAuth login).  
- Each user must have a profile page containing skin type and skin concerns.  
- Users can input their skin type and main concerns to generate personalized recommendations.  
- System analyzes and compares skincare product ingredients for compatibility.  
- Users can view recommended products based on their profile and ingredient analysis.  
- Users can plan, save, and update personalized skincare routines.  
- Ingredient Guidance section to educate users on safe vs. harmful ingredients.  
- Optional Similar Product Finder to help users compare alternatives.  
- Optional Affiliate Integration to link recommended products to shopping platforms (e.g., Shopee, Lazada, Amazon).  
- Activity/feedback loop where users can rate recommendations and provide feedback to improve the system.  
- Admin/Expert role can contribute curated FAQs, expert tips, and disclaimers.  

---

## Non-functional Requirements
- Portable: Can run on MacOS, Windows, and Linux.  
- Frontend: React + TailwindCSS for responsive and modern UI.  
- Backend: Django Ninja Extra (built on Django for ORM, authentication, middleware).  
- Database: PostgreSQL with JSONB support for flexible ingredient storage.  
- Deployment:  
  - Frontend on Vercel  
  - Backend on Render (Dockerized)  
  - Database on Render with daily backups  
- CI/CD with GitHub Actions to automate testing, linting, and deployment.  
- Scalable: support growing user base with future integration of machine learning for smarter recommendations.  
- Secure: ensure user data privacy and follow ethical guidelines (clear disclaimers, not a medical diagnosis).  