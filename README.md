# Veil for macOS (by ComplyDoc)

Local voice dictation and protected paste with on-device PII and secret masking.

## Download (Apple Silicon, macOS 13.0+)

Requires an Apple Silicon Mac running **macOS 13.0 (Ventura) or later**.

- [Download Veil-arm64.dmg (latest)](https://github.com/complydoc/veil-releases/releases/latest/download/Veil-arm64.dmg)

## Install (Beta)

1. Open `Veil-arm64.dmg` and drag **Veil** into **Applications**.
2. Open **Veil** from Applications.
3. This beta build is not yet notarized with Apple, so macOS will show a warning on first launch: open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
4. Allow **Microphone** and **Accessibility** when prompted so Veil can dictate and auto-paste.

## Updates

Veil checks for signed updates automatically on launch and lets you install new versions when you choose. You can also download the latest `Veil-arm64.dmg` from this page and replace **Veil** in **Applications**.

## Shortcuts

- `⌘V`: paste protected text, files or screenshots
- `⌘⇧V`: paste the original
- `⌥⇧V`: start or stop dictation
- `⌥⇧R`: review what was hidden last

`⌘V` needs the Accessibility permission. Without it, or with "Protect what I paste" turned off in Settings, `⌘V` pastes as usual and `⌃⌘V` pastes the protected version.
