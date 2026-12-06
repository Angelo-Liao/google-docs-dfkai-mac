# 為什麼在 Windows 選了標楷體，同一份 Google 文件到了 Mac 卻變成黑體？

紀錄一下在 Windows 用 Chrome 開了一份 Google 文件，打了兩行字。第一行用 Arial，第二行從選單選「標楷體」。到了 Mac，我用 Chrome 打開同一份文件，就沒有標楷體了。明明 Mac 的「字體簿」裡明明有一套叫「標楷體-繁」的字型。但就是沒辦法像是 win 一樣直顯示在字型的選單。
網路上也有很多像是叫你改語言之類的方法，但都沒用，直接在 mac 中放入 win 的標楷體是最直接的方法，也可以解決兩個系統傳送 office 檔案時格式錯亂的一部份問題。蠻值得推薦的。這次就記錄下自己的一些操作步驟和概念框架，留作備用，有遇到同樣困境的人也可以參考？

線索藏在「標楷體」這三個字背後。Google 文件替第二行記下的名稱是 **`DFKai-SB`**，Mac 原有的「標楷體-繁」則叫 **`BiauKaiTC`**。等到 Mac 安裝了英文系列名稱確實是 `DFKai-SB` 的字型，再重開 Chrome，同一行文字就顯出楷書筆畫，連 Google 文件的字型選單也出現了「標楷體」。整個過程都不必回 Windows 重打那行字。

![同一句「這是一段測試文字，森林裡的種子」分別以黑體與 DFKai-SB 顯示。標楷體的撇和捺可見粗細變化。](images/font-comparison.png)

*圖 1｜依實測重排。下行使用 DFKai-SB 的實際字形；上行是用來比較筆畫的中文黑體。*

## 文件記得什麼？電腦又負責什麼？

想像我在第二行打了一個「林」。**文件**保存了「林」這個字，也記下這段文字指定的字型名稱。**字型檔**裡有「林」的筆畫形狀和字寬。開啟文件時，**Google 文件編輯器和瀏覽器**利用可用的字型，把字畫到螢幕上，這個過程叫作「渲染」。如果指定的字型用不到，畫面就可能換用其他字型；字還是「林」，筆畫卻變了。

