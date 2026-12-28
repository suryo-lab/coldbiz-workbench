# COLDBIZ PROJECT ROADMAP

> Status dokumen: Accepted — disetujui pemilik proyek pada 2026-12-28.
> Roadmap ini adalah peta kerja tingkat tinggi. Status fase mengikuti pekerjaan yang telah diverifikasi, bukan perkiraan.
> Perubahan fase dan prioritas memerlukan persetujuan pemilik proyek.

## 1. Tujuan Roadmap

Dokumen ini membantu pemilik proyek mengetahui:
- proyek sedang berada di fase mana;
- tujuan dan keluaran setiap fase;
- urutan pekerjaan dan ketergantungannya;
- syarat untuk berpindah ke fase berikutnya.

Gunakan dokumen ini bersama:
- `PROJECT_STATUS.md` untuk status aktual proyek;
- `Task_Backlog.md` untuk daftar tugas, prioritas, deliverable, dan acceptance criteria;
- `DECISION_LOG.md` untuk keputusan yang telah disetujui.

## 2. Ringkasan Fase Proyek

| No. | Fase | Tujuan | Status saat ini |
|---|---|---|---|
| 0 | Project Setup & Governance | Menyiapkan repository, aturan kerja, dan dokumentasi pengelolaan proyek | Completed berdasarkan backlog |
| 1 | Product Discovery | Memahami visi, tujuan bisnis, pelanggan, masalah, nilai produk, dan kelayakan awal | In Progress |
| 2 | Product Requirements & Business Process | Menentukan kebutuhan pengguna, ruang lingkup produk, alur bisnis, dan aturan proses | Not Started |
| 3 | System Architecture & Database Design | Merancang arsitektur aplikasi, integrasi, keamanan, dan struktur data | Not Started |
| 4 | UI/UX Design | Merancang struktur navigasi, user flow, wireframe, dan prototype | Not Started |
| 5 | MVP Development | Membangun fitur MVP berdasarkan requirement dan desain yang disetujui | Not Started |
| 6 | Testing & Quality Assurance | Memeriksa fungsi, integrasi, keamanan dasar, dan kesesuaian terhadap acceptance criteria | Not Started |
| 7 | Pilot, Deployment & Evaluation | Menjalankan uji coba terbatas, deployment, dan evaluasi penggunaan nyata | Not Started |
| 8 | Analytics & Forecasting | Mengembangkan kapabilitas analitik dan forecasting berdasarkan kebutuhan serta data yang memadai | Not Started |
| 9 | Commercial Readiness & Iteration | Menyiapkan operasional SaaS komersial dan siklus peningkatan produk | Not Started |

Catatan: fase 2–9 merupakan rancangan urutan kerja dan belum berarti seluruh ruang lingkup atau teknologinya telah disetujui.

## 3. Rincian Fase dan Tahapan

### Fase 0 — Project Setup & Governance

**Tujuan:** Menyiapkan tempat kerja dan tata kelola proyek.

Aktivitas utama:
- Membuat repository dan workspace lokal.
- Menyiapkan BALTHASAR PROTOCOL.
- Membuat dokumen inti dan struktur Workbench.

Kriteria keluar:
- Repository dan dokumen inti tersedia.
- Struktur dokumentasi dapat digunakan untuk mengelola proyek.

Status: Completed sesuai Task_Backlog.md (PM-001 sampai PM-003).

### Fase 1 — Product Discovery

**Tujuan:** Memastikan produk dibangun untuk masalah pelanggan yang nyata dan memiliki arah bisnis yang jelas.

Urutan aktivitas yang direncanakan:
1. Product Vision & Project Charter — visi, business objectives, dan gambaran target pasar.
2. Problem Statement — masalah pelanggan yang ingin diselesaikan; pisahkan asumsi dari temuan tervalidasi.
3. Target Market Research — segmentasi dan pemilihan target awal berdasarkan riset.
4. User Persona — karakteristik, kebutuhan, tujuan, dan hambatan calon pengguna.
5. User Journey — perjalanan pengguna dan titik masalah.
6. Competitor Analysis — alternatif solusi dan pesaing.
7. Value Proposition — nilai pembeda dan manfaat utama.
8. Business Model — cara produk memberikan dan memperoleh nilai.
9. Product Scope — batasan ruang lingkup awal dan kandidat MVP.
10. Validation Plan — rencana wawancara, pengujian asumsi, dan indikator validasi.

