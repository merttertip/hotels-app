# 🏨 Hotels App

Konaklama noktalarını listeleyen, filtreleyen, detaylarını gösteren ve yeni kayıt ekleyebilen full-stack otel/konaklama uygulaması.

![](Screen.gif)

## 📌 Proje Hakkında

Hotels App, kullanıcıların farklı şehirlerdeki konaklama seçeneklerini inceleyebildiği bir web uygulamasıdır. Uygulamada konaklama noktaları listelenebilir, ada veya konuma göre filtrelenebilir, fiyat ve puana göre sıralanabilir, detay sayfasından özellikler görüntülenebilir ve yeni konaklama noktası eklenebilir.

## ✨ Özellikler

- Konaklama noktalarını listeleme
- Konuma göre filtreleme
- Konaklama adına göre arama
- Fiyat ve puana göre sıralama
- Detay sayfasında açıklama, özellikler, puan ve görselleri görüntüleme
- Google Maps Embed ile konum gösterimi
- Yeni konaklama noktası oluşturma
- Konaklama noktasını silme
- Form doğrulama ve kullanıcı bildirimleri

## 🛠️ Teknolojiler

### 🎨 Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- TanStack Query
- Axios
- Formik
- Yup
- React Toastify
- Lucide React

### ⚙️ Backend

- Node.js
- Express.js
- CORS
- Nodemon
- JSON dosyası ile veri saklama

## 📁 Proje Yapısı

```txt
hotels-app/
├── backend/       # Express.js API ve data.json verileri
├── frontend/      # React + TypeScript + Vite arayüzü
└── README.md      # GitHub proje dökümanı
```

## 🚀 Kurulum

Projeyi çalıştırmak için backend ve frontend klasörlerini ayrı terminallerde başlatın.

### ⚙️ Backend

```bash
cd backend
npm install
npm start
```

Backend varsayılan olarak şu adreste çalışır:

```txt
http://localhost:4001
```

### 🎨 Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend Vite tarafından verilen localhost adresinde çalışır.

## 🔐 Ortam Değişkenleri

Google Maps Embed özelliği için `frontend/.env` dosyasında aşağıdaki değişken tanımlanmalıdır:

```env
VITE_MAPS_API_KEY=your_google_maps_api_key
```

Gerçek API anahtarınızı GitHub'a yüklememeye dikkat edin.

## 🔌 API Endpointleri

Backend API base URL:

```txt
http://localhost:4001/api
```

| Method | Endpoint     | Açıklama                                     |
| ------ | ------------ | -------------------------------------------- |
| GET    | `/places`    | Tüm konaklama noktalarını getirir            |
| GET    | `/place/:id` | Seçili konaklama noktasının detayını getirir |
| POST   | `/places`    | Yeni konaklama noktası oluşturur             |
| DELETE | `/place/:id` | Seçili konaklama noktasını siler             |

### 🔎 Filtreleme ve Sıralama Örnekleri

```txt
GET /api/places?location=Rize
GET /api/places?title=villa
GET /api/places?order=price-asc
GET /api/places?order=rating-desc
```

Desteklenen sıralama değerleri:

- `price-asc`: En ucuzdan en pahalıya
- `price-desc`: En pahalıdan en ucuza
- `rating-asc`: En düşük puandan en yüksek puana
- `rating-desc`: En yüksek puandan en düşük puana

## 🧭 Sayfalar

- `/`: Ana sayfa, filtreleme ve konaklama listesi
- `/place/:id`: Konaklama detay sayfası
- `/admin/create`: Yeni konaklama oluşturma formu

## 📝 Geliştirme Notları

- Frontend API istekleri `http://localhost:4001/api` adresine gönderilir.
- Backend verileri `backend/data.json` dosyasından okur ve yeni kayıtları aynı dosyaya yazar.
- Yeni oluşturulan konaklama noktaları için otomatik `id` ve örnek görsel URL'si üretilir.

## 🇬🇧 Project Summary

Hotels App is a full-stack accommodation listing project built with React, TypeScript, Vite, Tailwind CSS, and Express.js. Users can browse accommodation places, filter them by location or name, sort results by price or rating, view detailed place information with map support, create new places, and delete existing records. The backend serves a simple REST API and stores data in a local JSON file.
