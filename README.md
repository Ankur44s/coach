# Coach — Ankur's Daily System

Your personal fitness coaching PWA. Installs on Android like a native app.

---

## Files in this folder
- `index.html` — The full app
- `manifest.json` — PWA install config
- `sw.js` — Service worker (offline support)
- `icon-192.png` — App icon (small)
- `icon-512.png` — App icon (large)

---

## HOW TO DEPLOY (Free — GitHub Pages)

### Step 1: Create a GitHub account
Go to https://github.com and sign up if you don't have one.

### Step 2: Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Repository name: `coach` (or anything you like)
3. Set to **Public**
4. Click **Create repository**

### Step 3: Upload your files
1. On the repository page, click **Add file → Upload files**
2. Drag and drop ALL 5 files:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
3. Click **Commit changes**

### Step 4: Enable GitHub Pages
1. Go to your repository → **Settings**
2. Scroll to **Pages** (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)**
5. Click **Save**

### Step 5: Get your URL
After ~60 seconds, your app will be live at:
`https://YOUR-GITHUB-USERNAME.github.io/coach/`

---

## INSTALL ON ANDROID

1. Open **Chrome** on your Android phone
2. Go to your app URL
3. Tap the **⋮ menu** (three dots, top right)
4. Tap **"Add to Home screen"**
5. Tap **"Install"**

It will appear on your home screen with the orange icon, just like a real app.

---

## FEATURES
- ✅ Workout tick-off — check each exercise as you complete it
- 🔥 Auto streak tracking — completes when all exercises ticked
- 📊 Progress calendar — see every gym day marked in orange
- 📊 Stats — total sessions, this month, this week, best streak
- ⚡ 15 behavioral science tips from your coaching session
- 💡 15 workout science tips
- 🔔 In-app reminders (when screen is on the app)
- 👤 Profile with BMI, protein target, and calorie calculator
- 💾 All data saves locally on your phone — works offline

---

## FOR BACKGROUND ALARMS
The app fires reminders while it's open on screen. For true background alarms
that fire even when your phone is locked, set matching alarms in your
phone's Clock app:
- 9:30 PM — "Journal 📓"
- 5:45 AM — "Wake Up ⏰"
- 6:00 AM — "Gym 🏋️"
