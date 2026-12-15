# 連線架構與延遲預算

**Status**: Plan
**Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；單幀修正量、對手動畫的兩個純函數、基準機的「未測」判定與發球計時改為只連結定義處，其他章節是否仍與他文重複未逐句清查；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
**Owner**: architect

## 1. 範圍與讀法

本文件定義線上對戰怎麼同步：誰裁定、傳什麼、時鐘與時間戳怎麼對、延遲預算、傳輸、伺服器與配對器的形狀、停滯與斷線在伺服器端的處理，以及 M0 的網路工作與驗證。要解決的問題：兩位真人連線對打，球與得分只有一個裁定者，而玩家的網路抖動不被罰（D6）。

- **真相**：線格式、協定版本、模擬 API 與動畫契約以契約程式碼為準，位置記在 docs/engineering/architecture.md；本文件描述它們。
- **數字**：起始值只在 §14 寫一次，其他章節用名稱。全部是起始值，M0 量測前不當結論。「M0 量」表示不預先編造，量測後由 architect 提案、product-owner 鎖定。
- **注入與案例**：時鐘、敵意模式、伺服器停頓與停滯作廢的注入量階與測試案例（§3.4、§3.5、§4.3、§8.1、§11）只在此定義，docs/qa 引用，不另寫數值。N0–N3 剖面登記在 docs/qa 並釘雜湊（D63），本文件只描述注入方法（§12.2）。
- **拆檔**：§10.2–§10.4（token 狀態、房碼、join_result）在 docs/engineering/matchmaker-and-room-codes.md，節號沿用。
- **不在本文件**：帳號與找回碼（v1 不做，D73）、跨區對戰（D9）、評分演算法與持久化資料模型（另文，待寫，見 §16）。

別處定義的事，這裡只引用：

| 主題 | 定義處 |
|---|---|
| tick 長度 T、確定性算術、跨引擎 CI、單打重播 | physics-and-rules-spec §3、§6.5 |
| 判定窗口、接觸延遲 C、揮拍總長與硬直、輸入緩衝 | controls-and-game-feel §12 表 A、表 B |
| 擊球判定、predictContact、point_end_reason、發球與自動發球、sim 預算 | physics-and-rules-spec §6.4、§8、§10、§13.4 |
| 配對 RTT 上限、重連預算與次數、發球與回球計時、排位規則 | vision-and-scope §5.2–§5.4、§11 |
| 網路剖面 N0–N3（RTT、抖動、遺失、不對稱） | docs/qa |
| 遙測事件與欄位 | 契約程式碼（位置在 docs/engineering/architecture.md），docs/qa 只引用 |
| 玩家看到的畫面與文案（四段連線顯示、凍結與重打、品質燈） | player-flow §2.4、§3、§4 |

## 2. 權威邊界與同步模型（D34）

| 事項 | 裁定者 |
|---|---|
| 擊球等級、每分結束原因、比分、凍結／恢復／作廢 | 伺服器，只由自己的模擬與控制紀錄產生 |
| 已裁定輸入日誌（canonical） | 伺服器是唯一寫入者 |
| 自己的輸入、球與對手顯示的預測 | 客戶端，暫時值，被 canonical 紀錄取代 |
| 判定字、擊球音效、停頓、鏡頭 | 客戶端依預測，伺服器確認不改字（D39） |
| token 狀態、房碼 | 配對器，唯一寫入者 |

1. **只傳輸入**：模擬是確定性的（D1），線上只傳輸入與控制紀錄，不逐 tick 傳球與球員位置。完整快照只在重同步時傳（§9）。
2. **客戶端不能報結果**：協定沒有任何客戶端→伺服器訊息能帶擊球結果、等級或得分。schema 驗證與 fuzz 測試各擋一次。
3. **單一修正機制**：預測、對手顯示與球軌跡修正走同一個機制：客戶端在估計的伺服器現在跑同一份模擬，收到與本地歷史不同的紀錄，就從 `ring_ticks` 的環形緩衝回溯到該 tick 重算到現在。不另做內插、外插、對帳三套（D34(2)）。
4. **伺服器也回溯**：輸入遲到時伺服器用同一機制回溯重算。水位 = 現在 − R，水位以前的 tick 不再回溯，只有越過水位的結果才對外提交。

## 3. 時鐘、估計器與時間戳

### 3.1 伺服器 tick 與迴圈

伺服器 tick = floor((單調時鐘現在 − t0) / T)，由單調時鐘導出，不靠計數器累加。每輪順序固定：收包、驗證與回溯、推進模擬、送出；落後時每輪最多追 `catchup_max` tick。水位與接受條件只用模擬 tick，牆鐘不參與，所以追趕期間尚未模擬到的 tick 不會被誤判在水位之前（D34(7)）。

### 3.2 唯一的 RTT 估計器（D16、D37）

只有一個估計器。自動配對門檻（D5）、房碼品質燈、伺服器依 RTT 的補償與回溯上限（D2）都讀它的輸出：RTT、jitter、offset、樣本數。

- **量測來源**：只由伺服器自己發出的 ping，在伺服器時鐘上量。客戶端回報的 RTT、jitter 不進任何伺服器端規則。客戶端的時鐘 offset 與品質燈，讀伺服器量到並下行送回的值。
- **取樣**：ping 每 `ping_ms` 一次，握手後前 3 秒每 `ping_fast_ms` 一次。握手後第一筆樣本丟棄（扣首包）。窗口 `est_window` 筆。
- **輸出**：RTT 取窗口中位數。jitter 取窗口內 |rtt − 中位數| 的 p90（32 筆時是第 4 大），三個以內的離群樣本無法左右它。offset 取窗口內 RTT 最小的樣本。
- **丟棄**：落在 g_ex > 0 輪次的樣本丟棄（§4.3）。
- **樣本不足**：少於 `est_min_samples` 筆時輸出「不足」，不判排除（D16）。握手後超過 3 秒仍不足時的畫面與取消方式見 player-flow T28。
- **v1 只依 RTT 擋配對**，不另設抖動門檻；M0 若量到 RTT 合格者常掉包，以新決定改 D5（D16）。
- **文案門檻**：玩家可見文案裡的 ms 數字、品質燈門檻與配對門檻 `rtt_match_max_ms` 都由設定值注入，不寫死在字串裡（D16）。

