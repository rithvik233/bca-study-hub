# BCA Study Hub

A mobile-friendly, static BCA study portal built with HTML, CSS and JavaScript.

## Publish on GitHub Pages (Android)
1. Extract `bca-study-hub.zip` on your phone.
2. Sign in at https://github.com/ and create a **Public** repository named `bca-study-hub`.
3. Open the repository, choose **Add file → Upload files**.
4. Upload `index.html` (and this README if desired), then tap **Commit changes**.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch `main` and folder `/ (root)`, then tap **Save**.
8. Wait a minute and open `https://YOUR-USERNAME.github.io/bca-study-hub/`.

## Admin demo
- Tap **Admin** in the top menu.
- Demo PIN: `2468`.
- Change `ADMIN_PIN="2468"` near the bottom of `index.html` before publishing.

## Important limitation about uploads
This is a static starter website. Admin uploads are saved in the current browser's IndexedDB and the material list in localStorage. That means uploaded PDFs are available only on that same device/browser; they are **not automatically uploaded to GitHub or shared with other visitors**. The PIN is only a simple demo gate and is not secure authentication. For real public admin uploads, connect a backend (for example Firebase Authentication + Storage + Firestore) and secure it with server-side rules.

## Add real notes and papers
Use Admin to add PDF files on the device while testing. For public visitors, place PDFs in the GitHub repository and link them through a backend-enabled version, or add static PDF links in the content data.
