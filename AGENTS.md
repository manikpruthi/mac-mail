# AGENTS.md

Shared repository instructions for coding agents working in `mac-mail`.

## Project overview

- Native AppKit macOS email client (`Mac Mail`), built directly with `swiftc` (no Xcode project, no third-party dependencies).
- **Target architecture:** Apple Silicon (`arm64`) only by default in `build.sh` and `package.sh` (deployment target `LSMinimumSystemVersion = 14.0` in `Resources/Info.plist`).
- **Signing / entitlements:** Hardened runtime with no entitlement exceptions (`Resources/MacMail.entitlements`), deliberately not sandboxed (`docs/adr/0002-no-sandbox.md`).

## Common commands

- Offline unit & protocol tests (no network, no Keychain, no UI):
  ```bash
  tools/selftest.sh
  ```
- Typecheck all Swift sources (including UI):
  ```bash
  swiftc -typecheck -swift-version 5 -module-name MacMail \
    -sdk "$(xcrun --show-sdk-path)" -target arm64-apple-macos14.0 \
    $(find Sources -name '*.swift' | sort)
  ```
- Debug build (`arm64` default, runs `tools/selftest.sh` first unless `MAC_MAIL_SKIP_SELFTEST=1`):
  ```bash
  ./build.sh
  ```
- Release build + DMG packaging (`arm64` default, outputs to `release/`):
  ```bash
  ./package.sh
  ```
- In-app GUI selftest (requires a local macOS GUI session on a physical Mac):
  ```bash
  MAC_MAIL_DEMO=1 MAC_MAIL_DEMO_SELFTEST=1 "$HOME/Library/Caches/MacMailBuild/Mac Mail.app/Contents/MacOS/MacMail" 2>&1 | grep selftest:
  ```

## GitHub Actions & release policy

- **Automatic CI is disabled.** Do NOT add `push`, `pull_request`, `schedule`, or automatic release triggers.
- The only workflow is `.github/workflows/manual-build.yml` (**Manual Build & Selftest**), triggered exclusively via manual `workflow_dispatch` (`Actions → Manual Build & Selftest → Run workflow` after committing and pushing to `main`).
- Never add mailbox credentials, production secrets, or live IMAP/SMTP tests to CI.
- CI builds run on `macos-15` (`arm64`), execute `tools/selftest.sh` and `./package.sh`, and upload an **ad-hoc signed, unnotarized** `arm64` DMG artifact (`mac-mail-arm64-dmg`, 7-day retention) with `SHA256SUMS.txt`.
- See [docs/releasing.md](docs/releasing.md) for full workflow details, artifact download/verification, install steps, and what still requires a physical Mac.
