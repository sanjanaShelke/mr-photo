# Mr. Photo v0.9 – Photographer Account Setup

इस अपडेट में नए photographer account के लिए display name लिया जाता है और Supabase Auth signup metadata में भेजा जाता है। SQL trigger signup के बाद `photographers` table में profile बनाता है। पुराने authenticated users के लिए भी backfill query शामिल है।

## जरूरी सेटअप
1. Supabase project में पहले `supabase/schema.sql` चलाएँ।
2. उसके बाद `supabase/v0_9_photographer_profile_bootstrap.sql` चलाएँ।
3. Flutter ऐप को केवल public anon/publishable key के साथ configure करें। `service_role` key ऐप में कभी न डालें।
4. Build-time values: `SUPABASE_URL` और `SUPABASE_ANON_KEY`।

## अभी क्या live नहीं है
Supabase project connect न होने के कारण signup/login को असली backend पर चलाकर verify नहीं किया गया है। Client galleries अभी demo data दिखाती हैं। यह package source update है, APK या Play Store release नहीं।
