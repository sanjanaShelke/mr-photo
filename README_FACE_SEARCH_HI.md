# Mr. Photo — Selfie Photo Search (प्रारंभिक कोड)

इस अपडेट में कैमरा-आधारित सेल्फी कैप्चर स्क्रीन और AI बैकएंड के लिए repository contract जोड़ा गया है।

## अभी क्या काम करता है
- फ्रंट कैमरा खोलने का Flutter UI
- ग्राहक की स्पष्ट सहमति लेना
- डिवाइस पर यह जाँचना कि तस्वीर में चेहरा मौजूद है
- खोज के बाद लोकल अस्थायी सेल्फी फ़ाइल हटाने की best-effort कोशिश

## अभी क्या काम नहीं करता
- इवेंट की सभी फोटो का face embedding/index बनाना
- सर्वर पर सुरक्षित similarity search
- असली matching results लौटाना
- सर्वर पर selfie और temporary embedding deletion की पुष्टि

`FaceSearchRepository` का production implementation बनाना बाकी है। स्क्रीन में `repository`
के रूप में उसी implementation को inject करना होगा। अभी कोई नकली AI result नहीं दिखाया जाता।

## जरूरी अगला backend काम
1. प्रत्येक इवेंट की फोटो से face detection और embeddings बनाना।
2. हर photographer/gallery के डेटा को अलग रखना।
3. ग्राहक के gallery token की server-side जाँच।
4. selfie को केवल transient request में लेना; embedding/search के बाद selfie और temporary
   embedding हटाना और deletion logs रखना।
5. similarity threshold तय करना, कम भरोसे वाले matches को review के लिए दिखाना।
6. consent, retention, deletion और access-control का security test करना।

## Dependencies
`camera` और `google_mlkit_face_detection` जोड़े गए हैं। Flutter/Android build पर package
compatibility जाँचने और वास्तविक Android device पर permission/camera test करने की जरूरत है।

**महत्वपूर्ण:** यह AI matching का पूरा production feature नहीं है। यह camera flow और backend
integration का शुरुआती scaffold है।
