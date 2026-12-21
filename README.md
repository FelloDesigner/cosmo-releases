# Cosmo Thumbnail Generator (CTG)

Cosmo reads your video script, studies a reference YouTube thumbnail and your host photo, finds the best moments for a thumbnail, and generates 16:9 thumbnails in Google Flow or Magnific AI. Buddy, Cosmo's little AI agent, keeps you company while it works.

This repository holds the **installers** only. Download the latest version from **[Releases](https://github.com/FelloDesigner/cosmo-releases/releases/latest)**.

## What's New in CTG ver.0.0.7

### Major
- **Automatic updates.** When Cosmo opens, it checks this page. If a new version is out, it shows **"New Version Available"** with **Download & Update Now**. On Windows and Mac it installs itself and reopens. From now on you won't need to download setups by hand.
- **What's New popup** after every update, split into **Major** (features, sections, tabs, abilities) and **Minor** (bug fixes and polish).
- **About tab** after Settings: supported platforms, developer (FelloDesigner), GitHub, current version, Buy me a Coffee, a What's New dropdown and the API-key note. Includes a **Check for updates** button.
- **Magnific AI indicator** next to Google Flow in the top right. The generator in use lights up with "IN USE".
- **App styles for the whole app:** Default, Neumorphism, Neubrutalism, Skeuomorphism, Flat, Liquid Glass, Claymorphism and Glassmorphism now restyle windows, buttons, tabs and Results cards.
- **Roundness sliders** for Windows and Buttons, plus the Corner roundness slider for Results cards.

### Minor
- Results cards no longer overlap each other or the next moment header, and have more space between them.
- Lighter download effect, so no more lag on Windows and Mac.
- Selected buttons in Settings no longer stick out of their rounded box, and corners are less round by default.

<details><summary>Earlier: CTG ver.0.0.6</summary>

- Reliable uploads in Google Flow and Magnific AI: Cosmo waits for each image to finish before generating, and checks both images before Generate.
- Faster uploads (copies resized to at most 2048 px), Mac Cmd+A fix, activity log in Settings.
</details>

## ⚠️ Important: use your own keys and accounts

**You've to add your own Google AI Studio and Magnific AI API key into the App.**

No keys or accounts come with Cosmo. Nothing from the developer's account is included in the app or in this repository.

- **Google AI Studio (Gemini), free:** Cosmo uses Gemini to read your script, find the best moments, study the reference thumbnail and write the image prompts.
  1. Go to https://aistudio.google.com/apikey and sign in with your Google account.
  2. Click **Create API key** and copy it.
  3. In Cosmo, open **Settings → Cosmo's brain – Gemini**, paste the key, then click **Test key** and **Apply / Save**.

  Without a key, Cosmo falls back to a basic built-in word scanner.
- **Google Flow, free with your Flow plan:** the first time you generate, Cosmo opens its own browser window. Sign in there with **your own** Google account. Cosmo remembers the sign-in on your PC.
- **Magnific AI, uses your Magnific credits:** in ver.0.0.5, Magnific runs on magnific.com in **your own** signed-in account, so no API key is needed for it. Open **Settings → Magnific AI → Open Magnific & sign in** and sign in once. Generations spend **your** Magnific credits.

Your keys and sign-ins are stored only on your own computer, in `%APPDATA%\Cosmo Thumbnail Generator\`. They are never uploaded anywhere.

---

## Installation (Windows 10 / 11, 64-bit)

1. Open **[Releases](https://github.com/FelloDesigner/cosmo-releases/releases/latest)** and download **`Cosmo.Thumbnail.Generator.Setup.CTG.ver.X.X.X.exe`**.
2. Run the setup file. If Windows SmartScreen shows "Windows protected your PC", click **More info → Run anyway**. The app isn't code-signed yet.
3. Follow the installer. It adds a Start-menu and desktop shortcut.
4. Open **Cosmo Thumbnail Generator** and add your Gemini key in **Settings** (see above).
5. **Google Chrome** (or Microsoft Edge) must be installed. Cosmo uses it for Google Flow and Magnific.

**Updating:** from CTG ver.0.0.7 on, Cosmo updates itself. When a new version is out, it shows "New Version Available" as soon as you open it. Click **Download & Update Now**. Your settings and sign-ins are kept.

**Uninstalling:** Windows Settings → Apps → *Cosmo Thumbnail Generator* → Uninstall.

## Installation (Mac)

1. Check your Mac's chip: Apple menu  → **About This Mac**.
   - **Chip: Apple M1 / M2 / M3 / M4** → download **`…mac-arm64.zip`**
   - **Processor: Intel** → download **`…mac-x64.zip`**
2. Double-click the zip to unzip it, then drag **Cosmo Thumbnail Generator** into **Applications**.
3. Open it. The app isn't notarized by Apple yet, so the first time macOS says it can't verify the developer:
   - **macOS 15 or newer:** click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Cosmo Thumbnail Generator, then confirm.
   - **Older macOS:** right-click (or Control-click) the app → **Open** → **Open**.
4. If macOS says the app **"is damaged and can't be opened"**, open **Terminal**, paste this line and press Return, then open the app again:
   ```
   xattr -cr "/Applications/Cosmo Thumbnail Generator.app"
   ```
5. **Google Chrome** (or Microsoft Edge) must be installed. Add your Gemini key in **Settings** (see above).

---

## How to use

1. **Home:** add your **script** (TXT, DOCX, PDF), a **reference thumbnail** and a **host / subject photo**, then press **Generate Thumbnails**.
2. Cosmo reads the script and studies the reference. You can watch it work in the **Ideation** tab.
3. **Pick 1, 2 or 3 moments** and the image model (Google Flow or Magnific AI). Each moment gets 3 thumbnails, so you get 3, 6 or 9.
4. **Results:** open, compare and download your thumbnails as PNG or JPG.

## Versions

| Version | Highlights |
|---|---|
| CTG ver.0.0.7 | Auto-update, What's New popup, About tab, Magnific indicator, app-wide styles, roundness sliders, results overlap fix, lighter download effect |
| CTG ver.0.0.6 | Reliable uploads in Flow and Magnific (waits for each image, checks before Generate), faster uploads, Mac Cmd+A fix, activity log |
| CTG ver.0.0.5 | Windows + Mac (Apple Silicon & Intel). Steps run strictly in order, 3 thumbnails per chosen moment, Flow (Nano Banana Pro / 3, 2K), Magnific (Nano Banana Pro / 3 / 2.1 / 2, Kling 4.0, 2K), Ideation tab, more fonts, animated backgrounds, window and card styles |

For personal use. Generated images follow the terms of Google Flow and Magnific AI.
