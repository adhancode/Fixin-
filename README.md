# Fixin' Design System

Dokumen ini adalah sumber referensi visual dan aturan UI untuk aplikasi
**fixin'**. Sistem ini dirancang agar terasa profesional, tepercaya, praktis,
dan tetap dekat dengan pengguna serta Mitra UMKM lokal.

Semua token implementasi berada di `src/index.css` pada bagian `@theme`.
Komponen dasar bersama berada di `src/design-system.tsx`.

---

## 1. Color Palette dan Semantic Colors

### Brand colors

| Token | Hex | Penggunaan |
| --- | --- | --- |
| `brand` | `#172C6E` | Header, tombol utama standar, identitas dan elemen kepercayaan |
| `brand-hover` | `#203A86` | Hover tombol atau permukaan brand |
| `brand-deep` | `#0F1E4D` | Gradient dan permukaan brand yang lebih dalam |
| `brand-soft` | `#F3F6FC` | Hover atau latar brand berintensitas rendah |
| `accent` | `#F29F05` | CTA dengan prioritas tertinggi dan penanda perhatian |
| `accent-hover` | `#F6AC20` | Hover CTA amber |
| `action` | `#2563EB` | Link, navigasi aktif, pilihan aktif, dan focus ring |
| `action-strong` | `#1D4ED8` | Teks aksi dengan kontras lebih tinggi |
| `action-soft` | `#EFF6FF` | Latar pilihan atau informasi aktif |

### Neutral colors

| Token | Hex | Penggunaan |
| --- | --- | --- |
| `ink` | `#0F172A` | Judul dan teks utama |
| `ink-subtle` | `#334155` | Teks sekunder berkontras tinggi |
| `body` | `#475569` | Isi paragraf dan deskripsi |
| `muted` | `#64748B` | Metadata, label pendukung, placeholder |
| `disabled` | `#94A3B8` | Teks atau kontrol nonaktif |
| `canvas` | `#F8FAFC` | Latar utama layar |
| `surface-subtle` | `#F1F5F9` | Latar grup, input, dan area sekunder |
| `app-background` | `#E8EDF4` | Latar di luar mobile shell |
| `line` | `#E2E8F0` | Border dan divider standar |
| `line-strong` | `#CBD5E1` | Border kontrol dengan penekanan lebih kuat |
| `white` | `#FFFFFF` | Card dan permukaan utama |

### Semantic colors

| Status | Main | Soft background | Strong text | Border |
| --- | --- | --- | --- | --- |
| Success | `#059669` | `#ECFDF5` | `#047857` | `#A7F3D0` |
| Warning | `#D97706` | `#FEF3C7` | `#92400E` | `#FDE68A` |
| Danger | `#DC2626` | `#FEF2F2` | `#B91C1C` | `#FECACA` |
| Information | `#2563EB` | `#EFF6FF` | `#1D4ED8` | `#BFDBFE` |

### Aturan penggunaan warna

- Gunakan **Navy** untuk membangun rasa aman dan profesional.
- Gunakan **Amber** hanya untuk satu aksi paling penting dalam satu area.
- Gunakan **Royal Blue** untuk interaksi aktif, bukan sebagai CTA yang bersaing
  dengan Amber.
- Warna status harus selalu disertai teks atau ikon. Jangan mengandalkan warna
  saja untuk menyampaikan arti.
- Implementasi wajib memakai token semantik seperti `bg-brand`, `text-muted`,
  dan `border-line`, bukan nilai hex langsung.

---

## 2. Typography

### Font family

| Peran | Font | Fallback | Penggunaan |
| --- | --- | --- | --- |
| Display | SF Pro Display | SF Pro Text, Inter, system UI | Judul layar, judul card, total harga |
| Body | Inter | system UI, sans-serif | Isi, label, metadata, dan kontrol |

Gunakan `font-display` untuk heading dan `font-sans` untuk konten umum.

### Type scale

