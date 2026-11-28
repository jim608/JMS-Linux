# JMS for Linux

[繁體中文](README.md) · English

JMS is a Jellyfin client for x86_64 Linux. Connect to your own server to browse your library, play videos and adjust subtitles. If your server has Seerr configured, you can also request titles and track requests in JMS.

## Install with Flatpak

**For everyday use**, open `JMS.flatpakref` from the [JMS installation page](https://jim608.github.io/JMS-Linux/). It adds the signed JMS update source. If Flatpak is installed, you can also run these commands.

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS.flatpakref
flatpak run com.jim608.jms
```

Open JMS, enter your Jellyfin server address and sign in. The in-app update check looks at the Flatpak source configured for your installation. When an update is available, follow the system prompt to install it.

## Try a GitHub prerelease

The [Linux releases page](https://github.com/jim608/JMS-Linux/releases) also offers test builds for manual installation. As of 2026-11-28, the signed update source serves `.51`. The [`0.12.1-jms.66` prerelease](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.66) is a separate download. Both use the same app ID, so choose which channel you want to use.

For a fresh installation of `.66`, download the installer ending in `-x86_64-signed.flatpak`, `jms-release.gpg` and `SHA256SUMS.txt` from the release's **Assets** into the same directory. Run the checksum command there, confirm the installer and public key both show `OK`, then run the install command.

```sh
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.66-x86_64-signed.flatpak
```

This build uses GNOME Platform 50. Signature verification, standalone installation and reinstallation passed. In-place upgrades, GPU playback and audio on physical desktops are still unverified. For the older Arch and EndeavourOS packages, see the [.44 pacman and portable downloads](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) and the [archived instructions and screenshots](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md).

## Source and other platforms

JMS is based on [Fladder](https://github.com/DonutWare/Fladder) and distributed under GPLv3. Each release provides the corresponding app source, native dependency materials and license notices. To rebuild a specific release, use its source archives under **Assets**. The shared app is developed on the [JMS-Android jms branch](https://github.com/jim608/JMS-Android/tree/jms).

[Steam Deck test build and controller guide](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android)
