# News from Google「70 of our most helpful tips and prompts of 2026」調査メモ

- 元リンク: https://x.com/newsfromgoogle/status/2135763894199050439?Yg=dRGLp_966oENnH17hs8&s=46
- 共有日時: 2026-12-26 01:52 JST
- 投稿推定日時: 2026-12-24 00:46 JST（status IDのsnowflake時刻から推定）
- **X本体は直接未確認のため、内容は未確定。** 以下は、同一status/article IDとメディアIDを含む二次転載（OnlinesTool、Source: @NewsFromGoogle on X, published 2026-12-23）で確認した内容であり、Google公式の主張として扱う。数値・提供条件は独立検証していない。
- 二次情報: https://onlinestool.com/blog/70-of-our-most-helpful-tips-and-prompts-of-2026

## つまり何か

2026年にGoogleが紹介した、Geminiモデル、SearchのAI Mode、Ask Maps、Chrome内Geminiなどの使い方70件を1本のX記事にまとめた年末総集編。単一の新発表ではなく、既存機能のカタログ。仕事・学習・コーディング・旅行・買い物・写真・安全まで横断する。

## かずの関心に刺さる項目

- **23. 対話内のインタラクティブ3Dモデル／シミュレーション**: 月の満ち欠け、回転する分子、物理シミュレーションなどを、回せるモデルとしてチャット内に出す。レンズ内部・折り紙・コーヒーのような「触って理解する表示」と同じ方向。
- **27. Google Antigravity**: デスクトップ／CLIでコーディング・テスト・マルチエージェント。対象プランではRemote AgentsがクラウドVMで独立実行し、モバイル／ブラウザから非同期確認、テスト通過とPRまで。`/swarm` で並列エージェントを分離ワークスペースに分け、編集の衝突を避ける。かずのスウォーム運用と直接つながる。
- **28. 手描きスケッチ→動くアプリ（Gemini Canvas）**: 紙のモックを撮って「Can you code this app?」で対話型Webアプリ化し、色や機能をその場で編集。
- **29. Google AI Studio**: プロンプトからWeb／Androidネイティブ（Kotlin + Jetpack Compose）アプリ、FirebaseでDB・認証、ブラウザ内Android Emulatorでプレビュー、対象者はGoogle Cloudへ無償デプロイ可と主張。
- **30. Project Genie**: テキストや写真から対話型世界を生成し、Nano Banana 3で世界とキャラクターを調整して一人称／三人称でリアルタイム探索。世界モデル／生成の軸。
- **31. Gemini Docs MCP + Agent Skills**: 学習カットオフによる古いGemini APIコード生成を、ライブ文書接続とベストプラクティス指示で抑える。2026年4月のGoogle社内評価で、併用時は合格率96.3%、正答あたりトークン63%減と主張（著者主張、独立検証なし）。
- **33. Gemma 4（Apache 2.0）**: E2B/E4Bはスマホ・Raspberry Pi等のエッジ、12Bは16GB VRAM／ユニファイドメモリのノートPC、量子化26B MoE／31BはコンシューマGPUでネイティブ実行と主張。RTX 3070 8GBで実際にどこまで回るかは未確認。
- **12. Gemini Liveのカメラ**: スマホを向けて手順を聞く、画面共有、店内スキャンからリスト化や比較表化。カメラで世界を見て行動する入口。
- **49. Intelligent Eyewear**: 70言語超のライブ翻訳を耳へ、音声でMapsの徒歩・自転車・車案内。表示が身体に近づく流れ（画面→AR→眼鏡）の一段。
- **51〜53. Ask Maps／Maps内Gemini**: 3億件の場所データに基づく複雑な質問、保存リスト検索、運転・徒歩・自転車中のハンズフリー質問とETA共有。
- **9. Google Vids + Omni 1.2**: Gemini Omni 1.2 Flashで長尺・高品質AI動画、精密編集、1080pアップスケール。2027-01-31まで月4本→25本へ増量と主張。
- **60〜61. Nano Banana 3**: Personal Intelligence接続で自分の写真・好みを踏まえた画像生成、画像の一部だけ（ジャケット・看板・商品）を他を保ったまま変更、hex指定の色替え、透明背景ステッカー。
- **6. Skills in Chrome / 15. auto browse / 16. Gemini agent / 19. AI Modeの継続監視**: プロンプトを1クリックSkill化、ブラウザ作業の委任（機微な手順は確認を挟む）、背景タスクと承認、チケット・価格などの継続チェックと通知。

## 読み方・注意

- 70件は「できるようになったこと」の棚卸しであり、精度・速度・提供地域・料金・日本語対応は項目ごとに未確認。特に96.3%やGemma 4の実行条件はGoogleの主張。
- かずの軸では、Antigravityの `/swarm` とRemote Agents、対話内3Dシミュレーション、Project Genie、眼鏡＋Mapsが、再構成・生成・CG→運転・ロボット・宇宙→電脳化の流れに接続する。
- 毎日報告で使う場合は、新着ではなく2026年のGoogle製品カタログとして位置づけ、個別項目は公式ブログで裏取りしてから扱う。
