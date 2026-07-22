# Release Engineering Blueprint

This document describes a reusable release system for a pnpm monorepo that ships a web application, a Node.js service, Capacitor mobile applications, and Tauri desktop applications. It covers release-branch promotion, deterministic version stamping, Infisical-backed credential routing, parallel CI builds, platform signing, notarization, beta distribution, immutable artifacts, update manifests, and runtime deployment.

The design is intentionally product-neutral. Replace names such as `example-app`, bundle identifiers, storage locations, and provider commands with values belonging to the adopting project.

## 1. System Overview

A release is a deliberate promotion of tested commits from `main` to `release`:

```text
developer and agent branches
          |
          v
   pull requests + checks
          |
          v
        main
          |
          | pnpm release
          | - refresh main
          | - calculate release build
          | - stamp every platform
          | - inject deployment secrets
          | - synchronize CI secrets
          v
       release
          |
          +--------------------+--------------------+-------------------+
          |                    |                    |                   |
          v                    v                    v                   v
    runtime deploy       desktop matrix       Android beta       iOS beta
                              |
                    +---------+----------+
                    |                    |
                    v                    v
              direct downloads     macOS beta
              + updater feeds      distribution
```

The key separation is:

- `main` records source changes and stays free of release-only version churn.
- `release` records exactly what was promoted and contains synchronized native version metadata.
- Infisical is the source of truth for secrets.
- GitHub Actions receives only the credentials required by CI.
- Runtime deployment receives only the variables tagged for runtime use.
- CI jobs build in parallel from the same release commit.
- Mutable discovery manifests are published only after immutable artifacts are available.

## 2. Design Goals

### 2.1 Repeatability

Given the same release commit, toolchain, lockfile, and credentials, the pipeline should produce equivalent binaries and identical manifest metadata except for explicitly time-based fields.

### 2.2 Least privilege without operational ceremony

Secrets are tagged by consumer instead of copied into hand-maintained lists. A release operator authenticates to Infisical once; automation routes each value to its intended destination.

### 2.3 No version conflicts on normal development

Agents and developers should not touch native build numbers in ordinary pull requests. The promotion command owns version synchronization.

### 2.4 Parallel platform delivery

Web/runtime deployment, desktop builds, Android publishing, and iOS publishing should not wait on one another unless one consumes another job's artifact.

### 2.5 Fail closed

The pipeline should stop on:

- a dirty promotion checkout;
- non-fast-forward branch state;
- an unavailable required secret;
- a duplicate or malformed environment key;
- an unsigned expected updater artifact;
- an unexpected artifact count;
- a mismatched native version;
- an invalid signing identity or provisioning profile;
- a failed store validation;
- or an incomplete upload.

### 2.6 Recoverability

Re-running a failed workflow for the same release commit should be safe. Immutable object names prevent accidental replacement, while mutable manifests are uploaded last.

## 3. Suggested Repository Layout

```text
.
├── .github/
│   └── workflows/
│       └── release.yml
├── app/
│   ├── android/
│   ├── ios/
│   └── src-tauri/
├── server/
├── site/
├── distribution/
│   ├── app-store/
│   └── google-play/
├── scripts/
│   ├── release.mjs
│   └── release/
│       ├── generate-build-info.mjs
│       ├── inject-infisical-secrets.mjs
│       ├── render-runtime-spec.mjs
│       ├── sync-ci-secrets.mjs
│       ├── prepare-apple-key.mjs
│       └── create-desktop-manifests.mjs
├── version.json
├── package.json
├── pnpm-lock.yaml
└── pnpm-workspace.yaml
```

One possible root script surface:

```json
{
  "scripts": {
    "release": "infisical run --env=prod --tag=cli -- node scripts/release.mjs",
    "release:dry-run": "infisical run --env=prod --tag=cli -- node scripts/release.mjs --dry-run",
    "release:version": "node scripts/release/generate-build-info.mjs --sync-release-versions",
    "release:manifests": "node scripts/release/create-desktop-manifests.mjs",
    "release:validate": "pnpm -r typecheck && pnpm -r lint && pnpm -r build"
  }
}
```

## 4. Branch Model

### 4.1 `main`

`main` is the integration branch. It receives reviewed pull requests and should be protected from direct writes. It contains the current source-level version policy, but normal changes do not increment platform build numbers.

### 4.2 `release`

`release` is a deployment branch, not a development branch. It should contain:

- all promoted `main` commits;
- one release-generated merge or stamping commit;
- synchronized build metadata for every native platform;
- no manual feature changes.

Only the release command should update it.

### 4.3 Feature branches

Feature and fix branches merge into `main` through pull requests. They never target `release` directly.

### 4.4 Branch protection

Recommended rules:

- require pull requests for `main`;
- require a lightweight validation gate;
- disallow force pushes to `main` and `release`;
- allow the release operator or release automation to push `release`;
- serialize promotions with a CI or local lock;
- configure release CI concurrency with cancellation disabled.

Do not allow a newer release push to cancel an older release midway through publishing. Two partially published releases are harder to reason about than two serialized releases.

## 5. The Promotion Command

The operator-facing command should be deliberately boring:

```bash
pnpm release
```

It should return the terminal to the original checkout on `main`. It must not leave the operator on `release` or mix release-only files into the working tree.

### 5.1 Preconditions

Before changing anything:

1. Resolve the repository root.
2. Verify the active branch is `main`.
3. Verify the worktree and index are clean.
4. Fetch `origin` with pruning.
5. Fast-forward local `main` from `origin/main`.
6. Fetch `origin/release`.
7. Verify required executables and authentication:
   - Git;
   - pnpm and Node.js;
   - Infisical CLI;
   - GitHub CLI;
   - the runtime platform CLI, if deployment is applied locally.

A dirty tree is a hard stop. The command should never stash user work automatically.

### 5.2 Temporary release worktree

Create an isolated temporary worktree based on `origin/release`:

```bash
git worktree add --detach "$TEMP_RELEASE_PATH" origin/release
```

Inside it:

1. Create a temporary local branch.
2. Merge `origin/main` with `--no-commit --no-ff`.
3. Refuse unresolved conflicts.
4. Calculate and stamp the release version.
5. Stage only the known version files.
6. Commit the release promotion.
7. Push the resulting commit to `origin/release`.

The primary checkout remains untouched except for the initial fast-forward of `main`.

### 5.3 Release-history invariant

Before merging, verify that the prior `release` head is:

- an ancestor of `origin/main`; or
- composed only of known release-stamping commits whose source parent is already contained by `origin/main`.

This prevents silently discarding a manual hotfix made directly on `release`. If release contains an unknown source change, stop and require that change to be merged back to `main` first.

### 5.4 Cleanup

Use a `finally` path that:

- removes the temporary worktree;
- deletes the temporary local branch;
- removes generated private deployment specs;
- removes decoded credentials created by the command;
- verifies the primary checkout is still on `main` and clean.

Cleanup should run after both success and failure.

### 5.5 Dry run

`pnpm release:dry-run` should perform every safe read and generation step but skip:

- secret writes to GitHub;
- remote Git pushes;
- runtime deployment;
- store uploads;
- public artifact publication.

It should report the planned source commit, build number, version files, secret key names, and target branch without printing secret values.

## 6. Version Stamping

### 6.1 Human version and build identity

Keep a small source-controlled policy file:

```json
{
  "app": 3,
  "major": 7,
  "build": 0
}
```

An example rendered version is:

```text
3.7.1842
```

The first two components represent the product release line. The last component is a monotonic build number calculated during promotion.

### 6.2 Deriving the build number

A convenient deterministic source is the full Git commit count of the final release commit. Because shallow CI clones cannot calculate it reliably:

- fetch full history before stamping;
- calculate the intended final height before committing;
- commit the release metadata;
- verify the actual final height equals the stamped value.

Other valid monotonic sources include a protected release counter or store-provided sequence. The important property is that it never decreases for a platform.

### 6.3 Files to synchronize

The stamping tool should update all release consumers in one operation:

| Consumer | Typical field |
|---|---|
| Shared version file | semantic display version and build |
| Web application | generated build-info JSON |
| Node service | generated build-info JSON |
| Android | `versionName` and integer `versionCode` |
| iOS | `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` |
| Tauri | package version |
| Rust package | `Cargo.toml` and matching lockfile entry |
| macOS App Store override | bundle short version and bundle version |

Do not update dependency lockfiles broadly. If the Rust package version appears in `Cargo.lock`, update only that package entry.

### 6.4 Generated runtime build information

Generate a small non-secret file for each runtime:

```json
{
  "version": "3.7.1842",
  "build": 1842,
  "branch": "release",
  "commit": "0123456789abcdef",
  "generatedAt": "2030-01-02T03:04:05.000Z"
}
```

Applications can display this in settings, diagnostics, logs, crash reports, and support exports.

Development builds may refresh ignored build-info files without modifying tracked version metadata.

### 6.5 Container cache placement

Copy generated build information into the container image after dependency installation and compilation layers whenever possible. A new release number should not invalidate expensive dependency layers.

## 7. Infisical as the Credential Source of Truth

Store each environment in Infisical and route secrets with tags. A single secret may have multiple tags.

Suggested tags:

| Tag | Consumer |
|---|---|
| `cli` | local release and administrative scripts |
| `ci` | GitHub Actions |
| `runtime` | hosted application runtime |
| `mobile` | mobile signing or publishing |
| `desktop` | desktop signing, notarization, or updater publication |

The exact tag names are policy, not security boundaries. Infisical identity permissions remain the real boundary.

### 7.1 Why tags work better than folders alone

A credential can serve several consumers. For example, an App Store API key may be used by:

- a release script;
- iOS CI;
- macOS App Store CI;
- notarization.

Tags allow that value to be selected for each relevant path without duplicating it. Folders may still group teams or environments, but they should not force credential copies.

### 7.2 Local project binding

Bind the repository to its Infisical project with the CLI's project configuration. Commands should still specify the intended environment and path explicitly in automation so a developer's interactive selection cannot redirect a production release.

### 7.3 Never print values

Secret tooling may log:

- environment name;
- path;
- selected tags;
- key names;
- destination;
- count;
- validation status.

It must never print values, decoded files, authentication responses, or rendered private specs.

## 8. Synchronizing CI Secrets

Before pushing `release`, export secrets tagged for CI and synchronize them to the repository's Actions secret store.

The synchronizer should:

1. Export Infisical values as JSON.
2. Validate every name against `[A-Z_][A-Z0-9_]*`.
3. Reject duplicate names.
4. Verify an explicit required-key set.
5. Send each value to the GitHub CLI over standard input.
6. Avoid command-line arguments containing values.
7. Print only synchronized key names.

Conceptually:

