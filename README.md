# FIELDNOTE — Bear County Investigations

A local-first casework workspace for documenting fictional in-game activity in Bear County.

## Live site

Once the first GitHub Pages deployment completes, the site is available at:

https://seraphii-i.github.io/fieldnote-bear-county/

## Deploy

The included GitHub Actions workflow publishes the root of `main` to GitHub Pages whenever a commit is pushed. In the repository, open **Settings → Pages** and set the build and deployment source to **GitHub Actions**. The first deployment may take a few minutes; check the **Actions** tab for its status.

## Privacy and storage

GitHub Pages hosts the application files only. Records and uploaded images are stored in IndexedDB in the browser profile on the device where they were entered. They are not uploaded to GitHub and are not synchronised between devices. Use **Settings & backups → Export backup** regularly. The backup contains records and image attachments; keep it private.

Keep entries limited to fictional characters and activity within the game. Do not record real-world personal information.

## Features

- Cases with automatic BCI numbering, status, priority, summary and linked subject.
- Subject profiles for Roblox usernames, appearance, vehicles, associates and in-game notes.
- Sightings with timestamps, locations, sources, confidence, and a separate interpretation field.
- Observation session logs with duration and outcome.
- Evidence gallery with image attachments, captions and case/subject links.
- Journal, global search, JSON export/import, and responsive layout.

No account, server or external database is used. Clearing browser site data can erase locally stored records, so keep regular backups.
