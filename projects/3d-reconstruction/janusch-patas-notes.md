# Janusch Patas（@janusch_patas）X投稿メモ

- 対象: https://x.com/janusch_patas/status/2135829270865883623
- 調査日: 2026-12-25
- **X本体は直接確認できていない**（ドメインポリシーで取得不可）。以下は投稿IDから推定した時刻、SNS集約検索、関連記事・公式リポジトリ情報で補ったもので、投稿本文・添付メディアの逐語確認ではない。

## 投稿の位置づけ（確認できた範囲）

- 投稿IDのSnowflake時刻は **2026-12-23 20:05:54 UTC（2026-12-24 05:05 JST）** と推定できる。
- Janusch PatasはMrNeRF名義で、オープンソース3DGSワークステーション **LichtFeld Studio** の創設者・主開発者。
- 同日2026-12-23前後の関連情報として、SNS集約（AGI Hunt）の関連投稿一覧に「Lichtfeld Studio Turns Real Photos of Hokkaido's Hill of the Buddha Into a 3D Scene — janusch_patas · 2026-12-23」があり、北海道・頭大仏（Hill of the Buddha）の実写写真を3Dシーン化したデモ投稿が同日に存在したことが示唆される。ただし、**この対象投稿そのものがそのデモであることは未確認**。
- 同じく2026-12-23に **LichtFeld Studio 0.5.5** がリリースされ、関連記事が複数出ている。対象投稿が0.5.5告知、頭大仏デモ、その他（返信・引用等）のどれかは、X本体を見られないため確定できない。

## 技術的要点（関連情報で確認できたこと）

### LichtFeld Studio 0.5.5（2026-12-23リリース、関連記事経由）

- 生動画・センサー記録から、COLMAPなしで学習済み3DGSシーンまで行けるようになった。
- 新しいCaptureワークスペース: ソース選択→トリミング→マスキング→ネイティブGPU SLAM→再利用可能なデータセット化。単体動画、複数動画マージ、画像フォルダ、校正済みカメラリグ、デュアル魚眼360°、スティッチ済み正距円筒MP4に対応。GoPro／Insta360／DJIの埋め込みモーションデータ（IMU等）を読む。
- 人物・撮影者のマスキングをトラッキング前に行える。GoPro GP-Log、Sony S-Log3、Panasonic V-Log、DJI D-Log、Apple Log等のログ変換とカスタム3D LUTに対応。
- LiDAR: Tersus MVP-S1のキャプチャフォルダと`.mcap`を開け、LiDAR・IMU・カメラをループクロージャ付きで同時追跡、任意でRTK/GNSS。1.5km屋外ループで軌跡誤差はRTKなし0.45m、RTKあり0.14mとリリース側が報告（独立検証ではない）。
- `--profile lidar`学習プロファイル: 計測面に沿って平たいスプラットを初期化し、深度と法線をメートル単位で教師信号にする。
- 同期マルチカメラ撮影からアニメーションスプラット（4DGS）を学習でき、ビューポート再生・編集、Animated SOG（`.asog`）／Open4DGS（`.trigsbin`）の入出力に対応。
- その他: FastGSでのネイティブ魚眼レンダリング（RTX 4090で3DGUT比1.6〜1.9倍速と報告）、スカイスフィア背景、XGRIDS LCC2インポート、ビューポートの被写界深度・霧、点群読み込み高速化。
- ライセンスはGPLv3以降でソースから無料ビルド可（Windows/Linux）。NVIDIA GPU（compute capability 7.5以上、ドライバ570以上）が必要。macOS Metal／Vulkan学習バックエンドは開発中と報じられている。

### 直前の文脈（2026-12-07の投稿、関連記事経由）

- 「XGRIDS is cooked. Live LiDAR-Inertial SLAM straight into a 5M-splat photorealistic 3D Gaussian Splat. All inside LichtFeld Studio, 100% locally on a single GPU.」という投稿が関連記事に引用されている。ライブLiDAR-慣性SLAMから約500万スプラットの写実的3DGSを単一GPU・ローカルで作るデモで、0.5.5はこのワークフローを本リリースに入れたものと位置づけられる。

## かずの設計との接続

- **再構成**: COLMAPなしのネイティブGPU SLAM（動画・360°・IMU・LiDAR）は、カメラ位置推定とバンドル調整を自前で持つ方向。かずの評価表で弱い「カメラ位置推定・校正・ドリフト・ループクロージャ」に対して、実測の軌跡誤差（1.5kmで0.45m／RTKあり0.14m、ただしリリース側報告）という数値の出し方が参考になる。
- **幾何と安全**: `--profile lidar`のように計測面へ平たいスプラットを置き、深度・法線をメートルで監督する形は、「測れた面は書き換えない／未知だけ補う」というComplete3D車載設計の安全原則と相性がいい。法線マップ・セマンティック・フリースペースを足す際も、計測由来の法線を事実層として分離できる。
- **生成・CG**: 4DGS（同期マルチカメラ→アニメーションスプラット）は、移動するもの全てへの対応と時間的一貫性の参考になる。ただし車載では生成で動体を描き切らず、追跡＋存在範囲・来得る範囲を残す安全区別を維持する。
- **リアルタイム性**: 単一GPU・ローカルでライブSLAM→500万スプラット、魚眼レンダリング高速化、点群読み込み高速化など、つなぎ目を破綻させずに速度を稼ぐ工夫の事例。InstantGSの学習高速化と合わせて、3DGS効率の両輪（学習側／取り込み・表示側）として見られる。
- **実写サンプル**: 頭大仏デモが対象投稿なら、実写写真→3Dシーン化の具体例として、フリー実写サンプルでの検証・デバッグ表示の見せ方の参考になる（対象投稿との同一性は未確認）。

## 出典

- 対象X投稿（本体未確認）: https://x.com/janusch_patas/status/2135829270865883623
- LichtFeld Studio 0.5.5関連記事: https://news.splatman.net/items/lichtfeld-studio-0-5-5-native-slam-lidar-4dgs/
- 同上（Radiance Fields）: https://radiancefields.com/lichtfeld-studio-0-5-5-trains-splats-from-raw-video
- 2026-12-07投稿の引用記事: https://news.splatman.net/items/lichtfeld-studio/
- 公式リポジトリ: https://github.com/MrNeRF/LichtFeld-Studio
- SNS集約検索（AGI Hunt、関連投稿一覧に頭大仏デモの題名）: https://agihunt.info/en/p/1a26b418f8ce5a8106e9efb0fe3

## 未確認

- 対象投稿の本文、添付画像・動画、返信・引用関係はX本体を直接確認できていないため未確認。
- 対象投稿が頭大仏デモ、0.5.5告知、その他のどれかは確定できない。
- 軌跡誤差・速度倍率等の数値はリリース側・関連記事の報告であり、独立実測ではない。
- RTX 3070（VRAM 8GB）での0.5.5の重さ・実用性は未確認。