```bash
printf '%s' "$SECRET_VALUE" | gh secret set "$SECRET_NAME"
```

This enables a rotation workflow of:

1. update Infisical;
2. run `pnpm release`;
3. let the release command refresh repository secrets;
4. push `release`;
5. let CI consume the new values.

Repository secrets are then a delivery cache, not the authoritative inventory.

## 9. Direct CI Injection with OIDC

A stronger long-term design avoids persistent copies in GitHub entirely:

1. Grant the workflow `id-token: write`.
2. Request a GitHub OIDC token with a configured audience.
3. Exchange it with an Infisical machine identity.
4. Export only secrets matching the workflow's environment, path, and tags.
5. Mask every value immediately.
6. append values to `GITHUB_ENV` using the multiline-safe delimiter syntax.
7. delete the short-lived Infisical token when the step ends.

The Infisical identity should restrict:

- repository;
- workflow or environment;
- branch or tag;
- secret environment;
- path;
- read-only access.

A staged migration can support both direct OIDC injection and synchronized repository-secret fallbacks. Remove the fallback after the OIDC route is proven.

## 10. Rendering a Private Runtime Specification

Keep a public, secret-free deployment template in Git. During release:

1. Load secrets tagged `runtime`.
2. Parse the template structurally.
3. Verify deploy-on-push is disabled if release promotion applies deployment explicitly.
4. Remove stale secret entries from managed sections.
5. Add the current sorted secret set.
6. Mark client build variables as build-time only when required.
7. Mark server values as runtime secrets.
8. Write the rendered specification to a random temporary file with mode `0600`.
9. Apply it using the chosen platform CLI or API.
10. delete it in the release cleanup path.

Do not commit the rendered specification.

If the hosting platform can pull from Infisical directly with workload identity, prefer that. The rendered-spec method remains useful when the platform only accepts its own encrypted environment store.

## 11. Public Configuration Versus Secrets

Values compiled into a browser bundle are public even if their names contain `KEY` or they pass through a secret manager. Treat client-prefixed build variables as configuration:

- API base URL;
- public analytics identifier;
- public captcha site key;
- update endpoint;
- feature flags.

Never expose:

- database credentials;
- object-storage secret keys;
- mail provider API keys;
- private signing keys;
- App Store private keys;
- Google service-account JSON;
- updater private keys.

## 12. Secret File Material

Binary credentials should be stored as base64 text:

- Android keystore;
- PKCS#12 signing certificates;
- Apple provisioning profiles;
- service-account JSON if the secret store lacks native file support.

At runtime:

1. decode to a job-specific temporary directory;
2. set mode `0600`;
3. validate type and metadata before use;
4. import only into a temporary keychain or tool-specific location;
5. remove on job completion.

Do not store decoded material in the repository checkout or upload it as a workflow artifact.

## 13. Release Workflow Topology

Trigger the release workflow on pushes to `release` and optionally by manual dispatch:

```yaml
name: Release

on:
  push:
    branches: [release]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false
```

The workflow should fan out immediately:

- runtime or web deployment verification;
- desktop matrix;
- Android beta;
- iOS beta.

Use small dependent jobs only where necessary:

- desktop manifest publication waits for all desktop matrix artifacts;
- beta release notes wait for the corresponding store upload and build processing;
- a final summary waits for all required jobs.

Avoid one giant sequential job. Platform failures are independent and should not block already healthy platforms.

### 13.1 Suggested job graph

```text
validate-release
      |
      +--> deploy-runtime
      |
      +--> desktop-build [matrix]
      |          |
      |          +--> publish-desktop-manifests
      |
      +--> android-beta
      |
      +--> ios-beta
      |          |
      |          +--> ios-beta-notes
      |
      +--> mac-app-store
                 |
                 +--> mac-beta-notes
```

`validate-release` should be lightweight: confirm stamped versions, lockfile consistency, required source files, and release metadata. Expensive compilation belongs to the parallel platform jobs.

### 13.2 Matrix policy

Start with platforms users actually need. A practical initial desktop matrix may include:

- macOS universal;
- Windows x64.

Add Linux or Windows ARM64 only when distribution demand justifies its cost. Keep target definitions data-driven so a new platform is a matrix entry plus manifest mapping, not a workflow rewrite.

### 13.3 Artifact handoff

Each matrix job uploads a temporary CI artifact containing:

- installable packages;
- updater payloads;
- detached updater signatures;
- platform metadata.

The publication job downloads all matrix outputs into one staging directory, validates them, creates manifests, and publishes the final release.

## 14. CI Caching

Caching should accelerate builds without becoming a source of correctness.

### 14.1 pnpm

Use the pnpm setup action with dependency caching keyed by:

- operating system;
- Node.js major version;
- pnpm lockfile hash.

Do not cache `node_modules` directly unless there is a measured reason. The content-addressed pnpm store is more portable.

### 14.2 Rust and Tauri

Cache:

- Cargo registry;
- Cargo Git checkouts;
- target directories partitioned by OS and compilation target.

The key should include `Cargo.lock`, Rust toolchain, Tauri target, and relevant feature flags.

### 14.3 Gradle

Use the official Gradle setup action. It manages Gradle user-home caching and can publish dependency metadata. Include wrapper and lock/config hashes in invalidation.

### 14.4 Swift Package Manager and CocoaPods

Cache resolved Swift packages or CocoaPods artifacts by:

- Xcode version;
- platform;
- package resolution or Pod lock hash.

Do not share DerivedData indiscriminately across Xcode versions.

