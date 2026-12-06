# Implant Journey Assistant

Clinical protocol chatbot, ASA & Red Flag calculator, NobelParallel™ CC TiUltra™ drill & rescue calculator, pre-op medication & post-op instruction checklists, and surgical case log — with **Google** and **Email/Password** sign-in and Cloud Firestore sync.

## Features
- **Interactive Clinical Protocol Chatbot** with quick clinical prompts, case drill calculations, and source citations.
- **Checklists, Protocols & Case Log Studio** persisted locally (`localStorage`) and synced across devices via Firebase.
- **Google & Email/Password Authentication** with account creation, sign-in, password reset, and sign-out.
- **Automated Deployment** to Firebase Hosting and Firestore Security Rules via GitHub Actions (`.github/workflows/firebase-deploy.yml`), plus GitHub Pages support.

## Files
- `index.html` — Complete self-contained web app with Google & Email Firebase Auth and Firestore sync.
- `firebase.json` & `.firebaserc` — Configured for Firebase Hosting & Firestore.
- `firestore.rules` — Hardened per-user Firestore security rules (`users/{uid}/apps/implant_journey`).
- `.github/workflows/firebase-deploy.yml` — Auto-deploys Firebase Hosting and Firestore rules on push to `main`.
- `DEPLOY.md` — Step-by-step setup guide for GitHub & your dedicated Firebase project.
