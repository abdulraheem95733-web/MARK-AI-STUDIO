# MARK AI STUDIO — Project Status

## Existing foundation
- Supabase guest video-job API and private upload storage are configured.
- Browser upload page supports resumable uploads and checks video duration up to 60 minutes (current client-side file limit: 500 MB).
- Payment reference submission and owner approval endpoints exist; approval must follow independent PhonePe verification.

## Not implemented yet
- Actual video rendering/editing pipeline.
- Two distinct rendered previews and customer selection.
- Automatic caption generation, noise reduction, and voice enhancement.
- Production deployment and end-to-end testing.

## Next engineering steps
1. Add the current upload-page source to this repository and verify its Supabase integration.
2. Prototype browser-side editing on a short sample using an open-source engine.
3. Test memory, export reliability, and device limits before claiming 60-minute or 4K support.
4. Add preview selection and secure download flow.
5. Test payment approval and deploy the finished site.

## Important constraints
- Do not expose Supabase service-role keys or owner approval secrets in client code.
- A static PhonePe QR does not automatically verify payments.
- Do not promise 60-minute/4K processing until it has been tested on supported devices.
