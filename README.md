# jin-resources

Prebuilt binary resources for [`com.aljin.whatsapp`](https://github.com/themalik-g/com.aljin.whatsapp), separated so the main Android source repository stays lightweight (~2 MB).

Gradle in `com.aljin.whatsapp` automatically downloads and SHA-256 verifies these archives during Android Studio sync / build.

## Contents (`v1.0.0-lite-4`)

| File | Size | SHA-256 | Destination in app repo |
| --- | --- | --- | --- |
| `v1.0.0-lite-4/runtime-arm64-v8a-1.0.0-lite-4.tar.gz` | ~35 MB | `3e61a5c6e2aa8b8b59764d54c9efdcc308d94e93346b5335ccaf06eeb3daa1a9` | `app/src/main/jniLibs/arm64-v8a/` |
| `v1.0.0-lite-4/bot_bundle-1.0.0-lite-4.tgz` | ~6.4 MB | `7fdb4c098099454842551cb9475a2d6bcfc47d2579679f8a8412259c82db76e2` | `app/src/main/assets/bot_bundle.tgz` |

### What's inside `runtime-arm64-v8a-1.0.0-lite-4.tar.gz`
Prebuilt **unstripped** Termux `arm64-v8a` binaries and shared libraries required by the embedded Node.js runtime:
- `libnode_bin.so` (Node.js)
- `libbash_bin.so`, `libbusybox_bin.so`, `libt_busybox1380.so`
- `libt_icudata79.so`, `libt_icui18n79.so`, `libt_icuuc79.so`
- `libt_crypto4.so`, `libt_ssl4.so`, `libt_sqlite3.so`, `libt_cares.so`, `libt_iconv.so`, `libt_c___shared.so`, `libt_ncursesw6.so`, `libt_pcre2_8.so`, `libt_readline8.so`, `libt_android_selinux.so`, `libt_android_support.so`, `libt_z1.so`

> Do **not** run `llvm-strip` on these `.so` files — stripping breaks their patched `PT_LOAD` alignment and causes `SIGSEGV` (exit 139).

### What's inside `bot_bundle-1.0.0-lite-4.tgz`
Packaged `bot-src/` including installed `node_modules` (with Baileys patches applied). You can also rebuild it locally from `bot-src/` via `./gradlew :app:buildBotBundleFromSource`.

## Updating to a new version

1. Pack the new archives:
   ```bash
   tar -czf runtime-arm64-v8a-<version>.tar.gz -C app/src/main/jniLibs arm64-v8a
   sha256sum runtime-arm64-v8a-<version>.tar.gz bot_bundle-<version>.tgz > SHA256SUMS
   ```
2. Add them under `<version>/` in this repo and update `manifest.json`.
3. Update `runtimeVersion` / URLs / SHA-256 constants in `com.aljin.whatsapp/app/build.gradle.kts`.
