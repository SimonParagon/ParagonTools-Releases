# Paragon Tools Releases

Installers for **Paragon Tools**, a small Windows tray toolbox with:

- **Passwords:** memorable passwords, passphrases and random passwords
- **Authenticator:** 2FA (TOTP) codes from a secret key or a QR code
- **Network:** your public IP and each adapter's settings, plus switching between DHCP and a static IP

The source code isn't published here. This repository only hosts the installers.

## Install

1. Open the [latest release](../../releases/latest).
2. Download `ParagonTools-<version>.msi` and run it.

The installer needs no admin rights. It installs for your Windows account only and adds a Start menu shortcut. Paragon Tools then starts automatically with Windows; you can turn that off in its Settings.

The installer isn't signed yet, so Windows SmartScreen may warn you. Click **More info**, then **Run anyway**.

Requires 64-bit Windows.

## Update

Paragon Tools checks this repository for new versions and can download and install them for you. You can also install a newer MSI over the old version yourself. Your settings are kept either way.

Each release includes a `latest.json` file. The app reads it to find the newest version, so please don't remove it.

## Uninstall

Go to **Settings › Apps › Installed apps**, find Paragon Tools and choose **Uninstall**. Your settings stay in `%APPDATA%\ParagonTools`; delete that folder too if you want them gone.
