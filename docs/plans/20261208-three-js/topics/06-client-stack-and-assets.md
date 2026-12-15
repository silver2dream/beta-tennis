# Plan 20261208-three-js, topic 6: 前端技術選型、渲染與角色動畫製作

> Part of the [minutes](../minutes.md) of the meeting, written by awkit from what the roles answered.

- It settles: 前端框架與建置工具、three.js 的場景與渲染結構、物理與連線模組如何與渲染分層、角色模型與骨架動畫的來源與製作流程、效能目標（幀率、載入大小、目標裝置與瀏覽器）各是什麼？ 30 fps 就可以，其他你是你技術要決定的阿
- Lead: architect
- Speaking after, in order: product-owner, skeptic
- Read first: `docs/product/vision-and-scope.md`, `docs/ux/controls-and-game-feel.md`, `docs/engineering/physics-and-rules-spec.md`, `docs/engineering/netcode-architecture.md`
- Ends in: `docs/engineering/client-architecture.md`

## architect (Architect) proposes

owner 說 30 fps 就可以，我收下，但只放寬畫面。模擬、輸入時間戳、判定與音效排程都不依賴幀率，所以 30 fps 不改 D2 的任何數字，這一點要有自動測試證明。技術棧壓到最小：TypeScript、Vite，執行期依賴只有 three，沒有 UI 框架。sim 與 view 用單向分層隔開，由 CI 擋住。素材走單一骨架、單一動作檔，並有預算與 asset-lint。30 fps 的真正代價在動作：6 tick 的接觸延遲在 30 fps 最壞只剩約 3 個渲染幀，要靠必做的引拍姿勢處理，不能用「30 fps 就夠」帶過。

Proposes:
- 技術棧與倉庫：TypeScript strict + Vite + 鎖定單一版本的 three（只用 WebGL2，不用 WebGPU）。pnpm workspace 分六個套件：sim、protocol、net（傳輸介面、回溯執行器、RTT 估計器、時鐘）、client（view、input、ui）、server、bots。執行期依賴只有 three 與其 addon（GLTFLoader、MeshoptDecoder、KTX2Loader）。不用 React、R3F、狀態庫、物理引擎與音效庫，音效直接用 WebAudio。選單與房碼欄是 DOM 覆蓋層，由單一 ui_state 表加繁中訊息資源表（A6）驅動，房碼欄照 D15 正規化。瀏覽器只支援 Chrome、Edge、Firefox 最新版（vision §1），Safari 不在範圍。升 three 版本必須通過黃金重播（證明 sim 沒動）與渲染煙霧測試。
- 分層與強制：依賴方向是 sim ← net ← client，input 在 client 內。sim 套件的 tsconfig 不含 DOM lib、不得 import three，由 lint 加 dependency-cruiser 在 CI 擋住。view 只讀 sim 的 SimView（tick N 與 N−1 的狀態、擊球與落地與 point_end 事件串），不能寫入。擊球類型與落點預覽只能呼叫 predictContact（D19），不自行重算。單機對 AI 不另寫路徑：同一份 server 的 RoomLoop 以 LoopbackTransport 在客戶端內跑，傳輸介面 M0 為 N0–N3 注入本來就要做。M0 灰盒客戶端用膠囊角色與平面場地，走和最終版相同的迴圈與分層，並在基準機上量測。M1 只換素材並加停頓與鏡頭，不改迴圈。
- 幀迴圈：rAF 驅動，固定 60 Hz tick 加 alpha 內插（tick N−1 到 N），所以 30、60、144 Hz 走同一條路徑。每幀由時鐘（D39 的伺服器現在估計）算目標 tick，交給回溯執行器推進，每幀追趕上限 12 tick（200 ms，同 D34 的 g_ex 上限）。超過就視同時鐘階躍，照 D39 處理：飛行中走快照並顯示「重同步中」，只有重置段與 lobby 可硬跳，不在畫面上快轉。keydown 處理函式內直接 transport.send，不經 rAF。擊球音效用 AudioContext 時間排程到接觸 tick 的牆鐘時刻，接觸在 keydown 後 100 ms，來得及預排；不在 rAF 內播放，「音效與接觸同 tick」才不受幀率影響。
- 效能目標（以 owner 的 30 fps 取代 D3 暫定的 16.7 ms）：放行門檻是 rAF 間隔 p95 ≤33.3 ms，基準 Iris Xe、1080p、Chrome 最新版，量 3 場 bot 對 bot、每場 5 分鐘。p99 ≤50 ms 只記錄。不封頂在 30，跑到螢幕更新率；60 fps 是目標，不是放行。另設主執行緒 JS 每幀（不含 GPU 等待）p95 ≤6 ms、p99 ≤10 ms，為起始值，M0 灰盒在基準機量。理由是 keydown 與 WS 收發在同一條執行緒，一次卡頓會吃掉 D34 的 λ ≤7 tick 餘裕。渲染緩衝上限 1920×1080 像素，高 DPI 不放大。動態解析度三階 1.0、0.8、0.65：連續 120 幀 p95 >30 ms 降一階；近 10 秒 p95 ≤20 ms 才回升；只在每分重置段與 lobby 切換。Esc 選單不加畫質項（D25 上限）。新增一項自動測試：同一份輸入紀錄在 view 迴圈節流到 20、30、60、144 fps 下，sim 雜湊與音效排程 tick 完全相同。
- 場景與渲染預算：一座靜態場景。場地、網、看台合併成 ≤8 個 draw call 的靜態網格，AO 烘焙進貼圖。動態物件只有 2–4 個 SkinnedMesh 角色、球、球影、落點圈，M4 再加球權標記。整幀 ≤150 draw call、≤120k 三角形（角色每隻 ≤15k、場景 ≤50k）、骨架 ≤60 骨、角色貼圖 ≤1024² 且為 KTX2。陰影只有一張 1024² 方向光貼圖，只有角色投射。球影是不依賴陰影貼圖的貼地 decal，永遠開（controls §7.5）。M1 不做後處理，只用原生 MSAA。鏡頭放在本機玩家底線後，不鏡像場景、sim 座標不翻，D31 的方向對應只在這一處處理。避免對局中卡頓：載入畫面以 renderer.compile 加離屏預渲每個材質與特效變體，貼圖也在此上傳。自動測試斷言進入對局後新增 shader program 數為 0。
- 素材管線：rig_v1 就是第一週 go/no-go 通過時，那 3 段 Kimodo 揮拍所套用的 Meshy 角色骨架，通過當下凍結骨名與層級（含 root 與 racket_socket）。之後 4 個角色都用同一骨架輸出，不手工修骨（go/no-go 條件 2）。檔案分兩種：4 個角色 GLB 只含 mesh 與 skin（減面到 ≤15k 三角形），動作集獨立成一個 clips.glb，4 角色共用，不複製四份。壓縮用 meshopt（幾何與動畫）加 KTX2（貼圖）。clips.glb 每個揮拍片段的 extras 寫入 contact_frame、原始起手到接觸的時間（算重定時倍率，D21）、拍面接觸高度（D28）。建置時跑 asset-lint：骨名等於 rig_v1、三角形與骨數、貼圖尺寸、片段 metadata 齊全、預算，任一不過 build 失敗。Meshy 與 Kimodo 的原始輸出、版本與 hash 進版控（Git LFS），不靠再生成（go/no-go 條件 4）。
- 40 MB 預算分配與載入分層（預算，不是量測）：角色 4×≤2.5 MB、clips.glb ≤5 MB、場景 ≤8 MB、音效 ≤5 MB（Opus）、程式 ≤2 MB（gzip），其餘 ≥10 MB 留作 M1 超支。載入分兩層：關鍵路徑（程式、場景、本場玩家與 AI 兩個角色、clips、發球與擊球音效）≤16 MB。50 Mbps 下理論傳輸約 2.6 秒，其餘時間留給解碼與 shader 預編。其餘兩個角色等第一場結果畫面才載入，對局中不上傳貼圖。檔名帶 content hash、Cache-Control immutable，二次造訪下載 0 位元組。「10 秒內可操作」量到「按任意鍵開始」可按為止（D10），整體首載仍以 ≤40 MB 計。
- 動畫執行期，與 30 fps 的連帶：AnimationMixer 的時間每幀由 sim 手動設定，等於（sim tick − 動作起始 tick）換成秒，不吃牆鐘。根位移只來自 sim（D28）。分三層：下半身 8 向 2D blend、脊椎以上的揮拍遮罩、撲球全身覆蓋。擊球停頓只偏移姿勢層時間（D25）。遮罩後是否自然，列入第一週那 3 段片段的量測項，不新增 go/no-go 條件（D21(3)）。30 fps 下接觸延遲 100 ms 最壞只有約 3 個渲染幀，keydown 到第一個揮拍幀又可能佔 2 幀，前揮只剩 1 到 2 幀可見。所以引拍準備姿勢（D21(4) 原為重定時倍率超標才做）改成地面正手、反手 M1 必做：預測零點 ≤30 tick 內進入姿勢，keydown 只觸發前揮。它仍是純視覺，不進調參表，不改接觸 tick。對手動畫純函數（D38）的起始值，由 M0 灰盒膠囊量後校正：anim_ff_max = 2.0 倍、opp_extrap_max_ticks = 6（≤ commit 視窗 7）。

