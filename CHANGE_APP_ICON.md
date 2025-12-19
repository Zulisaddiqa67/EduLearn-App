# How to Change Your App Icon

## Quick Steps:

### 1. Prepare Your Icon Image
- **Size**: 1024x1024 pixels (square image)
- **Format**: PNG format
- **Background**: Transparent or solid color background
- **Design**: Make sure important elements are centered (corners may be rounded on some devices)

### 2. Replace the Icon File
- **Option A**: Replace the existing file
  - Go to: `assets/images/app_icon.png`
  - Delete the current `app_icon.png`
  - Copy your new icon image and name it `app_icon.png`
  - Place it in the `assets/images/` folder

- **Option B**: Use File Explorer
  - Navigate to: `C:\Users\LENOVO\StudioProjects\Edu_learn\assets\images\`
  - Replace `app_icon.png` with your new icon

### 3. Generate the App Icons
Open your terminal/command prompt in the project directory and run:

```bash
flutter pub get
dart run flutter_launcher_icons
```

This will generate all required icon sizes for Android and iOS automatically.

### 4. Rebuild Your App
After generating icons, rebuild your app:

```bash
flutter clean
flutter pub get
flutter run
```

## For Different Icons on Different Platforms

If you want different icons for Android and iOS:

1. Place your icons:
   - `assets/images/app_icon_android.png` (for Android)
   - `assets/images/app_icon_ios.png` (for iOS)

2. Update `pubspec.yaml`:
   ```yaml
   flutter_launcher_icons:
     android: "assets/images/app_icon_android.png"
     ios: "assets/images/app_icon_ios.png"
   ```

3. Run: `dart run flutter_launcher_icons`

## Troubleshooting

- **Icon not updating?**
  - Make sure you ran `flutter clean` before rebuilding
  - Uninstall the app completely from your device/emulator
  - Rebuild and reinstall

- **Command not found?**
  - Make sure you've run `flutter pub get` first
  - Check that `flutter_launcher_icons` is in your `dev_dependencies`

- **Icon looks distorted?**
  - Make sure your source image is exactly square (1024x1024)
  - Keep important design elements in the center (avoid edges)

## Current Configuration

Your app is configured to use:
- **Icon location**: `assets/images/app_icon.png`
- **Platforms**: Android and iOS
- **Command**: `dart run flutter_launcher_icons`

