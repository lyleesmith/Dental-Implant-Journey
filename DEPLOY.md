# Deploy Implant Journey Assistant to GitHub & Firebase

This project uses its own dedicated Firebase project (separate from `fairway-and-chairside-fitness`) with Google Sign-In, Email/Password Sign-In, Cloud Firestore sync, GitHub Pages, and automatic Firebase Hosting + Firestore Rules deployment via GitHub Actions.

---

## Step 1: Create Your Dedicated Firebase Project
1. Open [Firebase Console](https://console.firebase.google.com/) and click **Add project** (e.g. `implant-journey-assistant`).
2. Click the **Web icon (`</>`)** to register a Web App (name it `Implant Journey Assistant`) and optionally check **Also set up Firebase Hosting**.
3. Copy the `firebaseConfig` object and paste its values into `FIREBASE_CONFIG` inside `index.html`, and put your Project ID in `.firebaserc`.

## Step 2: Enable Google & Email/Password Sign-In
1. In Firebase Console → **Build → Authentication → Get started**.
2. Under **Sign-in method**, enable:
   - **Google** (select support email → Save)
   - **Email/Password** (enable Email/Password → Save)
3. Under **Authentication → Settings → Authorized domains**, add your GitHub Pages domain:
   - `lyleesmith.github.io`
   - *(Your `*.web.app`, `*.firebaseapp.com`, and `localhost` domains are authorized automatically.)*

## Step 3: Create Cloud Firestore Database
1. In Firebase Console → **Build → Firestore Database → Create database**.
2. Pick a region and start in **Production mode**.
3. Firestore rules are stored in `firestore.rules` and auto-deployed by GitHub Actions (or you can paste `firestore.rules` into the **Rules** tab and click **Publish**).

## Step 4: Connect GitHub, GitHub Pages & Firebase Auto-Deploy
1. Create a new empty repository named `implant-journey-assistant` at [github.com/new](https://github.com/new).
2. In Firebase Console → **Project Settings → Service accounts → Generate new private key** (downloads a `.json` key — never commit it!).
3. In your GitHub repo → **Settings → Secrets and variables → Actions**:
   - **Secret** `FIREBASE_SERVICE_ACCOUNT` → paste the entire downloaded `.json` key contents.
   - **Variable** `FIREBASE_PROJECT_ID` → your new Firebase Project ID.
4. Enable **GitHub Pages**: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder: `/ (root)` → Save**.
5. Push to `main`. GitHub Actions will automatically deploy both **Firebase Hosting** and **Firestore Security Rules**.

## Live URLs
- **Firebase Hosting**: `https://implant-journey.web.app`
- **GitHub Pages**: `https://lyleesmith.github.io/Dental-Implant-Journey/`
