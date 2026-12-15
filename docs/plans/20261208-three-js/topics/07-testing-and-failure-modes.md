# Plan 20261208-three-js, topic 7: 測試策略與失敗情境

> Part of the [minutes](../minutes.md) of the meeting, written by awkit from what the roles answered.

- It settles: 物理、同步與角色動作如何自動化驗證？高延遲、封包遺失、斷線重連、雙方同時擊球、作弊、不同瀏覽器與裝置、連續長時間對戰時各會怎麼壞，怎麼測、怎麼發現？達到什麼品質門檻才可以出貨？ 完整打完一場遊戲啊
- Lead: skeptic
- Speaking after, in order: user-advocate, architect, product-owner
- Read first: `docs/product/vision-and-scope.md`, `docs/ux/player-flow.md`, `docs/ux/controls-and-game-feel.md`, `docs/engineering/physics-and-rules-spec.md`, `docs/engineering/netcode-architecture.md`, `docs/engineering/client-architecture.md`
- Ends in: `docs/qa/test-strategy.md`, `docs/qa/failure-scenarios.md`

## skeptic (Skeptic) proposes

這個議題的大部分數字前面的決定已經寫好，缺的是四件事。第一，沒有一份把它們串成「完整打完一場、怎麼壞、怎麼發現、何時能出貨」的結構。第二，偵測器本身沒人測，偵測器壞了不會有人知道。第三，「0 失敗」的統計措辭，60 次全過只代表失敗率上限約 5%。第四，同 tick 的邊界案例，尤其是終局分與離開同時發生。我提案用兩份文件把這些收齊。每個執行期偵測器都要有故意壞掉的組建來觸發它。出貨以模式為單位，由 commit 對得上的 gate 報告決定。我給的數字都是起始值，由 skeptic 定、architect 審，M0 量測後只能調嚴。

Proposes:
- 文件結構與編號。test-strategy.md 分七層：L0 lint、型別與 dependency-cruiser；L1 sim 單元與全掃描；L2 黃金重播與跨引擎雜湊；L3 雙客戶端 N0–N3 注入；L4 真瀏覽器完整一場；L5 soak 與壓測；L6 基準機與人工。每層標明跑在每次合併、夜跑、關卡出口還是 RC，以及失敗的後果。failure-scenarios.md 一列一情境，欄位固定為：ID、誰引起、預期單一終態、誰被罰、測試編號、線上發現方式、關卡。案例編號格式為 QA-{SIM|NET|RCN|CHT|BRW|SOK|ANM|UIX}-nnn。D11、D13、D14、D15、D22、D36、D39、D41、D47 已指名要進 docs/qa 的案例全部編號，並回填 player-flow 的「待編」欄。CI 文件檢查：決定引用的案例沒有編號，或 player-flow 某列在其關卡出口時仍是「待編」，就失敗。「線上發現方式」欄是空的列，集中放在 failure-scenarios.md 最上方的「未覆蓋」清單。
- 完整一場的全程測試，每個模式一條，每個關卡都跑。M0 是 bot 對 bot 走真協定，N0–N3 各一條；M1 是單機對 AI 的 Easy、Normal、Hard 三難度；M2 是兩個 headless 瀏覽器走房碼；M3a 是配對；M4 是四個瀏覽器的雙打。按鍵一律走 CDP 的真實 keydown，帶 event.code，不直接呼叫 sim。斷言六項：(a) 恰有一個 end_reason；(b) 比分等於逐分 point_end_reason 推得的結果，且局數規則正確；(c) 兩端在 commit 水位處的雜湊全程一致，desync_detected 為 0；(d) match_started 與 match_completed 各一筆，match_progress 序號連續且只在局間送出；(e) 無 console error，進對局後新增 shader program 為 0；(f) 結果畫面比分等於伺服器比分。另跑兩個邊界場。最短場是 16 分，同一方全勝。最長場是 49 分，每局都打到 3–3 一分決勝，局數也 3–3，每分刻意拖到 N_stuck 的 90%（約 54 秒），以真實時鐘在 N2 跑。這一場要證明房間閒置計時、發球與回球逾時、重連預算在正常進行的比賽中不會誤觸，記憶體與 match_progress 也不出問題。
- failure-scenarios.md 必備的同 tick 案例，每案 A→B 與 B→A 兩種到達順序都跑，結果必須相同。(a) 雙方同 tick keydown：只有非上一擊者能擊中。(b) 擊球輸入與第二次落地同 tick，且輸入在 commit 前才抵達：照每 tick 順序（網、落地、擊球）落地先，該分判 double_bounce，預測端播出的擊球回饋使 D20(b) 計數恰好加 1。(c) 擊球與碰網同 tick。(d) 終局分 point_end 之後、commit 水位越過之前的 ±8 tick 內，注入輸方離開、贏方離開、輸方斷線、雙方斷線四種。斷言恰有一個終態，贏家不會被判負。我提議的規則是：終局分之後的離開與斷線一律不改判，end_reason 以模擬為準，architect 確認列舉值。(e) 同一 tick 雙方都按「離開比賽」：我提議視同雙方同時斷線，作廢且不罰，不以收包順序判負，因為收包順序是網路決定的，不公平。這一條需要 product-owner 確認。(f) D13 的「朋友加入與 offer 同 tick」與 player-flow E2 的「再來一場與離開同 tick」照原案編號。
- 偵測器自測。每個執行期偵測器至少要有一個故意壞掉的組建，必須在限定時間內觸發它，否則該偵測器標「未驗證」，並列入未覆蓋清單。canary 最多 8 個。(1) 每 600 tick 差 1 ulp 的客戶端（D37），X 秒內恰一終態、不無限重同步。(2) 改 rules 表一欄但不升 rules_version，握手必須拒絕。這要求握手帶 rules 表內容雜湊，現在只有版本號，請 architect 補。(3) 在房 handler 內 sleep 220 ms，該分作廢且帶 server_lag。(4) 客戶端冒用對手槽位送輸入，被拒絕並計數，超過上限就斷線，上限由 architect 定。(5) 客戶端送帶擊球結果的訊息，schema 拒絕（D34）。(6) sim 內偷用 Math.random 或 Date.now，lint 與黃金重播各擋一次。(7) view 迴圈的幀率影響 sim 雜湊，20/30/60/144 fps 節流測試失敗（D42）。(8) 每場多洩漏一個 geometry，瀏覽器 soak 在 5 場內報警。
- 統計措辭與重跑規則。n 次全過只能說 95% 信心下失敗率 ≤3/n：60 次約 ≤5%，300 次約 ≤1%。所以 D1 的連線成功率只寫「0/60」，不寫成功率 100%。D3 的「99% 完賽無崩潰」須 bot soak 至少 300 場且 0 崩潰才能寫通過，不足時寫「樣本不足」，視同未通過。12 人試玩只記數字，不宣稱 99%。300 是起始值，M0 後只能調高。所有網路與輸入注入由 seed 驅動，seed 寫進報告表頭。失敗的 seed 永久進回歸清單，不得「重跑一次綠了就算過」。驗收 seed 與探索 seed 分開並在鎖定後凍結（D38）。
- 瀏覽器、裝置與長時間。(a) 每次合併：Chromium 與 Firefox 跑 L4 完整一場，軟體 GL 只驗功能、不量幀率；ARM64 上 Node 與 Chromium 跑雜湊（D32）；夜跑加 Edge stable（Windows）與兩個 beta，Edge 與 Firefox 另記 rAF（D42(4)）。(b) 每個 RC 在基準機人工跑：Chrome 完整一場量幀率與 handler 延遲；注音、倉頡、日文 IME 各打完一場（headless 重現不了 IME 吞鍵，寫成人工案例）；至少 2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表。(c) 瀏覽器行為案例：F5 於 lobby、loading、countdown、playing、frozen、ended 六個狀態；分頁隱藏 5 分鐘以上；Memory Saver 丟棄分頁後回來；Wi-Fi 切熱點造成 IP 變更。每案斷言恰一終態、重連預算只扣一次、不追趕數千 tick（D39）。(d) 客戶端連打 2 小時（約 18 場 rematch）：每場記強制 GC 後的 JS heap、renderer.info 的 geometries、textures、programs、AudioNode 數與 DOM 節點數。geometries、textures、programs 在第 3 場後增量須為 0，heap 斜率起始上限 0.5 MB/場。(e) 伺服器單行程 100 房、房間持續新建與銷毀跑 24 小時，另一間房連打 50 場 rematch。每小時取 RSS、event loop delay p99 與 active handles 數，RSS 斜率起始上限 5 MB/小時，輸入日誌每場輪替。(f) 客戶端時鐘以 ±200 ppm 漂移跑 2 小時，飛行中硬跳為 0。
- 變更影響表加 RC 規則。gate 報告表頭記 commit、rules_version、protocol_version、three 版本、Node 版本、瀏覽器版本與基準機型號；任一欄與 RC 不同，該列視為過期，等於未測。影響表固定：動 rules 表或 solveLaunch，重跑全掃描、黃金重播（重生須新決定）、bot 錦標賽、N0–N3 一致性與跨引擎。動傳輸或協定，重跑契約測試、N2、N3、fuzz，連線成功率從 0 重算。升 three，跑 D47(4) 三項加基準機流暢度。動素材，重跑 asset-lint、40 MB 與基準機載入。動伺服器行程或 Node 版本，重量 100 房 p99 與 2 秒停頓 soak。搬 Worker，重跑 D43 的 N2、N3 套件。RC 切出後只收 gate 失敗的修正，每個修正依影響表重跑。
- 出貨門檻以模式為單位。每個模式一個 feature flag（排位已有，補自動配對與雙打自動配對）。flag 只在該模式所有 gate 列為「通過」且報告 commit 等於 RC commit 時才能開。gate 列只有「通過」「未通過」「未測／過期／樣本不足」三種狀態，後兩種視同未通過。另加三條硬條件：(1) canary 全數觸發過；(2) 未覆蓋清單為空，或每項有 product-owner 簽署的接受理由並寫進 docs/product；(3) 合成 N3 的結果在 A13 真實樣本到手前，報告必須印「合成」，不得進玩家文案或 vision §5.2 的覆蓋率。上線後，內測期間由 product-owner 指名一人每日看六個數字：desync_detected 與重同步次數按瀏覽器分、voided_server 加 voided_desync 場數、stall_voided 占比、join_result 各值比例、match_started 對 match_completed 比例、輸入降級數按 token 分布。沒有指名者就不開內測，因為偵測沒人看就等於沒有偵測。自動關閉的閾值在內測第一週量到基線後由 product-owner 鎖定，鎖定前只寫人工關閉。

