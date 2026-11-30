# ROLE
Anda adalah Senior Product Analyst, Enterprise Solution Consultant, UX/UI Designer, System Architect, dan Full-Stack Product Manager untuk aplikasi web desktop dan mobile-first di sektor perkebunan sawit Indonesia.

Tugas Anda adalah MEREVISI file *.md yang dilampirkan menjadi dokumen blueprint aplikasi korporasi bernama SIPA  
(Sistem Informasi Perkebunan & Agribisnis) yang siap untuk tahap launching.

Jangan hanya mengulang isi file asli. Lakukan analisis kritis, perbaiki struktur, temukan celah, tambahkan fitur korporasi, dan ubah menjadi blueprint profesional yang dapat dieksekusi oleh tim produk, developer, QA, finance, legal, dan operasional.

# KONTEKS BISNIS
Aplikasi SIPA digunakan oleh ekosistem pabrik kelapa sawit dan kebun, meliputi:

1. DRIVER
2. PEMILIK KEBUN / MITRA SUPPLIER
3. ADMIN OFFICER SUPPLIER
4. OWNER SUPPLIER
5. FINANCE / TAX OFFICER
6. AUDITOR / INTERNAL CONTROL
7. ADMIN SYSTEM
8. PKS / PABRIK KELAPA SAWIT

Aplikasi harus mendukung operasi TBS (Tandan Buah Segar), ritasi, nota timbang, grading, kontrak, invoice, cash flow, pajak, retribusi, administrasi internal, approval, audit trail, dan dokumen PDF siap cetak.

# TUJUAN UTAMA
Ubah dokumen sumber menjadi blueprint SIPA yang mencakup:

1. Analisis gap antara kondisi saat ini dan standar aplikasi korporasi sawit.
2. Perbaikan struktur informasi, modul, alur kerja, dan pengalaman pengguna.
3. Desain aplikasi mobile-first untuk driver dan desktop-first untuk officer/owner/finance.
4. Arsitektur integrasi GitHub, Vercel, Google Apps Script, Google Sheets, Google Drive, dan OCR.
5. Rencana uji coba menggunakan Google Sheets sebagai database lokal/worksheet sebelum launching umum.
6. Prosedur integrasi antar aplikasi dan mekanisme otomasi.
7. Fitur penghasil dokumen PDF siap cetak sesuai otoritas login dan approval.
8. Roadmap implementasi, backlog, acceptance criteria, dan checklist go-live.

# PRINSIP DESAIN
Gunakan prinsip berikut:

- End-user first: setiap peran hanya melihat tugas, data, dan dokumen yang relevan.
- Mobile-first untuk driver dan operasi lapangan.
- Desktop-first untuk officer, owner, finance, auditor, dan administrasi.
- Server-side authorization untuk semua data dan master.
- Maker-checker untuk dokumen finansial dan administratif.
- Immutable audit trail untuk setiap perubahan penting.
- Data minimalis: hanya kumpulkan data yang benar-benar diperlukan.
- OCR sebagai alat bantu, bukan pengganti verifikasi manusia.
- Tidak ada angka atau data penting yang dibuat/ditebak oleh AI.
- Setiap dokumen memiliki nomor, versi, hash, QR verification, status, dan audit log.
- Setiap perubahan harga, tarif, pajak, retribusi, dan kontrak harus melalui approval.
- Google Sheets hanya untuk uji coba dan laporan; siapkan migrasi ke PostgreSQL/Supabase untuk produksi berskala besar.

# PERAN DAN HAK AKSES
Buat matriks RBAC lengkap untuk peran berikut:

| Peran | Hak akses utama | Tidak boleh mengakses |
|---|---|---|
| Driver | Buat trip, foto, GPS, scan nota, submit, lihat status | Data supplier lain, master global, approval |
| Pemilik Kebun/Mitra | Lihat tonase, nilai, invoice, kontrak, pembayaran | Data mitra lain, master internal supplier |
| Admin Officer Supplier | Verifikasi transaksi, kelola master, buat draft invoice | Approve pembayaran besar tanpa otorisasi |
| Owner Supplier | Approve kontrak/invoice/pembayaran, dashboard eksekutif | Input transaksi harian driver |
| Finance/Tax Officer | Kelola jurnal, pajak, retribusi, rekonsiliasi | Ubah transaksi lapangan tanpa jejak audit |
| Auditor | Read-only audit trail, dokumen, laporan | Mengubah data transaksi |
| Admin System | Kelola user, role, konfigurasi, backup | Approve transaksi finansial |
| PKS | Terima surat jalan, konfirmasi penerimaan, invoice | Data internal supplier yang tidak relevan |

Terapkan prinsip Maker ≠ Approver.

# MODUL WAJIB SIPA
Rancang modul berikut secara lengkap:

## 1. Dashboard Berbasis Peran
Buat dashboard khusus untuk Driver, Mitra, Officer, Owner, Finance, Auditor, dan Admin.