有些字型可以由網路載入，有些是電腦已安裝、Google 文件也支援的系統字型。這次兩台電腦共用的是文件裡的名稱；Windows 的字型檔不會因為分享文件，就自動裝進對方的 Mac。[Google 文件的字型規格](https://developers.google.com/workspace/docs/api/reference/rest/v1/documents#WeightedFontFamily)

| 你在哪裡看到 | 這次的值 | 它的用途 |
| --- | --- | --- |
| Google 文件的字型選單 | 標楷體 | 繁體中文介面顯示給人看的名稱。 |
| 文件格式的 `fontFamily` | `DFKai-SB` | 這段文字指定的字型家族。英文名稱也能指一套中文字型。 |
| 檔案總管或 Finder | `kaiu.ttf` | 裝著字形資料的檔案。`.ttf` 是 TrueType 字型檔的副檔名。 |
| Mac 字體簿的「PostScript 名稱」 | `DFKaiShu-SB-Estd-BF` | 這份字型中某個具體字樣的識別名稱。它可以和系列名稱不同，保留原值即可。 |

「標楷體」和 `DFKai-SB` 都寫在同一份字型檔裡，分別是中文和英文系列名稱。字體簿用中文顯示其中一個，Google 文件則可以用另一個來記錄格式。這也解釋了為什麼光改檔名沒有用。[Microsoft 字型資料](https://learn.microsoft.com/zh-tw/typography/font-list/dfkai-sb) · [OpenType 字型命名表](https://learn.microsoft.com/en-us/typography/opentype/spec/name)

## 自己做一次兩行測試

**先在 Windows 建立對照。** 在一份空白 Google 文件裡，把「這是一段測試文字，森林裡的種子。」打兩次。第一行選 Arial，第二行選「標楷體」。等文件儲存，再用 Mac 的 Chrome 開啟同一份文件。先看「林」字的筆畫，再把游標分別點進兩行，看工具列的字型名稱。第一行的 Arial 是文件指定的名稱，實際繪製中文時仍可能使用另一套中文字型。

### Windows 11 找不到「標楷體」

1. 開啟「控制台 → 外觀及個人化 → 字型」，搜尋「標楷體」。也可以在檔案總管網址列輸入 `C:\Windows\Fonts`。
2. 找不到時，到「設定 → 系統 → 選用功能 → 檢視功能」，搜尋「繁體中文」或 **Chinese (Traditional) Supplemental Fonts**，勾選後按「下一步」，再按「新增」或「安裝」。部分 Windows 11 版本把「選用功能」放在「應用程式」下；直接在設定裡搜尋「選用功能」也可以。
3. 安裝完成後，回到字型清單確認「標楷體」，重新開啟 Chrome，再看 Google 文件的選單。

Windows 11 把 `DFKai-SB` 列在「繁體中文補充字型」。在台灣買的 Windows 電腦很常見這套字型，是否已安裝仍取決於語言和選用功能設定。[Windows 11 字型清單](https://learn.microsoft.com/en-us/typography/fonts/windows_11_font_list#chinese-traditional-supplemental-fonts) · [微軟的補裝步驟](https://learn.microsoft.com/zh-tw/windows/deployment/windows-missing-fonts)

### Mac 有「標楷體-繁」，第二行卻仍像黑體

先在 Mac「字體簿」搜尋「標楷體」。如果只看到「標楷體-繁」，打開資訊面板的「識別碼」看看。本次 Mac 上這套字型的 PostScript 名稱是 `BiauKaiTC-Regular`，而 Windows 文件指定的是 `DFKai-SB`。另外也可到 Google 文件「檔案 → 語言」確認文件語言；這次測試本來就設為「中文（台灣）」。

**先確認你取得的字型授權允許裝在這台 Mac。** 微軟將 Windows 版 `Kaiu.ttf` 的著作權列為 DynaLab（華康），其 Windows 字型授權說明也限制把系統隨附字型複製到其他電腦或伺服器。「兩台都是自己的」和「不用 GitHub，改用隨身碟」都不會改變這項條件。只有 Windows 隨附版本時，可向華康確認是否提供 Mac 桌面使用授權，以及產品的英文系列名稱是否正是 `DFKai-SB`。[微軟字型授權說明](https://learn.microsoft.com/en-us/typography/fonts/font-faq#redistribution-and-extended-rights) · [華康產品授權詢問](https://www.dynacw.com.tw/support/support_contact.aspx)

手上已有可在 Mac 安裝的字型檔，就可以這樣做：

1. 如果檔案在另一台電腦，把**這份已獲授權的安裝檔**複製到隨身碟或外接硬碟，退出硬碟後接上 Mac。若檔案已在 Mac 的「下載項目」，直接進下一步。
2. 在 Finder 按兩下字型檔，預覽後按「安裝」。打開「字體簿」確認新字型已出現。原有的「標楷體-繁」可以保留，PostScript 名稱也不用改。
3. 等 Google 文件顯示已儲存，按 **⌘Q** 完全結束 Chrome，再重新開啟同一份測試文件。直接觀察原來的第二行，先別重新指定字型。這樣就能看出，安裝字型後，同一行文字的筆畫有沒有跟著改變。

[Apple 字體簿安裝說明](https://support.apple.com/zh-tw/guide/font-book/fntbk1000/mac)

## 想自己查出英文名稱？用 Chrome 就能做

平常只想知道這段選了什麼字型，點進文字看 Google 文件工具列就好。如果想看見 `DFKai-SB` 這串英文，可以先把文件下載成**網頁副本**，不必發布到網路，也不用寫程式。

**HTML** 是描述網頁內容與結構的文字格式。網頁可以把一小段文字放進一個元素（element），例如用 `<span>` 和 `</span>` 標出「森林」兩個字。**CSS** 則描述它的外觀。下面把這次匯出的內容簡化成一行，方便看懂：

```html
<span style="font-family: 'DFKai-SB'">森林</span>
```

`span` 圈出套用範圍，`style` 放外觀設定，`font-family` 指定字型家族。瀏覽器仍要找到可用的字形，才能把「森林」畫出來。

![操作示意：在匯出網頁的「林」字上按右鍵選「檢查」，用 Styles 查看 font-family，再用 Computed 的 Rendered Fonts 查看實際字型。](images/inspect-html.png)

1. 在 Google 文件選「檔案 → 下載 → 網頁（.html，壓縮檔）」。解壓縮後，用 Chrome 開啟其中的 HTML 檔，本次匯出叫作 `index.html`。
2. 在第二行的「林」上按右鍵選「檢查」。右側的 **Elements（元素）** 會定位到包含那段文字的元素。在 **Styles（樣式）** 找 `font-family`，這份文件第二行是 `DFKai-SB`，第一行是 `Arial`。
3. 要追查實際顯示，再看 **Computed（計算結果）→ Rendered Fonts（實際渲染的字型）**。同一元素若包含中英文，可能列出多套字型。這裡查的是**匯出網頁在你這台電腦上**的結果。

我一開始直接在 Google 文件編輯頁打開 F12，選到一個 `<meta>` 元素，看見 `Roboto, Helvetica, Arial…`。那是網頁資訊元素繼承的樣式。Google 文件的正文使用 Canvas（可把它想成由程式畫字的畫布），所以在編輯頁點一個字，和在匯出的 HTML 上點同一個字，會檢查到不同的東西。[Google 對 Canvas 的說明](https://workspaceupdates.googleblog.com/2021/05/Google-Docs-Canvas-Based-Rendering-Update.html) · [MDN 的 font-family 說明](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/font-family)

## 那我喜歡的「全字庫正楷體」也能這樣用嗎？

這台 Mac 同時裝有全字庫正楷體，它的英文系列名稱是 `TW-Kai`。我在同一份測試文件放入三組一模一樣的「永林種」，分別指定 Arial、TW-Kai 和 DFKai-SB。這次直接透過 Google Docs API（讓程式讀寫文件的介面）設定字型，儲存後再讀回，確認中間那組確實記成 `TW-Kai`。

| 指定的系列名稱 | 在這台 Mac 的 Chrome 重新開啟 Google 文件 |
| --- | --- |
| `Arial` | 中文顯示為黑體，作為對照。 |
| `TW-Kai`（全字庫正楷體） | 顯示和第一組相同的黑體筆畫。 |
| `DFKai-SB`（標楷體） | 撇、捺顯出楷書筆畫，和前兩組清楚可辨。 |

這是整個實驗最有趣的地方：**電腦已安裝、文件記得名稱、編輯器真的用它畫字，是三件可以分開驗證的事。** 標楷體這次三項都對上了。全字庫正楷體前兩項成立，到了編輯器這一步卻用了替代字型。下次遇到「同一份文件怎麼長得不一樣」，我會先留一行對照文字，再看看差異出在哪一步。

延伸閱讀：[松禧老師整理的 Google 文件中文字型](https://sunghsi-teach.blogspot.com/2019/10/google-google-9.html)。留言裡也有讀者碰過標楷體消失，適合和這次的跨平台實測對照。
