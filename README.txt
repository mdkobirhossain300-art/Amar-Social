AMAR SOCIAL — PREMIUM STARTER
=============================

This is a mobile-first, polished web-app starter for Amar Social.

Included now:
- Mobile OTP login (requires Supabase Phone provider + SMS provider)
- Profile creation and editing
- Public text/image posts and feed
- People search
- Friend request send / accept / reject / cancel
- Friends list / unfriend
- Block / unblock / blocked list
- Friend request and accepted-request notifications
- Database-side maximum of 10,000 accepted friends per user
- Database function to calculate mutual-friend count

Not yet implemented:
- Actual chat / Messenger, Stories, Reels, live video
- Like/comment/share persistence (visual placeholders only)
- Full admin moderation dashboard, reports, account deletion and privacy settings
These should be added before broad public launch.

SETUP FROM ANDROID
1. Download and unzip this package.
2. Create a project at https://supabase.com.
3. In Supabase > SQL Editor, paste all of schema.sql and run it.
4. In Authentication > Providers, enable Phone and configure an SMS provider. Test OTP delivery; SMS may incur fees.
5. In Project Settings > API, copy Project URL and anon/public key.
6. Open index.html in a text editor. Replace the two placeholders:
   PASTE_SUPABASE_PROJECT_URL_HERE
   PASTE_SUPABASE_ANON_PUBLIC_KEY_HERE
   NEVER paste service_role / secret key into index.html.
7. Upload index.html to the root of your GitHub repository. Enable GitHub Pages:
   Settings > Pages > Deploy from branch > main > /(root).
8. Open the HTTPS Pages URL in Chrome on Android. Chrome menu > Add to Home screen.

SECURITY / RELEASE CHECKLIST
- Keep Row Level Security enabled.
- Never expose service_role key in client code.
- Configure SMS abuse limits and CAPTCHA/rate limiting.
- Add report/block, moderation, terms, privacy policy, account deletion and data export.
- Test two separate user accounts before launch.
- Friend cap is enforced by database RPC on request send and accept. For high scale, consider transaction-level locking / a maintained friend-count table to eliminate simultaneous accept race conditions.
- Public post images are public by design. Do not upload private images.
