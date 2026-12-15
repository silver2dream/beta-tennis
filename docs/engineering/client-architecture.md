# 客戶端架構：技術棧、渲染結構與角色動畫

**Status**: Plan
**Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
**Owner**: architect

## 1. 範圍與讀法

本文件定義瀏覽器客戶端：技術棧、客戶端內部的分層與模組、幀迴圈與時間、單機迴路、three.js 場景與預算、素材管線與載入、動畫執行期、主執行緒與 Worker 的判準、渲染與載入的故障路徑、客戶端的重試與冪等、運維與 readiness 影響。

別處定義的事，這裡只引用：

| 主題 | 定義處 |
|---|---|
| rules 調參表與數值（窗口、延遲、硬直、移動倍率、S_ball、擊球停頓、FOV 推入）、鍵位、輸入層規則、動作清單、Esc 選單 | docs/ux/controls-and-game-feel.md（§12、§3、§8.3、§10） |
| 座標、predictContact、solveLaunch、高度帶與 N_ik、每分結束列舉 | docs/engineering/physics-and-rules-spec.md（§4、§8、§9、§12、§6.4） |
| 線上協定、傳輸介面、RTT 估計器、回溯執行器、時鐘修正、λ 不等式 | docs/engineering/netcode-architecture.md |
| 輸入重複與遺失的處理、握手、斷線重連與完整快照重同步 | docs/engineering/netcode-architecture.md（D18、D32、D34） |
| 技術棧（語言與建置、渲染、執行期依賴、音效、選單、瀏覽器範圍） | docs/engineering/architecture.md（D48(1)、D66） |
| 整個 repo 的套件切分、套件間依賴方向、CI 擋依賴的規則 | docs/engineering/architecture.md（D48） |
| 契約程式碼位置、環境變數表、部署 | docs/engineering/architecture.md |
| 放行門檻（流暢度、首載、揮拍響應、音效排程、球不瞬移）與關卡、基準機的規格紀錄 | docs/product/vision-and-scope.md（§7、§8.3）；基準機規格記在 docs/product（D70(3)） |
| 流程、畫面狀態、文案 | docs/ux/player-flow.md |
| 遙測事件與欄位、join_result 列舉 | 契約程式碼（位置在 docs/engineering/architecture.md）；join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md §10.4；docs/qa 只引用 |
| 本機日誌取回、測試案例與量測工具 | docs/qa |

本文件的數字都是起始值，標明由誰鎖定者除外。放行值只在 vision。只走本機日誌的項目（handler 延遲、rAF p95、client_lag、AudioContext 延遲）不進遙測，不當放行條件（D25、D43、D71）。

## 2. 權威邊界

- 伺服器是唯一裁定者（D34）。客戶端沒有任何訊息能帶擊球結果、等級或得分。客戶端在本機跑同一份 sim 做預測與顯示，與伺服器紀錄不同時回溯，機制在 netcode-architecture.md。
- 客戶端自己負責：輸入蓋章（event.timeStamp 換成 tick）、畫面、音效排程、本機日誌、遙測的送出。
- 單機對 AI 沒有伺服器，同一份 RoomLoop 在客戶端內跑（§6）。單機重播不當伺服器權威紀錄。
- 客戶端只存兩個本機開關（落點預覽、減少動態效果），不綁 token（controls §10）。
- 客戶端的驗證只為少送無效請求（例如房碼欄的本機正規化，D15）。伺服器的驗證不依賴它。

**資料路徑**：

- 寫入：keydown，經 input（event.code、isComposing、repeat 過濾，規則在 controls §3），在同一個 handler 內換算 tick 並 `transport.send`。同一份輸入餵本機回溯執行器做預測。
- 讀取：伺服器的 canonical 輸入紀錄，經 net 的回溯執行器，得到 sim 狀態，再得到 SimView，再由 view 內插與加渲染誤差偏移（§8），最後交給 three。
- 一致性只有一個機制：回溯重算（D34）。view 內的渲染誤差偏移只是顯示平滑，不是第二套修正（D46）。

## 3. 技術棧

技術棧的選擇（語言與建置、渲染與 WebGL2、執行期依賴與 wasm 解碼器的發佈方式、不用的函式庫、音效、選單與房碼欄的 DOM 覆蓋層、瀏覽器範圍）定義在 docs/engineering/architecture.md（D48(1)、D66），本文件不重寫。本文件其餘各節以它為前提。

## 4. 客戶端分層與模組

整個 repo 的套件切分、套件間的依賴方向，以及 CI 擋依賴的規則，定義在 docs/engineering/architecture.md（D48），本文件不重述。本節只寫客戶端內部的模組責任與 view 的讀寫規則。