### 3.3 時間戳與 λ

輸入時間戳 = 客戶端模擬 tick，客戶端以 offset 換算成估計的伺服器 tick。伺服器算 λ = 收包 tick − 時間戳（收包 tick 在該輪收包階段讀取），期望 λ_exp = RTT/2，扣除伺服器迴圈延遲後得 λ_adj = λ − g_ex（§4.3）。

- **合理範圍**：|λ_adj − λ_exp| ≤ max(`ts_floor`, min(2×jitter, `j_cap`))，兩個方向都算。範圍外的輸入，時間戳改為「收包 tick − λ_exp」，防止偽造時間戳佔窗口（D2、D37）。
- **回溯上限**：λ_adj > R 的輸入依 §5.3 降級。
- **上下行不對稱不影響 λ**：NTP 式對時只把客戶端的「現在」平移 (上行 − 下行)/2，λ 仍是 RTT/2。這是推導，不是量測；M0 用 up/down = 100/20 與反向各跑一次，λ 中位數須在 RTT/2 ± 1 tick。不成立時依 D18 補償。

### 3.4 客戶端時鐘修正（D39）

- 球在飛行中，不論誤差多大，只用 ≤`clock_slew_pct` 的滑動修正。硬跳只發生在每分結束的重置段、lobby、loading。
- 飛行中誤差大到滑動追不上（超過 `clock_err_resync`，不得超過 `ring_ticks`）：走完整快照重同步（§9），不得靜默瞬移；畫面見 player-flow §3。
- 分頁隱藏期間客戶端模擬停止；回到可見時落後超過 `ring_ticks` 就走快照，不追趕。
- 滑動修正次數只記本機與伺服器日誌，不進遙測 schema，不當放行條件。
- 時鐘案例定義在此，掛 D1(b)；skeptic 在 docs/qa 引用、architect 審：飛行中階躍 ±100 ms 與 +1 s、分頁隱藏 3 s 與 60 s、休眠喚醒（時鐘跳 10 s）。斷言：飛行中硬跳 0 次；隱藏後回來走快照；舊 offset 蓋出的時間戳被改寫或拒絕並計入輸入降級，不被照單全收。

### 3.5 偽造時間戳：偵測加處置

偽造時間戳的優勢不寫「已防止」，寫成偵測加處置，大小只寫量到的數字（D37）。

- 理論上界：單一輸入的時間戳優勢 ≤ 合理範圍上界 + 該輪 g_ex，總回溯仍被水位的 R tick 截斷。
- M0 第 6 件 headless bot 加敵意模式：提前蓋章 k tick、延遲 pong、膨脹 jitter，在 N0 與 N3、含 g_ex > 0 的輪次掃參數，量最大時間戳優勢與發生頻率。屬 D2 在 M0 已有的「提前超限被拒絕或降級」測試。
- product-owner 把量到的值引用到 vision §10；M3b 開放前重審 `ts_floor` 與 `j_cap`。

| 條件 | 最大時間戳優勢（tick） | 發生頻率 |
|---|---|---|
| N0 | 未量測 | 未量測 |
| N3 | 未量測 | 未量測 |
| 含 g_ex > 0 輪次 | 未量測 | 未量測 |

- 改寫規則同時會懲罰誠實玩家：上行壅塞時時間戳被往後推。M2 用輸入降級計數（D20(d)）按 token 看分布，分「持續偏高」與「偶發」，不新增欄位，不當放行條件。

## 4. 延遲預算與伺服器迴圈延遲

### 4.1 回溯預算（D34(6)）

λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，基準機與「未測」的判定見 client-architecture.md §11。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。

### 4.2 可見遲到量

對手擊球的可見遲到量 = max(0, (RTT_A + RTT_B)/2 + J − C)。C 是接觸延遲換成 ms（controls §12 表 A）；J 是 §3.2 估計器的 jitter，配對層級取兩人較大者。

- 兩邊對稱，與誰高誰低無關；高 RTT 者不吃自己的 Perfect 窗口。D5 不另設雙方延遲差規則。
- 房碼大廳品質燈在朋友進房後讀此值；進房前只代表房主單邊，文案寫明（player-flow R1、R2）。門檻是設定值（§14）。
- 最壞配對是兩人都貼著配對門檻。M0(b) 與 M3a 的測試矩陣各加一列「配對層級最壞情形」：兩端都在門檻上，疊上 N3 的抖動與突發（D35）。

### 4.3 伺服器迴圈延遲（D34(7)）

