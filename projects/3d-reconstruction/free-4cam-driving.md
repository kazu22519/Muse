# 4カメラ以上のフリー実写運転映像

作成: 2026-12-25
目的: かずの4カメラ仮想環境表示を実写で検証する。優先順位は「登録不要・非商用制限なし」→「登録不要・非商用」→「登録あり」。

## 結論

- **登録不要・非商用制限なしで4カメラ以上は、A2D2が本命**。6カメラ360度、CC BY-ND 4.0で商用可、AWSアカウントなしで公開S3から取得可能。ただしND（改変禁止）のため、加工した画像・動画の再配布・公開は制限される。ローカル評価と、出典明記の未加工利用が中心になる。
- **登録不要・非商用ならArgoverse 2 SensorとJapan Open Driving Dataset Sample**。Argoverse 2は9カメラで1ログ約250MBから試せる。Japan Sampleは7カメラ・東京・左側通行だが約28.4GB。
- **登録ありならnuScenes miniとWaymo**。nuScenes miniは6カメラで試しやすいが登録と非商用条件あり。Waymoは5カメラ（E2Eは8）で高品質だがGoogle登録と非商用契約、容量が重い。
- MITのcomma2k19とCC BY 4.0のBoreasはライセンスは自由だが、どちらも前方1カメラ中心で4カメラ以上にはならないため除外。

## 比較表

| 優先 | データセット | カメラ | ライセンス | 登録 | 容量目安 | 入手方法 |
|---|---|---:|---|---|---|---|
| 1 | A2D2 | 6（360度） | CC BY-ND 4.0、商用可、改変配布不可 | 不要 | 全体約2.3TBとされる。個別ファイル・部分取得可 | 公開S3 `s3://audi-autonomous-driving-dataset/`、`aws s3 ls --no-sign-request` |
| 2 | Argoverse 2 Sensor | 9（7リング+2ステレオ） | CC BY-NC-SA 4.0、非商用 | 不要 | 1ログ約250MB、1000ログ | 公開S3 `s3://argoverse/datasets/av2/sensor/` |
| 2 | Japan Open Driving Dataset Sample | 7 | CC BY-NC-SA 4.0、非商用 | サンプルは不要、全体は申請 | サンプル約28.4GB、全体約24TB | Hugging Face `turing-motors/Japan-Open-Driving-Dataset-Sample` |
| 3 | nuScenes mini | 6（360度） | CC BY-NC-SA 4.0+追加条件、非商用 | 必要 | mini約600MB〜4GBと出典差、10シーン | nuscenes.org登録・規約同意後 |
| 3 | Waymo Open Dataset Perception | 5（E2Eは8） | 非商用契約 | Google登録必要 | セグメント約1GB級、全体大容量 | waymo.com/open登録後、ポータル/GCP |

## 各候補

### 1. A2D2（Audi Autonomous Driving Dataset）

- 6カメラ+5 LiDARで360度。注釈フレーム41,277、3Dボックス12,497、連続フレーム392,556（南ドイツ3都市）。顔・ナンバーはぼかし済み。
- CC BY-ND 4.0で商用可。公式は「AWSアカウントなしで自由にアクセス可能」と明記。抽出済みデータは個別ファイルで部分取得でき、巨大アーカイブを解く必要がない。
- 注意: NDのため、切り抜き・変換・重ね描きした派生物を公開配布する形は避ける。ブラウザ公開デモに加工済み実写を載せる用途には向かず、ローカル検証・数値評価・出典付き未加工表示が安全側。
- かずの設計: カメラのみ入力で6台から4台（前・右・後・左相当）を選べる。LiDAR深度とセマンティック/3Dボックスは評価専用に分け、占有F1・危険な空き・見落としを測れる。連続フレームで遅延・ちらつき・つなぎ目も検証できる。

出典: https://a2d2-dataset.github.io / https://arxiv.org/abs/2004.06320v1

### 2. Argoverse 2 Sensor

- 7リング+2ステレオ=9カメラ、LiDAR、地図、1000ログ、各約15〜20秒、米国6都市。
- CC BY-NC-SA 4.0、非商用。公開S3で認証不要、1ログ約250MB。
- かずの設計: 登録なしで最速に実写4カメラ検証を始められる。3Dボックス・姿勢・地図で幾何と安全を数値化できる。公開・商用には使わない。

出典: https://arxiv.org/abs/2301.00493 / https://kesai.eu/py123d/datasets/av2/

### 2. Japan Open Driving Dataset Sample

- 東京、7カメラ（前・前広角・前左・前右・後・後左・後右）、nuScenes形式、20シーン、顔・ナンバー匿名化。
- CC BY-NC-SA 4.0、非商用。サンプル約28.4GBをHugging Faceから取得。全体約111時間・約24TBは申請・承認制。
- かずの設計: 左側通行・日本の道路で想定に一番近い。容量が重いので1シーン切り出し前提。

出典: https://tur.ing/en/news/opendataset_2025/ / https://huggingface.co/datasets/turing-motors/Japan-Open-Driving-Dataset-Sample/tree/main

### 3. nuScenes mini

- 6カメラ360度、LiDAR、レーダー、1000シーン各20秒（miniは10シーン）、ボストンとシンガポール。
- CC BY-NC-SA 4.0+追加条件、非商用。登録と規約同意が必要。
- かずの設計: miniで小さく試せる。容量表記は出典で約600MB〜4GBと差があるため、取得時に公式で確認する。

出典: https://arxiv.org/html/1903.11027v3 / https://kesai.eu/py123d/datasets/nuscenes/

### 3. Waymo Open Dataset

- Perceptionは5カメラ+5 LiDAR、E2Eは8カメラ360度。
- 非商用契約、Google登録必要。セグメント約1GB級。
- かずの設計: ラベル品質は高いが入手と変換が重い。後回しでよい。

出典: https://waymo.com/open/about/ / https://kesai.eu/py123d/datasets/wod_perception/

## 除外（ライセンスは自由だが4カメラ未満）

- comma2k19: MIT、前方1カメラ、約33時間。今のフリー実写サンプルとして継続。
- Boreas: CC BY 4.0、登録不要S3、ただしカメラは5MP前方1台中心（LiDAR・レーダー付き）。季節・天候の頑健性検証には使えるが全周にはならない。

出典: https://registry.opendata.aws/boreas/

## かずの設計との接続・推奨

1. まずA2D2の1シーケンス部分取得で、実写6カメラから4カメラ表示をローカル検証する。入力はカメラのみ、LiDAR・注釈は評価専用。
2. 数値は占有F1、危険な空き誤り、見落とし（いるのにいない）、高さ誤差、遅延ms、fps、ちらつき、面連続率で出す。未知は霧、生成は琥珀半透明、測れた面は書き換えない原則は実写でも維持。
3. 日本の道路感が要る段階でJapan Sampleの1シーンを追加。公開デモに載せる実写は、ND/NC制限を避けるためcomma2k19か自前撮影に分ける。

## 未確認

- A2D2全体容量約2.3TBは二次出典の値で、公式ページで総量は直接確認できていない。部分取得の実容量は取得時に要確認。
- A2D2の加工済み表示を公開する場合のND解釈は、規約精読または専門家確認が必要。ここでは安全側にローカル評価中心とした。
- nuScenes mini容量は出典差あり。実際にダウンロード・変換・表示できるかは未検証。
- 各データセットの最新規約は取得直前に公式で再確認すること。