- three 只在 client 的 view 模組內出現。
- client 取得 RoomLoop 只經 server 的 `room` 進入點，進入點的限制與依賴規則在 architecture.md。RoomLoop 與伺服器是同一份程式碼（§6）。
- view 只讀 SimView：tick N 與 N−1 的狀態，加兩串事件。**預測事件**在接觸 tick 即可見，驅動判定字、音效、停頓與鏡頭。**已 commit 事件**在 commit 水位越過該 tick 後可見，驅動比分與 point_end_reason 文字（D39）。view 不寫入 sim。
- 擊球類型與落點預覽圈只呼叫 predictContact，渲染層不自行重算（D19）。每分結束的原因詞與落地印記取自 sim 輸出，不自行重算（D33）。
- 組合根在 client 的進入點，建立 Clock、Transport、回溯執行器、view、input、audio、ui。線上與單機只在 Transport、Clock、LagPolicy 的建構上不同，迴圈與分層不分叉。
- 玩家可見文案裡的 RTT 門檻值（配對門檻、品質燈門檻）由設定值注入，不寫死在字串，本文件不定數值（D16）。

**client 模組**：

| 模組 | 責任 |
|---|---|
| input | event.code、isComposing 與 repeat 過濾、失焦清鍵、蓋章。選單開著時遊戲按鍵不進 sim（controls §10） |
| view | 場景、角色與動畫、鏡頭、特效、渲染誤差偏移 |
| audio | AudioContext 排程。「按任意鍵開始」那一鍵解鎖（D10） |
| ui | ui_state 表、訊息資源表、房碼欄。每個畫面狀態一列：進入條件、訊息編號、可用輸入、離開條件；狀態與轉換以 player-flow.md 為準 |
| loader | 兩層載入、重試、故障路徑（§9、§12） |
| 日誌與遙測 | 遙測送出、本機日誌、量測用的幀記錄器（§11、§13） |

## 5. 幀迴圈與時間

- rAF 驅動，固定 60 Hz tick 加 alpha 內插（N−1 到 N）。30、60、144 Hz 螢幕走同一條路徑。
- 每幀：時鐘給出目標 tick，交回溯執行器推進，view 以 alpha 內插。**每幀追趕上限 12 tick**（起始值，M0 校正）：單一 rAF 要推進的 tick 數超過它時視同時鐘階躍（D48(3)），之後的處理照 netcode-architecture.md §3.4（D39），畫面與文案在 player-flow §3。這個上限須 ≤ `ring_ticks`、≥ `clock_err_resync`，所以超過它的階躍在飛行中一定達到 §3.4 的快照門檻；兩個名稱與起始值在 netcode-architecture.md §14。
- 分頁隱藏：線上局回來的處理照 netcode-architecture.md §3.4（D39）。單機局暫停（§6）。
- **蓋章**：keydown 處理函式內直接蓋章並 `transport.send`，不經 rAF。換算是純函數 `stampTick(eventTimeStamp, timeOrigin)`，時間原點是參數，不讀全域時鐘。線上的原點與 offset 在 netcode-architecture.md。
- **單機蓋章**：虛擬時鐘上次 rAF 的 tick，加自該 rAF 起經過的時間，上限為下一次 step 的最大前進量。解析度 1 tick，不讀 rAF 邊界值（30 fps 下那是 2 tick，比 D2 的 ≤1 tick 粗）（D43）。
- **音效**：AudioContext 把擊球音效排程到接觸 tick 的牆鐘時刻，不在 rAF 內播放。keydown 到接觸有足夠提前量可預排。文件一律寫「排程到同一 tick」，不寫成玩家聽到的同步（D71(3)）。
- **幀率獨立**：sim、輸入時間戳、判定、音效排程不依賴幀率。在 20、30、60、144 fps 節流下，雜湊與音效排程 tick 必須相同；D2、D18、D34 的任何 tick 數都不因幀率改動（D70(4)）。

## 6. 單機迴路（loopback）

- RoomLoop 以注入的 Clock 與 LagPolicy 建構。單機用虛擬時鐘，lag 關閉，不採 Worker（D48）。由 rAF 呼叫 `step(targetTick)` 推進，沒有 4 ms heartbeat。
- 虛擬時鐘每個 rAF 最多前進 4 tick（起始值，M0 校正）。超出的時間丟棄，卡頓只表現為慢動作。
- 分頁隱藏時暫停並凍結時鐘，回來顯示「按任意鍵繼續」（文案在 player-flow.md）。
- 重播表頭寫入 lag_policy 與 clock 種類。
- 單機的 g_ex 與 server_lag 關閉，玩家端的卡頓不記成伺服器停頓（D48(4)）。
- 單機手感結論標「暫定，待 M0 連線驗證」（D1）。
- 單機只有一份狀態，沒有回溯，渲染誤差偏移恆為 0。

