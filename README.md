# LifeChecker

A small mobile app for keeping track of how you feel over time. You answer a few questions each day; the app chooses which ones to ask based on what has changed and shows trends against your own recent baseline.

Built with React Native, Expo and TypeScript. Check-ins are stored on the device with AsyncStorage.

## What I worked on

- A daily check-in flow that favours signals that have changed or have not been asked about recently.
- Weekly summaries across sleep, mood, energy, movement, nutrition and social connection.
- Short, template-based insights for changes and streaks.

The scores describe self-reported patterns. They are not medical assessments.

## Run it

Requires Node.js and an Expo-compatible iOS or Android setup.

```sh
npm install
npx expo start
```

The app uses Expo SDK 54 (see `package.json`). Open it in a compatible development client or simulator.

## Where to look

- `app/`: screens and navigation
- `src/store/questionSelector.ts`: daily question selection
- `src/store/storage.ts`: local persistence
- `src/store/data.ts`: questions and insight templates

I am working on a short screen recording for this page. For now, the code and setup steps are above.
