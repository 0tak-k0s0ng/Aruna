# AI Audit Agent

## Alur
1. Di Audit AI & Chat, pilih periode fiskal dan isi tujuan.
2. Agen meminta Gemini menyusun rencana pemanggilan alat.
3. Backend menjalankan alat jurnal, arus kas, dan analisis. Hasil tersimpan bersama rencana.
4. Jika perlu, agen mengusulkan tugas. Admin meninjau usulan melalui panel AI Audit Agent.
5. Setujui membuat tugas di modul Tugas. Tolak menghentikan tindak lanjut. Revisi memperbarui usulan untuk ditinjau kembali.

## Menjalankan
- Terapkan migrasi `supabase/migrations/20261230120000_ai_agent_runs.sql` pada database lingkungan pengembangan.
- Jalankan backend dengan PostgreSQL, Firebase/Firestore, dan konfigurasi Gemini yang tersedia. Panel memakai konfigurasi Gemini server.
- Jalankan frontend Vite dan pilih periode pada halaman Audit AI & Chat.
- Gunakan akun demo dan jurnal sintetis. Persetujuan usulan dilakukan oleh Admin.
- Permintaan agen memanggil model beberapa kali secara berurutan dan dapat memerlukan waktu lebih lama daripada audit biasa.

## Pengujian lokal
- Dari GDGoC_BE jalankan `go test ./...`.
- Dari GDGoC_FE jalankan `npm ci` lalu `npm run build`.
- Uji integrasi dengan data sintetis, termasuk persetujuan, penolakan, revisi, dan riwayat setelah memuat ulang.

## Batasan
Pengujian unit memakai planner tiruan dan respons HTTP lokal. Integrasi Gemini, PostgreSQL, dan Firestore memerlukan lingkungan yang dikonfigurasi. Riwayat disimpan di PostgreSQL dan tugas di Firestore. Jika proses terhenti saat membuat tugas, periksa status run dan tugas sebelum mengulang. Kegagalan sebelum rencana selesai dikembalikan sebagai pesan pada panel.
