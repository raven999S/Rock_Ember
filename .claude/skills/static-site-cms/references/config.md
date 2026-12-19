# `cms.config.json`

放在後台資料夾（與 `index.html` 同層）。所有 selector 都是標準 CSS selector，在**被編輯的網頁**上比對。

```jsonc
{
  "siteName": "我的網站",          // 顯示在後台左上角與分頁標題
  "siteRoot": "../",               // 後台 → 網站根目錄的相對路徑
  "pages": [                        // 可編輯的頁面（路徑相對網站根目錄）；轉址頁不要放
    { "path": "index.html", "label": "首頁" },
    { "path": "about/index.html", "label": "關於" }
  ],
  "assetsDir": "img",              // 新上傳圖片放哪（相對網站根目錄）

  "text": [".tag", ".btn"],        // 額外視為「文字區塊」的 selector（預設已含 h1–h6、p、li、a、span、button…）
  "locked": ["#clock", ".ticker"], // 永遠不能編輯（JS 會改寫或產生的區域）。script/style/svg/表單元素等已內建鎖定

  "repeat": [                       // 可上移／下移／複製／刪除的區塊，順序 = 判斷優先度無關，選取時會列出所有符合的祖先
    { "selector": ".card", "label": "卡片", "title": "text:h3",
      "linked": [".nav a[href=\"#{id}\"]"] },               // 刪除時一併刪掉指向它的元素（{id} = 這個區塊的 id）
    { "selector": "dl.spec > dt", "label": "欄位", "span": 2 },  // span: 一個單位包含後面幾個兄弟（dt+dd）
    { "selector": "p", "label": "段落" }
  ],

  "fields": [                       // 選到元素（或其祖先）時，右側出現的屬性輸入框
    { "selector": ".win", "attr": "data-title", "label": "視窗名稱" },
    { "selector": "time", "attr": "datetime", "label": "日期（機器可讀）" },
    { "selector": "img.hero", "attr": "title", "label": "滑鼠提示", "type": "textarea" }
  ],

  "inline": [                       // 文字卡片上的按鈕：在游標位置插入小圖（例如像素 GIF），原檔上傳不壓縮
    { "label": "👾 像素圖", "html": "<img class=\"pixel\" src=\"{src}\" alt=\"\" width=\"{w}\" height=\"{h}\">",
      "sizes": [[48, 48], [96, 48]] }                          // sizes：尺寸不符時只提醒、仍會插入
  ],                                // 網站端記得加 img.pixel { image-rendering: pixelated; } 之類的樣式

  "wraps": [                        // 文字卡片上的按鈕：把選取的字包進一個元素（例如滑鼠移上去的補充說明）
    { "label": "💬 補充說明", "name": "補充說明", "selector": ".tip", "tag": "span",
      "attrs": { "class": "tip", "tabindex": "0", "data-tip": "補充說明文字" } }
  ],                                // selector 符合的元素選到時會出現「移除…」；它的屬性用 fields 編輯
                                    // fields 的 "type": "image" 會變成選圖按鈕（例如 data-tip-img）
                                    // fields 的 "type": "style" 編輯 style 屬性裡的一個 CSS 變數，即時預覽：
                                    // { "selector": ".hero", "type": "style", "prop": "--accent", "input": "color" | "range" | "text",
                                    //   "min": 0, "max": 1, "step": 0.05, "unit": "px", "default": "#fff", "label": "顏色" }
                                    // fields 的 "type": "bool" 把布林屬性做成勾選框，例如 { "selector": "details", "attr": "open", "type": "bool", "label": "預設展開" }
                                    // 編輯模式下 <details> 一律展開以便編輯，收合的會標「（發佈後預設收起）」

  "outline": [                      // 左側「頁面結構」；點了會捲過去並解除隱藏
    { "selector": "section[id]", "label": "text:h2", "reveal": ".body" }
  ],

  "inserts": [                      // 選取元素後，右側「在這後面插入」的按鈕
    { "label": "圖片", "image": true, "into": "article, .content",   // image：先選圖檔；{src} {alt} {w} {h} 會自動填入
      "html": "<figure><img src=\"{src}\" alt=\"{alt}\" width=\"{w}\" height=\"{h}\" loading=\"lazy\"><figcaption>圖片說明</figcaption></figure>" },
    { "label": "兩張並排", "images": 2, "into": "article, .content",   // item：每張圖套一次，合併放進 {items}；選檔可多選，images = 上限
      "html": "<div class=\"row\">{items}</div>", "item": "<figure><img src=\"{src}\" alt=\"{alt}\" width=\"{w}\" height=\"{h}\"></figure>" },
    { "label": "段落", "into": "article, .content", "html": "<p>新的段落</p>" }
  ],                                // into：新元素的父層必須符合的 selector；從選取處往上找第一個合格的位置，插在它後面

  "create": [                       // 左側「頁面結構」底部的「＋ 新增…」按鈕
    { "label": "章節", "prompt": "章節名稱", "defaultTitle": "新章節", "idBase": "sec-new",
      "into": "main", "before": "footer",                       // 放進 into；有 before 就插在那個子元素前面，否則放最後
      "html": "<section id=\"{id}\"><h2>{title}</h2><p>內容</p></section>",
      "also": [                                                 // 同時要加的附屬元素（導覽連結、選單項目…），格式同上
        { "into": "nav ul", "html": "<li><a href=\"#{id}\">{title}</a></li>" }
      ] }
  ],

  "github": { "owner": "me", "repo": "site", "branch": "main", "dir": "" },  // dir：網站在 repo 的子資料夾（例如 docs）
  "publish": { "default": "github" },   // folder | github | download（使用者第一次發佈時預選）
  "ui": { "theme": "site", "accent": "", "side": "right", "density": "comfy", "outline": true }
}
```

