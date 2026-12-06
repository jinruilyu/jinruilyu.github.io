# jinruilyu.github.io

Personal academic website for Jinrui Grace Lyu.

## Publish it on GitHub Pages

1. Create a free account at **github.com** if you don't have one. Pick the username **jinruilyu** so the address becomes `jinruilyu.github.io`.
2. Click **+ → New repository**.
   - Repository name: `jinruilyu.github.io` (it must match your username exactly)
   - Set it to **Public**
   - Click **Create repository**
3. On the new repo page, click **uploading an existing file**.
4. Drag in everything from this folder: `index.html`, `README.md`, `.nojekyll`, and the whole `assets` folder.
   (If the `.nojekyll` file is hidden on your computer, press Cmd+Shift+. on a Mac to show hidden files. The site works without it.)
5. Click **Commit changes**.
6. Wait about a minute, then open **https://jinruilyu.github.io**

Done. To update the site later, upload a changed `index.html` the same way.

## Files

- `index.html` — the whole site. All five pages live in this one file.
- `assets/` — photos, paintings, book covers, paper figures, and a copy of the CV.
- `.nojekyll` — tells GitHub to serve the files as they are.

## Changing the CV link

The CV button currently opens the PDF on Google Drive. To serve it from this site
instead, open `index.html`, search for `drive.google.com`, and replace both links with
`assets/Jinrui_Lyu_CV.pdf`.

## A custom domain (optional)

Buy a domain (about $12/year), then in the repo go to
**Settings → Pages → Custom domain**, enter it, and add the DNS records GitHub shows you.
