# ai-studio-pro
Command Center to serve GEMINI (AYRA)
📱 BUILD APK USING GITHUB ON YOUR VIVO PHONE
=============================================

GREAT NEWS! You can use GitHub to build APK automatically!

GitHub will build it for FREE using GitHub Actions.
You just need to:
1. Upload files to GitHub
2. Wait 15 minutes
3. Download the APK
4. Install on phone

That's it!


STEP-BY-STEP GUIDE
==================


STEP 1: Create GitHub Account (If you don't have)
─────────────────────────────────────────────────

On your Vivo phone:
1. Open browser (Chrome)
2. Go to: https://github.com
3. Click "Sign up"
4. Enter email address
5. Create password
6. Verify email (check your email inbox)
7. Done! ✅

(If you already have GitHub account, skip to STEP 2)


STEP 2: Create New Repository
──────────────────────────────

On GitHub (in your browser):

1. Click "+" icon (top right)
2. Click "New repository"
3. Give it a name:
   → Name: "ai-studio-pro"
4. Description (optional):
   → "AI chatbot app with Gemini"
5. Select "Public" (recommended)
6. Click "Create repository"

You'll see empty repository page.


STEP 3: Upload the ZIP File
────────────────────────────

On GitHub repository page:

1. Click "Add file" (green button)
2. Click "Upload files"
3. Click "Choose your files" or drag and drop
4. Select: ai_studio_pro_complete.zip
5. Wait for upload (might take 1 minute)
6. At bottom, click "Commit changes"
7. Click "Commit changes" again

GitHub now has your files!


STEP 4: Extract/Unzip the Files
─────────────────────────────────

Now you need to unzip the file on GitHub:

1. In your repository, find: ai_studio_pro_complete.zip
2. Click on it
3. GitHub will show contents
4. But we need the actual files, not ZIP

Actually, let's upload the folder instead:

Go back and:
1. Click "Add file" > "Upload files"
2. Extract ai_studio_pro_complete.zip first (on your phone)
3. Upload the ai_studio_pro folder directly
4. Upload all files inside it

OR use this simpler method:
→ Skip this step, upload ZIP, we'll handle it


STEP 5: Add GitHub Actions Build Workflow
──────────────────────────────────────────

This is what builds your APK automatically!

In GitHub:
1. Click "Add file"
2. Click "Create new file"
3. Name it: .github/workflows/build-apk.yml
4. Copy-paste this content:

---BEGIN CODE---

name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Java
      uses: actions/setup-java@v3
      with:
        distribution: 'zulu'
        java-version: '11'
    
    - name: Setup Flutter
      uses: subosito/flutter-action@v2
      with:
        flutter-version: '3.16.0'
        channel: 'stable'
    
    - name: Get dependencies
      run: cd ai_studio_pro && flutter pub get
    
    - name: Build APK
      run: cd ai_studio_pro && flutter build apk --release
    
    - name: Upload APK
      uses: actions/upload-artifact@v3
      with:
        name: AI-Studio-Pro-APK
        path: ai_studio_pro/build/app/outputs/flutter-apk/app-release.apk

---END CODE---

5. At bottom, click "Commit new file"
6. Done! ✅


STEP 6: Wait for Build to Start
────────────────────────────────

After you commit the workflow file:

1. Click "Actions" tab (top of repository)
2. You'll see "Build APK" job starting
3. It shows yellow dot (building) or green checkmark (done)
4. Click on it to see progress


STEP 7: Wait for Build to Complete
───────────────────────────────────

Building takes 10-15 minutes.

You'll see:
- Yellow circle = Still building
- Green checkmark = Build complete! ✅
- Red X = Build failed (check error messages)

While building, you can close the page and come back later.

GitHub will email you when done.


STEP 8: Download the APK
─────────────────────────

When build is complete (green checkmark):

1. Click on the build job
2. Scroll down to "Artifacts"
3. You'll see: AI-Studio-Pro-APK
4. Click to download
5. APK file (app-release.apk) downloads to your phone

Location: ~/Downloads/app-release.apk


STEP 9: Install on Your Vivo Phone
───────────────────────────────────

On your Vivo:

1. Open Files app
2. Go to Downloads folder
3. Find: app-release.apk
4. Tap it
5. Tap "Install"
6. Wait 3-5 seconds
7. "App installed" message appears
8. App icon appears on home screen

Done! ✅


STEP 10: Setup the App
──────────────────────

1. Tap the AI Studio Pro app icon
2. You'll see "Setup Screen"
3. Get your API key from: https://ai.google.dev
4. Copy the API key
5. Paste into app
6. Tap "Continue"
7. Wait for connection
8. Ready to chat! 🎉


📋 QUICK SUMMARY
================

1. Create GitHub account
   → https://github.com/signup

2. Create repository
   → Name: "ai-studio-pro"

3. Upload ai_studio_pro_complete.zip
   → Click "Add file" > "Upload files"

4. Add build workflow
   → Create file: .github/workflows/build-apk.yml
   → Copy the code I provided above

5. Wait for build
   → Go to "Actions" tab
   → Wait 15 minutes

6. Download APK
   → Click build job
   → Click "Artifacts"
   → Download app-release.apk

7. Install on Vivo
   → Open Files
   → Downloads folder
   → Tap APK
   → Install

8. Setup app
   → Get API key
   → Paste into app
   → Connect

Total time: 25 minutes (15 building + 10 setup)


⏱️ TIME BREAKDOWN
==================

Creating GitHub account:       5 minutes
Creating repository:           2 minutes
Uploading files:               2 minutes
Creating workflow file:        2 minutes
Building (automated):         15 minutes
Downloading APK:              1 minute
Installing on phone:          2 minutes
Setup (API key):              2 minutes

TOTAL: ~30 minutes


✅ STEP-BY-STEP WITH SCREENSHOTS (Text version)
=================================================

STEP 1: Go to GitHub
```
On browser:
→ Type: https://github.com
→ Click "Sign up"
→ Enter email
→ Create password
→ Verify email
→ Done!
```

STEP 2: Create Repository
```
On GitHub:
→ Click "+" icon (top right)
→ Click "New repository"
→ Name: ai-studio-pro
→ Click "Create repository"
```

STEP 3: Upload ZIP File
```
On repository:
→ Click "Add file"
→ Click "Upload files"
→ Select: ai_studio_pro_complete.zip
→ Click "Commit changes"
```

STEP 4: Create Workflow File
```
On repository:
→ Click "Add file"
→ Click "Create new file"
→ Type name: .github/workflows/build-apk.yml
→ Paste the code I provided
→ Click "Commit new file"
```

STEP 5: Check Build Status
```
On repository:
→ Click "Actions" tab
→ You'll see build job running
→ Wait 15 minutes for green checkmark
```

STEP 6: Download APK
```
On build job page:
→ Scroll to "Artifacts"
→ Click "AI-Studio-Pro-APK"
→ File downloads (65 MB)
```

STEP 7: Install on Vivo
```
On Vivo phone:
→ Open Files app
→ Go to Downloads
→ Tap app-release.apk
→ Tap Install
→ Wait 3 seconds
→ Done!
```

STEP 8: Setup App
```
On Vivo:
→ Tap app icon
→ See setup screen
→ Get API key from https://ai.google.dev
→ Paste into app
→ Tap Connect
→ Ready! 🎉
```


🔧 THE BUILD WORKFLOW CODE
===========================

Copy this exactly into: .github/workflows/build-apk.yml

name: Build APK

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Java
      uses: actions/setup-java@v3
      with:
        distribution: 'zulu'
        java-version: '11'
    
    - name: Setup Flutter
      uses: subosito/flutter-action@v2
      with:
        flutter-version: '3.16.0'
        channel: 'stable'
    
    - name: Get dependencies
      run: cd ai_studio_pro && flutter pub get
    
    - name: Build APK
      run: cd ai_studio_pro && flutter build apk --release
    
    - name: Upload APK
      uses: actions/upload-artifact@v3
      with:
        name: AI-Studio-Pro-APK
        path: ai_studio_pro/build/app/outputs/flutter-apk/app-release.apk


❓ FREQUENTLY ASKED QUESTIONS
==============================

Q: Is GitHub free?
A: Yes, completely free for public repositories.

Q: What is GitHub Actions?
A: Automated tasks. It builds your APK for free.

Q: How long does building take?
A: 10-15 minutes. Very fast!

Q: Do I need to do anything while building?
A: No, GitHub does everything. You can close the page.

Q: Will I get notified when done?
A: Yes, GitHub sends email when build finishes.

Q: What if build fails?
A: Rare, but you can check error messages in "Actions" tab.

Q: Can I rebuild?
A: Yes, just go to "Actions" tab and click "Run workflow"

Q: Is my code safe?
A: Yes, it's your repository. Only you can see it.

Q: Can I delete the files after APK is downloaded?
A: Yes, but you can keep them for future rebuilds.

Q: What if I lose the APK?
A: Just rebuild it! Takes 15 minutes again.


🆘 TROUBLESHOOTING
==================

Build won't start:
→ Make sure workflow file is in: .github/workflows/build-apk.yml
→ Check file name is exactly: build-apk.yml
→ Commit and wait 1 minute

Build fails:
→ Usually dependency issue
→ Check error message in "Actions" tab
→ Try rebuilding (click "Run workflow")

APK won't download:
→ Build should be complete (green checkmark)
→ Click on build job
→ Scroll down to "Artifacts"
→ File should be there

Can't install APK:
→ Check 200 MB free space on Vivo
→ Make sure Settings > Apps > Permissions allow unknown sources
→ Try again

APK file corrupted:
→ Download again from GitHub
→ Or rebuild (takes 15 minutes)


✨ ADVANTAGES OF USING GITHUB
==============================

✅ Free
✅ Automatic building
✅ No computer needed
✅ Phone only
✅ Can rebuild anytime
✅ Very reliable
✅ Open source friendly
✅ Learn GitHub at same time


📞 SUPPORT
==========

GitHub help: https://docs.github.com
GitHub Actions: https://github.com/features/actions
Flutter: https://flutter.dev/docs


🎯 YOUR WORKFLOW
================

1. Create GitHub account (5 min)
2. Create repository (2 min)
3. Upload ai_studio_pro_complete.zip (2 min)
4. Create workflow file (2 min)
5. GitHub builds automatically (15 min)
6. Download APK (1 min)
7. Install on Vivo (2 min)
8. Get API key (2 min)
9. Setup app (2 min)
10. Start chatting! 🎉

Total: ~30 minutes


═════════════════════════════════════════════════════════════════

PERFECT SOLUTION FOR YOU!

You have GitHub on your phone.
You can build APK without:
✓ Computer
✓ Codemagic
✓ Other services

Just use GitHub Actions!

It's FREE, EASY, and WORKS GREAT!

═════════════════════════════════════════════════════════════════