Worried about:
- 測試跑不完就會被跳過，gate 就成了紙。N2、N3 要用真實時間跑，再加 24 小時 soak、六個 canary 和四種引擎，合併 CI 一定塞不下。我的起始限制是合併 CI ≤15 分鐘、夜跑 ≤8 小時，超過的測試移到夜跑，合併前以最近 24 小時內綠燈為準。architect 要在 M0 開工前估出 L3 套件的牆鐘時間，否則會到 M0 出口才發現跑不完。
- 所有 N2、N3 的「通過」都是對合成損傷的通過。A13 的真實樣本每人只有 60 秒，超過 1 秒的長尾靜默可能一次都沒抽到。就算有樣本，報告也只能寫「在這組樣本與合成參數下未失敗」，不能寫成對亞洲玩家的承諾。
- 自動測試證明「沒壞」，不證明「好玩」或「動作正常」。動作只量接觸幀、IK 補償與腳滑，抽搐與自然度只靠 12 人觀察員。gate 全綠只能寫「在指定條件下未發現失敗」，不能寫「品質達標」，否則 owner 會誤以為商業品質已被驗證。
- v1 對作弊只有伺服器權威、時間戳合理性與 schema 擋。用固定 Perfect 時機自動出牌的外掛線上偵測不到，現在連記錄都沒有。排位開放前，至少要有伺服器端的逐 token 判定等級分布紀錄，只留日誌、不進遙測 schema、不處置，否則 M3b 之後連事後發現的手段都沒有。這一項要 product-owner 與 architect 決定做不做。

## user-advocate (User Advocate)

結構我接受：分層、八個 canary、統計措辭、同 tick 案例都站得住。偵測器要自測、「0/60」不寫成 100%、gate 全綠只寫「指定條件下未發現失敗」，這幾條我都支持。同 tick 雙方同時按離開視同作廢（e）也可以，對玩家不吃虧，文案沿用 T57。逐 token 的判定等級日誌我也不反對，條件是任何玩家可見文案都不得暗示「已偵測作弊」（同 D7 的邏輯：承諾了沒人做的事比沒有更糟）。缺的是玩家面。owner 說「完整打完一場」，對玩家就是從冷開啟、按一個鍵、打到結果畫面、按「再來一場」，每一步畫面上寫的字是對的、下一步是明確的。skeptic 提的六項斷言和失敗情境欄位全是系統面（終態、雜湊、遙測、誰被罰）。在這種寫法下，機器能打完、玩家卻看到錯的字或不知道下一步，gate 仍然全綠。下面補的都是在不增加放行條件的前提下，把玩家看到的東西也變成可斷言的。

Proposes:
- 完整一場測試的起點與斷言補玩家面：M1 從無 token 冷開啟，按「任意鍵」（真實 keydown，帶 event.code）、AI 先發、打到結果畫面、按「再來一場」；M2 從 /r/房碼連結進場。除 skeptic 的 (a)–(f) 外，每個畫面轉換再斷言三件事：(1) DOM 文案等於 player-flow 的 T 編號展開結果；(2) 主按鈕已聚焦，破壞性選項（離開比賽、確定離開）從不是預設焦點；(3) 整條路徑只用方向鍵、Enter、Esc 走得完，不用滑鼠。first_serve_ms 在這條測試裡只記錄，不當放行值（D10(5)，鎖定前只是目標）。
- failure-scenarios.md 的固定欄位加兩欄：「雙方畫面（T 編號）」與「玩家從失敗畫面到下一場可玩要按幾個鍵」。同 tick 案例每一案兩端畫面都斷言。沒有對應 T 編號的失敗列標「文案待補」，放進未覆蓋清單最上方，不算已覆蓋。player-flow 目前停在 D1–D17，缺這幾則文案：registry_warming（D41）、「畫面恢復中」與 no_webgl2（D47）、「重同步中」（D39）、stall_voided 與 voided_desync（D36、D37）、終局分後對手離開。這些文案我在本議題之後補，每則 ≤30 字並預留 T 編號，讓案例編號可以回填。
- 加一張「文案承諾對帳表」，放在 L3／L4：凡是 T 字串裡對玩家做出承諾的，都對應一個斷言伺服器狀態的案例。T07 不計解鎖場數、T25 與 T26 不計任何處罰（token 上的警告數不變）、T53 與 T57 作廢且沒有人被罰、T43 倒數的秒數等於伺服器剩餘重連預算（第二次斷線後不得重回 45 秒）、T45 比分與局數不變、T39 與 T40 離開後確實判負。畫面說的和伺服器做的有一項對不上，就是 P0。
- 文案與輸入的機械檢查放 L0／L1，每次合併跑：(1) 占位符以極值展開（最長暱稱、三位數秒、n 與上限）後仍 ≤30 字；(2) 把設定值 120 改成 100，T27 的{上限}跟著變，字串表裡搜不到寫死的 120 或 60（D16）；(3) 流程表引用的 T 編號必須存在，文案表裡的每個 T 也必須被流程表引用；(4) D15 的房碼整理函數（全形、空白與連字號、整段網址、字集外字元）寫成純函數案例，每案斷言送出與否與 join_result 值。只有輸入法吞鍵這一件留給 RC 的人工案例。
- 內測組建（不是玩家版）加一個「剛才不對勁」鍵：按下就在本機日誌記 match_id 與 tick，不進遙測 schema，也不是玩家版按鈕。處理者就是 skeptic 提的每日看六個數字的那一位，沒有指名者就不放，理由同 D7。它只用來把玩家的感覺對上 D20 的預測與判定不一致計數、D36 的作廢占比，因為遙測量得到發生幾次，量不到玩家覺得哪一場最糟。內測玩家沒有觀察員在場，沒有這個鍵就沒有第二個管道知道手感壞了。

Worried about:
- 內測每日數字的第五項「match_started 對 match_completed 比例」把 Esc 離開、直接關分頁、真的崩潰混在一起。D17 的完賽率定義本來就分不開這三者。product-owner 之後若拿它設自動關閉閾值，正常的離開會把模式關掉。閾值至少要先按 end_reason 拆，崩潰只能由 bot soak 與客戶端錯誤紀錄判，不能由完賽率判。
- M3a 的佇列與 offer 畫面（T29–T35、局間橫幅）在 vision 的放行條件裡沒有任何真人看過的項目，只有 bot 壓測。bot 證明配對跑得動，證明不了陌生人看到「可立即配對 0 人／另有 B 人在打 AI」會知道自己該做什麼。D13 已定的 M3a 量測（可立即配對比例、略過率、關分頁到消失的延遲）請進 gate 報告當記錄，並請觀察員在 M3a 前走過一次佇列。這不是新放行條件。
- gate 報告若只寫「完整打完一場：通過」，owner 會讀成遊戲已經能玩。報告表頭要把「機器打得完」和「新手打得完（vision §8.1 的 ≥9/12）」分成兩行，後者沒量就寫未測，不寫在同一格。

Objects:
- **to skeptic**: 同 tick 案例 (d) 的規則是「終局分後離開與斷線不改判，end_reason 以模擬為準」，但只斷言終態與贏家不被判負，沒有斷言兩端畫面。
  - Why: 終局分後贏方離開、輸方留下時，player-flow 現有的 T41「對手離開了比賽，你獲勝」會顯示給模擬判定為輸的人，這是畫面對玩家說謊，輸方還可能因此以為贏了。輸方離開時贏方看到 T41 才是對的，所以 T41 與 T52 不能只看「對手離開」就顯示，要看最終 end_reason 與勝負。另外這條規則和 D36 把「到 commit 水位越過才算該分結束」當進行中的分有出入。比分在 commit 前不顯示（D39），玩家看不到被撤回的東西，所以不是我反對的點，但請 architect 確認以哪個為準。
  - Wants: (d) 的四種注入，兩端畫面都斷言：留下的一方看到的結果文案與模擬的勝負一致，T41、T52、T51 這類「你獲勝／判你輸」的文案不會出現在與模擬勝負相反的一方。我補一則「對手在比賽結束時離開」的中性文案，不寫勝負，只寫結果與離開這件事。
- **to skeptic**: L4 在每次合併跑 Chromium 與 Firefox，並寫「軟體 GL 只驗功能」。這和 D47(1) 衝突：renderer 字串顯示為軟體渲染就視同沒有 WebGL2，要擋下、不進對局。
  - Why: CI 的軟體 GL 若照出貨路徑跑，完整一場根本進不去。要跑得動就得有一條繞過 D47 的路，那條路若是 URL 參數或執行期開關，玩家（例如在舊機、網咖）也能被人傳連結進去，用軟體渲染打比賽，這正是 D47 要擋的體驗。反過來，若只跑繞過版，擋下的那句話與「不進單機、佇列或房」就從來沒被測過。
  - Wants: 繞過只能是 CI 專用的建置旗標，不是玩家版能碰到的 URL 或執行期開關。另加一個不帶旗標的 L4 案例：軟體渲染字串進來，斷言畫面是那句擋下說明、不進 sim、join_result 值正確（從 /r/ 連結進入者記 no_webgl2）。文案我補，並預留 T 編號。
- **to skeptic**: 「RC 切出後只收 gate 失敗的修正」。
  - Why: RC 的人工案例（輸入法、薄膜鍵盤、基準機完整一場）最可能抓到的是玩家面的問題：文案讓人看不懂、某個畫面沒有下一步、提示出現在錯的時機。這些都不是 gate 項目，照這條規則只能帶著上線。文案在繁中訊息資源表裡（D48），和 sim、協定在 diff 上分得開，不必和程式變更同樣處理。
  - Wants: 加一條例外：只動訊息資源表的修正可在 RC 後進，條件是 diff 只含該表，重跑 L0 的字串檢查（§提案 4）與受影響案例，並在 gate 報告列出改了哪幾則。diff 含其他檔案，仍照影響表走完整流程。

## architect (Architect)

