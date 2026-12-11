# Wallet face login (React Native)

Signs a user into a mobile wallet with a live face check. This is the React Native version, written in TypeScript.

Used for login and small payments. Big transfers ask for a second check.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Feel free to copy any of this into your own project.
