# Yesodi Plus – Math Practice for Grades 1–6

[🇮🇱 עברית](README.he.md)

![Yesodi Plus](docs/images/00-banner.webp)

**Yesodi Plus** is a Hebrew math-practice app for elementary-school children (grades 1–6). It is a small school inside the phone: a corridor with a door for every grade, a classroom behind each door, and a chalkboard on which the child writes the answer with a finger.

> This repository is a **showcase only**: screenshots and a description of the product. The source code is private.

---

## Stack / Layers

| Layer | Technology |
|---|---|
| UI | React 19 + TypeScript, Vite |
| Mobile shell | Capacitor 8 (Android and iOS) |
| Handwriting recognition | On-device $P point-cloud recognizer (Vatavu, Anthony & Wobbrock, 2012), with no network and no ML download |
| Exercise engine | Procedural generators per grade and topic, with a step-by-step solution for each exercise |
| Speech | Native text-to-speech, including spoken pictures ("three apples") |
| Purchases | One-time in-app purchase through Google Play Billing / App Store |
| Storage | Local device storage only, with no server and no account |
| Quality | Automated test suite (curriculum audit, generator checks, layout fit checks) run in GitHub Actions |

---

## Features

- **Hundreds of exercise types** in arithmetic and geometry, organized by the topics taught in elementary school.
- **Symbols, not long word problems**: every exercise is written in numbers and signs. Grade 1 uses pictures (🍎🍎 + 🍎).
- **Write on the board**: the child writes the answer by hand and the app reads the digits, or taps the number keys next to the board.
- **A teacher who explains**: step-by-step solutions and hints when the child is stuck.
- **Drawings for geometry** with side lengths, and a demonstration of column addition, subtraction and multiplication.
- **Adaptive level**: exercises get harder after successes and easier when needed.
- **Mistakes notebook**: practice exactly what has not been mastered yet.
- **Motivation**: short quizzes, a daily challenge, a times-table game, stars, stickers and certificates.
- **Teachers' Room for parents**: locked behind a parent password, with level selection, a daily plan, several children per device and a progress summary by topic.
- **Accessibility**: read-aloud of questions and pictures, a dyslexia-friendly font, large text, high contrast, large buttons, and a no-timer mode.

---

## Walkthrough

### 1. The corridor
![Corridor](docs/images/01-corridor.webp)

The child walks down the school corridor and chooses a classroom, from grade 1 to grade 6.

### 2. Writing the answer on the board
![Handwriting exercise](docs/images/02-handwriting-exercise.webp)

A grade 1 exercise with pictures. The answer is written by finger inside the dashed frame and recognized on the device. Number keys are always available as an alternative.

### 3. The teacher explains
![Teacher explains](docs/images/03-teacher-explains.webp)

The lecture mode solves an example on the chalkboard step by step. Then the child tries a similar question.

### 4. Achievements
![Achievements](docs/images/04-achievements.webp)

Stars, a daily streak and a certificate for each completed topic.

### 5. The Teachers' Room (parents)
![Parents' room](docs/images/05-parents-room.webp)

A parent-only area: minutes practiced today, success rate, number of questions and a weekly plan.

---

## Architecture

```mermaid
flowchart LR
    A[Child] -->|finger / keys| B[Exercise screen]
    B --> C[On-device handwriting recognizer]
    B --> D[Exercise engine<br/>generators per grade & topic]
    D --> E[Step-by-step solution<br/>& hints]
    B --> F[Text-to-speech]
    B --> G[(Local device storage<br/>progress, mistakes, settings)]
    H[Parent] -->|password + parental gate| I[Teachers' Room]
    I --> G
    I -->|one-time purchase| J[Google Play / App Store billing]
```

Everything runs on the device. The app makes no requests to its own server, because there is none.

---

## Privacy & Security

- No ads, no analytics, no tracking SDKs.
- No sign-up and no account.
- The child's name, progress and mistakes are stored **only on the device** and are never sent anywhere.
- The parent password is stored locally in hashed form.
- Purchases go through a parental gate and are handled by Google Play / the App Store.
- No comparison or ranking between children.
- Designed for the Google Play Families policy.

Privacy policy: https://siteflys.com/yesodi/privacy/

---

## Links

- Store release: in progress (Google Play and the App Store).
- Privacy policy: https://siteflys.com/yesodi/privacy/
- Contact: siteflys@gmail.com

Yesodi Plus is not affiliated with the Israeli Ministry of Education.

---

Built with Claude Code.

© 2026 SiteFlys. All rights reserved. See [LICENSE](LICENSE).
