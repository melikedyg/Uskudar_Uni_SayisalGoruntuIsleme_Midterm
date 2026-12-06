# Klasik Görüntü İşleme Yöntemleriyle Mikroskobik Görüntülerde Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

**Sayısal Görüntü İşleme — Yüksek Lisans Ara Sınav Projesi**
Melike Duygu Yıldırım (264312005) · Üsküdar Üniversitesi, Fen Bilimleri Enstitüsü, Yapay Zeka Mühendisliği Yüksek Lisans Programı · Öğretim Elemanı: Doç. Dr. Gökalp Tulum

## Projenin amacı ve kapsamı

Bu projede Fluo-N2DH-GOWT1 veri setindeki ardışık floresan mikroskopi görüntülerinde hücre çekirdeklerini **yalnızca klasik görüntü işleme yöntemleriyle** segmentleyip kare bazında saydım. Yoğunluk dönüşümlerini, filtreleri, eşikleme yöntemlerini, morfolojik işlemleri ve watershed'i kontrollü deneylerle karşılaştırdım. Nihai yöntemi doğrulama kümesine göre seçtim, test tahminlerini referansları görmeden kilitledim ve sonra bağımsız test kümesinde değerlendirdim.

Kapsam:
- Yalnızca veri setinin eğitim arşivi (Sequence 01 ve 02) kullanıldı.
- Derin öğrenme ya da önceden eğitilmiş model kullanılmadı.
- Bireysel hücre takibi yapılmadı.

## Veri seti

- **Resmî indirme bağlantısı:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- **Repository'de yok:** Veri seti ve referans maskeler bu repository'ye yüklenmedi.
- **Dosya konumu:** İndirilen dosya adı değiştirilmeden şuraya konur:

  ```
  data/zip/Fluo-N2DH-GOWT1.zip
  ```

  Not defteri arşivi denetler ve `data/raw/Fluo-N2DH-GOWT1/` klasörüne açar. `data/` klasörü yoksa ilk hücre oluşturur.

## Random seed ve veri grupları

Seed = öğrenci numarasının son 5 hanesi + 2026 = 12005 + 2026 = **14031**.

Seçimi `np.random.default_rng(14031)` ile ve yalnızca dosya adlarını kullanarak yaptım. Seçim `selected_frames.csv` dosyasında kayıtlı. Not defteri yeniden çalıştırıldığında aynı seçimi üretip bu dosyayla karşılaştırır.

| Grup | Sekans | Kareler | Kullanım amacı |
|---|---|---|---|
| Geliştirme (10) | 01 | 1, 11, 17, 22, 24, 27, 31, 72, 90, 91 | Yöntem ve parametre seçimi |
| Doğrulama (5) | 01 | 44, 52, 61, 64, 83 | Üç aday pipeline arasında seçim |
| Test T1 | 02 | 2–6 | Bağımsız değerlendirme |
| Test T2 | 02 | 18–22 | Bağımsız değerlendirme |
| Test T3 | 02 | 56–60 | Bağımsız değerlendirme |

Referans hücre sayısı, `TRA` etiket görüntüsündeki (`man_trackNNN.tif`) sıfırdan farklı hücre kimliklerinin sayısıdır.

## Yazılım gereksinimleri

`requirements.txt` dosyasındaki sürümler, projenin çalıştırıldığı JupyterLite ortamında kurulu olan sürümlerdir:

| Kütüphane | Sürüm |
|---|---|
| numpy | 2.4.6 |
| pandas | 3.0.2 |
| opencv-python | 4.11.0.86 |
| scipy | 1.18.0 |
| scikit-image | 0.25.2 |
| matplotlib | 3.10.8 |

Yerel kurulumda **Python 3.12 veya 3.13** kullanılmalıdır. SciPy 1.18 en az Python 3.12 istiyor. scikit-image 0.25.2 ise en fazla Python 3.13 için hazır paket sunuyor.

Not defteri `requirements.txt` dosyasını değiştirmez. İlk hücre, kurulu sürümleri bu dosyayla karşılaştırır ve fark varsa yalnızca uyarı verir.

## Ortamın hazırlanması ve çalıştırma

### Yerel Jupyter

```bash
git clone https://github.com/melikedyg/Uskudar_Uni_SayisalGoruntuIsleme_Midterm.git
cd Uskudar_Uni_SayisalGoruntuIsleme_Midterm
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt jupyterlab
mkdir -p data/zip                  # Fluo-N2DH-GOWT1.zip dosyasını buraya koyun
jupyter lab main.ipynb
```

Açılan not defterinde **Run → Run All Cells** seçilir.

### JupyterLite (tarayıcıda Jupyter)

