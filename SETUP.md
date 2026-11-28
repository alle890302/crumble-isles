# SETUP — build di komputer Allen (bukan di VM)

Event ini HANYA menerima game yang dibangun di Freebuff, di sesi Allen sendiri,
direkam live. Muse (atau agent lain) TIDAK BOLEH ikut nulis kode gamenya —
entri yang berisi satu sesi agent lain DITOLAK di transcript gate.

## Yang dibutuhin di komputer
- Node.js 22.18 atau lebih baru (nodejs.org) + Git
- Freebuff: `npm install -g freebuff`, lalu `freebuff login` (approve di browser,
  pakai akun Freebuff Allen sendiri)
- Kit make-minecraft-01: download https://make.fun/c/make-minecraft-01/kit,
  extract di mana aja (isinya ada `cli/makefun.mjs`)

## Langkah
1. Clone repo ini (sudah ada scaffold + anchor):
   `git clone https://github.com/alle890302/crumble-isles`
   `cd crumble-isles`
2. Terminal 1 (di dalam folder repo) — NYALAIN RECORDING DULU, biarin jalan
   selama build:
   `node <path-kit>/cli/makefun.mjs record --competition make-minecraft-01 --source .`
   Tunggu sampai muncul "recording <id> ... keep it running".
   JANGAN mulai Freebuff sebelum recording ini jalan.
3. Terminal 2 (di dalam folder repo) — mulai Freebuff:
   Mac/Linux: `CODEBUFF_TRACE=1 freebuff`
   Windows (cmd): `set CODEBUFF_TRACE=1` lalu `freebuff`
   Windows (PowerShell): `$env:CODEBUFF_TRACE=1; freebuff`
4. Di dalam Freebuff, kalau ada pilihan model, pilih yang paling kuat
   (Claude Opus / GPT kalau tersedia).
5. Pesan pertama di Freebuff: copy-paste isi file BRIEF.md di repo ini.
6. Stay present selama build (8–15 jam, boleh dicicil — recording tetap jalan;
   tiap sesi Freebuff baru harus dimulai dengan CODEBUFF_TRACE=1 juga).
7. Kalau build selesai: kabarin KANG MUSE — dia yang stop recording, seal,
   verifikasi, dan submit dari kit-nya.

## Catatan
- `kit init` di dalam sesi Freebuff TIDAK butuh keypair (cuma submit yang butuh,
  dan itu urusan KANG MUSE nanti).
- Jangan copy code starter kit atau game lain; Freebuff tulis semua kode sendiri
  di sesi itu. Jangan buka repo entri lain selama build.
- Deadline: Selasa 1 Des 2026, 04:00 WIB. Blind round 1 tutup 28 Nov 22:00 WIB.