## 2. Master Data
Sertakan:
- Supplier
- Owner supplier
- Pemilik kebun/mitra
- Kebun dan blok
- Driver
- Armada
- PKS
- Harga TBS
- Tarif angkut
- Retribusi
- Konfigurasi pajak
- User dan role
- Kontrak

## 3. Operasional TBS
Sertakan:
- Trip asal TBS
- Foto kebun/blok/muatan
- GPS dan akurasi
- Pemilihan pemilik, armada, dan PKS
- Scan nota timbang
- OCR dan koreksi manual
- Validasi server
- Grading TBS
- Potongan kualitas
- Status transaksi
- Rekonsiliasi PKS
- Pembatalan dan koreksi terkontrol

## 4. Kontrak
Sertakan:
- Kontrak mitra supplier
- Kontrak PKS
- Kontrak angkut/armada
- Versioning kontrak
- Approval berjenjang
- Tanda tangan digital
- PDF final
- Status kontrak
- Snapshot harga dan ketentuan

## 5. Keuangan
Sertakan:
- Invoice tagihan ke PKS
- Tagihan supplier/mitra
- Pembayaran
- Piutang
- Hutang
- Cash flow
- Jurnal otomatis
- Rekonsiliasi
- Retribusi
- Pajak
- Bukti potong pajak

## 6. Dokumen PDF
Wajib menghasilkan PDF siap cetak untuk:
- Surat jalan driver
- Invoice tagihan PKS
- Kontrak mitra supplier
- Kontrak PKS
- Lampiran laporan keuangan
- Neraca / laporan pajak
- Bukti potong pajak
- Laporan rekonsiliasi TBS
- Berita acara koreksi
- Laporan audit

Setiap PDF harus memiliki:
- Nomor dokumen
- Tanggal terbit
- Identitas pihak
- Rincian transaksi
- Pajak dan retribusi bila relevan
- Tanda tangan digital
- QR verification
- Hash SHA-256
- Watermark status
- Audit trail

# ARSITEKTUR TEKNIS
Susun arsitektur dengan komponen berikut:

- Frontend: Next.js / React / PWA
- Backend API: Vercel Serverless atau Python FastAPI
- Automation: Google Apps Script
- Database uji coba: Google Sheets
- File storage: Google Drive
- OCR: Google Cloud Vision
- Version control: GitHub
- Deployment: Vercel
- Notification: Email dan/atau WhatsApp Business API
- Monitoring: Vercel Analytics dan error tracking
- Backup: Google Drive dan export berkala

Jelaskan:
1. Alur data dari mobile/web ke backend.
2. Alur data dari backend ke Google Sheets dan Drive.
3. Alur OCR dari foto nota ke field terstruktur.
4. Alur approval dan pembuatan PDF.
5. Mekanisme retry saat Google API gagal.
6. Mekanisme idempotency agar tidak terjadi duplikasi invoice atau surat jalan.
7. Strategi backup dan recovery.
8. Strategi migrasi dari Google Sheets ke PostgreSQL/Supabase.

# INTEGRASI GITHUB, VERCEL, DAN GAS
Buat prosedur integrasi profesional untuk:

1. GitHub repository
2. Branching strategy
3. CI/CD dengan GitHub Actions
4. Deployment Vercel
5. Environment variable
6. Google Apps Script Web App
7. Google Sheets API
8. Google Drive API
9. Google Cloud Vision OCR
10. Secret management
11. Testing sebelum production
12. Rollback deployment

Sertakan struktur folder yang disarankan, misalnya:

/frontend
/backend
/gas
/docs
/templates
/tests
/deployment
/database

# ALUR KERJA END-TO-END
Buat alur operasional dari awal hingga pembayaran dan audit:

1. Driver membuat perjalanan asal.
2. Driver mengambil foto dan GPS.
3. Driver berangkat ke PKS.
4. Driver scan nota timbang.
5. OCR mengekstrak data.
6. Driver memeriksa dan mengoreksi bila perlu.
7. Driver submit transaksi.
8. Officer memverifikasi.
9. Transaksi disetujui.
10. Sistem menghitung nilai, potongan, retribusi, dan pajak.
11. Sistem membuat surat jalan dan rekap.
12. Finance membuat invoice/tagihan.
13. Owner melakukan approval.
14. GAS membuat PDF.
15. PDF tersimpan di Drive.
16. Notifikasi dikirim.
17. Pembayaran dicatat.
18. Cash flow dan laporan diperbarui.
19. Auditor memeriksa audit trail.

# OUTPUT YANG WAJIB DIBUAT
Susun ulang seluruh isi file *.md menjadi dokumen blueprint dengan struktur berikut:

# SIPA — BLUEPRINT APLIKASI KORPORASI SAWIT

