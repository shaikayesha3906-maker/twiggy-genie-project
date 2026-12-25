# ARCHITECTURE - Twiggy Genie

## Overview
Twiggy Genie is a console based food ordering system written in C.
User inputs city, diet, allergy and budget. Program filters restaurants and shows matching dishes.

## Data Structure
- struct Restaurant: name, city, diet type, allergy info, dish name, price, rating
- All restaurant data is stored in an array in main.c
- No database, no external files needed

## Flow
1. User enters City
2. User enters Diet: Veg / Non-Veg / Jain / Vegan
3. User enters Allergy: Nuts / Dairy / Gluten / None
4. User enters Budget: Under 200 / 200-400 / Above 400
5. Program loops through all restaurants
6. If city + diet + allergy + budget all match, it shows that dish
7. If no match, shows "No matching dishes found"

## Filtering Logic
- City must match exactly
- Diet must match, or restaurant supports that diet
- If user has allergy, dish containing that allergy is skipped
- Price must be inside selected budget range

## Files
- main.c - All logic, data, filtering, input/output
- README.md - Project details and how to run

## Future Improvements
- Add more cities and restaurants
- Add sorting by price and rating
- Add web version with same filtering logic