Worried about:
- 30 fps 與手感數字不匹配：controls 表 A 的擊球停頓步階 ±15 ms 小於一個 30 fps 渲染幀（33 ms）。Perfect 停頓 60 ms 只有 2 幀，FOV 推入 80 ms 約 2 到 3 幀，D24 已擔心的「完美沒有感覺」風險會更高。user-advocate 要改成以 tick 或實際幀時間表述，M1 日誌也要記錄當時幀率，否則調參紀錄沒有意義。另外 144 Hz 玩家的第一個揮拍幀約 7 ms 內出現，30 fps 玩家要 33 到 67 ms。判定不受影響，但主觀響應不同。
- Meshy 與 Kimodo 的輸出沒人看過：本會議沒有人見過 Kimodo 的輸出格式與骨架，也不知道能否直接套到 Meshy 的骨架上。Meshy 生成的網格常有不規則拓樸與烘進貼圖的光影，減面與補權重可能需要人工 DCC 作業，目前沒有美術人力。揮拍片段若是全身動作且帶有步伐，上半身遮罩會看起來不對。第一週 go/no-go 是唯一證據，不過就走 A2 的換素材分支，並重估 40 MB 與 M1 工期。
- 基準機器不確定：p95 ≤33.3 ms 與 JS 每幀預算在 CI 的軟體 GL 上沒有意義，需要一台真的 Iris Xe 筆電。目前沒有人確認團隊有這台機器；沒有的話，D3 的流暢度與首載項只能標「未測」，M1 不能宣稱達標。D3 的基準只有 Chrome，Firefox 玩家的幀率沒有放行門檻，只靠夜跑記錄。
- 單一主執行緒：渲染卡頓、GC 與回溯重算會延後 keydown 處理與 WS 收發，上行封包晚到會吃掉 D34 的 7 tick 餘裕。JS ≤6／10 ms 是起始值，不是已驗證的數字。M0 若在基準機量到 p99 >10 ms，就要在 M0 出口審查決定是否把 sim 與 net 搬進 Worker，代價是訊息傳遞延遲與除錯成本。要等量測，不能先假設主執行緒夠用。

## product-owner (Product Owner)

30 fps 是 owner 的決定，我收下當畫面放行下限。我會把 vision §8.3 的流暢度列改成 p95 rAF 間隔 ≤33.3 ms（基準機、3 場各 5 分鐘），60 fps 寫成目標而非放行。技術棧最小化、sim 與 view 單向分層、單一骨架加 asset-lint、40 MB 預算分配與兩層載入我都接受，沒有要加的。我不接受兩件事：動態解析度當 M1 的工作，以及把引拍姿勢從條件式改成無條件必做。D3 的揮拍響應門檻以渲染幀寫成「≤2 幀」，在 30 fps 下等於悄悄放寬一倍，必須改寫。

Proposes:
- 揮拍響應改以毫秒表述。D3 的「≤2 個渲染幀」是在 60 fps 假設下寫的，30 fps 下是 67 ms，接觸前只剩約 1 幀可見。owner 只放寬了幀率，沒有說響應可以慢一倍。architect 在已有的 20／30／60／144 fps 節流測試上加量測（keydown 時間戳到第一個含揮拍姿勢的 rAF 時間戳）。M0 灰盒量完後我鎖定毫秒值。鎖定前 vision 不寫數字，也不再寫「2 幀」。
- 執行緒模型的判準與時點在 client-architecture.md 先寫死。主執行緒 JS p99 >10 ms 就把 sim 與 net 搬進 Worker。M0 灰盒是膠囊場景，會低估，所以 M1 組建（真角色、多個 mixer）要重量一次。寫法上 net 只依賴傳輸介面、sim 不碰 DOM，讓搬動只是機械步驟，M1 重量若超標只走這條路，不重開架構。我在 M0 出口審查決定要不要搬，理由記入 docs/product。JS 預算在我鎖定前不是放行條件（D1）。
- 素材管線 go/no-go 條件 2 的「免手工修骨」明寫成「免手工修模與修骨」。4 個角色須經腳本化的減面與 meshopt／KTX2 流程過 asset-lint（≤15k 三角形、≤60 骨、≤1024²），中間不開 DCC 手修。需要手修才過的視為不過，因為沒有美術人力，手修不是可重複的流程。代價：no-go 機率上升，會走 A2 換現成素材。
- 在 docs/decisions 補一條假設：團隊在 M0 灰盒前取得一台真實 Iris Xe 筆電。沒有時，流暢度與首載標「未測」，M1 不宣稱達標，不拿 CI 軟體 GL 或桌機顯卡代替。vision §8.3 與 §10 同步寫明 Edge、Firefox 為支援但不承諾幀率，文案不得暗示有保證。
- M1 本機日誌（只走日誌，不進遙測，不當放行條件，D25）每場記幀時間 p50／p95 與螢幕更新率。擊球停頓與 FOV 推入的每次調整紀錄都帶這兩個數，p95 >33.3 ms 的場次不納入手感結論。user-advocate 把停頓寫成「ms，實際顯示依幀取整」，因為 ±15 ms 的步階小於一個 30 fps 幀。

Worried about:
- 30 fps 讓「完美沒有感覺」更難診斷。D27 之後可調的渲染旋鈕只剩擊球停頓，Perfect 60 ms 在 30 fps 只有 2 幀。觀察員記到「沒感覺」時，分不出是停頓值、幀率還是兩者。這個風險我接受，處理留給 v1.1（D24），但日誌要有幀時間才有證據。
- 「只放寬畫面」要守住。每一項以 30 fps 最壞情況為由進 M1 的東西（片段、機制、載入分層）都會吃掉 M1 片段清單與 40 MB 預算的邊界。沒有量測理由的，一律不進 M1。
- Meshy 與 Kimodo 的輸出沒人看過，第一週 go/no-go 是唯一證據。rig_v1、clips.glb 的 extras、遮罩混合是否自然，在通過前都是計畫。client-architecture.md 的素材段落在那之前要標「計畫」，不寫成事實。M0 不用 Meshy 素材，所以不卡 M0，但 M1 的工期完全靠它。

Objects:
- **to architect**: 動態解析度三階（1.0、0.8、0.65，含升降級滯後與只在重置段切換）列為效能目標的一部分。
  - Why: 30 fps 放行門檻沒有要求它，也沒有任何量測顯示基準機做不到。它會讓 D3 的基準失真：p95 ≤33.3 ms 可以靠掉到 0.65 倍解析度通過，「1080p」這個測試條件就不成立。它還多一個狀態機、一組要調的門檻值、一批測試，並與重置段計時互動。這是「可能之後要用」，不是現在有人說得出的價值。
  - Wants: M0／M1 不做動態解析度。流暢度門檻固定在解析度 1.0 量測，並保留「緩衝上限 1920×1080、高 DPI 不放大」。若 M0 灰盒在基準機實測 p95 >33.3 ms，你帶實測數字回來，先用砍三角形、陰影等手段，不夠再另提案，由我決定。
- **to architect**: 把引拍準備姿勢從 D21(4) 的「倍率超標才做」改成地面正手、反手 M1 無條件必做。
  - Why: 理由是 30 fps 下接觸延遲最壞只剩約 3 個渲染幀。但 30 fps 是放行下限，不是目標；基準機若能跑 60 fps，這個成本就是為最壞情況付的。它多 2 個片段，加上「零點 ≤30 tick 內自動進入姿勢」的邏輯，球側改變時姿勢還會翻轉。M1 片段總數由我在 go/no-go 後鎖定，現在沒有任何實測能證明它必要。你寫的是最壞值，不是量到的值。
  - Wants: controls §8.3 該列維持「條件式」。你把觸發條件寫成可量的形式：第一週 3 段揮拍片段在 30 fps 渲染下，從第一個前揮幀到接觸幀之間可見的幀數低於你提的 N。我在鎖定 M1 片段清單時依這個實測決定，不在 client-architecture.md 預設為必做。

## skeptic (Skeptic)

