# Nyalindee Red Poll Stud — website

Static showcase site for **Alan and Cheryl Couch’s Nyalindee Red Poll Stud** (Cleatmore, Krawarree NSW).

**Public domain:** [https://nyalindee.au](https://nyalindee.au)

Plain HTML, CSS, and JavaScript — no build step — ready for **VentraIP** shared hosting.

## Local preview

```bash
cd /path/to/nyalindee
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080`.

## Upload to VentraIP (cPanel / FTP) for nyalindee.au

1. Download or clone this repository and zip the **site files** (not the `.git` folder):
   - `index.html`
   - `styles.css`
   - `script.js`
   - `images/` (all files inside)
   - Optionally keep this `README.md` out of the document root.
2. Log in to **VentraIP** → **cPanel** (or your FTP client).
3. Open **File Manager** and go to the **document root for `nyalindee.au`**  
   (often `public_html` if this is the primary domain, or the addon-domain folder listed for `nyalindee.au` in cPanel → Domains).
4. Upload the zip, then **Extract**, or upload the files/folders directly so that `index.html` sits in that document root.
5. Confirm DNS for `nyalindee.au` (and ideally `www.nyalindee.au`) points at the VentraIP hosting, and SSL is active (AutoSSL / Let’s Encrypt in cPanel).
6. Visit [https://nyalindee.au](https://nyalindee.au); hard-refresh if an older page was cached.

### FTP tip

Host is usually something like `ftp.nyalindee.au` or the server hostname from your VentraIP welcome email. Upload into the same document root as above. Use binary mode for images.

### After upload checklist

- [ ] [https://nyalindee.au](https://nyalindee.au) loads over HTTPS
- [ ] Hero image appears
- [ ] Contact email/phone links work on mobile
- [ ] Canonical URL in page source is `https://nyalindee.au/`
- [ ] Google Fonts load (needs outbound HTTPS; if blocked, fonts fall back to system serif/sans)

## Content notes

- Sydney Royal 2026 Stan Hill / carcase figures are from RAS catalogues and contemporaneous reporting.
- Genomics lines are phrased as **breeding aims** (nearly there), not finished herd claims.
- Prefix history (John & Helen Couch, around 1968) should be confirmed if a precise year is required.
- Photos in `images/` are **interim** Red Poll imagery until dedicated Nyalindee herd/place photos are supplied.

## Brand assets

Official header artwork from the stud lives in `images/`:

- `header-mark.jpg` — wordmark + genomic cow mark (nav / hero brand signal)
- `header-full.jpg` — same mark with contact strip (secondary brand band)

## Contact on the site

- https://nyalindee.au  
- nyalindee@redpoll.au · +61 400 187 260  
- alan@couch.net.au · cheryl@couch.net.au  
- Cleatmore, 3785 Cooma Road, Krawarree NSW 2622  
- ARPCBI member · Performance recorded · Genomically assessed