### 14.5 Cache safety

- Never cache decoded credentials or temporary keychains.
- Never cache generated provisioning profiles.
- Never allow cache restore failure to block a build.
- Let compilation prove cache validity.
- Partition signed and unsigned outputs.
- Record cache-hit rates before adding increasingly complex keys.

## 15. Source and Release Validation

Every platform job should validate source before signing:

- install dependencies from the frozen lockfile;
- verify generated native projects are synchronized;
- run platform source validators;
- verify the stamped version matches the release metadata;
- build the production web application;
- run the Capacitor or Tauri sync/build command;
- inspect the final package metadata before upload.

A validation script must not assume Unix symlink behavior on Windows. Dependency presence checks should understand pnpm's platform-specific layout and verify actual package resolution, not a hard-coded filesystem shape.

## 16. Three Separate Signing Systems

Desktop delivery often uses three unrelated trust systems:

1. **Operating-system signing** proves who produced an executable.
2. **Store signing** satisfies a store's distribution and sandbox requirements.
3. **Updater signing** proves that an update payload was produced by the application publisher.

One does not replace another.

Examples:

- A macOS DMG may be Developer ID signed and notarized but still needs a Tauri updater signature.
- A Mac App Store package uses Apple Distribution identities and provisioning, not Developer ID notarization.
- A Windows installer may carry an Authenticode signature and a separate updater signature.

Keep private keys, rotation procedures, and validation steps distinct.

## 17. Tauri Desktop Builds

The normal Tauri configuration can enable updater artifacts:

```json
{
  "bundle": {
    "createUpdaterArtifacts": true
  },
  "plugins": {
    "updater": {
      "endpoints": ["https://downloads.example.invalid/desktop/latest.json"],
      "pubkey": "PUBLIC_UPDATER_KEY"
    }
  }
}
```

CI supplies the private updater key and password only to the build:

