# لائیو مترجم / Live Translator

Two people talk through one phone: one speaks, the app translates and reads the translation aloud on the loudspeaker.
Languages: English, اردو (Urdu), العربية (Arabic), 中文 (Chinese).

- Speech to text: Android's own recognizer (`@capacitor-community/speech-recognition`)
- Translation: MyMemory (free, no key), Claude API, or Google Cloud Translation (set in the app's Settings)
- Text to speech: the phone's Text-to-speech engine (`@capacitor-community/text-to-speech`)

## Build the APK on GitHub
1. Push this folder to a GitHub repository (branch `main`).
2. Open the repository's **Actions** tab. The workflow "Build Android APK" starts by itself (or press **Run workflow**).
3. When it finishes (about 5–10 minutes), open the repository's **Releases** page, tap **Live Translator (latest build)** and download `LiveTranslator.apk`.
4. Install it on the phone (allow "install unknown apps" for your browser when asked).

## Use
Open the app, allow the microphone, pick each person's language, tap a mic and speak.
Settings: choose the translation service, add an API key, "auto turn" mode, face-to-face mode, voice speed.

## Run in a browser (optional)
`www/index.html` also works in Android Chrome over HTTPS (it uses the browser's own speech features there).
