# Fiche d'intervention – Wonder Tech

Digital version of the Wonder Tech intervention form. Fill it in on a phone, sign with a finger, and save it as a PDF with the same layout as the paper form.

## Use

1. Open the page (see "Publish" below).
2. Fill in the fields, tick the boxes, sign in the two boxes.
3. Tap **Enregistrer en PDF**: the PDF is downloaded, with the same layout as the paper form.
4. To edit it again later, tap **Ouvrir un PDF** and pick that same PDF: all fields and both signatures come back, ready to change and save again.
5. Tap **Nouvelle fiche** to start the next one.

Only PDFs saved with this version can be re-opened (the form data is stored inside the PDF). A PDF re-saved or printed by another app loses that data.

Add the page to your home screen to open it like an app; it also works offline after the first visit.

## Publish (GitHub Pages)

Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder `/ (root)`. The form is then available at `https://<your-username>.github.io/<repo-name>/`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The form (HTML, CSS and JavaScript in one file) |
| `html2canvas.min.js` | Library that takes the picture of the form for the PDF (v1.4.1, kept in the repo so it works offline) |
| `logo.png` | Logo without shadow, used in the form header |
| `logo-ombre.png` | Logo with shadow |
| `icon-192.png`, `icon-512.png` | App icons |
| `manifest.webmanifest`, `sw.js` | Home-screen install and offline use |

Entries are kept only in the browser of the device being used; nothing is sent to a server.
