# Klasik Görüntü İşleme ile Mikroskobik Görüntülerde Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

Sayısal Görüntü İşleme dersi yüksek lisans ara sınav projesi (Üsküdar Üniversitesi). Fluo-N2DH-GOWT1 (Cell Tracking Challenge)
eğitim arşivindeki ardışık floresan mikroskopi görüntülerinde hücreler **yalnızca klasik görüntü işleme yöntemleriyle**
segmentlenir ve sayılır; derin öğrenme veya önceden eğitilmiş model kullanılmaz.

## Veri seti
- Resmî indirme bağlantısı: https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- Veri seti bu repository'de **yoktur** (Yönerge md. 18.5).
- İndirilen `Fluo-N2DH-GOWT1.zip` dosyası `data/zip/` klasörüne konur. Not defteri arşivi denetler ve `data/raw/` klasörüne açar; başka elle düzenleme gerekmez.

## Seed ve veri bölünmesi
- Seed = öğrenci numarasının son 5 hanesi + 2026 = 12005 + 2026 = **14031**
- Geliştirme: 10 kare, doğrulama: 5 kare (Sequence 01) · Test: 3 blok × 5 ardışık kare (Sequence 02) → `selected_frames.csv`

## Gereksinimler
Python 3 ve `requirements.txt` dosyasındaki kütüphaneler: NumPy, pandas, OpenCV, SciPy, scikit-image, Matplotlib.

## Çalıştırma
- **JupyterLite (tarayıcıda Jupyter):** `main.ipynb` dosyasını açın, veri setini `data/zip/` klasörüne yükleyin, **Run → Run All Cells**.
- **Yerel Jupyter:** `pip install -r requirements.txt`, ardından `main.ipynb` dosyasını açıp hücreleri yukarıdan aşağıya çalıştırın.

## Çalıştırma sırası (not defterinin bölümleri)
0. Ayarlar · 2. Veri seti ve ön inceleme · 3. Kare seçimi · 4. Referans sayıları · 5. Baseline · 6. Yoğunluk dönüşümleri ·
7. Filtreler · 8. Segmentasyon · 9. Morfoloji ve watershed · 10. Kontrollü deneyler ve aday pipeline'lar ·
11. Doğrulama ve nihai seçim · 12. Kilitleme ve test tahminleri · 13. Test performansı · 14. Zamansal analiz · 18. GitHub paketi

## Nihai pipeline
- **Nihai:** CLAHE (clip 2.0, 8×8) → Median 3×3 → Sabit eşik (T=40) → Yok → CCL (min alan=50)
- **Baseline:** Orijinal → Otsu → CCL (min alan=50)

## Test sonuçları (15 test karesi)
| Yöntem | MAE | RMSE | Bias | Exact-count Accuracy | Ortalama süre (ms) |
|---|---|---|---|---|---|
| Baseline | 5.467 | 5.877 | -5.467 | 0.067 | 39.0 |
| Nihai pipeline | 10.8 | 11.367 | -10.8 | 0.0 | 108.5 |

## Test güvenliği
1. Nihai pipeline ve baseline yalnızca geliştirme ve doğrulama karelerine göre seçildi → `final_pipeline.json`
2. Test tahminleri referanslar okunmadan kaydedildi → `test_predictions_locked.csv` (SHA-256: `79922a45bb08eb831b9dc30bfea112a2a6eef4654e9205f6b6c81122f6d8d2c8`)
3. 1. commit: `7e20659` — "Kilit: nihai pipeline ve test tahminleri"
4. Test referansları ancak bu commit'ten sonra okundu → `test_unlock_record.json`, `test_results.csv` (bu commit)

## Dosyalar
| Dosya | İçerik |
|---|---|
| `main.ipynb` | Bütün kod (çıktıları temizlenmiş) |
| `selected_frames.csv` | Seçilen kareler ve veri grupları |
| `experiments.csv` | 39 kontrollü deneyin yöntem, parametre ve geliştirme metrikleri |
| `validation_results.csv` | Üç aday pipeline'ın doğrulama sonuçları |
| `final_pipeline.json` | Nihai pipeline ve baseline yapılandırması |
| `test_predictions_locked.csv` | Referanslar okunmadan kaydedilen test tahminleri |
| `test_results.csv` | Test referansları, tahminler ve hatalar |
| `outputs/test_summary.csv` | Test özet metrikleri |
| `outputs/tables/` | Ara tablolar (veri istatistikleri, deney ve zamansal analiz tabloları) |
| `outputs/figures/` | Veri seti görüntüsü içermeyen sayısal grafikler |