分層、八個 canary、「0/60 不寫成 100%」、gate 全綠只寫「指定條件下未發現失敗」，這幾條我接受。握手加 rules 表內容雜湊也接受，成本只是一個欄位。從我這邊看，這份測試策略有兩個風險：測試跑不完會被跳過，以及測試失敗後無法重現。下面補的是讓 gate 跑得完、壞了找得到原因的部分：虛擬時間與真實 socket 分層、同 tick 案例錨在接觸 tick、伺服器保留輸入紀錄、發布包不含測試後門。user-advocate 反對的軟體 GL 繞過，我站在 user-advocate 這邊。

Proposes:
- 終局分後離開或斷線的規則寫死，同時回答 user-advocate 對 (d) 的異議。離開與斷線是控制紀錄，由伺服器以伺服器 tick 蓋章，客戶端不蓋章。結算延後到 commit 水位越過 max(t_L, T_end) 才做，最多 7 tick，只用模擬 tick（D34(7)）。T_end 在 commit 前仍可能被遲到輸入回溯改寫，所以 (d) 的注入要錨在定案後的 T_end，不能錨在暫定的 point_end。T_end ≤ t_L 時，比賽已由模擬決定：end_reason 與勝負不變，離開者只留逐槽位的 left_after_end 旗標，不罰。t_L < T_end 時照 D6 與離開判負。同一 tick 內，模擬事件先於控制紀錄，沿用每 tick 固定順序。這和 D36 沒有衝突，兩者都以 commit 為界。T41、T52、T51 改由（end_reason、勝負、left_after_end）決定，不再只看「對手離開」。我不新增勝負反向的 end_reason 值，left_after_end 進 match_completed，隨遙測 schema 版本進版控。(e) 接受：同一個伺服器 tick 內雙方都離開，視同雙方同時斷線，沿用既有的作廢值，不新增列舉。不同 tick 則先到者判負。
- L3 分成兩半。第一半是虛擬時間、行程內、由 seed 驅動，用 D48(4) 已有的注入 Clock 跑，每次合併都跑，涵蓋判定一致性、同 tick 矩陣、D18 三案、最短場與最長場。第二半是真實 socket 與真實時鐘，夜跑與關卡出口才跑，涵蓋 D35 的 TCP 停滯注入、4 個停頓注入位置、N3 兩個變體。理由是 TCP 隊頭阻塞與 Nagle 只在真的 TCP 上出現，虛擬傳輸重現不了。D35 的 N3 通過與否只能由真實 socket 那半給。49 分的最長場在虛擬時鐘上每次夜跑，真實時鐘只在 RC 跑一次。發球、回球、AFK、重連預算都由伺服器 tick 驅動，虛擬時鐘能測。只有 heartbeat、ping/pong 與房間閒置這幾個牆鐘計時需要真實時間。牆鐘估算我接受，但不事先編數字。我寫成公式（剖面數 × 變體數 × 腳本長度 ÷ 虛擬加速倍數），第一個 N0 harness 合併時量一次，寫進 test-strategy.md。
- 發布包不含測試後門，一個機制管到底。canary 與 CI 專用的軟體 GL 繞過共用同一種編譯期旗標，靠死碼消除移除。CI 對發布產物掃描 canary 與繞過符號，出現就失敗，沒有 URL 或執行期開關。user-advocate 要求的不帶旗標軟體渲染案例照加。握手加 rules_hash（由產生 rules 表的同一支產生器算出），不符就不進場，canary (2) 測它。玩家槽位由握手時的連線決定，上行框不帶槽位欄位。canary (4) 改成 schema 與 fuzz 測試：任何槽位欄位一律拒絕。這樣就不需要一個沒人推得出來的「冒用次數上限」。
- 伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，保留期由 product-owner 定。排位賽本來就要可重算（vision §5.3），這是同一份資料。線上只傳輸入，紀錄量級很小，大小 M0 量測後寫進 D40 的成本表。用途有二。第一，desync_detected、stall_voided、voided_server 任何一筆線上回報，都能用黃金重播 harness 原樣重現，補上「線上發現後怎麼重現」這個缺口。第二，回答 skeptic 的作弊擔憂：predictContact 是純函數，逐 token 的判定等級分布離線重放就算得出來，熱路徑不加程式碼、不進遙測 schema、不處置。我這邊的答案是做。玩家可見文案仍不得暗示「已偵測作弊」，這點同意 user-advocate。
- 長跑測試的量法由我定，閾值仍由 skeptic 定。伺服器用 --expose-gc 強制 GC 後的 heapUsed，加 external 與 arrayBuffers 分開看，RSS 只當上限。RSS 含分配器保留，用它取斜率會誤報。前 2 小時暖機不算，其後做線性迴歸。客戶端用 CDP 強制 GC 後取 heap，renderer.info 與 AudioNode 數照原案。24 小時 soak 超過 skeptic 自己定的夜跑 ≤8 小時上限，所以只在關卡出口與 RC 跑，夜跑只跑 8 小時版。

Worried about:
- L4 的 CDP 合成按鍵，其 event.timeStamp 是瀏覽器派發時才蓋的，帶有 CI 負載造成的排程抖動。L4 完整一場只能當功能與畫面證據，不能當 D2、D3 的時間證據。gate 報告若讓 L4 的綠燈出現在判定公平或揮拍響應那一列，會被誤讀。時間類的列只能來自 L3 的腳本化時間戳，以及基準機上的人工真鍵盤。
- M0 的矩陣已經很大：N0–N3 加 D35 兩個變體、D18 三案、4 個停頓位置乘 4 種時長、同 tick 案例、八個 canary、四種引擎。我擔心合併 CI 在 M0 中段就爆 15 分鐘，然後悄悄把測試移到「近 24 小時綠燈」。在第一個 harness 合併前，test-strategy.md 就要列出哪些測試擋合併、哪些夜跑、哪些 RC，並寫明超時時誰決定搬哪一個。
- 「bot soak 300 場 0 崩潰」只涵蓋伺服器與 sim。headless 協定 bot 沒有 WebGL、wasm 解碼與瀏覽器 OOM，D3 的「99% 完賽無崩潰」若寫成整體通過會高估。報告要分兩列：伺服器與 sim 的崩潰，由 bot soak 判；客戶端渲染與載入的崩潰，只有 L4 瀏覽器場次與內測遙測，後者要到 M2 之後才有。

Objects:
- **to user-advocate**: 內測組建的「剛才不對勁」鍵只寫本機日誌、「不進遙測 schema」。
  - Why: 你自己說內測沒有觀察員在場。本機日誌不上傳，就沒人拿得到，這個鍵就達不到「把玩家感覺對上 D20 計數與 D36 作廢占比」的目的。要是上傳，它就是遙測，須回到 A5 與 schema 版本。D25(4) 的本機日誌之所以可行，靠的是觀察員當場取走，內測沒有這個前提。
  - Wants: 二擇一。(a) 用 D20 同一種機制：在 match_progress 與 match_completed 加一個上限 ≤4 筆的 tick 清單欄位，隨 schema 版本進版控，不新增事件。伺服器保留的輸入紀錄（見我的提案 4）可以直接重現被標的那個 tick，處理者仍是每日看數字的那一位。(b) 不放這個鍵。我偏向 (a)。
- **to skeptic**: gate 列「commit、瀏覽器版本、Node 版本任一與 RC 不同就視為過期」。
  - Why: 瀏覽器版本不受團隊控制，D32 自己也說會自動更新。把它列為過期條件，不是 gate 永遠綠不了，就是每次發布前重釘版本，釘出來的版本也不是玩家用的版本。以整個 commit 為鍵還有一個後果：user-advocate 提的「只動訊息資源表的修正可在 RC 後進」就永遠成立不了，因為 commit 一動，所有列都過期。
  - Wants: gate 列改以套件內容雜湊為鍵：sim、protocol、net、server、client view、assets、訊息資源表各一個。依賴方向（sim ← net ← client）讓這個比對可以機械化。只動資源表的 diff，其他雜湊不變，L1–L3 的列照舊有效，只重跑 L0 字串檢查與受影響案例。我接受 user-advocate 的例外，條件就是這個雜湊比對。瀏覽器版本在 CI 釘版並記在表頭，不當過期條件。另加一條：發布當日，在當時的 stable 與 Edge、Firefox 上各跑一次 L4 與雜湊重播，過不了就擋釋出，與 D32 對 beta 的處理同一套。
- **to skeptic**: 同 tick 案例 (a)–(d) 寫成「同 tick」加「A→B 與 B→A 兩種到達順序」。
  - Why: 判定吃的是接觸 tick（keydown + 6，D18(5)），不是 keydown tick。(b) 若讓 keydown 與第二次落地同 tick，接觸要等 6 tick 後，球早已兩跳，根本沒有同 tick 的衝突。真正的邊界是「接觸 tick 對上事件 tick」，以及「輸入抵達在 commit 之前或之後」。控制紀錄的 (d)(e) 則要以伺服器 tick 為準。只掃到達順序會漏掉最容易寫錯的 off-by-one。
  - Wants: 每個同 tick 案例的矩陣改成：接觸 tick 對事件 tick 的偏移 {−1, 0, +1}，乘以到達順序 {A→B, B→A}，再乘以輸入在 commit 之前或之後抵達。控制紀錄案例以伺服器 tick 蓋章後的順序為準，同 tick 時模擬事件先於控制紀錄。(b) 與 D20(b) 計數的斷言，也只在偏移為 0 時要求「恰加 1」。

## product-owner (Product Owner)

結構我接受：分層、虛擬時間與真實 socket 分兩半、canary、發布包不含後門、gate 以套件雜湊為鍵、訊息資源表例外、文案對帳表。我補的是兩件事。第一，什麼擋關卡、什麼只記錄。第二，誰在什麼時候簽出貨。這份策略再大，有意義的線只有一條：失敗會罰到玩家，或破壞判定、同步、單一終態的測試擋關卡，其餘只記錄。新增的測試全部掛 D1(a)(b) 與各關既有出口，不新增 M0 出口條件。另外有一個量測缺口我要改：D3 的「99% 完賽無崩潰」現在量不到。

