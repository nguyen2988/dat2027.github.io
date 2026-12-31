HUONG DAN DUA WEB APP LEN GOOGLE PLAY (PWA -> AAB)
==================================================

Goi nay gom day du 5 tep chuan PWA:
- index.html (da gan manifest.json va dang ky sw.js)
- manifest.json (cau hinh ten app, mau nen, che do standalone, icon)
- sw.js (Service Worker ho tro cache offline)
- icon-192.png & icon-512.png (icon app Android)

CAC BUOC DUA LEN GOOGLE PLAY:
1. Giai nen file ZIP va dua toan bo thu muc len mot host HTTPS mien phi:
   - GitHub Pages, Netlify, Cloudflare Pages, hoac Firebase Hosting.
   - Sau khi deploy, dam bao truy cap duoc URL HTTPS (vi du: https://your-domain.com/).

2. Dong goi thanh file .aab bang PWABuilder (nhanh nhat):
   - Vao https://www.pwabuilder.com/
   - Dan URL HTTPS cua app -> bam Start.
   - Chinh chon Android -> Package for Stores -> Generate Package.
   - Tai ve file .aab (Android App Bundle) va assetlinks.json.

3. Cap quyen GPS & xac minh ten mien:
   - Dat file assetlinks.json vao duong dan: https://your-domain.com/.well-known/assetlinks.json
   - Nhu vay app mo toan man hinh (khong hien thanh dia chi trinh duyet) va dung GPS that on dinh.

4. Upload len Google Play Console:
   - Tao ung dung moi tren Google Play Console.
   - Tai file .aab len kenh Internal testing / Production.
   - Dien thong tin app, chinh sach bao mat (co su dung quyen vi tri GPS) va gui duyet.
