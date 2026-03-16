# Özkoç Temizlik Web Sitesi

Temizlik hizmetleri için kurumsal web sitesi ve admin paneli.

## Sayfalar

- **Ana Sayfa** – `index.html`
- **Hakkımızda (Kurumsal)** – `kurumsal.html` – Marka hikayesi, kurucu, tarihçe, değerler, KVKK
- **Hizmetler** – `hizmetler.html` – Paketler ve fiyatlar
- **Kariyer** – `kariyer.html` – Piyasadan farkımız, kadın gücüne değer
- **Referanslar** – `referanslar.html`

## Admin Paneli

Admin ile tüm metinleri ve görselleri değiştirebilir, yeni paket/referans ekleyebilirsiniz.

1. Sunucuyu başlatın (aşağıya bakın).
2. Tarayıcıda **http://localhost:3000/admin** adresine gidin.
3. Varsayılan şifre: **admin123** (`.env` ile değiştirin).

## Çalıştırma

```bash
npm install
cp .env.example .env
# .env içinde ADMIN_PASSWORD ve SESSION_SECRET değerlerini düzenleyin
npm start
```

- Site: http://localhost:3000
- Admin: http://localhost:3000/admin

## Yapı

- `data/content.json` – Tüm sayfa içeriği (admin ile düzenlenir)
- `uploads/` – Yüklenen görseller
- `server.js` – Express API (içerik okuma/yazma, giriş, dosya yükleme)
- `content-loader.js` – Sayfaların `/api/content` ile içeriği doldurması
- `admin/index.html` – Admin arayüzü

## Şablonlar

Sayfalar mevcut Bloom R temasını (web.css) kullanır. Menü ve footer tüm sayfalarda aynı yapıdadır.