30 fps 只放寬畫面這點我接受。我也同意 product-owner 反對動態解析度：它多一個狀態機，還讓「1080p」這個測試條件失真。技術棧最小化、dependency-cruiser 擋分層、兩層載入都沒有問題。我擔心的是，30 fps 的真正代價在主執行緒，不在畫面。單機迴路、keydown 處理、回溯重算和渲染擠在同一條執行緒上，而目前的量測與測試只看渲染這一側，這裡壞了沒有東西會響。

Proposes:
- 流暢度判法寫死。兩人都寫 p95 ≤33.3 ms，但 1000/30 = 33.33，剛好穩定 30 fps 的機器會因門檻小於幀長而失敗，計時抖動又會讓結果隨機。architect 二擇一：「≤34 ms」或「間隔 >40 ms 的幀占比 ≤5%」。另外寫明：用 rAF 回呼的時間戳而不是 performance.now()，記錄螢幕更新率，3 場各 5 分鐘的樣本合併後再算百分位，不取各場平均。最長單幀只記錄。
- 寫明視覺誤差偏移的歸屬。D34(2) 只允許一個回溯機制，controls §7.2 要求修正量分攤到多幀，但 view 只讀 tick N 與 N−1，分攤放哪裡沒寫。回溯一發生，N−1 的狀態就變了，直接內插會在一幀內跳完整個修正量。請在 client-architecture.md 寫一個 view 內唯一的「渲染誤差偏移」（球與對手角色），隨時間衰減、不進雜湊、不回饋 sim。D38 的單幀修正量改以每 tick 或每毫秒表示，並在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。30 fps 一幀等於 2 tick，「每幀上限」在不同幀率下是不同的視覺速度。
- asset-lint 對每個片段做內容檢查，不只檢查 metadata 在不在。(a) 根骨位移必須為零（D28 動畫不得自帶根位移；Kimodo 的移動片段預期帶根位移，要有腳本剝除，lint 驗剝除後為零）。(b) contact_frame 由 lint 自己從 racket_socket 的速度峰值算出，與 extras 寫的值差 >1 tick 就 build 失敗，避免手填的 metadata 自己驗自己。go/no-go 只驗 3 段，M1 其餘片段靠這兩項自動抓，不靠目視。
- 渲染與載入的故障路徑逐一命名並測試。(a) 沒有 WebGL2（硬體加速關閉、驅動黑名單，網咖與舊機常見）：進佇列與進房前擋下，一句話說明原因，不用軟體渲染進比賽；依 D6 屬開賽前失敗，不罰，join_result 補值由 architect 列舉。(b) 對局中 webglcontextlost：用 WEBGL_lose_context 注入，斷言 sim 雜湊與輸入送出不中斷，還原後的 shader 重編排在重置段，並寫明「進對局後新增 shader 數為 0」的斷言在還原後怎麼處理。(c) KTX2 或 meshopt 的 wasm 解碼失敗、延後載入的角色載入失敗：不進對局、可重試，記 load_timeout。
- 升 three 版本的門檻改掉。sim 不 import three，所以「黃金重播」對升版永遠通過，擋不到任何東西。改成三項：所有 GLB（角色與 clips）走一遍真實載入路徑，shader program 數斷言，基準機幀時間不劣於上一版（容差由 architect 定）。

Worried about:
- 「未測」會變成漏洞。product-owner 寫沒有 Iris Xe 時標「未測」、M1 不宣稱達標，但 vision §8.3 的流暢度與首載沒有關卡欄，標未測之後沒有任何一關會因此停下，門檻等於不存在。D1 說沒埋點的指標不得放行，沒量到的也不能算通過。需要寫明：沒有基準機時，哪一關不放行（至少對外開放前），誰在何時取得。
- 引拍姿勢維持條件式，我站 product-owner 這邊，但觸發值要用最壞相位量。6 tick 在 30 fps 約 3 幀，keydown 對 rAF 邊界的相位不同，可見的前揮幀數會落在 1 到 3 幀之間。用平均值或單次量到的值會得到「夠」，最壞相位的玩家看到的卻是球已經出去才看到揮拍。量法：在 30 fps 下掃相位（keydown 對幀邊界每 4 ms 一點），取最小可見幀數。
- 音效同步的自動測試只證明排程到對的 tick，量不到輸出延遲。Windows 上藍牙耳機的輸出延遲常見在 100 ms 以上，聲音晚於畫面時玩家會覺得手感壞，日誌卻看不出原因。本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不當放行條件，文件也不要把「同一 tick」寫成玩家聽到的同步。

Objects:
- **to architect**: 單機對 AI 用「同一份 server 的 RoomLoop 以 LoopbackTransport 在客戶端內跑」，但沒有寫這個迴圈跑在哪條執行緒、用什麼時鐘。
  - Why: 在主執行緒上，它與 30 fps 的渲染共用一條執行緒。D34(7) 用 4 ms heartbeat 量 g，一個 33 ms 的渲染幀就量到 g_ex = 1 tick，輸入會被帶 server_lag 旗標改寫。D12(3) 的 200 ms 門檻，一次 GC 或 shader 編譯就作廢一分。分頁隱藏時計時器被降到約 1 Hz，整段都是停頓。結果是玩家瀏覽器的卡頓被記成「伺服器的錯」，單機局的行為與真伺服器不同，M1 的手感結論量到的是另一條路徑。
  - Wants: client-architecture.md 明寫 loopback 的時間來源與 lag 語意：要嘛由客戶端時鐘驅動、g_ex 與 server_lag 關閉並寫進重播紀錄，要嘛跑在 Worker。測試：單機局注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏，斷言沒有任何一分因此作廢、沒有輸入被改寫。同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑的雜湊相同。
- **to architect**: JS 每幀 ≤6／10 ms 的預算與 20／30／60／144 fps 節流測試，只量渲染這一側，量不到最傷 D34 λ 的東西：keydown 時間戳到 handler 真正執行、再到 transport.send 之間的延遲。
  - Why: 節流測試只是調低 view 的幀率，沒有阻塞主執行緒，JS 預算又排除 GPU 等待與 GC。一次 50 ms 的卡頓，時間戳仍然正確，但封包晚 3 tick 離開，N3 只剩約 3 tick 餘裕，誠實輸入就被降級。D35 的歸因表會把它歸成突發或遺失，主線變成「換傳輸」，其實是客戶端卡頓，換傳輸沒用，成本白花。
  - Wants: (a) M0 灰盒在基準機量 handler 延遲（performance.now() − event.timeStamp，keydown 與 WS 收包各一）的 p50、p99，併入 D34(6) 不等式當一項。(b) M0 加阻塞注入測試：N2 重放中對客戶端注入 16、33、50、100 ms 阻塞，記錄被降級的輸入數並帶 client_lag 歸因旗標，可吸收的阻塞上限由 architect 提案、product-owner 鎖定，不先編數字。(c) M1、M2 的本機日誌帶入 handler 延遲 p99 與 rAF p95，D35 歸因時先排除客戶端卡頓。
- **to product-owner**: 「M1 重量若 p99 >10 ms 就把 sim 與 net 搬進 Worker，只走這條路、不重開架構」被當成機械步驟。
  - Why: 搬進 Worker 改的正是 D2 在 M0 通過時測的那條輸入路徑：keydown（主執行緒）→ postMessage → Worker 換算 tick → WS。event.timeStamp 與 Worker 內 performance.now() 的時間原點不同，換算錯一個 offset，D2 的 ≤1 tick 就悄悄偏掉。SimView 每幀 structured clone 回主執行緒也有成本。M0 已通過的 N2、N3 在 M1 換了路徑後沒有人重判，而 D38 剛規定回頭動已通過的關卡須有新決定。
  - Wants: 寫進 client-architecture.md 與 M0 出口審查：(a) 時間戳換算是帶明確時間原點參數的純函數，M0 的 CI 讓 bots 的 headless 客戶端也在 worker_thread 內跑一次黃金重播與 D18 三案，證明兩種拓撲雜湊相同。(b) 若 M1 觸發搬移，D1(b) 的 N2、N3 判定一致性套件重跑通過，列為 M1 放行的一項，不是事後補。

## Disputes

### 1. 單機對 AI 的 loopback 迴圈：執行緒與時鐘來源

skeptic against architect: **settled**

Objection: 單機對 AI 用「同一份 server 的 RoomLoop 以 LoopbackTransport 在客戶端內跑」，但沒有寫這個迴圈跑在哪條執行緒、用什麼時鐘。在主執行緒上，它與 30 fps 的渲染共用一條執行緒。D34(7) 用 4 ms heartbeat 量 g，一個 33 ms 的渲染幀就量到 g_ex = 1 tick，輸入會被帶 server_lag 旗標改寫。D12(3) 的 200 ms 門檻，一次 GC 或 shader 編譯就作廢一分。分頁隱藏時計時器被降到約 1 Hz，整段都是停頓。結果是玩家瀏覽器的卡頓被記成「伺服器的錯」，單機局的行為與真伺服器不同，M1 的手感結論量到的是另一條路徑。

