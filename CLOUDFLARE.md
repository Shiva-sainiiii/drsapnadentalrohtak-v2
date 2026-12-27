# Cloudflare par deploy

## 1. Dashboard me 2 cheezein banao
- Storage & Databases > Workers KV > Create: naam `drsapna-cache` -> Namespace ID copy karo
- Storage & Databases > D1 > Create: naam `drsapna-cache` -> Database ID copy karo
Dono ID wrangler.jsonc me PASTE_KV_ID aur PASTE_D1_ID ki jagah daalo.
(Ye sirf page cache hai. Tumhara data Supabase me hi rahega.)

## 2. GitHub se import
Project name: drsapna-dental
Build command:  npx opennextjs-cloudflare build
Deploy command: npx opennextjs-cloudflare deploy

## 3. Variables
Build variables: NEXT_PUBLIC_SITE_URL, SUPABASE_URL, SUPABASE_SERVICE_KEY
Runtime (Settings > Variables and Secrets):
- Secret: SUPABASE_SERVICE_KEY, CLOUDINARY_API_KEY, CLOUDINARY_API_SECRET, GEMINI_API_KEY, ADMIN_PASSWORD, ADMIN_SECRET
- Text: NEXT_PUBLIC_SITE_URL, SUPABASE_URL, CLOUDINARY_CLOUD_NAME, GEMINI_MODEL