1. Repository dosyaları aynı klasör yapısıyla dosya tarayıcısına yüklenir: ana dizindeki dosyalar ve `outputs/test_unlock_record.json`.
2. `data/zip/` klasörü oluşturulup `Fluo-N2DH-GOWT1.zip` bu klasöre yüklenir.
3. `main.ipynb` açılır, **Run → Run All Cells** seçilir.

JupyterLite'ta paketler tarayıcı ortamının kendi sürümleriyle yüklenir; `pip install -r requirements.txt` adımı yoktur. Dosyalar tarayıcının yerel deposunda tutulur.

### Klasör yapısı

```
├── main.ipynb
├── requirements.txt
├── selected_frames.csv, experiments.csv, validation_results.csv, test_results.csv
├── final_pipeline.json, test_predictions_locked.csv, test_predictions_locked.sha256   ← kilitli dosyalar
├── outputs/            ← ara sonuçlar, tablolar ve sayısal grafikler
└── data/               ← kullanıcı oluşturur, GitHub'a yüklenmez
    ├── zip/Fluo-N2DH-GOWT1.zip
    └── raw/            ← not defteri arşivi buraya açar
```

## Hücrelerin çalıştırılma sırası

Hücreler yukarıdan aşağıya sırayla çalıştırılır. Her kod hücresinin ilk satırında `HÜCRE n-m` etiketi vardır.

| Bölüm | Hücreler | İçerik |
|---|---|---|
| 0 | HÜCRE 0 | Kütüphaneler, seed, klasörler, kilit ayarları, sürüm kontrolü |
| 2 | 2-1 … 2-5 | Arşivin açılması, görüntü istatistikleri, olası güçlükler |
| 3 | 3-1, 3-2 | Rastgele ve tekrarlanabilir kare seçimi |
| 4 | 4-1, 4-2 | Geliştirme ve doğrulama referans sayıları |
| Ortak | A-1, A-2 | Görüntü işleme ve değerlendirme fonksiyonları |
| 5 | 5-1 … 5-3 | Minimum alan taraması ve baseline (E01) |
| 6 | 6-1, 6-2 | Yoğunluk dönüşümleri (E02–E05) |
| 7 | 7-1, 7-2 | Filtreler ve çekirdek boyutları (E06–E10) |
| 8 | 8-1 … 8-3 | Sabit, Otsu ve adaptif eşikleme (E11–E22) |
| 9 | 9-1 … 9-3 | Morfolojik işlemler ve watershed (E23–E36) |
| 10 | 10-1 … 10-3 | Üç aday pipeline (E37–E39) ve deney tablosu |
| 11 | 11-1 … 11-3 | Doğrulama, nihai seçim, `final_pipeline.json` |
| 12 | 12-1 … 12-3 | Test tahminleri ve kilit (12-3: isteğe bağlı GitHub paketi) |
| 13 | 13-1 … 13-5 | Kilidin açılması, test metrikleri, örnek kareler |
| 14 | 14-1, 14-2 | Zamansal analiz |
| 18 | 18-1 | İsteğe bağlı 2. GitHub paketi |

**GitHub paketleme hücreleri (12-3 ve 18-1):** Bu hücreler yalnızca GitHub'a yüklenecek klasörleri ve zip dosyalarını hazırlar. Sonuçların yeniden üretilmesi için gerekli değildir. Commit'ler yapıldığı için `CREATE_GITHUB_PACKAGES = False` ayarıyla varsayılan olarak atlanırlar.

## Baseline

Orijinal gri seviye görüntü → Otsu eşiklemesi → 8-komşuluklu bağlı bileşen analizi (CCL) → alanı 50 pikselden küçük nesnelerin elenmesi → nesne sayımı.

Minimum alan, geliştirme kümesinde {0, 25, 50, 100, 200, 400} piksel değerleri taranarak seçildi.

## Nihai pipeline ve seçilme gerekçesi

**P-B:** CLAHE (clipLimit = 2,0; tileGridSize = 8×8) → median 3×3 → sabit eşik T = 40 → morfoloji ve watershed yok → 8-komşuluklu CCL → minimum alan 50 piksel.

Deneyleri aşamalı ve tek değişkenli olarak yürüttüm: her deneyde yalnızca bir işlemi ya da parametreyi değiştirdim. Geliştirme kümesinde 36 farklı yapılandırma (E01–E36) denedim. Üç aday pipeline'ın (E37–E39) yeniden değerlendirilmesiyle toplam 39 deney kaydı oluştu.

Üç aday yalnızca segmentasyon adımında farklıdır: P-A Otsu, P-B sabit eşik, P-C adaptif eşik. Seçim kuralı en düşük doğrulama MAE'sidir. P-B en düşük doğrulama MAE'sini (2,8) ve RMSE'yi (3,41) verdiği için seçildi; P-A'nın MAE'si 3,4, P-C'ninki 3,6 oldu.

Parametre gerekçelerinin ayrıntıları raporda (Bölüm 4–5) bulunuyor.

