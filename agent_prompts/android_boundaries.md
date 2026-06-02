# Android Implementation Boundaries - MealMate

This document defines the strict implementation boundaries for the Android application of **MealMate** based on the [Master KPI Document](file:///c:/Users/user/Josus/projects/MealMate_vc/agent_prompts/master_kpi.md). No features, technologies, architectures, or screens outside of this specification may be added by Agentic AI developers.

---

## 📌 Project Scope

MealMate is an offline-capable, macro-focused recipe management and meal planning Android application. The scope is strictly defined by five core modules:
1. **Grocery List Management** (Ingredient CRUD & dependency handling)
2. **Recipe Management & Calculations** (Recipe CRUD & macro calculations)
3. **Meal Planning** (Daily & Weekly scheduler)
4. **Macro Tracking** (Meal, Daily, and Weekly macro aggregation)
5. **System Data Integrity** (Validation rules, reference integrity, and constraints)

---

## 📌 Functional Boundaries

### 1. Grocery List Management (Ingredients)
* **Allowed Actions**:
  * Create ingredients with: `Ingredient Name` (String, unique/non-duplicate without corruption), `Calories` (Double/Float, >= 0), `Protein` (Double/Float, >= 0), `Carbohydrates` (Double/Float, >= 0), and `Fat` (Double/Float, >= 0).
  * Edit ingredient attributes (Name, Calories, Protein, Carbohydrates, Fat). Must trigger automated recalculation of macros in all associated recipes and meal plans.
  * Delete ingredients:
    * Require explicit user confirmation before deletion.
    * If unused, delete successfully.
    * If referenced by recipes, identify dependency, prevent corruption, and mark referencing recipes as invalid or require correction.
* **Constraints**:
  * Mandatory field validation: No empty names, no missing nutritional values.
  * Nutritional values must be non-negative (>= 0).
  * Duplicate names must not corrupt existing recipe relationships.

### 2. Recipe Management
* **Allowed Actions**:
  * Create recipe with: `Recipe Name` (String) and at least one ingredient selected from the Grocery List.
  * Define a mandatory, positive `Quantity` for each selected ingredient.
  * Edit recipe: Change name, add ingredients, remove ingredients, modify ingredient quantities.
  * Delete recipe:
    * Detect active meal plan assignments before deletion.
    * Require explicit user confirmation.
    * Remove referencing meal plan assignments upon deletion.
* **Calculations**:
  * Aggregate recipes' macros (`Calories`, `Protein`, `Carbohydrates`, `Fat`) in real-time as:
    $$\text{Recipe Macro} = \sum (\text{Ingredient Macro} \times \text{Quantity})$$
  * Calculations must update immediately and be consistent.

### 3. Meal Planning
* **Allowed Actions**:
  * **Daily View**: Date selection for any planner date; 4 distinct meal slots: `Breakfast`, `Lunch`, `Snacks`, and `Dinner`.
  * Assign recipes to meal slots; replace assigned recipes; remove assigned recipes.
  * **Weekly View**: Display 7 consecutive days. Assign recipes independently across all days and slots.
  * Maintain data consistency between daily view and weekly view.
  * Remove meal assignment: Recalculate daily and weekly macro totals instantly.

### 4. Macro Tracking
* **Allowed Actions**:
  * Display macros at:
    * **Meal Level**: Show calories, protein, carbs, and fat matching the recipe calculation.
    * **Daily Level**: Show sum of Breakfast, Lunch, Snacks, and Dinner. Default to 0 when no meals are assigned.
    * **Weekly Level**: Aggregate totals across the 7-day period (partial weekly planner sums planned meals only).
  * Auto-refresh daily and weekly macro totals instantly when meal planner or recipe/ingredient details change.

---

## 📌 UI Boundaries

* **Theme**: Support Dark Mode, screen rotation, responsive layout, and adaptive UI patterns according to Material Design 3.
* **Layouts**: Must render cleanly on different screen sizes (mobile and tablet formats).
* **Navigation**: Strictly limit navigation to the screens defined below.
* **Transitions**: Smooth state transitions (loading, empty state, success, error).

---

## 📌 Screen Boundaries

Only the following screens are allowed in the application:
1. **Grocery List / Ingredient Screen**: Displays list of ingredients. Forms/dialogs for creating, editing, and deleting ingredients (with dependency warning and confirmation).
2. **Recipe List Screen**: Displays all created recipes.
3. **Recipe Details/Form Screen**: Screen to create or edit a recipe, add/remove ingredients, edit quantities, and display real-time calculated macros. Shows validation warnings if ingredients are deleted/invalid.
4. **Daily Meal Planner Screen**: Screen with date selection, Breakfast/Lunch/Snacks/Dinner slots, buttons to assign/replace/remove recipes, and real-time daily macro progress indicators.
5. **Weekly Meal Planner Screen**: A grid or list showing 7 consecutive days with meal slots, weekly macro summary panel, and quick planning actions.

---

## 📌 Data Boundaries

* **Room Database**: Local SQL storage mapping the following entities and relations:
  * `Ingredient`: `id`, `name`, `calories`, `protein`, `carbohydrates`, `fat`.
  * `Recipe`: `id`, `name`.
  * `RecipeIngredientCrossRef`: `recipeId`, `ingredientId`, `quantity`.
  * `MealAssignment`: `id`, `date`, `slot` (enum/string: Breakfast, Lunch, Snacks, Dinner), `recipeId`.
* **Referential Integrity**:
  * If an ingredient is deleted, its mapping in `RecipeIngredientCrossRef` must either mark the recipe invalid or require correction.
  * If a recipe is deleted, cascade-delete or clear the associated `MealAssignment` records.
* **Validation Layer**:
  * Empty names (Ingredients, Recipes) are rejected at database/domain boundary.
  * Negative numbers for macros/quantities are rejected at UI validation and database constraint levels.

---

## 📌 Architecture Boundaries

The application must strictly adhere to **Clean Architecture** combined with **MVVM** (Model-View-ViewModel) or **MVI** (Model-View-Intent) pattern:
* **Presentation Layer**: Compose UI -> ViewModels. ViewModels hold state as `StateFlow` and expose events. No domain or repository logic directly in Composables.
* **Domain Layer**: Contains Use Cases (e.g., `GetRecipeMacrosUseCase`, `AddMealAssignmentUseCase`, `DeleteIngredientUseCase`) and Domain Entities.
* **Data Layer**: Room DAOs, SharedPreferences/DataStore, Repositories implementations.
* **Separation of Concerns**: UI must only observe UI state and trigger Intents/Events.

---

## 📌 Technology Boundaries

Only the following libraries/frameworks are approved. Any library not listed here is forbidden:
* **Programming Language**: Kotlin 100%. No Java code.
* **UI Framework**: Jetpack Compose, Material Design 3.
* **Architecture / DI**: Jetpack ViewModel, Kotlin Coroutines, Kotlin Flow / StateFlow, Dagger Hilt for Dependency Injection.
* **Local Storage**: Room Database for relational data, Jetpack DataStore (Preferences/Proto) for user configurations/preferences.
* **Networking**: Retrofit 2 & OkHttp (for future compatibility or if REST APIs are integrated, though not currently defined by KPIs).
* **Testing Frameworks**: JUnit 4/5, MockK / Mockito, Robolectric, Jetpack Compose Test Rules (for UI test coverage).

---

## 📌 Security Boundaries

* **Input Validation**: All user inputs (ingredient name, nutritional values, quantities, recipe names) must be filtered and validated before processing.
* **Database Security**: Ensure standard Room configurations prevent SQL injection.
* **Sensitive Data**: Access tokens, keys, or personal settings must be stored in Android Keystore / EncryptedSharedPreferences / Encrypted DataStore (if any are introduced later). No hardcoded credentials.

---

## 📌 Performance Boundaries

* **Recomposition**: Keep Composables focused, using `remember` and immutable state models to prevent unnecessary UI recompositions.
* **Database Threads**: All database operations (Room queries, writes) must run on `Dispatchers.IO` using Coroutines/Flows.
* **Pagination**: Use lazy layouts (`LazyColumn`, `LazyRow`) for ingredient and recipe lists to optimize memory.
* **Main Thread**: Main thread usage must be minimal. No ANR (App Not Responding) triggers.

---

## 📌 Testing Boundaries

* **Unit Testing**: 100% coverage target on Use Cases, ViewModels, and calculation helper logic (Macro Calculators).
* **Integration Testing**: Validate Room DAOs and database migrations.
* **UI Testing**: Test main user flows (Create ingredient -> Add to recipe -> Plan recipe -> Recalculate daily macros) using Compose UI Tests.
* **Code Coverage**: Target a minimum of 80% test coverage across the entire codebase.

---

## 📌 Out Of Scope

Any feature, technology, or interface not explicitly listed in the KPIs or bounds is out of scope. Forbidden examples include but are not limited to:
* **User Authentication & Profiles**: No Login, Register, or Multi-user support.
* **Cloud Sync**: No external database syncing (Firebase, AWS, etc.) unless specifically requested.
* **Social / Sharing**: No sharing recipes with friends, social feeds, or community reviews.
* **AI Recipe Generation**: No auto-generating recipes from pictures or text prompts.
* **Push Notifications**: No notifications or alerts (FCM is not required by current KPIs).
* **WorkManager / Sync Services**: No background sync workers.
* **Shopping Cart / Store Integration**: No ordering ingredients online.

---

## 📌 Agent Rules

1. **No Placeholders**: Never write `TODO()` or stub classes in production code. Provide fully compilable, clean code.
2. **No Extrapolations**: Do not add extra attributes to ingredients (like category, barcode, image URL) or recipes (like cooking time, difficulty, chef name) unless they are added to the Master KPI document first.
3. **Boundary Verification**: Before committing a change, verify it does not violate these bounds or introduce unlisted third-party packages.
