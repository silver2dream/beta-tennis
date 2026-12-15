# 玩家流程

**Status**: Plan
**Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76，以及尚未由 owner 回答的假設 A20、A22 逐條對照，並對照 docs/ux/controls-and-game-feel.md。尚無實作，沒有任何內容對照過程式碼或實測數據。狀態與列舉名稱依規劃議定的清單引用，尚未對照 docs/product、docs/engineering 與 docs/qa 的文件本身
**Owner**: user-advocate

## 1. 範圍與讀法

本文件寫玩家從開啟網頁到打完第一場、再到下一場的每一步：看到什麼、做什麼、失敗時發生什麼、哪個遙測事件記下它。目標玩家用桌機瀏覽器，只用鍵盤。玩家可見文案有繁體中文與英文兩份（D66，§2.5）。

- **關卡欄**：該列從哪個里程碑起出現（D10）。按鈕在所屬關卡之前不出現；M1 的組建不依賴關卡較後的列。
- **步驟（狀態）欄**：只用協定已定的名稱。
  - 房間與對局狀態：lobby、loading、countdown、playing、frozen、ended。
  - token 狀態：idle、queued、offered、in_room、in_match。
  - end_reason 與 join_result 的值由 docs/engineering 的協定文件列舉。
  - 協定沒有的畫面（標題、主選單）標「—」。
  - 狀態怎麼轉換以協定為準，本表只標玩家所在的畫面對應哪個狀態。值還沒列舉的寫「待列舉」，不自創名稱；名稱在協定列舉中查不到時，文件檢查（CI）就失敗。
- **遙測欄**：事件與欄位定義在 docs/qa 的遙測 schema；遙測送到 M1 起就有的收集端（D17(3)）。
- **案例**：每一列都要有 docs/qa 的案例編號才能定稿。目前沒有任何一列配到號，所以本表全部是草稿（§7-1）。
- **文案**：表中以 T 編號引用 §4 的文案表，不在表裡重寫字串。
- **可玩預覽**（D67）只含 M1 列的一部分：單打對 AI Easy、Normal，硬地。預覽沒有的列就不出現，不用假畫面代替。

## 2. 全域規則

### 2.1 鍵盤

- 所有畫面只靠方向鍵、Enter、Esc 就能走完；滑鼠可用但不必要。
- 每個畫面只有一個主按鈕，進畫面時已聚焦，按 Enter 就是它。破壞性選項（離開比賽、確定離開）從不是預設焦點。
- Esc 是「返回上一層」。對局中 Esc 只開選單，不直接離開。
- 遊戲按鍵的讀取規則見 controls-and-game-feel.md §3。「按任意鍵開始」不算修飾鍵與功能鍵（D15）。
- 按鍵配置在 docs/ux/controls-and-game-feel.md；文案裡的 {移動鍵}、{擊球鍵}、{發球鍵} 從它取值（controls §9）。
- 以上規則在每次畫面轉換時，由 L1 機械斷言（D56(3)）。

### 2.2 房碼輸入（D14、D15）

- 輸入先整理：全形轉半形、轉大寫、去掉空白與連字號；貼上整段網址時，只取 /r/ 後面的房碼。
- 只有字元全在字集內、長度等於協定常數時才自動送出，不用按 Enter。字集與長度是協定常數，畫面與文案不寫死。
- 字集外字元：在本機拒絕並顯示 T08，不送出，不計入錯誤嘗試限速。其他過長輸入：不送出，顯示 T09。
- 開啟 /r/房碼 連結本身不會加入房間；頁面載入後由客戶端送出加入。預覽爬蟲抓取網址不會加入，案例在 docs/qa。
- 闖房防護是偵測加處置：房主看得到加入者暱稱，並可移出。玩家可見文案與 docs/ux 的文件都不寫「已防止闖房」。
- 配對器重啟期間加入有效房碼，不回 wrong_code、不計入限速，顯示 T68；這段期間也不發新房碼（D41）。

### 2.3 等待與離開

- 等候室（lobby）與佇列（queued）沒有 AFK 計時，分頁隱藏本身不算 AFK；AFK 與逾時只在對局中（playing）判定。
- Esc 的「離開比賽」是立即判負，畫面上明寫（T39、T40）。直接關分頁不是立即判負，走凍結與重連預算（D6、D11）。任何文案都不得承諾「對手離開會立刻結束」。
- 對手斷線的倒數畫面上，等待方的「不等了」只出現在無評分的房碼局（D11）。排位賽與休閒自動配對沒有這顆鈕，倒數結束一律依重連預算判定。
- 比賽已由模擬決定之後才離開或斷線，勝負不變，離開者也不受罰；同一 tick 內雙方都離開，作廢且不罰（D51，E7、P11）。

### 2.4 凍結與重打（D12）