- Round 1, architect (revise): 異議成立的部分是我沒寫 loopback 的時間來源與 lag 語意。把 RoomLoop 放在主執行緒、再用真伺服器的 heartbeat 量 g，確實會把渲染卡頓記成「伺服器的錯」，我接受。你給的兩條路裡我選第一條：由客戶端的虛擬時鐘驅動，g_ex 與 server_lag 關閉，不採 Worker。單機局只有一個真人，沒有對手可以被延遲虧待，lag 補償在這裡沒有意義，關掉才正確。Worker 解不了分頁隱藏，還要付訊息延遲與除錯成本，搬不搬仍由 M0 在基準機的量測決定。我不接受「M1 手感量到另一條路徑」這個結論。手感由 sim tick 與 view 決定，兩條路徑跑同一份 RoomLoop，只差注入的 LagPolicy 與時鐘，這點由雜湊測試證明。網路路徑的 g_ex 行為仍在 N0–N3 的雙客戶端測。
  - Proposal now: client-architecture.md 新增「loopback 時間與 lag 語意」一節。(1) RoomLoop 以注入的 Clock 與 LagPolicy 建構。真伺服器用 wall clock 加 measured；loopback 用 virtual clock 加 off。loopback 沒有 4 ms heartbeat 與 setInterval，由 rAF 呼叫 roomLoop.step(targetTick) 推進。(2) 虛擬時鐘每個 rAF 只前進 min(實際 dt, 4 tick)，約 67 ms，為起始值，由 M0 校正。超出的時間丟棄，卡頓表現為短暫慢動作，不快轉。keydown 蓋章讀取虛擬時鐘的當前值，所以輸入永遠不會「遲到」。loopback 下 g_ex 恆為 0、server_lag 旗標不存在，D12(3) 的 200 ms 門檻不會被客戶端卡頓觸發。(3) 分頁隱藏（visibilitychange）時，loopback 局自動暫停，虛擬時鐘凍結，回到分頁後顯示「按任意鍵繼續」。音效排程在恢復時重建虛擬時鐘到 AudioContext 時間的映射。(4) 重播檔表頭寫入 lag_policy 與 clock 種類。loopback 局的重播不得當成伺服器權威紀錄。(5) 若 M0 出口審查決定把 sim 與 net 搬進 Worker，loopback 跟著同一條邊界，時鐘與 lag 規則不變。(6) 新增兩項自動測試。第一項：單機局在球飛行中與有待處理輸入時，注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏。斷言沒有任何一分被作廢、沒有輸入被改寫（server_lag 計數為 0，每筆輸入都以蓋章 tick 套用）、恢復時 sim tick 等於隱藏時的 tick。第二項：同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑（確定性假時鐘、注入延遲為 0）下，sim 雜湊與事件串完全相同。
  - skeptic accepts: 這個回答處理了我的理由：客戶端卡頓被記成伺服器的錯，所以單機局的行為和真伺服器不同。選虛擬時鐘加 LagPolicy off，不走 Worker，是我給的兩條路之一，我接受這個理由（Worker 解不了分頁隱藏）。四點都補上了：rAF 驅動、沒有 4 ms heartbeat；每個 rAF 最多前進 4 tick，超出的丟棄，所以卡頓只會變慢動作，不會快轉也不會作廢分數；分頁隱藏時暫停並凍結時鐘；重播表頭寫入 lag_policy 與 clock，且不當伺服器權威紀錄。兩項測試也和我要的一致：250 ms 阻塞與 3 秒隱藏下，斷言沒有分被作廢、server_lag 計數為 0、每筆輸入以蓋章 tick 套用；同一份 canonical 紀錄在 loopback 與雙客戶端路徑的雜湊與事件串相同。「手感由 sim 與 view 決定，兩條路徑只差時鐘與 LagPolicy」的說法由雜湊測試支撐，我不再堅持。補充一點，請寫進文件，不影響這次接受：雜湊測試用的是已蓋章的 canonical 紀錄，所以只證明 RoomLoop 相同，證明不了 loopback 的 keydown 蓋章路徑。若虛擬時鐘只在 rAF 才前進，30 fps 下蓋章解析度是 2 tick，比 D2 的 ≤1 tick 粗。文件請寫明 keydown 蓋章讀的是 rAF 邊界值，還是邊界值加上自該 rAF 起經過的時間。這一點歸到我另外提的 handler 延遲量測，那項異議仍開著，不併入這次。

Outcome: skeptic accepted architect's answer in round 1

### 2. 動態解析度三階是否列入 M0／M1 效能目標

product-owner against architect: **settled**

Objection: 動態解析度三階（1.0、0.8、0.65，含升降級滯後與只在重置段切換）列為效能目標的一部分，但 30 fps 放行門檻沒有要求它，也沒有任何量測顯示基準機做不到。它會讓 D3 的基準失真：p95 ≤33.3 ms 可以靠掉到 0.65 倍解析度通過，「1080p」這個測試條件就不成立。它還多一個狀態機、一組要調的門檻值、一批測試，並與重置段計時互動。這是「可能之後要用」，不是現在有人說得出的價值。

- Round 1, architect (concede): 這個異議成立。動態解析度是預防式設計：30 fps 放行門檻不需要它，也沒有基準機量測顯示做不到。它還有兩個實際代價。第一，p95 ≤33.3 ms 可以靠降到 0.65 倍通過，「1080p」這個測試條件就失真。第二，它要多一個狀態機、一組門檻值、一批測試，還要和每分重置段的計時互動。我撤掉三階、升降級滯後和重置段切換。緩衝上限 1920×1080、高 DPI 不放大都留著，這兩條本來就能讓量測條件固定。
  - Proposal now: M0／M1 不做動態解析度，client-architecture.md 不寫這個機制，也不為它預留狀態或測試。渲染緩衝固定上限 1920×1080，高 DPI 不放大，Esc 選單不加畫質項（D25 上限）。流暢度放行門檻在解析度 1.0 量測：基準 Iris Xe、1080p、Chrome 最新版，rAF 間隔 p95 ≤33.3 ms，p99 ≤50 ms 只記錄，60 fps 是目標，不是放行。主執行緒 JS 每幀 p95 ≤6 ms、p99 ≤10 ms 仍是起始值，由 M0 灰盒在基準機量測。「view 迴圈節流到 20、30、60、144 fps，sim 雜湊與音效排程 tick 相同」的自動測試保留，因為它驗證的是幀率無關，和解析度無關。若 M0 灰盒實測 p95 >33.3 ms，我帶實測數字回會議，處理順序是：先砍三角形與陰影等已在預算內的手段，不夠再另提案，是否採用由 product-owner 決定。

Outcome: architect conceded in round 1

Objections that were not argued out:
- skeptic to product-owner: 「M1 重量若 p99 >10 ms 就把 sim 與 net 搬進 Worker，只走這條路、不重開架構」被當成機械步驟。

## Where it stood

By the moderator, who takes no side.

