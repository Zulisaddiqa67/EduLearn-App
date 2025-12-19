# Firebase Storage Setup Guide

## Step-by-Step Instructions to Enable Firebase Storage

### Step 1: Go to Firebase Console
1. Open your browser and go to: https://console.firebase.google.com/
2. Select your project: **edulearn-fc83f**

### Step 2: Enable Firebase Storage
1. In the left sidebar, click on **"Storage"** (or **"Build"** → **"Storage"**)
2. If you see a "Get Started" button, click it
3. If Storage is already enabled, you'll see the Storage dashboard

### Step 3: Choose Storage Location (First Time Only)
1. If this is the first time enabling Storage, you'll be asked to choose a location
2. Select a location closest to your users (e.g., `us-central1`, `asia-south1`, `europe-west1`)
3. Click **"Done"**

### Step 4: Configure Storage Rules
1. In the Storage section, click on the **"Rules"** tab
2. Replace the default rules with the following:

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    // Allow users to read any profile image
    match /profile_images/{userId}.jpg {
      allow read: if true;
      // Only allow authenticated users to upload their own profile image
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Default: deny all other access
    match /{allPaths=**} {
      allow read, write: if false;
    }
  }
}
```

3. Click **"Publish"** to save the rules

### Step 5: Verify Storage Bucket
1. Go to **Project Settings** (gear icon) → **General** tab
2. Scroll down to **"Your apps"** section
3. Make sure the **Storage bucket** is listed: `edulearn-fc83f.firebasestorage.app`
4. If it's different, you may need to update your `firebase_options.dart` file

### Step 6: Test the Setup
1. Run your Flutter app
2. Try uploading a profile image
3. If successful, you should see the image in Firebase Console → Storage → Files

## Troubleshooting

### Error: "Firebase Storage not configured"
- **Solution**: Make sure Storage is enabled in Firebase Console (Step 2)

### Error: "Permission denied"
- **Solution**: Check Storage rules (Step 4) - make sure they're published

### Error: "Object not found"
- **Solution**: 
  1. Verify the storage bucket name matches in Firebase Console
  2. Check that Storage is enabled and initialized
  3. Make sure you're logged in to the app

### Storage Bucket Not Found
If your storage bucket name is different:
1. Go to Firebase Console → Project Settings → General
2. Copy the Storage bucket name
3. Update `lib/firebase_options.dart` with the correct bucket name for all platforms

## Quick Checklist
- [ ] Storage enabled in Firebase Console
- [ ] Storage rules configured and published
- [ ] Storage bucket name matches in `firebase_options.dart`
- [ ] User is authenticated when uploading
- [ ] App has internet permission (Android: already configured)

## Need Help?
If you're still having issues:
1. Check Firebase Console → Storage → Rules for any error messages
2. Check Firebase Console → Storage → Files to see if uploads are being attempted
3. Review the error message in your app for specific details

