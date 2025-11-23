# User Stories

This section outlines the primary user stories guiding the SkinMatch MVP. Each story describes what the user wants, why they want it, and which core system features support it. These stories shaped the planning and development across Iterations 1–6.

## Core User Stories

### **1. Skin Profile Setup**
**As a user, I want** to input my skin type and main concerns  
**so that** the system can understand my needs and personalize recommendations.

**Acceptance Criteria**
- User can answer a structured quiz (7 questions).  
- Skin type & concerns are saved to the database.  
- User can update this information at any time from the Account page.  


### **2. Personalized Routine Generator**
**As a user, I want** the website to create a skincare routine tailored to my skin  
**so that** I know which products and steps I should follow each day.

**Acceptance Criteria**
- System generates AM/PM routine steps.  
- Routine updates automatically if the user retakes the quiz or changes profile.  
- Routine is shown in the Result page and Skin Facts personalization area.  


### **3. Product Recommendations**
**As a user, I want** skincare product suggestions that match my skin and concerns  
**so that** I can easily discover safe and effective products.

**Acceptance Criteria**
- Recommendations are filtered by skin type, concerns, and ingredient compatibility.  
- Results ranked by suitability, popularity, and ingredient safety.  
- Clicking a product opens a detail page with full ingredient breakdown.  


### **4. Ingredient Intelligence**
**As a user, I want** clear guidance on ingredients in products  
**so that** I understand what is beneficial or risky for my skin.

**Acceptance Criteria**
- Ingredient Quick Search with autocomplete and trending items.  
- Instant Scanner reads product labels (OCR) and shows ingredient insights.  
- AI fallback provides explanations for unknown ingredients.  


### **5. Skin Knowledge & Fact Check**
**As a user, I want** to learn more about skincare topics  
**so that** I can make informed decisions about my routine.

**Acceptance Criteria**
- Users can browse articles, spotlights, and trending topics.  
- Fact-check system gives simple explanations for common skincare claims.  
- Personalized content surfaces based on quiz/profile data.  


### **6. Product Reviews & Ratings**
**As a user, I want** to read and write reviews  
**so that** I can share my experience and see community opinions.

**Acceptance Criteria**
- Logged-in users can leave ratings (1–5 stars) with optional comments.  
- Average product rating updates in real-time.  
- Reviews appear on product detail pages and influence community rankings.  


### **7. Notifications & UV Alerts**
**As a user, I want** important skincare updates  
**so that** I can protect my skin and stay informed.

**Acceptance Criteria**
- UV Alert notifies the user when UV index is high.  
- Notification Center displays unread messages (badge + dropdown).  
- Notifications relate to UV levels, new content, personalized picks, etc.


### **8. Account Management**
**As a user, I want** to manage my personal information  
**so that** my preferences, quiz history, and settings stay organized.

**Acceptance Criteria**
- Users can edit profile, change password, and manage preferences.  
- Users can revisit past quiz sessions in Match History.  
- Password policy ensures strong and secure authentication.


### **9. Affiliate & Shopping Convenience**
**As a user, I want** quick access to purchase trusted products  
**so that** I can easily buy recommended items.

**Acceptance Criteria**
- Product pages include external shopping links (Shopee, Lazada, etc.).  
- Clicking a link opens the shop platform in a new tab.  
