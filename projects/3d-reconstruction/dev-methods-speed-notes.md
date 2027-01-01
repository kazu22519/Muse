# 開発手法・高速化メモ（2026-12-25）

## 結論
速く上げる核は、評価表で弱い所を特定→小さく直す→数値で測る、の短いループを並行に回すこと。幾何と安全を落とさず、描画は「描く量を減らす」「CPU-GPU同期を減らす」「変化した所だけ更新する」。

## 調べた手法
- WebSplatter（WebGPU 3DGS）: compute shaderでソートとカリングをGPU側へ。wait-free階層radix sort、不透明度を考慮したカリングで overdraw とメモリを減らし、既存Webビューア比1.2〜4.5倍という著者主張。出典 https://arxiv.org/html/2602.03207v1
- SparseOcc / 疎な占有: 密な3Dボリュームを作らず、疎な表現と疎クエリで占有を出す。RayIoU 34.0、17.3 FPS（A100、著者主張）。出典検索結果経由、論文本文精読は未実施。
- 実時間意味占有（疎畳み込み）: Minkowski Engineの疎畳み込みで20〜30fps級、メモリ1.2GBという著者主張。出典 https://arxiv.org/html/2403.08748v1
- Three.js高速化: InstancedMesh/BatchedMeshでdraw call削減、LOD、frustum culling、BufferGeometry再利用とDynamicDrawUsage、部分更新、pixel ratio上限、renderer.infoで計測。出典 https://threejsresources.com/guides/performance-optimization 、 https://www.mysimulator.uk/content/tutorials/threejs-performance.html

## 今の表示への当てはめ（優先順）
1. 安全区別を固定し、未知霧・生成琥珀・測れた面の3層を描画順と不透明度下限で守る（落としたら不合格）。
2. VBO部分更新: 変化した頂点だけを更新し、全体再生成を避ける。頂点数・更新ms・fps・古さを常時表示。
3. 描く量を減らす: 距離LOD、視錐台外カリング、粒・破片の剪定、遠景は連続面へ寄せる。
4. つなぎ目: 6カメラ重なりはフェザー混合、時刻ずれ補正、壁面に近いカメラ優先。Rは曲率連続。
5. 光・色: sRGB→リニア一度だけ、ACES、PBR+IBL+AOは軽い範囲。白飛び率・面連続率・ちらつきを数値化。
6. 正解率: 占有F1、危険な空き、高さMAEを実写で測る。生成は未知へ足すだけ。

## 未確認
- 上記数値は各著者・記事の主張で、今のブラウザ表示での実測ではない。
- WebGPU computeへの移行可否、実機GPUでのfps、A2D2実画像の投影絵は未確認。
