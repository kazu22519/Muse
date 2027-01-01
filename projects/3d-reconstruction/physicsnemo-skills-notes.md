# NVIDIA PhysicsNeMoと公式Agent Skills 調査メモ

作成: 2026年12月24日
きっかけ: X投稿 https://x.com/communismharuh1/status/2135765660278104484
公式: https://github.com/NVIDIA/physicsnemo ／ https://docs.nvidia.com/physicsnemo/latest/

## 一言で

つまり、PhysicsNeMoは「遅い物理シミュレーションの代わりを、AIモデルに学習させるための道具箱」。
単一モデルではなく、PyTorchベースのオープンソース（Apache 2.0）フレームワークで、モデル部品・データ処理・学習レシピ（具体例）をまとめて提供する。

公式Agent Skillsは現時点で2つだけ。
エージェントが物理モデリングから検証まで全部を自律実行するものではなく、
(1) 使うモデル・データ処理・例を探す案内役と、
(2) 大きな計算を複数GPUに分ける実装支援、に分かれている。

## 1. PhysicsNeMoとは何か

### 確認できたこと（公式リポジトリREADME、2026年12月24日確認）

- NVIDIAのオープンソースPyTorchフレームワーク。物理ML（physics ML）、科学ML（SciML）、科学・工学向けAIが対象。
- ライセンスはApache License 2.0。
- 再利用可能なライブラリ部品と、最初から最後まで動く学習レシピ（examples）を提供する。
- データ表現は、規則格子、メッシュ、点群、グラフ、入れ子の物理場に対応する。
- 構成は3層: 応用・ワークフロー（examples、active learning、diffusion）／物理AIの部品（models、datapipes、metrics、domain parallel、optim）／再利用可能な土台（mesh、nn、utils、distributed、core）。
- `physicsnemo.experimental` 配下のAPIは変更され得る。安定モジュールはセマンティックバージョニングに従うと公式が明記。
- インストール例: `pip install "nvidia-physicsnemo[cu13]"`（CUDA 12版、基本版、ソースからの構築も公式READMEに記載）。

### モデル群（公式READMEの分類）

- サロゲートとダイナミクス: FNO / DPOT（規則格子）、MeshGraphNet / VFGN（非構造メッシュのグラフ）、Transolver / FLARE（点集合）、GeoTransolver（形状と全体文脈を持つ点群・格子）、DoMINO（自動車空力の表面・体積場予測）、FIGConvNet（大きな3D点群）、GLOBE（境界メッシュと任意の照会点）、AeroJEPA（実験的、API変更あり）。
- 天気・気候: AFNO、GraphCast、Pangu-Weather / FengWu、DLWP / DLWP-HEALPix。
- 生成・逆問題: Diffusion U-Nets / DiT、TopoDiff（生成型トポロジー最適化）。

### PINNとの関係

PINN（Physics-Informed Neural Network、物理情報ニューラルネットワーク）は、
解そのものをニューラルネットワークで表し、偏微分方程式（PDE）の残差（方程式に代入したときのズレ）、
境界条件・初期条件、観測データとのズレを損失関数に入れて学習する方法。
自動微分で微分を計算するため、方程式そのものが教師になる。

注意: PhysicsNeMo全体＝PINNではない。
PhysicsNeMoには、PINN的な「物理方程式を損失に組み込む」使い方も含まれるが、
中心はむしろ、従来ソルバーで大量に計算した結果を学習して高速に近似する
サロゲートモデル（代替モデル）と、神経作用素・グラフニューラルネットワーク・拡散モデルなどの幅広い手法。
「物理方程式をネットワークに組み込む」はPhysicsNeMoの一側面であって全体ではない。

## 2. 公式Agent Skills

### 確認できたこと（公式リポジトリREADMEと各SKILL.md本文、2026年12月24日確認）

リポジトリには、Codex、Claude Code、その他互換コーディングエージェント向けに、
NVIDIAが書いたSkillが2つ含まれている。どちらもApache-2.0。

#### (1) physicsnemo-discover（探す・案内する）

- 役割: SciML課題（サロゲート、予測、ダウンスケーリング、物理情報、逆問題、生成）に対して、
  使うモデル、datapipe（データ処理）、example（具体例）、ドキュメントを探して案内する。
- 重要: コードは書かない。学習コードの作成、インストール・環境構築、CI・パッケージング、
  physicsnemo-sym / -cfd / -curator の個別質問、一般的なML/PyTorch質問には使わない、と明記されている。
- 核心原則は「覚えるな、発見せよ（discover, don't remember）」。
  クラス名やパスは変わるため、毎回その時点のリポジトリを実際に検索して確認し、
  記憶からパスを引用しない。引用する全パスは事前に存在確認（ls）を通す。
- 答え方は「単一の正解」ではなく「メニュー」。
  データ形状に合うモデル群を複数（最大4）、datapipeを独立軸として最大3、参考example最大2、ドキュメント最大2を提示し、
  最後に読む順番を示す。モデル×datapipe×学習戦略×設定、という軸の組み合わせとして解を捉える。
- データ形状が曖昧なときは、最大3つの的を絞った質問をする。
  データ形状がモデル選択の最大要因であるため。
