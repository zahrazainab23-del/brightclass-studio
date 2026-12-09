# BrightClass Studio — Recreated Package (Web PWA Starter + Windows V2)

This archive combines the user's previously saved `BrightClass_Studio_Enhanced_V2` Windows/Python project with a new Node.js browser-installable PWA starter. The supplied `Complete Unit Lesson (2).mp4` is included as a sample video.

## Run the Web/PWA starter locally

Requirements: Node.js 20 or newer.

1. Extract this ZIP.
2. Open a terminal in this folder (the folder containing `package.json`).
3. Run `npm start`.
4. Open `http://localhost:3000` in a browser.

For PWA installation, use HTTPS on a deployed host or `localhost` during local testing. Use the browser's Install app option when available.

## Deploy to Render

- Create a GitHub repository and upload the contents of this folder (not the ZIP itself).
- In Render, create a **Web Service** connected to that repository.
- Runtime: Node.
- Build command: `npm install` (there are no external npm dependencies).
- Start command: `npm start`.
- Render supplies `PORT`; the server reads it automatically.

## What the Web PWA starter currently does

- Responsive colorful dashboard for mobile and desktop.
- Lesson title, class, subject, language and lesson text form.
- Live lesson-card preview.
- Save up to 100 lesson drafts in browser local storage on that device.
- Browser text-to-speech playback using voices available on the user's device/browser (voice gender and availability are not guaranteed).
- Download lesson notes as TXT.
- Play the included MP4 sample and preview a video selected from the local device.
- PWA manifest, app icon, service worker and install support where browser/platform permits.

## Important limitations — read before publishing

This is a **PWA starter**, not a finished cloud video-rendering service. It does not yet generate MP4 files in the browser or on a server, provide user accounts/cloud lesson sync, batch video rendering, paid subscriptions, or automatic JazzCash/Easypaisa payments. Browser speech playback is not embedded in exported video. Offline caching covers the app shell; the sample MP4 is not precached. These features require separate implementation and testing before public launch.

The original Windows/Python application is preserved in `legacy-windows/BrightClass_Studio_Enhanced_V2/`. Its README and batch files explain its local installation and MP4 generation workflow. It is separate from the new web PWA.

## Security and privacy

- No payment credentials or secret keys are included.
- Lesson drafts are stored locally in the browser, not uploaded to a server.
- Do not publish private student information in lesson text or sample videos.
- Confirm that you own or have permission to distribute all videos and teaching materials before public deployment.
