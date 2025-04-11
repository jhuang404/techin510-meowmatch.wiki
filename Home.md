#4/11 meeting note

##Decisions & Tasks:
UI Design (Figma)|web development|API database collection|ML Smart Recommendation Engine|User Testing & Feedback Integration

##Features, Changes, Questions:

###Features:

**User Profile & Cat Data Collection Module**
 -entry page for cat profile input:
name, age, weight, breed, health issues, activity level, preference(wet/dry), budget.
using Q&A and keyword selection as Interactive method 

**Smart Recommendation Engine with Food & Ingredient Database**
Design a simple rules-based system or integrate ML logic to match cat profiles with food types.
Create scoring logic for best-match products based on health needs and user preferences.
Create a structured database of cat foods and canned products:
nutrition details, ingredients, texture types, flavor, and brand metadata.

-a best-match product list with Interactive filter.
-a product details page interface to place product details data.

###questions: 
The placement of preference feature and the way to link to memory data.

##Timeline:

Week 2: Discovery & Planning| Map user journey and define product features| Draft basic information architecture and page flows

week 3: Low-Fidelity UX Design|Design structure and test layout ideas |Sketch wireframes for core screens (profile input, food list, recommendations, dislike log)| Design low-fidelity Figma prototypes|Begin database schema planning for product and profile data

week 4: Data Integration| Build initial food product database with 30–50 common canned food items|Add backend data mock (JSON or Firebase/Express) |Build recommendation logic (rules-based)

week 5: Basic Functionality&Smart Logic| Set up project structure (React/Vue via Cursor)|Build static food listing and detail views

week 6: hifi & web-page development|Design high-fidelity UI mockups|Use Cursor to generate front-end code from Figma| Implement flavor rejection tracker 

week 7: User Testing & Iteration | Improve UX based on feedback | Conduct usability testing (5–10 users, ideally cat owners)| Refine recommendation output logic and UI clarity| Iterate UI details and responsive layouts 

##challenges:
1. Data Accuracy & Food Information Sources
Difficulty in collecting complete and standardized ingredient/nutrition information across brands.
Need to ensure compliance with AAFCO or other pet food labeling standards.
2. Personalization Algorithm
Designing an effective matching logic that takes into account cat health needs, preferences, and rejected flavors may require trial-and-error and domain knowledge (e.g., feline nutrition).
3. Scalability of Database
If more brands and products are added, the UI/UX and performance of the search and comparison feature may need optimization.



