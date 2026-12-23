# 🐉 標準龍教練手機工具箱（Dragon Boat Tools）

專為 **標準龍／中龍（20 名槳手＋1 鼓手＋1 舵手）** 設計的手機優先離線 PWA 工具箱，零外部依賴，支援加入主畫面於碼頭離線使用。

## 📱 線上使用（GitHub Pages）

- **工具箱首頁**：https://kg113221-dev.github.io/dragon-boat-tools/
- **📝 每日訓練出席與數據記錄（中龍 22 席下拉點名）**：https://kg113221-dev.github.io/dragon-boat-tools/training-log.html
- **🛶 標準龍排艇位與配重平衡器**：https://kg113221-dev.github.io/dragon-boat-tools/seating-balancer.html
- **⏱️ 賽季訓練課表與槳頻規劃器**：https://kg113221-dev.github.io/dragon-boat-tools/training-planner.html

## ✨ 主要功能

1. **每日訓練出席與數據記錄（`training-log.html`）**
   - 中龍 22 席（鼓手＋10 排左／右舷＋舵手）船體下拉選單點名，選位自動轉為出席紀錄
   - 支援「複製上一課陣容」、匯入排位器陣容、錯邊警示、遲到標記與岸上請假名單
   - 記錄每組人數、組數、距離、時間、槳數與槳頻（SPM），自動換算 500m 配速、船速及每槳走距（DPS）
   - 內建現場秒錶＋拍槳測頻（Tap SPM）、出席率排行榜、WhatsApp 總結與 CSV / JSON 匯出備份
2. **排艇位與配重平衡器（`seating-balancer.html`）**
   - 22 席拖拉及觸控點擊換位，錯邊黃色防呆警示
   - 即時計算左右重量差（>5kg 黃警、>10kg 紅警）、前後重心防插水比例（建議 48:52）與總載重
   - 一鍵複製 WhatsApp 排位表與純離線 Canvas PNG 排位圖匯出
3. **賽季訓練課表與槳頻規劃器（`training-planner.html`）**
   - 按 200m / 500m / 1000–2000m 及 4–16 週自動劃分四階段訓練週期與標準龍預設 SPM 區間
   - 現場編輯水上與陸地體能課表、匯出 WhatsApp 練水通知及列印 PDF 帶落艇