- 凍結時，進行中的那一分作廢；恢復後從發球重打，比分與局數不變，畫面顯示 T45。
- 恢復的條件：分頁可見、收到伺服器快照並送出 resync_ack 之後，才開始恢復倒數。自己重連後顯示 T50，走同一段倒數。
- 伺服器自己停頓造成的作廢與玩家無關：不扣預算、不計次數、不判失分，雙方看到 T48。
- 一方停滯超過 G tick、但還沒到凍結門檻時，進行中那一分同樣作廢重打，並計入該槽位的作廢上限（D36，P15）。
- 靜默門檻、停滯門檻 G、重連預算與次數、每槽位免費上限、恢復倒數秒數都是設定值，定義在 docs/product/vision-and-scope.md §5.4 與 docs/engineering；文案裡的數字由設定值注入。

### 2.5 文案規則

- 每則 ≤2 句；繁中 ≤30 字，英文 ≤60 字元（起始值，由 architect 以畫面版面驗證不會破版），都以占位符展開後計算（D66(3)）。第一句說發生了什麼，並說明是否與玩家有關。每則只有一個主按鈕，且已聚焦。錯誤碼只放在可展開的小字裡，小字另附一句原因說明。
- 玩家被擋時，一定要看到原因與出路（D5）；文案不怪玩家。
- RTT 上限、品質燈、倒數、重連次數等數字由設定值注入，不寫死在字串裡（D16）。
- 全部字串以 T 編號引用；按鍵與擊球相關的 K 編號在 controls-and-game-feel.md。訊息資源表繁中、英文各一份，編號一一對應；缺任一語言就擋合併，L0 檢查對兩個語言各跑一次（D56(2)、D66(3)）。
- 英文用短句、主動語態，不用俚語，讓不以英文為母語的亞洲玩家也讀得懂。英文沒有母語者審稿，gate 報告寫「英文文案未經母語審稿」（D66(6)）。
- **顯示語言**只看瀏覽器語言清單（navigator.languages）：
  - 清單裡有任何 zh 開頭的語言，或取不到語言：顯示繁體中文。
  - 清單裡沒有中文：顯示英文。
  - 不用 IP 判斷地區。
  - 網址參數 ?lang=zh-Hant 或 ?lang=en 可以覆蓋；房碼連結不帶語言。
  - 沒有遊戲內語言開關（D66(1)(2)）。
- 判錯的玩家（例如瀏覽器是英文介面的台灣玩家）要自己改網址或瀏覽器語言，這是接受的代價（D66(2)）。

### 2.6 首次體驗與 UX 目標

- 新玩家載入完成後，按一個鍵就進球場，沒有主選單、登入、教學頁；暱稱自動產生，之後可在主選單修改（D10、D73）。
- 「點開到第一球 p90 ≤30 秒、必要按鍵 1 次」是 UX 目標，不是放行條件，也不放進玩家可見文案。放行值由 product-owner 與 skeptic 在 M1 試玩前鎖定（docs/product/vision-and-scope.md §11）；鎖定前本文件只寫「目標」。
- 「必要按鍵 1 次」成立的前提是首場由 AI 先發球：首場 AI 先發，第 2 局輪到玩家，再來一場時換人先發。這不算 vision §2「各模式相同」的例外；在先發方優勢的數字出來前為暫定（D29(5)，§7-4）。
- 首場賽制與所有模式相同（vision §2），固定硬地，不選場地（D65(3)）。M1 用遙測看首場的完成率與離開時間點，由 product-owner 決定要不要縮短（D10）。

## 3. 流程表

### 3.1 新玩家首場（沒帶連結）

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| N1 | M1 | 載入（—） | 載入進度條，沒有選單（載入門檻見 vision §8.3） | 等待 | 載入或解碼失敗：T01，主按鈕「重試」。沒有 WebGL2，或偵測為軟體渲染：T66，不進單機、佇列或房；從 /r/ 連結進來的算開賽前失敗，不罰（D47(1)） | first_serve_ms 起點（定義見 docs/qa）；join_result=load_timeout 或 no_webgl2 |
| N2 | M1 | 標題（—） | T02 | 按任意鍵；這一鍵同時解鎖音效 | 按到修飾鍵或功能鍵：沒反應、不提示 | — |
| N3 | M1 | 進場（countdown） | 直接進球場（硬地），對手是 AI Easy。角落顯示自動產生的暱稱。首場由 AI 先發球，第 2 局輪到玩家（D29(5)）。提示第 1 段 T03 | 用 {移動鍵} 移動 | — | match_started、first_serve_ms |
| N4 | M1 | 打球（playing） | 提示第 2 段 T04；每段做對一次才換下一段 | 球靠近時按 {擊球鍵} | — | rally_len |
| N5 | M1 | 打球（playing） | 第一次成功擊球後，第 1、2 段淡出。輪到玩家第一次發球時出現第 3 段 T05，成功發球後淡出 | 按 {發球鍵} | — | match_progress（只在局間送出） |
| N6 | M1 | 打球（playing） | 按 Esc：球賽暫停，選單主按鈕「繼續比賽」、次按鈕「離開」，文案 T07。離開後回主選單（H1） | Esc；選「離開」 | — | match_completed（completed=false、end_reason=left_first_match，帶離開當下的局與分階段） |
| N7 | M1 | —（無畫面） | 首場中直接關分頁 | — | 不處理 | 最後一筆 match_progress；有 match_started 而沒有 completed=true，即算未完成 |
| N8 | M1 | 結束（ended） | 結果畫面，版面見 E1。主按鈕「再來一場」（仍是 AI Easy，換人先發），次按鈕「回主選單」 | Enter 再打；Esc 回主選單 | 延後載入的角色失敗：改用已載入的角色，不擋下一場（D47(3)） | match_completed、rematch_clicked |
| N9 | M2 起 | 結束（ended） | 首場結果的次按鈕換成「找朋友一起玩」，「回主選單」退為第三個 | 按下：一步建房並複製邀請連結，進入 R1 | 複製失敗：T17 | — |

