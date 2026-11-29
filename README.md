<p align="center">
	<img src="./icons/icon.png" width="90px">
</p>

<img width="1585" height="797" alt="screenshots" src="https://github.com/user-attachments/assets/42930e8a-77fb-4493-aa90-3c0bb9f1ab40" />

**Gõkey** - A Vietnamese input method editor.

- :zap: Excellent performance (Gen Z translation: Blazing fast!)
- :crab: Written completely in Rust.
- :keyboard: Supported both Telex and VNI input method.
- :sparkles: Focused on typing experience and features that you will use.

## Why another Vietnamese IME?

> technical curiosity

## About

This is my attempt to build an input method editor using only Rust. It's not the first, and definitely not the last.

The goal is to create an input method editor that enable users to type Vietnamese text on the computer using
either VNI or TELEX method. Other than that, no other features are planned.

## Privacy: no data collection, no keyboard monitoring

An input method sees every key you press, including passwords and private messages. Gõkey is built on one rule: **what you type never leaves your Mac, and is never recorded.**

- **No data collection.** No telemetry, analytics, crash reporting or update pings. Gõkey makes no network connections at all.
- **No keyboard monitoring.** Keystrokes are used only to build the word you are typing right now. That word is cleared when you finish it (space, enter, arrow keys, clicking elsewhere). Nothing you type is logged, saved or sent anywhere.
- **Only your settings are stored**, in `~/.goxkey` on your Mac: hotkey, typing method, macros, per-app language lists and allowed words, all of which you enter yourself.
- **Debug logs are opt-in** for developers (`RUST_LOG=debug`). They print to your own terminal and are never written to a file.

This is enforced, not just promised: the dependency scan (see [Security](#security)) bans networking, TLS and telemetry crates. A change that adds one fails the git hooks and CI.

## Roadmap

- [ ] **Type Vietnamese on your iPhone through iPhone Mirroring.** iPhone Mirroring forwards only physical key presses to the phone: text that Gõkey sends, and the Mac clipboard, don't reach it. Being explored: step aside in iPhone Mirroring so the iPhone's own Vietnamese keyboard handles input, or translate Gõkey's output into the key presses of an iPhone Vietnamese hardware layout.

## How to install

There are 2 options to download GõKey at this moment: Build from source or Download the Nightly build.

### Option 1: Download the Nightly Build

Nightly build is the prebuilt binary that automatically bundled everytime we merged the code to the `main` branch.

You can download it at the Release page here: https://github.com/huytd/goxkey/releases/tag/nightly-build

### Option 2: Build from source

The source code can be compiled easily:

1. Get the latest stable version of the Rust compiler ([see here](https://rustup.rs/))
2. Install the [cargo-bundle](https://github.com/burtonageo/cargo-bundle) extension, this is necessary for bundling macOS apps
   ```
   cargo install cargo-bundle
   ```
3. Checkout the source code of the **gõkey** project
   ```
   git clone https://github.com/huytd/goxkey && cd goxkey
   ```
4. Run the bundle command:

   ```
   cargo bundle
   ```

After that, you'll find the `GoKey.app` file in the `target/debug/bundle` folder. Copy it to your `/Applications` folder.

5. Re-sign the app bundle so macOS treats it as a stable, trusted app (otherwise Accessibility permissions may not persist between builds):

   ```
   codesign --force --deep --sign - /Applications/GoKey.app
   ```

6. **(Important!):** Before you run the app, make you you already allowed Accessibility access for the app. Follow the [guide in the Wiki](https://github.com/huytd/goxkey/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-s%E1%BB%ADa-l%E1%BB%97i-kh%C3%B4ng-g%C3%B5-%C4%91%C6%B0%E1%BB%A3c-ti%E1%BA%BFng-Vi%E1%BB%87t-tr%C3%AAn-macOS) to do so.

Without this step, the app will crash and can't be use.

## Development

```sh
# Run with UI-only mode (skip Accessibility permission check)
cargo r -- --skip-permission

# Force a specific UI language (vi or en), ignoring OS language
cargo r -- --lang vi
cargo r -- --lang en
```

## Security

Dependencies are scanned with [cargo-deny](https://github.com/EmbarkStudios/cargo-deny) against the [RustSec](https://rustsec.org) advisory database. The policy lives in [`deny.toml`](deny.toml) and checks for:

- known vulnerabilities, and unmaintained or yanked crates
- licenses outside the allowed list
- dependencies from unknown registries or git repositories
- banned crates (networking, TLS, telemetry), per the [privacy rule](#privacy-no-data-collection-no-keyboard-monitoring)

Where it runs:

- **Locally:** `make audit`. After `make setup`, the pre-commit hook scans when `Cargo.toml`, `Cargo.lock` or `deny.toml` changes, and the pre-push hook always scans. Install the tool with `cargo install --locked cargo-deny`.
- **GitHub:** the [Security workflow](.github/workflows/security.yml) scans every push and pull request, and re-scans weekly to catch new advisories. Dependabot opens pull requests for dependency updates.

When the scan flags an advisory, upgrade the crate (`cargo update -p <crate>`). If no fix exists and the issue can't affect Gõkey, add it to `[advisories].ignore` in `deny.toml` with a reason. Remove the entry once a fix lands.

## Dependencies

- [core-foundation](https://crates.io/crates/core-foundation), [core-graphics](https://crates.io/crates/core-graphics): for event handling on macOS
- [vi-rs](https://github.com/zerox-dg/vi-rs): the Vietnamese Input Engine

## Fun fact

Do you know how to type gõkey in Telex?

Do this: `gox<cmd>key`

## How to install gõkey for Linux 

The iBus version (https://github.com/huytd/goxkey/pull/155) is still in development but now ready for testing. Featuring the automatic switch between surrounding text and pre-edit mode.

To install, checkout the `ibus-implementation` branch, then run `make ibus-setup`. You will be able to select gõkey VNI or Telex in the Keyboard Settings:

<img width="1128" height="1184" alt="image" src="https://github.com/user-attachments/assets/d0917bff-9924-486d-b023-172f671ea328" />

