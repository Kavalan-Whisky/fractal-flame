# 碎形火焰編輯器 Fractal Flame (IFS)

單檔、無外部相依的 IFS 碎形火焰編輯器（`index.html`，繁體中文介面、行動裝置優先）。

- 真實混沌遊戲（chaos game）：依機率挑選仿射變換，套用非線性 variation 加權和（linear、sinusoidal、spherical、swirl、horseshoe、polar、handkerchief、heart、disc、spiral、hyperbolic、diamond、ex、julia、bent、fisheye、bubble、cylinder、exponential，共 19 種 flam3 公式）。
- 顏色以 flame 標準方式混合 `c ← (c + cᵢ)/2`，累積密度與顏色和直方圖，再以對數密度色調映射（log-density tone mapping）＋ gamma／亮度／濃度上色。
- 可編輯變換列表：仿射係數 a–f、兩個 variation 與權重、機率、顏色位置；可新增、刪除、單一隨機、整體隨機火焰（種子決定、收縮矩陣保證有界）。
- 六組預設（謝爾賓斯基、漩渦之花、球面綻放、蕨葉 IFS、朱利亞盤、螺旋殼）、五種色盤、迭代次數（10⁴–約 2×10⁶，分段渲染顯示進度）、縮放、PNG 匯出。
- 誠實限制：教學簡化版——無 final transform、超取樣抗鋸齒與密度估計濾波（頁面上有說明）。
- 核心純函數（`VARIATIONS`、`chaosGame`、`toneMap`、`renderPixels` 等）經 `window.__app` 暴露供測試；固定種子完全確定性。

直接以瀏覽器開啟 `index.html` 即可使用。
