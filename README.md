# ADM Store – Ricoh Copier website

## 1. Put it online (GitHub Pages, free)
1. Create a GitHub account, then a **new public repository** (for example `adm-store`).
2. Upload **all files and folders** from this zip (keep the folders `images` and `data`).
3. Repository → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. After 1–2 minutes the site is live at `https://YOUR-USERNAME.github.io/adm-store/`

## 2. Make the admin key (one time)
1. GitHub → your picture → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Repository access: **Only select repositories** → choose `adm-store`.
3. Permissions → Repository permissions → **Contents: Read and write**. Generate and copy the token.

## 3. Use the admin panel
Open `https://YOUR-USERNAME.github.io/adm-store/admin.html`, enter username, repo name, `main`, and the token.
From there he can add/edit/delete machines, upload outside and inside photos, click on a photo to explain each button, and edit phone/address.
Every save updates the site automatically in about a minute — the site never goes offline.

Keep the token private: anyone with it can edit the site. If it leaks, delete it on GitHub and make a new one.
