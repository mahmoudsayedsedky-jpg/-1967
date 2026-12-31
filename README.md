# يومك ببساطة (React + Vite)

موقع أدوات عربية يومية ودينية وصحية مجانية، بدون سيرفر أو قاعدة بيانات، جاهز للنشر على **Cloudflare Pages**.

## التشغيل المحلي
```bash
npm install
npm run dev
```

## فحص الأمان وبناء نسخة الإنتاج
```bash
npm audit
npm run build
npm run preview
```

## إعدادات Cloudflare Pages
- **Build command:** `npm run build`
- **Build output directory:** `dist`
- **Node version:** `18` أو أحدث

يتم تطبيق رؤوس الأمان والكاش تلقائياً من ملف `public/_headers`، والتوجيه (SPA Fallback) من ملف `public/_redirects`.
