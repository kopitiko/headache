# Headache

A bone-anatomy card game. An arrow points at a bone; tap the matching card before the clock runs out.

## Files
- `index.html` - the whole game in one file: code, styles, sounds, rank badges, X-ray art, Terms of Service, Privacy Policy, Data Consent Policy and the Firebase settings. Upload this to GitHub to update the website.
- `support.html` - the public help page (FAQ and how to send feedback): https://kopitiko.github.io/headache/support.html
- `database.rules.json` - the security rules for the Firebase Realtime Database (paste into Firebase -> Realtime Database -> Rules -> Publish).
- `README.md` - this file.
- `CLAUDE.md` - notes Claude reads automatically: how the game is built and how the owner likes to work.

## Where things live
- Website: https://kopitiko.github.io/headache/
- Support page: https://kopitiko.github.io/headache/support.html
- GitHub repository: https://github.com/kopitiko/headache
- Claude version: https://claude.ai/artifact/6B4D9AwNeT7457HocdsATm
- Firebase project: headache-4fd92 (accounts, usernames, saved progress, leaderboards, Ranked and Friends rooms, news, feedback)
  - Database: https://headache-4fd92-default-rtdb.firebaseio.com (United States)

## Firebase checklist
- Authentication -> Sign-in method: Email/Password ON, Apple ON, Phone OFF
- Authentication -> Settings -> Authorized domains: kopitiko.github.io
- Realtime Database -> Rules: paste everything from `database.rules.json`, then Publish
- Google Cloud -> Billing -> Budgets & alerts: a $10 alert (only needed on the pay-as-you-go plan)

## Updating the game
1. Get the new files.
2. GitHub repository -> Add file -> Upload files -> drag in the files themselves (not a zip, not a folder) -> Commit changes.
3. Wait 1-2 minutes, then open the website (add `?v=` and a new number to the link if your browser shows an old copy).

## Posting news (no game update needed)
Firebase -> Realtime Database -> `news` -> + -> any short name, then add:
`title`, `body`, `tag` (News / Update / Coming soon / Fix) and `at` (date like 2026-12-20).
Players see it in the 📰 News inbox next time they open the game.

## Settings inside index.html
- `FIREBASE_CONFIG` - your Firebase project settings.
- `LEGAL_CONTACT` / `LEGAL_STATE` - contact email and US state shown in the Terms and Privacy Policy (still empty).
- `RC_IOS_KEY` - the RevenueCat Apple key for in-app purchases in the iPhone app (still empty = "Coming soon").
- `SUPPORT_EMAIL` (inside support.html) - your contact email (still empty).