- 範囲外（強化学習、古典制御、一般的なCV/NLP、記号回帰など）では、
  無理に近い例を挙げず、「直接対応していない」と明言して代替先を示す棄権（abstention）の型がある。
- 実験的モジュールは「APIが変わり得る」と必ず警告する。

#### (2) physicsnemo-shard-tensor（複数GPUに分ける）

- 役割: ShardTensorによるドメイン並列を、学習・推論スクリプトに組み込む支援。
  DDPまたはFSDP2との統合、新しい層・演算子向けのshard patch作成と登録、
  複数GPUでの正しさテストの作成を助ける。
- ShardTensorとは: 1つのサンプルの空間・系列次元を複数GPUに分割し、
  1台に収まらない大きな入力を処理するための `torch.Tensor` サブクラス。
  不均一な分割（ランクごとに形が違う）に対応する点がDTensorと異なる。
- 核心は「モデルは変えない」こと。
  通常の `nn.Module` がそのまま動き、重みは自動で昇格（auto-promote）され、
  逆伝播では勾配がドメインメッシュ上で集約される。
  並列化はモデル側ではなくスクリプト側（入力の分散とラッパー選択）に入れる。
- 制約例: ドメイングループごとのバッチサイズは1でなければならない。
  バッチはDDP軸で増やす。FSDP1は使わずFSDP2を使う、など具体的な落とし穴が多数書かれている。
- テストは順伝播だけでなく勾配まで比較する（`check_grads=True`）ことが必須と明記。
  分割のバグは重み勾配に現れるため。

### エージェントがどこまで参加できるか（整理）

- 物理モデリングの入口: discoverが、課題とデータ形状から候補モデル・datapipe・参考exampleを絞り込む。
  ただし設計判断そのものは人間が行う前提で、Skillは選択肢と根拠を出す。
- 学習: discoverは学習コードを書かない。
  学習コードの作成自体はClaude Code/Codex本体の仕事で、Skillはその前段の案内。
  shard-tensorは、学習・推論スクリプトへのドメイン並列の組み込みとテスト作成を直接支援する。
- 検証: shard-tensorは複数GPUと単一GPUの出力・勾配一致テストを支援する。
  一方、物理としての正しさ（従来ソルバーや実験との一致）を検証するSkillは、現時点の2つには含まれていない。
- 結果分析: 専用Skillは確認できていない。
  結果の解釈・可視化・設計判断は、エージェント本体と人間側の仕事になる。

つまり現状は「エージェントが全部やる」ではなく、
「迷子にならないための案内」と「大きな計算を分ける実装の型」を公式が用意した段階。

### 関連: PhysicsNeMo CuratorのSkill（別リポジトリ）

検索で、データ準備用サブモジュールPhysicsNeMo Curatorにも
Claude向けSkillが5つ（add-source、add-filter、add-sink、curator-reviewer、testing）あることを確認した。
これは本体の2つとは別で、Curatorへ新しい部品を追加する開発者向け。
出典: https://nvidia.github.io/physicsnemo-curator/developer-guide/agents.html

## 3. 工学応用と加速の主張

### 公式READMEに載っている応用例（確認できたこと）

- 自動車空力: 統合外部空力レシピ（表面・体積モデルを学習・比較）。DoMINO、GeoTransolver等。
- 衝突: 変形メッシュ上の過渡サロゲート（車両全体の衝突変形）。
- 半導体パッケージング: アンダーフィル（樹脂）界面の過渡予測。
- データセンター放熱: 3D U-Netサロゲートによる温度・気流のリアルタイム予測。
- 金属積層造形（焼結）: グラフベースの変形予測。
- その他: 天気予測（StormCast）、地球物理（拡散FWI）、心血管流（MeshGraphNet）、
  洪水予測、貯留層サロゲート、脳異常検出、生成型トポロジー最適化、能動学習によるシミュレーション選択。

エコシステムとして、データ準備はPhysicsNeMo Curator、
工学推論・設計はPhysicsNeMo CFD、天気・気候はEarth2Studio、原子シミュレーションはALCHEMI Toolkitへ続く。

### 加速の主張（主張として分ける。未検証）

- 「約1000倍」という数字は、条件付きの主張として扱う。
  サロゲートは学習済みモデルの推論が速いので、1回あたりの予測は従来ソルバーより桁違いに速くなり得る。
  ただし学習データを作るための従来シミュレーション、学習自体、検証の時間は含まれないことが多い。
- 検索で確認した個別の主張例（いずれも各社の発表・論文・記事の主張で、こちらでは未検証）:
  - SimScaleの遠心ポンプ基盤モデルは、PhysicsNeMo製サロゲートで約2700倍速いと主張（2025年3月発表）。
  - 半導体分野では、Applied Materialsが工程トポグラフィーで最大35倍、
    Samsungが熱応力解析で約1600倍（18時間が41秒）などと報じられている。
  - 軸流ファンの技術報告では、CFD約55分に対して推論がマイクロ秒級で10の6乗倍と主張されている。
