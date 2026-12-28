# 畫廊夜航 Opal · Opal and the Painted Night

跟著兔子 Opal 在夜裡飛進 50 幅名畫：接委託、查線索、推理、飛行收集、拼圖，最後走進畫廊看畫。

**Play free in your browser:** https://adiosteatro.github.io/opal-gallery-night/

A cozy browser game: fly with Opal the bunny through 50 famous paintings by Van Gogh, Monet, Klimt, Mucha and Hokusai. Take commissions, gather clues, guess each painting's story, collect stars, solve puzzles, dress Opal up, and walk the gallery at night. A watercolor art game about famous paintings — no download, works on phone and desktop, in Chinese and English.

- **基準版**：「星夜降落」基準 v188 ＋ v196 修復（2026-12-27）：長靴整圖重繪與逐毛色整圖、衣飾毛色破圖巡檢修復、每關結算停留選回首頁／下一關（不自動接下一關）、上方進度橫條與實際飛行對齊
- **形式**：純靜態網頁遊戲，手機與電腦都能玩，每幅秒數、生成節奏、計分兩邊一致；寬螢幕電腦版捲動速度已封頂（約 354px/s），障礙反應時間比手機更寬裕，不再因螢幕寬而飛太快
- **語言**：中文／English 可切換，一次顯示一種

## 玩法

每一幅畫是一關，流程串成同一個故事：

1. **委託與線索** — 先接下委託，收集線索，拼湊你以為的故事；兩道謎題要自己推理，委託人不直接給答案。
2. **飛行** — 按下開始才起飛。每幅約 42–76 秒，收集星星、金券與拼圖碎片，避開障礙（溫柔障礙扣半顆心，烏鴉／暴風雲扣一顆，星星與鈴鐺可補心）。快結束時會先跳出降落預告，飛完先顯示「通關！」，再進拼圖／畫廊與本關結算停留，由你選回首頁或下一關，不會自動接下一關；上方進度橫條與實際飛行進度一致。
3. **拼圖** — 拖曳或點選放置碎片，拼完整幅畫。
4. **畫廊** — 拼完解鎖畫廊介紹與名畫背後的故事；展覽牆記錄每一幅的完成狀態，點已完成的畫可重看解說。
5. **換裝與收藏** — 飛行收集到的裝飾、名畫服裝、披肩斗篷與毛色都能在衣櫃穿戴，部分裝飾帶有飛行能力；賞畫時 Opal 會穿著你最高分那場的穿搭。

選畫不分主題，可依順序或隨機，也可只選還沒飛過的畫；重玩可以刷高分、補收集。

## 排行榜（匯出／匯入）

排行榜存在各自裝置的瀏覽器裡，沒有即時共享後端。和朋友比排名靠傳檔案合併：

1. 在排行榜按「**匯出榜單**」，會下載一個 `opal-leaderboard.json`。
2. 把這個檔案傳給朋友（訊息、Email 都可以）。
3. 朋友在自己的排行榜按「**匯入朋友的榜單**」選這個檔案，紀錄就會合併進他的榜單一起排名。
4. 反過來朋友匯出、你匯入也一樣。匯入不會覆蓋你原有的紀錄，是合併排名。

注意：進度與榜單存在瀏覽器本機，清除瀏覽器資料或換裝置不會自動跟著走；想保留紀錄就定期匯出備份。

## 檔案結構

```
index.html      遊戲本體（單一檔案，含全部程式與文字）
assets/         全部圖片資產（名畫、Opal 換裝／毛色／表情、道具等，約 860 個檔案）
.nojekyll       告訴 GitHub Pages 不要用 Jekyll 處理，直接照原樣發布
robots.txt      告訴 Google 等搜尋引擎可以收錄這個網站
sitemap.xml     網站地圖，幫搜尋引擎更快找到首頁
README.md       本說明
```

`index.html` 裡有大量圖片路徑是程式動態拼接的（例如換裝、披肩、表情圖），所以**必須整包上傳**，只上傳 `index.html` 單檔會大面積破圖。所有路徑都是相對路徑（`assets/…`），放在 repo 根目錄或子路徑都能正確載入。

## 上傳到 GitHub Pages（逐步教學）

目標 repo：`adiosteatro/opal-gallery-night`。全程用瀏覽器就能完成，不需要安裝任何工具。

### 步驟 1：解壓縮

