# かずが送ってくれたリンク集

後で見返せるように、送ってくれたリンクをここに書き込んでいく。

## 2026年12月24日

- [dmap.observer](https://dmap.observer/) — DMap: 密なマッチングとバンドル調整で3D基盤モデルの再構成を磨き、較正された深度不確かさを出す。背後で調べて保存済み（`~/workspace/3d-reconstruction/dmap-notes.md`）
- [CoWTracker2](https://facebookresearch.github.io/cowtracker2/) — 動きを分かる疎な点追跡（warp/compare/refine、motion state予測）。背後で調べて保存済み（`~/workspace/3d-reconstruction/cowtracker2-notes.md`）
- [nanolize](https://github.com/NVlabs/nanolize) — エージェントのコードを最初から小さく保ち（nano-skill）、既存リポジトリも小さく書き換えて振る舞い保存を検証する（nanolize）。Nano Code2Videoで3Dシーン生成。背後で調べて保存済み（`~/workspace/3d-reconstruction/nanolize-notes.md`）
- [InstantGS](https://3dnchu.com/archives/instantgs/) — 3DGS学習を平均1秒未満に高速化（証拠に基づく密度制御＋GPU実行の作り直し＋複数視点ラスタライズ、RTX 5090で0.31〜0.60秒）。背後で調べて保存済み（`~/workspace/3d-reconstruction/instantgs-notes.md`）
- [Google Research NMR](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) — NMRスペクトルから分子構造を当てるエージェントチーム（化学ルール＋シミュレーション検証＋批評役＋最終チェック、20問でTop-1 95%）。背後で調べて保存済み（`~/workspace/3d-reconstruction/nmr-agent-notes.md`）
- [janusch_patas X](https://x.com/janusch_patas/status/2135829270865883623) — LichtFeld Studio主開発者の投稿（2026-12-23、X本体は直接未確認）。同日に0.5.5（ネイティブGPU SLAM・LiDAR学習・4DGS、COLMAPなし）と頭大仏の実写3D化デモの関連情報あり。背後で調べて保存済み（`~/workspace/3d-reconstruction/janusch-patas-notes.md`）
- [liuguang710820 X](https://x.com/liuguang710820/status/2136123680577200175)
- [kotohibi_3d X](https://x.com/kotohibi_3d/status/2135745275985883188) — kotohibiの投稿（2026-12-23 23:32 JST推定、X本体は直接未確認）。かずが「このぐらいの見た目にしたい」と指定した見た目の目標。360°撮影→点群→AI広域モデリング（Blender／UE 5.9／Three.js）の作例群が水準の参考。背後で調べて保存済み（`~/workspace/3d-reconstruction/kotohibi-notes.md`）
- [tokufxug X](https://x.com/tokufxug/status/2135909366842916981) — tokufxugの投稿（X本体は直接未確認、内容は未確定）。かずが「デジタルツインも調べて、使える要素はもってきて」と指定。デジタルツインの同期・状態推定・不確かさ・what-if検証を車載表示へ取り入れる案を保存済み（`~/workspace/3d-reconstruction/digital-twin-notes.md`）
- [ml-sharp](https://github.com/apple-aiml-research/ml-sharp) — Apple SHARP。1枚写真から1秒未満でmetricな3DGSをfeedforward回帰（2層深度で遮蔽の裏まで、近傍視点100fps超と著者主張）。モデル重みは研究目的のみ。背後で調べて保存済み（`~/workspace/3d-reconstruction/ml-sharp-notes.md`）
- [dmap](https://github.com/cvg/dmap) — DMap公式コード（公開済み）。写真・動画からカメラ姿勢・内部パラメータ・密な深度を出し、密BAで磨く。コードはApache-2.0だがモデル重みは非商用（Pi4のみ申請不要）。世界スケールはメートルではない。背後で調べて保存済み（`~/workspace/3d-reconstruction/dmap-notes.md`）
- [TrackWAM](https://zeying-gong.github.io/TrackWAM-Web/) — 背後で調べて保存済み（`~/workspace/3d-reconstruction/trackwam-notes.md`）
- [kenonews X](https://x.com/kenonews/status/2136241891033133295) — かずが「こういうの作りたい。市販のレンズのMTFとレンズ構成から3Dモデルのレンズとボディをつくって、内部を光線がどう通っていくかや、波、回折、干渉とか収差が確認できるビューワー。別軸で作って」と指定。お試しはZf＋40mm f/2。X本体は直接未確認。背後で調べて保存済み（`~/workspace/3d-reconstruction/lens-viewer-notes.md`）
- [EViL](https://fhahlbohm.github.io/evil/) — 3DGSのdensificationを、誤差マップからCT的に再構成した3D誤差ボリュームで決める手法（Lagrangian-CT、arXiv:2612.39566）。背後で調べて保存済み（`~/workspace/3d-reconstruction/evil-notes.md`）
- [dsedb X](https://x.com/dsedb/status/2136266300179804407?Ki=citufmKpVwVQPjS-BSo&s=46) — ヤスハラユウジ（@dsedb）の投稿（X本体は直接未確認、内容は未確定）。数学シミュレーションとUnity／シェーダ作例の作者。背後で調べて保存済み（`~/workspace/3d-reconstruction/dsedb-notes.md`）
- [kotohibi Qiita](https://qiita.com/kotohibi/items/eaed29f38970ba90bd22) — Claude+Blender+360カメラでAI広域モデリング。Metashapeのdense点群（信頼度クリーニング済み）＋Cubemap＋COLMAP姿勢をClaude Codeに渡してBlenderでモデリング、3DGSはフローターと視点移動の弱さで見送り。背後で調べて保存済み（`~/workspace/3d-reconstruction/kotohibi-qiita-notes.md`）
- [liuguang710820 X video](https://x.com/liuguang710820/status/2136330582590415162/video/1?RO=imyBVoP7x8Fa-pKp_Io&s=46) — 動画付き投稿（X本体は直接未確認、内容は未確定）。かずが「これどうやってる」と質問。背後で調べて保存済み（`~/workspace/3d-reconstruction/liuguang-video-notes.md`）
- [Vercel vgpu](https://vercel.com/blog/building-vgpu-a-webgpu-library-designed-by-and-for-agents) — エージェントが自分でシェーダを描画・検査・テストできるWebGPUライブラリ（ブラウザ／Node同一API、Dawnでヘッドレス描画、ピクセル読み戻しで数値assert、docs同梱＋CLI、GPUなしLinuxはCPUレンダラ）。背後で調べて保存済み（`~/workspace/3d-reconstruction/vercel-vgpu-notes.md`）
- [communismharuh1 X](https://x.com/communismharuh1/status/2135363639309902050?2A=AiV3Vycu6nyZL7jC8rQ&s=46) — HaruhI凉宫の投稿（2026-12-22 22:15頃推定、X本体は直接未確認、内容は未確定）。Agent Skills紹介を高頻度で行うアカウント。背後で調べて保存済み（`~/workspace/3d-reconstruction/communismharuh1-notes.md`）

- [skillsのX投稿](https://x.com/communismharuh1/status/2135765660278104484) — NVIDIA PhysicsNeMoと公式Agent Skills。調べて保存済み（`~/workspace/3d-reconstruction/physicsnemo-skills-notes.md`）

- [コトカタ 3Dモデリングの用語と手法](https://kotokata.makery.co.jp/modeling) — 3Dモデリング用語を動く立体とプロンプトで覚えるサイト。学んでまとめたメモは `~/workspace/3d-reconstruction/modeling-terms.md`
- [TensorAxiomのX投稿（田中義弘さん）](https://x.com/taziku_co/status/2135709536287887456) — 物理シミュレーションを1,000倍高速化するAI。背後で調べて保存済み（`~/workspace/3d-reconstruction/tensoraxiom-notes.md`）
- [TensorAxiom公式ブログ](https://research.tensorworld.com/blog/tensoraxiom)

## 以前に送ってくれたもの

- [HY-World 2.0（GitHub）](https://github.com/Tencent-Hunyuan/HY-World-2.0) — テンセントの世界モデル。2026年12月24日朝に説明済み
- [Loch Ericht（GIGAZINE）](https://gigazine.net/news/20261223-vals-ai-loch-ericht/) — 学習なしで手作業構築した1億パラメータ言語モデル
- [Gaussian Splat Lite 2.0（CGBox）](https://cgbox.jp/2026/12/23/cgnews-gaussian-splat-lite-2/) — 3DGSをブラウザで見せる配信側の道具
- [Graphics Programming Conference 2026アーカイブ](https://graphicsprogrammingconference.com/archive/2026/) — 講演38件。資料PDF作成済み
- [YUWOOD Zf木製グリップ](https://2ndfocus.com/products/yuwood-zf-gp) — 13,590円・約96g・売り切れ表示（2026年12月24日確認）
- [洋食つばき（OMAKASE）](https://omakase.in/r/db953747) — 岐阜市の洋食。お気に入り登録済み
- [WebSplatter](https://arxiv.org/html/2602.03207v1) — 調査メモ: ~/workspace/3d-reconstruction/dev-methods-speed-notes.md
- [Real-time semantic occupancy sparse convolution](https://arxiv.org/html/2403.08748v1) — 調査メモ: ~/workspace/3d-reconstruction/dev-methods-speed-notes.md
- [Three.js performance optimization](https://threejsresources.com/guides/performance-optimization) — 調査メモ: ~/workspace/3d-reconstruction/dev-methods-speed-notes.md
- [intimacylabx X](https://x.com/intimacylabx/status/2136356274224669180?Ob=gA4wkOhasHiQPLTt49g&s=46) — @IntimacyLabXの投稿（2026-12-25 16:00頃推定、X本体は直接未確認、内容は未確定）。Agent Skill／MCP紹介を高頻度で行うアカウント。背後で調べて保存済み（`~/workspace/3d-reconstruction/intimacylabx-notes.md`）
- [humandoom X](https://x.com/humandoom/status/2136232011585220965?Yg=E8jW6rwtPPcuHkLaozs&s=46) — @humandoomの投稿（2026-12-25 07:46頃推定、X本体は直接未確認、内容は未確定）。背後で調べて保存済み（`~/workspace/3d-reconstruction/humandoom-notes.md`）
- [kenonews X 2](https://x.com/kenonews/status/2136241891033133295?Ow=V9OFuz7KpX-o1_GB_-I&s=46)
- [intimacylabx X 2](https://x.com/intimacylabx/status/2136371366278603044?RO=x0xFH5aQcstyWUv5mgw&s=46) — @IntimacyLabXの投稿（2026-12-25 17:00頃推定、X本体は直接未確認、内容は未確定）。Agent Skill／MCP紹介を高頻度で行うアカウント。背後で調べて保存済み（`~/workspace/3d-reconstruction/intimacylabx-2-notes.md`）
- [lovecdaily X](https://x.com/lovecdaily/status/2136375142821630310?Ob=ux8OB6hovpZsPRnUukM&s=46) — @loveCDailyの投稿（2026-12-25 17:15頃推定、X本体は直接未確認、内容は未確定）。ICLR論文のデータ不整合指摘（未検証の主張）を扱う文脈で二次情報に記録あり。背後で調べて保存済み（`~/workspace/3d-reconstruction/lovecdaily-notes.md`）
- [spaitial_ai X](https://x.com/spaitial_ai/status/2136099597382509005?AN=K0izig3pxOijnRZMmQs&s=46) — @SpAItial_AIの投稿（2026-12-24 23:00頃推定、X本体は直接未確認、内容は未確定）。空間基盤モデルを掲げ、Echo-3（3DGS）／Echo-3 Mesh（実寸メッシュ）／Proxima-1（物体分離＋物理属性付きシミュレーション世界）を展開。背後で調べて保存済み（`~/workspace/3d-reconstruction/spaitial-ai-notes.md`）
- [CNET Japan](https://japan.cnet.com/article/35256836/) — OpenAIのGPT-Adaを使い、物理学者3人がM理論で加速膨張宇宙の新たなモデル（余剰7次元の安定化、カシミール力活用）を構築したという記事（2026-12-23公開、査読前）。本体は取得制限のためYahoo転載版で確認。背後で調べて保存済み（`~/workspace/3d-reconstruction/cnet-35256836-notes.md`）
- [mrzzaro X](https://x.com/mrzzaro/status/2136154087674523696?2N=nUZJ2z0W5IxpIz6mg6M&s=46) — @mrzzaro（Zzaro）の投稿（2026-12-25 02:37頃推定、X本体は直接未確認、内容は未確定）。AI／Quant寄りのアカウントという二次情報あり。背後で調べて保存済み（`~/workspace/3d-reconstruction/mrzzaro-notes.md`）
- [newsfromgoogle X](https://x.com/newsfromgoogle/status/2135763894199050439?Yg=dRGLp_966oENnH17hs8&s=46) — @NewsFromGoogleの投稿（2026-12-24 00:46 JST推定、X本体は直接未確認、内容は未確定）。二次転載では「70 of our most helpful tips and prompts of 2026」で、Gemini・AI Mode・Ask Maps・Chrome内Gemini等の2026年の使い方70件総集編。対話内3Dシミュレーション、Antigravityの/swarm、Project Genie、Gemma 4等を含む。背後で調べて保存済み（`~/workspace/3d-reconstruction/newsfromgoogle-70tips-notes.md`）
- [liuguang710820 X 3](https://x.com/liuguang710820/status/2136460199984599355?2A=CvekskCmxFexubDrIs4&s=46) — @LiuGuang710820の投稿（2026-12-25 22:52 JST推定、X本体は直接未確認、内容は未確定）。既存2件とは別の投稿。背後で調べて保存済み（`~/workspace/3d-reconstruction/liuguang-3-notes.md`）
- [GaussianDiT](https://github.com/insait-institute/GaussianDiT) — INSAITの空間潜在拡散（flow-matching DiT）で室内3DGSシーン全体を約2秒で生成・補完・編集。GaussianVAEが32cmセル潜在へ圧縮し、既知トークン固定の補完が「測れた所は触らず未知だけ補う」原則と重なる。コードMIT、RTX 3070 8GBでの動作は未確認。背後で調べて保存済み（`~/workspace/3d-reconstruction/gaussiandit-notes.md`）
- [communismharuh1 X 2](https://x.com/communismharuh1/status/2136386785899159581?EC=c2NzKkriiwqwj9z-cXs&s=46) — @CommunismHaruh1の投稿（2026-12-25 18:01頃推定、X本体は直接未確認、内容は未確定）。Agent Skills紹介を高頻度で行うアカウント。背後で調べて保存済み（`~/workspace/3d-reconstruction/communismharuh1-2-notes.md`）
- [xth430 X](https://x.com/xth430/status/2135880754660008237?R5=eic4QLmgBZMtD1XznrU&s=46) — @xth430（Tianhan Xu、東大・原田研）の投稿（2026-12-24 08:30頃推定、X本体は直接未確認、内容は未確定）。直近作ZIPP（feed-forward再構成を近傍探索＋バンドル調整でピクセル精度へ磨く、arXiv:2612.33552）が関連候補。背後で調べて保存済み（`~/workspace/3d-reconstruction/xth430-notes.md`）

- 2026-12-26 https://x.com/cosmosarcive/status/2136474199107711356?Yg=y-vIvF51Qrq1Ag2MR08&s=46 （内容未確定、調査は上限のため後回し）

- 2026-12-26 https://x.com/beyondtheboxcn/status/2136341171571974243?2N=tzzqPyBufU6ZHH4ZT1w&s=46 （内容未確定、調査は上限のため後回し）
- 2026-12-26 https://x.com/andreasxirtus/status/2136524711190282720?wN=yJTLU6_IPwFHxtSmKiQ&s=46 （内容未確定、調査は上限のため後回し）

- 2026-12-28 https://arxiv.org/pdf/2612.40857 （内容未確定、調査は上限のためリセット後）

- 2026-12-29 https://x.com/sin1west/status/2137203202785464388?2N=QUTckMci3a95nIFEZjU&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/fred834567/status/2137109480194068789?Yg=9-BYI3iVsLsGqJ49n3A&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/dimmensck/status/2137586877695991963?AN=I035SC8TNJagB4DUn_E&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/meta_pavy/status/2137094937955143869?SJ=4N68KqqIirqmCytBEho&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/_felixheide_/status/2137619237263032432?2A=eWEbnvLCG0tB_UUFzSA&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/vedaai00/status/2137503231324651801?M5=TdbJqZDe5zJpiCRWjbI&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/taziku_co/status/2137446645369639223?AN=STi10by58kiAUwSPY5s&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/edosan_ai/status/2137156585520779473?LW=zIbxs2caxfPoFNW8OdU&s=46 （内容未確定、調査は上限のためリセット後）
- 2026-12-29 https://x.com/fred834567/status/2137557935316463710?2A=8mfmX6VyQh4O0VzIoiY&s=46 （円形ディスプレイシミュレーターの参考）
- 2026-12-29 https://x.com/kenonews/status/2133990624634290315?Ki=wKl60I7rC3DPK-km0Bs&s=46
- 2026-12-29 https://x.com/plattypuus/status/2137723528023540022?Ob=CxXPKSRWxkHPNssuTmQ&s=46
- 2026-12-29 姿勢・下っ腹改善：背中が曲がって怒られ、下っ腹も痩せろと指示。根本的に治したい。研究まとめPDF posture-research-summary、姿勢シミュレーター zi-shi-simiyureta、健康献立ガチャ jian-kang-xian-li-gatiya。タイマー＋アニメーション＋音で毎日運動、サボらない仕組みを研究して続くUI/HMIにする。
- 2026-12-29 https://x.com/studio_yebisu/status/2137765923516019025?wN=tztEQ_u8JJrBMyTTnwI&s=46

- 2026-12-29 16:53 PDF arXiv:2612.35332 Language-Reasoning JEPA: A Latent World Model for Planning over Language (ICLR 2027) — 言語の推論ステップをアクションとして、次文の埋め込みを予測するJEPA世界モデル。エネルギー頭をTD学習し、潜在空間で候補ステップ列を想像して計画。訓練より長い演繹チェーンでも全問解けた一方、同じ解で訓練した言語モデルは長くなると解けなかった。
- 2026-12-29 16:56 https://x.com/neilsonks/status/2118757539957633115 — かず「これすごい」

## 2026年12月29日
- [nikosolenne X](https://x.com/nikosolenne/status/2137651832591949985) — かずが2026-12-29 18:39に共有。X本体は直接未確認、内容は未確定。
- 上記nikosolenne投稿確認（2026-12-29）: AIエージェントでゲームを作る14リポジトリ紹介。Claude-Code-Game-Studios、unity-mcp、infinigen、mcp-for-blender、TRELLIS.2、UniRig、HY-Motion-1.0、LLMUnity、kokoro、ACE-Step-1.5、HunyuanVideo-Foley、Mirror、autopilot、hyperframes。使えるところを吸収する指示あり。
- [julienrln X](https://x.com/julienrln/status/2137671798590472575) — かずが2026-12-29 18:50に共有。X本体は直接未確認、内容は未確定。
- 上記julienrln投稿確認（2026-12-29）: OpenTree alpha、風のキーフレームと3Dモーションブラーの作業中動画。木の葉が風で揺れる表現。

- 2026-12-30 https://github.com/mino-minomushi/NatuPy — 成人3Dアバターの胸部表面運動を、胸郭運動からFEM品質を目指して約1ms/frameで計算する純Pythonライブラリ。サイズ9種、条件4種、softness/damping。MIT、実験的0.1.0、実測ではなくFEMとの比較。
- 2026-12-30 https://x.com/guy1levy/status/2135776759853498650?I9=s5Rcs4RWs-C_KJKpKTY&s=46 （内容未確定）
- 2026-12-30 https://x.com/speridlabs/status/2137957621554364627?P7=IJ4iczKu89P6L8heeKc&s=46 （内容未確定）
  - 上記speridlabs投稿確認（2026-12-30）：Mundus、単一のコンシューマGPUで動くオープンソース3D世界モデル。テキスト・写真数枚・360度パノラマ・Blenderの粗い3D配置から探索できる3Dシーンを作る。Mundus DevはLinux＋24GB GPU（RTX 4090級）でローカル実行、重みとコード公開。Mundus Proは別構成でプラットフォーム／falで試せる。

- 2026-12-31 https://math.mit.edu/~drew/gln/ — ラングランズ・プログラム GL(n)相互律などのLean証明の独立照合ページ。8件中6件合格、2件はexportが大きすぎて判定なし、却下なし。定義が本物の予想と同じ意味かの確認と査読は未了。

- 2026-12-31 https://arxiv.org/abs/2612.45159 — SPARSE: Training-Free Splat Pruning And Merging with Ray and Spatial Error Bounds（Denninger, Muhle, Cremers、2026-12-28）。学習済み3DGSを画像も微調整もなしに、寄与の小さい粒の剪定と近傍の統合で減らす。元の10%で最強の学習なし手法よりPSNR +1.1〜1.6dB。

- 2026-12-31 https://x.com/s21walker/status/2138157038324900173 — 内容未確定（X本体を直接確認できず）。s21walkerはClaymation（Three.jsで粘土アニメーション）やthreejs-cinematic-skillの紹介で知られるアカウント。

- 2026-12-31 https://github.com/shibten/SOLBE — SOLBE（Simulated Optics, Lens Bokeh & Emulsion）。iPhone写真に大口径レンズのボケとフィルム・印画紙の色と粒子を計算するiOSアプリ。レンズ特許処方を7波長・8像高で光線追跡したPSF、Depth Pro 2の深度、spektrafilmのSwift/Metal移植。GPLv3、iOS 26+。

- 2026-12-31 arXiv:2612.31314 — An exact solution to the three-dimensional Ising model: the arithmetic construction（Li, Li, Qi, Sun、2026-12-18）。三次元イジング模型の圧力の厳密解の主張。臨界温度・自発磁化・比熱の臨界指数の厳密な式、主定理はLean 4で形式検証済みと主張。査読前で確定ではない。

- 2026-12-31 https://www.vochsel.com/blog/unpicking-a-photo — How good can Astra make 3D fashion from an image?（vochsel、2026-12-30）。Gucciの写真1枚から服を21枚の型紙ピースに分解し、布シミュレーションで縫い合わせて着せる。パタンナードレス型紙と同じ方向。

- 2026-12-31 https://x.com/xingbugengming/status/2138481155276210423 — 内容未確定（X本体を直接確認できず）。
  かずは2026-12-31 23:22に「これ使ってこれから」と言った。投稿内容は未確定のため、何を使うかは特定できていない。

- 2027-01-01 https://github.com/BatFaceWayne/Multi4D — Multi4D（ECCV 2026、ETH Zürich）。動的3DGSを静止・持続的動的・一時的の3層に分け、競わせて割り当てる。CUDA GPU必須、GPL-3.0。

- 2027-01-01 https://x.com/lucass0x/status/2138414722776998198 — 内容未確定（X本体を直接確認できず）。

- 2027-01-01 画像共有: OpenAI "Vacuum Gravitational Collapse I: Failure of weak and strong cosmic censorship in vacuum" (2026-12-30)。openai/math の12月31日更新55本のうち重力6本シリーズの1本目、732ページ。弱い宇宙検閲（特異点は地平線に隠れる）と強い宇宙検閲（初期データが未来を決める）の両方が、4次元真空の滑らかな初期データの開集合で破れるという主張。ブラックホールは形成されず、任意に大きな曲率からの光が無限遠へ届き、予測可能な領域の先に滑らかな延長が連続体だけある。未査読・外部検証なし、OpenAI自身がraw research dataと明記。確定ではない。

- 2027-01-01 https://github.com/harryzhangzhx/FlashSfM — FlashSfM (Zhang & Zou, arXiv:2612.45186, 2026-12-28)。写真からカメラ姿勢を0.42秒、InstantGSと合わせて学習済み3DGSまで0.95秒（RTX 4090、Mip-NeRF 360等13場面平均、PSNR 26.87）。SfM全体（SIFT→対応付け→5点法→回転平均→位置推定→バンドル調整）をCUDAでバッチ化、学習部品なし、COLMAP不要。Apache-2.0。弱点は似た部分のある建物で組み違え、重なり少ない写真でカメラを失う。精度はGLOMAP等に劣る場面あり。Linux、RTX 30系以降、ドライバ575以降、約20GB。RTX 3070 8GBで動くか未確認。

- 2027-01-01 https://x.com/awe0_io/status/2138848505007608159 — 内容未確定。X本体を直接確認できず検索でも投稿内容は特定できなかった。awe0_ioはオープンソース/AIエージェント系ツールを紹介するアカウントであることは検索結果で確認。傾向から中身を推測しない。
- 2027-01-02 https://x.com/liuguang710820/status/2138970748316488088 (内容未特定)
- 2027-01-02 https://x.com/tompku/status/2138922582997090407 (内容未特定)
- 2027-01-02 https://x.com/intimacylabx/status/2138779741670773163 (内容未特定)
- 2027-01-02 https://x.com/ymt3d/status/2138916599440760921 (内容未特定)
- 2027-01-02 https://x.com/kanaworks_ai/status/2138845191582908785 (水の表現の参考、金魚鉢)
