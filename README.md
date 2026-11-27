# mgb-model-list

會議金魚腦（一個 Mac 會議記錄 app）可以讀的 Claude 模型清單：每個模型的名稱、版本與可以用的力度。app 只在使用者按「更新模型清單」時下載這個檔，不會上傳任何東西到這裡。

- `v1/claude-models.json`：格式版本 1。欄位：`formatVersion`（整數）、`listDate`（`YYYY-MM-DD`）、`models`（每一項有 `id`、`name`、`version`、`efforts`）。
- 之後若要改格式，會放在另一個資料夾（例如 `v2/`）；`v1/` 照舊留給舊版 app。