- g：以 `heartbeat_ms` 的計時器量，只留最近兩個戳，基準 B 取倒數第二個（任何已到包的真實到達時刻都不早於 B）；g = 該輪收包時的時鐘 − B。
- g_ex = min(`g_ex_cap`, max(0, g − `g_slack`))；λ_adj = λ − g_ex。
- g_ex ≥ 1 tick 的輪次：被改寫或拒絕的輸入帶 `server_lag` 旗標；g_ex 寫進重播紀錄；該輪的 ping/pong 樣本丟棄。
- 伺服器造成的 λ 膨脹只有兩種結局：扣除（g_ex），或事件迴圈停頓取樣超過 `loop_stall_ms` 而升級為 D12(3) 作廢。沒有第三種。已補償並標記的停頓不作廢（D34(7)）；若 M0 量到補償區段頻率過高，改的是 `loop_stall_ms` 或單行程房數，另案決定。
- **停頓注入測試**（掛 D1(a)(b)、D12 soak）：timers 階段、poll 階段某房 handler 內、check 階段、`--expose-gc` 強制的真 GC（含 handler 內 global.gc() 與配置壓力觸發的自然 GC）四個位置各注入 50、100、190 ms，誠實輸入的降級與拒絕須為 0；各位置另注入 220 ms，該分須作廢且旗標為 `server_lag`。再斷言：每包的 B ≤ 真實到達時刻；每次注入都被伺服器觀測到（g_ex > 0）。

## 5. 輸入契約、降級與回溯

### 5.1 上行輸入框

- 欄位：槽位、時間戳（客戶端模擬 tick）、最近 `redundancy_ticks` 個 tick 的電平（移動軸、擊球鍵是否按住）加 keydown 邊緣。
- 變化即送，至少每 `upstream_gap` tick 一包；單訊息 ≤ `max_msg_bytes`。
- 判定以電平為準，邊緣只作補充（D18）。接觸 tick 只由 keydown 決定，與按住時長無關；參數化測試定義在 physics-and-rules-spec §13.1「接觸只由 keydown」，這裡不重寫（D18(5)）。
- `redundancy_ticks` 不短於 R 所涵蓋的 tick 數，單包遺失不會變成角色一直跑。

### 5.2 下行

伺服器驗證後的 canonical 輸入紀錄（含 `rewritten`、`rejected`、`server_lag` 旗標）、控制紀錄（凍結、恢復、作廢、每分結束）、每 `hash_ticks` tick 一次的狀態雜湊、commit 水位。每則下行帶序號與近期紀錄冗餘；缺口超過冗餘涵蓋範圍，客戶端走完整快照（§9）。

### 5.3 缺口與遲到的降級

降級是（輸入紀錄、tick）的純函數，兩端雜湊相同；每次降級計一次「輸入降級」（D18、D20(d)）。

| 情況 | 處理 |
|---|---|
| 槽位上行靜默超過 `axis_zero_gap` | 該槽位移動軸歸零 |
| 失焦或分頁隱藏的放開邊緣遺失 | 同上，角色在 `axis_zero_gap` 內停下；客戶端另會本地清鍵並送出明確放開邊緣（controls §3） |
| 擊球鍵 keydown 超出合理範圍，或 λ_adj > R | 時間戳改為「收包 tick − λ_exp」（降級）；改寫後仍早於水位，或球員在硬直中，則拒絕（視為未按） |
| 揮拍類型與伺服器 predictContact 在 keydown tick 選出的不同 | 以伺服器為準，canonical 紀錄帶伺服器的類型，計一次輸入降級（D19） |

- 不對稱條件下超標時，依 D2 的順序處理（先補償 Perfect 窗口，再縮 RTT 上限），不縮 Perfect 半寬、不放寬判定。線上無法偵測不對稱造成的固定偏移，只能靠事前測試擋住，不寫「已防止」（D18(4)）。D2 的「跨網路誤差 ≤1 tick」在不對稱條件下重跑通過前，不視為成立。
- M0 三案（併入 D1(a) 黃金重播與 D1(b) 雙客戶端測試）：丟掉任一放開邊緣、方向輸入在接觸 tick 後才到、擊球鍵超過 R 才到。在 N3 加隨機遺失與一次突發中斷下各跑一次，斷言兩端狀態雜湊相同。

## 6. 預測、對手顯示與校正

- **自己**：輸入立即生效，球由模擬自己飛。
- **對手**：外插上限 `opp_extrap_max_ticks` 與超過後的站定，定義在 client-architecture.md §8（D38）。
- **校正**：view 內唯一的渲染誤差偏移，以及「球位置單幀修正量」（含對手角色位置修正與腳滑）的量法、上限與超標幀數的鎖定順序、驗收失敗的處理，定義在 client-architecture.md §8（D38、D46）。
- **動畫契約**：M0 只測兩個時間上的純函數 `anim_ff_max` 與 `opp_extrap_max_ticks`，定義在 client-architecture.md §8。拍面中心到球心的距離從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、product-owner 鎖定。
- **回饋與顯示時機**（D39）：判定字、音效、停頓與鏡頭在接觸 tick 依預測播放，伺服器確認抵達時不改字。比分與 point_end_reason 等 commit 水位越過該 tick 後才顯示，最多延後 R tick，被每分結束的重置段（physics-and-rules-spec §6.4）吸收，所以不會先顯示得分再撤回。結果畫面的統計只用伺服器等級。
- **不一致計數**：預測與判定不一致的比例由 D20 的計數量，欄位以契約程式碼的遙測 schema 為準，閾值 M0 量。
- **自己連線的顯示**（屬 M2）：分段、名稱與文案由 player-flow §3 定義。工程側只給觸發條件：(1) λ_adj > `ui_lag_lambda`，或下行靜默超過 `ui_down_silence`；(2) §9 的快照重同步；(3) §8 的 frozen。只讀本機估計器與降級計數，不新增遙測，不當放行條件。

## 7. 傳輸與線格式

