# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**白い熊 防具** — a personal fork of [Aegis Authenticator](https://github.com/beemdevelopment/Aegis), a
free, secure, open-source 2FA (TOTP/HOTP) app for Android. Written in Java (with some Kotlin tooling),
targeting Android API 23–36.

This repository (`ShiroiKuma0/shiroikuma-hogu`) is a fork. We track upstream (`beemdevelopment/Aegis`)
and layer a small set of customizations on top of it: an identity rebrand (applicationId + FileProvider
authority + app label + signing + APK naming), so that 白い熊’s own signed build installs
**side-by-side** with the official Aegis, plus the 白い熊 防具 UI page (per-element fonts and colours),
app-wide black-yellow theming, our launcher icon, category Export/Import and the 保存復元 automation
contract (v2).

**Sync, commit and release are the global skills “up”, “c” and “p”**, with this repository’s sheet
`~/.claude/skills/up/repos/shiroikuma-hogu.md` (remotes, tracking, version, build, delivery,
changelog, what must survive a sync). Our changelog is `CHANGELOG-shiroikuma.md`.

## Fork Workflow — READ THIS FIRST

This is the most important section. The whole point of this repo is to maintain a small set of
customizations on top of upstream and rebuild as upstream releases new versions.

### Git remotes & branches

- `origin` → `git@github.com:ShiroiKuma0/shiroikuma-hogu` — our fork (push here).
- `upstream` → `https://github.com/beemdevelopment/Aegis.git` — the original (read-only, for rebasing).
- **`master`** mirrors upstream: it is set to the upstream release tag we are based on. **We do not develop on it.**
- **`custom`** is our development branch. **All our work lives here.** This is the default working branch.

### Our customizations (what makes this a fork)

| What | Value | Where |
| --- | --- | --- |
| Installed app ID | `shiroikuma.hogu` | `gradle.properties` → `APP_ID` (→ `applicationId`) |
| Code namespace (unchanged from upstream) | `com.beemdevelopment.aegis` | `gradle.properties` → `APP_NAMESPACE` (→ `namespace`) |
| App label | `白い熊 防具` | `android:label` in `AndroidManifest.xml`, the `title` manifestPlaceholder in `app/build.gradle`, and `app_name` / `app_name_full` in `values/strings.xml` |
| FileProvider authority | `shiroikuma.hogu.fileprovider` (derived from `APP_ID`) | `fileProviderAuthority` in `app/build.gradle` |
| Signing | own keystore via `keystore.properties` (gitignored) → `~/.android-keystores/shiroikuma-hogu.jks` (alias `hogu`) | `app/build.gradle` `signingConfigs` (upstream ships none) |

The app ID is deliberately changed so this fork installs **alongside** the official Aegis without
conflict. The namespace is intentionally kept as `com.beemdevelopment.aegis` so `R` / `BuildConfig` and
every source package remain unchanged — only the installed package id differs.

**Why the FileProvider authority matters:** Android refuses to install a second app that declares a
content authority already owned by an installed app. So a side-by-side rebrand must change the
FileProvider authority too — ours derives from `APP_ID` (`shiroikuma.hogu.fileprovider`), kept consistent
in the manifest (`${fileProviderAuthority}` placeholder) and in code (`BuildConfig.FILE_PROVIDER_AUTHORITY`).

### Versioning & APK naming

