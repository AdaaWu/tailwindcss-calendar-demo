# Tailwind CSS 響應式月曆元件教學

![月曆畫面](./img1.png "Calendar Demo")

這是一個使用 `HTML`、`Tailwind CSS` 與原生 `JavaScript (Vanilla JS)` 製作的月曆元件範例。  
你可以用這個專案快速理解：

- 如何渲染月曆日期網格 (Calendar Grid)
- 如何做月份切換 (Month Navigation)
- 如何標示今天日期 (Today Highlight)
- 如何讓版面在手機與桌面都可用 (Responsive Layout)

---

## 1) 你會得到什麼

目前專案只有一個檔案：

- `index.html`：包含結構 (HTML)、樣式 (Tailwind CSS + 少量自訂 CSS)、互動邏輯 (JavaScript)

這種單檔案形式很適合教學與快速原型 (Prototype)。

---

## 2) 快速開始 (Quick Start)

### 方法 A：直接開啟檔案

1. 在檔案總管中找到 `index.html`
2. 用瀏覽器開啟

### 方法 B：用本機伺服器（建議）

在專案資料夾執行：

```bash
python3 -m http.server 5500
```

然後打開：

```text
http://localhost:5500
```

---

## 3) 元件結構導覽

`index.html` 可以分成三塊：

1. **卡片容器 (Card Container)**  
   - 白底、圓角、陰影，包住整個月曆。

2. **月曆標頭 (Header)**  
   - 左右箭頭按鈕切換月份。  
   - 中間顯示「年 + 月」文字。

3. **星期列 + 日期網格 (Week Header + Days Grid)**  
   - 星期固定 7 欄。  
   - 日期用 JavaScript 動態生成成 42 格（6 週 x 7 天）。

---

## 4) 核心邏輯教學

### 4.1 日期狀態 (Date State)

- 用 `currentDate` 保存目前顯示的月份。
- 點擊「上個月 / 下個月」時，透過 `setMonth()` 改變 `currentDate`。

### 4.2 月曆渲染 (renderCalendar)

`renderCalendar()` 每次都會：

1. 計算當月第一天是星期幾  
2. 計算當月總天數  
3. 補齊前一個月尾巴日期（灰色）  
4. 填入當月日期  
5. 補齊下一個月開頭日期（灰色）  
6. 保持總格數固定為 42 格

固定 42 格的好處是版面高度穩定，不會每個月跳動。

### 4.3 日期格樣式 (createDayCell)

`createDayCell()` 依條件決定樣式：

- 其他月份：`text-gray-300`
- 今天：`bg-blue-600 text-white font-bold`
- 本月一般日期：`hover:bg-blue-100`

---

## 5) 為什麼這個寫法好維護

- **資料來源單一 (Single Source of Truth)**：只有 `currentDate` 在控制當前月份。
- **渲染函式集中 (Centralized Rendering)**：所有畫面更新都走 `renderCalendar()`。
- **樣式責任清楚 (Separation of Concerns)**：視覺主要交給 `Tailwind`，邏輯留在 `JavaScript`。

---

## 6) 常見客製化需求

### A. 改成週一當每週第一天

目前是週日開頭（`getDay()` 的 0 代表週日）。  
若要週一起頭，需要調整：

- 星期標頭顯示順序
- `firstDayOfMonth` 的偏移計算

### B. 加入「選取日期」狀態

可新增一個變數，例如 `selectedDate`：

- 點擊日期格時更新 `selectedDate`
- 重新渲染時幫選到的日期加上高亮樣式

### C. 加入活動點 (Event Dot)

可用物件儲存活動資料，例如：

```js
const events = {
  "2026-02-14": [{ title: "情人節聚餐" }],
  "2026-02-28": [{ title: "專案截止" }]
};
```

渲染日期格時，比對日期字串，有資料就加小圓點。

---

## 7) 你可以繼續做的升級

- 新增鍵盤操作 (Keyboard Navigation)
- 新增無障礙屬性 (Accessibility / ARIA) 的互動狀態
- 抽離成可重用元件（例如 Vue / React 版本）
- 把活動資料接上後端 API (Backend API)

---

## 8) 技術清單

- `HTML5`
- `Tailwind CSS`（CDN 載入）
- `Vanilla JavaScript (ES6+)`
- `Intl.DateTimeFormat`（`zh-TW` 在地化顯示）

---

## 9) 授權

此範例可自由修改作為學習與原型用途。