- **WebSocket 先行**：二進位、TCP_NODELAY、關 permessage-deflate、單訊息 ≤ `max_msg_bytes`。藏在資料報語意的傳輸介面後：send、onmessage、close，不暴露順序與重傳。介面附契約測試，換 WebRTC DataChannel（unordered、maxRetransmits=0）的實作須原封通過。
- **協定自行容忍遺失與亂序**：序號、輸入與下行冗餘、快照重送（請求帶 request id，重送冪等），不靠傳輸保證。
- **握手**帶 protocol_version、rules_version、rules_hash 與固定 4 個玩家槽位；版本或 rules_hash 不符不進場（join_result=version_mismatch）。
- **房間參數**：進場時伺服器下發，含 court_surface。房碼局由房主選，休閒自動配對與排位固定 hard（D65(3)）。兩端以它建構 sim，它也在狀態雜湊內。
- **完整快照**若超過單訊息上限，由協定層切塊。「4 槽位快照的大小與單訊息上限是否衝突」是 M0 邊界測試（D40(3)）。
- **換傳輸的條件**：只在 §12 處理表走到「換傳輸」時，由 product-owner 在 M0 出口審查決定。頻寬用實測 p50、p95，不用事先編的上限（D40）。

## 8. 對局狀態、停滯作廢與凍結

房間與對局狀態：lobby、loading、countdown、playing、frozen、ended。

### 8.1 一分之內的處理（D12、D36）

| 觀察到 | 範圍 | 處理 |
|---|---|---|
| 輸入遲到，λ_adj ≤ R | 單槽位 | 回溯重算，照常 |
| λ_adj > R，或缺口未超過 G | 單槽位 | §5.3 降級 |
| 上行靜默或對伺服器 ping 的 pong 逾期超過 G（模擬 tick、已扣 g_ex），且該分尚未越過水位 | 單槽位 | 作廢該分，計該槽位 void_count |
| 同上，但所有槽位同時發生，或 g_ex > 0 | 全體 | 視為伺服器造成：作廢，不計 void_count，不罰任何人（D12(3)） |
| 事件迴圈停頓取樣超過 `loop_stall_ms` | 全體 | 同上 |
| 單槽位靜默達 `freeze_ticks` | 單槽位 | 進入 frozen（§8.2） |

- **作廢**：從發球重打，比分與局數不變。判停滯的期間是從發球到該分 point_end 越過 commit 水位為止。
- **上限**：靜默方的 void_count 超過 `void_cap_per_slot`，該分判靜默方失分。上限的數字未定（§16）。
- **G**：不小於 R（否則誠實抖動就被作廢），小於 `freeze_ticks`。G 以下由回溯與降級處理，G 以上到凍結作廢。architect 提案、product-owner 在 M0 量測 N3 後鎖定。
- **遙測**：以 end 前的點事件旗標 `stall_voided`（帶槽位）記錄，不新增事件。
- **檢驗**（掛 D1(b) 與 D3 soak）：N3 拉球中對一方注入 300、600、1000 ms 停滯，斷言每一分恰有一個終態、作廢旗標與遙測一致、缺口內被判定的分數為 0（超限者單列），並記錄作廢占比。

### 8.2 凍結、恢復與預算

- **進入**：單槽位靜默達 `freeze_ticks`。凍結恢復時，進行中的那一分作廢。
- **恢復**：須分頁可見、收到伺服器快照並送出 resync_ack，才開始 `resume_countdown_s` 倒數；倒數後從發球重打。自己重連後走同一段倒數。
- **預算**：每場總預算與次數見 vision §5.4（D6）。預算以伺服器單調時鐘計；§8.1 中伺服器造成的作廢與停頓，不扣預算、不計重連次數。
- **AFK**：連線在但無輸入，與斷線同樣計入處置。發球與回球計時、逾時的判法見 vision-and-scope（§1 表，D6、D22）。
- **離開**：比賽尚未由模擬決定時，Esc 的「離開比賽」判負；直接關分頁不是立即判負，走 `freeze_ticks` 靜默加預算。
- **離開與終局**（D51）：離開與斷線是控制紀錄，由伺服器以伺服器 tick 蓋章為 t_L，客戶端不蓋章。Esc 離開的 t_L 是伺服器處理該訊息的 tick；斷線的 t_L 是處理連線關閉的 tick，沒有關閉事件時是該槽位靜默達 `freeze_ticks` 的 tick。結算延到 commit 水位越過 max(t_L, T_end) 才做（最多 R tick，只用模擬 tick）。同一 tick 內模擬事件先於控制紀錄。
  - T_end ≤ t_L：比賽已由模擬決定，end_reason 與勝負不變；離開者只在 match_completed 留逐槽位的 `left_after_end` 旗標，不罰，Esc 判負與斷線預算都不適用。
  - t_L < T_end：照上一條與 §8.3。
  - 同一伺服器 tick 內雙方都離開：視同雙方同時斷線，voided_both_disconnect，不罰。不同 tick：先到者判負。
  - 測試：以定案後的 T_end 為錨，在 ±8 tick 內注入輸方離開、贏方離開、輸方斷線、雙方斷線，斷言恰有一個終態、贏家不被判負；預期表由 skeptic 建，architect 審。
- **「不等了」**：只在無評分的房碼局；伺服器只在 match 為無評分房碼局時接受該訊息，其他一律拒絕（D11）。
- **驗收**（D12(4)）：黃金重播注入 1.5 秒以上的輸入缺口，缺口內沒有任何一分被提交，凍結前後比分相同。soak 注入 2 秒伺服器停頓，無人被扣預算或判負。

### 8.3 end_reason

列舉以契約程式碼為準，下表是名稱與語意。線上局以伺服器端 end_reason 為準，客戶端只補單機局（D17）。