- `VERSION_NAME` / `VERSION_CODE` in `gradle.properties` are **upstream's**, set from the release tag.
- `BUILD_NUMBER` is **our** build counter (the NEXT build's), a raw integer in `gradle.properties`;
  `buildRelease` raises it. It restarts at `0` (`+000`) on every new upstream version.
- **The counter is ALWAYS zero-padded to three digits in the version string** (`+018`, never `+18`),
  so names sort in build order.
- Fork `versionName` = `"<VERSION_NAME>+<NNN>"`; output APK =
  `~/tmp/shiroikuma-hogu_<VERSION_NAME>+<NNN>_arm64-v8a.apk`.
- Fork `versionCode` = `FORK_VERSION_CODE` in `gradle.properties` — a plain number of our own (the NEXT
  build's), raised by one with every build, never reset and not computed from anything.
- **Tags already published stay as they are.** `3.4.2+13`, `3.4.2+14` and `3.4.2+17` predate the
  padding and are never renamed or retagged.

The `_arm64-v8a` suffix just names the deploy target — the APK has no native libs and is effectively
universal.

### Building

Requires **JDK 17+** and the **Android SDK**. On this machine the default `java` is JDK 11, so builds
must run with JDK 21:

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew buildRelease
```

(`sdk.dir` lives in the gitignored `local.properties` → `/home/shiroikuma/android-sdk`.)

`buildRelease` (defined in `app/build.gradle`):
1. builds `assembleRelease` (signed, via `keystore.properties`),
2. copies the APK to `~/tmp/shiroikuma-hogu_<version>_arm64-v8a.apk` — and fails rather than overwrite one,
3. **raises `BUILD_NUMBER` and `FORK_VERSION_CODE`** in `gradle.properties` for the next build.

Unlike the Fossify sibling forks, this fork has **no** patched-Commons / `mavenLocal` prerequisite — it
builds straight from public Maven + jitpack, so there is nothing to pre-publish.

## Build Commands

```bash
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew buildRelease     # Our fork build: release → ~/tmp + raise BUILD_NUMBER / FORK_VERSION_CODE (use this)
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew assembleRelease  # Build the signed release APK only
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew assembleDebug    # Debug APK (app id gets a .debug suffix, separate FileProvider authority)
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew test             # JVM unit tests (Robolectric)
JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ./gradlew lint             # Android lint (abortOnError true)
```

There are no product flavors — just `debug` and `release` build types.

## Architecture

Single Gradle module `:app`, package root `com.beemdevelopment.aegis` (unchanged namespace).

- **Entry point:** `AegisApplication` (Hilt `@HiltAndroidApp`); UI lives under `ui/` — `MainActivity`
  (the vault list / authenticator screen), plus `AuthActivity`, `IntroActivity`, `ScannerActivity`,
  `EditEntryActivity`, `PreferencesActivity`, `GroupManagerActivity`, `AssignIconsActivity`,
  `AboutActivity`, etc.
- **Vault model:** `vault/` — `Vault`, `VaultEntry`, `VaultFile`, `VaultBackupManager`,
  `VaultFileCredentials`. The vault is the encrypted store of 2FA entries.
- **OTP:** `otp/` — `TotpInfo` / `HotpInfo` / `SteamInfo` / `MotpInfo` / `YandexInfo` (+ `GoogleAuthInfo`
  for `otpauth://` parsing) implement the code-generation algorithms.
- **Crypto & persistence:** `crypto/` (key derivation, BouncyCastle-backed encryption), `database/`
  (Room, schemas under `app/schemas`), `encoding/`.
- **Cross-cutting:** `Preferences.java` wraps SharedPreferences; `helpers/`, `util/`, `icons/` (icon
  packs), `importers/` (import from other authenticator apps), `services/` (quick-settings tiles),
  `receivers/` (boot / vault-lock). DI is Dagger **Hilt** (`AegisModule`).
- **Backup:** `AegisBackupAgent` + `xml/backup_rules*`. Protobuf (`protobuf-javalite`) is used for some
  serialized structures (generated at build time).

## Key Configuration Files

- `gradle.properties` — fork app id/namespace (`APP_ID` / `APP_NAMESPACE`), `VERSION_NAME` /
  `VERSION_CODE` (upstream's), `BUILD_NUMBER`, `FORK_VERSION_CODE`.
- `app/build.gradle` — Android config, fork version logic, FileProvider authority, signing config, and
  the `buildRelease` task. **This is where most of our customizations live.**
- `keystore.properties` — signing config (gitignored; points to `~/.android-keystores/shiroikuma-hogu.jks`).
- `local.properties` — `sdk.dir` (gitignored).

## Conventions

- Match upstream Aegis's Java style (4-space indent, existing patterns) — keep our diff a small, legible
  layer so it rebases cleanly onto new releases.
- Prefer adding NEW files / minimal edits over rewriting upstream files, to reduce rebase conflicts.
- Lint runs with `abortOnError true` and `checkDependencies true`; don't introduce new lint errors.
