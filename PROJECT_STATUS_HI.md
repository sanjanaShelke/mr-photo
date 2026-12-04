# Mr. Photo — वास्तविक प्रोजेक्ट स्थिति (29 नवम्बर 2026)

## v1.1 में अभी जोड़ा गया
- ऐप का Material 3 थीम अब डार्क ब्लैक/पर्पल है; AppBar, cards और input fields का रंग एकसार किया गया.
- Dashboard, upload और download स्क्रीन के कुछ hard-coded light-theme text रंग हटाकर theme-aware किए गए.

## अभी तक source में मौजूद
- Flutter app का शुरुआती ढाँचा और login/dashboard/gallery screens.
- Supabase email/password auth service और session restore/logout flow का शुरुआती integration.
- Photographer profile bootstrap SQL.
- Private media upload service और upload UI.
- Selfie search और original-download के शुरुआती repository/service/screens.
- `create-order` और `create-download-url` Supabase Edge Function source.
- Storage policies, database schema और ₹1 प्रति फोटो commission ledger migration का शुरुआती source.

## अभी तक प्रमाणित नहीं / लाइव नहीं
- इस पैकेज v1.1 में UI theme update किया गया है; Flutter/Dart compiler से build नहीं किया गया; इस environment में Flutter/Dart CLI उपलब्ध नहीं है.
- कोई Supabase project URL/anon key नहीं; इसलिए backend से live connection/auth/database/storage परीक्षण नहीं हुआ.
- UPI payment provider integration और provider-signed webhook verification नहीं है. Pending order को paid मानना सुरक्षित नहीं.
- AI face matching का production embedding/index/search backend नहीं है.
- ₹1 commission का वास्तविक settlement/payout integration और reconciliation परीक्षण नहीं हुआ.
- Android APK/AAB और iOS IPA build/sign नहीं हुए; physical device QA नहीं हुआ.
- Play Store/App Store listing, privacy policy, terms, support contact और publication नहीं हुई.

## अगले काम — सही क्रम
1. Supabase project बनाकर URL और anon key configure करना; service-role key केवल server secrets में रखना.
2. SQL migrations चलाना, private bucket और RLS policies deploy करना; photographer/client roles और gallery ownership verify करना.
3. Email/OTP auth, password reset, invite flow और profile onboarding का end-to-end test.
4. Original-quality photo/video upload, metadata, resumable/retry behavior, private access और signed-download test.
5. UPI payment gateway account/API integration; signed webhook, idempotency, refund/failure handling और paid-order verification.
6. ₹1 commission ledger को paid transaction से जोड़ना; reconciliation और payout प्रक्रिया.
7. Face matching के लिए consent, secure template/embedding storage, search service, deletion/retention controls और accuracy testing.
8. Security review, privacy/terms, load testing, crash/error monitoring और backup/restore test.
9. Flutter build, Android signing, device QA; फिर iOS signing/device QA.
10. Store assets, policy declarations, review submission और release.

## जरूरी उपयोगकर्ता-निर्भर चीजें
- Supabase project account/project (यूज़र ने अभी नहीं बनाया है).
- UPI/payment provider merchant account और KYC.
- Android release signing key; iOS release के लिए Apple Developer account.
- Privacy/terms के लिए व्यवसाय/संपर्क विवरण और face-search consent wording.

## स्पष्टता
यह source-code milestone है, तैयार/चलता हुआ ऐप या installable APK नहीं. किसी भी live integration, build या store approval का दावा तभी किया जाएगा जब उसे वास्तव में deploy/build/test किया जाए. यूज़र के पासवर्ड, OTP, service-role key या signing private key चैट में साझा नहीं करवानी है.
