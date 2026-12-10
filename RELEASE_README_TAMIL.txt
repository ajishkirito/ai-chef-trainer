CHEF TRAINER AI — RELEASE PACKAGE

இந்த package ஒரு installable PWA (Progressive Web App) web release.

கோப்புகள்:
- index.html: app
- manifest.webmanifest: install metadata
- service-worker.js: same-origin app shell caching
- icons/: 192px மற்றும் 512px icons
- PRIVACY_POLICY_DRAFT.md: வெளியீட்டுக்கு முன் நிரப்ப வேண்டிய privacy policy draft
- PLAY_STORE_LISTING_DRAFT.md: Play Store listing draft

இயக்குவது:
1. எல்லா கோப்புகளையும் HTTPS hosting-ல் ஒரே folder structure-ல் upload செய்யவும்.
2. index.html-ஐ அந்த HTTPS URL-ல் திறக்கவும்.
3. Android Chrome menu-வில் Install app / Add to Home screen தேர்வு செய்யவும்.
4. Service worker install ஆன பிறகு app shell offline-ல் திறக்க உதவும்.

முக்கிய வரம்புகள்:
- Phone number screen local profile மட்டுமே; Firebase OTP authentication இல்லை.
- Data இந்த device/browser-ல் மட்டுமே சேமிக்கப்படும்; cloud sync இல்லை.
- Chat local-only; public user-to-user messaging இல்லை.
- Video uploads cloud-க்கு செல்லாது; browser session-ல் local preview மட்டுமே.
- Tutor offline rule-based guidance; connected AI API இல்லை.
- PWA package என்பது Android App Bundle (.aab) அல்ல. Google Play Store submission-க்கு Android wrapper/TWA அல்லது native Android project, signed AAB, developer account, privacy policy URL, Data safety declaration, screenshots மற்றும் Play Console review தேவை.

இந்த build-ஐ Google Play-க்கு AAB எனக் கூறி upload செய்ய வேண்டாம். Production backend மற்றும் Play release pipeline இன்னும் அமைக்கப்பட வேண்டும்.