## Test güvenliği ve kilitleme mekanizması

1. Nihai pipeline ve baseline yalnızca geliştirme ve doğrulama karelerine göre seçildi ve `final_pipeline.json` dosyasına yazıldı.
2. 15 test karesinin tahminleri, test referansları okunmadan `test_predictions_locked.csv` dosyasına kaydedildi. Dosyanın SHA-256 özeti `test_predictions_locked.sha256` dosyasında saklanıyor:
   `79922a45bb08eb831b9dc30bfea112a2a6eef4654e9205f6b6c81122f6d8d2c8`
3. Bu dosyalar GitHub'a ayrı bir commit ile yüklendi (`7e20659`).
4. Test referanslarının bulunduğu `02_GT` klasörü kod içinde kilitliydi (`check_not_locked`). Kilit ancak commit kimliği girildikten ve SHA-256 özetinin değişmediği doğrulandıktan sonra açıldı. Açılma kaydı `outputs/test_unlock_record.json` dosyasında.
5. Test sonuçları ikinci bir commit ile eklendi (`3aa1a3a`). Sonuçlar görüldükten sonra algoritma, parametre ve tahmin değiştirilmedi.

### Not defteri yeniden çalıştırıldığında

- **Kilitli dosyalar okunur, değiştirilmez.** `final_pipeline.json`, `test_predictions_locked.csv` ve `.sha256` önce ana dizinde (repository düzeni), yoksa `outputs/` klasöründe aranır.
- **Kilit yeniden oluşturulmaz.** Kilitli dosyalar bulunamazsa not defteri hata verip durur (`CREATE_NEW_LOCK = False`).
- **Test tahminleri yeniden hesaplanıp kilitli tahminlerle karşılaştırılır.** Fark varsa ya da dosyanın SHA-256 özeti değişmişse çalışma durur. Kilit, yalnızca okunan dosyanın özeti 1. commit'teki özetle aynıysa açılır.
- **Yeni ara sonuçlar `outputs/` klasörüne yazılır.** Ana dizindeki `experiments.csv`, `validation_results.csv` ve `test_results.csv` değiştirilmez. Not defteri yeni sonuçları bu dosyalarla karşılaştırır ve "kayıtlı sonuçlarla aynı ✔" ya da "FARKLI" yazar.
- **İşlem süreleri değişebilir.** `sure_ms` sütunlarındaki süreler çalıştırma ortamına ve sistem yüküne göre değişir; sayımlar ve MAE, RMSE, Bias değerleri değişmez.
- **Veri seti görüntüsü içeren şekiller GitHub'a yüklenmemelidir.** Yeniden çalıştırma bu şekilleri `outputs/figures/` klasörüne yazar; repository'de yalnızca aşağıda listelenen 5 sayısal grafik bulunur.

## GitHub commit bilgileri

| Commit | Mesaj | İçerik |
|---|---|---|
| `7e20659` | Kilit: nihai pipeline ve test tahminleri | Kod, `final_pipeline.json`, kilitli test tahminleri ve SHA-256 özeti (test referansları okunmadan) |
| `3aa1a3a` | Test sonuçları ve zamansal analiz | `test_results.csv`, test özeti, kilit açma kaydı, zamansal analiz |
| — | OpenCV sürümü düzeltildi | `requirements.txt`: `opencv-python==4.11.0.86` |
| `fc45e9c` | Not defteri ve README açıklamaları düzenlendi | Yalnızca açıklama metinleri |

Kilitten sonraki commit'lerde kilitli dosyalar (`final_pipeline.json`, `test_predictions_locked.csv`, `test_predictions_locked.sha256`) değiştirilmedi.

## Bağımsız test sonuçları (15 kare, Sequence 02)

| Yöntem | MAE | RMSE | Bias | Exact-count Accuracy | Ortalama süre (ms) |
|---|---|---|---|---|---|
| Baseline (Otsu + CCL) | 5,47 | 5,88 | −5,47 | 0,067 | 39,0 |
| Nihai pipeline (P-B) | 10,80 | 11,37 | −10,80 | 0,000 | 108,5 |

