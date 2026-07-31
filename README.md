# Marginalia — The Charcoal Walk

Seventeen plates from the finished book, annotated. Written and illustrated by Mamdouh.

---

## What's here

```
index.html        43 KB   — the whole document
images/           17 MB   — 18 plates, each in two sizes
.nojekyll                 — tells GitHub to serve the files as-is
```

`index.html` no longer carries the images inside it. Each plate is a real file the
browser fetches only when you scroll near it, and phones are served the 800px
version instead of the full one. That is the entire reason this renders on iPhone
when the single-file version did not.

---

## Deploy (browser only — no git needed)

1. github.com → **New repository** → name it `marginalia` → **Private** is fine,
   Pages works on private repos for personal accounts on paid plans; if you're on
   free, it must be **Public** for Pages to serve it.
2. On the empty repo page → **uploading an existing file**.
3. Drag in `index.html`, `.nojekyll`, `README.md`, **and the whole `images` folder**.
   GitHub's web uploader accepts folders — drop the folder itself, not the files inside it.
4. **Commit changes.**
5. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` → **Save.**
6. Wait ~60 seconds. Your URL:

```
https://<your-username>.github.io/marginalia/
```

## Deploy (command line, if you prefer)

```bash
cd marginalia-site
git init
git add .
git commit -m "Marginalia — the charcoal walk"
git branch -M main
git remote add origin https://github.com/<your-username>/marginalia.git
git push -u origin main
```

Then do step 5 above.

---

## Notes

- **Private repo + free plan = Pages won't publish.** That's the one thing that
  silently fails. If the site 404s after five minutes, this is why.
- The `.nojekyll` file is not optional. Without it GitHub runs the files through
  Jekyll, which ignores directories it doesn't recognise.
- To update a plate later: replace both `images/plate-NN.jpg` and
  `images/plate-NN-sm.jpg`, keeping the filenames. Nothing in the HTML changes.
- The single-file `Marginalia-Annotated.html` still works for desktop and for
  handing someone the whole thing as one object. This version is for phones and links.
