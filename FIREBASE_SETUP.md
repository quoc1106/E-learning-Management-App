# Firebase Configuration Files

This project requires Firebase configuration files that are **NOT** included in version control for security reasons.

## Required Files

### 1. Web Configuration (`web/index.html`)
Copy `web/index.html.example` to `web/index.html` and replace the placeholders with your Firebase Web config values.

Get these values from:
- Firebase Console → Project Settings → Your apps → Web app

### 2. Flutter Firebase Options (`lib/firebase_options.dart`)
Copy `lib/firebase_options.dart.example` to `lib/firebase_options.dart` and fill in your Firebase project details.

**OR** use FlutterFire CLI to generate automatically:
```bash
flutterfire configure
```

### 3. Android Configuration (`android/app/google-services.json`)
Download this file from:
- Firebase Console → Project Settings → Your apps → Android app → Download google-services.json

Place it in `android/app/google-services.json`

## Security Notes

⚠️ **IMPORTANT:** These files contain sensitive API keys and should **NEVER** be committed to Git.

- The `.gitignore` file is already configured to exclude these files
- Always use API restrictions in Google Cloud Console
- For Web: Use HTTP referrers restrictions
- For Android/iOS: Use application restrictions

## Setup Instructions

1. Copy all `.example` files to their actual names (without `.example`)
2. Fill in the actual values from your Firebase project
3. Configure API restrictions in [Google Cloud Console](https://console.cloud.google.com/)
4. Verify that these files are not staged in Git: `git status`

## Need Help?

Contact the project maintainer for access to the Firebase project configuration.
