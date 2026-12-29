# LumaForge

[Maintainer @gamingwithst099](https://github.com/gamingwithst099) · [Download for Apple Silicon](https://github.com/gamingwithst099/LumaForge/releases/tag/v0.1.0-alpha.1)

Alpha build for testing. The DMG is ad hoc signed and has no Apple notarization.

An experimental macOS editor fork for reviewing Git changes and working with the Codex CLI. Built from Zed. See [fork and license notes](FORK.md).

## Start a review

Open a trusted Git repository. In the command palette choose **Open Tasks** for the global task file and save the starter template. Use **Spawn Task** and filter for LumaForge. Existing task files stay intact. Merge [the template](assets/settings/initial_tasks.json) manually if you already have one.

Check the branch, read the staged diff, check whitespace, inspect recent commits or summarize changes locally. The summary against HEAD needs an initial commit. The two optional Codex tasks require an authenticated codex executable on PATH and may send project data to your configured provider. No Codex command runs on launch.

## Build

Use full Xcode with the Metal toolchain and macOS SDK 26+, rustup and the pinned Rust toolchain. Run `script/build-lumaforge` from the checkout or manually run the LumaForge workflow on GitHub. The development DMG uses ad hoc signing and is not notarized. Do not distribute as a verified release.

This fork changes the app name, bundle ID and standard config paths. It disables automatic updates, diagnostic reports and metrics by default. Other upstream integrations can still use the network. Some UI strings and artwork retain upstream branding. Original workflows are archived under upstream.
