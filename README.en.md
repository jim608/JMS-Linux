# JMS for Linux

[繁體中文](README.md) · English

JMS is a Jellyfin client for x86_64 Linux. Connect to your server to browse your library, play videos and adjust subtitles. If your server has Seerr configured, you can request titles and track requests in JMS.

[Installation page](https://jim608.github.io/JMS-Linux/?lang=en) · [GitHub releases](https://github.com/jim608/JMS-Linux/releases) · [Source and licensing](#source-and-licensing)

## Choose a Flatpak channel

| Channel | Version | Install |
| --- | --- | --- |
| Stable `stable` | 0.11.1-jms.51+56 | [JMS.flatpakref](https://jim608.github.io/JMS-Linux/JMS.flatpakref) |
| Prerelease `beta` | [0.12.1-jms.87+98](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.87) | [JMS-beta.flatpakref](https://jim608.github.io/JMS-Linux/JMS-beta.flatpakref) |

If you already use the beta channel, update as usual. Both channels require Flatpak and GNOME Platform 50.

## .87 Recap trends, episode filters and library controls

- Explore daily, weekly and monthly trends in your 2026 recap, including active dates, longest streak and favourite viewing times.
- Select a day or the full week from the date range menu in Following. Filter episodes by availability or resume progress.
- Reduced repeated reads on the home screen, in search, in the live TV guide and in offline libraries. Large lists load posters and queue entries on demand.
- Administrators can review folder additions and removals before applying them. JMS checks each change against the server.
- Fixed incorrect selection of repeated songs in playlists and stopped stale responses from updating the screen after account changes.
- Jellyfin viewing hours are estimates based on the last play date, runtime and resume position. Each item counts once. Replays can move an item to another year.

To download updates ahead of installation, see the [optional user timer](https://github.com/jim608/JMS-Android/blob/1cc04ea861253e0a629a378801a3ed9dbd8bce24/flatpak/prefetch/README.md). It stays off by default and only downloads the selected installed branch while JMS is closed and the connection is explicitly unmetered. You choose when to install.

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

In `.87`, open **Settings → About → JMS Flatpak updates** to check the running branch, check the current source for updates, or choose **Switch to…**. Confirm to open the installer, finish in the software center and reopen JMS. If the update check has no result yet, try again later or use the software center. If the installer does not open, copy the suggested terminal command. In-app Flatpak update prompts only apply to your current branch.

## Standalone bundles and older releases

For a manual installation, download the `-x86_64-signed.flatpak` file, `jms-release.gpg` and `SHA256SUMS.txt` from the [.87 release](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.87) into the same directory. Run the checks below there. Continue only if both the installer and the public key show `OK`.

```sh
echo 'e708e8459f4be5143ce6cfa20ca69a0b3a10b8ecc248b006354d36e57ecc02d3  jms-release.gpg' | sha256sum --check -
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.87-x86_64-signed.flatpak
```

- [.72 prerelease](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.72) · [.72 app source](https://github.com/jim608/JMS-Android/tree/6ff29bb9ec06a57daeea8ca95ca678e704b6792a)
- For older Arch and EndeavourOS installations, see the [.44 pacman and portable downloads](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) and [archived instructions and screenshots](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md). Native packages do not migrate to Flatpak automatically.

Physical desktop and Steam Deck upgrades, compatibility with older user data, system confirmation dialogs, GPU playback and audio still need device testing.

## Source and licensing

JMS is an independently maintained fork of [Fladder](https://github.com/DonutWare/Fladder), distributed under [GPLv3](https://github.com/jim608/JMS-Android/blob/1cc04ea861253e0a629a378801a3ed9dbd8bce24/LICENSE). The shared app is developed on the [JMS-Android jms branch](https://github.com/jim608/JMS-Android/tree/jms).

- [.87 app source](https://github.com/jim608/JMS-Android/tree/1cc04ea861253e0a629a378801a3ed9dbd8bce24) · [.87 source archives, native dependency materials and licenses](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.87)
- [.51 full corresponding source, reconstruction tool and licensing](https://jim608.github.io/JMS-Linux/?lang=en#sources) · [.51 source manifest and SHA256](https://jim608.github.io/JMS-Linux/sources.json) · [Public verification key](https://jim608.github.io/JMS-Linux/flatpak/repo/jms-release.gpg)

[Steam Deck test build and controller guide](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android) · [Android TV](https://github.com/jim608/JMS-Android-TV)