| Style | Size / line-height | Weight | Contoh penggunaan |
| --- | --- | --- | --- |
| Display | 22px / 1.2 | 700 | Wordmark dan hero title |
| Screen title | 18–20px / 1.3 | 700 | Judul halaman |
| Card title | 15–16px / 1.3 | 600–700 | Judul layanan atau pesanan |
| Body | 13–14px / 1.45 | 400–500 | Isi utama dan deskripsi |
| Label | 12px / 1.4 | 500–600 | Tombol, filter, metadata |
| Caption | 10–11px / 1.35 | 500–600 | Badge dan informasi ringkas |

### Aturan typography

- Gunakan sentence case untuk judul dan label.
- Uppercase hanya untuk eyebrow atau section label pendek.
- Maksimal dua tingkat weight dalam satu komponen.
- Harga, waktu, dan angka progres memakai `tabular-nums`.
- Teks body mobile tidak boleh lebih kecil dari 12px.
- Gunakan `text-pretty` pada paragraf pendek agar pemenggalan lebih rapi.

---

## 3. Spacing dan Border Radius

### Spacing scale

Gunakan kelipatan dasar **4px**.

| Token konseptual | Nilai | Penggunaan |
| --- | --- | --- |
| `space-1` | 4px | Jarak ikon dengan label kecil |
| `space-2` | 8px | Jarak elemen dalam badge atau baris |
| `space-3` | 12px | Padding komponen compact |
| `space-4` | 16px | Gutter layar dan padding card standar |
| `space-5` | 20px | Padding hero atau area dengan penekanan |
| `space-6` | 24px | Pemisah antar kelompok konten |
| `space-8` | 32px | Jarak section besar |

### Layout spacing

- Lebar mobile shell: **390px**.
- Tinggi referensi prototype: **844px**.
- Gutter horizontal utama: **16px**.
- Jarak antar-card: **12–16px**.
- Minimum touch target: **40px**, idealnya **44px**.
- Bottom navigation: **68px** ditambah safe area jika diperlukan.

### Border radius

| Token / ukuran | Nilai | Penggunaan |
| --- | --- | --- |
| Small | 6–8px | Badge, chip, dan kontrol compact |
| `rounded-control` | 12px | Button, input, dan segmented control |
| `rounded-card` | 16px | Card utama |
| Large | 24px | Bottom sheet dan panel besar |
| Full | 9999px | Avatar, pill, dan CTA tertentu |

### Elevation

| Token | Penggunaan |
| --- | --- |
| `shadow-card` | Card standar dengan elevasi halus |
| `shadow-dock` | Fixed bottom action atau navigation dock |
| `shadow-shell` | Mobile shell pada desktop preview |

Utamakan border dan perbedaan warna permukaan. Hindari menumpuk beberapa
shadow pada satu elemen.

---

## 4. Komponen UI Utama

### Button

#### Primary brand

- Latar `brand`, teks putih.
- Digunakan untuk aksi utama standar seperti membuka chat atau melanjutkan
  proses.
- Hover menggunakan `brand-hover`.

#### Primary accent

- Latar `accent`, teks `ink`.
- Digunakan untuk aksi yang membutuhkan perhatian atau persetujuan pengguna,
  seperti membuka kamera diagnosis dan menyetujui E-Nota.
- Hanya boleh ada satu CTA accent dominan dalam satu area.

#### Secondary

- Latar putih, border `brand` atau `line-strong`.
- Teks memakai `brand` atau `ink-subtle`.
- Digunakan untuk aksi alternatif yang tidak boleh bersaing dengan primary.

#### Tertiary / text button

- Tanpa permukaan tetap.
- Teks memakai `action`.
- Hover menggunakan `action-soft`.

#### Button behavior

