# Kickoff

Football tournament manager for local football and eFootball leagues. Beta. Needs Android 7.0 or newer.

**Latest release: Kickoff 1.0.0 (beta), versionCode 3.** Download: [Kickoff-SIDI-TECH-v1.0.0.apk](https://github.com/babagonigambo10/kickoff-updates/releases/download/v1.0.0/Kickoff-SIDI-TECH-v1.0.0.apk), 3,610,003 bytes, SHA-256 `72ace890fcbf3b817d494975e0b655c7e07a0aa694d3ff7ed21bdf3f318476ab`. Package `com.siditech.kickoff`.

Check the file after downloading: `sha256sum Kickoff-SIDI-TECH-v1.0.0.apk` must print the SHA-256 above. `version.json` is the machine-readable description the SIDI TECH App Library reads.

## Publishing a release (owner only)

1. One-time: create a fine-grained token with **read-only Contents** on the Kickoff source repo only, and save it in this repo as the Actions secret `KICKOFF_SRC_TOKEN` (Settings > Secrets and variables > Actions). Never share the token.
2. Actions > Publish release > Run workflow > enter the source tag (for example `v1.0.0`).

The workflow downloads the release, checks the SHA-256, package name, signing certificate and that the version code is newer, republishes the APK as a release here, re-verifies the public download, and only then writes `version.json`. It never overwrites an existing release.
