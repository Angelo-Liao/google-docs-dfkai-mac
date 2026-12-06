# 為什麼 Mac 的 Google 文件沒有「標楷體」？從 Windows 與 Mac 的字型差異講起

紀錄一下自己遇到的跨平台字型問題：在 Windows 用 Chrome 開了一份 Google 文件，第一行用 Arial，第二行從選單選「標楷體」。結果換到 Mac 用 Chrome 打開同一份文件時，標楷體直接變成黑體，連字型選單裡都找不到「標楷體」——明明 Mac 的「字體簿」裡就有一套叫「標楷體-繁」的字型。

網路上常看到叫人去改 Google 文件語言設定的方法，但實測下來都沒用。最直接的解法，其實就是在 Mac 上安裝 Windows 用的那套標楷體，順便也能解決兩個系統互傳 Office 檔案時常見的格式跑版問題。這篇把背後的原因和操作步驟整理起來留作備用，有遇到同樣困擾的人也可以參考。

---

## 核心觀念：Windows 和 Mac 的「標楷體」根本是兩套不同的字型

很多人（包括一開始的我）會以為「兩台電腦都有標楷體，為什麼不能互通？」關鍵在於：**它們只是中文名稱很像，在系統底層其實是兩套完全不同的字型。**

| 項目 | Windows 內建 | macOS 內建 |
| --- | --- | --- |
| 繁體中文介面顯示名稱 | 標楷體 | 標楷體-繁 |
| 系統內部的英文系列名稱 | `DFKai-SB` | `BiauKaiTC` |
| 常見檔案／識別名稱 | `kaiu.ttf`（PostScript：`DFKaiShu-SB-Estd-BF`） | PostScript：`BiauKaiTC-Regular` |
| 字型廠商 | DynaLab（華康） | 蘋果系統內建字型 |
| Google 文件是否支援 | ✅ 支援 | ❌ 不支援 |

理解這點之後，Google 文件的行為就很好懂了：

1. **文件只記「名稱」，不帶「字型檔」**
   當你在 Windows 的 Google 文件裡選了「標楷體」，文件內部記錄的其實是它的英文系列名稱 **`DFKai-SB`**，並不會把字型檔打包送給對方。
2. **Google 文件只認 Windows 的 `DFKai-SB`**
   Google 文件有一份支援的系統中文字型清單，裡面對應「標楷體」的是 Windows 的 `DFKai-SB`，並不認 macOS 內建的 `BiauKaiTC`（標楷體-繁）。
3. **找不到 `DFKai-SB`，選單消失、畫面也退回黑體**
   當你在 Mac 上打開這份文件，瀏覽器去系統裡找 `DFKai-SB` 卻找不到，結果就是：
   - 字型選單裡不會出現「標楷體」。
   - 原本在 Windows 設好的標楷體文字，被迫改用預設黑體頂替。
4. **只改檔名沒有用**
   系統和瀏覽器認的是字型檔內部寫死的**系列名稱（Font Family Name）**，而不是檔案名稱，所以把別套楷體改名成 `kaiu.ttf` 並不會生效。

<table>
  <tr>
    <th align="center">安裝前（Mac 預設 Google 文件選單）</th>
    <th align="center">安裝 Windows 標楷體後</th>
  </tr>
  <tr>
    <td align="center"><img src="images/docs-menu-before.png" alt="安裝前 Mac 的 Google 文件字型選單，清單底部沒有標楷體" width="260"></td>
    <td align="center"><img src="images/docs-menu-after.png" alt="安裝後 Mac 的 Google 文件字型選單，出現標楷體" width="260"></td>
  </tr>
  <tr>
    <td align="center"><sub>拉到最底只有「新細明體、細明體、黑体-繁」，沒有標楷體</sub></td>
    <td align="center"><sub>重開 Chrome 後，選單直接出現「標楷體」</sub></td>
  </tr>
</table>

---

## 解決步驟：在 Mac 安裝 Windows 的標楷體（`DFKai-SB`）

### 步驟 1：取得 `kaiu.ttf` 字型檔

Windows 的標楷體字型檔位於 `C:\Windows\Fonts`，檔名是 **`kaiu.ttf`**。

> **如果 Windows 11 裡找不到標楷體：**
> 到「設定 → 系統 → 選用功能 → 檢視功能」（部分版本在「應用程式」下），搜尋 **「繁體中文」** 或 **Chinese (Traditional) Supplemental Fonts**，勾選安裝後就會出現在 `C:\Windows\Fonts`。

> **授權提醒：** Windows 隨附的 `kaiu.ttf` 版權屬華康（DynaLab），依微軟的系統字型授權說明，隨附字型原則上限制跨電腦複製使用。實作前請先確認你手上字型檔的合法授權範圍（可參考文末微軟與華康連結）。