### 3.2 主選單

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| H1 | M1 | 主選單（idle） | 「對 AI」（Easy、Normal、Hard）、場地（T74）與「暱稱」。預設焦點在上次玩的模式；場地預設為上次所選，第一次是硬地，用左右鍵切換，只列出已啟用的場地（D65(3)） | 回訪玩家按一次 Enter 再打；可改暱稱 | 暱稱被拒：T64，保留原暱稱（D73(2)） | — |
| H2 | M2 | 主選單（idle） | 新增「找朋友」：房碼欄已聚焦，旁邊有「建立房間」鈕 | 輸入房碼，或建立房間 | 見 R3。建房失敗：T69；配對器重啟中：T68（D41） | — |
| H3 | M3a | 主選單（idle） | 新增「快速對戰」，固定硬地（D65(3)）。功能開關關閉時入口不隱藏，下方顯示 T75（D76(2)） | Enter，進入 Q1 | 入口關閉時，下方給「對 AI」「找朋友」；其餘見 Q1 | — |
| H4 | M3b | 主選單（idle） | 新增「排位賽」。未滿解鎖場數顯示 T38，功能開關關閉時也顯示 T38（D76(2)），兩種情況都不隱藏入口。進入前顯示 T37 並要求確認 | 確認後進入 Q1 | 未開放時，入口下方給「對 AI」「找朋友」 | — |

### 3.3 房碼（朋友局）

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| R1 | M2 | 房主等候（lobby） | 球場就是等候室，可移動、對空氣揮拍。畫面上有大字房碼、「複製邀請連結」、場地 T74（房主在倒數前可換，朋友端同步顯示）、對方狀態 T19、連線品質燈 T18 | 按「複製邀請連結」，按下後顯示 T16 兩秒 | 剪貼簿不可用：T17，並把連結文字選取起來 | — |
| R2 | M2 | 房主等候（lobby） | 品質燈只警告，不擋進場；顏色旁一定有文字。門檻讀 RTT 估計器與設定值（D16） | — | 估計器樣本不足：不判色，顯示 T28 | — |
| R3 | M2 | 朋友進房（idle→lobby） | 開邀請連結直接進房，或在房碼欄輸入（規則見 §2.2）。從連結進場者角落顯示 T06，不擋畫面 | 貼上或輸入房碼 | T08、T09（皆不送出）；T10 房碼錯誤；T11 已滿；T12 已關閉；T13 版本不符；T14 被限速；T68 配對器重啟中（不計入限速，D41） | join_result（wrong_code、registry_warming；其餘值待列舉） |
| R4 | M2 | 等候（lobby） | 房主看得到加入者暱稱並可移出。被移出者看到 T15，之後用同一房碼再加入，仍看到 T15 | 房主選「移出」 | — | join_result（值待列舉） |
| R5 | M2 | 載入（loading） | 朋友進房後雙方各自載入，彼此看得到對方的載入狀態 T19 | 等待 | 載入逾時：R8 | — |
| R6 | M2 | 倒數（countdown） | 雙方都在場且載入完成才開始倒數；1v1 房碼局不需要按「準備」。倒數時顯示 T24 | 等待，可移動 | — | first_serve_ms |
| R7 | M2 | 等候（lobby） | 房主切到別的分頁（例如 Discord）時：房主端分頁標題閃 T21 並發出提示音；朋友端看到 T20 與 Esc 出口。等房主回到分頁才倒數，不會在房主隱藏分頁時自動開球 | 朋友：等待，或 Esc 離開。房主：回到分頁 | 空房或閒置到期：雙方先看到 T22，再關房，顯示 T23 | — |
| R8 | M2 | 載入（loading）→等候（lobby） | 開賽前連線失敗，不罰任何一方。留下的一方回到等候室，看到 T25；逾時的一方看到 T26 | 逾時方：Enter 回主選單 | — | join_result=load_timeout |

