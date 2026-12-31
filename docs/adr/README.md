# Decision records

One file per decision: context, decision, alternatives. New ones take the next number and get a line here. When a decision is replaced, say so in both files.

## Data and nutrition

- [0001](0001-nutrition-data-source.md): Use USDA FoodData Central for nutrition data, not the dining site's own nutrition system
- [0002](0002-enrichment-pipeline.md): Enrich menu items in a batch job triggered by the scrape, not on request
- [0005](0005-eatery-scope.md): MVP scope is limited to AYCE dining halls, excluding cafes/carts/food courts
- [0007](0007-nutrition-per-100g-portion-deferred.md): Store nutrition per 100g; defer portion size to personalization
- [0010](0010-customizable-items.md): Expand customizable build-your-own items into fixed-plate protein variants
- [0014](0014-sugar-fiber-tracking.md): Track sugar and fiber alongside the existing four macros
- [0021](0021-production-menu-refresh-cron.md): Refresh production menu data via a Railway cron service, not the local Mac

## Crafted Meals

- [0003](0003-meal-crafting-algorithm.md): Craft meals with a deterministic optimizer; use the LLM only to polish output
- [0008](0008-meal-crafting-target.md): Per-meal target is daily goals divided by a flat meals_per_day, not a real schedule (**superseded by 0027 once anything is logged today**)
- [0009](0009-deterministic-preference-preranking.md): Rank crafted-meal candidates by rule-based preference fit before the LLM polish step
- [0012](0012-plate-role-portioning.md): Generate candidates from a benchmark protein/carb/vegetable plate model, not one item per dining-hall station
- [0017](0017-crafted-meals-caching.md): Cache GET /menus/today/crafted per (user, date) and parallelize its LLM calls (**cache contents changed by 0019**)
- [0019](0019-precompute-crafted-meals-for-every-period.md): Precompute crafted meals for every meal period, not just "now"
- [0027](0027-crafted-meals-in-a-tracking-first-app.md): Crafted Meals in a tracking-first app: sized to what's left today, optional surveys

## Preferences and surveys

- [0011](0011-food-preference-survey.md): Derive Soft Preference tags from a pairwise onboarding survey, not just free text (**no longer forced in onboarding, see 0027**)
- [0013](0013-station-survey.md): Add a per-eatery Station Survey, sourced live from the menu, alongside the hand-curated Food Preference Survey
- [0015](0015-eating-styles-registry.md): Add an Eating Style registry instead of one bespoke field per new preference category
- [0020](0020-common-foods-catalog-and-meal-preference-survey.md): Add a persisted Common Foods catalog and a Meal Preference Survey built on it
- [0031](0031-onboarding-and-goal-setting.md): Onboarding and goal setting: two short steps to the Diary, a Weekly Pace, and everything else deferred

## Diary and tracking

- [0004](0004-tracking-scope.md): Meal tracking is scoped to dining-hall food only (**superseded by 0024 (Logged Meals are still dining-hall-only)**)
- [0023](0023-diary-meal-sections.md): Diary days are split into four Meal Sections derived from the Menu Event; one Logged Meal per Menu Event
- [0024](0024-quick-add-entries.md): Quick Add Entries: user-entered calories for food outside the dining halls
- [0025](0025-exercise-entries-and-net-calories.md): Exercise Entries: activity + duration with an estimated burn, added to the day's budget
- [0026](0026-weight-log-and-progress.md): Weight log and the Progress screen
- [0030](0030-add-food-flow.md): Add-food flow: section-aware hall picker, one-tap add at one portion, recents matched on today's menu
- [0032](0032-streaks-day-completion-and-reminders.md): Streaks, day completion and reminders on web: a quiet Logging Streak, no Complete Day, no reminders yet, installable as a PWA
- [0034](0034-add-food-portion-picker.md): Add Food: tap a food to pick its portion before adding

## Admin and metrics

- [0016](0016-admin-panel-for-nutrition-corrections.md): Add a same-origin admin panel for correcting NutritionMatch/DietTag by hand (**portion units superseded by 0022**)
- [0022](0022-admin-editable-portion-units.md): Let the admin override a food's portion unit, stored separately from its NutritionMatch
- [0028](0028-success-metrics-and-first-party-instrumentation.md): Success metrics for the tracking pivot, derived first-party on the server

## Navigation and design

- [0029](0029-navigation-bottom-tabs.md): Navigation: Diary is home, four bottom tabs, no global "+"
- [0033](0033-editorial-for-a-tracker.md): Editorial for a tracker: three bounded exceptions, tap-not-swipe rows, bars not rings
- [0035](0035-logged-out-positioning.md): Logged-out positioning: "Your dining-hall food diary", name stays Cornell Dining

## Platform

- [0006](0006-stack-migration-from-nextjs.md): Migrated off the original Next.js/Supabase scaffold to FastAPI + React Native
- [0018](0018-session-cookie-and-csrf-hardening.md): Harden session cookies and add CSRF defense-in-depth before first deploy
