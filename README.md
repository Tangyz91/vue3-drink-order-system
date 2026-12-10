# 🧋 Breeze Tea 蔚藍手搖飲點單系統

Week 10 網頁程式設計實作作業（使用 pnpm + Vite + Vue 3 SFC + Bootstrap 5.3 開發）。

## 📸 網頁畫面預覽
<img width="1896" height="872" alt="螢幕擷取畫面 2026-12-10 225030" src="https://github.com/user-attachments/assets/0fd1dfd3-7e0a-43b3-8c77-7d2b953c1472" />
<img width="1895" height="832" alt="螢幕擷取畫面 2026-12-10 225053" src="https://github.com/user-attachments/assets/5a35d76e-8b11-4b07-9121-0ccb2bc677f1" />

## ✨ 實作功能亮點
* **基本核心功能**：表單雙向綁定（`v-model` 含 `.trim` 與 `.number`）、動態清單渲染（`v-for` + `:key`）、無訂單空狀態提示（`v-if`）、滿 200 元免運高亮（`:class`）、即時計算總杯數與總金額（`computed`）、自動同步存檔至 `localStorage`（`watch` 深度監聽）。
* **其他進階項目**：Vue 3.5 `useTemplateRef()` 送出後自動 Focus 回訂購人輸入框、Bootstrap 5.3 RWD 響應式夏日淺藍介面、搜尋與甜度篩選、一鍵清空與立即結帳提示、加入購物車拋物線飛入動畫。

## 🚀 本地啟動方式
```bash
pnpm install
pnpm dev
