# Laporan Pembuatan Sistem — Minggu 1

## Analisis Domain & Class Diagram UML (Eksplorasi & Prompt Engineering)

> **Proyek:** SEVIMA-Mini (Sistem Informasi Akademik) — Desain Arsitektur Sistem Akademis — Minggu 1  
> **Mata Kuliah:** Pemrograman Berorientasi Objek (OOP) — AI-First Development  
> **Repository Minggu 1:** https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1  
> **Arsip Branch Utama:** https://github.com/hauraamandanasyiwa-ai/sevima-mini-uml/tree/minggu-1  
> **Versi PDF (Download Langsung):** [Laporan-Pembuatan-SEVIMA-Minggu-1.pdf](https://raw.githubusercontent.com/hauraamandanasyiwa-ai/sevima-minggu-1/main/docs/Laporan-Pembuatan-SEVIMA-Minggu-1.pdf)

---

## 1. Ringkasan & Tujuan Pembuatan

Tahap awal perancangan sistem informasi akademik SEVIMA-Mini dengan pendekatan AI-First Development. Fokus utama meliputi pemetaan domain 6 modul akademik (PMB, KRS, Jadwal, Nilai, SPP, Presensi QR), iterasi prompt engineering, validasi kritis hasil AI, refactoring prinsip SOLID, serta penyusunan Architecture Decision Record (ADR).

## 2. Komponen & Fitur Utama yang Dibangun

- Analisis Domain (kata benda & kata kerja) untuk 6 modul inti akademik: PMB, KRS, Jadwal & Ruang, Nilai & Transkrip, Keuangan SPP, dan Presensi QR.
- Class Diagram UML berbasis Mermaid dengan hierarki User <<abstract>> dan 4 turunan valid (Mahasiswa, Dosen, Admin, CalonMahasiswa).
- Penerapan 5 Pilar OOP (Encapsulation atribut sensitif, Polymorphism tampilkanDashboard, Composition & Aggregation yang tepat, bebas circular dependency).
- Penerapan pola desain Strategy (IValidationRule untuk KRS) dan Factory (MahasiswaFactory untuk PMB).
- Dokumentasi AI Usage Log (6 iterasi prompt beranatomi 5 unsur + refleksi OPAR) dan ADR-001 s.d. ADR-004 dalam format PDF.

## 3. Struktur File & Artefak Utama

| File / Modul | Deskripsi & Peran |
| :--- | :--- |
| [`diagrams/class-diagram.mmd`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/diagrams/class-diagram.mmd) | Class Diagram final Minggu 1 (Mermaid, SOLID & Design Patterns) |
| [`docs/domain-analysis.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/docs/domain-analysis.md) | Analisis domain kata benda, kata kerja, dan pemodelan relasi |
| [`docs/ADR-architecture-decisions.pdf`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/docs/ADR-architecture-decisions.pdf) | Architecture Decision Record (ADR-001 s.d. ADR-004) |
| [`prompts/ai-usage-log.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/prompts/ai-usage-log.md) | 6 iterasi prompt terbaik, perbandingan AI vs revisi manual, OPAR |
| [`README.md`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/README.md) | Ringkasan arsitektur, checklist deliverable, dan preview diagram |

## 4. Pengujian, Validasi & Cara Menjalankan

Seluruh diagram Mermaid divalidasi bebas circular dependency, mematuhi relasi Composition vs Aggregation, serta seluruh langkah tercatat dalam commit incremental berpenanda [AI-assisted].

```bash
Buka diagrams/class-diagram.mmd pada GitHub atau Mermaid Live Editor untuk melihat visualisasi Class Diagram.
```

## 5. Riwayat Commit GitHub (Minggu 1)

| Commit | Tanggal | Pesan Commit |
| :--- | :--- | :--- |
| [`0264b7a`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/0264b7a) | 2026-11-19 | docs(adr): tambahkan Architecture Decision Record (PDF) dan perbarui README final |
| [`5a5cd26`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/5a5cd26) | 2026-11-19 | docs(prompts): lengkapi AI Usage Log dengan 6 iterasi prompt dan refleksi OPAR |
| [`688ba10`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/688ba10) | 2026-11-19 | refactor(diagram): terapkan SOLID, encapsulation, dan pola Strategy/Factory pada class diagram [AI-assisted] |
| [`d3d239d`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/d3d239d) | 2026-11-19 | feat(diagram): buat draft awal class diagram UML dari prompt AI v1 [AI-assisted] |
| [`9e7a9c1`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/9e7a9c1) | 2026-11-19 | docs: tambahkan analisis domain sistem akademik (kata benda & kata kerja) |
| [`5ff274f`](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/commit/5ff274f) | 2026-11-19 | docs: inisialisasi struktur repositori dan README SEVIMA-Mini |

## 6. Lampiran Cuplikan Kode Utama (Minggu 1)

### `diagrams/class-diagram.mmd` ([Lihat kode lengkap di GitHub (235 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/diagrams/class-diagram.mmd))

````mermaid
%% SEVIMA-Mini Class Diagram (Final - Validated & SOLID Refactored)
%% Memenuhi: Hierarki User (abstract), 5 Class Inti, Visibility Modifier,
%% Inheritance, Composition, Aggregation, Association, Dependency,
%% SOLID (SRP, OCP, DIP), Strategy Pattern, dan Factory Pattern.
classDiagram
    %% ==========================================
    %% 1. HIERARKI USER (Abstraction & Inheritance)
    %% ==========================================
    class User {
        <<abstract>>
        #int id
        #String nama
        #String email
        #String username
        -String password
        +login(String username, String password) bool
        +logout() void
        +getNama() String
        +tampilkanDashboard()* void
    }

    class Mahasiswa {
        -String nim
        -int semester
        -float ipk
        -String statusAktif
        -int calonMahasiswaId
        +getNIM() String
        +getIPK() float
        +updateIPK(float ipkBaru) void
        +isiKRS(Course course) Enrollment
        +lihatTranskrip() String
        +scanQRPresensi(String kodeQR) Attendance
        +tampilkanDashboard() void
    }

    class Dosen {
        -String nidn
        -String bidangKeahlian
        +getNIDN() String
        +inputNilai(Enrollment enrollment, float angka) Grade
        +approveKRS(Enrollment enrollment) void
        +tolakKRS(Enrollment enrollment, String alasan) void
        +buatQRPresensi(Schedule schedule) String
        +tampilkanDashboard() void
    }

    class Admin {
        -String nip
        -String departemen
        +verifikasiBerkasPMB(CalonMahasiswa calon) bool
        +generateNIM(CalonMahasiswa calon) String
        +kelolaMataKuliah(Course course) void
        +kelolaJadwal(Schedule schedule) void
        +tampilkanDashboard() void
    }

    class CalonMahasiswa {
        -String noDaftar
        -String statusSeleksi
# ... (dipotong untuk ringkasan laporan; total 235 baris — lihat lengkap di GitHub)
````
### `docs/domain-analysis.md` ([Lihat kode lengkap di GitHub (65 baris)](https://github.com/hauraamandanasyiwa-ai/sevima-minggu-1/blob/main/docs/domain-analysis.md))

````markdown
# Analisis Domain Sistem Akademis — SEVIMA-Mini

Dokumen ini merupakan hasil **Step 1: Pahami Domain** untuk perancangan arsitektur sistem informasi akademik **SEVIMA-Mini** sebelum proses *prompt engineering* Class Diagram dilakukan.

---

## 1. Gambaran Modul SEVIMA-Mini

Sistem akademik SEVIMA-Mini terdiri atas **6 modul utama**:

1. **PMB (Penerimaan Mahasiswa Baru)**: Calon mahasiswa mendaftar, mengunggah berkas persyaratan, diverifikasi oleh Admin, dan bila lulus seleksi akan dibuatkan objek `Mahasiswa` baru beserta NIM otomatis.
2. **KRS (Kartu Rencana Studi)**: Mahasiswa memilih mata kuliah untuk semester aktif dengan validasi aturan bisnis (maksimal 24 SKS, lulus prasyarat mata kuliah, tidak ada jadwal bentrok, tidak ada pendaftaran ganda / *double enrollment*), lalu menunggu persetujuan Dosen Pembimbing Akademik (PA).
3. **Jadwal & Ruangan**: Pengelolaan hari, jam mulai, jam selesai, ruangan kelas, dan dosen pengampu; digunakan untuk deteksi bentrok jadwal dan sesi presensi.
4. **Nilai & Transkrip**: Dosen menginput nilai angka pada setiap pengambilan mata kuliah (`Enrollment`), sistem mengonversi nilai huruf dan bobot, lalu menghitung IPS, IPK, serta menghasilkan transkrip PDF.
5. **Keuangan / Pembayaran SPP**: Pencatatan tagihan SPP per semester, jumlah tagihan, tanggal pembayaran, dan status (`Lunas` atau `Menunggak`).
6. **Presensi QR Code**: Dosen membuat kode QR untuk sesi jadwal perkuliahan hari itu, mahasiswa melakukan scan QR, sistem memvalidasi jadwal aktif, mencatat kehadiran (`Attendance`), dan mengirim notifikasi ke dosen.

---

## 2. Analisis Kata Benda & Kata Kerja

Sesuai panduan perancangan OOP, kebutuhan sistem dipecah menjadi **kata benda** (kandidat *class* atau *atribut*) dan **kata kerja** (kandidat *method*).

| Modul | Kalimat Requirement | Kata Benda (Kandidat Class / Atribut) | Kata Kerja (Kandidat Method) |
| :--- | :--- | :--- | :--- |
| **PMB** | Calon mahasiswa mendaftar melalui PMB, mengunggah berkas, lalu Admin memverifikasi berkas dan sistem menerbitkan NIM serta akun Mahasiswa baru. | `CalonMahasiswa`, `Admin`, `Mahasiswa`, berkas, noDaftar, statusSeleksi, NIM | `daftarPMB()`, `unggahBerkas()`, `verifikasiBerkasPMB()`, `generateNIM()`, `buatDariCalon()` |
| **KRS** | Mahasiswa mengisi KRS maksimal 24 SKS, harus lulus mata kuliah prasyarat, bebas bentrok jadwal, tidak double enrollment, dan disetujui Dosen PA. | `Mahasiswa`, `Course`, `Enrollment`, `KRSValidator`, `IValidationRule`, `Dosen`, kode, SKS, prasyarat, semester, status | `isiKRS()`, `validasiKRS()`, `validate()`, `ajukan()`, `approveKRS()`, `tolakKRS()` |
| **Jadwal & Ruang** | Setiap mata kuliah memiliki jadwal (hari, jam mulai, jam selesai, ruangan) yang diampu oleh seorang Dosen dalam naungan Program Studi. | `Course`, `Schedule`, `Dosen`, `ProgramStudi`, hari, jamMulai, jamSelesai, ruangan | `kelolaJadwal()`, `isBentrokDengan()`, `getInfoJadwal()` |
| **Nilai & Transkrip** | Dosen menginput nilai pada enrollment mahasiswa; sistem menghitung IPS, IPK, dan mencetak transkrip PDF. | `Dosen`, `Enrollment`, `Grade`, `TranscriptService`, nilaiAngka, nilaiHuruf, bobot, IPK | `inputNilai()`, `konversiHuruf()`, `hitungIPS()`, `hitungIPK()`, `generateTranskripPDF()`, `lihatTranskrip()` |
| **SPP / Keuangan** | Mahasiswa memiliki tagihan pembayaran SPP per semester dengan status lunas atau menunggak. | `Mahasiswa`, `Payment`, semester, jumlah, tanggalBayar, status | `bayar()`, `isLunas()` |
| **Presensi QR** | Dosen membuat QR presensi sesuai jadwal, mahasiswa melakukan scan QR, sistem memvalidasi jadwal, mencatat kehadiran, dan mengirim notifikasi ke dosen. | `Dosen`, `Mahasiswa`, `Schedule`, `Attendance`, `NotificationService`, kodeQR, waktuScan, statusHadir | `buatQRPresensi()`, `scanQRPresensi()`, `catatKehadiran()`, `kirimNotifikasi()` |

### Penyaringan Kandidat Class vs Atribut
Tidak semua kata benda layak menjadi *class*. Kriteria penentuan: **apakah entitas memiliki data dan perilaku sendiri?**
- **Layak jadi Atribut**: `nim`, `nidn`, `sks`, `ipk`, `noDaftar`, `statusSeleksi`, `ruangan`, `nilaiHuruf`, `kodeQR`.
# ... (dipotong untuk ringkasan laporan; total 65 baris — lihat lengkap di GitHub)
````