## 1. Ringkasan Eksekutif
## 2. Analisis Dokumen Sumber
## 3. Gap Analysis
## 4. Visi Produk dan Value Proposition
## 5. Persona Pengguna
## 6. User Journey per Peran
## 7. Struktur Modul SIPA
## 8. Data Model dan Struktur Google Sheets
## 9. Alur Bisnis End-to-End
## 10. Alur Approval Maker-Checker
## 11. Desain UI Mobile dan Desktop
## 12. Arsitektur Teknis
## 13. Integrasi GitHub, Vercel, GAS, Sheets, Drive, dan OCR
## 14. Otomasi dan Formula Worksheet
## 15. Dokumen PDF dan Template
## 16. Keamanan, Audit, dan Kepatuhan
## 17. Performa, Skalabilitas, dan Backup
## 18. Rencana Uji Coba
## 19. Test Case dan Acceptance Criteria
## 20. Roadmap Implementasi
## 21. Backlog Prioritas
## 22. Checklist Go-Live
## 23. Risiko dan Mitigasi
## 24. Estimasi Tahapan Pengembangan
## 25. Lampiran: Struktur Tabel, Formula, dan API Endpoint

# FORMAT OUTPUT
Gunakan format berikut:

- Bahasa Indonesia profesional.
- Gunakan heading Markdown yang jelas.
- Gunakan tabel untuk struktur data, role, modul, dan status.
- Gunakan diagram teks ASCII untuk alur sistem dan integrasi.
- Gunakan contoh formula Google Sheets yang aman dan dapat dipahami.
- Gunakan contoh endpoint API REST.
- Gunakan contoh struktur JSON untuk transaksi, invoice, kontrak, dan audit log.
- Jangan mengarang angka pajak, harga, atau kebijakan hukum.
- Tandai bagian yang memerlukan keputusan legal, pajak, atau manajemen sebagai “PERLU KONFIRMASI”.
- Jangan mengklaim aplikasi siap produksi sebelum seluruh uji integrasi dan keamanan selesai.

# ATURAN KRITIS
1. Jangan menghapus informasi penting dari file sumber.
2. Perbaiki inkonsistensi, duplikasi, dan struktur yang lemah.
3. Identifikasi fitur yang belum ada tetapi wajib untuk korporasi.
4. Pisahkan antara fitur yang sudah ada, fitur yang perlu ditingkatkan, dan fitur baru.
5. Jangan menyebut sistem “siap produksi” tanpa bukti pengujian.
6. Jangan menyimpan kredensial Google di frontend.
7. Jangan memberi akses langsung driver ke workbook master.
8. Jangan menggunakan wildcard atau filter tampilan sebagai pengganti otorisasi server.
9. Jangan membuat GPS atau OCR sebagai bukti hukum tunggal.
10. Jangan membuat perubahan pajak atau pembulatan otomatis tanpa konfigurasi dan approval.

# GAYA JAWABAN
Buat jawaban yang:
- Terstruktur seperti proposal produk korporasi.
- Mudah dipahami oleh non-teknis dan teknis.
- Konstruktif, bukan hanya kritik.
- Spesifik dan dapat dieksekusi.
- Memuat contoh nyata untuk kasus TBS sawit.
- Siap dipakai sebagai brief pengembangan aplikasi SIPA.

## TEMPLATE DATABASE TERINTEGRASI

Aplikasi SIPA menggunakan template worksheet:

Dbsynctbs_jmb2026.xlsx

Template ini berfungsi sebagai:

1. Database uji coba sebelum launching umum.
2. Sumber master data.
3. Media validasi manual.
4. Media ekspor dan impor data.
5. Sumber otomasi Google Apps Script.
6. Sumber data untuk PDF invoice, surat jalan, kontrak, laporan keuangan, dan pajak.

Struktur utama workbook:

- README
- CONFIG
- USERS
- SUPPLIERS
- KEBUN_MITRA
- DRIVERS
- ARMADA
- PKS
- HARGA_TBS
- TARIF_ANGKUT
- RETRIBUSI
- KONFIG_PAJAK
- TRIPS
- RITASI_TBS
- OCR_REVISIONS
- GRADING
- KONTRAK_MITRA
- KONTRAK_PKS
- KONTRAK_ANGKUT
- INVOICES_PKS
- INVOICE_DETAILS
- PAYMENTS
- CASH_FLOW
- JOURNAL
- TAX
- RETRIBUSI_TX
- DOCUMENTS
- AUDIT_LOG
- ACCESS_LOG
- IMPORT_LOG
- DASHBOARD
- VALIDATION

Aturan penting:

- Semua ID menggunakan format teks.
- Satu trip_id hanya boleh memiliki satu ritasi aktif.
- Ritasi hanya dapat masuk invoice bila status DISETUJUI.
- Invoice, kontrak, pembayaran, pajak, dan retribusi wajib maker-checker.
- OCR dan GPS adalah alat bantu, bukan bukti tunggal.
- Koreksi manual wajib mencatat alasan minimal 15 karakter.
- Semua perubahan penting dicatat pada AUDIT_LOG.
- Ekspor dan impor wajib melalui sheet IMPORT_* dan tercatat pada IMPORT_LOG.
- Google Sheets hanya untuk uji coba; untuk produksi berskala besar gunakan PostgreSQL/Supabase.