# neonvix-downloads

Public repo (every committed file and release is public). It holds downloads of NeonVix
IPTV Player as GitHub Releases: the Mac app now, other platforms if the owner decides to. There is no app code here, and there never should be: NeonVix is
closed source. Never commit secrets, signing files or anything personal.

- Mac releases are made from `neonvix-player-desktop` with `scripts/package-mac.sh` and `scripts/publish-mac.sh` (only with the
  owner's explicit permission, after a version bump), never by hand from here.
- One release per version, tag `mac-v<version>`, with fixed file names so the website link and
  the app's updater always find the newest one:
  - `NeonVix.dmg`: what neonvix.com offers for download (signed and notarized by Apple).
  - `NeonVix.app.tar.gz`: the update installed apps download.
  - `latest.json`: what installed apps read to find the update. Upload it last.
  - `SHA256SUMS.txt`
- `https://download.neonvix.com/mac/<file>` redirects to the newest `mac-v*` release (a Cloudflare
  redirect rule on the neonvix.com zone, updated by `publish-mac.sh`). The app reads
  `https://download.neonvix.com/mac/latest.json`; never change that address, and never delete the
  release it points to.
- **Another platform** (APK, EXE...): its own tags (`android-v*`, `windows-v*`), its own address
  (`download.neonvix.com/android/`, `/windows/`) and its own redirect rule. Never link to GitHub's
  `releases/latest`: there is one per repo, whatever the platform.
- The open-source libraries' source code is published separately in `neonvix-ffmpeg-source`.
- Owner-wide rules (git, builds, secrets) come from the global `CLAUDE.md`. Only `main`.