Agreed:
- owner 的 30 fps 只放寬畫面。放行門檻是基準機（Iris Xe、1080p、Chrome 最新版）解析度 1.0 下的 rAF 間隔 p95；60 fps 是目標，不是放行。architect 與 product-owner 都採此寫法，skeptic 也接受只放寬畫面這點。具體門檻數字見 open 的第 4 項。
- 模擬、輸入時間戳、判定與音效排程不依賴幀率。新增自動測試：同一份輸入紀錄在 view 迴圈節流到 20、30、60、144 fps 下，sim 雜湊與音效排程 tick 必須完全相同。
- 技術棧最小化：TypeScript strict、Vite、鎖定單一版本的 three（只用 WebGL2），執行期依賴只有 three 與其 addon，不用 UI 框架、物理引擎與音效庫。sim 與 view 單向分層，由 lint 加 dependency-cruiser 在 CI 擋住。product-owner 與 skeptic 都表示接受。
- 動態解析度三階在 M0／M1 不做，architect 已撤回。client-architecture.md 不寫這個機制，也不為它預留狀態或測試。渲染緩衝上限固定 1920×1080、高 DPI 不放大，Esc 選單不加畫質項。若 M0 灰盒實測 p95 >33.3 ms，architect 帶實測數字回會議，先用砍三角形與陰影等手段，不夠再另提案，由 product-owner 決定。
- 單一骨架（rig_v1）加單一 clips.glb、asset-lint、40 MB 預算分配與兩層載入（關鍵路徑 ≤16 MB，其餘兩個角色延後載入），product-owner 與 skeptic 都表示接受。
- 單機對 AI 的 loopback 已定案：RoomLoop 以注入的 Clock 與 LagPolicy 建構，loopback 用虛擬時鐘加 off，不採 Worker。由 rAF 呼叫 step(targetTick) 推進，沒有 4 ms heartbeat。虛擬時鐘每個 rAF 最多前進 4 tick（起始值，由 M0 校正），超出的時間丟棄，卡頓只表現為慢動作。分頁隱藏時暫停並凍結時鐘，回來顯示「按任意鍵繼續」。重播表頭寫入 lag_policy 與 clock 種類，loopback 重播不當伺服器權威紀錄。
- loopback 新增兩項測試，skeptic 已接受。(1) 注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏，斷言沒有任何一分被作廢、server_lag 計數為 0、每筆輸入以蓋章 tick 套用、恢復時 sim tick 等於隱藏時的 tick。(2) 同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑下，sim 雜湊與事件串完全相同。
- 主執行緒 JS 每幀 p95 ≤6 ms、p99 ≤10 ms 只是起始值，由 M0 灰盒在基準機量測，尚未驗證。在 product-owner 鎖定前不是放行條件。
- Meshy 與 Kimodo 的輸出沒人看過，第一週 go/no-go 是唯一證據。architect、product-owner 與 skeptic 都點出這個風險，M0 不用 Meshy 素材所以不卡 M0，M1 工期全靠它。product-owner 要求在通過前，素材段落標為「計畫」，不寫成事實；此要求 architect 未反對。
- 30 fps 讓擊球停頓（±15 ms 步階小於一個 30 fps 幀）更難調。architect 與 product-owner 都要求 M1 本機日誌記錄當時的幀時間與螢幕更新率，停頓改以 ms 或 tick 表述（實際顯示依幀取整）。這些只走日誌，不進遙測，不當放行條件。「完美沒有感覺」的處理留給 v1.1（D24）。

Still disputed:
- 引拍準備姿勢是否 M1 必做：architect 主張地面正手、反手 M1 無條件必做，理由是 30 fps 最壞情況接觸前只剩約 3 個渲染幀，前揮只見 1 到 2 幀。product-owner 主張維持條件式，改以第一週 3 段揮拍片段在 30 fps 下的可見前揮幀數是否低於 N 為觸發，由 product-owner 鎖定 M1 片段清單時依實測決定。skeptic 站 product-owner 這邊，但要求觸發值用最壞相位量（30 fps 下 keydown 對幀邊界每 4 ms 掃一點，取最小可見幀數）。architect 尚未回應這項異議。
- M1 若主執行緒 p99 >10 ms 把 sim 與 net 搬進 Worker，是否算機械步驟：product-owner 主張只走這條路、不重開架構，是否搬由 M0 出口審查決定，M1 組建再重量一次。skeptic 反對，因為搬移改的是 D2 已通過的 keydown→tick→WS 輸入路徑，event.timeStamp 與 Worker 內 performance.now() 時間原點不同，會讓 ≤1 tick 悄悄偏掉。skeptic 要求：(a) 時間戳換算寫成帶時間原點參數的純函數，M0 CI 讓 bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，證明兩種拓撲雜湊相同；(b) 若 M1 觸發搬移，D1(b) 的 N2、N3 判定一致性套件重跑通過，列為 M1 放行的一項。這項沒有討論完，product-owner 與 architect 尚未對這兩點表態。
- 客戶端 handler 延遲與卡頓如何量測與歸因：skeptic 主張節流測試與 JS 預算量不到 keydown 時間戳到 handler 執行、再到 transport.send 的延遲，而這最傷 D34 的 λ 餘裕。skeptic 要求 (a) M0 在基準機量 handler 延遲（performance.now() − event.timeStamp，keydown 與 WS 收包各一）的 p50、p99，併入 D34(6) 不等式；(b) M0 加阻塞注入測試（N2 重放中注入 16、33、50、100 ms），記錄被降級的輸入數並帶 client_lag 歸因旗標，可吸收的阻塞上限由 architect 提案、product-owner 鎖定；(c) M1、M2 本機日誌帶入 handler 延遲 p99 與 rAF p95，D35 歸因時先排除客戶端卡頓。architect 尚未回應。連帶一點：loopback 的 keydown 蓋章讀的是 rAF 邊界值，還是邊界值加上自該 rAF 起經過的時間，30 fps 下前者的蓋章解析度是 2 tick，比 D2 的 ≤1 tick 粗，skeptic 要求文件寫明，歸入這項異議。
- 流暢度門檻的判法：architect 與 product-owner 都寫 p95 ≤33.3 ms，skeptic 指出 1000/30 = 33.33，剛好穩定 30 fps 的機器會因門檻小於幀長而失敗，要求 architect 二擇一：「≤34 ms」或「間隔 >40 ms 的幀占比 ≤5%」。skeptic 還要求用 rAF 回呼時間戳而非 performance.now()、記錄螢幕更新率、3 場樣本合併後再算百分位，最長單幀只記錄。architect 尚未回應。
- 揮拍響應的表述：product-owner 主張 D3 的「≤2 個渲染幀」在 30 fps 下等於放寬一倍（67 ms），改以毫秒表述，由 architect 在節流測試上加量測（keydown 時間戳到第一個含揮拍姿勢的 rAF 時間戳），M0 灰盒量完後由 product-owner 鎖定毫秒值，鎖定前 vision 不寫數字。architect 尚未對此表態。
- 視覺誤差偏移的歸屬：skeptic 指出 view 只讀 tick N 與 N−1，回溯一發生 N−1 就變了，直接內插會在一幀內跳完整個修正量，要求在 client-architecture.md 寫一個 view 內唯一的「渲染誤差偏移」（球與對手角色），隨時間衰減、不進雜湊、不回饋 sim。D38 的修正量改以每 tick 或每毫秒表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。architect 尚未回應。
- asset-lint 的內容檢查：skeptic 要求 (a) 根骨位移必須為零，Kimodo 移動片段的根位移由腳本剝除，lint 驗剝除後為零；(b) contact_frame 由 lint 從 racket_socket 速度峰值自行計算，與 extras 差 >1 tick 就 build 失敗。architect 尚未回應。
- 素材 go/no-go 條件 2 的措辭：product-owner 主張改寫成「免手工修模與修骨」，4 個角色須經腳本化的減面與 meshopt／KTX2 流程過 asset-lint，需要 DCC 手修才過的視為不過，代價是 no-go 機率上升、走 A2 換現成素材。architect 尚未回應。
- 渲染與載入故障路徑：skeptic 要求逐一命名並測試。(a) 沒有 WebGL2 時在進佇列與進房前擋下，不用軟體渲染，屬 D6 開賽前失敗、不罰，join_result 補值由 architect 列舉；(b) 對局中 webglcontextlost，用 WEBGL_lose_context 注入，斷言 sim 雜湊與輸入送出不中斷，還原後的 shader 重編排在重置段，並說明「進對局後新增 shader 數為 0」的斷言在還原後如何處理；(c) KTX2、meshopt wasm 解碼失敗或延後角色載入失敗時，不進對局、可重試、記 load_timeout。architect 尚未回應。
- 升 three 版本的門檻：skeptic 指出 sim 不 import three，黃金重播對升版永遠通過，擋不到任何東西。skeptic 要求改成三項：所有 GLB 走真實載入路徑、shader program 數斷言、基準機幀時間不劣於上一版（容差由 architect 定）。architect 尚未回應。
- 沒有基準機時哪一關不放行：product-owner 主張沒有 Iris Xe 時，流暢度與首載標「未測」、M1 不宣稱達標，不以 CI 軟體 GL 或桌機顯卡代替，並在 docs/decisions 補一條「M0 灰盒前取得一台真實 Iris Xe 筆電」的假設。skeptic 指出 vision §8.3 的流暢度與首載沒有關卡欄，標「未測」後沒有任何一關會停下，門檻等於不存在，要求寫明至少對外開放前哪一關不放行、誰在何時取得。product-owner 尚未回應。
- 音效同步的表述與日誌：skeptic 指出「同一 tick」的測試只證明排程正確，量不到輸出延遲（藍牙耳機常見 100 ms 以上）。skeptic 要求本機日誌記 AudioContext 的 baseLatency 與 outputLatency（不當放行條件），文件不把「同一 tick」寫成玩家聽到的同步。architect 尚未回應。

For the owner to answer:
- 團隊目前有沒有一台真實的 Iris Xe 筆電可作基準機？沒有的話由誰、何時取得？p95 ≤33.3 ms、JS 每幀預算與首載時間都需要這台機器才能量，本會議沒有人確認過。
- Kimodo 的輸出格式與骨架，能否先給一份樣本，確認能直接套到 Meshy 產出的骨架上？目前沒有人見過，而這是第一週 go/no-go 的核心。若 go/no-go 不過、改走現成素材，owner 是否接受 M1 工期與 40 MB 預算重估？

