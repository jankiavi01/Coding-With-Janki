CODING WITH JANKI - ANDROID STARTER
====================================

इस ZIP में:
- www/index.html: आपकी मौजूदा HTML ऐप + नए फीचर्स
- package.json / capacitor.config.json: Android Capacitor wrapper
- firebase-config.example.js: Firebase config template

UI/ANIMATION:
मूल HTML के मौजूदा CSS rules और animation keyframes को नहीं बदला गया है।
नए controls मौजूदा dark/red styles का उपयोग करते हैं।

काम करने वाले नए frontend फीचर्स:
1. Voice input (Android WebView/browser के SpeechRecognition support पर निर्भर)
2. Flipkart operations mail templates
3. पुराने email को context बनाकर AI reply draft
4. English/Hindi/Hinglish output selection (AI prompt में भेजा जाता है)
5. Multiple file selection और filenames display
6. Gmail send flow with OAuth + selected attachments

जरूरी setup:
A) AI:
   यह ऐप अभी भी original Claude `claude.use("sample")` runtime पर निर्भर है।
   इसे सामान्य Android APK में चलाने के लिए सुरक्षित AI backend/API endpoint बनाना होगा।
   HTML में कोई API secret न डालें।

B) Gmail:
   www/index.html में YOUR_GOOGLE_OAUTH_CLIENT_ID को अपने Google Cloud OAuth
   Web Client ID से बदलें। Gmail API enable करें और OAuth consent screen configure करें।
   Production में Android package name + SHA-1 fingerprint वाला Android OAuth client
   और सही redirect/origin configuration भी सेट करें। Gmail send permission user consent
   के बाद ही काम करेगी।

C) Firebase:
   Firebase project बनाएं, Phone Authentication enable करें, authorized domains और
   Android app SHA fingerprints configure करें। Firestore/Storage security rules लगाएं।
   अभी original demo OTP login मौजूद है; वास्तविक phone OTP और cloud history के लिए
   Firebase Auth + Firestore integration अगला backend configuration step है।
   firebase-config.example.js template है, अभी wired production backend नहीं है।

Android APK build (PC पर Android Studio/Node.js के साथ):
1. ZIP extract करें.
2. Project folder में terminal खोलें.
3. npm install
4. npx cap add android
5. npx cap sync android
6. npx cap open android
7. Android Studio में Gradle sync करें, फिर Build > Build Bundle(s) / APK(s) > Build APK(s).

महत्वपूर्ण सीमाएं:
- यह तैयार source/project starter है, signed production APK नहीं।
- Voice recognition device/browser support पर निर्भर है।
- Gmail भेजने के लिए OAuth configuration और user consent जरूरी है।
- Firebase credentials/configuration के बिना वास्तविक cloud login/history चालू नहीं हैं।
- File attachment Gmail send के समय जोड़ी जाती है; AI model को file contents नहीं भेजे जाते।
- ऐप के पुराने Admin phone-number check को production security न मानें। Admin role
  server-side Firebase custom claims/security rules से लागू करें।
