# Implementation Documentation — TanyaTA-AI

Dokumentasi ini menjelaskan proses implementasi TanyaTA-AI, mulai dari persiapan layanan, pengolahan dokumen, konfigurasi komponen RAG, integrasi AI Agent, hingga pengujian sistem.

Seluruh implementasi dilakukan menggunakan n8n dengan menggabungkan proses Document Ingestion dan Chatbot Interaction ke dalam satu workflow.

---

## 1. Development Environment

Pengembangan sistem menggunakan beberapa layanan dan teknologi yang saling terintegrasi.

| Komponen | Teknologi |
|---|---|
| Workflow Automation | n8n |
| Document Storage | Google Drive |
| Language Model | Google Gemini |
| Embedding Model | Google Gemini Embeddings |
| Vector Database | Supabase |
| Conversation Memory | PostgreSQL |
| Chat Interface | n8n Web Chat |

Layanan tersebut digunakan untuk membangun sistem RAG yang mampu memanfaatkan dokumen panduan sebagai sumber pengetahuan chatbot.

## 2. Workflow Implementation

Implementasi TanyaTA-AI menggunakan satu workflow n8n yang mencakup dua proses utama.

### 2.1 Document Ingestion

Tahap ini bertujuan mempersiapkan dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi agar dapat digunakan sebagai sumber pengetahuan.

**Tahapan implementasi:**

1. **Google Drive:** Mengakses dokumen PDF yang digunakan sebagai sumber data.
2. **Download File:** Mengambil dokumen dari Google Drive untuk diproses.
3. **Default Data Loader:** Membaca dan memuat isi dokumen ke dalam format yang dapat diproses oleh sistem.
4. **Google Gemini Embeddings:** Menghasilkan representasi vektor dari konten dokumen.
5. **Supabase Vector Store:** Menyimpan embedding beserta informasi dokumen ke dalam vector database.

Hasil proses ingestion digunakan sebagai knowledge base untuk mendukung pencarian informasi oleh chatbot.

### 2.2 Chatbot Interaction

Tahap ini menangani interaksi antara pengguna dengan TanyaTA-AI melalui antarmuka Web Chat.

**Tahapan implementasi:**

1. **Chat Trigger:** Menerima pesan atau pertanyaan dari pengguna.
2. **AI Agent:** Mengelola proses pemahaman pertanyaan dan menentukan penggunaan komponen pendukung.
3. **Google Gemini Chat Model:** Memproses pertanyaan dan menghasilkan respons berdasarkan konteks yang tersedia.
4. **pencarian_skripsi:** Menyediakan akses pencarian informasi pada Supabase Vector Store.
5. **PostgreSQL Chat Memory:** Mengelola riwayat percakapan untuk mempertahankan konteks interaksi.
6. **Web Chat:** Menampilkan jawaban yang dihasilkan kepada pengguna.

## 3. Component Configuration

### 3.1 Google Drive Integration

Google Drive digunakan sebagai sumber dokumen utama.

Dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi diakses melalui integrasi Google Drive pada n8n.

### 3.2 Default Data Loader

Default Data Loader digunakan untuk membaca konten dokumen PDF dan mempersiapkannya agar dapat diproses oleh komponen embedding.

### 3.3 Google Gemini Embeddings

Komponen ini digunakan untuk mengubah konten dokumen menjadi representasi vektor.

Embedding yang dihasilkan menjadi dasar pencarian informasi berdasarkan kemiripan makna.

### 3.4 Supabase Vector Store

Supabase Vector Store digunakan sebagai media penyimpanan embedding dan konten dokumen.

Dalam implementasi ini, tabel yang digunakan adalah `documents`.

Vector store juga terhubung dengan tool `pencarian_skripsi` untuk mendukung proses retrieval ketika pengguna mengajukan pertanyaan.

### 3.5 Google Gemini Chat Model

Google Gemini Chat Model digunakan sebagai model bahasa yang menghasilkan jawaban chatbot.

Model ini terhubung dengan AI Agent dan bekerja berdasarkan instruksi yang diberikan melalui System Message.

### 3.6 PostgreSQL Chat Memory

PostgreSQL Chat Memory digunakan untuk menyimpan dan mengelola konteks percakapan.

Komponen ini mendukung interaksi lanjutan sehingga chatbot dapat mempertimbangkan riwayat percakapan pengguna.

### 3.7 AI Agent

