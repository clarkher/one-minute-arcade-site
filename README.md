# 一分鐘遊樂場 支援站

https://clarkher.github.io/one-minute-arcade-site/

- `index / privacy / terms / contact`：App Store 要的支援網址與隱私權政策。
- `catalog.json`：**App 大廳的上下架設定**。改完 push，GitHub Pages 約 1 分鐘生效，使用者下次回到 App 就看到。

## catalog.json 怎麼改

| 欄位 | 意思 | 沒寫的話 |
|---|---|---|
| `id` | 遊戲 id（App 內 `GameManifest.id`） | 這筆略過 |
| `enabled` | `false` = 從大廳收起來 | `true` |
| `order` | 大廳排序，小的在前 | 排在有寫的後面 |
| `isNew` | 卡片顯示「新」 | `false` |

- App 裡有、這裡沒寫的遊戲：**照樣上架、排最後**。
- 這裡寫了、App 裡沒有的 id：忽略。**遠端不能變出遊戲。**
- JSON 壞掉：App 沿用上一份成功的設定；從沒成功過就全部上架。

## App Review 2.5.2 紅線

這份檔案只能開關、排序、標新「已經跟著 App 版本送審過」的遊戲。
**不准放任何程式碼、網頁遊戲、腳本或下載連結。** 新遊戲一律跟新版本送審。
