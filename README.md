# 📰 GoNgaji CMS Article

Sistem **Content Management System (CMS)** untuk mengelola artikel, kategori, dan tag pada ekosistem **GoNgaji**, dibangun menggunakan **Next.js 13 (App Router)**, **TypeScript**, dan **PrimeReact (Sakai React)**.

## ✨ Fitur Utama
- 🔐 **Autentikasi Lengkap**: Halaman *Sign In*, *Sign Up*, *Sign Out*, *Access Denied*, dan *Error handling* (`app/(full-page)/auth/*`).
- 📊 **Dashboard Admin**: Ringkasan statistik dan navigasi manajemen konten (`app/(main)/Dashboard.tsx`).
- ✍️ **Manajemen Artikel (CRUD)**:
  - Daftar seluruh artikel (`app/(main)/articles/page.tsx`)
  - Buat artikel baru dengan rich-text editor **Quill** (`app/(main)/articles/create/page.tsx`)
  - Edit artikel berdasarkan slug (`app/(main)/articles/edit/[article_slug]/page.tsx`)
  - Pratinjau & detail artikel (`app/(main)/articles/article_view/[slug]/page.tsx` & `detail/page.tsx`)
- 🏷️ **Manajemen Kategori & Tag**: Pengelolaan kategori (`articles/categories`) dan tag artikel (`articles/tags`).
- 🔄 **Data Fetching Modern**: Menggunakan **TanStack React Query** + **Axios** + **js-cookie** untuk manajemen sesi dan cache.

## 🛠️ Tech Stack
- **Framework**: Next.js `^13.4.8` & React `18.2.0`
- **Bahasa**: TypeScript `5.1.3`
- **UI & Styling**: PrimeReact `10.2.1`, PrimeFlex, PrimeIcons
- **Editor & Visualisasi**: Quill `^2.0.3`, Chart.js `4.2.1`
- **State / Networking**: TanStack React Query `^5.100.9`, Axios

## 📁 Struktur Direktori
```text
app/
├── (full-page)/auth/   # Halaman login, register, signout, & error
├── (main)/
│   ├── articles/       # List, create, edit, view, categories, & tags
│   ├── Dashboard.tsx   # Halaman utama dashboard CMS
│   └── documentation/  # Dokumentasi internal template
```

## 🚀 Cara Instalasi & Penggunaan

### 1. Prasyarat
- Node.js `>= 18`
- npm / yarn / pnpm

### 2. Instalasi
```bash
git clone https://github.com/RANZEIN/next-gongaji-cms-article.git
cd next-gongaji-cms-article
npm install
```

### 3. Menjalankan Server Development
```bash
npm run dev
```
Buka [http://localhost:3000](http://localhost:3000) di browser.

### 4. Build Production
```bash
npm run build
npm run start
```
*(Production server berjalan di port `8080` sesuai script `next start -p 8080`.)*