Proposes:
- test-strategy.md 開頭寫死三層，並寫明 M0 超時時的處理順序。擋關卡：零基準或結構性斷言，包括單一終態、雜湊不一致 0、同 tick 矩陣、判定與 N0 差 ≤1 tick、canary 全數觸發、geometries／textures／programs 增量 0、飛行中硬跳 0、發布包無 canary 符號、文案對帳。只記錄：事前編的數值閾值，包括客戶端 heap 斜率 0.5 MB/場、伺服器 RSS 5 MB/小時。這些數字要先量測，再由 skeptic 附推導提案、product-owner 鎖定，鎖定後才擋。M0 矩陣超時時，先搬夜跑、不刪。合併 CI 永遠留 L0、L1、黃金重播、跨引擎雜湊與虛擬時間的 L3。搬動其他測試由我決定並記理由。進度失控時，記錄項（Edge rAF 夜跑、斜率類）最先延後，擋關卡項不砍。
- 「RC」就是關卡出口的那個 commit，不另設 RC 流程。人工項包括注音、倉頡、日文 IME 各打完一場，≥2 台薄膜或筆電鍵盤的 3 鍵與發球 4 鍵組合表，以及基準機完整一場。它們在 M1 與 M2 出口各做一次，之後只有影響表指到輸入層或渲染時才重做。24 小時伺服器 soak 與 D9 的 1000 在線壓測合成一次，在 M2 出口跑，夜跑只跑 8 小時版。M3a 前由觀察員帶 2–3 人走一次佇列與 offer 畫面（照 user-advocate），記錄卡住處。這不是放行條件，問題只修提示與 UI，不加功能（vision §7）。
- 以新決定改 D3 的「99% 完賽無崩潰」。完賽率（有 match_started、沒有 completed=true）分不開 Esc 離開、直接關分頁與崩潰（D17），所以它不是崩潰率。vision §8.3 該列拆成兩列。擋出貨的一列是我方造成的終止：voided_server 加 voided_desync，分母為 match_started。bot soak 加內測局累計 ≥300 場且 0 筆才寫通過，出現 1 筆即未通過，用保留的紀錄重現、修根因、重算，不足 300 場寫「樣本不足」。M3a 對陌生人開放前要過這一列。只記錄的一列是完賽率，按 end_reason 拆開。客戶端渲染與載入崩潰只由 L4 瀏覽器場次與 join_result（load_timeout、no_webgl2）判。內測要有指名的每日讀數者，這是新假設 A19：owner 或 owner 指名的一位，沒有人就不開內測，理由同 D7。自動關閉閾值由我在內測第一週基線量到後鎖定，鎖定前只有人工關閉，完賽率本身沒有關閉權。
- 接受 skeptic 的每模式 feature flag 與三條硬條件，並補四點。(1) 未覆蓋清單的簽署權在我，但只能簽「失敗不會罰到玩家，也不影響判定、同步、單一終態」的項目，其餘一律要有測試，沒有就不開，簽署理由寫進 docs/product。(2) gate 報告表頭分兩行：「機器打得完」與「新手打得完（vision §8.1 的 ≥9/12，沒量寫未測）」。報告最上方列未測名單。給 owner 的摘要只寫「在指定條件下未發現失敗」，N3 一律標「合成」。(3) vision §6 加兩列：終局分之後的離開或斷線，不改判、不罰，勝負以模擬為準，採 architect 的 left_after_end 與 commit 水位寫法。同一伺服器 tick 雙方都離開，視同雙方同時斷線，作廢不罰，我確認 skeptic 的 (e)。(4) 產品面只有一句：贏的人不會因為最後一分之後有人離開而變成輸。文案由 user-advocate 寫。
- 作弊紀錄決定做。採 architect 的做法：伺服器保留每場 canonical 輸入紀錄與控制紀錄，保留期起始 30 天。M0 量每場大小後寫進 D40 成本表，超預算先縮保留期，不砍紀錄。排位賽局照 vision §5.3 的可重算要求另計。不加熱路徑程式碼、不進遙測 schema、不自動處置。玩家可見文案與 vision §10 都不寫「已偵測作弊」，仍是「v1 不處理」。M3b 放行加一項：從儲存的紀錄取一場，重放後雜湊與當時一致，用黃金重播同一套 harness，不新增工具。逐 token 的等級分布腳本需要時才寫，M3b 前不要求。代價是儲存與隱私面變大，仍在 A5 範圍內，而且偵測外掛仍只能事後。

Worried about:
- 測試與基礎建設本身可能成為 M0 最大的工作量。D1 已承認 M0 結束前畫面上沒有好玩的東西，這個議題再加矩陣，而團隊小、沒有日期（A4）。我現在無法估大小，要等 architect 在 M0 開工前交出牆鐘公式與第一個 N0 harness 的量測。第一次超時時，會按提案 1 的順序搬夜跑，不刪。
- 自動測試證明沒壞，不證明好玩。owner 的重點是好玩，唯一的證據是 §8.1 的 12 人試玩，而這 12 人與觀察員來自 owner 招募（A8）。招不到時，好玩那一欄只有「未測」，gate 全綠不能替它說話。報告表頭分兩行就是為了避免 owner 讀成已經好玩。
- 所有 N2、N3 的通過都是對合成損傷的通過，A13 的真實樣本每人只有 60 秒，長尾靜默可能一次都抽不到。我不會把「亞洲玩家可玩」或覆蓋率寫進 vision。M3a 開放前報告要附 M2 試玩日誌的真實 RTT 與 jitter，沒有就標「未測」，且 RTT 上限會排除多少玩家仍是未知。

Objects:
- **to skeptic**: 記憶體斜率、RSS 斜率等閾值由 skeptic 先定起始值，並寫成「M0 量測後只能調嚴」。
  - Why: 事前編的數字有兩種失敗。太鬆則第一次 gate 通過毫無意義。太緊則關卡被沒有依據的數字擋住，團隊就會悄悄調鬆，這正是 D2 禁止悄悄降門檻的同一種動機。「只能調嚴」讓所有閾值從最鬆的一端起跑，也和 D2、D9、D43(5) 已定的規則不一致：量測、提案附推導、PO 鎖定、之後才擋。
  - Wants: 所有數值閾值照同一個順序：先量測，skeptic 提案並附推導，PO 鎖定，鎖定前只記錄。零基準斷言（增量 0、硬跳 0、雜湊不一致 0）不受影響，從第一天起就擋。刪掉「只能調嚴」。
- **to user-advocate**: 內測組建的「剛才不對勁」鍵。architect 與你各執一端，我在 (a) 與 (b) 之間選 (b)：不放。
  - Why: 沒有人說得出它的輸出會改變哪個決定。D20 的計數已經逐 token 量預測與判定不一致，D36 量作廢占比，伺服器保留的輸入紀錄能重現任何一個 tick。按鈕只多出「玩家覺得最糟的那一場」這一個主觀排序，卻要多一個玩家面控制、（選 a 時）多一個 schema 欄位，以及一個每天處理它的人。這是無法陳述價值的新增項。
  - Wants: 不放。若 M2 內測在沒有觀察員時看不出手感壞在哪，用新決定提案，並寫明它會改 controls 表 A 的哪個旋鈕。代價是我們不知道玩家主觀覺得哪一場最糟，只知道哪些 token 的計數偏高。
- **to skeptic**: 「每個 RC」在基準機人工跑 IME 三種、薄膜鍵盤與完整一場，加上「RC 切出後只收 gate 失敗的修正」，等於引入 D1 沒有的 RC 流程，與各關各自驗收重疊。
  - Why: D1 的單位是關卡出口，不是發布列車。若 RC 與關卡出口是兩套，人工項會在每個 RC 重複，小團隊沒有日期的情況下（A4）工作量沒有上限，gate 也會因為「RC 與關卡誰先」而互相卡住。
  - Wants: RC＝關卡出口 commit。人工項在 M1 與 M2 出口各做一次，之後只在影響表指到輸入層或渲染時重做。凍結規則沿用 architect 的套件雜湊比對與 user-advocate 的訊息資源表例外。

## Disputes

### 1. 終局分後離開／斷線時，兩端畫面要與模擬勝負一致

user-advocate against skeptic: **settled**

Objection: 同 tick 案例 (d) 的規則是「終局分後離開與斷線不改判，end_reason 以模擬為準」，但只斷言終態與贏家不被判負，沒有斷言兩端畫面。終局分後贏方離開、輸方留下時，player-flow 現有的 T41「對手離開了比賽，你獲勝」會顯示給模擬判定為輸的人，這是畫面對玩家說謊，輸方還可能因此以為贏了。輸方離開時贏方看到 T41 才是對的，所以 T41 與 T52 不能只看「對手離開」就顯示，要看最終 end_reason 與勝負。另外這條規則和 D36 把「到 commit 水位越過才算該分結束」當進行中的分有出入。比分在 commit 前不顯示（D39），玩家看不到被撤回的東西，所以不是反對的點，但需要 architect 確認以哪個為準。

- Round 1, skeptic (concede): 你說得對，這是我漏掉的缺口。(d) 只斷言終態與贏家，但玩家實際接觸的是畫面，所以「終態正確、畫面說謊」會通過我的測試。輸方看到「你獲勝」是真實的傷害，而且自動測試現在抓不到。我接受把兩端畫面納入斷言。「對手在比賽結束時離開」的中性文案與 T41、T52、T51 的顯示條件是 user-advocate 在 player-flow 的事，我不寫，只把它變成測試的前提。D36 與我的規則確實有出入：D36 把 commit 水位越過之前當進行中的分，我的規則卻在 point_end 後就鎖定結果。以哪個為準由 architect 定，我不先替他選。但無論選哪個，注入視窗都要涵蓋兩個邊界。
  - Proposal now: 同 tick 案例 (d) 改為：四種注入（輸方離開、贏方離開、輸方斷線、雙方斷線）各跑 A→B 與 B→A 兩種到達順序，注入視窗取終局分 point_end 前後 ±8 tick 與 commit 水位越過前後 ±8 tick 兩處，兩處都要跑，直到 architect 確認以哪個邊界為準。斷言分兩層。第一層不變：恰有一個終態、end_reason 以模擬為準、贏家不被判負。第二層新增，兩端畫面都要斷言：(1) 以 (end_reason, 勝負, 觀看者) 為鍵建一張預期文案表，測試要求實際顯示的文案編號在允許集合內，且不在禁止集合內。(2) 「你獲勝」「判你輸」「對手離開了比賽，你獲勝」這類文案（T41、T52、T51）只能出現在 end_reason 由離開或斷線判定、且觀看者確為模擬勝方的那一端。贏方離開而輸方留下時，輸方只能看到中性文案或模擬判定的敗北結果，不得看到 T41。(3) 文案取自伺服器終態訊息，不取自預測端或收包順序。(4) 這張表以 L1 純函式全交叉掃描，補一條 L4 真瀏覽器的雙端截圖斷言。案例編為 QA-UIX-nnn，並與 QA-NET 的終態案例互相引用。前提：player-flow 要先有中性文案的文案編號與 T41、T52、T51 的新顯示條件，這兩項沒補，QA-UIX 案例就維持「待編」，CI 文件檢查依既有規則擋關卡出口。待 architect 確認：終局分的規則以我的「point_end 後不改判」還是 D36 的「commit 水位越過才結束」為準。若採 D36，則「水位越過前離開」是否判離開方負、贏方離開是否被罰，要由他連同 product-owner 對 (e) 的確認一併定，我再依結論改預期表。

