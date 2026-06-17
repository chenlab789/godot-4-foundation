# Exporting a Godot 4 game to real platforms — you must install export templates matching your version, and each platform has its own traps

Exporting in Godot 4.x = taking your project + the engine runtime (from an **export template**) and packaging it into an executable/package for the target platform. The first condition people most often miss: **the export template version must match your Godot version exactly** (Godot 4.4.1 uses template 4.4.1), or the export won't go through. Each platform (Windows / Web / Android) has its own specific traps, walked through one by one below.

## Step 0: install export templates

No templates = the export button is greyed out. Download the **`.tpz`** from the Godot download page (the version matching your engine), then in the editor go to **Editor > Manage Export Templates > Install from File**. Or hit **Editor > Install Export Templates** to let it download the matching version itself. For CI/headless you have to place the `.tpz` in the template path yourself too.

## Step 1: create an export preset

**Project > Export… > Add…** and pick a platform (Windows Desktop / Web / Android / Linux / macOS / iOS). One platform can have multiple presets (e.g. demo vs full). The default options are usually enough to export right away, except for platforms that need an SDK (Android/iOS).

## Windows (.exe)

- **Export Mode**: you can embed the PCK inside the .exe (single file) or keep a separate `.pck` outside (update data without shipping a new exe)
- **Icon**: set via `rcedit` (Godot calls it for you; set the path in Editor Settings > Export > Windows > rcedit), otherwise the icon stays the default Godot one
- **PCK vs ZIP**: PCK = uncompressed, fast to read, can't be opened by the OS; ZIP = compressed and smaller, easy to mod, but some platforms need a launcher script

```
godot --headless --export-release "Windows Desktop" build/game.exe
godot --headless --export-debug   "Windows Desktop" build/game_debug.exe
godot --headless --export-pack    "Windows Desktop" build/game.pck   # data only
```

## Web / HTML5

The most constrained target:

- Runs only in browsers with **WebAssembly + WebGL 2.0** (the Compatibility renderer only). Chromium/Firefox are recommended — Safari has issues
- **Must be served over HTTP(S) only — no `file://`** — opening the file directly won't run because of browser security
- If you enable **thread support**, Godot uses `SharedArrayBuffer`, which requires **cross-origin isolation** — the server must send these headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Missing these headers = the game won't run at all (blank screen). The output is a set of `.html` `.js` `.wasm` `.pck` `.png` files. During development the **Run in Browser** button (between Stop/Play) spins up a built-in web server for testing — but that one is **not for production**; for real use go with nginx/Apache/a host. Serve `.wasm` with the MIME type `application/wasm`.

```
godot --headless --export-release "Web" build/web/index.html
```

## Android (.apk / .aab)

You need to install the toolchain first:

- **OpenJDK 17** (Adoptium/Temurin) — 17 is recommended for compatibility
- **Android SDK** via Android Studio (SDK Manager) or the command-line `sdkmanager`: you need Platform-Tools, Build-Tools, SDK Platform 35, NDK, CMake
- In **Editor Settings > Export > Android**, set the `Java SDK Path` (JDK 17) + `Android SDK Path` (the folder containing `platform-tools/adb`)

**Keystore**: debug uses debug.keystore (Godot generates one so you can do test runs), release requires signing with your own keystore:

```
keytool -v -genkey -keystore mygame.keystore -alias mygame -keyalg RSA -validity 10000
```

Put the path/alias/password into the Android preset. **.apk** = direct install/testing, **.aab** (App Bundle) = mandatory for uploading to Google Play (since Aug 2021). You can shrink the apk by targeting a single arch (arm64-v8a).

## iOS / macOS / Linux (intro)

- **Linux**: the easiest to export (no extra SDK needed), produces a `.x86_64` binary. A headless Linux CI is the standard machine used to export to all platforms
- **macOS**: comes out as a `.app`/`.dmg`; you must notarize + sign with an Apple Developer ID if distributing outside dev
- **iOS**: requires macOS + Xcode + an Apple Developer account; export produces an Xcode project that you build/sign afterwards

## Command-line export for CI/automation

You can run the Godot binary headless inside a pipeline, no GUI needed:

```
godot --headless --path /path/to/project --export-release "Windows Desktop" out/game.exe
```

- `--export-release` / `--export-debug` / `--export-pack`
- `--path` points to the project root (the one with `project.godot`)
- the preset name **must be quoted** if it has spaces
- the machine **must have export templates matching the version** installed; there are ready-made actions like `firebelley/godot-export` for GitHub Actions

## Feature tags + per-platform conditional code

`OS.has_feature()` checks feature tags of the current build (e.g. `"windows"`, `"web"`, `"android"`, `"mobile"`, `"editor"`, `"debug"`, `"release"`) plus custom tags set in the preset:

```gdscript
if OS.has_feature("web"):
	# load lighter assets / disable features the web doesn't support
	pass
elif OS.has_feature("mobile"):
	# touchscreen-button UI
	pass

if OS.has_feature("debug"):
	print("dev build")
```

Use it to strip platform-specific code / separate dev vs production without maintaining separate build scripts.

## Shrinking size + PCK encryption (intro)

- Shrinking: use a **custom export template** compiled with unused modules removed, enable texture compression, limit the arch
- **PCK encryption**: Godot supports encrypting the PCK with AES-256 (set the encryption key + filter in the preset) to make assets harder to extract — but the key is embedded in the binary and can still be reverse-engineered, so treat it as obfuscation, not real security

## Most common pitfalls

- **Forgot to install export templates** → greyed-out export button / CLI error about a template version mismatch
- **Web blank/won't run** → not served over HTTP, or threads enabled but missing the COOP/COEP headers, or opened with `file://`
- **Resource path case** → Windows is not case-sensitive but Linux/web/CI **are case-sensitive**: `res://Player.png` vs `res://player.png` works on your own machine but the exported build on Linux/web breaks and can't find it — name and reference paths with exactly matching case
- **Android export fails** → wrong JDK version / wrong SDK path / forgot the NDK
- **Icon/exe metadata doesn't show** → didn't set the rcedit path

## Sources

- Exporting projects (official docs): https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html
- Exporting for the Web (headers/threads): https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html
- Exporting for Android (JDK/SDK/keystore): https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html
- How to get Export Templates for Godot (Blue Robot Guru): https://bluerobotguru.com/how-to-get-export-templates-for-godot/
- firebelley/godot-export (GitHub Action CI): https://github.com/firebelley/godot-export

## See also

- **Foundation** — export is the endpoint once you've assembled the project with nodes/scenes/scripts
- **Tooling Ecosystem** — headless CLI export ties into the CI/CD pipeline + GitHub Action in the tooling system
- **Project Architecture** — splitting data into a separate .pck / per-platform feature tags must be planned into the architecture from the start
- **Best Practices & Decisions** — embed PCK vs separate, apk vs aab, web threads on/off are decisions made at ship time
- **Performance Optimization** — web/mobile builds have to squeeze size and run heavier frames than desktop, so optimize before exporting
- **Save & Load** — save files use user:// separate from res:// which gets packed into the PCK at export, so watch the paths
