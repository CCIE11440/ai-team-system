# 成員小人圖 — 完整生圖規格（member-figures）

本文件是部署包的補充規格，專門描述儀表板七位成員的「小人圖」怎麼產出一模一樣的味道。
原 `dashboard-spec.md` 第 9 節寫的是「單一角色＋純色背景」，與原版實際上線的圖不符——**實際上線的是「日式微型黏土場景（diorama）」：每位成員一間小小的工作室房間，黏土小人在裡面工作**。本文件以實際上線的七張圖為準，逐張拆解；照本文件生圖，七張並排時就是原版的家族感。

**稱謂原則**：本文件只用 **AI1–AI7** 通用編號＋功能原型稱呼成員，不出現任何真實產品名、團隊代號或內部資訊。部署時，**由每位部署者自己的 AI 把自家成員對應到 AI1–AI7 的模板位置（template mapping，見第 5 節）**，不需要知道原版成員是誰。

## 1. 共通風格（七張共用，先記住這組 DNA）

七張圖的共通點，缺一不可：

• **形式**：日式微型黏土場景（Japanese miniature clay diorama）——一個開放式娃娃屋房間盒（open-front dollhouse room box），從正面略帶俯角看進去，房間有地板、兩面牆、窗戶與書架，全部是手作黏土質感。
• **主角**：一位 rounded chibi proportions 的黏土小人，正在做他那份工作的招牌動作；多數採**背影或四分之三背影**入鏡（看著他工作，而不是看著鏡頭擺拍）。
• **固定班底**：每間房間都有一隻**睡覺的貓**、盆栽與垂藤、書架或層板、至少一盞亮著的暖色燈。
• **色調**：每位成員一個主色盤（見第 3 節），房間的牆面、家具與配件都染上該成員的色盤；整體 pastel＋暖光，不要高飽和刺眼色。
• **光線**：暖色室內光為主（桌燈、壁燈、串燈），窗外景色依成員氛圍分日景／黃昏／夜景。
• **螢幕內容**：螢幕可以出現圖表、程式碼色塊、UI 卡片等「抽象圖形」，但**不得出現可讀的文字**（圖表無字、程式碼只有色塊、UI 只有圖形與線條）。
• **裁切**：總覽列用 object-cover 裁切、詳細頁用 16:9 呈現；主角與主要工作物件放在畫面中央帶，不要貼邊。原版橫式、直式都有（直式在總覽裁切後一樣成立），但新產建議統一橫式 16:9。

**Base style prompt（七張共用，原文照用）：**

```text
Japanese miniature clay diorama, handmade polymer clay texture, open-front dollhouse room box interior, cozy tiny studio room, rounded chibi clay character working at a desk seen from behind, sleeping cat, potted plants and trailing vines, wooden bookshelf, warm glowing desk lamp, window with a scenic view, soft matte finish, pastel color palette, warm cinematic lighting, high detail
```

**Negative prompt（七張共用，原文照用）：**

```text
no photorealistic, no flat vector, no readable text, no letters, no words, no watermark, no harsh shadows, no cluttered mess, no people looking at camera
```

生圖方式：每位成員的完整 prompt ＝ Base style prompt ＋ 該成員的 Scene prompt（第 3 節）＋ 該成員色盤。Negative prompt 七張相同。

## 2. 驗收（七張並排自查）

• 七張並排：黏土質感（soft matte）、小人比例（rounded chibi）、光影溫度（暖光）三項一致。
• 每張都數得到：小人（工作中、背影為主）、睡貓一隻、植物、亮著的燈、窗戶——少一樣就重出。
• 螢幕與書本上沒有任何可讀文字；出現字母或假字就重出。
• 色盤對位：每張的主色要一眼對得上該成員（見第 3 節），兩位同色系成員（AI1 與 AI5）靠「工作主題」區分（錄音 vs 程式雙螢幕），不要把兩間房做成同一間。

## 3. 七位成員逐張規格（原版範例）

部署時成員可以換成你自己的名單，但**每位成員都要照這個格式寫滿一整段 Scene prompt**：房間主題、主色盤、小人外觀與動作、招牌物件、窗外景色、貓的位置。原版七位如下，照抄即可重現原版。

### 3.1 AI1（總管型）— Podcast 錄音工作室

• 色盤：terracotta orange＋cream（陶土橘主調）
• Scene prompt：

```text
a tiny podcast recording studio, chibi girl with dark brown bob hair in a low side bun, cream knit sweater, black over-ear headphones with orange accents, writing on paper at a wooden desk with a silver laptop and a professional broadcast microphone on a boom arm, large round window with a countryside rooftops view, wall calendar, tall bookshelf with books, a small record player and a white cat figurine, orange desk lamp, audio mixer, warm daylight, an orange-and-white cat sleeping on a floor cushion
```

### 3.2 AI2（繪畫型）— 畫室

• 色盤：mint green＋natural wood（薄荷綠主調）
• Scene prompt：

```text
a tiny painter's art studio with mint green walls, chibi girl with a brown top bun, cream blouse and sage green cross-back apron, sitting on a stool painting a seaside landscape with cherry blossoms and a small red torii gate on a large canvas on a wooden easel, holding a paint palette, work table with paint tubes, brush jars and watercolor palettes, framed landscape paintings on the wall, small photos hanging on a string, big window with green hills view, a tabby cat sleeping on a green floor cushion
```