- `TAURI_SIGNING_PRIVATE_KEY`;
- `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.

The public key is compiled into the client and may be committed. The private key must remain in Infisical.

### 17.1 macOS universal

Build both Apple Silicon and Intel slices, then produce a universal bundle. Validate the final app with:

```bash
lipo -info path/to/binary
codesign --verify --deep --strict --verbose=2 path/to/Application.app
spctl --assess --type execute --verbose=4 path/to/Application.app
```

### 17.2 Windows x64

Build the installer and updater payload for the selected Windows target. Recommended production hardening:

- Authenticode-sign executables and installers with an organization certificate or managed signing service;
- timestamp signatures;
- verify with `signtool verify`;
- independently verify the Tauri updater signature.

If Authenticode is deferred, document that Windows reputation warnings are expected. Updater signing alone does not establish Windows publisher reputation.

### 17.3 Tauri configuration overlays

Use small CI-only overlay files rather than editing the normal configuration in place:

```text
tauri.conf.json
tauri.macos-app-store.conf.json
tauri.ci.conf.json
```

Merge overlays at build time. Store builds can disable the external updater while direct builds keep it enabled.

## 18. Direct macOS Distribution and Notarization

Direct downloads use a **Developer ID Application** certificate. They do not use a Mac App Store application identity.

### 18.1 Import the signing identity

1. Decode the PKCS#12 certificate.
2. Create a temporary keychain with a random password.
3. Import the certificate.
4. Configure key partition access for codesign.
5. Identify the exact Developer ID identity by certificate metadata.
6. Build and sign the app and DMG.

Validate before notarization:

```bash
codesign --verify --deep --strict --verbose=2 Application.app
codesign -dv --verbose=4 Application.app
spctl --assess --type execute --verbose=4 Application.app
```

### 18.2 Submit for notarization

App Store Connect API credentials can authenticate `notarytool`:

```bash
xcrun notarytool submit Application.dmg --key /tmp/AuthKey_KEYID.p8 --key-id "$KEY_ID" --issuer "$ISSUER_ID" --wait
```

On rejection, fetch and preserve the notarization log as a non-secret CI artifact. The log identifies unsigned nested code, entitlement errors, invalid hardened runtime settings, and package problems.

### 18.3 Staple and assess

After acceptance:

```bash
xcrun stapler staple Application.dmg
xcrun stapler validate Application.dmg
spctl --assess --type open --context context:primary-signature --verbose=4 Application.dmg
```

Publish only the stapled artifact. Notarization approval without stapling may still require a network check on first launch.

### 18.4 Hardened runtime

Direct distribution normally enables the hardened runtime and uses only necessary entitlements. Review every entitlement; do not copy a store entitlement file into direct distribution blindly.

## 19. Mac App Store and TestFlight

The Mac App Store path is separate from direct DMG distribution.

Required material generally includes:

- Apple Distribution or legacy third-party Mac application certificate;
- Mac installer distribution certificate;
- matching certificate passwords;
- a Mac App Store provisioning profile;
- App Store Connect API issuer ID, key ID, and private P8 key;
- bundle identifier and application record.

### 19.1 Provisioning profile integrity

A valid profile is signed by Apple and must match:

- bundle identifier;
- team;
- distribution type;
- certificate;
- enabled capabilities;
- current validity dates.

Do not synthesize a mobileprovision file or alter its CMS envelope. A profile whose signature was modified will be rejected even if its plist contents appear correct.

Prefer generating or downloading a fresh profile through the App Store Connect API during CI:

1. find the bundle ID resource;
2. identify the imported certificate by serial number;
3. create or locate a Mac App Store profile;
4. download the profile content;
5. validate its CMS signature;
6. inspect its entitlements and expiration;
7. embed it as `Contents/embedded.provisionprofile`.

### 19.2 Store-specific bundle

The store build should:

- disable external self-update behavior;
- enable the app sandbox;
- use store-safe entitlements;
- embed the provisioning profile;
- sign nested frameworks and the app;
- use the stamped marketing version and bundle version.

### 19.3 Package and upload

Create a signed installer package:

```bash
productbuild --component Application.app /Applications --sign "$INSTALLER_IDENTITY" Application.pkg
```

Then validate and upload:

```bash
xcrun altool --validate-app --file Application.pkg --type macos --apiKey "$KEY_ID" --apiIssuer "$ISSUER_ID"
xcrun altool --upload-app --file Application.pkg --type macos --apiKey "$KEY_ID" --apiIssuer "$ISSUER_ID"
```

The direct DMG may be built in the same macOS job, but it must use its own identity, entitlements, and notarization sequence.

## 20. iOS TestFlight

Required material:

- App Store Connect issuer ID;
- App Store Connect key ID;
- App Store Connect P8 private key;
- Apple team ID;
- bundle identifier;
- an App Store application record;
- signing configuration, either automatic through the API key or explicitly supplied certificates/profiles.

### 20.1 Prepare the API key

Write the P8 key to the tool's expected private-key directory:

```text
~/.appstoreconnect/private_keys/AuthKey_KEYID.p8
```

Set mode `0600` and validate the header and key ID before invoking Xcode.

### 20.2 Build sequence

1. Build production web assets.
2. Run Capacitor synchronization.
3. Validate the Xcode project and required permission descriptions.
4. Archive the application with the release scheme.
5. Export an IPA for App Store distribution.
6. Preserve the release command's version and build number.
7. Upload debug symbols where relevant.
8. Validate and upload the IPA.

Use export options that do not silently rewrite the stamped build number. Verify the IPA's `CFBundleShortVersionString` and `CFBundleVersion` before upload.

### 20.3 Permission descriptions

Every linked capability that may request protected data needs a clear usage string, even if access occurs through a plugin. Audit for:

- camera;
- microphone;
- photo library read and add;
- location when in use or always, as applicable;
- speech recognition;
- contacts;
- calendars;
- Bluetooth;
- local network;
- Face ID;
- motion;
- notifications where plist declarations are relevant.

Only add descriptions for capabilities the app actually exposes. Apple reviews misleading declarations as well as missing ones.

### 20.4 Processing and notes

An upload-success response means delivery completed, not that the build is visible. App Store processing may take time.

A follow-up job can:

1. poll App Store Connect for the uploaded build number;
2. wait until processing state is `VALID`;
3. fail on `INVALID`;
4. attach beta release notes;
5. optionally assign an internal testing group.

## 21. Android Beta Distribution

Required material:

- base64 Android keystore;
- keystore password;
- key alias;
- key password;
- Google Play service-account JSON;
- application package name;
- an existing application and track in Play Console.

### 21.1 Signing

Decode the keystore to a temporary path and verify it before Gradle runs:

```bash
keytool -list -keystore "$KEYSTORE_PATH" -alias "$KEY_ALIAS" -storepass "$KEYSTORE_PASSWORD"
```

Pass signing values through Gradle properties or environment variables, not committed `gradle.properties` files.

### 21.2 Build

1. Build production web assets.
2. Run Capacitor synchronization.
3. Validate Android configuration.
4. Build a signed Android App Bundle.
5. Inspect package name, version name, version code, signature, and supported architectures.
6. Upload to the chosen beta track.

### 21.3 Store service account

Before calling an upload action, parse the service-account JSON and require:

- `client_email`;
- `private_key`;
- `token_uri`.

This produces a useful configuration error instead of a vague JSON parse or authentication failure.

### 21.4 Review state

Google Play's API behavior depends on account state. Some applications allow a completed edit to be sent for review automatically. Others return an error requiring `changesNotSentForReview=true` and a manual console submission.

Make this a deliberate release policy:

- try automatic review for mature accounts;
- use draft/manual review when the account or track requires it;
- surface the outcome in the release summary;
- do not pretend an uploaded draft is publicly available.

## 22. Beta Release Notes

Keep a deterministic fallback such as:

```text
Bug fixes and performance improvements.
```

Platform-specific release-note files can be generated under:

```text
distribution/
├── app-store/
│   └── en-US.txt
└── google-play/
    └── whatsnew/
        └── whatsnew-en-US