## 7. 場景與渲染預算

**組成**：

- 靜態：場地、網、看台合併成靜態網格，≤8 draw call，AO 烘進貼圖。
- 動態：1v1 兩個、雙打四個 SkinnedMesh 角色、球、球影 decal、落點預覽圈、來球預測圈。M4 再加球權標記。

**預算**（D48，超出者由 asset-lint 與 CI 擋下）：

| 項目 | 上限 |
|---|---|
| 整幀 draw call | ≤150 |
| 整幀三角形 | ≤120k（每隻角色 ≤15k、場景 ≤50k） |
| 骨 | ≤60 |
| 貼圖 | ≤1024²，一律 KTX2 |
| 陰影 | 一張 1024² 方向光貼圖，只有角色投射 |
| 球影 | 貼地 decal，不依賴陰影貼圖，永遠開（controls §7.5） |
| 後處理 | 無，只用原生 MSAA |
| 渲染緩衝 | ≤1920×1080，高 DPI 不放大 |

- **不做動態解析度**，Esc 選單不加畫質項。流暢度在解析度 1.0 量測（D70(1)）。
- **達不到流暢度門檻時**（vision §8.3），依序砍渲染成本，每砍一步在基準機重量一次（D70(2)）：
  1. 關原生 MSAA。
  2. 角色陰影從 1024² 改為 512²。
  3. 降場景三角形。
  4. 降角色三角形，並重跑 asset-lint。

  不動渲染解析度。全部砍完仍不過時，由 product-owner 以新決定退到 30 fps 版，決定中寫明已砍的項目；不悄悄放寬。
- **鏡頭**放在本機玩家底線後，不鏡像場景，sim 座標不翻。兩邊鏡頭的方向對應只在這一處處理（physics-and-rules-spec.md §4.1、§13.2）。跟隨阻尼與 FOV 推入的數值在 controls §12。
- **預編**：載入畫面以 `renderer.compile` 加離屏預渲每個材質與特效變體，貼圖也在此上傳。對局中不上傳貼圖。進對局後新增 shader program 數為 0，列為自動測試（§14）。
- **場地**：hard、clay、grass 共用同一個場地網格，只換 KTX2 貼圖與配色，不增加 draw call，放在上表與 §9 的預算內；所選場地的貼圖在載入畫面上傳。放不進時先砍草地、再砍紅土。只有結構測試已過的場地才在組建啟用（D65(3)）。

## 8. 渲染誤差偏移與對手動畫

**渲染誤差偏移**（D46）：view 內唯一一個，範圍是球與對手角色。

- 回溯重算發生時，偏移等於回溯前已顯示的渲染位置，減去回溯後的渲染位置。連續回溯時累加。
- 之後以固定衰減歸零。衰減以毫秒計，不以渲染幀計。時間常數起始值 100 ms，M0 灰盒校正。
- 偏移不進狀態雜湊，不回饋 sim。

**單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。鎖定順序照 D38(1)：先用一組探索 seed 做 N2、N3 重放，architect 附推導提案上限（尺度用球徑或 1080p 下可見位移，不取觀察值的 p99），product-owner 鎖定並記入 docs/decisions.md，驗收跑用另一組 seed，鎖定後不得改；驗收失敗走 netcode-architecture.md §12.2 的處理表（D35），不改上限。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。

**對手動畫的兩個時間純函數**（D38(4)，M0 只測這兩個）：

| 設定值 | 內容 | 起始值 |
|---|---|---|
| anim_ff_max | 對手揮拍紀錄遲到時，動畫從已過時間快轉的速度倍率上限。超過就改短混合，不做姿勢瞬變 | 2.0 倍 |
| opp_extrap_max_ticks | 對手「維持最後輸入」的外插最多幾 tick，不得超過 commit 視窗。超過依放鍵減速站定 | 6 tick |

M0 灰盒量後校正。其他文件引用這兩個名稱，不抄數值。

## 9. 素材管線與載入（計畫）

本節在第一週 go/no-go 通過前都是計畫，不是事實。授權不在管線內查核（D8）。go/no-go 不過時改用現成的模型與動作庫（D45(1)），這裡的預算與流程要重估。

**流程**（D45）：

