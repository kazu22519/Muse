# Tesla UVE 仕様確認（スウォーム担当）

調査日: 2026-12-25。原則: 公開物の存在・文言は「事実」、Tesla/Musk の技術・性能説明は「主張」、解説記事の補完は「推測」として分ける。

## 結論

- **UVE = Tesla Universal Vision Encoder**。担当指示の「Unified Vector Encoding」、既存メモ `bev-foundation-uve-notes.md` の「Unified Vectorized Environment」という展開は、今回の検索では公開情報に見つからなかった。正式名として使わない。
- UVE は FSD (Supervised) v15 の視覚エンコーダを指す名称で、出典は Musk の 2026-11-22 の X 投稿（引用・報道で複数一致）。v15 リリースノート自体は「UVE」とは書かず、共有される upgraded vision encoder とだけ書く。
- **論文・公式技術文書・公開コード・公開重みは今回の検索で確認できなかった。** 第三者が再現・検証できる仕様書はない、が正確な言い方。「存在しない」とは断定しない。

## 事実（公開物で確認できること）

- FSD v15.0.1 は 2026-11-21 に限定配信が始まったと複数報道が一致。リリースノート転載（2026.38.6.12 に v15.0.1 / v15.0.2 分を収録）の文言として確認できるのは次の範囲まで:
  - 新しい vision encoder が FSD / Robotaxi / Optimus で共有される
  - 数百万本のインターネット動画で学習した
  - critical intervention rate が 25x 改善した（下記のとおり主張）
  - Reality View が明示的なモデル信号を単一の end-to-end 可視化に置き換え、総計算量は減った
  - Reality View は車両上方に置いた任意の仮想カメラからの生成可視化を連続表示する
- Musk の X 投稿が UVE の名称・18Hz・下流モデル規模の出典であること自体は、引用する複数記事で一致する。

## 主張（Tesla / Musk の説明。独立検証なし）

| 項目 | 主張内容 | 出典 |
|---|---|---|
| 役割 | カメラ映像から特徴列を作る共有エンコーダ。直近の特徴列が運転行動モデルの入力になる | Musk X 2026-11-22 |
| 分岐 | 同じ UVE 特徴から分岐し、約3Bパラメータの運転モデルと、約1Bパラメータの表示生成モデル（conditional mean-flow / diffusion と両方の呼称）が使う | Musk X |
| 更新周期 | UVE フレーム 18Hz。表示は8枚塊を36fps・UI解像度で生成し、作業を4サイクルに分散（=約0.22秒塊） | Musk X |
| 計算資源 | 表示生成は AI4 の TRIP エンジン 1/2 基分。TRIP は INT8 中心で softmax は28ステップでエミュレート | Musk X |
| 遅延改善見込み | 拡散トランスフォーマーの層間に新しい UVE 特徴を差し込み、遅延を約35%削減できる見込み（未実施の計画として語られている） | Musk X |
| 学習 | 数百万本のインターネット動画で学習し、汎化とデータ効率が改善 | リリースノート |
| 性能 | critical intervention rate 25x 改善。基準値・定義・生データ未公表のため検証不可 | リリースノート |
| 世界モデル | 前年から合成データ生成用のほぼピクセル完全な世界モデルを持ち、車載表示モデルはその小型版 | Musk X |

注意: 表示モデルは同じ投稿で mean-flow とも diffusion とも呼ばれており、方式の厳密な分類はこの発言だけでは確定しない。関連する公開研究として MeanFlow（Geng et al., arXiv:2505.13447, NeurIPS 2025）があるが、これは Tesla の UVE 論文ではない。

## 推測（二次解説の補完。仕様として扱わない）

以下は AsiaICT 等の解説記事が書く細部で、リリースノートにも Musk 投稿にも含まれない。根拠が示されていないため未確認:

- 入力に自車運動状態を含む、正面カメラ5MP等の入力内訳
- 出力が時空間特徴トークン列で、深度・物体輪郭・遮蔽中の歩行者軌跡まで符号化している
- 占有グリッド／3Dボックスを廃し高次元潜在空間に圧縮する、という内部表現の説明
- 運転モデルが Autoshift・ナビゲーションまで出す等の下流内訳

## 未確認（未公表）

- UVE 自体のパラメータ数（下流の約3B／約1Bに含まれるか別枠かも不明）
- アーキテクチャ（ViT / CNN / ハイブリッド、層数、隠れ次元、量子化方式）
- 特徴表現の形（トークン数・次元・空間配置、BEV格子か否か、占有ネットワークとの関係）
- 入力仕様（カメラ台数・解像度・時系列長、自車状態入力の有無）。18Hzは特徴更新の主張値
- 学習目的・損失・データ混合比（インターネット動画と車隊データの比率）、世界モデルとの関係（蒸留か共同学習か）
- 25x の定義・基準・測定条件と独立検証
- HW3 車両への提供可否、Optimus 側で同一重みか同系統か

## 公開物・出典

一次に近いもの（転載・引用経由）:
- FSD v15 リリースノート転載: https://www.fsddb.com/release-notes/2026.38.6.12
- Musk X 投稿の引用と分析（論文なしと明記）: https://rancheng.github.io/no-game-engine/
- Musk 発言の報道: https://wccftech.com/tesla-is-running-a-1-billion-parameter-ai-model-inside-its-cars-to-generate-real-time-visuals-at-36-fps/amp/

二次解説（推測を含む）:
- https://blog.mpdev.dev/en/artigo/tesla-fsd-v15-reality-view-vision-encoder-2026-11-24
- https://www.asiaict.com/icv/22912.html

関連メモ: `uve-spec-check-2027-01-05.md`（同日調査の詳細版）、`bev-foundation-uve-notes.md`（UVE の名称展開は本メモで訂正）。