Catatan status:
- DISC-001 berstatus In Progress di Task_Backlog.md.
- Visi produk telah disetujui dan dicatat sebagai DEC-005.
- Business objectives, target awal yang diprioritaskan, dan persetujuan Product Charter masih perlu diselesaikan.
- DISC-002 dan DISC-003 tercatat Not Started di Task_Backlog.md.
- Aktivitas nomor 4–10 adalah rincian rencana awal; belum seluruhnya terdaftar sebagai task resmi di backlog.

Kriteria keluar:
- Dokumen discovery yang disepakati telah disusun dan ditinjau.
- Masalah serta asumsi penting telah dibedakan dari hasil validasi.
- Target pelanggan awal, value proposition, dan kandidat ruang lingkup awal memiliki dasar yang cukup.
- Pemilik proyek menyetujui hasil fase sebelum masuk ke requirements.

### Fase 2 — Product Requirements & Business Process

**Tujuan:** Menerjemahkan hasil discovery menjadi kebutuhan dan proses yang dapat dirancang serta dibangun.

Aktivitas utama:
- Menentukan aktor dan kebutuhan pengguna.
- Menyusun functional requirements dan non-functional requirements.
- Menyusun use case dan business rules.
- Memetakan business flow dan proses lintas modul.
- Menentukan prioritas requirement dan acceptance criteria.
- Meninjau serta menyetujui baseline requirement.

Kriteria keluar:
- Requirement memiliki sumber/rasional yang jelas.
- Alur proses dan aturan bisnis ditinjau.
- Scope dan acceptance criteria disetujui pemilik proyek.

### Fase 3 — System Architecture & Database Design

**Tujuan:** Menentukan rancangan teknis yang memenuhi requirement yang disetujui.

Aktivitas utama:
- Mengevaluasi dan menetapkan technology stack.
- Merancang arsitektur aplikasi dan batas modul.
- Merancang model data, ERD, dan data dictionary.
- Menentukan autentikasi, otorisasi, audit trail, backup, dan keamanan dasar.
- Meninjau risiko teknis dan keputusan arsitektur.

Kriteria keluar:
- Rancangan arsitektur dan database ditinjau.
- Keputusan teknologi dicatat di DECISION_LOG.md setelah disetujui.
- Ketergantungan teknis utama diketahui.

### Fase 4 — UI/UX Design

**Tujuan:** Memastikan struktur dan interaksi aplikasi mudah dipahami pengguna sasaran.

Aktivitas utama:
- Menyusun information architecture dan struktur menu.
- Membuat user flow.
- Membuat wireframe untuk alur prioritas.
- Membuat prototype dan melakukan review.
- Memperbaiki desain berdasarkan masukan pengguna/pemilik proyek.

Kriteria keluar:
- Alur utama dan desain prioritas ditinjau serta disetujui sebelum implementasi terkait.

### Fase 5 — MVP Development

**Tujuan:** Membangun ruang lingkup MVP yang telah disetujui.

Aktivitas utama:
- Menyiapkan development environment dan struktur kode.
- Mengimplementasikan modul berdasarkan prioritas dan dependensi.
- Mengintegrasikan backend, frontend, dan database.
- Menulis dokumentasi teknis dan mencatat perubahan.

Kriteria keluar:
- Fitur MVP memenuhi acceptance criteria.
- Perubahan terhadap scope dan keputusan dicatat.
- Build siap memasuki pengujian.

Catatan: urutan dan modul MVP belum ditetapkan; harus berasal dari hasil discovery dan requirements.

### Fase 6 — Testing & Quality Assurance

**Tujuan:** Memastikan aplikasi bekerja sesuai kebutuhan dan risiko penting teridentifikasi.

Aktivitas utama:
- Menyusun test plan dan test cases.
- Melakukan functional, integration, dan user acceptance testing.
- Memeriksa hak akses, validasi, konsistensi data, dan penanganan error.
- Mencatat serta memperbaiki defect.
- Melakukan regression testing.

Kriteria keluar:
- Temuan kritis diselesaikan atau memiliki keputusan penanganan.
- Hasil pengujian dan persetujuan rilis terdokumentasi.