### 3.4 佇列與配對

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| Q1 | M3a | idle→queued | 按「快速對戰」後先讀 RTT 估計器（D16）；樣本不足時不判排除 | 等待 | 估計器久未回報（等待時間讀設定值）：T28，Esc 可取消。超過門檻：不進佇列，顯示 T27，主按鈕「找朋友（房碼）」、次按鈕「對 AI」，可展開小字寫原因（D5） | join_result=rtt_excluded |
| Q2 | M3a | 佇列（queued） | T29：兩個真實人數，以及往上數的已等秒數，不顯示預估等待時間。兩個人數都是 0 時改顯示 T30，房碼與 AI 放到主位。排位賽佇列同版面，只配真人 | Esc 離開佇列 | 離開：記錄已等秒數 | join_result=abandoned_queue（帶已等秒數） |
| Q3 | M3a | 佇列（queued） | 放寬分差：休閒局不提示；排位局在「找到對手」卡片加 T34（放寬時間見 vision §5.2） | — | — | — |
| Q4 | M3a | 佇列（queued） | 等待超過 vision §5.2 的時間：畫面上排出三個選項 T31，預設焦點在「繼續等」，不彈窗。「複製邀請連結」旁寫 T32 | 選一項 | — | — |
| Q5 | M3a | queued→offered | 玩家在佇列畫面或選單時找到對手：顯示 3 秒「找到對手」卡片 T33，接著載入（loading）、倒數（countdown） | Esc 可退出 | 玩家退出：對方看到 T35，回佇列 | join_result（值待列舉） |
| Q6 | M3a | 對局（in_match，AI 練習局） | 配對通知只在局間或場間出現：橫幅 T33，不與發球或回球計時重疊，橫幅時間讀設定值。AI 局先結束時，同一張卡片改放在結果畫面 | 按「加入」或「略過」；不回應視同略過 | 略過：回佇列，保留已等時間；對方看到 T35 | join_result=skipped |
| Q7 | M3a | 佇列（queued） | 玩家選「對 AI」：開一場 AI 練習局，仍留在佇列。練習局 Esc 選單的「離開比賽」回到佇列畫面 | 在佇列畫面按 Esc 才離開佇列 | — | — |
| Q8 | M3a | offered→loading | 配對成功時分頁在背景：標題閃爍並發出提示音，等玩家回來（上限讀設定值）。載入逾時：已進場的一方回佇列並承接已等時間，看到 T25；逾時的一方看到 T26。競態中被配進第二場的那一場，同樣視為開賽前失敗 | 回到分頁 | — | join_result=load_timeout |
| Q9 | M3a | queued→in_room | 在佇列中建房（「複製邀請連結」）或加入他人的房：立刻離開佇列，不保留已等時間；in_room 期間不會收到配對通知 | 建房或加入 | — | — |

### 3.5 對局中的異常

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| P1 | M1 | 打球（playing） | 單機局按 Esc：球賽暫停，主按鈕「繼續比賽」；離開不計勝負、不罰（首場見 N6） | Esc | — | match_completed（completed=false；首場以外的 end_reason 待列舉） |
| P2 | M2 | 打球（playing） | 線上局 Esc 選單：T39，對戰不會暫停，主按鈕「繼續比賽」。選「離開比賽」後再確認一次 T40，預設焦點在「繼續比賽」。對手立刻看到 T41 與結果畫面。最後一分已定之後才離開的，不判負，見 E7 | Esc | — | match_completed（end_reason=forfeit_leave） |
| P3 | M2 | 打球（playing） | 對手封包稍慢、未超過停滯門檻 G：只顯示小圖示 T42，不凍結。超過 G 見 P15，到凍結門檻見 P4 | — | — | — |
| P4 | M2 | 凍結（frozen） | peer_offline 或 peer_silent_online：畫面轉灰，中央顯示 T43 或 T44；剩餘秒數就是整場的重連預算。進行中的那一分作廢。無評分的房碼局另有「不等了」，排位賽與休閒自動配對沒有 | 等待；房碼局可按「不等了」 | — | reconnect |
| P5 | M2 | frozen→playing | 恢復倒數後從發球重打，畫面顯示 T45，比分與局數不變。自己斷線或隱藏分頁後回來：T49，重連成功後 T50，走同一段倒數 | — | — | reconnect |
| P6 | M2 | 凍結（frozen） | 靜默方的作廢次數超過每槽位上限：該分判靜默方失分。留下的一方看到 T46，靜默方看到 T47 | — | — | match_completed（void_count、point_forfeited_by_cap） |
| P7 | M2 | frozen→ended | 預算或重連次數用盡仍未回來：判該方負。留下的一方看到 T52，斷線的一方回來後看到 T51 | Enter 看結果 | — | match_completed（end_reason=forfeit_budget） |
| P8 | M2 | frozen→ended | 房碼局按「不等了」：該場作廢，雙方看到 T53，沒有人被罰 | 按「不等了」 | — | match_completed（end_reason 值待列舉） |
| P9 | M2 | 打球（playing） | 伺服器自己停頓：進行中那一分作廢，雙方看到 T48，不扣任何人的預算與次數 | — | — | — |
| P10 | M2 | 打球（playing） | 發球或回球逾時：先警告 T54，再判該分失分 T55，重複逾時判負 T56。AFK 與斷線同樣計入（計時秒數見 vision §11） | 動作 | — | match_completed（end_reason=forfeit_timeout） |
| P11 | M2 | 結束（ended） | 以下情況該場作廢，顯示 T57，不計分、不罰任何一方：雙方同時斷線（含同一 tick 雙方都離開，D51(3)）、伺服器重啟或崩潰、房間層級故障，或持續分歧超過重同步上限（D37(5)） | Enter 回主選單 | — | match_completed（end_reason=voided_both_disconnect、voided_server 或 voided_desync） |
| P12 | M2 | 凍結（frozen） | 對手直接關分頁：走 P4 的凍結，不是立即判負 | — | — | reconnect |
| P13 | M4 | 打球（playing） | 雙打中一位真人離開：AI 接手，比賽繼續，告知剩下的真人 T65。Esc 的「離開」文案寫「AI 會接手」，不寫判負。目前只寫佔位（§7-6） | — | — | — |
| P14 | M1 | 打球（playing） | 3D 畫面遺失（webglcontextlost）：覆蓋層顯示 T67。比賽與輸入照常進行，3D 資源在下一個重置段重建（D47(2)） | 單機局可按 Esc 暫停 | — | — |
| P15 | M2 | 打球（playing） | 一方上行停滯超過 G、但還沒到凍結門檻：這一分作廢。作廢訊息在 commit 後的重置段顯示：對手看到 T71，停滯方看到 T72；之後從發球重打，比分不變。不會先顯示得分再撤回（D36、D39） | — | 超過作廢上限：P6 的 T46、T47 | stall_voided（帶槽位） |
| P16 | M2 | 打球（playing） | 時鐘誤差追不上，或狀態不一致：顯示 T73，以伺服器完整快照重同步，不靜默瞬移（D39(2)、D32） | — | 每場重同步超過上限：見 P11 | desync_detected（雜湊不一致時） |

