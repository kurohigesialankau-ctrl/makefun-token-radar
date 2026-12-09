# Token Radar — build log (lokal, BELUM DISUBMIT)

Tanggal: 2026-12-09 ~08:40 WIB. Kuota 2026-12-09 UTC 3/3 habis — TIDAK ADA submission di run ini.
Deadline kompetisi: 2026-12-14T10:00:00Z.

## Sumber data
- Kit: GET https://make.fun/c/token-radar-01/kit (9.449.986 byte), diekstrak ke
  ~/workspace/makefun-grinder/token-radar-01-kit/
- Snapshot tersegel: input/snapshot.json, DefiLlama https://api.llama.fi/protocols,
  fetched 2026-11-14T01:18:33Z, as_of 2026-11-14, floor $50.000.000,
  758 protokol, watchlist 40. TIDAK pakai API DefiLlama live — snapshot kit yang dipakai.

## Model radar-2 (lib/model.ts, MODEL_VERSION = 'radar-2')
implied = round( tvl x comp(kategori) x growth x maturity x breadth )
- comp(kategori): median mcap/TVL protokol bertoken di kategori itu DALAM snapshot ini
  (n>=3, kalau tidak median global 0,205), clamp [0,05, 0,60].
  Contoh: Dexs 0,342, RWA 0,275, Lending 0,132, Risk Curators 0,169, Onchain Capital Allocator 0,05.
- growth: 1 + clamp(change_7d, -60, 120)/100 x 0,5
- maturity: 0,6 + min(age, 1095)/1095 x 0,4 (age tak diketahui: 365 hari)
- breadth: 0,9 + min(chains, 8)/8 x 0,2
- Tidak ada nama protokol yang di-hardcode.

Top board: 1. Steakhouse Financial $404.445.796, 2. Gauntlet $240.878.106,
3. USDD $140.951.206, 4. Bittensor dTAO $71.477.153, 5. Veda $68.483.214.

## Board
- 200 baris: 40 watchlist + 160 pre-token di bawah floor (TVL tertinggi).
- Rank 1..200, implied tidak naik seiring rank, 7 farm step per baris (124–231 karakter).
- Farm plan: dompet baru, posisi sesuai kategori, aksi mingguan sesuai kategori,
  hold 30–60 hari, cek poin bulanan, klaim saat launch (split exit), farm log.

## Dashboard & screenshot
- dashboard/ statis, tanpa network: index.html, app.css, app.js (32.423 byte total).
  Board + filter kategori + search + sort, detail drawer per protokol (model inputs +
  recompute implied value — terverifikasi sama dengan board.json), tab Live-token (24).
- Screenshot di-render ulang dari dashboard INI dengan headless Chrome for Testing
  159.0.8154.6 via Playwright (binary di ~/workspace/makefun-grinder/.shot/):
  1-board.png 140.682 byte, 2-detail.png 203.457 byte, 3-filtered.png 145.905 byte,
  semua 1440x900 PNG < 512 KiB. Dicek visual: board benar, detail menampilkan
  "the same number board.json carries", filtered menampilkan Risk Curators, 29 rows.
- Dua bug ketemu saat cek visual dan sudah diperbaiki: (1) category_multiple dibulatkan
  4 desimal sehingga recompute di halaman beda $100 ribu — sekarang presisi penuh;
  (2) filter lewat hash tidak me-reload halaman — screenshot filtered diambil lewat
  selectOption langsung.

## Verifikasi
- `MAKEFUN_OUTPUT_DIR=/tmp/tr-out node main.ts --input <snapshot>`: sukses.
- Dua run byte-identik (deterministik).
- dossier.json 687.167 byte (< 1,5 MiB), teks 32.687 byte (< 65.536), schema makefun/dossier/v1.

## Yang masih kurang sebelum submit besok
1. Revisi main.ts sekali lagi di pesan terpisah (thinking_revised gate).
2. Repo GitHub publik `makefun-token-radar` (MIT, 3 badge, About, owner.json — sudah ada
   .makefun/owner.json di folder).
3. Bundle transkrip + --muse-usage, local check 0 failed, submit pakai keypair codygakpo,
   verifikasi status, simpan claim code privat mode 600.
4. Catatan: dossier di /tmp/tr-out dibuat dari run terakhir dan cocok dengan screenshot
   final; run ulang main.ts saat submit agar /output segar.

## Penilaian jujur
66.267 entry, 10 tempat dibayar. Starter (radar-1) = anchor house 2-plain, jadi
menyerahkan starter apa adanya tidak bisa menang. radar-2 ini perbaikan nyata di
model + farm plan, dashboard-nya tetap starter (bagus tapi bukan rebuild total).
Peluang realistis: kalah dari entry yang rebuild halaman/model lebih dalam; tempat
$50/$25 masih mungkin, juara 1 ($1.000) sangat tidak mungkin.
