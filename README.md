# gaoming-trial-form

高名補習班 LINE 裡的三個表單（LIFF）。只有靜態網頁，沒有學生資料。
`main` 一更新，GitHub Pages 就會發佈，家長打開看到的就是新的。

| 檔案 | 表單 |
| --- | --- |
| `index.html` | 預約試聽 |
| `leave.html` | 請假補課 |
| `bind.html` | 家長綁定 |
| `form.css` | 三個表單共用的樣式 |
| `kaoming-round.woff2` | 標題用的圓體字，只包含用得到的字 |
| `img/` | 手繪圖示和校徽，和 LINE 圖文選單同一套 |

## 要改的時候

- 改了 `form.css`，三個 html 裡 `form.css?v=` 後面的數字都要加 1，手機才會拿到新的樣式。
- 顏色都在 `form.css` 最上面的 `:root`。
- 標題（`h1`、`h2`）和黃色按鈕用圓體字。文字換成字型裡沒有的字，那個字會變成手機內建的字體，其他不受影響。
- 開課班級、學期結束日寫在 `index.html` 和 `leave.html` 的 `CLASSES`、`TERM_END`。
- 送到聊天室的文字由 `compose()` 組成，bot 是照這個格式讀的，不要改格式。

字型是 [Chiron GoRound TC](https://github.com/chiron-fonts/chiron-go-round-tc) 的子集，授權見 `kaoming-round.LICENSE.txt`（SIL OFL 1.1）。