1. 輸入：Meshy 與 Kimodo 的原始輸出、版本與 hash，進 Git LFS。不靠再生成。
2. 一條指令從原始檔重建，只經 repo 內腳本化的步驟：減面、把 Kimodo 片段重定向到 rig_v1（D75(3)）、剝除根位移、meshopt、KTX2。
3. 人工步驟為 0。需要 DCC 手修才過者視為不過，該角色或片段重生；仍不過就改用現成的模型與動作庫（D45(1)）。
4. 通過 asset-lint 才產出，檔名帶 content hash。

**檔案**：

- rig_v1 是第一週 go/no-go 通過時，3 段 Kimodo 揮拍所套用的 Meshy 角色骨架。通過當下凍結骨名與層級（含 root 與 racket_socket）。4 個角色共用。
- 4 個角色 GLB 只含 mesh 與 skin，減面到 ≤15k 三角形。
- 動作集是一個 clips.glb，4 角色共用，不複製四份。
- 每個揮拍片段的 extras：contact_frame、原始起手到接觸的時間（算重定時倍率，D21）、拍面接觸高度與 IK 補償（D28）。接觸幀與高度帶的驗收量法在 controls §8.3、physics-and-rules-spec.md §12，這裡不重寫。

**asset-lint**，任一不過 build 失敗：

- metadata：骨名等於 rig_v1、三角形、骨數、貼圖尺寸、extras 齊全、預算。
- 內容 (a)：每個片段在剝除後根骨位移必須為零（D28）。
- 內容 (b)：contact_frame 由 lint 自己從 racket_socket 的速度峰值算出，與 extras 寫的值差 >1 tick 即失敗。
- 第一週的 3 段片段先驗證 (b)：算出的值須與人工標註的接觸幀相差 ≤1 tick，否則改算法並記錄，不是刪除這項檢查。go/no-go 只驗 3 段，M1 其餘片段靠 lint 擋。

**40 MB 預算分配**（預算，不是量測；總量門檻在 vision §8.3）：

| 項目 | 上限 |
|---|---|
| 角色 | 4 × ≤2.5 MB |
| clips.glb | ≤5 MB |
| 場景 | ≤8 MB |
| 音效（Opus） | ≤5 MB |
| 程式（gzip） | ≤2 MB |
| 留作 M1 超支 | ≥10 MB |

**載入分層**：

- 關鍵路徑 ≤16 MB：程式、場景、本場玩家與 AI 兩個角色、clips、發球與擊球音效。上表中屬關鍵路徑的各項上限相加大於 16 MB，所以這些項目是上限而不是配額，asset-lint 以關鍵路徑合計為準。
- 其餘兩個角色在第一場結果畫面後載入。對局中不上傳貼圖。
- 檔名帶 content hash 的資源設 immutable，二次造訪下載 0 位元組。
- 「10 秒內可操作」量到「按任意鍵開始」可按為止（D10）。
- M1 實測放不下時，回議改數字或砍面，不悄悄放寬。

## 10. 動畫執行期

- AnimationMixer 的時間由 sim 手動設定：（sim tick − 動作起始 tick）換成秒，不吃牆鐘。根位移只來自 sim，撲球位移也由 sim 給（D28）。
- 三層：下半身 8 向 2D blend，脊椎以上的揮拍遮罩，撲球全身覆蓋。遮罩後是否自然，列入第一週 3 段片段的量測項，不新增 go/no-go 條件（D21）。
- 揮拍類型（一般、截擊、撲球）在 keydown 當下由 predictContact 決定，動畫只讀不重算（D19）。
- **擊球停頓**只偏移姿勢層時間：動畫時間等於 sim 時間減累計停頓，之後數個渲染幀內追回。不暫停 sim，不碰音效排程，角色與球位置不受影響（controls §7.3）。
- 30 fps 下停頓的步階（controls §7.3）小於一個渲染幀。停頓以毫秒表述，實際顯示依幀取整。日誌記幀時間（§11）。

**揮拍響應**（D71(1)）：

- 以毫秒表述。量法：keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算。
- 由 architect 加在 20、30、60、144 fps 節流測試上，M0 灰盒在基準機量。
- 鎖定值以 60 fps 為放行基準，以推導定：一個渲染間隔（16.7 ms）加量到的 handler 延遲 p99，不取觀察到的 p95 反推；30 fps 的值只記錄。鎖定前 vision 不寫數字，這項不是放行條件；鎖定後掛 M1，與流暢度同機同次量測。
- 若依 D70(2) 以新決定退到 30 fps，本項改以 30 fps 重新推導並鎖定。

**引拍準備姿勢**（D21(4)、D71(2)）維持條件式，不預設為必做。任一成立才做：