```

Store metadata updates should not block binary compilation. Apply them after a successful upload or as a small dependent job.

## 23. Artifact Assembly

The desktop publication job receives outputs from every successful matrix build and constructs a release directory:

```text
release-artifacts/
├── macos/
│   ├── Application_VERSION_universal.dmg
│   ├── Application.app.tar.gz
│   └── Application.app.tar.gz.sig
├── windows/
│   ├── Application_VERSION_x64-setup.exe
│   ├── Application_VERSION_x64.nsis.zip
│   └── Application_VERSION_x64.nsis.zip.sig
├── downloads.json
└── latest.json
```

Before publication:

1. Reject duplicate filenames with different contents.
2. Require every configured platform package.
3. Require a detached updater signature for every updater payload.
4. Calculate SHA-256 and byte size from the final files.
5. Verify the version embedded in package names and metadata.
6. Verify expected download and updater-target counts.
7. Generate manifests deterministically.

Do not silently publish a partial release because one matrix artifact was absent.

## 24. Download Manifest

`downloads.json` is a product-facing catalog for download pages and diagnostics:

```json
{
  "version": "3.7.1842",
  "publishedAt": "2030-01-02T03:04:05.000Z",
  "downloads": [
    {
      "os": "macos",
      "architecture": "universal",
      "format": "dmg",
      "name": "Application_3.7.1842_universal.dmg",
      "url": "https://downloads.example.invalid/desktop/3.7.1842/Application_3.7.1842_universal.dmg",
      "size": 12345678,
      "sha256": "HEX_DIGEST"
    }
  ]
}
```

Consumers should select by structured `os`, `architecture`, and `format`, not by parsing filenames.

## 25. Tauri Updater Manifest

`latest.json` follows the updater client's expected schema:

```json
{
  "version": "3.7.1842",
  "notes": "Bug fixes and performance improvements.",
  "pub_date": "2030-01-02T03:04:05.000Z",
  "platforms": {
    "darwin-aarch64": {
      "url": "https://downloads.example.invalid/desktop/3.7.1842/Application.app.tar.gz",
      "signature": "BASE64_SIGNATURE"
    },
    "darwin-x86_64": {
      "url": "https://downloads.example.invalid/desktop/3.7.1842/Application.app.tar.gz",
      "signature": "BASE64_SIGNATURE"
    },
    "windows-x86_64": {
      "url": "https://downloads.example.invalid/desktop/3.7.1842/Application.nsis.zip",
      "signature": "BASE64_SIGNATURE"
    }
  }
}
```

A universal macOS updater payload may intentionally map to both Darwin architectures. This is a manifest mapping, not two copies of the file.

Do not include an entry unless the payload and signature exist, the signature is non-empty, the URL uses the immutable version path, and the target name is supported by released clients.

## 26. Atomic Publication

Use an S3-compatible object store or equivalent artifact origin. Publish in this order:

1. Immutable versioned binaries.
2. Detached signatures.
3. Optional checksums or metadata.
4. `downloads.json`.
5. `latest.json` last.

The updater must never discover a manifest whose payload is not yet available.

### 26.1 Object keys

```text
desktop/releases/3.7.1842/...
desktop/releases/downloads.json
desktop/releases/latest.json
```

Versioned paths are immutable. Mutable manifests are pointers.

### 26.2 Cache controls

| Object | Cache policy |
|---|---|
| Versioned binaries and signatures | public, immutable, approximately one year |
| `downloads.json` | public, short cache such as 60 seconds |
| `latest.json` | public, short cache such as 60 seconds |

If a CDN fronts private-by-default object storage, explicitly set public-read behavior or the platform equivalent when uploading public release objects. Confirm with an unauthenticated `HEAD` and `GET`.

### 26.3 Publication verification

After uploading:

- fetch manifests through the public CDN hostname;
- fetch or head every manifest URL;
- compare content length;
- optionally re-hash a sample or every file;
- verify mutable manifests contain only the current release;
- record public URLs in the workflow summary.

## 27. Updater Trust and Key Rotation

The updater client trusts the public key compiled into the application. Key rotation cannot happen by merely replacing the private key in CI.

A safe rotation:

1. Release version A signed by the old key, with a client that trusts both keys if supported.
2. Confirm most active clients moved to version A.
3. Release version B signed by the new key.
4. Later remove old-key trust.

If the updater framework supports only one key, use an old-key-signed bridge release containing the new public key. Keep an offline backup of the updater private key; losing it can strand installed clients.

Do not reuse an operating-system signing key as an updater key.

## 28. Runtime and Web Deployment

The release branch should be the sole production source. Disable automatic production deployment from `main`.

Two valid patterns are:

### 28.1 Branch-triggered deployment

The runtime platform watches `release`. The promotion push triggers deployment. Secret synchronization and source push must be ordered carefully.

### 28.2 Explicit deployment

The promotion command:

1. renders a private runtime specification;
2. pushes `release`;
3. applies the specification through the platform API;
4. records the deployment identifier.

This offers tighter control and permits deploy-on-push to remain disabled.

In either case:

- health checks must verify the release version;
- database migrations should be forward-compatible;
- destructive migrations require a separate reviewed procedure;
- rollback means redeploying a known release commit, not casually rewriting branch history.

## 29. Generic Secret Inventory

Names below are examples; consistency matters more than exact spelling.

### 29.1 Release operator and runtime

| Secret | Tags | Purpose |
|---|---|---|
| `GITHUB_REPOSITORY` | `cli` | CI secret destination |
| `RUNTIME_PLATFORM_TOKEN` | `cli` | Apply deployment spec |
| `OBJECT_STORAGE_ACCESS_KEY` | `runtime`, `ci` | Runtime assets or release artifacts |
| `OBJECT_STORAGE_SECRET_KEY` | `runtime`, `ci` | Runtime assets or release artifacts |
| `OBJECT_STORAGE_ENDPOINT` | `runtime`, `ci` | S3-compatible endpoint |
| `OBJECT_STORAGE_BUCKET` | `runtime`, `ci` | Bucket name |
| `PUBLIC_DOWNLOAD_BASE_URL` | `runtime`, `ci` | Manifest URL construction |

Use separate object-storage credentials for runtime assets and public release publication when feasible.

### 29.2 Desktop

| Secret | Tags | Purpose |
|---|---|---|
| `TAURI_SIGNING_PRIVATE_KEY` | `ci`, `desktop` | Update payload signing |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | `ci`, `desktop` | Update key password |
| `APPLE_DEVELOPER_ID_APPLICATION_CERTIFICATE` | `ci`, `desktop` | Base64 P12 for direct macOS |
| `APPLE_DEVELOPER_ID_APPLICATION_CERTIFICATE_PASSWORD` | `ci`, `desktop` | P12 password |
| `WINDOWS_SIGNING_CERTIFICATE` | `ci`, `desktop` | Optional Authenticode material |
| `WINDOWS_SIGNING_CERTIFICATE_PASSWORD` | `ci`, `desktop` | Optional certificate password |

### 29.3 Apple stores and notarization

| Secret | Tags | Purpose |
|---|---|---|
| `APPSTORE_CONNECT_ISSUER_ID` | `ci`, `mobile`, `desktop` | API authentication |
| `APPSTORE_CONNECT_KEY_ID` | `ci`, `mobile`, `desktop` | API key identity |
| `APPSTORE_CONNECT_KEY` | `ci`, `mobile`, `desktop` | P8 private key |
| `APPLE_TEAM_ID` | `ci`, `mobile`, `desktop` | Signing team |
| `APPLE_MAC_APP_CERTIFICATE` | `ci`, `desktop` | Base64 App Store P12 |
| `APPLE_MAC_APP_CERTIFICATE_PASSWORD` | `ci`, `desktop` | P12 password |
| `APPLE_MAC_INSTALLER_CERTIFICATE` | `ci`, `desktop` | Base64 installer P12 |
| `APPLE_MAC_INSTALLER_CERTIFICATE_PASSWORD` | `ci`, `desktop` | P12 password |
| `APPLE_MAC_PROVISIONING_PROFILE` | `ci`, `desktop` | Optional profile fallback |

### 29.4 Google Play

| Secret | Tags | Purpose |
|---|---|---|
| `PLAY_KEYSTORE` | `ci`, `mobile` | Base64 Android keystore |
| `PLAY_KEYSTORE_PASSWORD` | `ci`, `mobile` | Keystore password |
| `PLAY_KEY_ALIAS` | `ci`, `mobile` | Signing alias |
| `PLAY_KEY_PASSWORD` | `ci`, `mobile` | Key password |
| `GOOGLE_PLAY_SERVICE_ACCOUNT_CREDENTIALS` | `ci`, `mobile` | Store publishing JSON |

## 30. CI Workflow Skeleton

This is intentionally abbreviated. Platform scripts should live in the repository rather than as hundreds of lines of shell embedded in YAML.

```yaml
name: Release

