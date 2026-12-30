# DhobiPro Pro v4 — Free Real Google Login & Cross-Device Cloud Sync Guide

Agar aap chahte hain ki koi bhi user **apne Gmail / Phone se kisi bhi browser ya doosre phone par login kare** aur uska **data permanently cloud me save rahe**, to Google ka free **Firebase** connect karein (5 minute ka kaam, bilkul free tier):

## Step 1: Free Firebase Project Banayein
1. [Firebase Console](https://console.firebase.google.com/) kholein aur apni Gmail se login karein.
2. **Add project** dabayein → Naam rakhein **`dhobipro-pro`** → Continue → Create project.

## Step 2: Google Gmail & Email Login ON Karein
1. Left menu me **Build → Authentication** par click karein → **Get started**.
2. **Sign-in method** tab me jayein:
   - **Google** ko ON (Enable) karein → apni email select karein → Save.
   - **Email/Password** ko ON (Enable) karein → Save.
3. **Settings → Authorized domains** me apna Netlify domain add karein (jaise `dynamic-youtiao-a99397.netlify.app`).

## Step 3: Permanent Cloud Database (Firestore) ON Karein
1. Left menu me **Build → Firestore Database** → **Create database** → location **`asia-south1 (Mumbai)`** choose karein → Start in **production mode**.
2. **Rules** tab me ye rule paste karke **Publish** dabayein (taaki har user sirf apna hi data dekh/edit sake):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /config/{docId} {
      allow read: if true;
      allow write: if false;
    }
  }
}
```

## Step 4: Keys ko Website me Jodein
1. Firebase me **Project Settings (⚙️)** → **Your apps** → **Web (`</>`)** icon par click karein → naam `DhobiPro Web` → Register app.
2. Wahan jo `firebaseConfig` mile (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`), unhe **`admin.html`** khol kar **4. Real-Time Cloud (Firebase)** section me paste karein aur **Active** tick karein.
3. **Download admin-config.json** button dabayein aur apni website folder me purane `admin-config.json` ki jagah rakh kar Netlify par upload kar dein!

Bas! Ab aapki website par **real Google Gmail login**, **cross-device permanent cloud database**, aur **admin-controlled live settings** 100% kaam karenge.
