# Firebase Setup for Vineeth Portfolio (5 Minutes)

## Step 1: Create Firebase Project
1. Go to **https://console.firebase.google.com**
2. Click **"Add Project"** → name it `vineeth-portfolio`
3. Disable analytics → **Create**
4. Wait for project to initialize

## Step 2: Enable Authentication
1. Left sidebar → **Authentication**
2. Click **"Get Started"**
3. Select **"Email/Password"** → **Enable** → **Save**

## Step 3: Enable Firestore Database
1. Left sidebar → **Firestore Database**
2. Click **"Create Database"**
3. Select **"Production mode"** → **Create**
4. Location: **asia-south1** (closest to Mumbai) → **Enable**

## Step 4: Enable Cloud Storage
1. Left sidebar → **Storage**
2. Click **"Get Started"**
3. Select **"Production mode"** → **Create**
4. Location: **asia-south1** → **Done**

## Step 5: Get Your Config
1. Left sidebar → **Project Settings** (gear icon)
2. Scroll to **"Your apps"** section
3. Click the **Web icon** (</> symbol)
4. Copy the entire `firebaseConfig` object:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "vineeth-portfolio-xxx.firebaseapp.com",
  projectId: "vineeth-portfolio-xxx",
  storageBucket: "vineeth-portfolio-xxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

## Step 6: Add Your Admin User
1. Left sidebar → **Authentication** → **Users tab**
2. Click **"Add user"**
3. Email: `vineeth00701@gmail.com`
4. Password: `vineeth@01` (same as before)
5. Click **"Create"**

## Step 7: Add Security Rules

### Firestore Rules
1. Left sidebar → **Firestore Database** → **Rules tab**
2. Replace everything with:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```
3. Click **"Publish"**

### Storage Rules
1. Left sidebar → **Storage** → **Rules tab**
2. Replace everything with:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```
3. Click **"Publish"**

## Step 8: Add Authorized Domains (for deployment)
1. **Authentication** → **Settings tab**
2. Scroll to **"Authorized domains"**
3. Add these once you deploy:
   - `localhost:8000` (for local testing)
   - `localhost:3000` (if using live server)
   - Your actual domain (e.g., `vineethts.netlify.app`)

## Step 9: Paste Config Into HTML
1. Open `vineeth_portfolio_firebase_CLOUD.html`
2. Find this section (top of `<script type="module">`):
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  ...
};
```
3. Replace with your actual config from Step 5
4. **Save the file**

## Test It
1. Open the HTML file
2. Try login with: `vineeth00701@gmail.com` / `vineeth@01`
3. Upload a profile picture → check **Storage** in Firebase Console
4. Add a skill → check **Firestore** → `settings` → `skills` document
5. Upload certificates → check **Storage** → `certificates` folder

## Cross-Device Test
1. Log in on your phone with same email/password
2. Any data you uploaded on desktop appears automatically ✅

That's it!
