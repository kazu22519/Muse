# フリーの実写運転映像データセット（4カメラ相当）

作成: 2026-12-24
目的: 仮想環境の4カメラ表示を、実写の運転映像でも試せるようにする。精度評価とブラウザ表示に使える候補を、ライセンス・容量・入手方法で比べる。

## 結論（本命）

- **まず試すなら nuScenes mini**。6カメラで360度、20秒シーン、miniは約600MB級で小さい。非商用ライセンスなので個人の学習・評価には使えるが、公開・商用は不可。
- **日本の実写なら Japan Open Driving Dataset Sample**。7カメラ、東京、nuScenes形式、サンプル約28.4GB。CC BY-NC-SA 4.0。
- **登録なしで落とせるのは Argoverse 2 Sensor**。7リング＋2ステレオ＝9カメラ、公開S3から取得可能。CC BY-NC-SA 4.0。1ログ約250MBで、必要な分だけ取れる。
- **ライセンスが一番自由なのは comma2k19（MIT）**。ただし前方1カメラのみで、4カメラ相当にはならない。リアルタイム性と姿勢推定の評価には使える。
- Waymoは高品質だがGoogleアカウント登録と非商用契約が必要で、容量も大きい。KITTIは前方ステレオ中心で360度ではない。

## 比較表

| データセット | カメラ数 | ライセンス | 入手方法 | 容量の目安 | 4カメラ相当か |
|---|---:|---|---|---|---|
| nuScenes | 6 | CC BY-NC-SA 4.0＋追加条件、非商用 | 公式サイトでアカウント登録・規約同意後にダウンロード | mini約600MB、trainval一部約75GB、全体約700GB級（出典により差） | はい。6台から4台を選べる |
| Waymo Open Dataset Perception | 5（E2Eは8） | Waymo Dataset License Agreement for Non-Commercial Use | Googleアカウントで登録・規約同意、GCP/ポータルから取得 | セグメント約1GB級、全体は大容量 | はい。ただし後方カメラなし（Perception） |
| KITTI | 4（グレースケール2＋カラー2、前方ステレオ） | CC BY-NC-SA 3.0とされる（要公式確認） | 公式サイト登録・承認後にダウンロード | raw全体180GB、物体検出サブセットは数百MB〜十数GB | 前方のみ。360度ではない |
| Argoverse 2 Sensor | 9（7リング＋2ステレオ） | CC BY-NC-SA 4.0 | 公開S3 `s3://argoverse/datasets/av2/sensor/`、認証不要とされる | 1ログ約250MB、1000ログで約250GB級 | はい。7台から4台を選べる |
| Japan Open Driving Dataset Sample | 7 | CC BY-NC-SA 4.0 | Hugging Faceからダウンロード、全体は申請・承認制 | サンプル約28.4GB、全体約24TB | はい。日本の左側通行 |
| comma2k19 | 1（前方） | MIT | GitHub/Hugging Faceからダウンロード | 全体約100GB、demo約228MB級 | いいえ。前方のみ |

## 各データセット

### nuScenes

- 6カメラ、5レーダー、1 LiDAR、GPS/IMUで360度。1000シーン、各20秒、ボストンとシンガポール。
- カメラは12Hz、1600×900。3Dボックス注釈あり。
- ライセンスはCC BY-NC-SA 4.0＋追加条件で、非商用のみ。商用はMotionalへ連絡。
- ダウンロードはアカウント登録と規約同意が必要。
- ブラウザ表示: miniの1シーン分（6カメラ×20秒）なら、画像を間引いてWeb用に変換すれば表示可能。全体をブラウザに載せるのは容量的に不可。
- 精度評価: 3DボックスとLiDARを正解として、占有F1、危険な空き、見落としを測れる。カメラのみ入力にして、LiDARは評価専用に分けるのが安全原則に合う。

出典: https://www.nuscenes.org/nuscenes ／ https://computervisiononline.com/explains/nuscenes/ ／ https://kesai.eu/py123d/datasets/nuscenes/

### Waymo Open Dataset

- Perceptionは5カメラ＋5 LiDAR、1150シーン、各20秒。E2Eは8カメラで360度。
- ライセンスは非商用契約。Googleアカウント登録と規約同意が必要。
- 取得はポータルまたはGCP。セグメント単位で大きい。
- ブラウザ表示: 1セグメントを変換すれば可能だが、TFRecord/Parquetの変換工程が重い。
- 精度評価: 2D/3Dラベルが豊富で評価には強い。ただし入手の手間と容量が最大。

