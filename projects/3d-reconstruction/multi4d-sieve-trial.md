# Multi4D 最小試行手順（NeRF-DS sieve）

作成: 2027-01-01
出典: https://github.com/BatFaceWayne/Multi4D（README確認済み）
前提: かずのPC（RTX 3070、VRAM 8GB）。必要VRAMはREADMEに記載なしで、8GBで収まるか未確認。

## 目的

Multi4Dの再構成だけを最小構成で試す。4Dセグメンテーションは後回し（SAM重み2.4GB、pytorch3dの約30分コンパイル、蒸留約3時間が必要なため）。

sieveを選ぶ理由: NeRF-DSはCOLMAP不要で、初期点群points.npyが同梱されている。

## 1. 環境

検証済み構成はPython 3.11.6、torch 2.5.1+cu121、numpy 1.26.4、mmcv 1.6.0、CUDA 12.1。
拡張はnvccでコンパイルする作り（wheel配布なし）。

```bash
conda create -n multi4d python=3.11 && conda activate multi4d
# venvでも可: python3.11 -m venv multi4d && . multi4d/bin/activate

# mmcv 1.6.0のlegacy setup.py対策。最初に固定する
pip install "setuptools<66" wheel

# CUDAに合ったtorchを先に入れる（CUDA 12.1の例）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# --no-build-isolation必須
pip install --no-build-isolation -r requirements.txt

# CUDAラスタライザとkNN。editable(-e)は使わない
pip install --no-build-isolation submodules/diff-gaussian-rasterization
pip install --no-build-isolation submodules/simple-knn
```

注意:
- numpy<2がrequirements.txtで固定されている（mmcv 1.6.0がnumpy 1.x ABI前提）。
- hybridラスタライザは初回import時にJITコンパイルされ、初回は数分余分にかかる。

## 2. データ

NeRF-DSのシーンを展開する。前処理もCOLMAPも不要。

```
<scene>_novel_view/
├── dataset.json     ids / train_ids / val_ids
├── metadata.json    per-id time_id
├── points.npy       点群（静止層の初期化）
├── camera/<id>.json 画像ごとのカメラ
└── rgb/1x/<id>.png  画像（常時フル解像度で読まれる）
```

## 3. 学習

```bash
python train.py -s data/nerf-ds/sieve_novel_view --port 6019 --expname sieve --configs arguments/nerfds.py --model_path output/sieve
```

- sieveはarguments/nerfds.pyを使う（asだけarguments/nerfds_as.py）。
- 出力: 最良PSNRのチェックポイントが<model_path>/point_cloud/best/に保持され、最終iteration_<N>/も残る。レンダーとdebug_metrics.jsonは--saving_folder（既定./results/）へ。

## 4. 確認すること

- VRAM使用量（8GBで収まるか）。OOMしたら解像度や粒数まわりの設定を下げる方向で調整する。
- 静止層・持続的動的層・一時層の分かれ方。車載表示では一時層を「いない証拠」に使わず未知として透過で残す。
- 学習時間とレンダー速度。

## 未確認

- RTX 3070 8GBでの実測（VRAM・時間・画質）。
- Zfの単眼動画や写真を入れる形ではない（同期した複数カメラ動画前提）。
