# MANNAT MOBILE – Android APK बनाने की गाइड

आपको कोडिंग नहीं करनी है। सिर्फ Firebase (फ्री) और GitHub (फ्री) पर कुछ क्लिक करने हैं।

## 1. Firebase प्रोजेक्ट
1. https://console.firebase.google.com खोलें → **Add project** → नाम: `mannat-mobile`।
2. **Build → Authentication → Get started → Email/Password** चालू करें।
3. **Users → Add user** से दो अकाउंट बनाएं: एक Owner का, एक Staff का (ईमेल + पासवर्ड)।
   हर यूजर की **User UID** कॉपी करके रखें।
4. **Build → Firestore Database → Create database** → Location: `asia-south1 (Mumbai)` → Production mode।
5. Firestore के **Rules** टैब में इस फोल्डर की `firestore.rules` फाइल का पूरा टेक्स्ट पेस्ट करके **Publish** करें।
6. Firestore में **Start collection** → नाम `users`:
   - Document ID = Owner की UID, field `role` (string) = `owner`
   - दूसरा document: ID = Staff की UID, field `role` = `staff`

## 2. ऐप को Firebase से जोड़ें
1. Project settings (⚙) → **Your apps → Web (</>)** → ऐप रजिस्टर करें।
2. जो `firebaseConfig` दिखे, उसकी वैल्यू `www/firebase-config.js` में भर दें।

## 3. APK बनवाएं (GitHub से)
1. https://github.com पर नया **private** repository बनाएं।
2. इस पूरे फोल्डर की फाइलें (`.github` फोल्डर समेत) repository में Upload करें।
3. **Actions** टैब → **Build APK** → **Run workflow**। 5–10 मिनट लगेंगे।
4. पूरा होने पर रन खोलें → नीचे **Artifacts** से `MANNAT-MOBILE-apk` डाउनलोड करें → ZIP खोलें → `app-debug.apk`।
5. APK फोन में भेजें और इंस्टॉल करें (Unknown sources की अनुमति देनी होगी)।

## ध्यान रखें
- Staff अकाउंट Reports का स्क्रीन नहीं देखता, पर डेटा तकनीकी रूप से पढ़ सकता है।
- Delete का अधिकार सिर्फ Owner को है (नियमों में)।
- पहली बार चलाने के लिए इंटरनेट चाहिए। उसके बाद ऐप ऑफलाइन भी खुलता है और नेट आने पर डेटा सिंक हो जाता है।
- यह debug APK है, Play Store के लिए नहीं। Play Store के लिए बाद में signed release बनानी होगी।
