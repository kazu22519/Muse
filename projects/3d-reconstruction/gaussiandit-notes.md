# GaussianDiT 調査メモ

- リンク: https://github.com/insait-institute/GaussianDiT
- 共有日: 2026-12-26
- 論文: GaussianDiT: 3D Gaussian Scene Generation with Spatial Latent Diffusion（arXiv:2612.02454、2026）
- 組織: INSAIT（＋vivo Mobile Communication）
- 状態: 2026-12-01 論文・コード公開、2026-12-14 事前学習モデル公開（Hugging Face）。既出メモなし（2026-12-26確認）

## つまり何ができるか

室内シーン全体の3DGSを、ノイズから約2秒（H200、1GPU）で生成できる。同じモデルで、部分的に分かっているシーンの補完と、既存シーンの編集もできる。自己回帰型のGaussianGPTより458倍速いと著者は主張する。

## 入力と出力

- 入力（無条件生成）: 部屋の大きさ（例 6.4m × 4.8m × 高さ2.88m）とseed。カメラ画像やテキストが直接の入力ではない。
- 入力（補完）: 既存シーンの一部（既知トークン）を固定し、残りを生成する。編集も同じ仕組み。
- 出力: 標準の3DGS PLYファイル。座標はメートル、z軸が上。色は0次（視点に依存しない色）のみで、角度で変わる反射は持たない。
- 対象は屋内シーンのみ。学習データはARKitScenes、Hypersim、InteriorGS、Matterport3D、Replica、ScanNet、ScanNet++の3DGS再構成7,314シーン（train 6,367 / val 13 / test 934）。

## 仕組み（再構成・生成・CGとのつながり）

1. **GaussianVAE（再構成の圧縮）**: 3DGSシーン全体を、32cmセルごとに512次元の潜在1つへ圧縮する。エンコーダはChorus（PTv3系の3DGS基盤モデル）ベース。デコーダは8cm→4cmの占有を階層的に予測し、4cmセルあたり最大16個のガウスを出す。内容が多い場所ほどプリミティブが増える適応的な密度。
2. **GaussianDiT（生成）**: 潜在グリッド全体に対するflow-matching Transformer。1トークンは64cmブロック（2×2×2セル、8×512潜在＋存在フラグ8）。拡散モデルのDiT（Diffusion Transformer）の系譜で、実装はflow matching。無条件生成と補完を同じネットワークで行い、補完では既知トークンをサンプリング中固定する。
3. **CG表示**: 出力はそのまま3DGSなので、既存の3DGSビューアで描画できる。学習時のレンダリング損失にはgsplatを使用。

数値（論文、test）:
- 再構成: PSNR 19.55、SSIM 0.635、LPIPS 0.452、Chamfer距離×10³ 0.39（GaussianGPTはPSNR 16.86、CD 13.85）
- 無条件生成: COV-CD 64.1%、MMD-CD×10³ 1104、FID 187.9（GaussianGPTはCOV 40.6%、FID 188.3）
- 半分既知の補完: PSNR 14.87、FID 154.0、CD×10³ 163（GaussianGPTはPSNR 11.97、FID 182.2）
- 生成速度: 2.1秒/シーン（H200）。GaussianGPTは無条件952秒、補完340秒。

モデル規模:
- GaussianVAE: 250Mパラメータ
- GaussianDiT-B: 314M（width 1024、depth 16）
- GaussianDiT-L: 606M（width 1280、depth 20）

## かずの核との接続

- **生成の本命方向**: 「測れた所は触らず、未知だけ補う」というComplete3Dの原則と、既知トークン固定の補完がそのまま重なる。空間潜在グリッド（32cmセル）でシーン全体を一度に生成する方式は、占有ネットワークのBEVグリッドと同型の発想で、車載側へ転用するなら「占有潜在を拡散/flowで補う」形が対応する。
- **ただし屋内・静的・安全区別なし**: 屋外の道路、動体、時刻ずれ、未知と生成の区別表示はこのモデルの範囲外。生成結果を「人がいない」断定に使わない安全原則は別途必要。
- **再構成側の学び**: 3DGSをセル潜在へ圧縮し、占有階層から適応的にガウスを復元するVAEは、3DGSの配信・編集・補完の共通表現として使える。色が0次だけなのは見た目の上限になる点に注意。

## ライセンス

- コード: MIT License。
- 学習データセット（SceneSplat-7K、InteriorGS等）とChorus重みはそれぞれ別条件。Chorus事前学習重みはHugging Faceでアクセス申請が必要（VAEをゼロから学習する場合のみ。公開済みGaussianVAE/GaussianDiT重みはHugging Faceから取得可能）。
- 事前学習重みの利用条件は各Hugging Faceリポジトリで要確認（未確認）。

## RTX 3070 8GBで動くか

**未確認。** 根拠と懸念:

- 要件はLinux x86_64、compute capability 8.0以上（Ampere以降）。RTX 3070はAmpere（CC 8.6）なので要件自体は満たし、FlashAttention-2とbf16 autocastもAmpereで動作する。
- ただし公式の動作確認はA100、RTX A6000、H100/H200、RTX PRO 6000 Blackwellのみで、消費者向け8GBカードでの確認はない。
- 重みだけならVAE 250M＋DiT-B 314Mでbf16換算約1.1GB程度だが、活性化メモリ、gsplatのデコード、シーン規模（部屋サイズ）でVRAMが増える。8GBに収まるかは実測が必要。
- 学習はVAE約640 H200 GPU時間、DiT-B約150 H200 GPU時間で、RTX 3070での再学習は現実的でない。推論（小さい部屋、DiT-B）だけ試す価値がある。
- セットアップはconda環境＋Chorusの特定コミット取得＋gsplatのCUDAビルドが必要で、手順の重さも含めて未検証。

## 出典

- GitHub README（2026-12-26取得）: https://github.com/insait-institute/GaussianDiT