on:
  push:
    branches: [release]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  group: release-${{ github.ref }}
  cancel-in-progress: false

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm release:validate

  desktop:
    needs: validate
    strategy:
      fail-fast: false
      matrix:
        include:
          - name: macos-universal
            os: macos-latest
          - name: windows-x64
            os: windows-latest
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm desktop:build:${{ matrix.name }}
      - uses: actions/upload-artifact@v4
        with:
          name: desktop-${{ matrix.name }}
          path: out/desktop

  publish-desktop:
    needs: desktop
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          pattern: desktop-*
          merge-multiple: true
      - run: pnpm release:manifests
      - run: pnpm release:publish-desktop

  android:
    needs: validate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm mobile:android:beta

  ios:
    needs: validate
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - run: pnpm mobile:ios:beta
```

Pin action versions to trusted major or commit references according to the project's supply-chain policy.

## 31. Release Validation Suite

Release engineering deserves tests like application code.

### 31.1 Promotion tests

Use temporary Git repositories to test:

- clean main promotion;
- dirty checkout rejection;
- non-fast-forward rejection;
- unknown release-only commit rejection;
- allowed prior stamping commit;
- merge conflict cleanup;
- dry-run behavior;
- final worktree cleanup.

### 31.2 Version tests

Fixture every native version file and assert:

- all rendered versions agree;
- build number is monotonic;
- Android version code is a valid integer;
- Apple bundle versions are valid;
- Cargo lock updates only the intended package;
- development generation does not dirty tracked files.

### 31.3 Secret-routing tests

Run with fake Infisical and GitHub executables:

- values containing newlines survive;
- shell metacharacters are not executed;
- duplicate or invalid keys fail;
- missing required values fail;
- logs do not contain values;
- the destination receives exact bytes.

### 31.4 Workflow topology tests

Parse the workflow and assert:

- `release` is the only automatic branch trigger;
- concurrency cancellation is disabled;
- supported desktop targets are present;
- intentionally disabled targets are absent;
- caches are configured;
- signing jobs request only needed secrets;
- manifest publication depends on every desktop build;
- mobile jobs run in parallel.

### 31.5 Manifest tests

Fixture platform artifacts and assert:

- expected target and installer counts;
- required signatures;
- deterministic ordering;
- correct universal-target mapping;
- correct SHA-256 and byte size;
- immutable URLs;
- rejection of conflicting filenames;
- rejection of partial releases.

### 31.6 Signing tests

In protected release CI, run:

- `codesign` and `spctl`;
- `notarytool` and stapler validation;
- provisioning profile CMS and entitlement checks;
- `keytool` and Android bundle inspection;
- Windows `signtool` when configured;
- updater signature verification.

## 32. Failure and Retry Behavior

### 32.1 Build failure

No artifact manifest is published. Healthy store uploads may remain uploaded; the summary should state which platforms succeeded.

### 32.2 Store upload succeeds but processing fails

Record the delivery/build identifier. Re-running should detect an existing build where the store API permits and avoid confusing duplicate uploads.

### 32.3 Artifact upload fails before manifests

Re-run safely. Versioned objects should be byte-identical; compare existing object size or hash before accepting them.

### 32.4 Manifest upload fails

Re-run only the publisher after confirming all immutable objects. Since manifests are last, clients still see the previous complete release.

### 32.5 Runtime deployment fails

Do not rewrite `release`. Fix configuration on `main` or correct external state, then explicitly retry deployment or make a new promotion according to policy.

### 32.6 Secret rotation during a run

A workflow should use one captured secret snapshot. Mid-run rotation applies to the next run. Avoid separately fetching related certificate and password values at widely separated times.

## 33. Security Hardening

- Protect `main` and `release`.
- Require environment approval for production if the team needs a human release boundary.
- Prefer OIDC and short-lived tokens.
- Restrict Infisical machine identities by repository, branch, path, environment, and tags.
- Use separate storage keys for runtime and release publication.
- Store P12, provisioning, keystore, P8, and service-account material only as secrets.
- Mask values before diagnostic output.
- Disable shell tracing around secret steps.
- Avoid third-party Actions that receive broad credentials unless reviewed and pinned.
- Generate temporary keychain passwords per run.
- Delete keychains and decoded files in unconditional cleanup.
- Never upload signing directories as diagnostic artifacts.
- Secret-scan source, Git history, workflow logs, documentation, and samples.
- Treat updater private-key loss as a release-continuity incident.

## 34. Bootstrap Checklist

### Repository

- [ ] Create protected `main` and `release` branches.
- [ ] Add `pnpm release` and `pnpm release:dry-run`.
- [ ] Add deterministic version synchronization.
- [ ] Add a secret-free deployment template.
- [ ] Add the release workflow and platform scripts.
- [ ] Add manifest generator and fixtures.

### Infisical

- [ ] Create development and production environments.
- [ ] Define consumer tags.
- [ ] Add local release-operator access.
- [ ] Add a restricted CI machine identity.
- [ ] Import binary credentials as base64.
- [ ] Verify no production credential remains in repository files.

### Apple

- [ ] Create bundle IDs and store records.
- [ ] Create an App Store Connect API key.
- [ ] Configure iOS distribution.
- [ ] Configure Mac App Store application and installer identities.
- [ ] Configure Mac App Store profile and capabilities.
- [ ] Configure Developer ID for direct distribution.
- [ ] Test notarization and stapling.

### Google Play

- [ ] Register the package and upload the first bundle manually if required.
- [ ] Configure app signing.
- [ ] Create a service account with application-level permissions.
- [ ] Configure a beta track.
- [ ] Verify automatic-versus-manual review behavior.

### Desktop updater

- [ ] Generate the updater signing keypair.
- [ ] Commit only the public key.
- [ ] Store and back up the private key securely.
- [ ] Configure a public HTTPS endpoint.
- [ ] Test upgrading from an older installed build.

### Artifact storage

- [ ] Create the bucket or container.
- [ ] Configure publisher credentials.
- [ ] Configure the public CDN origin.
- [ ] Set CORS if download clients require it.
- [ ] Verify unauthenticated access to manifests and binaries.
- [ ] Keep supported update payloads out of premature lifecycle deletion.

## 35. Common Anti-Patterns

### Releasing from `main` on every push

This turns normal development into production deployment and creates unnecessary cost. Promote deliberately to `release`.

### Committing version bumps in every feature PR

This creates merge conflicts with no product value. Stamp during promotion.

### One certificate for every Apple path

Developer ID, Mac App Store application, Mac installer, and iOS distribution are different identities and profiles.

### Treating successful upload as release availability

Stores process binaries asynchronously. Poll processing state and report it accurately.

### Publishing `latest.json` first

Clients may request artifacts that do not exist. Immutable payloads always go first.

### Passing secrets on command lines

Process listings, shell history, and logs may expose them. Use stdin, environment injection, or protected files.

### Copying Infisical values manually

Manual copies drift. Keep Infisical authoritative and automate routing.

### Using updater signatures as operating-system signing

Updater verification protects the update channel. It does not satisfy Gatekeeper, SmartScreen, or app stores.

### Mutating a provisioning profile

Apple provisioning profiles are signed documents. Any mutation invalidates them.

## 36. Definition of a Healthy Release

A release is complete only when:

- the promoted source commit is identifiable;
- every platform reports the same display version and intended build number;
- runtime health reports the release commit;
- direct desktop packages are operating-system signed where supported;
- macOS direct packages are notarized and stapled;
- updater payload signatures are present;
- Apple store uploads have reached a valid processing state;
- Android state is accurately reported as submitted or draft;
- immutable artifacts are publicly reachable;
- `downloads.json` references valid packages and hashes;
- `latest.json` references valid signed updater payloads;
- no secret appears in logs or committed files;
- retry instructions and partial-platform outcomes are recorded.

The release summary should list:

- source and release commit;
- version and build;
- runtime deployment identifier and health;
- platform job results;
- store delivery or build identifiers;
- public download and updater URLs;
- artifacts intentionally skipped;
- failures requiring action.

This architecture keeps routine development fast while making release work explicit, traceable, recoverable, and portable across hosting and distribution providers.