1. D21 的重定時倍率超標。
2. 第一週 3 段揮拍片段在 60 fps 渲染下，掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF」到「接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。計法含首幀、不含接觸 tick 所在幀。N 尚未鎖定，由 product-owner 在量測前以新決定鎖定並記入 docs/decisions.md（提案與推導在 docs/plans/20261208-three-js/ 的決定票），量測後不得改。若依 D70(2) 退到 30 fps，用同一個 N 在 30 fps 重量一次。

觸發後：球靠近時（起始值：預測零點前 30 tick 內）自動進入姿勢，依球在角色哪一側選正手或反手，keydown 只觸發前揮。它是純視覺，不進調參表，不改接觸 tick 與判定窗。地面正手、反手各一個引拍片段進 M1 片段清單。

**音效日誌**：M1、M2 本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不可用記「缺」，只走日誌（D71(3)）。藍牙等輸出裝置的延遲量不到，文件不替玩家保證同步。

## 11. 效能、主執行緒與 Worker

**流暢度**（D70）：

- 放行門檻值與關卡在 vision §8.3，量測工具在 docs/qa。判準以 rAF 回呼時間戳算出的間隔百分位計，以 60 fps 為放行基準；30 fps 只在 product-owner 依 §7 的砍線以新決定退版後才是門檻。
- 基準機是團隊現用的筆電，規格（CPU、GPU、記憶體、螢幕更新率、電源模式）由 product-owner 在第一次量測時記入 docs/product。量測時插電、平衡模式；雙顯卡筆電在 Windows 圖形設定中強制瀏覽器用內顯；面板高於 60 Hz 時設為 60 Hz（D70(3)）。量測機器的規格與 docs/product 記錄的不同，該次量測視為未測（D72(1)）。
- M1 通過須有基準機實測值且達標，M2 連線組建再量一次；不以 CI 軟體 GL、桌機顯卡或「未測」代替（D70(4)）。
- 客戶端內建幀記錄器，供量測與日誌使用，記錄 rAF 回呼時間戳算出的間隔、螢幕更新率、JS 每幀時間、handler 延遲。
- 畫面不封頂，跑到螢幕更新率。
- Edge、Firefox 支援但不承諾幀率，只靠夜跑記錄 rAF 間隔。

**主執行緒預算**：JS 每幀（不含 GPU 等待）p95 ≤6 ms、p99 ≤10 ms，是起始值，product-owner 鎖定前不是放行條件（D43）。M0 灰盒在基準機量，只量 JS 每幀與 handler 延遲，不當放行；M1 組建（真角色、多個 mixer）重量一次。

**handler 延遲**（D43）：

- 命名 handler_lag，量 keydown 與 WS 收包各一，`performance.now() − event.timeStamp`，取 p50 與 p99，M0 灰盒在基準機量。
- handler_lag 併入 netcode-architecture.md 的 λ 不等式，作為客戶端項。
- 20、30、60、144 fps 節流只調低 view 幀率，沒有阻塞主執行緒，量不到這條路徑。

**客戶端阻塞注入**（D43）：

- N2 重放中對主執行緒注入 16、33、50、100 ms 阻塞，記錄被降級的輸入數，並帶 client_lag 歸因旗標。
- 可吸收的阻塞上限由 architect 提案、product-owner 鎖定，不先編數字。
- client_lag 只出現在測試輸出與本機日誌，不進遙測，D20 欄位不變。
- 測試併入 D1(b) 的 harness，不新增 M0 出口條件。
- M1、M2 本機日誌加 handler_lag p99 與 rAF p95。D35 做失敗歸因時，先用這兩項排除客戶端卡頓。

**幀時間日誌**：M1 本機日誌的擊球停頓與每次調整都帶幀時間 p50、p95 與更新率。p95 超過流暢度放行門檻設定值（vision §8.3）的場次不納入手感結論，門檻改變時讀新的設定值（D70(5)）。

**搬 Worker 的判準**（D43）：

- 判準是基準機 JS p99 >10 ms。M0 出口審查依灰盒量測決定，M1 組建重量一次，由 product-owner 決定，決定與理由以新決定記入 docs/decisions.md，docs/product 只放決定後的結論。
- 搬動改的是 keydown→tick→WS 輸入路徑，預先做兩件事（D43(6)）：時間戳換算是帶時間原點參數的純函數（§5）；net 只依賴傳輸介面。M0 CI 讓 bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊須與主執行緒拓撲相同，併入 D1(a)(b)。
- 若 M1 觸發搬移，D1(b) 的 N2、N3 判定一致性套件須在新拓撲重跑通過，列為 M1 放行的一項。

## 12. 渲染與載入的故障路徑

測試由 skeptic 寫進 docs/qa，architect 審，從 M1 組建起跑，不是 M0 出口條件（D47）。

