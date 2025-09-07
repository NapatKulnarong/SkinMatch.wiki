_Last updated: Sep 8, 2025_

---

## Top priority features

| Feature                   | Explanation                                                                 | Use Cases                                                                                                                                                    |
|---------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Skin Profile Setup        | User can create a profile with skin type and main concerns.                 | When a user registers or edits their profile, the system stores their skin type (e.g., oily, dry, sensitive) and concerns (e.g., acne, wrinkles) in the DB. |
| Personalized Routine      | User receives daily/weekly skincare routine suggestions.                    | After saving a skin profile, the system generates a suggested routine (cleanser, moisturizer, sunscreen, treatments) and renders it on the UI.              |
| Product Recommendations   | User can see recommended products based on their profile & ingredients.     | The application queries the database for products matching the profile and returns a ranked list of options.                                                |
| Feedback & Analytics      | User can give feedback on routines/recommendations; system learns over time.| After completing a routine, users rate effectiveness; system stores data to improve recommendations with analytics.                                          |
| Affiliate Integration     | User can buy recommended products via external links.                       | Product recommendation cards include affiliate links (Shopee, Lazada, Amazon); clicking redirects to shopping platforms.                                     |