# Vocaboom

A personal, offline-capable German–English vocabulary trainer with an English interface and a blue-violet theme. Built with HTML, CSS and JavaScript. No backend, database server or third-party runtime dependencies.

## Features

- German → English, English → German and mixed practice, with five answer choices when enough distinct translations are available.
- Add, edit, delete and search vocabulary; track correct and incorrect answers.
- Automatic local saving of vocabulary, statistics and practice direction.
- Full JSON backup and restore, plus vocabulary-only import.
- Installable iPhone web app with offline loading after successful initial setup.

## Repository structure

```text
vocaboom/
├── index.html             # Interface, styles, application logic and initial vocabulary
├── manifest.webmanifest   # Web app name, start URL, scope, theme and icons
├── sw.js                  # Service Worker: caches the application files
├── icon-180.png           # Apple touch icon
├── icon-192.png           # Manifest icon
├── icon-512.png           # Manifest icon
├── .nojekyll              # Empty file; bypasses Jekyll processing
└── README.md              # This documentation
```

## Deploy on GitHub Pages

1. Sign in to GitHub and create a repository named `vocaboom`. A public repository supports GitHub Pages on GitHub Free; its source files will be public.
2. Extract the deployment ZIP and upload all files directly to the repository root. Do not upload the ZIP itself. Make sure `.nojekyll` is included (it may be hidden by your file manager).
3. Commit the files to the `main` branch.
4. Open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, `main`, and `/ (root)`, then **Save**.
5. Enable **Enforce HTTPS** if it is not already enabled. Wait for successful deployment and use the URL shown in Pages, typically `https://YOUR-USERNAME.github.io/vocaboom/`.

GitHub Pages is a static distribution server only. No Python server, domain purchase, router configuration or inbound port forwarding is required.

Official deployment instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Install on iPhone

1. Open the published HTTPS URL in Safari.
2. Tap **Share → Add to Home Screen** (enable **Open as Web App** if offered), then **Add**.
3. Launch Vocaboom from the new home screen icon while connected to the internet.
4. Scroll to the bottom and wait for **Offline files cached**. This indicates that Service Worker setup has completed; it is not a permanent guarantee against storage eviction.
5. Enable Airplane Mode and ensure Wi-Fi is off. Close the home screen app and launch it again. It should load without a network connection.
6. Add a test word, answer questions, close and reopen the app, and verify that the word and statistics persist.
7. Export a backup and test restoration before relying on the app for important vocabulary.

If offline setup fails, leave the hosting enabled, reconnect to the internet and retry. Safari tabs and installed web apps may use separate storage; perform the tests inside the home screen app.

## Architecture and data storage

```text
GitHub Pages -- HTTPS (initial load / code updates) --> iPhone / WebKit
                                                         |
                                      +------------------+-----------------+
                                      |                                    |
                               Cache Storage                          LocalStorage
                               Application files                     Words and translations
                               (Service Worker)                      Statistics and direction
                                                                           |
                                                                    JSON backup (manual)
```

The Service Worker uses a cache-first strategy for a defined list of static resources. It may fall back to a network request if a resource is not cached. WebKit may also contact the hosting origin to check for Service Worker updates. These requests are not vocabulary synchronization.

LocalStorage uses key `wort-fuer-wort-v1` for compatibility with the earlier application. The state is serialized as JSON. Normal page reloads, app closure and device restarts should not erase it, but clearing website data, storage eviction or removing the web app may lead to data loss. Changing the origin (scheme, hostname or port) changes access to stored data. Paths on the same origin do not constitute separate security boundaries.

### Backup and restore

Open **Vocabulary → Export backup** to download `vocaboom-backup-YYYY-MM-DD.json`. Save the file to **Files → On My iPhone** if you want a local copy. The backup includes words, per-word and overall statistics and translation direction. There is no automatic cloud backup in the application.

**Vocabulary → Import backup** restores a version 2 full backup after confirmation, replacing current data. Vocabulary-only JSON imports merge new pairs without restoring their learning statistics. Back up current data before restoring another backup. JSON files are not encrypted by Vocaboom.

## Security and privacy

- No backend, analytics, telemetry, external libraries or external APIs are included in the application code. Persistent Storage API is not used.
- Personal vocabulary and statistics are not uploaded by the current application code. GitHub may receive ordinary hosting requests and associated metadata.
- The HTML declares a Content Security Policy (CSP): default-deny, hash-authorized inline JavaScript, no application connections via `connect-src`, same-origin image/manifest/worker loading, and inline CSS permitted. The document CSP does not automatically govern the Service Worker's own requests.
- The CSP is defense in depth, not protection against a compromised publisher: someone who controls the hosted HTML and JavaScript can change the policy and code. Use multifactor authentication, protect the GitHub account, and preferably use a dedicated origin rather than sharing it with unrelated web applications.
- The Service Worker is scoped to the application directory, but its scope does not isolate LocalStorage from other same-origin scripts.
- Do not use the vocabulary store for credentials or sensitive information. There is no application-level encryption.

## Updates and unpublishing

Keep the original ZIP and export backups independently of GitHub. To update the application, publish revised files to the same URL. Developers must recalculate the CSP script hash after changes to inline JavaScript and bump the Service Worker cache version when deploying changed static assets. Verify that the update preserves saved vocabulary.

After successful offline testing, GitHub Pages may be unpublished, but offline launch is not guaranteed indefinitely. If iOS removes cached application files or the Service Worker registration, the app may require the original HTTPS source again. Keep the repository and republish at the same URL if needed. Export a JSON backup before unpublishing or deleting anything. Leaving Pages enabled improves recoverability but maintains the hosted source as a potential update channel.

## Verification status

This README documents the packaged implementation. Full browser runtime testing and actual iPhone installation, offline relaunch, and backup/restore have not been independently verified here. Perform the acceptance checks above. This is not a completed security audit.
