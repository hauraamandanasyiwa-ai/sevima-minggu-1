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
