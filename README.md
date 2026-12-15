# HA Quick Access

[![cortisol: low](https://img.shields.io/badge/cortisol-low-6B8F71?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTQgMjFjLS42LTYgMi4yLTExLjYgOS0xNC41IDMtMS4zIDUuOC0xLjYgNy0xLjUuNCA0LjgtMS4yIDkuNi01IDEyLjQtMi43IDItNiAyLjYtOC42IDIuMUw0IDIxem0yLjItMi4zYzIuNi0zLjggNi02LjcgMTAuMy04LjgtNC42IDEuMy04LjQgNC4zLTEwLjMgOC44eiIvPjwvc3ZnPg%3D%3D)](CHILL.md)

HA Quick Access is a native Android TV control surface for Home Assistant. It is
designed for NVIDIA Shield and other D-pad-first TVs: a responsive grid of large
Home Assistant-inspired tiles, secure local configuration, and live entity
updates while the app is open.

## What it supports

- Favorites-first TV navigation, a searchable All controls browser, and scrollable settings.
- Remote Select for quick actions, hold Select for details, and predictable Back navigation.

- Direct controls for lights, switches, fans, and input booleans.
- Dimmable lights and fans with a staged 0–100% detail control.
- Climate mode and target-temperature controls when the entity reports them.
- Cover commands and positions, with confirmation before opening garage, gate,
  or door covers.
- Alarm arm/disarm controls. Disarm requires a fresh Home Assistant code every
  time; the app never stores that code.
- Optional Android TV Home channel with up to four configurable deep links.

See [TV redesign validation](docs/tv-redesign-validation.md) for current automated checks,
release artifact checks, and the remaining physical-device and Play Console gates.

## Security model

The app accepts only HTTPS Home Assistant URLs and connects using WSS. Create a
long-lived access token in Home Assistant under **Profile → Security**. The
token is encrypted with a non-exportable Android Keystore AES key, and Android
backup is disabled. Do not use HTTP or disable certificate validation.

Run the repository security baseline before a release with
`./tools/security-audit.ps1`. It performs a redacted secret/hygiene scan and
the Android/unit verification locally; CI additionally runs dependency-review
and OSV-Scanner. Never include token, alarm-code, or signing-key values in
audit output.

## Run locally

1. Install JDK 17 and the Android SDK platform for API 36.
2. Open the project in Android Studio or run `./gradlew :app:assembleDebug`.
3. Sideload the resulting APK on the Shield with `adb install -r app/build/outputs/apk/debug/app-debug.apk`.
4. In the app, enter the HTTPS base URL of Home Assistant and paste a long-lived token.

To make the Shield remote's customizable Settings button open the app, choose
**Settings → Remotes & Accessories → Customize Settings button** on the Shield,
then select HA Quick Access. The app restores the last focused tile.

## ADB command API

The release build exposes a `DUMP`-protected broadcast receiver for device-local
automation. It supports configuration import, redacted configuration queries,
configuration clearing, and entity control dispatch. See the [ADB command API
guide](docs/adb-command-api.md) for the command contract and examples.

## Signed release builds

`assembleRelease` deliberately produces `app-release-unsigned.apk` unless a
private root-level `keystore.properties` is present. The file is ignored by Git;
create it locally with these four values:

```properties
storeFile=path/to/release.keystore
storePassword=your-store-password
keyAlias=your-key-alias
keyPassword=your-key-password
```

With this file in place, `./gradlew :app:assembleRelease` produces the
Shield-installable `app/build/outputs/apk/release/app-release.apk`. Never commit
the properties file or the keystore.

For Google Play, build the signed Android App Bundle instead:

```text
./gradlew :app:bundleRelease
```

The resulting upload artifact is
`app/build/outputs/bundle/release/app-release.aab`. `bundleRelease` fails early
when signing credentials are absent, so an unsigned bundle cannot accidentally
be submitted. See [Play Store release guide](docs/play-store-release.md) for
the remaining console steps and [privacy policy](docs/privacy-policy.html) for
the public-policy source.

## Quality checks

Run the JVM checks with:

```text
./gradlew :app:lintDebug :app:testDebugUnitTest :app:koverXmlReportDebug :app:koverVerifyDebug
```

Run the device-side checks on an Android TV emulator or connected Shield with:

```text
./gradlew :app:connectedDebugAndroidTest
```

Kover enforces at least 80% line and branch coverage for the unit-testable data
protocol/validation, domain, and view-model logic. Android Keystore, DataStore,
TV Provider, focus, and Compose behavior are verified by instrumentation tests.
Pull requests run lint, unit tests, coverage verification, an Android TV
emulator smoke test, and a debug APK build in GitHub Actions.
The Forgejo mirror runs `.forgejo/workflows/verify.yml` on every synced branch:
the same lint, unit test, coverage, build, and release-artifact checks, without
the emulator jobs (the lab runner has no KVM).

To cut a release, bump `versionCode` and `versionName` in `app/build.gradle.kts`,
merge, then push a matching tag (for example `v0.3.2`) to GitHub. When the
Forgejo mirror syncs the tag, `.forgejo/workflows/release.yml` builds the signed
APK and Play bundle and uploads them, with a SHA-256 file, to the Forgejo package
registry under `haandroidtv/<version>`. Start it by hand from the Actions tab to
rebuild an existing tag. The signing and package secrets it needs are listed at
the top of that workflow.

Before distributing a release APK, run the physical-device checklist in
[Shield Pro release validation](docs/shield-pro-validation.md).
The included `tools/validate-shield.ps1` helper installs an APK, measures cold
starts, calculates traversal frame-overrun percentiles, and checks supplied
pending-feedback samples once a Shield is connected through ADB. Run it with
`-SelfTest` first. Debug timings are diagnostic only; use `-BuildVariant Release`
with the signed, minified APK for the fail-closed physical release gates.
When the Shield is already connected to Home Assistant's Android Debug Bridge
integration, use the [Home Assistant ADB deployment guide](docs/home-assistant-adb-deployment.md)
to upload, install, launch, and collect the same diagnostics remotely.
To make the global Codex `home-assistant` connector available to every new
Shield validation task, follow the credential-safe [Codex Home Assistant MCP
setup](docs/codex-home-assistant-mcp.md) and run its read-only verification.

## Limitations

- The Home-screen channel is opt-in and displays cached state; it does not keep
  a background socket alive.
- The app intentionally does not draw over other apps or intercept global
  remote keys.
- Home Assistant entities vary by integration. Controls are only exposed when
  their entity attributes indicate a compatible capability.
