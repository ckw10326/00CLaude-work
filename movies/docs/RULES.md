# 規則

這些檔案屬於公開倉庫 [ckw10326/xuanhua-share](https://github.com/ckw10326/xuanhua-share) 的 `movies/` 資料夾。下面寫的路徑，都從 `movies/` 算起。

更完整的背景請看 [DECISIONS.md](DECISIONS.md)。機器人開始前請先讀根目錄的 [AGENTS.md](../AGENTS.md)。

## 資料放哪裡

| 東西 | 位置 |
|---|---|
| 總表 | `data/movies.csv` |
| 單部電影的說明 | `data/films/001.md`、`002.md`……（三位數字，和總表的 id 相同） |
| 本規則 | `docs/RULES.md` |
| 重要決定 | `docs/DECISIONS.md` |
| 三件工作的做法 | `docs/skills/記錄.md`、`分析.md`、`發佈.md` |

不要新增 SQLite 或其他資料庫檔（不要有 `.db`）。正式資料就是 CSV 加上 Markdown。

交接給 Github大師 時，把要上庫的內容放到 `/workspace/share/`（做法見 [skills/發佈.md](skills/發佈.md)）。不要自己推 `xuanhua-share`。

## 總表有哪些欄

`data/movies.csv` 用 UTF-8，並加上 BOM，方便用 Excel 打開。請保留這些欄，不要隨便改名：

- `id`：流水號，對應 `data/films/00X.md`
- `title_zh`：中文片名
- `original_user_title`：小華當初口述的名字（可能有口誤，要留下來）
- `title_original`：原文片名
- `title_en`：英文片名
- `year`：年份
- `director`：導演
- `taiwan_release_date`：台灣上映日
- `status`：片名是否已確認（例如「已確認」）
- `watch_status`：觀看狀態，只能是下面三種之一
- `personal_review`：小華的心得（原話）
- `user_recollection`：小華的劇情回憶（原話）
- `douban_score`、`douban_count`、`douban_url`：豆瓣分數、評分人數、頁面網址
- `other_ratings`：其他平台的分數
- `rating_lookup_date`：查評價的日期
- `recorded_date`：記入清單的日期
- `watched_date`：實際觀看日期（不知道就留空，不要拿記錄日期來填）
- `notes`：機器人補充的說明
- `sources`：來源網址

新增一部電影時，總表要有一列，也要有一個對應的 Markdown 檔。兩邊的 id、片名、年份、觀看狀態、心得和回憶必須一致。

## 觀看狀態（只能用這三個）

- **看過**：小華已經看過
- **待看**：小華想看，還沒看
- **只查過評分**：只查過評價，還沒確定要不要看

不要自己發明第四種狀態。若小華後來改變想法，再改這一欄，並在該片的「機器人補充」裡註明是哪一天改的。

## 小華的話和機器人的話要分開

- `personal_review`（我的心得）和 `user_recollection`（我的回憶）只能放小華親口說的話，一個字都不能改。
- 機器人查到的年份、導演、劇情簡介、評價，放在 Markdown 的「機器人補充」「評分與來源」，以及總表的 `notes`、`sources`、評分欄。
- 不要把推測寫成小華說過的話。不知道就留空。

## 不要放進倉庫的東西

- 豆瓣留言的原始檔、短評整包，例如 `c_hot.json`、`d_*.json`
- 從別的網站整頁存下來的檔，例如 `eiga.html`
- 豆瓣網友的帳號編號、所在地資訊，或可辨識出特定網友的個資
- 密碼、金鑰、私人網址、登入資訊
- 資料庫檔（`.db`）
- 備份資料夾、內部合併報告（這些只留在工作機，不上庫）

公開倉庫裡可以放小華自己的心得，以及整理過的評分、優缺點和來源連結。不要把網友留言逐字搬上來。

## 其他

- 用繁體中文寫說明和補充。
- 查評價時，分數要寫清是 5 分制還是 10 分制。
- 同一部電影只留一列，不要重複新增。