傳到 Mac 後，可以在 Finder 對 `kaiu.ttf` 按 `⌘I`（取得資訊）確認是否為 DynaLab 的 TrueType 字體「標楷體」：

<p align="center">
  <img src="images/kaiu-info.jpg" alt="Mac Finder 檢視 kaiu.ttf 檔案資訊" width="380">
</p>

### 步驟 2：在 Mac 安裝字型並於「字體簿」確認

1. 在 Finder 直接點兩下 `kaiu.ttf`，預覽視窗點選「安裝」。
2. 打開 Mac 內建的「**字體簿（Font Book）**」，切到「我的字體」，確認出現「**標楷體**」。
3. 點開右側資訊欄可看到識別碼：系列名稱為「標楷體」、PostScript 名稱為 `DFKaiShu-SB-Estd-BF`（保持預設即可，原本系統的「標楷體-繁」也不用刪除）。

![Mac 字體簿安裝標楷體後的資訊畫面](images/font-book-dfkai.jpg)

### 步驟 3：完全關閉並重開 Chrome（重要）

等 Google 文件顯示已儲存後，**務必按 `⌘Q` 完全結束 Chrome**（只關閉分頁或視窗不會重新載入剛裝好的系統字型），再重新打開原本的測試文件。

不用回 Windows 重打，也不用重新套用格式，原本設成標楷體的那行字會直接恢復成楷書筆畫，選單裡也會出現「標楷體」：

![在 Google 文件中比較 Arial 黑體與 Windows 標楷體的顯示結果](images/docs-test-result.png)

---

## 進階驗證與常見疑問

### 1. 想自己確認 Google 文件背後記的是 `DFKai-SB`？

Google 文件的編輯區是透過 Canvas（畫布）繪製文字，所以直接在編輯頁按 F12 打開開發人員工具，選不到文字本體的 CSS `font-family`。

想親自驗證的話，可以用這個簡單做法：
1. 在 Google 文件點選「**檔案 → 下載 → 網頁（.html，壓縮檔）**」。
2. 解壓縮後，用 Chrome 打開裡面的 `index.html`。
3. 在標楷體的文字上按右鍵選「**檢查**」：
   - 在 **Elements → Styles** 可以看到這段文字指定的 `font-family: "DFKai-SB"`。
   - 在 **Computed → Rendered Fonts** 可以看到瀏覽器在這台電腦上實際拿來繪製的字型。

![在匯出的 HTML 網頁上用 Chrome 開發人員工具檢查 font-family 與 Rendered Fonts](images/inspect-html.png)

### 2. 那我裝「全字庫正楷體」或其他免費楷體也能在 Google 文件選嗎？

**不行。** 我在同一台 Mac 上同時裝了「全字庫正楷體」（英文系列名稱 `TW-Kai`），甚至直接透過 Google Docs API 強行把文件裡的文字字型寫成 `TW-Kai`，確認檔案確實存進去了，但回到 Chrome 打開 Google 文件時，畫面依然退回黑體：

| 文件指定的系列名稱 | 在 Mac 的 Chrome 開啟 Google 文件結果 |
| --- | --- |
| `Arial` | 中文退回預設黑體（對照組） |
| `TW-Kai`（全字庫正楷體） | 即使本機有裝、文件有記，編輯器依然顯示黑體 |
| `DFKai-SB`（標楷體） | 正常顯示楷書筆畫，且出現在字型選單中 |

這點滿值得記下來的：**「電腦有裝字型」、「文件記得名稱」、「Google 文件願意支援並拿它渲染」是三件獨立的事。** 只有 `DFKai-SB` 落在 Google 文件支援的系統中文字型清單內，因此在 Mac 補裝這一套才會真正生效。

---

## 參考資料

- [Microsoft 字型資料：DFKai-SB](https://learn.microsoft.com/zh-tw/typography/font-list/dfkai-sb)
- [Windows 11 繁體中文補充字型清單](https://learn.microsoft.com/en-us/typography/fonts/windows_11_font_list#chinese-traditional-supplemental-fonts) · [微軟補裝缺失字型步驟](https://learn.microsoft.com/zh-tw/windows/deployment/windows-missing-fonts)
- [微軟字型授權說明](https://learn.microsoft.com/en-us/typography/fonts/font-faq#redistribution-and-extended-rights) · [華康產品授權詢問](https://www.dynacw.com.tw/support/support_contact.aspx)
- [Apple 官方說明：在 Mac「字體簿」安裝字體](https://support.apple.com/zh-tw/guide/font-book/fntbk1000/mac)
- [Google Workspace Updates：Google Docs Canvas 渲染架構說明](https://workspaceupdates.googleblog.com/2021/05/Google-Docs-Canvas-Based-Rendering-Update.html)
- 延伸閱讀：[松禧老師整理的 Google 文件中文字型](https://sunghsi-teach.blogspot.com/2019/10/google-google-9.html)
