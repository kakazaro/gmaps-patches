---
name: release
description: Use when publishing a new version of the Google Maps patch bundle (.mpp) on GitHub so Morphe Desktop or Morphe Manager can install it as a remote source, or when a remote source shows no update, the wrong version, or fails to add.
---

# Release the patch bundle

## How Morphe remote sources work

The source is the repo URL, `https://github.com/kakazaro/gmaps-patches`. Morphe reads
`patches-bundle.json` from `main`, then downloads the `.mpp` from its `download_url`.
A release is complete only when all three agree:

| Place | Must say |
|---|---|
| `gradle.properties` | `version = X.Y.Z` |
| `patches-bundle.json` on `main` | `"version": "X.Y.Z"`, `download_url` to the release asset |
| GitHub release `vX.Y.Z` on `kakazaro/gmaps-patches` | asset `patches-X.Y.Z.mpp` |

## Steps

1. **Pick the version.** Fix or new Maps support → patch; new patch → minor; removed patch or
   dropped Maps version → major.
2. **Repo identity.** `patches/build.gradle.kts` `about {}`, `patches-bundle.json` `download_url`
   and the README source URL must point at `kakazaro/gmaps-patches`, not upstream `fangkampanat`.
   The first fork release has to change these.
3. **Bump** `version` in `gradle.properties`.
4. **Edit `patches-bundle.json`:**
   ```json
   {
     "version": "X.Y.Z",
     "download_url": "https://github.com/kakazaro/gmaps-patches/releases/download/vX.Y.Z/patches-X.Y.Z.mpp",
     "created_at": "<output of: date -u +%Y-%m-%dT%H:%M:%S>",
     "description": "<one line: what changed and the supported Maps version>",
     "signature_download_url": ""
   }
   ```
   `created_at` is UTC with no `Z` or offset; Morphe Manager rejects either (the build checks it).
5. **Build:** `set -a; [ -f .env ] && source .env; set +a; ./gradlew build generatePatchesList --no-daemon`.
   Output: `patches/build/libs/patches-X.Y.Z.mpp`.
6. **Verify the bundle:** `unzip -p patches/build/libs/patches-X.Y.Z.mpp META-INF/MANIFEST.MF | grep -i '^Version'`
   must print `X.Y.Z`. If an APK was retargeted, the `update-maps-support` patch run must have passed.
7. **README:** `python .github/scripts/generate_patches_readme.py kakazaro/gmaps-patches main`;
   update "Tested devices" if it changed.
8. **Ask the user before pushing or publishing.** Then:
   ```bash
   git add gradle.properties patches-bundle.json patches-list.json README.md
   git commit -m "Release X.Y.Z"
   git tag vX.Y.Z && git push origin main && git push origin vX.Y.Z
   ```
9. **Create the release yourself**, published (never a draft), attaching only the `.mpp`
   (not `-sources`/`-javadoc`):
   ```bash
   gh release create vX.Y.Z patches/build/libs/patches-X.Y.Z.mpp -R kakazaro/gmaps-patches --title vX.Y.Z --notes "<changes>"
   ```
   If `gh` is missing or logged out, the user runs `winget install GitHub.cli` and `! gh auth login`.
10. **Confirm it resolves the way Morphe will:**
    ```bash
    curl -sL https://raw.githubusercontent.com/kakazaro/gmaps-patches/main/patches-bundle.json
    curl -sIL "<download_url>" | grep -E '^HTTP|content-length'
    ```
    The final status must be 200 with a non-zero length.

## Common mistakes

| Symptom | Cause |
|---|---|
| Manager won't add the source / "unable to load update history" | `created_at` has `Z`/offset, or invalid JSON |
| Source shows the old version | `patches-bundle.json` not pushed to `main` |
| Download 404 | Tag or asset name differs from `download_url`, release is a draft, or it still points at `fangkampanat` |
| Patches missing in the app | `.mpp` built from a different `version` than the JSON |
