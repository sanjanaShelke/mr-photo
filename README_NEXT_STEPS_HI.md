# Mr. Photo – अगला डेवलपमेंट पैकेज

इस संस्करण में पिछले Flutter foundation के साथ दो सुरक्षित Supabase Edge Function के शुरुआती स्रोत जोड़े गए हैं:

- `create-order`: लॉग-इन client की पहचान, gallery media की जाँच और सर्वर पर कुल कीमत निकालकर pending order बनाता है।
- `create-download-url`: client की gallery ownership और paid order जाँचकर private Storage से 90 सेकंड का signed URL देता है।

## जरूरी सेटअप (अकाउंट/प्रोजेक्ट के बिना लाइव नहीं हो सकता)
1. Supabase project और उसके URL/anon key की जरूरत है।
2. Private Storage bucket `mr-photo-originals` बनाएं।
3. Edge Functions deploy करें और Supabase के server secrets में `SUPABASE_SERVICE_ROLE_KEY` रखें। इसे Flutter या किसी सार्वजनिक फाइल में न रखें।
4. `create-order` अभी केवल pending order बनाता है। वास्तविक UPI payment initiation और provider-signed webhook अभी बाकी हैं; webhook verification के बिना order को paid न करें।
5. Flutter screens को इन functions से जोड़ना, upload UI, client invitation/OTP, face-match backend, Android/iOS signing और device testing बाकी हैं।

## सुरक्षा नोट
यह source code implementation milestone है, प्रकाशित/चलता हुआ ऐप नहीं। बिना आपके cloud project, payment merchant account, signing credentials और वास्तविक डिवाइस परीक्षण के live login, upload, payment या release का दावा नहीं किया जा सकता।

## v0.7 — Upload screen
Dashboard में अब **Upload Photos / Videos** का entry point और `UploadMediaScreen` है। यह file picker से supported image/video चुनकर private bucket upload service चलाता है। विस्तृत setup और सीमाएँ `README_UPLOAD_UI_HI.md` में हैं। यह source milestone है, signed APK नहीं।


## v0.8 — Auth session flow
- App start पर Supabase session restore / auth-state routing जोड़ा।
- Dashboard से वास्तविक Supabase logout जोड़ा।
- Login screen पर password visibility और forgot-password email request जोड़ी।
- अभी Supabase project credentials, redirect configuration, Flutter build और device testing आवश्यक हैं।
