
# Tadpoles weekly photo sync
Uploads your child's photos from Tadpoles to Google Photos every week via
GitHub Actions. 

If this saves you time, buy me a coffee ☕

![Test](https://github.com/ericjwagner/tadpoles/actions/workflows/test.yml/badge.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.12-blue.svg)
[![Sponsor](https://img.shields.io/badge/sponsor-☕%20buy%20me%20a%20coffee-ff69b4?style=flat)](https://github.com/sponsors/ericjwagner)


<img width="1280" height="640" alt="social-preview" src="https://github.com/user-attachments/assets/7183dc15-b417-4c5f-bf8b-16e3bdbe53e1" />

## Why

My kid's daycare posts photos to [Tadpoles](https://www.tadpoles.com/) daily, but there's no way to bulk-export
just my kid's solo photos — the app makes you download one at a time, and
warns you before downloading any photo with other kids in it. This automates
the whole thing: pull the week's photos, keep only the ones where my kid is
the only one in frame, and land them in Google Photos without me touching
anything.

Tadpoles has no first-party API. This uses the unofficial mobile-app API
reverse-engineered by the community (e.g.
[tylerhall/tadpoles-api](https://github.com/tylerhall/tadpoles-api)).

> **Disclaimer:** This talks to a private, undocumented Tadpoles API endpoint
> that isn't officially supported. It could change or break at any time
> without notice, and using it is not endorsed by Tadpoles or Teaching
> Strategies (Tadpoles' owner). Use at your own risk.

## Setup

### Tadpoles

In repo Settings → Secrets and variables → Actions, add secrets:
- `TADPOLES_EMAIL` — your Tadpoles login email
- `TADPOLES_PASSWORD` — your **Tadpoles-specific** password (not Google/Apple sign-in;
  create one from the Tadpoles app/site if you normally log in another way)

Add a repo variable (Settings → Secrets and variables → Actions → Variables tab)
`TADPOLES_CHILD_NAME` — must exactly match how your child's name appears in
Tadpoles' `member_display` field.

### Google Photos

1. In [Google Cloud Console](https://console.cloud.google.com/), create a project,
   enable the **Photos Library API**, and configure the OAuth consent screen as
   **External**. Add your own Google account as a test user.
2. Create an **OAuth client ID** of type **Desktop app**. Note the client ID and secret.
3. Under Google Auth Platform → **Branding**, fill in the app name, support
   email, developer email, and a home page and privacy policy URL (your repo
   URL works for both). Then under **Audience**, click **Publish app** so the
   status is **In production**. Do this before step 4: tokens issued while the
   app is in Testing expire after 7 days.
4. Locally (not in CI): `pip install -r requirements-dev.txt`, then
   `python get_google_token.py --client-id ... --client-secret ...`. It opens a
   browser for you to approve access (click Advanced, then Continue past the
   "app not verified" warning), then prints a refresh token.
5. Add three more repo secrets: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
   `GOOGLE_REFRESH_TOKEN`.

**If the sync fails with a Google auth error** (`invalid_grant`), the refresh
token was revoked or issued while the app was in Testing. Re-run
`get_google_token.py` locally and update the `GOOGLE_REFRESH_TOKEN` secret.

The workflow runs every Sunday at 13:00 UTC, or trigger it manually from the
Actions tab ("Run workflow"). The manual run has a **days** box (default 8).
After missed weeks, set it to a larger number such as 21 to catch up; the
dedup log prevents duplicate uploads.

GitHub disables scheduled workflows in public repos after 60 days without
repository activity. `.github/workflows/keepalive.yml` runs every Wednesday:
it re-enables the sync workflow through the API and, only if the default
branch has had no commit for 40 days, pushes a one-line marker commit to
`.github/keepalive`. It never runs the sync, so it is safe to trigger by hand.

## Multi-child photo filtering

The Tadpoles app shows a confirmation prompt before downloading a photo that has
other kids tagged in it, but that's a client-side UI check — the events API has
no documented field naming which children are tagged in a photo. Instead, every
downloaded image is run through an offline face detector (OpenCV's YuNet model,
downloaded to `data/` on first use): photos with exactly one detected face are
uploaded, photos with more than one face are dropped. Videos aren't filtered
this way and are always uploaded.

This is verified by `test_face_filter.py` against real one-face/two-face fixture
photos, run automatically on every push by `.github/workflows/test.yml`.

## Avoiding duplicates

Uploaded attachment keys are tracked in `uploaded_keys.txt`, persisted between
runs via a GitHub Actions cache (not committed to the repo). The sync window is
8 days even though the cron is weekly, so a 1-day overlap is expected —
`uploaded_keys.txt` is what prevents re-uploading anything from that overlap.

## Local run

```
pip install -r requirements.txt
TADPOLES_EMAIL=you@example.com TADPOLES_PASSWORD=... \
GOOGLE_CLIENT_ID=... GOOGLE_CLIENT_SECRET=... GOOGLE_REFRESH_TOKEN=... \
python tadpole_sync.py
```

## Running tests

```
pip install -r requirements-dev.txt
pytest test_face_filter.py -v
```

## Known limitations

- Face detection can miss real faces at odd angles or in low light, which
  means the occasional solo photo gets skipped as if it had zero faces. See
  [Multi-child photo filtering](#multi-child-photo-filtering).
- The Google refresh token expires every 7 days (unverified personal OAuth
  app) — see the Google Photos setup section above.
- Only matches on a single child name (`TADPOLES_CHILD_NAME`); doesn't
  support syncing photos for multiple kids in one run.
- Depends on Tadpoles' undocumented API staying stable — see the disclaimer
  above.

## License

[MIT](LICENSE)
