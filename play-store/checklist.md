# Play Store publishing checklist - Christmas Gifts

Package: com.pank.christmasgifts  |  Signed AAB: christmasgifts-v12-release.aab
Verified: the AAB's own manifest has package com.pank.christmasgifts and
versionCode 1, versionName 1.0 (same as app/build.gradle). So the existing AAB
is uploadable as-is for the FIRST upload.

---

## 0. Do this first: back up the signing key
- Files: keystore.properties + the .jks/.keystore it points to (kept outside the repo).
- If you lose them you cannot upload updates with the same key.
- Put them in Bitwarden (secure note / attachment) now.
- Never commit them (already in .gitignore).

## 1. Developer account (you do this - Google needs your identity)
- play.google.com/console -> Get started, $25 one-time, ID + address verification,
  phone. Verification takes a few days.

## 2. Create the app
- All apps -> Create app
- Name: Christmas Gifts
- Default language: English
- App or game: Game, Free

## 3. Store listing (texts in listing.md)
- App name: Christmas Gifts
- Short description: see listing.md (74 chars)
- Full description: see listing.md
- Graphics (in this folder):
  - icon-512.png  (512x512, PNG, no alpha)
  - feature-graphic-1024x500.png
- Phone screenshots: at least 2 (max 8), 16:9 or 9:16, min 320px side.
  MUST be real screenshots of the app: install christmasgifts-v12-debug.apk on
  your phone and capture the level menu + gameplay. I cannot screenshot the app
  here (no device/emulator on this machine).
- Category: Games > Arcade
- Contact email: your developer email

## 4. App content declarations (Console -> App content)
- Privacy policy URL: host privacy-policy.html publicly and paste the URL.
  Options: GitHub Pages, your own domain (pkatopodis.me) via your Nginx setup,
  or any public page. Play requires a public URL, not a file.
- Ads: No
- Content rating (IARC): Game, cartoon violence only, no other sensitive
  content -> expected Everyone / PEGI 3
- Target audience: choose honestly. Including under-13 pulls you into the
  Families policy. This game complies easily (no ads, no purchases, no data)
  but it needs the privacy policy and a family-friendly listing.
- Data safety: NO data collected, NO data shared (see notes in listing.md)
- App access: All functionality available without special access (no login)
- Government app / financial features / health / news: No
- Permissions: app declares none

## 5. Release
- Test and release -> Testing -> Internal testing -> upload
  christmasgifts-v12-release.aab
- Play App Signing: accept it. Google keeps the app signing key; your keystore
  becomes the upload key.
- Personal account only: Closed testing with at least 12 testers opted in for
  14 continuous days before you can apply for production.
- Then Production -> create release -> review -> rollout.

## 6. Future versions (important)
- Every upload needs a HIGHER versionCode. Edit app/build.gradle:
    versionCode 1 -> 2, 3, ...
    versionName "1.0" -> "1.1", ...
- Then rebuild the AAB.
- This Linux machine has no Android SDK (local.properties points to a Windows
  path: C:\Users\pank\AppData\Local\Android\Sdk), so I cannot rebuild the AAB
  here. Build on the machine that has the SDK, or install Android cmdline-tools
  on this server first.
- Do not reuse versionCode 1 after the first upload.

## Open items only you can do
- [ ] Back up keystore
- [ ] Finish account verification
- [ ] Real screenshots from a phone
- [ ] Host the privacy policy page
- [ ] Upload AAB + fill the forms
