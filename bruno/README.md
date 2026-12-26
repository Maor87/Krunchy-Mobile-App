# Bruno API tests (TC-32)

API tests for the Krunchy app's server, written in [Bruno](https://www.usebruno.com) (an open-source API client like Postman).
They cover test case **TC-32** from the Krunchy Test Case Docs: sign up, sign in and access requests.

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

## How to run

1. Install Bruno and open the `bruno/Krunchy-App` folder with **Open Collection**.
2. Choose the **Test** environment (top right), then **Configure** and fill in the Secret variables: `apikey`, `email`, `password`, `wrongPassword`.
3. Run the requests one at a time in order (1, 1b if needed, 2, 3, 4, 5). Run **1 Sign up** only once per email.
4. If requests start failing with 401, the access token has expired: run **2 Sign in** again.
