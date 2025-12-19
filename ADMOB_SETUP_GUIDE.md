# Google AdMob Integration Guide for EduLearn

## ✅ What Has Been Integrated

1. **AdMob Package Added** - `google_mobile_ads: ^5.0.0` in `pubspec.yaml`
2. **AdMob Service Created** - `lib/services/admob_service.dart`
3. **Banner Ad Widget Created** - `lib/widgets/banner_ad_widget.dart`
4. **AdMob Initialized** - In `main.dart`
5. **Banner Ads Added** - To Student and Teacher dashboards
6. **Android Manifest Updated** - With AdMob App ID
7. **Privacy Policy Updated** - Mentions AdMob

## 📋 Next Steps to Complete Setup

### Step 1: Install Dependencies

Run this command in your terminal:
```bash
flutter pub get
```

### Step 2: Create AdMob Account

1. Go to https://admob.google.com/
2. Sign in with your Google account
3. Create a new AdMob account (if you don't have one)
4. Accept the AdMob terms and conditions

### Step 3: Create AdMob App

1. In AdMob Console, click **"Apps"** → **"Add app"**
2. Select **"Android"** or **"iOS"** (or both)
3. Enter your app details:
   - App name: **EduLearn**
   - Package name: **com.comsats.edu_learn** (for Android)
4. Click **"Add"**

### Step 4: Create Ad Units

1. After creating the app, click **"Add ad unit"**
2. Select **"Banner"** ad type
3. Give it a name (e.g., "EduLearn Banner Ad")
4. Copy the **Ad Unit ID** (looks like: `ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX`)

### Step 5: Replace Test Ad Unit IDs

**Important:** Currently, the app uses **test ad unit IDs** for testing. You need to replace them with your actual Ad Unit IDs from AdMob Console.

#### Update `lib/services/admob_service.dart`:

Replace these test IDs:
```dart
// Android Test Ad Unit ID
static const String androidBannerAdUnitId = 'ca-app-pub-3940256099942544/6300978111';

// iOS Test Ad Unit ID
static const String iosBannerAdUnitId = 'ca-app-pub-3940256099942544/2934735716';
```

With your actual Ad Unit IDs:
```dart
// Android Banner Ad Unit ID (from AdMob Console)
static const String androidBannerAdUnitId = 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX';

// iOS Banner Ad Unit ID (from AdMob Console)
static const String iosBannerAdUnitId = 'ca-app-pub-XXXXXXXXXXXXXXXX/XXXXXXXXXX';
```

### Step 6: Update Android Manifest with Your AdMob App ID

1. In AdMob Console, go to **"Apps"** → Select your app
2. Find the **App ID** (looks like: `ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX`)
3. Update `android/app/src/main/AndroidManifest.xml`:

Replace:
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713"/>
```

With your actual App ID:
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX"/>
```

### Step 7: iOS Setup (If Publishing to iOS)

1. In AdMob Console, add an iOS app
2. Get the iOS App ID
3. Update `ios/Runner/Info.plist`:

Add this before `</dict>`:
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-XXXXXXXXXXXXXXXX~XXXXXXXXXX</string>
```

### Step 8: Test the Integration

1. Run the app: `flutter run`
2. Navigate to Student or Teacher dashboard
3. You should see a banner ad at the top (if using test IDs, it will show test ads)
4. Test ads will display "Test Ad" label

### Step 9: Build Release Version

Before publishing, test with your actual Ad Unit IDs:

```bash
# Android
flutter build apk --release
# or
flutter build appbundle --release

# iOS
flutter build ios --release
```

## 🎯 Ad Placement

Currently, banner ads are placed in:
- **Student Dashboard** - Below the "Last Classes" header
- **Teacher Dashboard** - Below the "Your Classes" header

## 📱 Ad Types Available

The AdMob service supports:
1. **Banner Ads** - Currently integrated in dashboards
2. **Interstitial Ads** - Full-screen ads (can be added later)
3. **Rewarded Ads** - Ads that reward users (can be added later)

## ⚠️ Important Notes

1. **Test Ads:** The current setup uses Google's test ad unit IDs. These are safe to use during development.

2. **Real Ads:** Replace test IDs with your actual Ad Unit IDs before publishing to production.

3. **AdMob Policies:** Make sure your app complies with AdMob policies:
   - Don't click your own ads
   - Don't encourage users to click ads
   - Provide value to users beyond ads

4. **Privacy Policy:** Already updated to mention AdMob. Make sure to update it with your actual AdMob App ID if required.

5. **Revenue:** Ad revenue depends on:
   - Number of ad impressions
   - User engagement
   - Ad format
   - Geographic location of users

## 🔧 Troubleshooting

### Ads Not Showing?

1. **Check Ad Unit IDs:** Make sure you're using the correct Ad Unit IDs
2. **Check App ID:** Verify the App ID in AndroidManifest.xml is correct
3. **Check Internet:** Ensure device has internet connection
4. **Check Logs:** Look for AdMob errors in debug console
5. **Wait Time:** New AdMob accounts may take 24-48 hours to start serving ads

### Test Ads Not Showing?

1. Make sure you're using the test ad unit IDs provided by Google
2. Check that AdMob is initialized properly
3. Verify internet connection

### Real Ads Not Showing?

1. New AdMob accounts may take time to serve real ads
2. Ensure your app is published or in testing track
3. Check AdMob Console for any policy violations
4. Verify Ad Unit IDs are correct

## 📊 Monitoring Ads

1. Go to AdMob Console: https://admob.google.com/
2. View **"Overview"** for ad performance
3. Check **"Monetization"** for revenue data
4. Monitor **"Policy center"** for any issues

## 🚀 Additional Features You Can Add

1. **Interstitial Ads:** Show full-screen ads between screens
2. **Rewarded Ads:** Offer rewards for watching ads
3. **Native Ads:** Customize ad appearance to match your app
4. **Ad Frequency Capping:** Limit how often ads are shown

## 📝 Code Locations

- **AdMob Service:** `lib/services/admob_service.dart`
- **Banner Ad Widget:** `lib/widgets/banner_ad_widget.dart`
- **AdMob Initialization:** `lib/main.dart`
- **Ad Placement:** 
  - `lib/screens/student/student_dashboard.dart`
  - `lib/screens/teacher/teacher_dashboard.dart`
- **Android Config:** `android/app/src/main/AndroidManifest.xml`

## ✅ Checklist

- [ ] Install dependencies: `flutter pub get`
- [ ] Create AdMob account
- [ ] Create AdMob app in console
- [ ] Create banner ad unit
- [ ] Replace test Ad Unit IDs with real ones
- [ ] Update AndroidManifest.xml with real App ID
- [ ] Test ads in the app
- [ ] Build release version
- [ ] Monitor ad performance in AdMob Console

---

**Your AdMob integration is complete!** 🎉

Remember to replace test IDs with your actual Ad Unit IDs before publishing to production.