### 3.6 結束後

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| E1 | M1 | 結束（ended） | 結果畫面 T59：勝或負、局數比分、最長來回一行。輸贏兩邊的版面與按鈕位置相同。主按鈕「再來一場」，次按鈕「回主選單」 | Enter；Esc 回主選單 | — | match_completed |
| E2 | M2 | 結束（ended） | 房碼局按「再來一場」後顯示 T60；對手端的按鈕高亮並寫 T61。兩邊都按，就留在同一房間開下一場（可選換邊，見 vision §3） | 按「再來一場」 | 一方同時離開：恰有一個終態（案例見 docs/qa） | rematch_clicked |
| E3 | M2 | 結束（ended） | 對手沒有回應（等待時間讀設定值）或已離開：T62，主按鈕「回主選單」，「再來一場」不再出現 | Enter | — | rematch_clicked |
| E4 | M3a | 結束（ended） | 配對局遇到 E3 的情況時，多一個「找新對手」，重新進佇列（Q1） | 按「找新對手」 | — | — |
| E5 | M3b | 結束（ended） | 排位賽沒有「再來一場」，只有「再排一場」（重新進佇列）。結果頁顯示段位變化；放寬分差的對局標 T34 | 按「再排一場」 | — | match_completed |
| E7 | M2 | 結束（ended） | 最後一分已由模擬決定後，對手才離開或斷線：勝負照模擬判定，雙方照常看到 T59；留下的一方另外看到 T70，不寫勝負。「你獲勝」只給模擬判定的勝方（D51） | Enter | — | match_completed（left_after_end） |

v1 沒有檢舉入口，也不封 token；暱稱在伺服器端過濾，被拒時見 H1（D73）。

### 3.7 全域

| 編號 | 關卡 | 步驟（狀態） | 玩家看到 | 玩家做 | 失敗時 | 遙測 |
|---|---|---|---|---|---|---|
| G1 | M2 | 任何畫面 | 同一 token 開第二個連線或分頁：後連者取代前者，被取代的分頁顯示 T36。兩個分頁同時排隊時，只留最後一個（D6） | 按「在這裡繼續」 | — | — |
| G2 | M2；排位 M3b | 任何畫面 | 持久化資料庫掛掉：排位與 token 驗證停用並說明原因 T58，休閒與對 AI 繼續 | — | — | — |

## 4. 文案表

字串全在這裡；{} 是由設定值或畫面狀態注入的占位符。「主按鈕」欄括號內是次按鈕。「英文」欄是同一編號的英文文案，按鈕名稱的英文見 §4.1。

