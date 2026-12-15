# JMS for Linux

[繁體中文](README.md) · English

JMS is a Jellyfin client for x86_64 Linux. Connect to your own server to browse your library, play videos and adjust subtitles. If your server has Seerr configured, you can also request titles and track requests in JMS.

## What's new in .70

- Choose **Rewatch** on a series or season. Finish the first episode again and Next Up shows the second, even if you have already watched it. JMS keeps this progress separately for each device, server and account.
- Home, title details, Settings and the player share a new design. Open the guide from **More** or **Settings** for help getting started.
- JMS tries to sign in to verified Seerr services when you log in. You can still browse your library when Seerr is offline.

## Install with Flatpak

**For everyday use**, open `JMS.flatpakref` from the [JMS installation page](https://jim608.github.io/JMS-Linux/). It adds the signed JMS update source. If Flatpak is installed, you can also run these commands.

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS.flatpakref
flatpak run com.jim608.jms
```

Open JMS, enter your Jellyfin server address and sign in. The in-app update check looks at the Flatpak source configured for your installation. When an update is available, follow the system prompt to install it.

## Try a GitHub prerelease

The [Linux releases page](https://github.com/jim608/JMS-Linux/releases) also offers test builds for manual installation. The signed Flatpak update source serves `.51`. The [`0.12.1-jms.70` prerelease](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.70) is a separate download. Both use the same app ID, so choose which channel you want to use.

For a fresh installation of `.70`, download the installer ending in `-x86_64-signed.flatpak`, `jms-release.gpg` and `SHA256SUMS.txt` from the release's **Assets** into the same directory. Run both checksum commands there, confirm the installer and public key both show `OK`, then run the install command.

```sh
echo 'e708e8459f4be5143ce6cfa20ca69a0b3a10b8ecc248b006354d36e57ecc02d3  jms-release.gpg' | sha256sum --check -
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.70-x86_64-signed.flatpak
```

This build uses GNOME Platform 50. Signature verification, standalone installation and reinstallation passed. In-place upgrades, GPU playback and audio on physical desktops are still unverified. For the older Arch and EndeavourOS packages, see the [.44 pacman and portable downloads](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) and the [archived instructions and screenshots](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md).

## Source and other platforms

JMS is an independently maintained fork of [Fladder](https://github.com/DonutWare/Fladder), distributed under [GPLv3](https://github.com/jim608/JMS-Android/blob/adb9f32fee43b56a441a61fab05ad9c044f96ef4/LICENSE). Each release provides the corresponding app source, native dependency materials and license notices. To rebuild a specific release, use its source archives under **Assets**. [View the .70 app source](https://github.com/jim608/JMS-Android/tree/adb9f32fee43b56a441a61fab05ad9c044f96ef4). The shared app is developed on the [JMS-Android jms branch](https://github.com/jim608/JMS-Android/tree/jms).

[Steam Deck test build and controller guide](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android) · [Android TV](https://github.com/jim608/JMS-Android-TV)
