# Changelog

All notable changes this fork makes on top of stock
[Aegis Authenticator](https://github.com/beemdevelopment/Aegis).

Fork versions are `<upstream version>+<NNN>` (the build counter, zero-padded, restarting at `+000`
on every new upstream version). Up to `3.4.3+001` the fork `versionCode` was
`<upstream versionCode> * 10000 + <fork build>`; from `3.4.3+002` it is a plain number of its own,
one higher with every build.

## Unreleased

### 白い熊 防具

- The version code is a plain number of the fork's own — `FORK_VERSION_CODE` in
  `gradle.properties`, starting at `820002` and raised by one with every build — instead of being
  computed from upstream's code and the build counter.
- The build counter restarts at `+000` (not `+001`) on every new upstream version.
- `buildRelease` refuses to overwrite an APK already in `~/tmp` instead of replacing it.
- This changelog is now `CHANGELOG-shiroikuma.md`.

### Upstream Aegis

- Nothing new: the base is still `v3.4.3`.

## 3.4.3+001 — 2026-09-13

Base: Aegis `3.4.3` (versionCode 82) → fork versionCode `820001`. The first build on the new
upstream line; every fork customisation was replayed onto it unchanged. No new features — this
release is the upstream bump plus what the bump forced.

### Rebased onto Aegis 3.4.3

- All 18 fork commits replayed onto upstream's `v3.4.3` (2026-09-06). One conflict, in
  `app/build.gradle`, where upstream's `versionCode`/`versionName` lines meet the fork's
  `forkVersionCode`/`forkVersionName` — resolved by keeping the fork's and taking upstream's new
  `targetSdkVersion 36`.
- Inherits upstream's changes: **compileSdk / targetSdk 36**, Material Components **1.14.0**,
  Robolectric 4.16.1, Gradle 8.14.5, and the Proton Authenticator encrypted-backup importer.
- Fork `versionCode` starts a new line at `820001`, above every `3.4.2` build, so sideloaded
  upgrades stay monotonic.

### Fixed: Material 1.14 dropped `R.attr.colorPrimary`

- Material Components 1.14.0 no longer exports `colorPrimary` from its own `R` — the attribute was
  always AppCompat's, and Material stopped re-declaring it. The three fork sites that read it
  (`HoguUiActivity`, `HoguExportImportDialog`) now read `androidx.appcompat.R.attr.colorPrimary`,
  matching how upstream already reads `colorError`. Same theme attribute, same resolved colour.

### Build counter zero-padded to three digits

- `versionName` and the APK filename now carry `+001`, never `+1` — the family-wide rule. Unpadded
  names sort `+100` before `+18`, which makes the wrong APK look newest and propagates into release
  tags, since the tag is taken verbatim from the filename. `gradle.properties` keeps the raw
  integer; padding is applied only where the string is composed.
- Tags already published (`3.4.2+13`, `+14`, `+17`) are never renamed; padded tags sort before
  them for a while.

## 3.4.2+17 — 2026-09-04

Base: Aegis `3.4.2` (versionCode 81) → fork versionCode `810017`. **保存復元 contract v2**: the
gate turns around, a second door is added for backing this app up *with its data*, and a
clean-phone restore that would have silently destroyed the vault is fixed.

### The gate ships open, and the token becomes opt-in

- **`automation_enabled` now defaults to `true`** and a new **`automation_require_token` defaults
  to `false`**. A pasted secret cannot survive the wipe this feature exists to recover from, so an
  app that only answers once the phone is already configured is no use for configuring the phone.
- **A token sent to an app that does not require one is IGNORED, never refused.** Tokens outlive
  the settings they were pasted for; refusing one would turn "the switch was turned off" into
  "half the batch mysteriously fails".
- **One function owns the whole gate** — `AutomationAuth.refuse()`, shared by the broadcast
  receiver and the provider, so `automation disabled` and `bad token` cannot drift apart.
- **All three gate writes are `commit()`, not `apply()`.** With the default flipped to `true`, a
  lost `setEnabled(false)` leaves the key absent and the next read returns **ON** — a switch turned
  off would come back on. A lost `regenerateToken` leaves the *old* token valid, so the one action
  whose purpose is revocation would revoke nothing. These flags live in a device-local preferences
  file separate from the app's main store, so a flush of the main store never covered them.
- **UI**: the master switch, 「Use authorization token?」, and the token row **shown only when the
  token is being asked for** — a 48-character secret under an off switch invites pasting it
  somewhere it will do nothing.

### The data door — a provider, a verified caller, and a file descriptor

- **New `ContentProvider` at `shiroikuma.hogu.automation`** (`describe` · `export` · `import` ·
  `cancel`), so 白い熊 応用管理 can back this app up **with its data** and restore it onto a wiped
  phone. It sits alongside the §1 receiver rather than replacing it.
- **The caller is identified three ways, all of which must agree**: an **exact package name**
  (never a prefix — a package name is not a namespace anyone owns, so a sideloaded app may call
  itself `shiroikuma.evil` and pass a prefix test), a **uid cross-check** the kernel answers, and a
  **pinned signing certificate** — the check that matters on a clean phone, where whichever caller
  is not yet installed is a name anyone could take.
- **The payload moves through a `ParcelFileDescriptor` the caller opens**, duplicated before it
  leaves the binder call and closed in a `finally`; never a path and never a URI. A descriptor is a
  capability that expires when it is closed, and the caller's backup directory is renamed out from
  under a writer on commit.
- **`import` exists only here and never gets a broadcast action.** An import overwrites the vault,
  and the export receiver is exported with no permission by design — an import there would let any
  app on the phone wipe any sister app.
- **`describe` answers a header without exporting anything** (`format` · `min_format_readable` ·
  `contains`), so a caller can draw a row before an export exists and refuse an incompatible
  restore before streaming megabytes into it.
- Work runs in a **foreground service** (`specialUse`), with a **20-second heartbeat** so a single
  long step — a font or icon-pack tree that reports nothing while it is written — is not mistaken
  for a dead app. The descriptor has exactly **one owner on every path out** of `onStartCommand`.

### Fixed: a clean-phone restore that silently lost the vault

- Aegis decides whether to run its **first-run wizard** from `pref_intro`, which is device-local
  and deliberately never exported. So *install → import → launch* would have shown the wizard and
  written a **brand-new empty vault over the restored one**, discovered only when the codes were
  next needed.
- Declaring `requires_launch_first` could not have fixed it: the intro is an **interactive**
  wizard, so a launch nobody completes leaves the flag exactly as it was.
- The data-door import now marks the intro done **when, and only when, the archive actually
  carried the vault** — skipping the wizard with no vault to open is the same bug facing the other
  way. It is written with `commit()`, so the caller's force-stop cannot drop it, and that
  synchronous write also flushes every preference the import merged on the way there.

### Manifest

- `provider` (exported, no permission — the caller check is the gate), the foreground `service`,
  and the three `shiroikuma.automation.*` `<meta-data>` entries so a caller can discover this app's
  capability **without waking it**, which matters because a frozen app cannot be asked anything.
- **`<queries>` naming both callers.** Without it a reply broadcast's `setPackage()` fails
  *silently* on Android 11+: the export runs, writes correctly, and is never heard of.
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_SPECIAL_USE`.

## 3.4.2+14 — 2026-07-31

Base: Aegis `3.4.2` (versionCode 81) → fork versionCode `810014`. Two additions to the
保存復元 automation contract, and nothing else moves.

### 保存復元 — per-category default flag

- **`LIST_CATEGORIES` now answers the contract's optional fourth field**: whether an item
  **starts ticked**. Every line is `id<TAB>label<TAB>parent<TAB>on|off`, with an **empty
  third field** on a top-level item so the flag always stays the fourth, positional one.
- `HoguExport.Cat` carries a `defaultSelected` flag (a constructor overload defaulting to
  `true`, so only the exceptions are spelled out). **`vault.usage` is the only `off`** —
  derived counters that rebuild themselves simply by using the app. The vault itself, and
  every other category, stays `on`.
- **An `EXPORT_STATE` with no `items` extra now means that default set** — exactly the
  categories the listing marks `on` — instead of blindly everything.
- **The in-app Export/Import sheet seeds its checkboxes from the same flag**, so the app's
  own panel and a caller's picker open on an identical selection. *Select all* is
  pre-ticked only when the default really is everything.

### 保存復元 — a cancellable export (`CANCEL_EXPORT`)

- **New `<pkg>.action.CANCEL_EXPORT`**, declared on the **same exported receiver** as the
  other two: a stop path hidden on an `exported="false"` component would be unreachable to
  the caller that needs it.
- Extras: `token` (required — the same gate as every other action) and an optional
  `reply_id` (absent = the export running now).
- **Fire-and-forget: never answered**, not with `OK:` and not even with an error — a
  refused or unmatched cancel is only logged locally.
- **Safe to send at any time.** Arriving when nothing is running, after the export already
  finished, or naming a different `reply_id`, it is a **silent no-op** — not an error, not
  a reply, not a crash.
- The running export lives in a **static registry** (a `BroadcastReceiver` instance dies
  with each broadcast, so the flag has to outlive it), and its `AtomicBoolean` is polled
  **before every category and before every file** copied into the archive. The run unwinds
  at a clean entry boundary — never an interrupted thread, never `System.exit`.
- **A cancelled export leaves the backup directory exactly as it found it**: the
  half-written ZIP is deleted in the same `finally` that now also cleans up after **every
  other failure**, so no short archive is ever left behind.
- The original request still receives its **one terminal reply, `ERROR:cancelled`**,
  guarded by the existing `AtomicBoolean` so it can never double-fire with a success — it
  is sent even when nobody is still listening, because it is what proves the run ended
  rather than carrying on unseen.
- No foreground service and no wakelock are involved here: the broadcast is held open with
  `goAsync()` and released in that same `finally`.

## 3.4.2+13 — 2026-07-25

First published release of 白い熊 防具. Base: Aegis `3.4.2` (versionCode 81) →
fork versionCode `810013`. Everything below is what this fork adds to stock.

### Major features

**Category Export / Import — one ZIP for everything the app holds**
- A new Export/Import panel, opened from the first section of the 白い熊 防具 UI page.
  One checklist drives both directions: Export writes the ticked categories, Import
  applies the ticked categories the chosen archive contains.
- **Exactly one ZIP per export**, named `shiroikuma-hogu_<yyyy-MM-dd_HH-mm-ss>.zip` —
  the 白い熊 family naming convention, so every sister app's backups sort and read
  uniformly in one shared directory. No version, no `-export` infix, no decoration.
- The archive holds `manifest.json` (format, version, app, appVersion, createdTs,
  categories) plus one entry per selected category.
- **Categories, split by the app's own settings screens, with sub-options:**
  - `ui` — the 白い熊 防具 UI page's colours and fonts
    - `ui.fonts` — the `.ttf`/`.otf` files imported into the app
  - `settings` — a **catch-all** for every preference no sub-category claims, so a
    preference a future upstream Aegis adds is carried automatically
    - `settings.appearance` — theme, language, view mode, code grouping, account-name
      position, icon visibility, next code, expiration state, sort order
    - `settings.behavior` — copy behaviour, minimize on copy, search behaviour, haptics,
      focus search, group multiselect, entry highlight, pause on focus
    - `settings.security` — auto-lock mask, secure screen, tap-to-reveal (+ its timeout),
      PIN keyboard, password-reminder frequency, panic trigger, time-sync warning
    - `settings.backups` — Android backups, built-in backups, backup location, version
      count, backup reminder, plaintext-backup warning
  - `vault` — the vault itself: entries, groups and icons
    - `vault.usage` — usage counts, last-used timestamps, group filter
  - `iconpacks` — installed icon packs
- **The vault is exported exactly as it sits on disk**, i.e. still encrypted whenever the
  vault is encrypted. The backup is never weaker than the app's own storage.
- Importing the vault **asks for confirmation first** — it replaces every entry on the
  device and the vault password becomes the backup's.
- **Import is merge-per-key and future-proof**: absent entries are skipped, unknown keys
  ignored, and a missing key keeps its current value — so an older app reading a newer
  archive never breaks.
- A **persisted SAF backup directory**, stored in a device-local preferences file that is
  itself never exported. It is queried when the page opens, so the newest backup's
  timestamp shows without a tap.
- Restored font files drop the resolved-typeface cache, so an imported font applies
  without a restart; icon-pack and font entry names are sanitised against path traversal.

**保存復元 — the sister-app state-export automation contract**
- New exported `StateExportReceiver` implementing the 白い熊 fleet backup contract, so
  白い熊 自由作業盤 can back up every sister app in one headless run.
- `<pkg>.action.LIST_CATEGORIES` — token-gated, instant. Replies `OK:` plus one
  `id<TAB>label` line per category, with a third `parent-id` field on sub-options.
- `<pkg>.action.EXPORT_STATE` — runs the same export core headlessly (no Activity, no
  interaction). Extras: `token`, optional `path` (absolute directory override), optional
  `items` (comma list of category ids; absent = everything), optional `progress_action`,
  and the reply trio `reply_action` / `reply_package` / `reply_id`.
- Directory precedence: `path` extra → the configured backup directory →
  `ERROR:no-directory`. Without All-files access the `path` override falls back to the
  configured directory, or replies `ERROR:no-storage-access`.
- Replies as a **fresh broadcast** with `FLAG_INCLUDE_STOPPED_PACKAGES` — never a
  `ResultReceiver`/`PendingIntent`/`Messenger`, never the ordered-broadcast result, both
  of which EMUI severs between third-party apps.
- Success reply: `OK:<absolute path>|<bytes>|<human size>|<n> categories`, with the byte
  count read back from the written file. **Exactly one terminal reply**, guarded by an
  `AtomicBoolean`, so an async success and a synchronous error can never both fire.
- `automation disabled` and `bad token` are reported as **distinct** errors.
- **Progress broadcasts carry real counts, never a percentage** — `区分 3/10 — Vault` —
  with structured `current`/`total` (long) and `unit`, throttled to one per 500 ms and a
  final one always sent at completion.
- `goAsync()` plus a background thread, so a long export never blocks the broadcast.
- Every request is logged locally, since the reply is invisible on this side.

**Automation token infrastructure**
- Master switch (**default off**) and a 24-byte `SecureRandom` token, hex-encoded and
  generated lazily on first read, compared **constant-time** (never `equals` on a secret).
- Both live in a device-local preferences file that **no export category touches**, so the
  token can never travel inside a backup ZIP.
- The token row shows the token abbreviated, copies the full value on tap, and carries a
  *Regenerate* action that warns pasted copies must be updated.
- `MANAGE_EXTERNAL_STORAGE` is declared solely for the automation path override, and is
  never requested until the switch is turned on.

### UI & theming

**The 白い熊 防具 UI page** — a hand-built, sectioned customization screen, reached from a
row at the top of Settings and by long-pressing the main-screen settings cog.
- **Per-element fonts** for the vault list (issuer / account name / OTP code): independent
  family, weight and size, each *unset = inherit* so untouched attributes keep the
  layout's original values. Applied across all four entry-card layouts.
- **Font import** — any `.ttf`/`.otf` brought in through SAF into `filesDir/fonts`, with a
  picker that previews each font **in its own glyphs**.
- **Per-element colours** with an `UNSET = inherit` sentinel and a recently-used list.
- **App-wide chrome theming** driven by the accent and text colours through exact swatch
  presets, so toolbars, backgrounds and sub-screens follow the identity too.
- **App theme picker** (Light / Dark / AMOLED / Follow system / Follow system AMOLED).
- **One-time seed** on first run — AMOLED black with a vivid yellow accent, issuer and
  code — applied in the `Preferences` constructor so the theme is set before the first
  activity renders. A later migration lifted the earlier softer `#FFEB00` to `#FFFF00`.
- **The kxkb settings visual language**: section headings 20sp bold accent with a
  **text-wide** underline (never full-width), thin full-width spacers between sections
  (none above the first), 17sp sub-section headings with a 1.5dp text-wide underline, and
  a 36 / 54 / 72 / 90 dp indent ladder with tight 5dp rows.
- Rows support a second summary line, a right-hand text action and a switch, so one layout
  serves value rows, toggles and the token row.
- The backup-directory row and its message are **red** until a directory is set, and the
  accent colour once it is — mirrored identically inside the Export/Import panel.
- **ArcaneChat-style action row**: round pill buttons, Cancel alone on the left, Import and
  Export grouped on the right.
- **Result dialogs**: black surface, yellow border, yellow text. Acknowledging one closes
  the whole chain — the dialog, the Export/Import panel, and the UI page behind it — on
  *OK* after an export and on both *Later* and *Restart now* after an import. Failures
  stay toasts and deliberately leave the panel open.
- The settings cog was promoted from an overflow item to a visible toolbar icon: tap opens
  Settings, long-press opens the UI page.

**Launcher icon**
- Redrawn: the artistic Aegis "A" as a vivid `#FFFF00` contour on a pure black field, with
  a thicker stroke and the glyph scaled to 55%. Adaptive foreground/background/monochrome
  vectors.

### Fixes

- **Import-from-file crash** introduced by the `app_name` rebrand: the importer pre-select
  matched the literal string "Aegis" from `app_name`, which no longer exists in this fork.
  Now matched by importer type instead.
- **New-issue form** fixed and de-branded to point at this fork rather than upstream.

### Packaging

- **Installed app id `shiroikuma.hogu`**, so this fork installs **side-by-side** with the
  official Aegis. The code namespace stays `com.beemdevelopment.aegis`, so `R`,
  `BuildConfig` and every source package are unchanged and rebases stay clean.
- **FileProvider authority `shiroikuma.hogu.fileprovider`**, derived from the app id —
  required, because Android refuses to install a second app declaring an authority an
  installed app already owns. Kept consistent in the manifest and in code via
  `BuildConfig.FILE_PROVIDER_AUTHORITY`.
- **App label 白い熊 防具** across the manifest, the build's title placeholder and strings.
- **Own release signing config** reading a gitignored `keystore.properties` (upstream ships
  none — CI/F-Droid signs the official build).
- **Fork versioning**: `versionName = "<upstream>+<BUILD_NUMBER>"`,
  `versionCode = <upstream code> * 10000 + BUILD_NUMBER`, with the counter auto-bumped by
  the `buildRelease` task so no build ever reuses a number or overwrites an older APK.
- **APK naming** `shiroikuma-hogu_<VERSION_NAME>+<BUILD_NUMBER>_arm64-v8a.apk`, copied to
  `~/tmp/` by `buildRelease`.

### Repository tooling

- `CLAUDE.md` documenting the fork workflow, the customization table, and the hard rules
  (never auto-install to the phone, never commit or push unprompted).
- Agent skills: `build-apk` (build and auto-deliver), `upstream-new-version` (rebase onto a
  new Aegis release, reset the build counter), `publish-version` (cut this release).
- No Claude/Anthropic attribution anywhere in the history — existing trailers were scrubbed.
