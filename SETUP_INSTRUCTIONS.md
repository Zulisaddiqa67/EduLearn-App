# Setup Instructions

## 1. Install Dependencies

Run the following command to install all required packages:

```bash
flutter pub get
```

## 2. Change App Icon

1. Place your app icon image (1024x1024 pixels recommended) at:
   ```
   assets/images/app_icon.png
   ```

2. Generate app icons for all platforms using:
   ```bash
   dart run flutter_launcher_icons
   ```
   
   **Note:** The old `flutter pub run` command is deprecated. Use `dart run` instead.

3. Rebuild your app:
   ```bash
   flutter clean
   flutter pub get
   flutter run
   ```

## 3. Firebase Storage Setup (for Profile Pictures)

Make sure your Firebase Storage is configured with the following rules:

```json
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /profile_images/{userId}.jpg {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## 4. Testing the Features

### Signup Flow
- Sign up with a new account
- After successful signup, you'll be redirected to the login page
- Log in with your credentials

### Profile Features
- Go to Profile page
- Tap the camera icon on your profile picture to add/change profile picture
- Tap "View Full Profile & Edit" to see and edit your full information

### Classes Organization
- Browse classes are now organized by categories
- Filter classes by category using the chips at the top
- Each class shows proper YouTube links, descriptions, and lesson counts

## Troubleshooting

If you encounter any issues:

1. **Package installation errors:**
   ```bash
   flutter clean
   flutter pub get
   ```

2. **App icon not updating:**
   - Make sure the image is in `assets/images/app_icon.png`
   - Run `dart run flutter_launcher_icons` again
   - Do a full rebuild: `flutter clean && flutter pub get && flutter run`

3. **Profile picture upload fails:**
   - Check Firebase Storage rules
   - Ensure Firebase Storage is enabled in your Firebase console
   - Check internet connection

