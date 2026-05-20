```
/   
├── 00_TODO  
│ ├── General.md  
│ └── ReadingQueue.md  
├── 01_Projects  
│ ├── Research  
│ └── Development 
├── 02_Journal 
├── 03_Notes  
├── 04_Inbox  
└── 99_Archive  

```
# 00_TODO
## General
定まった期限がないもの。
これとカレンダーでタスク管理、Journalで記録
```
これとカレンダーでタスク管理、Journalで記録
# Must(最優先)
- [ ] 
# Next(次点)
- [ ] 
# Others(余裕があったら)
- [ ] 
```
## ReadingQueue
読みたい/読んでる本・ドキュメント・ブログ・コード・Webページなどの保管庫
```
# In Queue
## Book

## Paper

## Webページ

# In Progress
```

# 01_Projects
```
Research/  
├── LLM-Agent-System  
├── MultiModal  
└── HCI
Development/  
├── obsidian-plugin  
├── ai-assistant  
└── portfolio
project-name/
├── 00_WorkFlow.md
├── Notes/
├── Memo/
├── README.md  
├── References.md
```
## 00_WorkFlow
TODOベースの作業フロー・作業OS。各Memoにリンクを伸ばしMemoで作業。
```
# CurrentTODO
## Must(優先)
- [ ] 
## Next(+アルファ)
- [ ] 
# Flow
- [ ] STEP 1: 環境構築
	- [ ] docs/01_setup.md 手順 → make smoke 成功まで
	 (Docker + Azure OpenAI + Langfuse self-host)
- [ ] STEP 2: 最小雛形の動作確認
	- [ ] sample-app/ で make ingest → make eval VARIANT=baseline
	 (6問の starter サブセットで動作を確認)	
- [ ] STEP 3: 改善ループ（メインフェーズ）
	- [ ] 検索基盤の改善（チャンク戦略 / 検索方式）
	...
- [ ] STEP 4: 最終評価
	- [ ] subset_final (88問) で 1〜2 回のみ（コスト保護）
- [ ] STEP 5: 提出物整備
	- [ ] ソースコード一式
	...
```
## Notes
開発・研究ノート。重要なノート。TODOベースの細々としたものはMEMOへ。
## MEMO
TODOベースのノート。粒度が細かい。
## README
```
#

# Goal
- MCPベースAgent検証

# Points

# Links
- GitHub
- Figma
- Docs

# Related
- [[Agent Memory]]
- [[MCP Architecture]]
```
READMEは概要
## References
引用
# 02_Journal
## Daily
1日1ページ。作業ログと気付き・所感
```
# {{date:YYYY-MM-DD ddd}}

## Log

## Thoughts

## Next day TODO
```
## Weekly
```
# Week {{date:gggg-[W]ww}}
## Log

## Thoughts

## Next week TODO
```
# 03_Inbox
雑なメモなど。その他枠。
# 04_Notes
長く保存・日常的に重要なもの
- 設計思想
- 生き方
- 人生方針
# 99_Archive
終了したものを保存した知識スタック