- Tinggi standar: 40–48px.
- Padding horizontal: 12–20px.
- Radius: `rounded-control` atau full pill.
- Gunakan `ds-pressable` untuk transisi 150ms dan pressed scale.
- Gunakan `ds-focus` atau focus ring `action`.
- Icon-only button wajib memiliki `aria-label`.
- State disabled memakai `disabled` dan tidak boleh merespons klik.

### Input

- Tinggi standar: 44–48px.
- Latar `surface-subtle` atau putih.
- Border default `line`; focus memakai `action`.
- Radius `rounded-control`.
- Teks input memakai `ink`; placeholder memakai `muted`.
- Label diletakkan di atas field dengan ukuran 12px dan weight 600.
- Helper text berukuran 11–12px.
- Error state memakai border `danger` dan helper text `danger-strong`.
- Ikon leading atau trailing harus memiliki area klik yang cukup bila
  interaktif.

### Card

- Gunakan `ds-card` sebagai dasar.
- Latar putih, border `line`, radius `rounded-card`, dan `shadow-card`.
- Padding standar 16px; card compact boleh memakai 12px.
- Judul memakai `font-display`, 15–16px, weight 600–700.
- Deskripsi memakai `body`, 12–14px.
- Divider internal memakai `line` atau `surface-subtle`.
- Seluruh card hanya boleh menjadi area klik jika memang mewakili satu aksi.

### Badge dan status

- Tinggi 22–28px.
- Radius 6px untuk badge informatif, full pill untuk status.
- Teks 10–11px dengan weight 500–600.
- Gunakan pasangan semantic color yang sesuai.
- Sertakan ikon bila status membutuhkan pemahaman cepat.

### Bottom navigation

- Empat destinasi utama: Home, Chat, Pesanan, dan Profil.
- Item aktif memakai `action`; item nonaktif memakai `muted`.
- Label selalu tampil bersama ikon.
- Tinggi minimum item 48px.
- Hanya satu item boleh memiliki `aria-current="page"`.

### Header dan status bar

- Header utama memakai `brand` dengan teks putih.
- Tinggi header standar 88–96px termasuk status bar.
- Judul detail diposisikan di tengah dengan back button di kiri.
- Gunakan komponen `StatusBar` agar indikator prototype konsisten.

### Fixed action dock

- Dipakai pada proses diagnosis, tracking, dan approval.
- Latar putih, border atas `line`, dan `shadow-dock`.
- Berisi satu aksi utama atau kombinasi primary + secondary.
- Konten utama wajib memiliki bottom padding agar tidak tertutup dock.

---

## 5. Shared Primitives

Komponen pada `src/design-system.tsx`:

| Komponen | Fungsi |
| --- | --- |
| `AppShell` | Mobile frame 390px, background, warna teks, dan shell elevation |
| `StatusBar` | Status bar prototype dengan appearance terang atau gelap |

Utility class pada `src/index.css`:

| Class | Fungsi |
| --- | --- |
| `ds-card` | Permukaan card standar |
| `ds-focus` | Focus ring aksesibel berwarna action |
| `ds-pressable` | Transisi dan pressed state yang konsisten |

---

## 6. Accessibility dan Interaction

- Rasio kontras teks mengikuti minimum WCAG AA.
- Jangan menyampaikan status hanya dengan warna.
- Semua kontrol keyboard harus memiliki focus state yang terlihat.
- Icon-only action wajib memiliki accessible name.
- Gunakan elemen semantik sesuai fungsinya.
- Transisi standar adalah 150ms `ease-out`.
- Hormati `prefers-reduced-motion`.
- Area sentuh minimum 40×40px, ideal 44×44px.

---

## 7. Struktur Layar

Urutan komposisi layar yang disarankan:

1. `AppShell`
2. `StatusBar` dan screen header
3. Konten scrollable dengan gutter 16px
4. Card yang dikelompokkan berdasarkan kebutuhan pengguna
5. Bottom navigation atau fixed action dock

Bottom navigation dan fixed action dock tidak digunakan bersamaan pada tingkat
hierarki yang sama.