| 值 | 條件 | 計分與處罰 |
|---|---|---|
| completed | 正常打完 | 計分 |
| forfeit_leave | 比賽未由模擬決定時 Esc 離開比賽（§8.2） | 判離開者負，無額外處罰 |
| forfeit_budget | 重連預算或次數用盡 | 判該方負，處罰依 D6 |
| forfeit_timeout | 重複逾時 | 判負，處罰依 D6 |
| voided_waiter_abandon | 無評分房碼局，等待方按「不等了」 | 作廢，不罰（D11） |
| voided_both_disconnect | 雙方同時斷線，或同一伺服器 tick 內雙方都離開（§8.2） | 作廢，不罰 |
| voided_server | 伺服器重啟、崩潰或房間 fatal | 作廢，不罰 |
| voided_desync | 重同步次數超限（§9） | 作廢，不罰 |
| left_first_match | 單機首場 Esc，客戶端送出（D17） | 不計勝負、不計解鎖場數、不罰 |
| left_solo | 單機局 Esc（首場以外），客戶端送出 | 不計勝負、不罰 |

## 9. 不同步偵測與房間 fatal

- **雜湊**：每 `hash_ticks` tick 比對一次。只比對已越過 commit 水位的 tick；伺服器也只對水位處的狀態雜湊。N2、N3 注入遲到輸入時，desync_detected 的假陽性為 0（D37(6)）。
- **處置**：雜湊不一致 → 送 desync_detected → 客戶端請求完整快照重同步（畫面見 player-flow §3）。
- **終態**：每玩家每場重同步次數上限 `resync_cap`；超過以 end_reason=voided_desync 作廢，不罰任何一方，遙測帶瀏覽器與 CPU 架構。測試：故意編一個每隔 N tick 差 1 ulp 的客戶端 build，`desync_deadline_s` 內恰有一個終態，不無限重同步。
- **M2 放行指標**：每場重同步次數按瀏覽器分組。閾值由 architect 提案，product-owner 在 M2 試玩前鎖定；鎖定前不得當放行條件（D1、D37(7)）。
- **房間層級 fatal**（D32）：觸發條件、處置與房間隔離測試定義在 physics-and-rules-spec §3 與 §13.2，這裡不重寫。協定側的反應：該房的終態以 end_reason=voided_server 下發（§8.3）；客戶端放棄本地模擬，改請求完整快照。
- **跨引擎一致**是 sim 的前提，CI 在 physics-and-rules-spec §3。任一引擎不一致，這裡的表現就是持續分歧與反覆重同步。
- **狀態範圍**：雜湊與完整快照涵蓋 sim 全部狀態，含每位球員的體力、serve_attempt 與 court_surface（D65）。
- **紀錄保留與重現**（D55）：伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，保留 30 天（D75(4)），到期刪除；只存在自家伺服器，只含 token 與對局事件，不接第三方。排位賽局另依 vision §5.3 的可重算要求。紀錄由遊戲行程在房間結束後寫出，不在 tick 路徑。用途只有兩個：以黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報，以及離線重放。不加熱路徑程式碼、不進遙測 schema、不自動處置。每場大小由 M0 量測進成本表（§11）；超預算先縮保留期，不砍紀錄。M3b 放行加一項：從儲存紀錄取一場重放，雜湊與當時一致。

## 10. 伺服器形狀、配對器與房碼

### 10.1 形狀與依賴

```
客戶端 ──WSS 直連萬用字元網域──► 遊戲行程（多房、單執行緒、每 tick 一個迴圈）
客戶端 ──HTTPS/WSS──────────► 配對器／API（單執行緒，不在對局路徑上）
遊戲行程 ── room_ready / player_left / room_ended(end_reason) ──► 配對器 ──► 持久化儲存
```

- 伺服器與客戶端跑同一份模擬程式碼（D34(4)）。伺服器的語言與執行環境、不引入的基礎設施及其例外條件，定義在 docs/engineering/architecture.md，這裡不重寫。模擬套件不依賴傳輸；傳輸介面定義在使用它的一方（§7）。
- 持久化儲存只存 token 與訪客暱稱（D73(1)）、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式由 §11 的成本表比較後選定，定義在 docs/engineering/architecture.md（D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
- 網域（含萬用字元憑證）與雲端帳號由 owner 在 M2 開工前提供，否則 M2 不開（D69(3)）。
- 遊戲行程崩潰：該行程的房作廢（voided_server），無人被罰。配對器崩潰：進行中的比賽照常打完，結果事後補報；新加入暫時失敗。

### 10.2 token 狀態與競態（D13）

見 docs/engineering/matchmaker-and-room-codes.md §10.2。

### 10.3 房碼（D14、D41）

見 docs/engineering/matchmaker-and-room-codes.md §10.3。

### 10.4 join_result

見 docs/engineering/matchmaker-and-room-codes.md §10.4；列舉以契約程式碼為準，docs/qa 只引用該節。

## 11. 容量、成本與區域

