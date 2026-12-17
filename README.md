# RoomPrompt Updates

Official public distribution channel for RoomPrompt SketchUp Extension.

- Releases contain signed-by-checksum RBZ packages.
- The updater checks the latest GitHub Release and downloads the attached `.rbz` asset.
- The source code and development files are maintained separately in a private repository.

## First release

Create a GitHub Release tagged `v2.9.0` and attach:

`RoomPrompt_2.9.0_OneClick_Studio.rbz`

The RoomPrompt updater currently reads the latest release from the GitHub Releases API. It expects a release asset whose filename ends in `.rbz`.

## Release checklist

1. Validate the RBZ package.
2. Create a version tag (for example, `v2.9.1`).
3. Attach exactly one production RBZ asset.
4. Publish the release.
5. Verify that the release endpoint returns the RBZ asset and its SHA-256 digest.

## Repository layout

- `latest.json`: machine-readable current release metadata (also used by future updater versions).
- `CHANGELOG.md`: user-facing changes.
- `.github/workflows/validate-release.yml`: checks release assets and updates `latest.json`.
