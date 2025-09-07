_Last updated: Sep 8, 2025_

---

## Top priority features

| Feature                   | Explanation                                                                 | Use Cases                                                                                                                                                    |
|---------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Skin Profile Setup        | User can create a profile with skin type and main concerns.                 | When a user registers or edits their profile, the system stores their skin type (e.g., oily, dry, sensitive) and concerns (e.g., acne, wrinkles) in the DB. |
| Ingredient Guidance       | User can view safe vs. harmful ingredients for their profile.               | When a user searches or selects an ingredient, the system checks compatibility rules and displays guidance in the interface.                                 |
| Personalized Routine      | User receives daily/weekly skincare routine suggestions.                    | After saving a skin profile, the system generates a suggested routine (cleanser, moisturizer, sunscreen, treatments) and renders it on the UI.              |
| Product Recommendations   | User can see recommended products based on their profile & ingredients.     | The application queries the database for products matching the profile and returns a ranked list of options.                                                |
| Search/Filter Products    | User can search and filter for specific skincare products.                   | When the user enters a keyword or filter, the system queries the product DB and displays results dynamically.                                                |
| Similar Product Finder    | User can find alternatives with similar ingredients.                        | The system analyzes ingredient lists of products and suggests similar items for comparison.                                                                  |
| Routine Planner (CRUD)    | User can add, update, and remove items from their skincare routine.          | When a user modifies their routine, changes are saved to the database and reflected in the planner dashboard.                                                |
| Feedback & Analytics      | User can give feedback on routines/recommendations; system learns over time.| After completing a routine, users rate effectiveness; system stores data to improve recommendations with analytics.                                          |
| Affiliate Integration     | User can buy recommended products via external links.                       | Product recommendation cards include affiliate links (Shopee, Lazada, Amazon); clicking redirects to shopping platforms.                                     |
| Expert Content (Optional) | User can access dermatologist-approved FAQs and tips.                       | Experts/admins can publish curated content in the database, which is displayed as FAQs or consultation resources in the app.                                |