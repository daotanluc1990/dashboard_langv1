# Huong dan deploy Vercel

Upload TOAN BO noi dung trong folder UPLOAD_GITHUB_VERCEL_READY len GitHub repo.

Khong upload cac folder/file sau:
- node_modules
- .next
- .env.local
- gen-lang-client-*.json
- KHONG_TAI_LEN_GITHUB

Cau hinh Vercel:
- Framework Preset: Next.js
- Root Directory: de trong
- Install Command: de trong hoac npm install
- Neu Vercel npm bi loi, vercel.json da ep dung: npm install --no-package-lock --no-audit --no-fund --legacy-peer-deps
- Build Command: de trong hoac npm run build
- Output Directory: de trong

Neu dashboard can doc Google Sheet, them bien moi truong trong Vercel Project Settings > Environment Variables.
