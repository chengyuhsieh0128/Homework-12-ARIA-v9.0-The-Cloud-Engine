# Week 13 成果討論與分析統整

本次 ARIA v9.0 雲端時序流程已成功完成。GEE 授權與初始化正常，研究區使用指定的 Xiulin / Taroko BBOX，Sentinel-2 L2A Harmonized 在 2020-01-01 至 2026-03-31 共篩選到 291 張影像，Sentinel-1 GRD VV 在 2022-01-01 至 2026-03-31 共篩選到 146 張影像。相較 W8-W12 以單景或少量影像為主，本次流程真正利用 GEE 的 ImageCollection 與雲端 reducer，避免大量下載並降低本機硬體限制。

Task 1 的 NDVI 月尺度時序共有 75 個月份，其中 72 個月份有有效 NDVI 統計，缺值月份為 2022-01、2022-02 與 2024-05，主要可能與山區雲量、梅雨季、颱風季或 SCL 遮罩後有效像素不足有關。多年平均的月內 NDVI 振幅約 0.130，顯示研究區存在季節性起伏。以 2023-04 至 2024-03 作為震前近一年背景、2024-04 至 2024-09 作為震後初期，mean NDVI 從約 0.474 變為約 0.481，整體平均沒有明顯下降。這表示地震影響可能不是以整個 AOI 的平均 NDVI 呈現，而是集中在局部崩塌、河谷與裸露地，因此 min NDVI、spread NDVI 與空間 ΔNDVI 圖層比 mean NDVI 更適合判讀局部災害。

Task 2 的三期 median composite 將時間拆成震前、震後初期與後期／堰塞湖事件後。`delta_eq < -0.15` 的面積約 7740.1 ha，是三組 ΔNDVI 門檻中最大者，代表震後初期相對震前有最明顯的植被損失或裸露地增加。`delta_dam < -0.15` 面積約 6257.7 ha，表示後期仍有新增或持續的植被下降區。`delta_total < -0.15` 面積約 6839.0 ha，說明到 2025-10 至 2026-03 期間仍有部分區域尚未恢復到震前狀態。這也顯示 median composite 比 W9 two-scene ΔNDVI 更穩定，能降低單張影像雲、陰影與季節差異造成的誤判。

Task 3 的 Sentinel-1 VV 時序顯示震後初期平均 VV 約下降 0.36 dB。SAR 不受雲遮蔽，可補充 Sentinel-2 光學資料；不過 GEE 的 Sentinel-1 GRD 是振幅產品，不能直接做 InSAR phase deformation。高信心變遷區以 `ΔNDVI < -0.15` 且 `|ΔVV| > 2 dB` 定義，面積約 537.4 ha，代表光學與 SAR 都偵測到明顯地表變化，較適合作為後續現地檢核、人工判釋或 W12 Random Forest 特徵輸入的重點區域。

兩個必要 Google Drive GeoTIFF 匯出任務已完成：`taroko_ndvi_post_eq_2024` 與 `taroko_delta_ndvi_eq_2024`。仍需人工補上的項目是 Google Drive `GEE_Exports` 成果截圖、geemap 互動地圖截圖，以及 Bonus 1 InSAR 閱讀題答案。
