# UL.GG Rules & Analytics Transparency

[繁體中文](#zh-hant) · [English](#english) · [日本語](#japanese) · [Community Hub](https://ulgg.online/pages/about.php?view=community)

Reviewed against the released product on 2026-12-02. 本文件只整理玩家可理解的正式行為，不是遊戲官方規則書、完整程式規格或未來版本承諾。UL.GG 是非官方玩家服務。

## zh-Hant

### 讀懂資料的三種性質

- **UL.GG 自有規則**：站內排名評分、統計口徑、FS/FD、無光遠征、年度投票。不是原作遊戲的規則。
- **官方遊戲規則／資料**：遊戲內 COST、BP/QP、官方角色及技能、官方維護公告；站內呈現是資料整理，最新遊戲公告及遊戲內數值優先。
- **統計推論／估算**：觀察勝率、Meta、路線效率與 VAL。關聯不是因果，估值不是實際收入，缺少證據不是零。

### 1. 角色分析（Character Analysis）

[角色分析](https://ulgg.online/pages/character_analysis.php) 已有圖表說明、角色圖鑑與技能資料，本文件補充跨頁閱讀口徑。

- 來源：本站已收錄、雙方通過確認的對戰紀錄；有效結果須能辨識勝、負或平手。未判定及不合格紀錄不作有效勝敗。雙方隊伍各為一筆觀察；同角色不同等級合併，同隊同角色只算一次隊伍出現。
- 勝率 = 勝 ÷（勝＋負）× 100%；無有效勝敗顯示 —。平手不列入勝率分母，但仍可能計入出場。
- 隊伍出場率 = 包含該角色的隊伍數 ÷ 合格隊伍數 × 100%；卡位出場佔比 = 該角色可辨識卡位數 ÷ 全部可辨識角色卡位數 × 100%。兩者分母不同；低樣本角色仍納入卡位分母。
- 圓餅圖前八項依「勝利卡位數 × log10(卡位數＋1)」排序，其餘合併；不是單純依勝率排序。
- 時間窗 7／14／30／90 天（預設 14）；有效勝敗樣本門檻 10／30／60／100／200（預設 60）。低樣本仍可列出，環境散點及高勝率比較須符合門檻。前期趨勢比較相鄰等長時窗、兩期都達門檻，單位為百分點 pp。七日迷你折線缺值不補零。
- 可按 COST、對戰當時己方 BP 篩選；當週規則的 COST 配置還須符合目前卡牌成本，未取得可用規則時不冒充當週結果。
- 隊友是同隊共現勝率，對手是敵方隊伍包含某角色時的勝率；非角色直接交手或因果克制。頁面依已收錄資料查詢，非官方全服母體，也不保證即時收錄。

### 2. 牌組強度排行（Deck Strength）

[強度排行](https://ulgg.online/pages/strength_rank.php) 的 Tier 為 UL.GG 指標，不是官方牌組分級。

以符合期間、COST、BP 條件的隊伍視角有效勝敗計算；對手 BP 必須有資料，缺少 COST、平手及未判定不進入評分樣本。一般 COST 區間為 50–59、60–69、70–80、90+；不在區間的資料不列入。當週規則模式同時核對對戰成本與現有卡牌成本，不代表歷史比賽皆在當週規則或該場地進行。

設 W = 勝場數，N = 有效勝敗場數，B = 四捨五入至整數的雙方對戰 BP 平均值（依頁面原有缺值處理）。原始勝率 = W / N × 100；修正勝率 A = (W + 4) / (N + 8) × 100，先四捨五入至一位小數。各子分數限制於 0–100（clamp）。

| 子分數 | 公式 |
| --- | --- |
| 勝率強度 | clamp((A − 50) / 20 × 100) |
| 樣本可信度 | clamp(N / 10 × 100) |
| 出現熱度 | clamp(log(N + 1) / log(31) × 100) |
| BP 強度 | clamp((B − 1450) / 250 × 100) |

| 模式 | 勝率 | 樣本 | 熱度 | BP |
| --- | ---: | ---: | ---: | ---: |
| 一般榜 | 50% | 20% | 15% | 15% |
| 當週規則探索 | 65% | 20% | 0% | 15% |

綜合分 = 四項子分數加權和，四捨五入一位小數。Tier：S ≥ 85、A ≥ 72、B ≥ 58，其餘 C；觀察／低樣本／新興組合不給正式 Tier。

- 一般榜候選至少 3 場且原始勝率 ≥ 50%；正式榜至少 5 場（每區最多 10），3–4 場為觀察（每區最多 6）。當週模式不限原始勝率，1–2 場為探索，3–4 場可入列表但仍標示低樣本、不給正式 Tier；正式區最多 8 個。10 場以上標為高資料，5–9 場為一般，非統計顯著性證明。
- 期間 7／14／30 天；依頁面查詢與收錄資料更新。BP 篩選按己方當時 BP，不按牌組平均 BP。榜單是篩選後的子集，不是全部牌組排名。

### 3. Meta（環境分布及趨勢）

Meta 是當前觀察環境，不是官方強度或預測保證。角色分布以隊伍出場率為橫軸、勝率為縱軸、隊伍數為點大小；50% 作水平參考線，合格角色出場率的排序中間位置作垂直參考線（偶數取較高的中間項）。

牌組出場率 = 該牌組有效隊伍數 ÷ 同 COST、期間、BP 的全部合格隊伍數 × 100%；分母包含低使用率與敗多的牌組，不限入榜者。趨勢 = 近七日勝率 − 前七日勝率（兩期各至少 5 場）。優劣對局只比較當前榜單內對手且至少 5 場，不足不顯示；沒有因果解釋。

[首頁情報](https://ulgg.online/pages/index.php) 的強勢牌組摘要採近 14 天、約一小時快取，使用一般榜評分；BP 缺值處理與完整強度排行不同，雙方只有一方有 BP 時取有值者，無可用 BP 時子分按基準 1450 計算。不要把摘要與任意篩選後完整榜直接比較。

### 4. QP／BP 排行

[QP 排行](https://ulgg.online/pages/qp_rank.php) · [BP 排行](https://ulgg.online/pages/bp_rank.php)

來源為遊戲排行榜的歷次觀測快照，而非玩家完整活動紀錄。以頁面顯示的最近有效快照為準；採集頻率與資料到齊時間可能不同，不保證即時或全服覆蓋。排除空白名稱、缺少分數的列。分數差 = 本次分數 − 比較快照分數；名次上升 = 舊名次 − 新名次。比較採名稱配對，改名或同名可能影響解讀。「新上榜」表示舊快照找不到相同名稱，不等於新玩家。

一般優先比較當日第一個有效快照，沒有可比較的當日快照則使用前次有效快照。賽季重置日的重置後比較不跨舊賽季；在重置時刻本身的快照屬舊賽季，新季須有嚴格晚於重置時刻的比較基準。站內採已知賽季標記優先，其次公告例外，再用例行日曆；一般 TW 首個星期二、JP 首個星期四 10:00 台灣時間，已公告的特殊日期優先。例如 2026 年 12 月 TW 已公告 12/03 10:00；以最新官方公告為準，非本站改變遊戲結算。

QP 活躍玩家統計限分數正增量的可配對觀察列；BP 分列上升、下降、持平。總增量、平均、最高及中位數均是已觀測樣本的統計，並非總伺服器人口或實際遊玩場數。

### 5. 任務統計（Quest Analytics）

[地域／任務統計](https://ulgg.online/pages/quest_native_preview.php?view=regions) 提供 VAL ⓘ 估值表、樣本及時間說明。沿用該表，不在此另維護完整道具價格表。

以下為已發布完整週期實測效率的定義。每項指標獨立取符合該項證據的任務樣本，地域由合格任務原始分子、分母加總，而不是平均各任務的效率。

| 指標 | 公式／單位 |
| --- | --- |
| QP/h | 3600 × Σ合格實得 QP / Σ合格完整週期秒數 |
| VAL/h | 3600 × Σ合格獎勵估值 / Σ合格完整週期秒數 |
| QP/AP | Σ合格實得 QP / Σ合格實際 AP 消耗 |
| VAL/AP（V/AP） | Σ合格獎勵估值 / Σ合格實際 AP 消耗 |

- 有結算且身份一致的勝／負樣本才可進入完整週期效率；相同紀錄不重複計算，互相矛盾的紀錄排除。時間需為可信連續完整週期；AP 需可核對實際消耗；QP 排除其他來源混入；獎勵需與任務結算一致。合法零獎勵與缺失值不同；分母須大於零。缺少某項證據不必排除其他可獨立確認的指標。
- 實測與模型區分：有觀察值優先，部分既有模型欄位以 5 個樣本為足夠門檻，未達標用低樣本符號 †，模型或實測獎勵的價值估算用 *（以欄位提示為準）；缺資料且沒有適用模型則顯示 —。舊版任務時間、地圖 difficulty、模型預測不等於完整週期實測。部分 R1 特殊記憶任務未能可靠估值，不顯示未有依據的效率。
- VAL 是 GEM 等值的站內估算（1 GEM = 1 VAL；僅有 JPY 單價的項目採 1 JPY = 5 VAL 的假設，稀有碎片估值加權 1.5）。不是官方兌換率、真實 GEM 或現金回報。未計價項目可能按 0 估值。原有路線估值與已觀察獎勵估值須依欄位提示辨別。遊戲道具碎片估值不等於本站 FS。
- 每日既有統計發布管道接收新合格樣本；實際更新時間看頁面，非每場即時刷新。來源不同及樣本不足會使各項指標的有效樣本數不同。

### 6. 命運碎片 FS／命運粉塵 FD

[命運錢包](https://ulgg.online/pages/fate_shards.php) 為本站自有獎勵制度，非原作道具。下表為已發布政策的相對權重；每顆碎片的機率 = 該色權重 ÷ 該列權重總和。每顆單獨抽取，非保底或配額，不保證指定顏色。

| 來源 | FS 數量 | 記憶 | 時間 | 靈魂 | 生命 | 死亡 | 權重總和 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 每日正式占卜 | 1 | 30 | 20 | 15 | 12 | 10 | 87 |
| 合格育成成功 | 2 | 30 | 20 | 15 | 12 | 10 | 87 |
| 合格育成失敗 | 1 | 30 | 20 | 15 | 0 | 0 | 65 |
| 2026 年度五項問卷 | 7 | 35 | 25 | 20 | 15 | 5 | 100 |

每日占卜以台灣日期為準，每帳號每日一次，測試占卜不計；合格育成結算每次唯一發放，放棄及測試不屬成功／失敗獎勵。年度問卷每帳號一次；歷史未分類獎勵依原政策分類，不重抽已入帳獎勵。

分解一顆記憶／時間／靈魂／生命／死亡碎片分別得 **10／15／20／25／30 FD**。分解所得 = 數量 × 對應單價，碎片餘額 = 已分類發放 − 已分解消耗；尚未分類的歷史入帳可能另列，不是可立即分解庫存。FD 餘額為發放及消耗的淨額。一次額外育成次數需 100 FD。操作以正式交易完成後的錢包為準，刷新或重試不重複發放。

### 7. 無光遠征（Raising）

[暗房的試煉／無光遠征](https://ulgg.online/pages/raising/index.php) 的角色、支援卡、技能與現行條件請使用遊戲內圖鑑及 ⓘ，避免在此複製逐角色技能表。此為本站非官方育成玩法。

- 每個台灣日期普通玩家 3 次免費開始育成；可用 FD 購買額外次數，每次 100 FD，每日最多 3 次，因此每日最多 6 次。成功開始才扣一次，放棄不退已消耗次數；未同時開啟多個正式育成。
- 今日正式占卜角色為主角；使用當日未抽中的支援選擇與已解鎖收藏，支援卡必須符合頁面顯示的可用條件。繼承依合法完成紀錄，最多選兩名不同紀錄。舊匯入紀錄不等於已驗證的因子。
- 育成體力上限 100，變動限制於 0–100。訓練、休息、外出、事件、技能學習及競速依現行卡片與操作條件結算；技能消耗 SP（Skill Points）。競速達到該賽事要求名次（實際名次 ≤ 目標名次）才通過；未通過即失敗，完成最終賽事才成功。競速體力與育成體力不是同一指標。
- 自動育成是站內操作輔助，沿用相同遊戲規則，可暫停並手動接續；不保證成功。適用 24 小時自動關閉政策的新遠征到期，在下次服務處理時關閉；已達終局結算階段依實際結果完成，其他放棄。既有遠征豁免依原規則。正式成功／失敗的 FS 獎勵按上述政策；測試、放棄或未符合獎勵資格不發放。
- 資料以當次正式育成與結算顯示為準，不公布私有亂數種子、未發布角色設計或完整競速引擎。

### 8. 2026 年度人氣大賞

[年度回顧與投票](https://ulgg.online/pages/checkpoint/2026.php) · [活動公告](https://ulgg.online/pages/news.php)

本站自有活動，不是官方遊戲投票。以已登入且身份有效、未被封鎖、符合頁面活動資格的帳號參與；必須在開放期間提交。

| 類別 | 每帳號有效選擇 |
| --- | ---: |
| 人氣角色 | 3 名不同候選 |
| 人氣技能 | 1 |
| 人氣 BOSS | 1 |
| 人氣玩家 | 1 |
| 滿意度 | 1（1–5 星） |

完成五類有效選擇且符合資格，即一次發放 7 FS 及公告所列紀念徽章。領獎後不可撤銷整個類別；開放期間可依頁面規則更改有效選擇，不會再次發獎。

計票按有效選擇一票一計，排除經審核排除的候選或選票；身份或時間異常需經審核，未處理異常不當成確定結果。同票同名次、下一名次按實際排序位置跳號，例如 1、1、3；前三名包含同名次者。滿意度平均 = Σ（星數 × 該星有效票數）÷ 有效滿意度票數；無有效票不計平均。參與人數以至少一筆有效選擇的不同帳號計數，與票數不同。

公告截止 2027-01-01 00:00 台灣時間（截止時刻不含在投票窗），預定 2027-01-05 公布結果，以最新公告及正式發布為準。未發布的投票、票數、排名、個別回饋及審核資料不公開；本文件不含任何實際投票結果。

## English

The Chinese section above contains the single canonical numeric tables and formulas; the following guide explains their interpretation. Use the linked product pages for current controls, skill descriptions, and the VAL information dialog.

1. **Character analytics:** [Character analysis](https://ulgg.online/pages/character_analysis.php). Wins divided by decided wins and losses; ties can count toward appearances, not win rate. Team appearance and card-slot share have different denominators. Minimum sample and time-window filters apply; matchups are observational, not causal.
2. **Deck strength:** [Strength rank](https://ulgg.online/pages/strength_rank.php). Smoothed win rate is 100 × (W+4)/(N+8). The four scores and both weight sets are in section 2. Normal ranking and weekly discovery have different admission and tier rules. Tier is UL.GG's score, not official game balance.
3. **Meta:** pick rate uses all eligible teams in the same cohort, not only ranked decks. Seven-day trends require at least five decided matches in each period; displayed opponent comparisons require five. The home summary uses a 14-day window and one-hour cache, with different missing-BP treatment.
4. **QP/BP:** [QP](https://ulgg.online/pages/qp_rank.php) / [BP](https://ulgg.online/pages/bp_rank.php). Differences compare observed snapshots, with nonempty name and numeric score, not activity logs. Matching by name has limitations. Do not compare across a known reset boundary on the reset day. Official announcements override the usual calendar.
5. **Quest:** [Quest statistics](https://ulgg.online/pages/quest_native_preview.php?view=regions). Hourly rates use summed qualified rewards divided by summed full-cycle time; per-AP rates use summed qualified actual AP. Each metric has its own evidence cohort. Duplicate or conflicting records and unverified sources are excluded as applicable. VAL is estimated GEM-equivalent value, not actual GEM or currency. See the existing VAL ⓘ for the valuation policy. Low samples and models are marked; missing is not zero.
6. **FS/FD:** [Wallet](https://ulgg.online/pages/fate_shards.php). The reward weights and amounts are in section 6; divide each weight by the row total for per-shard probability. A daily fortune earns one shard, eligible completed raising earns two on success or one on failure, and the qualifying annual survey earns seven once. Failure cannot yield life/death shards. Disassembly yields 10/15/20/25/30 FD by color; an extra raising start costs 100 FD.
7. **Raising:** [Raising](https://ulgg.online/pages/raising/index.php). Three free starts per Taipei day plus at most three paid with FD. Daily fortune and owned support determine eligibility. HP is bounded to 0–100; race clearance uses the event's target rank. AutoPilot follows the same rules. Applicable new runs close after 24 hours when processed; terminal results settle, other expired runs are abandoned. Use in-game help for current skills and character-specific rules.
8. **Annual awards:** [2026 recap](https://ulgg.online/pages/checkpoint/2026.php). Three distinct character choices and one each for skill, boss, player and satisfaction. Complete all five eligible categories for a single seven-FS reward. After reward, category withdrawal is disabled; eligible changes may be made while open. Excluded votes are not counted; tied votes share rank (1,1,3). Satisfaction is a weighted mean. Closing time is Jan 1, 2027 00:00 Taipei, results scheduled Jan 5; only formally published results are public.

## Japanese

数値・計算表は上の繁体字中国語版を共通の基準とし、ここでは各機能の読み方を案内します。UL.GG は非公式ファンサイトです。ゲーム公式ルールとサイト独自の指標・推定値を区別してください。

1. **キャラクター分析：** [分析ページ](https://ulgg.online/pages/character_analysis.php)。勝率は勝利数÷（勝利数＋敗北数）。引き分けは勝率の分母に含めません。チーム出現率とカード枠の割合は分母が異なります。少数サンプルや相関から因果関係を断定できません。
2. **デッキ強度：** [ランキング](https://ulgg.online/pages/strength_rank.php)。補正勝率は 100×(W+4)/(N+8)。上記の四つの評価項目を加重合計します。通常ランキングと週別ルールの探索では重み・採用条件が異なります。Tier はサイト独自の評価です。
3. **Meta：** 同一 COST・期間・BP 条件に合う全チームがデッキ出現率の分母です。直近7日と前7日の比較は各5件以上、対戦相手別も5件以上。トップページの概要は14日間・約1時間のキャッシュで、BP 欠損の扱いも異なります。
4. **QP/BP：** [QP](https://ulgg.online/pages/qp_rank.php) / [BP](https://ulgg.online/pages/bp_rank.php)。観測したランキングの差分で、全プレイ履歴ではありません。名前照合の限界があります。リセット日の新シーズン比較は旧シーズンをまたがず、公式告知の例外日を優先します。
5. **クエスト統計：** [統計ページ](https://ulgg.online/pages/quest_native_preview.php?view=regions)。適格な報酬の合計を所要時間の合計または消費 AP の合計で割ります。指標ごとに証拠を確認し、重複や矛盾、未確認データを除外します。VAL は GEM 相当の推定値で、実際の GEM ではありません。既存のⓘに評価基準があります。欠損値とゼロは異なります。
6. **運命の欠片 FS／FD：** [ウォレット](https://ulgg.online/pages/fate_shards.php)。上の表の重み÷合計が各色の確率です。毎日の占い1個、適格な育成成功2個・失敗1個、年間アンケート7個（1回限り）。失敗報酬では生命・死亡の欠片は出ません。分解は色別に10/15/20/25/30 FD、追加育成1回は100 FDです。
7. **育成：** [育成ページ](https://ulgg.online/pages/raising/index.php)。台湾時間で1日無料3回、FD で追加最大3回。今日の占い、所持サポート、育成条件に従います。体力は0–100、競走は目標順位以内で通過。自動育成も同じルールです。適用対象の新規育成は24時間経過後の処理で終了し、終局は決済、それ以外は放棄となります。詳細な技能はゲーム内の説明をご確認ください。
8. **2026年人気投票：** [年間振り返り](https://ulgg.online/pages/checkpoint/2026.php)。キャラクター3名（重複不可）、技能・ボス・プレイヤー・満足度は各1件。適格な5項目完了で7 FS を一度だけ付与。報酬受領後のカテゴリ取消は不可、期間内の選択変更は可能です。除外票は集計しません。同票は同順位（1、1、3）。満足度は星の加重平均。締切は2027年1月1日00:00台湾時間、結果公開予定は1月5日。正式公開前の集計は公開しません。

## Maintenance / 維護

產品頁與正式發布後的規則若有差異，以正式版本與公告為準；請透過 [問題回報](https://github.com/Leway1118/ulgg-community/issues/new?template=bug_report.yml) 指出具體欄位與可重現差異。此文件不得包含玩家私人資料、未公開結果、原始碼、私有亂數種子或安全實作細節。贊助及維運成本透明化由獨立贊助專案處理。