### 3.3 AI3（影像型）— 影像工作室

• 色盤：lavender purple（薰衣草紫主調，黃昏氛圍）
• Scene prompt：

```text
a tiny video production studio in lavender purple dusk tones, chibi boy with dark hair wearing a purple hoodie and headphones, kneeling behind a cinema camera on a tripod filming a large monitor that shows an anime-style seaside scene, shelves with film reels, a clapperboard and vintage cameras, a purple director's chair, glowing studio lights, warm string lights, a strip of film on the wooden floor, two cats sleeping on cushions
```

### 3.4 AI4（財經型）— 財經辦公室

• 色盤：deep navy blue（深海軍藍主調，夜景氛圍）
• Scene prompt：

```text
a tiny finance office at night in deep navy blue tones, chibi character with dark navy hair seen from behind, sitting at a wooden desk with two monitors showing rising stock charts with glowing lines and bars, a calculator, glass jars and stacks of gold coins, a small safe, a piggy bank and a globe on the shelf, coffee mugs, a window with a night city and river view, warm desk lamp light against the dark blue room, white cats sleeping on the shelves
```

### 3.5 AI5（程式型）— 程式工作室

• 色盤：terracotta orange＋cream（與 AI1 同色系，靠主題區分：這間是寫程式的）
• Scene prompt：

```text
a tiny programmer's studio in terracotta orange and cream tones, chibi girl with dark brown hair in a low bun, cream knit sweater, black over-ear headphones with orange accents, seen from behind coding at a desk with two monitors and a laptop showing colorful code blocks on dark screens, large round window with a countryside rooftops view, tall bookshelf with books and a white cat figurine, orange desk lamp, sticky notes and sketch papers on the desk, an orange-and-white cat sleeping on a floor cushion
```

### 3.6 AI6（設計型）— 設計工作室

• 色盤：teal＋cream（藍綠主調，黃昏暖光）
• Scene prompt：

```text
a tiny UI design studio in teal and cream tones, chibi character with short wavy brown hair and a cream knit sweater, seen from behind working at an L-shaped wooden desk with a monitor and a laptop showing soft rounded UI design mockups with simple shapes and a star icon, a smartphone lying on the desk, teal desk lamp, clay mountain relief artwork on the wall, warm string lights, dusk town view from the window, cats sleeping on the windowsill and on floor cushions, a round cat-shaped cushion on the rug
```

### 3.7 AI7（書房型）— 夜間書房

• 色盤：deep teal green（深藍綠主調，夜晚氛圍）
• Scene prompt：

```text
a tiny evening study room in deep teal green tones, chibi boy with dark wavy hair wearing a cream hoodie, seen from behind working on a laptop at a wooden desk, black desk lamp with warm light, a steaming mug, an open notebook and a smartphone on the desk, a small aroma diffuser with visible mist, warm string lights, a window with a night city view and a lit candle on the sill, cat-shaped planters on the bookshelf, a grey-and-white cat sleeping curled on a floor cushion, slippers on a woven rug
```

## 4. 換成你自己的成員時

• 保留第 1 節的 Base style 與 Negative 原文不要改；每位新成員寫一段自己的 Scene prompt，六個要素寫滿：房間主題、主色盤、小人外觀與招牌動作、招牌物件（3–5 件）、窗外景色、貓的位置。
• 色盤七位互不相同，且與該成員在儀表板上的品牌色同色系（品牌色見 `dashboard-spec.md` 成員原型表）。
• 同產品多位成員（如 AI1、AI6、AI7 同屬一個產品家族）可以同色系，但房間主題與招牌物件必須不同，一眼分得出誰是誰。

## 5. 對應表（Template Mapping）— 部署者自己的 AI 來對

本文件的 AI1–AI7 是**模板位置**，不是任何真實成員。部署時，**由部署者自己的 AI 把自家成員逐一對應進來**，對應完成後，所有規格文件裡的 AI 編號就自動指向你家的成員：

| 模板 | 功能原型 | 關鍵特徵 | 你的成員（自行填寫） |
| --- | --- | --- | --- |
| AI1 | 總管型 | 單窗＋餘額制額外額度；團隊的 PM | |
| AI2 | 繪畫型 | 單窗（或雙窗）；負責製圖 | |
| AI3 | 影像型 | 單窗；負責影片與研究 | |
| AI4 | 財經型 | 單窗；負責資產與金融 | |
| AI5 | 程式型 | 雙池（金額制免費池＋方案每週窗）；負責大型程式與硬任務 | |
| AI6 | 設計型 | 新成員；產能支援 | |
| AI7 | 書房型 | 新成員；產能支援；初始可為待回報 | |

• 成員數不必剛好七位：少於七位就只用前段編號，多於七位往後編（AI8、AI9…），原型特徵照你家成員的實際分工對。
• 對應只看「功能與額度型態」，不看產品品牌：你家負責製圖的那位就是你的 AI2，不管它是哪家的產品。
• 對應表填好後，生圖照第 3 節對應編號的 Scene prompt 產出；你家成員的房間主題想換也可以，但六要素（主題、色盤、小人、招牌物件、窗景、貓）要寫滿，家族感才不會散。