- **目標**：1000 同時在線，約 500 間 1v1 房，不縮（D9）。
- **形狀的選法**（D69(1)）：成本表列出能同時過 1000 同時在線與全部放行值的形狀，product-owner 鎖定月成本最低者，不等 owner 回覆。可縮的只有四項：備援數（可到 0；行程掛掉時只有該行程的房作廢、不罰）、每行程房數（受鎖定的整輪 p99 約束）、持久化儲存（自管嵌入式儲存與託管 Postgres 並列比較）、§9 的紀錄保留期。不為省錢降 tick、放寬判定窗口或放行不達標（D9(5)）。傳輸維持 WebSocket；STUN／TURN 只在 §12 處理表第 2 列逼出換傳輸時才進成本表。沒有任何形狀能同時過 1000 與放行值時，才把數字交 owner。
- **起始形狀**：約 5 個遊戲行程、備援 0 或 1、1 台配對器／API、1 份持久化儲存。每行程 `rooms_per_process` 房、整輪迴圈 p99 ≤ `round_p99_ms` 是起始值；每行程房數與備援數在成本表出來時由 product-owner 鎖定（成本與爆炸半徑的取捨）。
- **M0 交出的量測**（D40(1)、D69(3)）：headless bot（第 6 件）在本機與自架機器上對單一行程 100 房跑真實協定，在 N2、N3 的到達分布下，把伺服器回溯重算的 tick 總數算進去，量整輪迴圈（含收發）p50、p99、max 與行程 CPU；頻寬用實測 p50、p95；每場紀錄大小（§9）。成本公式：實例數 × 單價 + 出口流量 × 單價 + 儲存，美元數字在審查時依當時報價填。M0 出口審查的成本表只用 sim 與本機協定數字，標「估算」。
- **TLS 與反向代理路徑**：要有網域與雲端帳號才能量（§10.1），標「M2 前沒被測過」，併入 M2 壓測。
- **壓測與殺行程**：1000 同時在線的 bot 對 bot 壓測列入 M2（房間）、M3a（配對器）、M4（雙打）的出口條件，門檻 M0 量後由 architect 提案、product-owner 鎖定（D9(4)）。M2 另做「殺一個行程」案例：只有該行程的房作廢、無人被罰、其他行程雜湊與計分照常。部署步驟在 docs/engineering/architecture.md 的部署段（§15）。
- **邊界測試**（掛 D1(a)(b)）：λ = R−1、R、R+1 與水位的 off-by-one；單訊息上限與完整快照大小；時間戳落在 tick 邊界 ±1 ms。
- **區域**（D9(3)、D69(2)）：v1 單一區域、不跨區，M2 開工前定並標暫定。候選東京、香港、新加坡以公開量測點排序，有雲端帳號後加雲端探針；記 RTT p50、p90、jitter p95，覆蓋率記 ≤`rtt_match_max_ms` 與 ≤100 ms。這些量測沒有最後一哩，標「暫定、高估」，覆蓋率只寫成上限，不寫進 vision §5.2 當事實。第一份真實 RTT 與 jitter 來自 M2 內測，由伺服器端量測（§3.2）；若顯示合成 N3 低估，走新決定、依 §12 處理，不得靜默改 N3。

## 12. N3 失敗歸因與 M0 出口審查

### 12.1 判定時鐘方案（D2）

預設：客戶端輸入 tick 加有上限的回溯（上限 R，M0 校正）；伺服器另以收包時間檢查時間戳，超出範圍者改以收包 tick 判定。公平性不足時依序試：伺服器收包時間加依 RTT 補償 Perfect 窗口；再不行才縮小 RTT 上限。決定者是 product-owner，在 M0 出口審查決定；決定與理由記入 docs/decisions.md（以新決定名列 D2），docs/product 只放決定後的結論。N2 不達標：延後 M2，不放行。不得降低門檻，也不得悄悄放行。

驗收：N2、N3 下重放同一組腳本，低 RTT 與高 RTT 兩方的 Perfect/Good/Late 判定與 N0 相差不超過 1 tick；時間戳被提前超過上限的輸入被拒絕或降級；球位置單幀修正量與超標幀數符合 client-architecture.md §8 鎖定的值。

### 12.2 N3 的注入與歸因（D35）

- **注入**：N2、N3 的遺失在 TCP 層以停滯事件注入：事件發生時扣住其後所有位元組一段時間，指數退避；另有突發中斷（D35(1)）。數值在 docs/qa 的剖面登記表，剖面檔雜湊釘在那裡，所有 N 跑讀它，雜湊不符即紅；在第一次 N3 跑之前登記並凍結，看到結果後不得調低或調寬，修注入器的 bug 可以，改參數須新決定並名列 D2（D63(1)）。沒有真實樣本，N3 維持「合成、暫定」（D69(2)）。第一次 N3 跑是 α 上的首跑，只記錄，不是 gate 列（D63(2)，見 work-list.md）。
- **兩個變體**：每個 N3 剖面跑兩個變體，其餘參數不動。(a) RTT 變體：遺失與突發設為 0。(b) 突發變體：RTT 固定低值（如 40 ms），套用 D18 原遺失與突發參數。λ_adj > R 的輸入占比與凍結次數在兩個變體各自記錄；它們是歸因用的記錄，不是獨立門檻。

| 列 | 結果 | 歸因 | 處理 |
|---|---|---|---|
| 1 | 只有 (a) 失敗 | RTT | 走 D2 順序：先補償 Perfect 窗口，再縮 RTT 上限；縮到多少依 M0 量測，100 ms 只是候選之一 |
| 2 | (b) 失敗，不論 (a) | 遺失或突發 | 縮 RTT 上限與調 N3 參數都不得作為處理。只有換傳輸，或以新決定在 D16 加遺失／抖動門檻，由 product-owner 在審查時決定 |
| 3 | 只有組合剖面失敗 | 待查 | 降 RTT 後轉綠且 (b) 同時為綠，才算縮上限有效；否則歸第 2 列 |

### 12.3 兩條路的成本表

預期的失敗是 TCP 隊頭阻塞：封包不丟，延遲後一次到齊，λ 因此超過 R，與 RTT 高低無關。本文件不預判結果；architect 在 M0 出口審查前備好兩條路的成本表，不等失敗後才估。目前尚未備齊。

| 路 | 要列的成本 |
|---|---|
| 換傳輸（WebRTC DataChannel 或 WebTransport） | 信令、STUN、可能的 TURN 流量；玩家直連失敗比例（行動熱點、CGNAT）；自動退回 WebSocket 的路徑，同一位玩家不能因傳輸換了而進不了場；D1「各 N 條件 ≥60 次、0 失敗」的重跑 |
| 在 D16 加遺失／抖動門檻 | 被擋掉的配對池比例；對亞洲覆蓋率的影響；區域探測的 jitter p95 與突發事件 |

