# JMS for Linux

[繁體中文](README.md) · English

JMS is a Jellyfin client for x86_64 Linux. Connect to your server to browse your library, play videos and adjust subtitles. If your server has Seerr configured, you can request titles and track requests in JMS.

[Installation page](https://jim608.github.io/JMS-Linux/?lang=en) · [GitHub releases](https://github.com/jim608/JMS-Linux/releases) · [Source and licensing](#source-and-licensing)

## Choose a Flatpak channel

| Channel | Version | Install |
| --- | --- | --- |
| Stable `stable` | 0.11.1-jms.51+56 | [JMS.flatpakref](https://jim608.github.io/JMS-Linux/JMS.flatpakref) |
| Prerelease `beta` | [0.12.1-jms.88+99](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88) | [JMS-beta.flatpakref](https://jim608.github.io/JMS-Linux/JMS-beta.flatpakref) |

If you already use the beta channel, update as usual. Both channels require Flatpak and GNOME Platform 50.

## .88 Skip Intro with a controller and a better fit for wide screens

- On Steam Deck and in controller mode, press A when Skip Intro appears. Fixed repeated actions on held buttons and focus or back navigation in Up Next, subtitle sync and the live TV guide.
- Continue Watching, Up Next and recently added videos now use consistent card sizes on wide screens. Carousel titles and long titles in short landscape windows wrap to fit.
- Opening a category such as Series keeps the category name in the page title and search prompt. Reduced motion applies layout changes immediately.
- Large subtitle tracks and viewing histories are processed in the background to keep navigation responsive.
- Kept the last row of titles clear of the search bar in landscape and input fields accessible above the keyboard. Selecting a song after sorting plays the displayed track.

To download updates ahead of installation, see the [optional user timer](https://github.com/jim608/JMS-Android/blob/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1/flatpak/prefetch/README.md). It stays off by default and only downloads the selected installed branch while JMS is closed and the connection is explicitly unmetered. You choose when to install.

**Installed .72 from a standalone bundle?** Install `JMS-beta.flatpakref` once to join the beta feed. The `.72` bundle also used the `stable` branch, so the branch name alone cannot identify your update source. Stable installations stay on their existing channel.

Both branches share app ID `com.jim608.jms` and local data. Stop playback, leave any watch room, close JMS and back up `~/.var/app/com.jim608.jms/` before switching. Older versions may not understand newer settings or data. Avoid running both versions at once.

## Install and update

Open your chosen `.flatpakref` in the software center and review the source and permissions before installing. For a per-user installation in a terminal, use the commands for your chosen channel below. On first launch, enter your Jellyfin server address and sign in.

**Stable**

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS.flatpakref
flatpak run --branch=stable com.jim608.jms
```

**Beta**

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS-beta.flatpakref
flatpak run --branch=beta com.jim608.jms
```

If you already have both branches installed, change which one launches by default. This example selects Beta. Replace `beta` with `stable` to switch back.

```sh
flatpak make-current --user com.jim608.jms beta
```

To update one branch, run the matching line below. Each installed branch can receive updates independently.

```sh
flatpak update --user com.jim608.jms//stable
flatpak update --user com.jim608.jms//beta
```

In `.88`, open **Settings → About → JMS Flatpak updates** to check the running branch, check the current source for updates, or choose **Switch to…**. Confirm to open the installer, finish in the software center and reopen JMS. If the update check has no result yet, try again later or use the software center. If the installer does not open, copy the suggested terminal command. In-app Flatpak update prompts only apply to your current branch.

## Standalone bundles and older releases

For a manual installation, download the `-x86_64-signed.flatpak` file, `jms-release.gpg` and `SHA256SUMS.txt` from the [.88 release](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88) into the same directory. Run the checks below there. Continue only if both the installer and the public key show `OK`.

```sh
echo 'e708e8459f4be5143ce6cfa20ca69a0b3a10b8ecc248b006354d36e57ecc02d3  jms-release.gpg' | sha256sum --check -
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.88-x86_64-signed.flatpak
```

- [.72 prerelease](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.72) · [.72 app source](https://github.com/jim608/JMS-Android/tree/6ff29bb9ec06a57daeea8ca95ca678e704b6792a)
- For older Arch and EndeavourOS installations, see the [.44 pacman and portable downloads](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) and [archived instructions and screenshots](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md). Native packages do not migrate to Flatpak automatically.

Physical desktop and Steam Deck upgrades, compatibility with older user data, system confirmation dialogs, GPU playback and audio still need device testing.

## Source and licensing

JMS is an independently maintained fork of [Fladder](https://github.com/DonutWare/Fladder), distributed under [GPLv3](https://github.com/jim608/JMS-Android/blob/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1/LICENSE). The shared app is developed on the [JMS-Android jms branch](https://github.com/jim608/JMS-Android/tree/jms).

- [.88 app source](https://github.com/jim608/JMS-Android/tree/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1) · [.88 source archives, native dependency materials and licenses](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88)
- [.51 full corresponding source, reconstruction tool and licensing](https://jim608.github.io/JMS-Linux/?lang=en#sources) · [.51 source manifest and SHA256](https://jim608.github.io/JMS-Linux/sources.json) · [Public verification key](https://jim608.github.io/JMS-Linux/flatpak/repo/jms-release.gpg)

[Steam Deck test build and controller guide](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android) · [Android TV](https://github.com/jim608/JMS-Android-TV)
