# Maestro regression tests (TC-31)

Automated UI tests for the Krunchy Android app, written with [Maestro](https://maestro.dev).
They cover test case **TC-31** (regression) from the Krunchy Test Case Docs and run on a real phone
(Samsung Galaxy A54) from Maestro Studio on Windows.

## Files

| File | What it checks |
|---|---|
| `open_krunchy.yaml` | Helper used by every test: opens Krunchy from the phone's app search and goes to the Recent screen |
| `TC31_01_search.yaml` | Recent search finds a recipe by name, and shows nothing for a word with no match |
| `TC31_02_list_grid_filter.yaml` | List and Grid views, category chips, and Filter |
| `TC31_03_open_recipe.yaml` | Opens a saved recipe and switches between Ingredients and Steps |
| `TC31_04_tabs.yaml` | The bottom tabs (Collections, Shopping, Shared, Recent) all open |
| `TC31_05_bad_input_empty_text.yaml` | Bad input: "Paste the recipe" with empty text does not import anything |
| `TC31_06_collections.yaml` | An empty collection name is refused, then a test collection is created |
| `TC31_07_collection_menu.yaml` | Renames, shares and deletes the test collection from its settings |
| `TC31_08_add_recipe_by_text.yaml` | Adds a recipe by pasting text (uses 1 free import) |

## Latest run (Dec 23, 2026, Samsung Galaxy A54)

| Result | Tests |
|---|---|
| Passed | 01 to 06, 08 |
| Failed | 07: collection settings shows "Leave collection" for the owner's own collection ([bug #5](https://github.com/Maor87/Krunchy-Mobile-App/issues/5)) |

Not automated yet: sign up, sign in, log out and Forgot password (need a test account password),
add by link (blocked by [bug #3](https://github.com/Maor87/Krunchy-Mobile-App/issues/3)), servings,
language switch, and opening a shared link on a second phone. Photo scanning and the Clock app timers stay manual.

## How to run

1. Install [Maestro Studio](https://docs.maestro.dev/getting-started/maestro-studio-desktop) (or the Maestro CLI).
2. Plug in an Android phone with USB debugging on, with Krunchy installed and signed in.
3. Open this `maestro` folder in Maestro Studio and press **Run All Tests**, or run `maestro test maestro/` with the CLI.

Run `TC31_06` before `TC31_07`, because 07 renames and deletes the collection that 06 creates.

## Notes

- The tests open Krunchy through the phone's app search, so the `appId` at the top of each file is a placeholder.
- The phone is a Samsung (One UI), so `open_krunchy.yaml` uses the Samsung app drawer search.
