# Mr. Photo – Flutter app foundation

यह मौजूदा Mr. Photo प्रोजेक्ट के लिए ऐप-सोर्स का शुरुआती आधार है; नया Supabase प्रोजेक्ट बनाने के लिए नहीं है।

## अभी क्या शामिल है
- Flutter ऐप का शुरुआती ढाँचा
- Supabase Auth से ईमेल/पासवर्ड लॉगिन और साइन-अप का कोड
- लॉगिन के बाद फोटोग्राफर होम स्क्रीन
- पहले तैयार किया गया database schema (`supabase/schema.sql`)

## चलाने के लिए
1. Flutter SDK और Android Studio/Xcode सेटअप करें।
2. अपने **मौजूदा** Supabase प्रोजेक्ट के SQL Editor में `supabase/schema.sql` चलाएँ।
3. Supabase से Project URL और publishable/anon key लें। `service_role` key कभी ऐप में न डालें।
4. टर्मिनल में चलाएँ:

```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_KEY
```

## महत्वपूर्ण सुरक्षा बातें
- यह foundation है; अभी production-ready ऐप नहीं है।
- पासवर्ड Supabase Auth संभालता है; ऐप की अपनी table में password न रखें।
- फोटो/वीडियो के लिए Supabase Storage में private bucket बनना चाहिए।
- Original media को client-side resize/re-encode न करें।
- असली डाउनलोड से पहले server/Edge Function को gallery ownership और paid-order status जाँचना होगा।
- UPI payment को provider webhook से server पर verify करना होगा; client app के भरोसे payment paid न मानें।
- SQL policies को वास्तविक photographer/client flows के साथ staging में जाँचें; production launch से पहले security review आवश्यक है।

## सीमा
इस चैट से आपके Supabase खाते में बदलाव या Android/iOS build/signing अपने-आप नहीं हो सकता। यह source code और setup आधार तैयार करता है; account connection, storage, payment integration, testing और publishing आगे के चरण हैं।
