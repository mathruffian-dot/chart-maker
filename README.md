# 📊 chart-maker — 教學／科展資料視覺化圖表技能（零金鑰）

> 把數據丟給 AI Agent，產出**風格統一、配色專業**的圖表：
> 可互動的 HTML 圖表（Chart.js）＋可截圖印刷的高畫質 SVG 靜態圖，科展報告與教學簡報直接可用。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 這是什麼

一個給 Claude Code / OpenCode / Codex 等 AI Agent 用的圖表技能：

| 產出 | 用途 |
|------|------|
| 互動 HTML 圖表 | 支援 hover、縮放，適合上課投影與網頁嵌入 |
| 高畫質 SVG 靜態圖 | 適合截圖進簡報、列印進科展報告 |

- 內建統一配色系統與排版規範（見 `skill/references/`），每張圖風格一致
- 支援折線圖、長條圖、橫條圖等常用圖型
- **完全免 API 金鑰**

## 安裝方式

**Claude Code**（下載 ZIP 或 clone 後）：
```powershell
Copy-Item -Recurse skill "$env:USERPROFILE\.claude\skills\chart-maker"
```

**OpenCode**：目標改為 `~/.config/opencode/skills/chart-maker`。

## 怎麼觸發

對你的 Agent 說：「幫我把這些數據畫成圖表」「做一張科展用的折線圖」「視覺化這筆資料」。

## 授權

MIT — 歡迎老師們自由使用與改作。
