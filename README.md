# dashboard-vue

Halaman **Transactions**, **Accounts**, dan **Setting** dari design Figma BankDash., dibuat dengan **Vue 3 + Vite + Bootstrap 5**.

> link demo live : https://dashboard-vue-psi.vercel.app/

## Teknologi yang digunakan (stack)

| Teknologi | Kegunaan |
|---|---|
| **Vue 3** (`<script setup>`) | Membuat tampilan & logika halaman: data reaktif (`ref`), `computed`, `watch`, `props`, `emit`, `v-for`, `v-if`/`v-show`, `v-model`, dll. |
| **Vite 8** | Server development yang cepat (hot reload) dan bundler untuk build produksi |
| **Bootstrap 5** | Grid, utilitas layout, dan komponen dasar (tombol, form, dropdown, dll.) |
| **Bootstrap Icons** | Ikon di header, tombol, pagination, dan empty state (ikon sidebar & halaman Accounts memakai SVG custom sesuai design Figma) |
| **CSS custom** (`src/style.css`) | Warna, ukuran, font, animasi, dan tampilan responsive sesuai design Figma |
| **Vercel** | Hosting gratis + auto-deploy setiap ada push ke GitHub |

Semua kode Vue ada di folder `src/` dan ditulis sesederhana mungkin tanpa komentar berlebihan supaya mudah dipelajari pemula.

## Cara menjalankan project secara lokal