| 編號 | 情境 | 文案 | 英文 | 主按鈕 |
|---|---|---|---|---|
| T01 | 載入失敗 | 載入失敗，與你的操作無關。 | Loading failed. It's not something you did. | 重試 |
| T02 | 標題畫面 | 按任意鍵開始 | Press any key to start | （任意鍵） |
| T03 | 首場提示 1 | 用 {移動鍵} 移動到球旁。 | Use {移動鍵} to move to the ball. | — |
| T04 | 首場提示 2 | 球靠近時按 {擊球鍵}。 | Press {擊球鍵} when the ball comes close. | — |
| T05 | 首場提示 3 | 輪到你發球，按 {發球鍵}。 | Your serve. Press {發球鍵}. | — |
| T06 | 連結進場後的音效提示（按鍵即消失） | 按任意鍵開啟音效 | Press any key to turn on sound | — |
| T07 | 首場 Esc | 不計勝負、不計解鎖場數、不留任何處罰。 | No win or loss, no unlock progress, no penalty. | 繼續比賽（離開） |
| T08 | 房碼含字集外字元 | 房碼不含「{字元}」，請再確認。 | Room codes never contain "{字元}". Please check. | 留在輸入欄 |
| T09 | 輸入過長 | 輸入太長，請只貼房碼或邀請連結。 | Too long. Paste only the room code or invite link. | 留在輸入欄 |
| T10 | 房碼錯誤 | 找不到這個房間，請再確認房碼。 | Room not found. Please check the code. | 重新輸入 |
| T11 | 房間已滿 | 這個房間已滿，你可以自己開一間。 | This room is full. You can create your own. | 建立房間 |
| T12 | 房間已關閉 | 這個房間已關閉，請朋友重開一間。 | This room is closed. Ask your friend for a new one. | 建立房間 |
| T13 | 版本不符 | 遊戲已更新，請重新整理頁面。 | The game was updated. Please reload the page. | 重新整理 |
| T14 | 嘗試過多 | 嘗試次數太多，請 {分鐘} 分鐘後再試。 | Too many tries. Try again in {分鐘} min. | 知道了 |
| T15 | 被房主移出 | 房主請你離開這個房間。 | The host asked you to leave this room. | 回主選單 |
| T16 | 複製成功（顯示 2 秒） | 已複製 | Copied | — |
| T17 | 複製失敗 | 無法自動複製，請手動選取連結。 | Couldn't copy. Please select the link yourself. | 知道了 |
| T18 | 連線品質燈（文字加顏色） | 連線良好／連線普通／連線偏慢，手感可能不準 | Good connection／Fair connection／Slow connection, timing may feel off | — |
| T19 | 對方狀態 | 尚未加入／載入中／已就緒 | Not joined／Loading／Ready | — |
| T20 | 朋友端，房主不在分頁 | 房主暫時離開了遊戲分頁，請稍等。 | The host left the game tab for a moment. Please wait. | 繼續等（Esc 離開） |
| T21 | 房主端，朋友加入時分頁在背景 | 朋友來了（分頁標題閃爍加提示音） | Your friend is here | — |
| T22 | 房間將關閉 | 房間閒置太久，{秒} 秒後關閉。 | Room idle too long. Closing in {秒} s. | 知道了 |
| T23 | 房間已關閉（空房或閒置到期） | 房間因閒置已關閉。 | The room closed because it was idle. | 回主選單 |
| T24 | 倒數時 | 你先發球／對手先發球 | You serve first／Opponent serves first | — |
| T25 | 開賽前失敗，留下的一方 | 對手沒能進場。這不是你的問題，不計任何處罰。 | Your opponent couldn't join. Not your fault, no penalty. | 繼續等 |
| T26 | 開賽前失敗，逾時的一方 | 載入太久，這場取消。不計任何處罰。 | Loading took too long. Match canceled, no penalty. | 回主選單 |
| T27 | RTT 超過門檻 | 連線 {n} ms，超過配對上限 {上限} ms。 | Your ping is {n} ms, above the {上限} ms match limit. | 找朋友（房碼）（對 AI） |
| T28 | 估計器樣本不足 | 正在檢查連線… | Checking connection… | 取消 |
| T29 | 佇列人數與等待 | 可立即配對 {A} 人／另有 {B} 人在打 AI 練習／已等待 {秒} 秒 | {A} ready to match／{B} more in AI practice／Waited {秒} s | — |
| T30 | 兩個人數都是 0 | 目前只有你在線上 | You're the only one online right now | 找朋友（房碼）（對 AI） |
| T31 | 等待過久 | 等了一陣子了，要換個方式嗎？ | It's been a while. Try another way? | 繼續等（改打 AI、複製邀請連結） |
| T32 | 「複製邀請連結」旁 | 建立房間會離開配對，已等時間不保留。 | Creating a room leaves the queue. Wait time is lost. | — |
| T33 | 找到對手（卡片與橫幅同文） | 找到對手：{暱稱} | Opponent found: {暱稱} | 卡片無按鈕；橫幅「加入」（略過） |
| T34 | 放寬分差的排位局 | 本場不計段位變動 | This match won't change your rank | — |
| T35 | 對方沒加入 | 對手暫時無法加入，重新尋找中。 | Opponent couldn't join. Searching again. | 繼續等 |
| T36 | 被另一個分頁取代 | 你在另一個分頁開啟了遊戲，這個分頁已停止。 | The game is open in another tab. This tab has stopped. | 在這裡繼續 |
| T37 | 進排位賽前確認 | 清除瀏覽器資料或換裝置會失去段位。 | Clearing browser data or switching devices loses your rank. | 我了解，繼續 |
| T38 | 排位入口狀態 | 再打 {N} 場解鎖排位賽／排位賽暫時關閉 | Play {N} more to unlock Ranked／Ranked is closed for now | — |
| T39 | 線上局 Esc 選單 | 對戰不會暫停。離開比賽視為判負。 | The match won't pause. Leaving counts as a loss. | 繼續比賽（離開比賽） |
| T40 | 離開的二次確認 | 離開後這場判你輸，確定要離開嗎？ | If you leave, you lose this match. Leave anyway? | 繼續比賽（確定離開） |
| T41 | 對手離開（接結果畫面） | 對手離開了比賽，你獲勝。 | Your opponent left the match. You win. | 回主選單 |
| T42 | 對手卡頓（小圖示旁） | 對手連線不穩 | Opponent's connection is unstable | — |
| T43 | 凍結，peer_offline | 對手連線中斷，最多再等 {秒} 秒（第 {n}/{上限} 次）。 | Opponent disconnected. Waiting up to {秒} s ({n}/{上限}). | 繼續等（不等了，僅無評分房碼局） |
| T44 | 凍結，peer_silent_online | 對手離開了分頁，最多再等 {秒} 秒（第 {n}/{上限} 次）。 | Opponent left the tab. Waiting up to {秒} s ({n}/{上限}). | 同 T43 |
| T45 | 恢復後重打 | 這一分重打（對手斷線） | Replaying this point (opponent disconnected) | — |
| T46 | 上限後判給留下的一方 | 對手多次斷線，這一分判給你。 | Opponent disconnected too often. This point is yours. | — |
| T47 | 上限後判給對手 | 你多次斷線，這一分判給對手。 | You disconnected too often. Point to your opponent. | — |
| T48 | 伺服器停頓 | 伺服器卡了一下，與你無關。這一分重打。 | Server hiccup, not your fault. Replaying this point. | — |
| T49 | 自己斷線 | 連線中斷，正在重新連線。剩餘 {秒} 秒。 | Connection lost. Reconnecting, {秒} s left. | — |
| T50 | 重連成功 | 已重新連線 | Reconnected | — |
| T51 | 預算用盡，斷線方 | 重連時間用完，這場判你輸。 | Out of reconnect time. You lose this match. | 看結果 |
| T52 | 預算用盡，留下的一方 | 對手重連時間用完，你獲勝。 | Opponent ran out of reconnect time. You win. | 看結果 |
| T53 | 按「不等了」之後 | 這場作廢，不計分，也不罰任何人。 | Match voided. No score, no penalty for anyone. | 回主選單 |
| T54 | 逾時警告 | 請盡快發球（回球），否則這一分判失分。 | Please serve (return) now, or you lose this point. | — |
| T55 | 逾時失分 | 逾時未動作，這一分判你失分。／對手逾時，這一分判給你。 | Time's up. You lose this point.／Opponent timed out. This point is yours. | — |
| T56 | 重複逾時判負 | 多次逾時，這場判你輸。 | Timed out too often. You lose this match. | 看結果 |
| T57 | 該場作廢（P11） | 這場比賽作廢，不計分，也不罰任何人。 | This match is voided. No score, no penalty for anyone. | 回主選單 |
| T58 | 資料庫掛掉 | 排位暫時無法使用，其他模式照常。 | Ranked is down for now. Other modes work as usual. | 對 AI |
| T59 | 結果畫面 | 你贏了／你輸了、局數比分、本場最長來回 {n} 拍 | You won／You lost, game score, longest rally {n} shots | 再來一場（回主選單） |
| T60 | 按下「再來一場」後 | 等待對手… | Waiting for opponent… | — |
| T61 | 對手端按鈕高亮 | 對手想再來一場 | Opponent wants a rematch | 再來一場 |
| T62 | 對手沒回應或已離開 | 對手沒有回應／對手已離開 | No response from opponent／Opponent has left | 回主選單（M3a 起：找新對手） |
| T64 | 暱稱被拒 | 這個暱稱不能使用，請換一個。 | This nickname can't be used. Please pick another. | 重新輸入 |
| T65 | 雙打佔位（M4 前不定稿） | AI 會接手 | AI will take over | — |
| T66 | 沒有 WebGL2 或軟體渲染 | 沒有可用的 3D 加速，無法開始。請開啟瀏覽器硬體加速。 | No 3D acceleration available. Enable hardware acceleration. | 重試 |
| T67 | 對局中 3D 畫面遺失 | 畫面恢復中，比賽沒有暫停。 | Restoring graphics. The match is not paused. | — |
| T68 | 配對器重啟中（加入或建房） | 房間服務重新啟動中，請幾秒後再試。 | Room service is restarting. Try again in a few seconds. | 知道了 |
| T69 | 建房失敗 | 建立房間失敗，與你無關。請再試一次。 | Couldn't create the room. Not your fault, please retry. | 重試 |
| T70 | 比賽已決定後對手離開 | 對手在比賽結束時離開了。 | Your opponent left as the match ended. | — |
| T71 | 對手停滯，該分作廢 | 對手連線卡了一下，這一分重打。 | Opponent's connection stalled. Replaying this point. | — |
| T72 | 自己停滯，該分作廢 | 你的連線卡了一下，這一分重打。 | Your connection stalled. Replaying this point. | — |
| T73 | 快照重同步中 | 重同步中… | Resyncing… | — |
| T74 | 場地選擇與顯示 | 場地：硬地／紅土／草地 | Court: Hard／Clay／Grass | — |
| T75 | 快速對戰入口關閉 | 快速對戰暫時關閉，與你無關。 | Quick match is closed for now. Not your fault. | 對 AI（找朋友） |

