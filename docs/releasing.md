# Releasing & Manual GitHub Actions Build

Mac Mail keeps **automatic CI disabled** (`push`, `pull_request`, `schedule`, and automatic GitHub Releases are intentionally turned off). Builds and checks on GitHub run only when you trigger the workflow by hand.

## Workflow overview

- **Workflow file:** `.github/workflows/manual-build.yml`
- **Workflow name:** `Manual Build & Selftest`
- **Trigger:** `workflow_dispatch` only (`permissions: contents: read`)
- **Runner:** `macos-15` (Apple Silicon `arm64`)
- **Artifact retention:** `7` days (`mac-mail-arm64-dmg`)
- **No secrets / no live mail:** No mailbox credentials, Keychain items, or live IMAP/SMTP network tests run in GitHub Actions.

## How to run it

1. Commit and push your changes to `main` (or the target branch).
2. In GitHub, open **Actions → Manual Build & Selftest → Run workflow**, choose the branch (for example `main`), and click **Run workflow**.

Or run and watch it from the command line with `gh`:

```bash
gh workflow run manual-build.yml --ref main
gh run watch <run-id> --exit-status
```

## What runs on GitHub

On `macos-15` (`arm64`), the `selftest-and-package` job runs:

1. Verifies the runner architecture is `arm64`.
2. Lints `Resources/Info.plist` and `Resources/MacMail.entitlements` with `plutil -lint`, and verifies `LSMinimumSystemVersion` is `14.0`.
3. Typechecks every Swift file under `Sources/` for `arm64-apple-macos14.0`.
4. Runs the offline test suite (`tools/selftest.sh`: MIME, IMAP/SMTP parser, scripted IMAP state tests, SQLite/FTS5 cache, HTML sanitiser, `.eml` reader, Outbox).
5. Runs `./package.sh` (release `arm64` `swiftc` build with `-O -whole-module-optimization`, ad-hoc hardened-runtime signing, DMG creation, mount & signature smoke test, and `.sha256` generation).
6. Confirms `lipo -archs` of `MacMail` is strictly `arm64` and `codesign --verify --deep --strict` passes.
7. Generates `SHA256SUMS.txt` and uploads the `mac-mail-arm64-dmg` artifact containing:
   - `MacMail-<version>-<build>-arm64.dmg`
   - `MacMail-<version>-<build>-arm64.dmg.sha256`
   - `SHA256SUMS.txt`

No GitHub Release is created or published.

## Downloading, verifying, and installing the artifact

Download the `mac-mail-arm64-dmg` artifact from the workflow run page (which downloads a `.zip` containing the DMG and checksum files), or via `gh`:

```bash
gh run download <run-id> -n mac-mail-arm64-dmg -D /tmp/mac-mail-artifact
cd /tmp/mac-mail-artifact
shasum -a 256 -c SHA256SUMS.txt
```

Mount the DMG and verify the app bundle before copying:

```bash
hdiutil attach MacMail-*.dmg -nobrowse -readonly -mountpoint /tmp/mac-mail-mnt
lipo -archs "/tmp/mac-mail-mnt/Mac Mail.app/Contents/MacOS/MacMail"   # expected: arm64
codesign --verify --deep --strict "/tmp/mac-mail-mnt/Mac Mail.app"
hdiutil detach /tmp/mac-mail-mnt
```

To install, open the DMG and drag **Mac Mail.app** into **Applications**.

### Signing and Gatekeeper status

Artifacts built on GitHub Actions are **ad-hoc signed** (`--timestamp=none`, hardened runtime, `Resources/MacMail.entitlements`) and **not notarized**:

- On first launch, macOS Gatekeeper will warn because the app is not notarized. Right-click **Mac Mail.app** in `/Applications` → **Open** (or allow it in **System Settings → Privacy & Security**).
- Ad-hoc signatures bind Keychain permissions to the exact binary hash, so macOS will ask for Keychain access again after updating to a new ad-hoc build.

## What still requires a physical Mac

The following cannot be verified on a headless GitHub Actions runner and must be run on a real Apple Silicon Mac:

- **Developer ID signing and notarization:** Set `MAC_MAIL_SIGN_IDENTITY="Developer ID Application: …"` and `MAC_MAIL_NOTARY_PROFILE=<keychain-profile>` locally and run `./package.sh` to sign with a secure timestamp, submit to `notarytool`, staple, and pass `spctl --assess`.
- **In-app GUI selftest:**
  ```bash
  MAC_MAIL_DEMO=1 MAC_MAIL_DEMO_SELFTEST=1 "$HOME/Library/Caches/MacMailBuild/Mac Mail.app/Contents/MacOS/MacMail" 2>&1 | grep selftest:
  ```
- **Interactive UI and system integration:** AppKit window layout, `WKWebView` rendering and Dark Mode recolouring, drag-and-drop attachments/inline images, `.eml` and `mailto:` handlers, and macOS notifications.
- **Live mail and Keychain:** Real Gmail App Password or IMAP/SMTP server sync, IDLE push, sending, and Keychain storage.
