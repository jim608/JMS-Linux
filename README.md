# JMS for Linux

繁體中文 · [English](README.en.md)

JMS 是 Linux x86_64 的 Jellyfin 用戶端。連上自己的伺服器即可瀏覽媒體庫、播放影片與調整字幕。如果伺服器已設定 Seerr，也可以在 JMS 內點片、查看申請進度。

## .72 介面與操作調整

- 首頁導覽列固定在上方，JMS 標誌不再遮住「繼續播放」。捲動時，影片內容不會蓋住導覽文字。
- 在高解析度螢幕上變更顯示縮放時，JMS 會保留桌面導覽。手動選擇電視模式的設定仍然有效。
- 放大字體後，媒體庫清單會為文字保留空間。瀑布流中沒有封面的影片只顯示一次片名。

## 安裝 Flatpak

**一般使用**建議從 [JMS 安裝頁](https://jim608.github.io/JMS-Linux/) 開啟 `JMS.flatpakref`，它會加入 JMS 的簽署來源。也可以在已安裝 Flatpak 的 Linux 上執行以下指令。

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS.flatpakref
flatpak run com.jim608.jms
```

開啟 JMS 後，輸入自己的 Jellyfin 伺服器網址並登入。App 內的更新檢查只查目前安裝所使用的 Flatpak 來源。有可用更新時，依系統提示確認安裝。

## 試用 GitHub 預發行版

[Linux 發行列表](https://github.com/jim608/JMS-Linux/releases)另提供手動安裝的測試版本。Flatpak 簽署來源供應 `.51`，GitHub 上的 [`0.12.1-jms.72` 預發行版](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.72)需另行下載。兩者使用相同的 App ID，請先選定要使用的更新管道。

要在新安裝中試用 `.72`，請從該版 **Assets** 下載檔名結尾為 `-x86_64-signed.flatpak` 的安裝檔、`jms-release.gpg` 與 `SHA256SUMS.txt`，放在同一個資料夾。在該資料夾執行以下兩行校驗指令，確認安裝檔和公鑰均顯示 `OK`，再執行安裝指令。

```sh
echo 'e708e8459f4be5143ce6cfa20ca69a0b3a10b8ecc248b006354d36e57ecc02d3  jms-release.gpg' | sha256sum --check -
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.72-x86_64-signed.flatpak
```

此版使用 GNOME Platform 50，已驗證簽章、獨立安裝及重裝。實體桌面原地升級、GPU 與音效仍待驗證。舊版 Arch／EndeavourOS 使用者可查閱 [.44 的 pacman 套件及可攜式版本](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44)與[當時的安裝指南及畫面](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md)。

## 原始碼與其他平台

JMS 獨立維護，基於 [Fladder](https://github.com/DonutWare/Fladder)，以 [GPLv3](https://github.com/jim608/JMS-Android/blob/6ff29bb9ec06a57daeea8ca95ca678e704b6792a/LICENSE) 發布。各版 Release 提供對應 App 原始碼、原生依賴材料及授權。需要重建該版時，請使用 **Assets** 裡的來源附件。[查看 .72 的 App 原始碼](https://github.com/jim608/JMS-Android/tree/6ff29bb9ec06a57daeea8ca95ca678e704b6792a)。共用 App 開發位於 [JMS-Android 的 jms 分支](https://github.com/jim608/JMS-Android/tree/jms)。

[Steam Deck 專用測試包與手把說明](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android) · [Android TV](https://github.com/jim608/JMS-Android-TV)