**Yang dibutuhkan:**
- [Node.js](https://nodejs.org) versi **22.12+** (disarankan **24.x**; di Vercel memakai Node `24.x`)
- **npm** (sudah ikut terpasang bersama Node.js)
- Git (untuk clone repository)

**Langkah-langkah:**

```bash
# 1. Clone repository (kalau belum punya foldernya)
git clone https://github.com/zeovarince/dashboard-vue.git
cd dashboard-vue

# 2. Install semua dependency
npm install

# 3. Jalankan server development
npm run dev
```

4. Buka link yang muncul di terminal, biasanya **http://localhost:5173**.
5. Setiap perubahan di folder `src/` langsung terlihat di browser (hot reload). Tekan `Ctrl + C` di terminal untuk menghentikan server.

**Mencoba hasil build produksi di lokal (opsional):**

```bash
npm run build
npm run preview
```

`npm run build` membuat folder `dist/`, lalu `npm run preview` menjalankan hasilnya di lokal (biasanya **http://localhost:4173**).

**Daftar perintah npm:**

| Perintah | Fungsi |
|---|---|
| `npm run dev` | Jalankan server development (hot reload) |
| `npm run build` | Build versi produksi ke folder `dist/` |
| `npm run preview` | Jalankan hasil build `dist/` di lokal |
| `npx vercel --prod` | Deploy manual ke Vercel (opsional) |

## Deploy ke Vercel (auto redeploy)

Proyek Vercel **dashboard-vue** sudah terhubung ke repo GitHub `zeovarince/dashboard-vue` (branch `main`).

- **Push ke branch `main`** → Vercel otomatis build ulang dan deploy ke production (URL utama).
- **Push ke branch lain / Pull Request** → Vercel otomatis membuat Preview Deployment (URL terpisah untuk cek dulu).
- Tidak perlu build manual; cukup `git add`, `git commit`, lalu `git push`.

Pengaturan build (ada di `vercel.json`):

| Pengaturan | Nilai |
|---|---|
| Framework | Vite |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Node.js | `24.x` (lihat `engines` di `package.json`) |

Deploy manual dari terminal (opsional): `npx vercel --prod`

Cek daftar deployment: `npx vercel ls`

Catatan: folder `.vercel` (berisi link proyek lokal) sudah masuk `.gitignore`, jadi tidak ikut ter-commit.

## Struktur folder

```text
public/
└─ favicon.png                  # favicon browser (logo BankDash)

src/
├─ App.vue                      # susun layout + pindah halaman (Transactions / Accounts / Setting)
├─ main.js                      # entry point, import bootstrap & style
├─ style.css                    # semua styling custom (warna, card, tabel, form, switch, responsive)
├─ assets/
│  ├─ logo.png                  # logo BankDash (sidebar)
│  ├─ avatar.png                # foto profil (header & Setting)
│  └─ chip.png                  # chip card di kartu
├─ data/
│  └─ transactions.js           # data dummy transaksi (halaman Transactions)
├─ pages/
│  ├─ TransactionsPage.vue      # isi halaman Transactions
│  ├─ AccountsPage.vue          # isi halaman Accounts
│  └─ SettingPage.vue           # isi halaman Setting (kartu + 3 tab)
└─ components/
   ├─ AppSidebar.vue            # sidebar menu + drawer mobile (pindah halaman)
   ├─ SidebarIcon.vue           # ikon SVG custom menu sidebar (sesuai design Figma)
   ├─ AccountIcon.vue           # ikon SVG custom halaman Accounts (ringkasan, transaksi, invoice)
   ├─ AppHeader.vue             # judul, search, tombol ikon, avatar dropdown
   ├─ MyCards.vue               # kartu biru & putih (Transactions)
   ├─ ExpenseChart.vue          # grafik batang My Expense (Transactions)
   ├─ RecentTransactions.vue    # tab, tabel/list transaksi, search, download
   ├─ PaginationBar.vue         # tombol Previous, nomor halaman, Next
   ├─ AccountStats.vue          # 4 kartu ringkasan (Accounts)
   ├─ LastTransactions.vue      # kartu Last Transaction (Accounts)
   ├─ AccountCard.vue           # My Card + See All (Accounts)
   ├─ DebitCreditChart.vue      # grafik Debit & Credit Overview (Accounts)
   ├─ InvoicesSent.vue          # kartu Invoices Sent (Accounts)
   ├─ ProfileForm.vue           # foto profil + form Edit Profile + Save (Setting)
   ├─ PreferencesForm.vue       # Currency, Time Zone, switch notifikasi (Setting)
   └─ SecurityForm.vue          # switch 2FA + Change Password + Save (Setting)
```

## Warna (mengikuti design Figma)

| Kegunaan | Kode |
|---|---|
| Biru utama (menu aktif, tab, tombol, bar Debit, tombol Save) | `#1814F3` |
| Biru ikon (transaksi, Income, ikon biru) | `#396AFF` |
| Teks utama | `#343C6A` |
| Teks kedua (header tabel, label, tanggal, isi input) | `#718EBF` |
| Merah (pengeluaran / nominal minus) | `#FE5C73` |
| Hijau (pemasukan / nominal plus) | `#16DBAA` |
| Ikon teal (saving, spotify, apple) | `#16DBCC` |
| Ikon pink (expense, emily, william) | `#FF82AC` |
| Ikon kuning/amber (balance, invoice Michael) | `#FFBB38` |
| Latar ikon: kuning / biru / pink / teal | `#FFF5D9` / `#E7EDFF` / `#FFE0EB` / `#DCFAF8` |
| Batang Credit grafik (desktop / mobile) | `#FCAA0B` / `#FC7900` |
| Legenda Debit / Credit | `#3861D5` / `#E45C97` |
| Gradasi kartu biru | `#2D60FF → #539BFF` |
| Border input form Setting | `#DFEAF2` |
| Teks label form Setting | `#232323` |
| Judul bagian Setting ("Notification", "Two-factor Authentication", "Change Password") | `#333B69` |
| Switch notifikasi ON / OFF | `#16DBCC` / `#DFEAF2` |
| Garis tab Setting (desktop / mobile) | `#F4F5F7` / `#EBEEF2` |
| Abu-abu menu sidebar | `#B1B1B1` |
| Border | `#E6EFF5` |
| Latar halaman | `#F5F7FA` |