### 4.1 按鈕與選單名稱

§3 與 §4 出現的按鈕與選單名稱，英文如下，同受 §2.5 規則約束：

重試＝Retry、重新輸入＝Try again、重新整理＝Reload、知道了＝OK、取消＝Cancel、回主選單＝Main menu、繼續比賽＝Keep playing、離開＝Leave、離開比賽＝Leave match、確定離開＝Leave anyway、繼續等＝Keep waiting、不等了＝Stop waiting、看結果＝See results、再來一場＝Play again、找新對手＝Find new opponent、再排一場＝Queue again、對 AI＝Play AI、改打 AI＝Play AI、暱稱＝Nickname、找朋友＝Play with friends、找朋友（房碼）＝Room code、找朋友一起玩＝Invite a friend、建立房間＝Create room、複製邀請連結＝Copy invite link、移出＝Remove、快速對戰＝Quick match、排位賽＝Ranked、加入＝Join、略過＝Skip、在這裡繼續＝Continue here、我了解，繼續＝I understand, continue。

## 5. 出錯情境對照

docs/product/vision-and-scope.md §6 的每一列，在本文件的對應位置：

| §6 情境 | 本文件的列 |
|---|---|
| 房碼錯誤、房間已滿或過期 | R3 |
| 版本不符 | R3 |
| RTT 超過自動配對上限 | Q1 |
| 配對成功後一方未進場，或其他開賽前連線失敗 | R8、Q8 |
| 配對佇列競態，同一人被配進兩場 | Q8 |
| 同 token 第二個連線或分頁 | G1 |
| 自己斷線後重連 | P5、P7 |
| 對手斷線或 AFK（1v1） | P4、P5、P6、P7、P10、P12、P15 |
| 雙方同時斷線 | P11 |
| 伺服器重啟或崩潰於比賽中 | P11 |
| 比賽結束時一方離開或斷線 | E7 |
| 雙方在同一 tick 離開 | P11 |
| 持久化資料庫掛掉 | G2 |
| 雙打中一位真人離開 | P13 |
| 排位賽等不到人 | Q2、Q4、H4 |

