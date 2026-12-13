# Full Stack Blog Platform — Frontend

Bu branch, **Full Stack Blog Platform** projesinin **Next.js 16 (App Router)** ve **React 19** ile geliştirilmiş kullanıcı arayüzünü (Frontend) içerir.

> **Repo / Branch Yapısı**
> | Branch | İçerik |
> | --- | --- |
> | [**`main`**](https://github.com/erimlers/full-stack-blog/tree/main) | **Backend (Node.js, Express 5, MongoDB, Socket.io)** — Projenin genel tanıtımı ve API kurulumu |
> | **`frontend`** *(şu an buradasınız)* | **Frontend (Next.js 16, React 19, Redux Toolkit, Tailwind CSS v4)** |

---

## Özellikler

- **Next.js 16 (App Router) & React 19:** Modern yönlendirme ve yüksek performanslı bileşen mimarisi
- **Redux Toolkit:** Kimlik doğrulama (`authSlice`), gönderiler (`postSlice`), profil (`profileSlice`) ve bildirimler (`notificationSlice`) için merkezi state yönetimi
- **Zengin Markdown Editör:** `@uiw/react-md-editor` ile canlı önizlemeli yazı oluşturma ve düzenleme
- **Gerçek Zamanlı Bildirimler:** `socket.io-client` ile yorum, yanıt ve beğeni etkileşimlerinde anlık bildirim akışı
- **Responsive UI & Tema Desteği:** Tailwind CSS v4, mobil/masaüstü uyumlu navigasyon, `next-themes` ile Aydınlık/Karanlık (Light/Dark) mod ve yükleme iskeletleri (skeleton loaders)
- **Form & API Yönetimi:** `react-hook-form` ile performanslı form kontrolü, `axios` ile merkezi API istemcisi

---

## Kullanılan Teknolojiler

- **Framework & UI:** Next.js 16, React 19, Tailwind CSS v4, Lucide React, next-themes
- **State & Veri Akışı:** Redux Toolkit, React Redux, Axios, Socket.io Client
- **Editör & Formlar:** UIW React MD Editor, React Hook Form

---

## Sayfa ve Klasör Yapısı

```text
├── src/app/
│   ├── page.js                 # Ana sayfa / yazı akışı
│   ├── posts/                  # Yazı listesi, detay ([id]), oluşturma (create) ve düzenleme (edit/[id])
│   ├── search/                 # Arama ve etiket filtreleme
│   ├── saved/                  # Kaydedilen yazılar
│   ├── profile/[username]/     # Kullanıcı profil sayfası
│   ├── dashboard/              # Yazı yönetim paneli
│   └── settings/               # Hesap ve profil ayarları
├── components/                 # Auth, yorumlar, navbar/footer, kartlar, modallar ve skeleton bileşenleri
├── store/                      # Redux store ve slice'lar (auth, post, profile, notification)
└── lib/                        # Axios istemcisi, endpoint tanımları ve yardımcı fonksiyonlar
```

---

## Kurulum ve Çalıştırma

> **Not:** Frontend'in çalışabilmesi için önce [`main` branch](https://github.com/erimlers/full-stack-blog/tree/main) üzerindeki Backend API sunucusunun ayakta olması gerekir.

1. `frontend` branch'ini klonlayın ve bağımlılıkları yükleyin:
   ```bash
   git clone -b frontend https://github.com/erimlers/full-stack-blog.git blog-frontend
   cd blog-frontend
   npm install
   ```

2. Proje kök dizininde `.env.local` dosyası oluşturup Backend API adresini tanımlayın:
   ```env
   NEXT_PUBLIC_API_URL=http://localhost:5000
   ```

3. Geliştirme sunucusunu başlatın:
   ```bash
   npm run dev
   ```

Tarayıcınızdan `http://localhost:3000` adresinden uygulamaya erişebilirsiniz.