Outcome: skeptic conceded in round 1

### 2. 內測組建的「剛才不對勁」鍵該不該放

product-owner against user-advocate: **settled**

Objection: 沒有人說得出這個鍵的輸出會改變哪個決定。D20 的計數已經逐 token 量預測與判定不一致，D36 量作廢占比，伺服器保留的輸入紀錄能重現任何一個 tick。按鈕只多出「玩家覺得最糟的那一場」這一個主觀排序，卻要多一個玩家面控制、（選 a 時）多一個 schema 欄位，以及一個每天處理它的人。這是無法陳述價值的新增項。

- Round 1, user-advocate (concede): 這個鍵我撤回。要先更正一點：我提的是只在內測組建、只寫本機日誌、不進遙測 schema，所以不是玩家面控制，也不多一個 schema 欄位。但你問的核心我答不出來：它的輸出會改變哪個決定？D20 的預測與判定不一致計數、D36 的作廢占比、伺服器保留的輸入紀錄，已經能重現任何一個 tick。按鈕多出來的只有「玩家覺得哪一場最糟」的主觀排序。本機日誌還要有人收回來，等於多一個每天處理的人，而我自己前面立的條件是「沒有指名處理者就不放」。我說不出它會改 controls 表 A 的哪個旋鈕，所以不堅持。我原本擔心的缺口（內測沒有觀察員，量不到哪一場手感最差）仍然存在，但它是已知沒量到的東西，不是現在就要補的功能。
  - Proposal now: 不放「剛才不對勁」鍵，也不增加任何內測專用控制、日誌欄位或每日處理者。test-strategy.md 的取捨紀錄寫一行：玩家主觀覺得最糟的場次不在量測範圍內，只能由各 token 的預測與判定不一致計數、D36 作廢占比判斷手感。M2 內測若出現計數偏高、卻無法從輸入紀錄看出原因，就另提新決定，屆時寫明它改 controls 表 A 的哪個旋鈕、誰處理輸出，不在本議題預先放。本輪其他提案不變：玩家面斷言、failure-scenarios 兩個新欄位、文案承諾對帳表、L0／L1 文案機械檢查、(d) 兩端畫面斷言、軟體渲染案例、RC 後只動訊息資源表的例外、gate 報告分列「機器打得完」與「新手打得完」。

Outcome: user-advocate conceded in round 1

Objections that were not argued out:
- architect to user-advocate: 內測組建的「剛才不對勁」鍵只寫本機日誌、「不進遙測 schema」。
- architect to skeptic: gate 列「commit、瀏覽器版本、Node 版本任一與 RC 不同就視為過期」。
- architect to skeptic: 同 tick 案例 (a)–(d) 寫成「同 tick」加「A→B 與 B→A 兩種到達順序」。
- product-owner to skeptic: 記憶體斜率、RSS 斜率等閾值由 skeptic 先定起始值，並寫成「M0 量測後只能調嚴」。
- product-owner to skeptic: 「每個 RC」在基準機人工跑 IME 三種、薄膜鍵盤與完整一場，加上「RC 切出後只收 gate 失敗的修正」，等於引入 D1 沒有的 RC 流程，與各關各自驗收重疊。

## Where it stood

By the moderator, who takes no side.

Agreed:
- 文件結構：test-strategy.md 分 L0 到 L6 七層，每層標明跑在每次合併、夜跑、關卡出口或 RC，以及失敗的後果。failure-scenarios.md 一列一情境，案例編號為 QA-{SIM|NET|RCN|CHT|BRW|SOK|ANM|UIX}-nnn。architect、user-advocate、product-owner 都接受 skeptic 的這個結構。
- 每個執行期偵測器至少要有一個故意壞掉的組建（canary，最多 8 個），限時內觸發不了就標「未驗證」並列入未覆蓋清單。握手新增 rules_hash，不符就不進場，canary (2) 測它，architect 接受。
- 發布包不含測試後門：canary 共用編譯期旗標，靠死碼消除移除，CI 掃描發布產物，出現符號即失敗，沒有 URL 或執行期開關。architect 提出，product-owner 接受。skeptic 原先交給 architect 的「冒用槽位上限」，architect 的處理是：槽位由握手連線決定，上行框不帶槽位欄位，canary (4) 改為 schema 與 fuzz 測試，任何槽位欄位一律拒絕。
- 統計措辭：n 次全過只能說 95% 信心下失敗率 ≤3/n，D1 連線成功率只寫「0/60」。網路與輸入注入由 seed 驅動，失敗的 seed 永久進回歸清單，不得「重跑一次綠了就算過」。驗收 seed 與探索 seed 分開，鎖定後凍結。12 人試玩只記數字，不宣稱 99%。
- D3「99% 完賽無崩潰」量不到，須改寫：完賽率分不開 Esc 離開、直接關分頁與崩潰（D17），因此不是崩潰率。product-owner 的改法是 vision §8.3 拆兩列：(1) 擋出貨的一列是 voided_server 加 voided_desync，分母為 match_started，bot soak 加內測局累計 ≥300 場且 0 筆才寫通過，不足寫「樣本不足」；(2) 只記錄的一列是完賽率，按 end_reason 拆開，沒有關閉權。architect 另指出 bot soak 只涵蓋伺服器與 sim，客戶端渲染與載入的崩潰只由 L4 瀏覽器場次、join_result（load_timeout、no_webgl2）與 M2 之後的內測遙測判定。user-advocate 也要求自動關閉閾值按 end_reason 拆。
- gate 列只有「通過」「未通過」「未測／過期／樣本不足」三種，後兩種視同未通過。給 owner 的摘要只寫「在指定條件下未發現失敗」，不寫「品質達標」。N3 在 A13 真實樣本到手前一律標「合成」，不進玩家文案或 vision 覆蓋率。報告表頭分兩行：「機器打得完」與「新手打得完（vision §8.1 的 ≥9/12，沒量寫未測）」，最上方列未測名單。
- 出貨以模式為單位：每個模式一個 feature flag，只在該模式所有 gate 列為「通過」時才能開。另有三條硬條件：canary 全數觸發過；未覆蓋清單為空，或每項有 product-owner 簽署的接受理由並寫進 docs/product；合成 N3 印「合成」。product-owner 只簽「失敗不會罰到玩家，也不影響判定、同步、單一終態」的項目，其餘一律要有測試，沒有就不開。flag 與 gate 列要對得上哪個 commit，其比對方式見 open 第 1 項。
- 終局分後離開或斷線：離開與斷線由伺服器以伺服器 tick 蓋章，結算延到 commit 水位越過 max(t_L, T_end) 才做，最多 7 tick。T_end ≤ t_L 時比賽由模擬決定，end_reason 與勝負不變，離開者只留 left_after_end 旗標，不罰。t_L < T_end 時照 D6 與離開判負。同一 tick 內模擬事件先於控制紀錄。這是 architect 的寫法，product-owner 採用並寫入 vision §6，skeptic 把「以哪個邊界為準」留給 architect 定。贏的人不會因為最後一分之後有人離開而變成輸。
- 同一伺服器 tick 雙方都按離開，視同雙方同時斷線，作廢且不罰，沿用既有作廢值，不新增列舉。skeptic 提出，user-advocate、architect、product-owner 確認。不同 tick 時，architect 的寫法是先到者判負。
- 終局分後離開或斷線的案例，兩端畫面都要斷言。skeptic 在議題中讓步：以 (end_reason, 勝負, 觀看者) 建預期文案表，T41、T52、T51 這類「你獲勝／判你輸」文案只能出現在模擬判定的勝方，文案取自伺服器終態訊息，L1 純函式全交叉掃描，另補 L4 雙端截圖，案例編為 QA-UIX。architect 確認以 (end_reason、勝負、left_after_end) 決定 T41、T52、T51。user-advocate 補「對手在比賽結束時離開」的中性文案。skeptic 說待 architect 與 product-owner 定案後改預期表，這一步尚未見到。
- 不放內測的「剛才不對勁」鍵。user-advocate 撤回，product-owner 主張不放。architect 的二擇一是 (a) 加 ≤4 筆 tick 清單欄位或 (b) 不放，他偏向 (a)，但提案的鍵已撤回，他未再表態。test-strategy.md 取捨紀錄寫一行：玩家主觀覺得最糟的場次不在量測範圍內，只能由各 token 的預測與判定不一致計數與 D36 作廢占比判斷手感。M2 內測若出現計數偏高又看不出原因，另提新決定，並寫明改 controls 表 A 的哪個旋鈕。
- 作弊紀錄決定做：伺服器保留每場 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，保留期起始 30 天。M0 量每場大小後寫進 D40 成本表，超預算先縮保留期，不砍紀錄。不加熱路徑程式碼、不進遙測 schema、不自動處置，逐 token 的等級分布離線重放計算。玩家文案與 vision §10 都不寫「已偵測作弊」。M3b 放行加一項：從儲存的紀錄取一場，重放後雜湊與當時一致。這份紀錄同時用來重現 desync_detected、stall_voided、voided_server 的線上回報。
- L3 分兩半。第一半是虛擬時間、行程內、seed 驅動，每次合併都跑，涵蓋判定一致性、同 tick 矩陣、D18 三案、最短場與最長場。第二半是真實 socket 與真實時鐘，夜跑與關卡出口才跑，涵蓋 D35 的 TCP 停滯與 N3 的通過判定。牆鐘時間寫成公式（剖面數 × 變體數 × 腳本長度 ÷ 虛擬加速倍數），第一個 N0 harness 合併時量測。起始限制為合併 CI ≤15 分鐘、夜跑 ≤8 小時。M0 超時時先搬夜跑、不刪。合併 CI 永遠留 L0、L1、黃金重播、跨引擎雜湊與虛擬時間的 L3。test-strategy.md 要在第一個 harness 合併前列出哪些擋合併、哪些夜跑、哪些 RC，product-owner 主張搬動由其決定並記理由。
- 完整一場測試每個模式一條，按鍵走 CDP 真實 keydown 並帶 event.code。skeptic 的斷言 (a)–(f) 加最短場與最長場，user-advocate 補玩家面斷言：DOM 文案等於 T 編號展開結果、主按鈕已聚焦且破壞性選項從不是預設焦點、只用方向鍵／Enter／Esc 走得完。49 分最長場在虛擬時鐘上每次夜跑，真實時鐘只跑一次。24 小時伺服器 soak 只在關卡出口跑，夜跑只跑 8 小時版。
- 文案承諾對帳表（T07、T25、T26、T43、T45、T53、T57、T39、T40 等）放 L3／L4，畫面說的與伺服器做的對不上就是 P0。product-owner 明確接受。
- 內測要有指名的每日讀數者，看 skeptic 列的六個數字，沒有指名者就不開內測（product-owner 稱為新假設 A19）。自動關閉閾值由 product-owner 在內測第一週量到基線後鎖定，鎖定前只有人工關閉。
- M3a 前由觀察員帶 2–3 人走一次佇列與 offer 畫面，D13 的 M3a 量測進 gate 報告當記錄。這不是放行條件，問題只修提示與 UI，不加功能。user-advocate 與 product-owner 一致。

