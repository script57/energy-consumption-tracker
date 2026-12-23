# Sistem Mimarisi (System Architecture)

Bu belge, **Enerji Tüketim Takip Sistemi (Energy Consumption Tracker)** uygulamasının 3 katmanlı yazılım mimarisini (3-Tier Architecture), veri akışını ve bulut/DevOps dağıtım yapısını açıklar.

## 1. 3 Katmanlı Mimari Yapı (3-Tier Architecture)

Uygulama, modülerlik, test edilebilirlik ve kolay bakım sağlamak amacıyla birbirinden ayrılmış üç temel katmandan oluşur:

```mermaid
flowchart TD
    User((Kullanıcı)) -->|HTTP / Tarayıcı| UI[Sunum Katmanı: Streamlit UI<br/>src/app.py]
    UI -->|Veri Girişi & İstek| Logic[İş Mantığı Katmanı: Pandas Analyzer<br/>Analiz, Maliyet ve Aylık Karşılaştırma]
    Logic -->|CRUD İşlemleri| DB[(Veri Katmanı: SQLite DB<br/>Kalıcı Enerji Kayıtları)]
    DB -->|Ham Veri| Logic
    Logic -->|İşlenmiş Metrikler & Grafikler| UI
