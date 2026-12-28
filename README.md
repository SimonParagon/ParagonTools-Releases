# Paragon Tools

A lightweight Windows tray toolbox for IT professionals: passwords, 2FA codes, network
details, ping, a speed test, IP and WiFi scanners, notes and a packet
capture.

Click the tray icon for a popup just above the taskbar, or open the main
window for more room. It follows Windows light and dark mode.

<p align="center">
  <img src="screenshots/popup-passwords.png" width="380" alt="The tray popup on Passwords, in light mode">
  &nbsp;
  <img src="screenshots/popup-ping-dark.png" width="380" alt="The tray popup graphing pings, in dark mode">
</p>

**Latest version: 0.15.0.** [Download it](../../releases/latest), or see
[what's new](../../releases).

## Tools

### Passwords

Passphrases like `FuzzyRaspberry&21896`, built from common words so they're
easy to read out and type, plus random passwords with a strength rating.
Click one to copy it, or press its number. Copied passwords are kept out of
Windows clipboard history.

![Passwords in the main window](screenshots/passwords.png)

### Authenticator

2FA (TOTP) codes from a secret key, an `otpauth://` link or a picture of the
QR code: paste a screenshot, or open the image. It can also make a new key
and its QR code. Keys are never saved to disk.

![The Authenticator showing a code](screenshots/authenticator.png)

### Network

Your public IP address and each adapter's address, gateway, DNS servers and
MAC address; click any line to copy it. Switch an adapter between DHCP and
a static IP, or add a second address to reach a device on another subnet.

![Network adapters side by side](screenshots/network.png)

### Ping

Ping a list of hosts, or a whole range, over and over, with each host's
last, average, min and max times and its loss. Open a host's graph to see
its last hour.

![Ping's full-size page with a graph](screenshots/ping.png)

### IP Scanner

Finds the devices on your network with their names, manufacturers and
services. Open a device's website, Remote Desktop, shared folders or SSH in
one click. Save a scan and compare a later one with it to see what changed.

![IP Scanner results](screenshots/ip-scanner.png)

### WiFi Scanner

The WiFi networks around you, with each access point's name, signal,
channel, width, security and WiFi generation, plus how many clients it has
and how busy its channel is. A signal meter follows the connection's strength as
you walk around, to find where it drops. A channel graph shows which
networks share the air, each access point's radios are grouped together,
and the signal's graph marks each time the connection roamed to another
access point. Give radios and access points names of your own to tell them
apart.

![WiFi Scanner's table of networks](screenshots/wifi-scanner.png)

### Speed Test

Download, upload, ping and jitter against Cloudflare's servers, or
Measurement Lab's for a second opinion. LAN mode tests the link between two
PCs running Paragon Tools.

![Speed Test results](screenshots/speed-test.png)

### Notes

Markdown notes that save themselves. Pasting from a web page or Word keeps
the formatting, and the preview ticks off tasks. Each note is a `.md` file
you can back up or sync.

![A note with its preview](screenshots/notes.png)

### Capture

Capture network traffic and read it decoded, without Wireshark: packets
tinted by protocol, each one's fields and bytes, conversations and streams.
Filter with Wireshark's syntax, plain words, or a click. It opens `.pcap`
and `.pcapng` files too. Live capture works best with
[Npcap](https://npcap.com) installed; without it, Windows' own pktmon is
used.

![A capture with a packet's fields and bytes](screenshots/capture.png)

**Switch port** names the switch, port and VLAN a PC is plugged into, from
the switch's LLDP or CDP announcements. Leave it listening and move the
cable from port to port to trace each one.

![Switch port with its history](screenshots/switch-port.png)

## Install

1. Open the [latest release](../../releases/latest).
2. Download `ParagonTools-<version>.msi` and run it.

The installer needs no admin rights. It installs for your Windows account
only, adds a Start menu shortcut, and starts Paragon Tools with Windows; you
can turn that off in its Settings.

The installer isn't signed yet, so Windows SmartScreen may warn you. Click
**More info**, then **Run anyway**.

Requires 64-bit Windows.

## Update

Paragon Tools checks this repository for new versions. When there's one, a
dot appears on the gear and **Settings** offers to install it; you can also
have updates install by themselves. Installing a newer MSI over the old one
works too. Your settings are kept either way.

Each release includes a `latest.json` file. The app reads it to find the
newest version, so please don't remove it.

## Uninstall

Go to **Settings › Apps › Installed apps**, find Paragon Tools and choose
**Uninstall**. Your settings and notes stay in `%APPDATA%\ParagonTools`;
delete that folder too if you want them gone.

---

The source code isn't published here. This repository only hosts the
installers.
