JIBON TAILOR - J9 FIXED ENGLISH PACKAGE

Upload all 5 files to the SAME GitHub Pages folder:
1. index.html
2. manifest.json
3. sw.js
4. icon-192x192.png
5. icon-512x512.png

Fixes:
- Actual 192x192 and 512x512 PNG icon files (previous files were 1536x1536 despite the manifest claiming smaller sizes).
- English visible interface/alerts.
- Print now creates a clean invoice-only print document in Chrome/PWA, hiding all action buttons.
- Android WebView Print uses the native share sheet when file sharing is supported, with PNG fallback.
- Download PNG keeps a dedicated download path.
- Share PNG uses the native share sheet when supported.
- Direct WhatsApp opens the customer's WhatsApp chat.
- Camera uses the native HTML capture="environment" input.

Camera note:
A GitHub HTML/PWA cannot force an APK wrapper's file chooser to open the camera if that wrapper only exposes Gallery. The APK/WebView wrapper must support camera capture and CAMERA permission.
