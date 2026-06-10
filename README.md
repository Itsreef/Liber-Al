# Liber AL · Chapter I — Memorization App

A mobile-first Progressive Web App (PWA) to memorize all 66 verses of Liber AL vel Legis Chapter I in 13 weeks.

---

## Deploy to GitHub Pages (free, ~10 min)

1. Go to https://github.com and sign in (or create a free account)
2. Click **+** → **New repository**
   - Name it: `liber-al` (or anything you like)
   - Set to **Public**
   - Click **Create repository**
3. Click **uploading an existing file** on the next screen
4. Drag all files from this folder into the upload area:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (with both .png files inside)
5. Click **Commit changes**
6. Go to **Settings → Pages**
7. Under "Source", select **Deploy from a branch** → `main` → `/ (root)`
8. Click **Save**
9. Wait ~60 seconds, then your app is live at:
   `https://YOUR-USERNAME.github.io/liber-al/`

---

## Add to your phone home screen

### iPhone (Safari)
1. Open your GitHub Pages URL in **Safari**
2. Tap the **Share** button (box with arrow)
3. Scroll down → tap **Add to Home Screen**
4. Tap **Add**
5. The app icon appears on your home screen and runs full-screen

### Android (Chrome)
1. Open your GitHub Pages URL in **Chrome**
2. Tap the **⋮** menu (top right)
3. Tap **Add to Home screen** or **Install app**
4. Tap **Add**

---

## Features
- 4 practice modes: Flashcard, First Word, Fill the Blank, Free Recite
- Mastery tracking: new → learning → mastered (3 correct answers)
- Missed verses auto-reshuffle to the end of the queue
- 13-week schedule with thematic groupings
- Full offline support after first load
- Progress saves to your device

---

## Alternative: Netlify (even simpler)
1. Go to https://netlify.com → sign up free
2. Drag the entire `liber-al-app` folder onto the Netlify dashboard
3. It deploys instantly with a live URL — no Git required