把交付的 zip 解壓縮，確認裡面有 `index.html`、`assets` 資料夾、`.nojekyll`、`robots.txt`、`sitemap.xml`、`README.md` 六樣。
**意義**：先確認要上傳的是完整包；少了 `assets` 就會破圖，少了 `.nojekyll` 有些檔案可能被 GitHub 的 Jekyll 處理掉。

### 步驟 2：上傳檔案到 repo

打開 repo 頁面 → **Add file → Upload files**，把解壓出的六樣（`index.html`、`assets` 整個資料夾、`.nojekyll`、`robots.txt`、`sitemap.xml`、`README.md`）一起拖進上傳區，等全部檔案上傳完成（約 860 個檔案、58MB，需要一點時間，不要中途關頁面）。

- 如果 repo 裡已經有舊版檔案，同名檔案會被新版覆蓋，這是正常的。
- 拖曳資料夾時，瀏覽器會保留 `assets/…` 的目錄結構，這正是需要的。
- 單檔上限 100MB，本包最大單檔約 1MB，沒問題。

**意義**：把遊戲本體與全部圖片放進 repo，GitHub Pages 之後就是直接發布這些檔案。

### 步驟 3：Commit（確認提交）

上傳區下方填一句說明（例如 `星夜降落 v188 基準版`），按 **Commit changes**。
**意義**：上傳只是暫存，Commit 才算正式把這批檔案寫進 repo 的版本紀錄；之後每次更新也都靠 Commit 留下可回溯的版本。

### 步驟 4：啟用 GitHub Pages

repo → **Settings → Pages**（左側選單）→ **Build and deployment** 區塊：

- Source 選 **Deploy from a branch**
- Branch 選 **main**，資料夾選 **/ (root)**
- 按 **Save**

**意義**：告訴 GitHub「把 main 分支根目錄的檔案當網站發布」。`index.html` 在根目錄，所以網站首頁就是遊戲本身，不需要任何建置步驟。

### 步驟 5：填 About 與 Topics（照抄即可）

回到 repo 首頁，右側 **About** 區塊按齒輪圖示（⚙），會跳出填寫框，逐欄照下面填，填完按 **Save changes**：

**① Description**（整行複製貼上，英文關鍵字是給 GitHub 與 Google 搜尋用的）：

```
A cozy browser game: fly with Opal the bunny through 50 famous paintings by Van Gogh, Monet and more. Collect stars, solve puzzles, guess each painting's story. 跟著兔子 Opal 夜航 50 幅名畫。
```

**② Website**（整行複製貼上）：

```
https://adiosteatro.github.io/opal-gallery-night/
```

**③ Topics**（最多 20 個，下面 15 個逐個輸入、每個按一次 Enter；只能小寫英文與連字號）：

```
game
browser-game
html5-game
canvas-game
indie-game
casual-game
cozy-game
art
painting
van-gogh
watercolor
rabbit
bunny
cute
github-pages
```

**④ Include in the home page** 三個勾選（Releases／Packages／Deployments）都不用勾，保持未勾選即可。

**意義**：Description 是別人搜尋或點進 repo 時第一眼看到的介紹，裡面的 bunny／painting／Van Gogh 等詞就是搜尋關鍵字；Website 讓人一鍵進遊戲；Topics 是分類標籤，別人逛 `browser-game`、`cozy-game` 這類主題頁時有機會看到這個 repo。三者都不影響遊戲運作，純粹是門面與可發現性。

### 步驟 6：驗證連結

等 1–3 分鐘，回到 **Settings → Pages**，上方會出現網站連結，格式是：

```
https://adiosteatro.github.io/opal-gallery-night/
```

打開連結實際玩一遍：首頁圖片正常、能進飛行、衣櫃換裝圖片正常，就代表發布成功。把這個連結傳給朋友，朋友開連結玩到的就是這一版；排行榜再用上面的匯出／匯入互相合併。

**意義**：Pages 第一次發布需要一點時間產生網站；親自打開驗證，確認朋友拿到的連結真的能玩，而不是 404 或破圖。

### 之後更新覆蓋方式

有新版時，重複步驟 2–3：**Add file → Upload files** 拖入新的 `index.html`（和有變動的 `assets`），同名檔案自動覆蓋，填說明後 Commit。Pages 會自動重新發布，約 1–3 分鐘後連結就是新版，連結本身不變。

