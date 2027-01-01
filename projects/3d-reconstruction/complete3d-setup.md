# Complete3D セットアップメモ（2026-12-24確認）

論文: Complete3D: Unified 3D Scene Reconstruction and Completion（arXiv:2612.03578、2026-12-02、査読前）
プロジェクトページ: https://complete-3d.github.io/
コード: https://github.com/Ziruiwang409/Complete3D （推論コードと2つの応用が公開済み、学習コードは後日）
重み: Hugging Face `wwwwzr409/complete3d`（MITライセンス）

## 構成
3段階のフローモデル（各1.3B、bf16）:
1. Sparse structure: 画像・点群・レイアウト → 粗い構造
2. Geometry: 画像・点群・構造 → 形
3. Appearance: 画像・形・投影色 → テクスチャ
初回実行で追加ダウンロード: DINOv3 ViT-L/16、TRELLIS-image-large、TRELLIS.2-4B

## 入手
```powershell
git clone https://github.com/Ziruiwang409/Complete3D.git --recursive
# READMEのインストール手順に従う
python batch_reconstruct_scene.py --dataset scannetpp --pretrained wwwwzr409/complete3d
```
入力形式・画像からの点群推定・部分スキャン補完の手順はリポジトリのREADMEが正。

## RTX 3070（VRAM 8GB）での見通し
- 1.3B×3＋TRELLIS.2-4B＋DINOv3-Lの組み合わせで、同時ロードは8GBに収まらない可能性が高い。
- 試す順番: (1) READMEにVRAM要件・オフロード設定があるか確認 (2) 段階ごとにモデルを解放する実行か確認 (3) bf16のまま、入力ビュー数を8枚以下から始める (4) OOMならCPUオフロードや解像度512→下げる設定を探す。
- 実行はかずのPC側。エラーが出たらメッセージを共有してもらって一緒に直す。

## 注意
- 数値（GenRecon比22.6%/44.4%改善）は著者主張・査読前。
- 入力は姿勢付き画像＋部分点群（実測でも画像から推定でも可）。点群推定はVGGT-Ω想定。
