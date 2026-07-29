# Ingest Speech — website

Static marketing + legal site for the **Ingest Speech** iOS app, hosted on GitHub Pages at
**https://speech.ingestair.space**.

It provides the two URLs Apple requires for App Store submission:

- **Privacy Policy:** https://speech.ingestair.space/privacy.html
- **Support:** https://speech.ingestair.space/support.html

The site is a plain, dependency-free static site — no build step, no frameworks, no analytics, no
trackers. Just HTML/CSS and one image.

## Files

| File | Purpose |
|------|---------|
| `index.html` | Landing page |
| `privacy.html` | Privacy Policy (App Store Connect → Privacy Policy URL) |
| `support.html` | Support page (App Store Connect → Support URL) |
| `styles.css` | Shared stylesheet |
| `icon.png` | App icon (logo / favicon) |
| `CNAME` | Custom domain for GitHub Pages (`speech.ingestair.space`) |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll) |

## Preview locally

```sh
cd ingest-speech-site
python3 -m http.server 8000
# open http://localhost:8000
```

## Publish on GitHub Pages

1. Create a **new public repo** on GitHub (any name, e.g. `ingest-speech-site`).
2. Push these files to the `main` branch:
   ```sh
   cd ingest-speech-site
   git init
   git add -A
   git commit -m "Ingest Speech website"
   git branch -M main
   git remote add origin https://github.com/Gventi/ingest-speech-site.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Build and deployment → Source: “Deploy from a branch”**, select
   **Branch: `main` / `/ (root)`**, Save.
4. The included `CNAME` file sets the custom domain to `speech.ingestair.space`. (You can also confirm it
   under Settings → Pages → Custom domain.)
5. After DNS is set (next section) and the certificate is issued, tick **Enforce HTTPS**.

## Point `speech.ingestair.space` at GitHub Pages (Namecheap)

1. Namecheap → **Domain List** → **Manage** next to `ingestair.space` → **Advanced DNS**.
2. **Add New Record:**
   - **Type:** `CNAME Record`
   - **Host:** `speech`
   - **Value:** `Gventi.github.io` (Namecheap adds the trailing dot automatically)
   - **TTL:** `Automatic`
3. Save. If Namecheap has a default `CNAME` on `@` or a parking-page record that conflicts, remove the
   conflicting one for the `speech` host.
4. Wait for DNS to propagate (usually minutes, up to a few hours). Then visit
   **https://speech.ingestair.space** — it should show this site.

> Using an **apex** domain (`ingestair.space`) instead of a subdomain would require four `A` records to
> GitHub's IPs rather than a `CNAME`. A subdomain (`speech.`) is simpler, which is why we use it.

## App Store Connect checklist

- **App Information → Privacy Policy URL:** `https://speech.ingestair.space/privacy.html`
- **App Information → Support URL:** `https://speech.ingestair.space/support.html`
- **App Privacy → Data Collection:** select **“Data Not Collected”** (the app collects nothing) — this must
  match the privacy policy.
- In **App Review notes**, it's worth mentioning: the app uses on-device speech recognition and writes to
  the user's Apple Reminders (EventKit); microphone, speech, and reminders permission prompts are shown.

## Editing content

- Update the **Effective date** in `privacy.html` whenever the policy changes.
- Legal/provider name and contact email appear in `index.html`, `privacy.html`, and `support.html`.
