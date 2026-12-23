# ⚡ Enerji Tüketim Takip ve Analiz Sistemi (`energy-consumption-tracker`)

**YZM6443 – Modern Yazılım Mühendisliği: Bulut ve DevOps** dersi kapsamında geliştirilen bu proje, bireysel ve küçük ölçekli kurumsal elektrik tüketim verilerinin kayıt altına alınmasını, aylık maliyet ve değişim analizlerinin yapılmasını ve etkileşimli grafiklerle görselleştirilmesini sağlayan **3 katmanlı** bir web uygulamasıdır.

Proje; Agile (Kanban) görev takibi, Git Flow dal stratejisi, otomatik birim testleri (`pytest`), Sürekli Entegrasyon (GitHub Actions), Docker konteynerleştirme ve Bulut PaaS (Streamlit Community Cloud) dağıtım süreçlerini uçtan uca içermektedir.

---

## 🔗 Proje Bağlantıları

| Kaynak | Bağlantı |
| :--- | :--- |
| **Canlı Uygulama (Cloud PaaS)** | [https://energy-consumption-tracker-script57.streamlit.app/](https://energy-consumption-tracker-script57.streamlit.app/) |
| **Health Check Ucu** | [https://energy-consumption-tracker-script57.streamlit.app/_stcore/health](https://energy-consumption-tracker-script57.streamlit.app/_stcore/health) |
| **GitHub Deposu** | [https://github.com/script57/energy-consumption-tracker](https://github.com/script57/energy-consumption-tracker) |
| **Kanban Panosu (GitHub Projects)** | [https://github.com/users/script57/projects/1/views/1](https://github.com/users/script57/projects/1/views/1) |
| **CI/CD Pipeline (GitHub Actions)** | [https://github.com/script57/energy-consumption-tracker/actions](https://github.com/script57/energy-consumption-tracker/actions) |
| **Mimari Dokümantasyon** | [`docs/architecture.md`](docs/architecture.md) |

---

## 🎯 Temel Fonksiyonlar ve Fonksiyonel Gereksinimler

Uygulama, aşağıdaki **5 temel fonksiyonu** eksiksiz olarak gerçekleştirmektedir:

| ID | Fonksiyon | Açıklama | Durum |
| :--- | :--- | :--- | :--- |
| **FR-01** | **Tüketim Kaydı Ekleme ve Saklama** | Kullanıcının dönem (`YYYY-AA`), tüketim kategorisi, tüketim miktarı (kWh) ve birim fiyat (TL/kWh) girerek SQLite veritabanına kaydetmesi. | ✅ Tamamlandı |
| **FR-02** | **Özet Metrik Hesaplama** | Toplam tüketim (kWh), toplam fatura tutarı (TL), aylık ortalama tüketim ve en yüksek tüketim döneminin otomatik hesaplanıp metrik kartlarında gösterilmesi. | ✅ Tamamlandı |
| **FR-03** | **Aylık Karşılaştırma ve Değişim Analizi** | Ardışık dönemler arasındaki tüketim farkının (kWh) ve yüzdesel değişim oranının (%) Pandas ile hesaplanıp tablo halinde sunulması. | ✅ Tamamlandı |
| **FR-04** | **Görselleştirme ve Kategori Analizi** | Aylık elektrik tüketiminin ve kategori bazlı (*Genel Mesken*, *Aydınlatma*, *Isıtma / Kombi*, *İklimlendirme*) dağılımın bar grafikleriyle görselleştirilmesi. | ✅ Tamamlandı |
| **FR-05** | **Kayıt Listeleme, Silme ve Örnek Veri** | Tüm kayıtların listelenmesi, ilk açılışta örnek verilerin otomatik yüklenmesi ve istenen kaydın silinebilmesi. | ✅ Tamamlandı |

---

## 🏗️ Proje Yapısı ve Teknoloji Yığını

- **Dil & Framework:** Python 3.11, Streamlit, Pandas, SQLite
- **Test & CI/CD:** Pytest, GitHub Actions (`.github/workflows/ci.yml`)
- **Konteynerleştirme:** Docker (`python:3.11-slim`, `HEALTHCHECK`)
- **Bulut & İzleme:** Streamlit Community Cloud, `Manage app` logları, Python `logging`, `/_stcore/health`

```text
energy-consumption-tracker/
├── .github/workflows/ci.yml   # Otomatik test (CI) iş akışı
├── docs/architecture.md       # 3 katmanlı mimari ve veri modeli dokümantasyonu
├── src/
│   ├── app.py                 # Sunum katmanı (Streamlit arayüzü ve logging)
│   ├── analyzer.py            # İş mantığı katmanı (Pandas analiz fonksiyonları)
│   └── database.py            # Veri erişim katmanı (SQLite CRUD işlemleri)
├── tests/
│   └── test_analyzer.py       # 4 adet otomatik birim testi (pytest)
├── Dockerfile                 # Konteyner yapılandırması ve HEALTHCHECK
├── .dockerignore              # Docker imajına dahil edilmeyecek dosyalar
├── requirements.txt           # Python bağımlılıkları
└── README.md                  # Proje dokümantasyonu
```

---

## 🚀 Kurulum ve Çalıştırma

### 1. Yerel Ortamda (Python) Çalıştırma

```bash
# 1. Depoyu klonlayın
git clone https://github.com/script57/energy-consumption-tracker.git
cd energy-consumption-tracker

# 2. Bağımlılıkları yükleyin
pip install -r requirements.txt

# 3. Uygulamayı başlatın
streamlit run src/app.py
```

Uygulama varsayılan olarak `http://localhost:8501` adresinde açılır.

### 2. Otomatik Birim Testlerini Çalıştırma

```bash
pytest -v
```

### 3. Docker ile Konteynerleştirme ve Çalıştırma

```bash
# Docker imajını oluşturun
docker build -t energy-consumption-tracker .

# Konteyneri 8501 portunda başlatın
docker run -d -p 8501:8501 --name energy-tracker-container energy-consumption-tracker

# Konteyner sağlık durumunu (Up (healthy)) doğrulayın
docker ps
```

Konteyner çalışırken sağlık kontrolü ucunu doğrulamak için:
```bash
curl http://localhost:8501/_stcore/health
```

---

## 👤 Geliştirici

- **Ad Soyad:** Anıl Mevlüt Çalışkan
- **Öğrenci No:** 2304040302
- **Kurum:** Beykoz Üniversitesi – Yazılım Mühendisliği Bölümü
