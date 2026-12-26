# RoomScribe

Minimalist English room transcriber SPA with animated mic toggle, hands-free hot words (`pause`, `resume`/`start`, `stop`, `restart`), auto-saving to `localStorage` with timestamped names, and an Android Capacitor wrapper.

## 1. GitHub Repository
```bash
git remote add origin https://github.com/linxtel/transcribe.git
git push -u origin main
```

## 2. Build Android Variant (Capacitor)
The Android Capacitor platform and required audio permissions (`RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `INTERNET`) are already configured in `android/app/src/main/AndroidManifest.xml`.
```bash
npm install
npm run android:build
# Or open in Android Studio:
npm run cap:open
```

## 3. Deploy to Cloudflare Pages
1. In Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Select `linxtel/transcribe`.
3. Set **Build command** to empty and **Build output directory** to `public`.
4. In the Pages project, open **Custom domains** → **Set up a custom domain** → enter `transcribe.linxtel.com` (Cloudflare will automatically create the proxied `CNAME` record for `transcribe` under `linxtel.com` and provision SSL).
