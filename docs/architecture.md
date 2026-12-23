# 🏗️ Sistem Mimarisi ve Veri Modeli (`docs/architecture.md`)

Bu doküman, **Enerji Tüketim Takip ve Analiz Sistemi (`energy-consumption-tracker`)** uygulamasının yazılım mimarisini, bileşenler arası veri akışını, temel veritabanı şemasını ve DevOps/Bulut dağıtım yapısını özetlemektedir.

## 1. Mimari Genel Bakış (3 Katmanlı Mimari)

Uygulama, sorumlulukların ayrılması (*Separation of Concerns*), test edilebilirlik ve bakım kolaylığı ilkeleri doğrultusunda **3 Katmanlı Mimari (3-Tier Architecture)** yapısında tasarlanmıştır.

```mermaid
flowchart TB
    subgraph Presentation["1. Sunum Katmanı (Presentation Tier)"]
        UI["Streamlit Web Arayüzü (src/app.py)<br/>• Veri giriş formu (Dönem, Kategori, kWh, Birim Fiyat)<br/>• Özet metrik kartları, aylık & kategori bar grafikleri<br/>• Python logging ve /_stcore/health ucu"]
    end

    subgraph Business["2. İş Mantığı Katmanı (Business Logic Tier)"]
        AN["Pandas Analiz Modülü (src/analyzer.py)<br/>• records_to_dataframe()<br/>• calculate_summary_metrics()<br/>• analyze_monthly_comparison()<br/>• analyze_by_category()"]
    end

    subgraph Data["3. Veri Erişim Katmanı (Data Access Tier)"]
        DB["SQLite Veritabanı (src/database.py)<br/>• init_db() & seed_sample_data()<br/>• add_record(), get_all_records(), delete_record()<br/>• Yerel ilişkisel veritabanı (*.db)"]
    end

    UI <-->|"Veri / Analiz İstekleri"| AN
    UI <-->|"CRUD İşlemleri"| DB
    AN <-->|"Kayıt Okuma"| DB
```

### Katmanların Sorumlulukları

1. **Sunum Katmanı (`src/app.py`):** Kullanıcı etkileşimini yönetir. Sol kenar çubuğundan yeni tüketim verisi alır, ana ekranda özet metrikleri, grafikleri ve karşılaştırma tablolarını sunar. Uygulama içi `logging` modülü ile `INFO` seviyesinde zaman damgalı çalışma kayıtları üretir.
2. **İş Mantığı Katmanı (`src/analyzer.py`):** Veritabanından bağımsız olarak Pandas `DataFrame` üzerinde tüm istatistiksel hesaplamaları yapar. Bu sayede `tests/test_analyzer.py` içerisindeki birim testleriyle izole olarak doğrulanabilir.
3. **Veri Erişim Katmanı (`src/database.py`):** SQLite bağlantılarını ve SQL sorgularını kapsüller. Uygulama ilk kez açıldığında tablo yoksa oluşturur ve sistemin boş görünmemesi için başlangıç örnek verilerini (*seed data*) yükler.

## 2. Temel Veri Modeli (Data Model)

Veriler, sunucusuz ve hafif bir ilişkisel veritabanı olan **SQLite** üzerinde tek bir temel tablo (`energy_records`) içinde saklanır.

```mermaid
erDiagram
    ENERGY_RECORDS {
        INTEGER id PK "AUTOINCREMENT"
        TEXT period "NOT NULL (YYYY-AA)"
        TEXT category "NOT NULL"
        REAL kwh "NOT NULL"
        REAL unit_price "NOT NULL"
        REAL total_cost "NOT NULL (kwh * unit_price)"
    }
```

### `energy_records` Tablo Şeması

| Alan Adı | Veri Tipi | Kısıtlama / Varsayılan | Açıklama |
| :--- | :--- | :--- | :--- |
| `id` | `INTEGER` | `PRIMARY KEY AUTOINCREMENT` | Her tüketim kaydı için benzersiz kimlik numarası |
| `period` | `TEXT` | `NOT NULL` | Tüketim dönemi (`YYYY-AA` formatında, örn. `2026-12`) |
| `category` | `TEXT` | `NOT NULL` | Tüketim kategorisi (*Genel Mesken*, *Aydınlatma*, *Isıtma / Kombi*, *İklimlendirme*) |
| `kwh` | `REAL` | `NOT NULL` | İlgili dönemdeki elektrik tüketim miktarı (kWh) |
| `unit_price` | `REAL` | `NOT NULL` | Birim elektrik fiyatı (TL/kWh) |
| `total_cost` | `REAL` | `NOT NULL` | Hesaplanan toplam fatura tutarı (`kwh * unit_price`, TL) |

### Veri Akışı Özeti

1. Kullanıcı arayüzdeki formdan `period`, `category`, `kwh` ve `unit_price` değerlerini girer.
2. `src/database.py` modülü toplam maliyeti hesaplayarak kaydı `energy_records` tablosuna ekler.
3. Sayfa yenilendiğinde tüm kayıtlar çekilir, `src/analyzer.py` üzerinden aylık fark ve kategori toplamları hesaplanır ve Streamlit bileşenleriyle ekrana yansıtılır.

## 3. DevOps, Konteyner ve Bulut Dağıtım Mimarisi

Uygulamanın geliştirme ortamından canlı bulut ortamına taşınması aşağıdaki otomasyon zinciriyle yönetilmektedir:

```mermaid
flowchart LR
    DEV["Geliştirici<br/>(Git Flow: feature/*)"] -->|"Pull Request -> main"| GH["GitHub Repository"]
    GH -->|"Push / PR Tetikleyici"| CI["GitHub Actions CI<br/>(.github/workflows/ci.yml)<br/>Python 3.11 + pytest (4/4)"]
    GH -->|"Konteynerleştirme"| DOCK["Docker (Dockerfile)<br/>python:3.11-slim | Port: 8501<br/>HEALTHCHECK: /_stcore/health"]
    GH -->|"Otomatik Dağıtım (CD)"| CLOUD["Streamlit Community Cloud<br/>Canlı URL + Manage app Logları<br/>Health Check: HTTP 200 OK"]
```

### Tasarım Kararları ve Kısıtlar

* **SQLite Tercihi:** Küçük ölçekli ve hızlı prototipleme hedefi doğrultusunda harici veritabanı sunucusu gerektirmeyen SQLite seçilmiştir. Bulut PaaS ortamında konteyner yeniden başlatıldığında dosya sistemi sıfırlanabileceği için ilk açılışta `seed_sample_data()` ile örnek veriler otomatik olarak yeniden yüklenir.
* **Sağlık Kontrolü (Health Check):** Hem yerel Docker konteynerinde (`Up (healthy)`) hem de bulut ortamında (`HTTP 200 OK`) uygulamanın erişilebilirliğini doğrulamak için Streamlit'in yerleşik `/_stcore/health` ucu kullanılmıştır.
