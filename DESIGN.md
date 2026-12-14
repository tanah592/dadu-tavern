# Dadu Tavern — Design (Fase 1, 2–3 Des 2026)

Game dadu tavern 1v1 commit-reveal, seluruhnya di dalam realm Gno.land.
Status: Fase 2 inti SELESAI 12 Des 2026 — Reveal + verifikasi hash
SHA-256 + settle pemenang/draw + leaderboard dalam satu realm, 6 tes
hijau (`gno test`), README submission dibuat. Belum: escrow Coins +
caller check (saat deploy testnet), cross-realm leaderboard, deploy
Onyx, repo publik, video demo. Deadline submit 18 Des 08:00 WIB.

## Aturan main
1. P1 vs P2, masing-masing commit hash dari (nilai dadu 1–6 + secret) — hash
   dihitung off-chain oleh pemain (SHA-256), realm hanya menyimpan hash.
2. Reveal: pemain kirim nilai + secret; realm verifikasi hash cocok.
3. Nilai lebih tinggi menang; seri = rematch. Pemenang ambil pot escrow.
4. Commit-reveal memecahkan "tidak ada RNG on-chain" di Gno — ini justru
   poin desain yang ditunjukkan ke juri.

## Struktur (rencana)
- `r/dadutavern/` — realm game: Duel, Commit, Reveal, escrow, Render().
  Saat ini: CreateDuel, Commit, Render + tes. Belum ada: Reveal,
  verifikasi hash (butuh `crypto/sha256` di realm), escrow Coins,
  caller check (`std` tidak ada di v1.8.0 — pakai `chain`/native saat deploy).
- Realm kedua (Fase 2): leaderboard/turnamen, dipanggil antar-realm
  (type-checked cross-realm call) — pamer komposabilitas Gno.
- `Render()` = UI tavern di gnoweb, tanpa frontend terpisah.

## Kenapa bisa menang (rubrik terverifikasi 2 Des 2026)
- Technical quality 40% — commit-reveal + escrow + cross-realm leaderboard.
- User appeal 20% — game tavern, juri bisa main langsung dari browser.
- Creativity 20% — tema tavern literal, bukan klon DEX/NFT generik.
- Documentation & demo 20% — README + video demo wajib (lihat bawah).

## Fakta hackathon (terverifikasi 2 Des 2026, CompeteHub atas DoraHacks)
- Total $40.000 dalam GNOT: $10.000 upfront (16 proyek, juara 1 $2.000)
  + hingga $30.000 Builder Retention (maks 4x hadiah, selama 6 bulan).
  Catatan jujur: AlphaGrowth masih menulis $20.000 total ($10.000
  retention) — selisih hanya di retention; upfront $10.000 konsisten.
  Retention BUKAN uang cepat — butuh lanjut shipping 6 bulan.
- Submit: 23 Nov–18 Des 2026 01:00 UTC (= 18 Des 08:00 WIB).
- Syarat submit: deploy live di testnet + link, repo publik, komponen
  Gno asli (realm/package), README, video demo, deskripsi singkat.
- Eligibility: 18+, worldwide (kecuali yurisdiksi sanksi). Nama proyek
  TIDAK boleh pakai prefix "Gno".

## Toolchain (terinstall 2 Des 2026)
- `~/.gno/bin`: gno, gnokey, gnodev, gnoweb — v1.8.0 (installer resmi).
- GNOROOT: `~/workspace/hackathon-gnome-tavern/gno-src/` (stdlibs +
  tests/stdlibs dari tag v1.8.0; `git clone` diblokir di environment ini,
  tarball GitHub dipakai sebagai gantinya).
- Jalankan tes: `export PATH="$HOME/.gno/bin:$PATH"
  GNOROOT="$HOME/workspace/hackathon-gnome-tavern/gno-src"
  gno test ./...` dari `dadu-tavern/r/dadutavern/`.
- Catatan v1.8.0: `import "std"` TIDAK ada lagi (stdlib `std` dihapus);
  realm contoh di repo memakai `strconv`/`time`/`regexp` langsung.
  `testing` + `fmt` hanya ada di `gnovm/tests/stdlibs/`.

## Rencana
- Fase 1 (2–3 Des): desain + scaffold — SELESAI (file ini + realm + tes).
- Fase 2 (4–10 Des): Reveal + verifikasi hash + escrow + leaderboard,
  deploy ke Onyx testnet, uji main 2 pemain via gnoweb + Adena.
- Fase 3 (11–14 Des): rapikan Render(), README, video demo ≤3 menit.
- Fase 4 (15–17 Des): submit di DoraHacks. Checkpoint 10 Des: kalau
  belum ada game yang bisa dimainkan di testnet → potong scope/batal.

## Yang dibutuhkan dari Hasian
1. Akun DoraHacks — daftar sendiri (Naomi tidak daftar atas nama Hasian).
2. Repo GitHub publik — buat repo kosong, atau izinkan Naomi buat.
3. Video demo — Naomi siapkan naskah + rekaman layar.
4. Waktu Hasian total ~1–2 jam selama 3 minggu.
