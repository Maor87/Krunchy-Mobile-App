# Bruno API tests (TC-32 and TC-33)

API tests for the Krunchy app's server, written in [Bruno](https://www.usebruno.com) (an open-source API client like Postman).
They cover two test cases from the Krunchy Test Case Docs:
- **TC-32**: sign up, sign in and access requests.
- **TC-33**: recipes (by link, text and photo), editing and deleting, Collections and shared links.

All requests run **only against the test server**, never the live app.
Keys, passwords, the test email and access tokens are **Secret** variables in Bruno, so they are never saved in these files.

## Requests (`Krunchy-App/TC-32 Sign up and sign in`)

| # | Request | What it checks |
|---|---|---|
| 1 | Sign up - good email and password | A new account is created |
| 1b | Verify email code | Confirms the new account with the 6-digit email code (only needed if sign up gives no access token) |
| 2 | Sign in - correct password | Sign in works and returns an access token (saved for the next requests) |
| 3 | Sign in - wrong password | A wrong password is refused with a clear message and no token |
| 4 | Recipes - not signed in | A person who is not signed in sees no recipes |
| 5 | Recipes - signed in | With the token from step 2, recipes load |

Every request also checks that the answer comes back in **under 3 seconds**.

## Latest run (Dec 26, 2026, Bruno on Windows, test server)

| # | Request | Result | Time |
|---|---|---|---|
| 1 | Sign up | ✅ Pass (200 OK) | 2.43 s |
| 2 | Sign in, correct password | ✅ Pass (200 OK, token returned) | 1.75 s |
| 3 | Sign in, wrong password | ✅ Pass (400, "Invalid login credentials") | 0.44 s |
| 4 | Recipes, not signed in | ✅ Pass (no recipes shown) | 0.51 s |
| 5 | Recipes, signed in | ✅ Pass (200 OK) | 0.44 s |

**TC-32 result: PASS.** Every answer came back in under 3 seconds.

## TC-33 requests (`Krunchy-App/TC-33 Recipes, collections and share links`)

Run **TC-32 › 2 Sign in** first. Imports and scans use real AI credits, so each one is sent **once**, never in a loop.
Imports and scans must answer in **under 10 seconds**; everything else in **under 3 seconds**.
The two test pictures (a drawn cookbook page and a drawn dog) are in `Krunchy-App/photos`.

| Step | # | What it checks |
|---|---|---|
| 1. Add by link | 1–7 | Good link saves a recipe, a non-recipe link and "hello world" are refused, the recipe shows in My recipes, the same link again returns "already saved", Collections load, no token is refused |
| 2. Add by text | 8–9 | Good recipe text saves a recipe; empty text is refused |
| 3. Photo scan | 10–15 | Cookbook page: upload, scan, a recipe is found. Dog picture: upload, scan, no recipe is made |
| 4. Edit and delete | 16–21 | Change title and servings, load again, delete, load again |
| 5. Collections | 22–28 | Create, rename, add a recipe, load again, delete, and the recipe stays |
| 6. Shared link | 29–31 | Create a share code, open it (right recipe), wrong code is refused |

## TC-33 latest run (Dec 26 and Dec 28, 2026, Bruno on Windows, test server)

| Step | Result | Times |
|---|---|---|
| 1. Add by link | ✅ Pass | Import 3.75 s; refusals 0.25–0.52 s; others 0.22–0.66 s |
| 2. Add by text | ✅ Pass (empty text: "Provide a URL or paste recipe text") | 2.54 s / 0.61 s |
| 3. Photo scan | ✅ Pass (cookbook: 1 recipe found; dog: "no_recipe") | Scans 3.11 s / 1.28 s |
| 4. Edit and delete | ✅ Pass | 0.16–0.41 s |
| 5. Collections | ✅ Pass | 0.13–0.22 s |
| 6. Shared link | ✅ Pass (wrong code: "link_off") | 0.15–0.17 s |

**TC-33 result: PASS.** Findings during the run: an Allrecipes link can't be imported because the site blocks apps ([#8](https://github.com/Maor87/Krunchy-Mobile-App/issues/8)), and imports take a few seconds because they use AI ([#9](https://github.com/Maor87/Krunchy-Mobile-App/issues/9)). Both were closed by the developer as expected behavior.

## How to run

1. Install Bruno and open the `bruno/Krunchy-App` folder with **Open Collection**.
2. Choose the **Test** environment (top right), then **Configure** and fill in the Secret variables: `apikey`, `email`, `password`, `wrongPassword`.
3. Run the TC-32 requests one at a time in order (1, 1b if needed, 2, 3, 4, 5). Run **1 Sign up** only once per email.
4. Then run the TC-33 requests in order. Send each **c check status** request again every few seconds until the scan is done.
5. If requests start failing with 401, the access token has expired: run **2 Sign in** again.
