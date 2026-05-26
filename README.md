# Portfolio Site Deployment

This folder contains everything needed to deploy your portfolio to GitHub Pages.

## Files included

- `index.html` — Portfolio page (with photo reference and resume link)
- `photo.jpg` — Profile photo (cropped, 600×600)
- `Ankit_Singh_Resume.pdf` — Resume that the "Résumé" button on the site links to

---

## Deploy to GitHub Pages (5 minutes, no terminal needed)

### Step 1 — Create the repository

1. Go to https://github.com and sign in (`noobkick-star` account).
2. Click the `+` icon in the top-right → **New repository**.
3. Repository name: **`noobkick-star.github.io`** (must match this exactly — username + `.github.io`).
4. Set it to **Public** (required for free GitHub Pages).
5. Leave everything else unchecked. Click **Create repository**.

### Step 2 — Upload the files

1. On the empty repo page, you'll see a link that says **"uploading an existing file"**. Click it.
   (Or click the **Add file** dropdown → **Upload files**.)
2. Drag all 3 files from this folder (`index.html`, `photo.jpg`, `Ankit_Singh_Resume.pdf`) onto the upload area.
3. Scroll down. In the commit message box, type something like `Initial portfolio site`.
4. Click **Commit changes**.

### Step 3 — Enable Pages (usually automatic)

For repos named `username.github.io`, GitHub Pages auto-enables. To confirm:

1. In your repo, click **Settings** (top nav).
2. Click **Pages** (left sidebar).
3. You should see "Your site is live at `https://noobkick-star.github.io`".
4. If not, under "Branch" pick `main` → `/ (root)` → **Save**.

### Step 4 — Visit your site

Go to **https://noobkick-star.github.io**

First build takes 1–2 minutes. If it shows 404, wait 60 seconds and refresh.

---

## Updating later

To change anything: open the file on GitHub → click the pencil icon → edit → commit.
Or replace files via **Add file** → **Upload files** (same name overwrites).

Changes go live in ~30 seconds.

---

## Optional: custom domain

If you buy a domain like `ankitsingh.dev`:

1. Add a `CNAME` file to the repo containing just your domain (one line, no protocol).
2. In **Settings → Pages → Custom domain**, enter the domain.
3. At your domain registrar, add a CNAME record pointing to `noobkick-star.github.io`.

GitHub handles HTTPS automatically.
