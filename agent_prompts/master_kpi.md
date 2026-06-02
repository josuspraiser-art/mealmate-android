# MealMate Master Key Performance Indicators (KPIs)

This document contains the Master Key Performance Indicators (KPIs) and their corresponding validation functions for the **MealMate** application. It serves as the primary reference for quality assurance and feature validation.

---

## 📌 Table of Contents

- [Module 1: Grocery List Management](#module-1-grocery-list-management)
  - [FR-001: Grocery List - Create Ingredient](#fr-001-grocery-list---create-ingredient)
  - [FR-002: Grocery List - Edit Ingredient](#fr-002-grocery-list---edit-ingredient)
  - [FR-003: Grocery List - Delete Ingredient](#fr-003-grocery-list---delete-ingredient)
  - [FR-004: Grocery List - Ingredient Reusability](#fr-004-grocery-list---ingredient-reusability)
- [Module 2: Recipe Management & Calculations](#module-2-recipe-management--calculations)
  - [FR-005: Recipe - Create Recipe](#fr-005-recipe---create-recipe)
  - [FR-006: Recipe - Edit Recipe](#fr-006-recipe---edit-recipe)
  - [FR-007: Recipe - Delete Recipe](#fr-007-recipe---delete-recipe)
  - [FR-008: Recipe Macro Calculation](#fr-008-recipe-macro-calculation)
- [Module 3: Meal Planning](#module-3-meal-planning)
  - [FR-009: Meal Planner - Daily View](#fr-009-meal-planner---daily-view)
  - [FR-010: Meal Planner - Weekly View](#fr-010-meal-planner---weekly-view)
  - [FR-011: Meal Planner - Remove Meal Assignment](#fr-011-meal-planner---remove-meal-assignment)
- [Module 4: Macro Tracking](#module-4-macro-tracking)
  - [FR-012: Macro Tracking - Meal Level](#fr-012-macro-tracking---meal-level)
  - [FR-013: Macro Tracking - Daily Level](#fr-013-macro-tracking---daily-level)
  - [FR-014: Macro Tracking - Weekly Level](#fr-014-macro-tracking---weekly-level)
- [Module 5: System Data Integrity](#module-5-system-data-integrity)
  - [FR-015: Data Integrity and Validation Rules](#fr-015-data-integrity-and-validation-rules)

---

## Module 1: Grocery List Management

### FR-001: Grocery List - Create Ingredient

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 1 | Create ingredient with valid data | Validate ingredient is created when Ingredient Name, Calories, Protein, Carbohydrates, and Fat are provided |
| 2 | Mandatory ingredient name validation | Validate ingredient creation fails when Ingredient Name is empty |
| 3 | Mandatory calories validation | Validate ingredient creation fails when Calories value is not provided |
| 4 | Mandatory protein validation | Validate ingredient creation fails when Protein value is not provided |
| 5 | Mandatory carbohydrates validation | Validate ingredient creation fails when Carbohydrates value is not provided |
| 6 | Mandatory fat validation | Validate ingredient creation fails when Fat value is not provided |
| 7 | Ingredient persistence | Validate created ingredient is stored and displayed in Grocery List |
| 8 | Ingredient availability for recipes | Validate newly created ingredient is available for recipe ingredient selection |

### FR-002: Grocery List - Edit Ingredient

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 9 | Update ingredient name | Validate ingredient name can be modified and saved successfully |
| 10 | Update ingredient nutritional values | Validate Calories, Protein, Carbohydrates, and Fat values can be modified and saved |
| 11 | Updated ingredient persistence | Validate updated ingredient values persist after reload or refresh |
| 12 | Recipe macro recalculation trigger | Validate recipe macros recalculate automatically when ingredient values change |
| 13 | Mandatory field enforcement during edit | Validate mandatory ingredient fields cannot be cleared during update |

### FR-003: Grocery List - Delete Ingredient

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 14 | Delete unused ingredient | Validate ingredient is deleted successfully when not used by any recipe |
| 15 | Recipe dependency detection | Validate system identifies ingredient usage within one or more recipes before deletion |
| 16 | Deletion confirmation enforcement | Validate deletion requires explicit user confirmation |
| 17 | Ingredient removal validation | Validate deleted ingredient no longer exists in Grocery List |
| 18 | Impacted recipe handling | Validate recipes referencing deleted ingredients are marked invalid or require correction |

### FR-004: Grocery List - Ingredient Reusability

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 19 | Reuse ingredient across recipes | Validate single ingredient can be assigned to multiple recipes |
| 20 | Shared ingredient reference integrity | Validate all recipes reference the same ingredient record |
| 21 | Shared ingredient update propagation | Validate ingredient updates are reflected across all associated recipes |

---

## Module 2: Recipe Management & Calculations

### FR-005: Recipe - Create Recipe

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 22 | Create recipe with valid data | Validate recipe is created successfully with Recipe Name and at least one ingredient |
| 23 | Mandatory recipe name validation | Validate recipe creation fails when Recipe Name is empty |
| 24 | Minimum ingredient validation | Validate recipe creation fails when no ingredient is selected |
| 25 | Grocery List ingredient selection validation | Validate only ingredients from Grocery List can be added to recipe |
| 26 | Ingredient quantity validation | Validate quantity is required for every selected ingredient |
| 27 | Recipe persistence | Validate created recipe is stored and displayed in recipe list |
| 28 | Recipe planner availability | Validate created recipe becomes available for meal planning assignment |

### FR-006: Recipe - Edit Recipe

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 29 | Update recipe name | Validate recipe name can be modified and saved |
| 30 | Add ingredient to recipe | Validate additional ingredients can be added to an existing recipe |
| 31 | Remove ingredient from recipe | Validate existing ingredients can be removed from a recipe |
| 32 | Modify ingredient quantity | Validate ingredient quantities can be updated successfully |
| 33 | Recipe update persistence | Validate recipe modifications persist after save operation |
| 34 | Recipe macro recalculation | Validate recipe macro values recalculate after any recipe modification |
| 35 | Meal planner synchronization | Validate dependent meal planner macro totals update after recipe changes |

### FR-007: Recipe - Delete Recipe

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 36 | Delete recipe | Validate recipe can be deleted successfully |
| 37 | Meal plan dependency validation | Validate system detects active meal plan assignments before recipe deletion |
| 38 | Recipe deletion confirmation | Validate recipe deletion requires explicit user confirmation |
| 39 | Recipe removal validation | Validate deleted recipe no longer appears in recipe list |
| 40 | Meal assignment cleanup | Validate meal plan assignments referencing deleted recipe are removed |

### FR-008: Recipe Macro Calculation

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 41 | Calories calculation accuracy | Validate recipe calories equal aggregated ingredient calories based on quantities |
| 42 | Protein calculation accuracy | Validate recipe protein equals aggregated ingredient protein values based on quantities |
| 43 | Carbohydrate calculation accuracy | Validate recipe carbohydrates equal aggregated ingredient carbohydrate values based on quantities |
| 44 | Fat calculation accuracy | Validate recipe fat equals aggregated ingredient fat values based on quantities |
| 45 | Calculation consistency | Validate repeated calculations produce identical results for unchanged data |
| 46 | Real-time macro update | Validate recipe macro values update immediately after ingredient changes |

---

## Module 3: Meal Planning

### FR-009: Meal Planner - Daily View

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 47 | Daily planner date selection | Validate user can select and view any planner date |
| 48 | Breakfast recipe assignment | Validate recipe can be assigned to Breakfast meal slot |
| 49 | Lunch recipe assignment | Validate recipe can be assigned to Lunch meal slot |
| 50 | Snacks recipe assignment | Validate recipe can be assigned to Snacks meal slot |
| 51 | Dinner recipe assignment | Validate recipe can be assigned to Dinner meal slot |
| 52 | Meal assignment persistence | Validate meal assignments persist after application reload |
| 53 | Meal replacement functionality | Validate assigned recipe can be replaced with another recipe |
| 54 | Daily planner display accuracy | Validate assigned recipes appear in correct meal slots and dates |

### FR-010: Meal Planner - Weekly View

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 55 | Weekly planner availability | Validate weekly planner displays seven consecutive days |
| 56 | Weekly meal assignment | Validate recipes can be assigned to meal slots across all days |
| 57 | Weekly assignment persistence | Validate weekly assignments persist after save and refresh |
| 58 | Multi-day recipe planning | Validate recipes can be assigned independently across multiple days |
| 59 | Daily and weekly data consistency | Validate daily view and weekly view display identical planner data |

### FR-011: Meal Planner - Remove Meal Assignment

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 60 | Remove assigned recipe | Validate assigned recipe can be removed from any meal slot |
| 61 | Assignment removal persistence | Validate removed assignment remains deleted after reload |
| 62 | Daily macro refresh after removal | Validate daily macro totals recalculate immediately after assignment removal |
| 63 | Weekly macro refresh after removal | Validate weekly macro totals recalculate immediately after assignment removal |

---

## Module 4: Macro Tracking

### FR-012: Macro Tracking - Meal Level

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 64 | Meal calories display | Validate meal slot displays assigned recipe calorie total |
| 65 | Meal protein display | Validate meal slot displays assigned recipe protein total |
| 66 | Meal carbohydrates display | Validate meal slot displays assigned recipe carbohydrate total |
| 67 | Meal fat display | Validate meal slot displays assigned recipe fat total |
| 68 | Meal macro accuracy | Validate displayed meal macros exactly match recipe macro calculations |

### FR-013: Macro Tracking - Daily Level

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 69 | Daily calories aggregation | Validate daily calories equal sum of Breakfast, Lunch, Snacks, and Dinner calories |
| 70 | Daily protein aggregation | Validate daily protein equals sum of all meal protein values |
| 71 | Daily carbohydrates aggregation | Validate daily carbohydrates equal sum of all meal carbohydrate values |
| 72 | Daily fat aggregation | Validate daily fat equals sum of all meal fat values |
| 73 | Daily recalculation trigger | Validate daily macro totals refresh automatically after meal plan updates |

### FR-014: Macro Tracking - Weekly Level

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 74 | Weekly calories aggregation | Validate weekly calories equal sum of all planned meal calories across seven days |
| 75 | Weekly protein aggregation | Validate weekly protein equals sum of all planned meal protein values across seven days |
| 76 | Weekly carbohydrates aggregation | Validate weekly carbohydrates equal sum of all planned meal carbohydrate values across seven days |
| 77 | Weekly fat aggregation | Validate weekly fat equals sum of all planned meal fat values across seven days |
| 78 | Weekly recalculation trigger | Validate weekly macro totals refresh automatically after planner modifications |

---

## Module 5: System Data Integrity

### FR-015: Data Integrity and Validation Rules

| Sr. No. | KPI | Validation Function |
| :---: | :--- | :--- |
| 79 | Empty ingredient name prevention | Validate ingredient records cannot be saved with empty names |
| 80 | Empty recipe name prevention | Validate recipe records cannot be saved with empty names |
| 81 | Recipe ingredient reference integrity | Validate recipes cannot reference deleted or non-existent ingredients |
| 82 | Meal planner recipe reference integrity | Validate meal planner cannot reference deleted or non-existent recipes |
| 83 | Non-negative macro value validation | Validate Calories, Protein, Carbohydrates, and Fat values cannot be negative |
| 84 | Ingredient quantity enforcement | Validate ingredient quantity is mandatory for every recipe ingredient |
| 85 | Empty daily planner calculation | Validate daily macro totals equal zero when no meals are assigned |
| 86 | Partial weekly planner calculation | Validate weekly totals aggregate only planned meals without calculation errors |
| 87 | Duplicate ingredient handling | Validate duplicate ingredient names do not corrupt recipe relationships |
| 88 | Cross-feature data consistency | Validate Grocery List, Recipes, Meal Planner, and Macro Tracking remain synchronized after create, update, and delete operations |
