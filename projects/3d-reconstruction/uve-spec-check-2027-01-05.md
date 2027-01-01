# UVE 仕様確認（Tesla 車載認識 / BEV 基盤モデル周辺）

調査日: 2026-12-25（ファイル名の日付は指定どおり）
原則: 公開情報で確認できない仕様は作らない。Tesla / Musk の発言は「主張」として扱い、独立検証済みの仕様とは分ける。

## 結論

- **正式名称は Tesla Universal Vision Encoder（UVE）**。Musk が 2026-11-22 の X 投稿でその名称を使ったことが、複数の引用・報道で一致して確認できる。
  - 既存メモ `bev-foundation-uve-notes.md` にある「Unified Vectorized Environment」は誤りで、公開情報にその展開は見つからなかった。**Universal Vision Encoder が正しい。**
- UVE は FSD (Supervised) v15 の新しい視覚エンコーダとして説明されている。ただし **v15 リリースノート自体は UVE という名前を出していない**。リリースノートにあるのは「FSD / Robotaxi / Optimus で共有され、数百万本のインターネット動画で学習した upgraded vision encoder」という記述までで、UVE の名称・18Hz・下流の 3B / 1B という数値は Musk の X 投稿が出典である。
- **論文・公式技術文書・公開コード・公開重みは、今回の検索では確認できなかった。** Tesla 公式サイト内検索でも UVE の技術ページは見つからなかった（検索結果なし）。「存在しない」と断定はしないが、現時点で第三者が再現・検証できる公開物はない、というのが正確な言い方になる。
- したがって UVE の内部仕様（パラメータ数、アーキテクチャ、トークン次元・数、入力解像度・カメラ台数の内訳、学習目的・データ混合比、量子化方式）は **未公表・未確認**。解説記事が書いている細部（自車運動状態の入力、特徴トークンが深度・遮蔽中の歩行者軌跡まで符号化している、等）は Musk の発言に含まれておらず、解説者の推測として扱う。

## 確認できたこと（出典の強さ順）

### 1. Tesla のリリースノート（一次に近い転載で一致）

FSD v15.0.1（ソフトウェア 2026.38.6.11、2026-11-21 限定配信開始）のリリースノート:

> Upgraded vision encoder shared between FSD, Robotaxi, and Optimus, which is trained on millions of internet videos for improved generalization and data efficiency, improving the critical intervention rate by 25x.
> Introduced Tesla Reality View, replacing all of the explicit model signals into a single end-to-end visualization using less total compute.

確認できるのはここまで:

- 新しい視覚エンコーダが FSD / Robotaxi / Optimus で共有されるという Tesla の説明
- 学習に数百万本のインターネット動画を使ったという Tesla の説明
- critical intervention rate が 25 倍改善したという Tesla の主張（**基準値・定義・生データは未公表で、独立検証不可**）
- Reality View が明示的なモデル信号を単一の end-to-end 可視化に置き換えたという説明

### 2. Musk の X 投稿（2026-11-22、引用経由で複数一致）

> The (much) smaller version of that in the car is a conditional mean-flow model, based on the recent sequence of Tesla Universal Vision Encoder features, which are the same ones that are plugged into the 3B encoder model that produces the driving actions.
>
> We fork off from these UVE features, then run a separate ~1B diffusion model. This takes in the previous reality-view generation with added noise and then denoises it to the current visualization.
>
> It then produces a small video chunk (8 images at 36 fps, at the resolution of the UI screen). This work is done by 1/2 of a TRIP engine every UVE frame at 18 hz and is spread over 4 cycles.

ここから言えるのは、Musk の説明として:

- 名称は **Tesla Universal Vision Encoder（UVE）**
- UVE の「直近の特徴列（recent sequence of features）」が、運転行動を出す約 3B パラメータのモデルに入るのと同じ特徴である
- 同じ特徴から分岐して、約 1B パラメータの条件付き MeanFlow（拡散系）モデルが Reality View を生成する。前回生成にノイズを足して除去する方式
- UVE フレームは **18Hz**。表示生成は 8 枚塊を 36fps、AI4 の TRIP エンジン 1/2 基分、4 サイクルに分散
- 追加の発言として、拡散トランスフォーマーの層間に新しい UVE 特徴を差し込むことで遅延を約 35% 削減できる見込み、TRIP は INT8 中心で softmax を 28 ステップでエミュレートする、という説明がある（いずれも Musk の主張で実測値ではない）

注意: Musk は同じ投稿で表示モデルを「conditional mean-flow model」と「diffusion model」の両方で呼んでいる。方式の厳密な分類はこの発言だけでは確定しない。

### 3. 周辺の一致情報

- v15 は主に HW4 / AI4 車両向けに配信され、Reality View はその目玉機能として報じられている。
- Tesla は前年から合成データ生成用のほぼピクセル完全な世界モデルを持つと Musk が主張している。車載の表示モデルはその小型版という位置づけ。ただし世界モデル自体の仕様も未公表で、UVE との学習上の関係（蒸留か共同学習か等）は確認できていない。