## Decisions

By product-owner. They are on record in `docs/decisions.md`.

- **D42 流暢度放行門檻改為 30 fps 版；沒有基準機時 M1 不通過**: (1) 修改 D3「60 fps 以 p95 幀時間 ≤16.7 ms（暫定）」：30 fps 只放寬畫面。放行門檻是基準機（Intel Iris Xe 筆電、Chrome 最新版、1080p、渲染解析度 1.0、測試螢幕固定 60 Hz）上以 rAF 回呼時間戳算出的間隔，p95 ≤34 ms。不寫 ≤33.3，因為 1000/30=33.33，剛好穩定 30 fps 的機器會因門檻小於幀長而失敗。樣本是 3 場 bot 對 bot、每場 5 分鐘，三場合併後再算百分位，不取各場平均。螢幕更新率寫進報告。間隔 >50 ms 的幀占比與最長單幀只記錄。60 fps 是目標，不是放行，畫面不封頂在 30。(2) 模擬、輸入時間戳、判定與音效排程不依賴幀率，D1(a)、D2、D18、D34 的任何數字都不因 30 fps 改動。自動測試：同一份輸入紀錄在 view 迴圈節流到 20、30、60、144 fps 下，sim 雜湊與音效排程 tick 完全相同。(3) vision §8.3 的流暢度與首載（D3：壓縮後 ≤40 MB，50 Mbps 下 10 秒內可操作）兩列加「關卡」欄：在 M1 組建（第一個有真角色與 40 MB 素材的組建）於基準機上量測，M1 通過須有實測值且達標，M2 連線組建再量一次。M0 灰盒只量 JS 每幀與 handler 延遲，供決定是否搬 Worker，不當放行。沒有基準機等於這兩列沒量到，M1 不通過；不以 CI 軟體 GL、桌機顯卡或「未測」代替。product-owner 在 docs/product 記錄基準機何時、由誰取得。(4) Edge、Firefox 為支援但不承諾幀率，只靠夜跑記錄 rAF 間隔；vision §8.3 與 §10 照此寫，文案不暗示保證。
  - Why: owner 在本議題說 30 fps 就可以，我只把它當畫面下限，不能讓它偷偷放寬連線判定與響應。≤34 ms 在 60 Hz 螢幕上對應「至少 95% 的幀不掉幀」，穩定 30 fps 能過、掉幀偏多的機器過不了。skeptic 的另一個寫法（>40 ms 占比 ≤5%）會放行穩定在 38 ms（約 26 fps）的機器，比 owner 接受的下限還慢。把測試螢幕固定在 60 Hz，是因為 144 Hz 螢幕上 5 個 vsync 是 34.7 ms，會讓同一台機器因螢幕不同而過或不過。「未測」若沒有對應關卡，就沒有任何一關會停下，D1 規定沒量到的不得放行，所以要綁到 M1。這個關卡進 M1，是因為 brief 要「商業品質」，D3 已列流暢度與首載而沒指定哪一關量。代價：沒有基準機時 M1 會卡住，這是刻意的；30 fps 的 p95 ≤34 ms 比 33.3 略嚴。
  - Held otherwise: architect 與 product-owner 原寫 p95 ≤33.3 ms，不採。skeptic 的第二個選項（>40 ms 幀占比 ≤5%）不採，理由是它放行約 26 fps 的機器。product-owner 原案「沒有基準機標未測、M1 不宣稱達標」不採，採 skeptic 的質疑。architect 尚未回應。
- **D43 主執行緒卡頓要量得到、歸得了因；搬 Worker 要帶測試與放行項**: 寫進 docs/engineering/client-architecture.md，並隨 M0 出口審查生效。(1) M0 灰盒在基準機量 handler 延遲：keydown 與 WS 收包各一，performance.now() − event.timeStamp，取 p50、p99。這項併入 D34(6) 不等式作為客戶端 handler 延遲項（architect 命名並改寫不等式）。(2) M0 加客戶端阻塞注入測試：N2 重放中對主執行緒注入 16、33、50、100 ms 阻塞，記錄被降級的輸入數並帶 client_lag 歸因旗標。可吸收的阻塞上限由 architect 提案、product-owner 鎖定，不先編數字。client_lag 只出現在測試輸出與本機日誌，不進遙測 schema，D20 欄位不變。測試併入 D1(b) 的 harness，不新增 M0 出口條件。(3) M1、M2 本機日誌加 handler 延遲 p99 與 rAF p95，只走日誌，不當放行條件（D25(4)）。D35 做失敗歸因時，先用這兩項排除客戶端卡頓。(4) loopback 的 keydown 蓋章用 event.timeStamp 對應到虛擬時鐘：上次 rAF 的虛擬 tick 加自該 rAF 起經過的時間，上限為下一次 step 的最大前進量。解析度 1 tick，不讀 rAF 邊界值（30 fps 下是 2 tick，比 D2 的 ≤1 tick 粗）。測試：20、30、60、144 fps 節流下，蓋章與同一事件的 event.timeStamp 換算相差 ≤1 tick。(5) 主執行緒 JS 每幀 p95 ≤6 ms、p99 ≤10 ms 仍是起始值，product-owner 鎖定前不是放行條件。(6) 是否把 sim 與 net 搬進 Worker：判準是基準機 JS p99 >10 ms；M0 出口審查依灰盒量測決定，M1 組建（真角色、多個 mixer）重量一次，由 product-owner 決定，理由記入 docs/product。時間戳換算寫成帶時間原點參數的純函數（輸入 event.timeStamp 與時間原點，輸出 tick）。M0 CI 讓 bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊須與主執行緒拓撲相同，併入 D1(a)(b)，不新增出口條件。若 M1 觸發搬移，D1(b) 的 N2、N3 判定一致性套件須在新拓撲重跑通過，列為 M1 放行的一項。其餘架構不重開。
  - Why: keydown 時間戳雖然正確，但 handler 晚執行或封包晚離開，等於把 λ 的餘裕吃掉。N3 的餘裕只剩約 3 tick，一次 50 ms 卡頓就會讓誠實輸入被降級。這類降級若混進 D35 的歸因表，會被當成突發或遺失，主線變成「換傳輸」，其實是客戶端卡頓，換傳輸沒用。20/30/60/144 節流只調低 view 幀率，沒有阻塞主執行緒，量不到這條路徑。搬 Worker 改的正是 D2 已通過的 keydown→tick→WS 輸入路徑，兩邊時間原點不同，錯一個 offset，≤1 tick 就悄悄偏掉，所以不是機械步驟。D38 已規定回頭動已通過的關卡須有明確決定。代價：M0 CI 多一個 worker_thread 拓撲，M1 若搬 Worker 要多跑一輪 N2、N3 套件。
  - Held otherwise: product-owner 原案「搬 Worker 是機械步驟、只走這條路」不採，採 skeptic 的異議；是否搬的決定權仍在 product-owner。architect 尚未回應 handler 延遲、阻塞注入與蓋章解析度三項。
- **D44 30 fps 下的揮拍可見性：響應改毫秒、引拍姿勢維持條件式、音效不宣稱聽到的同步**: (1) 修改 D3 爽感驗收「按鍵到揮拍動畫第一幀 ≤2 個渲染幀」：改以毫秒表述，vision 不再寫「2 幀」。量法是 keydown 的 event.timeStamp 到第一個含前揮姿勢的 rAF 回呼時間戳（引拍姿勢不算，D21(4)），由 architect 加在 20/30/60/144 fps 節流測試上，M0 灰盒在基準機量。M0 灰盒量完後 product-owner 鎖定各幀率的值，30 fps 為放行基準、60 fps 為目標。鎖定值以推導定：一個渲染間隔加量到的 handler 延遲 p99，不取觀察到的 p95 反推。鎖定前 vision 不寫數字、這項不是放行條件，鎖定後掛 M1，與流暢度同機同次量測。(2) 引拍準備姿勢維持 D21(4) 的條件式，不改成 M1 無條件必做。觸發條件有兩個，任一成立才做：D21(4) 的重定時倍率超標，或第一週 3 段揮拍片段在 30 fps 渲染下、掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF 到接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。N 由 architect 在量測前提案，product-owner 在量測前鎖定並記入 docs/product，量測後不得改。觸發後，地面正手、反手各一個引拍片段進 M1 片段清單，仍是純視覺，不進調參表、不改接觸 tick 與判定窗。(3) D3「擊球音效與擊球接觸事件同一 tick」保留為排程測試。docs 一律寫「排程到同一 tick」，不寫成玩家聽到的同步。M1、M2 本機日誌記 AudioContext 的 baseLatency 與 outputLatency（不可用記「缺」），只走日誌，不當放行條件。
  - Why: owner 只放寬了幀率，沒有說響應可以慢一倍；「≤2 幀」在 30 fps 是 67 ms，接觸前只剩約 1 幀可見。30 fps 是放行下限，不是目標，基準機若跑 60 fps，無條件做引拍姿勢就是為最壞情況付的成本：多 2 個片段，加上零點邏輯與球側翻轉。M1 片段清單由我在 go/no-go 後鎖定，現在沒有任何實測證明它必要。最壞相位要掃，因為接觸前可見幀數會在 1 到 3 幀間變動，平均值會得到「夠」，最壞相位的玩家卻會看到球已經出去才見到揮拍。N 在量測前鎖定，是為了不讓門檻被看到的結果牽著走（同 D38 的做法）。音效只量得到排程，量不到輸出裝置延遲（藍牙耳機常見 100 ms 以上），所以文件不能替玩家保證同步。代價：若觸發，M1 片段多 2 個；若沒觸發而實際體驗仍偏晚，要等 M1 試玩日誌才知道。
  - Held otherwise: architect 主張引拍姿勢在地面正手、反手 M1 無條件必做，理由是 30 fps 最壞情況前揮只剩 1 到 2 幀；不採，改以實測觸發。product-owner 與 skeptic 主張條件式，skeptic 並要求以最壞相位量，已採。architect 尚未回應。
