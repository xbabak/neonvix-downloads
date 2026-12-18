# neonvix-downloads

Public repo (every committed file and release is public). It holds the Mac downloads of NeonVix
IPTV Player as GitHub Releases. There is no app code here, and there never should be: NeonVix is
closed source. Never commit secrets, signing files or anything personal.

- Releases are made from `neonvix-player-desktop` with `scripts/package-mac.sh` (only with the
  owner's explicit permission, after a version bump), never by hand from here.
- One release per version, tag `mac-v<version>`, with fixed file names so the website link and
  the app's updater always find the newest one:
  - `NeonVix.dmg`: what neonvix.com offers for download (signed and notarized by Apple).
  - `NeonVix.app.tar.gz`: the update installed apps download.
  - `latest.json`: what installed apps read to find the update. Upload it last.
  - `SHA256SUMS.txt`
- `https://download.neonvix.com/mac/<file>` redirects to `releases/latest/download/<file>`
  (a Cloudflare redirect rule on the neonvix.com zone). The app reads
  `https://download.neonvix.com/mac/latest.json`; never change that address.
- The release must stay marked "Latest" (no pre-release or draft), or the website link and the
  updater stop finding it.
- The open-source libraries' source code is published separately in `neonvix-ffmpeg-source`.
- Owner-wide rules (git, builds, secrets) come from the global `CLAUDE.md`. Only `main`.
