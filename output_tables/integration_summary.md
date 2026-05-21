本次作業以 Google Earth Engine 建立 ARIA v9.0 雲端時序流程，研究區固定為 Xiulin / Taroko 山區。Sentinel-2 共處理 291 張影像，Sentinel-1 VV 共處理 146 張影像；若全部下載到本機再裁切、遮雲、合成與統計，會耗費大量時間與硬碟空間，也受電腦硬體限制。GEE 的優勢在於雲端平行運算、ImageCollection 篩選與零下載前處理。

NDVI 月尺度結果可見季節性起伏，可用來判斷 2024/04/03 地震前後是否有整體或局部植被下降。三期 median composite 顯示，`ΔNDVI < -0.15` 的地震階段面積為 7740.1 ha，後期／堰塞湖相關階段為 6257.7 ha，累積損失為 6839.0 ha，代表光學影像偵測到明顯植被或地表覆蓋改變的範圍。Sentinel-1 VV 補足雲遮蔽問題；高信心區以 `ΔNDVI < -0.15` 且 `|ΔVV| > 2 dB` 定義，面積約 537.4 ha，表示光學與 SAR 都有一致變遷訊號。

跨週整合上，W8 單景 NDVI 是快照，W9 two-scene ΔNDVI 容易受單一影像品質影響，W10 SAR 概念在 W13 延伸為 Sentinel-1 時序，W12 Random Forest 則可使用本週匯出的 GeoTIFF 作為更乾淨的輸入特徵。限制是 GEE 不能完全取代本機分析；自訂 ML、SLC InSAR phase、完整 rasterio/xarray 控制或特殊演算法仍需 STAC API、SNAP、ISCE2、MintPy、LiCSBAS 或本機流程。