| 情境 | 行為 | 記錄 |
|---|---|---|
| 沒有 WebGL2 | 載入階段偵測，包含 renderer 字串顯示為軟體渲染的情況（字串表進版控），視同沒有。擋下並用一句話說明原因，不進單機、佇列或房，不用軟體渲染進比賽 | 從 /r/ 房碼連結進入者記為 D6 的開賽前失敗，不罰；join_result=no_webgl2 |
| 對局中 webglcontextlost | sim 雜湊與輸入送出不中斷。還原後的資源重建與 shader 重編排在下一個重置段，期間顯示「畫面恢復中」（文案 user-advocate 定）。進對局後新增 shader program 數的基準在重編完成時重設，重設後仍須為 0 | 無 |
| KTX2 或 meshopt 的 wasm 解碼失敗、延後角色載入失敗 | 不進對局，可重試。延後角色失敗時退回已載入的角色，不影響已載入的玩法 | join_result=load_timeout |

join_result 的列舉以契約程式碼為準，隨遙測 schema 版本進版控（D17）；描述見 docs/engineering/matchmaker-and-room-codes.md §10.4，docs/qa 只引用。玩家端的這些失敗不罰玩家（D6）。

**升 three 版本的門檻**（D47）：黃金重播只證明 sim 沒動（sim 不 import three），不算。改為三項：

1. 所有 GLB（4 角色與 clips）走真實載入路徑成功。
2. 進對局後新增 shader program 數為 0。
3. 基準機上的流暢度不劣於上一版，容差由 architect 定。

### 12.1 重試與冪等

載入的重試由 loader 負責；輸入與連線的重送、去重與重連由 net 與伺服器負責，規則在 netcode-architecture.md（§1）。本小節的數字是起始值，M1 組建量測後由 architect 校正。

**載入重試**：

| 失敗 | 行為 |
|---|---|
| 取得失敗（網路錯誤、逾時、5xx） | 每個資源自動重試最多 3 次，間隔 1、2、4 秒。單一請求 15 秒無進度視為逾時 |
| 4xx | 不重試。資源不存在是建置錯誤，直接視為失敗 |
| 解碼失敗（KTX2、meshopt 的 wasm 初始化或解碼） | 重新初始化該解碼器後重解一次，仍失敗不再自動重試 |
| 額度用盡 | 進上表「可重試」的狀態並照上表記錄。玩家手動重試走同一條載入路徑，每個資源重新給完整額度 |

- 重試是安全的：資源檔名帶 content hash 且不可變（§9），重複取得與重複解碼的結果相同，沒有副作用。重試以單一資源為粒度，不重啟整個載入流程；同一資源同時只有一個進行中的請求。
- 重試前丟棄該資源的半成品，不留下部分上傳的 GPU 資源（上傳規則在 §7）。
- 自動重試期間不記 join_result；額度用盡才照 §12 表記錄，不因重試而多記。
- 延後角色（§9）的背景重試同上表；額度用盡退回已載入的角色（§12 表）。
- 重試中與失敗後玩家看到的畫面與文案在 player-flow.md，不在這裡定。

**客戶端寫入路徑**：

- keydown 輸入：客戶端不逐筆重送，不維護重送佇列。傳輸介面是資料報語意，不暴露重傳（D34(3)）；單包遺失由每包帶的近期 tick 冗餘與電平狀態吸收（D34(1)、D18）。同一個輸入出現在多個封包是設計內的重複。
- 去重與遲到、重複的裁定在伺服器：它是 canonical 輸入紀錄的唯一寫入者（D34），客戶端只套用下行的 canonical 紀錄。客戶端自己負責的只有一件事：同一次按下只產生一個邊緣，repeat 在 input 層過濾（controls §3）。
- 斷線重連：客戶端不補送斷線期間的輸入。重連後丟棄本機預測歷史，狀態以伺服器的完整快照重建（D12(2)、D32、D39）。握手、resync_ack 與重連次數預算（D6）的規則在 netcode-architecture.md。舊時鐘 offset 蓋出的時間戳由伺服器改寫或拒絕（D39(3)），客戶端不自行補救。
- 房碼加入：房碼欄同一時間只有一個進行中的加入請求，結果回來前相同輸入不重送，避免一次輸入變成兩次錯誤嘗試（D14、D15）。
- 單機（§6）沒有傳輸，沒有重送與重連。
- 遙測送出的重試與冪等見 §17。

## 13. UI、遙測與日誌

