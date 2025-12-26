# JONAMI BEAUTY — Starter

This scaffold contains a Vite + React + Tailwind setup and example Firebase configuration and Cloud Function for issuing admin custom tokens.

Quick start:
1. Copy `.env.example` to `.env` and fill values (Vite needs envs prefixed with `VITE_`). For local dev you can use Firebase emulators for Functions & Hosting.

2. Install deps:
   npm install

   (Optional) Install firebase-tools globally or as a dev dependency:
     npm install -g firebase-tools
     OR
     npm install -D firebase-tools

3. Run dev:
   npm run dev

Local emulators (recommended for testing):
   - Start emulators: npm run emulators
   - Emulators UI (Default): http://localhost:4000
   - Admin token endpoint (local functions emulator): http://localhost:5001/<PROJECT>/us-central1/getAdminToken

4. Build:
   npm run build

5. Deploy to Firebase Hosting and Functions (manual):
   - firebase init (choose Hosting + Functions)
   - firebase deploy --only hosting,functions

CI / GitHub Actions (automated deploy on push to `main`):
   - Create a Firebase CI token on your machine with `firebase login:ci` and add it to your GitHub repo secrets as `FIREBASE_TOKEN`.
   - Add your Firebase project id to the `FIREBASE_PROJECT` secret.
   - The included workflow `.github/workflows/deploy.yml` will build and run `firebase deploy --only hosting,functions` on push to `main`.

Notes about `.firebaserc`:
- Replace `YOUR_FIREBASE_PROJECT_ID` in `.firebaserc` with your actual Firebase project id.

Security notes:
- Do NOT store admin passphrase in client code. Use Cloud Function with server-side secret to mint custom tokens and set `admin` customClaim.
- Update `firestore.rules` as needed.