Nihai pipeline'ın MAE'si geliştirme, doğrulama ve testte sırasıyla 1,8, 2,8 ve 10,8 oldu. Testte baseline daha iyi sonuç verdi ve iki yöntem de bütün karelerde eksik saydı (baseline kare 19'da tam doğru).

Olası en önemli neden, sabit eşiğin daha karanlık olan Sequence 02'ye uymaması: %99'luk dilim Sequence 02'de 31,7, Sequence 01'de 67,4. Sonuçlar değiştirilmeden raporlandı. Tartışma raporun 7. bölümünde.

## Dosyalar

### Ana dizin

| Dosya | Ne için oluşturuldu |
|---|---|
| `README.md` | Proje açıklaması ve çalıştırma talimatları |
| `main.ipynb` | Bütün kod; çıktıları temizlenmiş not defteri |
| `requirements.txt` | Kütüphaneler ve sürümleri |
| `.gitignore` | `data/` ve zip dosyalarının yüklenmesini engeller |
| `selected_frames.csv` | Seçilen kareler: grup, sekans, blok, kare numarası, dosya adı, seed |
| `experiments.csv` | 39 deney kaydı: değiştirilen faktör, yöntemler, parametreler (JSON), MAE, RMSE, Bias, doğru sayım oranı, süre |
| `validation_results.csv` | Üç adayın doğrulama MAE, RMSE, Bias, doğru sayım oranı, ortalama süre, adım sayısı ve seçim sonucu (Rapor Tablo 3) |
| `final_pipeline.json` | **Kilitli.** Nihai pipeline ve baseline ayarları, seed, doğrulama sonuçları, aşama seçimleri, oluşturma zamanı |
| `test_predictions_locked.csv` | **Kilitli.** 15 test karesi için baseline ve nihai tahminler, işlem süreleri, kilit zamanı |
| `test_predictions_locked.sha256` | **Kilitli.** Tahmin dosyasının SHA-256 özeti |
| `test_results.csv` | Gerçek sayılar, iki yöntemin tahminleri, işaretli ve mutlak hatalar, kilit commit'i (Rapor Tablo 4) |

### `outputs/`

| Dosya | Ne için oluşturuldu |
|---|---|
| `baseline_settings.json` | Baseline ayarları (Bölüm 5) |
| `candidate_pipelines.json` | Üç aday pipeline'ın işlem sırası ve parametreleri (Bölüm 10) |
| `stage_choices.json` | Her aşamada bir sonrakine taşınan deney kimliği |
| `reference_counts_dev_val.csv` | Geliştirme ve doğrulama karelerinin referans sayıları ve `man_track.txt` uyum kontrolü |
| `dev_predictions.csv` | Her deneyin 10 geliştirme karesindeki tahmini, hatası, kullanılan eşik ve süresi |
| `validation_predictions.csv` | Üç adayın 5 doğrulama karesindeki tahminleri ve hataları |
| `test_summary.csv` | Test özet metrikleri: MAE, RMSE, Bias, Exact-count Accuracy, süre (Rapor Tablo 5) |
| `test_unlock_record.json` | Kilit açma kaydı: kilit commit'i, commit mesajı, tahmin dosyasının SHA-256 özeti, açılma zamanı |

### `outputs/tables/`

| Dosya | Ne için oluşturuldu |
|---|---|
| `veri_envanteri.csv` | Arşivdeki klasörler, dosya sayıları, ilk ve son kare, eksik kare kontrolü |
| `kare_istatistikleri.csv` | Her karenin boyutu, veri tipi, min/max, ortalama, std, p1, medyan, p99 ve sıfır piksel oranı |
| `sekans_ozeti.csv` | İki sekansın ortalama yoğunluk istatistikleri |
| `ornek_bolgeler.csv` | Örnek bölgelerin yoğunluk ve profil ölçümleri (hücre parlaklık farklılıkları) |
| `gucluk_gostergeleri.csv` | Sequence 01 karelerinde gürültü, arka plan ortalaması ve düzgünlüğü |
| `baseline_min_alan.csv` | Minimum alan taramasının MAE, RMSE ve Bias sonuçları |
| `filtre_gurultu.csv` | Filtrelerin örnek karedeki gürültü düzeyi, Otsu eşiği ve sayım sonucu |
| `morfoloji_etkisi.csv` | Morfolojik işlemlerin MAE ve Bias değişimi (morfolojisiz yapılandırmaya göre) |
| `tablo2_deneyler.csv` | Rapor Tablo 2 / Ek A biçiminde deney tablosu |
| `test_blok_ozeti.csv` | Test bloklarına göre MAE ve Bias |
| `zamansal_degisim.csv` | Ardışık karelerdeki sayım değişimleri ve tutarsız geçişler |

### `outputs/figures/`

Yalnızca veri seti görüntüsü içermeyen sayısal grafikler:

| Dosya | İçerik |
|---|---|
| `s2_3_histogram.png` | İki sekansın histogramı ile kareler arası ortalama ve std değişimi |
| `s3_secim.png` | Seçilen karelerin zaman çizgisi üzerindeki yeri |
| `s8_parametre_etkisi.png` | Sabit eşik ve adaptif eşik parametrelerinin MAE ve Bias'a etkisi |
| `s10_deney_mae.png` | Bütün deneylerin geliştirme MAE'si |
| `s14_zamansal.png` | Üç test bloğunda gerçek ve tahmin edilen hücre sayıları (Rapor Şekil 5) |
