# FinWise 2.0

A mobile-friendly, installable personal-finance learning app designed for a high-school beginner.

## What changed from the first version

- **10 units / 50 sections / 400 questions**
- One **new lesson per calendar day**
- 8 questions per section instead of 5
- Correct answers are deliberately varied across A/B/C/D
- Questions include scenarios, calculations, comparisons, reasoning, and concepts
- **Review mode is unlimited** for completed sections
- XP, streaks, course progression, and local persistence
- Realistic high-school/young-adult topics: paychecks, taxes, budgets, banking, credit, loans, cars, investing, insurance, scams, etc.
- PWA support so it can be added to an Android home screen
- No backend or account required

## Daily pacing

The app allows exactly one **new** section to be completed per calendar day. Once today's section is finished, new course progression is locked until the next day.

Review of previously completed sections remains available.

## GitHub Pages

1. Create a GitHub repository.
2. Upload all files in this ZIP to the repository root.
3. Go to Settings → Pages.
4. Deploy from the `main` branch and root folder.
5. Open the generated Pages URL on Android Chrome.
6. Use Chrome's menu → **Add to Home screen** / **Install app**.

## Data

Progress is stored in the browser using `localStorage`. Clearing site data will clear progress.

## Educational note

This app teaches general financial concepts. It is not individualized financial advice, and real financial products can have terms that differ from the examples used here.
