# JMS for Linux

繁體中文 · [English](README.en.md)

JMS 是 Linux x86_64 的 Jellyfin 用戶端。連上自己的伺服器即可瀏覽媒體庫、播放影片與調整字幕。如果伺服器已設定 Seerr，也可以在 JMS 內點片、查看申請進度。

[開啟安裝頁](https://jim608.github.io/JMS-Linux/) · [GitHub 發行版本](https://github.com/jim608/JMS-Linux/releases) · [原始碼與授權](#原始碼與授權)

## 選擇 Flatpak 更新頻道

| 頻道 | 版本 | 安裝 |
| --- | --- | --- |
| 正式版 `stable` | 0.11.1-jms.51+56 | [JMS.flatpakref](https://jim608.github.io/JMS-Linux/JMS.flatpakref) |
| 預發行版 `beta` | [0.12.1-jms.88+99](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88) | [JMS-beta.flatpakref](https://jim608.github.io/JMS-Linux/JMS-beta.flatpakref) |

已加入 beta 頻道的使用者可直接更新。兩個頻道都需要 Flatpak 和 GNOME Platform 50。

## .88 手把跳過片頭與寬螢幕首頁調整

- Steam Deck 與手把模式會在跳過片頭提示出現時選取按鈕，按 A 即可跳過。修正長按重複觸發，以及下一集、字幕同步和直播節目表的焦點與返回操作。
- 寬螢幕首頁的「繼續觀看」、「即將播放」與各媒體庫的新增影片使用一致的卡片尺寸。輪播片名與橫向小視窗的長標題會依可用空間換行。
- 從「影集」等分類進入媒體庫時，頁面標題與搜尋提示會保留所選分類。減少動畫模式會直接顯示調整後的版面。
- 大型字幕與觀看紀錄改在背景處理，減少切換畫面時的等待。
- 修正橫向瀏覽時末列片名遭搜尋列遮住、鍵盤擋住輸入欄位，以及音樂曲目排序後播放錯誤項目的問題。

需要預先下載更新可參考[選用計時器](https://github.com/jim608/JMS-Android/blob/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1/flatpak/prefetch/README.md)。此功能預設關閉，只在 JMS 已關閉、網路明確為非計量連線時下載指定的已安裝分支，安裝時間由你決定。

**從 .72 單檔安裝的使用者**需要先安裝一次 `JMS-beta.flatpakref` 才能跟隨預發行頻道。舊的 `.72` 安裝檔也使用 `stable` 分支，分支名稱無法證明已設定哪一個更新來源。原有正式版不會自動轉到預發行版。

兩個分支共用 App ID `com.jim608.jms` 和本機資料。切換前請先停止播放、離開一起看並關閉 JMS，備份 `~/.var/app/com.jim608.jms/`。切回較舊版本時，設定和資料可能不相容。請勿同時執行兩個版本。

## 安裝與更新

在軟體中心開啟上方選定的 `.flatpakref`，確認來源和權限後安裝。以下是個人帳戶的終端機操作範例。請依所選頻道執行，首次開啟後輸入 Jellyfin 伺服器網址並登入。

**正式版**

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS.flatpakref
flatpak run --branch=stable com.jim608.jms
```

**預發行版**

```sh
flatpak install --user https://jim608.github.io/JMS-Linux/JMS-beta.flatpakref
flatpak run --branch=beta com.jim608.jms
```

兩個分支都已安裝時，只需變更預設啟動的分支。以下以預發行版為例，切回正式版時把 `beta` 改為 `stable`。

```sh
flatpak make-current --user com.jim608.jms beta
```

更新指定分支時請選擇對應的一行。已安裝的其他分支仍可各自更新。

```sh
flatpak update --user com.jim608.jms//stable
flatpak update --user com.jim608.jms//beta
```

在 `.88` 的「設定 → 關於 → JMS Flatpak 更新」可查看執行中的分支、檢查目前來源的更新，或選擇「切換至…」。確認後由系統開啟安裝檔，請在軟體中心完成操作並重新開啟 JMS。若尚未收到更新資訊，可稍後重試或到軟體中心確認。若系統沒有開啟安裝程式，可複製對應的終端機指令。只有更新目前分支時才使用 App 內的 Flatpak 更新提示。

## 單檔安裝與舊版

如需手動安裝，從 [.88 的發行頁](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88) 下載 `-x86_64-signed.flatpak`、`jms-release.gpg` 和 `SHA256SUMS.txt` 到同一資料夾。請在該資料夾執行以下檢查。確認安裝檔和公鑰都顯示 `OK` 再繼續。

```sh
echo 'e708e8459f4be5143ce6cfa20ca69a0b3a10b8ecc248b006354d36e57ecc02d3  jms-release.gpg' | sha256sum --check -
sha256sum --check --ignore-missing SHA256SUMS.txt
```

```sh
flatpak install --user --bundle --gpg-file=./jms-release.gpg ./JMS-Linux-0.12.1-jms.88-x86_64-signed.flatpak
```

- [.72 預發行版](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.72) · [.72 App 原始碼](https://github.com/jim608/JMS-Android/tree/6ff29bb9ec06a57daeea8ca95ca678e704b6792a)
- Arch／EndeavourOS 舊版可查閱 [.44 pacman 套件與可攜版](https://github.com/jim608/JMS-Linux/releases/tag/v0.11.1-jms.44) 和[安裝指南與畫面](https://github.com/jim608/JMS-Linux/blob/76baf32d92b9f5638275285be31abab8b42875b2/README.md)。原生套件不會自動轉成 Flatpak。

實體桌面與 Steam Deck 上的升級、舊版資料相容性、系統確認視窗、GPU 播放和音效仍待實機驗證。

## 原始碼與授權

JMS 基於 [Fladder](https://github.com/DonutWare/Fladder) 獨立維護，以 [GPLv3](https://github.com/jim608/JMS-Android/blob/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1/LICENSE) 發布。共用 App 開發位於 [JMS-Android 的 jms 分支](https://github.com/jim608/JMS-Android/tree/jms)。

- [.88 對應 App 原始碼](https://github.com/jim608/JMS-Android/tree/d65f4b42728c3e36b0fbc694ff0bf6850df5d3b1) · [.88 原始碼、原生相依套件材料與授權附件](https://github.com/jim608/JMS-Linux/releases/tag/v0.12.1-jms.88)
- [.51 完整對應來源、重建工具與授權](https://jim608.github.io/JMS-Linux/#sources) · [.51 來源清單與 SHA256](https://jim608.github.io/JMS-Linux/sources.json) · [公開驗證金鑰](https://jim608.github.io/JMS-Linux/flatpak/repo/jms-release.gpg)

[Steam Deck 測試包與手把說明](https://github.com/jim608/JMS-SteamDeck) · [Windows](https://github.com/jim608/JMS-Desktop) · [Android](https://github.com/jim608/JMS-Android) · [Android TV](https://github.com/jim608/JMS-Android-TV)
