# 💬 ChatApp v2 — WhatsApp jaisa chat app
React + TypeScript + Vite + Capacitor + Firebase

## Features
Chats / People / Settings tabs, realtime chat, ✓ ✓✓ (blue = seen), online / last seen,
photo bhejna, emoji, long-press par Copy / Delete for everyone, date separators,
Light / Dark / AMOLED theme, 6 accent colors, 5 chat wallpapers, Android back button support.

## Step 1: Firebase (free)
1. https://console.firebase.google.com → Add project
2. Build → Authentication → Email/Password → Enable
3. Build → Firestore Database → Create database
4. Firestore → Rules tab mein ye paste karke Publish karo:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == uid;
    }
    match /chats/{chatId} {
      allow read: if request.auth != null &&
        (resource == null || request.auth.uid in resource.data.members);
      allow create, update: if request.auth != null &&
        request.auth.uid in request.resource.data.members;
      match /messages/{msgId} {
        allow read: if request.auth != null && chatId.matches('.*' + request.auth.uid + '.*');
        allow create: if request.auth != null && chatId.matches('.*' + request.auth.uid + '.*')
          && request.resource.data.from == request.auth.uid;
        allow update: if request.auth != null && resource.data.from == request.auth.uid;
      }
    }
  }
}
```
5. Project settings (⚙️) → Your apps → Web (</>) → register → `firebaseConfig` copy karo
   aur `src/firebaseConfig.ts` mein paste karo.

## Step 2: GitHub
Repo banao, files upload karo. `.github` folder na dikhe to Add file → Create new file →
`.github/workflows/build-apk.yml` naam se file banao aur content paste karo.

## Step 3: APK
Actions tab → "Build APK" (5-8 min) → Releases → `ChatApp.apk` download → install.
