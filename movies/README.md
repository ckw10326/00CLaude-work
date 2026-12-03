# 電影紀錄（movies）

這是小華看過、想看、以及查過評價的電影資料。

資料放在公開倉庫 [ckw10326/xuanhua-share](https://github.com/ckw10326/xuanhua-share) 的 `movies/` 資料夾。心得也是公開的。

倉庫網址：<https://github.com/ckw10326/xuanhua-share/tree/master/movies>

## 這個專案在做什麼

把「看過哪些電影」和「查到的評價」放在一起，用一般的表格和文字檔保存。這樣以後自己查方便，要放到網頁上也比較單純。

以前有兩個機器人分開做這件事：一個負責記錄，一個負責分析。以後會合併成同一個機器人來做。現在先把資料和規則整理好。

## 檔案怎麼排

所有路徑都從 `movies/` 算起：

```
movies/
  AGENTS.md              機器人開始前要先讀
  README.md              本說明
  data/
    movies.csv           全部電影的總表（用 Excel 也可開）
    films/
      001.md             每一部電影一個檔，號碼和總表的 id 相同
      002.md
      …
  docs/
    RULES.md             寫檔和更新時的規則
    DECISIONS.md         為什麼這樣做
    skills/
      記錄.md
      分析.md
      發佈.md
```

現在還沒有網頁檔（`index.html`）。等小華先看過這些內容，再做發佈用的頁面。

## 三件工作

### 1. 記錄

小華說看過一部電影、或想看一部電影時，把片名、年份、心得記進總表，並新增或更新對應的 `data/films/00X.md`。

片名不確定時，先記下來再請小華確認。小華親口說的話要原樣保存。

做法見 [docs/skills/記錄.md](docs/skills/記錄.md)。

### 2. 分析

小華要查評價、或想討論一部電影時，先查豆瓣：分數、有多少人評、以及 5 星到 1 星各占多少。再視需要補充其他平台，並把結果寫進該部電影的檔案。

做法見 [docs/skills/分析.md](docs/skills/分析.md)。

### 3. 發佈

資料整理好以後，放到交接資料夾，請 Github大師 推到公開倉庫。索引卡和 WORKLOG 也由 Github大師 更新。

做法見 [docs/skills/發佈.md](docs/skills/發佈.md)。

## 觀看狀態

每一部電影在總表裡有一個觀看狀態，只會是下面三種之一：

- **看過**：小華已經看過
- **待看**：小華想看，但還沒看
- **只查過評分**：只查過評價，還沒確定要不要看

## 誰可以改 GitHub 倉庫

只有 **Github大師** 可以寫入 `xuanhua-share` 倉庫，並更新索引卡和 WORKLOG。其他機器人只準備檔案，經由 `/workspace/share/` 交接。
