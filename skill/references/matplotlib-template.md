# Matplotlib SVG 靜態圖表樣板

用於產生可插入 Word / PowerPoint / 科展海報的高畫質 SVG 圖表。

---

## 安裝依賴

```bash
pip install matplotlib --break-system-packages
```

---

## 共用設定（每次必須在最上方執行）

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
import numpy as np

# ── Design System ─────────────────────────────────────────
COLORS = {
    'series': ['#2D6BE4', '#E8543A', '#29A66A', '#F0A500', '#8B5CF6', '#0EA5B0'],
    'grid':   '#E8ECF2',
    'axis':   '#C4CDD8',
    'title':  '#1A2236',
    'label':  '#4A5568',
    'tick':   '#718096',
    'text':   '#2D3748',
    'bg':     '#FFFFFF',
}

# 字型設定（系統有 Noto Sans TC 時優先使用，否則 fallback）
def get_font():
    try:
        for f in fm.findSystemFonts():
            if 'NotoSansTC' in f or 'NotoSansCJK' in f:
                return fm.FontProperties(fname=f)
    except:
        pass
    return fm.FontProperties(family='sans-serif')

FONT = get_font()

def apply_style(ax, title, xlabel, ylabel, subtitle=None):
    """套用設計規範到指定的 Axes 物件"""
    fig = ax.get_figure()
    fig.patch.set_facecolor(COLORS['bg'])
    ax.set_facecolor(COLORS['bg'])

    # 標題
    ax.set_title(title, fontsize=16, fontweight='bold', color=COLORS['title'],
                 pad=12, fontproperties=FONT)
    if subtitle:
        ax.text(0.5, 1.02, subtitle, transform=ax.transAxes,
                fontsize=13, color=COLORS['label'], ha='center',
                fontproperties=FONT)

    # 軸標籤
    ax.set_xlabel(xlabel, fontsize=12, fontweight='500', color=COLORS['label'],
                  labelpad=10, fontproperties=FONT)
    ax.set_ylabel(ylabel, fontsize=12, fontweight='500', color=COLORS['label'],
                  labelpad=10, fontproperties=FONT)

    # 刻度
    ax.tick_params(axis='both', which='major',
                   labelsize=11, labelcolor=COLORS['tick'],
                   length=4, color=COLORS['axis'])

    # 格線
    ax.yaxis.grid(True, color=COLORS['grid'], linewidth=1, linestyle='--', zorder=0)
    ax.xaxis.grid(False)
    ax.set_axisbelow(True)

    # 外框
    for spine in ['top', 'right']:
        ax.spines[spine].set_visible(False)
    for spine in ['bottom', 'left']:
        ax.spines[spine].set_color(COLORS['axis'])
        ax.spines[spine].set_linewidth(1)

    # 圖例
    legend = ax.get_legend()
    if legend:
        legend.get_frame().set_visible(False)
        for text in legend.get_texts():
            text.set_color(COLORS['text'])
            text.set_fontsize(12)
```

---

## 長條圖範本

```python
# 替換以下變數：
CHART_TITLE    = "圖表標題"
CHART_SUBTITLE = "（選填副標題）"
X_LABEL        = "X 軸名稱（單位）"
Y_LABEL        = "Y 軸名稱（單位）"
OUTPUT_PATH    = "chart_bar.svg"

categories  = ['A組', 'B組', 'C組', 'D組']   # X 軸標籤
values      = [42, 58, 73, 61]                # 數值

# ── 繪圖 ─────────────────────────────────────
fig, ax = plt.subplots(figsize=(10, 6), dpi=100)

bars = ax.bar(categories, values,
              color=COLORS['series'][0],
              width=0.55,
              zorder=3)

# 資料標籤（選用）
for bar in bars:
    h = bar.get_height()
    ax.text(bar.get_x() + bar.get_width()/2, h + max(values)*0.01,
            f'{h:.1f}', ha='center', va='bottom',
            fontsize=11, fontweight='600', color=COLORS['text'],
            fontproperties=FONT)

apply_style(ax, CHART_TITLE, X_LABEL, Y_LABEL, CHART_SUBTITLE)
plt.tight_layout(pad=1.5)
plt.savefig(OUTPUT_PATH, format='svg', bbox_inches='tight',
            facecolor=COLORS['bg'])
plt.close()
print(f"✅ 已儲存：{OUTPUT_PATH}")
```

---

## 分組長條圖範本（多組比較）

```python
categories = ['A組', 'B組', 'C組']
group_labels = ['實驗一', '實驗二']
data = {
    '實驗一': [42, 58, 73],
    '實驗二': [35, 62, 68],
}

x = np.arange(len(categories))
width = 0.35

fig, ax = plt.subplots(figsize=(10, 6), dpi=100)
for i, (label, vals) in enumerate(data.items()):
    offset = (i - len(data)/2 + 0.5) * width
    ax.bar(x + offset, vals, width, label=label,
           color=COLORS['series'][i], zorder=3)

ax.set_xticks(x)
ax.set_xticklabels(categories, fontproperties=FONT)
ax.legend(loc='upper left')
apply_style(ax, CHART_TITLE, X_LABEL, Y_LABEL)
plt.tight_layout(pad=1.5)
plt.savefig(OUTPUT_PATH, format='svg', bbox_inches='tight', facecolor=COLORS['bg'])
plt.close()
```

---

## 折線圖範本

```python
CHART_TITLE = "折線圖標題"
X_LABEL     = "X 軸（單位）"
Y_LABEL     = "Y 軸（單位）"
OUTPUT_PATH = "chart_line.svg"

x_vals  = [0, 1, 2, 3, 4, 5]           # X 軸數值或標籤
y_vals  = [10, 15, 13, 20, 18, 25]     # Y 軸數值

# 多組折線：重複以下區塊，index 換成 1, 2…
fig, ax = plt.subplots(figsize=(10, 6), dpi=100)

ax.plot(x_vals, y_vals,
        color=COLORS['series'][0],
        linewidth=2.5,
        marker='o',
        markersize=7,
        markerfacecolor='#FFFFFF',
        markeredgecolor=COLORS['series'][0],
        markeredgewidth=2.5,
        label='系列名稱',
        zorder=3)

# 資料標籤（選用）
for xi, yi in zip(x_vals, y_vals):
    ax.annotate(f'{yi}', (xi, yi),
                textcoords='offset points', xytext=(0, 10),
                ha='center', fontsize=10, color=COLORS['text'],
                fontproperties=FONT)

apply_style(ax, CHART_TITLE, X_LABEL, Y_LABEL)
plt.tight_layout(pad=1.5)
plt.savefig(OUTPUT_PATH, format='svg', bbox_inches='tight', facecolor=COLORS['bg'])
plt.close()
print(f"✅ 已儲存：{OUTPUT_PATH}")
```

---

## 橫條圖範本

與長條圖相同，但改用 `ax.barh()`：

```python
ax.barh(categories, values,
        color=COLORS['series'][0],
        height=0.55, zorder=3)
# apply_style 中 X/Y 軸對調
```

---

## 輸出注意事項

- 格式固定輸出 `.svg`（向量圖，插入 Word/PPT 不失真）
- 如需 `.png`，改 `format='png'`，`dpi=150`
- 圖表插入 Word 時建議用「插入 → 圖片」，選 SVG 檔
- 插入 PowerPoint：拖曳 SVG 即可，可繼續編輯向量元素
