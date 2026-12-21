# dashboard-vue

Halaman **Transactions**, **Accounts**, dan **Setting** dari design Figma BankDash., dibuat dengan **Vue 3 + Vite + Bootstrap 5**.

> link demo live : https://dashboard-vue-psi.vercel.app/

## Teknologi yang digunakan (stack)

| Teknologi | Kegunaan |
|---|---|
| **Vue 3** (`<script setup>`) | Membuat tampilan & logika halaman: data reaktif (`ref`), `computed`, `watch`, `props`, `emit`, `v-for`, `v-if`/`v-show`, `v-model`, dll. |
| **Vite 8** | Server development yang cepat (hot reload) dan bundler untuk build produksi |
| **Bootstrap 5** | Grid, utilitas layout, dan komponen dasar (tombol, form, dropdown, dll.) |
| **Bootstrap Icons** | Ikon di sidebar, header, kartu, dan tombol |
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

## Yang sudah jalan

- **Navigasi sidebar**: klik **Transactions**, **Accounts**, atau **Setting** untuk pindah halaman (judul header ikut berubah). Menu lain (Dashboard, Investments, dll) masih menampilkan toast "belum tersedia".
- **Halaman Transactions**:
  - 2 kartu bank, grafik My Expense, Recent Transactions
  - Tab **All Transactions / Income / Expense**, pagination (4 halaman) + smooth scroll
  - Search di header menyaring transaksi berdasarkan nama, ID, atau tipe
  - Tombol **Download** mengunduh file bukti transaksi `.txt`
  - Tombol **+ Add Card** menampilkan toast info
- **Halaman Accounts**:
  - 4 kartu ringkasan: My Balance, Income, Expense, Total Saving
  - **Last Transaction** (3 baris; di mobile kolom tipe/kartu/status disembunyikan)
  - **My Card** (kartu biru + See All)
  - **Debit & Credit Overview** (grafik batang 7 hari: biru Debit, amber/oranye Credit, tumbuh dari bawah)
  - **Invoices Sent** (4 invoice)
  - Search di header menyaring Last Transaction & Invoices Sent
- **Halaman Setting**:
  - Kartu putih dengan 3 tab: **Edit Profile**, **Preferences**, **Security** (tab aktif ditandai garis biru)
  - **Edit Profile**: foto profil bulat dengan tombol pensil, form 10 kolom (Your Name, User Name, Email, Password, Date of Birth, Present Address, Permanent Address, City, Postal Code, Country), dan tombol **Save**
  - Form memakai `v-model`, jadi semua kolom bisa diubah langsung
  - Klik tombol pensil untuk mengganti foto profil (file gambar, maks 2 MB): foto di form dan di header langsung ikut berubah
  - Tombol **Save** mengecek nama & email lalu menampilkan toast "Profil berhasil disimpan"
  - **Preferences**: dropdown Currency & Time Zone, bagian **Notification** dengan 3 switch (2 menyala, 1 mati), dan tombol **Save** dengan toast "Preferensi berhasil disimpan"
  - **Security**: switch **Two-factor Authentication** (awal menyala), form **Current Password** & **New Password** (lebar setengah di desktop), dan tombol **Save**
  - Tombol **Save** di Security: kalau password kosong → toast "Keamanan berhasil disimpan"; kalau diisi → dicek dulu (keduanya harus diisi, password baru minimal 8 karakter) lalu toast "Password berhasil diubah"
  - Isian tiap tab tidak hilang saat pindah tab (memakai `v-show`)
- **Responsif**:
  - Mobile (<768px): sidebar jadi drawer (tombol hamburger), ringkasan 2x2, semua bagian ditumpuk, Last Transaction jadi 3 kolom, form Setting 1 kolom dengan foto di tengah dan tombol Save lebar penuh
  - Tablet (768–991px): sidebar tetap tampil, ringkasan 2x2, semua bagian ditumpuk, kartu biru dibatasi lebarnya, form Setting tetap 2 kolom dengan foto di tengah atas
  - Desktop kecil (992–1199px): ringkasan 4 kolom, konten dibuat lebih ringkas, foto Setting di kiri form, switch notifikasi & 2FA mengecil (44×24), input Security setengah lebar
  - Desktop (≥1200px): ringkasan 4 kolom, grid 2 kolom (8/4), tinggi kartu grafik & invoice sama, Setting foto di kiri form 2 kolom, switch 56×31, input Security setengah lebar (maks. 510px)
- **Interaksi & microinteraction**:
  - Hover pada menu sidebar, tombol, kartu, baris tabel, tab, input, dan pagination
  - Switch notifikasi bisa diklik (track berubah teal + knob bergeser halus) dan fokus keyboard terlihat
  - Animasi fade-up saat halaman dimuat, fade halus saat ganti halaman, bar chart tumbuh dari bawah
  - Menu avatar membuka dropdown profil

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

## Catatan

- Halaman lain (Dashboard, Investments, Credit Cards, dll) belum dibuat, baru terhubung lewat toast.
- Halaman Accounts & Setting dibuat tanpa aset gambar tambahan: ikon memakai Bootstrap Icons, sedangkan logo, foto profil, dan chip card memakai aset asli yang sama.
- Foto profil yang di-upload di Setting disimpan di memori (`App.vue`) sebagai blob URL, jadi hanya bertahan selama halaman belum di-refresh.
- Teks notifikasi mengikuti tulisan di design Figma ("I send or receive digita currency", "There are recommendation for my account").
- Brand **BankDash.** dan ikon menu sidebar (Bootstrap Icons) tetap dipakai seperti halaman sebelumnya, mengikuti keputusan desain awal.
- Kode dibuat sesederhana mungkin tanpa komentar berlebihan supaya mudah dibaca pemula Vue; penjelasan tiap file dan fitur ada di README ini.
