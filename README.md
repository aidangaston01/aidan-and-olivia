# Aidan ♥ Olivia

Our little shared website: quick feelings (50 to pick from), a daily "what happened" timeline,
wish lists of movies/shows/games for each other, and our photos.

## How it works
- **This repo (public)** holds only the website: `index.html` and `couple-api.js`. Nothing personal is in it.
- **`aidan-and-olivia-data` (private)** holds the photos and `data/state.json` (all our posts).
- The website talks to GitHub's API with a **secret key** (a fine-grained token that can only read and
  write the private data repo). Without the key, the site shows only the lock screen.
- The key is pasted once per phone/laptop and remembered there. "Lock this device" at the bottom forgets it.
- The site checks for new posts every 30 seconds while it's open.

## Setup
1. Make the secret key: GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Name: `aidan-and-olivia`. Expiration: the longest you're comfortable with (you'll make a new one when it expires).
   - Repository access: **Only select repositories** → `aidan-and-olivia-data`.
   - Permissions → Repository permissions → **Contents: Read and write**. Nothing else.
   - Generate, copy it, and send it to Olivia privately. Don't put it in any file or repo.
2. Turn on GitHub Pages for this repo: **Settings → Pages → Deploy from a branch → main → / (root) → Save**.
3. Open `https://aidangaston01.github.io/aidan-and-olivia/`, tap your name, paste the key, and you're in.

Want to look around without the key? Add `?demo` to the address: it runs with data saved only in that browser.

## Phone alerts 📱
Tap **📱 Phone alerts** at the bottom of the site, then **Turn on my alerts**. Install the free **ntfy** app
(iPhone / Android), tap **+**, and subscribe to the topic the site shows you. After that, whenever the *other*
person adds or changes something, your phone gets a notification. Each of you turns this on from your own phone.
- Your topic is a long random name stored in the private data repo, never in this public code. Treat it like a password.
- Alerts go through the public ntfy.sh server. Untick "Show the details" to get only short alerts like "Olivia added a photo".
- Alerts only go out when a change is made on the website, not if someone edits the data repo on GitHub directly.

## Changing things
- Data repo name: `DATA_REPO` at the top of `couple-api.js`.
- Names, colors and the 50 feelings: top of the script in `index.html`.
