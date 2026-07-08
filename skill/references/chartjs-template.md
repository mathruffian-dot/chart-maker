# Chart.js HTML 互動圖表樣板

使用此樣板產生符合設計規範的 HTML 互動圖表。
每次製作圖表前，請確認已套用所有 CSS 變數與 Chart.js 設定。

---

## 完整 HTML 殼層（複製後替換 `<!-- CHART_CONFIG -->` 部分）

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><!-- CHART_TITLE --></title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Noto Sans TC', 'Segoe UI', sans-serif;
      background: #FFFFFF;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 32px 24px 40px;
      min-height: 100vh;
    }
    .chart-wrapper {
      width: 100%;
      max-width: 820px;
      background: #FFFFFF;
    }
    .chart-title {
      font-size: 16px;
      font-weight: 700;
      color: #1A2236;
      text-align: center;
      margin-bottom: 4px;
    }
    .chart-subtitle {
      font-size: 13px;
      font-weight: 500;
      color: #4A5568;
      text-align: center;
      margin-bottom: 20px;
    }
    .canvas-container {
      position: relative;
      width: 100%;
      height: 420px;
    }
  </style>
</head>
<body>
  <div class="chart-wrapper">
    <div class="chart-title"><!-- CHART_TITLE --></div>
    <div class="chart-subtitle"><!-- CHART_SUBTITLE --></div>
    <div class="canvas-container">
      <canvas id="myChart"></canvas>
    </div>
  </div>

  <script>
    // ── Design System Colors ──────────────────────────────
    const COLORS = {
      series: ['#2D6BE4','#E8543A','#29A66A','#F0A500','#8B5CF6','#0EA5B0'],
      seriesAlpha: (i, a=0.15) => {
        const hex = ['#2D6BE4','#E8543A','#29A66A','#F0A500','#8B5CF6','#0EA5B0'][i % 6];
        const r = parseInt(hex.slice(1,3),16);
        const g = parseInt(hex.slice(3,5),16);
        const b = parseInt(hex.slice(5,7),16);
        return `rgba(${r},${g},${b},${a})`;
      },
      grid: '#E8ECF2',
      axis: '#C4CDD8',
      label: '#4A5568',
      tick: '#718096',
    };

    // ── 共用 Chart.js 預設值 ──────────────────────────────
    Chart.defaults.font.family = "'Noto Sans TC', 'Segoe UI', sans-serif";
    Chart.defaults.color = COLORS.tick;

    const commonScaleOptions = {
      grid: {
        color: COLORS.grid,
        borderColor: COLORS.axis,
        drawBorder: true,
        lineWidth: 1,
      },
      ticks: {
        font: { size: 11, weight: '400' },
        color: COLORS.tick,
        padding: 8,
      },
      title: {
        display: true,
        font: { size: 12, weight: '500' },
        color: COLORS.label,
        padding: { top: 0, bottom: 8 },
      }
    };

    const commonPluginOptions = {
      legend: {
        position: 'top',
        align: 'center',
        labels: {
          font: { size: 12, weight: '500' },
          color: '#2D3748',
          usePointStyle: true,
          pointStyleWidth: 12,
          padding: 20,
        }
      },
      tooltip: {
        backgroundColor: '#1A2236',
        titleFont: { size: 13, weight: '700' },
        bodyFont: { size: 12 },
        padding: 12,
        cornerRadius: 6,
        displayColors: true,
      }
    };

    // ── 圖表設定（由技能填入）─────────────────────────────
    <!-- CHART_CONFIG -->
  </script>
</body>
</html>
```

---

## 長條圖 CHART_CONFIG 樣板

```javascript
const ctx = document.getElementById('myChart').getContext('2d');
new Chart(ctx, {
  type: 'bar',
  data: {
    labels: /* X軸標籤陣列，如 ['A組','B組','C組'] */,
    datasets: [{
      label: /* 資料系列名稱 */,
      data: /* 數值陣列，如 [42, 58, 73] */,
      backgroundColor: COLORS.series[0],
      borderColor: COLORS.series[0],
      borderWidth: 0,
      borderRadius: 4,
      borderSkipped: false,
    }]
    // 多組資料：複製 datasets 內的物件，backgroundColor 換 COLORS.series[1], [2]…
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
      ...commonPluginOptions,
      datalabels: false, // 如需資料標籤另行啟用 chartjs-plugin-datalabels
    },
    scales: {
      x: {
        ...commonScaleOptions,
        title: { ...commonScaleOptions.title, text: /* X軸標題（含單位） */ },
        grid: { ...commonScaleOptions.grid, display: false },
      },
      y: {
        ...commonScaleOptions,
        title: { ...commonScaleOptions.title, text: /* Y軸標題（含單位） */ },
        beginAtZero: true,
      }
    }
  }
});
```

---

## 折線圖 CHART_CONFIG 樣板

```javascript
const ctx = document.getElementById('myChart').getContext('2d');
new Chart(ctx, {
  type: 'line',
  data: {
    labels: /* X軸標籤陣列 */,
    datasets: [{
      label: /* 資料系列名稱 */,
      data: /* 數值陣列 */,
      borderColor: COLORS.series[0],
      backgroundColor: (context) => COLORS.seriesAlpha(0, 0.12),
      borderWidth: 2.5,
      pointRadius: 5,
      pointHoverRadius: 7,
      pointBackgroundColor: '#FFFFFF',
      pointBorderColor: COLORS.series[0],
      pointBorderWidth: 2.5,
      tension: 0.3,       // 0 = 直線，0.3 = 微曲線（科展建議用 0）
      fill: false,        // 需要面積圖時改為 'origin'
    }]
  },
  options: {
    responsive: true,
    maintainAspectRatio: false,
    plugins: commonPluginOptions,
    scales: {
      x: {
        ...commonScaleOptions,
        title: { ...commonScaleOptions.title, text: /* X軸標題 */ },
      },
      y: {
        ...commonScaleOptions,
        title: { ...commonScaleOptions.title, text: /* Y軸標題 */ },
        beginAtZero: false,  // 科展折線圖通常不強制從 0 開始
      }
    }
  }
});
```

---

## 橫條圖

與長條圖相同，但 `type: 'bar'` 並加上 `indexAxis: 'y'`：

```javascript
options: {
  indexAxis: 'y',
  // 其餘同長條圖
}
```

---

## 注意事項

- CDN 版本固定用 `chart.js@4.4.0`，不要用最新版（避免 API 變動）
- `tension: 0` 代表折線為直線，科展建議使用
- 多組資料系列時，按 `COLORS.series[0]` → `[1]` → `[2]` 依序使用
- 不使用外框（border 設定 `none` 或 `0`）
