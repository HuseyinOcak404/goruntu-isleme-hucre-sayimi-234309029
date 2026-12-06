# Klasik Görüntü İşleme Yöntemleriyle Mikroskobik Görüntülerde Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

Bu proje, Görüntü İşleme Yüksek Lisans Ara Sınav Projesi kapsamında geliştirilmiştir. Çalışmada **derin öğrenme veya önceden eğitilmiş modeller kullanılmadan**, tamamen klasik görüntü işleme yöntemleriyle mikroskobik görüntülerde hücre segmentasyonu, sayımı ve ardışık karelerde zamansal analiz gerçekleştirilmektedir.

## Proje Bilgileri
- **Öğrenci No:** `234309029`
- **Random Seed:** `11055` (`9029 + 2026`)
- **Veri Seti:** Cell Tracking Challenge — `Fluo-N2DH-GOWT1` (Eğitim Arşivi: Sequence `01` ve `02`)
- **Resmî İndirme Bağlantısı:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip
- **Veri Seti Sayfası:** https://celltrackingchallenge.net/2d-datasets/

> **Veri Seti Paylaşım Politikası:** Cell Tracking Challenge veri setine ait ham görüntüler, referans maskeler ve notebook içindeki gömülü görüntü çıktıları bu repository'de yer almamaktadır. Kod çalıştırıldığında veri seti resmî bağlantısından otomatik olarak indirilir.

## Yazılım Gereksinimleri
Python 3.10+ ve `requirements.txt` içerisindeki kütüphaneler:
```bash
pip install -r requirements.txt
```

## Google Colab veya Jupyter Notebook Çalıştırma Talimatları
1. `main.ipynb` dosyasını Google Colab veya yerel Jupyter Notebook ortamında açın.
2. Hücreleri sırasıyla (**Bölüm 0 → Bölüm 12**) çalıştırın:
   - Veri seti otomatik olarak `./data/` dizinine indirilir ve açılır.
   - `SEED = 11055` ile Sequence 01'den 10 Geliştirme, 5 Doğrulama karesi (aralarında en az 5 kare boşluk) ve Sequence 02'den 3 blok × 5 ardışık Test karesi (bloklar arası en az 5 kare boşluk) deterministik biçimde seçilir.
   - Baseline, yoğunluk dönüşümleri, filtreleme, segmentasyon, morfoloji + Watershed kontrollü deneyleri (E01–E18) yürütülür.
   - En iyi 3 aday pipeline doğrulama kümesinde kıyaslanarak nihai pipeline belirlenir.
   - Test referansları okunmadan `final_pipeline.json` ve `test_predictions_locked.csv` kaydedilir (**Commit 1**).
3. Test kilitleme commit'inin ardından **Bölüm 13–15** çalıştırılır:
   - `test_predictions_locked.csv` diskten okunarak `02_GT/TRA` referanslarıyla karşılaştırılır.
   - `test_results.csv`, zamansal analiz grafikleri ve rapor çıktıları üretilir (**Commit 2**).

## Nihai Pipeline Özeti
Nihai pipeline doğrulama sonuçlarına (en düşük Validation MAE, eşitlikte RMSE ve işlem süresi) göre kilitlenmiş olup tüm kesin parametreleri `final_pipeline.json` dosyasında kayıtlıdır. Pipeline aşamaları:
1. Yoğunluk dönüşümü (persentil tabanlı kontrast germe)
2. Uzamsal gürültü azaltma filtresi (Gaussian / Median)
3. Klasik otomatik segmentasyon (Otsu / Li / Adaptif / K-Means)
4. Morfolojik iyileştirme (Closing → Boşluk Doldurma → Opening → Minimum Alan Filtresi)
5. Mesafe Dönüşümü (Distance Transform) + Watershed ile temas eden hücrelerin ayrıştırılması ve sayımı

## Repository Dosyaları
| Dosya | Açıklama |
|---|---|
| `README.md` | Proje açıklaması, kurulum, seed ve çalıştırma talimatları |
| `requirements.txt` | Kullanılan Python kütüphaneleri ve sürümleri |
| `main.ipynb` | Uçtan uca tekrarlanabilir Google Colab / Jupyter Notebook kodu (çıktıları temizlenmiş) |
| `selected_frames.csv` | Seed `11055` ile seçilen 30 görüntü (10 Dev, 5 Val, 15 Test) |
| `experiments.csv` | 18 kontrollü deneyin (E01–E18) yöntem, parametre ve Geliştirme MAE/RMSE sonuçları |
| `validation_results.csv` | 3 aday pipeline'ın doğrulama MAE, RMSE, işlem süresi ve seçim sonucu |
| `final_pipeline.json` | Kilitlenmiş nihai pipeline ve baseline parametreleri |
| `test_predictions_locked.csv` | Test referansları okunmadan üretilip kilitlenen 15 test karesi tahmini |
| `test_results.csv` | Test referans sayıları ve nihai performans değerlendirme sonuçları |
| `figures/` | Ham veri seti görüntüsü içermeyen metrik ve akış diyagramı grafikleri |
