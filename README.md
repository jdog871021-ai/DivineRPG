# RO 風格冒險

Q 版俯視角 MMORPG 風格的網頁遊戲，手機、電腦瀏覽器打開就能玩，不用安裝、不用註冊。

## 遊戲內容

- **11 張地圖**：晨曦主城（含城堡與八座傳送門的傳送廣場）、新手草原、櫻花之森、烈陽沙漠、深海神殿、極光雪原、熔火火山、天空之城、星隕深淵等
- **職業系統**：初學者 → 劍士／法師／弓箭手／服事 → 騎士／巫師／獵人／祭司，共 9 個職業、34 個技能，可重置職業重選
- **成長**：Base／Job 雙等級（上限 Lv.250）、六圍屬性配點、討伐任務
- **裝備**：武器、衣服、頭盔、手套、鞋子、腰帶、項鍊、護身符等 9 個部位，每個職業有四階專屬服裝，全部可強化到 +20；怪物會掉卡片可鑲嵌
- **夥伴**：傭兵公會招募任意職業傭兵隨同作戰（治療職會補血），寵物店買寵物拿被動加成
- **怪物**：各圖有一般怪、菁英與 MVP，自動戰鬥、自動喝水

## 操作

| 動作 | 手機 | 電腦 |
| --- | --- | --- |
| 移動 | 左半邊拖曳搖桿，或點地面走過去 | WASD／方向鍵，或點地面 |
| 攻擊 | 點怪物，或按右下「攻」鎖定 | 點怪物，或按「攻」 |
| 技能 | 右下技能鈕（先在「技能」面板學技能） | 同左 |
| 地圖 | 點右上角小地圖放大，看 NPC／傳送門位置 | 同左（或按 M） |
| 面板 | 右側角色／技能／背包／任務／傭兵／寵物／設定 | 同左 |

新手提示：先找村長阿福接討伐任務，Job Lv.10 回村轉職；主城西邊傳送廣場的八座傳送門通往各練功地圖，依等級挑圖打。

## 存檔說明（重要）

- 進度存在**瀏覽器的 localStorage**，自動存檔（每 20 秒、切換分頁、重要操作時）。
- 存檔只存在**這台裝置的這個瀏覽器**：換手機、換瀏覽器、清除瀏覽器資料，進度就會不見，也不會跟其他版本同步。
- 第一次打開是全新角色（Lv.1 初學者），正常開局。
- 想重玩：遊戲內「設定」裡有重置存檔。

## 部署到 Vercel（公開連結，免費）

### 第一步：把檔案上傳到 GitHub

手機就能完成，不用電腦：

1. 下載封包 zip，解壓縮，得到 `index.html`、`assets` 資料夾、`README.md`、`vercel.json`、`.gitignore`。
2. 手機瀏覽器開 [github.com](https://github.com) 並登入，點右上角「＋」→「New repository」。
3. Repository name 填 `ro-adventure`（英文小寫加連字號），選 **Public**，按「Create repository」。
4. 在新倉庫頁面點「uploading an existing file」。
5. 把解壓出的**所有檔案**選起來上傳：`index.html`、`README.md`、`vercel.json`、`.gitignore`，以及 `assets` 資料夾裡的全部檔案（共 385 個圖檔與程式檔）。
   - 檔案很多，手機上傳可能要分幾批；如果手機瀏覽器不支援選整個資料夾，可以改用電腦把 `assets` 資料夾直接拖進上傳區，一次完成。
   - 注意：`assets` 裡的檔案要放在倉庫的 `assets/` 路徑下，結構不能跑掉，否則圖片會載不到。
6. 按「Commit changes」完成上傳。

### 第二步：Vercel 部署

1. 開 [vercel.com](https://vercel.com)，用 GitHub 帳號登入（Continue with GitHub）。
2. 「Add New…」→「Project」，在列表裡選剛才的 `ro-adventure` 倉庫，按「Import」。
3. 不用改任何設定（這是純靜態網站，`vercel.json` 已附好），直接按「Deploy」。
4. 等約一分鐘，拿到 `ro-adventure-xxxx.vercel.app` 公開連結，任何人打開就能玩。
5. 之後只要把新檔案 push／上傳到 GitHub 倉庫，Vercel 會自動重新部署。

## 替代部署：GitHub Pages

不想用 Vercel 也可以：

1. 檔案照上面上傳到 GitHub 倉庫（Public）。
2. 倉庫頁面「Settings」→「Pages」。
3. Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等一兩分鐘，網址會是 `https://你的帳號.github.io/ro-adventure/`。

## 檔案結構

```
index.html      遊戲入口
assets/         程式（JS/CSS）與全部圖片（WebP），共 385 個檔案，約 10 MB
vercel.json     Vercel 靜態部署與快取設定
.gitignore
README.md       本說明
```

純靜態網站，沒有伺服器程式、沒有資料庫；所有路徑都是相對路徑，放在任何靜態託管（Vercel、GitHub Pages、Netlify、itch.io）都能跑。圖片總量約 9.4 MB，首次載入在行動網路下需要幾秒，之後瀏覽器快取會讓開啟變快（`vercel.json` 已設定 assets 長期快取）。

## 本機試玩

不要直接雙擊 `index.html`（瀏覽器會擋本機模組載入）。在封包資料夾開一個靜態伺服器，例如：

```bash
python3 -m http.server 8000
# 開 http://localhost:8000
```