## `label` / `title` 格式

- `"attr:data-title"` — 取元素的屬性
- `"text:h2"` — 取元素內第一個符合 selector 的文字
- `"text"` — 取元素自己的文字
- 省略 — 用 `tag.class` 描述

## 選擇原則

- **text**：點擊時會往上找「最外層的連續文字區塊」——元素本身有文字、或符合 text selector，且子元素都是 inline（span、b、a、br…）。含 svg / video / 表單元素的不算。所以點 `<dd><span class="num">20</span> 歲</dd>` 的數字會編輯整個 `dd`。若某種卡片被整個當成一段文字（例如 `<a class="card">` 裡只有 inline 元素），把它內部的子元素加進 `text` 或把卡片本身加進 `locked` 再個別開放。
- **locked**：analyze.py「Selectors referenced」與「DOM writes」交叉比對；凡是 JS 會寫入文字或子元素的容器都鎖起來。只被 JS 切換 `hidden` / class 的元素**不用**鎖——那些執行時狀態本來就不會被存。
- **repeat**：從使用者角度命名（「作品」比「div.card」好）。巢狀沒關係，右側會由內而外列出每一層。只放真的會想增刪排序的東西；`p`、`li` 這類通用的放最後當備援。
- **outline**：預設隱藏的區塊（tab、modal、手風琴、視窗）一定要列，並用 `reveal` 指定內部也要解除 `hidden` 的元素；`<details>` 祖先會自動展開。

## 插入與新增

- `inserts` 與 `create` 的 `html` 要照抄網站裡同類元素的寫法（class、結構），新內容才會長得一樣。`{title}`、`{id}`、`{src}` 等變數會經過 HTML 跳脫。
- 網站 JS 若在載入時才綁定事件（例如點圖放大、視窗開關、選單），新插入的元素要發佈後重新整理才有作用；畫布上會先以靜態樣子顯示。所以 `create` 的 `also` 要把 JS 依賴的入口（按鈕、選單、`data-*` 屬性）一起加上，並在 `repeat` 用 `linked` 讓刪除時一起清掉。
- 新增的區塊、插入的元素會整段重新序列化（屬性順序、`data-x=""` 這類寫法可能和手寫的不同），其餘未動的原始碼仍逐字保留。

## 已知限制

- 複製出來的區塊是從原始碼複製（不帶執行時狀態），`id` 會自動加上 `-2` 之類的後綴避免重複。
- 被 JS 動態產生、原始碼裡不存在的內容（例如從 JSON 讀進來渲染的列表）無法用這個工具編輯；那種網站要改成編輯 JSON 資料檔。
- `<template>` 內容與 `<head>`（`<title>`、meta）不在畫布上編輯。`fields` 只會比對選到的元素與它在 `<body>` 裡的祖先。
