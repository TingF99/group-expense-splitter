# 群體分帳結清系統（Group Expense Splitter）

解決朋友聚餐或出遊時多人輪流代墊、帳目混亂的問題。系統自動計算每人淨餘額，透過**最大堆積＋最小堆積**算出最簡轉帳結清步驟，支援**雙堆疊 Undo / Redo 復原**與**雜湊表 $O(1)$ 消費編號查詢**，並使用 `localStorage` 保存資料。

## 網址
- **網頁體驗網址**：https://tingf99.github.io/group-expense-splitter/
- **GitHub Repo**：https://github.com/TingF99/group-expense-splitter

## 執行方式
純前端實作，不需安裝任何套件或設定 API Key：
1. **線上開啟**：直接前往上方 GitHub Pages 網址。
2. **本機開啟**：下載專案後，雙擊 `index.html` 用瀏覽器開啟即可使用。
3. 可點擊右上角「載入範例群組」快速查看 4 位成員、4 筆消費的分帳與結清結果。

## 資料結構說明與選用理由

### 1. 最大堆積（Max-Heap）＋ 最小堆積（Min-Heap）：`BinaryHeap`
- **存什麼**：`maxHeap` 存所有淨餘額為正的債權人（應收最多在頂端）；`minHeap` 存所有淨餘額為負的債務人（應付最多、數值最小在頂端）。
- **為什麼這樣選**：每次只需配對「應收最多」與「應付最多」的人進行抵消，把剩餘差額放回堆積，直到兩個堆積皆空。若用陣列每輪重排序需 $O(n^2 \log n)$，改用雙堆積每次 `pop` / `push` 為 $O(\log n)$，最多只需 $n - 1$ 筆轉帳就能結清（範例資料可從原始 11 筆債權壓縮成 3 筆轉帳）。
- **複雜度**：建立與結清整體為 $O(n \log n)$。

### 2. 雙堆疊（Two Stacks）：`undoStack` / `redoStack`
- **存什麼**：每次新增/移除成員、新增/刪除消費或批次重置的動作指令物件（包含復原與重做所需資料）。
- **為什麼這樣選**：操作歷史符合後進先出（LIFO）原則。執行新動作時 `undoStack.push()` 並清空 `redoStack`；按 Undo 時從 `undoStack` 彈出並推入 `redoStack`；按 Redo 則反向操作。
- **複雜度**：`push` / `pop` / `peek` 皆為 $O(1)$；單筆消費餘額還原為 $O(k)$（$k$ 為該筆分攤人數）。

### 3. 雜湊表（Hash Table / JavaScript `Map`）：`membersById`、`expensesById`、`balanceMap`
- **存什麼**：分別以成員編號（如 `M01`）與消費編號（如 `E0001`）作為 key，快速對應成員資訊、完整消費紀錄與每人即時淨餘額。
- **為什麼這樣選**：查詢特定消費編號、新增消費更新餘額、檢查成員是否仍有帳目關聯時，都能直接定位而不必從頭掃描所有紀錄。
- **複雜度**：依編號查詢與單一成員餘額讀寫平均皆為 $O(1)$。

## 實作截圖
1. 載入範例群組與結清結果：`screenshots/01-demo.png`
   ![demo](screenshots/01-demo.png)
2. 消費編號查詢（Map O(1)）與查無資料提示：`screenshots/02-lookup.png`
   ![lookup](screenshots/02-lookup.png)
3. Undo / Redo 復原測試：`screenshots/03-undo.png`
   ![undo](screenshots/03-undo.png)
4. 餘數精準分配與邊界驗證（總和校驗為 0）：`screenshots/04-edge.png`
   ![edge](screenshots/04-edge.png)

## AI 協作說明與心得
- **AI 協作分工**：本專案的 HTML/CSS/JS 介面骨架、`BinaryHeap`／`Stack` 實作初稿與文件架構由 AI 協助產生；我負責本機與 GitHub Pages 部署、實際操作測試、截圖驗證以及下方心得撰寫。
- **遇到什麼問題與怎麼解決（自行填寫）**：
  （請在這裡用自己的話寫 100～200 字，例如：測試時發現的金額除不盡餘數怎麼驗算、GitHub Pages 開啟與推上倉庫時遇到的問題、對 Heap＋Stack＋Map 的體會。）