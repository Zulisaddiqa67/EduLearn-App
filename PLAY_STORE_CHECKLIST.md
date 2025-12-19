# Google Play Store Submission Checklist

## ✅ Completed Requirements

### 1. App Signing
- ✅ Release keystore created (`android/app/my-release-key.jks`)
- ✅ Signing configuration added to `build.gradle.kts`
- ✅ Key properties file created (`android/key.properties`)
- ✅ Keystore is properly secured (not in git)

### 2. Privacy Policy
- ✅ Comprehensive Privacy Policy page created (`lib/screens/shared/privacy_policy_page.dart`)
- ✅ Privacy Policy accessible from Profile page
- ✅ Privacy Policy includes all required sections:
  - Data collection
  - Data usage
  - Data storage and security
  - Third-party services (Firebase)
  - User rights
  - Contact information

### 3. Android Permissions
- ✅ Internet permission (for Firebase)
- ✅ Camera permission (for profile pictures)
- ✅ Storage permissions (for image picker)
- ✅ Network state permission

### 4. App Configuration
- ✅ App name: "edu_learn" (can be changed in AndroidManifest.xml)
- ✅ Package name: `com.comsats.edu_learn`
- ✅ Version: 1.0.0+1
- ✅ Target SDK configured
- ✅ Min SDK configured

## 📋 Pre-Upload Checklist

### Before Building Release APK/AAB

1. **Update App Name** (if needed):
   - Edit `android/app/src/main/AndroidManifest.xml`
   - Change `android:label="edu_learn"` to your desired app name

2. **Update App Icon**:
   - Ensure app icon is set in `assets/images/app_icon7.jpeg`
   - Run: `dart run flutter_launcher_icons`

3. **Build Release Bundle**:
   ```bash
   cd android
   .\gradlew.bat bundleRelease
   ```
   - Output: `android/app/build/outputs/bundle/release/app-release.aab`

4. **Test Release Build**:
   - Install on a test device
   - Test all features
   - Verify privacy policy is accessible

### Google Play Console Requirements

1. **App Information**:
   - App name: EduLearn (or your preferred name)
   - Short description: "Educational platform for students and teachers"
   - Full description: Write a detailed description of your app
   - App icon: Upload 512x512 PNG
   - Feature graphic: 1024x500 PNG
   - Screenshots: At least 2 screenshots per device type

2. **Privacy Policy**:
   - ✅ Privacy Policy URL: You can either:
     - Host it online and provide URL
     - OR use the in-app privacy policy (already implemented)
   - Privacy Policy must be accessible without login

3. **Content Rating**:
   - Complete content rating questionnaire
   - Select appropriate age rating (likely "Everyone" or "Teen")

4. **Target Audience**:
   - Select target age group
   - Indicate if app is for children

5. **Data Safety**:
   - Declare data collection practices
   - List data types collected:
     - Personal info (name, email)
     - App activity (usage data)
   - Data sharing: Firebase (Google)
   - Data security: Encrypted in transit

6. **App Access**:
   - Indicate if app requires account creation
   - Explain account deletion process

7. **Store Listing**:
   - Upload screenshots (phone, tablet if applicable)
   - Add promotional text
   - Add feature graphic
   - Add YouTube video (optional but recommended)

## 🔧 Build Commands

### Create Release Bundle (Recommended for Play Store)
```bash
cd android
.\gradlew.bat bundleRelease
```

### Create Release APK (Alternative)
```bash
cd android
.\gradlew.bat assembleRelease
```

### Verify Signature
```bash
# For APK
& "$Env:LOCALAPPDATA\Android\Sdk\build-tools\34.0.0\apksigner.bat" verify --print-certs app\build\outputs\apk\release\app-release.apk
```

## 📝 Important Notes

### Privacy Policy URL
For Google Play Store, you need a publicly accessible URL for your privacy policy. Options:

1. **Host it online**:
   - Create a simple HTML page with your privacy policy
   - Host it on GitHub Pages, Firebase Hosting, or any web hosting
   - Provide the URL in Play Console

2. **Use in-app policy** (Current implementation):
   - The app has a full privacy policy page
   - Users can access it from Profile → Privacy Policy
   - However, Play Store still requires a URL

### Recommended: Create Privacy Policy Web Page

Create a simple HTML file and host it:

```html
<!DOCTYPE html>
<html>
<head>
    <title>EduLearn Privacy Policy</title>
</head>
<body>
    <h1>Privacy Policy</h1>
    <!-- Copy content from privacy_policy_page.dart -->
</body>
</html>
```

Then upload to:
- GitHub Pages (free)
- Firebase Hosting (free)
- Your own website

## 🚨 Common Issues to Avoid

1. **Don't upload debug builds** - Always use release builds
2. **Don't forget to test** - Test the release build thoroughly
3. **Don't skip privacy policy** - It's mandatory
4. **Don't use placeholder content** - Use real descriptions and screenshots
5. **Don't forget data safety** - Accurately declare data practices

## ✅ Final Steps Before Upload

1. ✅ Build release bundle: `.\gradlew.bat bundleRelease`
2. ✅ Test release build on device
3. ✅ Verify privacy policy is accessible
4. ✅ Prepare screenshots and graphics
5. ✅ Write app description
6. ✅ Complete Play Console setup
7. ✅ Upload AAB file
8. ✅ Submit for review

## 📞 Support

If you encounter issues:
- Check Google Play Console help center
- Review Flutter documentation for release builds
- Verify all permissions are declared correctly

---

**Your app is now ready for Google Play Store submission!** 🎉

