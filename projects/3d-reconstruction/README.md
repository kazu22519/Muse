# 三次元再構成プロジェクト

写真から 3D Gaussian Splatting（3DGS）で部屋・屋外を再構成し、
ブラウザのビューアで点群／ボクセル表示する一式。
Windows + RTX 3070（VRAM 8GB）想定。学習は手元の GPU で回す。

## 全体の流れ

1. **撮影** — iPhone で対象をぐるっと撮る（部屋 150〜250 枚、屋外 200〜400 枚）
2. **処理** — COLMAP でカメラ位置を推定し、Nerfstudio（splatfacto）で学習
   （写真の長辺は 1600px に自動縮小、学習は 30,000 イテレーションで 20〜40 分目安）
3. **書き出し** — `pipeline\exports\<名前>\splat.ply` が完成品
4. **表示** — 付属ビューアに splat.ply をドラッグ＆ドロップ

## 読む順番（初心者はこの順で）

1. このファイル（全体像）
2. [capture-guide.md](capture-guide.md) — 撮影手順。精度は撮影でほぼ決まるので最初に読む
3. [pipeline/README.md](pipeline/README.md) — セットアップと実行方法、トラブルシューティング
4. 実行して結果が出たら [viewer/index.html](viewer/index.html) で表示

手動でコマンドを打つ場合の手順や仕組みの理解には、
[セットアップガイド](../your_files/3d-reconstruction-guide/3dgs-setup-guide.md)
も参照。普段はパイプラインのスクリプトで十分。

## クイックスタート

```powershell
cd pipeline

# 初回のみ（仮想環境・PyTorch・Nerfstudio のインストール、COLMAP 確認）
.\setup.ps1

# 写真フォルダ（JPG/PNG。HEIC は JPEG へ変換しておく）を指定して実行
.\run.ps1 -PhotoDir .\photos\room -ProjectName room
```

実行ポリシーで弾かれたら `Set-ExecutionPolicy -Scope Process RemoteSigned`。

終わったら `viewer\index.html` をブラウザで開き、
`pipeline\exports\room\splat.ply` をドラッグ＆ドロップする。
学習中は http://localhost:7007 でも経過を見られる。

## ファイル構成

| パス | 内容 |
|---|---|
| `capture-guide.md` | iPhone 撮影ガイド（部屋・屋外、失敗パターンと対策） |
| `pipeline/setup.ps1` | 初回セットアップ |
| `pipeline/run.ps1` | 縮小 → COLMAP → 学習 → .ply 書き出しの一括実行（VRAM 不足時は解像度を自動で落として再試行） |
| `pipeline/README.md` | パイプラインの使い方・引数・トラブルシューティング |
| `viewer/index.html` | 点群／ボクセル表示ビューア（.ply ドラッグ＆ドロップ、サンプル点群付き） |

実行時に作られるもの（`pipeline\` 配下）:

- `data\<名前>\` — 縮小画像、COLMAP 結果、`transforms.json`、学習ログ
- `outputs\<名前>\splatfacto\<日時>\` — 学習チェックポイント
- `exports\<名前>\splat.ply` — 完成品

## 注意点

- 写真は作業フォルダ（`pipeline\data\` 配下）の外に置く。元の写真は変更されない
- ビューアは Three.js を CDN から読むので、表示にはインターネット接続が必要
- ビューアの表示は点群／ボクセルで、Gaussian Splatting 本来の半透明描画ではない。
  本来の見た目は SuperSplat や Polycam 等で確認する
- モデルが横倒しになる場合は、ビューアのパネルで「軸変換（Z-up → Y-up）」を切り替える
- 鏡・窓・水面・白い無地の壁・空は再構成が崩れる。撮影ガイドの対策を参照

## 次のステップ

1. 学習済み点群をボクセル化して占有（occupancy）表示にする（ビューアに試作あり）
2. 画像セグメンテーション（車・道・建物・人）を点群に投影して意味付け
3. WebGL ビューアで Tesla 風に色分け表示

まずは普通の再構成を1つ完成させてから進めるのがおすすめ。
