# Blender Skills セットアップガイド（Windows + RTX 3070）

Blender Skills（https://github.com/arjun988/blender-skills）を Claude Code で使って、
Blender のモデルをエージェントに作らせるための手順。

## 全体の仕組み

```
Claude Code（指示・Skills） --MCP--> BlenderMCPアドオン --> Blender（実行）
```

- Skills = 手順書（95個）。blender-director が依頼を専門スキルに振り分ける
- 実行は自分のPCのBlender。スマホからは Remote Control で操作できる

## 1. Claude Pro に加入

- https://claude.ai で Pro（月20ドル、月払い）に加入
- Claude Code は Pro に含まれる。追加料金なし

## 2. Claude Code をインストール（Windows）

PowerShell で：

```powershell
irm https://claude.ai/install.ps1 | iex
```

インストール後、プロジェクトフォルダで起動してログイン：

```powershell
mkdir C:\projects\blender-test
cd C:\projects\blender-test
claude
# 初回はブラウザが開くので claude.ai アカウントでログイン
```

## 3. Blender と uv をインストール

- Blender: https://www.blender.org/download/ （4.x 系）
- uv（MCPサーバー実行用）:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## 4. BlenderMCP アドオンを入れる

1. https://github.com/ahujasid/blender-mcp から `addon.py` をダウンロード
2. Blender → 編集 → プリファレンス → アドオン → インストール → `addon.py` を選択
3. 「BlenderMCP」にチェックを入れて有効化
4. 3Dビューポートで `N` キー → サイドバーの「BlenderMCP」タブ → 「Connect to Claude」

## 5. Blender Skills をプロジェクトに入れる

```powershell
cd C:\projects\blender-test
git clone https://github.com/arjun988/blender-skills.git
Copy-Item -Recurse -Force "blender-skills\.claude\skills" ".claude\skills"
Copy-Item -Force "blender-skills\.mcp.json" ".mcp.json"
```

`.mcp.json` の中身が Blender MCP サーバーを指しているか確認する。
（uvx 経由で blender-mcp を起動する設定になっているはず）

## 6. 動作確認

1. Blender を起動し、BlenderMCP の Connect を押しておく
2. プロジェクトフォルダで `claude` を起動
3. `/mcp` と打って blender サーバーが接続済みか確認
4. 最初の依頼を投げる

## 7. 最初の依頼の例

小さいものから始めるのがおすすめ：

- 「木製の椅子をモデリングして。ゲーム用に5000ポリゴン以下、PBRマテリアル付き」
- 「この写真の部屋を再現して」（reference-image-match スキルが動く）
- 「モジュラー式のホラー廊下キットを作って。フリッカーする蛍光灯付き」

blender-director が自動で hard-surface → uv-workflow → materials →
asset-optimization → export-pipeline のように振り分ける。

## スマホから操作する

PCで `claude remote-control` を実行しておくと、スマホの Claude アプリ
「Code」タブから同じセッションを操作できる（Pro に含まれる）。

## トラブルシューティング

- `/mcp` で blender が出ない → `.mcp.json` がプロジェクト直下にあるか確認、Claude Code を再起動
- 接続できない → Blender 側で Connect を押したか、ポート9876が塞がれていないか
- Skills が効いていない → `.claude/skills` の中に blender-director フォルダがあるか確認
- 枠切れが頻発する → Max（月100ドル、Proの5倍）へのアップグレードを検討

## 再構成プロジェクトとの連携

3DGS / メッシュを Blender に取り込んで、クリーンアップ・ライティング・
レンダリングまで持っていける。archviz、environment-artist、rendering、
lighting スキルが直接効く。
