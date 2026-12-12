---
RequestFeedback: true
title: APK size reduction (items 1-3)
---

# APK size reduction — implementation plan

Approved scope: items 1, 2, 3 only. No version bump, no commits, no push,
no local Gradle build (AGENTS.md rule 9 — human/CI builds and verifies).

## 1. Dependency & code trims

- `shazamkit/Shazam.kt`: `HttpClient(CIO)` -> `HttpClient(OkHttp)`. CIO-only
  `engine { requestTimeout = 8000 }` replaced with the engine-agnostic
  `HttpTimeout` plugin (`requestTimeoutMillis = 8_000`), same behavior.
- `jiosaavn/SaavnClient.kt`: both `HttpClient(CIO)` -> `OkHttp`. CIO-only
  `engine { endpoint { ... } }` block dropped; existing `HttpTimeout`
  plugin below it is unchanged (OkHttp defaults are sufficient).
- `lyricsProvider` (`Paxsenix.kt`, `LrcLib.kt`, `BetterLyrics.kt`,
  `Unison.kt`): `CIO` -> `OkHttp` import + client. No engine blocks there.
- `lyricsProvider/KuGou.kt`: `HttpClient {}` (engine picked from classpath)
  -> explicit `HttpClient(OkHttp)`, so it cannot silently break when CIO
  leaves the classpath. Same house style as `YouLyPlus.kt`.
- Remove `implementation(libs.ktor.client.cio)` from `shazamkit`,
  `jiosaavn`, and `lyricsProvider` (verified by grep: these are the only
  modules declaring it; `innertube`, `Motionartwork`, and `artistvideo`
  already use OkHttp explicitly and never declared CIO).
- Remove the now-unused `ktor-client-cio` entry from `gradle/libs.versions.toml`.
- `commons-lang3`: only used for 8-char letter IDs in
  `PlaylistEntity.generatePlaylistId()` and `ArtistEntity.generateArtistId()`.
  Replace `RandomStringUtils.insecure().next(8, true, false)` with an inline
  `letters.random()` alphabet (same A-Z/a-z charset, same `LP`/`LA` prefixes).
  Remove `implementation(libs.apache.lang3)` from `app/build.gradle.kts` and
  the `apache-lang3`/`apacheLang3` entries from `libs.versions.toml`
  (verified: no other usages in the repo).

## 2. Gradle packaging, ABI filters & R8 rules

- `app/build.gradle.kts`: wire each ABI flavor's `ndk.abiFilters` —
  `universal` = all four (`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`),
  `arm64` = `arm64-v8a`, `armeabi` = `armeabi-v7a`, `x86` = `x86`,
  `x86_64` = `x86_64`. Today every flavor packages every ABI's `.so`.
- `packaging.jniLibs.useLegacyPackaging = true`: `.so` files are compressed
  in the APK and extracted on install (smaller download, extracted at install).
- `vcsInfo { include = false }`: stop embedding VCS info in the APK.
- `app/proguard-rules.pro`: replace blanket `-keep class X.** { *; }` with
  member-preserving `-keepclassmembers` for `com.music.innertube.**`,
  `com.metrolist.innertubex.**`, `com.music.vivi.playback.queues.**`
  (members of reachable classes are preserved; only unreachable classes can
  now be shrunk/obfuscated — no `Class.forName` usage exists in `app/src`).
  For `com.music.shazamkit.models.**` and `com.music.vivi.listentogether.**`,
  delete the blanket keep and rely on the serializer `keepclassmembers`
  rules already directly below them. For UCrop, keep only
  `UCropActivity` explicitly (declared in the manifest; the rest is
  reachable from it).
- Untouched on purpose: Cast/Google keeps (GMS flavor only), Room keeps,
  Kotlin-serialization keeps, `PersistQueue`/`PersistPlayerState`/`QueueData`/
  `QueueType` full keeps — they are `java.io.Serializable`, so class names
  are part of the on-disk persisted-queue format.

## 3. Drawable WebP conversion

Convert the photographic PNG/JPG files >= ~20 KB in
`app/src/main/res/drawable/` to WebP with `cwebp` (installed via apt;
resource names are extension-agnostic, so no code/XML changes):
`dev`, `wrappedtwo`, `newwrapped`, `woman_4` (lossy q85, from JPG) and
`icon`, `man`, `man_1`..`man_6`, `woman`, `woman_1`..`woman_3`,
`luxury_women` (lossy q85, from PNG). The three `qrcode_link*` PNGs get
lossless WebP instead (sharp module edges must stay scannable).
Delete `collab.jpg` (84 KB) — its only reference is commented-out code in
`AboutScreen.kt`; recoverable from git history if ever re-enabled.
Untouched: launcher mipmaps, densities, already-WebP `weeknd.webp`,
small (<20 KB) icons, and all `values-*` localization files.

## Verification (human / GitHub Actions — no local build)

1. CI release build succeeds for `universalGms` + `universalFoss`
   (and one `arm64` flavor build), APK noticeably smaller than previous.
2. Runtime checks: Shazam recognition, Saavn fallback, lyrics providers
   (LRCLIB/BetterLyrics/Unison/Paxsenix/KuGou), queue restore after restart,
   UCrop playlist-art crop, Wrapped playlist artwork, ListenTogether
   avatars, QR-code sharing screens.

Skipped: font subsetting of `google_sans_flex.ttf` (3.8 MB, item 4 —
needs a glyph-coverage decision), APK splits, and deleting other unused
drawables (release `shrinkResources` already strips unused resources).