### Fase 7 — Pilot, Deployment & Evaluation

**Tujuan:** Menguji aplikasi dalam penggunaan terbatas dan mengevaluasi kesiapan operasional.

Aktivitas utama:
- Menentukan peserta dan skenario pilot.
- Menyiapkan deployment, konfigurasi, backup, dan monitoring.
- Memberikan panduan penggunaan.
- Mengumpulkan feedback dan mengukur hasil pilot.
- Menentukan perbaikan sebelum perluasan penggunaan.

Kriteria keluar:
- Hasil pilot dievaluasi.
- Risiko operasional dan daftar perbaikan ditinjau.
- Pemilik proyek memutuskan apakah produk siap diperluas.

### Fase 8 — Analytics & Forecasting

**Tujuan:** Mengembangkan analitik dan forecasting sesuai kebutuhan bisnis serta kualitas data yang tersedia.

Aktivitas utama:
- Menentukan pertanyaan bisnis dan metrik analitik.
- Memeriksa ketersediaan, kualitas, dan kecukupan data.
- Menentukan pendekatan analitik/forecasting.
- Menguji hasil, akurasi, batasan, dan manfaatnya.
- Mengintegrasikan hasil yang telah tervalidasi.

Kriteria keluar:
- Use case memiliki dasar kebutuhan dan data yang cukup.
- Hasil diuji dan keterbatasannya didokumentasikan.

### Fase 9 — Commercial Readiness & Iteration

**Tujuan:** Menyiapkan produk dan operasi untuk penggunaan komersial secara berkelanjutan.

Aktivitas utama:
- Meninjau model harga dan biaya operasional.
- Menyiapkan onboarding, dukungan pengguna, dan dokumentasi.
- Meninjau keamanan, privasi, backup, monitoring, dan reliability.
- Menyiapkan proses feedback, pemeliharaan, dan pengembangan berkelanjutan.

Kriteria keluar:
- Kesiapan operasional dan komersial ditinjau.
- Risiko dan tanggung jawab operasional jelas.
- Pemilik proyek menyetujui rencana peluncuran.

## 4. Posisi Proyek Saat Ini

**Current Phase:** Fase 1 — Product Discovery  
**Current Task:** DISC-001 — Product Vision and Project Charter  
**Status task:** In Progress

Fokus yang masih perlu diselesaikan dalam DISC-001:
1. Menentukan business objectives.
2. Mendeskripsikan dan memperjelas target pasar awal.
3. Menyusun Product Charter.
4. Meminta review dan persetujuan pemilik proyek.

Visi produk sudah Accepted melalui DEC-005. Hal tersebut tidak otomatis berarti seluruh isi Product Charter atau business objectives telah disetujui.

## 5. Aturan Perpindahan Fase

1. Fase tidak berpindah hanya karena aktivitas diskusi telah selesai.
2. Setiap fase harus memiliki deliverable dan kriteria keluar yang ditinjau.
3. Status aktual hanya berubah setelah pekerjaan dan hasilnya diverifikasi.
4. Pemilik proyek memiliki keputusan akhir untuk menerima hasil dan menyetujui perpindahan fase.
5. Jika ada temuan atau perubahan scope, backlog dan dokumen terkait harus diperbarui.
6. Ide dan proposal tidak boleh dicatat sebagai keputusan Accepted tanpa persetujuan eksplisit.

## 6. Cara Membaca Roadmap

- Buka bagian **Ringkasan Fase** untuk melihat posisi keseluruhan.
- Buka **Rincian Fase** untuk mengetahui tujuan, aktivitas, dan kriteria selesai.
- Buka `PROJECT_STATUS.md` untuk status aktual terbaru.
- Buka `Task_Backlog.md` untuk detail pekerjaan yang sedang dikerjakan.
- Buka `DECISION_LOG.md` untuk memeriksa keputusan yang sudah disetujui.

Roadmap ini telah disetujui pemilik proyek pada 2026-12-28 dan menjadi baseline perencanaan tingkat tinggi. Rincian task, prioritas, scope, dan keputusan teknis tetap dikelola melalui backlog serta decision log. Perubahan material terhadap roadmap memerlukan persetujuan pemilik proyek.