第一份真實樣本是 M2 內測的伺服器端量測（§11）；若顯示合成 N3 低估，走新決定、依本節處理，不得靜默改 N3（D38、D69(2)）。

## 13. M0 的網路工作與測試

M0 的網路工作切成六件，每件自帶測試、單獨合併。六件是依賴順序，不是單一時間線（D58）：第 1 件的 N1–N3 注入只依賴線格式與傳輸介面，排在 α 之後；第 3 件的伺服器迴圈延遲與停頓注入（§4.3）是這一件的驗收，排在第 4 件之後。票表在 docs/plans/20261208-three-js/，依賴順序的工程理由在 work-list.md。測試全部掛在 D1 出口條件 (a)(b) 與 D3 soak 下，共用同一套注入 harness 與 headless bot，不新增出口條件。新增的 M0 量測須名指屬於 D1 哪一項，並換掉一項或證明沒有額外成本；否則進 M2，並寫明「這一項在 M2 前沒被測過」。

| # | 內容 | 自帶測試 |
|---|---|---|
| 1 | 線格式、傳輸介面、N0–N3 注入傳輸 | 編解碼 round-trip fuzz；schema 擋客戶端結果欄位；介面契約測試；注入參數寫成設定檔（遺失、抖動、突發、不對稱） |
| 2 | RTT 估計器（純函數） | 模擬鏈路上 λ 中位數 = RTT/2 ± 1 tick，含 up/down = 100/20 與反向；單一樣本無法左右 jitter |
| 3 | 多房房間迴圈 | 單調時鐘 tick、輸入環形緩衝、時間戳驗證與降級純函數、水位、g_ex；黃金重播注入遲到、提前、偽造時間戳；§4.3 停頓注入；§11 邊界測試 |
| 4 | 客戶端回溯執行器 | 兩端雜湊相同；§5.3 三案與 D18(5)；§3.4 時鐘案例；§8.1 停滯注入 |
| 5 | 雜湊偵測器與完整快照重同步 | §9 的 NaN 房注入、1 ulp build、假陽性為 0 |
| 6 | 走協定連線的 headless bot（不直呼模擬） | 供 D1(b) 與 soak；敵意模式（§3.5）；100 房協定負載（§11） |

M0 不做配對器、資料庫、多行程；房間迴圈從第 3 件起就是多房，因為房間隔離測試需要。配對器、房碼登記表、簽章票在 M2 前加，佇列在 M3a，雙打槽位邏輯在 M4（D4 的球權欄位從 M0 預留）。

## 14. 設定值表

全部是起始值，M0 量測後校正；「鎖定」欄是誰在何時鎖定。R、G 與其他網路數字進 rules 或協定設定，隨 protocol_version 或 rules_version 升版。

| 名稱 | 起始值 | 鎖定 |
|---|---|---|
| `ring_ticks`（回溯緩衝） | 32 tick | architect |
| `rewind_max` R（回溯上限，水位 = 現在 − R） | 7 tick（D2，與配對 RTT 上限同量級） | product-owner，M0 出口審查 |
| `redundancy_ticks`（上行冗餘） | 8 tick（≥R） | architect |
| `upstream_gap` | 3 tick | architect |
| `axis_zero_gap` | 6 tick | architect |
| `hash_ticks` | 12 tick | architect |
| `max_msg_bytes` | 256 B | architect |
| `catchup_max` | 4 tick／輪 | architect |
| `heartbeat_ms` | 4 ms | architect |
| `g_slack`／`g_ex_cap` | 1 tick／12 tick | architect |
| `loop_stall_ms`（每 100 ms 取樣、超過即 D12(3)） | 200 ms | product-owner，M2 校正 |
| `delta_start`（δ 假設值） | 1 tick | M0 量測取代 |
| `h_start`（客戶端 handler 延遲 h 的假設值） | 0 tick | M0 灰盒在基準機量測取代 |
| `ping_ms`／`ping_fast_ms` | 500 ms／200 ms | architect |
| `est_window`／`est_min_samples` | 32 筆／8 筆 | architect，M0 校正 |
| `ts_floor`／`j_cap` | 3 tick／4 tick | architect，M0 敵意模式後 |
| `rtt_match_max_ms` | 見 vision §5.2，須與 R 一致 | product-owner，M0 出口審查 |
| 品質燈：房主單邊 `quality_rtt_warn_ms`／`quality_rtt_bad_ms` | 60／120 ms | M0 校正 |
| 品質燈：配對層級 `quality_late_warn_ms`／`quality_late_bad_ms` | M0 量 | architect 提案，product-owner 鎖定 |
| `clock_slew_pct`／`clock_err_resync` | 2%／8 tick | architect |
| `ui_lag_lambda`／`ui_down_silence` | R／12 tick | architect 交給 user-advocate 引用 |
| `stall_G`（作廢門檻 G，R ≤ G < `freeze_ticks`） | 10 tick | product-owner，M0 量 N3 後 |
| `freeze_ticks` | 90 tick（1.5 s，D12） | — |
| `resume_countdown_s` | 3 秒（D12，暫定） | product-owner |
| `resync_cap`／`desync_deadline_s` | 3 次／30 秒 | architect |
| `queue_ping_timeout_s` | 10 秒（D13，暫定） | M3a 量測 |
| `room_code_len` | 5（D14） | 見 §10.3 的 6 碼觸發 |
| `registry_report_s` | 5 秒 | architect |
| `ticket_ttl_s` | 30 秒 | architect |
| `rooms_per_process`／`round_p99_ms` | 100 房／8 ms | product-owner，成本表出來時 |

