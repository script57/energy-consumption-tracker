# Enerji Tüketim Takip Sistemi (Energy Consumption Tracker)

**Ders:** YZM6443 - Modern Yazılım Mühendisliği: Bulut ve DevOps  
**Öğrenci:** Anıl Mevlüt Çalışkan (2304040302)  
**İş Alanı:** Enerji (Energy & Utilities)

## Canlı Demo (Cloud Deployment)
- **Canlı Uygulama URL:** [https://energy-consumption-tracker-script57.streamlit.app/](https://energy-consumption-tracker-script57.streamlit.app/)
- **Health Check Endpoint:** `https://energy-consumption-tracker-script57.streamlit.app/_stcore/health`

## Proje Tanımı
Elektrik tüketim verilerinin (kWh) kaydedilmesini, maliyetlerinin hesaplanmasını, Pandas ile aylık karşılaştırmalı analizinin yapılmasını ve Streamlit üzerinden grafiksel olarak görselleştirilmesini sağlayan 3 katmanlı, bulut tabanlı uygulamadır.

## Mimari Yapı (3-Tier Architecture)
- **Sunum Katmanı (UI):** Streamlit (`src/app.py`)
- **İş Mantığı Katmanı (Logic):** Pandas tabanlı veri analizi ve hesaplama modülü
- **Veri Katmanı (Data):** SQLite veritabanı

## Temel Fonksiyonlar
1. **Tüketim Kaydı Ekleme ve Listeleme:** Dönem, kategori, tüketim miktarı (kWh) ve birim fiyat (TL/kWh) kaydı.
2. **Otomatik Maliyet Hesaplama:** Toplam fatura tutarı ve ortalama aylık tüketim analizi.
3. **Aylık Karşılaştırma Analizi (Pandas):** Aylar arası tüketim farkları ve yüzdesel değişim analizi.
4. **Görsel Analiz ve Grafikler:** Streamlit üzerinde aylık tüketim trend grafikleri.

## Kullanılan Teknolojiler
- Python 3.11, Streamlit, Pandas, SQLite, Pytest, Git, GitHub Actions (CI), Docker, Streamlit Community Cloud

## Kurulum ve Çalıştırma

### 1. Yerel Ortamda Çalıştırma
```bash
pip install -r requirements.txt
streamlit run src/app.py
