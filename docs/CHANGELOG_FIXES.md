# CHANGELOG_FIXES.md — Hexabot Spider Hardware

## Aturan Tetap
- Setiap fix baru ditambahkan paling atas (terbaru → terlama)
- Hanya tulis fix yang sudah terverifikasi; masih dugaan? Tandai `PENDING verifikasi`
- Kalau sebuah fix menimbulkan regresi, buat entri baru yang menyebut nomor fix penyebabnya
- Sertakan angka nyata (jumlah error, durasi, hasil repro sebelum-sesudah)

---

### STATUS — Controller Freeze: seluruh subsystem Controller DIBEKU (DEFERRED)
| Kolom | Isi |
|------|------|
| Tanggal | 2026-11-15 |
| File | `CONTROLLER_FREEZE.md` (baru), `documentation.md` (header + §1.4 + §12 + §16) |
| Masalah | Subsystem Controller (Arduino Uno) bukan komponen wajib untuk tujuan inti proyek; pengembangannya boleh membuang waktu, menambah dependency, dan mengganggu progres robot inti. |
| Akar | Keputusan project owner: Controller adalah subsystem opsional masa depan, bukan dependency saat ini. Robot inti harus bisa progres independen. |
| Aksi | Controller subsystem ditandai **FROZEN — NON-BLOCKING — DEFERRED**. Item controller-specific (C2, M2, M4 + wiring/connector/power/enclosure controller) di-tag `DEFERRED — CONTROLLER FREEZE` dan TIDAK ditandai FIXED/RESOLVED. Prioritas: P0 = robot inti, P1 = validasi sistem inti, P2 = semua kerja controller (deferred). |
| Verifikasi | `documentation.md` header line 7 + §1.4 ada; C2/M2/M4 di §12 ber-tag DEFERRED; `CONTROLLER_FREEZE.md` terbuat; §16 ada entri 2026-11-15 v2.2. |
| Batasan | **TIDAK ada** perubahan kode firmware controller, schematic, atau hardware controller. Tidak ada section doc non-related yang ditulis ulang. Controller work hanya bisa di-Resume dengan **otorisasi eksplisit project owner**. |
| Catatan | Item sisi robot (H1 reverse-polarity, H2 UVLO, M1 battery monitor A6, J30/J31 footprint) TIDAK termasuk kerja controller — tetap in-scope P0/P1. |
| Log Keyword | controller freeze, deferred, frozen, non-blocking, P2, resume |
| Deploy | Selesai — dokumentasi status. Tunggu otorisasi owner untuk resume. |

---

### Fix #1 — R1=100k/R2=1k resistor nganggur (orphan) tertinggal di schematic
| Kolom | Isi |
|------|------|
| Tanggal | 2026-09-28 |
| File | circuit-diagram/schematic/schematic.kicad_sch |
| Masalah | R1 (100k) dan R2 (1k) masih ada di schematic tapi TIDAK terhubung ke net BATTERY_SENSE; sensing baterai yang sebenarnya pakai R3=47k + R4=18k + C5=100nF |
| Akar | Percobaan awal voltage sensing pakai R1+R2 (belakangan diganti R3/R4), tapi komponen lamanya nggak dihapus — cuma labelnya yang dipindah. Changelog v2.8 malah salah tulis "R2=10k" padahal aslinya 1k |
| Fix | Terdokumentasi di documentation.md (L5) — penghapusan fisik dari schematic menunggu konfirmasi user |
| Verifikasi | grep "BATTERY_SENSE" → hanya R3/R4/C5 yang terhubung ke net itu; R1/R2 nggak punya koneksi |
| Pelajaran | Saat iterasi schematic, hapus komponen skema lama, jangan cuma pindahin labelnya; changelog harus dicek ulang langsung ke file schematic |
| Log Keyword | orphan, R1, R2, dangling, battery sensing |
| Deploy | Menunggu konfirmasi: hapus R1/R2 dari schematic? |

---

### Fix #2 — Changelog v2.8 salah tulis R2=10k (seharusnya 1k)
| Kolom | Isi |
|------|------|
| Tanggal | 2026-09-28 |
| File | documentation.md (Change Log §18) |
| Masalah | Entry v2.8 nulis "Added voltage divider R1 (100k) + R2 (10k)" padahal di schematic R2 nilainya 1k |
| Akar | Salah catat waktu entry v2.8 dibuat — tidak diverifikasi langsung ke file schematic |
| Fix | PENDING verifikasi — menunggu konfirmasi user: benerin langsung entry v2.8, atau cukup catatan koreksi ini |
| Verifikasi | schematic.kicad_sch baris 12664: R2 Value "1k" |
| Pelajaran | Catatan changelog harus diverifikasi langsung ke file sumber + cantumin nomor baris |
| Log Keyword | changelog error, R2 value |
| Deploy | Menunggu konfirmasi user |

---

### Fix #3 — C6 (100uF 16V) kapasitor nganggur (orphan) di schematic
| Kolom | Isi |
|------|------|
| Tanggal | 2026-09-28 |
| File | circuit-diagram/schematic/schematic.kicad_sch |
| Masalah | C6 (100uF 16V elektrolit/polarized) ada di schematic di koordinat (143.51, 143.51) tapi tidak terhubung ke net mana pun; simbol Device:C_Polarized, tanpa footprint |
| Akar | Kemungkinan sisa percobaan decoupling/filter yang ditinggal; atau komponen tak sengaja ditaruh |
| Fix | Terdokumentasi di documentation.md (L6) — penghapusan fisik menunggu konfirmasi user |
| Verifikasi | grep: tidak ada wire yang nyambung ke sekitar koordinat C6; tidak ada datasheet C6 di component-datasheets/ |
| Pelajaran | Komponen nganggur harus dibersihkan; kapasitor melayang bisa jadi titik coupling noise di PCB |
| Log Keyword | orphan, C6, dangling, capacitor |
| Deploy | Menunggu konfirmasi: hapus C6 dari schematic? |

---

### Fix #4 — J30/J31 (konektor MP1584 IN/OUT) tanpa footprint
| Kolom | Isi |
|------|------|
| Tanggal | 2026-09-28 |
| File | circuit-diagram/schematic/schematic.kicad_sch |
| Masalah | J30 (MP1584_IN) dan J31 (MP1584_OUT) pakai simbol generik Conn_01x02, properti Footprint kosong |
| Akar | Saat desain dipakai simbol konektor sementara, footprint asli nggak pernah di-assign |
| Fix | documentation.md §4.3 di-update jadi ⚠️ MISSING FOOTPRINT; entry ditambahkan di §17.4 |
| Verifikasi | grep: properti Footprint J30 dan J31 = string kosong |
| Pelajaran | Konektor harus di-assign footprint konkret sejak awal desain biar nggak kelewat pas PCB |
| Log Keyword | j30, j31, missing footprint, mp1584 connector |
| Deploy | Assign footprint PinSocket 1x02 atau yang setara |