## 15. 觀測、錯誤與安全

**觀測**（伺服器端，內網抓取，診斷端點不對外）：整輪迴圈時間與每房 sim 時間的 p50、p99、max；λ_adj 分布與 λ_adj > R 占比；g、g_ex 分布；輸入降級與拒絕計數（按旗標）；各原因的作廢次數；desync 與重同步次數；房間 fatal 次數；佇列人數 A、B。遙測事件與欄位以契約程式碼為準（位置在 docs/engineering/architecture.md，docs/qa 只引用），伺服器端 end_reason 為準（D17）。

**錯誤分類**：

| 類別 | 對外 |
|---|---|
| 協定違規（schema 不符、超長、含禁止欄位） | 丟棄並計數，超限則關閉連線，不回內部訊息 |
| 版本不符、限速 | join_result 的對應值（§10.4） |
| 玩家造成的終局 | forfeit_*，§8.3 |
| 伺服器或雙方共同造成的終局 | voided_*，不罰 |
| 沒有對應的內部錯誤 | generic 內部錯誤；完整錯誤只進伺服器 log |

**重試與冪等**：加入、建房與快照請求帶 request id，重送不產生第二個結果；token 狀態轉換用條件更新，已完成的結果不被重試覆寫；resync_ack 重送無副作用。

**安全責任**：身分只取自伺服器驗證過的瀏覽器 token 或簽章票，不採信 payload 裡的 id；v1 沒有帳號與找回碼（D73(1)）。token 與票的格式、效期、輪替與撤銷見 docs/engineering/architecture.md 的認證段（待寫，§16）。進入點驗結構，房間與配對層驗業務規則。暱稱變更由配對器／API 處理並在伺服器端過濾：先正規化全形、半形與符號，再比對進版控的中英文詞表（含常見諧音）；命中即拒絕這次變更並保留原暱稱（D73(2)）。v1 沒有檢舉、封 token 與人工處置；詞表擋不到的暱稱與惡意行為是已知風險（D73(3)(4)）。簽章金鑰與其他機密來自環境變數或金鑰檔，不硬編碼；排位的反作弊邊界由 vision §5.3 的已知風險聲明承擔。

**運維影響**：新的環境變數（簽章金鑰、行程與配對器位址等）、外部依賴與 migration 在實作時同步 docs/engineering/architecture.md 的環境變數表與部署設定。部署步驟（先停收新房，等在打的房打完）寫進 docs/engineering/architecture.md 的部署段，與實作同一個 PR；本文件不另定義。

**內測讀數與陌生人入口 flag**（D52(4)、D76）：內測期間由排程執行的 agent 每日讀收集端上 docs/qa 定義的六個數字，日報與收集端放在一起，只寫「記錄」或「關閉」。陌生人入口的 flag（M3a、M3b、雙打自動配對）由配對器讀取；agent 的憑證只能關閉，不能開啟。自動關閉閾值鎖定前，唯一的關閉規則是 voided_server 或 voided_desync 出現任一筆就關閉全部這些 flag，日報附該場 match_id，以 §9 的紀錄重現；其餘數字只記錄並標出異常。開啟只由關卡通過加 product-owner 的決定。排程工作與 agent 憑證是新的運維依賴，同步方式同上。

## 16. 外部依賴、假設與待確認

**外部依賴與假設**：

- 網域（含萬用字元憑證）與雲端帳號：owner 在 M2 開工前提供，否則 M2 不開；在那之前 TLS 與反向代理路徑沒被測過，雲端探針不跑（D69(3)）。
- 遙測與 §9 的每場紀錄只存自家伺服器，只含 token 與對局事件，不接第三方（owner 已同意遙測，W5；保留期 D75(4)）。

**待量測與待鎖定**（M0 前不預先編造）：

| 項目 | 提案與鎖定 |
|---|---|
| R、G、δ 的 p50 與 p99、`rooms_per_process` | architect 量測並提案，product-owner 鎖定（M0 出口審查） |
| h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量；基準機與「未測」的判定見 client-architecture.md §11 |
| 球位置單幀修正量上限與超標幀數 | client-architecture.md §8 的鎖定順序 |
| 預測與判定不一致的閾值（D20） | architect 提案，product-owner 鎖定 |
| 最大時間戳優勢（§3.5） | M0 敵意模式量到後填入本文件 |
| 伺服器 sim 預算、壓測門檻、每場重同步閾值 | architect 提案，product-owner 鎖定 |
| `void_cap_per_slot`、開賽前載入逾時、房間閒置關閉時間、分頁在背景時的等待上限 | architect 提案，product-owner 鎖定；player-flow 的對應文案在那之前只用佔位 |
| 每 IP 新建 token 的上限 | product-owner，M3b 前 |
| 陌生人入口 flag 的自動關閉閾值（按 end_reason 拆） | product-owner，內測第一週量到基線後鎖定（D76(3)） |
| 區域（暫定）與覆蓋率上限 | product-owner，M2 前（§11） |
| 成本表的形狀、儲存形式、備援數與保留期 | architect 列出，product-owner 鎖定月成本最低者（§11） |
| 兩條路的成本表 | architect，M0 出口審查前（§12.3） |
| AI 練習局中收到 offer 的時間點，與 `ticket_ttl_s` 的關係 | M3a 量略過率與票逾時比例 |
| 評分演算法與持久化資料模型 | architect，另文，M3a 前 |
| 身分 token 與簽章票的格式、效期、金鑰輪替、撤銷（認證段） | architect 寫進 docs/engineering/architecture.md，M2 前，與配對器同批 |
