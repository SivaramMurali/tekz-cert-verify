# TEK-Z — Certificate Verification Site

This is a static site for verifying TEK-Z certificates. It uses a JSON file as the database and a simple HTML/JS front-end.

## Files
- `index.html` – Landing page with input to verify a certificate ID
- `verify.html` – Result page; reads `?id=<CERTIFICATE_ID>` from URL and shows status
- `certificates.json` – Certificate records (JSON array)
- `assets/logo.png` – Logo used on pages

## Add / Update Certificates
Open `certificates.json` and append a new object like this:
```json
{
  "id": "TEK-Z1020-2025",
  "name": "STUDENT NAME",
  "course": "COURSE NAME",
  "date": "DD-MM-YYYY",
  "issued_by": "TEK-Z OFFICIAL",
  "type": "CERTIFICATE TYPE"
}
```
> The `id` must exactly match the ID printed on the certificate.

## Local Test
Just open `index.html` in your browser, type an ID, and verify.
(If your browser blocks local `fetch`, start a simple server: `python -m http.server 5500` and open http://localhost:5500 )

## Deploy (GitHub Pages – Easiest)
1. Create a new repo named, for example, `tekz-certs`.
2. Upload all files from this folder to the root of that repo.
3. In GitHub, go to **Settings → Pages → Build and deployment**.
4. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`.
5. Save – GitHub will publish to `https://<your-username>.github.io/tekz-certs/`.

## Your QR Link Pattern
After deployment, your QR for each certificate should point to:
```
https://<your-username>.github.io/tekz-certs/verify.html?id=<CERTIFICATE_ID>
```
Example (for the record included here):
```
.../verify.html?id=TEK-Z1017-2025
```

## QR Placement on Canva
- Place the QR in the **top-left corner** (as requested).
- Recommended size: **28–32 mm** square for A4 certificates (ensure high contrast).
- Add caption text like: `Scan to verify` (optional).

## Invalid Message
If an ID is not found, the site shows: **“This certificate is Invalid.”**

---

© TEK-Z