- 結論: 加速倍率は対象・精度・比較条件で大きく変わる。
  「1000倍」は上限側の目安として読み、自分の課題では学習データ作成と検証込みの総時間で評価する必要がある。

## 4. かずの関心との接続

- 空力ループ: 一番直結する。
  翼型2D→簡略ハッチバック＋スポイラー→マツダ3風という縮小版計画に対して、
  PhysicsNeMoの外部空力レシピ（AeroGraphNet、DoMINO、GeoTransolver等）は、
  「形状を変えたら圧力分布と抗力係数がどう変わるか」を高速に予測するサロゲートの実例。
  従来CFD（OpenFOAM等）で学習データを作り、サロゲートで大量の形状候補をふるいにかけ、
  有望な候補だけ高精度CFDで検証する、という回し方が公式ワークフローとして提示されている。
- 画像から性能評価: 画像やスケッチから3D形状を生成し、そのまま空力評価へ入れる構想に対して、
  PhysicsNeMoは後半の「形状→性能」の高速評価を担う部品になる。
  前半の生成形状の寸法・面の滑らかさ・水密性が保証されない問題は別途残る。
- 再構成・生成・CG: PhysicsNeMoは再構成そのものではなく、
  「再構成・生成で得た形状に、物理の意味（流れ、変形、温度）を与える」層。
  生成モデル（拡散、TopoDiff）も含むため、生成と物理の合流点の一つ。
  メッシュ・点群・グラフという表現は、再構成の出力形式とそのまま繋がる。
- 車載: 衝突変形、空力、放熱は車両開発側の応用で、車載表示そのものではない。
  ただし「測れた事実は守り、未知は不確実性付きで補う」という安全原則と同様に、
  サロゲート予測も学習範囲外では外れるため、不確実性表示と検証が要る点は共通する。
  PhysicsNeMoには不確実性定量化（UQ）やガードレールの実験的部品もあると公式READMEに記載がある。
- エージェント活用: Claude Code（Pro月20ドル）でBlenderや空力ループを回す計画に対して、
  discover Skillは「どのモデル・例から始めるか」をエージェントが迷わず選ぶための公式の型。
  「記憶からパスを引用しない」「範囲外では棄権する」という原則は、
  嘘をつかない資料作りや設計メモの進め方とも一致する。

## 5. 限界

- 学習データが要る: サロゲートの性能は、従来ソルバーで作った学習データの量と質で決まる。
  データ作成こそが高コストな部分で、ここは消えない。
- 学習範囲外は外れる: 見たことのない形状・条件では予測が大きく外れ得る。
  最終判断は高精度シミュレーションと実実験で検証する必要がある。
  設計責任は人間側に残る。
- PINN固有の難しさ: 損失の重み付け（方程式・境界・データのバランス）、
  急峻な変化や多スケール問題での失敗、低損失＝低誤差とは限らないこと。
  PINNはソルバーの置き換えではなく、物理とデータを組み合わせる方法として位置づけるのが正確。
- 計算資源: 大きなレシピは相応のGPUを前提とする。
  小さな例から始めるのが現実的。
- Skillの範囲: 現時点の公式Skillは案内と複数GPU化の2つで、
  物理検証や結果分析までを担うものではない。
  評価結果（ベンチマーク）はNVIDIA自身のもので、こちらでは再実行していないため未検証。
- APIの変化: 実験的モジュールは変更され得る。使うときはその時点のリポジトリで確認する。

## 出典

確認できたことの主な出典（2026年12月24日に直接確認）:

- NVIDIA PhysicsNeMo公式リポジトリ https://github.com/NVIDIA/physicsnemo
  （READMEの応用例、モデル群、Agent Skillsの説明、Apache 2.0ライセンス）
- physicsnemo-discover SKILL.md
  https://github.com/NVIDIA/physicsnemo/blob/main/skills/physicsnemo-discover/SKILL.md
- physicsnemo-shard-tensor SKILL.md
  https://github.com/NVIDIA/physicsnemo/blob/main/skills/physicsnemo-shard-tensor/SKILL.md
- 公式ドキュメント https://docs.nvidia.com/physicsnemo/latest/
- PhysicsNeMo Curatorのエージェント向けページ
  https://nvidia.github.io/physicsnemo-curator/developer-guide/agents.html
- NVIDIA技術ブログ（AI駆動CAEワークフロー、自動車空力）
  https://developer.nvidia.com/blog/how-to-run-ai-powered-cae-simulations
- AeroGraphNet公式ドキュメント
  https://docs.nvidia.com/physicsnemo/latest/physicsnemo/examples/cfd/external_aerodynamics/aero_graph_net/README.html

主張として分けたもの（未検証）:

- 加速倍率の各種数字（約1000倍、約2700倍、35倍、約1600倍、10の6乗倍など）は
  各社発表・論文・記事の主張。条件が揃わないため横並び比較はできない。
- Skillの評価結果はNVIDIA自身のベンチマークで、再実行していない。

未確認:

- X投稿本文そのものはこの調査では直接読んでいない（背景説明を前提にした）。
- PhysicsNeMoを実際にインストールして動かす検証はしていない。
- 最新バージョン番号やスター数など変動する数字は、確認時点の値として扱い、固定しない。
