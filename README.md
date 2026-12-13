# smart-recipe-recommender
An AI-powered recipe recommendation system that suggests dishes based on available ingredients, dietary preferences, and cooking time.
# 🍲 Smart Recipe Recommender

## Summary
**Smart Recipe Recommender** is an AI-powered system that recommends dishes to users based on the ingredients available in their kitchen, their dietary preferences, and their available cooking time. The goal of this project is to simplify everyday cooking decisions and reduce household food waste.

## Background
Many people have various ingredients sitting in their fridge or pantry, yet they struggle to figure out what good, tasty meals they can make with them. Additionally, a lack of meal planning often leads to significant food waste. To solve this problem, there was a need for a smart system that analyzes available items and instantly suggests suitable recipes.

## Data and AI Techniques
* **Data Source:** This project uses a structured dataset containing recipes, ingredient lists, and preparation times.
* **AI & Algorithms:**
  * **Content-Based Filtering:** Used to compare user-entered ingredients against the ingredients of recipes in the dataset.
  * **TF-IDF (Term Frequency-Inverse Document Frequency) & Cosine Similarity:** Used to convert ingredient text into numerical vectors to find and rank the closest matching recipes.

## How it is used
Using the system is simple and straightforward:
1. The user enters the ingredients they currently have on hand (e.g., chicken, tomatoes, onions, rice) into the application interface.
2. Optionally, the user selects a meal category or maximum preparation time.
3. Within seconds, the system displays a list of the best matching recipes, any additional ingredients needed, and step-by-step cooking instructions.

## Challenges
* **Data Cleaning:** Standardizing different naming conventions for the same ingredient (e.g., "tomato" vs. "fresh tomatoes") and unifying measurement units across recipes was a major challenge.
* **Handling Missing Ingredients:** Fine-tuning the algorithm to still provide accurate results and suggest close substitutes when a user is missing one or two key ingredients required extra optimization.

## What next
In the future, the following features are planned for this project:
* **Image Recognition:** Allowing users to take and upload a photo of their fridge or vegetables so the system can automatically detect ingredients.
* **Nutritional Information:** Adding calories, protein, and other nutritional details alongside every recipe.
* **Personalized Recommendations:** Incorporating user taste preferences and cooking history to offer more tailored meal suggestions.

## Acknowledgments
* **Elements of AI / Building AI Course:** For teaching the foundational concepts of artificial intelligence and providing the project template.
* **Open-Source Datasets and Libraries:** Thanks to the Python, Scikit-learn, and Pandas communities whose tools made building this model possible.
