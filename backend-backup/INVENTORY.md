# DelightVendorEdit — Supabase backup inventory

- Supabase project: `genlmqzkjouinofkitqt`
- GitHub repository: `delightvendorlogs/DelightVendorEdit`
- Live database inventory: 54 public tables, 96 app SQL functions, 31 triggers, 50 RLS policies, 1 cron job.
- Live Supabase Edge Functions: 20.
- Live migration records: 74.
- Storage buckets: ai-studio-uploads, dashboard-banners, email-assets, faq-media, notification-images, seller-appeal-evidence, seller-product-images, support-chat-images.
- Current live Storage object count observed: 34.

## Export status
A separate backup branch was created from `main`: `backup/supabase-live-export-2026-12-07`.
Live Edge Function source export has not yet started. All 20 live Edge Functions remain to be exported. Database schema, RLS policies, SQL function definitions, trigger definitions, cron definitions, Auth users, Storage file bytes, and runtime secrets have not yet been exported.

No production project, production data, keys, or main branch were changed. Runtime secret values must never be committed to GitHub.
