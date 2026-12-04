# BAJE — Otonom Çoklu-Ajan Karar, ML/DL Tahmin & Risk Mimarisi (Mimari Vitrin)

> **YASAL UYARI (SPK / YATIRIM TAVSİYESİ DEĞİLDİR — YTD):**  
> Bu depo yalnızca yazılım mühendisliği, veri bilimi ve çoklu-ajan mimarisi üzerine hazırlanmış **kişisel/akademik bir Ar-Ge ve simülasyon vaka çalışmasıdır**. Burada yer alan hiçbir metin, grafik veya ekran görüntüsü **yatırım tavsiyesi, portföy danışmanlığı veya al/sat/tut önerisi niteliği taşımaz**. Sistem gerçek piyasalara **hiçbir canlı emir iletmez** (yalnızca izole Paper Trading simülasyonu kullanır) ve görsellerdeki tüm finansal seriler tamamen **anonimleştirilmiş/sentetik demo verilerdir (`ASSET-01`)**.

> **GİZLİLİK & FİKRİ MÜLKİYET NOTU:**  
> Bu depo yalnızca **sistem mimarisi, veri mühendisliği ve güvenlik tasarımını** sergileyen kodsuz bir teknik vitrindir. Kaynak kodlar, model ağırlıkları ve strateji parametreleri gizlilik gereği paylaşılmamıştır (**All Rights Reserved / Tüm Hakları Saklıdır** — bkz. [LICENSE](LICENSE)).

---

## 1. Proje Özeti
**BAJE** (`v2.x` – `v4.5` geliştirme iterasyonları), birden fazla makine öğrenmesi / derin öğrenme modelini (`XGBoost`, `LightGBM`, `CatBoost`, `PyTorch LSTM`, `GRU`, `TCN`, `iTransformer`, `Random Forest`, `ARIMA`, `GARCH`), **38 uzman otonom ajandan oluşan bir karar konseyi** ile birleştiren, **%100 çevrimdışı (offline) yerel LLM** desteği sunan ve **7/24 penceresiz arka plan servisi** olarak çalışabilen deneysel bir araştırma ve simülasyon platformudur.

*(Not: Aşağıdaki ekran görüntüleri v2.1–v4.5 geliştirme sürecindeki arayüz ve mimari prototiplerini yansıtmaktadır.)*

### Temel Mühendislik Hedefleri
1. **Düşük Başlangıç İsabetinden Kontrollü Kalibrasyona:** Deneysel prototiplerdeki düşük yön doğruluğunu; otomatik zayıf model pasifleştirme, rejim/volatilite filtreleme ve geçmiş isabete göre ajan ağırlıklandırması ile simülasyon ortamında iyileştirmeye yönelik karar katmanı.
2. **Sıfır Dış Veri Sızıntısı:** Telemetri kilitleri (`OTEL_SDK_DISABLED`, `DO_NOT_TRACK`, `CREWAI_DISABLE_TELEMETRY`) ve yerel `Ollama (qwen3:4b)` desteğiyle dışa veri aktarımını önleme.
3. **İzole Simülasyon & Risk Yönetimi:** Gerçek emir iletimi olmadan `VaR (%95)`, `Expected Shortfall`, `Max Drawdown` takibi ve SL/TP/Likidasyon kurallı izole Paper Trading.

---

## 2. Sistem Mimarisi

![BAJE Sistem Mimarisi](images/baje_sistem_mimarisi_diyagrami.png)

### Katmanlar ve Teknoloji Yığını
- **Veri & Haber Katmanı:** Çoklu kaynak OHLC akışı (anonimleştirilmiş demo serileri), kamuya açık KAP/SEC/TCMB/RSS beslemeleri, 540+ mum formasyonu tarayıcısı, SQLite yerel kalıcı hafıza.
- **Hibrit ML/DL & Monte Carlo Katmanı:** `PyTorch` (CUDA GPU destekli) + `XGBoost` / `LightGBM` / `CatBoost` / `Statsmodels` ile 5 dakikadan 1 haftaya kadar 8 farklı deneysel tahmin ufku.
- **38 Uzman Ajanlı Konsey:** `AutoGen` / `CrewAI` / `MCP` / `REST` / `WebSocket` uyumlu orkestrasyon; her ajanın simülasyon geçmişine göre dinamik konsey ağırlığı.
- **Güvenlik & 7/24 Servis:** Acil durdurma (`Kill-Switch`), AST doğrulamalı kod güvenliği, penceresiz 7/24 arka plan daemon servisi + `/health` durum uç noktası, dinamik CPU/RAM performans profilleri (`%25`, `%50`, `%85`).

---

## 3. Anonimleştirilmiş Arayüz Ekran Görüntüleri

### Ana Dashboard & Çoklu Ufuk Simülasyon Şeridi
![BAJE Ana Dashboard](images/01_baje_ana_dashboard_anonim.png)

### Kantitatif Risk Metrikleri & 10 Model Topluluğu
![BAJE Risk ve Model Toplulugu](images/02_baje_risk_ve_model_toplulugu_anonim.png)

### Teknik Grafik & Analiz Günlüğü (`ASSET-01` Demo)
![BAJE Grafik ve Analiz Gunlugu](images/03_baje_grafik_ve_analiz_gunlugu_anonim.png)

### 38 Uzman Ajanlı %100 Offline Konsey Masası (Simülasyon)
![BAJE Ajan Konseyi](images/04_baje_ajan_konseyi_38_ajan_anonim.png)

### 7/24 Arka Plan Servisi, API Koruması & Modül Envanteri
![BAJE Sistem Guvenlik](images/05_baje_sistem_guvenlik_7_24_servis.png)

---

*Geliştirici: Kadir Arslanhan — Gazi Üniversitesi Bilgisayar Mühendisliği*  
*© 2026 Kadir Arslanhan — Tüm Hakları Saklıdır / All Rights Reserved*
