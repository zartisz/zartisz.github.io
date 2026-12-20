# ARCHIVE. — GitHub Pages edition

A personal anime archive designed to be managed from a phone. No terminal, Node.js, database, or Cloudflare required.

## Important: how editing works

GitHub Pages hosts static files. The Manage interface lets you add/edit/delete entries and arrange rankings **in the browser on your current device**. Those edits are stored locally in that browser.

To publish changes:
1. Open Manage on your website.
2. Make your edits.
3. Tap **Export data.json**.
4. Open your GitHub repository in the browser.
5. Open `data.json`, tap the pencil/edit button, replace its contents with the exported file's contents, and commit the change.
6. Refresh your website after GitHub Pages finishes publishing.

This is not a secure admin login. Anyone can open the Manage page and make local changes on their own device, but they cannot publish changes to your repository without GitHub access. Do not put private information in this site if you make it public.

## Create the website from your phone

1. Sign in to GitHub in your phone browser: https://github.com
2. Create a new repository. Name it `archive` (or another name you prefer).
3. Set it to **Public** if using GitHub Pages on the free plan.
4. Choose **Add file → Upload files**.
5. Upload all files and folders from this ZIP: `index.html`, `style.css`, `app.js`, `data.json`, and the `assets` folder.
6. Commit the files.
7. Open repository **Settings → Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**.
9. Select branch `main` and folder `/ (root)`, then Save.
10. Wait for the Pages URL to appear in Settings → Pages. It will look like `https://YOUR-USERNAME.github.io/archive/`.

If GitHub's mobile layout hides controls, use your browser menu and enable **Desktop site**.

## Adding anime

1. Open your website and tap Manage.
2. Tap Add anime.
3. Enter title, rating, status, review, year, episodes, genres and poster path.
4. Save.
5. Repeat for your titles.
6. Export `data.json` and update the repository file as described above.

## Posters

For a poster image:
1. In your repository, open `Add file → Upload files`.
2. Upload an image into `assets/posters/` (create the folder by using a path such as `assets/posters/86.jpg`).
3. In the anime entry, enter the path, e.g. `assets/posters/86.jpg`.
4. Export and publish the updated `data.json`.

You can also use a direct image URL, but local repository paths are more reliable.

## Rankings

- Automatic mode sorts by numerical rating, highest first.
- Manual mode lets you use the up/down arrows in Manage.
- List and poster views are both available.
- When ratings tie, the existing manual position is used as a tie-breaker.

## Privacy

A GitHub Pages site from a public repository is public. Do not upload personal information you do not want others to see. You can keep the website unlisted by not sharing its URL, but that is not access control. GitHub Pages on free GitHub plans generally requires a public repository.

## Troubleshooting

- If the page shows 404, check Settings → Pages and confirm `main` + `/ (root)`.
- If edits do not appear online, make sure you replaced the repository's `data.json` with the exported file and committed it.
- If an image does not show, check that the poster path exactly matches the filename and capitalization.
- If the website still shows old content, refresh after the Pages deployment completes.