AI Agent menjadi pusat pengelolaan interaksi chatbot.

Komponen ini terhubung dengan:

- Google Gemini Chat Model.
- Tool `pencarian_skripsi`.
- PostgreSQL Chat Memory.

System Message mengatur peran chatbot sebagai asisten informasi akademik yang berfokus pada Panduan Penulisan Ilmiah Tugas Akhir Skripsi.

## 4. Knowledge Base and Retrieval

Knowledge base TanyaTA-AI menggunakan dokumen Panduan Penulisan Ilmiah Tugas Akhir Skripsi.

Informasi dalam dokumen diproses melalui document loader dan embedding sebelum disimpan ke Supabase Vector Store.

Ketika pengguna mengajukan pertanyaan, AI Agent dapat memanfaatkan tool `pencarian_skripsi` untuk mengambil informasi yang relevan.

Hasil retrieval digunakan sebagai konteks bagi Google Gemini Chat Model dalam menyusun jawaban.

Pendekatan ini membantu mengurangi risiko jawaban yang tidak sesuai dengan sumber informasi.

## 5. Web Chat Implementation

Antarmuka pengguna menggunakan Web Chat yang terintegrasi dengan workflow n8n.

Pengguna dapat mengakses chatbot melalui browser dan mengajukan pertanyaan tanpa harus berinteraksi langsung dengan canvas workflow n8n.

Antarmuka ini menjadi media komunikasi antara pengguna dan AI Agent.

## 6. System Testing

Pengujian dilakukan untuk memastikan chatbot mampu menjawab pertanyaan berdasarkan informasi yang tersedia dalam knowledge base.

### Test Case 1 — Informasi Tersedia

**Tujuan:** Menguji kemampuan chatbot dalam mengambil informasi dari dokumen panduan.

**Pertanyaan:** Pengguna menanyakan unsur-unsur yang perlu diperhatikan dalam menyusun judul Tugas Akhir.

**Hasil yang diharapkan:** Chatbot memberikan penjelasan berdasarkan informasi yang tersedia dalam dokumen.

**Hasil pengujian:** Chatbot berhasil memberikan jawaban yang relevan berdasarkan sumber pengetahuan.

### Test Case 2 — Informasi Tidak Tersedia

**Tujuan:** Menguji kemampuan chatbot dalam menangani pertanyaan di luar cakupan knowledge base.

**Pertanyaan:** Pengguna menanyakan biaya pendaftaran yang tidak tercantum dalam dokumen panduan.

**Hasil yang diharapkan:** Chatbot tidak mengarang informasi dan memberikan respons bahwa informasi tersebut tidak tersedia dalam sumber pengetahuan.

**Hasil pengujian:** Chatbot memberikan respons bahwa informasi yang ditanyakan tidak ditemukan dalam dokumen.

## 7. Implementation Notes

Beberapa hal yang perlu diperhatikan dalam implementasi:

1. Dokumen sumber harus tersedia dan dapat diakses oleh workflow.
2. Proses ingestion perlu dijalankan agar informasi dokumen tersedia di vector database.
3. Konfigurasi koneksi Google Drive, Google Gemini, Supabase, dan PostgreSQL harus valid.
4. Tool retrieval harus terhubung dengan vector store yang digunakan.
5. System Message perlu disesuaikan dengan ruang lingkup pengetahuan chatbot.
6. Ketersediaan layanan eksternal dapat memengaruhi proses eksekusi workflow.

## 8. Security Considerations

Untuk menjaga keamanan sistem:

- Jangan menyimpan API key atau password dalam repository publik.
- Gunakan credential management yang tersedia pada n8n.
- Hindari mengunggah informasi koneksi database dan konfigurasi rahasia.
- Periksa kembali file JSON hasil ekspor sebelum dipublikasikan.
- Pastikan dokumen sumber yang digunakan memiliki izin untuk dibagikan.

## 9. Conclusion

Implementasi TanyaTA-AI mengintegrasikan document ingestion dan chatbot interaction dalam satu workflow n8n.

Dengan memanfaatkan Google Drive, Google Gemini, Supabase Vector Store, PostgreSQL Chat Memory, dan AI Agent, sistem dapat memproses dokumen panduan menjadi sumber pengetahuan yang dapat digunakan dalam interaksi percakapan.

Dokumentasi ini menjadi referensi teknis mengenai proses implementasi, konfigurasi, serta pengujian sistem TanyaTA-AI.
