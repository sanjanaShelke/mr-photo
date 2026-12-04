# Mr. Photo – ₹1 प्रति फोटो कमीशन (हिंदी)

इस पैकेज में कमीशन के लिए Supabase SQL migration जोड़ी गई है।

## लागू करने का क्रम
1. Supabase प्रोजेक्ट बनाएं।
2. SQL Editor में पहले `supabase/schema.sql` चलाएं।
3. फिर `supabase/commission_ledger_migration.sql` चलाएं।
4. Authentication में मालिक का अकाउंट बनाएं।
5. `Authentication > Users` में मालिक की UUID कॉपी करें।
6. migration के आखिर में दिए गए `OWNER_AUTH_USER_UUID` को असली UUID से बदलकर setup SQL चलाएं।

## यह क्या करता है
- जब verified payment के बाद order `paid` होता है, तब खरीदी गई हर फोटो पर ₹1 (100 paise) कमीशन ledger में दर्ज होता है।
- एक ही order के webhook retry होने पर duplicate commission नहीं बनता।
- मालिक केवल अपना commission ledger पढ़ सकता है।
- बैलेंस रुपये और पैसे दोनों में view से निकाला जा सकता है।

## जरूरी सुरक्षा
- Flutter ऐप से order को `paid` न करें।
- Payment provider का signature/webhook server पर verify होने के बाद ही service-role backend order status बदले।
- `service_role` key कभी ऐप, APK, Git या चैट में न डालें।
- यह migration ledger बनाती है; payout/withdrawal और live payment gateway अभी अलग से implement और test करने होंगे।

## अभी की स्थिति
यह backend source/migration है। Supabase project अभी user के खाते में बनाया/कनेक्ट नहीं है, इसलिए live database, payment, face matching या download flow को deployed/working नहीं कहा जा सकता।
