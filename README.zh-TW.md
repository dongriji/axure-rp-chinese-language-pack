# Axure RP 10 & 11 中文語言包（繁體中文・正體中文 / 簡體中文）

適用於 **Axure RP 10** 與 **Axure RP 11** 所有正式版及測試版的語言包（繁體中文／正體中文、簡體中文），Windows 與 macOS 皆可使用。

目前版本 **v1.2** · 更新日期 2026-09-28 · 作者：東日

> 简体中文说明请见 [README.md](README.md)

---

## 簡介

這套語言包把 Axure RP 10 / 11 的介面、選單、提示視窗、錯誤訊息、入門指南、物件庫名稱等詞條做了完整中文化，涵蓋日常畫原型會用到的絕大部分位置。

- **繁體中文版／正體中文版（本頁）**：2026 年首次發布。臺灣、香港習慣稱「正體中文」，中國大陸多稱「繁體中文」，兩者指同一套字形，本倉庫兩種說法並用。繁體用語和簡體差異不小，早年一直沒做，是因為對繁中用語習慣不熟，手邊也沒有順手的工具輔助。這幾年 AI 進步很快，繁體版終於變得可行——採「AI 轉換 + AI 校對 + 人工校對測試」的方式完成，**不是單純的簡繁轉換**。
- **簡體中文版**：最早發表於 [Axure 中文網](https://www.axure.com.cn/88390)，幾年來斷斷續續更新，是這套語言包的主線版本。

兩個版本都以 **v1.2** 簡體來源檔製作，並參考 Axure 中文網先前的做法**修正了 macOS 的相容性問題**，理論上 Windows / macOS 都能正常使用。

> **名稱說明**：本倉庫所稱「正體中文」「繁體中文」「繁体中文」，指的都是同一份檔案——`zh-TW/lang/default`。臺灣、香港慣稱「正體中文」，中國大陸慣稱「繁體中文」，兩者僅是稱呼習慣不同，檔案內容完全一致。

## 目前版本 v1.2 更新內容

1. 完善部分錯誤提示的中文化；
2. 完善更新安裝失敗提示文案的中文化；
3. 修正部分登入提示文案的翻譯錯誤；
4. 完善 Axure Whiteboards 相關功能中文化；
5. 最佳化入門指南相關翻譯；
6. 完善開啟較高版本檔案時彈出的錯誤提示視窗中文化；
7. 修正部分圖示翻譯錯誤；
8. 修正其他若干翻譯錯誤；
9. 完善授權碼使用介面的中文化；
10. 完善變數事件的中文化；
11. 修正部分圖示名稱的中文化；
12. 修正部分面板選單的中文化；
13. Raise Event 譯文改為「引發事件」；
14. 完善團隊專案相關介面及提示的中文化；
15. 完善新版本新增的 MCP 支援相關功能中文化；
16. 修正 Account 的錯誤翻譯；
17. 依 AI 建議修正並最佳化大量翻譯。

**v1.2 的重點是 macOS 相容性修正：同一份語言包同時適用於 Axure RP 10 與 11，Windows、macOS 都不必再分版本。**

## 下載

| 版本 | 直接下載 | 內容 |
|---|---|---|
| 繁體中文（正體中文） | [dist/【V1.2】Axure RP 10&11繁體中文語言包.zip](dist/【V1.2】Axure%20RP%2010%2611繁體中文語言包.zip) | `lang/default` + 使用說明 |
| 简体中文 | [dist/【V1.2】Axure RP 10&11简体中文语言包.zip](dist/【V1.2】Axure%20RP%2010%2611简体中文语言包.zip) | `lang/default` + 使用说明 |

也可以只取倉庫裡的原始檔案：繁體 [`zh-TW/lang/default`](zh-TW/lang/default)、简体 [`zh-CN/lang/default`](zh-CN/lang/default)。

不想翻檔案列表的話，直接到 [Releases](https://github.com/dongriji/axure-rp-chinese-language-pack/releases/latest) 下載打包好的 zip 比較快。

百度網盤備用位址（之後的更新會同步到這裡，連結不變）：

- 連結：https://pan.baidu.com/s/1O13BajYsWm6ovUfnV2E2yA?pwd=ax11
- 提取碼：`ax11`（後兩位是數字十一，連結自帶提取碼，通常不必再輸入）

## 安裝方法

### Windows

把整個 `lang` 資料夾複製到 Axure 安裝目錄下即可，通常是：

```
C:\Program Files (x86)\Axure\Axure RP 10
C:\Program Files (x86)\Axure\Axure RP 11
```

複製完成後，`lang` 資料夾應與 `AxureRP.exe` 位於同一層。

### macOS

1. **先正常開啟一次 Axure**（務必，否則 `Contents/MacOs` 目錄可能還沒產生）；
2. 開啟「前往 → 應用程式」，找到 `Axure RP 10` / `Axure RP 11`；
3. 按一下滑鼠右鍵（或按住 Control 再點按）→「顯示套件內容」；
4. 進入 `Contents/MacOs`，把 `lang` 資料夾複製進去；
5. 重新啟動 Axure。

### 影片教學

- 中文化教學：https://www.bilibili.com/video/BV18osbe9Eew
- Windows（舊版）：https://www.bilibili.com/video/BV1nV411j7RZ
- macOS（舊版）：https://www.bilibili.com/video/BV1XS4y1S7yc

安裝成功後可開啟 Axure 歡迎介面確認版本，介面上會顯示「中文化作者：東日 / 語言包版本：v1.2」。

## 關於 macOS 相容性

早期版本的語言包在部分 macOS 系統上會導致 Axure 報錯或異常結束，原因是少數詞條與系統本身的資源名稱衝突。v1.2 已依 Axure 中文網的做法做了針對性處理（見下方「已知限制」），繁體與簡體版本都包含這項修正。

若在 macOS 上仍有異常，請先確認版本是否為 v1.2，並回報具體詞條或截圖。

## 已知限制：以下詞條不可中文化

中文化這些詞條會造成功能異常，語言包內刻意保留英文：

| 詞條 | 中文化後果 |
|---|---|
| `Team edition` / `Pro edition` / `Enterprise edition` | 無法上傳原型至 Axure Cloud，並顯示網路連線異常 |
| `Libraries` | 直接譯為「物件庫」會導致 Mac 版異常，故譯為「物件庫~」 |
| `Components` | 有回報指出中文化後 Mac 版異常（僅一例，尚待確認） |
| `Default` / `Flow` / `Icons` / `Sample form patterns` / `Sample UI patterns` | 部分版本會多出一個預設物件庫 |

## 授權與轉載

語言包可自由用於個人與商業專案，歡迎轉載、二次散布，**請保留作者署名與出處**（東日 / [Axure 中文網](https://www.axure.com.cn/)）。若你在自己的產品、教學或課程裡用到它，提一句來源就好。

Axure RP 本身的介面文案著作權屬 Axure Software Solutions 所有，本倉庫僅提供語言對照檔，不包含 Axure 軟體本體的任何程式碼或資源。

## 相關連結

- Axure 中文網：https://www.axure.com.cn/
- 簡體版發布頁：https://www.axure.com.cn/88390
- 繁體版發布說明（B 站）：https://www.bilibili.com/opus/1258516342248570886
- 百度網盤（長期更新）：https://pan.baidu.com/s/1O13BajYsWm6ovUfnV2E2yA?pwd=ax11

## 寫在最後

AI 時代，還在自己動手畫原型的人越來越少，Axure 大概也快被淘汰了。這套語言包前後做了好幾年，算不上什麼正經專案，只希望它還能對某些人有用——哪怕只是讓你少看一眼英文選單。

有問題、有錯譯，歡迎提出 Issue。