- 只改程式、沒換圖時，只上傳 `index.html` 就好。
- 換了圖或新增圖片時，連 `assets` 一起上傳。
- 朋友端如果還看到舊版，通常是瀏覽器快取，請朋友重新整理（手機下拉重整／電腦 Ctrl+F5）。
- 想退回舊版：repo 的 **Commits** 紀錄裡每一版都在，可以對照找回。

**意義**：覆蓋上傳＋Commit 就是完整的更新流程，不需要刪 repo 重來，連結也永遠是同一個。

## 怎麼讓它容易被找到（GitHub 與 Google）

先講老實話：沒有任何填法能保證排在搜尋結果最前面。GitHub 搜尋排序主要看星星數（Stars）、最近更新時間與關鍵字相關性；Google 排序看內容相關性、網站年齡與有多少其他網站連過來。新 repo／新網站一開始排名低是正常的，下面是把能做的都做滿的方法。

### 已經幫你寫進檔案裡的（不用你動手）

- **網頁標題（title）**：`畫廊夜航 Opal | Opal and the Painted Night – Bunny Painting Game` — Google 搜尋結果顯示的就是這行，關鍵字 opal／bunny／painting／game 都在裡面。
- **meta description 與 keywords**：中英文介紹與關鍵字（bunny game、painting game、Van Gogh、名畫遊戲、兔子遊戲…），Google 摘要會用到。
- **Open Graph／Twitter 卡片**：把連結貼到 Threads、IG、LINE、Discord 時會自動顯示標題、介紹與主視覺圖，比較有人點。
- **結構化資料（JSON-LD）**：告訴 Google 這是一個免費的瀏覽器遊戲。
- **robots.txt 與 sitemap.xml**：告訴搜尋引擎「可以收錄、首頁在這裡」。
- **README 開頭的英文介紹與遊戲連結**：GitHub 與 Google 都會索引 README 文字，關鍵字與連結互相指向。

### 你要親手填的（只有這幾處）

1. **About 三欄**：照上面步驟 5 逐字填（Description／Website／Topics 15 個）。
2. **Social preview 圖**（分享預覽圖）：repo → **Settings** → 往下找 **Social preview** → **Edit → Upload an image**，上傳包裡的 `assets/hero-wide.jpg`。之後連結被分享時顯示的圖會更完整。
3. **把 repo 釘在個人首頁**：你的 GitHub 個人頁 → **Customize your pins** → 勾選 `opal-gallery-night`。別人點進你的帳號第一眼就看到。

### 讓 Google 更快收錄、排名更好

- **收錄需要時間**：新網站 Google 通常幾天到幾週才會收錄，期間搜不到是正常的，不是壞掉。
- **組合關鍵字競爭小**：收錄後搜 `opal bunny game painting`、`opal gallery night`、`畫廊夜航` 這種組合詞比較容易排前面；只搜 `opal` 這種大詞幾乎不可能排前面。
- **分享連結就是加速器**：把 https://adiosteatro.github.io/opal-gallery-night/ 貼到 Threads、IG、朋友群組，有人點、有人轉貼，Google 就更快發現並重視這個網站。
- **（進階，可選）Google Search Console**：到 https://search.google.com/search-console 用 Google 帳號登入 → 新增資源選「網址前置字元」填上面的 Pages 連結 → 依指示驗證（選 HTML 檔案驗證，把它給的驗證檔放進 repo 根目錄一起 Commit）→ 左側 **Sitemap** 提交 `sitemap.xml`。這樣能主動通知 Google 來收錄，還能看別人用什麼關鍵字找到你。不做也沒關係，只是慢一點被收錄。

### 讓 GitHub 排名往上

- **Stars 最重要**：朋友玩了請他們在 repo 按右上角 **Star**，星星越多，搜 `browser-game`、`cozy-game` 等詞時越靠前。
- **保持更新**：每次 Commit 更新都會讓 repo 在「最近更新」排序裡往前；久不更新排名會慢慢掉。
- **Topics 別亂加**：上面 15 個都是真的符合內容的詞；加不相關的熱門詞反而降低相關性，也可能被檢舉。

## 本地預覽（可選）

在本資料夾起一個靜態 server 即可，例如：

```bash
python3 -m http.server 8000
# 瀏覽器開 http://localhost:8000/
```

不要直接雙擊 `index.html` 用 `file://` 開，部分瀏覽器會擋本地檔案載入圖片。

## 版權說明

遊戲內的名畫為公有領域作品；Opal 角色、遊戲美術與文字為原創，未經許可請勿商用或冒用。