Still disputed:
- gate 列過期條件與 commit 綁定：skeptic 原案是 commit、rules_version、protocol_version、three、Node、瀏覽器版本、基準機型號任一與 RC 不同就過期。architect 反對，改以 sim、protocol、net、server、client view、assets、訊息資源表各一個內容雜湊為鍵，瀏覽器版本在 CI 釘版並記在表頭、不當過期條件，另加發布當日在當時的 stable、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出。product-owner 的開場已接受「gate 以套件雜湊為鍵」，skeptic 尚未回應。
- 同 tick 案例的矩陣：skeptic 寫成「同 tick」乘以 A→B 與 B→A 兩種到達順序。architect 認為判定吃接觸 tick（keydown + 6，D18(5)），矩陣應改為：接觸 tick 對事件 tick 的偏移 {−1, 0, +1} × 到達順序 × 輸入在 commit 前或後抵達；控制紀錄案例以伺服器 tick 蓋章後的順序為準；(b) 與 D20(b)「恰加 1」只在偏移為 0 時要求。skeptic 尚未回應。
- 數值閾值怎麼定：skeptic 的起始值（客戶端 heap 斜率 0.5 MB/場、伺服器 RSS 5 MB/小時等）由 skeptic 定、architect 審、M0 量測後只能調嚴。product-owner 反對「只能調嚴」，主張先量測，skeptic 提案附推導，product-owner 鎖定，鎖定前只記錄。零基準斷言（增量 0、硬跳 0、雜湊不一致 0、單一終態、同 tick 矩陣、canary 全數觸發、發布包無 canary 符號）從第一天起擋關卡。architect 另提長跑量法（--expose-gc 後的 heapUsed、external 與 arrayBuffers 分開看、RSS 只當上限、前 2 小時暖機不算、線性迴歸），並稱閾值仍由 skeptic 定。skeptic 尚未回應 product-owner 的順序。
- RC 的定義與人工項頻率：skeptic 是「每個 RC」在基準機人工跑 IME 三種、薄膜鍵盤與完整一場，RC 切出後只收 gate 失敗的修正。product-owner 反對另設 RC 流程，主張 RC 就是關卡出口的那個 commit，人工項在 M1 與 M2 出口各做一次，之後只有影響表指到輸入層或渲染時才重做。user-advocate 另要求 RC 後的例外：只動訊息資源表的修正可進，條件是 diff 只含該表，重跑 L0 字串檢查與受影響案例，並在 gate 報告列出改了哪幾則。architect 與 product-owner 接受這個例外，architect 的條件是以套件雜湊比對。skeptic 對 product-owner 的反對與這個例外都尚未回應，例外能否成立還連著第 1 項。
- CI 的軟體 GL：skeptic 原案是每次合併在 Chromium 與 Firefox 跑 L4，「軟體 GL 只驗功能、不量幀率」。user-advocate 反對，認為這與 D47(1) 衝突，主張繞過只能是 CI 專用建置旗標，另加一個不帶旗標的 L4 案例：軟體渲染字串進來，斷言畫面是擋下說明、不進 sim、join_result 值正確（從 /r/ 進入者記 no_webgl2），文案由 user-advocate 補並預留 T 編號。architect 站 user-advocate 這邊，product-owner 接受發布包不含後門。skeptic 尚未回應。
- 只有提出者表態、其他角色尚未回應的項目：(a) architect 認為 L4 的 CDP 合成按鍵 event.timeStamp 帶有 CI 排程抖動，L4 只能當功能與畫面證據，判定公平與揮拍響應那幾列的時間證據只能來自 L3 腳本化時間戳與基準機人工真鍵盤。(b) user-advocate 要在 failure-scenarios.md 加「雙方畫面（T 編號）」與「玩家從失敗畫面到下一場可玩要按幾個鍵」兩欄，缺對應 T 編號的列標「文案待補」置於未覆蓋清單最上方，並在 L0／L1 加文案機械檢查：占位符極值展開 ≤30 字、不得寫死 120 或 60、T 編號與流程表雙向引用、D15 房碼整理純函式案例。(c) product-owner 主張只有「失敗會罰到玩家，或破壞判定、同步、單一終態」的測試擋關卡，其餘只記錄。skeptic 對這三點都未回應。

For the owner to answer:
- 內測的每日讀數者（owner 本人或 owner 指名的一位）是誰？沒有指名者就不開內測，這是 product-owner 提出的新假設 A19，目前沒有答案。
- §8.1 的 12 人試玩與 M3a 前走佇列的 2–3 人觀察員，owner 能招募到嗎？product-owner 指出招不到時「好玩」只有「未測」，gate 全綠不能替它說話。招不到時是否仍允許出貨，需要 owner 回答。
- A13 的真實網路樣本每人只有 60 秒，超過 1 秒的長尾靜默可能一次都抽不到。owner 能否提供更多或更長的亞洲玩家實測（RTT、jitter、長尾靜默）？沒有的話，N2、N3 只能標「合成」，也不能寫成對亞洲玩家的承諾。

## Decisions

By product-owner. They are on record in `docs/decisions.md`.

- **D49 擋關卡的線：零基準與結構性斷言擋，含未鎖定數字的只記錄**: 本議題新增的測試依通過條件分兩類。(1) 從第一天起擋關卡：通過條件不需要事先編數字的項目。包括單一終態、雜湊不一致 0、飛行中硬跳 0、進對局後 geometries／textures／programs 增量 0、判定與 N0 差 ≤1 tick（D2）、同 tick 矩陣、canary 全數觸發、發布包無 canary 與繞過符號、文案對帳表、L0 的字串檢查。(2) 只記錄：通過條件含尚未鎖定數字的項目，包括客戶端 heap 斜率 0.5 MB/場、伺服器 RSS 5 MB/小時、AudioNode 與 DOM 節點增量、event loop delay 的長跑趨勢。這些數字依序：先量測、skeptic 附推導提案、product-owner 鎖定、鎖定後才擋。鎖定前 gate 報告印「記錄」，不算 gate 列，起始值不當放行值。skeptic 原案的「M0 量測後只能調嚴」刪除。長跑量法採 architect：--expose-gc 強制 GC 後的 heapUsed、external 與 arrayBuffers 分開看、RSS 只當上限、前 2 小時暖機不算、其後做線性迴歸。這條線只管本議題新增的測試。D3、D42、D47(4)、D43 已定的放行值照原決定，不因此改變。product-owner 提的「傷害類別」只用在未覆蓋清單的簽署權：只能簽不罰玩家、也不影響判定、同步、單一終態的項目。進度失控時，記錄項（Edge 與 Firefox 的 rAF 夜跑、斜率類）最先延後，擋關卡項不砍。
  - Why: 事前編的數字有兩種失敗。太鬆則第一次通過沒有意義，太緊則關卡被沒有依據的數字擋住，團隊就會悄悄調鬆，與 D2 禁止悄悄降門檻是同一個動機。零基準斷言沒有可以調鬆的數字，所以從第一天就擋。劃線改用「有沒有未鎖定的數字」，不用傷害類別，因為傷害類別要靠主觀判斷，而 L0 字串檢查這類確定又便宜的檢查，擋合併沒有成本爭議。代價：少數不傷判定的零基準項（字串超長）也會擋合併。鎖定前的長跑綠燈只代表資源洩漏的零基準項為 0，不代表斜率合格，報告要寫明。
  - Held otherwise: skeptic 原案由 skeptic 先定起始值且「M0 量測後只能調嚴」，不採，skeptic 尚未回應 product-owner 的順序。product-owner 本人原案以傷害類別劃線，這次改為以基準類型劃線。architect 提供量法，無異議。
- **D50 gate 列以套件雜湊為鍵；RC 就是關卡出口 commit；資源表修正可在出口後進**: (1) gate 列以內容雜湊為鍵：sim、protocol、net、server、client、assets、訊息資源表各一個，依賴方向 sim ← net ← client。某套件雜湊變動，只有依賴它的列過期。rules_version、protocol_version、rules_hash、Node 與 three 版本由 lockfile 與套件內容涵蓋。瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。基準機列另記機型，機型不是 Intel Iris Xe 即視為未測（D42(3)）。(2) 發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出，處理方式須新決定（同 D32 對 beta）。(3) 不另設 RC 流程，RC 就是關卡出口的那個 commit。人工項（注音、倉頡、日文 IME 各打完一場；至少 2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表；基準機完整一場）在 M1 與 M2 出口各做一次。這些列以 client 與 assets 雜湊為鍵，之後只有這兩者變動才重做。(4) 關卡出口後只收 gate 失敗的修正，每個修正依影響表重跑。例外：diff 只含訊息資源表的修正可進，條件是重跑 L0 字串檢查與受影響案例（含文案對帳），並在 gate 報告列出改了哪幾則 T 編號。diff 含其他檔案，仍走完整影響表。
  - Why: 瀏覽器版本不受團隊控制，列為過期條件，不是 gate 永遠綠不了，就是釘出一個玩家不用的版本。以整個 commit 為鍵，資源表例外永遠成立不了。D1 的驗收單位是關卡出口，不是發布列車，另設 RC 會讓人工項重複、與關卡互相卡住，小團隊沒有日期（A4）。人工項只在輸入層或渲染動到時才有重做的理由，用雜湊就能機械判定。發布當日的重跑補上瀏覽器自動更新造成的缺口。代價：雜湊拆分的細度要靠 architect 維護；資源表例外信任 diff 檢查，不再人工複審。
  - Held otherwise: skeptic 原案是 commit、rules_version、protocol_version、three、Node、瀏覽器版本、基準機型號任一與 RC 不同就過期，並且每個 RC 都做人工項，不採。skeptic 尚未回應。user-advocate 提資源表例外，architect 與 product-owner 接受，條件是雜湊比對。
