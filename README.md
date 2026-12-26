🇹🇷 Türkçe | [🇬🇧 English](README.en.md)

# Modüler Kurum Platformu

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![PostgreSQL 18](https://img.shields.io/badge/PostgreSQL_18-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![React 19](https://img.shields.io/badge/React_19-149ECA?style=for-the-badge&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white) ![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white) ![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) 

## 📌 Genel Bakış

Kurum grupları için **modüler mimariyle** tasarlanan platform. Ortak çekirdek, tasarım sistemi ve API sözleşmeleri üzerine yeni modüller eklenecek şekilde kurgulandı. İlk olarak eğitim modülü geliştiriliyor.

> 🚧 Geliştirme aşamasında.

## 📈 Geliştirme İstatistikleri

| 16 pull request | 16 issue | 8 dal |
| :---: | :---: | :---: |

## 🧩 Monorepo Bileşenleri

| Bileşen | Görevi | Teknoloji |
| --- | --- | --- |
| Backend | Modüler API ve ortak platform katmanı | Go, pgx, PostgreSQL |
| Sözleşmeler | API ve olay tanımları | OpenAPI |
| Kimlik arayüzü | Oturum ekranları | React 19, Vite |
| Panel uygulamaları | Modül bazlı yönetim arayüzleri | React 19, Tailwind CSS |
| Tasarım sistemi | Ortak arayüz bileşenleri ve tasarım değişkenleri | Radix UI, Lucide |
| API istemcisi | Sözleşmeden otomatik üretilen tipli istemci | openapi-typescript |

## 🛠️ Teknoloji Yığını

| Alan | Araçlar |
| --- | --- |
| Backend | Go, pgx, oapi-codegen, goose |
| Veritabanı | PostgreSQL 18 |
| Web | React 19, TypeScript, Vite, Tailwind CSS, Radix UI |
| Monorepo | pnpm workspaces, Turborepo |
| Test ve kalite | Go testing, Vitest, Testing Library, ESLint |
| Ortam | Docker Compose, Caddy, Mailpit |

## ⚙️ Mühendislik Yaklaşımı

- **Sözleşme öncelikli API:** Sunucu ve istemci tipleri aynı OpenAPI tanımından üretilir
- **Sürümlenen veritabanı:** Şema değişiklikleri migration ile yönetilir
- **Ortak tasarım sistemi:** Paneller aynı bileşenleri kullanır
- Docker ile tekrarlanabilir yerel geliştirme ortamı

## 🔄 Geliştirme ve Yayın Süreci

```mermaid
flowchart LR
    A[Issue] --> B[Geliştirme] --> C[Pull request] --> D[İnceleme ve test] --> E[Staging] --> F[Production]
```

| Aşama | Yapılan iş |
| --- | --- |
| Planlama | İş tanımlanır ve issue açılır |
| Geliştirme | Değişiklik ayrı bir dalda yapılır |
| Kalite kontrol | Pull request test edilir |
| Staging | Değişiklik canlıya benzer ortamda doğrulanır |
| Production | Onaylanan sürüm yayınlanır |

## 👤 Rolüm: Teknik Ekip Lideri

Projede işin tanımlanmasından canlıya alınmasına kadarki akışı yönettim:

- **İş planlama:** İhtiyaçları issue'lara dönüştürmek
- **Kalite kontrol:** Pull request'leri test etmek
- **Staging yayınları:** Değişiklikleri staging ortamına almak ve doğrulamak
- **Production yayınları:** Onaylanan sürümleri canlıya almak

---

> 🔒 Bu proje özel bir kod tabanıdır. Kaynak kod, iş mantığı ve müşteri bilgileri paylaşılmaz.
