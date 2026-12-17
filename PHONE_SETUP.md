# JARVIS phone-first install

This is a PWA-ready version of the visual/voice prototype. It is not the full AI or native wake-word app yet.

## Publish using only your Android phone
1. Sign in to GitHub in Chrome and create a new **public** repository named `jarvis-mobile`.
2. In the repository, choose **Add file → Upload files**.
3. Upload all four files in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `jarvis-icon.svg`.
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the Pages URL shown on that screen in Chrome on Android.
7. In Chrome, open the three-dot menu and choose **Install app** or **Add to Home screen**.

## What works now
- Iron Man-inspired JARVIS HUD
- Typed demo commands
- Browser speech recognition where supported and permitted
- Spoken demo responses using device speech synthesis

## Important limitations
- This PWA does not continuously listen for "Hey JARVIS" while closed or while the phone is locked.
- Browser speech recognition support varies by browser/device and may require internet.
- The AI backend must be deployed separately. Never put an OpenAI API key in these files.
- True wake-word detection needs a native Android app, a custom wake-word model, user-granted microphone permission, and a visible foreground-service notification. Android restricts starting microphone services from the background. The service must be started while the app is visible. See Android's official foreground-service guidance.
