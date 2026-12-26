# Krunchy Mobile App: QA Testing Project

A quality assurance project for **Krunchy**, an Android app that saves recipes from Instagram, TikTok, Facebook, recipe websites, and even photos of cookbook pages, then turns each one into a single clean recipe you can cook from.

This repository holds the test documentation for the project. Krunchy is an **Android phone app only** (no web or desktop version), so every test runs on a phone.

---

## Table of Contents

- [About the App](#about-the-app)
- [Project Goal](#project-goal)
- [What Is Tested](#what-is-tested)
- [Test Strategy](#test-strategy)
- [Automated Tests](#automated-tests)
- [Tools and Environment](#tools-and-environment)
- [Credits](#credits)

---

## About the App

Krunchy lets a user:

- Save a recipe from a link, pasted text, a photo scan, or the phone's Share button
- Cook from one clean recipe with ingredients, steps, servings, timers, and languages
- Organize recipes in Recent and in Collections
- Share recipes with friends

---

## Project Goal

Make sure Krunchy works well, feels easy to use, and **never loses a user's saved recipes**. A new user should be able to sign up, add a recipe, cook from it, organize it, and share it without problems.

---

## What Is Tested

| Area | What is checked |
|---|---|
| **Sign up and sign in** | Email sign up, Continue with Google, Forgot password, log out and log in, staying signed in after closing the app |
| **Add recipes** | Paste a link (Instagram, TikTok, Facebook, websites), paste text, scan a photo (1 to 4 pages), Share to Krunchy, Keep browsing while loading, bad input |
| **Cook from a recipe** | Ingredients and Steps, ticking ingredients, servings (x1, x2...), recipe language, timer buttons, editing and saving, See the original |
| **Find and organize** | Recent list, search, Filter, List and Grid views, Collections (create, rename, share, delete) |
| **Share with friends** | Share to WhatsApp, Copy link, opening a link in Krunchy on a second phone, Shared tab |
| **Settings** | Language (English, Spanish, Portuguese, Hebrew with right to left), Light and Dark mode |
| **Everywhere** | Cut-off or overlapping text, large font size, no or slow internet, back button, phone calls and messages, rotation |

---

## Test Strategy

| Test type | Goal |
|---|---|
| **Smoke testing** | A quick first check that the app is healthy enough to test further. If it fails, testing stops and the build is sent back |
| **End-to-end testing** | Full user journeys from start to finish (new user, scan a cookbook, Share to Krunchy, organize, share with a friend, forgot password) |
| **Functional testing** | Every feature does what it should |
| **Regression testing** | After every update, re-run the main checks to confirm nothing broke |
| **API testing** | The app and its server talk to each other correctly, including security checks |
| **Black box testing** | Test like a normal user, using good and odd input (empty, broken, very long) |
| **Load testing** | Normal and busy-day numbers of users (50, 100, 200 at the same time) |
| **Stress testing** | Keep adding users until the app struggles, then check it recovers with no data lost |
| **Spike testing** | A sudden rush of users (for example a recipe going viral), then back to normal |
| **Phone performance testing** | App opening speed, memory, battery, and heat on a phone |

### Test design techniques

- **Boundary Value Analysis (BVA):** for example password length, servings, number of scan pages, title length
- **Equivalence Partitioning (EVP):** valid and invalid groups of input, such as correct and wrong emails, or recipe and non-recipe links

---

## Automated Tests

The [`maestro`](maestro/) folder holds the Maestro regression tests for **TC-31**, which run on a real Samsung Galaxy A54. See [maestro/README.md](maestro/README.md) for what each test checks, the latest results, and how to run them.

The [`bruno`](bruno/) folder holds the Bruno API tests for **TC-32** (sign up, sign in and access requests), which run against the test server. See [bruno/README.md](bruno/README.md) for each request, the latest results, and how to run them.

---

## Tools and Environment

### Software

| Tool | Used for |
|---|---|
| **Android Studio** | Emulator (pretend phone), device sizes, Android versions, Profiler |
| **Maestro** | Automatic regression tests after every update |
| **Bruno** | API (server) request testing |
| **JMeter** | Load, stress, and spike testing |
| **GitHub** | Stores test files and tracks bugs |

### Hardware and devices

| Device | Used for |
|---|---|
| **HP laptop** | Writing and running tests |
| **Android Studio emulator** | Most of the testing (fast, many phone sizes and Android versions) |
| **Samsung Galaxy A54** | Real-phone checks: camera, Instagram and TikTok sharing, Google sign in, Clock app, real internet, battery and heat |

Photo scanning and the phone's Clock app always stay manual.

---

## Credits

- **App built by:** Eden Gilady ([LinkedIn](https://www.linkedin.com/in/eden-gilady/))
- **Testing by:** Maor ([@Maor87](https://github.com/Maor87))