- **D45 素材管線：免手工修模與修骨；asset-lint 驗內容，不只驗 metadata**: (1) 修改 D1 素材管線 go/no-go 條件 2 的措辭：「免手工修骨」改為「免手工修模與修骨」。從 Git LFS 的 Meshy 與 Kimodo 原始輸出，到 4 個角色 GLB 與 clips.glb，只經 repo 內腳本化的減面、剝除根位移、meshopt 與 KTX2，人工步驟為 0。需要 DCC 手修才過者視為不過，該角色或片段重生，仍不過就走 A2。可驗證：一條指令從原始檔重建，並通過 asset-lint。授權部分照 D8 不查。(2) asset-lint 除骨名等於 rig_v1、三角形 ≤15k、骨 ≤60、貼圖 ≤1024²、片段 extras 齊全之外，加兩項內容檢查，任一不過 build 失敗：(a) 每個片段在剝除後根骨位移必須為零（D28）；(b) contact_frame 由 lint 自行從 racket_socket 的速度峰值算出，與 extras 寫的值差 >1 tick 即失敗。(3) 第一週的 3 段片段先用來驗證 (b)：算出的值須與人工標註的接觸幀相差 ≤1 tick，否則改算法並記錄，不是刪除這項檢查。素材段落在 go/no-go 通過前，在文件中標為「計畫」。
  - Why: brief 要求人物動作正常，而本專案沒有美術人力，手修不是可重複的流程，它沒有人能在 4 個角色與每次重生時再做一遍。go/no-go 只驗 3 段片段，其餘 M1 片段靠 lint 自動擋，不靠目視。手填的 contact_frame 自己驗自己沒有意義；Kimodo 的移動片段預期帶根位移，D28 又規定動畫不得自帶根位移，所以不檢查就會把問題帶進模擬。代價：no-go 的機率上升，會走 A2 換現成素材，M1 工期與 40 MB 預算要重估；速度峰值若與視覺接觸點不一致，演算法要在第一週調整。
- **D46 view 內只有一個「渲染誤差偏移」；單幀修正量改以每 tick 表示**: client-architecture.md 在 view 層定義唯一的「渲染誤差偏移」，範圍是球與對手角色。回溯重算發生時，偏移等於回溯前已顯示的渲染位置減去回溯後的渲染位置，之後以固定衰減歸零。衰減以毫秒或 tick 計，不以渲染幀計，時間常數由 architect 定。偏移不進狀態雜湊、不回饋 sim。它是顯示層的平滑，不是第二套修正機制，D34(2) 的單一回溯機制不變。修改 D38(1) 的單幀修正量：改以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。鎖定順序照 D38(1) 不變：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。
  - Why: view 只讀 tick N 與 N−1，回溯一發生，N−1 的狀態就變了，直接內插會在一幀內跳完整個修正量，D3 的球不瞬移就守不住。30 fps 下一幀等於 2 tick，「每幀上限」在不同幀率下是不同的視覺速度，所以要換成每 tick，並取最差幀率。代價：球與對手角色的畫面位置在衰減期間會與 sim 有一點落差，這是以平滑換瞬移。
- **D47 渲染與載入的故障路徑逐一命名；升 three 版本的門檻改掉**: 測試由 skeptic 寫進 docs/qa、architect 審，從 M1 組建起跑，不是 M0 出口條件。(1) 沒有 WebGL2：載入階段偵測，包含 renderer 字串顯示為軟體渲染的情況（字串表進版控），視同沒有。擋下並用一句話說明原因，不進單機、佇列或房，不用軟體渲染進比賽。從 /r/ 房碼連結進入者記為 D6 的開賽前失敗，不罰，join_result 補值 no_webgl2，由 architect 列舉，隨 schema 版本進版控（補 D17(4)）。(2) 對局中 webglcontextlost：用 WEBGL_lose_context 注入，斷言 sim 雜湊與輸入送出不中斷。還原後的資源重建與 shader 重編排在下一個重置段，期間畫面顯示「畫面恢復中」（文案 user-advocate 定）。「進對局後新增 shader program 數為 0」的基準在重編完成時重設，重設後仍須為 0。(3) KTX2 或 meshopt 的 wasm 解碼失敗、延後角色載入失敗：不進對局、可重試，記 join_result=load_timeout。延後角色失敗時退回已載入的角色，不影響已載入的玩法。(4) 升 three 版本的門檻改為三項，黃金重播只證明 sim 沒動，不算：所有 GLB（4 角色與 clips）走真實載入路徑成功；進對局後新增 shader program 數為 0；基準機上的流暢度（同決定 1 的量法）不劣於上一版，容差由 architect 定。
  - Why: 網咖與舊機的硬體加速常被關掉或被驅動黑名單擋下，這是「商業品質」下會真實遇到的情況，而不是邊角。sim 不 import three，所以黃金重播對升版永遠通過，擋不到任何東西。context lost 與 wasm 解碼失敗都是玩家端的錯，D6 不罰玩家，所以測試要斷言 sim 與輸入不中斷、狀態只有一個終態。代價：M1 多一批 docs/qa 案例與一個 join_result 值；升版要在基準機上多跑一次量測。
- **D48 前端技術棧、分層、loopback 與素材預算的起始選擇**: 以下是本議題其餘會成為文件基礎的選擇，數字皆為起始值。(1) 技術棧：TypeScript strict、Vite、鎖定單一版本的 three，只用 WebGL2，不用 WebGPU。執行期依賴只有 three 與其 addon（GLTFLoader、MeshoptDecoder、KTX2Loader），不用 UI 框架、狀態庫、物理引擎與音效庫，音效直接用 WebAudio。選單與房碼欄是 DOM 覆蓋層，由單一 ui_state 表與繁中訊息資源表（A6）驅動。支援 Chrome、Edge、Firefox 最新版，Safari 不在範圍。(2) pnpm workspace 六個套件：sim、protocol、net、client、server、bots。依賴方向 sim ← net ← client。sim 的 tsconfig 不含 DOM lib、不 import three，由 lint 加 dependency-cruiser 在 CI 擋住。view 只讀 SimView，擊球類型與預覽圈只呼叫 predictContact（D19）。(3) 幀迴圈：rAF 加固定 60 Hz tick 加 alpha 內插。每幀追趕上限 12 tick，超過依 D39 走快照。keydown 處理函式內直接 transport.send。擊球音效由 AudioContext 排程到接觸 tick。不做動態解析度，渲染緩衝上限 1920×1080、高 DPI 不放大，Esc 選單不加畫質項。(4) 單機對 AI：同一份 RoomLoop 以注入的 Clock 與 LagPolicy 建構，loopback 用虛擬時鐘、lag 關閉，不採 Worker。虛擬時鐘每個 rAF 最多前進 4 tick（M0 校正），超出丟棄，分頁隱藏時暫停。重播表頭寫入 lag_policy 與 clock 種類。測試：注入 250 ms 阻塞與 3 秒分頁隱藏，沒有任何一分作廢、server_lag 為 0；同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑的雜湊與事件串相同。(5) 場景預算：靜態網格 ≤8 draw call，整幀 ≤150 draw call、≤120k 三角形（角色 ≤15k、場景 ≤50k），骨 ≤60，貼圖 ≤1024² 且為 KTX2。陰影一張 1024² 只由角色投射，球影是常開的貼地 decal，不做後處理，只用原生 MSAA。載入畫面以 renderer.compile 預編。(6) 素材與載入：rig_v1 在 go/no-go 通過時凍結，4 個角色 GLB 只含 mesh 與 skin，動作集共用一個 clips.glb，meshopt 加 KTX2，原始輸出進 Git LFS。40 MB 預算分配為角色 4×≤2.5 MB、clips ≤5 MB、場景 ≤8 MB、音效 ≤5 MB（Opus）、程式 ≤2 MB（gzip）。關鍵路徑 ≤16 MB，其餘兩個角色在第一場結果畫面後載入，檔名帶 content hash 且 immutable。(7) 動畫執行期：AnimationMixer 時間由 sim 手動設定，根位移只來自 sim（D28）。M1 本機日誌的擊球停頓與每次調整都帶幀時間 p50、p95 與更新率，p95 >34 ms 的場次不納入手感結論。
  - Why: brief 只指定 three.js，其餘由技術決定。技術棧壓到最小，是因為商業品質要靠手感與連線，不靠框架；D1(a) 已要求 sim 不依賴 DOM 與 three，分層就由 CI 擋住而不是靠自律。loopback 不採 Worker，是因為 loopback 要走和線上相同的模擬，而虛擬時鐘讓玩家端卡頓不會被記成伺服器的錯（D12(3)、D34(7)）。動態解析度會讓「1080p」這個測試條件失真，而且沒有量測顯示需要它，architect 已撤回。預算數字讓 M1 與 40 MB 有邊界，超出者由 asset-lint 與 CI 擋下。代價：不支援 Safari，亞洲的 Mac 玩家會被排除（見假設 3）；預算若在 M1 實測放不下，要回會議改數字或砍面。
  - Held otherwise: architect 原案的動態解析度三階已撤回，不採。其餘無人反對。

