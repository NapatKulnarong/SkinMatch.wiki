# Use Cases

_Last updated: Nov 2025_

Below are the top-priority features of SkinMatch and the main use cases they support.  
These use cases represent the core interactions expected from real users in the MVP and guide the system design across all iterations.

---

## **Top Priority Features & Use Cases**

| Feature | Explanation | Use Cases |
|--------|-------------|-----------|
| **Skin Profile Setup** | Users create a profile with their skin type and primary concerns. | • When a new user signs up, they complete a 7-step skin quiz.<br>• User selections (oily/dry/sensitive, acne, dark spots, wrinkles) are stored in the database.<br>• Users can update their skin profile later in the Account page. |
| **Personalized Routine** | System generates a daily/weekly skincare routine tailored to their skin needs. | • After saving a skin profile, the system generates AM/PM steps (cleanser → toner → moisturizer → sunscreen → treatments).<br>• User views routine breakdown inside the Quiz Result or Skin Facts personalized section.<br>• Routine updates when the user edits their profile or retakes the quiz. |
| **Product Recommendations** | Users receive product suggestions matched to their skin type, concerns, and compatible ingredients. | • System filters the product database using skin profile rules and ingredient compatibility.<br>• Ranked product list displayed in Quiz Result, Skincare Hub, or personalized content carousels.<br>• User selects product to view detail page, ingredient breakdown, and shopping links. |
| **Feedback & Analytics** | Users can give feedback on routines/products; system improves recommendations over time. | • After trying a product/routine, user submits a rating or comment.<br>• Stored feedback contributes to popularity ranking, personalized carousels, and future improvements.<br>• Admin can view analytics in the backend to adjust content or recommendations. |
| **Affiliate Integration** | Users can purchase recommended products through external shopping links. | • Product detail cards include affiliate links (Shopee, Lazada, Amazon).<br>• User clicks the link and is redirected to the purchasing platform.<br>• Future enhancement: tracking outgoing clicks for analytics. |
