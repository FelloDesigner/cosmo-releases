# Cosmo Thumbnail Generator

Cosmo makes YouTube thumbnails and Instagram posts or carousels in the style of a reference you give it. For YouTube, it reads your script, finds the best moments and generates 16:9 thumbnails in Google Flow or Magnific AI. For Instagram, it measures your reference, keeps its layout, and fills it with your words, pictures and colours. Buddy, Cosmo's little AI agent, keeps you company while it works.

This repository holds the **installers** only. Download the latest version from **[Releases](https://github.com/FelloDesigner/cosmo-releases/releases/latest)**.

## What's New in Cosmo v.0.2 Nebula

### Major: New Features
- Themes: 10 complete looks. Point at one to try it live, click to keep it. A theme changes colours, background, fonts, buttons, sounds and Buddy together.
- Day and night: Cosmo can switch between two themes by himself at the times you choose.
- Buddy has 10 new liveries, including a Christmas one, and 9 moods with their own movements.
- IG Post/Carousel Generator now measures your reference and keeps its layout. Only the words, pictures and colours change, and every movie gets its own accent colour.
- Idea/Prompt: tell Cosmo exactly what you want. Slide-by-slide text has one box for every slide, up to 20.
- Design shows one live canvas for a post and one for every carousel page, all at the same time.
- If a picture can’t be found, Cosmo asks you instead of using a wrong one. Upload several at once and Ideation decides where each one goes, or let AI make it for 0 credits and approve it first.
- Library: every image you download, newest first. Images you don’t download are not stored.
- New start page with Buddy, both generators and your latest downloads.
- Every working step now counts from 0 to 100%.

### Minor: Bug Fixes
- Gemini: Cosmo remembers which free model is used up, waits for a short limit, checks every answer and asks again when something is missing.
- Movie pictures come from the right movie and year. Wrong or unrelated images are refused.
- In the Instagram generator, Magnific only uses models that are free on your plan. Cosmo checks that the cost is 0 before every image.
- Results cards on the Instagram side have the shape of the canvas you chose.
- “Your handle” and “Full script” are gone from the Instagram generator.
- Text on Instagram designs has the size and position of the reference.
- The top bar no longer gets wider than the window while Google Flow or Magnific is working.
- Buddy no longer stands on the progress tags.

<details><summary>Earlier: Cosmo v.0.1 Starlight</summary>

- IG Post/Carousel Generator: give it a reference post or carousel and your topic, movie, script or slide texts. Cosmo studies the style, finds the images, designs every page live and saves PNG, JPG or an editable PSD.
- Two generators side by side: YT Thumbnail Generator and IG Post/Carousel Generator, each with its own inner tabs.
- Stock images and movie stills from TMDB, Pexels, Unsplash, Pixabay, Openverse and Wikimedia Commons. What no library has is made in Google Flow or Magnific.
- Intro animation with Buddy when Cosmo opens.
- Settings are now split into 7 sections, with a new Keyboard Shortcuts section where you add your own keys.
- Accent colour picker, UI scale slider and a clearer App Interface Style. Button and Window styles work on top of it.
- Progress on the Taskbar or Dock icon, and a “Done!” notification when Cosmo finishes in the background.
- Hover any button to see what it does. Buddy keeps you company on empty pages.
- Google Flow uploads: Cosmo now recognises the new image itself instead of searching for its name again and again.
- Magnific: Cosmo opens the real Image Generator with the model picker and image upload, and checks the project, model and 2K before every image.
- Glass strength, Button styles and Window styles now work on every window and button.
- The shadow under Results cards is no longer cut off, and the Results page scrolls more smoothly.
- Uploads up to 100 MB, with clear error messages and a Retry button.
- Smoother change between tabs, and old update files are deleted automatically.
- The API key note in About is corrected: Google Flow and Magnific only need a sign-in.
</details>

<details><summary>Earlier: CTG ver.0.0.7</summary>

- **Automatic updates.** When Cosmo opens, it checks this page. If a new version is out, it shows **"New Version Available"** with **Download & Update Now**. On Windows and Mac it installs itself and reopens. From now on you won't need to download setups by hand.
- **What's New popup** after every update, split into **Major** (features, sections, tabs, abilities) and **Minor** (bug fixes and polish).
- **About tab** after Settings: supported platforms, developer (FelloDesigner), GitHub, current version, Buy me a Coffee, a What's New dropdown and the API-key note. Includes a **Check for updates** button.
- **Magnific AI indicator** next to Google Flow in the top right. The generator in use lights up with "IN USE".
- **App styles for the whole app:** Default, Neumorphism, Neubrutalism, Skeuomorphism, Flat, Liquid Glass, Claymorphism and Glassmorphism now restyle windows, buttons, tabs and Results cards.
- **Roundness sliders** for Windows and Buttons, plus the Corner roundness slider for Results cards.
- Results cards no longer overlap each other or the next moment header, and have more space between them.
- Lighter download effect, so no more lag on Windows and Mac.
- Selected buttons in Settings no longer stick out of their rounded box, and corners are less round by default.
</details>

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
  3. In Cosmo, open **Settings → Cosmo's Brain & Accounts**, paste the key, then click **Test key** and **Apply / Save**.

  Without a key, the YouTube side falls back to a basic built-in word scanner. The Instagram side needs the key.
- **Stock libraries, free and optional (Instagram side):** Openverse and Wikimedia Commons work without a key. For more pictures, add your own free keys in **Settings → Cosmo's Brain & Accounts**:
  - Movie stills and posters: TMDB, https://www.themoviedb.org/settings/api
  - Photos: Pexels, https://www.pexels.com/api/
  - Photos: Unsplash, https://unsplash.com/developers
  - Photos: Pixabay, https://pixabay.com/api/docs/
- **Google Flow, free with your Flow plan:** the first time you generate, Cosmo opens its own browser window. Sign in there with **your own** Google account. Cosmo remembers the sign-in on your PC.
- **Magnific AI, uses your Magnific credits:** Magnific runs on magnific.com in **your own** signed-in account, so no API key is needed for it. Sign in once from **Settings → Cosmo's Brain & Accounts**. On the YouTube side, generations spend **your** Magnific credits. The Instagram side only uses models that are free on your plan.

Your keys and sign-ins are stored only on your own computer, in `%APPDATA%\Cosmo Thumbnail Generator\` on Windows or `~/Library/Application Support/Cosmo Thumbnail Generator/` on Mac. Each key is only sent to the service it belongs to.

---

## Installation (Windows 10 / 11, 64-bit)

1. Open **[Releases](https://github.com/FelloDesigner/cosmo-releases/releases/latest)** and download **`Cosmo.v.0.2.Nebula.Setup.exe`**.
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

### YT Thumbnail Generator
1. **Reference:** add your **script** (TXT, DOCX, PDF), a **reference thumbnail** and a **host / subject photo**, then press **Generate Thumbnails**.
2. **Ideation:** Cosmo reads the script and studies the reference. **Pick 1, 2 or 3 moments** and the image model. Each moment gets 3 thumbnails.
3. **Results:** open, compare and download your thumbnails as PNG or JPG.

### IG Post/Carousel Generator
1. **Reference:** add one image for a post, or several for a carousel. Choose the canvas ratio, then write your idea, a movie name, or the text for every slide.
2. Cosmo measures the layout (**Ideation**), finds the pictures (**Downloading Stock**) and builds every page live (**Design**). If a picture can't be found, he asks you to upload one, or makes it with AI for 0 credits and shows it to you first.
3. **Results:** save as PNG, JPG or an editable PSD.

## Versions

| Version | Highlights |
|---|---|
| Cosmo v.0.2 Nebula | 10 themes with day/night, Buddy liveries and moods, exact-layout Instagram generator, Library, start page, 0 to 100% for every step |
| Cosmo v.0.1 Starlight | IG Post/Carousel Generator, stock libraries, intro, Settings in 7 sections, keyboard shortcuts, fixed uploads in Flow and Magnific |
| CTG ver.0.0.7 | Auto-update, What's New popup, About tab, Magnific indicator, app-wide styles, roundness sliders, results overlap fix, lighter download effect |
| CTG ver.0.0.6 | Reliable uploads in Flow and Magnific (waits for each image, checks before Generate), faster uploads, Mac Cmd+A fix, activity log |
| CTG ver.0.0.5 | Windows + Mac (Apple Silicon & Intel). Steps run strictly in order, 3 thumbnails per chosen moment, Flow (Nano Banana Pro / 3, 2K), Magnific (Nano Banana Pro / 3 / 2.1 / 2, Kling 4.0, 2K), Ideation tab, more fonts, animated backgrounds, window and card styles |

For personal use. Generated images follow the terms of Google Flow and Magnific AI.