## 確認できなかったこと（未公表・未確認）

| 項目 | 状態 |
|---|---|
| UVE 自体のパラメータ数 | 未公表。下流の約 3B（運転）と約 1B（表示）に UVE が含まれるのか、別枠なのかも不明 |
| アーキテクチャ（ViT / CNN / ハイブリッド、層数、隠れ次元） | 未公表 |
| 特徴表現の形（トークン数、次元、空間配置、BEV 格子か否か） | 未公表。「特徴列」という言い方以外に根拠なし |
| 入力仕様（カメラ台数、解像度、フレームレート、時系列の長さ、自車状態の入力有無） | UVE としての公式仕様は未公表。18Hz は特徴更新の主張値 |
| 学習目的（自己教師あり / 動画予測 / 言語との対照学習等）とデータ混合比 | 未公表。「数百万本のインターネット動画」はリリースノートの表現のみ |
| FSD / Robotaxi / Optimus で「共有」の意味（同一重みか、同一アーキテクチャか、事前学習だけ共通か） | 未公表。同一重みで動いている証拠はない |
| 25 倍改善の定義・基準・測定条件 | 未公表。独立検証不可 |
| 論文・技術レポート | 今回の検索では確認できず |
| 公開コード・公開重み・モデルカード | 今回の検索では確認できず |
| ライセンス・第三者利用可否 | 公開物がないため該当なし |
| 遅延の実測値、表示の幾何精度、悪条件での破綻率 | 未公表。約 0.22 秒という値は 8 枚 / 36fps と 4 サイクル / 18Hz からの計算で、Tesla の実測値ではない |

解説記事（AsiaICT / BDC 等）が書く「入力は 18Hz の生映像＋自車運動状態」「出力は時空間特徴トークン列で深度・輪郭・運動ベクトル・遮蔽中の歩行者軌跡を符号化」「BEV や占有格子への強制をやめた」といった細部は、Musk の発言とリリースノートの範囲を超えており、**仕様として採用しない**。方向性としては end-to-end 化の流れと整合するが、根拠は解説者の読みである。

## BEV 統合 → 基盤モデル → UVE の順序の中で UVE が担うとされる役割

かずの順序（2026-12-25 指示）: **BEV カメラ統合 → 基盤モデル → UVE**。現在やるのは BEV 統合のみで、基盤モデルも UVE も未使用。この順序に公開情報の系譜を重ねると次のようになる。

### 段階1: BEV カメラ統合（座標を先に揃える）

- 複数カメラの情報を鳥瞰図（BEV）平面という共通座標に持ち上げて統合する段階。Tesla の系譜では 2021 年 AI Day の「vector space」への Transformer 統合、2022 年の占有ネットワーク（ボクセル占有＋flow）がここに当たる。ただし Tesla 自身は自社方式を「BEV」と命名した論文を出しておらず、BEV という呼び方は LSS / BEVFormer 等の公開研究側の用語を後から当てた整理である点に注意。
- この段階の出力は明示的で検証可能: 占有率、フリースペース、動体位置など、座標と意味が決まった量。かずの現在の規則ベース統合（占有3分類、フリースペース、未知の霧）はここに位置する。

### 段階2: 基盤モデル（表現を学習で汎化させる）

- 画像特徴の持ち上げ方・統合の仕方・遮蔽の補い方を、規則ではなく大規模学習で獲得する段階。公開側では LSS、BEVFormer、BEVDet 等が候補で、コードと重みが公開され検証可能（適用可否・ライセンス詳細は別途未確認）。
- Tesla 側では、数百万本のインターネット動画で学習したという説明がこの段階に対応する。ただし学習目的・データ・評価が未公表のため、公開基盤モデルと同じ土俵で比較はできない。

### 段階3: UVE（同じ特徴を運転と表示で分岐させる）

UVE が担うとされる役割は、BEV 統合や基盤モデルの「次の表現」であると同時に、**消費側の分岐点**であることが公開情報から言える中核である:

1. **共通の視覚特徴の供給**: カメラ映像を 18Hz の特徴列に圧縮し、運転モデル（約 3B）と表示生成モデル（約 1B）が同じ特徴を読む。表示が「運転モデルが見ているもの」の生成版になる、というのが Tesla の説明の骨子。
2. **製品横断の共有**: FSD / Robotaxi / Optimus で同じエンコーダを使うとされる。車とロボットで視覚基盤を共通化し、学習データと開発を一本化する狙いと読めるが、共有の実態（同一重みか否か）は未確認。
3. **明示的中間表現からの離脱**: リリースノートの「explicit model signals を単一の end-to-end 可視化に置き換えた」という表現と合わせると、BEV 格子・占有・物体リストのような人が設計した中間表現を表に出さず、学習された特徴のまま下流に渡す方向である。ただし UVE 特徴の内部に BEV 的な空間構造があるかどうかは未公表で、「BEV を捨てた」とも「BEV の上に乗っている」とも断定できない。

