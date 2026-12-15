# Plan 20261208-three-js: minutes

> The record of the council's meeting, written by awkit from what the roles answered. Nobody edits it; what holds now is in the documents and in `docs/decisions.md`.

- Date: 2026-12-15
- At the table: product-owner (decides), user-advocate, architect (plans), skeptic
- Status: finished. 12 tickets proposed in `docs/plans/20261208-three-js/tickets.yaml`; none is on GitHub until `awkit plan approve 20261208-three-js`.

## Brief

做一個網球競技遊戲，我要的是真的可以連線對打的網球競技(不是同屏螢幕那種)，要符合物理運動，人物動作等要正常，在 three.js 上運行，前端技術不限。重點要好玩、有趣，具有商業品質。

## Agenda

Set by the moderator, in `docs/plans/20261208-three-js/agenda.yaml`.

| # | Topic | Lead | Speakers | Ends in | |
|---|---|---|---|---|---|
| 1 | [產品範圍與目標玩家](topics/01-scope-and-audience.md) | product-owner | user-advocate, architect, skeptic | `docs/product/vision-and-scope.md` | held |
| 2 | [玩家從開啟到打完一場的流程](topics/02-player-flow.md) | user-advocate | product-owner, architect, skeptic | `docs/ux/player-flow.md` | held |
| 3 | [操作方式、擊球手感與角色動作](topics/03-controls-and-feel.md) | user-advocate | architect, product-owner, skeptic | `docs/ux/controls-and-game-feel.md` | held |
| 4 | [物理參數與比賽規則的數值](topics/04-physics-and-rules-numbers.md) | architect | user-advocate, product-owner, skeptic | `docs/engineering/physics-and-rules-spec.md` | held |
| 5 | [連線架構與延遲預算](topics/05-netcode-architecture.md) | architect | user-advocate, product-owner, skeptic | `docs/engineering/netcode-architecture.md` | held |
| 6 | [前端技術選型、渲染與角色動畫製作](topics/06-client-stack-and-assets.md) | architect | product-owner, skeptic | `docs/engineering/client-architecture.md` | held |
| 7 | [測試策略與失敗情境](topics/07-testing-and-failure-modes.md) | skeptic | user-advocate, architect, product-owner | `docs/qa/test-strategy.md`, `docs/qa/failure-scenarios.md` | held |
| 8 | [工作清單與施工順序](topics/08-work-list-and-order.md) | architect | product-owner, skeptic | `docs/engineering/work-list.md` | held |

## What the owner was asked

The questions of the agenda, put to the owner of the project before the first topic.

- 目標平台是什麼？只做桌機瀏覽器（鍵盤／滑鼠／手把），還是第一版就要支援手機觸控？
  - 只做桌機瀏覽器，操作用鍵盤
- 第一版的對戰模式是什麼？只做 1 對 1 單打線上對戰，還是也要雙打、對 AI、排名賽或錦標賽？
  - 雙打、對 AI、排名賽也要
- 怎麼找到對手？用房間碼邀請朋友就夠，還是需要自動配對陌生人（這會牽涉帳號、等級與反作弊）？
  - 房間碼邀請和自動配對陌生人都要
- 擬真與爽快感偏向哪一邊？偏街機（容易上手、節奏快）還是偏模擬（真實網球的旋轉、體力與場地差異）？
  - 兩者取平衡
- 角色與動作素材從哪來？已有現成模型與動作可用，還是需要採購或自製？大約有多少預算與人力？
  - 你要自制，我 meshy 有額度，你也可以用 meshy 產模型，然後用 kimodo 綁動作
- 預期同時線上人數與主要玩家地區是多少？伺服器每月預算上限大約多少？
  - (left open: the council assumes)
- 「商業品質」是否包含帳號系統、付費或內購、數據統計？預計的上線時程與團隊規模為何？
  - 主要是要好玩，品質要到位。

## What the owner said while the meeting went on

Each holds like the brief from the step it was taken in at. Before it, product-owner read every decision of the plan again against it, and the owners read again in full the documents that rest on what changed.

### W1 (taken in at: topic player-flow user-advocate proposes)

> **W1**: 你不用管 meshy 方案是哪一種阿， kimodo 是可以商用的。
>

W1 直接回答 A2：Meshy 方案種類不必再問，Kimodo 產出可商用，以 owner 所述為準。既有決定沒有被取代或撤回。只有 D1 的素材管線 go/no-go 若含授權查核項，會與 W1 衝突，所以補一條決定把該部分拿掉，其餘 D1 內容不變。
- D8 is added: D1 的素材管線 go/no-go（第一週、與 M0 並行）中屬於授權的部分移除：不查 Meshy 方案種類，不為兩者留存條款原文與擷取日期，也不再有「授權不明即 no-go」這一條。Kimodo 產出可商用，依據是 owner 的 W1。go/no-go 其餘通過條件（包含 skeptic 五項中與授權無關者）照 D1 不變。會議上任何角色都不再向 owner 追問 Meshy 方案。A2 的換素材分支（改用授權明確的現成模型與動作庫）不啟動。
- A2 is answered: owner 在 W1 回答：Meshy 方案是哪一種不用管，Kimodo 可以商用。Meshy 方案種類不再追問，也不再當作查核項。Kimodo 的商用許可以 owner 所述為準，不另留存條款原文。A2 的「若不成立」分支不啟動，4 個角色共用骨架與動作集、40 MB 預算與 M1 工期都維持原案。

Read again:
- `docs/product/vision-and-scope.md` (product-owner)

### W2 (taken in at: topic player-flow product-owner speaks)

> **W2**: 玩家主要都在亞洲，同上1000
>

W1 已由 D8 完整吸收，不用動。W2 回答了 A1 的地區與同時在線人數（亞洲、1000），沒有推翻任何既有決定，但同時在線是 A1 假設的 100 間房的數倍，觸發 A1 的「遠高於 100 間」條款，所以新增一項伺服器規劃決定，並要求 vision-and-scope 重讀。
- D9 is added: (1) 容量目標為同時在線 1000 位玩家（約 500 間 1v1 房間；雙打每間 4 人），取代 A1 的 100 間壓測假設。(2) M2 開工前，architect 交出伺服器形狀與月成本估算：以 A1 已預告的拆分為起點（配對器移出遊戲行程、房間分散到多個行程），不再以「一個小型遊戲伺服器行程加一個小型資料庫」為前提。估算若超出 A1 的預算假設，product-owner 把數字與可縮的選項交給 owner 決定；在 owner 回覆前不縮 1000 的目標。(3) 區域：v1 仍是單一區域，不做跨區對戰，增設第二區域不在 v1 範圍，除非 owner 另行決定。區域以實測選定：從東亞與東南亞的主要玩家所在地各取樣點，量到候選區域的 RTT，並把「RTT 在 120 ms 內的比例」記入 docs/product，由 product-owner 在 M2 前確認。D5 的上限與排除處理照舊，不因此改動。(4) 壓測：bot 對 bot 在 1000 同時在線下跑，分別列入 M2（房間）、M3a（配對器）、M4（雙打每間 4 人）的出口條件。指標格式依 D3，至少包含伺服器 tick 逾時比例，以及負載下 D2 的判定一致性不劣化。門檻數值由 architect 在 M0 量測後提案、product-owner 鎖定，不事先編造。(5) 不以降低 tick 率、放寬判定窗口或放行不達標來換容量。容量不足時先加資源或延後 M2／M3a，不砍手感與連線品質。
- A1 is answered: 部分回答。地區：玩家主要在亞洲，比 A1 假設的「東亞繁體中文」寬。語言沒有被回答，仍暫以繁體中文為前提。同時在線：1000，我讀作 1000 位玩家同時在線（約 500 間 1v1 房間），是 100 間假設的 5 倍。若 1000 指房間數，方向相同、規模更大。這觸發 A1 的「遠高於 100 間」條款：配對器移出遊戲行程、房間分散到多個行程、M2 前重估伺服器形狀與成本（見新增決定）。伺服器每月預算上限沒有被回答，維持假設，但「一個小型行程加一個小型資料庫」的形狀不再成立，只能當估算成本的比較基準。「單一區域、不做跨區對戰」維持，區域改由實測選定。

Read again:
- `docs/product/vision-and-scope.md` (product-owner)

### W3, W4, W5, W6, W7, W8, W9, W10, W11, W12, W13, W14, W15, W16, W17, W18, W19 (taken in at: after the work list)

> **W3**, to "檢舉與暱稱過濾由誰處理、多久處理一次、處置到什麼程度？": 什麼意思是誰處理? 我看不懂，描述清楚
>
> **W4**, to "團隊規模、上線時程與預算是多少？": 團隊規模? 全部都是 Agent 來實作阿，美術資源就是操作 codex 產阿，有啥問題嗎? 今天就要有可玩版本，但不是要你做 prototype 而已，品質要有80%。
>
> **W5**, to "owner 是否接受遊戲收集匿名對局遙測（瀏覽器 token、對局事件、離開時間點），作為內部放行指標？": 接受阿
>
> **W6**, to "v1 玩家可見文案要支援哪些語言？玩家主要在亞洲，但 brief 與 owner 都沒有指定。": 看地區，預設繁體中文，非中文地區顯示英文
>
> **W7**, to "Q4 的「兩者取平衡」是否包含雙發失誤、體力條、多種場地等真實網球規則與場地差異？": 是，你設計清楚
>
> **W8**, to "M1 與 M2 的 12 人試玩（含至少 2 位筆電或薄膜鍵盤使用者）與觀察員由誰提供？": 什麼觀察員? 看不懂
>
> **W9**, to "W2「玩家主要都在亞洲，同上1000」中的 1000 指什麼？（會議上沒有人能判讀）": 同上1000人啊 ，CCU1000，不然呢?
>
> **W10**, to "owner 是否接受簡化計分（先贏 4 局、每局 4 分、3–3 一分決勝、無搶七、不換邊），而不是正式網球的盤與平分制？": 由你設計就行
>
> **W11**, to "M0 的灰盒試打 ≥5 人由誰提供？": 什麼意思? 看不懂，可以設計 AI bot 不是嗎?
>
> **W12**, to "owner 的伺服器月預算上限是多少？（含 M0 審查若選換 WebRTC 時多出來的 STUN／TURN 流量）": 以最節省的方式為主
>
> **W13**, to "owner 能否依 A8 招募亞洲玩家，並轉發 echo 端點連結讓他們用自己的瀏覽器各量 60 秒？招募地與人數分布為何？": 這是什麼?
>
> **W14**, to "owner 是否提供網域（含萬用字元憑證）與雲端帳號，供部署與 M0 出口審查的協定負載量測使用？": 為提供網域，不過這可以之後再說
>
> **W15**, to "團隊有沒有一台真實的 Intel Iris Xe 筆電可作基準機？由誰、何時取得？": 我們現在不就是 laptop 嗎? 你這問題是什麼
>
> **W16**, to "Kimodo 的輸出格式與骨架，能不能直接套到 Meshy 產出的骨架上？需不需要 owner 先給樣本？": 你不會自己調研清楚嗎?
>
> **W17**, to "owner 是否接受只支援 Chrome、Edge、Firefox 最新版，Safari（含 Mac 桌機）不在 v1 範圍，Edge 與 Firefox 不承諾幀率？": 是
>
> **W18**, to "owner 說的「30 fps 就可以」是指畫面更新率的放行下限，還是整體（含模擬頻率與輸入響應）都可以降到 30 的水準？": 那就已60為主，如果60效果比較好的話
>
> **W19**: 後面幾個我未回答的問題不卡工作吧? 可以先實作吧?
>

owner 的回覆把三件事改了：W7 要求第二發與雙發失誤、體力、多種場地進 v1，W6 要求繁中加英文兩種語言，W4 與 W19 要求今天就有可玩版本且全員為 Agent。W8、W11、W12、W13、W14 讓「人工灰盒試打、觀察員、招募玩家量區域、網域、預算上限」這些前提都不存在，改走各假設的備案。其餘回覆（W3、W5、W9、W10、W15、W16、W17、W18）只回答了假設，不改任何決定。
- D65 is added: W7 說「是」，設計由本桌定，owner 不必再回答。v1 加入三件事，仍不含換邊、搶七、平分制、let（D26）。Q4 的平衡落點不變：球的飛行與規則求真，擊球決策走街機（D26(1)）。(1) 第二發：發球失誤＝第一次落地不在對角發球區（壓線算界內），或發球碰網（無 let）。第一發失誤由同一發球者重新拋球發第二發，serve_attempt=2，雙發失誤判接球方得分。architect 在 point_end_reason 補「發球失誤」與「雙發失誤」。發球期間的界外與下網由發球規則判，不走 D26(3) 的一般得失分四條。上旋發球（含 D22 的自動發球）任一等級都不產生發球失誤，由發射器全掃描證明，併入 D30(1) 的掃描。雙發失誤的風險只落在平擊、切削與邊角落點的晚按，首場只教上旋的新手不會因此連續失分。第二發的球速上限與散布是 rules 表固定起始值，由 architect 定。D22 其餘（最高點後第 8 tick 自動發球、只讀水平軸、拋球後不警告）不變。D29(3) 的「不加新規則」清單拿掉第二發，網前禁區、截擊懲罰、let 仍不得當作平衡手段。(2) 體力：每位球員一個體力值，由模擬持有，進狀態雜湊與完整快照，不用 PRNG。消耗來源只有高速移動、撲球、揮拍；每分重置段與每局之間恢復，低速時緩慢恢復。效果只有一個：體力低時最高速度與反向加速度的倍率下降，下限由 architect 定，不得讓角色停住。體力不碰接觸 tick、判定窗口與球速，因為這三者綁定 D2。雙方可見的小條由 user-advocate 設計，沒有新按鍵（D10 首場仍只教一個擊球鍵）。數字全是固定起始值，不進 M1 旋鈕（D25(2) 的 8 項上限不變）。M1 本機日誌記「體力降到下限的次數」，不當放行條件。若首場新手大量耗盡，由 product-owner 另開新決定。D19(4) 的「取代體力條」刪除，揮拍期間 ×0.6 仍是旋鈕。可達性 CI（D30(3)）以滿體力為門檻，體力下限只量測。(3) 場地：硬地（預設）、紅土、草地，只差兩處：地面反彈參數（e_n、μ 的分場地表，調校值；ITF 回彈事實只用於硬地基準）與貼圖配色。場地尺寸、網高、判定線不變。court_surface 進 rules、狀態雜湊與房間參數，欄位由 architect 定。房碼局由房主選場地，對 AI 由玩家選；休閒自動配對與排位固定硬地，隱藏評分不分場地。M0 的放行測試全以硬地跑。紅土與草地各自要過同一組結構測試（發射器全掃描含 Late 上旋、活性、位元鏡像、可達性，各有自己的黃金重播檔進版控）才可在 M1 組建啟用，沒過的場地不開、不降標，也不影響其他場地（D61）。場地共用同一個網格，只換 KTX2 貼圖，不增加 draw call，放在 D48(5)(6) 的場景預算內。放不進時先砍草地、再砍紅土。(4) 測試：D31 活性掃描加雙發失誤路徑（第二發在 N_stuck tick 內恰有一個 point_end_reason），位元鏡像與狀態雜湊含體力與 court_surface。併入 D1(a)(b)，不新增 M0 出口條件。bot 錦標賽在新規則下重跑，場長目標仍是 vision §2 的 5–8 分鐘，處理照 D27(5)。體力與第二發在 M0 凍結 rules_version 前進 sim，不砍，因為砍規則要重生所有重播。
- D66 is added: (1) 語言只有 zh-Hant 與 en。判讀只看瀏覽器語言清單（navigator.languages）：清單裡出現任何中文（zh 開頭，含 zh-TW、zh-HK、zh-CN）或取不到語言，顯示繁體中文；清單裡沒有任何中文，顯示英文。「地區」不用 IP 定位，因為多收一份個資、VPN 會判錯。不做簡體中文、日文、韓文；中國大陸的中文使用者看到繁體。(2) v1 沒有遊戲內語言開關，Esc 選單上限不動（D25(3)）。只有網址參數 ?lang=zh-Hant 或 ?lang=en 可覆蓋，房碼連結不帶語言。判錯的玩家（例如瀏覽器是英文介面的台灣玩家）要自己改網址或瀏覽器語言，這是接受的代價。M1 若有判錯回報，另提新決定。(3) 訊息資源表每個語言一份，T 編號一一對應，缺任一語言就是 L0 紅。D56 的四項 L0 檢查（極值展開、設定值不寫死、T 編號雙向引用、房碼整理純函式）對兩個語言各跑一次。繁中維持 ≤30 字；英文上限由 user-advocate 在 docs/ux 定，起始值 60 字元，architect 以畫面版面驗證不破版。(4) D50(4) 的資源表例外適用於兩個語言各自的表，diff 只含訊息資源表且兩語言的 T 編號清單一致才可進。(5) 輸入法的人工案例（注音、倉頡、日文，D15、D50(3)）與顯示語言無關，不為英文加案例。(6) D40(4) 的區域權重不再含「繁中可及性」。英文文案沒有母語者審稿，gate 報告寫「英文文案未經母語審稿」，不寫成已驗證。
- D67 is added: (1) 實作者全為 Agent（W4）。素材由 agent 操作 Meshy 與 Kimodo 產出（Q5），一律走 D45 腳本管線，人工步驟為 0。這與 A4 相容，不改任何里程碑的內容。(2) A4 的「沒有日曆日期」只改這一處：owner 要今天有可玩版本。今天交的是「可玩預覽」：單打對 AI（Easy、Normal）、本機迴路連同一個 sim（D48(4)）、硬地、角色用第一週 go/no-go 已過的素材，沒過就用灰盒膠囊。沒有線上、配對、排位、雙打。預覽不是任何關卡的通過，gate 報告照 D56 分兩行，並列出「未含」。D57(2) 的「M0 期間不把進度報成可玩」改為：預覽可報成可玩，但標明預覽。除此之外仍不排日期，不把票數換算成工期。預覽範圍已是最小，做不到的部分寫「未含」，不用假畫面代替。W7 的第二發、體力、場地若今天還沒合併，也寫進「未含」，仍是 v1 範圍。(3) 「品質 80%」不是可驗收的數字，不寫進任何放行條件。讀法：預覽是真的（真 sim、真物理、真計分、真輸入），不用示意動畫代替。品質以已定的放行列為準（D2、D3、D42、D47），今天沒量到的列寫「未測」，不寫達標，也不為了今天降任何門檻。(4) M1 開工條件改為 D1(a) 共用 sim 與 (c) 三份介面契約已合併，不必等 M0 全部出口。M1 的放行仍須 M0 出口先通過，各關各自驗收照 D1。M0 出口凍結 rules_version 與 S_ball 之前做的片段與 M1 組建，凍結後重驗：片段接觸幀驗收（D21、D28）以凍結值為準，不過就由管線重生。(5) W19：未答的問題不擋工，各 A 項依預設開工。之後會擋的 owner 側項目只有三個：M2 開工前的網域與雲端帳號、M1 與 M2 的 12 人試玩（A8、A20，沒有人就是「未測」，該模式不開）、陌生人入口前的讀數者（A19）。ARM64 runner（A22）預設取得得到，取不到時 G0 記「未測」、sim 算術不開，照 D59，不以放行代替。
- D68 is added: (1) D27(4) 第二步不再有「≥5 人團隊內部灰盒試打」。S_ball 起始值改為在容許區間內由 bot 錦標賽掃描：選使新手 bot 對 Easy 的每分擊球數落在 5–8 估算帶、且 Normal AI 平均每分合法擊球 ≥5 的值，多個值都符合時取區間中點。標「暫定，待 M1 新手試玩」，M0 出口仍照 D27(4) 凍結，仍不是出口條件。(2) 反應延遲 R（D30(3)、D61(2)）沒有人類可量。R 取設計值：architect 與 skeptic 提案並寫推導，方向取偏慢（寧慢勿快），product-owner 鎖定，標「調校值、非人類量測」。R 鎖定後可達性照 D61(2) 在 S_ball 區間兩端各跑一次。M1 第一輪日誌若有人類反應資料，以新決定重鎖並重跑。D61(2)「灰盒量到實際反應」的措辭作廢。(3) 文件裡不再有「觀察員」這個角色（W8，owner 沒有這個人）。D24、D25(4)、D33 中「由觀察員當場取走日誌、觀察員記到」改為：試玩組建（不是玩家版）每場結束自動把本機日誌上傳到 M1 起就有的收集端（D17(3)），開場一句話說明會上傳；上傳失敗時才提供匯出按鈕。日誌欄位、「不進遙測 schema、不當放行條件」（D25(4)）不變，走獨立通道。缺日誌的人仍記「缺」。skeptic 把取回程序改寫成上傳成功率的量測。(4) 沒有觀察員就沒有「完美沒有感覺」這類現場觀察，D24 的該條路徑刪除。主觀手感只剩有人試玩時的口頭回饋與 D20、D36 的計數，沒有人在場時手感結論一律標暫定。(5) M1、M2 的 12 人由誰提供仍照 A8、A20：沒有人就是「未測」，該模式不開。本案只拿掉觀察員與人工灰盒。
- D69 is added: (1) 成本（W12）：owner 沒給上限，只說以最節省為主。architect 的成本表列出能同時滿足 1000 同時在線與全部放行值的形狀，product-owner 鎖定月成本最低者，不等 owner 回覆。可縮的只有：備援數（可到 0，行程掛掉時只有該行程的房作廢、不罰，D32、D40(2)）、每行程房數（受鎖定的整輪 p99 約束）、託管資料庫改自管嵌入式儲存（A12 的託管 Postgres 變成比較項）、縮短 D55 的保留期。不得為了省錢降 tick、放寬判定窗口、放行不達標（D9(5)）。傳輸維持 WebSocket，STUN／TURN 只在 D35 處理表第 2 列逼出換傳輸時才進成本表。D40(5)「超出預算假設時交 owner」只保留一種情況：沒有任何形狀能同時過 1000 與放行值時才交 owner。(2) 區域（W13）：owner 不招募、也不轉發 echo 連結。D40(4) 的 owner 招募樣本取消。東京、香港、新加坡三個候選靠雲端探針與公開量測點排序，標「暫定、高估」。≤120 與 ≤100 ms 的覆蓋率只寫成上限，不寫進 vision §5.2 當事實。N3 維持「合成、暫定」（D35(1)）。第一份真實 RTT 與 jitter 來自 M2 內測由伺服器端量測（D37(1)，W5 已同意遙測），若顯示 N3 低估，走新決定、依 D2 順序處理，不得靜默改 N3。M2 開工前仍須定區域，標暫定（D9(3)）。(3) 網域與雲端帳號（W14）：目前未提供，owner 說之後再說。M0 用本機與自架機器跑協定負載，TLS 與反向代理量測標「M2 前沒被測過」併入 M2 壓測（D57(5) 已預告為最先延後項），成本表只用 sim 與本機協定數字並標估算。M2 開工前必須有網域（含萬用字元憑證）與雲端帳號，owner 要在那之前提供，否則 M2 不開。(4) 1000 同時在線（W9）不縮，D9(1)(4) 不變。
- A3 is answered: owner 沒有指名處理者，且實作者全為 Agent（W4），所以走 A3 的備案：v1 不放檢舉鈕，只保留暱稱過濾與管理端手動封 token 的名單，由 owner 需要時手動維護，不承諾處理時程。D7 的條件（有指名處理者才放鈕）不成立，D7 不用改。白話說明：「誰處理」是指玩家按下檢舉後，誰會去看這則檢舉、多久看一次、決定要不要封鎖那位玩家；沒人看，就不放這個按鈕。docs/ux 與 vision 的檢舉入口要拿掉。
- A4 is answered: 團隊是全部 Agent，美術由 agent 操作 Meshy 與 Kimodo 產出，沒有人力編制問題。owner 要今天就有可玩版本，且品質要有 80%。這是 A4 唯一的日期，處理見「今天交可玩預覽」那一項：不降門檻，今天沒量到的寫未測。其餘仍不排日期。
- A5 is answered: 接受（W5）。遙測只存在自家伺服器，只含 token 與對局事件，不接第三方分析服務。
- A6 is answered: 不是只有繁中：預設繁體中文，非中文地區顯示英文（W6）。處理見語言那一項：依瀏覽器語言清單判讀，繁中與英文各一份資源表。
- A7 is answered: 包含（W7）：雙發失誤、體力、多種場地都要，設計由本桌定。處理見第二發、體力、三種場地那一項。A7 的「若假設錯了」條件成立，要重估場長與 M0 規則核心。程式還沒寫，沒有黃金重播需要重生。
- A9 is answered: 1000 是同時在線玩家數（CCU 1000，W9），與 D9 的讀法相同，不用改。
- A10 is answered: owner 交給本桌設計（W10），簡化計分（先贏 4 局、每局 4 分、3–3 一分決勝、無搶七、不換邊）採用，D26(4) 不變。W7 加入第二發與體力後，場長要重量，目標仍是 5–8 分鐘。
- A11 is answered: owner 說可以設計 AI bot（W11），不需要人工灰盒，A11 的備案成立：S_ball 起始值只用 bot 校準，標暫定，待 M1 第一輪人類試玩。連帶的 R 來源也改，見「沒有人工灰盒試打與觀察員」那一項。
- A12 is answered: 沒有金額上限，方向是以最節省為主（W12）。product-owner 直接鎖定月成本最低且過 1000 同時在線與全部放行值的形狀，不等 owner 回覆；不為省錢降 tick 或放寬判定。
- A13 is answered: owner 不知道這是什麼（W13），也沒有人可招（W4），A13 的備案成立：不做招募樣本，區域用雲端探針排候選並標暫定、高估，覆蓋率只寫成上限，N3 維持「合成、暫定」。真實 RTT 資料等 M2 內測由伺服器端量測。
- A14 is answered: 目前未提供網域，owner 說之後再說（W14）。A14 的備案成立：M0 用本機與自架機器跑協定負載，TLS 與反向代理量測標「M2 前沒被測過」。M2 開工前 owner 必須提供網域與雲端帳號，否則 M2 不開。
- A15 is answered: owner 的意思是目前使用的機器就是 laptop，不另外提供（W15）。基準機以這台為準，由 agent 在 M0 灰盒量測前讀取 GPU 型號與螢幕更新率，記入 docs/product。D3 與 D42(3) 的基準仍是 Intel Iris Xe：若型號不符，就列「未測」，不以其他顯卡代替，M1 流暢度列照 D42(3) 不通過，直到有符合的機器。
- A16 is answered: owner 要團隊自己調研（W16），不給樣本。第一週 go/no-go 由 agent 用 Meshy 額度與 Kimodo 自行產出 3 段揮拍，並判定骨架相容性，不再向 owner 要樣本。
- A17 is answered: 接受（W17）：只支援 Chrome、Edge、Firefox 最新版，Safari 不在 v1 範圍，Edge 與 Firefox 不承諾幀率。
- A18 is answered: owner 說以 60 為主（W18）：30 fps 只是畫面更新率的放行下限，60 fps 是目標，畫面不封頂。模擬 60 Hz、D2 與 D18 與 D34 的 tick 數、揮拍響應都不因 30 fps 放寬。D42 與 D44 照舊，不用改。

Read again:
- `docs/product/vision-and-scope.md` (product-owner)
- `docs/ux/controls-and-game-feel.md` (user-advocate)
- `docs/ux/player-flow.md` (user-advocate)
- `docs/engineering/client-architecture.md` (architect): 25 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  - **A15 基準機**：沒有時，M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建；M1 的流暢度與首載沒有實測值，M1 不通過。
  - **A16 與 A2**：Kimodo 輸出與 Meshy 骨架的相容性由第一週 go/no-go 判定。不過走 A2，§9 的預算與 M1 工期重估。
  - **A17**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除。
  - **A18**：30 fps 只指畫面。若 owner 的意思包含模擬或響應，D1(a)、D2、D18、D34 的 tick 數要整批重算，不在本文件內悄悄進行。
  - **A6**：v1 只有繁體中文。
  ```

  Now:

  ```
  - **A15 基準機**：目前使用的筆電就是基準機。型號不是 Intel Iris Xe 時，M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建；M1 的流暢度與首載沒有實測值，M1 不通過。
  - **A16 與 A2**：Kimodo 輸出與 Meshy 骨架的相容性由 agent 在第一週 go/no-go 自行產出並判定。不過走 A2，§9 的預算與 M1 工期重估。
  - **A17**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除。
  - **語言判讀**：瀏覽器是英文介面的中文玩家會看到英文，要自己改網址或瀏覽器語言；英文文案沒有母語審稿（D66）。
  ```

  2. Was:

  ```
  - **30 fps 的響應與停頓**：接觸前可見的前揮幀數與停頓步階都受影響，處理靠 §10 的條件式引拍姿勢與日誌。「完美沒有感覺」留 v1.1（D24）。
  ```

  Now:

  ```
  - **30 fps 的響應與停頓**：接觸前可見的前揮幀數與停頓步階都受影響，處理靠 §10 的條件式引拍姿勢與日誌。主觀手感只剩有人試玩時的口頭回饋與 D20、D36 的計數，沒有人時手感結論標暫定（D68(4)）。
  ```

  3. Was:

  ```
  - **預算**：40 MB 與 draw call 預算若 M1 實測放不下，回議改數字或砍面。
  ```

  Now:

  ```
  - **預算**：40 MB 與 draw call 預算若 M1 實測放不下，回議改數字或砍面；場地先砍草地、再砍紅土（§7）。
  ```

  4. Was:

  ```
  | 遙測收集端（§13） | M1 起存在的自家伺服器端服務（A5，不接第三方）。客戶端只送出，不等回應；收集端不可用時的客戶端行為見下 | 部署設定的服務定義；architecture.md 的部署段 |
  ```

  Now:

  ```
  | 遙測收集端（§13） | M1 起存在的自家伺服器端服務（A5，不接第三方）。客戶端只送出，不等回應；收集端不可用時的客戶端行為見下 | 部署設定的服務定義；architecture.md 的部署段 |
  | 試玩日誌上傳（§13） | 收集端上與遙測分開的通道，只有試玩組建會呼叫；失敗時客戶端提供匯出，不影響對局 | 部署設定的服務定義；architecture.md 的環境變數表 |
  ```

  5. Was:

  ```
  **Last Verified**: 2026-12-09，與 docs/decisions.md 的 D1–D48、A2–A18 逐條對照，並對照 docs/product/vision-and-scope.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的現況文字；尚無實作，沒有任何內容對照過程式碼或實測數據；netcode-architecture.md 與 docs/qa 的文件本身未在這次逐條對照；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§4 的套件分層與依賴鐵律已移出，定義處是 docs/engineering/architecture.md，該文件本身未在這次對照；§12.1 與 §17 為新增，同樣沒有對照過程式碼或實測
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§4 的套件分層與依賴鐵律的定義處是 docs/engineering/architecture.md，該文件本身未在這次對照
  ```

  6. Was:

  ```
  | 選單與房碼欄 | DOM 覆蓋層，由單一 ui_state 表與繁中訊息資源表（A6）驅動 |
  | 瀏覽器 | Chrome、Edge、Firefox 最新版。Safari 不在範圍（A17） |
  ```

  Now:

  ```
  | 選單與房碼欄 | DOM 覆蓋層，由單一 ui_state 表與訊息資源表（zh-Hant 與 en 各一份，D66）驅動 |
  | 瀏覽器 | Chrome、Edge、Firefox 最新版。Safari 不在範圍（D48(1)） |
  ```

  7. Was:

  ```
  - **幀率獨立**：sim、輸入時間戳、判定、音效排程不依賴幀率。30 fps 只放寬畫面（A18），D2、D18、D34 的任何 tick 數都不因它改動（D42）。
  ```

  Now:

  ```
  - **幀率獨立**：sim、輸入時間戳、判定、音效排程不依賴幀率。30 fps 只放寬畫面，60 fps 是目標，D2、D18、D34 的任何 tick 數都不因它改動（D42）。
  ```

  8. Was:

  ```
  - **預編**：載入畫面以 `renderer.compile` 加離屏預渲每個材質與特效變體，貼圖也在此上傳。對局中不上傳貼圖。進對局後新增 shader program 數為 0，列為自動測試（§14）。
  ```

  Now:

  ```
  - **預編**：載入畫面以 `renderer.compile` 加離屏預渲每個材質與特效變體，貼圖也在此上傳。對局中不上傳貼圖。進對局後新增 shader program 數為 0，列為自動測試（§14）。
  - **場地**：hard、clay、grass 共用同一個場地網格，只換 KTX2 貼圖與配色，不增加 draw call，放在上表與 §9 的預算內；所選場地的貼圖在載入畫面上傳。放不進時先砍草地、再砍紅土。只有結構測試已過的場地才在組建啟用（D65(3)）。
  ```

  9. Was:

  ```
  本節在第一週 go/no-go 通過前都是計畫，不是事實。授權不在管線內查核（D8）。go/no-go 不過走 A2，這裡的預算與流程要重估。
  ```

  Now:

  ```
  本節在第一週 go/no-go 通過前都是計畫，不是事實。授權不在管線內查核（D8）。go/no-go 不過時改用現成的模型與動作庫（D45(1)），這裡的預算與流程要重估。
  ```

  10. Was:

  ```
  3. 人工步驟為 0。需要 DCC 手修才過者視為不過，該角色或片段重生；仍不過走 A2。
  ```

  Now:

  ```
  3. 人工步驟為 0。需要 DCC 手修才過者視為不過，該角色或片段重生；仍不過就改用現成的模型與動作庫（D45(1)）。
  ```

  11. Was:

  ```
  - 放行門檻值與關卡在 vision §8.3，量測工具在 docs/qa。基準機是 Intel Iris Xe 筆電（A15）。沒有基準機，M1 不通過；不以 CI 軟體 GL、桌機顯卡或「未測」代替。
  ```

  Now:

  ```
  - 放行門檻值與關卡在 vision §8.3，量測工具在 docs/qa。基準機是 Intel Iris Xe 筆電（D42(3)）。沒有基準機，M1 不通過；不以 CI 軟體 GL、桌機顯卡或「未測」代替。
  ```

  12. Was:

  ```
  - ui 層的狀態與文案編號以 player-flow.md 為準，字串全在繁中訊息資源表（A6）。版本不符時顯示「重新整理」的提示，握手規則在 netcode-architecture.md。
  ```

  Now:

  ```
  - ui 層的狀態與文案編號以 player-flow.md 為準，字串全在訊息資源表：zh-Hant 與 en 各一份，T 編號一一對應，依瀏覽器語言清單判讀（D66）。版本不符時顯示「重新整理」的提示，握手規則在 netcode-architecture.md。
  ```

  13. Was:

  ```
  - **本機日誌**：項目在 controls §13，只走日誌與觀察員。試玩組建（不是玩家版）每場結束時提供日誌匯出，由觀察員當場取走，取回程序在 docs/qa（D25）。
  ```

  Now:

  ```
  - **本機日誌**：項目在 controls §13，只走日誌，不進遙測。試玩組建（不是玩家版）每場結束自動把本機日誌上傳到收集端上與遙測分開的通道，開場一句話說明會上傳；上傳失敗時才提供匯出按鈕。上傳成功率的量測在 docs/qa（D25(4)、D68(3)）。
  ```

  14. Was:

  ```
  | 基準機何時、由誰取得 | product-owner 記於 docs/product | M0 灰盒前 |
  ```

  Now:

  ```
  | 基準機的 GPU 型號與螢幕更新率 | agent 讀取，記於 docs/product | M0 灰盒前 |
  ```

  15. Was:

  ```
  - **A15 基準機**：目前使用的筆電就是基準機。型號不是 Intel Iris Xe 時，M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建；M1 的流暢度與首載沒有實測值，M1 不通過。
  - **A16 與 A2**：Kimodo 輸出與 Meshy 骨架的相容性由 agent 在第一週 go/no-go 自行產出並判定。不過走 A2，§9 的預算與 M1 工期重估。
  - **A17**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除。
  ```

  Now:

  ```
  - **基準機**：目前使用的筆電就是基準機（D42(3)）。型號不是 Intel Iris Xe 時，M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建；M1 的流暢度與首載沒有實測值，M1 不通過。
  - **骨架相容性**：Kimodo 輸出與 Meshy 骨架的相容性由 agent 在第一週 go/no-go 自行產出並判定（D67(1)）。不過就改用現成的模型與動作庫，§9 的預算與 M1 工期重估（D45(1)）。
  - **瀏覽器範圍**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除（D48(1)、D42(4)）。
  ```

  16. Was:

  ```
  | 客戶端端點設定 | 客戶端要知道遊戲行程的網域與遙測收集端的位址（A14，配對器不在對局路徑上）。名稱與來源由環境變數表定義，本文件不定 | architecture.md 的環境變數表；部署設定 |
  | 遙測收集端（§13） | M1 起存在的自家伺服器端服務（A5，不接第三方）。客戶端只送出，不等回應；收集端不可用時的客戶端行為見下 | 部署設定的服務定義；architecture.md 的部署段 |
  ```

  Now:

  ```
  | 客戶端端點設定 | 客戶端要知道遊戲行程的網域與遙測收集端的位址（網域由 owner 在 M2 開工前提供，D69(3)；配對器不在對局路徑上）。名稱與來源由環境變數表定義，本文件不定 | architecture.md 的環境變數表；部署設定 |
  | 遙測收集端（§13） | M1 起存在的自家伺服器端服務（D17(3)，不接第三方）。客戶端只送出，不等回應；收集端不可用時的客戶端行為見下 | 部署設定的服務定義；architecture.md 的部署段 |
  ```

  17. Was:

  ```
  | CI 新增檢查 | §14 表中屬 CI 的測試與 asset-lint 重建。流暢度、首載與揮拍響應的基準機量測不在 CI，沒有基準機不以 CI 替代（D42、A15） | .ai/config.yaml 的 verify，再執行 awkit generate |
  ```

  Now:

  ```
  | CI 新增檢查 | §14 表中屬 CI 的測試與 asset-lint 重建。流暢度、首載與揮拍響應的基準機量測不在 CI，沒有基準機不以 CI 替代（D42(3)） | .ai/config.yaml 的 verify，再執行 awkit generate |
  ```

  18. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§4 的套件分層與依賴鐵律的定義處是 docs/engineering/architecture.md，該文件本身未在這次對照
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
  ```

  19. Was:

  ```
  | 整個 repo 的套件切分、套件間依賴方向、CI 擋依賴的規則 | docs/engineering/architecture.md（D48） |
  ```

  Now:

  ```
  | 技術棧（語言與建置、渲染、執行期依賴、音效、選單、瀏覽器範圍） | docs/engineering/architecture.md（D48(1)、D66） |
  | 整個 repo 的套件切分、套件間依賴方向、CI 擋依賴的規則 | docs/engineering/architecture.md（D48） |
  ```

  20. Was:

  ```
  | 遙測事件與欄位、本機日誌取回、測試案例與量測工具 | docs/qa |
  ```

  Now:

  ```
  | 遙測事件與欄位、join_result 列舉 | 契約程式碼（位置在 docs/engineering/architecture.md）；join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md §10.4；docs/qa 只引用 |
  | 本機日誌取回、測試案例與量測工具 | docs/qa |
  ```

  21. Was:

  ```
  ## 3. 技術棧
  
  | 項目 | 選擇 |
  |---|---|
  | 語言與建置 | TypeScript strict、Vite |
  | 渲染 | three，鎖定單一版本；只用 WebGL2，不用 WebGPU |
  | 執行期依賴 | 只有 three 與其 addon（GLTFLoader、MeshoptDecoder、KTX2Loader）。wasm 解碼器隨建置產物發佈，不從第三方 CDN 載入 |
  | 不用 | UI 框架、狀態庫、物理引擎、音效庫 |
  | 音效 | WebAudio |
  | 選單與房碼欄 | DOM 覆蓋層，由單一 ui_state 表與訊息資源表（zh-Hant 與 en 各一份，D66）驅動 |
  | 瀏覽器 | Chrome、Edge、Firefox 最新版。Safari 不在範圍（D48(1)） |
  
  商業品質靠手感與連線，不靠框架；sim 與 three 的分離由 CI 擋住，不靠自律（D48）。
  ```

  Now:

  ```
  ## 3. 技術棧
  
  技術棧的選擇（語言與建置、渲染與 WebGL2、執行期依賴與 wasm 解碼器的發佈方式、不用的函式庫、音效、選單與房碼欄的 DOM 覆蓋層、瀏覽器範圍）定義在 docs/engineering/architecture.md（D48(1)、D66），本文件不重寫。本文件其餘各節以它為前提。
  ```

  22. Was:

  ```
  **單幀修正量**（修改 D38(1)）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。30 fps 一幀是 2 tick，「每幀」在不同幀率下是不同的視覺速度。鎖定順序照 D38(1)：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  Now:

  ```
  **單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。30 fps 一幀是 2 tick，「每幀」在不同幀率下是不同的視覺速度。鎖定順序照 D38(1)：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  23. Was:

  ```
  **揮拍響應**（修改 D3，D44）：
  
  - 以毫秒表述，vision 不再寫「2 幀」。量法：keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算。
  ```

  Now:

  ```
  **揮拍響應**（D44）：
  
  - 以毫秒表述。量法：keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算。
  ```

  24. Was:

  ```
  join_result 的列舉值隨遙測 schema 版本進版控，定義在 docs/qa（D17）。玩家端的這些失敗不罰玩家（D6）。
  ```

  Now:

  ```
  join_result 的列舉以契約程式碼為準，隨遙測 schema 版本進版控（D17）；描述見 docs/engineering/matchmaker-and-room-codes.md §10.4，docs/qa 只引用。玩家端的這些失敗不罰玩家（D6）。
  ```

  25. Was:

  ```
  - **遙測**：事件清單與欄位在 docs/qa（D17、D20）。單機局由客戶端補送，線上局以伺服器端 end_reason 為準。所有事件帶 match_id 與序號。match_progress 只在局間送出。收集端 M1 起就要有。
  ```

  Now:

  ```
  - **遙測**：事件清單與欄位以契約程式碼為準（位置在 docs/engineering/architecture.md，D17、D20），docs/qa 只引用。單機局由客戶端補送，線上局以伺服器端 end_reason 為準。所有事件帶 match_id 與序號。match_progress 只在局間送出。收集端 M1 起就要有。
  ```

  </details>

- `docs/engineering/netcode-architecture.md` (architect): 41 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-09，與 docs/decisions.md 的 D1–D41、A3–A14 逐條對照，並對照 docs/product/vision-and-scope.md、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的現況文字；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  2. Was:

  ```
  - **注入與案例**：本文件的停滯、時鐘與敵意模式注入參數和測試案例（§3.4、§3.5、§4.3、§8.1、§11、§12.2）只在此定義；docs/qa 引用，不另寫數值。
  ```

  Now:

  ```
  - **注入與案例**：時鐘、敵意模式、伺服器停頓與停滯作廢的注入量階與測試案例（§3.4、§3.5、§4.3、§8.1、§11）只在此定義，docs/qa 引用，不另寫數值。N0–N3 剖面登記在 docs/qa 並釘雜湊（D63），本文件只描述注入方法（§12.2）。
  ```

  3. Was:

  ```
  λ_adj ≈ RTT/2 + J + δ ≤ R（RTT、J 換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  Now:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，沒有符合的基準機時標「未測」（A15）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  4. Was:

  ```
  - **校正**：渲染層用衰減偏移吸收位置差。「球位置單幀修正量上限」與「超標幀數」的鎖定順序（D38）：先用一組探索 seed 做 N2、N3 重放；architect 提案上限並附推導，尺度用球徑或 1080p 下可見位移，不取觀察值的 p99；product-owner 鎖定並記入 docs/decisions；驗收跑用另一組 seed，鎖定後不得再改。驗收失敗走 §12，不改上限。
  ```

  Now:

  ```
  - **校正**：view 內唯一的渲染誤差偏移以固定衰減吸收位置差，不進雜湊、不回饋 sim，不是第二套修正（client-architecture.md §8，D46）。「球位置單幀修正量」以每 tick 的視覺位移表示，在 20、30、60、144 fps 四種節流下量同一份重播，取最差者（D46）。上限與超標幀數的鎖定順序（D38）：先用一組探索 seed 做 N2、N3 重放；architect 提案上限並附推導，尺度用球徑或 1080p 下可見位移，不取觀察值的 p99；product-owner 鎖定並記入 docs/decisions；驗收跑用另一組 seed，鎖定後不得再改。驗收失敗走 §12，不改上限。
  ```

  5. Was:

  ```
  速度倍率不超過 `anim_ff_max`，超過則改 `anim_blend_ticks` 的短混合，不做姿勢瞬變；對手外插見上。
  ```

  Now:

  ```
  速度倍率不超過 `anim_ff_max`，超過則改 `anim_blend_ticks` 的短混合，不做姿勢瞬變（兩值定義在 client-architecture.md §8）；對手外插見上。
  ```

  6. Was:

  ```
  - **握手**帶 protocol_version、rules_version 與固定 4 個玩家槽位；版本不符不進場（join_result=version_mismatch）。
  ```

  Now:

  ```
  - **握手**帶 protocol_version、rules_version、rules_hash 與固定 4 個玩家槽位；版本或 rules_hash 不符不進場（join_result=version_mismatch）。
  - **房間參數**：進場時伺服器下發，含 court_surface。房碼局由房主選，休閒自動配對與排位固定 hard（D65(3)）。兩端以它建構 sim，它也在狀態雜湊內。
  ```

  7. Was:

  ```
  - **離開**：Esc 的「離開比賽」立即判負；直接關分頁不是立即判負，走 `freeze_ticks` 靜默加預算。
  ```

  Now:

  ```
  - **離開**：比賽尚未由模擬決定時，Esc 的「離開比賽」判負；直接關分頁不是立即判負，走 `freeze_ticks` 靜默加預算。
  - **離開與終局**（D51）：離開與斷線是控制紀錄，由伺服器以伺服器 tick 蓋章為 t_L，客戶端不蓋章。Esc 離開的 t_L 是伺服器處理該訊息的 tick；斷線的 t_L 是處理連線關閉的 tick，沒有關閉事件時是該槽位靜默達 `freeze_ticks` 的 tick。結算延到 commit 水位越過 max(t_L, T_end) 才做（最多 R tick，只用模擬 tick）。同一 tick 內模擬事件先於控制紀錄。
    - T_end ≤ t_L：比賽已由模擬決定，end_reason 與勝負不變；離開者只在 match_completed 留逐槽位的 `left_after_end` 旗標，不罰，Esc 判負與斷線預算都不適用。
    - t_L < T_end：照上一條與 §8.3。
    - 同一伺服器 tick 內雙方都離開：視同雙方同時斷線，voided_both_disconnect，不罰。不同 tick：先到者判負。
    - 測試：以定案後的 T_end 為錨，在 ±8 tick 內注入輸方離開、贏方離開、輸方斷線、雙方斷線，斷言恰有一個終態、贏家不被判負；預期表由 skeptic 建，architect 審。
  ```

  8. Was:

  ```
  | forfeit_leave | Esc 離開比賽 | 判離開者負，無額外處罰 |
  ```

  Now:

  ```
  | forfeit_leave | 比賽未由模擬決定時 Esc 離開比賽（§8.2） | 判離開者負，無額外處罰 |
  ```

  9. Was:

  ```
  | voided_both_disconnect | 雙方同時斷線 | 作廢，不罰 |
  ```

  Now:

  ```
  | voided_both_disconnect | 雙方同時斷線，或同一伺服器 tick 內雙方都離開（§8.2） | 作廢，不罰 |
  ```

  10. Was:

  ```
  - **跨引擎一致**是 sim 的前提，CI 在 physics-and-rules-spec §3。任一引擎不一致，這裡的表現就是持續分歧與反覆重同步。
  ```

  Now:

  ```
  - **跨引擎一致**是 sim 的前提，CI 在 physics-and-rules-spec §3。任一引擎不一致，這裡的表現就是持續分歧與反覆重同步。
  - **狀態範圍**：雜湊與完整快照涵蓋 sim 全部狀態，含每位球員的體力、serve_attempt 與 court_surface（D65）。
  - **紀錄保留與重現**（D55）：伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，起始保留 30 天（A21），到期刪除；排位賽局另依 vision §5.3 的可重算要求。紀錄由遊戲行程在房間結束後寫出，不在 tick 路徑。用途只有兩個：以黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報，以及離線重放。不加熱路徑程式碼、不進遙測 schema、不自動處置。每場大小由 M0 量測進成本表（§11）；超預算先縮保留期，不砍紀錄。M3b 放行加一項：從儲存紀錄取一場重放，雜湊與當時一致。
  ```

  11. Was:

  ```
  遊戲行程 ── room_ready / player_left / room_ended(end_reason) ──► 配對器 ──► Postgres
  ```

  Now:

  ```
  遊戲行程 ── room_ready / player_left / room_ended(end_reason) ──► 配對器 ──► 持久化儲存
  ```

  12. Was:

  ```
  - Postgres 只存 token、評分、對戰紀錄、遙測，不在 tick 路徑；資料庫不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  - 域名與雲端帳號由 owner 或其指名者在 M0 出口審查前提供（A14）。
  ```

  Now:

  ```
  - 持久化儲存只存 token、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式是自管嵌入式儲存或託管 Postgres，由成本表取月成本最低者（§11，D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  - 網域（含萬用字元憑證）與雲端帳號由 owner 在 M2 開工前提供，否則 M2 不開（A14、D69(3)）。
  ```

  13. Was:

  ```
  - **目標**：1000 同時在線（W2、A9），約 500 間 1v1 房，不縮（D9）。成本超出預算假設時，product-owner 把數字與可縮項（每行程房數、備援數、是否換傳輸）交 owner；owner 回覆前不縮目標，也不以降 tick、放寬判定來換容量（D9(5)、D40(5)）。
  - **起始形狀**（A12）：約 5 個遊戲行程加 1 備援、1 台配對器／API、1 個託管 Postgres。每行程 `rooms_per_process` 房、整輪迴圈 p99 ≤ `round_p99_ms` 只是起始值；每行程房數與備援數由 product-owner 在成本表出來時鎖定（成本與爆炸半徑的取捨）。
  - **M0 出口審查交出形狀與月成本**（D40）：headless bot（第 6 件）對單一行程 100 房跑真實協定，走部署時的 TLS 與反向代理路徑，在 N2、N3 的到達分布下，把伺服器回溯重算的 tick 總數算進去，量整輪迴圈（含收發）p50、p99、max 與行程 CPU；頻寬用實測 p50、p95。成本公式：實例數 × 單價 + 出口流量 × 單價，美元數字在審查時依當時報價填。
  - **harness 不能共用或沒有域名帳號時**：該項進 M2 並寫明「M2 前沒被測過」，M0 的成本只用 sim 數字並標估算（D40(1)、A14）。
  ```

  Now:

  ```
  - **目標**：1000 同時在線，約 500 間 1v1 房，不縮（D9）。
  - **形狀的選法**（D69(1)）：成本表列出能同時過 1000 同時在線與全部放行值的形狀，product-owner 鎖定月成本最低者，不等 owner 回覆。可縮的只有四項：備援數（可到 0；行程掛掉時只有該行程的房作廢、不罰）、每行程房數（受鎖定的整輪 p99 約束）、持久化儲存（自管嵌入式儲存與託管 Postgres 並列比較）、§9 的紀錄保留期。不為省錢降 tick、放寬判定窗口或放行不達標（D9(5)）。傳輸維持 WebSocket；STUN／TURN 只在 §12 處理表第 2 列逼出換傳輸時才進成本表。沒有任何形狀能同時過 1000 與放行值時，才把數字交 owner。
  - **起始形狀**：約 5 個遊戲行程、備援 0 或 1、1 台配對器／API、1 份持久化儲存。每行程 `rooms_per_process` 房、整輪迴圈 p99 ≤ `round_p99_ms` 是起始值；每行程房數與備援數在成本表出來時由 product-owner 鎖定（成本與爆炸半徑的取捨）。
  - **M0 交出的量測**（D40(1)、D69(3)）：headless bot（第 6 件）在本機與自架機器上對單一行程 100 房跑真實協定，在 N2、N3 的到達分布下，把伺服器回溯重算的 tick 總數算進去，量整輪迴圈（含收發）p50、p99、max 與行程 CPU；頻寬用實測 p50、p95；每場紀錄大小（§9）。成本公式：實例數 × 單價 + 出口流量 × 單價 + 儲存，美元數字在審查時依當時報價填。M0 出口審查的成本表只用 sim 與本機協定數字，標「估算」。
  - **TLS 與反向代理路徑**：要有網域與雲端帳號才能量（§10.1），標「M2 前沒被測過」，併入 M2 壓測。
  ```

  14. Was:

  ```
  - **區域**（D40(4)）：v1 單一區域，M2 開工前定。候選東京、香港、新加坡各放一個 WS echo 端點，由 owner 依 A8 招募的亞洲玩家用自己的瀏覽器各跑 60 秒，記 RTT p50、p90、jitter p95、最長靜默間隔，覆蓋率同時記 ≤`rtt_match_max_ms` 與 ≤100 ms。雲端探針只用來排候選，不用來寫 vision §5.2。取樣權重由 product-owner 訂並標註「不是玩家分布資料」，記入 docs/product。此樣本同時供應 N3 校正（§12）。A13 不成立時，覆蓋率只寫成上限，N3 維持「合成、暫定」。
  ```

  Now:

  ```
  - **區域**（D9(3)、D69(2)）：v1 單一區域、不跨區，M2 開工前定並標暫定。候選東京、香港、新加坡以公開量測點排序，有雲端帳號後加雲端探針；記 RTT p50、p90、jitter p95，覆蓋率記 ≤`rtt_match_max_ms` 與 ≤100 ms。這些量測沒有最後一哩，標「暫定、高估」，覆蓋率只寫成上限，不寫進 vision §5.2 當事實。第一份真實 RTT 與 jitter 來自 M2 內測，由伺服器端量測（§3.2）；若顯示合成 N3 低估，走新決定、依 §12 處理，不得靜默改 N3。
  ```

  15. Was:

  ```
  - **注入**：N2、N3 的遺失在 TCP 層以停滯事件注入：事件發生時扣住其後所有位元組一段時間，起始 200 ms，指數退避；突發中斷 300、600、1000 ms 各一。事件率與長度分布以真實樣本的最長靜默間隔為準，樣本到之前標「合成、暫定」。參數在 M0 第一次 N3 跑之前在本文件鎖定並凍結，docs/qa 引用；看到結果後不得調低或調寬；任何改動須新決定並名列 D2。
  ```

  Now:

  ```
  - **注入**：N2、N3 的遺失在 TCP 層以停滯事件注入：事件發生時扣住其後所有位元組一段時間，指數退避；另有突發中斷（D35(1)）。數值在 docs/qa 的剖面登記表，剖面檔雜湊釘在那裡，所有 N 跑讀它，雜湊不符即紅；在第一次 N3 跑之前登記並凍結，看到結果後不得調低或調寬，修注入器的 bug 可以，改參數須新決定並名列 D2（D63(1)）。沒有真實樣本，N3 維持「合成、暫定」（D69(2)）。第一次 N3 跑是 α 上的首跑，只記錄，不是 gate 列（D63(2)，見 work-list.md）。
  ```

  16. Was:

  ```
  真實樣本到手後若顯示合成 N3 低估，走新決定、依本節處理，不得靜默改 N3（D38）。
  ```

  Now:

  ```
  第一份真實樣本是 M2 內測的伺服器端量測（§11）；若顯示合成 N3 低估，走新決定、依本節處理，不得靜默改 N3（D38、D69(2)）。
  ```

  17. Was:

  ```
  M0 的網路工作切成六件，依序合併，每件自帶測試。測試全部掛在
  ```

  Now:

  ```
  M0 的網路工作切成六件，每件自帶測試、單獨合併。六件是依賴順序，不是單一時間線（D58）：第 1 件的 N1–N3 注入只依賴線格式與傳輸介面，排在 α 之後；第 3 件的伺服器迴圈延遲與停頓注入（§4.3）是這一件的驗收，排在第 4 件之後。票與依賴在 work-list.md。測試全部掛在
  ```

  18. Was:

  ```
  | `delta_start`（δ 假設值） | 1 tick | M0 量測取代 |
  ```

  Now:

  ```
  | `delta_start`（δ 假設值） | 1 tick | M0 量測取代 |
  | `h_start`（客戶端 handler 延遲 h 的假設值） | 0 tick | M0 灰盒在基準機量測取代 |
  ```

  19. Was:

  ```
  | `opp_extrap_max`（≤R） | 7 tick | architect |
  | `anim_ff_max`／`anim_blend_ticks` | 2.0 倍／4 tick | architect，M0 灰盒後 |
  ```

  Now:

  ```
  | `opp_extrap_max`（≤R） | 7 tick | architect，M0 灰盒後 |
  ```

  20. Was:

  ```
  ## 16. 假設與待確認
  
  **假設**：
  
  - A5：遙測只存自家伺服器；不成立時 M1 之後依賴遙測的指標改為觀察員記錄。
  - A9：1000 指同時在線；不成立時 §11 的壓測房數與預算門檻重算。
  - A12：預算足以起跑 §11 的起始形狀；不成立時由 owner 在可縮項裡選，或延後 M2／M3a。
  - A13：owner 能招募亞洲玩家跑 echo 量測；不成立見 §11。
  - A14：M0 出口審查前有測試用網域與雲端帳號；不成立時 TLS 與反向代理路徑標「未測」併入 M2，M2 開工前仍須有。
  ```

  Now:

  ```
  ## 16. 外部依賴、假設與待確認
  
  **外部依賴與假設**：
  
  - 網域（含萬用字元憑證）與雲端帳號：owner 在 M2 開工前提供，否則 M2 不開；在那之前 TLS 與反向代理路徑沒被測過，雲端探針不跑（A14、D69(3)）。
  - A21：每場紀錄保留 30 天（§9）。不成立時只留被偵測器標記的場次，M3b 的重放驗證與排位可重算要重議，排位不開。
  - 遙測只存自家伺服器，只含 token 與對局事件，不接第三方（A5）。
  ```

  21. Was:

  ```
  | R、G、δ 的 p50 與 p99、`rooms_per_process` | architect 量測並提案，product-owner 鎖定（M0 出口審查） |
  ```

  Now:

  ```
  | R、G、δ 的 p50 與 p99、`rooms_per_process` | architect 量測並提案，product-owner 鎖定（M0 出口審查） |
  | h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量（client-architecture.md §11），沒有符合的基準機為未測 |
  ```

  22. Was:

  ```
  | 區域與覆蓋率 | product-owner，M2 前（§11） |
  ```

  Now:

  ```
  | 區域（暫定）與覆蓋率上限 | product-owner，M2 前（§11） |
  | 成本表的形狀、儲存形式、備援數與保留期 | architect 列出，product-owner 鎖定月成本最低者（§11） |
  ```

  23. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  24. Was:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，沒有符合的基準機時標「未測」（A15）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  Now:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，沒有符合的基準機時標「未測」（D42(3)）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  25. Was:

  ```
  - 網域（含萬用字元憑證）與雲端帳號由 owner 在 M2 開工前提供，否則 M2 不開（A14、D69(3)）。
  ```

  Now:

  ```
  - 網域（含萬用字元憑證）與雲端帳號由 owner 在 M2 開工前提供，否則 M2 不開（D69(3)）。
  ```

  26. Was:

  ```
  - 網域（含萬用字元憑證）與雲端帳號：owner 在 M2 開工前提供，否則 M2 不開；在那之前 TLS 與反向代理路徑沒被測過，雲端探針不跑（A14、D69(3)）。
  ```

  Now:

  ```
  - 網域（含萬用字元憑證）與雲端帳號：owner 在 M2 開工前提供，否則 M2 不開；在那之前 TLS 與反向代理路徑沒被測過，雲端探針不跑（D69(3)）。
  ```

  27. Was:

  ```
  - 遙測只存自家伺服器，只含 token 與對局事件，不接第三方（A5）。
  ```

  Now:

  ```
  - 遙測只存自家伺服器，只含 token 與對局事件，不接第三方（owner 已同意遙測，W5）。
  ```

  28. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字時，找到對手外插設定值的重複定義（名稱與起始值不一致）、房間層級 fatal 與按住時長測試的重複，已改為連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  29. Was:

  ```
  | 網路剖面 N0–N3（RTT、抖動、遺失、不對稱）、遙測事件與欄位 | docs/qa |
  ```

  Now:

  ```
  | 網路剖面 N0–N3（RTT、抖動、遺失、不對稱） | docs/qa |
  | 遙測事件與欄位 | 契約程式碼（位置在 docs/engineering/architecture.md），docs/qa 只引用 |
  ```

  30. Was:

  ```
  - 判定以電平為準，邊緣只作補充（D18）。接觸 tick 只由 keydown 決定，與按住時長無關；M0 加參數化測試：keydown 後按住 1–30 tick、時間戳 ±1 tick 抖動，接觸 tick 與判定分類最多差 1 tick 且不隨按住時長改變（D18(5)）。
  ```

  Now:

  ```
  - 判定以電平為準，邊緣只作補充（D18）。接觸 tick 只由 keydown 決定，與按住時長無關；參數化測試定義在 physics-and-rules-spec §13.1「接觸只由 keydown」，這裡不重寫（D18(5)）。
  ```

  31. Was:

  ```
  - **對手**：以「維持最後一個 canonical 輸入」外插，最多 `opp_extrap_max` tick（不超過 R）；超過後視為放鍵，減速站定（D38）。
  ```

  Now:

  ```
  - **對手**：以「維持最後一個 canonical 輸入」外插，最多 `opp_extrap_max_ticks` tick；超過後視為放鍵，減速站定（D38）。名稱、上限條件與起始值定義在 client-architecture.md §8，這裡不寫數值。
  ```

  32. Was:

  ```
  - **動畫契約**：M0 只測兩個時間上的純函數。對手揮拍紀錄遲到時，動畫從已過時間快轉，速度倍率不超過 `anim_ff_max`，超過則改 `anim_blend_ticks` 的短混合，不做姿勢瞬變（兩值定義在 client-architecture.md §8）；對手外插見上。拍面中心到球心的距離從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、product-owner 鎖定。
  ```

  Now:

  ```
  - **動畫契約**：M0 只測兩個時間上的純函數。對手揮拍紀錄遲到時，動畫從已過時間快轉，速度倍率不超過 `anim_ff_max`，超過則改短混合，不做姿勢瞬變（`anim_ff_max` 定義在 client-architecture.md §8）；對手外插見上。拍面中心到球心的距離從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、product-owner 鎖定。
  ```

  33. Was:

  ```
  - **不一致計數**：預測與判定不一致的比例由 D20 的計數量，欄位在 docs/qa，閾值 M0 量。
  ```

  Now:

  ```
  - **不一致計數**：預測與判定不一致的比例由 D20 的計數量，欄位以契約程式碼的遙測 schema 為準，閾值 M0 量。
  ```

  34. Was:

  ```
  - **房間層級 fatal**（D32）：NaN、單 tick 事件數超限、一分超過 N_stuck 仍無終態，只結束該房，end_reason=voided_server，不罰任何人，同行程其他房不受影響，並送遙測。客戶端放棄本地模擬，改請求完整快照。測試：在 N 間房中對其中一間注入 NaN，其餘房的雜湊與計分照常，該房恰有一個終態。
  ```

  Now:

  ```
  - **房間層級 fatal**（D32）：觸發條件、處置與房間隔離測試定義在 physics-and-rules-spec §3 與 §13.2，這裡不重寫。協定側的反應：該房的終態以 end_reason=voided_server 下發（§8.3）；客戶端放棄本地模擬，改請求完整快照。
  ```

  35. Was:

  ```
  - 伺服器為 Node.js + TypeScript，與共用模擬同一份程式碼、同一個 V8，不引入第二語言。模擬套件不依賴傳輸；傳輸介面定義在使用它的一方（§7）。
  - 沒有 Redis、佇列服務、K8s，除非 M0 或 M2 壓測證明缺它（D34(4)）。
  - 持久化儲存只存 token、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式是自管嵌入式儲存或託管 Postgres，由成本表取月成本最低者（§11，D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  ```

  Now:

  ```
  - 伺服器與客戶端跑同一份模擬程式碼（D34(4)）。伺服器的語言與執行環境、不引入的基礎設施及其例外條件，定義在 docs/engineering/architecture.md，這裡不重寫。模擬套件不依賴傳輸；傳輸介面定義在使用它的一方（§7）。
  - 持久化儲存只存 token、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式由 §11 的成本表比較後選定，定義在 docs/engineering/architecture.md（D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  ```

  36. Was:

  ```
  見 docs/engineering/matchmaker-and-room-codes.md §10.4；docs/qa 的遙測 schema 引用該節。
  ```

  Now:

  ```
  見 docs/engineering/matchmaker-and-room-codes.md §10.4；列舉以契約程式碼為準，docs/qa 只引用該節。
  ```

  37. Was:

  ```
  - **壓測與殺行程**：1000 同時在線的 bot 對 bot 壓測列入 M2（房間）、M3a（配對器）、M4（雙打）的出口條件，門檻 M0 量後由 architect 提案、product-owner 鎖定（D9(4)）。M2 另做「殺一個行程」案例：只有該行程的房作廢、無人被罰、其他行程雜湊與計分照常。部署先停收新房，等在打的房打完。
  ```

  Now:

  ```
  - **壓測與殺行程**：1000 同時在線的 bot 對 bot 壓測列入 M2（房間）、M3a（配對器）、M4（雙打）的出口條件，門檻 M0 量後由 architect 提案、product-owner 鎖定（D9(4)）。M2 另做「殺一個行程」案例：只有該行程的房作廢、無人被罰、其他行程雜湊與計分照常。部署步驟在 docs/engineering/architecture.md 的部署段（§15）。
  ```

  38. Was:

  ```
  M0 的網路工作切成六件，每件自帶測試、單獨合併。六件是依賴順序，不是單一時間線（D58）：第 1 件的 N1–N3 注入只依賴線格式與傳輸介面，排在 α 之後；第 3 件的伺服器迴圈延遲與停頓注入（§4.3）是這一件的驗收，排在第 4 件之後。票與依賴在 work-list.md。測試全部掛在 D1 出口條件 (a)(b) 與 D3 soak 下，共用同一套注入 harness 與 headless bot，不新增出口條件。新增的 M0 量測須名指屬於 D1 哪一項，並換掉一項或證明沒有額外成本；否則進 M2，並寫明「這一項在 M2 前沒被測過」。
  ```

  Now:

  ```
  M0 的網路工作切成六件，每件自帶測試、單獨合併。六件是依賴順序，不是單一時間線（D58）：第 1 件的 N1–N3 注入只依賴線格式與傳輸介面，排在 α 之後；第 3 件的伺服器迴圈延遲與停頓注入（§4.3）是這一件的驗收，排在第 4 件之後。票表在 docs/plans/20261208-three-js/，依賴順序的工程理由在 work-list.md。測試全部掛在 D1 出口條件 (a)(b) 與 D3 soak 下，共用同一套注入 harness 與 headless bot，不新增出口條件。新增的 M0 量測須名指屬於 D1 哪一項，並換掉一項或證明沒有額外成本；否則進 M2，並寫明「這一項在 M2 前沒被測過」。
  ```

  39. Was:

  ```
  | `opp_extrap_max`（≤R） | 7 tick | architect，M0 灰盒後 |
  | `ui_lag_lambda`／`ui_down_silence` | R／12 tick | architect 交給 user-advocate 引用 |
  ```

  Now:

  ```
  | `ui_lag_lambda`／`ui_down_silence` | R／12 tick | architect 交給 user-advocate 引用 |
  ```

  40. Was:

  ```
  **觀測**（伺服器端，內網抓取，診斷端點不對外）：整輪迴圈時間與每房 sim 時間的 p50、p99、max；λ_adj 分布與 λ_adj > R 占比；g、g_ex 分布；輸入降級與拒絕計數（按旗標）；各原因的作廢次數；desync 與重同步次數；房間 fatal 次數；佇列人數 A、B。遙測事件與欄位在 docs/qa，伺服器端 end_reason 為準（D17）。
  ```

  Now:

  ```
  **觀測**（伺服器端，內網抓取，診斷端點不對外）：整輪迴圈時間與每房 sim 時間的 p50、p99、max；λ_adj 分布與 λ_adj > R 占比；g、g_ex 分布；輸入降級與拒絕計數（按旗標）；各原因的作廢次數；desync 與重同步次數；房間 fatal 次數；佇列人數 A、B。遙測事件與欄位以契約程式碼為準（位置在 docs/engineering/architecture.md，docs/qa 只引用），伺服器端 end_reason 為準（D17）。
  ```

  41. Was:

  ```
  **運維影響**：新的環境變數（簽章金鑰、行程與配對器位址等）、外部依賴與 migration 在實作時同步 docs/engineering/architecture.md 的環境變數表與部署設定。部署先停收新房，等在打的房打完（§11）。
  ```

  Now:

  ```
  **運維影響**：新的環境變數（簽章金鑰、行程與配對器位址等）、外部依賴與 migration 在實作時同步 docs/engineering/architecture.md 的環境變數表與部署設定。部署步驟（先停收新房，等在打的房打完）寫進 docs/engineering/architecture.md 的部署段，與實作同一個 PR；本文件不另定義。
  ```

  </details>

- `docs/engineering/physics-and-rules-spec.md` (architect): 49 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-09，與 docs/decisions.md 的 D1–D33 逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A7–A11 逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、體力與三種場地的數值是未經量測的起始值
  ```

  2. Was:

  ```
  - **M0**：本文件的測試全部併入 D1 出口條件 (a) 與 (b)，不新增出口條件（D26–D32）。
  ```

  Now:

  ```
  - **M0**：本文件的測試全部併入 D1 出口條件 (a) 與 (b)，不新增出口條件（D26–D32、D65(4)）。M0 的放行測試全以硬地跑；clay 與 grass 的結構測試各自獨立紅綠，不擋 M0（§5.4）。
  ```

  3. Was:

  ```
  | 九個瞄準方向與落點的對應；擊球回饋；動作清單與接觸幀驗收 | 同文件 §4、§7、§8.3 |
  ```

  Now:

  ```
  | 九個瞄準方向與落點的對應；擊球回饋；動作清單與接觸幀驗收 | 同文件 §4、§7、§8.3 |
  | 體力小條、發球失誤與雙發失誤的畫面與文案 | docs/ux |
  ```

  4. Was:

  ```
  - 賽制簡化（A10），沒有第二發、體力條與多場地（A7）。這是「兩者取平衡」的落點：飛行擬真，賽制與擊球決策偏街機。
  - **凍結**：M0 出口時 rules_version 一次升版並凍結。凍結後，物理常數與球速表各等級上限只能由新決定修改；S_ball 例外，見 §11。M1 的旋鈕只有 controls §12 表 A 的八項。
  ```

  Now:

  ```
  - 規則包含第二發與雙發失誤、體力、三種場地（D65），不含換邊、搶七、平分制、let；計分採簡化賽制（D26(4)）。這是「兩者取平衡」的落點：球的飛行與規則求真，擊球決策走街機。
  - **凍結**：M0 出口時 rules_version 一次升版並凍結。凍結後，物理常數、分場地反彈表、球速表各等級上限（含第二發）、發球偏差係數與體力數值只能由新決定修改；S_ball 例外，見 §11。M1 的旋鈕只有 controls §12 表 A 的八項，體力與場地的數值不是旋鈕（D65(2)）。
  ```

  5. Was:

  ```
  - **跨引擎一致**（D26、D32）：
    - 第一週與素材 go/no-go 並行，用一顆球的飛行加反彈做最小原型，在 Node（V8）、Chromium、Firefox 比雜湊，第一週結束出結果。任一引擎不同就改 int32 定點，不在 M0 中段再試別的補救，M0 出口後不再換。
    - 之後改為每次合併都跑的 CI：Node、Chromium、Firefox，矩陣加 ARM64（Node 與 Chromium）。新增的 sim 函數（solveLaunch、網、反彈、旋轉衰減）進同一份黃金重播才算合併。
  ```

  Now:

  ```
  - **跨引擎一致**（D26、D32、D59、D60）：
    - G0（跨引擎原型）：一顆球的飛行、掃掠落地、衝量反彈，加上之後會用到的運算類型（sqrt 正規化、外積、16 次二分搭配查表、自旋衰減、−0 正規化），在 Node（V8）、Chromium、Firefox 與 ARM64（Node、Chromium）比雜湊。任一不是逐位元相同就改 int32 定點，改到過為止，之後不再換。G0 通過前 sim 規則核心不開工；沒有 ARM64 runner 時 G0 記「未測」，不算通過。
    - 之後是每次合併都跑的 CI，矩陣同上。新增的 sim 函數（solveLaunch、網、反彈、旋轉衰減、發球失誤、體力）進同一份黃金重播才算合併。
    - 黃金重播的重生：每個動 sim 的變更宣告「重生」或「不重生」。宣告不重生而任一黃金雜湊改變，CI 紅；宣告重生須附第一個分歧 tick 與原因，新檔在上述矩陣雜湊相同。M0 出口的 rules_version 升版是已預告的重生，同樣宣告。M2 凍結後的單打重播照 §6.5。
  ```

  6. Was:

  ```
  | 法向恢復係數 e_n | 0.75（自 2.54 m 落下約回彈 1.43 m） | 調校值 | 落球測試（外部）。超出 1.35–1.47 m 即失敗 |
  | 庫侖摩擦 μ | 0.55 | 調校值 | 15° 入射水平速度比 0.70–0.80（自洽） |
  ```

  Now:

  ```
  | 法向恢復係數 e_n（硬地） | 0.75（自 2.54 m 落下約回彈 1.43 m） | 調校值 | 落球測試（外部）。超出 1.35–1.47 m 即失敗。其他場地見 §5.4 |
  | 庫侖摩擦 μ（硬地） | 0.55 | 調校值 | 15° 入射水平速度比 0.70–0.80（自洽）。其他場地見 §5.4 |
  ```

  7. Was:

  ```
  | dt | 1/60 s | 固定 | 黃金重播 |
  ```

  Now:

  ```
  | dt | 1/60 s | 固定 | 黃金重播 |
  
  ### 5.4 場地（D65(3)）
  
  court_surface ∈ {hard, clay, grass}，預設 hard。它是 rules 表與房間參數的欄位，進狀態雜湊。場地只改地面反彈的 e_n 與 μ；場地尺寸、網高、判定線不變。貼圖配色屬客戶端。
  
  | 場地 | e_n | μ | 類別 |
  |---|---|---|---|
  | hard | 0.75 | 0.55 | 調校值（§5.3；落球測試只對硬地） |
  | clay | 0.72 | 0.75 | 調校值 |
  | grass | 0.70 | 0.42 | 調校值 |
  
  - 設計意圖：紅土摩擦大，反彈後水平速度降得多、出射角較陡；草地摩擦小、彈得低、球較快。順序由 §13.1 的自洽測試鎖住，手感沒有外部依據。
  - 房碼局由房主選，對 AI 由玩家選；休閒自動配對與排位固定 hard，隱藏評分不分場地。
  - M0 的放行測試全以 hard 跑。clay 與 grass 各自要過同一組結構測試（發射器全掃描含 Late 上旋與發球、活性、位元鏡像、可達性），各有自己的黃金重播檔進版控，才可在 M1 組建啟用；沒過的場地不開、不降標，也不影響其他場地（D61）。
  - 分場地表隨 rules_version 在 M0 出口凍結，之後改值須新決定（D26(5)）。
  ```

  8. Was:

  ```
  得失分只有四條，全由模擬判定：
  ```

  Now:

  ```
  發球階段由 §10 的發球規則判（發球失誤、第二發、雙發失誤），不走以下四條（D65(1)）。合法發球第一次落地之後，得失分只有四條，全由模擬判定：
  ```

  9. Was:

  ```
  落地前擊球（截擊）一律合法。發球不失誤（D22）：落點夾進發球區、全掃描保證過網（§10），所以第 1、2 條不會因發球觸發。
  ```

  Now:

  ```
  落地前擊球（截擊）一律合法，發球除外（§10）。合法發球落地後第 4 條照常適用：接球方在第二次落地前沒有回擊，發球方得分。
  ```

  10. Was:

  ```
  模擬狀態輸出 point_end_reason、第一次落地點座標與 is_deciding_point。客戶端在每分結束的重置段內，用一個詞（下網、出界、兩跳）加落地印記顯示，不得自行重算（D33）。
  ```

  Now:

  ```
  模擬狀態輸出 point_end_reason、第一次落地點座標與 is_deciding_point。客戶端在每分結束的重置段內，用一個詞（下網、出界、兩跳、雙發失誤）加落地印記顯示，不得自行重算（D33）。
  ```

  11. Was:

  ```
  | double_bounce | 第 4 條 | 擊球者 |
  
  列舉以契約程式碼為準。M1 本機日誌的「失分原因分佈」只走日誌與觀察員，不進遙測 schema（D33）。
  ```

  Now:

  ```
  | double_bounce | 第 4 條 | 擊球者 |
  | double_fault | 第二發失誤（§10） | 接球方 |
  
  第一發失誤不結束這一分：模擬輸出 serve_fault 事件（serve_attempt=1、第一次落地點、原因 net 或 out_box），客戶端在 §10 的短重置段內用一個詞（發球失誤）加落地印記顯示，同樣不得自行重算（D65(1)）。每一分恰有一個 point_end_reason，serve_fault 每分至多一次。
  
  列舉以契約程式碼為準。M1 本機日誌的「失分原因分佈」只走本機日誌（試玩組建自動上傳，D68(3)），不進遙測 schema（D33）。
  ```

  12. Was:

  ```
  8 擊約 7.8 分鐘。每擊與固定開銷都沒量過，bot 沒有人類反應。M1 起人類試玩
  ```

  Now:

  ```
  8 擊約 7.8 分鐘。第一發失誤每次另加約 1.8 s（短重置 1.0 s、拋球與發球 0.8 s），失誤比例未量。每擊與固定開銷都沒量過，bot 沒有人類反應；第二發與體力加入後由 bot 錦標賽重量（D65(4)）。M1 起人類試玩
  ```

  13. Was:

  ```
  ## 7. 球員：移動、觸及與撲球
  ```

  Now:

  ```
  ## 7. 球員：移動、觸及、撲球與體力
  ```

  14. Was:

  ```
  加速度逐軸套用。三項加速度對應 controls 表 B 的起步、煞停、反向 tick 目標，用階躍響應測試鎖住。揮拍期間可以移動，這是移動與揮拍之間唯一的取捨，取代體力條（D19）。
  ```

  Now:

  ```
  加速度逐軸套用。三項加速度對應 controls 表 B 的起步、煞停、反向 tick 目標（滿體力），用階躍響應測試鎖住。揮拍期間可以移動（D19(4)）；體力倍率（§7.3）與揮拍期間倍率相乘。
  ```

  15. Was:

  ```
  - 預設站位：己方底線後 1.0 m、x = 0（調校值），AI 與 §13.1 的可達性測試共用。
  ```

  Now:

  ```
  - 預設站位：己方底線後 1.0 m、x = 0（調校值），AI 與 §13.1 的可達性測試共用。
  
  ### 7.3 體力（D65(2)）
  
  每位球員一個體力值 st，由模擬持有，進狀態雜湊與完整快照，不用 PRNG。數值全是固定起始值，不是 M1 旋鈕。
  
  | 項目 | 值 | 類別 |
  |---|---|---|
  | 範圍與開場 | 0–1000，開場 1000 | 調校值 |
  | 高速移動 | 水平速度 > 4.8 m/s（最高速的 0.8 倍）時每 tick −1；撲球位移期間不另計 | 調校值 |
  | 揮拍 | 每次揮拍（含發球、截擊、揮空）−15；撲球 −60，不另計揮拍 | 調校值 |
  | 低速恢復 | 水平速度 ≤ 1.8 m/s 時每 tick +0.5 | 調校值 |
  | 每分結束的重置段 | +200 | 調校值 |
  | 局與局之間 | 回到 1000 | 調校值 |
  | 效果 | 倍率 m = 0.85 + 0.15·min(1, st/400)，乘在最高速與反向加速度上 | 調校值 |
  
  - 下限 0.85：體力用盡時最高速 5.1 m/s，角色不會停住。
  - 效果只有上表一項。體力不碰接觸 tick、判定窗口、球速與撲球位移，這些綁定 D2 與 §8。
  - 可達性 CI 以滿體力為門檻，體力用盡時只量測（§9.3）。
  - 模擬輸出 st 與倍率供畫面使用，雙方可見的小條在 docs/ux。M1 本機日誌記體力降到 0 的次數，不當放行條件。
  ```

  16. Was:

  ```
  接觸條件：球在己方半場、在觸及範圍內、上一擊者是對手（或為發球）；成立即呼叫 solveLaunch。
  ```

  Now:

  ```
  接觸條件：球在己方半場、在觸及範圍內、上一擊者是對手（或為發球，且發球已第一次落地，§10）；成立即呼叫 solveLaunch。
  ```

  17. Was:

  ```
  吊球鍵發球當上旋（controls §6）。
  ```

  Now:

  ```
  吊球鍵發球當上旋（controls §6）。發球欄是第一發，第二發的上限見 §10。
  ```

  18. Was:

  ```
  上旋 Late 只降速與加散布、不降仰角。這是已定的處理，不另行決定（D10）。
  ```

  Now:

  ```
  上旋 Late 只降速與加散布、不降仰角。這是已定的處理，不另行決定（D30(1)）。發球同樣納入全掃描：上旋發球（含自動發球與吊球鍵發球）任一等級、3 個落點、兩個發球區、第一與第二發，都不產生發球失誤（D65(1)）。
  ```

  19. Was:

  ```
  3. **可達性**：參考接球員（反應延遲 R、單程延遲 d）自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級，以及地面球速表最快一檔，須在球到零點 Z 前進入觸及範圍。Perfect 發球可達與否只量測，不設門檻。d = D16 唯一 RTT 估計器的配對門檻 ÷ 2，讀設定值，不寫死。R 不預先編造：M0 灰盒量到實際反應後，由 architect 與 skeptic 提案、product-owner 鎖定。
  ```

  Now:

  ```
  3. **可達性**：參考接球員（反應延遲 R、單程延遲 d、滿體力）自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級（第一與第二發），以及地面球速表最快一檔，須在球到零點 Z 前進入觸及範圍。Perfect 發球與體力用盡時的可達性只量測，不設門檻（D65(2)）。d = D16 唯一 RTT 估計器的配對門檻 ÷ 2，讀設定值，不寫死。R 是設計值，不是人類量測（D68(2)）：architect 與 skeptic 各附推導提案，寧慢勿快，product-owner 鎖定，標「調校值、非人類量測」。architect 的提案是 21 tick（350 ms）：從看到來球到開始移動，含判斷左右與深淺的選擇反應，以視覺簡單反應約 0.2–0.25 s 加選擇約 0.1 s 取上緣，再取整到 tick；按鍵本身的延遲由客戶端 handler 量測，不重複計入。R 鎖定前可達性是「未測」，不用暫編的值（D61(2)）；鎖定後在 S_ball 容許區間兩端各跑一次。M1 第一輪日誌若有人類反應資料，以新決定重鎖並重跑。
  ```

  20. Was:

  ```
  | 落點 | 三點距中線 0.8／2.06／3.3 m（內／中／外），夾在發球區內。深度距網：Perfect 5.9 m、Good 5.4 m、Late 4.6 m。發球不套偏差向量與仰角懲罰，等級只決定速度與深度 |
  ```

  Now:

  ```
  | 落點 | 三點距中線 0.8／2.06／3.3 m（內／中／外）。深度距網：Perfect 5.9 m、Good 5.4 m、Late 4.6 m。發球不套地面球的偏差向量與仰角懲罰；等級決定速度與深度，平擊與切削晚按另有下方的發球偏差，可能落出發球區 |
  ```

  21. Was:

  ```
  | 自動發球 | 由模擬產生，不是客戶端訊息。最高點後自動發球等待（controls 表 B）仍無擊球輸入，模擬代為以上旋發球，接觸落在 Late 窗口上限，判 Late。有拋球就算有動作，不警告、不計逾時（D6、D22） |
  | 預留 | serve_attempt 與 toss_tick 從 M0 預留；v1 無第二發、發球不失誤（A7） |
  ```

  Now:

  ```
  | 發球失誤 | 第一次落地不在對角發球區（球心距發球區線外緣 ≤ r 算界內，同 §4.3），或發球碰網（無 let）。發球期間的界外與下網由本列判，不走 §6.1 的四條（D65(1)） |
  | 接球 | 發球第一次落地前，接球方的擊球不成立（判揮空）；合法發球落地後照 §6.1 |
  | 第二發 | 第一發失誤後經短重置段（serve_fault_reset，起始 60 tick），雙方回到發球站位，同一發球者在同一發球區重新拋球，serve_attempt=2；發球計時從短重置段結束重新起算（D6）。第二發失誤即雙發失誤，接球方得分（point_end_reason=double_fault） |
  | 自動發球 | 由模擬產生，不是客戶端訊息。最高點後自動發球等待（controls 表 B）仍無擊球輸入，模擬代為以上旋發球，接觸落在 Late 窗口上限，判 Late，不會發球失誤；第一與第二發相同。有拋球就算有動作，不警告、不計逾時（D6、D22） |
  | 欄位 | serve_attempt（1、2）與 toss_tick 進狀態與雜湊 |
  ```

  22. Was:

  ```
  發球的 Perfect 接觸時機每分可重複，所以先發方優勢要量（§13.3）。
  ```

  Now:

  ```
  **發球偏差**：只套平擊與切削，只在晚於 Good 窗口時。上旋發球（含吊球鍵發球與自動發球）任一等級不偏。e = max(0, d − Good 半寬)，單位 tick。發射器以偏移後的落點求解，過網淨空照 §9.2。
  
  | 球種 | 方向 | 第一發 | 第二發 |
  |---|---|---|---|
  | 平擊 | 往底線方向加深 | 0.35·e m | 0.20·e m |
  | 切削 | 橫向朝外：外與中朝單打邊線、內朝中線 | 0.30·e m | 0.18·e m |
  
  **第二發球速上限**（m/s，Perfect／Good／Late，再乘 S_ball）：上旋 25／22／18、平擊 28／25／21、切削 23／21／17。
  
  - 以上皆為調校值、固定起始值。落點越靠邊角，同樣的 e 越早落出發球區，所以雙發失誤的風險只落在平擊、切削與邊角落點的晚按，首場只教上旋的新手不會因此連續失分。各落點從第幾 tick 起失誤是由 controls 表 A／B 的窗口推得的導出量，由全掃描記錄，不另寫。
  - 發球的 Perfect 接觸時機每分可重複，所以先發方優勢要量（§13.3）。
  ```

  23. Was:

  ```
  - **M0 內只有兩步**，之後在 M0 出口凍結：
    1. 用 bot 錦標賽把每分擊球數（含發球）調進 5–8 的估算帶，最多一次。
    2. ≥5 人的團隊內部灰盒試打，在區間內選起始值。灰盒只在 N0（本機雙客戶端、零延遲）做，沒有通過數字、不是 M0 出口條件，結論標「暫定，待 M1 新手試玩」。人員由 A11 的來源湊出；湊不到時只用 bot 校準結果，標「暫定」。
  ```

  Now:

  ```
  - **M0 內只有兩步，都用 bot**，之後在 M0 出口凍結（D27(4)、D68(1)）：
    1. 用 bot 錦標賽把每分擊球數（含發球）調進 5–8 的估算帶，最多一次。
    2. 在容許區間內以 bot 錦標賽掃描：選使新手 bot（反應延遲用 §9.3 鎖定的 R）對 Easy 的每分擊球數落在 5–8 估算帶、且 Normal AI 平均每分合法擊球 ≥5 的值；多個值都符合時，取符合者所成區間的中點。結論標「暫定，待 M1 新手試玩」，不是 M0 出口條件。
  ```

  24. Was:

  ```
  | 落球 | 自 2.54 m 落下，回彈 1.35–1.47 m | 外部 |
  | 平擊入射 | 15° 入射，水平速度比 0.70–0.80 | 自洽 |
  ```

  Now:

  ```
  | 落球 | 硬地，自 2.54 m 落下，回彈 1.35–1.47 m | 外部 |
  | 平擊入射 | 硬地，15° 入射，水平速度比 0.70–0.80 | 自洽 |
  | 場地相對順序 | 15° 入射：出射仰角 clay > hard > grass，水平速度比 clay < hard < grass | 自洽 |
  ```

  25. Was:

  ```
  | 連續性、可達性 | 依 §9.3 | 自洽 |
  ```

  Now:

  ```
  | 連續性、可達性 | 依 §9.3 | 自洽 |
  | 發球失誤 | 上旋發球全掃描（3 落點 × 等級含窗口外緣 × 兩個發球區 × 第一與第二發）不產生發球失誤；平擊與切削在 e = 0 時不偏，偏移隨 e 單調增加；發球第一次落地前接球方的擊球不成立 | 自洽 |
  | 體力 | 倍率不低於 0.85；同一輸入在不同體力下接觸 tick、等級與出球速度相同；局間回到 1000 | 自洽 |
  ```

  26. Was:

  ```
  列名案例：壓網帶、網與落地同一 tick、壓線、第一次落地後飛出場外、切削球落地後回旋過網、球卡在網上。
  ```

  Now:

  ```
  列名案例：壓網帶、網與落地同一 tick、壓線、第一次落地後飛出場外、切削球落地後回旋過網、球卡在網上。掃描含雙發失誤路徑：第二發在 N_stuck tick 內恰有一個 point_end_reason（D65(4)）。clay 與 grass 各自跑同一組（§5.4）。
  ```

  27. Was:

  ```
  單邊偏差（遠端座標沒翻、旋轉方向、發球區側別）在這裡現形。
  ```

  Now:

  ```
  單邊偏差（遠端座標沒翻、旋轉方向、發球區側別）在這裡現形。比對的狀態含體力、serve_attempt 與 court_surface。
  ```

  28. Was:

  ```
  - 門檻量完由 architect 提案、product-owner 鎖定。超標時修正手段只限 rules 表既有欄位（發球球速上限、深度、橫向落點、球速上限、觸及範圍、距網下限），不加新規則（網前禁區、截擊懲罰、第二發、let），不私改 D22。
  ```

  Now:

  ```
  - 新規則下重跑（D65(4)）：各 bot 另記雙發失誤占比與體力降到 0 的次數；場長仍對照 vision §2 的 5–8 分鐘，處理照 §6.6。
  - 門檻量完由 architect 提案、product-owner 鎖定。超標時修正手段只限 rules 表既有欄位（發球球速上限含第二發、深度、橫向落點、發球偏差係數、球速上限、觸及範圍、距網下限），不加新規則（網前禁區、截擊懲罰、let），不私改 D22。
  ```

  29. Was:

  ```
  房數與規模依 A9 的 1000 同時在線（約 500 間 1v1 房）。
  ```

  Now:

  ```
  房數與規模依 1000 同時在線（約 500 間 1v1 房，D9）。
  ```

  30. Was:

  ```
  | 參考接球員反應延遲 R | architect 與 skeptic | 灰盒實測（§9.3） |
  ```

  Now:

  ```
  | 參考接球員反應延遲 R | architect 與 skeptic | 設計值推導，寧慢勿快（§9.3，D68(2)）；architect 提案 21 tick |
  | S_ball 起始值 | 由 §11 步驟 2 的選法決定 | bot 掃描（D68(1)） |
  ```

  31. Was:

  ```
  | 本文件的起始值：寬容帶 w、reach_inset、Late 上旋淨空下限、N_stuck、事件數上限、預設站位、發球站位範圍 | architect | M0 全掃描與重放後隨 rules_version 凍結 |
  ```

  Now:

  ```
  | 本文件的起始值：寬容帶 w、reach_inset、Late 上旋淨空下限、N_stuck、事件數上限、預設站位、發球站位範圍、分場地反彈表、體力數值、第二發球速上限、發球偏差係數、serve_fault_reset | architect | M0 全掃描與重放後隨 rules_version 凍結 |
  ```

  32. Was:

  ```
  - **A7**：不含雙發失誤、體力條與多場地。要第二發，用預留欄位改表升版，並重估場長與首場賽制。
  - **A9**：1000 指同時在線玩家數，用於 §13.4。可達性的單程延遲 d 與它無關。
  - **A10**：簡化計分被接受。若不成立，計分欄位與規則表要改，黃金重播全部重生。
  - **A11**：灰盒人員由團隊與 owner 指名的人湊出（§11）。
  - **風險**：校準前的數字都是起始值，M0 量測後可能改。懂網球的玩家看不到平分與搶七（D26）。M0 灰盒測試者是熟手，S_ball 起始值只是暫定（D27）。
  ```

  Now:

  ```
  - **調校值沒有外部依據**：三種場地、體力、第二發與發球偏差的數值都是調校值，手感由 M1 試玩判斷；硬地的落球測試是唯一的外部對照（D65）。
  - **R 與 S_ball 不是人類量測**：可達性綠燈只代表在設計值 R 下可達；S_ball 起始值只來自 bot（D68）。M1 第一輪有人類反應資料時以新決定重鎖。
  - **體力**：首場新手可能常把體力用盡；M1 本機日誌記錄，若大量發生由 product-owner 另開新決定（D65(2)）。
  - **風險**：校準前的數字都是起始值，M0 量測後可能改。懂網球的玩家看不到平分與搶七（D26）。上旋發球永不失誤，風險回報的差別集中在平擊與切削。
  ```

  33. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A7–A11 逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、體力與三種場地的數值是未經量測的起始值
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、體力與三種場地的數值是未經量測的起始值
  ```

  34. Was:

  ```
  先贏 4 局。每局先拿 4 分，顯示 0/15/30/40。3–3 一分決勝，由發球方從右側發（取消接球方選邊）。局數 3–3 時第 7 局定勝負，無搶七。每局換發球方，v1 不換邊（對稱場、無風、鏡頭各在自己底線後）。每局從右發球區開始，之後逐分在右、左發球區輪流，對角發球（A10）。
  ```

  Now:

  ```
  先贏 4 局。每局先拿 4 分，顯示 0/15/30/40。3–3 一分決勝，由發球方從右側發（取消接球方選邊）。局數 3–3 時第 7 局定勝負，無搶七。每局換發球方，v1 不換邊（對稱場、無風、鏡頭各在自己底線後）。每局從右發球區開始，之後逐分在右、左發球區輪流，對角發球（D26(4)）。
  ```

  35. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、體力與三種場地的數值是未經量測的起始值
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 逐條對照；賽制、先發、發球與第二發的規則、體力的消耗與效果數值、場地的玩法意圖改由 docs/product/ 定義，本文件只留模擬的實作，docs/product/ 是否已寫入這些內容未在這次對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、發球偏差與三種場地反彈的數值是未經量測的起始值
  ```

  36. Was:

  ```
  | 體力小條、發球失誤與雙發失誤的畫面與文案 | docs/ux |
  ```

  Now:

  ```
  | 體力小條、發球失誤與雙發失誤的畫面與文案 | docs/ux |
  | 賽制（勝利條件、決勝分、發球方與發球區的輪替、換邊）、先發規則、發球與第二發的規則、體力的消耗與恢復數值及效果、各場地的玩法意圖與各模式可選的場地、各球種的風險與回報 | docs/product/（product-owner 撰寫） |
  ```

  37. Was:

  ```
  | 遙測事件與欄位（含 D20 的計數）、本機日誌、N0–N3 網路條件、bot 腳本 | docs/qa |
  ```

  Now:

  ```
  | 遙測事件與欄位（含 D20 的計數） | 契約程式碼（位置在 docs/engineering/architecture.md），docs/qa 只引用 |
  | 本機日誌、N0–N3 網路條件、bot 腳本 | docs/qa |
  ```

  38. Was:

  ```
  - 規則包含第二發與雙發失誤、體力、三種場地（D65），不含換邊、搶七、平分制、let；計分採簡化賽制（D26(4)）。這是「兩者取平衡」的落點：球的飛行與規則求真，擊球決策走街機。
  ```

  Now:

  ```
  - 規則的範圍與賽制定義在 docs/product/（D26(4)、D65），本文件只寫模擬如何實作。「兩者取平衡」在模擬裡的落點：球的飛行與規則求真，擊球決策走街機（D26(1)）。
  ```

  39. Was:

  ```
  - 設計意圖：紅土摩擦大，反彈後水平速度降得多、出射角較陡；草地摩擦小、彈得低、球較快。順序由 §13.1 的自洽測試鎖住，手感沒有外部依據。
  - 房碼局由房主選，對 AI 由玩家選；休閒自動配對與排位固定 hard，隱藏評分不分場地。
  ```

  Now:

  ```
  - 各場地的玩法意圖，與各模式可選哪種場地，定義在 docs/product/（D65(3)）。上表的相對順序由 §13.1 的自洽測試鎖住，手感沒有外部依據。
  ```

  40. Was:

  ```
  ### 6.2 計分
  
  先贏 4 局。每局先拿 4 分，顯示 0/15/30/40。3–3 一分決勝，由發球方從右側發（取消接球方選邊）。局數 3–3 時第 7 局定勝負，無搶七。每局換發球方，v1 不換邊（對稱場、無風、鏡頭各在自己底線後）。每局從右發球區開始，之後逐分在右、左發球區輪流，對角發球（D26(4)）。
  ```

  Now:

  ```
  ### 6.2 計分
  
  賽制（每場與每局的勝利條件、決勝分、發球方與發球區的輪替、換邊）定義在 docs/product/（D26(4)），本文件不重寫。模擬側：比分、局數、發球方與發球區由模擬持有並進狀態雜湊；賽制的參數由 rules 表承載，值以 rules 表為準；決勝分輸出 is_deciding_point（§6.4）。
  ```

  41. Was:

  ```
  ### 6.3 先發
  
  首局發球方由 match_seed 決定。沒帶連結的首場固定 AI 先發，第 2 局輪到玩家，再來一場換人先發；其他模式照 match_seed（D29）。首場 AI 先發時，AI 在第 1、3、5、7 局發球，含定勝負的第 7 局。這項在 §13.3 的先發方數字出來前標「暫定」，改法由 product-owner 決定；它不算 vision §2「各模式相同」的例外。
  ```

  Now:

  ```
  ### 6.3 先發
  
  首局發球方由 rules 欄位 first_server 決定（D29(5)）；先發規則（哪些模式照 match_seed、首場與再來一場的先發）定義在 docs/product/。先發規則的公平性由 §13.3 的先發方數字檢驗；數字出來前首場的先發規則標「暫定」，改法由 product-owner 決定。
  ```

  42. Was:

  ```
  每位球員一個體力值 st，由模擬持有，進狀態雜湊與完整快照，不用 PRNG。數值全是固定起始值，不是 M1 旋鈕。
  
  | 項目 | 值 | 類別 |
  |---|---|---|
  | 範圍與開場 | 0–1000，開場 1000 | 調校值 |
  | 高速移動 | 水平速度 > 4.8 m/s（最高速的 0.8 倍）時每 tick −1；撲球位移期間不另計 | 調校值 |
  | 揮拍 | 每次揮拍（含發球、截擊、揮空）−15；撲球 −60，不另計揮拍 | 調校值 |
  | 低速恢復 | 水平速度 ≤ 1.8 m/s 時每 tick +0.5 | 調校值 |
  | 每分結束的重置段 | +200 | 調校值 |
  | 局與局之間 | 回到 1000 | 調校值 |
  | 效果 | 倍率 m = 0.85 + 0.15·min(1, st/400)，乘在最高速與反向加速度上 | 調校值 |
  
  - 下限 0.85：體力用盡時最高速 5.1 m/s，角色不會停住。
  - 效果只有上表一項。體力不碰接觸 tick、判定窗口、球速與撲球位移，這些綁定 D2 與 §8。
  ```

  Now:

  ```
  每位球員一個體力值 st，由模擬持有，進狀態雜湊與完整快照，不用 PRNG。消耗與恢復的來源與數值、效果曲線與下限定義在 docs/product/（數值由 architect 提案，D65(2)）；實作後的值以 rules 表為準，是固定起始值，不是 M1 旋鈕。
  
  - 效果只乘在最高速與反向加速度上（§7.1），下限不得讓角色停住。體力不碰接觸 tick、判定窗口、球速與撲球位移，這些綁定 D2 與 §8。
  ```

  43. Was:

  ```
  預測擊中與判定結果不一致的計數見 D20（docs/qa），閾值 M0 量測後定。
  ```

  Now:

  ```
  預測擊中與判定結果不一致的計數見 D20（遙測 schema 以契約程式碼為準），閾值 M0 量測後定。
  ```

  44. Was:

  ```
  吊球鍵發球當上旋（controls §6）。發球欄是第一發，第二發的上限見 §10。起始自旋 ω_s（rad/s）：上旋 +220、平擊 +30、切削 −150、吊球 +100。以上皆為調校值。風險與回報是設計出來的：上旋最安全，平擊最快但淨空小、k 大 50%，切削慢且低，吊球約 2.3 s、用來重置。預期地面球每擊約 1.2–1.5 s、到達對方時剩 11–15 m/s（估算）。
  ```

  Now:

  ```
  吊球鍵發球當上旋（controls §6）。發球欄是第一發，第二發的上限見 §10。起始自旋 ω_s（rad/s）：上旋 +220、平擊 +30、切削 −150、吊球 +100。以上皆為調校值。各球種的風險與回報的設計定義在 docs/product/。預期地面球每擊約 1.2–1.5 s、到達對方時剩 11–15 m/s（估算）。
  ```

  45. Was:

  ```
  ## 10. 發球
  
  | 項目 | 規則 |
  ```

  Now:

  ```
  ## 10. 發球
  
  發球與第二發的規則（何謂發球失誤、第二發與雙發失誤的歸屬、自動發球與發球計時的關係、雙發失誤風險落在哪些球種）定義在 docs/product/（D22、D65(1)），本文件不重寫。下表是模擬的實作：拋球物理、零點、判定的幾何、欄位、時序與發射器參數。
  
  | 項目 | 實作 |
  ```

  46. Was:

  ```
  | 發球失誤 | 第一次落地不在對角發球區（球心距發球區線外緣 ≤ r 算界內，同 §4.3），或發球碰網（無 let）。發球期間的界外與下網由本列判，不走 §6.1 的四條（D65(1)） |
  ```

  Now:

  ```
  | 發球失誤的判定 | 第一次落地點以 §4.3 的判法（球心距發球區線外緣 ≤ r 算界內）判是否在對角發球區；碰網以 §4.3 的掃掠測試判。發球期間的界外與下網由本列判，不走 §6.1 的四條（D65(1)）；失誤輸出 serve_fault 事件（§6.4） |
  ```

  47. Was:

  ```
  | 第二發 | 第一發失誤後經短重置段（serve_fault_reset，起始 60 tick），雙方回到發球站位，同一發球者在同一發球區重新拋球，serve_attempt=2；發球計時從短重置段結束重新起算（D6）。第二發失誤即雙發失誤，接球方得分（point_end_reason=double_fault） |
  ```

  Now:

  ```
  | 第二發 | 第一發失誤後進短重置段（serve_fault_reset，起始 60 tick），雙方回到發球站位，serve_attempt=2；發球計時從短重置段結束重新起算（D6）。第二發失誤輸出 point_end_reason=double_fault（§6.4） |
  ```

  48. Was:

  ```
  - 以上皆為調校值、固定起始值。落點越靠邊角，同樣的 e 越早落出發球區，所以雙發失誤的風險只落在平擊、切削與邊角落點的晚按，首場只教上旋的新手不會因此連續失分。各落點從第幾 tick 起失誤是由 controls 表 A／B 的窗口推得的導出量，由全掃描記錄，不另寫。
  ```

  Now:

  ```
  - 以上皆為調校值、固定起始值。各落點從第幾 tick 起失誤是由 controls 表 A／B 的窗口推得的導出量，由全掃描記錄，不另寫。
  ```

  49. Was:

  ```
  | 體力 | 倍率不低於 0.85；同一輸入在不同體力下接觸 tick、等級與出球速度相同；局間回到 1000 | 自洽 |
  ```

  Now:

  ```
  | 體力 | 倍率不低於 rules 表的下限；同一輸入在不同體力下接觸 tick、等級與出球速度相同；局間回到 rules 表的開場值 | 自洽 |
  ```

  </details>

- `docs/engineering/work-list.md` (architect): 52 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-09，與 docs/decisions.md 的 D1–D64、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  2. Was:

  ```
  - M0 切到票（§5）。M1 以後只列 epic（§7），前一關出口後才切票，因為 M0 的 N3 結果可能改變傳輸（D1、D35）。
  - 順序只依依賴圖，不排日期，不把票數換算成工期，也不用票數回報進度（A4）。人力未知；一人時順序不變，α 較晚到。
  - 沒有要 owner 回答的事。owner 側資源（§3）各有預設，除 CI runner 外不擋任何 M0 工程票。
  - M0 的綠燈與 α 只證明兩端模擬一致，不證明好玩。M0 期間進度不報成「可玩」；gate 報告表頭照 D56 分「機器打得完」與「新手打得完」兩行，後者在 M1 試玩前寫「未測」。「好玩」最早的證據是 M1 的 12 人試玩（D1、D57）。
  ```

  Now:

  ```
  - M0 切到票（§5），可玩預覽也在票表（§4.3、§5.11）。M1 以後只列 epic（§7）。M1 在 WL-02、WL-03、WL-06 合併後就開工並切票（D67(4)）；M2 以後在前一關出口後才切票，因為 M0 的 N3 結果可能改變傳輸（D1、D35）。
  - 順序只依依賴圖，不排日期，不把票數換算成工期，也不用票數回報進度（A4）。唯一的日期是可玩預覽：owner 要求 2026-12-14 交付（D67(2)）。實作者全為 Agent，素材也由 agent 走腳本管線產出（D67(1)）；票表在一個或多個實作者下都成立，平行度只影響到達的早晚。
  - 沒有要 owner 回答的事；未答的問題不擋工，各假設依預設開工（D67(5)）。owner 側資源（§3）各有預設，除 CI runner 外不擋任何 M0 工程票。
  - M0 的綠燈與 α 只證明兩端模擬一致，不證明好玩。可玩預覽可報成可玩，但標明預覽，它不是任何關卡的通過（D67(2)）。gate 報告表頭照 D56 分「機器打得完」與「新手打得完」兩行，後者在 M1 試玩前寫「未測」。「好玩」最早的證據是 M1 的 12 人試玩；沒有人就是「未測」，該模式不開（D1、A8、A20）。
  ```

  3. Was:

  ```
  1. 每張票有編號、型、套件（ci、sim、protocol、net、client、server、bots、assets、docs 九選一）、依賴、完成、服務。依賴欄的數字是 WL 編號。
  ```

  Now:

  ```
  1. 每張票有編號、型、套件（ci、sim、protocol、net、client、server、bots、assets、docs 九選一）、依賴、完成、服務。依賴欄寫 WL 編號（省略 WL- 前綴）。插在既有票之間的票以字母後綴編號（如 35a），「更早」以表中位置為準。
  ```

  4. Was:

  ```
  | CI runner：Chromium、Firefox、ARM64（Node 與 Chromium）（A22） | 沒有 CI 先補建（WL-00）；缺 ARM64 時 WL-04 記未測 | WL-06 起碰 sim 算術的票不開；不碰 sim 算術的票照做 |
  | 基準機 Intel Iris Xe（A15） | WL-60 未測；不能鎖 JS 預算，也不能依實測決定搬 Worker | 不擋 M0；M1 的流暢度與首載沒有實測值，M1 不通過（D42(3)） |
  | 網域與雲端帳號（A14） | WL-75 未測；成本表只用 sim 與本機協定數字並標估算 | 不擋 M0；M2 開工前必須有，否則不開 M2 |
  | echo 端點與亞洲玩家（A13） | WL-25 未測；N3 維持「合成、暫定」；覆蓋率只寫上限 | 不擋 M0；M2 開工前仍須定區域（暫定） |
  | 灰盒試打人員（A11） | WL-67 做不成；S_ball 只用 WL-64 的結果並標「暫定」 | 不擋 M0；R 的缺口見 §9 |
  | Meshy 額度與 Kimodo（A16） | WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；WL-19 見 §9 |
  | 試玩與觀察員（A8）、內測讀數者（A19）、紀錄保留（A21）、伺服器預算（A12） | 各自預設見該假設 | M1 以後的關卡；不在 M0 票內 |
  ```

  Now:

  ```
  | CI runner：Chromium、Firefox、ARM64（Node 與 Chromium）（A22） | 預設取得得到（D67(5)）。沒有 CI 先補建（WL-00）；缺 ARM64 時 WL-04 記未測，不以放行代替 | WL-06 起碰 sim 算術的票不開，可玩預覽也不開；不碰 sim 算術的票照做 |
  | 基準機（A15） | 目前使用的筆電就是基準機；agent 在 WL-60 前讀 GPU 型號與螢幕更新率記入 docs/product。型號不是 Intel Iris Xe 時 WL-60 未測，不以其他顯卡代替；不能鎖 JS 預算，也不能依實測決定搬 Worker | 不擋 M0；M1 的流暢度與首載沒有實測值，M1 不通過（D42(3)） |
  | 網域與雲端帳號（A14） | M2 開工前才提供。TLS 與反向代理路徑的協定負載在 M2 壓測，標「M2 前沒被測過」；成本表只用 sim 與本機協定數字並標估算；雲端探針等有帳號才跑（D69(3)） | 不擋 M0；M2 開工前沒有就不開 M2 |
  | Meshy 額度與 Kimodo（A16） | agent 自行產出 3 段揮拍並判定骨架相容性；產不出來時 WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；可玩預覽改用灰盒膠囊；WL-19 見 §9 |
  | 12 人試玩（A8、A20）、內測讀數者（A19）、紀錄保留（A21） | 各自預設見該假設；沒有人就是「未測」，該模式不開（D67(5)） | M1 以後的關卡；不在 M0 票內 |
  ```

  5. Was:

  ```
  第 4 件 WL-11；第 5 件 WL-45；第 6 件 WL-70 與 WL-72。
  ```

  Now:

  ```
  第 4 件 WL-11；第 5 件 WL-45；第 6 件 WL-70 與 WL-72。
  
  可玩預覽（§4.3）不經 RTT 估計器、回溯執行器與 N 路線：它的依賴閉包是 G0、sim 規則核心、完整物理與發射器、判定與類型、灰盒完整操作、AI 控制器、伺服器房間迴圈與 loopback（WL-85）。第二發、體力與場地欄位（WL-35a、35b、35c）在 rules_version 凍結前合併，不擋預覽與 α。
  ```

  6. Was:

  ```
  - 第一個給外部玩家玩的版本是 M1。
  ```

  Now:

  ```
  - 第一個給外部玩家玩的版本是 M1。
  
  ### 4.3 可玩預覽
  
  可玩預覽回答「owner 在 2026-12-14 能不能玩到真的東西」（D67(2)）。它不是關卡，不是任何出口條件的通過，也不是 M1。
  
  | 含 | 未含 |
  |---|---|
  | 單打對 AI（Easy、Normal）；本機迴路連同一份 sim（D48(4)）；硬地；完整物理、四球路、方向瞄準、落點預覽圈、計分、每分結束詞；go/no-go 已過且動畫執行期已合併時用角色，否則灰盒膠囊 | 線上、房碼、配對、排位、雙打；紅土與草地；交付時還沒合併的第二發、體力與其他功能 |
  
  - 預覽是真的：真 sim、真物理、真計分、真輸入。做不到的寫「未含」，不用示意動畫或假畫面代替。
  - 「品質 80%」不寫進任何完成條件。品質以已定的放行列為準（D2、D3、D42、D47），沒量到的列寫「未測」，不寫達標，也不為預覽降任何門檻（D67(3)）。
  - 可報成可玩，但標明預覽；gate 報告照 D56 分兩行，並列出「未含」。
  - 手感結論標「暫定，待 M0 連線驗證」（D1）。
  ```

  7. Was:

  ```
  重播檔表頭帶 lag_policy 與 clock 種類；雙打球權、court_mode、serve_attempt、toss_tick 欄位預留；契約頁與 architecture.md（契約程式碼位置）合併 | D1(c)、D4、D22、D26(1)、D48(4) |
  ```

  Now:

  ```
  房間參數帶 court_surface；重播檔表頭帶 lag_policy 與 clock 種類；雙打球權與 court_mode 欄位預留；serve_attempt、toss_tick、每位球員的體力與 court_surface 進 sim 狀態型別；契約頁與 architecture.md（契約程式碼位置）合併 | D1(c)、D4、D22、D26(1)、D48(4)、D65 |
  ```

  8. Was:

  ```
  contact_frame 算法對人工標註的誤差（超標改算法並記錄，不刪檢查）；輸出帶 lock_id；A16 不成立記未測 | D1、D28(1)、D44(2)、D45(3) |
  ```

  Now:

  ```
  contact_frame 算法對人工標註的誤差（超標改算法並記錄，不刪檢查）；輸出帶 lock_id；3 段揮拍由 agent 用 Meshy 與 Kimodo 自行產出並判定骨架相容性（A16），產不出來記未測 | D1、D28(1)、D44(2)、D45(3) |
  ```

  9. Was:

  ```
  ### 5.4 N 路線設定、α 首跑與區域樣本
  ```

  Now:

  ```
  ### 5.4 N 路線設定、α 首跑與區域
  ```

  10. Was:

  ```
  | WL-24 | 工程 | server | 00 | echo 端點小工具：東京、香港、新加坡各一個 WS echo 端點，加一頁讓玩家在自己的瀏覽器跑 60 秒並回報 RTT p50／p90、jitter p95、最長靜默間隔；覆蓋率門檻讀設定值。排在 WL-22 之前備好，WL-22 不依賴它 | D40(4)、D57(4) |
  | WL-25 | 量測 | docs | 24 | 真實樣本回收（owner 轉發連結；PO 在 docs/product 記人數與地區，標「不是玩家分布資料」）；沒有樣本停在未測 | D40(4)、A13 |
  | WL-26 | 決定 | docs | 25 | 區域選定（PO，M2 開工前，不是 M0 出口條件）；沒有樣本時只用雲端探針排候選並標暫定 | D9(3)、D40(4) |
  ```

  Now:

  ```
  | WL-24 | 量測 | docs | — | 區域候選排序：東京、香港、新加坡以公開量測點排序，有雲端帳號後加雲端探針；記 RTT p50／p90、jitter p95，覆蓋率記 ≤配對門檻（讀設定值）與 ≤100 ms，只寫成上限，標「暫定、高估」；不是玩家量測，不供 N3 校正 | D69(2)、D9(3) |
  | WL-26 | 決定 | docs | 24 | 區域選定（PO，M2 開工前，不是 M0 出口條件），標暫定；第一份真實 RTT 與 jitter 來自 M2 內測的伺服器端量測（§7），顯示 N3 低估時走新決定、依 D2 順序處理 | D9(3)、D69(2) |
  ```

  11. Was:

  ```
  | WL-35 | 工程 | sim | 32 | 方向對應：兩邊鏡頭、兩個發球區、每個發球落點與地面瞄準，「左」一律落在該玩家畫面左側；雙胞胎：一個發球區的內外不翻必紅 | D31(3) |
  ```

  Now:

  ```
  | WL-35 | 工程 | sim | 32 | 方向對應：兩邊鏡頭、兩個發球區、每個發球落點與地面瞄準，「左」一律落在該玩家畫面左側；雙胞胎：一個發球區的內外不翻必紅 | D31(3) |
  | WL-35a | 工程 | sim | 30, 33 | 第二發與雙發失誤（spec §10）：發球失誤＝第一次落地不在對角發球區或發球碰網；同一發球者重新拋球發第二發（serve_attempt=2）；雙發失誤判接球方得分（point_end_reason=double_fault），第一發失誤輸出 serve_fault 事件；發球偏差與第二發球速上限照 spec §10；WL-30 的全掃描加發球列，上旋發球（含自動發球）任一等級、兩個發球區、第一與第二發都不產生發球失誤；WL-33 的活性掃描加雙發失誤路徑，第二發在 N_stuck 內恰有一個 point_end_reason；雙胞胎：上旋晚按會落出發球區的 build 必紅 | D65(1)(4)、D30(1)、D31(1) |
  | WL-35b | 工程 | sim | 32, 34 | 體力（spec §7.3）：模擬持有、不用 PRNG、進狀態雜湊與完整快照；消耗只有高速移動、撲球、揮拍；倍率只乘最高速與反向加速度，不低於下限；WL-34 的位元鏡像含體力；參數化測試：同一輸入在不同體力下接觸 tick、等級與出球速度相同，雙胞胎：體力改變接觸 tick 的 build 必紅 | D65(2)(4) |
  | WL-35c | 工程 | sim | 27, 34 | 場地欄位（spec §5.4）：court_surface 進 rules、狀態雜湊與房間參數，預設 hard；分場地反彈表；hard 的值與既有黃金雜湊不變（宣告不重生）；場地相對順序的自洽測試；WL-34 的位元鏡像含 court_surface | D65(3) |
  ```

  12. Was:

  ```
  | WL-60 | 量測 | client | 58 | 基準機量測（A15）：handler p50／p99、rAF 間隔、JS 每幀、按鍵到前揮毫秒；沒有基準機停在未測；不當放行條件 | D42(3)、D43(1)、D44(1) |
  ```

  Now:

  ```
  | WL-60 | 量測 | client | 58 | 基準機量測（A15）：量測前讀 GPU 型號與螢幕更新率記入 docs/product，型號不是 Intel Iris Xe 時停在未測，不以其他顯卡代替；handler p50／p99、rAF 間隔、JS 每幀、按鍵到前揮毫秒；不當放行條件 | D42(3)、D43(1)、D44(1) |
  ```

  13. Was:

  ```
  | WL-63 | 工程 | bots | 32, 33 | bot 名單與錦標賽（純 sim）：每個 bot 在 spec §13.3 寫明回答的問題，沒有問題的不跑，新增須換掉一個，名單檔與 spec 表由 L0 比對；輸出：難度階梯、每分擊球數與場長估算、單一腳本策略、狂按 bot 的硬直陷阱、「按後與不按後落點分布相同」 | D29(1)、D23 |
  | WL-64 | 量測 | bots | 31, 63 | S_ball bot 校準步驟 1：每分擊球數調進 spec §11 的估算帶，最多一次；改完重跑全掃描、黃金重播與錦標賽 | D27(4) |
  | WL-65 | 量測 | bots | 63 | 先發方優勢與零誤差掃描：瞄準 bot 對自己只差 first_server，場數、反應延遲掃描與量測項依 spec §13.3，含零誤差點與固定 Perfect 發球；新手 bot 對 Easy 的來回長度與失分原因分佈 | D29 |
  ```

  Now:

  ```
  | WL-63 | 工程 | bots | 32, 33 | bot 名單與錦標賽 harness（純 sim）：每個 bot 在 spec §13.3 寫明回答的問題，沒有問題的不跑，新增須換掉一個，名單檔與 spec 表由 L0 比對；Easy、Normal、Hard 的 AI 控制器是 sim 狀態到輸入的純函數，與真人走同一輸入路徑，單機 loopback 用同一份；在當時已合併的規則上跑完並印出 WL-65 的各項輸出 | D29(1)、D23 |
  | WL-63a | 決定 | docs | — | 參考接球員反應延遲 R：architect 與 skeptic 各附推導提案（spec §9.3），寧慢勿快，PO 鎖定，標「調校值、非人類量測」；M1 第一輪日誌有人類反應資料時以新決定重鎖 | D68(2)、D30(3) |
  | WL-64 | 量測 | bots | 31, 35a, 35b, 63 | S_ball bot 校準步驟 1：在新規則下把每分擊球數調進 spec §11 的估算帶，最多一次；改完重跑全掃描、黃金重播與錦標賽 | D27(4)、D65(4) |
  | WL-65 | 量測 | bots | 35a, 35b, 63, 63a | 新規則下的錦標賽量測：難度階梯、每分擊球數與場長估算、單一腳本策略、狂按 bot 的硬直陷阱、「按後與不按後落點分布相同」；先發方優勢與零誤差掃描（瞄準 bot 對自己只差 first_server，場數、反應延遲掃描與量測項依 spec §13.3，含零誤差點與固定 Perfect 發球）；新手 bot 對 Easy 的來回長度與失分原因分佈；各 bot 的雙發失誤占比與體力降到 0 的次數 | D29、D23、D65(4) |
  ```

  14. Was:

  ```
  | WL-67 | 量測 | client | 57, 64 | 灰盒試打：人數與條件依 spec §11，只在 N0，沒有通過數字，不是 M0 出口條件，結論標「暫定，待 M1 新手試玩」；量參考接球員反應 R；A11 不成立只用 WL-64 | D27(4)、D30(3) |
  | WL-68 | 決定 | docs | 67 | S_ball 起始值（在 WL-31 區間內）與 R 鎖定：S_ball 由 architect 與 PO；R 由 architect 與 skeptic 提案，PO 鎖定 | D27、D30(3) |
  | WL-69 | 工程 | sim | 31, 32, 68 | 可達性 CI：參考接球員自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級及地面球速表最快一檔，須在球到零點前進入觸及範圍；S_ball 區間兩端各跑一次；單程延遲讀 D16 的配對門檻設定值；Perfect 發球只量測。R 鎖定前狀態是未測，不用暫編的 R | D30(3)、D61(2) |
  ```

  Now:

  ```
  | WL-67 | 量測 | bots | 63a, 64 | S_ball 起始值掃描（spec §11 步驟 2）：在 WL-31 的容許區間內，選使新手 bot（反應延遲用 WL-63a 的 R）對 Easy 的每分擊球數落在 5–8 估算帶、且 Normal AI 平均每分合法擊球 ≥5 的值，多個值都符合時取符合者所成區間的中點；標「暫定，待 M1 新手試玩」，量測完成時記入 decisions | D27(4)、D68(1)、D62(3) |
  | WL-69 | 工程 | sim | 31, 32, 35a, 35b, 63a | 可達性 CI（硬地）：參考接球員以滿體力自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級（第一與第二發）及地面球速表最快一檔，須在球到零點前進入觸及範圍；S_ball 區間兩端各跑一次；單程延遲讀 D16 的配對門檻設定值；Perfect 發球與體力用盡時只量測。R 鎖定前狀態是未測，不用暫編的 R | D30(3)、D61(2)、D65(2) |
  | WL-69a | 工程 | sim | 35a, 35b, 35c, 69 | 紅土結構測試：發射器全掃描（含 Late 上旋與發球列）、活性、位元鏡像、可達性（S_ball 區間兩端）以 court_surface=clay 跑，自己的黃金重播檔進版控；獨立紅綠，不擋 M0 出口，也不影響其他場地；沒過不在 M1 組建啟用，不降標 | D65(3)、D61 |
  | WL-69b | 工程 | sim | 35a, 35b, 35c, 69 | 草地結構測試：同 WL-69a，court_surface=grass | D65(3)、D61 |
  ```

  15. Was:

  ```
  | WL-73 | 工程 | server | 48, 70 | 多房負載 harness：單一行程多房跑真實協定（房數為參數，起始值依 D40(1)），
  ```

  Now:

  ```
  | WL-73 | 工程 | server | 48, 70 | 多房負載 harness：在本機與自架機器上，單一行程多房跑真實協定（房數為參數，起始值依 D40(1)），
  ```

  16. Was:

  ```
  時間戳落在 tick 邊界 ±1 ms | D40(3) |
  | WL-75 | 量測 | server | 73 | 協定負載走部署時的 TLS 與反向代理路徑（A14）；沒有網域與雲端帳號停在未測，併入 M2 前壓測 | D40(1) |
  ```

  Now:

  ```
  時間戳落在 tick 邊界 ±1 ms | D40(3) |
  ```

  17. Was:

  ```
  | WL-77 | 文件 | docs | 73 | 伺服器形狀與月成本表：公式為骨架（實例數 × 單價 + 出口流量 × 單價），美元數字審查時依當時報價填；含每場紀錄大小與保留成本；WL-75 未測時標估算；超出預算假設時 PO 把數字與可縮項交 owner，回覆前不縮 1000 | D40、D9、D55、A12 |
  | WL-78 | 決定 | docs | 77 | 每行程房數與備援數（PO，成本與爆炸半徑的取捨）；伺服器 sim 預算與壓測門檻（architect 提案、PO 鎖定） | D9(4)、D32(3)、D40(2) |
  ```

  Now:

  ```
  | WL-77 | 文件 | docs | 73 | 伺服器形狀與月成本表：列出能同時過 1000 同時在線與全部放行值的形狀；公式為骨架（實例數 × 單價 + 出口流量 × 單價 + 儲存），美元數字審查時依當時報價填；比較項：備援數（可到 0）、每行程房數、自管嵌入式儲存對託管 Postgres、D55 保留期；只用 sim 與本機協定數字，標估算；STUN／TURN 只在 D35 第 2 列逼出換傳輸時才列 | D40、D9、D55、D69(1) |
  | WL-78 | 決定 | docs | 77 | PO 鎖定月成本最低的形狀（每行程房數、備援數、儲存形式、保留期），不等 owner；沒有任何形狀同時過 1000 與放行值時才交 owner；伺服器 sim 預算與壓測門檻（architect 提案、PO 鎖定） | D9(4)、D32(3)、D40(2)、D69(1) |
  ```

  18. Was:

  ```
  | WL-80 | 工程 | sim | 19, 31, 44, 66, 68 | rules_version 在 M0 出口一次升版並凍結；這是已預告的重生，宣告第一個分歧 tick 與原因，新檔跨引擎雜湊相同 | D26(5)、D60(3) |
  | WL-81 | 文件 | docs | 12, 25, 36, 38, 39, 40, 41, 42, 43, 44, 45, 46, 51, 55, 60, 62, 67, 69, 71, 72, 74, 75, 76, 78, 80 | M0 出口審查包：D1(a)–(d) 逐項附證據或寫「未測」；D2 鎖定值；D35(4) 成本表；D49 的擋關卡項；gate 報告表頭兩行 | D1、D2、D49、D56 |
  ```

  Now:

  ```
  | WL-80 | 工程 | sim | 19, 31, 35a, 35b, 35c, 44, 66, 67 | rules_version 在 M0 出口一次升版並凍結，分場地表、體力數值、第二發球速上限與發球偏差一起凍結；這是已預告的重生，宣告第一個分歧 tick 與原因，新檔跨引擎雜湊相同 | D26(5)、D60(3)、D65 |
  | WL-81 | 文件 | docs | 12, 36, 38, 39, 40, 41, 42, 43, 44, 45, 46, 51, 55, 60, 62, 67, 69, 71, 72, 74, 76, 78, 80 | M0 出口審查包：D1(a)–(d) 逐項附證據或寫「未測」；D2 鎖定值；D35(4) 成本表；D49 的擋關卡項；TLS 與反向代理寫「M2 前沒被測過」；gate 報告表頭兩行 | D1、D2、D49、D56 |
  ```

  19. Was:

  ```
  | WL-82 | 決定 | docs | 81 | M0 出口審查：PO 決定 D2 的判定時鐘方案、N2 與 N3 不達標的處理、RTT 上限設定值、是否搬 Worker，理由記入 docs/decisions.md。N2 不達標延後 M2，N3 依 D35 處理表 | D2、D35、D43(6) |
  ```

  Now:

  ```
  | WL-82 | 決定 | docs | 81 | M0 出口審查：PO 決定 D2 的判定時鐘方案、N2 與 N3 不達標的處理、RTT 上限設定值、是否搬 Worker，理由記入 docs/decisions.md。N2 不達標延後 M2，N3 依 D35 處理表 | D2、D35、D43(6) |
  
  ### 5.11 可玩預覽
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-83 | 工程 | client | 09, 10 | 單機 loopback：RoomLoop 以虛擬時鐘與關閉的 LagPolicy 建構，不採 Worker；每個 rAF 最多前進的 tick 數與分頁隱藏時暫停依 client-architecture.md §6；重播表頭寫入 lag_policy 與 clock 種類；注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏：沒有任何一分作廢、server_lag 為 0、恢復時 sim tick 等於隱藏時 | D48(4) |
  | WL-84 | 工程 | client | 12, 83 | loopback 與雙客戶端一致：同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑下 sim 雜湊與事件串相同 | D48(4) |
  | WL-85 | 工程 | client | 57, 63, 83 | 可玩預覽（§4.3）：單打對 AI（Easy、Normal，難度參數用起始值，WL-66 鎖定後更新）走 WL-83 的 loopback，硬地；e2e：Playwright 以腳本化鍵盤事件對 Easy 打完一場，恰有一個終態、比分與 sim 一致；角色依 §4.3 的條件，否則灰盒膠囊；gate 報告分兩行並列「未含」，可報成可玩但標明預覽 | D67(2)(3) |
  ```

  20. Was:

  ```
  只列 epic，每項指向它服務的放行條件或決定。
  
  | 關卡 | epic | 依賴 | 服務 |
  |---|---|---|---|
  | M1 | 素材量產、asset-lint 全量與片段清單 | 14, 17, 18 | D45、D48(6)、D21、D28 |
  ```

  Now:

  ```
  M1 在 WL-02、WL-03、WL-06 合併後開工，不必等 M0 全部出口；M1 的放行仍須 M0 出口先通過（D67(4)）。M0 出口凍結 rules_version 與 S_ball 之前做的片段與 M1 組建，凍結後重驗：片段接觸幀驗收以凍結值為準，不過就由管線重生。只列 epic，每項指向它服務的放行條件或決定。
  
  | 關卡 | epic | 依賴 | 服務 |
  |---|---|---|---|
  | M1 | 素材量產、asset-lint 全量與片段清單；三種場地共用場地網格、只換 KTX2 貼圖，draw call 不變，放不進場景預算時先砍草地、再砍紅土 | 14, 17, 18 | D45、D48(6)、D21、D28、D65(3) |
  ```

  21. Was:

  ```
  | M1 | 單機對 AI 走 loopback，三難度 | 11, 66 | D1、D48(4)、D29 |
  | M1 | DOM 覆蓋層與繁中訊息資源表，只做 player-flow 標 M1 的列；案例編號表（skeptic） | docs/ux、docs/qa | D10、D15、D56 |
  | M1 | 遙測收集端、本機日誌匯出與取回程序、遺失率約定（architect 與 skeptic 在 M1 前定） | 05 | D17(3)、D25(4) |
  ```

  Now:

  ```
  | M1 | 單機對 AI 三難度，從可玩預覽擴充；對 AI 的場地選擇只列 WL-69a、WL-69b 綠的場地 | 66, 85 | D1、D48(4)、D29、D65(3) |
  | M1 | DOM 覆蓋層、兩個語言（zh-Hant、en）的訊息資源表與語言判讀，只做 player-flow 標 M1 的列；案例編號表（skeptic） | docs/ux、docs/qa | D10、D15、D56、D66 |
  | M1 | 體力小條（docs/ux）；本機日誌記體力降到 0 的次數 | 35b | D65(2) |
  | M1 | 遙測收集端；試玩組建的本機日誌自動上傳（失敗才給匯出）與上傳成功率；遺失率約定（architect 與 skeptic 在 M1 前定） | 05 | D17(3)、D25(4)、D68(3) |
  ```

  22. Was:

  ```
  | M1 | 文案機械檢查與完整一場的畫面斷言 | player-flow.md | D56 |
  ```

  Now:

  ```
  | M1 | 文案機械檢查與完整一場的畫面斷言，兩個語言各跑；英文版面不破版 | player-flow.md | D56、D66(3) |
  ```

  23. Was:

  ```
  | M1 | 試玩組建；單機試玩；人工項各一次（輸入法、薄膜鍵盤、基準機完整一場） | A8 | D1、D50(3) |
  | M2 | 配對器、房碼登記表、簽章票、registry_warming、房碼掃描腳本 | 26 | D41、D14、D34(4) |
  ```

  Now:

  ```
  | M1 | 試玩組建；單機試玩；人工項各一次（輸入法、薄膜鍵盤、基準機完整一場）；沒有 12 人寫「未測」，該模式不開 | A8、A20 | D1、D50(3)、D67(5) |
  | M2 | 開工前須有網域（含萬用字元憑證）與雲端帳號 | A14 | D69(3) |
  | M2 | 配對器、房碼登記表、簽章票、registry_warming、房碼掃描腳本；房主選場地 | 26 | D41、D14、D34(4)、D65(3) |
  ```

  24. Was:

  ```
  | M2 | 區域與成本定案；房間壓測；殺一個行程；bot soak 累計場數 | 26, 77, 78 | D9、D40(2)、D52 |
  | M2 | 重同步次數的閾值（PO 在試玩前鎖定）；連線 1v1 試玩；單打黃金重播進版控；每場紀錄保留 | 45, 73, 80 | D37(7)、D1、D26(7)、D55 |
  | M3a | 佇列、隱藏評分、token 單一狀態、RTT 門檻讀唯一估計器；配對器壓測；陌生人入口的我方終止列 | 08, 78 | D5、D13、D16、D52 |
  ```

  Now:

  ```
  | M2 | 區域（暫定）與成本定案；TLS 與反向代理路徑的協定負載（M2 前沒被測過）；房間壓測；殺一個行程；bot soak 累計場數 | 26, 73, 77, 78 | D9、D40(2)、D52、D69 |
  | M2 | 重同步次數的閾值（PO 在試玩前鎖定）；連線 1v1 試玩；單打黃金重播進版控；每場紀錄保留；內測伺服器端 RTT 與 jitter 是第一份真實樣本，N3 低估時走新決定 | 45, 73, 80 | D37(7)、D1、D26(7)、D55、D69(2) |
  | M3a | 佇列、隱藏評分、token 單一狀態、RTT 門檻讀唯一估計器；配對與排位固定硬地；配對器壓測；陌生人入口的我方終止列 | 08, 78 | D5、D13、D16、D52、D65(3) |
  ```

  25. Was:

  ```
  - M0 失控時，延後順序由 PO 決定並記錄理由：WL-75（標「M2 前沒被測過」）→ WL-79 → D49 的記錄項。不延後 WL-04、WL-37、WL-39 至 WL-43、WL-45，它們是 D1(a)(b) 的本體，延後等於放寬出口（D57(5)）。
  ```

  Now:

  ```
  - M0 失控時，延後順序由 PO 決定並記錄理由：WL-79 → D49 的記錄項；TLS 與反向代理量測屬 M2（D69(3)），不在此列。不延後 WL-04、WL-37、WL-39 至 WL-43、WL-45，它們是 D1(a)(b) 的本體，延後等於放寬出口（D57(5)）。
  - 第二發與體力（WL-35a、WL-35b）不延後，砍規則要重生所有重播（D65(4)）。紅土與草地（WL-69a、WL-69b）可獨立延後，先草地、再紅土（D65(3)）。
  ```

  26. Was:

  ```
  1. **R 的來源**：D30(3) 要 R 由灰盒量到，D61(2) 要鎖定前可達性（WL-69）是未測；A11 的預設只處理 S_ball，沒有處理 R。灰盒湊不到人時，WL-69 停在未測並擋 M0 出口審查的這一項。取得 R 的替代方式由 PO 以新決定提出，不用暫編值。
  2. **A16 不成立時**：
  ```

  Now:

  ```
  1. **可玩預覽卡在 G0**：預覽的依賴閉包經 G0（WL-04）；G0 沒過或沒有 ARM64 runner 時 sim 算術不開，預覽就沒有可玩的東西，不以假畫面或略過 G0 代替（D59、D67(5)）。交付時沒合併的部分寫「未含」。
  2. **R 是設計值**：WL-63a 鎖定的 R 不是人類量測，WL-69 的綠燈只代表在設計值下可達（D68(2)）。
  3. **A16 不成立時**：
  ```

  27. Was:

  ```
  3. **G0 是最大的單點風險**：sim 每一行算術取決於它（D59）。
  4. **N3 結果未知**：換傳輸的信令、STUN、TURN 與退回路徑現在估不出大小，不排進票表。WL-76 在出口審查前備好兩條路的成本，M0 出口審查可能因此拉長（D35(4)）。
  5. **WL-22 的結果為 0**：不得讀成 N3 沒問題（D63）。
  6. **團隊規模不明**：票表在一人與多人下都成立，只有 α 到達的早晚不同（A4）。
  ```

  Now:

  ```
  4. **G0 是最大的單點風險**：sim 每一行算術取決於它（D59）。
  5. **N3 結果未知**：換傳輸的信令、STUN、TURN 與退回路徑現在估不出大小，不排進票表。WL-76 在出口審查前備好兩條路的成本，M0 出口審查可能因此拉長（D35(4)）。
  6. **WL-22 的結果為 0**：不得讀成 N3 沒問題（D63）。
  7. **三種場地、體力與第二發沒有外部依據**：數值都是調校值；紅土與草地各自獨立紅綠，沒過的不開、不降標（D65(3)）。
  ```

  28. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  29. Was:

  ```
  - 順序只依依賴圖，不排日期，不把票數換算成工期，也不用票數回報進度（A4）。唯一的日期是可玩預覽：owner 要求 2026-12-14 交付（D67(2)）。實作者全為 Agent，素材也由 agent 走腳本管線產出（D67(1)）；票表在一個或多個實作者下都成立，平行度只影響到達的早晚。
  ```

  Now:

  ```
  - 順序只依依賴圖，不排日期，不把票數換算成工期，也不用票數回報進度（D57(1)）。唯一的日期是可玩預覽：owner 要求 2026-12-14 交付（D67(2)）。實作者全為 Agent，素材也由 agent 走腳本管線產出（D67(1)）；票表在一個或多個實作者下都成立，平行度只影響到達的早晚。
  ```

  30. Was:

  ```
  | 基準機（A15） | 目前使用的筆電就是基準機；agent 在 WL-60 前讀 GPU 型號與螢幕更新率記入 docs/product。型號不是 Intel Iris Xe 時 WL-60 未測，不以其他顯卡代替；不能鎖 JS 預算，也不能依實測決定搬 Worker | 不擋 M0；M1 的流暢度與首載沒有實測值，M1 不通過（D42(3)） |
  | 網域與雲端帳號（A14） | M2 開工前才提供。TLS 與反向代理路徑的協定負載在 M2 壓測，標「M2 前沒被測過」；成本表只用 sim 與本機協定數字並標估算；雲端探針等有帳號才跑（D69(3)） | 不擋 M0；M2 開工前沒有就不開 M2 |
  | Meshy 額度與 Kimodo（A16） | agent 自行產出 3 段揮拍並判定骨架相容性；產不出來時 WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；可玩預覽改用灰盒膠囊；WL-19 見 §9 |
  ```

  Now:

  ```
  | 基準機 | 目前使用的筆電就是基準機；agent 在 WL-60 前讀 GPU 型號與螢幕更新率記入 docs/product。型號不是 Intel Iris Xe 時 WL-60 未測，不以其他顯卡代替；不能鎖 JS 預算，也不能依實測決定搬 Worker | 不擋 M0；M1 的流暢度與首載沒有實測值，M1 不通過（D42(3)） |
  | 網域與雲端帳號 | M2 開工前才提供。TLS 與反向代理路徑的協定負載在 M2 壓測，標「M2 前沒被測過」；成本表只用 sim 與本機協定數字並標估算；雲端探針等有帳號才跑（D69(3)） | 不擋 M0；M2 開工前沒有就不開 M2 |
  | Meshy 額度與 Kimodo | agent 自行產出 3 段揮拍並判定骨架相容性（D67(1)）；產不出來時 WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；可玩預覽改用灰盒膠囊；WL-19 見 §9 |
  ```

  31. Was:

  ```
  | WL-16 | 量測 | assets | 14, 15 | 3 段 Kimodo 揮拍讀數：接觸幀對模擬接觸 tick 的誤差、重定時倍率、N_ik、30 fps 下掃相位取最壞相位的前揮可見幀數、contact_frame 算法對人工標註的誤差（超標改算法並記錄，不刪檢查）；輸出帶 lock_id；3 段揮拍由 agent 用 Meshy 與 Kimodo 自行產出並判定骨架相容性（A16），產不出來記未測 | D1、D28(1)、D44(2)、D45(3) |
  | WL-17 | 決定 | docs | 16 | 素材 go/no-go（條件在 vision §7，不含授權）：PO 在第一週結束決定，理由記入 decisions；no-go 走 A2，M1 素材 epic 重估，M0 不受影響 | D1、D8、D45 |
  ```

  Now:

  ```
  | WL-16 | 量測 | assets | 14, 15 | 3 段 Kimodo 揮拍讀數：接觸幀對模擬接觸 tick 的誤差、重定時倍率、N_ik、30 fps 下掃相位取最壞相位的前揮可見幀數、contact_frame 算法對人工標註的誤差（超標改算法並記錄，不刪檢查）；輸出帶 lock_id；3 段揮拍由 agent 用 Meshy 與 Kimodo 自行產出並判定骨架相容性（D67(1)），產不出來記未測 | D1、D28(1)、D44(2)、D45(3) |
  | WL-17 | 決定 | docs | 16 | 素材 go/no-go（條件在 vision §7，不含授權）：PO 在第一週結束決定，理由記入 decisions；no-go 時改用現成的模型與動作庫（D45(1)），M1 素材 epic 重估，M0 不受影響 | D1、D8、D45 |
  ```

  32. Was:

  ```
  | WL-60 | 量測 | client | 58 | 基準機量測（A15）：量測前讀 GPU 型號與螢幕更新率記入 docs/product，型號不是 Intel Iris Xe 時停在未測，不以其他顯卡代替；handler p50／p99、rAF 間隔、JS 每幀、按鍵到前揮毫秒；不當放行條件 | D42(3)、D43(1)、D44(1) |
  ```

  Now:

  ```
  | WL-60 | 量測 | client | 58 | 基準機量測：量測前讀 GPU 型號與螢幕更新率記入 docs/product，型號不是 Intel Iris Xe 時停在未測，不以其他顯卡代替；handler p50／p99、rAF 間隔、JS 每幀、按鍵到前揮毫秒；不當放行條件 | D42(3)、D43(1)、D44(1) |
  ```

  33. Was:

  ```
  | M2 | 開工前須有網域（含萬用字元憑證）與雲端帳號 | A14 | D69(3) |
  ```

  Now:

  ```
  | M2 | 開工前須有網域（含萬用字元憑證）與雲端帳號 | owner 提供 | D69(3) |
  ```

  34. Was:

  ```
  - M0 沒有試玩輪次，A4 的「兩輪後仍未過」不適用；M0 的失敗處理只有 D2 與 D35。
  ```

  Now:

  ```
  - M0 沒有試玩輪次，試玩輪次的重測規則不適用；M0 的失敗處理只有 D2 與 D35（D57(5)）。
  ```

  35. Was:

  ```
  3. **A16 不成立時**：WL-19 未測。M0 的 rules_version 凍結沿用 spec 的觸及範圍起始值並標「暫定」；之後改範圍須新決定並重跑黃金重播與 bot 錦標賽（D28(3)）。
  ```

  Now:

  ```
  3. **3 段揮拍產不出來時**：WL-19 未測。M0 的 rules_version 凍結沿用 spec 的觸及範圍起始值並標「暫定」；之後改範圍須新決定並重跑黃金重播與 bot 錦標賽（D28(3)）。
  ```

  36. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；M0 票表與 M1 以後的 epic 表是票券提案，已移出本文件，由 docs/plans/20261208-three-js/ 收錄，該處是否已寫入未在這次對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  37. Was:

  ```
  - M0 切到票（§5），可玩預覽也在票表（§4.3、§5.11）。M1 以後只列 epic（§7）。M1 在 WL-02、WL-03、WL-06 合併後就開工並切票（D67(4)）；M2 以後在前一關出口後才切票，因為 M0 的 N3 結果可能改變傳輸（D1、D35）。
  ```

  Now:

  ```
  - 本文件定義施工順序、票的規則、外部依賴的預設與它們的工程理由。票表（M0 切到票，可玩預覽也在其中；M1 以後只列 epic）是本次規劃的票券提案，在 docs/plans/20261208-three-js/，本文件不收錄；文中的 WL 編號指那份票表。M1 在 WL-02、WL-03、WL-06 合併後就開工並切票（D67(4)）；M2 以後在前一關出口後才切票，因為 M0 的 N3 結果可能改變傳輸（D1、D35）。
  ```

  38. Was:

  ```
  ## 5. M0 票表
  
  ### 5.1 骨架與契約
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-00 | 工程 | ci | — | CI 綠；Chromium、Firefox、ARM64（Node 與 Chromium）runner 各真的跑過一個案例；負向案例：sim 內 import three 必紅、用 Math.sin 必紅 | D1(a)、D32(2)、D59 |
  | WL-01 | 工程 | ci | 00 | 票表 L0 檢查（§2 規則 9）與單人串行路徑導出；雙胞胎：帶環的票表必紅 | D62(4) |
  | WL-02 | 工程 | protocol | 00 | 動畫契約 v0：型別與片段 extras 欄位編譯，契約頁合併 | D1(c)、D57(1) |
  | WL-03 | 工程 | protocol | 02 | sim API 與線格式契約 v0：型別編譯；握手帶 protocol_version、rules_version、4 個玩家槽位；房間參數帶 court_surface；重播檔表頭帶 lag_policy 與 clock 種類；雙打球權與 court_mode 欄位預留；serve_attempt、toss_tick、每位球員的體力與 court_surface 進 sim 狀態型別；契約頁與 architecture.md（契約程式碼位置）合併 | D1(c)、D4、D22、D26(1)、D48(4)、D65 |
  | WL-04 | 工程 | sim | 00 | G0：一顆球的飛行、掃掠落地、衝量反彈，加 sqrt 正規化、外積、16 次二分搭配查表、自旋衰減、−0 正規化；跨引擎矩陣雜湊逐位元相同，任一不同改 int32 定點、改到過為止，之後不再換；缺 ARM64 記未測；雙胞胎：CI 旗標下在單一環境擾動 1 ulp，比對必紅 | D26(2)、D32(2)、D59 |
  | WL-05 | 工程 | protocol | 03 | 遙測 schema：事件清單、D20 計數欄位、end_reason 與 join_result 列舉、stall_voided 旗標，隨 schema 版本進版控；兩端用產生的型別；欄位定義在 docs/qa 合併 | D1(d)、D17、D20 |
  ```

  Now:

  ```
  ## 5. M0 票表
  
  M0 票表（含可玩預覽）是本次規劃的票券提案，在 docs/plans/20261208-three-js/，本文件不收錄。票須符合 §2 的規則與 §4 的順序；依賴以該票表為準。
  ```

  39. Was:

  ```
  ### 5.2 α 路線
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-06 | 工程 | sim | 03, 04 | sim 規則核心 v0：每 tick 網→落地→擊球、界內外、四條得失分、計分、拋球與自動發球、兩個膠囊球員 8 向移動、solveLaunch 存根（只有上旋、中路、Good 速度一格，簽名同正式版）；黃金重播 #1（發球、一次回擊、一分結束）跨引擎雜湊相同，恰有一個 point_end_reason；宣告「新建」 | D1(a)、D22、D26、D33 |
  | WL-07 | 工程 | protocol | 03 | 線格式、傳輸介面、N0 傳輸：同一份契約測試過 WebSocket 與行程內兩種實作；schema 與 fuzz 各一，證明客戶端→伺服器訊息帶不了擊球結果、等級、得分；純函數 uplinkSchedule（冗餘與送出節奏依 netcode-architecture.md）：連丟（冗餘涵蓋數 −1）幀仍可還原，重複 tick 冪等；雙胞胎：訊息加一個等級欄位，schema 與 fuzz 必紅。幀格式之後一改就升 protocol_version，已記錄的 N3 結果作廢重跑 | D34(1)(3)、D57(3) |
  | WL-08 | 工程 | net | 07 | RTT 估計器：只用伺服器 ping、在伺服器時鐘量；窗口、扣首包、jitter 輸出依 netcode-architecture.md；樣本不足不判；單一離群樣本不能左右 jitter；雙胞胎：換成「16 筆取第二大」的估法，離群案例必紅 | D16、D37(1)(2) |
  | WL-09 | 工程 | server | 06, 07 | 伺服器房間迴圈 v0：單執行緒 60 Hz、注入 Clock、環形緩衝、canonical 紀錄、commit 水位、房間以 Map 建構，水位與接受條件只用模擬 tick；具名暫代規則 LATE_REJECT_V0（低於 commit 水位即拒絕並帶旗標，附測試），WL-37 取代並於同一 PR 刪除；兩個腳本客戶端重放 #1，canonical 紀錄的重放雜湊等於 #1 | D34(2)(4)(7)、D57(3) |
  | WL-10 | 工程 | client | 06, 07 | 客戶端灰盒與輸入 v0：膠囊、球、場線；event.code；keydown 處理函式內直接 send；event.timeStamp→tick 純函數（帶時間原點參數）；同一份輸入紀錄在 view 迴圈各節流幀率下 sim 雜湊相同；蓋章換算誤差符合 client-architecture.md | D42(2)、D43(4)、D48 |
  | WL-11 | 工程 | net | 08, 09, 10 | 客戶端回溯執行器：單一回溯機制，不另做內插、外插、對帳；注入與本地歷史不同的紀錄，回溯重算後雜湊等於伺服器 | D34(2) |
  | WL-12 | 工程 | client | 11 | α：Playwright 兩個 context 連本機伺服器，連打 3 分，每個下行雜湊點兩端一致，每分結束顯示一個終止詞；強制一筆延遲 4 tick 的輸入，斷言回溯次數 ≥1 且雜湊仍相同；雙胞胎：每 30 tick 把球位置擾動最小一格，比對器必報不一致，擾動碼不進發布包（CI 掃描）；Chromium 與 Firefox 各連跑 10 次，只稱冒煙測試，0/10 只界定失敗率上限約 26%，不當穩定性證據 | D57 |
  ```

  Now:

  (nothing)

  40. Was:

  ```
  ### 5.3 素材路線（與 M0 並行，只擋 M1）
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-13 | 工程 | assets | 02 | 素材管線：Git LFS 的 Meshy 與 Kimodo 原始輸出到 4 個角色 GLB 與 clips.glb，只經 repo 內腳本化的減面、剝除根位移、meshopt 與 KTX2，人工步驟為 0；一條指令從原始檔重建並通過 asset-lint | D45(1)、D48(6) |
  | WL-14 | 工程 | assets | 02, 13 | asset-lint：骨名、三角形、骨數、貼圖尺寸、片段 extras 齊全（限值在 client-architecture.md）；剝除後根骨位移為零；contact_frame 由 racket_socket 速度峰值自行算出，與 extras 的差超過 D45(2) 容許即失敗；任一不過 build 失敗 | D45(2)、D28 |
  | WL-15 | 決定 | docs | 02 | 量測前鎖定：重定時倍率上限（user-advocate 與 architect 提案）與 D44(2) 的 N（architect 提案），PO 鎖定，記入 docs/decisions.md 與 docs/product；之後不得改 | D21(3)、D44(2)、D62(3) |
  | WL-16 | 量測 | assets | 14, 15 | 3 段 Kimodo 揮拍讀數：接觸幀對模擬接觸 tick 的誤差、重定時倍率、N_ik、30 fps 下掃相位取最壞相位的前揮可見幀數、contact_frame 算法對人工標註的誤差（超標改算法並記錄，不刪檢查）；輸出帶 lock_id；3 段揮拍由 agent 用 Meshy 與 Kimodo 自行產出並判定骨架相容性（D67(1)），產不出來記未測 | D1、D28(1)、D44(2)、D45(3) |
  | WL-17 | 決定 | docs | 16 | 素材 go/no-go（條件在 vision §7，不含授權）：PO 在第一週結束決定，理由記入 decisions；no-go 時改用現成的模型與動作庫（D45(1)），M1 素材 epic 重估，M0 不受影響 | D1、D8、D45 |
  | WL-18 | 決定 | docs | 17 | M1 動作片段清單鎖定（PO）；引拍姿勢片段只在 D44(2) 的條件成立時列入 | D21(2)、D44(2) |
  | WL-19 | 決定 | docs | 16 | N_ik 與觸及高度範圍鎖定（architect 與 user-advocate 量，PO 鎖定），隨 WL-80 凍結 | D28(1)(2) |
  ```

  Now:

  (nothing)

  41. Was:

  ```
  ### 5.4 N 路線設定、α 首跑與區域
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-20 | 文件 | docs | 00 | N0–N3 剖面登記表（skeptic 寫、architect 審）：抖動、停滯事件、突發中斷、100/20 與反向不對稱、配對層級最壞剖面；剖面檔雜湊釘在 docs/qa，任何 N 跑讀它，雜湊不符即紅；修注入器的 bug 可以，改參數須新決定並名列 D2 | D35(1)、D63(1) |
  | WL-21 | 工程 | net | 07, 20 | N1–N3 注入傳輸（TCP 層停滯事件、抖動、隨機遺失、突發中斷、上下行不對稱）；傳輸介面契約測試通過；剖面雜湊不符必紅；雙胞胎：注入悄悄關掉（實際發出的停滯事件數為 0），N3 不能綠 | D35(1)、D18(4)、D64 |
  | WL-22 | 量測 | net | 12, 21 | α 上的 N3 首跑：只記錄 λ 分布、超過回溯上限的輸入占比與凍結次數，沒有通過數字，不是 gate 列；同時印分母（輸入數）、注入的停滯事件數、碰到進行中輸入的次數；0 寫成「0/n，失敗率 ≤3/n」；日誌標「暫定：α 輸入稀疏、不含真實擊球時機、缺 D18 降級函數與 D36 緩解時的上界」；綠只代表跑完、欄位齊全、參數雜湊等於凍結值 | D35(1)、D63(2) |
  | WL-23 | 決定 | docs | 22 | PO 決定 WL-76 現在做或等 N2、N3 判定結果，記入 decisions；只能提前不能延後；結果為 0 不得宣稱 N3 沒問題 | D63(3) |
  | WL-24 | 量測 | docs | — | 區域候選排序：東京、香港、新加坡以公開量測點排序，有雲端帳號後加雲端探針；記 RTT p50／p90、jitter p95，覆蓋率記 ≤配對門檻（讀設定值）與 ≤100 ms，只寫成上限，標「暫定、高估」；不是玩家量測，不供 N3 校正 | D69(2)、D9(3) |
  | WL-26 | 決定 | docs | 24 | 區域選定（PO，M2 開工前，不是 M0 出口條件），標暫定；第一份真實 RTT 與 jitter 來自 M2 內測的伺服器端量測（§7），顯示 N3 低估時走新決定、依 D2 順序處理 | D9(3)、D69(2) |
  ```

  Now:

  (nothing)

  42. Was:

  ```
  ### 5.5 S 路線（sim）
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-27 | 工程 | sim | 06 | 完整物理：Magnus、庫侖摩擦、自旋衰減；physics-and-rules-spec §13.1 的單元測試（標示外部或自洽）；宣告重生與否 | D26 |
  | WL-28 | 工程 | sim | 27 | 發射器正式版：solveLaunch 取代存根，球速表、淨空降速、吊球頂點解、S_ball 欄位；宣告重生與否 | D26(1)、D27、D30 |
  | WL-29 | 工程 | sim | 07, 28 | rules 表產生器：spec 數值表由 rules 表產生，CI 重新產生並比對；rules_hash 握手，不符不進場；雙胞胎：手改 spec 數值，比對必紅 | D26(6)、D34(3) |
  | WL-30 | 工程 | sim | 28 | 發射器全掃描與連續性：球種 × 等級 × 9 個瞄準方向，含 Late 上旋早晚兩端，S_ball 區間兩端可跑；過網淨空與落點誤差；擾動接觸位置與接觸 tick 的最大變化；Late 上旋不過網時依 spec §9.3 處理；可達性不在此票 | D30(1)(2)、D61(2) |
  | WL-31 | 決定 | docs | 29, 30 | 掃描後鎖定：S_ball 容許區間端點（architect 提案）、連續性數值與降速階梯的已知偏差，PO 鎖定；產生器拒絕區間外的值，測試綠 | D27(3)、D30(2) |
  | WL-32 | 工程 | sim | 28 | optimalTick、predictContact、窗口判定、keydown 承諾類型與遲滯寬容帶：spec §13.1 的零點與類型案例；接觸只由 keydown 的參數化測試，雙胞胎：接觸隨按住時長移動的 build 必紅 | D18(5)、D19、D31(1) |
  | WL-33 | 工程 | sim | 32 | 規則活性：（來球軌跡 × 球員位置 × keydown tick）掃描，每分在 N_stuck 內恰有一個 point_end_reason；optimalTick 回傳 tick 或明確的「不可達」；列名案例；每 tick 事件數上限；雙胞胎：注入無終態的球狀態必紅 | D31(1)、D33 |
  | WL-34 | 工程 | sim | 32 | 位元級鏡像：A 在 +y 側、B 在 −y 側，與互換位置後的狀態逐位元互為鏡像；雙胞胎：遠端座標不翻必紅 | D31(2) |
  | WL-35 | 工程 | sim | 32 | 方向對應：兩邊鏡頭、兩個發球區、每個發球落點與地面瞄準，「左」一律落在該玩家畫面左側；雙胞胎：一個發球區的內外不翻必紅 | D31(3) |
  | WL-35a | 工程 | sim | 30, 33 | 第二發與雙發失誤（spec §10）：發球失誤＝第一次落地不在對角發球區或發球碰網；同一發球者重新拋球發第二發（serve_attempt=2）；雙發失誤判接球方得分（point_end_reason=double_fault），第一發失誤輸出 serve_fault 事件；發球偏差與第二發球速上限照 spec §10；WL-30 的全掃描加發球列，上旋發球（含自動發球）任一等級、兩個發球區、第一與第二發都不產生發球失誤；WL-33 的活性掃描加雙發失誤路徑，第二發在 N_stuck 內恰有一個 point_end_reason；雙胞胎：上旋晚按會落出發球區的 build 必紅 | D65(1)(4)、D30(1)、D31(1) |
  | WL-35b | 工程 | sim | 32, 34 | 體力（spec §7.3）：模擬持有、不用 PRNG、進狀態雜湊與完整快照；消耗只有高速移動、撲球、揮拍；倍率只乘最高速與反向加速度，不低於下限；WL-34 的位元鏡像含體力；參數化測試：同一輸入在不同體力下接觸 tick、等級與出球速度相同，雙胞胎：體力改變接觸 tick 的 build 必紅 | D65(2)(4) |
  | WL-35c | 工程 | sim | 27, 34 | 場地欄位（spec §5.4）：court_surface 進 rules、狀態雜湊與房間參數，預設 hard；分場地反彈表；hard 的值與既有黃金雜湊不變（宣告不重生）；場地相對順序的自洽測試；WL-34 的位元鏡像含 court_surface | D65(3) |
  | WL-36 | 工程 | server | 09, 33 | 房間層級 fatal：N 間房中對一間注入 NaN，其餘房雜湊與計分照常，該房恰有一個終態（voided_server）、不罰任何一方並送遙測；雙胞胎：fatal 範圍改成行程時必紅 | D32(1) |
  | WL-37 | 工程 | sim | 09, 32 | D18 輸入降級純函數：缺口與遲到的降級是（輸入紀錄、tick）的純函數，兩端雜湊相同；每次降級計「輸入降級」；失焦後放開邊緣遺失時角色在定值 tick 內停下；時間戳被提前超過上限者拒絕或降級；取代 LATE_REJECT_V0 並於同一 PR 刪除；冗餘長度與缺口 tick 數寫進 netcode-architecture.md | D18、D2、D57(3) |
  | WL-38 | 工程 | net | 11, 32, 37 | 同 tick 案例矩陣：接觸 tick 對事件 tick 的偏移 × 到達順序 × 輸入在 commit 前後；A→B 與 B→A 的 canonical 紀錄與雜湊相同；預期值逐格由 skeptic 推導、architect 審；虛擬時間，每次合併跑；雙胞胎：判定依賴到達順序的 build 必紅 | D53 |
  ```

  Now:

  (nothing)

  43. Was:

  ```
  ### 5.6 判定一致性（各自獨立紅綠，不得互相蓋住，也不擋與它無關的下游）
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-39 | 工程 | net | 11, 21, 32, 37 | N2 判定一致性：重放同一組腳本擊球，低 RTT 與高 RTT 兩方的 Perfect、Good、Late 與 N0 相差在 D2 容許內；無遺失無抖動時兩端選出的擊球類型不一致為 0；雙胞胎：固定 2 tick 的上下行偏移必紅。失敗依 D2 延後 M2 | D1(b)、D2、D19 |
  | WL-40 | 工程 | net | 11, 21, 32, 37 | D18 三案：N3 加隨機遺失與一次突發中斷，丟掉任一放開邊緣、方向輸入在接觸 tick 後才到、擊球鍵超過回溯上限才到，各跑一次，兩端雜湊相同；加遺失與抖動時的類型不一致計入輸入降級 | D18(3)、D19 |
  | WL-41 | 工程 | net | 11, 21, 32, 37 | N3 RTT 變體：遺失與突發設為 0 的判定一致性。只有此變體失敗走 D35 第 1 列（先補償 Perfect 窗口，再縮 RTT 上限）；修正量部分見 WL-55 | D35(3) |
  | WL-42 | 工程 | net | 11, 21, 32, 37 | N3 突發變體：RTT 固定低值、套用 D18 原遺失與突發。失敗走第 2 列：換傳輸，或新決定在 D16 加遺失／抖動門檻；縮 RTT 上限與調 N3 參數都不得作為處理 | D35(3) |
  | WL-43 | 工程 | net | 11, 21, 32, 37 | 組合最壞剖面（含配對層級最壞情形）與 100/20 及反向不對稱；λ 中位數條件依 netcode-architecture.md；降 RTT 後轉綠且突發變體同時為綠才算縮上限有效，否則歸第 2 列；不對稱重跑通過前，≤1 tick 不視為成立 | D35(3)(5)、D18(4)、D34(6) |
  | WL-44 | 決定 | docs | 39, 40, 41, 42, 43 | 預測與判定不一致的閾值：architect 提案（量測含抖動、遺失、突發、不對稱），PO 鎖定；超標先調 rules 表並升版，再依 D2 縮 RTT 範圍 | D20 |
  ```

  Now:

  (nothing)

  44. Was:

  ```
  ### 5.7 偵測、凍結與作廢
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-45 | 工程 | net | 05, 11, 21 | 雜湊偵測器與完整快照重同步：只比對已越過 commit 水位的 tick；N2、N3 注入遲到輸入，desync_detected 假陽性為 0；每玩家每場重同步次數上限，超過以 voided_desync 作廢、不罰任何一方、遙測帶瀏覽器與 CPU 架構；雙胞胎：每隔 N tick 差 1 ulp 的客戶端 build，在 X 秒內恰有一個終態、不無限重同步（N、X、上限由 architect 定於 netcode-architecture.md） | D32(1)、D37(5)(6)、D64 |
  | WL-46 | 工程 | client | 11, 45 | 客戶端時鐘修正：飛行中只用滑動修正，硬跳只在重置段、lobby、loading；誤差過大改走快照並顯示「重同步中」。時鐘案例（skeptic 寫、architect 審）：階躍、分頁隱藏、休眠喚醒；飛行中硬跳為 0；隱藏後回來走快照；舊 offset 蓋出的時間戳被改寫或拒絕並計入輸入降級 | D39(2)(3) |
  | WL-47 | 工程 | server | 09, 37, 45 | 凍結與作廢：上行靜默超過門檻即凍結；恢復須分頁可見、收到快照、送出 resync_ack；進行中的一分作廢，從發球重打，比分與局數不變；void_count 每槽位上限，超限判靜默方失分；黃金重播注入超過凍結門檻的輸入缺口，缺口內沒有任何一分被提交，凍結前後比分相同 | D12(1)(2)(4) |
  | WL-48 | 工程 | server | 08, 37, 47 | 伺服器迴圈延遲與停頓注入：g 以 heartbeat 量、g_ex 扣除、server_lag 旗標、g_ex 寫進重播紀錄、該輪 ping/pong 樣本丟棄；在 timers、poll 內某房 handler、check、--expose-gc 強制的真 GC 四處各注入，量階依 netcode-architecture.md：未超過作廢門檻者誠實輸入降級與拒絕為 0，超過者該分作廢且帶 server_lag；每包 B ≤ 真實到達時刻；每次注入都被伺服器觀測到，雙胞胎：注入未被觀測時必紅；soak 注入 2 秒停頓，無人被扣預算或判負 | D34(7)、D12(3)(4)、D61(3) |
  | WL-49 | 工程 | server | 05, 47, 48 | D36 停滯作廢實作：該分進行期間單一槽位停滯（上行靜默超過 G，或 pong 逾期）即作廢並計該槽位 void_count；所有槽位同時靜默或 g_ex>0 歸 D12(3)，不計；stall_voided 點事件旗標帶槽位進遙測；G 為設定值 | D36 |
  | WL-50 | 決定 | docs | 41, 42 | G 鎖定：architect 提案，PO 於量測 N3 後鎖定；不小於回溯上限、小於凍結門檻 | D36(2) |
  | WL-51 | 量測 | server | 41, 42, 49, 50 | D36 作廢驗收：N3 拉球中對一方注入停滯（量階依 WL-20 剖面），每分恰一終態、作廢旗標與遙測一致、缺口內被判定的分數為 0（超限者單列），記 void 占比；雙胞胎：缺口內照常提交一分的 build 必紅 | D36(6)、D61(3) |
  ```

  Now:

  (nothing)

  45. Was:

  ```
  ### 5.8 客戶端
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-52 | 工程 | client | 10, 11 | 渲染誤差偏移：view 內唯一，範圍是球與對手角色，衰減以毫秒或 tick 計，不進雜湊、不回饋 sim；同一重播開關偏移，sim 雜湊不變 | D46 |
  | WL-53 | 量測 | client | 21, 32, 37, 52 | 單幀修正量探索 seed 量測：N2、N3 重放，每 tick 視覺位移在各節流幀率下取最差者；對手角色位置修正與腳滑併量（灰盒膠囊） | D38(1)(3)、D46 |
  | WL-54 | 決定 | docs | 53 | 修正量上限鎖定：architect 附推導提案（尺度用球徑或 1080p 可見位移，不取觀察值的 p99），PO 鎖定並記入 decisions；之後不得改 | D38(1) |
  | WL-55 | 量測 | client | 41, 42, 43, 54 | 修正量驗收 seed 跑：另一組 seed；RTT 變體、突發變體、組合剖面分開記；失敗走 D35 處理表，不改上限；輸出帶 lock_id | D38(1)、D46 |
  | WL-56 | 工程 | client | 02, 10 | 對手動畫契約的兩個純函數：揮拍紀錄遲到時從已過時間快轉（倍率上限由 architect 定，超過改短混合，不姿勢瞬變）；維持最後輸入的外插最多 N_ext tick（不超過 commit 視窗），超過依放鍵減速站定；architect 交出兩值與 user-advocate 各段門檻的設定值名稱 | D38(4) |
  | WL-57 | 工程 | client | 10, 32 | 灰盒完整操作：四球路鍵、方向瞄準、落點預覽圈（畫 predictContact 的散布範圍）、keydown 承諾類型、前揮姿勢旗標；渲染層不自行重算類型 | D19、D57(4) |
  | WL-58 | 工程 | client | 57 | handler 延遲與響應 harness：keydown 與 WS 收包的 performance.now() − event.timeStamp 取 p50、p99；keydown 到第一個含前揮姿勢的 rAF 的毫秒量法，各節流幀率；JS 每幀。可綠燈合併，數值待 WL-60 | D43(1)、D44(1) |
  | WL-59 | 工程 | client | 39, 57 | 主執行緒阻塞注入：N2 重放中注入阻塞（長度依 client-architecture.md），記錄被降級的輸入數並帶 client_lag 旗標，只進測試輸出與本機日誌 | D43(2) |
  | WL-60 | 量測 | client | 58 | 基準機量測：量測前讀 GPU 型號與螢幕更新率記入 docs/product，型號不是 Intel Iris Xe 時停在未測，不以其他顯卡代替；handler p50／p99、rAF 間隔、JS 每幀、按鍵到前揮毫秒；不當放行條件 | D42(3)、D43(1)、D44(1) |
  | WL-61 | 決定 | docs | 59 | 可吸收的阻塞上限：architect 提案，PO 鎖定 | D43(2) |
  | WL-62 | 決定 | docs | 60 | 各幀率按鍵到前揮的放行值：以一個渲染間隔加量到的 handler p99 推導，不取觀察到的 p95 反推；PO 鎖定，鎖定後掛 M1 與流暢度同機同次量測 | D44(1) |
  ```

  Now:

  (nothing)

  46. Was:

  ```
  ### 5.9 bot 與校準
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-63 | 工程 | bots | 32, 33 | bot 名單與錦標賽 harness（純 sim）：每個 bot 在 spec §13.3 寫明回答的問題，沒有問題的不跑，新增須換掉一個，名單檔與 spec 表由 L0 比對；Easy、Normal、Hard 的 AI 控制器是 sim 狀態到輸入的純函數，與真人走同一輸入路徑，單機 loopback 用同一份；在當時已合併的規則上跑完並印出 WL-65 的各項輸出 | D29(1)、D23 |
  | WL-63a | 決定 | docs | — | 參考接球員反應延遲 R：architect 與 skeptic 各附推導提案（spec §9.3），寧慢勿快，PO 鎖定，標「調校值、非人類量測」；M1 第一輪日誌有人類反應資料時以新決定重鎖 | D68(2)、D30(3) |
  | WL-64 | 量測 | bots | 31, 35a, 35b, 63 | S_ball bot 校準步驟 1：在新規則下把每分擊球數調進 spec §11 的估算帶，最多一次；改完重跑全掃描、黃金重播與錦標賽 | D27(4)、D65(4) |
  | WL-65 | 量測 | bots | 35a, 35b, 63, 63a | 新規則下的錦標賽量測：難度階梯、每分擊球數與場長估算、單一腳本策略、狂按 bot 的硬直陷阱、「按後與不按後落點分布相同」；先發方優勢與零誤差掃描（瞄準 bot 對自己只差 first_server，場數、反應延遲掃描與量測項依 spec §13.3，含零誤差點與固定 Perfect 發球）；新手 bot 對 Easy 的來回長度與失分原因分佈；各 bot 的雙發失誤占比與體力降到 0 的次數 | D29、D23、D65(4) |
  | WL-66 | 決定 | docs | 63, 65 | 難度參數表、先發方、新手 bot、發球直接得分占比的門檻與 bot 錦標賽勝率校正值：architect 提案，PO 鎖定；超標只調 rules 表既有欄位 | D29、D3 |
  | WL-67 | 量測 | bots | 63a, 64 | S_ball 起始值掃描（spec §11 步驟 2）：在 WL-31 的容許區間內，選使新手 bot（反應延遲用 WL-63a 的 R）對 Easy 的每分擊球數落在 5–8 估算帶、且 Normal AI 平均每分合法擊球 ≥5 的值，多個值都符合時取符合者所成區間的中點；標「暫定，待 M1 新手試玩」，量測完成時記入 decisions | D27(4)、D68(1)、D62(3) |
  | WL-69 | 工程 | sim | 31, 32, 35a, 35b, 63a | 可達性 CI（硬地）：參考接球員以滿體力自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級（第一與第二發）及地面球速表最快一檔，須在球到零點前進入觸及範圍；S_ball 區間兩端各跑一次；單程延遲讀 D16 的配對門檻設定值；Perfect 發球與體力用盡時只量測。R 鎖定前狀態是未測，不用暫編的 R | D30(3)、D61(2)、D65(2) |
  | WL-69a | 工程 | sim | 35a, 35b, 35c, 69 | 紅土結構測試：發射器全掃描（含 Late 上旋與發球列）、活性、位元鏡像、可達性（S_ball 區間兩端）以 court_surface=clay 跑，自己的黃金重播檔進版控；獨立紅綠，不擋 M0 出口，也不影響其他場地；沒過不在 M1 組建啟用，不降標 | D65(3)、D61 |
  | WL-69b | 工程 | sim | 35a, 35b, 35c, 69 | 草地結構測試：同 WL-69a，court_surface=grass | D65(3)、D61 |
  ```

  Now:

  (nothing)

  47. Was:

  ```
  ### 5.10 伺服器、成本與出口
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-70 | 工程 | bots | 09, 11, 45 | 走協定連線的 headless bot：與客戶端同一份契約與傳輸介面，可在 N0–N3 下連續對打 | D34(5)、D1(b) |
  | WL-71 | 工程 | bots | 40, 70 | worker_thread 拓撲 CI：headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊與主執行緒拓撲相同 | D43(6) |
  | WL-72 | 量測 | bots | 21, 48, 70 | 敵意模式：提前蓋章 k tick、延遲 pong、膨脹 jitter，在 N0 與 N3（含 g_ex>0 的輪次）掃參數，量最大時間戳優勢（tick）與發生頻率；量到的值寫進 netcode-architecture.md，PO 引用到 vision §10，M3b 開放前重審保護帶；harness 不能與 WL-70 共用時進 M2，並寫明「M2 前沒被測過」 | D37(3) |
  | WL-73 | 工程 | server | 48, 70 | 多房負載 harness：在本機與自架機器上，單一行程多房跑真實協定（房數為參數，起始值依 D40(1)），N2、N3 到達分布，含回溯重算 tick 總數；整輪迴圈（含收發）p50、p99、max 與行程 CPU，頻寬 p50、p95；每房每 tick 的 sim 預算 p50、p99、max（含 solveLaunch）；注入停頓後多房同時追趕的 tick 逾時比例；每場紀錄大小 | D40(1)、D32(3)、D55 |
  | WL-74 | 工程 | server | 09, 45 | 邊界測試：λ 在回溯上限前後與 commit 水位的 off-by-one；單訊息上限與 4 槽位完整快照的大小是否衝突；時間戳落在 tick 邊界 ±1 ms | D40(3) |
  | WL-76 | 文件 | docs | 22, 23 | 兩條路成本表：(1) 換傳輸：信令、STUN、可能的 TURN 流量、玩家直連失敗比例（行動熱點、CGNAT）、自動退回 WebSocket 的路徑、重跑各 N 條件連線成功率測試；(2) 在 D16 加遺失／抖動門檻：被擋掉的配對池比例與對亞洲覆蓋率的影響。M0 出口審查前備好 | D35(4) |
  | WL-77 | 文件 | docs | 73 | 伺服器形狀與月成本表：列出能同時過 1000 同時在線與全部放行值的形狀；公式為骨架（實例數 × 單價 + 出口流量 × 單價 + 儲存），美元數字審查時依當時報價填；比較項：備援數（可到 0）、每行程房數、自管嵌入式儲存對託管 Postgres、D55 保留期；只用 sim 與本機協定數字，標估算；STUN／TURN 只在 D35 第 2 列逼出換傳輸時才列 | D40、D9、D55、D69(1) |
  | WL-78 | 決定 | docs | 77 | PO 鎖定月成本最低的形狀（每行程房數、備援數、儲存形式、保留期），不等 owner；沒有任何形狀同時過 1000 與放行值時才交 owner；伺服器 sim 預算與壓測門檻（architect 提案、PO 鎖定） | D9(4)、D32(3)、D40(2)、D69(1) |
  | WL-79 | 工程 | ci | 04, 06 | Chromium 與 Firefox beta 通道夜跑：失敗不擋合併、擋下一次釋出，處理須新決定 | D32(2) |
  | WL-80 | 工程 | sim | 19, 31, 35a, 35b, 35c, 44, 66, 67 | rules_version 在 M0 出口一次升版並凍結，分場地表、體力數值、第二發球速上限與發球偏差一起凍結；這是已預告的重生，宣告第一個分歧 tick 與原因，新檔跨引擎雜湊相同 | D26(5)、D60(3)、D65 |
  | WL-81 | 文件 | docs | 12, 36, 38, 39, 40, 41, 42, 43, 44, 45, 46, 51, 55, 60, 62, 67, 69, 71, 72, 74, 76, 78, 80 | M0 出口審查包：D1(a)–(d) 逐項附證據或寫「未測」；D2 鎖定值；D35(4) 成本表；D49 的擋關卡項；TLS 與反向代理寫「M2 前沒被測過」；gate 報告表頭兩行 | D1、D2、D49、D56 |
  | WL-82 | 決定 | docs | 81 | M0 出口審查：PO 決定 D2 的判定時鐘方案、N2 與 N3 不達標的處理、RTT 上限設定值、是否搬 Worker，理由記入 docs/decisions.md。N2 不達標延後 M2，N3 依 D35 處理表 | D2、D35、D43(6) |
  ```

  Now:

  (nothing)

  48. Was:

  ```
  ### 5.11 可玩預覽
  
  | 編號 | 型 | 套件 | 依賴 | 完成 | 服務 |
  |---|---|---|---|---|---|
  | WL-83 | 工程 | client | 09, 10 | 單機 loopback：RoomLoop 以虛擬時鐘與關閉的 LagPolicy 建構，不採 Worker；每個 rAF 最多前進的 tick 數與分頁隱藏時暫停依 client-architecture.md §6；重播表頭寫入 lag_policy 與 clock 種類；注入 250 ms 主執行緒阻塞與 3 秒分頁隱藏：沒有任何一分作廢、server_lag 為 0、恢復時 sim tick 等於隱藏時 | D48(4) |
  | WL-84 | 工程 | client | 12, 83 | loopback 與雙客戶端一致：同一份 canonical 輸入紀錄在 loopback 與雙客戶端路徑下 sim 雜湊與事件串相同 | D48(4) |
  | WL-85 | 工程 | client | 57, 63, 83 | 可玩預覽（§4.3）：單打對 AI（Easy、Normal，難度參數用起始值，WL-66 鎖定後更新）走 WL-83 的 loopback，硬地；e2e：Playwright 以腳本化鍵盤事件對 Easy 打完一場，恰有一個終態、比分與 sim 一致；角色依 §4.3 的條件，否則灰盒膠囊；gate 報告分兩行並列「未含」，可報成可玩但標明預覽 | D67(2)(3) |
  ```

  Now:

  (nothing)

  49. Was:

  ```
  - 鎖定表就是票表裡型為「決定」的票；提案者與鎖定者寫在完成欄。
  ```

  Now:

  ```
  - 鎖定表就是 docs/plans/20261208-three-js/ 票表裡型為「決定」的票；提案者與鎖定者寫在完成欄。
  ```

  50. Was:

  ```
  M1 在 WL-02、WL-03、WL-06 合併後開工，不必等 M0 全部出口；M1 的放行仍須 M0 出口先通過（D67(4)）。M0 出口凍結 rules_version 與 S_ball 之前做的片段與 M1 組建，凍結後重驗：片段接觸幀驗收以凍結值為準，不過就由管線重生。只列 epic，每項指向它服務的放行條件或決定。
  
  | 關卡 | epic | 依賴 | 服務 |
  |---|---|---|---|
  | M1 | 素材量產、asset-lint 全量與片段清單；三種場地共用場地網格、只換 KTX2 貼圖，draw call 不變，放不進場景預算時先砍草地、再砍紅土 | 14, 17, 18 | D45、D48(6)、D21、D28、D65(3) |
  | M1 | 角色動畫執行期（mixer 時間由 sim 設定，根位移只來自 sim） | 14, 56 | D48(7)、D28 |
  | M1 | 單機對 AI 三難度，從可玩預覽擴充；對 AI 的場地選擇只列 WL-69a、WL-69b 綠的場地 | 66, 85 | D1、D48(4)、D29、D65(3) |
  | M1 | DOM 覆蓋層、兩個語言（zh-Hant、en）的訊息資源表與語言判讀，只做 player-flow 標 M1 的列；案例編號表（skeptic） | docs/ux、docs/qa | D10、D15、D56、D66 |
  | M1 | 體力小條（docs/ux）；本機日誌記體力降到 0 的次數 | 35b | D65(2) |
  | M1 | 遙測收集端；試玩組建的本機日誌自動上傳（失敗才給匯出）與上傳成功率；遺失率約定（architect 與 skeptic 在 M1 前定） | 05 | D17(3)、D25(4)、D68(3) |
  | M1 | 基準機流暢度、首載、handler；M1 通過須有實測值 | 60 | D42(3)、D43(3) |
  | M1 | 渲染與載入故障路徑、升 three 的門檻、軟體渲染擋下的 L4 案例 | 14 | D47、D54 |
  | M1 | 文案機械檢查與完整一場的畫面斷言，兩個語言各跑；英文版面不破版 | player-flow.md | D56、D66(3) |
  | M1 | 條件式引拍姿勢片段；條件式 Worker 搬移（觸發則 N2、N3 套件在新拓撲重跑，列為放行項） | 16, 18, 62, 82 | D44(2)、D43(6) |
  | M1 | 試玩組建；單機試玩；人工項各一次（輸入法、薄膜鍵盤、基準機完整一場）；沒有 12 人寫「未測」，該模式不開 | A8、A20 | D1、D50(3)、D67(5) |
  | M2 | 開工前須有網域（含萬用字元憑證）與雲端帳號 | owner 提供 | D69(3) |
  | M2 | 配對器、房碼登記表、簽章票、registry_warming、房碼掃描腳本；房主選場地 | 26 | D41、D14、D34(4)、D65(3) |
  | M2 | 斷線、AFK、重連預算、「不等了」、恢復倒數、終局分之後的離開 | 47 | D6、D11、D12、D51 |
  | M2 | 區域（暫定）與成本定案；TLS 與反向代理路徑的協定負載（M2 前沒被測過）；房間壓測；殺一個行程；bot soak 累計場數 | 26, 73, 77, 78 | D9、D40(2)、D52、D69 |
  | M2 | 重同步次數的閾值（PO 在試玩前鎖定）；連線 1v1 試玩；單打黃金重播進版控；每場紀錄保留；內測伺服器端 RTT 與 jitter 是第一份真實樣本，N3 低估時走新決定 | 45, 73, 80 | D37(7)、D1、D26(7)、D55、D69(2) |
  | M3a | 佇列、隱藏評分、token 單一狀態、RTT 門檻讀唯一估計器；配對與排位固定硬地；配對器壓測；陌生人入口的我方終止列 | 08, 78 | D5、D13、D16、D52、D65(3) |
  | M3b | 排位賽（功能開關後）、評分、重放驗證、時間戳保護帶重審 | 72 | D7、D55、D37(3) |
  | M4 | 雙打球權與雙打球場；單打重播原檔原雜湊通過；每間 4 人壓測 | 80 | D4、D26(7)、D9 |
  | 未排程 | 換傳輸，成本在 WL-76，N3 結果出來後才決定是否排程 | 76 | D35(4) |
  ```

  Now:

  ```
  M1 在 WL-02、WL-03、WL-06 合併後開工，不必等 M0 全部出口；M1 的放行仍須 M0 出口先通過（D67(4)）。M0 出口凍結 rules_version 與 S_ball 之前做的片段與 M1 組建，凍結後重驗：片段接觸幀驗收以凍結值為準，不過就由管線重生。epic 表是本次規劃的票券提案，在 docs/plans/20261208-three-js/，本文件不收錄；每項指向它服務的放行條件或決定。
  ```

  51. Was:

  ```
  | 物理、規則、發射器、bot 名單與門檻、S_ball 校準步驟 | docs/engineering/physics-and-rules-spec.md |
  ```

  Now:

  ```
  | 物理、規則的模擬實作、發射器、bot 名單與門檻、S_ball 校準步驟 | docs/engineering/physics-and-rules-spec.md |
  | 賽制、發球與第二發、體力、場地的玩法設計 | docs/product/（product-owner 撰寫） |
  ```

  52. Was:

  ```
  | 遙測欄位、N 剖面登記表、案例編號、同 tick 預期表、時鐘案例 | docs/qa |
  ```

  Now:

  ```
  | 遙測欄位 | 契約程式碼（位置在 docs/engineering/architecture.md），docs/qa 只引用 |
  | N 剖面登記表、案例編號、同 tick 預期表、時鐘案例 | docs/qa |
  | M0 票表、M1 以後的 epic 表 | docs/plans/20261208-three-js/ |
  ```

  </details>

- `docs/qa/failure-scenarios.md` (skeptic): 1 change

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照；對 docs/product/vision-and-scope.md §6、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 未對照，網路與協定的名稱依決定引用；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 .claude/rules 的文件與測試規則；對 docs/product/vision-and-scope.md §6、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  </details>

- `docs/qa/test-strategy.md` (skeptic): 1 change

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照；對 docs/product/vision-and-scope.md、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 未對照，網路與客戶端的名稱依決定引用；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 .claude/rules 的文件、測試、readiness 與審計規則；對 docs/product/vision-and-scope.md、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  </details>


### W20, W21, W22 (taken in at: after the work list)

> **W20**, to "M1 與 M2 的 12 人試玩（含至少 2 位筆電或薄膜鍵盤使用者）與觀察員由誰提供？": 觀察員到底是什麼? 作用是幹嘛的? 我就是網球競技要觀察員幹嘛?
>
> **W21**: docs/engineering/physics-and-rules-spec.md .claude/rules/docs-source-of-truth.md：§9.3 第 1、2 項的「原因：」句和 §2 原本的「真的模擬球拍碰撞，兩端會算出不同結果」都已刪除，但 §2 仍留一句理由：「客戶端預測、伺服器判定與 AI 共用一個確定性函數，D2 的 ≤1 tick 才有成立的可能（D26）」。「才有成立的可能」說的是為什麼要共用同一個函數，這是決定背後的理由，仍寫在文件裡。規則要求「照決定寫出現況，在讀者會問為什麼的地方點名編號（`D4`），不重抄理由」。 該改成：刪掉 §2 這句的理由子句「D2 的 ≤1 tick 才有成立的可能」。前一句已寫明 predictContact、伺服器判定與 AI 呼叫同一個函數、沒有旁路，只需在那句後面點名 D26。想知道理由的讀者去 docs/decisions.md 查。 這那這問題為什麼沒修正?
>
> **W22**, to "owner 是否接受伺服器把每場的輸入紀錄與控制紀錄（含 token）保留 30 天，作為重現線上問題與排位可重算之用？": 我他媽是在做遊戲，你那些需要確認的問題到底在問什麼?
>

owner 後來的話改了五件事。W18 讓流暢度與揮拍可見性改以 60 fps 為放行；W15 讓基準機改成團隊現用的筆電。W3 與 W4 讓檢舉鈕確定不放；W4 與 W22 讓內測讀數者交給排程 agent。W21 要求刪掉 spec §2 殘留的理由句，W22 讓之後只問 owner 給得出的東西。其餘決定照舊。
- D70 replaces D42: (1) 修改 D3 與原 D42(1)，放行門檻如下： - 量測條件：基準機（見 (3)）、Chrome 最新版、1080p、渲染解析度 1.0、測試螢幕固定 60 Hz。 - 判準：以 rAF 回呼時間戳算出的間隔 p95 ≤20 ms，即至少 95% 的幀沒有掉幀。不寫 ≤16.7 ms，因為剛好穩定 60 fps 的機器會被時間戳抖動判失敗。 - 樣本照舊：3 場 bot 對 bot、每場 5 分鐘，三場合併後算百分位，不取各場平均。 - 間隔 >34 ms 的幀占比與最長單幀只記錄。畫面不封頂。 (2) 達不到時，依序砍渲染成本，每砍一步重量一次： 1. 關原生 MSAA。 2. 角色陰影從 1024² 改為 512²。 3. 降場景三角形。 4. 降角色三角形，並重跑 asset-lint。 不動渲染解析度，也不加動態解析度（D48(3)）。全部砍完仍不過時，由 product-owner 以新決定退到 30 fps 版（p95 ≤34 ms，量法同原 D42），並在決定中寫明已砍的項目。不得悄悄放寬。 (3) 基準機改為團隊現在用的筆電（W15），取代 D3 與原 D42 的「Intel Iris Xe 筆電」。 - product-owner 在第一次量測時，把 CPU、GPU、記憶體、螢幕更新率與電源模式記進 docs/product。 - 雙顯卡筆電在 Windows 圖形設定中強制瀏覽器用內顯，並插電、用平衡模式量測。面板若高於 60 Hz，量測時設為 60 Hz。 - 內顯若明顯強於 Iris Xe 級，報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電。 - 不以 CI 軟體 GL、桌機顯卡或「未測」代替。 (4) 原 D42(2)(3)(4) 其餘照舊： - 模擬、輸入時間戳、判定與音效排程不依賴幀率。在 20、30、60、144 fps 節流下，雜湊與音效排程 tick 必須相同。 - 流暢度與首載兩列在 M1 組建於基準機量測，M1 通過須有實測值且達標；M2 連線組建再量一次。 - M0 灰盒只量 JS 每幀時間與 handler 延遲。 - Edge、Firefox 支援但不承諾幀率，只靠夜跑記錄；Safari 不在範圍（W17）。 (5) D48(7) 的「p95 >34 ms 的場次不納入手感結論」，改為讀本案放行門檻的設定值，目前是 20 ms。
- D71 replaces D44: (1) 修改 D3：按鍵到揮拍的時間改以毫秒表述，不再寫「2 幀」。 - 量法：從 keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算（D21(4)）。 - 在 20、30、60、144 fps 節流測試上量；M0 灰盒在基準機上量。 - 鎖定值以 60 fps 為放行基準（W18），以推導決定：一個渲染間隔（16.7 ms）加上量到的 handler 延遲 p99。不取觀察到的 p95 反推。30 fps 的值只記錄。 - 鎖定前，vision 不寫數字，這項不是放行條件。鎖定後掛在 M1，與流暢度同機同次量測。 - 若依 D42 以新決定退到 30 fps，本項改以 30 fps 重新推導並鎖定。 (2) 引拍準備姿勢維持條件式。下列任一成立才做： - D21(4) 的重定時倍率超標。 - 第一週的 3 段揮拍片段在 60 fps 渲染下掃相位（keydown 對幀邊界每 4 ms 取一點），取最壞相位時，可見的前揮幀數低於 N。 N 由 architect 在量測前提案，product-owner 在量測前鎖定並記入 docs/product，量測後不得改。若退到 30 fps，用同一個 N 在 30 fps 重量一次。 觸發後，地面正手、反手各一個引拍片段進 M1 片段清單。這仍是純視覺，不進調參表，不改接觸 tick 與判定窗。 (3) 「擊球音效與接觸事件排程到同一 tick」保留為排程測試，不寫成玩家聽到的同步。M1、M2 的本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不可用時記「缺」。這兩項只走日誌，不當放行條件。
- D72 replaces D50: (1) gate 列以內容雜湊為鍵：sim、protocol、net、server、client、assets、訊息資源表各一個，依賴方向為 sim ← net ← client。某套件的雜湊變動時，只有依賴它的列過期。 - rules_version、protocol_version、rules_hash，以及 Node 與 three 的版本，由 lockfile 與套件內容涵蓋。 - 瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。 - 基準機列另記機器規格：CPU、GPU、是否強制內顯、螢幕更新率。規格與 docs/product 記錄的基準機（D42(3)）不同，即視為未測。 (2) 發布當日，在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播。過不了就擋釋出，處理方式須新決定（同 D32 對 beta 的處理）。 (3) 不另設 RC 流程，RC 就是關卡出口的那個 commit。 - 人工項：注音、倉頡、日文 IME 各打完一場；至少 2 台薄膜或筆電鍵盤跑 3 鍵組合表與發球 4 鍵組合表；基準機完整打一場。 - 人工項在 M1 與 M2 出口各做一次。這些列以 client 與 assets 雜湊為鍵，之後只有這兩者變動才重做。 (4) 關卡出口後只收 gate 失敗的修正，每個修正依影響表重跑。 - 例外：diff 只含訊息資源表的修正可以進，條件是重跑 L0 字串檢查與受影響案例（含文案對帳），並在 gate 報告列出改了哪幾則 T 編號。 - diff 含其他檔案，仍走完整影響表。
- D73 replaces D7: (1) 身分：排名只綁伺服器端保存的瀏覽器 token 與訪客暱稱。暱稱首次自動產生，之後可改。v1 不做帳號，也不做找回碼。進入排位賽前，以一句話明講「清除瀏覽器資料或換裝置會失去段位」，並要求玩家確認。 (2) 暱稱過濾在伺服器端： - 先正規化全形、半形與符號，再比對進版控的詞表。詞表含常見諧音，涵蓋中文與英文（D66）。 - 詞表由實作的 agent 維護，走一般合併並跑 L0 案例，不靠人工審核。 - 命中詞表時，拒絕這次變更並保留原暱稱。 (3) v1 不放檢舉鈕，也不做封 token 與人工處置。 (4) 詞表擋不到的暱稱與惡意行為列為已知風險。檢舉與處置留到 v1.1，屆時須指名處理者，並以新決定加入。
- D74 is added: (1) architect 刪除 docs/engineering/physics-and-rules-spec.md §2 的理由子句「D2 的 ≤1 tick 才有成立的可能」。前一句已寫明 predictContact、伺服器判定與 AI 呼叫同一個函數、沒有旁路，只在該句後點名 D26，不另寫理由。 (2) 這句漏改的原因：上一輪只刪了被逐條點名的句子，沒有對全文逐句檢查。 (3) 因此 architect 這次全文重讀，凡是說明決定背後理由的句子（例如寫「才能」「才有可能」「因為」「原因」「為了」者），一律改成現況加上 D 編號。 (4) D26 本身不變，只改文件。
- D75 is added: (1) 從本案起，向 owner 提問只限三類： - 只有 owner 能提供的資源：網域與萬用字元憑證、雲端帳號、CI 帳號與用量（D69(3)、A22）。 - 真人試玩者（A20）。 - 只有 owner 能做的出貨取捨，例如 A20 的「好玩未測仍出貨」。 技術選型、數值、規則細節、流程、測試人力安排、資料保留期、素材相容性，都由本桌依已定原則決定並記入 docs/decisions.md，不再向 owner 確認。 (2) 必須問 owner 時： - 用玩家或花費的白話，一題一句。 - 附預設答案，並寫明「不回答就照預設」。 - 不用 tick、觀察員、端點、遙測欄位這類術語。 owner 沒回答的題目照預設開工（D67(5)）。 (3) W16：Kimodo 輸出的骨架能不能套到 Meshy 模型上，由 agent 在第一週素材 go/no-go 中自行調研與試做。 - 用 repo 內的腳本把 Kimodo 片段重定向到 rig_v1，結果寫進 go/no-go 紀錄。 - 不相容時照 D45 重生，或改用腳本化的重定向方式；仍不過就走 A2。 - 不向 owner 要樣本。 (4) A21 的紀錄保留期由本桌照 D55 決定，為 30 天，不再問 owner。
- D76 is added: (1) D52(4) 的讀數者是排程執行的 agent（W4）。它每日讀六個數字，日報與收集端（D17(3)）放在一起，不寫進 docs。日報只寫「記錄」或「關閉」，不寫「通過」。 (2) agent 只有關閉權，沒有開啟權。 - product-owner 鎖定自動關閉閾值之前，唯一的關閉規則是 D52(1) 已定的條件：voided_server 或 voided_desync 出現任一筆，就關閉所有陌生人入口 flag（M3a、M3b、雙打自動配對），並在日報附上該場的 match_id，供照 D55 重現。 - 其餘數字在鎖定前只記錄，並在日報標出異常。 - 開啟 flag 只能由關卡通過加上 product-owner 的決定。 (3) 自動關閉閾值照 D52(4)，由 product-owner 在內測第一週量到基線後鎖定，記入 docs/decisions.md。之後 agent 依閾值關閉。 (4) 修改 D67(5)：讀數者不再是 owner 側的依賴。之後會擋工作的 owner 側項目，只剩網域與雲端帳號、12 人試玩兩項。
- A19 is answered: W4：實作全是 agent，所以讀數者是排程執行的 agent，不是 owner 或 owner 指名的人。做法見新決定「內測讀數者由排程 agent 擔任，只有關閉權」。陌生人入口不再因缺讀數者而不開。
- A21 is answered: W22：owner 不裁決這題，交給本桌決定。本桌照 D55 保留每場的輸入紀錄與控制紀錄 30 天，只存在自家伺服器，只含 token 與對局事件，不接第三方，到期刪除。不再問 owner。
- A8 is answered: W8、W20：沒有觀察員，owner 也不打算安排，D68 已改為日誌自動上傳。W11：M0 灰盒用 bot，不用人。12 位試玩者由誰提供，owner 沒有回答，這部分仍照 A20：沒有人就是「未測」，該模式不開。

Read again:
- `docs/product/vision-and-scope.md` (product-owner): 32 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  2. Was:

  ```
  **平台**：桌機瀏覽器 Chrome、Edge、Firefox 最新版，只用鍵盤，需要 WebGL2。Safari（含 Mac 桌機）不在 v1 範圍（A17），Edge 與 Firefox 不承諾幀率（D42）。不做手機、觸控、手把。效能與延遲門檻只在 §8.3 的基準條件下承諾。
  ```

  Now:

  ```
  **平台**：桌機瀏覽器 Chrome、Edge、Firefox 最新版，只用鍵盤，需要 WebGL2。Safari（含 Mac 桌機）不在 v1 範圍（A17），Edge 與 Firefox 不承諾幀率（D70）。不做手機、觸控、手把。效能與延遲門檻只在 §8.3 的基準條件下承諾。
  ```

  3. Was:

  ```
  | 帳號註冊與第三方登入 | 沒有註冊或登入的入口與端點；身分只有瀏覽器 token 與暱稱（D7） |
  | 找回碼 | 不提供；清除瀏覽器資料或換裝置會失去段位（D7） |
  ```

  Now:

  ```
  | 帳號註冊與第三方登入 | 沒有註冊或登入的入口與端點；身分只有瀏覽器 token 與暱稱（D73） |
  | 找回碼 | 不提供；清除瀏覽器資料或換裝置會失去段位（D73） |
  ```

  4. Was:

  ```
  | 檢舉鈕 | 沒有檢舉入口（§5.1） |
  ```

  Now:

  ```
  | 檢舉鈕、封 token、人工處置 | 沒有檢舉入口，也沒有封鎖 token 或處置玩家的管理端（§5.1） |
  ```

  5. Was:

  ```
  ### 5.1 身分、暱稱與紀錄（D7）
  
  - 排名只綁伺服器端保存的瀏覽器 token 與訪客暱稱。首次自動產生暱稱，之後可改。
  - 進入排位賽前，以一句話明講「清除瀏覽器資料或換裝置會失去段位」，要求玩家確認。損失上限是定位賽的 5 場進度，因為排位賽在功能開關後。
  - 暱稱在伺服器端過濾：先正規化全形與半形及符號，再比對由人維護的詞表（含常見諧音）。
  - **沒有檢舉鈕**（A3）：沒有人固定處理檢舉，所以不放。只保留暱稱過濾與管理端手動封 token 的名單，由 owner 需要時維護，不承諾處理時程。
  - 被封 token 換號重來是已知風險，處理留到 v1.1。
  - 遙測只含 token 與對局事件，只存在自家伺服器（A5）。伺服器保留每場的輸入與控制紀錄 30 天，用來重現線上問題與排位重算，不用來自動處置（D55、A21）。
  ```

  Now:

  ```
  ### 5.1 身分、暱稱與紀錄（D73）
  
  - 排名只綁伺服器端保存的瀏覽器 token 與訪客暱稱。首次自動產生暱稱，之後可改。
  - 進入排位賽前，以一句話明講「清除瀏覽器資料或換裝置會失去段位」，要求玩家確認。
  - 暱稱在伺服器端過濾：先正規化全形、半形與符號，再比對進版控的詞表（含常見諧音，涵蓋中文與英文）。命中時拒絕這次變更，保留原暱稱。詞表由實作的 agent 維護，走一般合併並跑 L0 案例，不靠人工審核。
  - **沒有檢舉鈕**，也不封 token、不做人工處置。詞表擋不到的暱稱與惡意行為是已知風險（§10）；檢舉與處置留到 v1.1，屆時須指名處理者，並以新決定加入。
  - 遙測只含 token 與對局事件，只存在自家伺服器（A5）。伺服器保留每場的輸入與控制紀錄 30 天，到期刪除、不接第三方，用來重現線上問題與排位重算，不用來自動處置（D55、D75）。
  ```

  6. Was:

  ```
  - **開放條件**（目標假設，M3b 前由 product-owner 鎖定最終數字）：連續 7 天等待時間中位數 ≤45 秒、P90 ≤120 秒、放寬分差的配對占比 ≤20%。連續 3 天跌破條件就自動關回。未開放時顯示「排位賽尚未開放」，並導向 AI 與房碼局，不讓人無限等。另須 §8.3 的我方終止列通過、內測讀數者已指名（D52、A19）。
  ```

  Now:

  ```
  - **開放條件**（目標假設，M3b 前由 product-owner 鎖定最終數字）：連續 7 天等待時間中位數 ≤45 秒、P90 ≤120 秒、放寬分差的配對占比 ≤20%。連續 3 天跌破條件就自動關回。未開放時顯示「排位賽尚未開放」，並導向 AI 與房碼局，不讓人無限等。另須 §8.3 的我方終止列通過（D52）。開放只能由關卡通過加 product-owner 的決定；內測讀數的 agent 只能關閉（§8.3、D76）。
  ```

  7. Was:

  ```
  **M2 開工前**（D9、D69）：區域選定並標暫定（§5.2）；owner 提供網域（含萬用字元憑證）與雲端帳號，沒有就不開 M2。
  ```

  Now:

  ```
  **M2 開工前**（D9、D69）：區域選定並標暫定（§5.2）；owner 提供網域（含萬用字元憑證）與雲端帳號，沒有就不開 M2。
  
  **owner 側會擋工作的項目**只有兩項：M2 開工前的網域與雲端帳號，以及 M1、M2 的 12 人試玩（§8.1）。其餘未答的問題照預設開工（D67、D76）。
  ```

  8. Was:

  ```
  **素材管線 go/no-go**：與 M0 並行，第一週由 agent 自行產出並判定骨架相容性（A16），product-owner 決定 go 或換現成素材，理由記在 docs/decisions.md。授權不在查核項內（D8）。沒開始記「未測」，擋 M1、不擋 M0。通過條件全部成立：
  1. 至少 3 段 Kimodo 揮拍動作套到 Meshy 角色骨架，接觸幀與模擬擊球事件誤差 ≤1 tick，並量出每段的重定時倍率（D21）。
  ```

  Now:

  ```
  **素材管線 go/no-go**：與 M0 並行，第一週由 agent 自行產出，並用 repo 內腳本把 Kimodo 片段重定向到 rig_v1，相容性結果寫進 go/no-go 紀錄，不向 owner 要樣本（D75）。不相容時照 D45 重生或改用腳本化的重定向，仍不過走 A2。product-owner 決定 go 或換現成素材，理由記在 docs/decisions.md。授權不在查核項內（D8）。沒開始記「未測」，擋 M1、不擋 M0。通過條件全部成立：
  1. 至少 3 段 Kimodo 揮拍動作以腳本重定向到 Meshy 角色骨架，接觸幀與模擬擊球事件誤差 ≤1 tick，並量出每段的重定時倍率（D21）。
  ```

  9. Was:

  ```
  **手感試玩**：12 位沒參與開發的外部玩家，至少 6 位沒玩過網球遊戲、至少 2 位用筆電或薄膜鍵盤，每人 30 分鐘，無人指導，由 owner 或 owner 指名的人招募（A8）。12 人是方向性檢查，不是統計證明，所以通過規則寫成人數，不寫百分比。行為型指標由遙測判定，自陳只當輔助，矛盾時以行為為準。試玩組建每場自動上傳本機日誌，失敗才提供匯出；揮空率、球種數、撲球次數、失分原因、體力降到下限次數只走日誌，不當放行條件（D25、D68）。沒有人在場的手感結論標暫定。
  ```

  Now:

  ```
  **手感試玩**：12 位沒參與開發的外部玩家，至少 6 位沒玩過網球遊戲、至少 2 位用筆電或薄膜鍵盤，每人 30 分鐘，無人指導。試玩者由 owner 提供（D75、D76）；沒有人就寫「未測」，該模式不開（A20）。12 人是方向性檢查，通過規則寫成人數，不寫百分比。行為型指標由遙測判定，自陳只當輔助，矛盾時以行為為準。試玩組建每場自動上傳本機日誌，失敗才提供匯出；揮空率、球種數、撲球次數、失分原因、體力降到下限次數只走日誌，不當放行條件（D25、D68）。沒有人在場的手感結論標暫定。
  ```

  10. Was:

  ```
  只在指定條件下承諾，不承諾玩家自己的網路。基準機：Intel Iris Xe 筆電、1080p、Chrome 最新版、測試螢幕 60 Hz，以團隊目前使用的筆電為準（A15）；型號不符就是「未測」，M1 不通過，不以其他顯卡或軟體 GL 代替（D42）。30 fps 只放寬畫面，模擬 60 Hz、判定窗口與揮拍響應不因幀率放寬（A18）。量測工具與百分位在 docs/qa。
  ```

  Now:

  ```
  只在指定條件下承諾，不承諾玩家自己的網路。基準機是團隊現在使用的筆電（D70）：Chrome 最新版、1080p、渲染解析度 1.0、測試螢幕固定 60 Hz；雙顯卡筆電強制瀏覽器用內顯，插電、平衡模式量測。機器規格記在 §11，量測時的規格與記錄不同就是「未測」（D72）。內顯明顯強於 Iris Xe 級時，報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電。不以 CI 軟體 GL 或桌機顯卡代替，M1 通過須有基準機實測值。模擬、輸入時間戳、判定與音效排程不依賴幀率，20、30、60、144 fps 節流下雜湊與音效排程 tick 相同（D70）。量測工具與百分位在 docs/qa。
  ```

  11. Was:

  ```
  | 流暢度 | rAF 間隔 p95 ≤34 ms（30 fps 下限）；60 fps 是目標，不封頂（D42） | 基準機，3 場 bot 對 bot 各 5 分鐘合併 | M1、M2 | architect |
  ```

  Now:

  ```
  | 流暢度 | rAF 回呼間隔 p95 ≤20 ms（60 fps 下至少 95% 的幀不掉幀）；不封頂；間隔 >34 ms 的幀占比與最長單幀只記錄（D70） | 基準機，3 場 bot 對 bot 各 5 分鐘，合併後算百分位 | M1、M2 | architect |
  ```

  12. Was:

  ```
  | 揮拍響應 | 按鍵到第一個前揮畫面的毫秒數，30 fps 放行、60 fps 目標；M0 灰盒量測後依推導鎖定，鎖定前不是放行條件（D44） | 基準機；客戶端預測，N0–N3 皆同 | M1 | architect 量測，product-owner 鎖定 |
  | 音效 | 擊球音效排程到接觸 tick，自動測試 100%；不宣稱聽到的同步（D44） | 自動測試 | M0 起 | architect |
  ```

  Now:

  ```
  | 揮拍響應 | keydown 的 event.timeStamp 到第一個含前揮姿勢的 rAF 時間戳（毫秒），引拍姿勢不算；以 60 fps 為放行基準，鎖定值＝一個渲染間隔（16.7 ms）加量到的 handler 延遲 p99，30 fps 只記錄；鎖定前不是放行條件（D71） | 基準機，與流暢度同機同次；客戶端預測，N0–N3 皆同 | M1 | architect 量測，product-owner 鎖定 |
  | 音效 | 擊球音效排程到接觸 tick，自動測試 100%；不宣稱玩家聽到的同步，輸出延遲只記本機日誌（D71） | 自動測試 | M0 起 | architect |
  ```

  13. Was:

  ```
  真實玩家的客戶端崩潰率在 v1 沒有事件可量，報告寫「未量」。「已知 P0 為 0」不當門檻，它只代表沒人發現。「無肉眼可見的球瞬移」不當門檻，因為主觀判斷寫不成自動測試，改用上表的代理指標。
  ```

  Now:

  ```
  真實玩家的客戶端崩潰率在 v1 沒有事件可量，報告寫「未量」。「已知 P0 為 0」與「無肉眼可見的球瞬移」不當門檻，球不瞬移用上表的代理指標（D3）。
  
  **流暢度不達標時**（D70）：依序砍渲染成本，每砍一步重量一次：關原生 MSAA；角色陰影 1024² 改 512²；降場景三角形；降角色三角形並重跑 asset-lint。不動渲染解析度，不加動態解析度。全部砍完仍不過，才由 product-owner 以新決定退到 30 fps（p95 ≤34 ms），決定中寫明已砍的項目；揮拍響應隨之以 30 fps 重新推導並鎖定（D71）。
  
  **內測讀數**（D76）：排程執行的 agent 每日讀 skeptic 定的六個數字（定義在 docs/qa），日報與收集端放在一起，只寫「記錄」或「關閉」，不寫「通過」。agent 只有關閉權：自動關閉閾值鎖定前（§11），唯一的關閉規則是 voided_server 或 voided_desync 出現任一筆，就關閉所有陌生人入口（M3a、M3b、雙打自動配對），日報附該場 match_id 供重現；其餘數字只記錄並標出異常。開啟只能由關卡通過加 product-owner 的決定。
  ```

  14. Was:

  ```
  容量目標是同時在線 1000 位玩家，約 500 間 1v1 房間；雙打每間 4 人，目標不縮。伺服器過載會讓兩方的判定一起偏移，所以負載是公平性的條件，不只是成本。
  ```

  Now:

  ```
  容量目標是同時在線 1000 位玩家，約 500 間 1v1 房間；雙打每間 4 人，目標不縮。
  ```

  15. Was:

  ```
  - **排位的完整性**：輸入機器人、小號、串通與被封 token 換號，v1 不處理（§5.1、§5.3）。偽造時間戳只能偵測加處置，優勢只寫量到的 tick 數，數字在 docs/engineering/netcode-architecture.md，現況未量測（D37）。固定 Perfect 時機的外掛線上偵測不到，只能從保留紀錄事後查，對外不宣稱已偵測作弊（D55）。快輸者可製造停滯取消幾分，作廢上限即界線（D36）。
  - **段位遺失**：清除瀏覽器資料或換裝置（例如網咖）會失去段位（D7）。
  ```

  Now:

  ```
  - **排位的完整性**：輸入機器人、小號、串通，v1 不處理（§5.1、§5.3）。偽造時間戳只能偵測加處置，優勢只寫量到的 tick 數，數字在 docs/engineering/netcode-architecture.md，現況未量測（D37）。固定 Perfect 時機的外掛線上偵測不到，只能從保留紀錄事後查，對外不宣稱已偵測作弊（D55）。快輸者可製造停滯取消幾分，作廢上限即界線（D36）。
  - **沒有檢舉與處置**：遇到惡意玩家只能自己離開；詞表擋不到的暱稱會出現在對手畫面上（D73）。
  - **段位遺失**：清除瀏覽器資料或換裝置（例如網咖）會失去段位（D73）。
  ```

  16. Was:

  ```
  - **首場新手**：撲球硬直、AI 先發與體力耗盡可能讓首場挫折，靠 M1 日誌與 bot 數字觀察（D19、D29、D65）。
  ```

  Now:

  ```
  - **首場新手**：撲球硬直、AI 先發與體力耗盡可能讓首場挫折，靠 M1 日誌與 bot 數字觀察（D19、D29、D65）。
  - **低階筆電與畫面**：基準機若強於 Iris Xe 級，低階筆電的幀率沒有證據；達不到 60 fps 時 M1 要先砍畫面，陰影與抗鋸齒變差（D70）。
  - **內測讀數**：自動關閉閾值鎖定前，作廢類以外的異常只記錄、不即時處理；agent 誤關時陌生人入口暫停，直到 product-owner 處理（D76）。
  ```

  17. Was:

  ```
  **基準機**（A15）：團隊目前使用的筆電；GPU 型號與螢幕更新率由量測者在 M0 灰盒量測前讀取並提供，product-owner 記於此（D42）。現況：未讀取。
  
  **內測讀數者**（A19）：未指名。
  ```

  Now:

  ```
  **基準機**（D70、D72）：團隊現在使用的筆電。product-owner 在第一次量測時記下 CPU、GPU、是否強制內顯、記憶體、螢幕更新率與電源模式；gate 的基準機列以此為準。現況：尚未量測，未記錄。
  
  **內測讀數者**：排程執行的 agent，只有關閉權（§8.3、D76）。
  ```

  18. Was:

  ```
  | 揮拍響應毫秒值（D44） | product-owner | M0 灰盒量測後 | 未定 |
  | 引拍姿勢觸發的 N、重定時倍率上限（D21、D44） | architect、user-advocate 提案，product-owner 鎖定 | 量測前 | 未定 |
  ```

  Now:

  ```
  | 揮拍響應毫秒值，以 60 fps 推導（D71） | product-owner | M0 灰盒量測後 | 未定 |
  | 引拍姿勢觸發的 N（60 fps）、重定時倍率上限（D21、D71） | N 由 architect 提案，倍率由 architect、user-advocate 提案，product-owner 鎖定 | 量測前，記於此 | 未定 |
  ```

  19. Was:

  ```
  | 內測自動關閉閾值（D52） | product-owner | 內測第一週 | 未定 |
  ```

  Now:

  ```
  | 內測自動關閉閾值，按 end_reason 拆（D52、D76） | product-owner | 內測第一週量到基線後 | 未定 |
  ```

  20. Was:

  ```
  - A8：12 人試玩由 owner 或 owner 指名的人招募。§8.1 依賴它。
  - A19：內測讀數者由 owner 或指名的一位擔任；沒有人就不開內測與陌生人入口。§5.3、§8.3 依賴它。
  - A20：試玩沒量到就是未通過，該模式不開。§7、§8.1 依賴它。
  - A21：伺服器保留每場紀錄 30 天。§5.1、§5.3 依賴它。
  - A22：CI 有 Chromium、Firefox 與 ARM64 的 runner；沒有 ARM64 時跨引擎檢查記「未測」。§7 依賴它。
  ```

  Now:

  ```
  - A20：試玩沒量到就是未通過，該模式不開。§7、§8.1 依賴它。
  - A22：CI 有 Chromium、Firefox 與 ARM64 的 runner；沒有 ARM64 時跨引擎檢查記「未測」。§7 依賴它。
  ```

  21. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 及仍待回答的 A20、A22 逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  22. Was:

  ```
  **平台**：桌機瀏覽器 Chrome、Edge、Firefox 最新版，只用鍵盤，需要 WebGL2。Safari（含 Mac 桌機）不在 v1 範圍（A17），Edge 與 Firefox 不承諾幀率（D70）。不做手機、觸控、手把。效能與延遲門檻只在 §8.3 的基準條件下承諾。
  ```

  Now:

  ```
  **平台**：桌機瀏覽器 Chrome、Edge、Firefox 最新版，只用鍵盤，需要 WebGL2。Safari（含 Mac 桌機）不在 v1 範圍（D48），Edge 與 Firefox 不承諾幀率（D70）。不做手機、觸控、手把。效能與延遲門檻只在 §8.3 的基準條件下承諾。
  ```

  23. Was:

  ```
  | 付費、內購、商店、廣告、第三方分析 | 客戶端沒有金流、廣告或第三方分析的請求；遙測只送自家伺服器（A5） |
  ```

  Now:

  ```
  | 付費、內購、商店、廣告、第三方分析 | 客戶端沒有金流、廣告或第三方分析的請求；遙測只送自家伺服器（D17） |
  ```

  24. Was:

  ```
  - 遙測只含 token 與對局事件，只存在自家伺服器（A5）。伺服器保留每場的輸入與控制紀錄 30 天，到期刪除、不接第三方，用來重現線上問題與排位重算，不用來自動處置（D55、D75）。
  ```

  Now:

  ```
  - 遙測與保留紀錄只含 token 與對局事件，只存在自家伺服器、不接第三方。伺服器保留每場的輸入與控制紀錄 30 天，到期刪除，用來重現線上問題與排位重算，不用來自動處置（D17、D55、D75）。
  ```

  25. Was:

  ```
  **素材管線 go/no-go**：與 M0 並行，第一週由 agent 自行產出，並用 repo 內腳本把 Kimodo 片段重定向到 rig_v1，相容性結果寫進 go/no-go 紀錄，不向 owner 要樣本（D75）。不相容時照 D45 重生或改用腳本化的重定向，仍不過走 A2。product-owner 決定 go 或換現成素材，理由記在 docs/decisions.md。授權不在查核項內（D8）。沒開始記「未測」，擋 M1、不擋 M0。通過條件全部成立：
  ```

  Now:

  ```
  **素材管線 go/no-go**：與 M0 並行，第一週由 agent 自行產出，並用 repo 內腳本把 Kimodo 片段重定向到 rig_v1，相容性結果寫進 go/no-go 紀錄，不向 owner 要樣本（D75）。不相容時照 D45 重生或改用腳本化的重定向，仍不過就換成現成模型與動作庫（D45）。product-owner 決定 go 或換現成素材，理由記在 docs/decisions.md。授權不在查核項內（D8）。沒開始記「未測」，擋 M1、不擋 M0（D57）。通過條件全部成立：
  ```

  26. Was:

  ```
  no-go 時走 A2，換成現成模型與動作庫，共用骨架與動作集的設計不變，外觀來源、40 MB 預算與 M1 工期重估。
  ```

  Now:

  ```
  no-go 時換成現成模型與動作庫，共用骨架與動作集的設計不變，外觀來源、40 MB 預算與 M1 工期重估（D45、D57）。
  ```

  27. Was:

  ```
  **進度失控與砍線**：判斷點是某一關在最多 2 輪重測後仍未通過（A4）。先延後 M4 的 2v2 自動配對，房碼雙打保留；紅土與草地可各自延後，第二發與體力不砍（D65）；只記錄的量測項先於擋關卡項延後（D49）。不砍手感與連線品質。容量不足見 §8.4。
  ```

  Now:

  ```
  **進度失控與砍線**：判斷點是某一關在最多 2 輪重測後仍未通過；M0 沒有試玩輪次，失敗只依 D2 與 D35 處理，延後順序由 product-owner 決定並記錄理由（D57）。先延後 M4 的 2v2 自動配對，房碼雙打保留（D1）；紅土與草地可各自延後，第二發與體力不砍（D65）；只記錄的量測項先於擋關卡項延後（D49）。不砍手感與連線品質。容量不足見 §8.4。
  ```

  28. Was:

  ```
  - **語言與平台**：英文文案未經母語審稿；語言判錯的玩家要自己改網址或瀏覽器語言（D66）。不支援 Safari，Mac 玩家被排除（A17）。
  ```

  Now:

  ```
  - **語言與平台**：英文文案未經母語審稿；語言判錯的玩家要自己改網址或瀏覽器語言（D66）。不支援 Safari，Mac 玩家被排除（D48）。
  ```

  29. Was:

  ```
  只在指定條件下承諾，不承諾玩家自己的網路。基準機是團隊現在使用的筆電（D70）：Chrome 最新版、1080p、渲染解析度 1.0、測試螢幕固定 60 Hz；雙顯卡筆電強制瀏覽器用內顯，插電、平衡模式量測。機器規格記在 §11，量測時的規格與記錄不同就是「未測」（D72）。內顯明顯強於 Iris Xe 級時，報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電。不以 CI 軟體 GL 或桌機顯卡代替，M1 通過須有基準機實測值。模擬、輸入時間戳、判定與音效排程不依賴幀率，20、30、60、144 fps 節流下雜湊與音效排程 tick 相同（D70）。量測工具與百分位在 docs/qa。
  ```

  Now:

  ```
  只在指定條件下承諾，不承諾玩家自己的網路。基準機是團隊現在使用的筆電（D70）：Chrome 最新版、1080p、渲染解析度 1.0、測試螢幕固定 60 Hz；雙顯卡筆電強制瀏覽器用內顯，插電、平衡模式量測。機器規格記在 §11，量測時的規格與記錄不同就是「未測」（D72）。內顯明顯強於 Iris Xe 級（D3 原定的基準機）時，報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電。不以 CI 軟體 GL 或桌機顯卡代替，M1 通過須有基準機實測值。模擬、輸入時間戳、判定與音效排程不依賴幀率，20、30、60、144 fps 節流下雜湊與音效排程 tick 相同（D70）。量測工具與百分位在 docs/qa。
  ```

  30. Was:

  ```
  **流暢度不達標時**（D70）：依序砍渲染成本，每砍一步重量一次：關原生 MSAA；角色陰影 1024² 改 512²；降場景三角形；降角色三角形並重跑 asset-lint。不動渲染解析度，不加動態解析度。全部砍完仍不過，才由 product-owner 以新決定退到 30 fps（p95 ≤34 ms），決定中寫明已砍的項目；揮拍響應隨之以 30 fps 重新推導並鎖定（D71）。
  ```

  Now:

  ```
  **流暢度不達標時**（D70）：先砍畫面成本，每砍一步重量一次；砍除的步驟、順序與數值在 docs/engineering/client-architecture.md。不動渲染解析度，不加動態解析度。全部砍完仍不過，才由 product-owner 以新決定退到 30 fps（p95 ≤34 ms），決定中寫明已砍的項目；揮拍響應隨之以 30 fps 重新推導並鎖定（D71）。
  ```

  31. Was:

  ```
  - A22：CI 有 Chromium、Firefox 與 ARM64 的 runner；沒有 ARM64 時跨引擎檢查記「未測」。§7 依賴它。
  ```

  Now:

  ```
  - A22：CI 有 Chromium、Firefox 與 ARM64 的 runner；沒有 ARM64 時跨引擎檢查記「未測」。§7 依賴它。
  - 尚無編號（docs/decisions.md 未登記）：§1 的目標玩家、§5.3 的排位開放條件數字，兩者都是 product-owner 的目標假設。
  ```

  32. Was:

  ```
  | N0–N3、「合法擊球」與 completed 的定義、測試案例（含壓測）、失敗情境 | docs/qa/test-strategy.md、docs/qa/failure-scenarios.md |
  ```

  Now:

  ```
  | N0–N3、「合法擊球」與 completed 的定義、測試案例（含壓測） | docs/qa/test-strategy.md |
  | 各出錯情境的測試案例、驗證層與證據 | docs/qa/failure-scenarios.md；出錯情境與預期行為的定義處是本文件 §6，該文件引用 §6、不另立定義 |
  ```

  </details>

- `docs/ux/controls-and-game-feel.md` (user-advocate): 28 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，也對照了 docs/ux/player-flow.md 的現況文字。目前尚無實作，沒有任何內容對照過程式碼或實測數據；也還沒對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照，也對照了 docs/ux/player-flow.md 的現況文字。目前尚無實作，沒有任何內容對照過程式碼或實測數據；也還沒對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  2. Was:

  ```
  按鍵到前揮第一幀的響應門檻在 vision §8.3，以毫秒計（D44(1)），只量未緩衝的按鍵；停頓與追回期間按鍵也要達標（§7.3）。
  ```

  Now:

  ```
  按鍵到前揮第一幀的時間以毫秒計，鎖定值以 60 fps 為基準推導，鎖定後寫在 vision §8.3（D71(1)）；只量未緩衝的按鍵，停頓與追回期間按鍵也要達標（§7.3）。
  ```

  3. Was:

  ```
  接觸 tick ＝ keydown 的 tick ＋ 接觸延遲（表 A）。揮拍動畫（前揮）從 keydown 之後的第一個渲染幀開始，響應門檻在 vision §8.3（D44(1)）。接觸 tick 只由 keydown 決定，與 keyup 和按住時長無關。
  ```

  Now:

  ```
  接觸 tick ＝ keydown 的 tick ＋ 接觸延遲（表 A）。揮拍動畫（前揮）從 keydown 之後的第一個渲染幀開始，響應門檻鎖定後寫在 vision §8.3（D71(1)）。接觸 tick 只由 keydown 決定，與 keyup 和按住時長無關。
  ```

  4. Was:

  ```
  | 上旋不失誤 | 上旋發球任何等級都不會發球失誤，吊球鍵發球與自動發球也都是上旋。失誤只會出在平擊、切削與邊角落點的晚按，所以只按一個擊球鍵的新手不會因發球連續失分（D65(1)） | M1 |
  ```

  Now:

  ```
  | 上旋不失誤 | 上旋發球任何等級都不會發球失誤，吊球鍵發球與自動發球也都是上旋。失誤只會出在平擊、切削與邊角落點的晚按（D65(1)） | M1 |
  ```

  5. Was:

  ```
  - 客戶端回饋窗口由 predictContact 把判定窗口各縮 D2 容許的 1 tick 算出，不另存數字，讓伺服器判的等級不會比玩家看到的差。docs/qa 的等級邊界掃描要求「判定較差」為 0；大於 0 就退回重議，不靜默放寬窗口。
  - 代價：邊界上的完美擊球可能沒有完美回饋。由 M1 的抱怨紀錄處理（§13）。
  ```

  Now:

  ```
  - 客戶端回饋窗口由 predictContact 把判定窗口各縮 D2 容許的 1 tick 算出，不另存數字。docs/qa 的等級邊界掃描要求「判定較差」（伺服器判的等級比玩家看到的差）為 0；大於 0 就退回重議，不靜默放寬窗口。
  - 邊界上的完美擊球可能沒有完美回饋；有人試玩時的這類回饋記在本機日誌（§13）。
  ```

  6. Was:

  ```
  - 擊球音效分 Perfect、Good、Late 三種，音高與音量隨球速變化。擊球音效排程到接觸事件的同一 tick（vision §8.3）。這是排程上的保證，不代表玩家聽到時是同步的：輸出裝置的延遲（例如藍牙耳機）量不到也補不了，本機日誌只做記錄（§13，D44(3)）。對手的擊球只有擊球音效，沒有判定字、停頓與鏡頭反應。
  ```

  Now:

  ```
  - 擊球音效分 Perfect、Good、Late 三種，音高與音量隨球速變化。擊球音效排程到接觸事件的同一 tick（vision §8.3）。這是排程上的保證，不代表玩家聽到時是同步的：輸出裝置的延遲（例如藍牙耳機）量不到也補不了，本機日誌只做記錄（§13，D71(3)）。對手的擊球只有擊球音效，沒有判定字、停頓與鏡頭反應。
  ```

  7. Was:

  ```
  - 響應門檻在 vision §8.3，以毫秒計，量的是前揮第一幀；引拍準備姿勢不算（D21、D44）。
  ```

  Now:

  ```
  - 響應時間以毫秒計，量的是前揮第一幀，引拍準備姿勢不算；鎖定後的門檻在 vision §8.3（D21、D71(1)）。
  ```

  8. Was:

  ```
  - 固定的接觸延遲要求動作從起手到接觸壓進很短的時間，但 Kimodo 的原始揮拍通常更長，壓太多會看起來抽搐。每個揮拍片段另量一個值：「原始動作從起手到接觸的時間 ÷ 接觸延遲」，在素材管線 go/no-go 條件 1 量測（D21(3)）。倍率上限在第一週由 user-advocate 與 architect 提案、product-owner 鎖定，鎖定的值寫在 vision §7；鎖定前這裡不寫數字（D21）。
  - **引拍準備姿勢的觸發**：以下兩個條件任一成立才做（D44(2)）：
    1. 重定時倍率超標。
    2. 第一週的 3 段揮拍片段在 30 fps 渲染下掃描相位，取最壞相位時，前揮可見幀數低於 N。N 由 architect 在量測前提案，product-owner 在量測前鎖定，量測後不改。
  ```

  Now:

  ```
  - 每個揮拍片段另量重定時倍率：「原始動作從起手到接觸的時間 ÷ 接觸延遲」，在素材管線 go/no-go 條件 1 量測（D21(3)）。倍率上限在第一週由 user-advocate 與 architect 提案、product-owner 鎖定，鎖定的值寫在 vision §7；鎖定前這裡不寫數字（D21）。
  - **引拍準備姿勢的觸發**：以下兩個條件任一成立才做（D71(2)）：
    1. 重定時倍率超標。
    2. 第一週的 3 段揮拍片段在 60 fps 渲染下掃相位（keydown 對幀邊界每 4 ms 取一點），取最壞相位時，前揮可見幀數低於 N。N 由 architect 在量測前提案，product-owner 在量測前鎖定並記入 docs/product，量測後不改。流暢度若依 D70(2) 以新決定退到 30 fps，用同一個 N 在 30 fps 重量一次。
  ```

  9. Was:

  ```
  「模擬」層的數字進 rules 表（rules_version），握手時雙方比對；「渲染」層的數字不進表。模擬層的起始值與現行值只定義在 rules 表與它產生的數值表（docs/engineering/physics-and-rules-spec.md，D26(6)）；下面兩張表的模擬層列只列名稱、層、備註與調整依據，渲染層、手感目標與素材目標才寫數值。rules_version 在 M0 出口凍結，之後以輪為單位修改：M1 每輪 12 人試玩期間模擬數字不動，輪與輪之間才改表升版；渲染層只有擊球停頓可以在試玩中調整，每次調整都記錄（D27(1)）。M1 通過或第 2 輪重測結束時由 product-owner 鎖定，M2 沿用，只動渲染層。沒有 12 人試玩時，旋鈕維持起始值，手感結論標暫定（A8、D68）。
  ```

  Now:

  ```
  「模擬」層的數字進 rules 表（rules_version），握手時雙方比對；「渲染」層的數字不進表。模擬層的起始值與現行值只定義在 rules 表與它產生的數值表（docs/engineering/physics-and-rules-spec.md，D26(6)）；下面兩張表的模擬層列只列名稱、層、備註與調整依據，渲染層、手感目標與素材目標才寫數值。rules_version 在 M0 出口凍結，之後以輪為單位修改：M1 每輪 12 人試玩期間模擬數字不動，輪與輪之間才改表升版；渲染層只有擊球停頓可以在試玩中調整，每次調整都記錄（D27(1)）。M1 通過或第 2 輪重測結束時由 product-owner 鎖定，M2 沿用，只動渲染層。沒有 12 人試玩時，旋鈕維持起始值，手感結論標暫定（A20、D68）。
  ```

  10. Was:

  ```
  | 擊球停頓 | 渲染 | Perfect 60 ms、Good 30 ms、Late 0 | 試玩者回饋「打擊沒感覺」或「卡」。步階 ±15 ms，每次調整都記錄；幀時間 p95 >34 ms 的場次不納入（D48(7)） |
  ```

  Now:

  ```
  | 擊球停頓 | 渲染 | Perfect 60 ms、Good 30 ms、Late 0 | 試玩者回饋「打擊沒感覺」或「卡」。步階 ±15 ms，每次調整都記錄；幀時間 p95 超過流暢度放行門檻的場次不納入，門檻讀設定值，目前 20 ms（D70(5)） |
  ```

  11. Was:

  ```
  - handler 延遲 p99、rAF 間隔 p95（D43(3)）；AudioContext 的 baseLatency 與 outputLatency，不可用時記「缺」（D44(3)）。
  ```

  Now:

  ```
  - handler 延遲 p99、rAF 間隔 p95（D43(3)）；AudioContext 的 baseLatency 與 outputLatency，不可用時記「缺」（D71(3)）。
  ```

  12. Was:

  ```
  試玩組建（不是玩家版）在每場結束時自動把日誌上傳到 M1 起就有的收集端，走獨立通道（D17(3)、D68(3)）。開場顯示 K14；上傳失敗時才顯示 K15，並提供「匯出」（Export）按鈕。上傳成功率的量測在 docs/qa。缺日誌的人，該項記為「缺」，不補值，報告列出缺失人數，不因此多放一輪（D25(4)）。12 人的來源見 A8；沒有人就是「未測」，該模式不開（A20）。
  ```

  Now:

  ```
  試玩組建（不是玩家版）在每場結束時自動把日誌上傳到 M1 起就有的收集端，走獨立通道（D17(3)、D68(3)）。開場顯示 K14；上傳失敗時才顯示 K15，並提供「匯出」（Export）按鈕。上傳成功率的量測在 docs/qa。缺日誌的人，該項記為「缺」，不補值，報告列出缺失人數，不因此多放一輪（D25(4)）。12 位試玩者只能由 owner 提供（D75(1)）；沒有人就是「未測」，該模式不開（A20）。
  ```

  13. Was:

  ```
  - **鬼鍵與薄膜鍵盤**：靠 docs/qa 的組合測試表與 M1 試玩組成（vision §8.1）處理。有組合被吃掉時，改鍵位或明寫為已知限制，不當放行條件。
  ```

  Now:

  ```
  - **鬼鍵與薄膜鍵盤**：靠 docs/qa 的組合測試表處理；M1 與 M2 出口各在至少 2 台薄膜或筆電鍵盤上跑 3 鍵組合表與發球 4 鍵組合表（D72(3)）。有組合被吃掉時，改鍵位或明寫為已知限制，不當放行條件。
  ```

  14. Was:

  ```
  - **30 fps 的前揮可見幀**：靠 §8.4 的條件式引拍姿勢處理；若沒觸發而實際仍偏晚，要等 M1 日誌才會知道（D44）。
  ```

  Now:

  ```
  - **前揮可見幀**：以 60 fps 量測，靠 §8.4 的條件式引拍姿勢處理；若沒觸發而實際仍偏晚，要等 M1 日誌才會知道。流暢度退到 30 fps 時照 §8.4 重量（D71(2)）。
  ```

  15. Was:

  ```
  5. **引拍觸發的 N 與 N_ik**：N 由 architect 在量測前提案、product-owner 鎖定（§8.4，D44(2)）；N_ik 由 architect 與 user-advocate 用第一週的 3 段揮拍量出，product-owner 鎖定（§8.3，D28(1)）。
  ```

  Now:

  ```
  5. **引拍觸發的 N 與 N_ik**：N 由 architect 在量測前提案、product-owner 鎖定（§8.4，D71(2)）；N_ik 由 architect 與 user-advocate 用第一週的 3 段揮拍量出，product-owner 鎖定（§8.3，D28(1)）。
  ```

  16. Was:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照，也對照了 docs/ux/player-flow.md 的現況文字。目前尚無實作，沒有任何內容對照過程式碼或實測數據；也還沒對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76，以及尚未由 owner 回答的假設 A20、A22 逐條對照，也對照了 docs/ux/player-flow.md 的現況文字。目前尚無實作，沒有任何內容對照過程式碼或實測數據；也還沒對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  17. Was:

  ```
  - 畫面上的鍵名依實體位置顯示：Chromium 以 keyboard.getLayoutMap 取得，其他瀏覽器寫「左手 WASD」這類位置說明。
  ```

  Now:

  ```
  - 畫面上的鍵名依實體位置顯示；瀏覽器取不到鍵盤配置時，改寫「左手 WASD」這類位置說明。取得方式見 docs/engineering/client-architecture.md。
  ```

  18. Was:

  ```
  這一節的每條規則都是模擬輸入契約在使用者端的部分。契約本身（輸入框、冗餘、缺口與遲到的降級）在 docs/engineering。
  ```

  Now:

  ```
  這一節的每條規則都是模擬輸入契約在使用者端的部分。契約本身（輸入框、冗餘、缺口與遲到的降級）在 docs/engineering。按鍵讀取用到的瀏覽器 API 在 docs/engineering/client-architecture.md。
  ```

  19. Was:

  ```
  | 鍵碼 | 遊戲按鍵一律用 event.code，不用 event.key。輸入法組字中（isComposing）的按鍵不觸發遊戲動作；沒有文字欄取得焦點時，即使輸入法開著（注音、倉頡、日文）也照常收按鍵 | M1 |
  ```

  Now:

  ```
  | 鍵位與輸入法 | 遊戲按鍵依實體位置判讀，不隨鍵盤配置或輸入法改變。輸入法正在組字時按下的鍵不觸發遊戲動作；沒有文字欄取得焦點時，即使輸入法開著（注音、倉頡、日文）也照常收按鍵 | M1 |
  ```

  20. Was:

  ```
  | 連發 | event.repeat 為 true 的 keydown 一律忽略；按住擊球鍵或空白鍵不會連發 | M1 |
  ```

  Now:

  ```
  | 連發 | 按住鍵時系統自動重複送出的按下一律忽略；按住擊球鍵或空白鍵不會連發 | M1 |
  ```

  21. Was:

  ```
  | 頁面行為 | 方向鍵與空白鍵 preventDefault，不捲動頁面 | M1 |
  ```

  Now:

  ```
  | 頁面行為 | 方向鍵與空白鍵不捲動頁面 | M1 |
  ```

  22. Was:

  ```
  - 一般觸及範圍與撲球範圍的兩個邊界都有遲滯寬容帶（表 B），寬度由 architect 定。M0 在 N0–N3 重放同一腳本：無遺失、無抖動時，兩端選出的類型不一致次數須為 0；加入遺失與抖動時，不一致計入「輸入降級」（D19、D20，欄位在 docs/qa）。
  ```

  Now:

  ```
  - 一般觸及範圍與撲球範圍的兩個邊界都有遲滯寬容帶（表 B），寬度由 architect 定。網路沒有遺失與抖動時，畫面上的揮拍類型與伺服器判定一致；遺失與抖動造成的不一致計入「輸入降級」（D19、D20）。重放情境、網路條件與通過值見 docs/qa。
  ```

  23. Was:

  ```
  - 客戶端回饋窗口由 predictContact 把判定窗口各縮 D2 容許的 1 tick 算出，不另存數字。docs/qa 的等級邊界掃描要求「判定較差」（伺服器判的等級比玩家看到的差）為 0；大於 0 就退回重議，不靜默放寬窗口。
  ```

  Now:

  ```
  - 客戶端回饋窗口由 predictContact 把判定窗口各縮 D2 容許的 1 tick 算出，不另存數字。伺服器判的等級不會比玩家畫面上看到的差，也就是不出現「判定較差」（伺服器判的等級比玩家看到的差），窗口不靜默放寬。驗證的掃描方式與通過值見 docs/qa。
  ```

  24. Was:

  ```
  - 比分與每分結束的原因不依預測，要等 commit 水位越過該 tick 才顯示。最多延後約 117 ms，會被重置段吸收，所以不會先顯示再撤回（D39(1)）。
  ```

  Now:

  ```
  - 比分與每分結束的原因不依預測，要等 commit 水位越過該 tick 才顯示。延後量見 docs/engineering/netcode-architecture.md（D39(1)），落在重置段之內，不會先顯示再撤回。
  ```

  25. Was:

  ```
  | 繼續比賽 | Keep playing | 主按鈕，進選單時已聚焦 | M1 |
  ```

  Now:

  ```
  | 繼續比賽 | 見 player-flow.md §4.1 | 主按鈕，進選單時已聚焦 | M1 |
  ```

  26. Was:

  ```
  | 離開 | Leave | 文案、二次確認與判負規則在 player-flow.md T07、T39、T40 | M1 |
  ```

  Now:

  ```
  | 離開 | 見 player-flow.md §4.1 | 文案、二次確認與判負規則在 player-flow.md T07、T39、T40 | M1 |
  ```

  27. Was:

  ```
  | 擊球停頓 | 渲染 | Perfect 60 ms、Good 30 ms、Late 0 | 試玩者回饋「打擊沒感覺」或「卡」。步階 ±15 ms，每次調整都記錄；幀時間 p95 超過流暢度放行門檻的場次不納入，門檻讀設定值，目前 20 ms（D70(5)） |
  ```

  Now:

  ```
  | 擊球停頓 | 渲染 | Perfect 60 ms、Good 30 ms、Late 0 | 試玩者回饋「打擊沒感覺」或「卡」。步階 ±15 ms，每次調整都記錄；幀時間 p95 超過流暢度放行門檻的場次不納入，門檻讀設定值，定義見 docs/product/vision-and-scope.md §8（D70(5)） |
  ```

  28. Was:

  ```
  - **鬼鍵與薄膜鍵盤**：靠 docs/qa 的組合測試表處理；M1 與 M2 出口各在至少 2 台薄膜或筆電鍵盤上跑 3 鍵組合表與發球 4 鍵組合表（D72(3)）。有組合被吃掉時，改鍵位或明寫為已知限制，不當放行條件。
  ```

  Now:

  ```
  - **鬼鍵與薄膜鍵盤**：薄膜或筆電鍵盤可能吃掉同時按下的鍵，靠 docs/qa 的組合測試表處理，測試的裝置、組合與時點見 docs/qa（D72(3)）。有組合被吃掉時，改鍵位或明寫為已知限制，不當放行條件。
  ```

  </details>

- `docs/ux/player-flow.md` (user-advocate): 10 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 docs/ux/controls-and-game-feel.md。尚無實作，沒有任何內容對照過程式碼或實測數據。狀態與列舉名稱依規劃議定的清單引用，尚未對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照，並對照 docs/ux/controls-and-game-feel.md。尚無實作，沒有任何內容對照過程式碼或實測數據。狀態與列舉名稱依規劃議定的清單引用，尚未對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  2. Was:

  ```
  - 新玩家載入完成後，按一個鍵就進球場，沒有主選單、登入、教學頁；暱稱自動產生，之後可在主選單修改（D10、D7）。
  ```

  Now:

  ```
  - 新玩家載入完成後，按一個鍵就進球場，沒有主選單、登入、教學頁；暱稱自動產生，之後可在主選單修改（D10、D73）。
  ```

  3. Was:

  ```
  | H1 | M1 | 主選單（idle） | 「對 AI」（Easy、Normal、Hard）、場地（T74）與「暱稱」。預設焦點在上次玩的模式；場地預設為上次所選，第一次是硬地，用左右鍵切換，只列出已啟用的場地（D65(3)） | 回訪玩家按一次 Enter 再打；可改暱稱 | 暱稱被拒：T64 | — |
  ```

  Now:

  ```
  | H1 | M1 | 主選單（idle） | 「對 AI」（Easy、Normal、Hard）、場地（T74）與「暱稱」。預設焦點在上次玩的模式；場地預設為上次所選，第一次是硬地，用左右鍵切換，只列出已啟用的場地（D65(3)） | 回訪玩家按一次 Enter 再打；可改暱稱 | 暱稱被拒：T64，保留原暱稱（D73(2)） | — |
  ```

  4. Was:

  ```
  | H3 | M3a | 主選單（idle） | 新增「快速對戰」，固定硬地（D65(3)） | Enter，進入 Q1 | 見 Q1 | — |
  | H4 | M3b | 主選單（idle） | 新增「排位賽」。未滿解鎖場數顯示 T38，功能開關未開也顯示 T38，兩種情況都不隱藏入口。進入前顯示 T37 並要求確認 | 確認後進入 Q1 | 未開放時，入口下方給「對 AI」「找朋友」 | — |
  ```

  Now:

  ```
  | H3 | M3a | 主選單（idle） | 新增「快速對戰」，固定硬地（D65(3)）。功能開關關閉時入口不隱藏，下方顯示 T75（D76(2)） | Enter，進入 Q1 | 入口關閉時，下方給「對 AI」「找朋友」；其餘見 Q1 | — |
  | H4 | M3b | 主選單（idle） | 新增「排位賽」。未滿解鎖場數顯示 T38，功能開關關閉時也顯示 T38（D76(2)），兩種情況都不隱藏入口。進入前顯示 T37 並要求確認 | 確認後進入 Q1 | 未開放時，入口下方給「對 AI」「找朋友」 | — |
  ```

  5. Was:

  ```
  v1 的結果畫面沒有檢舉入口：沒有人處理檢舉，就不放這顆鈕；暱稱照 D7 在伺服器端過濾（A3）。
  ```

  Now:

  ```
  v1 沒有檢舉入口，也不封 token；暱稱在伺服器端過濾，被拒時見 H1（D73）。
  ```

  6. Was:

  ```
  | T38 | 排位入口狀態 | 再打 {N} 場解鎖排位賽／排位賽尚未開放 | Play {N} more to unlock Ranked／Ranked is not open yet | — |
  ```

  Now:

  ```
  | T38 | 排位入口狀態 | 再打 {N} 場解鎖排位賽／排位賽暫時關閉 | Play {N} more to unlock Ranked／Ranked is closed for now | — |
  ```

  7. Was:

  ```
  | T74 | 場地選擇與顯示 | 場地：硬地／紅土／草地 | Court: Hard／Clay／Grass | — |
  ```

  Now:

  ```
  | T74 | 場地選擇與顯示 | 場地：硬地／紅土／草地 | Court: Hard／Clay／Grass | — |
  | T75 | 快速對戰入口關閉 | 快速對戰暫時關閉，與你無關。 | Quick match is closed for now. Not your fault. | 對 AI（找朋友） |
  ```

  8. Was:

  ```
  9. **被封 token**：A3 之下，管理端可手動封 token。被封的玩家看到什麼、在哪一步被擋，要等 docs/engineering 定出封鎖範圍後再補文案。
  ```

  Now:

  ```
  9. **排隊中入口被關閉**：陌生人入口的功能開關在玩家已排隊或已收到配對時被關閉（D76(2)），佇列中與 offered 的玩家怎麼處理，待 docs/engineering 定；定了之後補 Q 列與文案。
  ```

  9. Was:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76、A3–A22 逐條對照，並對照 docs/ux/controls-and-game-feel.md。尚無實作，沒有任何內容對照過程式碼或實測數據。狀態與列舉名稱依規劃議定的清單引用，尚未對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，已與 docs/decisions.md 的 D1–D76，以及尚未由 owner 回答的假設 A20、A22 逐條對照，並對照 docs/ux/controls-and-game-feel.md。尚無實作，沒有任何內容對照過程式碼或實測數據。狀態與列舉名稱依規劃議定的清單引用，尚未對照 docs/product、docs/engineering 與 docs/qa 的文件本身
  ```

  10. Was:

  ```
  - **遙測欄**：事件與欄位定義在 docs/qa 的遙測 schema；遙測只存在自家伺服器（A5）。
  ```

  Now:

  ```
  - **遙測欄**：事件與欄位定義在 docs/qa 的遙測 schema；遙測送到 M1 起就有的收集端（D17(3)）。
  ```

  </details>

- `docs/engineering/client-architecture.md` (architect): 28 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
  ```

  2. Was:

  ```
  | 放行門檻（流暢度、首載、揮拍響應、音效同步、球不瞬移）與關卡 | docs/product/vision-and-scope.md（§7、§8.3） |
  ```

  Now:

  ```
  | 放行門檻（流暢度、首載、揮拍響應、音效排程、球不瞬移）與關卡、基準機的規格紀錄 | docs/product/vision-and-scope.md（§7、§8.3）；基準機規格記在 docs/product（D70(3)） |
  ```

  3. Was:

  ```
  本文件的數字都是起始值，標明由誰鎖定者除外。放行值只在 vision。只走本機日誌的項目（handler 延遲、rAF p95、client_lag、AudioContext 延遲）不進遙測，不當放行條件（D25、D43、D44）。
  ```

  Now:

  ```
  本文件的數字都是起始值，標明由誰鎖定者除外。放行值只在 vision。只走本機日誌的項目（handler 延遲、rAF p95、client_lag、AudioContext 延遲）不進遙測，不當放行條件（D25、D43、D71）。
  ```

  4. Was:

  ```
  - **音效**：AudioContext 把擊球音效排程到接觸 tick 的牆鐘時刻，不在 rAF 內播放。keydown 到接觸有足夠提前量可預排。文件一律寫「排程到同一 tick」，不寫成玩家聽到的同步（D44）。
  - **幀率獨立**：sim、輸入時間戳、判定、音效排程不依賴幀率。30 fps 只放寬畫面，60 fps 是目標，D2、D18、D34 的任何 tick 數都不因它改動（D42）。
  ```

  Now:

  ```
  - **音效**：AudioContext 把擊球音效排程到接觸 tick 的牆鐘時刻，不在 rAF 內播放。keydown 到接觸有足夠提前量可預排。文件一律寫「排程到同一 tick」，不寫成玩家聽到的同步（D71(3)）。
  - **幀率獨立**：sim、輸入時間戳、判定、音效排程不依賴幀率。在 20、30、60、144 fps 節流下，雜湊與音效排程 tick 必須相同；D2、D18、D34 的任何 tick 數都不因幀率改動（D70(4)）。
  ```

  5. Was:

  ```
  - 因為單機的 g_ex 與 server_lag 關閉，玩家端的卡頓不會被記成伺服器停頓（D12(3)、D34(7)）。
  ```

  Now:

  ```
  - 單機的 g_ex 與 server_lag 關閉，玩家端的卡頓不記成伺服器停頓（D48(4)）。
  ```

  6. Was:

  ```
  - **不做動態解析度**，Esc 選單不加畫質項。流暢度在解析度 1.0 量測（D42）。M0 灰盒若超過 vision §8.3 的流暢度門檻，帶實測數字回議，先砍三角形與陰影，不夠再另提案，由 product-owner 決定。
  ```

  Now:

  ```
  - **不做動態解析度**，Esc 選單不加畫質項。流暢度在解析度 1.0 量測（D70(1)）。
  - **達不到流暢度門檻時**（vision §8.3），依序砍渲染成本，每砍一步在基準機重量一次（D70(2)）：
    1. 關原生 MSAA。
    2. 角色陰影從 1024² 改為 512²。
    3. 降場景三角形。
    4. 降角色三角形，並重跑 asset-lint。
  
    不動渲染解析度。全部砍完仍不過時，由 product-owner 以新決定退到 30 fps 版，決定中寫明已砍的項目；不悄悄放寬。
  ```

  7. Was:

  ```
  - 偏移不進狀態雜湊，不回饋 sim。
  - view 只讀 N 與 N−1，回溯一發生 N−1 就變了，直接內插會在一幀內跳完整個修正量，所以偏移放在 view。
  ```

  Now:

  ```
  - 偏移不進狀態雜湊，不回饋 sim。
  ```

  8. Was:

  ```
  **單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。30 fps 一幀是 2 tick，「每幀」在不同幀率下是不同的視覺速度。鎖定順序照 D38(1)：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  Now:

  ```
  **單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。鎖定順序照 D38(1)：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  9. Was:

  ```
  2. 一條指令從原始檔重建，只經 repo 內腳本化的步驟：減面、剝除根位移、meshopt、KTX2。
  ```

  Now:

  ```
  2. 一條指令從原始檔重建，只經 repo 內腳本化的步驟：減面、把 Kimodo 片段重定向到 rig_v1（D75(3)）、剝除根位移、meshopt、KTX2。
  ```

  10. Was:

  ```
  **揮拍響應**（D44）：
  
  - 以毫秒表述。量法：keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算。
  - 由 architect 加在 20、30、60、144 fps 節流測試上，M0 灰盒在基準機量。
  - M0 灰盒量完後 product-owner 鎖定各幀率的值，30 fps 為放行基準，60 fps 為目標。鎖定值以推導定：一個渲染間隔加量到的 handler 延遲 p99，不取觀察到的 p95 反推。鎖定前 vision 不寫數字，這項不是放行條件；鎖定後掛 M1，與流暢度同機同次量測。
  ```

  Now:

  ```
  **揮拍響應**（D71(1)）：
  
  - 以毫秒表述。量法：keydown 的 event.timeStamp，到第一個含前揮姿勢的 rAF 回呼時間戳。引拍姿勢不算。
  - 由 architect 加在 20、30、60、144 fps 節流測試上，M0 灰盒在基準機量。
  - 鎖定值以 60 fps 為放行基準，以推導定：一個渲染間隔（16.7 ms）加量到的 handler 延遲 p99，不取觀察到的 p95 反推；30 fps 的值只記錄。鎖定前 vision 不寫數字，這項不是放行條件；鎖定後掛 M1，與流暢度同機同次量測。
  - 若依 D70(2) 以新決定退到 30 fps，本項改以 30 fps 重新推導並鎖定。
  ```

  11. Was:

  ```
  **引拍準備姿勢**（D21(4)、D44）維持條件式，不預設為必做。任一成立才做：
  
  1. D21 的重定時倍率超標。
  2. 第一週 3 段揮拍片段在 30 fps 渲染下，掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF」到「接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。N 起始值 2 幀，計法含首幀、不含接觸 tick 所在幀。N 由 product-owner 在量測前鎖定並記入 docs/product，量測後不得改。
  ```

  Now:

  ```
  **引拍準備姿勢**（D21(4)、D71(2)）維持條件式，不預設為必做。任一成立才做：
  
  1. D21 的重定時倍率超標。
  2. 第一週 3 段揮拍片段在 60 fps 渲染下，掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF」到「接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。計法含首幀、不含接觸 tick 所在幀。architect 的提案是 N = 3 幀（60 fps 下約 50 ms 的可見前揮）；N 由 product-owner 在量測前鎖定並記入 docs/product，量測後不得改。若依 D70(2) 退到 30 fps，用同一個 N 在 30 fps 重量一次。
  ```

  12. Was:

  ```
  **音效日誌**：M1、M2 本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不可用記「缺」，只走日誌（D44）。藍牙等輸出裝置的延遲量不到，文件不替玩家保證同步。
  ```

  Now:

  ```
  **音效日誌**：M1、M2 本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不可用記「缺」，只走日誌（D71(3)）。藍牙等輸出裝置的延遲量不到，文件不替玩家保證同步。
  ```

  13. Was:

  ```
  **流暢度**（D42）：
  
  - 放行門檻值與關卡在 vision §8.3，量測工具在 docs/qa。基準機是 Intel Iris Xe 筆電（D42(3)）。沒有基準機，M1 不通過；不以 CI 軟體 GL、桌機顯卡或「未測」代替。
  - 客戶端內建幀記錄器，供量測與日誌使用，記錄 rAF 回呼時間戳算出的間隔、螢幕更新率、JS 每幀時間、handler 延遲。
  - 畫面不封頂在 30，跑到螢幕更新率。60 fps 是目標，不是放行。
  - Edge、Firefox 支援但不承諾幀率，只靠夜跑記錄 rAF 間隔。
  ```

  Now:

  ```
  **流暢度**（D70）：
  
  - 放行門檻值與關卡在 vision §8.3，量測工具在 docs/qa。判準以 rAF 回呼時間戳算出的間隔百分位計，以 60 fps 為放行基準；30 fps 只在 product-owner 依 §7 的砍線以新決定退版後才是門檻。
  - 基準機是團隊現用的筆電，規格（CPU、GPU、記憶體、螢幕更新率、電源模式）由 product-owner 在第一次量測時記入 docs/product。量測時插電、平衡模式；雙顯卡筆電在 Windows 圖形設定中強制瀏覽器用內顯；面板高於 60 Hz 時設為 60 Hz（D70(3)）。量測機器的規格與 docs/product 記錄的不同，該次量測視為未測（D72(1)）。
  - M1 通過須有基準機實測值且達標，M2 連線組建再量一次；不以 CI 軟體 GL、桌機顯卡或「未測」代替（D70(4)）。
  - 客戶端內建幀記錄器，供量測與日誌使用，記錄 rAF 回呼時間戳算出的間隔、螢幕更新率、JS 每幀時間、handler 延遲。
  - 畫面不封頂，跑到螢幕更新率。
  - Edge、Firefox 支援但不承諾幀率，只靠夜跑記錄 rAF 間隔。
  ```

  14. Was:

  ```
  **幀時間日誌**：M1 本機日誌的擊球停頓與每次調整都帶幀時間 p50、p95 與更新率。p95 超過 vision §8.3 流暢度門檻的場次不納入手感結論（D48）。
  ```

  Now:

  ```
  **幀時間日誌**：M1 本機日誌的擊球停頓與每次調整都帶幀時間 p50、p95 與更新率。p95 超過流暢度放行門檻設定值（vision §8.3）的場次不納入手感結論，門檻改變時讀新的設定值（D70(5)）。
  ```

  15. Was:

  ```
  - 搬動不是機械步驟：它改的是 D2 已通過的 keydown→tick→WS 輸入路徑，主執行緒與 Worker 的時間原點不同，錯一個 offset，≤1 tick 就悄悄偏掉。
  - 所以預先做兩件事：時間戳換算是帶時間原點參數的純函數（§5）；net 只依賴傳輸介面。M0 CI 讓 bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊須與主執行緒拓撲相同，併入 D1(a)(b)。
  ```

  Now:

  ```
  - 搬動改的是 keydown→tick→WS 輸入路徑，預先做兩件事（D43(6)）：時間戳換算是帶時間原點參數的純函數（§5）；net 只依賴傳輸介面。M0 CI 讓 bots 的 headless 客戶端在 worker_thread 內跑黃金重播與 D18 三案，雜湊須與主執行緒拓撲相同，併入 D1(a)(b)。
  ```

  16. Was:

  ```
  | 對局中 webglcontextlost | sim 雜裝與輸入送出不中斷。還原後的資源重建與 shader 重編排在下一個重置段，期間顯示「畫面恢復中」（文案 user-advocate 定）。進對局後新增 shader program 數的基準在重編完成時重設，重設後仍須為 0 | 無 |
  ```

  Now:

  ```
  | 對局中 webglcontextlost | sim 雜湊與輸入送出不中斷。還原後的資源重建與 shader 重編排在下一個重置段，期間顯示「畫面恢復中」（文案 user-advocate 定）。進對局後新增 shader program 數的基準在重編完成時重設，重設後仍須為 0 | 無 |
  ```

  17. Was:

  ```
  | 引拍姿勢的 N | product-owner | 量測前 |
  ```

  Now:

  ```
  | 引拍姿勢的 N | architect 提案（3 幀，60 fps），product-owner 鎖定並記入 docs/product | 量測前 |
  ```

  18. Was:

  ```
  | 基準機的 GPU 型號與螢幕更新率 | agent 讀取，記於 docs/product | M0 灰盒前 |
  ```

  Now:

  ```
  | 基準機規格（CPU、GPU、記憶體、螢幕更新率、電源模式） | product-owner 記入 docs/product | 第一次量測時 |
  ```

  19. Was:

  ```
  - **基準機**：目前使用的筆電就是基準機（D42(3)）。型號不是 Intel Iris Xe 時，M0 灰盒的 rAF、JS 每幀與 handler 延遲標「未測」，不能鎖定 JS 預算，也不能依實測決定是否搬 Worker，推到 M1 組建；M1 的流暢度與首載沒有實測值，M1 不通過。
  - **骨架相容性**：Kimodo 輸出與 Meshy 骨架的相容性由 agent 在第一週 go/no-go 自行產出並判定（D67(1)）。不過就改用現成的模型與動作庫，§9 的預算與 M1 工期重估（D45(1)）。
  - **瀏覽器範圍**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除（D48(1)、D42(4)）。
  ```

  Now:

  ```
  - **基準機**：團隊現用的筆電就是基準機（D70(3)）。內顯若明顯強於 Iris Xe 級，報告寫「基準機強於原假設」，低階筆電的幀率沒有證據，不寫成已涵蓋。
  - **骨架相容性**：Kimodo 輸出能不能套到 Meshy 模型上，由 agent 在第一週 go/no-go 以 repo 內的腳本重定向到 rig_v1 試做，結果寫進 go/no-go 紀錄（D75(3)）。不相容時照 D45 重生，或改用腳本化的重定向方式；仍不過就改用現成的模型與動作庫，§9 的預算與 M1 工期重估（D45(1)）。
  - **瀏覽器範圍**：Safari 不在範圍，Edge 與 Firefox 不承諾幀率，亞洲的 Mac 玩家會被排除（D48(1)、D70(4)）。
  ```

  20. Was:

  ```
  - **30 fps 的響應與停頓**：接觸前可見的前揮幀數與停頓步階都受影響，處理靠 §10 的條件式引拍姿勢與日誌。主觀手感只剩有人試玩時的口頭回饋與 D20、D36 的計數，沒有人時手感結論標暫定（D68(4)）。
  ```

  Now:

  ```
  - **退到 30 fps 時**：接觸前可見的前揮幀數與停頓步階都受影響，揮拍響應改以 30 fps 重新推導並鎖定，引拍姿勢用同一個 N 在 30 fps 重量（D71）。
  - **主觀手感**：只剩有人試玩時的口頭回饋與 D20、D36 的計數，沒有人時手感結論標暫定（D68(4)）。
  ```

  21. Was:

  ```
  - **預算**：40 MB 與 draw call 預算若 M1 實測放不下，回議改數字或砍面；場地先砍草地、再砍紅土（§7）。
  ```

  Now:

  ```
  - **預算**：40 MB 與 draw call 預算若 M1 實測放不下，回議改數字或砍面；場地先砍草地、再砍紅土（§7）。達不到 60 fps 時先砍畫面，抗鋸齒與陰影會變差（§7，D70(2)）。
  ```

  22. Was:

  ```
  | CI 新增檢查 | §14 表中屬 CI 的測試與 asset-lint 重建。流暢度、首載與揮拍響應的基準機量測不在 CI，沒有基準機不以 CI 替代（D42(3)） | .ai/config.yaml 的 verify，再執行 awkit generate |
  ```

  Now:

  ```
  | CI 新增檢查 | §14 表中屬 CI 的測試與 asset-lint 重建。流暢度、首載與揮拍響應的基準機量測不在 CI，沒有基準機不以 CI 替代（D70(3)） | .ai/config.yaml 的 verify，再執行 awkit generate |
  ```

  23. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/physics-and-rules-spec.md 與 docs/engineering/netcode-architecture.md 的現況文字；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何內容對照過程式碼或實測數據；Meshy 與 Kimodo 的輸出沒人看過，§9 與 §10 中依賴素材的部分在第一週 go/no-go 通過前都是計畫；§3 的技術棧、§4 的套件分層與依賴鐵律、遙測 schema 的契約程式碼位置，定義處都是 docs/engineering/architecture.md，join_result 的描述在 docs/engineering/matchmaker-and-room-codes.md，這兩份文件本身未在這次對照
  ```

  24. Was:

  ```
  - 每幀：時鐘給出目標 tick，交回溯執行器推進，view 以 alpha 內插。**每幀追趕上限 12 tick**（起始值，M0 校正）。超過視同時鐘階躍，照 D39：飛行中走完整快照重同步並顯示「重同步中」，不靜默瞬移；硬跳只發生在每分結束的重置段、lobby、loading。
  - 分頁隱藏：線上局回來走快照，不追趕數千 tick（D39）。單機局暫停（§6）。
  ```

  Now:

  ```
  - 每幀：時鐘給出目標 tick，交回溯執行器推進，view 以 alpha 內插。**每幀追趕上限 12 tick**（起始值，M0 校正）：單一 rAF 要推進的 tick 數超過它時視同時鐘階躍（D48(3)），之後的處理照 netcode-architecture.md §3.4（D39），畫面與文案在 player-flow §3。這個上限須 ≤ `ring_ticks`、≥ `clock_err_resync`，所以超過它的階躍在飛行中一定達到 §3.4 的快照門檻；兩個名稱與起始值在 netcode-architecture.md §14。
  - 分頁隱藏：線上局回來的處理照 netcode-architecture.md §3.4（D39）。單機局暫停（§6）。
  ```

  25. Was:

  ```
  **單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。鎖定順序照 D38(1)：探索 seed 先跑，architect 附推導提案上限，product-owner 鎖定，驗收 seed 另一組，鎖定後不得改，失敗走 D35 處理表。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  Now:

  ```
  **單幀修正量**（D46）：以「每 tick 的視覺位移」表示，在 20、30、60、144 fps 四種節流下量同一份重播，上限取最差者。鎖定順序照 D38(1)：先用一組探索 seed 做 N2、N3 重放，architect 附推導提案上限（尺度用球徑或 1080p 下可見位移，不取觀察值的 p99），product-owner 鎖定並記入 docs/decisions.md，驗收跑用另一組 seed，鎖定後不得改；驗收失敗走 netcode-architecture.md §12.2 的處理表（D35），不改上限。對手角色位置修正與腳滑一起量，M0 用灰盒膠囊角色（D38(3)）。
  ```

  26. Was:

  ```
  2. 第一週 3 段揮拍片段在 60 fps 渲染下，掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF」到「接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。計法含首幀、不含接觸 tick 所在幀。architect 的提案是 N = 3 幀（60 fps 下約 50 ms 的可見前揮）；N 由 product-owner 在量測前鎖定並記入 docs/product，量測後不得改。若依 D70(2) 退到 30 fps，用同一個 N 在 30 fps 重量一次。
  ```

  Now:

  ```
  2. 第一週 3 段揮拍片段在 60 fps 渲染下，掃相位（keydown 對幀邊界每 4 ms 一點）取最壞相位，「第一個含前揮姿勢的 rAF」到「接觸 tick 所在 rAF」之間可見的前揮幀數低於 N。計法含首幀、不含接觸 tick 所在幀。N 尚未鎖定，由 product-owner 在量測前以新決定鎖定並記入 docs/decisions.md（提案與推導在 docs/plans/20261208-three-js/ 的決定票），量測後不得改。若依 D70(2) 退到 30 fps，用同一個 N 在 30 fps 重量一次。
  ```

  27. Was:

  ```
  - 判準是基準機 JS p99 >10 ms。M0 出口審查依灰盒量測決定，M1 組建重量一次，由 product-owner 決定，理由記入 docs/product。
  ```

  Now:

  ```
  - 判準是基準機 JS p99 >10 ms。M0 出口審查依灰盒量測決定，M1 組建重量一次，由 product-owner 決定，決定與理由以新決定記入 docs/decisions.md，docs/product 只放決定後的結論。
  ```

  28. Was:

  ```
  | 引拍姿勢的 N | architect 提案（3 幀，60 fps），product-owner 鎖定並記入 docs/product | 量測前 |
  ```

  Now:

  ```
  | 引拍姿勢的 N | architect 提案（docs/plans/20261208-three-js/ 的決定票），product-owner 鎖定並記入 docs/decisions.md | 量測前 |
  ```

  </details>

- `docs/engineering/netcode-architecture.md` (architect): 19 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字時，找到對手外插設定值的重複定義（名稱與起始值不一致）、房間層級 fatal 與按住時長測試的重複，已改為連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字，重複的定義只留一處、其餘連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  2. Was:

  ```
  - **不在本文件**：帳號與找回碼（D7）、跨區對戰（D9）、評分演算法與持久化資料模型（另文，待寫，見 §16）。
  ```

  Now:

  ```
  - **不在本文件**：帳號與找回碼（v1 不做，D73）、跨區對戰（D9）、評分演算法與持久化資料模型（另文，待寫，見 §16）。
  ```

  3. Was:

  ```
  3. **單一修正機制**：預測、對手顯示與球軌跡修正走同一個機制：客戶端在估計的伺服器現在跑同一份模擬，收到與本地歷史不同的紀錄，就從 `ring_ticks` 的環形緩衝回溯到該 tick 重算到現在。不另做內插、外插、對帳三套，D2 的判定一致與 D3 的球不瞬移因此只驗一套。
  ```

  Now:

  ```
  3. **單一修正機制**：預測、對手顯示與球軌跡修正走同一個機制：客戶端在估計的伺服器現在跑同一份模擬，收到與本地歷史不同的紀錄，就從 `ring_ticks` 的環形緩衝回溯到該 tick 重算到現在。不另做內插、外插、對帳三套（D34(2)）。
  ```

  4. Was:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，沒有符合的基準機時標「未測」（D42(3)）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  Now:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，量測機器的規格與 docs/product 記錄的基準機不同時標「未測」（D70(3)、D72(1)）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  5. Was:

  ```
  - 伺服器造成的 λ 膨脹只有兩種結局：扣除（g_ex），或事件迴圈停頓取樣超過 `loop_stall_ms` 而升級為 D12(3) 作廢。沒有第三種。已補償並標記的停頓不作廢，因為作廢整分等於罰兩邊玩家；若 M0 量到補償區段頻率過高，改的是 `loop_stall_ms` 或單行程房數，另案決定。
  ```

  Now:

  ```
  - 伺服器造成的 λ 膨脹只有兩種結局：扣除（g_ex），或事件迴圈停頓取樣超過 `loop_stall_ms` 而升級為 D12(3) 作廢。沒有第三種。已補償並標記的停頓不作廢（D34(7)）；若 M0 量到補償區段頻率過高，改的是 `loop_stall_ms` 或單行程房數，另案決定。
  ```

  6. Was:

  ```
  - **紀錄保留與重現**（D55）：伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，起始保留 30 天（A21），到期刪除；排位賽局另依 vision §5.3 的可重算要求。紀錄由遊戲行程在房間結束後寫出，不在 tick 路徑。用途只有兩個：以黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報，以及離線重放。不加熱路徑程式碼、不進遙測 schema、不自動處置。每場大小由 M0 量測進成本表（§11）；超預算先縮保留期，不砍紀錄。M3b 放行加一項：從儲存紀錄取一場重放，雜湊與當時一致。
  ```

  Now:

  ```
  - **紀錄保留與重現**（D55）：伺服器保留每場的 canonical 輸入紀錄、控制紀錄、rules_version、rules_hash 與 sim build 識別，保留 30 天（D75(4)），到期刪除；只存在自家伺服器，只含 token 與對局事件，不接第三方。排位賽局另依 vision §5.3 的可重算要求。紀錄由遊戲行程在房間結束後寫出，不在 tick 路徑。用途只有兩個：以黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報，以及離線重放。不加熱路徑程式碼、不進遙測 schema、不自動處置。每場大小由 M0 量測進成本表（§11）；超預算先縮保留期，不砍紀錄。M3b 放行加一項：從儲存紀錄取一場重放，雜湊與當時一致。
  ```

  7. Was:

  ```
  - 持久化儲存只存 token、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式由 §11 的成本表比較後選定，定義在 docs/engineering/architecture.md（D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  ```

  Now:

  ```
  - 持久化儲存只存 token 與訪客暱稱（D73(1)）、評分、對戰紀錄、遙測與 §9 的每場紀錄，不在 tick 路徑。形式由 §11 的成本表比較後選定，定義在 docs/engineering/architecture.md（D69(1)）。儲存不可用時排位與 token 驗證停用，休閒與對 AI 繼續（vision §6）。
  ```

  8. Was:

  ```
  **安全責任**：身分只取自伺服器驗證過的 token 或簽章票，不採信 payload 裡的 id（D7）；token 與票的格式、效期、輪替與撤銷見 docs/engineering/architecture.md 的認證段（待寫，§16）；進入點驗結構，房間與配對層驗業務規則；簽章金鑰與其他機密來自環境變數或金鑰檔，不硬編碼；排位的反作弊邊界由 vision §5.3 的已知風險聲明承擔。
  ```

  Now:

  ```
  **安全責任**：身分只取自伺服器驗證過的瀏覽器 token 或簽章票，不採信 payload 裡的 id；v1 沒有帳號與找回碼（D73(1)）。token 與票的格式、效期、輪替與撤銷見 docs/engineering/architecture.md 的認證段（待寫，§16）。進入點驗結構，房間與配對層驗業務規則。暱稱變更由配對器／API 處理並在伺服器端過濾：先正規化全形、半形與符號，再比對進版控的中英文詞表（含常見諧音）；命中即拒絕這次變更並保留原暱稱（D73(2)）。v1 沒有檢舉、封 token 與人工處置；詞表擋不到的暱稱與惡意行為是已知風險（D73(3)(4)）。簽章金鑰與其他機密來自環境變數或金鑰檔，不硬編碼；排位的反作弊邊界由 vision §5.3 的已知風險聲明承擔。
  ```

  9. Was:

  ```
  **運維影響**：新的環境變數（簽章金鑰、行程與配對器位址等）、外部依賴與 migration 在實作時同步 docs/engineering/architecture.md 的環境變數表與部署設定。部署步驟（先停收新房，等在打的房打完）寫進 docs/engineering/architecture.md 的部署段，與實作同一個 PR；本文件不另定義。
  ```

  Now:

  ```
  **運維影響**：新的環境變數（簽章金鑰、行程與配對器位址等）、外部依賴與 migration 在實作時同步 docs/engineering/architecture.md 的環境變數表與部署設定。部署步驟（先停收新房，等在打的房打完）寫進 docs/engineering/architecture.md 的部署段，與實作同一個 PR；本文件不另定義。
  
  **內測讀數與陌生人入口 flag**（D52(4)、D76）：內測期間由排程執行的 agent 每日讀收集端上 docs/qa 定義的六個數字，日報與收集端放在一起，只寫「記錄」或「關閉」。陌生人入口的 flag（M3a、M3b、雙打自動配對）由配對器讀取；agent 的憑證只能關閉，不能開啟。自動關閉閾值鎖定前，唯一的關閉規則是 voided_server 或 voided_desync 出現任一筆就關閉全部這些 flag，日報附該場 match_id，以 §9 的紀錄重現；其餘數字只記錄並標出異常。開啟只由關卡通過加 product-owner 的決定。排程工作與 agent 憑證是新的運維依賴，同步方式同上。
  ```

  10. Was:

  ```
  - A21：每場紀錄保留 30 天（§9）。不成立時只留被偵測器標記的場次，M3b 的重放驗證與排位可重算要重議，排位不開。
  - 遙測只存自家伺服器，只含 token 與對局事件，不接第三方（owner 已同意遙測，W5）。
  ```

  Now:

  ```
  - 遙測與 §9 的每場紀錄只存自家伺服器，只含 token 與對局事件，不接第三方（owner 已同意遙測，W5；保留期 D75(4)）。
  ```

  11. Was:

  ```
  | h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量（client-architecture.md §11），沒有符合的基準機為未測 |
  ```

  Now:

  ```
  | h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量（client-architecture.md §11），量測機器規格與 docs/product 記錄的基準機不同為未測 |
  ```

  12. Was:

  ```
  | 每 IP 新建 token 的上限 | product-owner，M3b 前 |
  ```

  Now:

  ```
  | 每 IP 新建 token 的上限 | product-owner，M3b 前 |
  | 陌生人入口 flag 的自動關閉閾值（按 end_reason 拆） | product-owner，內測第一週量到基線後鎖定（D76(3)） |
  ```

  13. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字，重複的定義只留一處、其餘連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字，重複的定義只留一處、其餘連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  14. Was:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字，重複的定義只留一處、其餘連結到定義處；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照，並對照 docs/engineering/client-architecture.md 與 docs/engineering/physics-and-rules-spec.md 的現況文字；單幀修正量、對手動畫的兩個純函數、基準機的「未測」判定與發球計時改為只連結定義處，其他章節是否仍與他文重複未逐句清查；docs/engineering/architecture.md 與 docs/engineering/matchmaker-and-room-codes.md 本身未在這次對照；docs/product、docs/ux 與 docs/qa 未在這次逐條對照；尚無實作，沒有任何數值對照過程式碼或實測數據
  ```

  15. Was:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，量測機器的規格與 docs/product 記錄的基準機不同時標「未測」（D70(3)、D72(1)）。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  Now:

  ```
  λ_adj ≈ RTT/2 + J + δ + h ≤ R（全部換成 tick）。δ 是伺服器迴圈延遲，起始假設 `delta_start`；M0 在 100 房負載下量 δ 的 p50、p99 取代。δ 的 p99 超過 `delta_start` 時依 §12 處理，並把 `rooms_per_process` 列為調整項。h 是客戶端 keydown handler 延遲（event.timeStamp 到 transport.send，名稱 handler_lag、量法在 client-architecture.md §11，D43(1)），起始假設 `h_start`；M0 灰盒在基準機量 p99 取代，基準機與「未測」的判定見 client-architecture.md §11。WS 收包的 handler 延遲不進 λ，只影響客戶端套用下行的時刻。配對門檻愈高，抖動餘裕 R − RTT_max/2 − δ − h 愈小；餘裕隨門檻校正重算，不在此抄一份結果。
  ```

  16. Was:

  ```
  - **對手**：以「維持最後一個 canonical 輸入」外插，最多 `opp_extrap_max_ticks` tick；超過後視為放鍵，減速站定（D38）。名稱、上限條件與起始值定義在 client-architecture.md §8，這裡不寫數值。
  - **校正**：view 內唯一的渲染誤差偏移以固定衰減吸收位置差，不進雜湊、不回饋 sim，不是第二套修正（client-architecture.md §8，D46）。「球位置單幀修正量」以每 tick 的視覺位移表示，在 20、30、60、144 fps 四種節流下量同一份重播，取最差者（D46）。上限與超標幀數的鎖定順序（D38）：先用一組探索 seed 做 N2、N3 重放；architect 提案上限並附推導，尺度用球徑或 1080p 下可見位移，不取觀察值的 p99；product-owner 鎖定並記入 docs/decisions；驗收跑用另一組 seed，鎖定後不得再改。驗收失敗走 §12，不改上限。
  - **對手角色**：位置修正量與腳滑併入同一組單幀修正量指標，M0 用灰盒膠囊角色量。
  - **動畫契約**：M0 只測兩個時間上的純函數。對手揮拍紀錄遲到時，動畫從已過時間快轉，速度倍率不超過 `anim_ff_max`，超過則改短混合，不做姿勢瞬變（`anim_ff_max` 定義在 client-architecture.md §8）；對手外插見上。拍面中心到球心的距離從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、product-owner 鎖定。
  ```

  Now:

  ```
  - **對手**：外插上限 `opp_extrap_max_ticks` 與超過後的站定，定義在 client-architecture.md §8（D38）。
  - **校正**：view 內唯一的渲染誤差偏移，以及「球位置單幀修正量」（含對手角色位置修正與腳滑）的量法、上限與超標幀數的鎖定順序、驗收失敗的處理，定義在 client-architecture.md §8（D38、D46）。
  - **動畫契約**：M0 只測兩個時間上的純函數 `anim_ff_max` 與 `opp_extrap_max_ticks`，定義在 client-architecture.md §8。拍面中心到球心的距離從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、product-owner 鎖定。
  ```

  17. Was:

  ```
  - **AFK**：連線在但無輸入，與斷線同樣計入處置。有拋球就算有動作，逾時只針對沒拋球（D22）。
  ```

  Now:

  ```
  - **AFK**：連線在但無輸入，與斷線同樣計入處置。發球與回球計時、逾時的判法見 vision-and-scope（§1 表，D6、D22）。
  ```

  18. Was:

  ```
  驗收：N2、N3 下重放同一組腳本，低 RTT 與高 RTT 兩方的 Perfect/Good/Late 判定與 N0 相差不超過 1 tick；時間戳被提前超過上限的輸入被拒絕或降級；球位置單幀修正量與超標幀數符合 §6 鎖定的值。
  ```

  Now:

  ```
  驗收：N2、N3 下重放同一組腳本，低 RTT 與高 RTT 兩方的 Perfect/Good/Late 判定與 N0 相差不超過 1 tick；時間戳被提前超過上限的輸入被拒絕或降級；球位置單幀修正量與超標幀數符合 client-architecture.md §8 鎖定的值。
  ```

  19. Was:

  ```
  | h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量（client-architecture.md §11），量測機器規格與 docs/product 記錄的基準機不同為未測 |
  | 球位置單幀修正量上限與超標幀數 | §6 的鎖定順序 |
  ```

  Now:

  ```
  | h（客戶端 handler 延遲）的 p99 | M0 灰盒在基準機量；基準機與「未測」的判定見 client-architecture.md §11 |
  | 球位置單幀修正量上限與超標幀數 | client-architecture.md §8 的鎖定順序 |
  ```

  </details>

- `docs/engineering/physics-and-rules-spec.md` (architect): 15 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 逐條對照；賽制、先發、發球與第二發的規則、體力的消耗與效果數值、場地的玩法意圖改由 docs/product/ 定義，本文件只留模擬的實作，docs/product/ 是否已寫入這些內容未在這次對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、發球偏差與三種場地反彈的數值是未經量測的起始值
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 逐條對照，並逐句重讀全文；賽制、先發、發球與第二發的規則、體力的消耗與效果數值、場地的玩法意圖由 docs/product/ 定義，本文件只寫模擬的實作，docs/product/ 是否已寫入這些內容未在這次對照；尚無實作，沒有任何數值對照過程式碼或實測數據；ITF 規格值取自既有決定，未對照外部原文；第二發、發球偏差與三種場地反彈的數值是未經量測的起始值
  ```

  2. Was:

  ```
  - 球的飛行照真實常數，擊球決策走街機。擊球不模擬球拍碰撞：接觸 tick 由 `solveLaunch(接觸位置, 瞄準, 球種, 等級)` 算出出球速度與自旋 (v, ω)。predictContact、伺服器判定與 AI 呼叫同一個函數，沒有旁路。客戶端預測、伺服器判定與 AI 共用一個確定性函數，D2 的 ≤1 tick 才有成立的可能（D26）。
  ```

  Now:

  ```
  - 球的飛行照真實常數，擊球決策走街機。擊球不模擬球拍碰撞：接觸 tick 由 `solveLaunch(接觸位置, 瞄準, 球種, 等級)` 算出出球速度與自旋 (v, ω)。predictContact、伺服器判定與 AI 呼叫同一個函數，沒有旁路（D26）。
  ```

  3. Was:

  ```
    - 三角與指數表：CI 驗進版表的雜湊，並驗生成腳本輸出與它相差 ≤1 ulp；不做逐位元重新產生比對（不同 Node 版本的末位可能不同，會造成假失敗，也會誘使人為了綠燈悄悄重生表）。
  ```

  Now:

  ```
    - 三角與指數表：CI 驗進版表的雜湊，並驗生成腳本輸出與它相差 ≤1 ulp；不做逐位元重新產生比對（D32(2)）。
  ```

  4. Was:

  ```
  - 地面與網一律用掃掠測試：本 tick 的位移線段對平面，球半徑算進去。28 m/s 一個 tick 位移約 0.47 m，約 7 個球徑，逐 tick 取樣會穿網。落地時刻在 tick 內插值，以剩餘時間續算。
  ```

  Now:

  ```
  - 地面與網一律用掃掠測試：本 tick 的位移線段對平面，球半徑算進去（D26(1)）。落地時刻在 tick 內插值，以剩餘時間續算。
  ```

  5. Was:

  ```
  固定為：網、落地、擊球。網與落地同一 tick 時先判網。單 tick 事件數上限 4（暫定，rules 欄位 max_events_per_tick，起始值 4），超過即 §3 的房間 fatal，防止彈跳事件以「剩餘時間續算」無限迴圈（D31）。
  ```

  Now:

  ```
  固定為：網、落地、擊球（D26(3)）。網與落地同一 tick 時先判網。單 tick 事件數上限 4（暫定，rules 欄位 max_events_per_tick，起始值 4），超過即 §3 的房間 fatal（D31）。
  ```

  6. Was:

  ```
  - 效果只乘在最高速與反向加速度上（§7.1），下限不得讓角色停住。體力不碰接觸 tick、判定窗口、球速與撲球位移，這些綁定 D2 與 §8。
  ```

  Now:

  ```
  - 效果只乘在最高速與反向加速度上（§7.1），下限不得讓角色停住。體力不碰接觸 tick、判定窗口、球速與撲球位移（D65(2)）。
  ```

  7. Was:

  ```
  - 發球的 Perfect 接觸時機每分可重複，所以先發方優勢要量（§13.3）。
  ```

  Now:

  ```
  - 先發方優勢由 §13.3 量測（D29）。
  ```

  8. Was:

  ```
  - **容許區間**：端點由 architect 在 M0 全掃描後提案，product-owner 鎖定。兩端都須通過發射器全掃描（Perfect、Good、Late 上旋，9 個瞄準方向，早晚各至窗口外緣）。rules 表產生器拒絕區間外的值。原因：S_ball 一動，過網保證就失效，而其他測試不會發現。
  ```

  Now:

  ```
  - **容許區間**：端點由 architect 在 M0 全掃描後提案，product-owner 鎖定。兩端都須通過發射器全掃描（Perfect、Good、Late 上旋，9 個瞄準方向，早晚各至窗口外緣）。rules 表產生器拒絕區間外的值（D27(3)）。
  ```

  9. Was:

  ```
  - **位元級鏡像**：同一組輸入，A 在 +y 側、B 在 −y 側，與互換位置後的結果，狀態必須逐位元互為鏡像。符號翻轉的浮點運算是對稱的，所以可以要求逐位元相同；單邊偏差（遠端座標沒翻、旋轉方向、發球區側別）在這裡現形。比對的狀態含體力、serve_attempt 與 court_surface。
  ```

  Now:

  ```
  - **位元級鏡像**：同一組輸入，A 在 +y 側、B 在 −y 側，與互換位置後的結果，狀態必須逐位元互為鏡像（D31(2)）；遠端座標沒翻、旋轉方向、發球區側別這類單邊偏差會讓它失敗。比對的狀態含體力、serve_attempt 與 court_surface。
  ```

  10. Was:

  ```
  | 輸入契約與降級、判定時鐘與回溯上限、RTT 估計器、單幀修正量 | 契約程式碼與 docs/engineering 的協定文件（D2、D16、D18） |
  ```

  Now:

  ```
  | 輸入契約與降級、判定時鐘與回溯上限、RTT 估計器 | 契約程式碼與 docs/engineering 的協定文件（D2、D16、D18） |
  | 球位置單幀修正量（量法、上限與超標幀數的鎖定、驗收失敗的處理） | docs/engineering/client-architecture.md §8（D38、D46） |
  ```

  11. Was:

  ```
    - G0（跨引擎原型）：一顆球的飛行、掃掠落地、衝量反彈，加上之後會用到的運算類型（sqrt 正規化、外積、16 次二分搭配查表、自旋衰減、−0 正規化），在 Node（V8）、Chromium、Firefox 與 ARM64（Node、Chromium）比雜湊。任一不是逐位元相同就改 int32 定點，改到過為止，之後不再換。G0 通過前 sim 規則核心不開工；沒有 ARM64 runner 時 G0 記「未測」，不算通過。
  ```

  Now:

  ```
    - G0（跨引擎原型）：一顆球的飛行、掃掠落地、衝量反彈，加上之後會用到的運算類型（sqrt 正規化、外積、16 次二分搭配查表、自旋衰減、−0 正規化），在 Node（V8）、Chromium、Firefox 與 ARM64（Node、Chromium）比雜湊。任一不是逐位元相同就改 int32 定點，改到過為止，之後不再換。G0 通過前 sim 規則核心不開工；沒有 ARM64 runner 時 G0 記「未測」，不算通過。G0 的飛行（含自旋衰減）、掃掠落地與衝量反彈就寫在 sim 套件，是之後沿用的同一批函數，不另寫原型；改 int32 定點改的也是它們，之後對它們的修改照下一條進黃金重播。其餘運算類型只以測試案例驗算術，不另寫一份規則。
  ```

  12. Was:

  ```
  3. **可達性**：參考接球員（反應延遲 R、單程延遲 d、滿體力）自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級（第一與第二發），以及地面球速表最快一檔，須在球到零點 Z 前進入觸及範圍。Perfect 發球與體力用盡時的可達性只量測，不設門檻（D65(2)）。d = D16 唯一 RTT 估計器的配對門檻 ÷ 2，讀設定值，不寫死。R 是設計值，不是人類量測（D68(2)）：architect 與 skeptic 各附推導提案，寧慢勿快，product-owner 鎖定，標「調校值、非人類量測」。architect 的提案是 21 tick（350 ms）：從看到來球到開始移動，含判斷左右與深淺的選擇反應，以視覺簡單反應約 0.2–0.25 s 加選擇約 0.1 s 取上緣，再取整到 tick；按鍵本身的延遲由客戶端 handler 量測，不重複計入。R 鎖定前可達性是「未測」，不用暫編的值（D61(2)）；鎖定後在 S_ball 容許區間兩端各跑一次。M1 第一輪日誌若有人類反應資料，以新決定重鎖並重跑。
  ```

  Now:

  ```
  3. **可達性**：參考接球員（反應延遲 R、單程延遲 d、滿體力）自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級（第一與第二發），以及地面球速表最快一檔，須在球到零點 Z 前進入觸及範圍。Perfect 發球與體力用盡時的可達性只量測，不設門檻（D65(2)）。d = D16 唯一 RTT 估計器的配對門檻 ÷ 2，讀設定值，不寫死。R 是設計值，不是人類量測（D68(2)）：architect 與 skeptic 各附推導提案，寧慢勿快，product-owner 鎖定，標「調校值、非人類量測」。R 尚未鎖定；鎖定的值以 rules 表為準，提案與推導在 docs/plans/20261208-three-js/ 的決定票。R 鎖定前可達性是「未測」，不用暫編的值（D61(2)）；鎖定後在 S_ball 容許區間兩端各跑一次。M1 第一輪日誌若有人類反應資料，以新決定重鎖並重跑。
  ```

  13. Was:

  ```
  | 第二發 | 第一發失誤後進短重置段（serve_fault_reset，起始 60 tick），雙方回到發球站位，serve_attempt=2；發球計時從短重置段結束重新起算（D6）。第二發失誤輸出 point_end_reason=double_fault（§6.4） |
  | 自動發球 | 由模擬產生，不是客戶端訊息。最高點後自動發球等待（controls 表 B）仍無擊球輸入，模擬代為以上旋發球，接觸落在 Late 窗口上限，判 Late，不會發球失誤；第一與第二發相同。有拋球就算有動作，不警告、不計逾時（D6、D22） |
  ```

  Now:

  ```
  | 第二發 | 第一發失誤後進短重置段（serve_fault_reset，起始 60 tick），雙方回到發球站位，serve_attempt=2。第二發失誤輸出 point_end_reason=double_fault（§6.4）。第二發的發球計時在 docs/product/ |
  | 自動發球 | 由模擬產生，不是客戶端訊息。最高點後自動發球等待（controls 表 B）仍無擊球輸入，模擬代為以上旋發球，接觸落在 Late 窗口上限，判 Late，不會發球失誤；第一與第二發相同。自動發球與發球計時、逾時的關係在 docs/product/（D6、D22） |
  ```

  14. Was:

  ```
  | 球位置單幀修正量上限與超標幀數 | architect | §9.3 連續性測試與 N2、N3 量測（D2） |
  ```

  Now:

  ```
  | 球位置單幀修正量上限與超標幀數 | 定義與鎖定順序在 docs/engineering/client-architecture.md §8、§15 | §9.3 的連續性輸出餵給該量測 |
  ```

  15. Was:

  ```
  | 參考接球員反應延遲 R | architect 與 skeptic | 設計值推導，寧慢勿快（§9.3，D68(2)）；architect 提案 21 tick |
  ```

  Now:

  ```
  | 參考接球員反應延遲 R | architect 與 skeptic | 設計值推導，寧慢勿快（§9.3，D68(2)）；提案在 docs/plans/20261208-three-js/ 的決定票 |
  ```

  </details>

- `docs/engineering/work-list.md` (architect): 11 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69 與 A8、A19–A22 逐條對照；M0 票表與 M1 以後的 epic 表是票券提案，已移出本文件，由 docs/plans/20261208-three-js/ 收錄，該處是否已寫入未在這次對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照；M0 票表與 M1 以後的 epic 表是票券提案，在 docs/plans/20261208-three-js/，該處是否已寫入未在這次對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  2. Was:

  ```
  - 沒有要 owner 回答的事；未答的問題不擋工，各假設依預設開工（D67(5)）。owner 側資源（§3）各有預設，除 CI runner 外不擋任何 M0 工程票。
  ```

  Now:

  ```
  - 沒有要 owner 回答的事；未答的問題不擋工，各假設依預設開工（D67(5)）。向 owner 提問只限 owner 才給得出的資源、真人試玩者與出貨取捨（D75(1)）。owner 側資源（§3）各有預設，除 CI runner 外不擋任何 M0 工程票。
  ```

  3. Was:

  ```
  - M0 的綠燈與 α 只證明兩端模擬一致，不證明好玩。可玩預覽可報成可玩，但標明預覽，它不是任何關卡的通過（D67(2)）。gate 報告表頭照 D56 分「機器打得完」與「新手打得完」兩行，後者在 M1 試玩前寫「未測」。「好玩」最早的證據是 M1 的 12 人試玩；沒有人就是「未測」，該模式不開（D1、A8、A20）。
  ```

  Now:

  ```
  - M0 的綠燈與 α 只證明兩端模擬一致，不證明好玩。可玩預覽可報成可玩，但標明預覽，它不是任何關卡的通過（D67(2)）。gate 報告表頭照 D56 分「機器打得完」與「新手打得完」兩行，後者在 M1 試玩前寫「未測」。「好玩」最早的證據是 M1 的 12 人試玩；沒有人就是「未測」，該模式不開（D1、A20）。
  ```

  4. Was:

  ```
  - 「品質 80%」不寫進任何完成條件。品質以已定的放行列為準（D2、D3、D42、D47），沒量到的列寫「未測」，不寫達標，也不為預覽降任何門檻（D67(3)）。
  ```

  Now:

  ```
  - 「品質 80%」不寫進任何完成條件。品質以已定的放行列為準（D2、D3、D70、D47），沒量到的列寫「未測」，不寫達標，也不為預覽降任何門檻（D67(3)）。
  ```

  5. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D76 與 A8、A19–A22 逐條對照；M0 票表與 M1 以後的 epic 表是票券提案，在 docs/plans/20261208-three-js/，該處是否已寫入未在這次對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 與 A20、A22 逐條對照；M0 票表與 M1 以後的 epic 表是票券提案，在 docs/plans/20261208-three-js/，該處是否已寫入未在這次對照；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  6. Was:

  ```
  | 基準機 | 目前使用的筆電就是基準機；agent 在 WL-60 前讀 GPU 型號與螢幕更新率記入 docs/product。型號不是 Intel Iris Xe 時 WL-60 未測，不以其他顯卡代替；不能鎖 JS 預算，也不能依實測決定搬 Worker | 不擋 M0；M1 的流暢度與首載沒有實測值，M1 不通過（D42(3)） |
  ```

  Now:

  ```
  | 基準機 | 團隊現用的筆電就是基準機；product-owner 在第一次量測時把 CPU、GPU、記憶體、螢幕更新率與電源模式記入 docs/product，量測時強制瀏覽器用內顯、插電、平衡模式、面板 60 Hz（D70(3)）。量測機器的規格與記錄不同即為未測（D72(1)）；不以 CI 軟體 GL 或桌機顯卡代替 | 不擋 M0；M1 的流暢度與首載須在基準機有實測值且達標（D70(4)） |
  ```

  7. Was:

  ```
  | Meshy 額度與 Kimodo | agent 自行產出 3 段揮拍並判定骨架相容性（D67(1)）；產不出來時 WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；可玩預覽改用灰盒膠囊；WL-19 見 §9 |
  ```

  Now:

  ```
  | Meshy 額度與 Kimodo | agent 自行產出 3 段揮拍，以 repo 內的腳本重定向到 rig_v1 並判定骨架相容性，不向 owner 要樣本（D67(1)、D75(3)）；產不出來時 WL-16、WL-17 未測 | 擋 M1，不擋 M0（D57(4)）；可玩預覽改用灰盒膠囊；WL-19 見 §9 |
  ```

  8. Was:

  ```
  | 12 人試玩（A8、A20）、內測讀數者（A19）、紀錄保留（A21） | 各自預設見該假設；沒有人就是「未測」，該模式不開（D67(5)） | M1 以後的關卡；不在 M0 票內 |
  ```

  Now:

  ```
  | 12 人試玩（A20） | 沒有人就是「未測」，該模式不開（D67(5)、D76(4)） | M1 以後的關卡；不在 M0 票內 |
  ```

  9. Was:

  ```
  | 基準機 | 團隊現用的筆電就是基準機；product-owner 在第一次量測時把 CPU、GPU、記憶體、螢幕更新率與電源模式記入 docs/product，量測時強制瀏覽器用內顯、插電、平衡模式、面板 60 Hz（D70(3)）。量測機器的規格與記錄不同即為未測（D72(1)）；不以 CI 軟體 GL 或桌機顯卡代替 | 不擋 M0；M1 的流暢度與首載須在基準機有實測值且達標（D70(4)） |
  ```

  Now:

  ```
  | 基準機 | 團隊現用的筆電就是基準機（D70(3)）；規格紀錄、量測條件與「未測」的判定見 docs/engineering/client-architecture.md §11 | 不擋 M0；M1 的流暢度與首載須在基準機有實測值且達標（D70(4)） |
  ```

  10. Was:

  ```
  | 契約程式碼位置；線格式、冗餘與送出節奏、RTT 估計器、回溯與降級數值、停頓注入量階 | docs/engineering/architecture.md、docs/engineering/netcode-architecture.md |
  ```

  Now:

  ```
  | 契約程式碼位置；線格式、冗餘與送出節奏、RTT 估計器、回溯與降級數值、停頓注入量階、時鐘案例（netcode-architecture.md §3.4） | docs/engineering/architecture.md、docs/engineering/netcode-architecture.md |
  ```

  11. Was:

  ```
  | N 剖面登記表、案例編號、同 tick 預期表、時鐘案例 | docs/qa |
  ```

  Now:

  ```
  | N 剖面登記表、案例編號、同 tick 預期表 | docs/qa |
  ```

  </details>

- `docs/qa/failure-scenarios.md` (skeptic): 24 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 .claude/rules 的文件與測試規則；對 docs/product/vision-and-scope.md §6、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 及尚未回答的 A20、A22 逐條對照，並對照 .claude/rules 的文件與測試規則；對 docs/product/vision-and-scope.md §6、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  2. Was:

  ```
  | U01 | **文案待補（置頂）**：registry_warming 的「稍後再試」（D41）、「畫面恢復中」（D47）、no_webgl2 擋下說明（D47、D54）、「重同步中」（D39）、stall_voided 的對手畫面（D36）、voided_desync（D37）、對手在比賽結束時離開的中性文案（D51）、所有行程滿載（SOK-007）、封鎖名單上的 token（CHT-009）、試玩日誌上傳的開場說明與匯出按鈕（D68） | player-flow.md 沒有 T 編號 | user-advocate 補 T 編號並進流程表，zh-Hant 與 en 各一則（D66）；補齊前算未覆蓋 | 未簽 |
  ```

  Now:

  ```
  | U01 | **文案待補（置頂）**：registry_warming 的「稍後再試」（D41）、「畫面恢復中」（D47）、no_webgl2 擋下說明（D47、D54）、「重同步中」（D39）、stall_voided 的對手畫面（D36）、voided_desync（D37）、對手在比賽結束時離開的中性文案（D51）、所有行程滿載（SOK-007）、試玩日誌上傳的開場說明與匯出按鈕（D68） | player-flow.md 沒有 T 編號 | user-advocate 補 T 編號並進流程表，zh-Hant 與 en 各一則（D66）；補齊前算未覆蓋 | 未簽 |
  ```

  3. Was:

  ```
  | U07 | 音效輸出裝置延遲（藍牙等） | 只量得到排程（D44） | 日誌記 baseLatency、outputLatency；文件只寫「排程到同一 tick」 | 未簽 |
  | U08 | 被封 token 換號、清資料換號重置警告 | 已知風險，留 v1.1（D6、D7）；每 IP 新建 token 上限數字未定 | 上限定後補 CHT-007 | 未簽 |
  ```

  Now:

  ```
  | U07 | 音效輸出裝置延遲（藍牙等） | 只量得到排程（D71(3)） | 日誌記 baseLatency、outputLatency；文件只寫「排程到同一 tick」 | 未簽 |
  | U08 | 清除瀏覽器資料或換裝置換號，警告歸零 | 已知風險（D6）；v1 不封 token（D73）；每 IP 新建 token 上限數字未定 | 上限定後補 CHT-007 | 未簽 |
  ```

  4. Was:

  ```
  | U10 | L6 人工項沒有指名的執行者：輸入法三種、≥2 台薄膜或筆電鍵盤、基準機真鍵盤（BRW-006、BRW-007、ANM-005） | 實作者全為 Agent（D67），owner 側的擋工清單（D67(5)）沒有這一項 | 沒有人執行就是未測，M1、M2 出口不過（D50、D62）；不以 CDP 注入代替（D54）；見 test-strategy.md §12 | 未簽 |
  ```

  Now:

  ```
  | U10 | L6 人工項沒有指名的執行者：輸入法三種、≥2 台薄膜或筆電鍵盤、基準機真鍵盤（BRW-006、BRW-007、ANM-005） | 實作者全為 Agent（D67）；owner 側會擋工作的只有網域與雲端帳號、12 人試玩（D76(4)） | 沒有人執行就是未測，M1、M2 出口不過（D72、D62）；不以 CDP 注入代替（D54）；向 owner 要真人只能走 A20 的試玩者（D75(1)）；見 test-strategy.md §12 | 未簽 |
  | U11 | 詞表擋不到的暱稱與惡意行為 | v1 沒有檢舉鈕、不封 token、沒有人工處置（D73） | 已知風險，檢舉與處置留 v1.1（D73(4)） | 未簽 |
  | U12 | 內測讀數 agent 沒跑、日報缺漏或收集端停擺 | 陌生人入口 flag 照開，沒有東西發現讀數停了（QA-SOK-008） | 待定：要有會紅的檢查或明定的處理（product-owner） | 未簽 |
  ```

  5. Was:

  ```
  | QA-SIM-010 | 渲染幀率 20、30、60、144 fps | 同一份輸入紀錄的 sim 雜湊與音效排程 tick 完全相同（D42）；canary C7 | 無 | L2 view 節流 | 建置期 | M0 | — | — |
  ```

  Now:

  ```
  | QA-SIM-010 | 渲染幀率 20、30、60、144 fps | 同一份輸入紀錄的 sim 雜湊與音效排程 tick 完全相同（D70(4)）；canary C7 | 無 | L2 view 節流 | 建置期 | M0 | — | — |
  ```

  6. Was:

  ```
  | QA-CHT-007 | 換號者：清 token、被封後換號 | 已知風險，留 v1.1；每 IP 新建 token 上限數字定後補測試（vision §11） | 警告歸零（已知） | 待補 | 無，見 U08 | M3b | — | — |
  | QA-CHT-008 | 玩家：暱稱繞過過濾（全形、符號、諧音） | 先正規化全形與半形與符號，再比對由人維護的詞表；被拒顯示 T64（D7） | 無 | L1 暱稱過濾 | 無（v1 沒有檢舉鈕，A3） | M1 | T64 | 1 |
  | QA-CHT-009 | 管理端：封鎖名單上的 token | 名單由 owner 手動維護，不承諾處理時程（A3）；被擋下的入口（對 AI、房碼、佇列、排位）待定；擋下時恰一個 join_result（值待列舉），不留半開的房或佇列狀態；換號可繞過（U08） | 該 token（封鎖） | L3a 封鎖名單 | join_result（值待列舉） | M3a | 文案待補 | 待測 |
  ```

  Now:

  ```
  | QA-CHT-007 | 換號者：清除瀏覽器資料或換裝置 | 已知風險；v1 不封 token（D73）；每 IP 新建 token 上限數字定後補測試（vision §11） | 警告歸零（已知） | 待補 | 無，見 U08 | M3b | — | — |
  | QA-CHT-008 | 玩家：暱稱繞過過濾（全形、符號、諧音、中英文） | 伺服器端先正規化全形、半形與符號，再比對進版控的詞表（含常見諧音，中文與英文）；命中時拒絕這次變更、保留原暱稱並顯示 T64；繞過客戶端直接送變更同樣被擋；自動產生的暱稱也比對同一份詞表，產生出的暱稱不命中；詞表變更走一般合併並跑 L0 案例（D73） | 無 | L0 詞表案例；L1 暱稱過濾 | 無（v1 沒有檢舉鈕，見 U11） | M1 | T64 | 1 |
  ```

  7. Was:

  ```
  | QA-BRW-006 | 玩家：輸入法開啟（注音、倉頡、日文） | 遊戲按鍵用 event.code；組字中（isComposing）不觸發遊戲動作；各打完一場；headless 重現不了輸入法吞鍵，只能人工；與顯示語言無關（D15、D50、D66） | 無 | L6 人工 IME（執行者見 U10） | 無 | M1、M2 | — | — |
  ```

  Now:

  ```
  | QA-BRW-006 | 玩家：輸入法開啟（注音、倉頡、日文） | 遊戲按鍵用 event.code；組字中（isComposing）不觸發遊戲動作；各打完一場；headless 重現不了輸入法吞鍵，只能人工；與顯示語言無關（D15、D72、D66） | 無 | L6 人工 IME（執行者見 U10） | 無 | M1、M2 | — | — |
  ```

  8. Was:

  ```
  | QA-BRW-009 | 機器：基準機（目前使用的筆電）不是 Intel Iris Xe，或螢幕不能固定 60 Hz | GPU 型號與更新率由 agent 在 M0 灰盒量測前讀取並記入 docs/product；不符時流暢度與首載寫未測，M1 不通過；不以軟體 GL、桌機顯卡代替（D42、A15） | 無 | L6 基準機 | 無 | M1 | — | — |
  ```

  Now:

  ```
  | QA-BRW-009 | 機器：量測時的基準機規格與 docs/product 的紀錄不同、雙顯卡未強制內顯、螢幕不能設為 60 Hz | 規格（CPU、GPU、是否強制內顯、螢幕更新率）與 docs/product 的紀錄不同時，流暢度與首載寫未測，M1 不通過；不以 CI 軟體 GL、桌機顯卡代替；內顯明顯強於 Iris Xe 級時報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電（D70(3)、D72） | 無 | L6 基準機 | 無 | M1；M2 | — | — |
  ```

  9. Was:

  ```
  | QA-SOK-004 | 我方造成的終止 | 通過條件、場數與未達時的處理見 test-strategy.md §10「擋出貨：我方終止」列 | 無 | L5 bot soak | voided_server、voided_desync 每日讀數 | M2 起累計；擋陌生人入口 | T57 | 2 |
  ```

  Now:

  ```
  | QA-SOK-004 | 我方造成的終止 | 通過條件、場數與未達時的處理見 test-strategy.md §10「擋出貨：我方終止」列 | 無 | L5 bot soak | voided_server、voided_desync；內測由排程 agent 每日讀數（QA-SOK-008） | M2 起累計；擋陌生人入口 | T57 | 2 |
  ```

  10. Was:

  ```
  | QA-SOK-007 | 所有遊戲行程都到房數上限（含備援為 0 時殺掉一個行程後） | 新建房與配對有唯一預期：不把房塞進已到上限的行程，回應值待列舉；在打的房不受影響（D40、D69） | 無 | L5 滿載 | join_result（值待列舉）；tick 逾時比例 | M2（房間）、M3a（配對器） | 文案待補 | 待測 |
  ```

  Now:

  ```
  | QA-SOK-007 | 所有遊戲行程都到房數上限（含備援為 0 時殺掉一個行程後） | 新建房與配對有唯一預期：不把房塞進已到上限的行程，回應值待列舉；在打的房不受影響（D40、D69） | 無 | L5 滿載 | join_result（值待列舉）；tick 逾時比例 | M2（房間）、M3a（配對器） | 文案待補 | 待測 |
  | QA-SOK-008 | 內測讀數：出現 voided_server 或 voided_desync；排程 agent 沒跑 | 任一筆（不含故意注入的場次）即關閉所有陌生人入口 flag（M3a、M3b、雙打自動配對），日報附該場 match_id；agent 沒有開啟權，以 agent 身分開 flag 被拒；日報只寫「記錄」或「關閉」，不寫「通過」；排程沒跑或收集端停擺時：待定，見 U12（D76） | 無 | L3b 在內測環境副本注入一筆未標注入的 voided_server，另驗標為注入的場次不觸發關閉；L3b agent 開 flag 被拒 | 日報（與收集端放在一起） | M3a（陌生人入口前） | — | — |
  ```

  11. Was:

  ```
  | QA-ANM-005 | 揮拍響應、30 fps 最壞相位 | keydown 到第一個含前揮姿勢的 rAF 時間戳（毫秒），keydown 對幀邊界每 4 ms 掃一點；引拍姿勢只在倍率超標或前揮可見幀數低於 N 時做；鎖定前不是放行（D44） | 無 | L3a 腳本時間戳；L6 基準機真鍵盤（執行者見 U10） | 無 | M0 灰盒；M1 | — | — |
  | QA-ANM-006 | 音效 | 排程到與接觸同一 tick，自動測試 100%；文件只寫排程，不寫玩家聽到的同步（D3、D44） | 無 | L1 音效排程 | 無，見 U07 | M1 | — | — |
  ```

  Now:

  ```
  | QA-ANM-005 | 揮拍響應、60 fps 最壞相位 | keydown 的 event.timeStamp 到第一個含前揮姿勢的 rAF 時間戳（毫秒），引拍姿勢不算，在 20、30、60、144 fps 節流下量；鎖定值以 60 fps 推導（一個渲染間隔加 handler 延遲 p99），30 fps 只記錄；第一週 3 段揮拍在 60 fps 下以 keydown 對幀邊界每 4 ms 掃相位，最壞相位的可見前揮幀數低於 N（量測前鎖定）或倍率超標時才做引拍姿勢；鎖定前不是放行，鎖定後與流暢度同機同次量（D71） | 無 | L3a 腳本時間戳；L6 基準機真鍵盤（執行者見 U10） | 無 | M0 灰盒；M1 | — | — |
  | QA-ANM-006 | 音效 | 排程到與接觸同一 tick，自動測試 100%；文件只寫排程，不寫玩家聽到的同步；M1、M2 本機日誌記 AudioContext 的 baseLatency 與 outputLatency，不可用時記「缺」（D3、D71(3)） | 無 | L1 音效排程 | 無，見 U07 | M1 | — | — |
  ```

  12. Was:

  ```
  | QA-UIX-013 | 玩家：排位入口；檢舉入口 | 未解鎖與未開放時排位入口不隱藏；進排位前要確認；放寬分差的局評分不變；v1 畫面上沒有檢舉入口（D7、A3） | 無 | L4 | 無 | M3b | T34、T37、T38 | 1 |
  ```

  Now:

  ```
  | QA-UIX-013 | 玩家：排位入口；檢舉入口 | 未解鎖與未開放時排位入口不隱藏；進排位前以一句話明講清除瀏覽器資料或換裝置會失去段位，並要求確認；放寬分差的局評分不變；v1 畫面上沒有檢舉入口（D73） | 無 | L4 | 無 | M3b | T34、T37、T38 | 1 |
  ```

  13. Was:

  ```
  2. end_reason 與 join_result 的列舉值：「不等了」的作廢值、版本不符、已滿、已關閉、被限速、被移出、房間閒置關閉、所有行程滿載、封鎖 token、未啟用的場地（architect）。
  ```

  Now:

  ```
  2. end_reason 與 join_result 的列舉值：「不等了」的作廢值、版本不符、已滿、已關閉、被限速、被移出、房間閒置關閉、所有行程滿載、未啟用的場地（architect）。
  ```

  14. Was:

  ```
  6. QA-CHT-009：被封 token 擋下哪些入口（product-owner）。
  ```

  Now:

  ```
  6. QA-SOK-008、U12：排程 agent 沒跑或日報缺漏時的處理（product-owner）。
  ```

  15. Was:

  ```
  | QA-SIM-017 | 瀏覽器引擎、CPU 架構、引擎自動更新 | 同一份輸入紀錄在 Node、Chromium、Firefox、ARM64（Node、Chromium）的雜湊逐位元相同；G0 先驗後續會用到的運算類型，不同就改 int32 定點，M0 出口後不再換；beta 夜跑失敗擋下一次釋出；發布當日以 stable 重跑（D26、D32、D50、D59） | 無 | L2 G0 與跨引擎雜湊 | desync_detected 與 voided_desync（帶瀏覽器與 CPU 架構，D37） | M0（G0 先於 sim 規則核心） | — | — |
  ```

  Now:

  ```
  | QA-SIM-017 | 瀏覽器引擎、CPU 架構、引擎自動更新 | 同一份輸入紀錄在 Node、Chromium、Firefox、ARM64（Node、Chromium）的雜湊逐位元相同；G0 先驗後續會用到的運算類型，不同就改 int32 定點，M0 出口後不再換；beta 夜跑失敗擋下一次釋出；發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出（D26、D32、D59、D72） | 無 | L2 G0 與跨引擎雜湊 | desync_detected 與 voided_desync（帶瀏覽器與 CPU 架構，D37） | M0（G0 先於 sim 規則核心） | — | — |
  ```

  16. Was:

  ```
  | U09 | N3 為合成 | M2 內測前沒有真實 RTT 與 jitter 樣本，長尾靜默可能一次都沒抽到（D69） | 報告標「合成」，不進玩家文案與 vision §5.2；M2 內測的伺服器端量測接手（D37） | 不適用 |
  | U10 | L6 人工項沒有指名的執行者：輸入法三種、≥2 台薄膜或筆電鍵盤、基準機真鍵盤（BRW-006、BRW-007、ANM-005） | 實作者全為 Agent（D67）；owner 側會擋工作的只有網域與雲端帳號、12 人試玩（D76(4)） | 沒有人執行就是未測，M1、M2 出口不過（D72、D62）；不以 CDP 注入代替（D54）；向 owner 要真人只能走 A20 的試玩者（D75(1)）；見 test-strategy.md §12 | 未簽 |
  ```

  Now:

  ```
  | U09 | N3 為合成 | M2 內測前沒有真實 RTT 與 jitter 樣本，長尾靜默可能一次都沒抽到（D69） | 見 test-strategy.md §3（合成標示與真實樣本） | 不適用 |
  | U10 | L6 人工項（BRW-006、BRW-007、ANM-005） | 執行者未指名 | 見 test-strategy.md §12 待補 6 | 未簽 |
  ```

  17. Was:

  ```
  | QA-SIM-009 | 會動 sim 的變更、後續關卡改規則 | 每個變更宣告「重生」或「不重生」：宣告不重生卻改變任一黃金雜湊即紅；宣告重生須附第一個分歧 tick 與原因，新檔在 Node、Chromium、Firefox、ARM64 雜湊相同；M0 出口凍結同樣宣告（D60）。M2 凍結後單打重播檔重生須新決定指名，M4 升 rules_version 後以原檔原雜湊通過（D26） | 無 | L2 重生宣告；L2 單打隔離 | 建置期 | M0；M2、M4 | — | — |
  ```

  Now:

  ```
  | QA-SIM-009 | 會動 sim 的變更、後續關卡改規則 | 每個變更宣告「重生」或「不重生」：宣告不重生卻改變任一黃金雜湊即紅；宣告重生須附第一個分歧 tick 與原因，新檔在 Node、Chromium、Firefox、ARM64 雜湊相同（A22；沒有 ARM64 runner 時為未測）；M0 出口凍結同樣宣告（D60）。M2 凍結後單打重播檔重生須新決定指名，M4 升 rules_version 後以原檔原雜湊通過（D26） | 無 | L2 重生宣告；L2 單打隔離 | 建置期 | M0；M2、M4 | — | — |
  ```

  18. Was:

  ```
  | QA-SIM-015 | 玩家：高速移動、撲球、揮拍耗盡體力 | 體力只降最高速度與反向加速度的倍率，有下限、角色不會停住；同一份輸入在滿體力與低體力下的接觸 tick、判定等級與球速相同；每分重置段與局間恢復；體力進狀態雜湊、完整快照與位元鏡像，不用 PRNG（D65） | 無 | L1 最快耗盡路徑；L2 黃金重播；L3a 重同步 | desync_detected；M1 本機日誌「體力降到下限的次數」 | M0 | — | — |
  ```

  Now:

  ```
  | QA-SIM-015 | 玩家：高速移動、撲球、揮拍耗盡體力 | 體力只降最高速度與反向加速度的倍率，有下限、角色不會停住；同一份輸入在滿體力與低體力下的接觸 tick、判定等級與球速相同；每分重置段與局間恢復；黃金重播、重同步後與位元鏡像下兩端雜湊相同，體力在狀態與快照中的組成見 physics-and-rules-spec.md（D65） | 無 | L1 最快耗盡路徑；L2 黃金重播；L3a 重同步 | desync_detected；M1 本機日誌「體力降到下限的次數」 | M0 | — | — |
  ```

  19. Was:

  ```
  | QA-SIM-017 | 瀏覽器引擎、CPU 架構、引擎自動更新 | 同一份輸入紀錄在 Node、Chromium、Firefox、ARM64（Node、Chromium）的雜湊逐位元相同；G0 先驗後續會用到的運算類型，不同就改 int32 定點，M0 出口後不再換；beta 夜跑失敗擋下一次釋出；發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出（D26、D32、D59、D72） | 無 | L2 G0 與跨引擎雜湊 | desync_detected 與 voided_desync（帶瀏覽器與 CPU 架構，D37） | M0（G0 先於 sim 規則核心） | — | — |
  ```

  Now:

  ```
  | QA-SIM-017 | 瀏覽器引擎、CPU 架構、引擎自動更新 | 同一份輸入紀錄在 Node、Chromium、Firefox、ARM64（Node、Chromium）的雜湊逐位元相同（A22；沒有 ARM64 runner 時為未測）；G0 涵蓋的運算類型與雜湊不同時的數值表示見 physics-and-rules-spec.md；beta 夜跑與發布當日的處理見 test-strategy.md §2、§9（D26、D32、D59、D72） | 無 | L2 G0 與跨引擎雜湊 | desync_detected 與 voided_desync（帶瀏覽器與 CPU 架構，D37） | M0（G0 先於 sim 規則核心） | — | — |
  ```

  20. Was:

  ```
  | QA-CHT-003 | 闖房者：掃描房碼、輪換 token | 偵測加處置：每 token、每 IP 超限進冷卻；房主看得到加入者暱稱並可移出，被移出者不能用同一房碼再加入；掃描腳本命中率超過 test-strategy.md §7 的閾值就加到 6 碼才放行（D14） | 被限速者冷卻 | L3b 房碼掃描 | join_result 的 wrong_code 比例（落後指標） | M2 | T10、T14、T15 | 1 |
  ```

  Now:

  ```
  | QA-CHT-003 | 闖房者：掃描房碼、輪換 token | 偵測加處置：每 token、每 IP 超限進冷卻；房主看得到加入者暱稱並可移出，被移出者不能用同一房碼再加入；掃描腳本命中率超過 test-strategy.md §7 的閾值就改用協定常數的較長值（netcode-architecture.md）才放行（D14） | 被限速者冷卻 | L3b 房碼掃描 | join_result 的 wrong_code 比例（落後指標） | M2 | T10、T14、T15 | 1 |
  ```

  21. Was:

  ```
  | QA-BRW-009 | 機器：量測時的基準機規格與 docs/product 的紀錄不同、雙顯卡未強制內顯、螢幕不能設為 60 Hz | 規格（CPU、GPU、是否強制內顯、螢幕更新率）與 docs/product 的紀錄不同時，流暢度與首載寫未測，M1 不通過；不以 CI 軟體 GL、桌機顯卡代替；內顯明顯強於 Iris Xe 級時報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電（D70(3)、D72） | 無 | L6 基準機 | 無 | M1；M2 | — | — |
  ```

  Now:

  ```
  | QA-BRW-009 | 機器：量測時的基準機規格與 docs/product 的紀錄不同、雙顯卡未強制內顯、螢幕不能設為 60 Hz | 規格與 docs/product 的紀錄不同時，流暢度與首載寫未測，M1 不通過；比對的規格欄位、量測條件與報告措辭見 test-strategy.md §7、§9（D70(3)、D72） | 無 | L6 基準機 | 無 | M1；M2 | — | — |
  ```

  22. Was:

  ```
  | QA-SOK-008 | 內測讀數：出現 voided_server 或 voided_desync；排程 agent 沒跑 | 任一筆（不含故意注入的場次）即關閉所有陌生人入口 flag（M3a、M3b、雙打自動配對），日報附該場 match_id；agent 沒有開啟權，以 agent 身分開 flag 被拒；日報只寫「記錄」或「關閉」，不寫「通過」；排程沒跑或收集端停擺時：待定，見 U12（D76） | 無 | L3b 在內測環境副本注入一筆未標注入的 voided_server，另驗標為注入的場次不觸發關閉；L3b agent 開 flag 被拒 | 日報（與收集端放在一起） | M3a（陌生人入口前） | — | — |
  ```

  Now:

  ```
  | QA-SOK-008 | 內測讀數：出現 voided_server 或 voided_desync；排程 agent 沒跑 | 一筆未標注入的 voided_server：所有陌生人入口 flag（M3a、M3b、雙打自動配對）關閉，日報附該場 match_id；標為注入的場次不觸發關閉；以 agent 身分開 flag 被拒；關閉規則與日報措辭見 test-strategy.md §10；排程沒跑或收集端停擺時：待定，見 U12（D76） | 無 | L3b 在內測環境副本注入一筆未標注入的 voided_server，另驗標為注入的場次不觸發關閉；L3b agent 開 flag 被拒 | 日報（與收集端放在一起） | M3a（陌生人入口前） | — | — |
  ```

  23. Was:

  ```
  ## 8. 流程列的案例欄與決定指名的案例
  
  player-flow.md 各流程列對應哪些案例，由 user-advocate 寫在 player-flow.md 的案例欄（編號取自 §3），那一欄是唯一定義處，本文件不另存一份對照。test-strategy.md §2 的 L0 文件檢查讀的就是那一欄。
  
  決定指名要進 docs/qa 的案例：D11 → RCN-006；D13 → UIX-005、006、008；D14 → CHT-003；D15 → UIX-003、BRW-006；D22 → SIM-007、BRW-007；D36 → NET-006；D39 → NET-009；D41 → UIX-004；D47 → BRW-001 至 BRW-004；D51 → RCN-009、UIX-010。
  ```

  Now:

  ```
  ## 8. 流程列的案例欄
  
  player-flow.md 各流程列對應哪些案例，由 user-advocate 寫在 player-flow.md 的案例欄（編號取自 §3），那一欄是唯一定義處，本文件不另存一份對照。test-strategy.md §2 的 L0 文件檢查讀的就是那一欄。
  ```

  24. Was:

  ```
  7. QA-UIX-014：?lang 為其他值時的預期（user-advocate）。
  8. U10：L6 人工項的執行者（product-owner）。
  ```

  Now:

  ```
  7. QA-UIX-014：?lang 為其他值時的預期（user-advocate）。
  ```

  </details>

- `docs/qa/test-strategy.md` (skeptic): 33 changes

  <details><summary>The changes</summary>

  1. Was:

  ```
  **Last Verified**: 2026-12-14，與 docs/decisions.md 的 D1–D69、A3–A22 逐條對照，並對照 .claude/rules 的文件、測試、readiness 與審計規則；對 docs/product/vision-and-scope.md、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  Now:

  ```
  **Last Verified**: 2026-12-15，與 docs/decisions.md 的 D1–D76 及尚未回答的 A20、A22 逐條對照，並對照 .claude/rules 的文件、測試、readiness 與審計規則；對 docs/product/vision-and-scope.md、docs/ux/player-flow.md、docs/ux/controls-and-game-feel.md、docs/engineering/physics-and-rules-spec.md 的引用沿用 2026-12-09 的對照，本次未重讀；docs/engineering/netcode-architecture.md 與 client-architecture.md 是網路、協定與客戶端名稱的定義處，本次未對照，名稱與它們不一致時以它們為準；尚無實作，沒有任何內容對照過程式碼或實測數據
  ```

  2. Was:

  ```
  | L0 靜態 | lint 禁用 API（D26）、型別、dependency-cruiser（sim 不 import DOM 與 three，D48）、四項文案機械檢查，兩個語言各一次（D56、D66）、文件檢查（見下）、發布產物掃描 canary、紅雙胞胎缺陷碼與繞過符號（D54、D64）、鎖定紀錄的 lock_id 祖先檢查與 work-list.md 票表檢查（D62） | 每次合併 | 擋合併 |
  ```

  Now:

  ```
  | L0 靜態 | lint 禁用 API（D26）、型別、dependency-cruiser（sim 不 import DOM 與 three，D48）、四項文案機械檢查，兩個語言各一次（D56、D66）、暱稱詞表案例（D73）、文件檢查（見下）、發布產物掃描 canary、紅雙胞胎缺陷碼與繞過符號（D54、D64）、鎖定紀錄的 lock_id 祖先檢查與 work-list.md 票表檢查（D62） | 每次合併 | 擋合併 |
  ```

  3. Was:

  ```
  | L2 黃金重播與跨引擎雜湊 | G0 跨引擎原型（D59，先於 sim 規則核心）；同一份輸入紀錄在 Node（V8）、Chromium、Firefox、ARM64（Node、Chromium）的雜湊；重生宣告（D60）；單打重播檔（D26）；紅土、草地各自的重播檔（D65）；view 幀率節流（D42）；worker_thread 拓撲（D43）；loopback 與雙客戶端同紀錄同雜湊（D48） | 每次合併；Chromium、Firefox beta 夜跑 | 擋合併；beta 失敗不擋合併、擋下一次釋出，處理須新決定（D32）；沒有 ARM64 runner 時 G0 寫未測、sim 算術不開（D59） |
  ```

  Now:

  ```
  | L2 黃金重播與跨引擎雜湊 | G0 跨引擎原型（D59，先於 sim 規則核心）；同一份輸入紀錄在 Node（V8）、Chromium、Firefox、ARM64（Node、Chromium）的雜湊；重生宣告（D60）；單打重播檔（D26）；紅土、草地各自的重播檔（D65）；view 幀率節流（D70(4)）；worker_thread 拓撲（D43）；loopback 與雙客戶端同紀錄同雜湊（D48） | 每次合併；Chromium、Firefox beta 夜跑 | 擋合併；beta 失敗不擋合併、擋下一次釋出，處理須新決定（D32）；沒有 ARM64 runner 時 G0 寫未測、sim 算術不開（D59） |
  ```

  4. Was:

  ```
  | L6 基準機與人工 | 基準機量測、輸入法、薄膜鍵盤、完整一場、12 人試玩（vision §8.1）；執行者見 §12 待補 6 | M1、M2 關卡出口各一次（D50） | 擋關卡出口；沒有人執行就是未測 |
  ```

  Now:

  ```
  | L6 基準機與人工 | 基準機量測（D70）、輸入法、薄膜鍵盤、完整一場、12 人試玩（vision §8.1，A20）；人工項的執行者見 §12 待補 6 | M1、M2 關卡出口各一次（D72） | 擋關卡出口；沒有人執行就是未測 |
  ```

  5. Was:

  ```
  - 遺失以 TCP 層的停滯事件注入：事件發生時扣住其後所有位元組一段時間（D35）。不用隨機丟包，因為 TCP 會把遺失變成停滯，丟包注入量不到隊頭阻塞。
  ```

  Now:

  ```
  - 遺失以 TCP 層的停滯事件注入：事件發生時扣住其後所有位元組一段時間，不用隨機丟包（D35）。
  ```

  6. Was:

  ```
  | C7 | view 迴圈幀率影響 sim 雜湊 | L2 的 20、30、60、144 fps 節流（D42） | 測試失敗 |
  ```

  Now:

  ```
  | C7 | view 迴圈幀率影響 sim 雜湊 | L2 的 20、30、60、144 fps 節流（D70(4)） | 測試失敗 |
  ```

  7. Was:

  ```
  **證據範圍。** CDP 合成按鍵的 event.timeStamp 在瀏覽器派發時才蓋，帶有 CI 的排程抖動。判定一致性、揮拍響應、handler 延遲這類時間列，證據只能來自 L3 的腳本化時間戳與基準機上的真鍵盤；gate 報告不得讓 L4 的綠燈出現在這些列（D54）。L4 的軟體 GL 只驗功能、不量幀率；另有不帶旗標的案例驗擋下畫面（QA-BRW-001）。
  ```

  Now:

  ```
  **證據範圍。** 判定一致性、揮拍響應、handler 延遲這類時間列，證據只能來自 L3 的腳本化時間戳與基準機上的真鍵盤；L4 的 CDP 合成按鍵只當功能與畫面證據，gate 報告不得讓 L4 的綠燈出現在這些列（D54）。L4 的軟體 GL 只驗功能、不量幀率；另有不帶旗標的案例驗擋下畫面（QA-BRW-001）。
  ```

  8. Was:

  ```
  - **瀏覽器矩陣**：Safari 不在範圍（A17）。Edge 與 Firefox 另記 rAF 間隔，只記錄（D42）。
  - **基準機量測**（M1 組建，M2 連線組建再量一次）：基準機是目前使用的筆電（A15），M0 灰盒量測前由 agent 讀 GPU 型號與螢幕更新率並記入 docs/product。3 場 bot 對 bot、每場 5 分鐘，三場合併後算 rAF 間隔百分位，螢幕固定 60 Hz 並把更新率寫進報告；間隔 >50 ms 的幀占比與最長單幀只記錄。p95 門檻見 D42（vision §8.3 的流暢度列仍是舊寫法，見 §12 待補 4）。M0 灰盒只量 JS 每幀與 handler 延遲，不當放行（D43）。GPU 不是 Intel Iris Xe、或螢幕不能固定在 60 Hz，這兩列寫未測，M1 不通過，不以其他顯卡代替（D42(3)）。
  - **人工項**（M1、M2 出口各一次，D50）：基準機完整一場；注音、倉頡、日文輸入法各打完一場；≥2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表，被吃掉的組合寫為已知限制，不當放行條件。執行者未指名（§12 待補 6）。
  ```

  Now:

  ```
  - **瀏覽器矩陣**：Safari 不在範圍；Edge 與 Firefox 不承諾幀率，另記 rAF 間隔，只記錄（D70(4)）。
  - **基準機量測**（M1 組建，M2 連線組建再量一次，D70(4)）：基準機是團隊現用的筆電，規格（CPU、GPU、記憶體、螢幕更新率、電源模式）由 product-owner 在第一次量測時記入 docs/product（D70(3)）。條件：Chrome 最新版、1080p、渲染解析度 1.0；雙顯卡強制瀏覽器用內顯、插電、平衡模式；螢幕設為 60 Hz，更新率寫進報告。3 場 bot 對 bot、每場 5 分鐘，三場合併後算 rAF 間隔百分位，不取各場平均；p95 門檻見 D70(1)（vision §8.3 對應列見 §12 待補 4），間隔 >34 ms 的幀占比與最長單幀只記錄，畫面不封頂。達不到時依 D70(2) 的順序砍渲染成本，每砍一步重量一次，降角色三角形另跑 asset-lint；退到 30 fps 版只能由 product-owner 的新決定，報告不自行改用 30 fps 判。量測時的規格與 docs/product 的紀錄不同即未測（D72），不以 CI 軟體 GL 或桌機顯卡代替；內顯明顯強於 Iris Xe 級時，報告寫「基準機強於原假設」，不寫成已涵蓋低階筆電。揮拍響應鎖定後與流暢度同機同次量（D71(1)）。M0 灰盒只量 JS 每幀與 handler 延遲，不當放行（D43）。
  - **人工項**（M1、M2 出口各一次，D72(3)）：基準機完整一場；注音、倉頡、日文輸入法各打完一場；≥2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表，被吃掉的組合寫為已知限制，不當放行條件。執行者未指名（§12 待補 6）。
  ```

  9. Was:

  ```
  **擋關卡（零基準或結構性斷言，第一天起擋）**：單一終態；雜湊不一致 0；飛行中硬跳 0；進對局後 geometries、textures、programs 增量 0；判定與 N0 的差在 vision §8.3 內（D2）；同 tick 矩陣；canary 全數觸發；擋關卡測試的紅雙胞胎全數變紅（D64）；發布包無 canary、缺陷碼與繞過符號；文案對帳；L0 字串檢查（兩個語言）。D3、D42、D43、D47(4)、D52 已定的放行值照原決定，不因本節改變。
  ```

  Now:

  ```
  **擋關卡（零基準或結構性斷言，第一天起擋）**：單一終態；雜湊不一致 0；飛行中硬跳 0；進對局後 geometries、textures、programs 增量 0；判定與 N0 的差在 vision §8.3 內（D2）；同 tick 矩陣；canary 全數觸發；擋關卡測試的紅雙胞胎全數變紅（D64）；發布包無 canary、缺陷碼與繞過符號；文案對帳；L0 字串檢查（兩個語言）。D3、D70、D71、D43、D47(4)、D52 已定的放行值照原決定，不因本節改變。
  ```

  10. Was:

  ```
  **只記錄（含尚未鎖定的數字）**：客戶端 heap 斜率 0.5 MB/場（起始值）、伺服器 RSS 斜率 5 MB/小時（起始值）、AudioNode 與 DOM 節點增量、event loop delay 長跑趨勢、D20 的不一致閾值、球位置單幀修正量上限與超標幀數、揮拍響應毫秒值（D44）、JS 每幀 p95 與 p99、伺服器 sim 預算、壓測門檻、先發方與新手 bot 門檻、first_serve_ms、第一次 N3 跑的 λ 分布與占比（D63）、試玩日誌上傳成功率（§11）、每場重同步次數按瀏覽器分（M2 放行指標，閾值由 architect 提案、product-owner 在 M2 試玩前鎖定，D37）。
  ```

  Now:

  ```
  **只記錄（含尚未鎖定的數字）**：客戶端 heap 斜率 0.5 MB/場（起始值）、伺服器 RSS 斜率 5 MB/小時（起始值）、AudioNode 與 DOM 節點增量、event loop delay 長跑趨勢、D20 的不一致閾值、球位置單幀修正量上限與超標幀數、揮拍響應毫秒值（鎖定前；30 fps 的值一律只記錄，D71）、基準機上間隔 >34 ms 的幀占比與最長單幀（D70）、AudioContext 的 baseLatency 與 outputLatency（D71(3)）、JS 每幀 p95 與 p99、伺服器 sim 預算、壓測門檻、先發方與新手 bot 門檻、first_serve_ms、第一次 N3 跑的 λ 分布與占比（D63）、試玩日誌上傳成功率（§11）、每場重同步次數按瀏覽器分（M2 放行指標，閾值由 architect 提案、product-owner 在 M2 試玩前鎖定，D37）。
  ```

  11. Was:

  ```
  **以套件內容雜湊為鍵**（D50）：sim、protocol、net、server、client、assets、訊息資源表各一個，依賴方向 sim ← net ← client；某套件雜湊變動，只有依賴它的列過期。rules_version、protocol_version、rules_hash、Node 與 three 版本由 lockfile 與套件內容涵蓋。瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。基準機列另記機型，不是 Intel Iris Xe 即未測。發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出，處理須新決定。
  ```

  Now:

  ```
  **以套件內容雜湊為鍵**（D72）：sim、protocol、net、server、client、assets、訊息資源表各一個，依賴方向 sim ← net ← client；某套件雜湊變動，只有依賴它的列過期。rules_version、protocol_version、rules_hash、Node 與 three 版本由 lockfile 與套件內容涵蓋。瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。基準機列另記機器規格（CPU、GPU、是否強制內顯、螢幕更新率），與 docs/product 的紀錄不同即未測。發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出，處理須新決定。
  ```

  12. Was:

  ```
  | 素材 | asset-lint、載入預算、基準機載入 |
  ```

  Now:

  ```
  | 素材 | asset-lint、載入預算、基準機載入 |
  | 依 D70(2) 砍渲染成本（MSAA、角色陰影、場景或角色三角形） | 基準機流暢度重量；降角色三角形另跑 asset-lint |
  ```

  13. Was:

  ```
  **出貨以模式為單位**：每個模式一個 feature flag（排位賽的 flag 由 D1、D7 定義；休閒自動配對與雙打自動配對的 flag 待補）。flag 只在該模式所有 gate 列對當前套件雜湊為「完成」時才能開，另有三條硬條件：
  ```

  Now:

  ```
  **出貨以模式為單位**：每個模式一個 feature flag（陌生人入口 M3a、M3b、雙打自動配對的 flag 見 D52(1)、D76）。flag 只在該模式所有 gate 列對當前套件雜湊為「完成」時才能開，另有三條硬條件：
  ```

  14. Was:

  ```
  紅土、草地各自的結構測試全過才在 M1 組建啟用；沒過的不開、不降標，不影響其他場地（D65）。陌生人入口（M3a、M3b、雙打自動配對）另需 §10 的我方終止列通過。M3b 另加：從儲存紀錄取一場重放，雜湊與當時一致（D55）。vision §8.1 的 12 人試玩沒有人時（A8、A20），「新手打得完」與「好玩」寫「未測」，視同未通過，該模式 flag 不開，product-owner 簽署不能替代；owner 若以書面接受，gate 報告仍寫「未測」並印在摘要最上方。
  ```

  Now:

  ```
  紅土、草地各自的結構測試全過才在 M1 組建啟用；沒過的不開、不降標，不影響其他場地（D65）。陌生人入口（M3a、M3b、雙打自動配對）另需 §10 的我方終止列通過。M3b 另加：從儲存紀錄取一場重放，雜湊與當時一致（D55）。vision §8.1 的 12 人試玩沒有人時（A20），「新手打得完」與「好玩」寫「未測」，視同未通過，該模式 flag 不開，product-owner 簽署不能替代；owner 若以書面接受，gate 報告仍寫「未測」並印在摘要最上方。
  ```

  15. Was:

  ```
  | 只記錄：完賽率 | 有 match_started、沒有 completed=true，按 end_reason 拆開，沒有關閉權；它分不開 Esc 離開、直接關分頁與崩潰（D17） |
  ```

  Now:

  ```
  | 只記錄：完賽率 | 有 match_started、沒有 completed=true，按 end_reason 拆開（D17）；沒有關閉權，不當崩潰率（D52(2)） |
  ```

  16. Was:

  ```
  **內測**由指名的讀數者每日看六個數字（A19）：desync_detected 與重同步次數按瀏覽器分；voided_server 加 voided_desync 場數；stall_voided 占比；join_result 各值比例；match_started 對 match_completed 的比例按 end_reason 拆；輸入降級數按 token 分布。沒有指名者就不開內測。自動關閉閾值由 product-owner 在內測第一週量到基線後鎖定，按 end_reason 拆，鎖定前只有人工關閉。
  ```

  Now:

  ```
  **內測**的讀數者是排程執行的 agent（D76），每日讀六個數字：desync_detected 與重同步次數按瀏覽器分；voided_server 加 voided_desync 場數；stall_voided 占比；join_result 各值比例；match_started 對 match_completed 的比例按 end_reason 拆；輸入降級數按 token 分布。日報與收集端放在一起，只寫「記錄」或「關閉」，不寫「通過」。agent 只有關閉權：自動關閉閾值鎖定前，唯一的關閉規則是 voided_server 或 voided_desync 出現任一筆，就關閉所有陌生人入口 flag，日報附該場 match_id 供重現；其餘數字只記錄並標出異常。自動關閉閾值由 product-owner 在內測第一週量到基線後鎖定，按 end_reason 拆。開 flag 只能由關卡通過加 product-owner 的決定。案例是 failure-scenarios.md 的 QA-SOK-008；排程沒跑或日報缺漏時的處理待定（同檔 U12）。
  ```

  17. Was:

  ```
  - 試玩沒有人在場觀察；手感只剩有人試玩時的口頭回饋與 D20、D36 的計數，結論標暫定（D68）。
  ```

  Now:

  ```
  - 試玩沒有人在場觀察；手感只剩有人試玩時的口頭回饋與 D20、D36 的計數，結論標暫定（D68）。
  - 本機日誌帶幀時間 p95；p95 超過流暢度放行門檻設定值的場次不納入手感結論（D70(5)）。
  ```

  18. Was:

  ```
  | A8 12 人試玩 | §1、§9、§11 | 沒有人就是未測，該模式不開（A20、D68）；調參依據只剩放行指標、遙測與上傳的日誌 |
  | A19 讀數者 | §10 | 不開內測；陌生人入口 flag 保持關閉 |
  | A20 好玩未測不出貨 | §9 | owner 書面接受時，gate 報告該格仍寫未測並印在摘要最上方 |
  | A21 保留 30 天紀錄 | §10 | 只留被偵測器標記的場次；M3b 重放項要重議 |
  | A22 CI runner（Chromium、Firefox、ARM64） | §2、§5 | 沒有 CI 時所有綠燈沒有地方跑；沒有 ARM64 runner 時 G0 寫未測、sim 算術不開，不以放行代替 |
  ```

  Now:

  ```
  | A20 12 人試玩沒有人時，「新手打得完」與「好玩」寫未測、該模式不開 | §1、§9、§11 | owner 書面接受時，gate 報告該格仍寫未測並印在摘要最上方 |
  | A22 CI runner（Chromium、Firefox、ARM64） | §2、§5 | 沒有 CI 時所有綠燈沒有地方跑；沒有 ARM64 runner 時 G0 寫未測、sim 算術不開，不以放行代替 |
  ```

  19. Was:

  ```
  4. 與 vision 的衝突，待 product-owner：vision §8.3 的「流暢度」「揮拍響應」「完賽率」三列仍是舊寫法；本文件依 D42、D44、D52 寫，不引用這三列的舊數字。product-owner 須在同一次作業內改掉這三列並同步 docs/README.md；改完後移除本項。
  ```

  Now:

  ```
  4. 與 vision 的對照，待 product-owner：上次對照（2026-12-09）時 vision §8.3 的「流暢度」「揮拍響應」「完賽率」三列仍是舊寫法；本文件依 D70、D71、D52 寫，不引用這三列的數字。product-owner 須在同一次作業內改掉這三列並同步 docs/README.md；改完並經本文件重新對照後移除本項。
  ```

  20. Was:

  ```
  6. L6 人工項的執行者，待 product-owner：輸入法三種各打完一場、≥2 台薄膜或筆電鍵盤的組合表、基準機上以真鍵盤量揮拍響應與 keydown handler 延遲並打完整一場。實作者全為 Agent（D67），owner 側的擋工清單沒有這一項，基準機目前只有一台（A15）。沒有人執行就是未測，M1、M2 出口不過（D50、D62），不以 CDP 注入代替（D54）；keydown handler 延遲沒量到，D44(1) 的響應鎖定也停在決定待定。
  ```

  Now:

  ```
  6. L6 人工項的執行者，待 product-owner：輸入法三種各打完一場、≥2 台薄膜或筆電鍵盤的組合表、基準機上以真鍵盤量揮拍響應與 keydown handler 延遲並打完整一場。實作者全為 Agent（D67），owner 側會擋工作的只有網域與雲端帳號、12 人試玩（D76(4)），基準機是團隊現用的一台筆電（D70(3)）；向 owner 要真人只能走 A20 的試玩者（D75(1)）。沒有人執行就是未測，M1、M2 出口不過（D72、D62），不以 CDP 注入代替（D54）；keydown handler 延遲沒量到，D71(1) 的響應鎖定也停在決定待定。
  ```

  21. Was:

  ```
  本文件定義：驗證怎麼分層、什麼擋合併與關卡、網路條件 N0–N3 的剖面登記、偵測器與擋關卡測試怎麼證明自己會紅、完整一場怎麼跑、統計怎麼說、一個模式什麼時候才能開。逐情境的預期終態、誰被罰、線上怎麼發現，在 failure-scenarios.md。
  ```

  Now:

  ```
  本文件定義：驗證怎麼分層、什麼擋合併與關卡、網路條件 N0–N3 的剖面登記、偵測器與擋關卡測試怎麼證明自己會紅、完整一場怎麼跑、統計怎麼說、一個模式什麼時候才能開、readiness 文件要不要改（§13）。逐情境的預期終態、誰被罰、線上怎麼發現，在 failure-scenarios.md。
  ```

  22. Was:

  ```
  **文件檢查（L0）。** 以下任一成立即失敗：決定指名要進 docs/qa 的案例沒有編號；failure-scenarios.md 的「文案待補」列被算成已覆蓋；player-flow.md 的某列在其關卡出口時案例欄仍是「待編」。
  ```

  Now:

  ```
  **文件檢查（L0）。** 以下任一成立即失敗：docs/decisions.md 指名要進 docs/qa 的案例，在 failure-scenarios.md §3 沒有編號（直接從 docs/decisions.md 的指名比對，不另存對照清單）；failure-scenarios.md 的「文案待補」列被算成已覆蓋；player-flow.md 的某列在其關卡出口時案例欄仍是「待編」。
  ```

  23. Was:

  ```
  **α（D57）** 是 M0 內部檢查點，不是 gate 列，也不是手感證據。它的檢查必須會紅：上行幀連丟 7 幀仍可還原、重複 tick 冪等；強制一筆延遲 4 tick 的輸入，斷言回溯次數 ≥1 且雜湊仍相同；紅雙胞胎 R5（§5）必須讓比對器報不一致。暫代規則 LATE_REJECT_V0 在 D18 降級純函數的同一 PR 刪除，之後 L0 搜到這個符號即紅。連跑 10 次只稱冒煙測試（§4）。幀格式一改就升 protocol_version，已記錄的 N3 結果作廢重跑。α 合併後的第一次 N1–N3 跑見 §3。
  ```

  Now:

  ```
  **α（D57）** 是 M0 內部檢查點，不是 gate 列，也不是手感證據。它的檢查必須會紅：上行幀連丟 7 幀仍可還原、重複 tick 冪等；強制一筆延遲 4 tick 的輸入，斷言回溯次數 ≥1 且雜湊仍相同；紅雙胞胎 R5（§5）必須讓比對器報不一致。暫代規則 LATE_REJECT_V0 在 D18 降級純函數的同一 PR 刪除，之後 L0 搜到這個符號即紅。連跑 10 次只稱冒煙測試（§4）。protocol_version 何時升版見 netcode-architecture.md；protocol_version 一變，已記錄的 N3 結果作廢重跑。α 合併後的第一次 N1–N3 跑見 §3。
  ```

  24. Was:

  ```
  - 判定通過條件在 D2 與 vision §8.3；上下行不對稱重跑通過前，「跨網路誤差 ≤1 tick」不視為成立（D18）。
  ```

  Now:

  ```
  - 判定通過條件見 vision §8.3（D2）；上下行不對稱重跑通過前，「跨網路誤差 ≤1 tick」不視為成立（D18）。
  ```

  25. Was:

  ```
  每個執行期偵測器至少有一個故意壞掉的組建（canary），最多 8 個；限時內觸發不了就標「未驗證」，列入 failure-scenarios.md §2。凡作為 D1 出口證據或 D49 擋關卡列的測試，另附一個注入缺陷的紅雙胞胎，注入後必須變紅，CI 每次兩者都跑；沒有紅雙胞胎的擋關卡測試不計入完成，一般單元測試不要求（D64）。canary、紅雙胞胎的缺陷碼與 CI 專用的軟體 GL 繞過共用同一個編譯期旗標，靠死碼消除從發布包移除，沒有 URL 或執行期開關；CI 掃描發布產物，出現符號即失敗（D54）。
  ```

  Now:

  ```
  每個執行期偵測器至少有一個故意壞掉的組建（canary），最多 8 個；限時內觸發不了就標「未驗證」，列入 failure-scenarios.md §2。凡作為 D1 出口證據或 D49 擋關卡列的測試，另附一個注入缺陷的紅雙胞胎，注入後必須變紅，CI 每次兩者都跑；沒有紅雙胞胎的擋關卡測試不計入完成，一般單元測試不要求（D64）。canary、紅雙胞胎的缺陷碼與 CI 專用的軟體 GL 繞過怎麼在建置時排除，見 client-architecture.md；本文件斷言的是發布產物：L0 掃描發布產物，出現這些符號即紅，發布組建也沒有任何 URL 或執行期開關能開啟它們（D54）。
  ```

  26. Was:

  ```
  - **房碼掃描**（D14）：M2 出口前，skeptic 的掃描腳本（輪換 token、守在每 IP 上限內）在 D9 壓測的房間規模下跑；每 IP 每小時命中房間數超過 0.01 就加到 6 碼才放行；上線後用實際資料重量一次。結果登記：未跑。
  ```

  Now:

  ```
  - **房碼掃描**（D14）：M2 出口前，skeptic 的掃描腳本（輪換 token、守在每 IP 上限內）在 D9 壓測的房間規模下跑；每 IP 每小時命中房間數超過 0.01 就把房碼長度改為協定常數的較長值（netcode-architecture.md）才放行；上線後用實際資料重量一次。結果登記：未跑。
  ```

  27. Was:

  ```
  - **區域**（D69，不是 M0 出口條件）：沒有招募樣本。東京、香港、新加坡以雲端探針與公開量測點排序，標「暫定、高估」；≤120 ms 與 ≤100 ms 的覆蓋率只寫成上限，不當事實寫進 vision §5.2。第一份真實 RTT 與 jitter 來自 M2 內測的伺服器端量測（D37(1)），同時用來檢查 §3 的合成 N3 是否低估。
  ```

  Now:

  ```
  - **區域**（D69，不是 M0 出口條件）：沒有招募樣本。東京、香港、新加坡以雲端探針與公開量測點排序，標「暫定、高估」；≤120 ms 與 ≤100 ms 的覆蓋率只寫成上限，不當事實寫進 vision §5.2。真實樣本見 §3。
  ```

  28. Was:

  ```
  - **人工項**（M1、M2 出口各一次，D72(3)）：基準機完整一場；注音、倉頡、日文輸入法各打完一場；≥2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表，被吃掉的組合寫為已知限制，不當放行條件。執行者未指名（§12 待補 6）。
  ```

  Now:

  ```
  - **人工項**（M1、M2 出口各一次，D72(3)）：基準機完整一場；注音、倉頡、日文輸入法各打完一場；≥2 台薄膜或筆電鍵盤的組合表見 failure-scenarios.md QA-BRW-007。執行者未指名（§12 待補 6）。
  ```

  29. Was:

  ```
  **擋關卡（零基準或結構性斷言，第一天起擋）**：單一終態；雜湊不一致 0；飛行中硬跳 0；進對局後 geometries、textures、programs 增量 0；判定與 N0 的差在 vision §8.3 內（D2）；同 tick 矩陣；canary 全數觸發；擋關卡測試的紅雙胞胎全數變紅（D64）；發布包無 canary、缺陷碼與繞過符號；文案對帳；L0 字串檢查（兩個語言）。D3、D70、D71、D43、D47(4)、D52 已定的放行值照原決定，不因本節改變。
  ```

  Now:

  ```
  **擋關卡（零基準或結構性斷言，第一天起擋）**：單一終態；雜湊不一致 0；飛行中硬跳 0；進對局後 geometries、textures、programs 增量 0；判定與 N0 的差在 vision §8.3 內（D2）；同 tick 矩陣；canary 全數觸發；擋關卡測試的紅雙胞胎全數變紅（D64）；發布包無 canary、缺陷碼與繞過符號；文案對帳；L0 字串檢查（兩個語言）。vision §8.3 與 client-architecture.md 已寫的放行值照原寫法，不因本節改變；vision §8.3 的流暢度、揮拍響應、完賽率三列改寫前，這三項暫依 D70、D71、D52（§12 待補 4）。
  ```

  30. Was:

  ```
  **以套件內容雜湊為鍵**（D72）：sim、protocol、net、server、client、assets、訊息資源表各一個，依賴方向 sim ← net ← client；某套件雜湊變動，只有依賴它的列過期。rules_version、protocol_version、rules_hash、Node 與 three 版本由 lockfile 與套件內容涵蓋。瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。基準機列另記機器規格（CPU、GPU、是否強制內顯、螢幕更新率），與 docs/product 的紀錄不同即未測。發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出，處理須新決定。
  ```

  Now:

  ```
  **以套件內容雜湊為鍵**（D72）：sim、protocol、net、server、client、assets、訊息資源表各一個；某套件雜湊變動，只有依賴它的列過期，套件間的依賴方向以 docs/engineering/architecture.md 的分層為準。rules_version、protocol_version、rules_hash、Node 與 three 版本由 lockfile 與套件內容涵蓋。瀏覽器版本在 CI 釘版並記在報告表頭，不當過期條件。基準機列另記機器規格（CPU、GPU、是否強制內顯、螢幕更新率），與 docs/product 的紀錄不同即未測。發布當日在當時的 stable Chrome、Edge、Firefox 各跑一次 L4 與雜湊重播，過不了就擋釋出，處理須新決定。
  ```

  31. Was:

  ```
  **線上重現**：伺服器保留每場輸入與控制紀錄（保留期在 D55，用量 M0 量後進成本表），用黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報；不加熱路徑程式碼，不進遙測 schema，不自動處置。
  ```

  Now:

  ```
  **線上重現**：伺服器保留每場輸入與控制紀錄（保留期見 netcode-architecture.md，D55；用量 M0 量後進成本表），用黃金重播 harness 原樣重現 desync_detected、stall_voided、voided_server、voided_desync 的回報；不加熱路徑程式碼，不進遙測 schema，不自動處置。
  ```

  32. Was:

  ```
  3. 同 tick 矩陣逐格預期值（failure-scenarios.md §4）：skeptic 推導、architect 審。
  ```

  Now:

  ```
  3. 同 tick 矩陣逐格預期值：見 failure-scenarios.md §9 待補 3。
  ```

  33. Was:

  ```
  6. L6 人工項的執行者，待 product-owner：輸入法三種各打完一場、≥2 台薄膜或筆電鍵盤的組合表、基準機上以真鍵盤量揮拍響應與 keydown handler 延遲並打完整一場。實作者全為 Agent（D67），owner 側會擋工作的只有網域與雲端帳號、12 人試玩（D76(4)），基準機是團隊現用的一台筆電（D70(3)）；向 owner 要真人只能走 A20 的試玩者（D75(1)）。沒有人執行就是未測，M1、M2 出口不過（D72、D62），不以 CDP 注入代替（D54）；keydown handler 延遲沒量到，D71(1) 的響應鎖定也停在決定待定。
  ```

  Now:

  ```
  6. L6 人工項的執行者，待 product-owner：輸入法三種各打完一場、≥2 台薄膜或筆電鍵盤的組合表、基準機上以真鍵盤量揮拍響應與 keydown handler 延遲並打完整一場。實作者全為 Agent（D67），owner 側會擋工作的只有網域與雲端帳號、12 人試玩（D76(4)），基準機是團隊現用的一台筆電（D70(3)）；向 owner 要真人只能走 A20 的試玩者（D75(1)）。沒有人執行就是未測，M1、M2 出口不過（D72、D62），不以 CDP 注入代替（D54）；keydown handler 延遲沒量到，D71(1) 的響應鎖定也停在決定待定。
  7. 本文件與 failure-scenarios.md 只連結、不先定的工程事實，待 architect 在工程文件寫出：分層與套件依賴方向（docs/engineering/architecture.md）；protocol_version 的升版條件、房碼長度常數與其較長值、每場紀錄保留期（netcode-architecture.md）；canary、紅雙胞胎缺陷碼與軟體 GL 繞過在建置時如何排除（client-architecture.md）；G0 涵蓋的運算類型與雜湊不同時的數值表示、體力在狀態與快照中的組成（physics-and-rules-spec.md）。本次未對照工程文件，已寫出者對照後移除本項對應部分。
  
  ## 13. readiness 影響
  
  依 .claude/rules/readiness-update-policy.md 的觸發對照表分類。下表要改的檔案都不是 skeptic 寫的，本文件只分類並點名誰改；改動在觸發它的同一個 PR 內完成。尚無實作，各列目前都未觸發。
  
  | 觸發 | 本計畫何時發生 | 必須同步 | 誰改 |
  |---|---|---|---|
  | 建置或測試指令變更 | §2 每次合併的層（L0、L1、L2、L3a、L4）與跨引擎、ARM64 runner（A22）進 CI | `.ai/config.yaml` 的 `verify`，再跑 `awkit generate` | 加入該層的票（architect 在 work-list.md 指派） |
  | 新增或修改環境變數 | 遊戲行程、配對器、遙測與試玩日誌收集端（§11）的設定 | docs/engineering/architecture.md 的環境變數表，加部署設定 | architect |
  | 新的外部依賴 | 持久化儲存（failure-scenarios.md QA-RCN-013）、收集端、M2 的 TLS 與反向代理（§7） | 部署設定的服務定義，加啟動時 fail-fast 或降級說明 | architect |
  | metrics 或監控變更 | tick 逾時比例、event loop delay、內測讀數的六個數字（§10） | 監控設定（抓取、儀表板、告警） | architect |
  | schema 變更 | token、警告、段位與每場紀錄的儲存（QA-CHT-006、QA-SOK-006） | migration 的 up 與 down 成對 | architect |
  | 部署步驟變更 | 部署先停收新房（QA-RCN-012） | architecture.md 的部署段或 README | architect |
  | 容量或規模假設變更 | §7 壓測門檻、每行程房數與備援數鎖定時 | docs/product 的對應規劃文件與其狀態 | product-owner |
  
  readiness 的證據放進 §9 的 gate 報告；不得聲稱可部署的條件見 readiness-update-policy.md。
  ```

  </details>


## Decisions

By product-owner, a topic at a time. They are on record in `docs/decisions.md`.

### 1. 產品範圍與目標玩家

- **D1 里程碑改為 M0–M4，先做連線灰盒，各關卡各自驗收**: 順序為 M0 灰盒骨架、M1 美術加 AI 手感、M2 1v1 房碼、M3a 休閒自動配對、M3b 排位賽（1v1，功能開關後）、M4 雙打。前一關未過不進下一關，各關各自驗收。M0 不用 Meshy 素材，出口條件有四項：(a) 共用確定性模擬套件（TypeScript、固定 60 Hz 整數 tick、不依賴 DOM 與 three.js），客戶端與伺服器對同一份輸入紀錄跑出相同狀態雜湊，納入 CI 黃金重播；(b) 雙客戶端加延遲注入傳輸層，在 N0–N3 下通過 D2 的判定一致性測試；(c) 模擬 API、線上協定（帶協定版本號）、動畫契約三份介面在 docs/engineering 版本化，固定 4 個玩家槽位；(d) 遙測事件定義完成（first_serve_ms、rally_len、match_completed、rematch_clicked、join_result、desync_detected、reconnect），沒有埋點的指標不得當放行條件。M1 的單機對 AI 走本機迴路連同一個模擬，手感結論標「暫定，待 M0 連線驗證」。M1 的 12 人試玩只放單機項目（起手來回 ≥10/12、打完 ≥9/12、自發第二場 ≥8/12、AI Normal 平均每分合法擊球 ≥5）。連線項目（房碼到雙方進場 30 秒內，四種模式 × N 條件各 ≥60 次、0 失敗）移到 M2、M3a、M4 各自的關卡。M2 另做一輪 12 人的真實連線 1v1 試玩，指標與重測規則同 M1，用來確認手感加上網路後沒有變調。素材管線 go/no-go 在第一週與 M0 並行，通過條件採 skeptic 的五項。砍線：進度失控時先延後 M4 的雙打自動配對，房碼雙打保留，不砍手感與連線品質。
  - Why: 玩家最後玩的是連線版，單機調好的手感加上 100 ms 往返與補償就可能變調。M1 的試玩測不到房碼與延遲，原案的連線門檻在 M1 無法通過也無法驗證。M0 把一旦被依賴就很難改的介面和判定規則先定下來，M1 的工作不會在 M2 被推翻。自動配對和排位賽依賴不同，拆開才能各自合併、各自驗收。代價是 M0 結束前畫面上沒有好玩的東西，進度比原案晚一關才看得到成果。
  - Held otherwise: product-owner 原案（M1 通過前不投入連線、M3 綁定配對與排位、M4 才定雙打規則）被本決定取代。user-advocate、architect、skeptic 均支持拆分，無人反對。
- **D2 擊球判定時鐘與傳輸層：預設方案加 M0 實測驗收，N3 不達標縮網路範圍**: 預設採「客戶端輸入 tick 加有上限的回溯」。回溯上限暫定與配對 RTT 上限同量級（120 ms，M0 校正）。伺服器另以收包時間檢查時間戳，超出合理範圍者改以伺服器收包 tick 判定。M0 出口條件：在 N2、N3 下重放同一組腳本擊球，低 RTT 與高 RTT 兩方的 Perfect/Good/Late 判定與 N0 相差不超過 1 tick；時間戳被提前超過上限的輸入必須被拒絕或降級。預設方案做不到公平時，依序試「伺服器收包時間加依 RTT 補償 Perfect 窗口」，再不行就縮小 RTT 上限。傳輸層先用 WebSocket，藏在傳輸介面後，在 N2、N3 實測。「球位置單幀修正量上限」與「超標幀數」的數值在 M0 量測後由 architect 提案、product-owner 鎖定，不事先編造。超標時才在介面後換 WebRTC DataChannel 或 WebTransport。N3 不達標時，預先約定的處理是縮小支援的網路範圍（調低 RTT 上限）。不得降低門檻、也不得悄悄放行。若連 N2 都不達標，延後 M2，不放行。決定者為 product-owner，在 M0 出口審查時決定，理由記入 docs/product。
  - Why: 判定時鐘是連線手感中最貴、最難後改的決定，只能用 M0 實測定案。預先寫明不達標時的處理方式，是為了避免最後悄悄降低門檻。縮 RTT 上限是損失範圍而非損失品質：代價是 RTT 很高的玩家（例如跨海）被排除在自動配對之外。選客戶端 tick 回溯為預設，是因為它不吃掉高 RTT 一方的 Perfect 窗口。它的竄改風險由伺服器上限與合理性檢查承擔。
- **D3 「商業品質」門檻改為有測試條件的形式，並加入可數的「爽感」項目**: 每項寫成 {指標、測試條件（網路 N0–N3、硬體）、量測工具、百分位、負責人}，只在指定條件下承諾，不承諾玩家自己的網路。基準硬體為 Intel Iris Xe 筆電、1080p、Chrome 最新版。60 fps 以 p95 幀時間 ≤16.7 ms 判定（暫定）。首次載入壓縮後 ≤40 MB，50 Mbps 下 10 秒內可操作。「無肉眼可見的球瞬移」改用 D2 的修正量代理指標。「P0 不同步為 0」改為伺服器與客戶端每 N tick 比對狀態雜湊的執行期偵測器，加 bot 對 bot 在 N2、N3 下連續跑的 soak 測試，雜湊不一致為 0，場數在 M0 後定。「已知 P0 為 0」不再當門檻。崩潰率改為 M2 之後內測的量測項，分母為 match_started 場數，由客戶端與伺服器遙測收集，目標 99% 完賽無崩潰。爽感驗收：揮拍由客戶端預測，按鍵到揮拍動畫第一幀 ≤2 個渲染幀（p95，N0–N3 皆同）；擊球音效與擊球接觸事件在同一 tick 觸發（自動測試 100%）；擊球停頓幀數與鏡頭反應的數值由 user-advocate 在 docs/ux 定，M1 試玩時調整。難度與策略由 headless bot 錦標賽檢驗，暫定值：Hard 勝 Normal、Normal 勝 Easy 的勝率各 >65%；單一腳本策略對 Normal AI 的勝率 ≤60%；有瞄準與選旋轉的 bot 勝率顯著高於隨機亂按 bot。這些暫定值在 M0 實測後校正。
  - Why: 原門檻多數無法判定通過或失敗。往返延遲是玩家網路的性質，遊戲只能在指定網路條件下承諾表現。「肉眼可見」是主觀判斷，寫不成自動測試。若只量延遲而不量動畫與音效是否同步，按鍵到揮拍達標了，玩家仍可能覺得延遲。「兩者取平衡」要靠 bot 錦標賽驗證，不能靠感覺。
- **D4 雙打球權：模擬對每一球唯一指定一位負責球員**: 雙打只做休閒。模擬依對手擊球瞬間預測的落點與隊員位置，對每一球唯一指定一位負責球員，取離落點較近者；平手以固定規則決定，不隨機。球權以腳下標記顯示給四位玩家，非負責者按擊球鍵不產生擊球。AI 補位走同一規則。規則在 M0 結束前定案：user-advocate 在 docs/ux 寫畫面標示，architect 寫入模擬 API 與協定，欄位從 M0 起預留，實作留到 M4。落點預測改變時負責者的切換緩衝（切換須早於落地前多少 tick）數值由 M0 定。檢驗：headless 測試中每一球恰有一位負責球員；同隊兩位真人同時按擊球鍵時，該球最多產生一次擊球。
  - Why: 兩位真人只用鍵盤，很容易追同一顆球而互撞。這條規則會決定協定欄位、AI 補位邏輯、場地大小與操作設計，M4 才定，M2 凍結的協定就要重寫。代價是同隊玩家失去自由搶球的操控權，球被判給較遠一方時會有挫折感，M4 試玩要特別觀察。
- **D5 自動配對：RTT 絕對上限、隱藏評分、等待時的通知與選項**: 採單一絕對上限：任一方到伺服器的 RTT 超過 120 ms（暫定，須與 D2 回溯上限一致，由 M0 調整）就不進自動配對，並顯示原因，同時提供房碼與對 AI 的選項。不另設雙方延遲差規則。休閒自動配對（單打與雙打）使用隱藏評分分組，評分模組只有一份。佇列畫面顯示真實線上人數與狀態，不顯示假的預估等待時間。30 秒後放寬分差，排位賽沿用已定規則：放寬後的對局不計評分變動，且仍不用 AI 填充。找到對手的通知只在局間或場間出現，可略過，絕不中斷進行中的比賽。等待超過 90 秒時提供三個選項：繼續等、改打不計排名的 AI 局、複製邀請連結。
  - Why: 只有單一區域伺服器時，用雙方差距過濾會把本來就小的配對池再切一次，放大冷啟動風險。公平性主要靠 D2 的判定處理，不靠少配對來掩蓋。不在比賽中途拉人，是因為這是最糟的體驗。不顯示假預估時間，是因為池子小時任何預估都會騙人。代價是 RTT 超過上限的玩家只能走房碼或 AI，被排除時的說明文案要寫清楚。
  - Held otherwise: user-advocate 主張以雙方延遲差過濾配對，architect 反對。user-advocate 尚未回應，此案採 architect 方案。
- **D6 斷線、AFK 與懲罰：總預算制，伺服器故障與開賽前失敗不罰**: 每場重連總預算 45 秒、最多 3 次（暫定，M2 實測校正）。預算用盡仍未回來，判該方負，留下的一方正常計分；斷線期間對手畫面顯示倒數與說明。發球與回球各有計時，逾時先警告、再判失分，重複逾時判負。AFK（連線在但無輸入）與斷線同樣計入處置。判負之外的處罰只針對預算用盡仍未回來或反覆逾時者，首次只警告。警告存在伺服器端的 token 上，並限制單位時間內每個 IP 新建 token 的數量（數字在 M3b 前定）。開賽前連線失敗一律不罰。伺服器重啟、崩潰或雙方同時斷線時，該場作廢、不計分、不罰任何一方。同一 token 同時只允許一個連線，後連者取代前者並明確提示；兩個分頁同時排隊時只保留最後一個。雙打中一位真人離開時，由 AI 接手、比賽繼續，並告知剩下的真人。
  - Why: 玩家最無力控制的是網路，不能因為家裡網路抖動而被罰；但對手也不能被一個永不回來或不斷重連的人凍結。每場總預算堵住了「29 秒重連再斷」的無限凍結，AFK 與斷線同樣處理則堵住了不動卻不斷線的漏洞。警告記在免費 token 上，換號就重置，所以要配合限制每 IP 新建 token 的數量。這仍擋不住有心人，反作弊的邊界由排位賽的已知風險聲明承擔。
  - Held otherwise: user-advocate 原主張每次斷線在 30 秒內重連都不計入。這被總預算取代，user-advocate 尚未對總預算表態。skeptic 提出的總預算制被採納。
- **D7 身分只用瀏覽器 token，不做找回碼；檢舉鈕有指名處理者才放**: 排名只綁伺服器端保存的瀏覽器 token 與訪客暱稱（首次自動產生暱稱，之後可改）。v1 不做帳號，也不做找回碼。進入排位賽前以一句話明講「清除瀏覽器資料或換裝置會失去段位」，並要求玩家確認。暱稱在伺服器端過濾：先正規化全形與半形及符號，再比對由人維護的詞表（含常見諧音）。檢舉鈕只在有指名處理者時才放進 v1：處理方式為每週人工看一次，處置為封 token 並重設暱稱，介面只承諾「已收到，每週處理」，不承諾即時。沒有人力就不放鈕，只保留暱稱過濾。被封 token 換號重來列為已知風險，處理留到 v1.1。
  - Why: 找回碼是持有即擁有的憑證，段位綁在上面，必須再加長度與熵的下限、嘗試限速、重新產生後舊碼作廢，會把「找回」變成新的被搶走風險。brief 沒有要求帳號與找回，損失也有上限：排位賽放在功能開關後，只損失 5 場定位賽的進度。與陌生人配對需要最低限度的濫用處理，所以保留暱稱過濾與條件式檢舉；但沒人處理的檢舉鈕比沒有更糟，因為它承諾了不存在的事。代價是清除資料的玩家（例如網咖）會失去段位，且換號可逃避封鎖。
  - Held otherwise: user-advocate 要求提供找回碼，本案不採。skeptic 對找回碼只提了安全條件，沒有主張必須做。

Assumed until the owner of the project says otherwise:

- **A1** 目標玩家主要在哪個地區？預期同時在線人數與伺服器每月預算上限是多少？
  - Assumed: 目標玩家為東亞的繁體中文玩家，伺服器單一區域部署，跨區對戰不做。壓測以 100 間同時房間為假設值。預算只夠一個小型遊戲伺服器行程加一個小型資料庫。D2 的回溯上限與 D5 的 120 ms RTT 上限都以此為前提。
  - If that is wrong: 玩家主要在其他地區時，要重選伺服器區域，重新量測並調整 RTT 上限，跨區對戰是否仍不做要由 owner 重新決定。同時在線遠高於 100 間，或預算更小時，配對器要移出遊戲行程、房間要分散到多個行程，M2 前要重估伺服器形狀與成本。
- **A2** owner 的 Meshy 方案是哪一種，商用授權是否涵蓋這次用途？Kimodo 的授權條款又是什麼？
  - Assumed: Meshy 方案允許商用輸出，Kimodo 的產出也允許商用。第一週 go/no-go 開工前留存兩者的條款原文與擷取日期。授權不明即視為 no-go，不上線。
  - If that is wrong: 任一方不允許商用，或條款說不清楚時，換成授權明確的現成模型與動作庫。4 個角色共用骨架與動作集的設計不變，但外觀來源、40 MB 預算與 M1 工期要重估。
- **A3** 檢舉與暱稱過濾由誰處理、多久處理一次、處置到什麼程度？
  - Assumed: owner 本人或 owner 指名的一位處理者，在 v1 開放後每週人工看一次檢舉，處置為封 token 並重設暱稱。
  - If that is wrong: 沒有人力時，v1 不放檢舉鈕，只保留暱稱過濾與管理端手動封 token 的名單。D7 與 docs/ux 的相關文案要拿掉檢舉入口。
- **A4** 團隊規模、上線時程與預算是多少？
  - Assumed: 沒有日曆日期。里程碑以關卡驗收推進，不以日期推進。「進度失控」的判斷點是某一關在已定的最多 2 輪重測後仍未通過，此時 product-owner 決定放行或縮範圍（先延後 M4 雙打自動配對），並記錄理由。團隊以小規模、各里程碑依序進行為前提。
  - If that is wrong: owner 給出日期與人力後，重新切分里程碑並標日期。若人力較多，M3b 與 M4 可以並行；若更少，則依序推遲，砍線順序不變，不砍手感與連線品質。

### 2. 玩家從開啟到打完一場的流程

- **D10 新玩家一鍵進球場對 AI Easy，首場賽制不單獨改**: (1) 沒帶連結的新玩家：載入完成顯示「按任意鍵開始」，修飾鍵與功能鍵不算；這一鍵同時解鎖音效。按下後直接進球場對 AI Easy，沒有主選單、登入、教學頁，暱稱自動產生。操作提示分移動、擊球、發球三段，各做對一次換下一段，第一次成功擊球後淡出。首場可按 Esc 離開。(2) 帶 /r/房碼 連結者直接進房，球場就是等候室（M2 起）。(3) player-flow.md 的表加「關卡」欄。單機首場、選單、結果頁、Esc 離開屬 M1，房碼與首場後的「找朋友一起玩」屬 M2 起，佇列與配對屬 M3a，排位屬 M3b。按鈕在所屬關卡前不出現，M1 的組建不依賴後面的列。(4) 首場賽制與所有模式相同（vision §2），不為首場單獨縮短。M1 以 match_started 與 match_completed 看首場完成率。「打完 ≥9/12」不達標時，由 product-owner 在 M1 決定全模式縮短或只縮首場，理由記入 docs/product。(5)「點開到第一球 p90 ≤30 秒、必要按鍵 1 次」只是 UX 目標，不是放行條件，也不寫進玩家可見文案。放行值由 product-owner 與 skeptic 在 M1 試玩前鎖定，鎖定前 player-flow 只寫「目標」。
  - Why: 新玩家第一分鐘不能被選單擋住，D3 已要求 10 秒內可操作，D1 讓 M1 先做單機對 AI，兩者一致。首場賽制沒有資料就改，只是把動賽制的理由變成猜測，所以先維持一致、用遙測決定。把 UX 目標和放行條件分開，是因為 D1 規定沒有埋點的指標不得放行，鎖定前寫成達標條件就是亂開支票。代價：首場對新手若超過約 8 分鐘，會拖低完成率；這要到 M1 試玩才知道。
  - Held otherwise: user-advocate 擔心首場太長，主張必要時只對首場調整賽制。本案暫不調，等 M1 資料再由 product-owner 決定。user-advocate 尚未對此表態。
- **D11 「不等了」只放在無評分的房碼局**: 對手斷線的倒數畫面，等待方的「不等了」只出現在無評分的房碼局。按下後該場作廢，不計分、不罰任何一方，architect 在 end_reason 列舉補對應值。排位賽與休閒自動配對（有隱藏評分）沒有這顆鈕，倒數結束一律依 D6 判：預算用盡仍未回來者判負，留下的一方正常計分。Esc 的「離開比賽」仍是立即判負，並在畫面寫明；直接關分頁不享有立即判負，走 1.5 秒靜默加 45 秒預算，文案不得承諾「對手離開會立刻結束」。docs/qa 補「快輸者斷線、對手按不等了」的案例：在有評分的局沒有此鈕，在房碼局按下後恰有一個終態且沒有人被罰。
  - Why: 在有評分的局裡，由等待方單方作廢等於讓快輸的人故意斷線，賭對手失去耐心就能逃掉敗績，也讓 D6 的 45 秒總預算失去約束力。出口本來就有：倒數最多 45 秒。無評分的房碼局沒有段位可保護，朋友之間不必硬等。代價：自動配對與排位裡的等待方最多多等 45 秒，不能提早脫身；排位賽中快輸的人直接關分頁，對方也要多等，M3b 觀察實際比例。
  - Held otherwise: user-advocate 原提案是等待方隨時可按、並把它當作接受 D6 的條件。product-owner、architect、skeptic 反對，user-advocate 尚未回應。這是 D6 之外的新例外，只限無評分的房碼局。
- **D12 凍結後這一分重打，伺服器停頓不扣玩家**: (1) 凍結恢復時，進行中的那一分作廢，從發球重打，比分與局數不變，畫面寫「這一分重打（對手斷線）」。player-flow.md 拿掉「球和比分停在凍結當下、不重發球」。已定案的 void_count 上限規則照用：靜默方超過每槽位上限後，該分判靜默方失分，文案「對手多次斷線，這一分判給你」。(2) 恢復須在分頁可見、收到伺服器快照並送出 resync_ack 之後，再給 3 秒倒數（暫定）。自己重連後顯示「已重新連線」，同樣 3 秒。(3) 伺服器自身事件迴圈停頓超過取樣門檻（每 100 ms 取樣、超過 200 ms，M2 校正）時：進行中的那一分作廢，但不計 void_count、不判失分、不扣 45 秒預算、不計重連次數。M0 量到實際停頓與追趕行為後，architect 可提案縮小「哪些停頓要作廢」，由 product-owner 鎖定。(4) 驗收：黃金重播注入 1.5 秒以上的輸入缺口，缺口內沒有任何一分被提交，凍結前後比分相同。soak 注入 2 秒伺服器停頓，無人被扣預算或判負。
  - Why: 靜默要 1.5 秒才凍結，這段時間模擬照跑。要讓球停在凍結當下，只能倒帶，球會瞬移，違反 D3 的球不瞬移代理指標。不倒帶，則一分會在斷線者沒動作時失去，違反 D6 不罰網路抖動的原則。作廢加上限，才不會變成悔棋鍵。伺服器停頓是伺服器的錯，D6 與 D9 都不允許轉嫁給玩家。代價：對方打得好的一球白打，文案必須說明是因為對手斷線；停頓時也會作廢一些本來不必作廢的分，M0 量測後再收窄。
  - Held otherwise: user-advocate 原提案「球和比分停在凍結當下、不重發球」不採，architect 的反對成立。user-advocate 尚未回應。
- **D13 佇列：配對通知只在局間與場間，人數拆開顯示，每個 token 只有一個狀態**: (1) 打 AI 練習局時，配對通知只在局間或場間出現（沿用 D5 的詞），不在分與分之間。橫幅 10 秒，不與發球或回球計時重疊，不回應視同略過。AI 局先結束時，卡片改放在結果畫面。M3a 略過率超過一成，就移除對局中通知。(2) 佇列畫面的人數拆成兩個真實數字：「可立即配對 A 人」與「另有 B 人在打 AI 練習」。只計伺服器端 WebSocket 協定層 ping/pong 仍在線的排隊者，斷線者逾時（暫定 10 秒）即移出。A 與 B 都是 0 時才寫「目前只有你在線上」，並把房碼與 AI 放到主位。選「對 AI」仍留在佇列，只有 Esc 才離開。M3a 量可立即配對的比例與關分頁到消失的延遲。(3) 每個 token 只有一份合併狀態（idle、queued、offered、in_room、in_match）。建房（包含佇列中選「複製邀請連結」，以及首場後按「找朋友一起玩」）或加入他人房，即離開佇列，in_room 期間不會收到 offer，離隊不保留已等時間。測試：朋友加入與 offer 抵達落在同一 tick，兩種先後順序都跑，結果恰有一個終態，同一人不會被配進兩場。
  - Why: D5 寫的是「局間或場間」，分間是下一分的發球準備，橫幅會搶走注意力，而且略過機會最多。幽靈排隊者與打到一半的 AI 局會讓單一人數誤導，傷害和假數字相同，拆成兩個數字仍是真的。房間與佇列若各有狀態來源，同一人就可能被配進兩場。代價：選「複製邀請連結」的玩家失去已等時間；畫面多一行字；小池子時看到 B 大於 0 仍可能等不到，M3a 實測後再檢討。
  - Held otherwise: user-advocate 原提案分間橫幅，不採。product-owner 與 architect 先前接受過「N 人排隊（含正在打 AI）」，skeptic 認為它誤導，本案改為拆開顯示，部分採 skeptic 的意見。user-advocate 尚未回應。
- **D14 房碼定 5 碼，防護寫成偵測加處置**: (1) 房碼長度協定常數起始值 5（字集排除 0/O/1/I/L 後 31 字），取代 4 碼起始。UI 的自動送出時機讀這個常數。(2) 錯誤嘗試限速照已議：每 token 10 次/10 分鐘，每 IP 60 次/10 分鐘，超過冷卻 10 分鐘。房主看得到加入者暱稱並可移出，被移出者不能用同一房碼再加入。(3) 升到 6 碼的觸發值事先定好：M2 出口前，skeptic 的掃描腳本（輪換 token、守在每 IP 上限內）在 D9 壓測的房間規模下，若每 IP 每小時命中房間數超過 0.01，就加到 6 碼才放行。上線後用實際資料重量一次。結果寫進 docs/qa。(4) M2 到 M3b 之間，每 IP 新建 token 上限尚未定，擋闖房的只有 5 碼、每 IP 60 次限速、房主移出。docs/ux 與 docs/engineering 一律寫成「偵測加處置」，不得寫「已防止」，IPv6 與代理可繞過 IP 上限，此為已知風險。
  - Why: 以每 IP 每小時最多約 360 次嘗試、500 間開放房估算，4 碼約每 IP·小時命中 0.2 間，5 碼約 0.006 間，差約 31 倍。換碼長度越晚改，流通中的連結與玩家習慣越難改，所以一開始就用 5 碼，比事後看 wrong_code 比例再改便宜。wrong_code 比例是落後指標，闖房已經發生才看得到。代價：玩家多打一個字元，貼連結與自動送出不受影響；token 配額因 token 免費而形同虛設，這一點不假裝。
  - Held otherwise: user-advocate 提 4 碼，architect 的起始值也是 4 碼，以 wrong_code 比例為改碼依據，本案不採。兩者尚未回應。
- **D15 輸入行為：房碼先正規化，遊戲按鍵用 event.code**: (1) 房碼欄先正規化：全形轉半形、轉大寫、去空白與連字號；貼上整段網址時只取 /r/ 後的房碼。只有字元全在字集內且長度等於協定常數時才自動送出，不用按 Enter。字集外字元（0/O/1/I/L）在本機拒絕並提示，不送出、不計入錯誤嘗試限速。其他過長輸入不自動送出，只提示。(2) 遊戲按鍵一律用 event.code，不用 event.key；輸入法組字中（isComposing）的按鍵不觸發遊戲動作。(3)「按任意鍵開始」排除修飾鍵與功能鍵。(4) 這些行為寫進 player-flow.md；docs/qa 補輸入法開啟（注音、倉頡、日文）、全形字、前後空白、貼整段網址、字集外字元的案例，每案斷言送出與否與 join_result 值。
  - Why: 目標玩家在亞洲，輸入法開啟是常態。event.key 會被輸入法吞掉，整段網址直接取前 4 碼會變成 HTTP，一次誤送就是一次 wrong_code。這會把正常玩家鎖在限速之外，也污染 wrong_code 比例。代價：輸入元件要多做一層處理與測試，本機拒絕字集外字元時玩家要多看一行提示。
  - Held otherwise: user-advocate 原提案只有轉大寫、忽略空白與連字號，尚未回應。
- **D16 只有一個 RTT 估計器，文案的門檻由設定值注入**: docs/engineering 在 M0 定義唯一的 RTT 估計器（取樣方式、窗口、是否扣首包、含抖動輸出）。自動配對門檻（D5）、房主品質燈、伺服器端依 RTT 的補償與回溯上限（D2）都讀它的輸出。玩家可見文案裡的 120 ms、60 ms 由設定值注入，不寫死在字串裡。起始值：配對門檻 120 ms 對齊 D5，品質燈 60 與 120 ms 暫定，隨 M0 校正一併更新。樣本不足時不判排除。超過 3 秒仍不足，畫面顯示「正在檢查連線」並可用 Esc 取消。v1 只依 RTT 擋配對，不另設抖動門檻，除非 M0 量到 RTT 合格者常掉包，屆時以新決定改 D5。
  - Why: 同一個 RTT 數字有三個使用者。各自量測會得到不同的數字，玩家被擋時看到的 ms 與品質燈對不上。3 個樣本的中位數在握手剛完成時容易誤排除玩家。D2 與 D5 的 120 ms 本來就要在 M0 校正，寫死在文案裡一定會跟校正後的值不一致。代價：估計器要在 M0 先交出，player-flow 的相關文案在那之前只能用佔位。
  - Held otherwise: user-advocate 原提案是 3 次中位數、2 秒內量完、文案直接寫 120 與 60，尚未回應。
- **D17 首場離開與遙測：補 match_started 與 match_progress，改 D1(d)**: (1) 首場 Esc 離開的文案寫「不計勝負、不計解鎖場數、不留任何處罰」，由 user-advocate 定稿且 ≤30 字。遙測照記：送出 match_completed，completed=false、end_reason=left_first_match，帶離開當下的局與分階段。(2) 本案修改 D1(d)：事件清單加入 match_started（完賽率的分母）與 match_progress（只在局間送出，帶 match_id、序號、局數、比分、已經過時間，不逐分送）。改後清單為 first_serve_ms、rally_len、match_started、match_progress、match_completed、rematch_clicked、join_result、desync_detected、reconnect。(3)「離開時間點」定義為最後一次 match_progress，局內離開記為「第 n 局進行中」。完賽率定義為「有 match_started、沒有 completed=true」，不依賴 sendBeacon 一定送達。所有事件帶 match_id 與序號，伺服器端去重；線上局以伺服器端 end_reason 為準，客戶端只補單機局。收集端 M1 起就要有。M1 試玩另存本機日誌與收到的遙測對照遺失率，約定值由 architect 與 skeptic 在 M1 前定，超過約定值的指標不得當放行條件。(4) 欄位定義與 join_result 擴充值（skipped、load_timeout、rtt_excluded、abandoned_queue 帶已等秒數）隨遙測 schema 版本進版控，定義寫進 docs/qa。
  - Why: D1 與 D3 規定沒有埋點的指標不得當放行條件。首場完成率與離開時間點，決定 M1 要不要縮短賽制。玩家直接關分頁時 sendBeacon 不保證送達，離開時間點只能靠最後一次進度。只在局間送出，事件量最小。代價：多兩個事件與一個 M1 就要有的收集端；局內離開只能知道是哪一局，不知道是哪一分。
  - Held otherwise: product-owner 原本傾向沿用既有事件、不新增（針對略過與放棄仍是如此），這次因離開時間點無法量到而採 skeptic 的 match_progress。無人反對。

Assumed until the owner of the project says otherwise:

- **A5** owner 是否接受遊戲收集匿名對局遙測（瀏覽器 token、對局事件、離開時間點），作為內部放行指標？
  - Assumed: 接受。遙測只存在自家伺服器，只含 token 與對局事件，不接第三方分析服務，不含姓名、信箱等個資，玩家看不到統計頁。
  - If that is wrong: 遙測要關閉或只留伺服器端必要事件（end_reason、join_result）。依 D1 沒有埋點的指標不得當放行條件，M1 的完成率與離開時間點、M3a 的略過率與放棄率都改為觀察員記錄的試玩，數字的可信度與樣本量要重估。
- **A6** v1 玩家可見文案要支援哪些語言？玩家主要在亞洲，但 brief 與 owner 都沒有指定。
  - Assumed: v1 只有繁體中文，由 user-advocate 負責。輸入法支援（注音、倉頡、日文）只涉及房碼與按鍵處理，不代表要翻譯成日文。
  - If that is wrong: 要加語言時，player-flow.md 的文案表要依訊息編號重寫，所有字串移到資源表，字數上限 ≤30 字的規則也要按各語言重新訂。排程與 M1 試玩的語言範圍要重估。

### 3. 操作方式、擊球手感與角色動作

- **D18 輸入丟失、遲到與上下行不對稱：契約寫成電平加純函數降級，測試條件補齊**: (1) 上行輸入封包帶最近若干 tick 的輸入冗餘，長度由 architect 在 M0 定，不得短於 D2 回溯上限所涵蓋的 tick 數。判定以電平狀態（移動軸、擊球鍵是否按住）為準，邊緣只作補充。(2) 缺口與遲到的降級是（輸入紀錄、tick）的純函數，兩端雜湊相同。移動軸缺口超過 architect 定的 tick 數就歸零。擊球鍵超過 D2 回溯上限才到者，依 D2 拒絕或降級。每次降級計一次「輸入降級」（欄位見本議題的遙測計數決定）。失焦或分頁隱藏的放開邊緣遺失時，角色須在 architect 定的 tick 數內停下。(3) M0 測試併入 D1(a) 黃金重播與 D1(b) 雙客戶端測試：在 N3 加隨機遺失與一次突發中斷下，三案各跑一次，斷言兩端狀態雜湊相同。三案是丟掉任一放開邊緣、方向輸入在接觸 tick 後才到、擊球鍵超過回溯上限才到。(4) docs/qa 的 N2、N3 補四項條件：抖動、隨機遺失、一次突發中斷、上下行不對稱，數值由 skeptic 定、architect 審。D2 的「跨網路誤差 ≤1 tick」在不對稱條件下重跑通過前，不視為成立。不對稱下超標時依 D2 的順序處理（先補償 Perfect 窗口，再縮 RTT 上限），不縮 Perfect 半寬，不放寬判定。線上無法偵測不對稱造成的固定偏移，docs 一律寫成事前測試擋住，不寫「已防止」。(5) 接觸 tick 只由 keydown 決定。M0 加一個參數化測試：keydown 後按住 1–30 tick、時間戳 ±1 tick 抖動下，接觸 tick 與判定分類只隨 keydown 時間戳移動（最多差 1 tick），不隨按住時長改變。
  - Why: 方向在接觸 tick（keydown 後 6 tick）才取樣，是最晚到伺服器的輸入。N3 的餘裕只剩約 3 tick，WebSocket 一次重傳就會超過回溯上限，而球軌跡已送給對手，事後修正對手看到的就是瞬移。沒有寫出遺失與遲到時的結果，就答不出兩端怎麼保持一致。電平加冗餘讓單包遺失不會變成角色一直跑。亞洲的 Wi-Fi、熱點、跨 ISP 常不對稱，Perfect 半寬只有 3 tick，偏 2 到 3 tick 就吃掉一邊，沒測不對稱就不能說 ≤1 tick。蓄力雖已拿掉，保留一個便宜的參數化測試，防止日後有人讓 keyup 影響接觸。代價：封包變大，M0 測試矩陣變大。
  - Held otherwise: 無人反對。architect 目前只承諾實測 event.timeStamp 解析度，尚未對不對稱條件表態，本案要求其納入 M0 測試。
- **D19 揮拍類型在 keydown 當下承諾；撲球硬直列為要觀察的失敗；揮拍期間可移動**: (1) 揮拍類型（一般、截擊、撲球）在 keydown tick 由 predictContact 決定並承諾。客戶端動畫、落點預覽圈與伺服器判定都呼叫它，渲染層不得自行重算。之後伺服器只驗證接觸時是否仍在觸及範圍內，不重選類型，範圍外判揮空。(2) 1.6 m、2.8 m 邊界加遲滯（寬容帶）。這兩個值與遲滯寬度進 rules_version 調參表，遲滯寬度由 architect 定。M0 在 N0–N3 重放同一腳本：無遺失無抖動時，兩端選出的類型不一致為 0。加遺失與抖動時，不一致計入「輸入降級」，閾值依遙測計數決定的做法處理。(3) 刪除「玩家不會誤撲」的保證。撲球最高判 Good、撲球硬直 48 tick、揮空硬直 36 tick，沿用 user-advocate 的起始值，改寫成要觀察的失敗。M1 本機日誌記撲球次數、撲球命中率、揮空後 36 tick 內球到達的次數。36 與 48 列入 M1 旋鈕。已入 §8.2 的狂按 bot 用來檢驗硬直陷阱。(4) 揮拍期間（keydown 起到該揮拍總長結束）可以移動，速度倍率起始值 ×0.6，進調參表。撲球期間不接受移動輸入。蓄力拿掉後，這是移動與揮拍之間唯一的取捨，取代體力條。(5) 落點預覽圈畫出 predictContact 回傳的散布範圍，不畫單點。
  - Why: 揮拍動畫須在 keydown 的 ≤2 渲染幀內開始（D3），但截擊與撲球取決於接觸時的球位置，keydown 時還沒定案。客戶端與伺服器的球位置差一點，就會選到不同動畫，而撲球鎖 48 tick 無法回滾。在 keydown 承諾類型，加上遲滯帶，才能讓 D2 的判定一致與 D3 的揮拍響應同時成立。「不會誤撲」沒有證據，新手只按一個鍵又常早按，球在 1.6 到 2.8 m 時的早按會變成不可取消、鎖 0.8 秒的撲球。這是首場最容易傷到新手的地方，寫成保證只會讓問題被放行，改成要觀察的失敗才有日誌可看。揮拍期間能不能動會影響接觸時的球員位置，必須在文件寫死。預覽圈只畫一點，新手會學到不準的方向對應。代價：撲球的類型一旦選錯無法修正，只能靠遲滯與 M0 重放把不一致壓低。
  - Held otherwise: user-advocate 原稿沒有寫類型決定點，並宣稱「玩家不會誤撲」，尚未回應。本案採 architect 與 skeptic 的要求。
- **D20 預測與判定不一致的計數：加進 match_progress 與 match_completed（改 D17(2)），閾值 M0 量測後定**: 本案修改 D17(2)：事件清單不變、不新增事件，但 match_progress 與 match_completed 增加累計計數欄位。欄位是三個互斥計數加一個降級計數：(a) 預測擊中且判定擊中但等級不同，(b) 預測擊中但判定未擊中，(c) 預測未擊中但判定擊中，(d) 輸入降級次數（含上一個決定的輸入降級與揮拍類型不一致）。分母是實際揮拍次數，緩衝被丟棄者不計。match_progress 帶累計值（仍只在局間送出），match_completed 補最終值。欄位定義由 architect 與 skeptic 定，隨遙測 schema 版本進版控（D17(4)）。閾值不預先寫：M0 在 N2、N3（含抖動、遺失、突發中斷、不對稱）量測後，由 architect 提案、product-owner 鎖定，user-advocate 的暫定 1%／3% 不採。超標處理照已議：先調 rules 表（接觸延遲、回溯上限）並升版，再依 D2 縮 RTT 範圍，不放行不達標的值。vision §8.3 的列照此寫。
  - Why: 「預測擊中、判定未擊中」是這份設計最糟的手感，現有的「按鍵到揮拍 ≤2 幀」只量起手，量不到。只放在 match_completed 有倖存者偏差：感覺最差而直接關分頁的玩家沒有 completed 事件，量到的比例會偏低，M0 與 M2 的數字會讓人誤以為安全。累計在 match_progress 就不依賴 sendBeacon 送達，與 D17(3) 的完賽率定義一致。數值沿用 D2 與 D9 的做法，量測後再鎖，不事先編造。代價：局內離開的那一局計數仍會遺失（偏差限於該局）。欄位多了，schema 與收集端要多做一點。
  - Held otherwise: product-owner 原案只在 match_completed 加欄位，因倖存者偏差不採。user-advocate 預先寫 N2 ≤1%、N3 ≤3%，不採。
- **D21 動作清單有上限，正反手自動；100 ms 重定時倍率併入原 go/no-go 條件 1**: (1) docs/ux/controls-and-game-feel.md 附一張動作清單，每個片段列「關卡、必要或可砍、接觸幀驗收」。接觸幀驗收是接觸幀對模擬接觸 tick 誤差 ≤1 tick，在套用停頓前量測。4 個角色共用同一動作集。正手與反手由球在角色哪一側自動決定，不佔鍵、不進調參表，每個正反手片段各自驗接觸 tick。(2) 砍線順序固定：split-step 最先砍；其次揮空與硬直的專屬片段改為共用；之後才動必要片段。M1 的片段總數在素材管線 go/no-go 通過後由 product-owner 鎖定，M1 組建以鎖定的清單為準。(3) vision §7 go/no-go 條件 1 本來要量的值再加一項：每個揮拍片段「原始動作從起手到接觸的時間 ÷ 6 tick」，即重定時倍率。倍率上限在第一週由 user-advocate 與 architect 提案、product-owner 鎖定，不新增 go/no-go 條件。(4) 片段超過倍率上限時依序處理：先試「球靠近時自動進入引拍準備姿勢，keydown 只觸發前揮」，這是純視覺，不進調參表，不改接觸 tick 與判定窗；仍超過就重生或改該片段；最後才考慮改接觸延遲，須改表升版、一輪一次，並重跑黃金重播與 §8.2 bot 錦標賽。D3 的「按鍵到揮拍第一幀 ≤2 渲染幀」量的是前揮第一幀，引拍姿勢不算。
  - Why: 「人物動作要正常」是 brief 的要求，素材管線 go/no-go 只驗 3 段揮拍，動作清單沒有上限，M1 工期與 40 MB 預算就沒有邊界。正反手若各做一套，片段數直接翻倍。固定 100 ms 接觸的前提是動作看起來不抽搐，而 Kimodo 的原始揮拍通常明顯長於 100 ms。與其再加一個條件，不如把倍率放進本來就要量的條件 1。先用視覺手段（引拍姿勢）解，不動模擬數字，才不會為了動畫去改已與網路判定綁定的接觸延遲。代價：引拍姿勢要另外做；若倍率仍超標，可能要動 rules 表，M1 多一次升版。
  - Held otherwise: user-advocate 原稿只有驗收數字，沒有清單，也尚未評估引拍姿勢，尚未回應。
- **D22 發球：自動發球從最高點起算，只按空白不算逾時，發球只讀水平軸**: (1) 自動發球由模擬產生，不是客戶端訊息。起算點是拋球最高點（toss_tick + 36 tick），不是拋球 tick。最高點後第 8 tick 仍無擊球輸入時，模擬代為以上旋發球，接觸落在最高點 +14 tick（Late 窗口上限），判 Late。這個 8 進調參表。(2) 與 D6 的發球計時對齊：有拋球就算有動作，逾時警告與失分只針對沒拋球的情況，拋球後的自動發球不警告、不計逾時。(3) 發球期間輸入層只讀水平軸（左／中／右落點，以及拋球前沿底線微調站位），垂直軸忽略。空白的 keydown 只觸發一次拋球，之後放不放開都不影響模擬。所以按住空白的發球最多 3 鍵（空白、一個水平方向、擊球鍵）。docs/qa 仍單獨列「空白按住加兩個方向加擊球鍵共 4 鍵」一案，在實體鍵盤上跑，被吃掉就寫為已知限制，不當放行條件。(4) serve_attempt 與 toss_tick 欄位 M0 預留，v1 規則仍是無第二發、發球不失誤。
  - Why: 「拋球後 14 tick」若從拋球起算，會在最高點（第 36 tick）之前就自動發球，顯然不是本意，只有從最高點起算才與 Late 窗口對得上。自動發球若不由模擬產生，兩端會各算各的，違反 D2。只按空白的新手已經做了動作，不該被 D6 的逾時警告處罰。發球只用水平軸，把 4 鍵情況的來源去掉大半，比叫玩家避開某些按法可靠。代價：發球沒有深淺控制，只有左中右，與已定的「發球不失誤」一致。
- **D23 v1 的方向瞄準拿掉「後＝短球」**: 瞄準取值照已議：接觸 tick 往回 3 tick 內最後一個非零方向。深度軸 v1 只剩「前＝更深」與「無方向＝中等深度」，「後」不改落點深度。左右與斜向照 user-advocate 案（左／右＝該側角落，斜向組合）。v1 沒有放小球。若 v1.1 要加，觸發必須在 keydown 當下由與移動無關的輸入確定。M1 本機日誌仍記接觸時「移動方向等於瞄準方向」的比例，只走本機日誌。§8.2 固定按「後」的 bot 改驗「按後與不按後的落點分布相同」，bot 錦標賽判讀時把方向與移動的耦合列入說明。
  - Why: 玩家後退追深球時，接觸瞬間多半還按著後，球會自動變成放小球。模擬與 AI 都分不出這是不是本意。D3 的「有瞄準 bot 勝率高於亂按 bot」可能量到的是這個耦合，不是技術。沒有人能說出 v1 少了放小球，哪一類玩家少了什麼樂趣；四種球路、左右落點與深淺兩級已經夠做出變化。代價：少一個戰術維度，深度只有兩級。「往哪邊跑就傾向打向哪邊」的耦合在左右與前仍在，那是「移動兼瞄準」這個設計本身的代價，接受。
  - Held otherwise: user-advocate 原案「後＝短球」，尚未回應。architect 要求保留規則並只記錄耦合比例，本案多拿掉了規則本身。
- **D24 鏡頭晃動不進 v1；結果畫面提示兩條**: (1) v1 沒有鏡頭晃動，不預設觸發條件，列 v1.1。Perfect 的鏡頭反應只有 FOV 推入（−2°、80 ms 推入、200 ms 回彈，皆為起始值）。Esc 選單的「減少動態效果」關掉推入。(2) 結果畫面每場一行小提示，只有兩條：第 1 場講平擊（更快但更難控），第 2 場講切削與吊球。第 3 場起不再出現。方向與落點由預設開啟的落點預覽圈在場上教，不佔結果畫面。
  - Why: 晃動原本綁在蓄力上，蓄力拿掉後沒有觸發條件。改綁「K 平擊的 Perfect」會讓鏡頭反應因球種而異，沒有人能說出它讓哪個玩家在哪個情境更好玩，卻要多一個「減少動態效果」要涵蓋的項目。D10 首場只教一個擊球鍵，結果畫面提示越少，每條越可能被讀到，方向對應已有預覽圈。代價：Perfect 回饋少一層重量感。M1 若觀察員記到「完美沒有感覺」，在 v1.1 提案，不在 M1 中途加。
  - Held otherwise: user-advocate 提出只有 K 平擊的 Perfect 才晃動（0.15 s，振幅 ≤畫面高度 0.5%），並把第 3 場提示改成方向與落點提示，仍是三條，尚未回應。
- **D25 文件範圍：關卡欄、8 項 M1 旋鈕、Esc 選單上限、試玩日誌取回**: (1) docs/ux/controls-and-game-feel.md 每條控制規則帶「關卡」欄（仿 D10）。地面擊球、發球、自動截擊與撲球屬 M1，非負責者回饋（D4）屬 M4，M1 的組建不依賴後面的列。(2) 「M1 旋鈕」只有一張表，至多 8 項，每項寫哪個觀察或指標讓它動。八項是 Perfect 窗口、Good 窗口、接觸延遲（6 tick）、揮空硬直（36）、撲球硬直（48）、揮拍期間移動倍率（×0.6）、擊球停頓、FOV 推入。前六項是模擬數字，只在輪與輪之間改表升版。後兩項是渲染層，試玩中可調並記錄每次調整。Perfect 半寬不得低於 3 tick。其餘數字都是固定起始值，不附調整區間。(3) Esc 選單上限：繼續、操作說明、兩個開關（落點預覽、減少動態效果）、離開，新增一項須換掉一項。(4) 揮空率、球種數、方向耦合比例、撲球次數只走本機日誌加觀察員，不進遙測 schema，不當放行條件。試玩組建（不是玩家版）每場結束時提供日誌匯出，由觀察員當場取走，不靠玩家自行寄回。取回程序由 skeptic 在 M1 前寫進 docs/qa。缺日誌的人該項記為「缺」，不補值，報告列出缺失人數，不因此多放一輪。
  - Why: 12 人、最多 2 輪重測，調不動三十個旋鈕。把旋鈕限定在 8 項，並區分模擬數字與渲染數字，才符合 rules_version 以輪為單位凍結的規則。36 與 48 因撲球風險列入旋鈕（skeptic 要求），揮拍期間移動倍率是本案新增的模擬數字，沒有試玩資料，所以也列入。Perfect 半寬下限來自 D2 容許的 1 tick 誤差。日誌若在無人取回時遺失，整輪調參依據就沒了，而這些指標不是放行條件，不能因此加輪。代價：旋鈕以外的數字想改，要等下一輪或下一個決定。
  - Held otherwise: user-advocate 原案每項數字都附可調範圍，尚未回應。

Assumed until the owner of the project says otherwise:

- **A7** Q4 的「兩者取平衡」是否包含雙發失誤、體力條、多種場地等真實網球規則與場地差異？
  - Assumed: 不包含。v1 只有一種場地，旋轉以四種球路表達，體力以揮拍硬直取代，沒有蓄力，發球不失誤、沒有第二發。以 Q7 的「主要是要好玩」為優先。
  - If that is wrong: 要第二發：用已預留的 serve_attempt、toss_tick 欄位，改規則表並升版，重估 5–8 分鐘的場長與 D10 的首場賽制。要體力條或多場地：在調參表加參數，重估素材量與 M1 輪次，黃金重播全部重生。
- **A8** M1 與 M2 的 12 人試玩（含至少 2 位筆電或薄膜鍵盤使用者）與觀察員由誰提供？
  - Assumed: 由 owner 或 owner 指名的人招募，主要來自亞洲（W2），使用桌機與鍵盤。每場有觀察員在場，可當場取走本機日誌。
  - If that is wrong: 招不到人或沒有觀察員時，M1 的手感調參依據只剩放行指標與遙測。揮空率、球種數、撲球次數等觀察項改為團隊內部試玩的暫定參考，不當成 12 人結論，試玩人數與輪次依 A4 重估。

### 4. 物理參數與比賽規則的數值

- **D26 球的飛行照真實常數、擊球走單一發射器；計分與判分採簡化賽制，數值於 M0 出口凍結**: (1) 取捨線：球的飛行照真實物理（ITF 球重 0.0577 kg、半徑 0.0335 m、g=9.81、二次阻力、Magnus、衝量式反彈，地面與網一律用掃掠測試），dt=1/60、半隱式 Euler。擊球不模擬球拍碰撞：接觸 tick 由 solveLaunch(接觸位置, 瞄準, 球種, 等級) 算出 (v, ω)。predictContact、伺服器判定與 AI 都呼叫同一個函數，沒有旁路。模擬內零 PRNG，失誤與偏差都是（偏差 tick、球種、位置）的純函數。(2) 算術限制：模擬套件只用 + − × ÷、Math.sqrt、abs/min/max/floor。lint 禁用 Math.sin/cos/exp/pow/atan2、**、Math.random、Date。三角與指數值由建置腳本產生成表並進版控，雜湊前 −0 正規化為 0。跨引擎不一致時改 int32 定點的規則照已議（第一週原型，M0 出口後不再換）。(3) 規則：ITF 實尺場地（全長 23.77 m、單打寬 8.23 m、網中央高 0.914 m）。v1 只啟用 singles，court_mode 欄位預留。界內＝第一次落地點球心距界線外緣 ≤ 球半徑（壓線算界內）。網與界線判定都把物理球半徑算進去，擦到網帶就是網。每 tick 固定順序為網、落地、擊球。得失分只有四條：擊球後碰網（無 let、無擦網特例）、第一次落地在對方界外、第一次落地在己方半場，三者皆擊球者失分；對方半場第二次落地前沒被擊中，擊球者得分。發球不失誤（D22）。落地前擊球一律合法。(4) 計分：先贏 4 局，每局先拿 4 分（顯示 0/15/30/40），3–3 一分決勝，由發球方從右側發。局數 3–3 時第 7 局定勝負，無搶七。每局換發球方，v1 不換邊。首局發球方由 match_seed 決定（首場例外見 bot 與先發決定）。(5) 角色移動、揮拍時序、球速表與發射器參數照 architect 提案的起始值寫入 rules 表：最高速 6.0 m/s；t0 承諾類型，t0+6 接觸；命中 t0+24、揮空 t0+36、撲球 t0+48 可再揮。M0 出口時 rules_version 一次升版並凍結。凍結後，物理常數與球速表只能由新決定修改；S_ball 另依 S_ball 決定處理。(6) spec 的數值表由 rules 表產生，CI 重新產生並比對，不手寫。每個常數逐項標「ITF 規格值」或「調校值」，並寫明對應測試在什麼情況下失敗。對外事實只有 ITF 球重、尺寸與自 2.54 m 落下回彈 1.35–1.47 m；Magnus、e_n、μ、C_L 上限都是調校值，文件不寫成整套物理都有外部依據。(7) 雙打隔離：M2 凍結時，單打黃金重播檔與雜湊進版控。M4 升 rules_version 後必須用原檔原雜湊通過，雙打值只放 doubles 分支。重生任何單打重播檔須有新決定指名。
  - Why: 球的飛行照真實，brief 要求的符合物理運動才站得住。擊球決策走街機，是因為同一個確定性函數要同時服務客戶端預測、伺服器判定與 AI，D2 的 ≤1 tick 才有成立的可能。真的模擬球拍碰撞，兩端會算出不同結果。簡化賽制讓一場落在 vision 的 5–8 分鐘，換掉的是真實網球的平分與搶七，這正是 Q4「兩者取平衡」的落點。逐項標註來源與失敗條件，是為了不讓調校值被誤當成有外部依據。單打重播進版控，M2、M3 驗過的單打手感才不會被 M4 悄悄改掉。代價：懂網球的玩家看不到平分與搶七。校準前的數字都是起始值，M0 量測後可能改。
- **D27 S_ball 進 M1 旋鈕、換掉 FOV 推入（改 D25）；M0 校準與灰盒只在 N0；場長超標由 product-owner 依 D10 決定**: (1) 修改 D25(2)：M1 旋鈕仍至多 8 項，變為 7 個模擬加 1 個渲染。模擬：Perfect 窗口、Good 窗口、接觸延遲（6 tick）、揮空硬直（36）、撲球硬直（48）、揮拍期間移動倍率（×0.6）、S_ball。渲染：擊球停頓。FOV 推入不再是旋鈕，固定為 −2°、80 ms 推入、200 ms 回彈，Esc 的「減少動態效果」照 D24 關掉它。D25 的「後兩項是渲染層、試玩中可調」改為只有擊球停頓可在試玩中調並記錄每次調整。Perfect 半寬不得低於 3 tick 等其餘規則不變。(2) S_ball 是乘所有球速上限的單一 rules 欄位，屬模擬旋鈕：只在輪與輪之間改一次，改完重跑發射器全掃描、黃金重播與 bot 錦標賽，試玩現場不熱改。g、阻力、Magnus、e_n、μ 與球速表各等級上限維持 M0 凍結，只有 S_ball 能動球速。M1 通過或第 2 輪結束時由 product-owner 鎖定，M2 沿用。(3) 容許區間：端點由 architect 提案、product-owner 鎖定。兩端都須通過發射器全掃描（Perfect、Good、Late 上旋，9 個瞄準方向，早晚各 14 tick）。rules 表產生器拒絕區間外的值。(4) M0 內 S_ball 只有兩步：先用 bot 錦標賽把每分擊球數調進 5–8 的估算帶，最多一次；再由 ≥5 人的團隊內部灰盒試打在區間內選起始值。灰盒只在 N0（本機雙客戶端、零延遲）做，沒有通過數字、不是 M0 出口條件，結論標「暫定，待 M1 新手試玩」。N2、N3 的手感由自動測試與 M2 的 12 人連線試玩負責，M0 不加人工的 N2、N3 場次。兩步之後在 M0 出口凍結，每分擊球數與場長之後只量測。(5) 場長：spec 把場長與每分擊球數寫成「M0 量測、標估算」，刪去「超出時改球速表，不改賽制」。它們不是放行條件，放行條件仍是 vision §8.1 的「打完 ≥9/12」與 Normal AI 平均每分合法擊球 ≥5。M1 起若人類試玩的場長（以 match_progress 的已經過時間與 match_completed 量）超出 vision §2 的 5–8 分鐘，由 product-owner 依 D10(4) 決定全模式縮短或只縮首場，理由記入 docs/product。S_ball 此後只因手感觀察而動，不為場長而動。
  - Why: 球速是整份手感最敏感的數字，原 8 個旋鈕裡沒有它，12 人若說太快或太慢就無旋鈕可動。換掉的是 FOV 推入，它的價值最難說清，user-advocate 自己讓出。一個旋鈕同時回答手感與場長兩個問題，兩輪試玩裡分不出是哪個在驅動。bot 沒有人類反應，量到的場長只能當估算。灰盒放在 N0，是因為延遲會與球速手感混在一起，也與 M2 連線試玩重複，還會在 M0 多出人工場次，違反 D1 不加出口條件的線。區間加產生器擋值，是因為 S_ball 一動，過網保證就失效，而現行測試不會發現。代價：M1 沒有渲染旋鈕可調 Perfect 手感，「完美沒有感覺」照 D24 留 v1.1。M0 灰盒測試者是熟手，起始值只是暫定。
  - Held otherwise: architect 原案「場長超出時改球速表，不改賽制」不採，architect 尚未回應。user-advocate 主張灰盒在 N2、N3 注入下跑，不採，user-advocate 尚未回應。
- **D28 接觸高度帶與 IK 補償寫進 spec（補 D21(1)）；動畫追不上模擬時的讓步順序**: (1) spec 為每種動作（地面正手、地面反手、截擊、發球、撲球）列出拍面接觸點的高度帶，以及允許的 IK 補償上限（暫記 N_ik，單位 cm）。N_ik 由 architect 與 user-advocate 用第一週素材 go/no-go 已產出的 3 段 Kimodo 揮拍量出，product-owner 鎖定。這不新增 go/no-go 條件（D21(3)）。發球接觸高度由拋球起點與 36 tick 算出，spec 寫出數值。(2) 觸及高度範圍＝各動作高度帶的聯集再內縮（內縮量 architect 定），範圍外的球不啟動一般揮拍。現值 0.20–2.60 m（一般、截擊）、0.15–1.60 m（撲球）與 h*=1.0 m ±0.15 m 只是起始值。N_ik 與範圍在 M0 出口前由 product-owner 鎖定，隨 rules_version 凍結。(3) 修改 D21(1)：每個片段的接觸幀驗收，除「接觸幀對模擬接觸 tick 誤差 ≤1 tick」外，加「拍面接觸高度落在該動作高度帶內、IK 補償 ≤N_ik」。M1 的片段須配合已鎖定的範圍。放不進時，先用 IK（≤N_ik），再重生或改該片段，不以改範圍代替。凍結後改範圍須新決定，並重跑黃金重播與 bot 錦標賽。(4) 動畫追不上模擬時的讓步順序（腳滑 >5 cm/步為 architect 暫定觸發值，go/no-go 或 M1 看到時啟動）：先放寬反向加速度（100 改 60 m/s²，controls 表 B 反向 ≤8 tick 改 ≤12 tick，user-advocate 同步改手感目標），再縮撲球位移與範圍，接觸延遲最後才動（D21(4) 規則）。拿掉撲球須新決定，不悄悄縮。動畫不得自帶根位移，撲球位移（keydown 後 6 tick 內等速位移，上限 1.2 m）由模擬給。
  - Why: brief 要求人物動作正常。球在 2.4 m、拍面在 1 m 卻照樣擊出，玩家會看到球在空中換位置。球位置與判定綁在網路與 D2 上，改模擬就要重跑所有網路驗收，所以模擬優先、動畫追模擬，讓步順序事先寫死，M1 才不會臨時決定。N_ik 用已有的 3 段素材量，不加工作。代價：可擊球的高度範圍比模擬能算的窄。M1 片段放不進就要重生。
- **D29 M0 bot 錦標賽名單不變；先發方優勢與零誤差測試用既有 bot 的參數點；首場 AI 先發暫定**: (1) 名單照 product-owner 已鎖定：Easy、Normal、Hard、瞄準 bot、隨機 bot、單一腳本（吊球、切削、站角落、站網前）、狂按 bot、新手 bot（只按上旋、時機偏晚、帶反應延遲 R）。每個 bot 在 spec 寫明它回答哪個旋鈕或放行問題，沒有問題的不跑，新增一個 bot 要換掉一個。(2) 先發方優勢兩組對局與 skeptic 的零誤差版本都不新增 bot：(a) 瞄準 bot 對自己、只差 first_server，每組至少 1000 場並掃描反應延遲，掃描點包含反應延遲 0 且時機與瞄準誤差皆 0 的零誤差點；(b) 發球方只打固定 Perfect 發球（3 落點 × 3 球種），為瞄準 bot 的發球設定。量測項：first_server 整場勝率、發球方每分贏率、發球直接得分占比、第 7 局保發率、一分決勝由發球方贏的比例、接球方進入觸及範圍的比例，以及零誤差點下撞上卡死偵測上限（N_stuck tick）的分數占比。(3) 失敗模式事前寫明：發球方保發、整場由首發方決定；兩個熟手只打 Perfect 上旋、一分不結束。門檻量完由 architect 提案、product-owner 鎖定。超標時修正手段只限 rules 表既有欄位（發球球速上限、深度、橫向落點、球速上限、觸及範圍），不加新規則（網前禁區、截擊懲罰、第二發、let），不私改 D22。(4) 新手 bot 對 Easy 的來回長度分佈與失分原因分佈（下網、出界、兩跳）都量，門檻量完由 architect 提案、product-owner 鎖定。Normal AI 的反應延遲、瞄準誤差、時機誤差寫成三個難度各一列的表，進 docs/engineering，數值量完由 product-owner 鎖定。(5) rules 表加 first_server 欄位：沒帶連結的首場固定 AI 先發，第 2 局輪到玩家，再來一場換人先發，其他模式照 match_seed。這不算 vision §2「各模式相同」的例外。此項在 (2) 的數字出來前標「暫定」，改法由 product-owner 決定。
  - Why: 發球不失誤、拋球頂點固定，發球方每分都能重複同一個時機。帶人類誤差的 bot 會蓋住這個問題，所以要有零誤差點與先發對照。用既有 bot 的參數點而非新 bot，M0 才不會變得更胖（D1 只有四項出口條件）。首場固定 AI 先發時，AI 在 1、3、5、7 局發球，含定勝負的第 7 局，那一局正是新手最脆弱的地方，所以先標暫定。代價：掃描與 1000 場的運算量；首場公平性要等數字。
- **D30 發射器的三項保證：Late 上旋過網、輸出連續、可達性**: (1) Late 上旋：發射器全掃描納入 Late 上旋（9 個瞄準方向，早、晚各 14 tick），過網淨空須 ≥ architect 定的下限，S_ball 容許區間兩端都要過。做不到時，晚於 Good 窗口後每 tick 仰角 −0.4° 的懲罰只套平擊與切削，上旋 Late 只降速與加散布，不降仰角。(2) 連續性測試：對全掃描的每個格點，擾動接觸位置 ±0.10 m 與接觸 tick ±1，記錄出球速度、落點與到達 tick 的最大變化，餵給 D2 的單幀修正量量測，數值 M0 量測後由 architect 提案、product-owner 鎖定。降速階梯造成的跳變，優先改成連續函數，改不掉的記入已知偏差，須 product-owner 鎖定。(3) 可達性 CI：參考接球員（反應延遲 R、單程延遲 d）自預設站位出發，對每個發球落點 × 球種 × Good 與 Late 級，以及地面球速表最快一檔，須在球到零點 Z 前進入觸及範圍。Perfect 發球可達與否只量測，不設門檻。d＝D16 唯一 RTT 估計器的配對門檻 ÷ 2，讀設定值（目前 120 ms 即 60 ms），不寫死。R 不事先編造：M0 灰盒量到實際反應後，由 architect 與 skeptic 提案、product-owner 鎖定。(4) 以上測試併入 D1(a)(b)，不新增 M0 出口條件。失敗時修正手段只限 rules 表既有欄位。
  - Why: 首場只教上旋一個鍵（D10），新手大多落在 Good 與 Late。上旋晚按就下網，等於結構性堵死首場，所以把下網風險留給平擊與切削。球軌跡已送給對手，發射器輸出在 ±1 tick 的位置差下若跳變，事後修正對手看到的就是瞬移，違反 D3 的球不瞬移。可達性測試擋下「球速表本身讓人接不到」的結構問題，這是單看判定一致性看不出來的。代價：上旋晚按不再有下網風險，風險回報的差別集中在平擊與切削。
- **D31 規則完整性測試：活性掃描、位元鏡像、方向對應**: 全部併入 D1(a)(b)，不新增 M0 出口條件。(1) 規則活性：對（來球軌跡 × 球員位置 × keydown tick）掃描，斷言每一分在 N_stuck tick 內恰有一個 point_end_reason，沒有無終態的球狀態。N_stuck 只用來偵測卡死，由 architect 定。同一掃描涵蓋 optimalTick：每個球狀態必須回傳一個 tick 或明確的「不可達」，不能是 NaN 或未定義。列名案例：壓網帶、網與落地同一 tick、壓線、第一次落地後飛出場外、切削球落地後回旋過網、球卡在網上。每 tick 事件數設上限（暫定 4，architect 定），防止彈跳事件以「剩餘時間續算」無限迴圈。(2) 位元級鏡像：同一組輸入，A 在 +y 側、B 在 −y 側，與互換位置後的結果，狀態必須逐位元互為鏡像。(3) 方向對應：兩邊鏡頭、兩個發球區（右、左）、每個發球落點與地面瞄準，按「左」的落點一律落在該玩家畫面左側。發球的內／中／外換成畫面左中右時，在兩個發球區要翻轉。
  - Why: 沒有數字證明雙方都不失誤時一分會結束，場長就沒有上界。單邊偏差（遠端球員座標沒翻、旋轉方向、發球區側別）最傷競技公平，位元鏡像能抓出來。方向對應寫反是最傷信任的 bug。三項都是測試，不加規則。代價：M0 測試矩陣變大。
- **D32 房間層級的 fatal、每次合併的跨引擎雜湊 CI、伺服器 tick 預算的百分位**: (1) NaN 與無限續算的 fatal 寫成房間層級：只結束該房，end_reason=voided_server，不罰任何一方，同行程其他房不受影響，並送遙測。客戶端放棄本地模擬，改請求完整快照重同步。測試：在 N 間房中對其中一間注入 NaN，斷言其餘房的雜湊與計分照常，該房恰有一個終態。(2) 跨引擎雜湊從第一週原型改成每次合併都跑的 CI：Node（V8）、Chromium、Firefox，矩陣加 ARM64（Node 與 Chromium）。新增的 sim 函數（solveLaunch、網、反彈、旋轉衰減）進同一份重播才算合併。Chromium 與 Firefox 的 beta 通道夜跑，失敗不擋合併、擋下一次釋出，並須新決定處理。進版控的三角與指數表是唯一真相：CI 驗進版表的雜湊，並驗生成腳本輸出與它相差 ≤1 ulp，不做逐位元重新產生比對。M0 出口前任一引擎不同，照已議改 int32 定點。(3) 伺服器 sim 預算：每房間每 tick 以 p50、p99、最大值量測，含 solveLaunch。architect 的 ≤20 µs 只是起始值，門檻 M0 量測後由 architect 提案、product-owner 鎖定（D9(4)）。D12(4) 的 soak 加一項：注入 2 秒停頓後，同一行程多間房同時追趕，並在同一 tick 各算一次 solveLaunch，量 tick 逾時比例。
  - Why: 一個行程放很多間房（D9），一間房的 NaN 若帶走整個行程，所有比賽按 D6 作廢，是單點故障。玩家的瀏覽器會自動更新，只在合併時跑一次會漏掉引擎更新造成的不一致。平均值會掩蓋尾端，過載讓兩方判定一起偏移，重點在 p99 與最大值。停頓後同步追趕是最壞情境。代價：CI 矩陣與夜跑要維護。M0 出口後若 beta 才發現不一致，已不能換定點，只能擋釋出。
- **D33 每分結束的原因由模擬輸出；偏差方向規則 v1 保留**: (1) 模擬狀態加 point_end_reason（列舉由 architect 定，含下網、出界、兩跳、未回擊等）、落地點座標與 is_deciding_point。客戶端在每分結束的 2.0 s 重置段內，用一個詞（「下網」「出界」「兩跳」）加落地印記顯示，不得自行重算。渲染球徑是獨立常數，不回饋進模擬。M1 本機日誌加「失分原因分佈」，只走本機日誌與觀察員，不進遙測 schema，不當放行條件（D25(4)）。(2) 偏差方向規則（早球偏向球所在側、晚球偏向另一側）v1 保留。不預設觸發條件：若 M1 的失分原因分佈顯示出界占大宗，由 product-owner 開新決定，把規則簡化成只改距離、不改方向。這不屬於 M1 旋鈕。
  - Why: 首場玩家連續失分卻不知道為什麼，會覺得是遊戲壞了，一個詞加落點印記就能教會。判定只在模擬裡算，客戶端重算就會出現兩端不一致的說法。偏差方向只靠「早／晚」兩個字教，有沒有教得會要看日誌，沒有資料前不先拿掉規則。代價：偏差方向在 M1 前沒有任何畫面提示，要等一輪日誌才知道要不要改。

Assumed until the owner of the project says otherwise:

- **A9** W2「玩家主要都在亞洲，同上1000」中的 1000 指什麼？（會議上沒有人能判讀）
  - Assumed: 指同時在線玩家數 1000，約 500 間 1v1 房，這是 D9 已採的讀法。伺服器每 tick 預算與 soak 以此規模量測。可達性測試的單程延遲 d 來自 D5 與 D16 的 RTT 門檻設定值，與這個 1000 無關。
  - If that is wrong: 若 1000 指累計玩家數或其他數量，D9(1)(4) 的壓測房數與每 tick 預算門檻要依新數字重算。若指延遲毫秒，D5、D16 的 120 ms 與可達性測試的 d 要重議。M0 的規則與物理數值不受影響。
- **A10** owner 是否接受簡化計分（先贏 4 局、每局 4 分、3–3 一分決勝、無搶七、不換邊），而不是正式網球的盤與平分制？
  - Assumed: 接受。「兩者取平衡」（Q4）與「主要是要好玩」（Q7）優先，場長以 vision 的 5–8 分鐘為目標，顯示仍用 0/15/30/40。
  - If that is wrong: 計分欄位與規則表要改，黃金重播全部重生。場長與 D10 的首場賽制、M1 的「打完 ≥9/12」要重估。
- **A11** M0 的灰盒試打 ≥5 人由誰提供？
  - Assumed: 由團隊成員與 owner 指名的人湊出，使用桌機與鍵盤，在 N0 條件下試打，目的只是定 S_ball 起始值。
  - If that is wrong: 湊不到 5 人時，S_ball 起始值只用 bot 校準的結果，標「暫定」，待 M1 第 1 輪人類試玩才調整。不為此新增 M0 人工場次，也不延後 M0 出口。

### 5. 連線架構與延遲預算

- **D34 伺服器權威、只傳輸入、單一回溯機制，與 M0 的六件網路工作**: 伺服器是唯一裁定者，也是已裁定輸入日誌的唯一寫入者，固定 60 Hz（D1a）。(1) 線上只傳輸入與控制紀錄，不逐 tick 傳球與球員位置，完整快照只在 D32 重同步時傳。上行是帶時間戳（客戶端模擬 tick）的輸入框，電平加 keydown 邊緣，每包帶最近 8 tick（不短於 D18 要求的回溯涵蓋數），變化即送、至少每 3 tick 一包。下行是伺服器驗證後的 canonical 輸入紀錄（含改寫或拒絕旗標）、控制紀錄、每 12 tick 一次的狀態雜湊、commit 水位（現在 − 7 tick）。協定裡沒有任何客戶端→伺服器訊息能帶擊球結果、等級或得分，schema 與 fuzz 測試各擋一次。(2) 預測、對手顯示與球軌跡修正只走同一個機制：客戶端在估計的伺服器現在跑同一份模擬，收到與本地歷史不同的紀錄就從 32 tick 環形緩衝回溯重算；不另做內插、外插、對帳三套。(3) 傳輸先用 WebSocket（二進位、TCP_NODELAY、關 permessage-deflate、單訊息 ≤256 B），藏在資料報語意的傳輸介面後（send、onmessage、close，不暴露順序與重傳）。介面附契約測試，換 WebRTC DataChannel 須原封通過。握手帶 protocol_version、rules_version 與 4 個玩家槽位，版本不符不進場。(4) 伺服器為 Node.js + TypeScript，與共用模擬同一份程式碼；一行程多房、單執行緒、一個 60 Hz 迴圈。配對器是獨立單執行緒行程，是 token 狀態（idle、queued、offered、in_room、in_match）的唯一寫入者，不在對局路徑上；遊戲行程只回報 room_ready、player_left、room_ended(end_reason)。沒有 Redis、佇列服務、K8s，除非 M0 或 M2 壓測證明缺它。(5) M0 網路工作切六件依序合併，每件自帶測試：線格式、傳輸介面與 N0–N3 注入傳輸；RTT 估計器；多房房間迴圈（單調時鐘 tick、輸入環形緩衝、時間戳驗證與降級純函數、commit 水位）；客戶端回溯執行器（跑 D18 三案）；雜湊偵測器加完整快照重同步；走協定連線的 headless bot。M0 不做配對器、資料庫、多行程。(6) 延遲預算寫成不等式，1 tick = 16.7 ms，接觸延遲 6 tick。伺服器回溯需求 λ ≈ RTT/2 + J + δ ≤ 7 tick，δ 是伺服器迴圈延遲，起始假設 1 tick，M0 在 100 房負載下量 p50、p99 取代；δ 的 p99 超過 1 tick 時依 D2 順序處理，並把單行程房數上限列為調整項。對手擊球可見遲到量 = max(0,(RTT_A+RTT_B)/2+J−100 ms)。J 指 D16 唯一估計器（伺服器量測）的 jitter 輸出，配對層級起始取兩人較大者。房碼大廳品質燈在朋友進房後讀此值，進房前只代表房主單邊並在文案寫明。D5 不另設雙方延遲差規則。上下行不對稱不影響 λ 與可見遲到量，這是推導：M0 用 up/down = 100/20 與反向各跑一次，λ 中位數須在 RTT/2 ± 1 tick，不成立依 D18 補償。(7) 伺服器迴圈延遲：水位與接受條件只用模擬 tick，牆鐘不參與；每輪先收包再推進模擬，追趕每輪 ≤4 tick。g 以 4 ms 的 heartbeat 計時器量（只留最近兩個戳，基準取倒數第二個），g_ex = min(12 tick, max(0, g−1 tick))，λ_adj = λ − g_ex。g_ex ≥1 tick 的輪次，被改寫或拒絕的輸入帶 server_lag 旗標，g_ex 寫進重播紀錄，該輪的 ping/pong 樣本丟棄。伺服器造成的 λ 膨脹只有扣除或升級為 D12(3) 作廢兩種結局，D12(3) 的 200 ms 不動。停頓注入在 timers、poll 內某房 handler、check、--expose-gc 強制的真 GC 四個位置各跑：50、100、190 ms 時誠實輸入的降級與拒絕為 0；220 ms 時該分作廢且旗標為 server_lag；另斷言每包 B ≤ 真實到達時刻，且每次注入都被伺服器觀測到（g_ex>0）。
  - Why: brief 要真的連線對打，判定只能由一方裁定。確定性模擬（D1a）讓只傳輸入成為可能，頻寬小，也不會有兩端各算各的狀態。預測、對手顯示與球軌跡修正若是三套機制，D2 的 ≤1 tick 與 D3 的球不瞬移就要驗三次。WebSocket 加傳輸介面是先用最便宜的，換路的成本在 M0 出口審查前就看得到。配對器獨立，是為了 D13 的狀態競態在單執行緒內序列化，並讓比賽中配對器掛掉不影響對局。伺服器迴圈延遲若不扣除也不作廢，玩家會因伺服器的錯被改寫時間戳，沒有任何旗標說明，D6 不允許。
- **D35 N3 的注入方式與失敗歸因處理表（修改 D2 的 N3 處理）**: (1) N2、N3 的遺失改在 TCP 層以停滯事件注入：事件發生時扣住其後所有位元組一段時間，起始 200 ms，指數退避；突發中斷 300、600、1000 ms 各一。事件率與長度分布以 PO 取得的真實樣本的最長靜默間隔為準（見決定 7）；樣本到之前標「合成、暫定」。數值在 M0 第一次 N3 跑之前登記進 docs/qa 並凍結，看到結果後不得調低或調寬；任何改動須新決定並名列 D2。(2) N3 的通過條件仍是 D2（Perfect/Good/Late 判定與 N0 差 ≤1 tick）加決定 5 鎖定的球位置單幀修正量與超標幀數。λ>7 tick 的輸入占比與凍結次數是歸因用的記錄，不是獨立門檻。(3) 修改 D2「N3 不達標時預先約定縮小 RTT 範圍」：改為依原因歸類。每個 N3 剖面跑兩個變體，其餘參數不動：(a) RTT 變體，遺失與突發設為 0；(b) 突發變體，RTT 固定低值（如 40 ms）並套用 D18 原遺失與突發參數。處理表：第 1 列，只有 (a) 失敗，視為 RTT 造成，走 D2 原順序（先補償 Perfect 窗口，再縮 RTT 上限），縮到多少依 M0 量測，100 ms 只是候選之一；第 2 列，(b) 失敗，不論 (a)，視為遺失或突發造成，縮 RTT 上限與調 N3 參數都不得作為處理，只有換傳輸，或以新決定在 D16 加遺失／抖動門檻，由 PO 在 M0 出口審查決定；第 3 列，只有組合剖面失敗，降 RTT 後轉綠且 (b) 同時為綠才算縮上限有效，否則歸第 2 列。N2 不達標仍照 D2 延後 M2。(4) 本案不預判結果。skeptic 預測只要停滯事件率不為 0，λ>7 占比就不為 0，第 2 列很可能是主線。因此 architect 在 M0 出口審查前備好兩條路的成本表，不等失敗後才估：換傳輸含信令、STUN、可能的 TURN 流量、玩家直連失敗比例（行動熱點、CGNAT）、自動退回 WebSocket 的路徑、D1「各 N 條件 ≥60 次、0 失敗」的重跑；加 D16 門檻含被擋掉的配對池比例與對亞洲覆蓋率的影響。(5) M0(b) 與 M3a 的矩陣各加一列「配對層級最壞情形」（兩端都貼著 RTT 上限，疊上 N3 的抖動與突發）。真實樣本到手後若顯示合成 N3 低估，走新決定、依本表處理，不得靜默改 N3。
  - Why: D2 原約定「N3 不達標就縮 RTT 上限」，但 TCP 隊頭阻塞造成的 λ>7 與 RTT 高低無關，RTT 40 ms 的熱點玩家一樣會中。縮上限擋不掉他們，同一組突發參數重跑仍會失敗，唯一讓它變綠的辦法就是改 N3 參數，那等於悄悄降門檻，D2 明文禁止。先依原因歸類，每一種失敗才有對得上的處理。不預判是因為沒有量測，我不編結果；但兩條路的成本若等失敗後才估，M0 出口審查會被拖住。代價：M0 的 N3 矩陣每個剖面多一個變體，工作量掛在 D1(b) 的同一套注入 harness 下，不新增出口條件。
  - Held otherwise: skeptic 預測換傳輸或加遺失門檻很可能是主線，主張事先把它當主線。本案不預判，只要求備好兩條路的成本表。architect 原案唯一寫明的落點「縮 RTT 上限到 100 ms」已讓步，改為候選之一。無人反對處理表本身。
- **D36 λ>7 tick 到 1.5 s 凍結之間：該分作廢並受 void_count 上限約束**: 選 (a)，不選 (b) stall_decided。(1) 該分進行期間（從發球到該分 point_end 越過 commit 水位為止），伺服器判定任一槽位停滯（上行靜默超過 G tick，或對伺服器 ping 的 pong 逾期，判法由 architect 定；以模擬 tick 計、已扣 g_ex），即作廢該分：從發球重打，比分與局數不變，計入該槽位的 void_count，上限與超限處理照 D12(1)（超限判停滯方失分，文案照 D12）。(2) G 由 architect 提案、PO 於 M0 量測 N3 後鎖定，須不小於 7 tick（回溯上限，否則誠實抖動就被作廢）且小於 90 tick（D12 的 1.5 s 凍結門檻）。G 以下由回溯與降級處理；G 以上到 1.5 s 作廢；1.5 s 以上凍結，照 D12。(3) 與 D12(3) 的分工：所有槽位同時靜默，或 g_ex>0，視為伺服器造成，走 D12(3)，不計 void_count、不罰任何一方；只有單一槽位靜默才計該槽位。(4) 作廢記入遙測（以 end 前的點事件旗標 stall_voided，隨遙測 schema 版本進版控，帶槽位），不新增事件。(5) 畫面：比分與 point_end_reason 只在 commit 後顯示（決定 6），所以不會先顯示得分再撤回；對手看到的文案與時機由 user-advocate 在 docs/ux 定，文案不怪玩家。(6) 檢驗（掛 D1(b) 與 D3 soak，不新增出口條件）：N3 拉球中對一方注入 300、600、1000 ms 停滯，斷言每一分恰有一個終態、作廢旗標與遙測一致、缺口內被判定的分數為 0（超限者單列），並記錄 void 占比。
  - Why: 球在拉球中、一方被 TCP 停滯卡住 300 到 1000 ms，對手打出的一分若照常提交，就是抖動送分，違反 D6 不罰網路抖動。(a) 與 D12 同一套語意（從發球重打、比分不變、有上限），玩家只需學一個「這一分重打」。void_count 上限擋住故意製造停滯來取消快輸的一分。(b) 照判只是把送分記下來，不解決公平。代價：被作廢的分裡，打得好的一方白打，M0 量到 N3 下的作廢占比後再收窄 G。排位賽中快輸的人可利用停滯取消幾分，上限即為其界線，這是已知風險，M3b 觀察。
  - Held otherwise: 無人主張 (b)。architect 尚未對此回應，G 與停滯判法由其提案。
- **D37 偵測的量測來源、jitter 上限、偽造偏差寫量到的數字、持續分歧的終態**: (1) RTT 與 jitter 只由伺服器自己發出的 ping 在伺服器時鐘上量；客戶端回報的 RTT、jitter 不進任何伺服器端規則。客戶端的時鐘 offset 與品質燈讀伺服器量到並下行送回的值，D16「只有一個估計器」維持。(2) 時間戳合理範圍改為 |λ−λ_exp| ≤ max(3 tick, min(2×jitter, J_cap))，J_cap 由 architect 定。jitter 的窗口與估法由 architect 重寫進估計器定義，不得是「16 筆取 p95＝第二大樣本」這類單一樣本可左右的估法。(3) 偽造時間戳的優勢不寫「已防止」，寫「偵測加處置」，大小只寫量到的數字：第 6 件 headless bot 加敵意模式（提前蓋章 k tick、延遲 pong、膨脹 jitter），在 N0 與 N3、含 g_ex>0 的輪次掃參數，量最大時間戳優勢（tick）與發生頻率。量到的值寫進 docs/engineering/netcode-architecture.md，由 PO 引用到 vision §10，M3b 開放前重審保護帶。這屬 D2 在 M0 已有的「提前超限被拒絕或降級」測試，不新增出口條件。(4) 改寫規則同時會懲罰誠實玩家（上行壅塞時時間戳被往後推）：M2 用 D20(d) 的輸入降級計數按 token 看分布，分「持續偏高」與「偶發」，不新增欄位，不當放行條件。(5) 持續分歧要有終態：每玩家每場重同步次數上限由 architect 定，超過以 end_reason=voided_desync 作廢，不罰任何一方，遙測帶瀏覽器與 CPU 架構，architect 在 end_reason 列舉補此值。(6) 雜湊只比對已越過 commit 水位的 tick，伺服器也只對水位處的狀態雜湊；N2、N3 注入遲到輸入，desync_detected 的假陽性為 0。測試：故意編一個每隔 N tick 差 1 ulp 的客戶端 build，在 X 秒內（X 由 architect 定）恰有一個終態，不無限重同步。(7) 每場重同步次數按瀏覽器分組，是 M2 的放行指標；閾值由 architect 提案，PO 在 M2 試玩前鎖定，鎖定前不得當放行條件（D1）。
  - Why: 客戶端若能影響 RTT 或 jitter（例如延遲 pong），就能撐寬合理範圍，在好連線上偽造的時間戳可早到 λ 碰上 7 tick 回溯上限，優勢約 6 tick，是 Perfect 半寬（3 tick）的兩倍，原先寫的「最多 3 tick」沒有依據。PO 要把數字寫進 vision §10，只能寫量到的。持續分歧若沒有終態，玩家每場都看到「重同步中」，等於遊戲壞了。雜湊若比未越過水位的 tick，遲到輸入會造成假陽性，讓偵測器失去可信度。代價：敵意模式與 1 ulp 測試要共用同一套 bot 與 harness，若不能共用，進 M2 並寫明「M2 前沒被測過」。
  - Held otherwise: 無人明確反對。architect 尚未回應量測來源與 jitter 上限；其原案的 16 筆 p95 與由客戶端影響範圍的寫法不採。
- **D38 D3 的「球不瞬移」代理指標：鎖定順序寫死，對手動畫契約進 M0，拍面距離從 M2 只記錄**: (1) 補 D2：球位置單幀修正量上限與超標幀數的鎖定順序寫死。先用一組探索 seed 做 N2、N3 重放；architect 提案上限並附推導，尺度用球徑或 1080p 下可見位移，不取觀察值的 p99；PO 鎖定並記入 docs/decisions。驗收跑用另一組 seed，鎖定後不得再改。驗收失敗走決定 2 的處理表，不改上限。(2) PO 原規則「修正量超標就把 RTT 上限改 100 ms」撤回，以處理表第 1 列取代：只有 (a) RTT 變體失敗才縮 RTT 上限，100 ms 只是候選。(3) 對手角色位置的修正量與腳滑一起量，併入同一個單幀修正量代理指標，M0 用灰盒膠囊角色量。(4) M0 只測動畫契約本身的兩個時間上的純函數：對手揮拍紀錄遲到時，動畫從已過時間快轉，速度倍率上限由 architect 定，超過則改短混合，不做姿勢瞬變；對手「維持最後輸入」的外插最多 N_ext tick，N_ext ≤ commit 視窗（7 tick），超過依放鍵減速站定。architect 交出這兩個值與 user-advocate 的各段門檻的設定值名稱。(5)「接觸 tick 所在渲染幀的拍面中心到球心距離」M0 不量（灰盒沒有拍面與揮拍動畫）、M1 單機沒有 N2／N3；從 M2 用真實片段量，只記錄，不當放行條件，數值 architect 提案、PO 鎖定。M2 本機日誌的 RTT／jitter／λ>7 占比只當對照，日誌顯示合成 N3 低估時，走新決定、依 D2 順序處理，不得靜默改 N3。
  - Why: 門檻由受測資料直接定出，判準就不會失敗：量到多少，上限就提到多少，D2 要的「不得悄悄放行」就沒有了。探索 seed 與驗收 seed 分開，上限才有推導而不只是觀察值。拍面距離在 M0 量不到（D1 M0 不用 Meshy 素材），M1 沒有網路條件，D28 已用接觸高度帶與 N_ik 驗收片段的拍面位置，網路造成的部分只剩快轉與位置修正，灰盒就能量。M0 凍結後回頭重校 N3 會讓已通過的關卡被重新判定，必須有新決定名指。代價：拍面到球心的差距到 M2 才第一次被量到；對手動作在 M0 到 M1 之間只靠純函數保證。
  - Held otherwise: user-advocate 要求拍面到球心距離併入 D3 代理指標、在 N2／N3 量，差距大時由 skeptic 重新校正 N3，本案不採，尚未回應。skeptic 對鎖定順序的異議成立，PO 撤回原規則。architect 尚未定倍率、外插 tick 數與各段門檻的設定值名稱。
- **D39 判定字依預測顯示，比分等 commit；時鐘硬跳只在重置段、lobby、loading**: (1) 判定字（完美、早、晚）、擊球音效、停頓與鏡頭都在接觸 tick 依預測播放，伺服器確認抵達時不改字（controls §7.1）。只有比分與 point_end_reason 等 commit 水位越過該 tick 後才顯示，最多延後約 117 ms，被 2.0 s 重置段吸收。結果畫面的統計只用伺服器等級。預測與判定不一致的比例由 D20 計數量，不靠改字掩蓋。(2) 客戶端時鐘修正：球在飛行中，不論誤差多大，只用 ≤2% 速率的滑動修正；硬跳只發生在每分結束的重置段、lobby、loading。飛行中若誤差大到滑動追不上（上限由 architect 定，不得超過 32 tick 緩衝），改走 D32 完整快照重同步並顯示「重同步中」，不得靜默瞬移。滑動修正次數只記本機與伺服器日誌，不進遙測 schema，不當放行條件。(3) 時鐘案例掛 D1(b)，由 skeptic 寫進 docs/qa、architect 審：飛行中階躍 ±100 ms 與 +1 s、分頁隱藏 3 s 與 60 s、休眠喚醒（時鐘跳 10 s）。斷言：飛行中的硬跳次數為 0；隱藏後回來走快照，不追趕數千 tick；舊 offset 蓋出的時間戳被改寫或拒絕並計入 D20(d)，不被照單全收。
  - Why: 判定字若等 117 ms，會落在 Perfect 停頓（60 ms）結束之後，與音效分家，玩家會感到聲音先到、字後到，也違反 D3 的音效與接觸事件同一 tick。只有比分與每分結束原因一旦顯示就不能反悔，才需要等 commit。球在飛時硬跳 4 tick（約 67 ms），球與雙方角色在眼前一次瞬移，違反 D3 的球不瞬移；亞洲 Wi-Fi 切基地台與休眠喚醒都會製造時鐘階躍。走快照而不是靜默跳，至少讓玩家知道發生了什麼。代價：飛行中時鐘誤差大時要多一次重同步畫面；結果畫面與場上判定字偶爾不同（以伺服器為準）。
  - Held otherwise: architect 原案是判定字與比分一起等 commit，並在誤差 >4 tick 時硬跳；採 user-advocate 的異議，architect 尚未回應。
- **D40 伺服器形狀、成本與區域：提前到 M0 出口審查，量法含協定負載與 N2／N3 到達分布，區域用真實玩家量測**: (1) 伺服器形狀與月成本提前到 M0 出口審查交出（D9(2) 原寫 M2 開工前），好讓 owner 的回覆不卡 M2。量法：第 6 件的 headless bot 對單一行程 100 房跑真實協定，走部署時的 TLS 與反向代理路徑，在 N2、N3 的到達分布下跑，把伺服器回溯重算的 tick 總數算進去，量整輪迴圈時間（含收發）p50、p99、max 與行程 CPU；頻寬用實測 p50、p95，不用 4 KB/s 上限。美元數字在審查時依當時報價填；以公式（實例數 × 單價 + 出口流量 × 單價）為骨架。若 harness 不能與 D1(b)／D3 soak 共用，這項進 M2 並寫明「M2 前沒被測過」，M0 出口審查的成本只用 sim 數字並標估算。(2) 100 房／行程、整輪 p99 ≤8 ms 只是起始值；每行程房數與備援數由 PO 在成本表出來時鎖定（成本與爆炸半徑的取捨）。M2 壓測加「殺一個行程」案例：只有該行程的房作廢（voided_server）、無人被罰、其他行程雜湊與計分照常；部署先停收新房，等在打的房打完。(3) 邊界測試掛 D1(a)(b)，不新增出口條件：λ=6、7、8 與水位的 off-by-one；單訊息 ≤256 B 與 4 槽位完整快照的大小是否衝突；時間戳落在 tick 邊界 ±1 ms。(4) 區域用小型真實網路量測選定，不是 M0 出口條件：東京、香港、新加坡三個候選各放一個 WS echo 端點，由 owner 依 A8 招募的亞洲玩家用自己的瀏覽器各跑 60 秒，記 RTT p50／p90、jitter p95、最長靜默間隔，覆蓋率同時記 ≤120 ms 與 ≤100 ms。雲端探針只用來排候選，不用來寫 vision §5.2。architect 的 10 城市等權不採；權重由 PO 依 A8 招募地與繁中可及性訂，理由與「不是玩家分布資料」的標註寫進 docs/product。v1 單一區域、不跨區，M2 開工前定區域（D9(3)）。此樣本同時供應決定 2 的 N3 校正。(5) 1000 同時在線的目標不縮（W2、D9）；成本超出預算假設時，PO 把數字與可縮項（每行程房數、備援數、是否換傳輸）交 owner，owner 回覆前不縮，也不以降 tick、放寬判定來換容量。
  - Why: 只量 sim 的 20 µs，量不到收發、TLS 與伺服器回溯重算，而 120 ms 的 RTT 下幾乎每個輸入包都會遲到 3 到 7 tick，要重算並重跑 solveLaunch。容量與成本以乾淨 tick 估，會低估。伺服器過載會讓兩方判定一起偏移，所以這是公平性問題，不只是成本問題。雲端機房少了最後一哩，會高估覆蓋率；等權 10 城市沒有玩家分布資料可依，也與 v1 只有繁中介面的範圍不符。成本與區域提前，是因為 D9 要求 owner 在超標時取捨，不能讓 M2 卡在等回覆。代價：M0 出口審查多一份文件與一頁小工具，要靠 owner 轉發連結；沒有樣本時 N3 維持「合成、暫定」。
  - Held otherwise: architect 原案是 M2 開工前才給美元數字、區域用 10 個取樣點等權，並以 sim 數字估容量；本案不採，architect 尚未回應。
- **D41 配對器重啟期間：registry_warming，不誤回 wrong_code，也不發新碼**: 配對器重啟後重建房碼登記表的 ≤5 秒內：(1) 加入有效房碼不得回 wrong_code，也不計入 D14 的錯誤嘗試限速；join_result 新增 registry_warming（architect 列舉值，隨遙測 schema 版本進版控），畫面顯示「稍後再試」類文案（user-advocate 寫，≤30 字）。(2) 房碼只在遊戲行程回報 room_ready 後才交給房主；registry_warming 期間不發新碼；建房通知遺失時，房主看到失敗，不拿到死碼。(3) docs/qa 補三案，由 skeptic 寫：配對器重啟的瞬間加入有效房碼，斷言不計限速、不顯示「找不到這個房間」；重啟後立刻建房 ×N 次，斷言無重複碼；建房通知遺失，斷言房主看到失敗。(4) 與配對器、房碼登記表、簽章票同批，在 M2 前做。
  - Why: 配對器每次部署都會重啟，這是正常路徑，不能用「機率很小」帶過。有效房碼被誤回 wrong_code，會把正常玩家算進 D14 的限速，也污染 wrong_code 比例。更糟的是重啟後的碰撞檢查對著空表，會發出與正在打的房重複的碼，闖房就變成系統自己造成的。代價：重啟後最多 5 秒內不能建房，要多一個 join_result 值與一條文案。

Assumed until the owner of the project says otherwise:

- **A12** owner 的伺服器月預算上限是多少？（含 M0 審查若選換 WebRTC 時多出來的 STUN／TURN 流量）
  - Assumed: 預算足以起跑 D9 的 1000 同時在線起始形狀：約 5 個遊戲行程加 1 備援、1 台配對器／API、1 個託管 Postgres，成本表由 architect 在 M0 出口審查交出。M0 與 M1 不受預算影響。成本表超出時，PO 把數字與可縮項（每行程房數、備援數、是否換傳輸）交 owner；owner 回覆前不縮 1000，也不以降 tick、放寬判定或放行不達標來換容量。
  - If that is wrong: owner 給出上限且低於成本表：由 owner 在可縮項裡選，或延後 M2／M3a；1000 目標只有 owner 能改，改了之後 D9(1)(4) 的壓測房數與每 tick 預算門檻重算。手感與連線品質不降。
- **A13** owner 能否依 A8 招募亞洲玩家，並轉發 echo 端點連結讓他們用自己的瀏覽器各量 60 秒？招募地與人數分布為何？
  - Assumed: 能。招募的人與地區沿用 A8 的設定，PO 在 docs/product 記錄實際人數與地區，並標註「不是玩家分布資料」。這批樣本供應區域選定、≤120／≤100 ms 覆蓋率與 N3 的校正依據。
  - If that is wrong: 區域只能用雲端探針排候選（會高估）暫定，覆蓋率只寫成上限，不當事實寫進 vision §5.2；N3 維持「合成、暫定」；M2 試玩的 RTT／jitter 本機日誌成為第一份真實資料，顯示低估時走新決定、依 D2 順序處理。M2 開工前仍須定區域（D9(3)），標暫定。
- **A14** owner 是否提供網域（含萬用字元憑證）與雲端帳號，供部署與 M0 出口審查的協定負載量測使用？
  - Assumed: 在 M0 出口審查前，由 owner 或其指名者提供測試用網域與雲端帳號；客戶端以萬用字元網域直連遊戲行程，配對器不在對局路徑上。
  - If that is wrong: M0 改用本機與自架機器跑協定負載，TLS 與反向代理路徑的量測標「未測」併入 M2 壓測，成本表只用 sim 與本機協定數字並標估算。M2 開工前必須有網域與帳號，否則不開 M2。

### 6. 前端技術選型、渲染與角色動畫製作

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

### 7. 測試策略與失敗情境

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

### 8. 工作清單與施工順序

- **D57 α 是最早的連線檢查點；施工順序只依依賴圖，不排日期**: (1) 施工順序只依依賴圖，不排日曆日期，也不把票數換算成工期（A4）。順序：骨架加 CI → 契約（動畫契約先交，sim 與線格式契約後交）→ G0 跨引擎原型 → sim 規則核心與線格式加傳輸介面兩條平行 → RTT 估計器、伺服器房間迴圈、客戶端灰盒與輸入三條平行 → 客戶端回溯執行器 → α。 (2) α 是 M0 內部檢查點，不是關卡，不加 D1 的出口條件。範圍：1v1 單打、兩個瀏覽器分頁連本機伺服器、只有 N0、膠囊角色與 8 向移動、一個擊球鍵（上旋、固定中路）、空白拋球加自動發球（D22）、計分、每分結束顯示一個終止詞、兩端狀態雜湊一致。不含 N1–N3、AI、選單、房碼、音效、判定字、其他球路、截擊與撲球、重連、遙測。兩台真機區網的手動試打只記錄，沒有通過數字，不當手感證據。第一個給外部玩家玩的版本仍是 M1。 (3) α 的檢查必須真的會紅：上行幀帶最近 8 tick 輸入、變化即送、靜默最多 3 tick、單訊息 ≤256 B（D34(1)），測試含連丟 7 幀仍可還原與重複 tick 冪等；伺服器對遲到輸入用具名暫代規則 LATE_REJECT_V0（低於 commit 水位 now−7 即拒絕並帶旗標），由 D18 的降級純函數取代，並在同一 PR 刪除暫代規則；α 強制一筆延遲 4 tick 的輸入，斷言回溯次數 ≥1 且雜湊仍相同；紅雙胞胎：每 30 tick 把球位置擾動最小一格，比對器必須報不一致，擾動碼不進正式 bundle；連跑 10 次只稱冒煙測試，0/10 只界定失敗率上限約 26%，不當穩定性證據。幀格式之後一改就升 protocol_version，已記錄的 N3 結果作廢重跑。 (4) 素材路線與 M0 並行，只依賴動畫契約型別，不等 sim 與線格式契約，不擋 M0，只擋 M1。第一週 go/no-go 若因 A16（Meshy 額度或 Kimodo 不可用）沒有開始，記「未測」，擋 M1、不擋 M0；no-go 走 A2。D40(4) 的 echo 端點小工具只依賴骨架，不擋任何工作，要在第一次 N3 跑之前備好。客戶端灰盒的完整操作（四球路鍵、方向瞄準、落點預覽圈、keydown 承諾類型、前揮姿勢旗標）排在窗口與承諾類型之後；≥5 人灰盒試打、D43(1) 的 handler 延遲、D44(1) 的按鍵到前揮量測都等它。 (5) M0 失控時，延後順序由 product-owner 決定並記錄理由：D40 的 TLS 與反向代理量測（標「M2 前沒被測過」）→ beta 通道夜跑 → D49 的記錄項。G0、D18 輸入降級、N2 與 N3 判定一致性、雜湊偵測與重同步不延後。M0 沒有試玩輪次，A4 的「兩輪後仍未過」不適用 M0，M0 的失敗處理只有 D2 與 D35 兩套。 (6) 清單裡每一項都要能指到它服務的出口條件或決定，指不到的不列。
  - Why: 兩個人最早連線打出一球，只需要兩端相同的模擬加一條傳輸；N1–N3、AI、判定字、房碼都不是它的前置。原本的 α 幾乎不會紅：N0 沒有遲到輸入，回溯不觸發，兩端又跑同一份模擬，雜湊本來就相等，所以補上 (3)。素材 go/no-go 決定 M1 要不要走 A2，越晚知道改得越貴，所以不讓它等 sim 與網路契約。延後順序裡被保護的四項本來就是 D1(a)(b) 的本體，延後等於放寬出口。本題是工程決定，沒有要 owner 回答的事；owner 側的依賴各有預設，不擋任何 M0 工程。代價：α 證明兩端模擬一致，證明不了好玩；α 之前畫面上沒有好玩的東西（D1 已接受）。M0 期間 product-owner 不把進度報成「可玩」，gate 報告照 D56 分「機器打得完」與「新手打得完」兩行。人力只有 1 人時順序不變，α 較晚到。
- **D58 改 D34(5)：六件網路工作是依賴順序，不是單一時間線**: 本案修改 D34(5)：「依序合併」改為依賴順序，每件仍自帶測試、單獨合併，不新增 M0 出口條件。對照：(1) 線格式、傳輸介面與 N0 傳輸；N1–N3 注入傳輸屬同一件，但排在 α 之後，因為它只依賴線格式與傳輸介面，不依賴房間迴圈，也不擋 α。(2) RTT 估計器。(3) 多房房間迴圈；D34(7) 的伺服器迴圈延遲 g、g_ex 與四位置停頓注入同屬這一件的驗收，排在第 4 件之後。(4) 客戶端回溯執行器。(5) 雜湊偵測器加完整快照重同步。(6) 走協定的 headless bot 與敵意模式。D34(5) 其他字面不變，包括「M0 不做配對器、資料庫、多行程」。
  - Why: 照字面讀，N1–N3 傳輸要等房間迴圈與回溯執行器之後才做，只會延後第一次連線，沒有任何測試上的好處。work-list.md 不是決定紀錄，文件與已定決定的字面不一致，之後 gate 會當成矛盾，所以要由新決定改寫。product-owner 與 skeptic 都要求記成名列 D34(5) 的新決定。
- **D59 G0 擴大：ARM64 與後續運算類型進跨引擎原型，CI 要先證明存在**: (1) G0（D26(2) 與 D32(2) 的跨引擎原型）比對 Node、Chromium、Firefox，並含 ARM64（Node 與 Chromium），不留到 sim 規則核心的黃金重播才驗。(2) 原型除了一顆球的飛行、掃掠落地、衝量反彈，還涵蓋後續會用到的運算類型：sqrt 正規化、外積、16 次二分搭配查表、自旋衰減、−0 正規化。(3) 骨架的完成要證明 CI 存在，且 Chromium、Firefox、ARM64 的 runner 各真的跑過一個案例。(4) 任一引擎的雜湊不是逐位元相同，就改 int32 定點，改到過為止，之後不再換。G0 通過前，sim 規則核心不開工；不碰 sim 算術的工作（骨架、契約、傳輸、素材路線）照做。沒有 ARM64 runner 時，G0 記「未測」，不算通過，sim 算術不開。
  - Why: G0 是整份清單最大的單點風險：sim 每一行算術都取決於它。若 ARM64 的差異到規則核心的黃金重播才出現，已寫好的算術票全部要改，沉沒成本比 G0 想擋的大。只驗一顆球的飛行，驗不到後面才加進來的運算，所以把運算類型列進範圍。代價：沒有 ARM64 runner 時 sim 工作會停住，產品負責人不得以放行代替；原型範圍也比原案大。
  - Held otherwise: architect 原案：原型只比對三個引擎、只含一顆球的飛行，ARM64 到規則核心的黃金重播才驗；不採。architect 尚未回應。
- **D60 黃金重播的重生要事前宣告、事後驗證，撤回「唯一預期的重生」**: (1) 撤回「黃金重播 #1 只在發射器正式版那一次重生」的說法。哪些變更會重生，不事先猜；Magnus、μ、自旋衰減、窗口與 Z 判定的變更實際跑完後，才有名單。(2) 每個會動 sim 的變更都要宣告「重生」或「不重生」。宣告「不重生」的變更若改變任一黃金雜湊，CI 紅。宣告「重生」的變更須附第一個分歧 tick 與原因，新檔在 Node、Chromium、Firefox、ARM64 的雜湊相同。(3) M0 出口的 rules_version 一次升版與凍結（D26(5)）是已預告的重生，同樣要宣告。(4) 與 D26(7) 的分界：M2 凍結前，重生走本規則；M2 凍結後，單打重播檔的重生仍須新決定指名，本規則不能代替。
  - Why: 架構師的名單與事實不符：加入 Magnus、μ、自旋衰減與窗口判定，#1 裡的發球與回擊軌跡或等級都會變。名單若與事實不符，團隊遇到紅燈只剩兩條路：悄悄重生，或把雜湊差異說明當成批准。重生是把紅變綠最便宜的辦法，正是 D2 禁止的悄悄放行。代價：每次重生多一份說明與四個環境的比對。
  - Held otherwise: architect 原案：黃金重播 #1 只在發射器正式版那一次重生，是唯一預期的重生；不採。architect 尚未回應。
- **D61 一個紅綠只回答一個問題；可達性等 R 鎖定，D36 作廢驗收等變體與 G**: (1) N 路線的判定一致性結果分開記，各有獨立的紅綠與完成指令，並標它對應的處理：N2 判定一致性（失敗依 D2 延後 M2）、D18 三案、N3 RTT 變體（D35 第 1 列）、N3 突發變體（第 2 列）、組合最壞剖面與 100/20 不對稱（第 3 列與 D18(4)）。其中一個失敗不得被另一個通過蓋住，也不得擋住與它無關的下游。(2) 發射器的完成只含正式版、過網全掃描（含 Late 上旋）與連續性（D30(1)(2)）。可達性（D30(3)）另立，依賴「R 鎖定」；R 鎖定前狀態是「未測」，不是綠，也不用暫編的 R；R 鎖定後在 S_ball 容許區間的兩端各跑一次。R 來自 N0 灰盒（D27(4)），所以灰盒的人工試打不依賴可達性。(3) D36 的作廢驗收依賴 N3 的 RTT 與突發兩個變體結果，以及 G 的鎖定。D34(7) 的 g_ex、server_lag 與四位置停頓注入不等 N3 變體，也不等 D36。(4) 一個變更若帶多個獨立結論，照 (1) 拆開；票怎麼切由 work-list.md 排版。
  - Why: D35 的處理表看的是哪個變體失敗：只有 RTT 變體失敗要縮 RTT 上限，突發變體失敗只能換傳輸或加 D16 門檻。一個紅綠看不出該走哪一列，這張票紅了，還會把與 N3 無關的子項一起擋住。可達性若綠在暫編的 R 上，D30(3) 禁止這樣做，而且會蓋住「球速表讓人接不到」的結構問題，之後沒人會回頭重看。作廢驗收若不等兩個變體，就沒有東西可以判斷作廢占比對不對。代價：結果的個數變多，每個都要有自己的完成指令。
  - Held otherwise: architect 原案把可達性放進發射器正式版，並把判定一致性的多個子項合成一個結果；不採，architect 尚未回應。product-owner 認為 D36 之前的 g_ex 與停頓注入不必等 N3 變體，skeptic 指出作廢驗收本身須等，本案採兩人共同成立的範圍。
- **D62 量不到就是「未測」；決定類工作以紀錄為證據；鎖定在量測完成時記錄**: (1) 工作項與 gate 列的狀態只有三種：完成（附量測值）、未測（外部依賴沒到，不算完成，擋它所屬的關卡）、決定待定。需要基準機、網域與雲端帳號、真實樣本的工作拆成 harness（可綠燈合併）與量測（沒有輸入就停在未測）。不得以印 OK 的假指令或跳過標記合併。外部依賴沒到時的預設照 A11、A13、A14、A15、A16 不變；CI runner 加進外部依賴（見假設）。 (2) 完成取決於人下決定的工作（灰盒校準、成本表、M0 出口審查、素材 go/no-go、各項鎖定）不用完成指令：完成＝docs/decisions.md 有名列對應決定的紀錄，或文件已合併。紀錄寫明決定者與輸入，並引用輸入產物的雜湊。 (3) 各鎖定值在其量測完成時就記入 docs/decisions.md，不留到出口審查一次處理；D2 的時鐘方案例外，仍照 D2 在 M0 出口審查決定。「量測前鎖定」的項目（D21(3) 的重定時倍率上限、D44(2) 的 N、D38(1) 的驗收 seed 跑）：量測輸出帶 lock_id，鎖定紀錄的 commit 必須是量測產物 commit 的祖先，否則 L0 紅。 (4) work-list.md 的票表由 L0 腳本檢查：欄位齊全、依賴只指向更早的票且無環、引用的 D 編號存在。單人串行路徑由依賴圖導出，不手寫，必含契約與 RTT 估計器。
  - Why: D1 規定沒量到的指標不得放行。把「未測」當成合法狀態並擋關卡，比寫一個假指令或悄悄免除誠實，也讓 product-owner 的決定在清單裡留得下紀錄與輸入。鎖定必須先於會看到結果的驗收，否則門檻會被看到的結果牽著走（D38、D44 同一動機）。不等出口審查才鎖，是因為鎖定值決定後續工作能不能開始。手寫的單人路徑漏了兩個依賴，所以改由圖導出。代價：決定類工作的完成要靠人寫紀錄，不是機器判定；L0 多一條檢查。
  - Held otherwise: architect 原案：每張票都要有 CI 上跑到綠的完成指令；不採，決定類工作改以紀錄為完成證據。architect 尚未回應。
- **D63 N3 剖面先登記並釘雜湊；α 上的首跑只當下界記錄，只能提前成本表、不能延後**: (1) docs/qa 由 skeptic 寫、architect 審一份 N0–N3 剖面登記表：抖動、停滯事件（200 ms 起、指數退避）、突發中斷 300／600／1000 ms、100/20 與反向不對稱、配對層級最壞剖面。剖面檔雜湊釘在 docs/qa，所有 N 跑都讀它，雜湊不符就紅，在第一次 N3 跑之前登記並凍結（D35(1)）。修注入器的 bug 可以，改參數不行，要改須新決定並名列 D2。 (2) α 合併後，以 N1–N3 注入傳輸跑一次 α，這就是 D35(1) 的「第一次 N3 跑」。只記錄 λ 分布、λ>7 占比與凍結次數，沒有通過數字，不是 gate 列，不加出口條件。輸出必須同時印分母（輸入數）與實際碰到的停滯事件數；0 寫成「0/n，失敗率 ≤3/n」。日誌標「暫定：α 輸入稀疏、不含真實擊球時機、缺 D18 降級函數與 D36 緩解時的上界」。 (3) 用法：這個結果只能用來提早備 D35(4) 的兩條路成本表，不能用來延後或省略。成本表仍須在 M0 出口審查前備好。product-owner 決定現在做還是等判定一致性結果，並記入 decisions；結果為 0 時，不得據此宣稱 N3 沒問題。
  - Why: α 只打 3 分，一次 200 ms 停滯很可能一次都沒碰到進行中的輸入，所以「0 占比」會被讀成 N3 沒問題，這就是要印分母與碰到次數的原因。參數若在看到結果後才登記，D2 與 D35 禁止的悄悄調鬆就沒有東西擋。成本表本來就是出口審查前要交的，所以首跑只改變順序，不改變是否要做；不讓 0 的結果延後它，是因為 skeptic 預測停滯事件率不為 0 時第 2 列很可能是主線，備好成本表才不會讓出口審查被拖住。代價：若首跑結果為 0 又真的不需要，成本表會提早做一次。
  - Held otherwise: product-owner 原安排：結果出來後由 product-owner 決定成本表現在做還是等判定一致性；本案限定為只能提前、不能延後。skeptic 主張這個數字不得用來決定成本表；本案只採其「0 不得當作沒問題」的部分，因為成本表本來就要在出口審查前備好。
- **D64 擋關卡的測試要附紅雙胞胎，沒有它不算完成**: 凡作為 D1 出口證據或 D49 擋關卡列的測試，都要附一個注入缺陷的雙胞胎，注入後必須變紅，CI 每次兩者都跑。例：遠端座標不翻，鏡像測試必紅；固定 2 tick 的上下行偏移，判定一致性必紅；實際停滯事件數 =0（注入悄悄關掉），N3 不能綠；客戶端 build 每隔 N tick 差 1 ulp，α 與雜湊偵測必紅。缺陷碼只在測試與 CI 旗標下存在，不進發布包，CI 掃描發布產物（與 D54 的 canary 同一做法）。一般單元測試不要求。沒有紅雙胞胎的擋關卡測試不計入完成。
  - Why: 只會綠的測試沒有證據力。α、N3 注入、判定一致性都是「斷言沒有 X」的測試：注入壞了或比對器壞了，它們照樣綠。範圍限於擋關卡的測試，是為了不讓每個單元測試都多一份維護。代價：每個擋關卡測試多一個雙胞胎要維護，缺陷碼要靠旗標與掃描管住。
  - Held otherwise: skeptic 要求每張測試票都附紅雙胞胎；本案只要求擋關卡的測試，一般單元測試不要求。architect 尚未回應。

Assumed until the owner of the project says otherwise:

- **A22** 這個專案的程式庫託管與 CI 帳號，能否開出含 Chromium、Firefox 與 ARM64（Node 與 Chromium）的 runner，並承擔其用量費用？
  - Assumed: 能。團隊在骨架完成前取得這樣的 CI，每次合併都跑跨引擎雜湊與 α。目前沒有任何票或外部依賴交付 CI，這個假設把它列為 owner 側的資源，預設是取得得到。
  - If that is wrong: 沒有 CI 時所有綠燈都沒有地方跑，先補建 CI。沒有 ARM64 runner 時，G0 記「未測」，sim 算術不開；不碰 sim 算術的工作與素材路線照做。若 owner 無法提供，只有 product-owner 能以新決定名列 D32，把 ARM64 改到 M0 出口前再驗並承擔 int32 改動的沉沒成本，不得悄悄略過。

## Documents

- `docs/product/vision-and-scope.md` (product-owner)
- `docs/ux/player-flow.md` (user-advocate)
- `docs/ux/controls-and-game-feel.md` (user-advocate)
- `docs/engineering/physics-and-rules-spec.md` (architect)
- `docs/engineering/netcode-architecture.md` (architect)
- `docs/engineering/matchmaker-and-room-codes.md` (architect): **not written**, this topic does not end in it
- `docs/engineering/client-architecture.md` (architect)
- `docs/qa/test-strategy.md` (skeptic)
- `docs/qa/failure-scenarios.md` (skeptic)
- `docs/engineering/work-list.md` (architect)

### By the project's rules

Each role was given the rules that hold for the files it writes: `.claude/rules/agents.md`, `.claude/rules/architecture.md`, `.claude/rules/audit-checklist.md`, `.claude/rules/coding-style.md`, `.claude/rules/design-before-implementation.md`, `.claude/rules/docs-source-of-truth.md`, `.claude/rules/new-system-owner-boundary.md`, `.claude/rules/readiness-update-policy.md`, `.claude/rules/security.md`, `.claude/rules/testing.md`. What it wrote in this meeting was read against them by a reader who takes no side, and the owner put right what was found, once.

- product-owner: 3 point(s) found and put right
  - Found: `docs/product/vision-and-scope.md` against `.claude/rules/docs-source-of-truth.md`: §11「審查紀錄」被定為「關卡審查、go/no-go、放行或縮範圍的決定，每筆記日期、事項、決定與理由」，§7 也兩次寫「理由記入 §11」。規則說「決定的經過、理由與不同意見記在 `docs/decisions.md`。文件寫的是結論」，也說文件「不列決定的清單」。這份產品文件因此成了決定與理由的紀錄處。
    - To put right: 刪掉 §11 的「審查紀錄」一段，並把 §7 的兩處「理由記入 §11」改掉。文件只留決定之後的結論，並在讀者會問為什麼的地方點名決定編號（`D2`）。go/no-go 與放行的決定與理由要記在 `docs/decisions.md`。product-owner 不寫那個檔，只能請規劃議會寫入，這在文件內補不起來。
  - Found: `docs/product/vision-and-scope.md` against `.claude/rules/docs-source-of-truth.md`: §2 寫「都由 owner 定案納入第一版」，§1 寫「owner 的要求是好玩、品質到位」。這是在記誰在會上定了什麼，而且沒有點名決定編號。規則說文件「不是開會的經過」，依據是某個決定時要「在讀者會問為什麼的地方點名它（`D4`）」，也「不重抄理由」。§2 的「這放棄了雙打組隊排位，換來第一版的配對池不被切成四份」同樣是把理由抄進文件。
    - To put right: 把 §2 與 §1 改寫成範圍的結論，刪掉「由 owner 定案」「owner 的要求」這類歸屬。排位只做 1v1 這一條若有對應決定，就點名它的編號，並刪掉重抄的取捨理由。
  - Found: `docs/product/vision-and-scope.md` against `.claude/rules/docs-source-of-truth.md`: 規則寫「契約…SoT 是定義契約的**程式碼本身**，位置寫在契約擁有者的 architecture.md…文件只描述契約，不另立真相」。文件卻把契約的定義放在工程文件：§2「協定、模擬 API 與動畫契約在 docs/engineering 定義」、M0 放行條件 (c)「三份介面在 docs/engineering 版本化」、§12 表把協定、模擬 API、動畫契約列為「定義處」在 docs/engineering。
    - To put right: 改成契約的真相是產生契約的程式碼，位置寫在 `docs/engineering/architecture.md`，docs/engineering 的文件只描述它。M0 (c) 的放行條件改為「契約程式碼已版本化，位置已記入 architecture.md，固定 4 個玩家槽位」。§2 與 §12 的措辭也一併改。
- user-advocate: nothing at odds with the rules
- user-advocate: 3 point(s) found and put right
  - Found: `docs/ux/controls-and-game-feel.md` against `.claude/rules/docs-source-of-truth.md`: §16 第 6 條寫明 player-flow.md 的 T03–T05 占位符與 E1 結果畫面（K04、K05）還沒跟上本文件，並說「該文件下次改版時補上」，等於刻意留下舊說法。規則禁止：「決策或路線變了，卻只改一份文件，留下其他文件的舊說法。變更要在同一次作業內走完：定義處 → 連結它的文件 → 索引 `docs/README.md`」。player-flow.md 在 docs/ux/ 內，是同一個 owner 寫的檔，沒有理由延後。檔頭 Last Verified 又宣稱已對照過 player-flow.md 的現況文字。
    - To put right: 在同一次作業內改 docs/ux/player-flow.md：T03–T05 依 §9 展開占位符，E1 加入 K04、K05。然後刪掉 §16 第 6 條，並確認 docs/README.md 的索引指向正確。
  - Found: `docs/ux/controls-and-game-feel.md` against `.claude/rules/docs-source-of-truth.md`: §16 第 7 條承認 vision §2 的操作列仍寫「三種擊球、吊球與按住蓄力」，與本文件（無蓄力、四種球路、按鍵配置在 docs/ux）衝突，只寫「由 product-owner 修改；修改前按鍵配置以本文件為準」。這等於讓舊說法留在另一份文件裡，違反「變更要在同一次作業內走完」與「同一現況在兩份文件各自維護」的禁止。vision-and-scope.md 不是 user-advocate 寫的檔，這份文件自己改不了這一點。
    - To put right: user-advocate 無法修正 docs/product/vision-and-scope.md。在這次規劃的交接中請 product-owner 於同一次作業內改 vision §2，把操作列改成只指向 docs/ux/controls-and-game-feel.md，不再複寫按鍵與蓄力。本文件的 §16 第 7 條在 vision 改完後刪除，不留「以本文件為準」的臨時說法。
  - Found: `docs/ux/controls-and-game-feel.md` against `.claude/rules/architecture.md`: §7.1 與表 B 在渲染層另列一組「客戶端回饋窗口」（Perfect ±2、Good ±7），註明「表 A 的窗口改了就跟著改」。這是判定門檻的第二份手動同步的數字，放在 rules 調參表之外；§12 又說渲染層數字試玩中可單獨調整。規則要求「判定、結算、數值公式寫成不碰外部的純函式」、「規則只有一份」、「一份資料只有一個真相來源」，兩組門檻可能各自漂移。
    - To put right: 不要把客戶端回饋窗口當成獨立數字。改成寫「由 predictContact 以判定窗口各縮 D2 容許的 1 tick 算出」，從表 B 移除 ±2 和 ±7，並刪除「表 A 的窗口改了就跟著改」。
- architect: 2 point(s) found; **1 still stand(s)** after the owner's turn
  - Found: `docs/engineering/physics-and-rules-spec.md` against `.claude/rules/docs-source-of-truth.md`: §14 開頭寫「M0 前不預先編造，量測後由指定角色提案、product-owner 鎖定，鎖定結果記入 docs/product」。表內的值是工程數值：球位置單幀修正量上限、伺服器 sim 預算門檻、S_ball 區間端點、N_ik 與觸及高度範圍、三個難度的反應延遲與誤差。規則寫 `docs/` 產品層「不得用於 工程現況（工程文件放 `docs/engineering/`）」。本文件別處又說這些值的真相是 rules 表，本文件的表由它產生（§1），難度參數表「進本文件」（§13.3），範圍「隨 rules_version 凍結」（§12、§14 末列）。同一個值有兩個去處，違反「同一現況在兩份文件各自維護」與「兩份文件需要同一資訊：一份定義、另一份連結，不複製」。
    - To put right: 改 §14 的那句：鎖定的值寫進 rules 表（本文件的數值表由它產生），決定本身記在 docs/decisions.md，docs/product 最多連結到本文件，不另抄數值。docs/product 與 docs/decisions.md 不是 architect 寫的檔，本文件改不到它們。所以只在本文件寫「product-owner 鎖定，結果以 rules 表為準」，不指定由別的產品文件承載數值；產品層那端是否已有複寫，要由它的 owner 處理。
  - Found: `docs/engineering/physics-and-rules-spec.md` against `.claude/rules/docs-source-of-truth.md`: 規則要求文件「照決定寫出現況，在讀者會問為什麼的地方點名編號（`D4`），不重抄理由」。§9.3 第 1、2 項各有一行「原因：」，把決定背後的理由寫進文件：「首場只教上旋一個鍵，新手多落在 Good 與 Late，上旋晚按不能結構性下網（D10）」、「球軌跡已送給對手，事後修正對手看到的就是瞬移（D3）」。§2 的「真的模擬球拍碰撞，兩端會算出不同結果（D26）」同樣把理由抄了一份。理由應該只留在 docs/decisions.md。
    - To put right: 刪掉這些「原因：」句子與 §2 的理由子句，只留結論和編號，例如「Late 上旋必須過網（D10）」「過網後不得事後修正球位置（D3）」。讀者要看理由時去 docs/decisions.md。
  - **Still stands**: `docs/engineering/physics-and-rules-spec.md` against `.claude/rules/docs-source-of-truth.md`: §9.3 第 1、2 項的「原因：」句和 §2 原本的「真的模擬球拍碰撞，兩端會算出不同結果」都已刪除，但 §2 仍留一句理由：「客戶端預測、伺服器判定與 AI 共用一個確定性函數，D2 的 ≤1 tick 才有成立的可能（D26）」。「才有成立的可能」說的是為什麼要共用同一個函數，這是決定背後的理由，仍寫在文件裡。規則要求「照決定寫出現況，在讀者會問為什麼的地方點名編號（`D4`），不重抄理由」。
    - To put right: 刪掉 §2 這句的理由子句「D2 的 ≤1 tick 才有成立的可能」。前一句已寫明 predictContact、伺服器判定與 AI 呼叫同一個函數、沒有旁路，只需在那句後面點名 D26。想知道理由的讀者去 docs/decisions.md 查。
- architect: 5 point(s) found and put right
  - Found: `docs/engineering/netcode-architecture.md` against `.claude/rules/docs-source-of-truth.md`: 路由規則 5 寫「決定的經過、理由與不同意見記在 `docs/decisions.md`」。§12.1 說判定時鐘方案「決定者是 product-owner，在 M0 出口審查決定，理由記入 docs/product」，把決定的理由放到產品層文件。同一份文件的 §6 卻說鎖定值「記入 docs/decisions」，兩處的記錄位置不一致。
    - To put right: §12.1 改成：product-owner 的決定與理由記入 docs/decisions.md（以新決定名列 D2）。docs/product 只放決定後的結論，本文件只寫結論並點名決定編號。
  - Found: `docs/engineering/netcode-architecture.md` against `.claude/rules/docs-source-of-truth.md`: §1 的表把「網路條件 N0–N3 與注入參數、遙測事件與欄位、測試案例」的定義處指到 docs/qa，§12.2 也說注入參數要「登記進 docs/qa 並凍結」。但本文件自己寫了注入數值與案例：§12.2 的「起始 200 ms，指數退避；突發中斷 300、600、1000 ms」、§8.1 的 300／600／1000 ms 停滯、§4.3 的 50／100／190／220 ms、§3.4 的時鐘案例。規則說「兩份文件需要同一資訊：一份定義、另一份連結，不複製」。docs/qa 的規則也說「協定、時序與數值由工程文件定義，這裡只引用」。同一批數值因此有兩個定義處。
    - To put right: 每個注入參數與案例只留一個定義處。時序與數值寫在本文件，§1 的表和 §12.2 改成 docs/qa 引用本文件。「登記進 docs/qa」改成「在本文件鎖定，docs/qa 引用」。
  - Found: `docs/engineering/netcode-architecture.md` against `.claude/rules/docs-source-of-truth.md`: §1 的表說「玩家看到的畫面與文案（四段連線顯示、凍結與重打、品質燈）」定義在 player-flow。本文件仍把產品層的畫面內容抄進來：§3.2 的「畫面顯示「正在檢查連線」並可用 Esc 取消」、§6 列出四段顯示的名稱、§10.3 的「稍後再試」類文案、§9 的「重同步中」。禁止第 1 條是「把 `docs/`（產品層）的內容……抄進工程文件」。
    - To put right: 畫面名稱、文案與 Esc 行為改成只連到 player-flow 的對應節。本文件只留工程側的觸發條件與對應的設定值（`ui_lag_lambda`、`ui_down_silence`、§9 的快照流程）。
  - Found: `docs/engineering/netcode-architecture.md` against `.claude/rules/docs-source-of-truth.md`: §1 的表說 tick 長度 T 定義在 physics-and-rules-spec §3，本文件只引用。但 §10.1 的圖寫「一個 60 Hz 迴圈」，§14 寫 `hash_ticks` 12 tick「5 Hz」，並把 `rewind_max` 7 tick 對到 120 ms。這是把別份文件定義的值複製進來。規則是「一份定義、另一份連結，不複製」。T 一改，這幾處就和定義處不一致。
    - To put right: 刪掉「60 Hz」「5 Hz」這類換算，改寫「每 tick 一個迴圈」「每 `hash_ticks` tick 一次」並連到 physics-and-rules-spec §3。ms 對照若需要，也只引用該處。
  - Found: `docs/engineering/netcode-architecture.md` against `.claude/rules/security.md`: 規則說「token 的格式、效期、輪替與撤銷的做法，寫在伺服器端的 architecture.md」。§10.2 在本文件定義了簽章票：HMAC-SHA256、含 token id／room id／槽位／protocol_version、`ticket_ttl_s` 到期。輪替與撤銷（金鑰輪替、票是否一次性、重放）完全沒寫。身分 token 的做法也沒有指向 architecture.md 的連結。
    - To put right: 把票的格式、效期、金鑰輪替與撤銷寫進 docs/engineering/architecture.md 的認證段。§10.2 只連到該處，並補上票的重放與撤銷處理。
- architect: 4 point(s) found and put right
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/design-before-implementation.md`: 規則要求 architecture document「Must answer: … idempotency or retry model」，Mandatory topics 也列了「retry or idempotency model」。這份文件的 §1 範圍寫了「載入、重試、故障路徑（§9、§12）」，但 §9 沒有任何重試規則，§12 只有「可重試」三個字：沒有重試次數、間隔、是否冪等、重試時使用者看到什麼。客戶端寫入路徑（keydown → `transport.send`）重送或斷線重連時的冪等做法也沒寫。§1 的「別處定義」表沒有任何一列把冪等或重試指到 netcode-architecture.md，讀者無從得知它定義在哪。
    - To put right: 新增一小節，寫出客戶端的重試與冪等模型：載入失敗的重試次數與間隔、重試是否可重複執行、輸入送出重複或斷線重連時由誰去重。若這些已由 netcode-architecture.md 定義，就在 §1 的表加一列指到它，不複製內容。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/design-before-implementation.md`: 規則要求 architecture document 回答「operational impact」，並要求 test and readiness plan 說明「whether readiness docs must change」。這份文件有多處帶運維與部署影響的內容，卻沒有一處說明它對部署設定與 readiness 文件的影響：遙測「收集端 M1 起就要有」（§13）、content hash 資源設 immutable（§9）、wasm 解碼器隨建置產物發佈（§3）、原始素材進 Git LFS（§9）。收集端不可用時客戶端如何降級也沒寫。§1 只說部署在 architecture.md，沒有說這份設計要它或部署設定改什麼。§14 的測試表也沒有分類 readiness 影響。
    - To put right: 新增「運維與 readiness 影響」一節：列出新增的部署依賴與設定（收集端、靜態資源快取標頭、LFS），寫明收集端失敗時客戶端的降級行為，並指出 architecture.md 的環境變數表與部署設定、readiness 文件要同步改哪些項目。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/docs-source-of-truth.md`: 規則寫「兩份文件需要同一資訊：一份定義、另一份連結，**不複製**」，並禁止「同一現況在兩份文件各自維護」。§1 的表把「窗口、延遲、硬直…擊球停頓」的數值定義處指到 controls，但 §10 寫了「30 fps 下停頓的 ±15 ms 步階小於一個幀」，§4 又寫了「門檻值（120 ms、60 ms）」。這些數字在本文件重述一份，controls 調參表一改，本文件就過時。
    - To put right: 刪掉 §10、§4 裡複寫的數值，改用調參表的設定名稱並連到 controls §12、§7.3。§10 要比較停頓步階與幀長時，寫「停頓步階（controls §7.3）小於一個渲染幀」，不抄毫秒數。
  - Found: `docs/engineering/client-architecture.md` against `.claude/rules/docs-source-of-truth.md`: 規則的擁有權表寫 `docs/engineering/architecture.md` 是 root 工程的「唯一權威」，管「分層、鐵律、環境變數、新增模組的做法」；其他工程文件「不得用於 另立一份定案」。本文件 §4「套件與分層」自己定義了涵蓋 sim、protocol、net、client、server、bots 的六個套件、各套件可依賴誰，以及 CI 以 lint 與 dependency-cruiser 擋依賴的鐵律。§1 的「別處定義」表沒有把分層指到 architecture.md，檔頭也沒有連到它。於是分層在這份專題文件裡另立了一份定案。
    - To put right: 把整個 repo 的套件分層與依賴鐵律的定義放進 architecture.md；本文件 §4 只留客戶端內部的模組責任與 view 的讀寫規則，並在 §1 的表與檔頭連到 architecture.md。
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
- architect: 1 point(s) found and put right
  - Found: `docs/engineering/work-list.md` against `.claude/rules/docs-source-of-truth.md`: WL-82 的完成欄寫「PO 決定 D2 的判定時鐘方案、N2 與 N3 不達標的處理、RTT 上限設定值、是否搬 Worker，理由記入 docs/product」。路由規則 5 寫的是「決定的經過、理由與不同意見記在 `docs/decisions.md`。文件寫的是結論」。本文件 §2 對「決定」型票的證據要求是 docs/decisions.md 有紀錄，WL-17、WL-23 也寫「理由記入 decisions」，只有 WL-82 把理由送到產品層的 docs/product。
    - To put right: WL-82 的完成欄改成「理由記入 docs/decisions.md」。docs/product 只留結論，在讀者會問為什麼的地方點名決定編號，不重抄理由。

## Milestones

Laid out by architect. Only the first is ticketed; the others are planned when it is reached.

- **m1 打開瀏覽器按一個鍵，就能用鍵盤對 AI 打完一場單打（可玩預覽），模擬、物理、計分與輸入都是真的** (ticketed): owner 要今天就有可玩版本（W4、D67）。這也是第一個讓人看得到 brief 核心的成果：鍵盤輸入經確定性模擬，打出符合物理的球與計分，畫在 three.js 上。預覽和伺服器用同一份 sim 與 RoomLoop（D48(4)），下一個里程碑只要接上傳輸就是連線對打。線上、配對、排位、雙打、真角色與音效都不在這一關；角色用灰盒膠囊。
  - [ ] 本機啟動客戶端並開啟頁面，畫面顯示「按任意鍵開始」；按修飾鍵或功能鍵不會開賽，按其他任一鍵就進球場對 AI Easy，由 AI 先發球
  - [ ] 用鍵盤（WASD 或方向鍵移動、J 或 Z 擊球、空白鍵拋球）發球與回球，可打完整場，結束時畫面顯示最終比分與勝負
  - [ ] 網址帶 ?ai=normal 時，對手是 AI Normal，同樣可以打完整場
  - [ ] 擊球時按住「左」，球落在對方場地、自己畫面的左側；按住「前」時，落點比不按方向更深
  - [ ] 每分結束時顯示一個終止詞與落地印記，比分依 0/15/30/40 與局數推進；瀏覽器語言含中文時顯示繁體中文，不含中文時顯示英文，網址參數 ?lang 可以覆蓋
  - [ ] 雙方各有一條體力小條，持續快跑時下降，每分的重置段結束後回升
  - [ ] 把一場本機對局的輸入紀錄拿去離線重播，最終狀態雜湊與每分終止原因的序列都和當場相同
  - [ ] CI 在 Node x64、Node ARM64、Chromium x64、Chromium ARM64、Firefox 上跑同一份黃金重播，雜湊逐位元相同；缺任何一個環境時，該列顯示「未測」而不是綠燈
- **m2 兩個瀏覽器分頁連伺服器對打（α），連線灰盒在 N0–N3 下判定一致，M0 出口通過**: 預覽只證明了單機。這一關先用 α 證明同一份 sim 與 RoomLoop 接上傳輸後，兩端結果一致；再用 N1–N3 實測，定案判定時鐘、介面與規則數值，並凍結 rules_version，讓後面的關卡不會被推翻。
  - [ ] 兩個分頁連本機伺服器，各自用鍵盤打出至少一分；兩頁顯示同一個終止詞與比分，伺服器與兩端每 12 tick 的狀態雜湊全程一致
  - [ ] 強制一筆延遲 4 tick 的輸入：回溯至少一次，兩端雜湊仍相同；這筆輸入跨過一分的結束 tick 時，已顯示的終止詞與比分之後不再改變
  - [ ] 紅雙胞胎：每 30 tick 擾動一端的球位置，雜湊比對器必須報不一致；擾動碼不在發布包內
  - [ ] 同一份 canonical 輸入紀錄在本機迴路與雙客戶端路徑上跑出相同的雜湊與事件串
  - [ ] 雙客戶端加延遲注入傳輸層，在 N0–N3 下 Perfect、Good、Late 判定與 N0 相差 ≤1 tick；N3 的 RTT 變體、突發變體與組合剖面各自記錄紅綠
  - [ ] 模擬 API、線上協定（帶協定版本號）、動畫契約三份介面已在 docs/engineering 版本化，固定 4 個玩家槽位；遙測事件定義完成
  - [ ] 第二發與雙發失誤、體力、court_surface 在 rules_version 凍結前已進 sim；雙發失誤路徑通過活性掃描，位元鏡像與狀態雜湊都涵蓋體力與 court_surface
  - [ ] M0 出口審查完成：product-owner 決定判定時鐘方案；S_ball 起始值由 bot 錦標賽選定，反應延遲 R 以設計值鎖定；各鎖定值與 rules_version 凍結都記入 docs/decisions.md
- **m3 單機對 AI：真角色與動作上場，三種場地中通過測試者開放，12 人試玩的單機項目過關（M1）**: M1 在共用 sim 與三份介面契約合併後就可開工（D67(4)），但放行仍排在 M0 出口之後。素材由 agent 操作 Meshy 與 Kimodo，經腳本管線產出；第一週的 go/no-go 決定走這條路還是改走 A2。
  - [ ] 新玩家按一個鍵就進球場對 AI Easy，操作提示依移動、擊球、發球分三段；Easy、Normal、Hard 三個難度都能在單機打完，並有結果畫面
  - [ ] 4 個角色與共用動作集走真實載入路徑成功，asset-lint 全過，人工步驟為 0；首次載入壓縮後 ≤40 MB，50 Mbps 下 10 秒內可操作
  - [ ] 在基準機（團隊現用的筆電，強制內顯、插電、平衡模式、螢幕設為 60 Hz）上以 Chrome 1080p 跑 3 場 bot 對 bot，合併後 rAF 間隔 p95 ≤20 ms
  - [ ] 紅土與草地各自通過發射器全掃描、活性、位元鏡像、可達性，並有自己的黃金重播，才能選用；沒通過的場地不出現
  - [ ] 繁中與英文訊息資源表的 T 編號一致，L0 的四項字串檢查對兩種語言各通過一次
  - [ ] 12 人試玩：起手來回 ≥10/12、打完 ≥9/12、自發開第二場 ≥8/12，AI Normal 平均每分合法擊球 ≥5；沒有試玩者時寫「未測」，該模式不開放
  - [ ] headless bot 錦標賽：Hard 勝 Normal、Normal 勝 Easy 的勝率各 >65%，單一腳本策略對 Normal 的勝率 ≤60%（暫定值，M0 後校正）
- **m4 朋友用房碼或邀請連結連線打 1v1，真實連線試玩的手感沒有變調（M2）**: 玩家最後玩的是連線版。這一關把房碼、重連、凍結與重打放進真實網路，確認單機調好的手感加上網路後沒有變調。M2 開工前 owner 須提供網域（含萬用字元憑證）與雲端帳號，否則不開工（D69(3)）。第一份真實 RTT 由這一關的內測從伺服器端量到。
  - [ ] 1v1 房碼從建房到雙方進場在 30 秒內完成，每種 N 條件各 ≥60 次、0 失敗
  - [ ] 另做一輪 12 人的真實連線 1v1 試玩，指標與重測規則同 M1；沒有試玩者時寫「未測」，該模式不開放
  - [ ] bot 對 bot 在 1000 同時在線的規模下通過房間壓測，走部署時的 TLS 與反向代理路徑，採用月成本最低、且全部放行值都通過的伺服器形狀；包含 tick 逾時比例與負載下判定一致性不劣化
  - [ ] 斷線、凍結、這一分重打、單一終態與不罰規則的案例在 N2、N3 下全綠
  - [ ] M2 連線組建在基準機上再量一次，rAF 間隔 p95 ≤20 ms
- **m5 陌生人可以自動配對，排位賽放在功能開關後（M3a 與 M3b）**: 房碼局穩定之後才開放陌生人入口。配對與排位的依賴不同，各自合併、各自驗收，M3a 先於 M3b。
  - [ ] 1v1 休閒自動配對從按下到雙方進場在 30 秒內完成，每種 N 條件各 ≥60 次、0 失敗；配對器在 1000 同時在線下通過壓測
  - [ ] 伺服器造成的作廢（voided_server 加 voided_desync）在 bot soak 加內測局累計 ≥300 場中為 0 筆；達到之前不開放任何陌生人入口
  - [ ] 內測期間注入一筆 voided_server，排程讀數 agent 在日報附上 match_id，並關閉所有陌生人入口的 flag；它沒有開啟 flag 的權限
  - [ ] 改暱稱時若命中詞表（含全形、半形、符號與常見諧音，中英文各有案例），變更被拒絕，原暱稱保留
  - [ ] 進入排位前，畫面明講「清除瀏覽器資料或換裝置會失去段位」，玩家確認後才進佇列
  - [ ] 排位賽的開放條件成立才開放：7 天內等待時間中位數 ≤45 秒、P90 ≤120 秒、放寬分差的對局占比 ≤20%；未開放時顯示「排位賽尚未開放」
  - [ ] 從儲存的紀錄取一場重放，雜湊與當時一致
- **m6 雙打：2v2 房碼與自動配對，球權規則生效（M4）**: 雙打的規則欄位從 M0 起就預留，到這一關才實作。球權規則與 AI 補位走同一份模擬。進度失控時，最先延後的是雙打自動配對。
  - [ ] 2v2 房碼從建房到四人進場在 30 秒內完成，每種 N 條件各 ≥60 次、0 失敗
  - [ ] headless 測試中每一球恰有一位負責球員；同隊兩位真人同時按擊球鍵時，該球最多只產生一次擊球
  - [ ] rules_version 升版後，單打黃金重播檔用原檔與原雜湊通過
  - [ ] 每間 4 人、1000 同時在線的雙打壓測通過；試玩日誌記錄非負責者的按鍵次數，供判讀球權造成的挫折

## Work list

The tickets of the first milestone, proposed by architect, in `docs/plans/20261208-three-js/tickets.yaml`.

| Key | Ticket | Repo | Risk | After |
|---|---|---|---|---|
| t1 | [chore] pnpm 工作區、分層 lint 與 x64 CI 骨架 | root | high | - |
| t2 | [chore] 跨引擎雜湊比對 harness 與五環境 ci job | root | high | t1 |
| t3 | [feat] g0 跨引擎確定性原型：算術限制、查表、狀態雜湊與球飛行 | root | high | t2 |
| t4 | [feat] sim：球的飛行、場地與場地材質欄位、掃掠判定與每分終止原因 | root | medium | t3 |
| t5 | [feat] sim：4 個玩家槽位、八向移動與體力、揮拍時序、等級與單一發射器 solvelaunch | root | medium | t4 |
| t13 | [feat] sim：地面球的理想 tick 與時機等級、方向瞄準、九方向上旋發射器 | root | medium | t5 |
| t6 | [feat] sim：發球、第二發與雙發失誤、自動發球、簡化計分、體力恢復與整場流程 | root | medium | t13 |
| t7 | [feat] sim：黃金重播的格式、載入器、逐 tick 雜湊與重生守門 | root | medium | t6 |
| t9 | [feat] roomloop 與 sim 的 32 tick 回溯歷史：注入時鐘、時間戳驗證、canonical 紀錄、水位雜湊 | root | high | t7 |
| t10 | [feat] 客戶端灰盒：three.js 場景、膠囊角色、鍵盤輸入與蓋章、計分板、體力條、每分終止詞與兩種語言 | root | medium | t6, t7 |
| t14 | [feat] ai easy 與 normal：只產生輸入、與玩家共用 predictcontact 與 optimaltick，headless 打完整場 | root | high | t9 |
| t15 | [feat] 單機對 ai 可玩預覽：本機迴路虛擬時鐘、按任意鍵開賽、easy 與 normal | root | high | t10, t14 |

The table's objections to the first draft:
- product-owner on t2: t2 的 risk 標 medium，但 D59 明寫 G0 是整份清單最大的單點風險，sim 每一行算術都取決於它。票內還含條件式改寫：任一引擎雜湊不同就改 int32 定點並重跑到一致。一旦觸發，t3、t4、t5 已寫的算術全部要重寫，沉沒成本最大。沒有 ARM64 runner 時 sim 算術也不能開工。這些都不是 medium 該有的風險等級。 Wants: t2 的 risk 改為 high。
- product-owner on t3: t3 與 t4 的 Paths 都列了 tools/cross-engine/cases，但 acceptance 只有「同一輸入重放兩次雜湊相同」與「兩次呼叫位元相同」，都是同一環境內的檢查，沒有任何一條要求新增的掃掠落地、衝量反彈、solveLaunch 在五個環境逐位元一致。D32(2) 要求新增的 sim 函式進同一份重播才算合併。D59 的理由是 ARM64 差異越晚發現，已寫的算術票沉沒成本越大。照現在的寫法，這些函式要到 t5 的黃金重播才第一次跨引擎驗證，那時 t3、t4 已經合併。 Wants: t3 與 t4 的 acceptance 各加一條：該票新增函式的 cross-engine case 在 Node x64、Node ARM64、Chromium x64、Chromium ARM64、Firefox 的雜湊逐位元相同。缺任一環境記「未測」，不算通過。
- product-owner on t5: t5 一張票塞了四件獨立的事：發球與自動發球、簡化計分與整場流程、黃金重播檔格式與載入、重生守門（D60 的第一個分歧 tick 與原因）。規則出錯與重播基礎設施出錯是兩種不同的紅燈，違反 D61「一個紅綠只回答一個問題」。t9、t11、t12 要用的只是重播載入與逐 tick 雜湊，卻要等整張 t5 合併才能開工。這張票太大，無法單獨合併。 Wants: t5 拆成兩張。一張是發球、自動發球、計分與整場流程（規則）。另一張是黃金重播檔格式、載入與逐 tick 雜湊輸出、重生守門與跨引擎 case，依賴規則那張。t9、t11、t12 改依賴重播那張。
- product-owner on t10: m1 的達成條件要求兩個分頁顯示同一個終止詞與同一比分，t12 也斷言兩頁比分相同。但 t10 只畫每分結束的終止詞，沒有任何一張票把比分畫到畫面上。另一方面，t10 又塞了 α 用不到的「開發用本機單人模式」，那是第二條直接驅動 sim 的路徑，也與 D48(4) 讓單機走 RoomLoop 迴路的做法並存。這讓 t10 比 α 需要的更大。 Wants: t10 加上從 SimView 讀取、顯示比分的範圍與 acceptance。刪掉本機單人模式，改用 t5 的重播載入把黃金重播餵給 view 來驗證畫面與雜湊，不另建驅動 sim 的路徑。
- user-advocate on t10: m1 的達成條件和 t12 的驗收都要求兩個分頁「顯示同一比分」，但沒有任何一張票把比分畫到畫面上。t10 只畫每分結束的終止詞，沒有計分板（0/15/30/40 與局數）。另外 t11 讓客戶端依預測先跑模擬。D39(1) 已定：比分與 point_end_reason 要等 commit 水位越過該 tick 才顯示。α 強制一筆 4 tick 遲到的輸入時，玩家可能先看到「出界」，回溯後又被改掉。這是遊戲對玩家說謊，D36(5) 和 D51 也要求不先顯示再撤回。t11 的 paths 也沒有 view 目錄，改不了顯示時機。 Wants: t10 加一個只讀 SimView 的計分板，範圍限於 α 已有的計分。t11 加規則並把 packages/client/src/view/**/* 納入 paths：線上時，終止詞與比分只在 commit 水位越過該分結束 tick 後才顯示。t11 或 t12 的驗收加一條：強制 4 tick 遲到的輸入跨過一分的結束 tick 時，兩頁已顯示過的終止詞與比分之後不會改變。t12 改從 DOM 讀比分來斷言。
- user-advocate on t1: t1 太大，而且把兩種性質不同的工作綁在一起。一種是 pnpm 工作區、分層 lint、單元測試和型別檢查。另一種是五個環境的跨引擎 CI，驗收要求 ARM64 與 Firefox runner 真的跑過案例，這取決於 owner 側的 A22。t6、t7 以及後面整條連線鏈都 after t1。ARM64 runner 一旦沒到，傳輸、線格式、RTT 估計器全被擋住。D59(4) 與 D62(1) 都寫明：不碰 sim 算術的工作（骨架、契約、傳輸）照做，外部依賴沒到就拆成 harness（可合併）與量測（停在未測）。目前的切法違反這兩條。 Wants: 把 t1 拆成兩張。第一張是工作區加分層 lint 加 x64 的 lint、型別檢查與單元測試 CI，t6、t7 只依賴它。第二張是 tools/cross-engine 與五環境雜湊比對 job，驗收照現有六條，t2 依賴它。ARM64 runner 沒到時，第二張停在「未測」，只擋 sim 算術的票（t2 起），不擋 t6、t7。
- user-advocate on t4: 輸入軸的座標意義沒有寫在任何一張票裡。t4 只說「移動兩軸」，t10 只說鏡頭在本機玩家底線後。α 的兩個玩家在場地兩端，若軸是場地座標，遠端玩家按左會往畫面右跑。D31(3) 說方向寫反是最傷信任的 bug，但那組測試排在後面的 M0。軸的意義卻是線格式與 sim 的契約，一改就升 protocol_version、已記錄的 N3 結果作廢（D57(3)），不能等到 α 之後再補。另外 t4 的驗收「起步到全速、煞停與反向的 tick 數滿足 rules 表所記的手感目標」查不出來：這些目標在 controls 表 B（例如反向 ≤8 tick），不在 rules 表，沒有具體數字就沒人能判定過或不過。 Wants: t4 明寫輸入軸以玩家自己的鏡頭為準（左＝該玩家畫面左側），由 sim 對兩個槽位一致處理，並在 t6 的線格式欄位定義中固定。驗收加一條：槽位 0 與槽位 1 各送「左」，角色各自往自己畫面的左側移動，在 sim 與 t10 的畫面都成立。t4 的手感驗收改為直接引用 controls 表 B 的起步、煞停、反向 tick 數。
- user-advocate on t2: 風險等級設得太低。D59 明寫 G0 是「整份清單最大的單點風險：sim 每一行算術都取決於它」，任一引擎不同就要整體改成 int32 定點。t2 卻標 medium，比 t12 的 high 還低。同樣，t8（唯一的回溯機制）與 t9（唯一裁定者與時間戳驗證）寫錯時，所有 N 條件的驗收都會跟著錯，也標 medium。 Wants: t2 的 risk 改為 high。t8、t9 也改為 high，或各在票內寫明為何維持 medium。
- skeptic on t1: t1 把「六個套件骨架、lint、dependency-cruiser」和「Node／Chromium／Firefox 加 ARM64 共五個環境的跨引擎雜湊 CI」綁成一張票。後者要有 owner 提供的 ARM64 runner（A22）才算完成。runner 沒到時，驗收第 4 條「五個環境各自實際執行並輸出雜湊」不可能成立，t1 無法合併。t6、t7 都 after t1，會被這個外部依賴一起擋住，這違反 D59(4)「骨架、契約、傳輸照做」。它也違反 D62(1)：harness 可以綠燈合併，需要外部資源的量測沒有輸入就停在「未測」。t1 同時含兩個獨立結論，對單張 PR 也偏大。 Wants: 拆成兩張。t1a：工作區、tsconfig、lint、dependency-cruiser、單環境 CI，t6、t7 只依賴它。t1b：cross-engine harness 與五環境 job。比對規則用假結果驗證後可合併為綠；runner 上的實跑記為量測，缺 runner 時狀態是「未測」。t2 依賴 t1b 的量測。
- skeptic on t5: t5 驗收要求自動發球「接觸在最高點 +14 tick 且判 Late」，但 t4 把等級寫死為 Good，solveLaunch 只做上旋 Good。Perfect／Good／Late 依接觸 tick 分級的邏輯，以及 Late 上旋出球要過網並落進發球區（D30(1)），沒有任何票實作。t5 的 Paths 也不含 packages/sim/src/launch、predict。這條驗收在票面範圍內做不到：不是被迫改 t4 的檔案，就是用硬編碼的標籤應付。人類發球與自動發球的等級也會不一致（前者 Good，後者 Late）。 Wants: 在 t4 加等級參數（至少 Good 與 Late），以及由接觸 tick 對理想 tick 算等級的純函數，驗收含「Late 上旋在發球位置過網且落在發球區內」。或在 t5 明列 launch、predict 路徑並補上同一條驗收。兩種做法都要讓 t4、t5 對等級的說法一致。
- skeptic on t5: t5 太大，無法單獨合併。它同時包含拋球與發球、自動發球、計分與局數、重置段、整場流程、重播檔格式與載入器、黃金重播與重生程序，驗收有七條各自獨立的結論。黃金重播還需要一份能打完整場（至少 16 分、含來回）的腳本化輸入，但沒有任何票說明這份輸入怎麼產生。t8、t9、t10 全部 after t5，任何一條紅燈都會擋住下游。 Wants: 拆成三張：(a) 發球與自動發球；(b) 計分與整場流程；(c) 重播格式、載入器、黃金重播與重生程序，並寫明整場輸入的產生方式（例如固定規則的測試用輸入產生器）。後續票的 after 改指向實際需要的子票。
- skeptic on t2: D59 明說 G0 是整份清單最大的單點風險，因為 sim 每一行算術都取決於它。t2 還內含「任一引擎雜湊不同就改 int32 定點」的改寫，一旦觸發，t3–t5 的算術都要重做。t2 的風險卻標 medium。t9 也有類似問題：它是伺服器唯一裁定者與 canonical 紀錄的唯一寫入者，RoomLoop 的 Clock／LagPolicy 介面之後還要被單機迴路與多房重用（D48(4)），介面做錯，後面全部跟著改，風險同樣標 medium。 Wants: t2 的 risk 改為 high。t9 的 risk 也改為 high。

Not taken in, and why:
- t1
- t2
- t3
- t7

Left for a later plan:
- 檢舉鈕與封鎖處置：v1.1 再做，屆時須指名處理者，並以新決定加入（D73(4)）
- 鏡頭晃動（D24）與放小球（D23）
- 遊戲內語言開關，以及簡體中文、日文、韓文（D66）
- Safari 支援（W17）
- 第二個伺服器區域與跨區對戰（D9(3)）
- 帳號系統與找回碼（D73(1)）
- 客戶端崩潰事件，以及真實玩家的客戶端崩潰率（D52(3)）
- 內測的「剛才不對勁」鍵（D52(5)）

## Where it comes from

What each decision that stands and each ticket names as its sources: a line of the brief (B), what the owner answered before the meeting (Q) or said while it went on (W), a decision (D), an assumption (A), a document. Each was checked to be there. Whether they carry what rests on them was read once, by a reader who takes no side.

| | Rests on | To look at before approving |
|---|---|---|
| D1 里程碑改為 M0–M4，先做連線灰盒，各關卡各自驗收 | B1, Q2, Q3, Q5 |  |
| D2 擊球判定時鐘與傳輸層：預設方案加 M0 實測驗收，N3 不達標縮網路範圍 | B1 |  |
| D3 「商業品質」門檻改為有測試條件的形式，並加入可數的「爽感」項目 | B1, Q7 |  |
| D4 雙打球權：模擬對每一球唯一指定一位負責球員 | Q2 |  |
| D5 自動配對：RTT 絕對上限、隱藏評分、等待時的通知與選項 | Q3 |  |
| D6 斷線、AFK 與懲罰：總預算制，伺服器故障與開賽前失敗不罰 | B1, Q2 |  |
| D10 新玩家一鍵進球場對 AI Easy，首場賽制不單獨改 | Q1, Q2, D1, D3, docs/product/vision-and-scope.md |  |
| D11 「不等了」只放在無評分的房碼局 | D6, D5, Q2, Q3 |  |
| D12 凍結後這一分重打，伺服器停頓不扣玩家 | D6, D2, D3, D9 |  |
| D13 佇列：配對通知只在局間與場間，人數拆開顯示，每個 token 只有一個狀態 | D5, D6, D9, Q3 |  |
| D14 房碼定 5 碼，防護寫成偵測加處置 | Q3, D6, D7, D9 | **names what it cannot rest on: D7 was replaced by D73** |
| D15 輸入行為：房碼先正規化，遊戲按鍵用 event.code | Q1, W2, Q3 |  |
| D16 只有一個 RTT 估計器，文案的門檻由設定值注入 | D2, D5 |  |
| D17 首場離開與遙測：補 match_started 與 match_progress，改 D1(d) | D1, D3 |  |
| D18 輸入丟失、遲到與上下行不對稱：契約寫成電平加純函數降級，測試條件補齊 | B1, D1, D2, D16 |  |
| D19 揮拍類型在 keydown 當下承諾；撲球硬直列為要觀察的失敗；揮拍期間可移動 | B1, D2, D3 |  |
| D20 預測與判定不一致的計數：加進 match_progress 與 match_completed（改 D17(2)），閾值 M0 量測後定 | D17, D2, D3 |  |
| D21 動作清單有上限，正反手自動；100 ms 重定時倍率併入原 go/no-go 條件 1 | B1, Q5, D1, D3 |  |
| D22 發球：自動發球從最高點起算，只按空白不算逾時，發球只讀水平軸 | D6, D3 |  |
| D23 v1 的方向瞄準拿掉「後＝短球」 | D3 |  |
| D24 鏡頭晃動不進 v1；結果畫面提示兩條 | D3, D10 |  |
| D25 文件範圍：關卡欄、8 項 M1 旋鈕、Esc 選單上限、試玩日誌取回 | D1, D3, D10, D17 |  |
| D26 球的飛行照真實常數、擊球走單一發射器；計分與判分採簡化賽制，數值於 M0 出口凍結 | B1, Q4, A7, D1, D2, D22 |  |
| D27 S_ball 進 M1 旋鈕、換掉 FOV 推入（改 D25）；M0 校準與灰盒只在 N0；場長超標由 product-owner 依 D10 決定 | D25, D10, D3, Q4, docs/product/vision-and-scope.md |  |
| D28 接觸高度帶與 IK 補償寫進 spec（補 D21(1)）；動畫追不上模擬時的讓步順序 | B1, D1, D19, D21 |  |
| D29 M0 bot 錦標賽名單不變；先發方優勢與零誤差測試用既有 bot 的參數點；首場 AI 先發暫定 | D3, D1, D22, D10, Q4 |  |
| D30 發射器的三項保證：Late 上旋過網、輸出連續、可達性 | D10, D2, D3, D5, D16, D1 |  |
| D31 規則完整性測試：活性掃描、位元鏡像、方向對應 | B1, D1 |  |
| D32 房間層級的 fatal、每次合併的跨引擎雜湊 CI、伺服器 tick 預算的百分位 | D1, D6, D9, D12, W2 |  |
| D33 每分結束的原因由模擬輸出；偏差方向規則 v1 保留 | B1, D10, D25 |  |
| D34 伺服器權威、只傳輸入、單一回溯機制，與 M0 的六件網路工作 | B1, D1, D2, D5, D9, D16, D18, D32 |  |
| D35 N3 的注入方式與失敗歸因處理表（修改 D2 的 N3 處理） | D1, D2, D3, D12, D18 |  |
| D36 λ>7 tick 到 1.5 s 凍結之間：該分作廢並受 void_count 上限約束 | D2, D3, D6, D12 |  |
| D37 偵測的量測來源、jitter 上限、偽造偏差寫量到的數字、持續分歧的終態 | D1, D2, D3, D16, D18, D20, D32 |  |
| D38 D3 的「球不瞬移」代理指標：鎖定順序寫死，對手動畫契約進 M0，拍面距離從 M2 只記錄 | D1, D2, D3, D28 |  |
| D39 判定字依預測顯示，比分等 commit；時鐘硬跳只在重置段、lobby、loading | D3, D20, D32, docs/ux/controls-and-game-feel.md |  |
| D40 伺服器形狀、成本與區域：提前到 M0 出口審查，量法含協定負載與 N2／N3 到達分布，區域用真實玩家量測 | W2, D1, D3, D5, D9, A8, A9 |  |
| D41 配對器重啟期間：registry_warming，不誤回 wrong_code，也不發新碼 | D13, D14, D17 |  |
| D43 主執行緒卡頓要量得到、歸得了因；搬 Worker 要帶測試與放行項 | D34, D35, D2, D1, D25 |  |
| D45 素材管線：免手工修模與修骨；asset-lint 驗內容，不只驗 metadata | D1, D8, D21, D28, A2, Q5 |  |
| D46 view 內只有一個「渲染誤差偏移」；單幀修正量改以每 tick 表示 | D34, D38, D3 |  |
| D47 渲染與載入的故障路徑逐一命名；升 three 版本的門檻改掉 | D6, D17, D3 |  |
| D48 前端技術棧、分層、loopback 與素材預算的起始選擇 | B1, Q1, Q5, D1, D3 |  |
| D49 擋關卡的線：零基準與結構性斷言擋，含未鎖定數字的只記錄 | D1, D2, D3, D38, D43 |  |
| D51 終局分之後的離開與斷線不改判；同 tick 雙方離開作廢不罰（改 D6、D11） | D6, D11, D12, D34, D36, D39 |  |
| D52 改 D3 的崩潰率：拆成擋出貨的我方終止列，與只記錄的完賽率 | D3, D1, D17, D20, D32, D37, A5 |  |
| D53 同 tick 案例矩陣：以接觸 tick 對事件 tick 的偏移為軸 | D2, D13, D18, D20, D34 |  |
| D54 L4 的證據範圍：軟體 GL 繞過只用 CI 建置旗標，時間類列不用 CDP 按鍵 | D47, D2, D3, D44 | **names what it cannot rest on: D44 was replaced by D71** |
| D55 伺服器保留每場輸入與控制紀錄 30 天，用於重現線上回報，不處置 | Q3, D32, D36, D37, D40, A5 |  |
| D56 玩家面：failure-scenarios 加兩欄，L0／L1 加文案機械檢查 | D10, D15, D16, D48, A6 |  |
| D57 α 是最早的連線檢查點；施工順序只依依賴圖，不排日期 | B1, D1, D18, D22, D34, D40, D45, D49, D56, A4, A16 |  |
| D58 改 D34(5)：六件網路工作是依賴順序，不是單一時間線 | D34, D35 |  |
| D59 G0 擴大：ARM64 與後續運算類型進跨引擎原型，CI 要先證明存在 | D26, D32, D1 |  |
| D60 黃金重播的重生要事前宣告、事後驗證，撤回「唯一預期的重生」 | D2, D26, D32, D1 |  |
| D61 一個紅綠只回答一個問題；可達性等 R 鎖定，D36 作廢驗收等變體與 G | D35, D30, D36, D27, D2, D18, D34 |  |
| D62 量不到就是「未測」；決定類工作以紀錄為證據；鎖定在量測完成時記錄 | D1, D2, D21, D38, D44, D49, A11, A13, A14, A15, A16 | **names what it cannot rest on: D44 was replaced by D71** |
| D63 N3 剖面先登記並釘雜湊；α 上的首跑只當下界記錄，只能提前成本表、不能延後 | D35, D2, D18, D36 |  |
| D64 擋關卡的測試要附紅雙胞胎，沒有它不算完成 | D1, D49, D54 |  |
| D8 素材管線 go/no-go 不含授權查核，授權依 owner 所述視為已解決 | W1, Q5, D1 |  |
| D9 以亞洲、同時在線 1000 玩家為伺服器規劃前提：M2 前定區域與形狀，壓測列入放行條件 | W2, A1, D2, D5 |  |
| D65 第二發與雙發失誤、體力、三種場地進 v1（改 D22(4)、D26(3)、D19(4)、D29(3)） | Q4, W7, D22, D26 |  |
| D66 v1 文案兩種語言：繁體中文（預設）與英文，依瀏覽器語言判讀（改 A6、D48(1)、D50(4)、D56(2)、D40(4)） | W6, A6, D48, D56 |  |
| D67 今天交「可玩預覽」、不降任何門檻；M1 開工提前到契約合併後；未答問題不擋工（改 D1 開工條件與 D57(2)） | W4, W19, A4, D1, D57 |  |
| D68 沒有人工灰盒試打與觀察員：M0 灰盒改 bot，反應延遲 R 取設計值，試玩日誌自動上傳（改 D27(4)、D30(3)、D61(2)、D25(4)） | W11, W8, W4, A11, D27, D30, D61, D25 |  |
| D69 部署以月成本最低為準；無招募樣本、無網域時走預設（改 D9(2)、D40(1)(2)(4)(5)） | W12, W13, W14, W9, D9, D40 |  |
| D70 流暢度放行門檻改為 60 fps；基準機是團隊現用的筆電（改 D3、D48(7)） | W18, W15, W17, B1 |  |
| D71 揮拍可見性以 60 fps 為放行基準；引拍姿勢維持條件式；音效不宣稱聽到的同步 | W18, B1 |  |
| D72 gate 列以套件雜湊為鍵，基準機列以記錄的機器規格為鍵；RC 就是關卡出口 commit；資源表修正可在出口後進 | W15, W17 | **is not carried by what it names (W15, W17): 名列的來源只有 W15（基準機就是現用筆電）與 W17（只支援 Chrome、Edge、Firefox）。這兩句只撐得起「基準機列另記機器規格」與「瀏覽器在 CI 釘版、發布日在 stable 版各跑一次」。本案另外做了幾件 W15、W17 都沒要求的事：(1) gate 列以 sim、protocol、net、server、client、assets、訊息資源表各自的內容雜湊為鍵，雜湊變動時只讓依賴它的列過期；(3) 不另設 RC，RC 就是關卡出口 commit，並加上人工項，在 M1 與 M2 出口各做一次：注音、倉頡、日文 IME 各打完一場，至少 2 台薄膜或筆電鍵盤跑 3 鍵與發球 4 鍵組合表；(4) 關卡出口後只收 gate 失敗的修正，並另設「diff 只含訊息資源表」可直接進的例外。** |
| D73 身分只用瀏覽器 token，不做找回碼；v1 不放檢舉鈕，只做暱稱過濾 | W3, W4, W6, W22, Q3, D7 | **names what it cannot rest on: D7 was replaced by D73** |
| D74 physics-and-rules-spec §2 刪掉殘留的理由子句，只點名 D26，並全文掃描同類句子 | W21, docs/engineering/physics-and-rules-spec.md |  |
| D75 對 owner 只問只有 owner 給得出的東西；其餘本桌決定，Kimodo 骨架相容性由 agent 自行調研 | W22, W3, W7, W8, W10, W11, W13, W15, W16, W20 |  |
| D76 內測讀數者由排程 agent 擔任，只有關閉權（改 D67(5)） | W4, W5, W22, Q3 |  |
| t1 [chore] pnpm 工作區、分層 lint 與 x64 CI 骨架 | B1, D48, D59, D62 |  |
| t2 [chore] 跨引擎雜湊比對 harness 與五環境 ci job | D32, D59, D62, A22 |  |
| t3 [feat] g0 跨引擎確定性原型：算術限制、查表、狀態雜湊與球飛行 | B1, D26, D32, D59, D64, A22 |  |
| t4 [feat] sim：球的飛行、場地與場地材質欄位、掃掠判定與每分終止原因 | B1, Q4, D26, D31, D32, D33, D65, W7 |  |
| t5 [feat] sim：4 個玩家槽位、八向移動與體力、揮拍時序、等級與單一發射器 solvelaunch | B1, Q4, D19, D26, D28, D31, D65, W7 |  |
| t13 [feat] sim：地面球的理想 tick 與時機等級、方向瞄準、九方向上旋發射器 | B1, Q4, D23, D26, D30, D31, D33, D64, D67, W4 |  |
| t6 [feat] sim：發球、第二發與雙發失誤、自動發球、簡化計分、體力恢復與整場流程 | B1, Q4, D22, D26, D29, D30, D31, D65, W7, W10 |  |
| t7 [feat] sim：黃金重播的格式、載入器、逐 tick 雜湊與重生守門 | D1, D26, D32, D60, D62 |  |
| t9 [feat] roomloop 與 sim 的 32 tick 回溯歷史：注入時鐘、時間戳驗證、canonical 紀錄、水位雜湊 | B1, D2, D34, D48, D57, D65, D67 |  |
| t10 [feat] 客戶端灰盒：three.js 場景、膠囊角色、鍵盤輸入與蓋章、計分板、體力條、每分終止詞與兩種語言 | B1, Q1, D15, D31, D33, D43, D48, D65, D66, W6, W7 |  |
| t14 [feat] ai easy 與 normal：只產生輸入、與玩家共用 predictcontact 與 optimaltick，headless 打完整場 | Q2, D19, D26, D29, D48, D67, W4 |  |
| t15 [feat] 單機對 ai 可玩預覽：本機迴路虛擬時鐘、按任意鍵開賽、easy 與 normal | B1, Q1, Q2, D10, D15, D29, D39, D43, D48, D66, D67, W4, W6, W17, W19 |  |
