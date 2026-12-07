# JNANASIRI (ಜ್ಞಾನಸಿರಿ) — Free-Plan Firebase Setup & Deployment Guide

This portal runs 100% on the **Firebase Spark (Free) Plan** — no Blaze billing, no Cloud Functions, and no paid APIs.

---

## Step 1: Create & Configure Your Free Firebase Project

1. Open [Firebase Console](https://console.firebase.google.com/) and create a project (e.g., `jnanasiri-tuition`). Keep it on the **Spark (Free)** plan.
2. Enable **Authentication → Sign-in method → Email/Password** (disable public sign-up on your UI; only Admin creates users in Console).
3. Enable **Firestore Database** in production mode.
4. Register a **Web App** in **Project Settings → General → Your apps** and copy the config values into `.env` (copy `.env.example` to `.env`):
   ```env
   VITE_FIREBASE_API_KEY=...
   VITE_FIREBASE_AUTH_DOMAIN=...
   VITE_FIREBASE_PROJECT_ID=...
   VITE_FIREBASE_STORAGE_BUCKET=...
   VITE_FIREBASE_MESSAGING_SENDER_ID=...
   VITE_FIREBASE_APP_ID=...
   ```

---

## Step 2: Bootstrap the First Admin (Secure One-Time Setup)

1. In **Firebase Console → Authentication → Users**, click **Add user** and create your Admin email & password.
2. Copy the newly created **User UID**.
3. In **Firebase Console → Firestore Database**, create a document in collection `users` with **Document ID = `<ADMIN_UID>`**:
   ```json
   {
     "uid": "<ADMIN_UID>",
     "email": "your-admin-email@example.com",
     "displayName": "JNANASIRI Admin",
     "role": "admin",
     "status": "active",
     "createdAt": "2026-12-07T00:00:00.000Z",
     "updatedAt": "2026-12-07T00:00:00.000Z"
   }
   ```
4. Deploy Firestore Security Rules before allowing users to log in.

---

## Step 3: Provision Teachers & Students (Free-Plan Workflow)

1. Create the teacher's or student's Email/Password login in **Firebase Console → Authentication → Users** and copy their **User UID**.
2. Sign in to the live website as **Admin**, open **Teachers** or **Students**, click **Add / Assign**, paste the **User UID**, and assign their Class (`8th` / `9th` / `10th`), Medium (`Kannada` / `English`), and Subjects.
3. Teachers and students can now sign in at `/login` and use **Forgot Password** for self-service password resets.

---

## Step 4: Deploy Rules, Indexes, and Website to Firebase Hosting

```powershell
# 1. Install dependencies and build production bundle
npm install
npm run test
npm run build

# 2. Authenticate Firebase CLI (if not installed globally, use npx firebase-tools)
npx firebase-tools login
npx firebase-tools use --add <YOUR_FIREBASE_PROJECT_ID>

# 3. Inspect existing Firestore collections (optional check)
npx firebase-tools firestore:databases:list

# 4. Deploy Firestore Rules, Composite Indexes, and Hosting
npx firebase-tools deploy --only firestore:rules,firestore:indexes,hosting
```

Your public Firebase Hosting URL will be printed at the end of `firebase deploy` (typically `https://<YOUR_FIREBASE_PROJECT_ID>.web.app`).