かずの安全原則との関係では、UVE 型の分岐は両刃である。運転と表示が同じ特徴を読むことは表示の忠実さの根拠にはなるが、表示生成が未知・遮蔽の裏側を実景の質感で描き切るため、「いるのにいないと表示しない」「未知は透過＋ぼかしで残す」という区別は画面から消える。UVE 段階に進む場合も、未知・生成候補・測れた面の区別を特徴側か表示側かで明示的に保持する設計が別途必要で、Tesla の公開情報にその仕組みは見当たらない。

## 検証に必要な証拠（何が出れば仕様と言えるか）

現状は「名称と役割の説明はあるが、仕様は未公表」。次のいずれかが出るまでは、UVE の数値・構造を前提に設計しない。

1. **一次文書**: Tesla 公式の技術ページ、論文、学会発表スライド等で、入力仕様・特徴の形・パラメータ数・アーキテクチャが明記されたもの。X 投稿の断片ではなく、版と日付のある文書。
2. **公開物**: コード、重み、モデルカード、ライセンス。あれば再現実験で入出力と精度を直接測れる。現時点で確認できていない。
3. **評価の生データ**: 25 倍改善の定義、基準バージョン、走行距離・介入件数、条件（地域・天候・道路種別）。倍率だけでは検証にならない。
4. **共有の実態**: FSD / Robotaxi / Optimus で同一重みか、事前学習のみ共通か、下流でどう分岐するか。Optimus 側での効果の対照測定。
5. **表示の幾何精度**: Reality View の生成画像と実景の位置・存在の一致率、遅延の実測分布、悪条件（夜・雨・逆光・遮蔽）での破綻率。綺麗さは正確さの証拠にならないため、別指標が要る。
6. **特徴表現の性質**: 特徴が空間構造（BEV 的配置）を持つか、時間方向にどれだけ保持するか、遮蔽中の対象をどう保持するか。プローブ実験や可視化の公開があれば判断できる。

逆に、検証なしに採用してよいのは役割の整理まで: 「UVE は運転と表示が同じ視覚特徴を分岐して使う共通エンコーダとして説明されている」という構造の理解と、18Hz / 約3B / 約1B / 8枚36fps という Musk の主張値の記録である。これらも主張値として出典を付け、実測値と混ぜない。

## 出典

一次に近いもの:

- FSD v15.0.1 リリースノート転載（2026.38.6.11）: https://www.notateslaapp.com/software-updates/version/2026.38.6.11/release-notes
- Musk の UVE 説明の引用（2026-11-22 投稿）: https://en.kocpc.com.tw/archives/28114 、 https://ai.satyajit.si/articles/tools-and-papers-roundup-nov-24
- リリースノートに UVE の名称がなく、名称と数値は Musk 投稿のみが出典であることの指摘: https://ai.satyajit.si/articles/tools-and-papers-roundup-nov-24

報道・解説（主張の整理として使用、仕様の根拠にはしない）:

- https://wccftech.com/tesla-is-running-a-1-billion-parameter-ai-model-inside-its-cars-to-generate-real-time-visuals-at-36-fps/amp/
- https://www.gpts24.com/en/news/tesla-fsd-v15-links-cars-and-optimus-through-a-shared-vision-ai-architecture
- https://www.asiaict.com/icv/22912.html （UVE 自体のパラメータ数・内部構造は未公表と明記。細部の記述は解説者の推測を含む）
- https://lowcarb.style/2026/11/24/tesla-reality-view-architecture-world-model-ai4/
- https://www.riskyrecipe.com/en/posts/tesla-reality-view/

系譜（BEV / 占有 / 基盤モデル）:

- https://donxy.github.io/autonomous-driving-notes/en/technology/perception-evolution （Tesla は BEV 論文を出しておらず「BEV+Transformer」は後付けの言い換え、という整理）
- https://loomloops.com/post/tesla-hydranet-birds-eye-view/ （Tesla は当該ネットワークのコード・重み・ベンチマークを公開していない）
- 既存メモ: `reality-view-benchmark.md`、`bev-foundation-uve-notes.md`（後者の UVE 正式名称の誤りは本メモで訂正）

未確認の明示:

- 論文・公開コード・公開重みは今回の検索範囲（Tesla 公式サイト内、arXiv / GitHub を含む一般検索）では確認できなかった。検索で見つからないことは不存在の証明ではないため、再確認時は Tesla AI 公式ページと学会（CVPR / ICCV）の Tesla 発表を当たること。
- X 本体の投稿は引用経由で確認した。投稿 ID は 2124458557525397780 と報じられているが、本体を直接開いての確認はしていない。
