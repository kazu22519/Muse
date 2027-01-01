# communismharuh1 X投稿 調査メモ

作成: 2026年12月25日
きっかけ: X投稿 https://x.com/communismharuh1/status/2135363639309902050?2A=AiV3Vycu6nyZL7jC8rQ&s=46

## 結論（未確定）

**投稿本文・画像・リンク先は直接確認できず、この投稿の内容は未確定。**
X本体はこの調査環境から読めず、投稿IDそのものを検索しても該当する二次記録は見つからなかった。
したがって「何を紹介した投稿か」は断定しない。以下は投稿者と周辺の確認できた範囲だけを分けて残す。

## 確認できたこと

- 投稿IDからの推定日時: 2026年12月22日22:15頃（JST）。Xの投稿ID（Snowflake形式）から逆算した推定で、公式表示の確認ではない。
- 投稿者 @CommunismHaruh1（HaruhI凉宫）は、Agent Skills（Claude Code／Codex等に専門手順を組み込むSkill）を中心に、科学計算・学術研究・CAD/BIM等のオープンソースSkillを紹介する投稿を高頻度で行っているアカウントとして、複数の二次記録に現れる。
  - 例: Autodesk公式Agent Skills（AutoCADプラグイン開発の `acad-dotnet` 等）の紹介（2026年12月16日投稿とされる二次記事）。
  - 例: IFC Skills（IfcOpenShell経由でIFC建築モデルをエージェントが読み・検査・編集するSkill）の紹介（同日投稿とされる二次記事）。
  - 例: Paper Search Pro、SciVisAgentSkills、AtomisticSkills、TRIDENT向けSkill、Zotero Skill、PyMOL連携Skill等の紹介がAI朝刊系の二次記録に残っている。
  - かずが以前送った同アカウントの別投稿（2026年12月24日00:53頃推定）はNVIDIA PhysicsNeMoと公式Agent Skillsの紹介で、調査済み（`~/workspace/3d-reconstruction/physicsnemo-skills-notes.md`）。
- 近い時刻の同アカウント投稿として、2026年12月22日22:25頃（ID逆算推定）にResearchzyの学術研究用Agent Skillsを紹介した投稿がGitHub上の二次記録（the-book-of-ai/sourceのIssue）に残っている。ただし対象投稿（22:15頃）とは別投稿であり、内容が同じとは限らない。

## 未確認・推測と分けること

- 対象投稿が紹介している具体的なプロジェクト名・URL・主張は未確認。投稿者の傾向から「Agent Skill系の紹介である可能性」はあるが、これは推測であり事実として扱わない。
- 投稿に画像・動画が付いていたか、数値主張があったかも未確認。
- 二次記録にある性能数値（例: AtomisticSkillsの成功率74%→92%等）は投稿者・開発側の主張で、こちらでは未検証。

## かずの設計との接続

内容未確定のため、接続は「投稿者の型」から使える範囲に限る。

- スウォーム／開発手法: このアカウントが量産・紹介している型は「専門手順をSkillとして切り出し、エージェントに読ませて実行精度を上げる」もの。かずのスウォーム運用（1体＝1所有範囲、合流ゲート、数値で性能を保つ）に対しては、担当ごとに手順書（Skill）を分けて持たせる設計と同型。特にPhysicsNeMo discover Skillの「覚えるな、発見せよ（記憶からパスを引用せず毎回実物を確認）」「範囲外では棄権する」は、未確定リンクを未確定と明記する今回の扱いとも一致する原則。
- 再構成・生成・CG: IFC Skills（建築モデルの検査）やAutoCAD Skill（図面の集計・パラメトリック部品生成・形状CSV出力）のように、「3Dモデル／図面を推測で語らず、実ファイルに問い合わせて答える」型は、車載表示の安全原則（測れた事実と生成した想像を混ぜない、未知は未知として残す）と通じる。生成側でも、形状を出したら読み戻して検証するループ（化学構造式Skill等の二次記録にも同型あり）が品質ゲートになる。
- 取り入れ方: 個別Skillをそのまま入れる前に、(1) 公式・一次リポジトリか、(2) ライセンス、(3) 手順書が実ファイル確認を強制しているか、(4) 数値主張の検証条件、を確認する。紹介投稿の文面だけで採用しない。

## 出典

- 対象投稿（本文未確認）: https://x.com/communismharuh1/status/2135363639309902050?2A=AiV3Vycu6nyZL7jC8rQ&s=46
- Autodesk Agent Skills二次記事: https://ai.satyajit.si/articles/autodesk-agent-skills
- IFC Skills二次記事: https://ai.satyajit.si/articles/ifc-skills
- AI朝刊 2026年12月12日号（Paper Search Pro等）: https://www.aidekaiketsu.com/editions/2026-12-12
- AI朝刊 2026年12月20日号（AtomisticSkills等）: https://aidekaiketsu.com/editions/2026-12-20
- AI朝刊 2026年12月21日号（Zotero／PyMOL Skill等）: https://aidekaiketsu.com/editions/2026-12-21
- Researchzy二次記録（近い時刻の別投稿）: https://github.com/the-book-of-ai/source/issues/1287
- 既存メモ（同アカウント別投稿）: `~/workspace/3d-reconstruction/physicsnemo-skills-notes.md`
