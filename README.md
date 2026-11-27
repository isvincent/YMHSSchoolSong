# 楊梅高中校歌教學網

桃園市立楊梅高級中學〈校歌〉與校友會〈梅岡寄情〉的互動式教學網站。學生可以聆聽不同版本、看歌詞跟唱、放大讀譜，還能玩練習挑戰收集學習印章。網站支援 RWD（手機、平板、電腦），也可以安裝成 PWA App 離線使用。

## 功能

| 類別 | 內容 |
|---|---|
| 🎵 聆聽跟唱 | 校歌有男聲、女聲、男女合聲三個版本；梅岡寄情另有演奏版（伴奏）。切換版本時會接續目前的播放位置。 |
| 📝 歌詞同步 | 播放時目前的歌詞會亮起並由左到右上色；點任何一句就從那一句開始播放。可切換英文釋義。 |
| 🔁 練唱工具 | 0.75×／1×／1.25× 變速、單句循環、上一句／下一句、起音提示（先彈主和弦，再彈第一個音）。 |
| 🎼 樂譜 | 縮放、拖曳平移、全螢幕看譜、下載 PDF 原始樂譜。 |
| 💡 教學重點 | 依樂譜整理的調性、拍號、力度、換氣與咬字重點。 |
| 🏆 練習挑戰 | 三種玩法：歌詞填空、聽音猜句、下一句是？每回五題，全對可獲得印章，並有彩帶動畫與音效。 |
| 🎖 學習印章 | 聽完歌曲、閱讀樂譜、挑戰全對，各得一枚印章（兩首歌共 6 枚），進度存在瀏覽器中。 |
| ⚙️ 顯示與操作設定 | 全螢幕、音效、裝置、版面、語言、字體、色系，共七項切換，設定會自動記住。 |

### ⚙️ 顯示與操作設定

| 設定 | 選項 |
|---|---|
| 全螢幕 | 開啟／關閉 |
| 音效 | 開啟／關閉（介面音效以 Web Audio 即時合成，不需額外音檔） |
| 裝置 | 自動／手機／平板／電腦（模擬該裝置的版面寬度） |
| 版面 | 自動／直式（單欄）／橫式（雙欄） |
| 語言 | 繁體中文／English |
| 字體 | 縮小／標準／放大 |
| 色系 | 跟隨系統／亮色／暗色 |

## 檔案架構

```
ymhs-song-site/
├── index.html                 # 首頁（單頁式網站）
├── manifest.webmanifest       # PWA 設定
├── sw.js                      # Service Worker（離線快取，含音訊 Range 播放支援）
├── README.md
├── .gitignore
├── css/
│   └── style.css              # 全站樣式（色彩取自校徽、RWD、亮／暗色）
├── js/
│   ├── data.js                # 歌曲資料：歌詞、同步時間、版本、教學重點
│   ├── i18n.js                # 介面文字（繁中／英文）
│   ├── sound.js               # 介面音效（Web Audio 合成）
│   └── app.js                 # 主程式：播放器、樂譜、挑戰、設定、PWA
├── assets/
│   ├── audio/
│   │   ├── anthem-mixed.m4a       # 校歌（男女合聲版）
│   │   ├── anthem-male.m4a        # 校歌（男聲版）
│   │   ├── anthem-female.m4a      # 校歌（女聲版）
│   │   ├── meigang-mixed.m4a      # 梅岡寄情（男女合聲版）
│   │   ├── meigang-male.m4a       # 梅岡寄情（男聲版）
│   │   ├── meigang-female.m4a     # 梅岡寄情（女聲版）
│   │   └── meigang-instrumental.m4a # 梅岡寄情（演奏版）
│   ├── scores/
│   │   ├── anthem-score.pdf / .png    # 校歌樂譜
│   │   └── meigang-score.pdf / .png   # 梅岡寄情樂譜
│   └── img/
│       ├── ymhs-emblem.png        # 校徽（去背）
│       └── ymhs-emblem.jpg        # 校徽（原檔）
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    ├── apple-touch-icon.png
    └── favicon-64.png
```

檔名改用英文，避免中文檔名在網址中被編碼而造成部分伺服器或瀏覽器讀取失敗。

## 本機預覽

Service Worker 與部分功能需要透過網址（http）開啟，建議用簡易伺服器預覽：

```powershell
python -m http.server 8080
```

然後開啟 <http://localhost:8080>。直接雙擊 `index.html` 也能瀏覽與播放，但不會啟用離線功能。

## 上傳到 GitHub 並發布（GitHub Pages）

1. 在 GitHub 建立新的儲存庫（例如 `ymhs-school-song`）。
2. 把本資料夾內所有檔案上傳到儲存庫根目錄（網頁上傳或用下列指令）：

   ```powershell
   git init
   git add .
   git commit -m "楊梅高中校歌教學網"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/ymhs-school-song.git
   git push -u origin main
   ```

3. 到儲存庫的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
4. 約一分鐘後即可在 `https://<你的帳號>.github.io/ymhs-school-song/` 瀏覽。
5. 手機用 Chrome／Safari 開啟後，選「加到主畫面」或「安裝 App」即可當成 App 使用。

> 更新網站內容後，請把 `sw.js` 第一行的 `VERSION` 改成新的版本號（例如 `ymhs-song-v1.0.1`），使用者才會取得新的快取內容。

## 修改歌詞或同步時間

歌詞與同步時間都在 `js/data.js`。每一句的 `s`（開始秒數）與 `e`（結束秒數）是依樂譜小節數與錄音的起唱、收尾時間推算的；若覺得某句亮起的時間不準，直接調整該句的秒數即可。

## 歌曲資訊

- **楊梅高中校歌**：史振鼎 詞／李永剛 曲。F 大調，4/4 拍。
- **梅岡寄情**：李子恆 詞曲（社團法人臺灣楊梅高中校友會）。C 大調，4/4 拍。

## 技術說明

- 純 HTML／CSS／JavaScript，不需要編譯或安裝套件。
- 字型使用 Google Fonts 的 Noto Sans TC 與 Noto Serif TC；離線時會改用系統字型。
- 版面以 CSS Container Queries 依實際寬度切換，「裝置」設定就是透過限制版面寬度來模擬手機、平板或電腦。
- 支援鍵盤操作、螢幕閱讀器標籤與「減少動態效果」系統設定。

本網站供校內音樂教學與校友傳唱使用，歌曲著作權屬原作者及學校所有。
