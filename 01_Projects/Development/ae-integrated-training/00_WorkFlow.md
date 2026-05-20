# Current TODO
## Must
- [ ] ベースラインの理解・動作確認、各評価軸の現状
- [ ] [[01_Projects/Development/ae-integrated-training/Memo/classify追加]]
## Next
- [ ] 
# Flow
- [x] STEP 1: 環境構築
	- [ ] docs/01_setup.md 手順 → make smoke 成功まで
	 (Docker + Azure OpenAI + Langfuse self-host)
- [ ] STEP 2: 最小雛形の動作確認
	- [ ] sample-app/ で make ingest → make eval VARIANT=baseline
	 (6問の starter サブセットで動作を確認)	
- [ ] STEP 3: 改善ループ（メインフェーズ）
	- [ ] 検索基盤の改善（チャンク戦略 / 検索方式）
- [ ] STEP 4: 最終評価
	- [ ] subset_final (88問) で 1〜2 回のみ（コスト保護）
- [ ] STEP 5: 提出物整備
	- [ ] ソースコード一式