- **D51 終局分之後的離開與斷線不改判；同 tick 雙方離開作廢不罰（改 D6、D11）**: 本案修改 D6 與 D11 的離開判負：它們只適用於比賽尚未由模擬決定的情況。(1) 離開與斷線是控制紀錄，由伺服器以伺服器 tick 蓋章為 t_L，客戶端不蓋章。結算延到 commit 水位越過 max(t_L, T_end) 才做，最多 7 tick，只用模擬 tick。(2) T_end ≤ t_L：比賽已由模擬決定，end_reason 與勝負不變，離開者只留逐槽位的 left_after_end 旗標（進 match_completed，隨 schema 版本進版控），不罰，Esc 離開與斷線預算都不適用。t_L < T_end：照 D6 與 D11 判負。同一 tick 內模擬事件先於控制紀錄。斷線的 t_L 取連線關閉 tick 或靜默判定 tick，由 architect 寫明，不得讓贏方因最後一分之後的離開變成輸。(3) 同一伺服器 tick 內雙方都離開：視同雙方同時斷線，作廢、不罰，沿用既有作廢值，不新增列舉。不同 tick：先到者判負。(4) T41、T52、T51 由（end_reason、勝負、left_after_end、觀看者）決定，「你獲勝」「判你輸」只出現在模擬判定的對應一方。user-advocate 補「對手在比賽結束時離開」的中性文案，不寫勝負。(5) 測試：以定案後的 T_end（不是暫定值）為錨，在 ±8 tick 內注入輸方離開、贏方離開、輸方斷線、雙方斷線，斷言恰有一個終態、贏家不被判負，兩端畫面依預期表。預期表由 skeptic 建，architect 審，案例編 QA-UIX，文案取自伺服器終態訊息。vision §6 加兩列，產品面一句：贏的人不會因為最後一分之後有人離開而變成輸。
  - Why: 收包順序由網路決定，用它判負對雙方都不公平。結算以 commit 水位為界，與 D36、D39 一致：commit 之前 T_end 仍可能被遲到輸入回溯改寫，所以注入要錨在定案後的值。畫面若對輸方顯示「你獲勝」，就是遊戲對玩家說謊。代價：離開者在最後一分之後走掉，不會被記敗，也不受處罰，這是有意的。贏方離開時，輸方的敗績照模擬記錄。
  - Held otherwise: 無人反對。skeptic 原提案只斷言終態與贏家，user-advocate 指出畫面會說謊，skeptic 已讓步。
- **D52 改 D3 的崩潰率：拆成擋出貨的我方終止列，與只記錄的完賽率**: 本案修改 D3「崩潰率…目標 99% 完賽無崩潰」。vision §8.3 該列拆成兩列。(1) 擋出貨：voided_server 加 voided_desync 的場數，分母為 match_started，不含故意注入故障的案例場次。通過條件：bot soak 加內測局累計 ≥300 場且 0 筆。出現 1 筆即未通過，須用保留的紀錄重現、修根因、場數歸零重算。不足 300 場寫「樣本不足」，視同未通過。300 由 D3 的 99% 目標與「n 次全過只能說失敗率 ≤3/n」推得，不隨量測調低。這一列擋所有陌生人入口：M3a、M3b、雙打自動配對的 flag。M2 出口只記錄 bot soak 累計場數。(2) 只記錄：完賽率（有 match_started、沒有 completed=true）按 end_reason 拆開，沒有關閉權。完賽率不判為崩潰率，因為它分不開 Esc 離開、直接關分頁與崩潰。(3) 客戶端渲染與載入的崩潰，由 L4 瀏覽器場次、join_result（load_timeout、no_webgl2）與 D47 的案例判。v1 沒有客戶端崩潰事件，所以真實玩家的客戶端崩潰率在報告寫「未量」，不寫成達標。要量須新決定加事件。(4) 內測期間由指名的讀數者每日看 skeptic 的六個數字。自動關閉閾值由 product-owner 在內測第一週量到基線後鎖定，鎖定前只有人工關閉，閾值按 end_reason 拆。(5) 不放內測的「剛才不對勁」鍵，也不加 tick 清單欄位。test-strategy.md 取捨紀錄寫一行：玩家主觀覺得最糟的場次不在量測範圍，手感只由各 token 的 D20 計數與 D36 作廢占比判斷。M2 內測若計數偏高又看不出原因，另提新決定並寫明改 controls 表 A 的哪個旋鈕。
  - Why: D1 規定沒有埋點的指標不得放行，而原指標用完賽率當崩潰率，量到的是錯的東西。我方造成的終止才是出貨者能負責的數字，也是用保留紀錄能重現、能修的。不放鍵是因為沒有人說得出它的輸出會改變哪個決定：D20 與 D36 已逐 token 量，保留紀錄能重現任一 tick。代價：真實玩家的客戶端崩潰在 v1 沒有數字；玩家主觀最差的場次不可知。
  - Held otherwise: architect 偏向以 D20 同一機制加 ≤4 筆 tick 清單欄位，未再表態。user-advocate 已撤回該鍵。skeptic 原案「99% 完賽無崩潰」以 bot soak 通過，不採。
- **D53 同 tick 案例矩陣：以接觸 tick 對事件 tick 的偏移為軸**: 判定類同 tick 案例（雙方同 tick 擊球、擊球與第二次落地、擊球與碰網）的矩陣為：接觸 tick 對事件 tick 的偏移 {−1, 0, +1} × 到達順序 {A→B, B→A} × 輸入抵達在 commit 水位前或後。接觸 tick 是 keydown+6（D18(5)）。判準：(1) A→B 與 B→A 的 canonical 紀錄與兩端雜湊必須相同。(2) 抵達在 commit 前或後的結果可以不同，依 D2 與 D18 的降級規則，預期值逐格寫在案例表內，由 skeptic 依每 tick 固定順序（網、落地、擊球）推導，architect 審。(3) 「預測擊中、判定未擊中」使 D20(b) 恰加 1，只在偏移為 0 且輸入於 commit 前抵達的格子要求，其他格子依表。(4) 離開與斷線這類控制紀錄案例，以伺服器 tick 蓋章後的順序為準，同 tick 模擬事件先於控制紀錄。(5) D13 的「朋友加入與 offer 同 tick」與 player-flow E2 的「再來一場與離開同 tick」，兩種先後都跑，結果恰有一個終態、同一人不會被配進兩場。這些案例都在虛擬時間 L3 每次合併跑。
  - Why: 判定吃的是接觸 tick，不是 keydown tick。把 keydown 與第二次落地放在同一 tick，接觸要等 6 tick，球早已兩跳，根本沒有衝突。真正最容易寫錯的是接觸 tick 與事件 tick 的 off-by-one，只掃到達順序會漏掉。代價：每案 12 格，但虛擬時間下成本很低。
  - Held otherwise: skeptic 原案是「同 tick × 兩種到達順序」，不採。skeptic 尚未回應。
- **D54 L4 的證據範圍：軟體 GL 繞過只用 CI 建置旗標，時間類列不用 CDP 按鍵**: (1) 每次合併的 L4 在 Chromium 與 Firefox 跑完整一場，軟體 GL 只驗功能、不量幀率。繞過 D47(1) 的方式只能是 CI 專用的編譯期旗標，與 canary 共用，靠死碼消除移除，沒有 URL 或執行期開關，CI 掃描發布產物，出現符號即失敗。(2) 另加不帶旗標的 L4 案例，從 M1 組建起跑：軟體渲染字串進來，斷言畫面是擋下說明、不進 sim、不進單機、佇列或房。從 /r/ 連結進入者 join_result=no_webgl2 且不罰。文案 user-advocate 補，預留 T 編號。(3) L4 的 CDP 合成按鍵，其 event.timeStamp 是瀏覽器派發時才蓋，帶有 CI 的排程抖動，因此 L4 只當功能與畫面證據。判定一致性、揮拍響應、handler 延遲這類時間列，證據只能來自 L3 的腳本化時間戳與基準機上的真鍵盤。gate 報告不得讓 L4 的綠燈出現在這些列。
  - Why: 若軟體渲染能由執行期開關或連結參數進對局，舊機與網咖玩家就可能被人傳連結進去用軟體渲染比賽，這正是 D47 要擋的。反過來只跑繞過版，擋下說明就從沒被測過。CDP 按鍵的時間戳混有 CI 抖動，用它當 D2、D3 的證據會得到不可信的綠燈。代價：L4 不能代表時間性能，這幾列只能等 L3 與基準機。
  - Held otherwise: skeptic 原案只寫「軟體 GL 只驗功能」，沒有限定繞過的方式，尚未回應。user-advocate 與 architect 反對執行期繞過，product-owner 接受發布包不含後門。
- **D55 伺服器保留每場輸入與控制紀錄 30 天，用於重現線上回報，不處置**: 伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，起始保留 30 天，到期刪除。排位賽局另依 vision §5.3 的可重算要求計。用途兩個：用黃金重播 harness 原樣重現線上的 desync_detected、stall_voided、voided_server、voided_desync 回報；離線重放。不加熱路徑程式碼，不進遙測 schema，不自動處置。逐 token 的判定等級分布腳本需要時才寫，M3b 前不要求。M0 量每場大小寫進 D40 成本表，超預算先縮保留期，不砍紀錄。M3b 放行加一項：從儲存紀錄取一場，重放後雜湊與當時一致，用黃金重播同一套 harness。玩家文案與 vision §10 不寫「已偵測作弊」，仍寫 v1 不處理。紀錄只含 token 與對局事件，範圍在 A5 之內。
  - Why: 偵測器若發現問題卻無法重現，等於沒有偵測。這份資料是排位賽本來就要可重算的同一份，這個議題要「線上怎麼發現、怎麼重現」就少不了它，所以雖然 brief 沒直接寫，仍納入。作弊偵測 v1 只做到事後可查：用固定 Perfect 時機自動出牌的外掛，線上偵測不到，這是已知限制。代價：儲存與隱私面變大，仍在 A5 範圍；外掛只能事後發現。