- ui 層的狀態與文案編號以 player-flow.md 為準，字串全在訊息資源表：zh-Hant 與 en 各一份，T 編號一一對應，依瀏覽器語言清單判讀（D66）。版本不符時顯示「重新整理」的提示，握手規則在 netcode-architecture.md。
- **遙測**：事件清單與欄位以契約程式碼為準（位置在 docs/engineering/architecture.md，D17、D20），docs/qa 只引用。單機局由客戶端補送，線上局以伺服器端 end_reason 為準。所有事件帶 match_id 與序號。match_progress 只在局間送出。收集端 M1 起就要有。
- **本機日誌**：項目在 controls §13，只走日誌，不進遙測。試玩組建（不是玩家版）每場結束自動把本機日誌上傳到收集端上與遙測分開的通道，開場一句話說明會上傳；上傳失敗時才提供匯出按鈕。上傳成功率的量測在 docs/qa（D25(4)、D68(3)）。
- 滑動修正次數、client_lag 只記本機與伺服器日誌，不進遙測（D39、D43）。

## 14. 測試

下表是本文件要求的測試。案例與量測工具細節在 docs/qa。M0 的項目併入 D1(a)(b)，不新增出口條件。

| 測試 | 斷言 | 關卡 |
|---|---|---|
| 分層 | architecture.md 的依賴規則被違反即 CI 失敗（lint 加 dependency-cruiser） | M0 |
| 幀率獨立 | 同一份輸入紀錄在 view 迴圈節流到 20、30、60、144 fps：sim 雜湊與音效排程 tick 完全相同 | M0 |
| 蓋章換算 | 同上節流下，蓋章與同一事件的 event.timeStamp 換算相差 ≤1 tick | M0 |
| 單機抗卡頓 | 注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏：無任何一分作廢、server_lag 為 0、每筆輸入以蓋章 tick 套用、恢復時 sim tick 等於隱藏時的 tick | M0 灰盒起，M1 起玩家可見 |
| 單機與線上一致 | 同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑下，sim 雜湊與事件串完全相同 | M0 灰盒起 |
| 拓撲 | bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊與主執行緒相同 | M0 |
| 阻塞注入 | §11 | M0 |
| 單幀修正量 | §8，四種節流取最差 | M0 灰盒 |
| 揮拍響應 | §10，四種節流與最壞相位掃描；M0 灰盒量測，鎖定後 M1 放行 | M0 量測、M1 放行 |
| asset-lint 與重建 | §9；3 段片段先驗 (b)，其餘片段 M1 | 第一週起 |
| shader 數 | 進對局後新增 shader program 數為 0 | M1 |
| 故障路徑 | §12 三項 | M1 組建起 |
| 升 three | §12 三項 | 每次升版 |
| 流暢度與首載 | 基準機量測，vision §8.3 | M1 放行，M2 再量 |

## 15. 待鎖定

| 項目 | 誰定 | 何時 |
|---|---|---|
| JS 每幀 p95 ≤6 ms、p99 ≤10 ms 是否採為放行 | product-owner | M0 灰盒量測後 |
| 是否搬 Worker | product-owner | M0 出口審查；M1 組建重量 |
| 可吸收的阻塞上限 | architect 提案，product-owner 鎖定 | M0 量測後 |
| 單幀修正量上限與超標幀數 | architect 提案，product-owner 鎖定 | M0 探索 seed 後，驗收前 |
| 揮拍響應的毫秒值 | product-owner | M0 灰盒量完 |
| 引拍姿勢的 N | architect 提案（docs/plans/20261208-three-js/ 的決定票），product-owner 鎖定並記入 docs/decisions.md | 量測前 |
| 重定時倍率上限 | user-advocate 與 architect 提案，product-owner 鎖定 | 第一週 |
| M1 片段總數 | product-owner | go/no-go 通過後 |
| N_ik 與觸及高度範圍 | physics-and-rules-spec.md §14 | M0 出口前 |
| 虛擬時鐘每幀 4 tick、追趕 12 tick、偏移時間常數 100 ms、anim_ff_max、opp_extrap_max_ticks | architect | M0 灰盒校正 |
| 基準機規格（CPU、GPU、記憶體、螢幕更新率、電源模式） | product-owner 記入 docs/product | 第一次量測時 |

## 16. 假設與已知風險

