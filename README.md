# UTS Chart — public releases (public, intentionally)

This repo holds ONLY built app downloads (APK/zip) and `version.json` (the
latest version number + download link) — no source code, nothing about any
trading strategy. It is public so the app can check for and download
updates on its own, without a token baked into every install (the private
source repo, `arasu-uts-chart`, can't serve downloads to an anonymous app
install without one — same reasoning as the separate public auth repo).

Maintained alongside each release of the private `arasu-uts-chart` repo.
