# Mr. Photo — Upload Screen UI (v0.7 milestone)

इस milestone में `UploadMediaScreen` जोड़ी गई है और Dashboard से उसका रास्ता दिया गया है। स्क्रीन photographer से Gallery UUID और रुपये में कीमत लेती है, image/video चुनवाती है और `MediaUploadService` के जरिए original bytes को private `mr-photo-originals` bucket में भेजती है। अपलोड सफल होने पर metadata `media_items` में दर्ज होता है।

## समर्थित फाइलें
- Images: JPG, JPEG, PNG, WEBP, HEIC
- Videos: MP4, M4V, MOV

## चलाने से पहले जरूरी
1. Flutter SDK और Android build tools स्थापित हों।
2. Supabase project बनाया गया हो और `schema.sql` तथा `storage_policies.sql` लागू हों।
3. `mr-photo-originals` नाम का private bucket मौजूद हो।
4. ऐप को सही `SUPABASE_URL` और public anon/publishable key के साथ build करें।
5. Photographer account से login करें और उसी photographer की वास्तविक gallery UUID दें।

उदाहरण:
```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://YOUR_PROJECT.supabase.co --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLIC_KEY
```

**स्थिति:** UI और client-side upload flow source में जोड़े गए हैं। इसे वास्तविक Supabase project/device पर अभी deploy या test नहीं किया गया है। Service-role key कभी Flutter app में न डालें।
