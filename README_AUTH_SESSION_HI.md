# Mr. Photo v0.8 — Login Session Update

इस milestone में ऐप का authentication flow आगे बढ़ाया गया है:

- Supabase session मौजूद होने पर Dashboard खुलता है।
- App दोबारा खोलने पर मौजूदा session restore होता है।
- Logout करने पर Supabase session बंद होता है और Login स्क्रीन दिखती है।
- Login screen पर password दिखाने/छिपाने का control जोड़ा गया है।
- Forgot password से Supabase reset email request भेजी जाती है।

## इसे चलाने के लिए अभी भी जरूरी

Supabase project URL और public anon/publishable key के साथ build करें:

```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```

Supabase Auth में Email provider और सही redirect/site URL सेट होना चाहिए। केवल public anon/publishable key ऐप में इस्तेमाल करें; service-role key कभी ऐप में न डालें।

## जाँच की स्थिति

यह source-code milestone है। इस कार्य वातावरण में Flutter/Dart SDK उपलब्ध नहीं है, इसलिए compile, Android APK build और वास्तविक device test नहीं किए गए। Supabase credentials न होने से live login/reset flow भी अभी verify नहीं है।
