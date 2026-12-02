# Klasik Görüntü İşleme ile Mikroskobik Görüntülerde Hücre Sayımı

Sayısal Görüntü İşleme dersi yüksek lisans ara sınav projesi. Fluo-N2DH-GOWT1 (Cell Tracking Challenge) eğitim arşivindeki
ardışık floresan mikroskopi görüntülerinde hücreler yalnızca klasik görüntü işleme yöntemleriyle segmentlenir ve sayılır.

> **Bu commit test kilidi commit'idir.** Nihai pipeline ve test tahminleri, test referans sayıları okunmadan önce kaydedilmiştir.
> Test sonuçları ayrı ve sonraki bir commit'te eklenecektir (Yönerge md. 12, 18.4).

## Veri seti
- Resmî bağlantı: https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Veri seti bu repository'de **yoktur** (Yönerge md. 18.5). İndirilen zip dosyası `data/zip/Fluo-N2DH-GOWT1.zip` konumuna konur; not defteri dosyayı `data/raw/` klasörüne açar.

## Seed ve veri bölünmesi
- Seed = öğrenci numarasının son 5 hanesi + 2026 = 12005 + 2026 = **14031**
- Geliştirme (10) ve doğrulama (5) kareleri Sequence 01'den, test kareleri (3 blok × 5 ardışık kare) Sequence 02'den seçilir → `selected_frames.csv`

## Nihai pipeline
- Nihai: CLAHE (clip 2.0, 8×8) → Median 3×3 → Sabit eşik (T=40) → Yok → CCL (min alan=50)
- Baseline: Orijinal → Otsu → CCL (min alan=50)

## Çalıştırma
`requirements.txt` dosyasındaki kütüphaneler gerekir. `main.ipynb` yukarıdan aşağıya sırayla çalıştırılır (JupyterLite'ta: Run → Run All Cells).

## Test kilidi
- `test_predictions_locked.csv` SHA-256: `79922a45bb08eb831b9dc30bfea112a2a6eef4654e9205f6b6c81122f6d8d2c8`