- **基準機**：團隊現用的筆電就是基準機（D70(3)）。內顯若明顯強於 Iris Xe 級，報告寫「基準機強於原假設」，低階筆電的幀率沒有證據，不寫成已涵蓋。
- **骨架相容性**：Kimodo 輸出能不能套到 Meshy 模型上，由 agent 在第一週 go/no-go 以 repo 內的腳本重定向到 rig_v1 試做，結果寫進 go/no-go 紀錄（D75(3)）。不相容時照 D45 重生，或改用腳本化的重定向方式；仍不過就改用現成的模型與動作庫，§9 的預算與 M1 工期重估（D45(1)）。
- **瀏覽器範圍**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除（D48(1)、D70(4)）。
- **語言判讀**：瀏覽器是英文介面的中文玩家會看到英文，要自己改網址或瀏覽器語言；英文文案沒有母語審稿（D66）。
- **單一主執行緒**：渲染卡頓、GC 與回溯重算會延後 keydown 處理與 WS 收發，吃掉回溯餘裕。預算是起始值，未驗證，要等 M0 灰盒量測。
- **退到 30 fps 時**：接觸前可見的前揮幀數與停頓步階都受影響，揮拍響應改以 30 fps 重新推導並鎖定，引拍姿勢用同一個 N 在 30 fps 重量（D71）。
- **主觀手感**：只剩有人試玩時的口頭回饋與 D20、D36 的計數，沒有人時手感結論標暫定（D68(4)）。
- **素材**：Meshy 與 Kimodo 的輸出沒人看過，M1 工期完全靠第一週 go/no-go。
- **預算**：40 MB 與 draw call 預算若 M1 實測放不下，回議改數字或砍面；場地先砍草地、再砍紅土（§7）。達不到 60 fps 時先砍畫面，抗鋸齒與陰影會變差（§7，D70(2)）。

## 17. 運維與 readiness 影響

這份設計是 Plan，沒有任何部署設定、CI 或 readiness 文件已照它改過。下表列出它要求別處同步的項目：要求的內容寫在這裡，名稱、設定值與定義在右欄的文件（§1）。依 readiness 規則，這些改動與實作同一個 PR 進。

| 項目 | 這份設計要求 | 同步到 |
|---|---|---|
| 客戶端端點設定 | 客戶端要知道遊戲行程的網域與遙測收集端的位址（網域由 owner 在 M2 開工前提供，D69(3)；配對器不在對局路徑上）。名稱與來源由環境變數表定義，本文件不定 | architecture.md 的環境變數表；部署設定 |
| 遙測收集端（§13） | M1 起存在的自家伺服器端服務（D17(3)，不接第三方）。客戶端只送出，不等回應；收集端不可用時的客戶端行為見下 | 部署設定的服務定義；architecture.md 的部署段 |
| 試玩日誌上傳（§13） | 收集端上與遙測分開的通道，只有試玩組建會呼叫；失敗時客戶端提供匯出，不影響對局 | 部署設定的服務定義；architecture.md 的環境變數表 |
| 靜態資源快取（§9） | 帶 content hash 的檔名回 immutable 快取標頭；入口 HTML 與其他不帶 hash 的檔案不設 immutable，否則新版不會被取得；不用第三方 CDN（§3） | 部署設定的靜態主機標頭 |
| wasm 解碼器（§3） | 隨建置產物同源發佈，.wasm 以 application/wasm 提供 | 部署設定的靜態主機標頭 |
| Git LFS（§9） | 素材重建需要 LFS 物件；建置與 CI 須能取得，LFS 的儲存與流量是新的外部依賴 | CI 設定；.ai/config.yaml 的 verify |
| CI 新增檢查 | §14 表中屬 CI 的測試與 asset-lint 重建。流暢度、首載與揮拍響應的基準機量測不在 CI，沒有基準機不以 CI 替代（D70(3)） | .ai/config.yaml 的 verify，再執行 awkit generate |
| 首載流量 | 40 MB 總預算與 16 MB 關鍵路徑（§9）是出口流量的輸入；成本表引用這兩個數字，不複製（D40） | 伺服器成本表（D40） |

**收集端不可用時的客戶端降級**（D17）：

- 遙測送出走非阻塞路徑，不在 rAF 與 keydown handler 內等待。失敗不影響 sim、輸入送出與畫面，也不對玩家顯示錯誤。收集端不是進對局的前置條件。
- 事件帶 match_id 與序號，伺服器端去重（D17），所以重送是冪等的。
- 送出失敗時事件留在記憶體佇列，退避重送：間隔 2、4、8 秒，最多 3 次。佇列上限起始 64 筆，超過丟最舊者；match_progress 是累計值（D20），丟舊留新不損失資訊。
- 額度用盡仍失敗的事件丟棄，本機日誌記一次「遙測遺失」計數。這個計數供 D17(3) 的 M1 遺失率對照；超過約定值的指標不得當放行條件。
- 關頁時以 sendBeacon 盡力送出，不保證送達；完賽率的定義不依賴它（D17(3)）。
- 單機局的遙測由客戶端補送（§13），收集端不可用時它們最容易遺失，處理方式同上。

上列每一項在 M1 組建通過前都是計畫；readiness 的證據用部署設定的檢查結果與測試輸出，不用設計目標。
