# 客戶開發與成交溝通助手

> 不只是複製話術，更要看懂「為什麼這樣問」，讓對話自然往下走。

一個**單檔 HTML** 的客戶溝通小工具，適合任何需要開發客戶、介紹產品或服務、跟進成交的人（自媒體經營者、教練、顧問、業務等）。不需要安裝、不需要伺服器、不需要註冊，下載後用瀏覽器打開就能用，手機與電腦都支援。

> **這是範例版。** 檔案內附的是精簡的示範內容（4 個情境、6 組問句），重點在工具本身。你可以把內容換成自己行業的問句與回覆，做法見下方「如何客製化內容」。

**線上試用：** `https://<你的 GitHub 帳號>.github.io/<repo 名稱>/`（啟用 GitHub Pages 後把網址填在這裡）

---

## 功能

| 分頁 | 說明 |
|---|---|
| 情境分類 | 依情境整理問句，每組包含：問句、自然口語的回覆範例、可延伸的下一個問題、為什麼這樣溝通、不建議的表達 |
| 對話助手 | 輸入客戶剛剛說了什麼，依關鍵字判斷情境並推薦回覆，同時記錄到該客戶的對話紀錄 |
| 問句庫 | 依對話階段整理的單句問題，一鍵複製 |
| 我的收藏 | 收藏常用的問句與回覆 |
| 客戶紀錄 | 記錄客戶稱呼、產業、階段、目標、下次追蹤日、邀約時間，可匯出 Excel 或 CSV |

另外有關鍵字搜尋，可同時搜尋所有情境與問句。

## 如何使用

1. 下載 `index.html`
2. 用瀏覽器（Chrome、Safari、Edge 等）直接開啟

## 資料與隱私

- 所有收藏與客戶紀錄只存在**你自己的瀏覽器**（localStorage），不會上傳到任何伺服器。
- 清除瀏覽器資料或換瀏覽器、換裝置，紀錄就不會跟著走，建議定期用「匯出」備份。
- 匯出 Excel 會從網路載入 SheetJS；沒有網路時請使用「匯出 CSV」。
- 「🤖 AI 理解並建議」按鈕只會在 Claude 的執行環境中出現；在一般瀏覽器中不會顯示，其餘功能不受影響。

## 如何客製化內容

用文字編輯器打開 `index.html`，找到檔案內的三個資料區塊：

- `D`：情境資料（情境分類與對話助手使用）
- `QL`：問句庫
- `KW`：關鍵字清單（對話助手用來判斷情境）

`D` 裡每個情境的格式：

```js
{
  t: "情境名稱",
  d: "簡述",
  i: [
    {
      q: "問句",
      r: "自然口語的回覆範例",
      n: "可延伸的下一個問題",
      w: "為什麼這樣溝通",
      x: "不建議的表達"
    }
  ]
}
```

注意：`KW` 的順序要和 `D` 的情境順序一一對應。新增第 5 個情境時，也要在 `KW` 的第 5 個位置加入對應的關鍵字。

## 回饋與貢獻

歡迎透過 Issues 回報問題、提出建議，或用 Pull Request 分享不同行業的情境與問句範例。

## 授權

MIT License，詳見 [LICENSE](LICENSE)。

---

# Client Outreach & Closing Conversation Assistant

A single-file HTML tool (Traditional Chinese) for anyone who finds clients and sells products or services. It lets you browse questions and natural reply examples, explains why each approach works and what to avoid, and keeps simple client records. No install, server, or login: download `index.html` and open it in a browser. It works on mobile and desktop.

**This is a sample version.** It ships with a small set of example content (4 scenarios, 6 question sets) so you can focus on the tool itself and replace the content with your own industry's questions and replies.

**Features:** scenario categories, a conversation helper with keyword-based reply suggestions, a question bank with one-click copy, favorites, client records with Excel/CSV export, and keyword search.

**Privacy:** favorites and client records are stored only in your browser's localStorage and are never uploaded. Back up regularly with the export button. Excel export loads SheetJS from a CDN; use CSV export when offline. The AI button appears only inside Claude's runtime.

**Customize:** edit the `D` (scenarios), `QL` (question bank), and `KW` (keywords) blocks inside `index.html`. Keep the order of `KW` aligned with `D`.

**License:** MIT.
