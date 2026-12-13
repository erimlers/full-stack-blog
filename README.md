# Full Stack Blog Platform

Modern, gerçek zamanlı bildirim destekli **Full Stack Blog Uygulaması**. Kullanıcıların Markdown formatında yazı yayımlayabildiği, iç içe (nested) yorum ve yanıt paylaşabildiği, beğeni ve kaydetme işlemleri yapabildiği, e-posta doğrulamalı ve güvenlik odaklı uçtan uca bir web platformudur.

> **Repo / Branch Yapısı**
> Bu repository iki ana branch üzerinde yapılandırılmıştır:
>
> | Branch | İçerik | Teknolojiler |
> | --- | --- | --- |
> | **`main`** *(şu an buradasınız)* | **Backend (RESTful API & Socket.io)** | Node.js, Express 5, MongoDB, Mongoose, JWT, Socket.io |
> | [**`frontend`**](https://github.com/erimlers/full-stack-blog/tree/frontend) | **Frontend (Web Arayüzü)** | Next.js 16 (App Router), React 19, Redux Toolkit, Tailwind CSS v4 |

---

## Genel Özellikler (Full Stack)

### Frontend ([`frontend`](https://github.com/erimlers/full-stack-blog/tree/frontend) branch)
- **Next.js 16 (App Router) & React 19** ile modern, hızlı ve SEO uyumlu sayfa mimarisi
- **Redux Toolkit** ile merkezi durum yönetimi (`auth`, `post`, `profile`, `notification` slice'ları)
- **Markdown Editör (`@uiw/react-md-editor`)** ile zengin yazı oluşturma ve düzenleme
- **Gerçek Zamanlı Bildirimler** (`socket.io-client`) — yorum, yanıt ve beğeni etkileşimlerinde anlık bildirim
- **Responsive Tasarım & Tema Desteği** — Tailwind CSS v4, mobil/masaüstü navigasyon, `next-themes` ile Aydınlık/Karanlık mod ve skeleton yükleme ekranları
- **Kapsamlı Sayfalar:** Yazı akışı, yazı detay & düzenleme, arama/etiket filtreleme, kaydedilenler, kullanıcı profili, yönetim paneli ve ayarlar

### Backend (`main` branch)
- **Kimlik Doğrulama & Güvenlik:** JWT + `HttpOnly` çerez tabanlı oturum yönetimi, `bcrypt` parola hash'leme, `Nodemailer` ile e-posta doğrulaması
- **API Koruma Katmanı:** `Helmet`, yapılandırılmış `CORS`, `express-rate-limit` (kimlik doğrulama ve genel istekler için ayrı hız sınırları) ve `compression`
- **Doğrulama & Medya:** `Joi` ile istek validasyonu, `Multer` ile dosya/görsel yükleme
- **Gerçek Zamanlı İletişim:** `Socket.io` ile anlık bildirim akışı
- **Modüler MVC Mimarisi:** `auth`, `posts`, `comments` (iç içe yorum/yanıt), `users` ve `notifications` modülleri ile merkezi hata yönetimi

---

## Teknoloji Yığını

| Katman | Teknolojiler |
| --- | --- |
| **Backend (`main`)** | Node.js, Express.js (v5), MongoDB, Mongoose, JWT, bcrypt, Socket.io, Joi, Multer, Nodemailer, Helmet, express-rate-limit, date-fns |
| **Frontend ([`frontend`](https://github.com/erimlers/full-stack-blog/tree/frontend))** | Next.js 16, React 19, Redux Toolkit, Tailwind CSS v4, Axios, Socket.io Client, React Hook Form, UIW React MD Editor, next-themes, Lucide React |

---

## Backend Klasör Yapısı (`main` branch)

```text
├── app.js                     # Express uygulaması ve middleware yapılandırması
├── server.js                  # HTTP sunucusu ve Socket.io başlatma
└── src/
    ├── app/
    │   ├── auth/              # Kayıt, giriş, e-posta doğrulama
    │   ├── posts/             # Yazı CRUD, beğeni, kaydetme, filtreleme
    │   ├── comments/          # Yorum ve iç içe yanıt (reply) yönetimi
    │   ├── users/             # Kullanıcı profili ve hesap işlemleri
    │   └── notifications/     # Bildirim kayıtları ve okundu durumu
    ├── config/                # MongoDB bağlantısı ve CORS ayarları
    ├── middlewares/           # Auth, rate limiter, upload, Joi validasyonları, errorHandler
    ├── routers/               # Ana API yönlendiricisi (/auth, /posts, /notifications, /)
    ├── utils/                 # Mail gönderimi, tarih formatlama, standart yanıt/hata sınıfları
    └── socket.js              # Socket.io olay yönetimi
```

---

## Kurulum ve Çalıştırma

Uygulamayı yerel ortamda tam (Full Stack) olarak çalıştırmak için `main` (Backend) ve `frontend` (Frontend) branch'lerini ayrı klasörlerde başlatabilirsiniz.

### 1. Backend Kurulumu (`main` branch)

```bash
git clone -b main https://github.com/erimlers/full-stack-blog.git blog-backend
cd blog-backend
npm install
```

Proje kök dizininde `.env` dosyası oluşturun:

```env
PORT=5000
DB_URL=mongodb://localhost:27017/full-stack-blog
JWT_SECRET_KEY=guclu_bir_gizli_anahtar
EMAIL_USER=ornek@gmail.com
EMAIL_PASSWORD=uygulama_sifresi
NODE_ENV=development
```

Sunucuyu başlatın:

```bash
npm run dev
```

### 2. Frontend Kurulumu ([`frontend`](https://github.com/erimlers/full-stack-blog/tree/frontend) branch)

```bash
git clone -b frontend https://github.com/erimlers/full-stack-blog.git blog-frontend
cd blog-frontend
npm install
```

Frontend kök dizininde `.env.local` dosyası oluşturun:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Geliştirme sunucusunu başlatın:

```bash
npm run dev
```

Tarayıcınızdan `http://localhost:3000` adresine giderek uygulamayı kullanabilirsiniz. Frontend detayları için [`frontend` branch README](https://github.com/erimlers/full-stack-blog/tree/frontend) sayfasına göz atabilirsiniz.
