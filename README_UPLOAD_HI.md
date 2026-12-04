# Mr. Photo — Original Upload Module

इस milestone में Flutter के लिए `MediaUploadService` जोड़ा गया है। यह image/video की चुनी हुई original bytes को private `mr-photo-originals` bucket में upload करता है और `media_items` में metadata दर्ज करता है। यदि metadata insert विफल हो, तो orphaned object हटाने की कोशिश करता है।

## ऐप में जोड़ने के लिए
- `file_picker` dependency उपलब्ध है; UI से file चुनकर `MediaUploadService.uploadOriginal(...)` कॉल करें।
- `galleryId` मौजूदा authenticated photographer की gallery का UUID होना चाहिए।
- `mimeType` सही `image/*` या `video/*` दें।
- कीमत पैसे में दें: ₹99 के लिए `9900`।
- इस service को चलाने से पहले Supabase `schema.sql` और `storage_policies.sql` deploy करें।

## सुरक्षा/सीमाएँ
- Bucket private रहता है; original के public URL न बनाएं।
- Storage policies केवल photographer के अपने gallery path में upload की अनुमति देती हैं।
- Client download के लिए मौजूदा `create-download-url` Edge Function से अल्पकालिक signed URL ही लें।
- यह upload module अभी वास्तविक Supabase project पर deploy या device-tested नहीं है।