## 6. 本文件不定義的事

| 主題 | 定義處 |
|---|---|
| 房間與對局狀態機、token 狀態、end_reason 與 join_result 的值、RTT 估計器、配對通知（offer）的協定與逾時、房間壽命、錯誤嘗試限速、靜默門檻、停滯門檻 G、重同步上限 | docs/engineering 的協定文件 |
| 遙測事件的欄位與送出時點、first_serve_ms 起算點、首場完成率與離開時間點、略過率與放棄率、案例編號 | docs/qa |
| 重連預算與次數、發球與回球計時、等待超過多久給三個選項、放寬分差的時間、排位解鎖場數、再來一場的規則 | docs/product/vision-and-scope.md §3、§5.2–§5.4、§11 |
| 按鍵配置、擊球回饋、每分結束原因的用詞、體力條、球權腳下標記的畫面 | docs/ux/controls-and-game-feel.md |

## 7. 待補與待確認

1. **案例編號**：每一列都等 docs/qa 配號；配號前不得定稿。
2. **「不等了」的 end_reason 值**：docs/engineering 補上值之前，P8 與 T53 的終態寫「待列舉」（D11）。
3. **其他 join_result 與單機局 end_reason 值**：房間已滿、已關閉、版本不符、被限速、被移出、配對卡片退出，以及首場以外的單機離開，值都待列舉（R3、R4、Q5、P1）。
4. **首場先發是暫定**（D29(5)）：先發方優勢的數字出來前，改法由 product-owner 決定；N3、N8 與 §2.6 隨之調整。
5. **發球與回球的計時秒數**：vision §11 未定，T54–T56 不寫秒數。
6. **雙打**：球權腳下標記在 controls-and-game-feel.md §11。組隊方式與補位時機待 vision §11 鎖定，M4 前不寫；P13 與 T65 只是佔位。
7. **RTT 數字**：T18、T27 顯示的門檻讀 RTT 估計器與設定值（D16）；M0 校正後只換設定值，不改字串。
8. **對局中配對通知**：Q6 是暫定列。M3a 略過率超過一成，就移除這一列（D13）。
9. **排隊中入口被關閉**：陌生人入口的功能開關在玩家已排隊或已收到配對時被關閉（D76(2)），佇列中與 offered 的玩家怎麼處理，待 docs/engineering 定；定了之後補 Q 列與文案。