Assumed until the owner of the project says otherwise:

- **A15** 團隊有沒有一台真實的 Intel Iris Xe 筆電可作基準機？由誰、何時取得？
  - Assumed: 團隊或 owner 指名者在 M0 灰盒量測前取得一台，可在 Chrome 最新版、1080p、螢幕固定 60 Hz 下量測。product-owner 在 docs/product 記錄取得時間與人。
  - If that is wrong: M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建重量。M1 的流暢度與首載沒有實測值，M1 不通過，直到 owner 提供機器；不以 CI 軟體 GL 或桌機顯卡代替。M0 出口不受影響。
- **A16** Kimodo 的輸出格式與骨架，能不能直接套到 Meshy 產出的骨架上？需不需要 owner 先給樣本？
  - Assumed: 不需要 owner 事先給樣本。團隊直接使用 owner 的 Meshy 額度與 Kimodo（Q5、W1），在第一週 go/no-go 自己產出 3 段揮拍樣本；Kimodo 輸出的格式與骨架相容性由這次 go/no-go 判定。若不過，走 A2，這裡不重新假設。
  - If that is wrong: 若團隊實際上無法使用 Meshy 額度或 Kimodo，第一週 go/no-go 無法開始，M1 的素材工期與 40 MB 預算延後重估。M0 不用 Meshy 素材，不受影響。
- **A17** owner 是否接受只支援 Chrome、Edge、Firefox 最新版，Safari（含 Mac 桌機）不在 v1 範圍，Edge 與 Firefox 不承諾幀率？
  - Assumed: 接受。Q1 只要求桌機瀏覽器，vision §1 寫明三個瀏覽器；Safari 不進 CI 矩陣，也不進 D2 與 D18 的測試。
  - If that is wrong: 要支援 Safari，須把它加進跨引擎雜湊 CI（D32）、WebAudio 自動播放與 event.timeStamp 解析度測試與 D2 的判定一致性矩陣，並重估 M0 與 M1 工作量。已定案的 sim 算術限制與 rules_version 不受影響，但 M0 出口審查要多一個引擎的結果。
- **A18** owner 說的「30 fps 就可以」是指畫面更新率的放行下限，還是整體（含模擬頻率與輸入響應）都可以降到 30 的水準？
  - Assumed: 只指畫面更新率的放行下限。模擬仍是固定 60 Hz tick，D2 的判定窗口、D18 與 D34 的 tick 數值，以及按鍵到揮拍的響應都不放寬，揮拍響應以毫秒另行鎖定。
  - If that is wrong: 若 owner 的意思包含模擬或響應也可以降到 30 的水準，須由 owner 明確說出，D1(a) 的 60 Hz tick 與 D2、D18、D34 的 tick 數值要整批重算，黃金重播全部重生，M0 重新審查。這個改動不在本議題內悄悄進行。

## Documents

- `docs/engineering/client-architecture.md` (architect)

### By the project's rules

Each role was given the rules that hold for the files it writes: `.claude/rules/agents.md`, `.claude/rules/architecture.md`, `.claude/rules/audit-checklist.md`, `.claude/rules/coding-style.md`, `.claude/rules/design-before-implementation.md`, `.claude/rules/docs-source-of-truth.md`, `.claude/rules/new-system-owner-boundary.md`, `.claude/rules/readiness-update-policy.md`, `.claude/rules/security.md`, `.claude/rules/testing.md`. What it wrote in this meeting was read against them by a reader who takes no side, and the owner put right what was found, once.

- architect: 4 point(s) found and put right
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/design-before-implementation.md`: 規則要求 architecture document「Must answer: … idempotency or retry model」，Mandatory topics 也列了「retry or idempotency model」。這份文件的 §1 範圍寫了「載入、重試、故障路徑（§9、§12）」，但 §9 沒有任何重試規則，§12 只有「可重試」三個字：沒有重試次數、間隔、是否冪等、重試時使用者看到什麼。客戶端寫入路徑（keydown → `transport.send`）重送或斷線重連時的冪等做法也沒寫。§1 的「別處定義」表沒有任何一列把冪等或重試指到 netcode-architecture.md，讀者無從得知它定義在哪。
    - To put right: 新增一小節，寫出客戶端的重試與冪等模型：載入失敗的重試次數與間隔、重試是否可重複執行、輸入送出重複或斷線重連時由誰去重。若這些已由 netcode-architecture.md 定義，就在 §1 的表加一列指到它，不複製內容。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/design-before-implementation.md`: 規則要求 architecture document 回答「operational impact」，並要求 test and readiness plan 說明「whether readiness docs must change」。這份文件有多處帶運維與部署影響的內容，卻沒有一處說明它對部署設定與 readiness 文件的影響：遙測「收集端 M1 起就要有」（§13）、content hash 資源設 immutable（§9）、wasm 解碼器隨建置產物發佈（§3）、原始素材進 Git LFS（§9）。收集端不可用時客戶端如何降級也沒寫。§1 只說部署在 architecture.md，沒有說這份設計要它或部署設定改什麼。§14 的測試表也沒有分類 readiness 影響。
    - To put right: 新增「運維與 readiness 影響」一節：列出新增的部署依賴與設定（收集端、靜態資源快取標頭、LFS），寫明收集端失敗時客戶端的降級行為，並指出 architecture.md 的環境變數表與部署設定、readiness 文件要同步改哪些項目。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/docs-source-of-truth.md`: 規則寫「兩份文件需要同一資訊：一份定義、另一份連結，**不複製**」，並禁止「同一現況在兩份文件各自維護」。§1 的表把「窗口、延遲、硬直…擊球停頓」的數值定義處指到 controls，但 §10 寫了「30 fps 下停頓的 ±15 ms 步階小於一個幀」，§4 又寫了「門檻值（120 ms、60 ms）」。這些數字在本文件重述一份，controls 調參表一改，本文件就過時。
    - To put right: 刪掉 §10、§4 裡複寫的數值，改用調參表的設定名稱並連到 controls §12、§7.3。§10 要比較停頓步階與幀長時，寫「停頓步階（controls §7.3）小於一個渲染幀」，不抄毫秒數。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/docs-source-of-truth.md`: 規則的擁有權表寫 `docs/engineering/architecture.md` 是 root 工程的「唯一權威」，管「分層、鐵律、環境變數、新增模組的做法」；其他工程文件「不得用於 另立一份定案」。本文件 §4「套件與分層」自己定義了涵蓋 sim、protocol、net、client、server、bots 的六個套件、各套件可依賴誰，以及 CI 以 lint 與 dependency-cruiser 擋依賴的鐵律。§1 的「別處定義」表沒有把分層指到 architecture.md，檔頭也沒有連到它。於是分層在這份專題文件裡另立了一份定案。
    - To put right: 把整個 repo 的套件分層與依賴鐵律的定義放進 architecture.md；本文件 §4 只留客戶端內部的模組責任與 view 的讀寫規則，並在 §1 的表與檔頭連到 architecture.md。