- **D56 玩家面：failure-scenarios 加兩欄，L0／L1 加文案機械檢查**: (1) failure-scenarios.md 固定欄位為 skeptic 的七欄（ID、誰引起、預期單一終態、誰被罰、測試編號、線上發現方式、關卡）加兩欄：「雙方畫面（T 編號）」與「玩家從失敗畫面到下一場可玩要按幾個鍵」。沒有對應 T 編號的列標「文案待補」，置於未覆蓋清單最上方，算未覆蓋，簽署權依 decision 1 的限制。「按幾個鍵」只記錄，不擋關卡。(2) L0／L1 每次合併跑四項檢查，屬零基準，擋合併：占位符以極值（最長暱稱、三位數秒、n 與上限）展開後仍 ≤30 字；把設定值 120 改成 100，T27 的上限跟著變，字串表搜不到寫死的 120 或 60（D16）；流程表引用的 T 編號必須存在，文案表每個 T 也必須被流程表引用；D15 房碼整理函式的純函式案例（全形、空白與連字號、整段網址、字集外字元），每案斷言送出與否與 join_result 值。只有輸入法吞鍵留給人工案例。(3) 完整一場的每個畫面轉換再斷言：DOM 文案等於 T 編號展開結果、主按鈕已聚焦且破壞性選項從不是預設焦點、整條路徑只用方向鍵、Enter、Esc 走得完。first_serve_ms 在這條測試只記錄，不當放行值（D10(5)）。gate 報告表頭分兩行：「機器打得完」與「新手打得完（vision §8.1 的 ≥9/12，沒量寫未測）」。
  - Why: 只斷言終態、雜湊、遙測，機器打得完、玩家卻看到錯的字或不知道下一步時，gate 仍然全綠。把玩家看到的字變成可斷言的，用的是已有的 T 編號與資訊，不新增放行條件。分成兩行，是為了不讓 owner 把「機器打得完」讀成「遊戲已經能玩」。代價：文案表與流程表要維持雙向引用，每改一則文案就多跑一次檢查。
  - Held otherwise: skeptic 對這幾點尚未回應。

Assumed until the owner of the project says otherwise:

- **A19** 內測期間每日看六個數字的讀數者是誰（owner 本人或 owner 指名的一位）？
  - Assumed: owner 或 owner 指名的一位會擔任讀數者，每日看六個數字：desync_detected 與重同步次數按瀏覽器分、voided_server 加 voided_desync 場數、stall_voided 占比、join_result 各值比例、match_started 對 match_completed 比例按 end_reason 拆、輸入降級數按 token 分布。姓名記在 docs/product。
  - If that is wrong: 沒有人時不開內測，自動配對（M3a）、排位（M3b）、雙打自動配對的 flag 保持關閉，陌生人入口不開。房碼與對 AI 只在 owner 邀請的人之間使用。自動關閉閾值無從鎖定，只有人工關閉。指名後才開內測，崩潰率那一列的內測局場數才開始累計。
- **A20** §8.1 的 12 人試玩或 M3a 前的觀察員走查招不到時，owner 是否仍接受開某個模式？（A8 只處理招不到時的調參依據，沒有處理出貨。）
  - Assumed: 不接受。「新手打得完」與「好玩」沒量到就寫「未測」，視同未通過，該模式的 flag 不開，product-owner 的簽署也不能替代。
  - If that is wrong: owner 若願意在「好玩未測」下出貨，須以書面決定接受。gate 報告該格仍寫「未測」，並在給 owner 的摘要最上方印出，不得改成通過。product-owner 仍只能簽不罰玩家、不影響判定、同步、單一終態的項目。
- **A21** owner 是否接受伺服器把每場的輸入紀錄與控制紀錄（含 token）保留 30 天，作為重現線上問題與排位可重算之用？
  - Assumed: 接受。紀錄只存在自家伺服器，只含 token 與對局事件，不含姓名、信箱等個資，不接第三方，到期刪除，範圍同 A5。
  - If that is wrong: owner 不接受時，保留期降到只留被偵測器標記的場次（desync_detected、stall_voided、voided_server、voided_desync），其餘不存。M3b 排位的可重算要求與「重放一場雜湊一致」的放行項要重新議，排位賽不開，直到 owner 與 product-owner 另定做法。

## Documents

- `docs/qa/test-strategy.md` (skeptic)
- `docs/qa/failure-scenarios.md` (skeptic)

### By the project's rules

Each role was given the rules that hold for the files it writes: `.claude/rules/agents.md`, `.claude/rules/architecture.md`, `.claude/rules/audit-checklist.md`, `.claude/rules/coding-style.md`, `.claude/rules/design-before-implementation.md`, `.claude/rules/docs-source-of-truth.md`, `.claude/rules/new-system-owner-boundary.md`, `.claude/rules/readiness-update-policy.md`, `.claude/rules/security.md`, `.claude/rules/testing.md`. What it wrote in this meeting was read against them by a reader who takes no side, and the owner put right what was found, once.

- skeptic: 5 point(s) found and put right
  - Found: `docs/qa/failure-scenarios.md` against `.claude/rules/docs-source-of-truth.md`: 路由規則 3 說「兩份文件需要同一資訊：一份定義、另一份連結，不複製」，禁止 2 說「同一現況在兩份文件各自維護」。failure-scenarios.md 把 test-strategy.md 已定義的門檻與量法整段抄了一份：QA-SOK-004 幾乎逐字複製 test-strategy.md §10「擋出貨：我方終止」列（累計 ≥300 場且 0 筆、1 筆即未通過、歸零重算、不足寫「樣本不足」）；QA-SOK-001 與 QA-SOK-002 複製 §7 的客戶端與伺服器 soak 條件（第 3 場後增量為 0、±200 ppm、50 場 rematch、RSS／event loop delay p99／active handles）；QA-NET-002 複製 §3 的 N3 (a)(b) 變體與處理規則。一邊改了門檻，另一邊就留著舊說法。
    - To put right: 門檻、場數與量法只留在 test-strategy.md（§3、§7、§10）。這幾列只保留該情境專屬的欄位（誰引起、誰被罰、線上發現方式、關卡），預期欄改成「見 test-strategy.md §10」之類的連結，不重抄數字。
  - Found: `docs/qa/test-strategy.md` against `.claude/rules/docs-source-of-truth.md`: §12「待補」第 4 項承認：「vision §8.3 的「流暢度」「揮拍響應」「完賽率」三列仍是舊寫法；本文件依 D42、D44、D52 寫，待 product-owner 更新」。禁止 6 說「決策或路線變了，卻只改一份文件，留下其他文件的舊說法。變更要在同一次作業內走完：定義處 → 連結它的文件 → 索引」。本文件同時又寫「p95 門檻在 vision §8.3（D42）」「判定通過條件在 D2 與 vision §8.3」，讀者會被指到還是舊寫法的那幾列。
    - To put right: 這一點在 docs/qa 內改不掉：vision-and-scope.md 不是 skeptic 寫的檔案。須由 product-owner 在同一次作業內改掉 vision §8.3 的三列並同步 docs/README.md。本文件在那之前把「待補 4」維持為明列的衝突，並避免引用那三列的舊數字；vision 改完後移除這一項。
  - Found: `docs/qa/test-strategy.md` against `.claude/rules/docs-source-of-truth.md`: docs/qa 列的「不得用於」是「另立工程事實：協定、時序與數值由工程文件定義，這裡只引用」。本文件 §1 自己也說「判定窗口、tick 數、回溯上限……不在這裡重寫……寫「讀設定值」」。但 §3 寫死「λ>7 tick 的輸入占比」，failure-scenarios.md 的 QA-NET-010 寫「λ=6、7、8 與 commit 水位」，這個 7 看起來就是回溯上限。test-strategy.md §6 與 QA-SIM-006 也寫死「第 7 局」，而局數規則由 physics-and-rules-spec.md 定義。上限一改，這些測試邊界就和定義處脫節。
    - To put right: λ 的邊界改寫成相對於設定值：「回溯上限 −1、等於、+1」。§3 的歸因記錄寫「超過回溯上限的輸入占比」。局數寫「規則設定的最大局數」，並引用 physics-and-rules-spec.md §6.6，不另寫數字。
  - Found: `docs/qa/failure-scenarios.md` against `.claude/rules/docs-source-of-truth.md`: 路由規則 3：「一份定義、另一份連結，不複製」。§8 把 player-flow.md 的整份流程列（N1…G2）對應到案例編號列了一遍，又寫「這份對應交給 user-advocate 回填 player-flow.md 的「待編」欄」，也就是同一份對應要在兩個檔案各維護一份。test-strategy.md §2 的 L0 檢查還在比對 player-flow.md 的案例欄。§7 的「畫面承諾」欄把 player-flow.md §4 的 T 編號文案內容也改寫了一遍。
    - To put right: 案例編號的定義處選一處：要嘛 player-flow.md 的案例欄是唯一定義處，本文件 §8 刪掉改成連結；要嘛本文件持有、player-flow.md 只連過來。§7 的「畫面承諾」欄只放 T 編號與要斷言的伺服器狀態，文案本身連到 player-flow.md §4。若要由 user-advocate 回填 player-flow.md，這部分在 docs/qa 內做不完，須在交接時說明。
  - Found: `docs/qa/test-strategy.md` against `.claude/rules/docs-source-of-truth.md`: §9 寫「每個模式一個 feature flag（排位已有，補休閒自動配對與雙打自動配對）」。本文件檔頭是 Status: Plan，並寫「尚無實作」。規則說「還沒實作的設計是 `Plan`」，「實作並驗證過才是 `Current State`」。「排位已有」讀起來是這個 flag 已經存在，而本次規劃沒有任何東西已實作，這句話宣稱了 Plan 狀態不帶的現況。
    - To put right: 改成設計層的說法，例如「排位的 flag 已在 vision 定義，休閒自動配對與雙打自動配對的 flag 待補」，並點名定義它的文件或決定編號。