出典: https://waymo.com/open/about/ ／ https://github.com/waymo-research/waymo-open-dataset ／ https://computervisiononline.com/explains/waymo-open-dataset/

### KITTI

- 前方ステレオ（グレースケール2＋カラー2）、Velodyne LiDAR、GPS/IMU。ドイツ・カールスルーエ。
- raw全体180GB。物体検出などのサブセットは小さい。
- ライセンスはCC BY-NC-SA 3.0とされるが、公式条件は使用前に確認が必要。
- ブラウザ表示: 前方映像の表示と深度・オドメトリ評価には使いやすい。360度表示にはならない。
- 精度評価: ステレオ深度、視覚オドメトリ、物体検出の古典的ベンチマーク。

出典: https://plety.net/about/ai-data-market/kitti-dataset-explained ／ https://computervisiononline.com/explains/kitti/

### Argoverse 2 Sensor

- 7リングカメラ＋2ステレオカメラ、LiDAR、地図、1000ログ、各約20秒。米国6都市。
- カメラは2048×1550、20Hz、360度。LiDARと同期。
- ライセンスはCC BY-NC-SA 4.0。
- 公開S3から認証不要で取得できるとされる。1ログ約250MBで必要な分だけ取れるのが利点。
- ブラウザ表示: 1ログ分を間引けば表示可能。登録不要で試しやすい。
- 精度評価: 3Dボックス、地図、姿勢があり、占有と追跡の評価に使える。

出典: https://www.argoverse.org/av2.html ／ https://arxiv.org/abs/2301.00493 ／ https://kesai.eu/py123d/datasets/av2/

### Japan Open Driving Dataset Sample

- 東京で収集、7カメラ、nuScenes形式、3D注釈あり。顔とナンバープレートは匿名化。
- サンプルはHugging Faceから取得可能、約28.4GB。全体は約111時間・約24TBで申請・承認制。
- ライセンスはCC BY-NC-SA 4.0。
- ブラウザ表示: サンプルから1シーンを切り出せば可能。日本の道路・左側通行で、かずの想定に一番近い。
- 精度評価: nuScenes形式なので既存ツールが使える。

出典: https://tur.ing/en/news/opendataset_2025/ ／ https://huggingface.co/datasets/turing-motors/Japan-Open-Driving-Dataset-Sample/tree/main

### comma2k19

- 前方1カメラ、約33時間、カリフォルニア高速道路。GPS/IMU/CAN付き。
- ライセンスはMITで一番自由。全体約100GB、demoは小さい。
- 4カメラ相当ではないが、姿勢推定とリアルタイム性の評価、公開可能なデモ素材としては有用。

出典: https://huggingface.co/datasets/commaai/comma2k19/blob/main/README.md

## かずの設計との接続

- カメラのみ: 入力はカメラだけにし、LiDAR・レーダー・注釈は評価専用に分ける。測れた事実と生成した想像を混ぜない原則を、実写でも守れる。
- Complete3D: 観測された面／観測された空き／未知の3分類を、実写の遮蔽で検証できる。未知は透過＋ぼかし、生成候補は半透明のまま。
- 安全性: 3DボックスとLiDARを正解にして、いるのにいない表示（false negative）と危険な空き誤りを数値で測れる。
- リアルタイム性: 20秒シーンを実時間再生し、遅延ms、fps、ちらつき、つなぎ目の破綻を測れる。重くなったら見た目を落としてでも破綻させない優先順位を検証できる。
- ブラウザ表示: 1シーン分を画像列＋校正情報に変換して載せる。全体データは載せない。ライセンス上、非商用データの画像を公開ページに載せる場合は再配布条件の確認が必要。個人のローカル表示と公開は分ける。

## 推奨の進め方

1. Argoverse 2の1ログ（約250MB）かnuScenes mini（約600MB級）で、実写4カメラ表示の試作を作る。登録不要のArgoverse 2が最速。
2. 日本の実写で見たい場合はJapan Open Driving Dataset Sampleから1シーンを切り出す。
3. 精度評価はLiDARと3Dボックスを正解にして、占有F1、危険な空き、見落とし、遅延を数値で出す。
4. 公開する場合はMITのcomma2k19か、自前撮影に切り替える。非商用データは公開・商用に使わない。

## 未確認

- 各データセットの最新容量とダウンロード手順の細部は、公式ページのログイン後画面で確認していない。
- KITTIのライセンス表記は出典により3.0/4.0の差があり、公式条件の直接確認が必要。
- 非商用データをブラウザで公開表示する場合の再配布可否は、規約の精読が必要。
- 実際にダウンロードして変換・表示できるかは未検証。
