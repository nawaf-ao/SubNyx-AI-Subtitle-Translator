<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/banner-id-mobile.png"><img src="../assets/nyx/banner-id.png" width="1400" alt="SubNyx — Penerjemah Subtitle AI"></picture></p>

<p align="center" dir="ltr"><a href="../README.md" lang="en">English</a> · <a href="README.ar.md" lang="ar">العربية</a> · <a href="README.fa.md" lang="fa">فارسی</a> · <strong>Bahasa Indonesia</strong> · <a href="README.fr.md" lang="fr">Français</a> · <a href="README.vi.md" lang="vi">Tiếng Việt</a> · <a href="README.pt-BR.md" lang="pt-BR">Português do Brasil</a> · <a href="README.da.md" lang="da">Dansk</a> · <a href="README.es.md" lang="es">Español</a> · <a href="README.it.md" lang="it">Italiano</a></p>

**[Unduh SubNyx](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest)** · [Instalasi](#install) · [Fitur](#features) · [Demo Tinjauan Langsung](#live-review) · [Cara kerja](#how-a-subtitle-becomes-a-translation) · [Panduan agen AI](AGENT_INTEGRATION.md)

<a name="subnyx--ai-subtitle-translator"></a>

# SubNyx — Penerjemah Subtitle AI

**Terjemahkan subtitle film, serial, dan anime di Windows, macOS, dan Linux.** SubNyx gratis dan bersumber terbuka. Mulai dari file SRT, ASS, atau WebVTT, trek subtitle di dalam video, atau satu musim penuh.

Konteks Cerdas menyertakan dialog sekitar untuk penerjemah. Gunakan kembali [daftar tokoh dan istilah yang disetujui](#how-do-i-keep-character-names-consistent-across-a-season) di episode lain. SubNyx mempertahankan waktu tampil, gaya, dan [posisi tulisan di layar](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place). Menemukan kesalahan saat menonton? Perbaiki saat itu juga dengan [Tinjauan Langsung](#live-review). [Layanan daring mungkin mengenakan biaya terjemahan](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline).

<a name="features"></a>

## Fitur

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/feature-map-id-mobile.png"><img src="../assets/nyx/feature-map-id.png" width="1400" alt="Perangkat SubNyx. Jelajahi 149 uraian fitur dalam 17 kelompok, dari konteks dan tokoh hingga peninjauan, pemulihan, dan otomatisasi."></picture></p>

- **Cerita** · [Sinopsis tayangan](#give-the-translator-the-story-behind-the-dialogue) · [Konteks Cerdas](#how-smart-context-works) · [Metadata NFO](#read-a-synopsis-from-a-local-media-file) · [Ringkasan berkala](#carry-the-story-across-batches)
- **Antarepisode** · [Tokoh dan alias](#cast-lists-and-speaker-labels) · [Memori serial](#how-do-i-keep-character-names-consistent-across-a-season) · [Pemeriksaan satu musim](#check-a-season-for-inconsistencies)
- **Di layar** · [Tinjauan Langsung](#live-review) · [Waktu tampil](#how-a-subtitle-becomes-a-translation) · [Posisi tulisan](#how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place) · [OCR subtitle](#choose-a-track-and-read-picture-subtitles)
- **Kualitas** · [Empat preset](#fast-balanced-refined-and-best-quality) · [Bandingkan penerjemah](#compare-translators-and-choose-backups) · [Pulihkan baris yang hilang](#when-a-reply-skips-a-line)

Buka tiap bagian untuk melihat **149 uraian fitur** dalam **17 kelompok**. Ikuti tautan untuk membaca panduan terkait.

<details>
<summary><strong>Konteks, tokoh, dan memori serial · 35</strong></summary>

**Konteks dan penutur**

- **[Tentukan jumlah dialog yang disertakan](#how-smart-context-works)** · Sekitar menambahkan hingga tiga segmen sebelum dan sesudahnya. Lengkap memperluas Cerdas jika ruang cukup. Tidak ada tetap mengizinkan catatan, istilah, dan petunjuk penutur.
- **[Batas dan penggunaan konteks](#how-smart-context-works)** · Alokasikan sekitar 100–20.000 token per permintaan untuk konteks. Istilah yang cocok diprioritaskan. Lihat berapa terjemahan sebelumnya yang termuat atau terlewat.
- **[Nama penutur dalam file subtitle](#cast-lists-and-speaker-labels)** · SubNyx membaca nama dari kolom Name atau Actor di ASS dan SSA serta tag suara WebVTT.
- **[Penutur yang diketahui di SRT](#cast-lists-and-speaker-labels)** · Konfirmasikan nama dalam kurung siku yang ingin dipisahkan dari awal dialog satu penutur, atau kosongkan kolom agar nama tetap ada.
- **[Giliran bicara dalam satu segmen](#who-speaks-and-who-is-listening)** · SubNyx menghitung baris berawalan tanda pisah untuk memberi tahu model yang kompatibel tentang perkiraan jumlah giliran bicara dalam segmen.
- **[Petunjuk tentang lawan bicara](#who-speaks-and-who-is-listening)** · Pada beberapa balasan berbahasa Inggris yang diterjemahkan ke bahasa Arab, pergantian penutur dan gelar sapaan langsung dapat membantu mengenali lawan bicara.

**Tokoh dan proyek**

- **[Susun daftar tokoh secara lokal](#build-a-cast-list-from-subtitles)** · Kumpulkan nama berawalan huruf kapital yang berulang dalam file subtitle di komputer. Gender tiap tokoh tetap tidak diketahui sampai Anda menentukannya.
- **[Saran AI untuk daftar tokoh](#build-a-cast-list-from-subtitles)** · Tetapkan batas pengeluaran dan izinkan SubNyx mengirim baris terpilih ke OpenRouter untuk memperoleh saran gender tiap tokoh. Tinjau sebelum digunakan.
- **[Pratinjau perubahan daftar tokoh](#cast-lists-and-speaker-labels)** · Periksa penambahan, perubahan, penghapusan, dan alias yang dipakai beberapa tokoh sebelum mengganti daftar tokoh proyek.
- **[Petunjuk gender per baris](#cast-lists-and-speaker-labels)** · Untuk bahasa sasaran yang didukung, nama atau alias yang cocok dapat memberi tahu model tentang gender penutur atau orang yang disebut dalam dialog.
- **[Tokoh dalam adegan saat ini](#cast-lists-and-speaker-labels)** · Sertakan tokoh yang diketahui dan berbicara atau disebut dalam kelompok segmen yang diproses maupun dua segmen sebelum dan sesudahnya.
- **[Proyek serial portabel](#keep-a-series-consistent)** · Simpan istilah, catatan, dan riwayat episode dalam folder `.nyx-project`. Ubah bahasa, gaya, atau keluaran satu tugas tanpa mengubah setelan bawaan proyek.
- **[Kelola folder proyek](#manage-and-recover-a-project)** · Gandakan, pindahkan, arsipkan, atau pulihkan proyek. Menandai proyek sebagai dihapus tidak memindahkan media dan file terjemahan Anda.
- **[Pemeriksaan dan pemulihan proyek](#manage-and-recover-a-project)** · Project Doctor memeriksa file yang hilang dan basis data yang rusak. SubNyx bisa memulihkan file setelan, tokoh, atau glosarium yang tak terbaca dari cadangan yang valid.

**Glosarium dan istilah**

- **[Terjemahan pilihan](#glossary-series-memory-and-translation-memory)** · Lampirkan glosarium JSON atau setujui istilah proyek sebagai acuan penerjemah dan untuk menandai padanan yang hilang saat peninjauan.
- **[Cari istilah berulang secara lokal](#glossary-series-memory-and-translation-memory)** · Pindai satu file subtitle untuk mencari nama dan kata berulang beserta jumlah kemunculan dan contoh ID segmen untuk setiap saran.
- **[Saran glosarium dari AI](#glossary-series-memory-and-translation-memory)** · Minta analisis terpisah per bahasa sasaran atau izinkan model yang mendukungnya mengusulkan istilah saat menerjemahkan dengan tambahan token keluaran tanpa permintaan terpisah. Pada 0.22.0, saran menunggu tinjauan Anda setelah tugas selesai dan tidak memandu kelompok berikutnya.
- **[Makna khusus adegan](#choose-where-a-term-applies)** · Jika makna kata berubah, batasi satu padanan dalam glosarium JSON untuk rentang segmen, file, dan bahasa sasaran tertentu.
- **[Istilah regional](#choose-where-a-term-applies)** · Atur padanan pilihan per pasangan bahasa. Dalam cakupan yang sama, entri regional yang cocok diutamakan daripada entri umum.
- **[Variasi ejaan dan huruf kapital](#choose-where-a-term-applies)** · Kelompokkan alias di bawah satu padanan yang disetujui dan temukan persetujuan yang bertentangan. Awali nama dalam glosarium dengan huruf kapital agar tidak cocok dengan kata umum berhuruf kecil.
- **[Istilah proyek](#choose-where-a-term-applies)** · Cari entri glosarium dan memori berdasarkan teks atau status, sunting terjemahan dan catatan, lalu setujui, tolak, atau hapus entri.
- **[Gabungkan entri glosarium](#choose-where-a-term-applies)** · Gabungkan entri yang kompatibel tanpa alias dengan mempertahankan terjemahan yang dipilih pertama, semua catatan, dan skor keyakinan tertinggi.
- **[Pertukaran glosarium dan memori terjemahan](#choose-where-a-term-applies)** · Ekspor entri proyek sebagai CSV, JSON, atau TMX, atau pratinjau impor dan pilih untuk melewati atau menimpa entri yang bertentangan.

**Memori terjemahan dan pemeriksaan satu musim**

- **[Gunakan kembali dialog yang disetujui](#reuse-a-line-or-compare-similar-wording)** · SubNyx dapat otomatis memakai terjemahan yang disetujui bila teks sumber yang dinormalisasi, pasangan bahasa, dan konteks sekitar cocok.
- **[Dialog berulang dalam satu adegan](#reuse-a-line-or-compare-similar-wording)** · SubNyx cukup menerjemahkan baris berulang sekali jika dialog sekitar, penutur, dan petunjuk lain cocok.
- **[Bandingkan frasa serupa](#reuse-a-line-or-compare-similar-wording)** · Periksa skor kemiripan serta perbedaan angka, kapitalisasi, atau negasi bahasa Inggris sebelum menyalin terjemahan yang disetujui.
- **[Memori terjemahan lokal](#reuse-a-line-or-compare-similar-wording)** · Pilih file SQLite baru atau yang sudah ada dan tinjau terjemahan yang disimpan SubNyx sebagai usulan sebelum menyetujuinya untuk digunakan kembali.
- **[Perbaiki terjemahan tersimpan](#reuse-a-line-or-compare-similar-wording)** · Menyunting terjemahan mempertahankan konteksnya. Jika teks sumber atau pasangan bahasa diubah, entri hanya tersedia sebagai saran.
- **[Percepat pencarian memori](#reuse-a-line-or-compare-similar-wording)** · Buat atau perbarui indeks lokal untuk mempercepat pencarian di memori terjemahan besar tanpa mengubah entri yang disetujui.
- **[Buat glosarium satu musim](#check-a-season-for-inconsistencies)** · Tetapkan jumlah minimum episode yang memuat nama dan frasa berulang. Terjemahkan istilah terpilih lalu simpan ke memori serial atau ekspor draf sebagai JSON.
- **[Pengaturan khusus satu episode](#how-do-i-keep-character-names-consistent-across-a-season)** · Pilih file memori terpisah atau prioritaskan entri glosarium tugas di atas istilah serial yang cocok.
- **[Perbarui daftar tokoh serial](#how-do-i-keep-character-names-consistent-across-a-season)** · Lihat berapa nama yang akan ditambahkan atau diperbarui sebelum menggabungkan daftar tokoh proyek. Impor atau ekspor daftar sebagai JSON atau CSV.
- **[File glosarium serial](#how-do-i-keep-character-names-consistent-across-a-season)** · Pratinjau jumlah istilah baru dan yang berubah sebelum mengimpor, atau ekspor istilah yang disetujui per pasangan bahasa sebagai JSON.
- **[Istilah serial lama](#how-do-i-keep-character-names-consistent-across-a-season)** · Salin istilah yang tersimpan tanpa label bahasa ke pasangan bahasa pilihan sambil mempertahankan persetujuan yang ada.
- **[Tangani peringatan satu musim](#check-a-season-for-inconsistencies)** · Cari menurut episode, segmen, atau teks. Terima variasi, abaikan peringatan, atau perbaiki salinan terpisah setelah SubNyx memastikan file belum berubah.

</details>

<details>
<summary><strong>File, pemformatan, dan layanan terjemahan · 40</strong></summary>

**File, trek video, dan OCR**

- **[Pemeriksaan masukan](#start-with-a-file-or-a-season)** · SubNyx menandai karakter rusak dan teks yang salah tempat serta berhenti sebelum menerjemahkan bila menemukan rentang waktu yang tidak valid.
- **[Pratinjau pengodean](#choose-a-track-and-read-picture-subtitles)** · Bandingkan hingga tiga sampel teks yang kacau sebelum memilih pengodean seperti Windows-1256 untuk bahasa Arab.
- **[Periksa bahasa sumber](#start-with-a-file-or-a-season)** · Bandingkan label trek dengan sampel dialog lokal dan koreksi bahasa yang salah terdeteksi.
- **[Temukan trek dialog](#choose-a-track-and-read-picture-subtitles)** · Lihat alasan SubNyx mengutamakan trek dialog lengkap daripada tulisan layar, periksa bahasa dan format, atau pilih trek berdasarkan nomor.
- **[Trek teks MP4 dan MOV](#protect-existing-subtitles)** · Ekstrak SRT lengkap dengan waktu tampil dari trek `mov_text` tanpa mengubah video.
- **[OCR untuk gambar yang sulit dibaca](#choose-a-track-and-read-picture-subtitles)** · Pilih dari 13 bahasa dan aksara OCR, termasuk bahasa Arab dan kedua aksara Tionghoa. SubNyx bisa mencoba kembali gambar buram dengan setelan kontras dan tata letak berbeda.
- **[Cocokkan OCR dengan gambar](#choose-a-track-and-read-picture-subtitles)** · Lompat ke hasil yang meragukan saat pemutaran. Bandingkan dengan gambar asli dan perbaiki baris kosong atau waktu akhir yang hilang di SRT.
- **[Gunakan kembali hasil pengenalan teks](#choose-a-track-and-read-picture-subtitles)** · SubNyx menyimpan hasil OCR secara terpisah agar teks yang sama bisa dipakai untuk terjemahan lain.

**Musim, bahasa, dan keluaran**

- **[Pilih satu sumber per episode](#folder-filters-and-multilingual-output)** · Pindai subfolder, termasuk file TS dan M2TS. Periksa trek atau file subtitle tiap episode dan pilih yang siap diterjemahkan.
- **[Lewati episode yang sudah diterjemahkan](#folder-filters-and-multilingual-output)** · Lewati hanya hasil SubNyx terverifikasi, lewati semua subtitle valid yang cocok, atau terjemahkan ulang.
- **[Beberapa bahasa sasaran](#folder-filters-and-multilingual-output)** · Lakukan penerjemahan terpisah dan buat satu file per bahasa, termasuk kode bahasa yang didukung tetapi tidak ada di menu.
- **[Subtitle dwibahasa](#folder-filters-and-multilingual-output)** · Tampilkan baris asli di atas terjemahannya dalam file subtitle yang sama tanpa permintaan terjemahan tambahan.
- **[Jangan timpa file](#protect-existing-subtitles)** · Pertahankan sumber dan simpan salinan bernomor di sampingnya jika nama file untuk bahasa itu sudah dipakai.

**Format, nama, dan bahasa**

- **[Lindungi tag dan pergantian baris](#how-subnyx-protects-subtitle-formatting)** · SubNyx mengganti tag dan pergantian baris yang dilindungi dengan penanda sementara, lalu memeriksa urutannya saat menyusun ulang tiap segmen.
- **[Pertahankan struktur WebVTT](#how-subnyx-protects-subtitle-formatting)** · Terjemahkan teks yang terlihat sambil mempertahankan ID segmen, setelan waktu, tag suara, blok gaya, dan catatan.
- **[Gambar ASS](#how-subnyx-protects-subtitle-formatting)** · SubNyx mempertahankan gambar vektor. Jika satu peristiwa mencampur perintah gambar dan dialog, SubNyx membiarkannya tanpa terjemahan dan memberi peringatan.
- **[Penekanan dalam baris](#italics-and-other-inline-styles)** · Secara bawaan, SubNyx menghapus format tebal, miring, garis bawah, dan coret yang aman dihapus. Pertahankan format atau biarkan SubNyx memilih sesuai aksara.
- **[Sesuaikan penekanan dengan terjemahan](#italics-and-other-inline-styles)** · Model yang kompatibel dapat menerjemahkan kalimat yang memenuhi syarat secara utuh. SubNyx memulihkan penekanan bila frasa terjemahannya bisa dikenali dengan pasti.
- **[Format nama tokoh](#names-text-direction-and-credits)** · Beri tanda kutip atau kurung pada nama yang disetujui atau terdeteksi AI, atau biarkan tanpa tanda. Secara bawaan, model yang kompatibel memakai kurung dan terjemahan mesin langsung tanpa format.
- **[Nada dan sapaan](#tone-formality-and-arabic-agreement)** · Pilih Alami, Formal, Anime, atau Harfiah. Jika didukung, minta sapaan resmi atau akrab, atau biarkan model menilai tiap adegan.
- **[Profil bahasa](#tone-formality-and-arabic-agreement)** · Gunakan panduan otomatis untuk bahasa Arab, Jerman, Prancis, Spanyol, Rusia, atau Ibrani, atau pilih profil Universal.
- **[Kesesuaian gender bahasa Arab](#tone-formality-and-arabic-agreement)** · Untuk terjemahan Inggris ke Arab dengan model yang kompatibel, gunakan konteks, minta pemeriksaan ulang baris meragukan, atau utamakan bentuk maskulin bila petunjuk kurang jelas.
- **[Teks kanan ke kiri dan tanda tersembunyi](#names-text-direction-and-credits)** · SubNyx menghapus pemaksaan arah, mempertahankan kontrol penyambungan huruf, dan menambahkan penanda arah untuk teks kanan ke kiri. Pemutar ASS yang kompatibel dapat memilih arah per baris.
- **[Tanda baca Arab, Persia, dan Urdu](#names-text-direction-and-credits)** · SubNyx menyesuaikan tanda baca bahasa ini sambil mempertahankan pemisah angka dan baris yang sepenuhnya berbahasa Inggris.
- **[Kredit SubNyx](#names-text-direction-and-credits)** · Tambahkan nama Anda di bawah kredit tetap SubNyx untuk satu terjemahan.

**Layanan dan model terjemahan**

- **[Model AI dan endpoint khusus](#choose-a-translation-service)** · Gunakan OpenAI, Gemini, OpenRouter, atau server yang kompatibel. Jika didukung, jelajahi model yang tersedia untuk terjemahan dan peninjauan.
- **[Layanan terjemahan langsung](#choose-a-translation-service)** · Hubungkan DeepL, Google Cloud Translation, Azure, atau LibreTranslate. Dukungan bahasa dan kontrol konteks berbeda menurut layanan.
- **[Terjemahan daring tanpa kunci](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Gunakan Google Translate tidak resmi dengan MyMemory sebagai cadangan jika tersedia, atau pilih satu layanan secara langsung.
- **[Terjemahan luring](#can-i-translate-an-srt-file-into-arabic-for-free-or-offline)** · Gunakan pasangan bahasa Argos yang terpasang, Ollama, atau server lokal. Pastikan peninjau dan penerjemah cadangan opsional juga tetap lokal.
- **[Terjemahkan melalui sesi agen](#use-subnyx-with-an-ai-agent)** · Sesi Codex, Hermes, atau Claude Code yang sudah masuk menerjemahkan per kelompok dengan kuotanya sendiri sementara SubNyx memeriksa dan menyusun ulang file.
- **[Periksa penyedia sebelum menerjemahkan satu episode](#check-a-provider-before-translating)** · Bedakan setelan tersimpan, koneksi saat ini, dan uji terjemahan terdahulu. Uji opsional tiga segmen dapat memakai kuota.
- **[Penyimpanan kredensial](#check-a-provider-before-translating)** · Gunakan kunci selama satu sesi SubNyx atau simpan di brankas kredensial sistem operasi jika tersedia.
- **[Pemilihan host OpenRouter](#check-a-provider-before-translating)** · Urutkan host, izinkan atau blokir perpindahan host, lalu prioritaskan harga, waktu respons, atau kecepatan keluaran.
- **[Tingkat penalaran](#check-a-provider-before-translating)** · Pilih tingkat penalaran untuk model OpenRouter yang mendukungnya dan perhitungkan tambahan waktu dan token.

**Biaya, privasi, dan kecepatan**

- **[Lihat siapa yang menerima apa](#estimate-costs-and-see-what-leaves-your-computer)** · Periksa layanan yang mungkin menerima dialog, catatan, detail tokoh, metadata, dan draf untuk tiap bahasa sasaran.
- **[Perkirakan sebelum mengirim](#estimate-costs-and-see-what-leaves-your-computer)** · Pratinjau jumlah kelompok, permintaan, dan token secara lokal, termasuk untuk trek teks tertanam. Tambahkan harga masukan dan keluaran bila biaya belum diketahui.
- **[Perkiraan dan pemakaian aktual](#estimate-costs-and-see-what-leaves-your-computer)** · Bandingkan perkiraan tugas dengan laporan penggunaan, termasuk percobaan ulang, perbaikan, dan permintaan tinjauan tambahan bila tersedia.
- **[Pengelompokan sesuai adegan](#batch-size-scene-boundaries-and-speed)** · Pisahkan saat jeda, muat lebih banyak baris per permintaan, atau gunakan kelompok berukuran tetap sambil mempertahankan kode waktu asli.
- **[Kelompok paralel dan jeda](#batch-size-scene-boundaries-and-speed)** · Atur jumlah kelompok paralel per file serta jeda antarpermintaan. Setelan konteks dan penyedia dapat menurunkan batas.
- **[Batas token seluruh permintaan](#limit-the-complete-request)** · Perhitungkan instruksi, konteks, dialog, ruang balasan, dan cadangan saat merencanakan tiap panggilan model.

</details>

<details>
<summary><strong>Tinjauan Langsung, penyuntingan, dan pemeriksaan kualitas · 42</strong></summary>

**Tinjauan Langsung**

- **[Bandingkan trek berdasarkan waktu](#video-playback-and-track-matching)** · Klik salah satu sisi pasangan yang diselaraskan untuk menjeda adegan. Teks asli hanya bisa dibaca dan tanda pisah menunjukkan pasangan yang meragukan.
- **[Temukan trek subtitle](#video-playback-and-track-matching)** · Tampilkan trek tertanam dan file yang cocok di samping video, dahulukan bahasa pilihan, atau tambahkan file terpisah.
- **[Subtitle bergaya dan bertumpuk](#video-playback-and-track-matching)** · Pratinjau efek ASS dan SSA dengan libass. Baris SRT atau WebVTT yang muncul bersamaan ditumpuk sebagai teks biasa dengan segmen terbaru disorot.
- **[Temukan peringatan saat pemutaran](#follow-playback-or-jump-to-a-line)** · Telusuri peringatan gaya atau keterbacaan satu per satu. Pencarian, pengguliran, atau penyuntingan menjeda gulir otomatis agar baris tetap terlihat.
- **[Pulihkan draf tinjauan](#recover-a-review-draft)** · Buka kembali video dan trek yang sama, pilih draf yang cocok, lalu bandingkan suntingan yang ditandai dengan teks asli sebelum mengonfirmasinya.
- **[Riwayat suntingan per trek](#apply-an-edit-and-save-a-copy)** · Pulihkan baris asli atau batalkan dan ulangi suntingan per trek. Di luar kolom teks, gunakan Ctrl+Z dan Ctrl+Y.
- **[Simpan salinan hasil tinjauan](#apply-an-edit-and-save-a-copy)** · Simpan satu trek dengan Ctrl+S atau semua trek yang disunting sekaligus. Subtitle asli dan video tetap utuh.
- **[Pemutaran di peramban](#video-playback-and-track-matching)** · Jika peramban tidak bisa langsung memutar video, SubNyx dapat menyiapkan salinan lokal sementara. Anda bisa membatalkan persiapan.

**Penyuntingan teks dan ejaan**

- **[Tinjau tanpa video](#review-two-files-without-video)** · Sunting terjemahan di samping teks asli, perluas segmen untuk melihat dialog sekitar, penutur, dan istilah yang disetujui, lalu simpan salinan terpisah.
- **[Koreksi massal yang bisa dipakai kembali](#fix-repeated-wording-and-check-spelling)** · Pratinjau penggantian berurutan pada segmen terpilih, hasil filter, atau seluruh file. Batalkan sekaligus atau simpan hingga 50 aturan dalam JSON.
- **[Filter dan abaikan peringatan](#review-two-files-without-video)** · Cari di kedua teks dan filter berdasarkan tingkat keparahan atau keterbacaan. Peringatan yang diabaikan tetap tersembunyi untuk teks yang tidak berubah pada proses berikutnya.
- **[Kecepatan baca dan panjang baris](#check-the-translation-before-delivery)** · Kedua editor membandingkan karakter per detik, baris terpanjang, dan jumlah baris dengan batas Anda.
- **[Pemeriksaan ejaan lokal](#fix-repeated-wording-and-check-spelling)** · Periksa hingga 100 segmen dengan kamus bawaan bahasa Inggris AS atau kamus Hunspell sendiri. SubNyx melewati kata glosarium yang disetujui dan nama yang Anda kecualikan.
- **[Cari bentuk kata](#fix-repeated-wording-and-check-spelling)** · Untuk 12 bahasa sumber, SubNyx menyarankan kemungkinan bentuk kata dari istilah glosarium yang disetujui untuk Anda periksa.
- **[Setujui istilah saat menyunting](#glossary-series-memory-and-translation-memory)** · Bandingkan usulan nama dan istilah dengan terjemahan lalu setujui atau tolak tiap saran di editor.
- **[Sunting tag subtitle](#review-two-files-without-video)** · Gunakan Teks saja untuk menyesuaikan posisi ASS atau panduan pelafalan ruby. Tinjauan Langsung melindungi format tersembunyi saat Anda menyunting.
- **[Halaman tinjauan mandiri](#review-two-files-without-video)** · Jalankan editor lokal dari baris perintah dengan teks asli, terjemahan, dan CSV tinjauan opsional.

**Pemeriksaan kualitas dan keterbacaan**

- **[Ketatnya pemeriksaan](#check-the-translation-before-delivery)** · Pilih Longgar, Normal, atau Profesional untuk pemeriksaan lokal secara terpisah dari preset kualitas terjemahan.
- **[Angka dan giliran bicara](#check-the-translation-before-delivery)** · Pemeriksaan lokal menandai perubahan angka, kurung tanpa pasangan, dan percakapan dua penutur yang mungkin tergabung menjadi satu.
- **[Bagian yang belum diterjemahkan](#check-the-translation-before-delivery)** · Temukan kata yang mungkin masih berbahasa sumber dan aksara yang tidak diharapkan dalam terjemahan.
- **[Balasan model yang tidak sesuai](#check-the-translation-before-delivery)** · SubNyx memeriksa komentar asisten, pesan kesalahan, JSON yang terselip, serta terjemahan identik yang mencurigakan untuk baris berbeda.
- **[Batas baca dan keseimbangan baris](#check-the-translation-before-delivery)** · Tetapkan batas kecepatan baca, durasi, dan baris. Tandai baris yang tidak seimbang atau terjemahan yang terlalu panjang dibandingkan sumber.
- **[Seimbangkan pemenggalan baris](#check-the-translation-before-delivery)** · Izinkan SubNyx membagi ulang kata ke dua baris jika aman sambil mempertahankan waktu dan gaya segmen.
- **[Pemenggalan yang salah](#check-the-translation-before-delivery)** · SubNyx menandai baris kosong atau yang hanya berisi tanda baca dan dapat memperbaiki pemenggalan pada dialog SRT sederhana dua baris.
- **[Pemeriksaan Netflix Arabic](#check-arabic-dialogue-in-context)** · Tandai dialog yang melampaui batas baca atau melanggar aturan tanda baca dan format penutur. SubNyx melewati tulisan layar, lagu, dan judul yang dikenali.
- **[Persingkat dialog Arab](#check-arabic-dialogue-in-context)** · Dengan pemeriksaan Netflix Arabic aktif, minta satu versi lebih ringkas untuk tiap segmen panjang. SubNyx memeriksa nama, angka, negasi, dan sapaan sebelum menerimanya.
- **[Nama dan sapaan Arab](#check-arabic-dialogue-in-context)** · Pemeriksaan lokal Inggris ke Arab menandai nama yang mungkin hilang serta ketidaksesuaian gelar, gender, atau bentuk dual tanpa menulis ulang draf.
- **[Pemeriksaan subtitle akhir](#how-subnyx-protects-subtitle-formatting)** · SubNyx memeriksa ulang teks dan struktur segmen setelah perubahan seperti pemformatan nama atau penambahan kredit.

**Revisi dan pendapat kedua**

- **[Revisi selektif](#choose-a-reviewer-or-check-an-existing-draft)** · Disempurnakan dan Kualitas terbaik dapat otomatis merevisi baris bertanda sebelum menyimpan. SubNyx mempertahankan draf jika revisi menghilangkan detail yang dilindungi.
- **[Peninjau terpisah](#choose-a-reviewer-or-check-an-existing-draft)** · Pilih layanan atau model lain untuk revisi selektif. SubNyx memerlukan persetujuan tegas Anda untuk mengirim teks asli dan draf ke sana.
- **[Batasi revisi selektif](#choose-a-reviewer-or-check-an-existing-draft)** · Batasi jumlah total tinjauan segmen, termasuk pemeriksaan ulang yang lebih ketat. SubNyx mengingat pemakaian saat Anda melanjutkan.
- **[Pendapat kedua dengan Kualitas terbaik](#fast-balanced-refined-and-best-quality)** · Setelah menyimpan, Kualitas terbaik eksperimental mengirim segmen berisiko lebih tinggi ke OpenRouter untuk tinjauan berbayar. Jika bahasa sumber tidak bisa ditentukan, semua segmen yang memenuhi syarat dikirim.
- **[Tinjauan lengkap](#fast-balanced-refined-and-best-quality)** · Minta pendapat berbayar OpenRouter atas tiap segmen yang memenuhi syarat dengan preset apa pun. Dengan Kualitas terbaik, Anda mendapat satu tinjauan yang lebih mendalam.
- **[Model pemberi pendapat kedua](#fast-balanced-refined-and-best-quality)** · Pilih peninjau OpenRouter untuk Kualitas terbaik atau Tinjauan lengkap. Untuk Kualitas terbaik, Anda juga dapat mengatur tingkat penalaran dalam file konfigurasi.
- **[Tinjau draf yang ada](#choose-a-reviewer-or-check-an-existing-draft)** · Kirim segmen bertanda, suatu rentang, atau semua segmen yang memenuhi syarat ke OpenRouter untuk tinjauan berbayar beserta dialog sumber di sekitarnya.
- **[Anggaran dan pemakaian tinjauan](#choose-a-reviewer-or-check-an-existing-draft)** · Tetapkan batas permintaan dan perkiraan alokasi token per pasangan file. Pemakaian terakumulasi antarsesi. Jika perlu, berhenti setelah permintaan saat ini.
- **[Lanjutkan tinjauan yang terhambat](#choose-a-reviewer-or-check-an-existing-draft)** · Periksa ulang balasan tersimpan secara lokal atau hapus status penolakan setelah menyelesaikan masalah saldo, login, atau batas laju. Keduanya tidak mengirim ulang teks.
- **[Tinjau dengan agen sendiri](#decide-which-suggestions-to-keep)** · Salin hingga sepuluh segmen asli dan terjemahannya ke agen Anda, lalu tempel balasan JSON ke SubNyx untuk divalidasi.
- **[Tinjau saran saat pemutaran](#decide-which-suggestions-to-keep)** · Jeda untuk membandingkan saran dengan adegan, lompat ke segmen berikutnya yang belum selesai, atau pratinjau salinan yang disetujui.
- **[Koreksi terkait](#decide-which-suggestions-to-keep)** · Bila saran memindahkan kata antarsegmen, terima atau tolak perubahan terkait sekaligus agar frasa tidak hilang atau terulang.
- **[Saran yang belum pasti](#decide-which-suggestions-to-keep)** · Periksa segmen yang bukti kesalahannya kurang jelas bagi peninjau. SubNyx mempertahankan draf segmen tersebut.
- **[Simpan keputusan tinjauan](#decide-which-suggestions-to-keep)** · Baca tiap penjelasan lalu terima atau tolak usulan suntingan. Buka kembali file yang sama untuk melanjutkan dan simpan perubahan yang diterima dalam file subtitle terpisah.

</details>

<details>
<summary><strong>Pemulihan, otomatisasi, dan penyiapan · 32</strong></summary>

**Pemeriksaan balasan, percobaan ulang, dan penerjemah cadangan**

- **[Tolak ID segmen tak dikenal](#when-a-reply-skips-a-line)** · Bila balasan memuat ID tak dikenal, SubNyx bisa mendeteksinya sebelum menyusun ulang file agar teks tidak dipasangkan berdasarkan posisi.
- **[Atasi kegagalan satu kelompok](#when-a-reply-skips-a-line)** · SubNyx dapat menjelaskan kesalahan saat mencoba lagi atau memecah permintaan yang gagal. Baris yang belum selesai bisa tetap memuat teks asli dan peringatan.
- **[Penyesuaian laju otomatis](#when-a-job-goes-wrong)** · Saat layanan yang didukung membatasi permintaan, SubNyx menunggu, mengurangi pemrosesan paralel, lalu meningkatkannya bertahap saat permintaan berhasil.
- **[Penerjemah cadangan](#compare-translators-and-choose-backups)** · Atur urutan layanan cadangan dan periksa penyedia mana yang benar-benar menerima dialog jika layanan pertama gagal.

**Tugas dan pemulihan**

- **[Pratinjau draf](#job-history-reports-and-benchmarks)** · Lihat baris asli terbaru di samping draf terjemahan tiap kali satu kelompok selesai, sebelum pemeriksaan akhir.
- **[Hentikan dengan aman atau paksa berhenti](#job-history-reports-and-benchmarks)** · Jeda dan lanjutkan tugas, tunggu permintaan saat ini selesai sebelum berhenti, atau paksa berhenti jika macet.
- **[Jumlah percobaan ulang](#when-a-reply-skips-a-line)** · Jika tersedia, detail tugas menampilkan hitungan terpisah untuk percobaan ulang jaringan, pengulangan kelompok, dan pemecahan kelompok.
- **[Temukan hasil sebelumnya](#job-history-reports-and-benchmarks)** · Cari tugas menurut nama file atau status, periksa lokasi hasil tiap episode, lalu arsipkan atau pulihkan tugas yang selesai.
- **[Periksa tugas terputus saat mulai ulang](#resume-a-season-or-retry-selected-files)** · Ketika dibuka kembali, SubNyx mencari hasil tersimpan tanpa otomatis mengirim ulang permintaan terjemahan.
- **[Lanjutkan per bahasa](#when-a-job-goes-wrong)** · Dengan titik simpan aktif, lanjutkan tiap bahasa sasaran dari progres tersimpan yang kompatibel untuk masukan dan setelan yang sama.
- **[Coba lagi tugas yang terputus](#resume-a-season-or-retry-selected-files)** · Saat Anda memilih Coba lagi, SubNyx memeriksa terjemahan selesai yang aman digunakan kembali sebelum mengirim pekerjaan berikutnya.
- **[Lanjutkan satu musim atau ulangi file terpilih](#resume-a-season-or-retry-selected-files)** · Gunakan ID proses sebelumnya untuk episode yang belum selesai atau ulangi hanya file terpilih yang gagal atau membutuhkan OCR.
- **[Ulangi tugas yang selesai](#resume-a-season-or-retry-selected-files)** · Mulai terjemahan terpisah dengan setelan keluaran asli dari tugas yang selesai.
- **[Pulihkan hasil yang gagal disimpan](#when-a-job-goes-wrong)** · Jika penyimpanan satu file gagal, cocokkan salinan pemulihan dengan episode dan trek sebelum menyimpannya tanpa menerjemahkan ulang.

**Laporan, agen, dan otomatisasi**

- **[Laporan segmen dan tugas](#job-history-reports-and-benchmarks)** · Ekspor waktu, sumber, terjemahan, dan tingkat peringatan per segmen dalam CSV atau simpan ringkasan tugas JSON berisi lokasi file dan bahasa.
- **[Laporan folder](#job-history-reports-and-benchmarks)** · Filter laporan HTML menurut status atau buka CSV tugas pendamping untuk membandingkan hasil antarfile.
- **[Folder laporan dan progres](#job-history-reports-and-benchmarks)** · Pilih lokasi terpisah untuk laporan dan file progres sementara terjemahan tetap di samping sumber.
- **[Menu terminal dan skrip](#use-subnyx-with-an-ai-agent)** · Gunakan pilihan bernomor untuk satu file atau trek video, atau buat skrip CLI untuk mengulang penerjemahan lintas folder.
- **[Otomatisasi JSON dan MCP](#use-subnyx-with-an-ai-agent)** · Izinkan agen memeriksa file, membuat perkiraan, memulai tugas, memantau progres, dan mengambil laporan melalui perintah terstruktur atau 23 alat MCP.
- **[Lacak tugas otomatis](#reconnect-to-an-automated-job)** · Gunakan kunci pengajuan yang sama untuk permintaan mulai yang identik dan sambungkan kembali dengan ID tugas jika koneksi putus.
- **[Pratinjau suntingan agen](#reconnect-to-an-automated-job)** · Periksa hasil pencocokan, lalu gunakan ID pratinjau yang diterima untuk menerapkan perubahan ke file terpisah.
- **[Tolok ukur koreksi tersimpan](#job-history-reports-and-benchmarks)** · Bandingkan hasil dengan catatan koreksi Anda melalui CLI tolok ukur dan gunakan kembali penilaian dalam cache.

**Antarmuka, penyiapan, dan dukungan**

- **[Sepuluh bahasa antarmuka](#more-help)** · Ganti bahasa tanpa mengubah setelan terjemahan. Bahasa Arab dan Persia menggunakan tata letak kanan ke kiri.
- **[Navigasi papan ketik](WEB_GUI_GUIDE.md#accessibility-and-keyboard-use)** · Langsung ke konten utama, pindah antarkontrol dengan papan ketik, dan baca ringkasan kesalahan dalam bentuk teks.
- **[Bantuan yang bisa ditelusuri](#more-help)** · Cari fitur di Bantuan dan langsung buka kontrolnya bila tersedia.
- **[Instalasi dan perbaikan Windows](#install)** · Siapkan Python, alat media, dan OCR Inggris sekaligus. Jalankan ulang penginstal untuk memperbaiki atau menghapus SubNyx. Preferensi dan riwayat dipertahankan secara bawaan.
- **[Periksa dan perbaiki dependensi](#settings-tools-and-support)** · Kenali alat yang belum ada seperti FFmpeg atau MKVToolNix, pasang jika didukung, atau lihat perintah untuk sistem Anda.
- **[Siapkan OCR luring](#settings-tools-and-support)** · Unduh file bahasa terverifikasi sebelum bekerja luring. Kelola instalasi OCR Windows secara terpisah.
- **[Pindahkan setelan bawaan tugas](#settings-tools-and-support)** · Sesuaikan preferensi untuk satu tugas atau pindahkan ke komputer lain sebagai JSON tanpa memindahkan atau mengganti kunci tersimpan.
- **[Pemulihan setelan](#settings-tools-and-support)** · SubNyx dapat memperbarui setelan lama dan memulihkan cadangan yang valid bila file saat ini tak terbaca.
- **[Bersihkan penyimpanan dan riwayat](#settings-tools-and-support)** · Periksa pemakaian disk, bersihkan cache yang boleh dihapus, log lama, dan file sementara, lalu pangkas riwayat tugas tanpa menghapus subtitle yang selesai.
- **[Telusuri kegagalan tanpa mengirim dialog](#trace-a-failed-job)** · Gunakan ID dukungan untuk menemukan entri log lokal. Pratinjau ZIP dukungan yang tidak menyertakan teks subtitle dan kunci.

</details>

[Lihat cara kerja Tinjauan Langsung](#live-review) · [Referensi fitur dan perintah](FEATURES.md) · [Panduan untuk agen AI](AGENT_INTEGRATION.md)

<a name="live-review"></a>

## Tinjauan Langsung

**Tonton adegan dan langsung perbaiki baris yang salah.** Aktifkan **Gulir otomatis** agar daftar mengikuti baris yang sedang diputar. Klik baris untuk melompat ke momen itu dan menjeda video. Bandingkan teks asli dengan terjemahan, lalu pilih **Terapkan perubahan** agar perubahan langsung terlihat. **Simpan subtitel** menyimpan salinan terpisah.

https://github.com/user-attachments/assets/79b333c4-a641-40e0-b898-8b0f406c9610

[Unduh video Tinjauan Langsung (MP4, 14,8 detik)](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest/download/Live-Review.mp4) · [Pemutaran, penyuntingan, dan pemulihan](#video-playback-and-track-matching)

**Coba sendiri adegan Beacon.** Buka [Beacon.mp4](../examples/beacon/Beacon.mp4), pilih [Beacon.ar.srt](../examples/beacon/Beacon.ar.srt) (terjemahan bahasa Arab) untuk disunting dan [Beacon.en.srt](../examples/beacon/Beacon.en.srt) sebagai pembanding. Sunting segmen 2 lalu simpan salinan. Untuk membandingkan posisi tulisan, putar adegan dengan [Beacon.en.ass](../examples/beacon/Beacon.en.ass) lalu [Beacon.ar.ass](../examples/beacon/Beacon.ar.ass).

**Tinjauan Langsung.** Cuplikan singkat ini menampilkan teks bahasa Inggris dan terjemahan bahasa Indonesia yang bisa disunting.

![Ran di pemutar, dialog bahasa Inggris, terjemahan bahasa Indonesia, dan baris yang dipilih](../assets/nyx/live-review-id.png)

<a name="how-a-subtitle-becomes-a-translation"></a>

## Cara SubNyx menerjemahkan subtitle

Di episode 1223 *Detective Conan*, Ran menyadari ponselnya tertinggal di kamar. Ikuti alur segmen **312** dari trek bahasa Inggris hingga tersimpan sebagai subtitle bahasa Indonesia. **“Aduh! Ponselku tertinggal di kamar!”**

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/cue-timeline-id-mobile.png"><img src="../assets/nyx/cue-timeline-id.png" width="1400" alt="Segmen 312. Ran berkata “Oh, no! I left my phone in the room!” Terjemahan “Aduh! Ponselku tertinggal di kamar!” mempertahankan durasi asli 3,75 detik dan gaya DCMain."></picture></p>

Agen menerima dialog Ran, label penuturnya, dan ID `312`. SubNyx memakai ID itu untuk menempatkan kembali terjemahan bahasa Indonesia pada peristiwa yang sama dengan waktu dan gaya `DCMain` asli. Jika **Cerdas** aktif, permintaan juga dapat menyertakan baris di sekitarnya. Beberapa segmen memerlukan penanda format yang dilindungi.

<details>
<summary>Lihat cara permintaan menyajikan baris ini</summary>

SubNyx 0.22.0 menyiapkan bagian dialog ini secara lokal. Permintaan lengkap juga berisi petunjuk. Untuk contoh ini, agen Codex mengirim terjemahannya melalui SubNyx. [Pelajari isi prompt](TRANSLATION_PROMPT.md)

```json
[{"id": "312", "text": "Oh, no! I left my phone in the room!", "speaker": "RAN"}]
```

</details>

<details>
<summary><strong>Ikuti alur lengkap dan periksa peristiwa ASS</strong></summary>

![SubNyx membaca subtitle, memisahkan dialog, menerjemahkan per kelompok, memeriksa balasan, menyusun ulang file, lalu membukanya untuk ditinjau](../assets/nyx/workflow-id.png)

![Dialog Ran “Oh, no! I left my phone in the room!” menjadi “Aduh! Ponselku tertinggal di kamar!” dengan waktu dan gaya ASS yang sama.](../assets/nyx/parse-id.png)

</details>

<a name="what-happens-to-a-sign"></a>

<a name="how-do-i-translate-anime-ass-subtitles-and-keep-signs-in-place"></a>

### Bagaimana cara menerjemahkan subtitle ASS anime tanpa menggeser tulisan di layar?

Buka file ASS atau pilih trek ASS dalam video. SubNyx menerjemahkan teks lalu menyimpan file ASS dengan waktu, gaya, dan posisi asli. Pada **00:42.60** di episode 1223 *Detective Conan*, tiga label tetap berada di surat sementara dialog Ran muncul di bawah layar.

<p align="center"><picture><source media="(max-width: 620px)" srcset="../assets/nyx/sign-comparison-id-mobile.png"><img src="../assets/nyx/sign-comparison-id.png" width="1400" alt="Trek bahasa Inggris dan Indonesia pada bingkai yang sama. ATTORNEY dan PENGACARA berada di samping teks Jepang. Nama yang diterjemahkan tetap miring di bawah tanda tangan."></picture></p>

Perhatikan **ATTORNEY** dan **PENGACARA**. Kedua kata berakhir di titik yang sama di samping teks Jepang. Nama di bawah tanda tangan tetap berwarna biru dengan kemiringan yang sama. SubNyx mempertahankan posisi dan gaya tiap label secara terpisah dari dialog.

<a name="how-subnyx-protects-subtitle-formatting"></a>

### Cara SubNyx melindungi format subtitle

SubNyx menjaga struktur file di komputer Anda. Misalnya, trek WebVTT bisa berisi ID segmen, tag suara, gaya, dan catatan. Penerjemah mengolah dialognya. Bila tag atau pergantian baris harus ikut bersama kalimat, SubNyx bisa menggantinya dengan penanda dan memeriksa posisi penanda dalam balasan. Penanda yang hilang menandakan masalah format meskipun kalimatnya enak dibaca.

Gambar ASS bisa berisi koordinat alih-alih kata. SubNyx mempertahankan gambar dan memperingatkan Anda tentang peristiwa campuran yang mungkin masih memuat dialog yang belum diterjemahkan. Periksa hasil akhir di pemutar dengan fon yang sesuai.

<a name="italics-and-other-inline-styles"></a>

### Huruf miring dan gaya lain dalam baris

Di **Pengaturan lanjutan → Gaya dan diksi**, **Hapus** adalah setelan bawaan instalasi baru untuk semua bahasa. Opsi ini menghapus format tebal, miring, garis bawah, dan coret yang aman dihapus dari dialog. **Pertahankan** mempertahankan proses pemformatan. **Otomatis** mempertimbangkan aksara sasaran dan risiko pemenggalan di tengah kata. Pilihan ini terpisah dari kualitas dan konteks Cerdas. Gaya dasar bisa tetap miring dan efek kompleks tetap dilindungi.

<a name="names-text-direction-and-credits"></a>

### Nama, arah teks, dan kredit

Di **Gaya dan diksi**, pilih tampilan nama tokoh. Minta model yang kompatibel memakai tanda kurung atau kutip, format hanya nama yang disetujui secara lokal, atau nonaktifkan tanda pengapit. Untuk subtitle kanan ke kiri, periksa arah otomatis ASS dan tanda baca di pemutar. Terjemahan baru diawali `Translated by SubNyx` selama tiga detik. Tambahkan kontributor untuk tugas ini agar namanya muncul di bawah kredit pada segmen yang sama. Misalnya, `--translator-note-text "Alex"` menambahkan `Contributor — Alex`. Hanya terjemahan langsung lewat CLI dengan `--translator-note off` yang menyembunyikan kredit pada proses tersebut.

ASS, SSA, dan WebVTT juga memuat pengenal SubNyx dalam komentar. SRT menggunakan segmen biasa dengan waktu tampil. Editor atau konversi format bisa menghapus atribusi. Label khusus lama dan setelan tersimpan yang dulu menyembunyikan kredit tidak lagi mengatur ekspor baru.

Di ASS/SSA, SubNyx hanya mengatur kredit pembuka baru menjadi 70% dari ukuran fon gaya `Default`. Gaya bersama tidak berubah. Di WebVTT, kredit muncul pada 70% ukuran normal di pemutar yang mendukung gaya segmen. Gaya kredit SRT tidak berubah.

<a name="how-smart-context-works"></a>

## Cara kerja konteks Cerdas

Buka **Pengaturan lanjutan → Konteks dan memori → Konteks yang dilihat penerjemah**. Di episode 15 *Let This Grieving Soul Retire!*, Krai berkata, “I didn’t know sand rabbits could get that big.” Dua peristiwa `Top` muncul sebelum Sitri menjawab, “Well, they are monsters.” Untuk memahami rujukan “they”, ada baiknya melihat dialog tiga segmen sebelumnya, sekalipun balasan itu mengawali kelompok baru.

| Setelan | Yang dapat disertakan dalam satu kelompok | Maksimum kelompok paralel per file |
| --- | --- | ---: |
| **Tidak ada** | Tanpa dialog sekitar otomatis atau riwayat terjemahan. Catatan khusus, entri glosarium, dan petunjuk penutur tetap bisa digunakan. | 4 |
| **Sekitar lines** | Dialog asli hingga tiga segmen sebelum dan sesudahnya, beserta label penutur jika ada. Cocok untuk percakapan singkat. | 2 |
| **Cerdas** | Dialog sekitar ditambah baris sumber terbaru yang dipasangkan dengan terjemahan tahap pertama yang diterima dari file ini. | 1 |
| **Lengkap** | Cerdas dengan cakupan sumber lebih luas bila ruang cukup. Coba jika balasan mengacu pada beberapa baris sebelumnya. | 1 |

Setelan penyedia dan tugas bisa menurunkan batas tersebut. Opsi Free hanya mengirim dialog. DeepL memiliki opsi Sekitar terpisah untuk dialog sumber di sekitarnya. Keduanya tidak memakai riwayat Cerdas atau instruksi tentang tokoh.

**Cara Cerdas mengisi permintaan.** Kelompok pertama belum punya terjemahan sebelumnya. Saat SubNyx menerima kelompok secara berurutan, pasangan terbaru disimpan dengan mengutamakan kemunculan terakhir baris sumber berulang. Hasil ini masih berupa draf yang mungkin perlu dikoreksi manusia.

1. SubNyx memuat lebih dulu istilah glosarium yang cocok dan disetujui, lalu memperhitungkan gaya, judul, dan catatan. Letakkan fakta penting di awal **Catatan untuk penerjemah** atau file teks. Catatan panjang bisa dipangkas. Jika istilah yang cocok saja sudah melampaui batas, naikkan **Batas ukuran konteks** atau kurangi ukuran kelompok.
2. SubNyx menyisihkan ruang untuk pasangan terbaru yang muat, lalu menambahkan segmen sumber sekitar mulai dari yang terdekat. Pada **200 token atau kurang**, satu segmen sekitar diprioritaskan jika muat.
3. Jika ringkasan aktif, hingga tiga ringkasan terbaru didahulukan dari pasangan lama. Lengkap mencoba menambahkan satu lapis dialog sumber lagi sebelum pasangan lama, lalu memperluas cakupan jika masih ada ruang.

Alokasi konteks awal **sekitar 800 token per permintaan** dan bisa diatur dari 100 hingga 20.000. Alokasi besar dapat mengulang banyak teks di beberapa permintaan. Periksa **Data yang dikirim → Perincian transfer** sebelum memulai, terutama jika Anda mengaktifkan judul, genre, dan alur dari file `.nfo` di samping video.

Laporan penggunaan konteks menunjukkan berapa banyak dialog yang muat serta pasangan terbaru yang terlewat. Periksa sebelum menaikkan batas.

<a name="give-the-translator-the-story-behind-the-dialogue"></a>

### Beri penerjemah latar cerita di balik dialog

Seorang tokoh memanggil orang lain “Kapten” pada adegan pertama. Mungkin belum ada dialog yang menjelaskan siapa dia. Di **Terjemahkan → Pengaturan lanjutan → Konteks dan memori**, masukkan **One Piece** pada **Nama serial atau film**. Di **Catatan untuk penerjemah**, Anda bisa menulis seperti ini.

> Luffy memimpin Bajak Laut Topi Jerami. Ketika awak kapal memanggilnya “Kapten”, yang mereka maksud adalah jabatannya di kapal. Gunakan nama awak secara konsisten.

Anda sendiri yang memberikan fakta ini. Memasukkan judul saja tidak otomatis mengambil sinopsis. Ketik catatan, muat file teks atau Markdown, atau simpan latar yang sering dipakai di **Konteks proyek**. Dahulukan detail terpenting. Model yang kompatibel bisa memakainya sejak kelompok pertama, meskipun riwayat dialog otomatis nonaktif.

<a name="read-a-synopsis-from-a-local-media-file"></a>

### Baca sinopsis dari file media lokal

Jika Kodi atau Jellyfin sudah menyimpan file `.nfo` di samping video, aktifkan **Baca judul, genre, dan sinopsis** untuk menggunakannya. Opsi ini awalnya nonaktif. SubNyx membaca file secara lokal. Detail terpilih kemudian bisa dikirim ke layanan terjemahan sebagai konteks. Periksa **Data yang dikirim → Perincian transfer** sebelum memulai.

<a name="carry-the-story-across-batches"></a>

### Jaga kesinambungan cerita antarkelompok

Dengan **Cerdas** atau **Lengkap**, aktifkan **Ringkasan cerita berjalan** agar model yang mendukungnya dapat mengembalikan ringkasan singkat bersama terjemahan tiap kelompok. Seiring berjalannya episode, SubNyx dapat menyertakan hingga tiga ringkasan terbaru bila muat. Proses ini berjalan selama penerjemahan, memakai token tambahan, dan ringkasan yang salah bisa memengaruhi baris berikutnya. Cantumkan fakta yang sudah pasti dalam catatan.

<a name="keep-a-series-consistent"></a>

## Jaga konsistensi serial

Di **Proyek**, buat proyek atau buka folder `.nyx-project`. Atur bahasa, setelan bawaan, dan konteks bersama, lalu pilih **Gunakan di Ruang kerja**. Anda bisa menyesuaikan tugas saat ini tanpa mengubah setelan bawaan proyek.

<a name="manage-and-recover-a-project"></a>

### Kelola dan pulihkan proyek

Gandakan proyek sebelum mencoba setelan bawaan lain. Arsipkan proyek selesai agar tidak muncul di pekerjaan aktif. Jika proyek tidak bisa dibuka, gunakan **Project Doctor** untuk memeriksa file dan basis datanya. Cadangan yang valid dapat memulihkan file setelan, tokoh, atau glosarium yang rusak. Simpan cadangan terpisah sebelum memindahkan proyek.

<a name="cast-lists-and-speaker-labels"></a>

### Daftar tokoh dan label penutur

Di **Nama dan tokoh → Daftar tokoh proyek**, masukkan nama dan alias atau muat file JSON tokoh. Gunakan `unknown` jika ragu. **Pratinjau perubahan** menampilkan penambahan dan penghapusan. **Terapkan ke proyek ini** mengganti daftar tersimpan. Untuk satu file, gunakan **Konteks dan memori → Daftar tokoh** atau muat JSON atau CSV di sana.

![Konteks Cerdas, judul serial, dan tiga tokoh yang dimasukkan manual untuk episode 15](../assets/nyx/context-id.png)

*Kami memasukkan Krai, Tino, dan Liz secara manual untuk file ini. Biarkan informasi yang belum pasti berstatus tidak diketahui.*

SubNyx dapat membaca nama penutur dari ASS dan WebVTT. Untuk SRT, masukkan hanya nama yang sudah pasti di **Penutur yang dikenal dalam SRT ini**. SubNyx bisa memisahkan label penutur terkonfirmasi di awal dialog. Dalam adegan ponsel, `RAN` menunjukkan siapa yang bicara. Perlu petunjuk lain untuk mengenali lawan bicara. Kosongkan kolom SRT agar label tetap dalam dialog.

Untuk [bahasa sasaran yang didukung](PROJECT_CAST.md), kecocokan daftar tokoh bisa memberi informasi gender tentang penutur atau orang yang disebut. Entri yang tidak diketahui tidak memberi petunjuk gender. Daftar adegan opsional menyertakan tokoh yang cocok dan berbicara atau disebut dalam kelompok atau dua segmen di sekitarnya.

<a name="build-a-cast-list-from-subtitles"></a>

### Buat daftar tokoh dari subtitle

Mulai dengan draf lokal berisi nama berawalan huruf kapital yang berulang. Periksa tiap calon nama dan gabungkan alias orang yang sama. Gender awalnya tidak diketahui. Jika meminta saran AI, tetapkan dahulu batas pengeluaran dan tinjau cuplikan subtitle yang mungkin dikirim keluar komputer. Periksa sendiri usulannya. Pratinjau perubahan sebelum mengganti daftar proyek.

<a name="who-speaks-and-who-is-listening"></a>

### Siapa yang bicara dan siapa yang mendengarkan

Dua baris berawalan tanda pisah dalam satu segmen dapat mewakili dua penutur. SubNyx bisa memberi tahu model yang kompatibel berapa giliran bicara yang ditemukan. Untuk sebagian percakapan Inggris yang diterjemahkan ke Arab, sapaan yang diikuti pergantian penutur juga memberi petunjuk tentang lawan bicara. Kecocokan daftar tokoh saja tidak cukup untuk memastikan siapa yang disapa.

<a name="glossary-series-memory-and-translation-memory"></a>

### Glosarium, memori serial, dan memori terjemahan

Saat mengimpor memori terjemahan, periksa proyek dan pasangan bahasa di pratinjau. File dua kolom memakai bahasa sumber dan satu bahasa sasaran proyek. Untuk beberapa sasaran, sertakan kolom `target_language` pada tiap baris.

- **Istilah → Glosarium → Tambah entri**. Masukkan teks sumber, terjemahan pilihan, dan pasangan bahasa. Atur ke **Disetujui** lalu simpan. Entri yang cocok memandu model dan pemeriksaan saat peninjauan. Anda bisa [membatasi entri pada rentang segmen](SOURCE_EVIDENCE.md) bila hanya berlaku untuk satu adegan.
- **Saran glosarium setelah tugas selesai**. **Di komputer ini** mencari istilah berulang secara lokal. **Dengan AI** menambahkan satu permintaan analisis per sasaran. Model yang mendukungnya juga bisa mengusulkan istilah saat menerjemahkan tiap kelompok dengan tambahan token keluaran. Tinjau usulan sebelum menyetujuinya.
- **Periksa ejaan dalam konteks**. Buka sumber dan terjemahan di **Tinjauan Langsung → Teks saja**. Pilih glosarium yang cocok jika ada beberapa. Periksa contoh dan kode bahasa, lalu sunting dan setujui ejaan atau tolak usulan. Pilih glosarium itu untuk tugas mendatang. Persetujuan tidak mengubah subtitle saat ini.
- **Memori terjemahan**. Setujui terjemahan lengkap agar bisa dipakai kembali jika sumber yang dinormalisasi, pasangan bahasa, dan konteks sekitar cocok. Entri tanpa konteks tetap berupa saran. Untuk tugas terpisah dalam satu musim, aktifkan **Memori serial** dan gunakan judul serial yang sama agar tokoh, istilah yang disetujui, dan memori bisa dipakai bersama secara lokal. Terjemahan glosarium tetap khusus untuk tiap pasangan bahasa.

<a name="choose-where-a-term-applies"></a>

### Tentukan cakupan istilah

Satu kata bisa menjadi nama di satu adegan dan kata benda umum di adegan berikutnya. Batasi terjemahan tersebut pada rentang segmen yang sesuai di JSON glosarium. Untuk terjemahan regional, periksa juga pasangan bahasa. Tinjau alias sebelum menyetujui entri dengan ejaan sama.

Gunakan bagian istilah proyek untuk mempratinjau impor CSV, JSON, atau TMX dan memilih konflik yang akan dilewati atau ditimpa. Hanya entri glosarium kompatibel tanpa alias yang dapat digabungkan. Terjemahan yang dipilih pertama dipakai, jadi periksa urutannya.

<a name="reuse-a-line-or-compare-similar-wording"></a>

### Gunakan kembali baris atau bandingkan susunan kata serupa

Balasan singkat bisa berbeda makna di dua adegan. Penggunaan ulang memori otomatis memerlukan entri yang disetujui serta kecocokan sumber yang dinormalisasi, pasangan bahasa, dan konteks sekitar. Dalam satu adegan, SubNyx juga bisa menghindari penerjemahan ganda untuk percakapan identik bila petunjuk terkait selaras.

Jika hampir cocok, periksa perbedaan angka, kapitalisasi, atau negasi sebelum menyalin. Indeks pencarian mempercepat penelusuran memori SQLite lokal yang besar. Mengubah sumber atau bahasa entri tersimpan membuatnya hanya tersedia sebagai saran.

<a name="share-terminology-across-episodes"></a>

<a name="how-do-i-keep-character-names-consistent-across-a-season"></a>

### Bagaimana cara menjaga konsistensi nama tokoh sepanjang musim?

Gunakan judul serial yang sama untuk semua episode dan aktifkan **Memori serial**. Tambahkan tokoh ke daftar Anda. Pada 0.22.0, saran glosarium menunggu tinjauan Anda setelah tiap tugas. Setujui ejaan yang diinginkan, lalu pilih glosarium itu untuk episode berikutnya.

Pratinjau pembaruan tokoh dan impor atau ekspor istilah yang disetujui per pasangan bahasa. Untuk istilah lama tanpa label bahasa, pilih pasangannya sebelum menyalin. Persetujuan sebelumnya tetap berlaku. File memori yang dipilih untuk satu tugas diutamakan daripada memori serial, dan entri glosarium tugas yang cocok didahulukan dari istilah bersama.

<a name="check-a-season-for-inconsistencies"></a>

### Periksa inkonsistensi sepanjang musim

Jalankan pencarian istilah lokal satu musim untuk mengumpulkan nama berulang lalu setujui ejaan pilihan. Setelah menerjemahkan, jalankan audit konsistensi proyek untuk menemukan istilah yang terlewat atau baris yang belum diterjemahkan. Periksa dialog sekitar sebelum menerapkan koreksi ke salinan terpisah.

Filter berdasarkan file atau teks. Jika dua ejaan memang disengaja, catat sebagai variasi yang diterima atau abaikan peringatan. Jika benar ada kesalahan, periksa segmen bertanda. SubNyx memverifikasi file yang diaudit sebelum menulis salinan terkoreksi.

<a name="fast-balanced-refined-and-best-quality"></a>

## Cepat, Seimbang, Disempurnakan, dan Kualitas terbaik

Mulai dengan **Terjemahkan → Kualitas → Seimbang** untuk satu episode. Jika perlu draf cepat guna mencari dialog yang hilang setelah OCR, coba **Cepat**. Preset mengubah cara SubNyx mengelompokkan dialog, informasi yang dilihat penerjemah AI yang kompatibel, dan cara SubNyx memeriksa draf.

| Preset | Token per kelompok¹ | Konteks | Pemeriksaan lokal | Kapan digunakan |
| --- | ---: | --- | --- | --- |
| **Cepat** | 1.500 | Tidak ada | Longgar | Pembacaan awal file panjang. Kelompok besar dapat mengurangi jumlah permintaan dan pengulangan instruksi. |
| **Seimbang** | 900 | Cerdas | Normal | Dialog sehari-hari. Balasan di awal kelompok masih bisa mengacu pada pertanyaan sebelumnya. |
| **Disempurnakan** | 600 | Cerdas | Profesional | Pemeriksaan lebih teliti sebelum menyunting. SubNyx bisa meminta revisi segmen bertanda dan otomatis memakai revisi yang lolos pemeriksaan. Kelompok kecil dan percobaan ulang bisa lebih mahal. |
| **Kualitas terbaik (eksperimental)** | 600 | Cerdas | Profesional | Bila Anda ingin menilai pendapat kedua. Setelah Disempurnakan, SubNyx menyimpan subtitle dan mengirim teks asli serta draf segmen terpilih yang lebih berisiko ke peninjau OpenRouter. |

¹ Perkiraan alokasi dialog. Instruksi, konteks, dan balasan juga dihitung dalam pemakaian. Tabel menunjukkan setelan bawaan preset untuk model yang menerima instruksi. Periksa nilai aktual saat menggunakan proyek atau setelan tersimpan.

**Seberapa banyak yang perlu dibaca peninjau?** Kualitas terbaik mencakup semua segmen yang memenuhi syarat jika SubNyx tidak dapat memastikan bahasa sumber. **Pemeriksaan kualitas → Tinjauan lengkap** juga memilih semua segmen yang memenuhi syarat. Dengan Kualitas terbaik, Anda mendapatkan satu tinjauan lebih mendalam atas segmen itu. Preset lain memberikan tinjauan standar. Kedua opsi memerlukan kunci OpenRouter dan bisa menambah biaya meskipun memakai penerjemah lokal. Pilih model peninjau atau kosongkan untuk memakai model yang dikonfigurasi. Buka **Tinjauan** untuk menerima atau menolak saran dan menyimpan salinan terpisah. Tinjauan tambahan pun bisa melewatkan pergantian penutur atau lelucon.

![Dari bahasa Inggris ke bahasa Indonesia · OpenRouter · Seimbang](../assets/nyx/quality-id.png)

<a name="batch-size-scene-boundaries-and-speed"></a>

### Ukuran kelompok, batas adegan, dan kecepatan

Di **Pengaturan lanjutan**, Anda dapat mengubah ukuran kelompok, konteks, dan ketatnya pemeriksaan secara terpisah. Mengganti preset mempertahankan kontrol yang sudah Anda ubah.

- **Penerjemah, kecepatan, dan biaya** → **Kelompok**. **Berdasarkan adegan** memisahkan pada jeda pilihan Anda. Untuk wawancara dengan jeda panjang di antara jawaban singkat, coba **Padat** agar lebih banyak dialog tergabung sambil tetap memisahkan pada jeda panjang. **Ukuran tetap** mengabaikan jeda. Ketiganya menjaga waktu asli. Bandingkan rencana kelompok dan perkiraan biaya sebelum memulai. Percobaan ulang, perbaikan, dan sasaran tambahan bisa menaikkan total.
- **Pemeriksaan kualitas**. Pilih **Batas khusus** di **Aturan kecepatan baca** untuk menandai baris yang melampaui batas karakter atau kecepatan baca Anda. Pemeriksaan lokal tidak memakai token penyedia. Untuk revisi selektif, Anda juga bisa membatasi jumlah pemeriksaan segmen atau mengizinkan peninjau terpisah. Batas ini hanya berlaku untuk revisi selektif.

Atur jumlah kelompok paralel dan jeda antarpermintaan secara terpisah dari jumlah file yang sedang diproses. Cerdas dan Lengkap memproses kelompok secara berurutan dalam tiap file agar bisa memakai terjemahan sebelumnya.

<a name="limit-the-complete-request"></a>

### Batasi seluruh permintaan

Tetapkan `--request-token-limit` untuk memperhitungkan instruksi, konteks, dialog, ruang balasan, dan cadangan sekaligus. Bandingkan rencana kelompok yang dihasilkan sebelum menerjemahkan. Batas token per permintaan tidak membatasi tagihan satu episode.

<a name="tone-formality-and-arabic-agreement"></a>

### Nada, formalitas, dan kesesuaian tata bahasa Arab

**Gaya dan diksi**. Pilih Alami, Formal, Anime, atau Harfiah sebagai panduan gaya bahasa. Untuk Inggris ke Arab dengan penerjemah AI yang kompatibel, **Standar** menggunakan konteks, **Pemeriksaan cerdas** bisa meminta model memeriksa ulang kesesuaian yang meragukan, dan **Ketat** menambah panduan per segmen serta memakai bentuk maskulin jika gender orang belum jelas. Ketat bisa menambah banyak token masukan.

<a name="check-the-translation-before-delivery"></a>

## Periksa terjemahan sebelum diserahkan

Mulai dari teks yang hilang dan markup yang rusak. Lalu filter menurut kecepatan baca dan baris panjang. Terakhir, baca segmen yang berurutan. Sebuah baris bisa lolos semua pemeriksaan struktur tetapi menyapa orang yang salah.

- **Keterbacaan** mengukur karakter per detik (CPS), karakter per baris (CPL), dan jumlah baris. Sesuaikan batas untuk penonton. Baris panjang mungkin perlu dipenggal lebih baik atau diringkas.
- **Konsistensi** membantu menemukan nama dengan beberapa ejaan antarepisode. Periksa penutur, glosarium yang disetujui, dan konteks sebelum mengganti banyak baris sekaligus.
- **Pendapat kedua** bisa menandai draf yang lemah atau mengusulkan koreksi yang mengubah makna. Bandingkan keduanya dengan sumber, terima atau tolak saran, lalu simpan keputusan.
- **Hasil yang diserahkan** bisa mencakup subtitle bahasa sasaran, salinan dwibahasa, dan laporan tinjauan. Gunakan CSV segmen untuk menemukan peringatan tertentu, HTML untuk dibaca, dan JSON untuk otomatisasi. Jaga kerahasiaan laporan yang memuat teks subtitle.

Tetapkan batas terpisah untuk panjang baris, kecepatan baca, dan durasi. Periksa peringatan perubahan angka, bagian yang belum diterjemahkan, dan giliran bicara yang hilang. Pada baris yang memenuhi syarat, penataan ulang dapat memindahkan pemenggalan antarkata tanpa mengubah waktu segmen.

<a name="check-arabic-dialogue-in-context"></a>

### Periksa dialog Arab dalam konteks

Saat menerjemahkan Inggris ke Arab, perhatikan penutur dan percakapan sebelumnya sebelum menyimpulkan bahwa gelar, gender, atau bentuk dual salah. Peringatan nama hilang mengingatkan Anda untuk membaca baris itu tanpa mengubah draf.

Pemeriksaan opsional **Netflix Arabic** mengacu pada Arabic Timed Text Style Guide yang tersedia untuk umum. Peringatannya bisa menandai baris panjang, tanda baca, dan format penutur dalam dialog. Jika diaktifkan, fitur peringkasan dapat meminta versi lebih singkat untuk baris panjang. Periksa maknanya meskipun pengganti lolos pemeriksaan nama, angka, negasi, dan sapaan.

<a name="choose-a-reviewer-or-check-an-existing-draft"></a>

### Pilih peninjau atau periksa draf yang ada

Untuk revisi selektif, pilih peninjau dan batasi jumlah segmen yang boleh diperiksa. Peninjau terpisah bisa menerima sumber dan draf. Untuk terjemahan yang sudah ada, bandingkan dua file dalam tinjauan lalu pilih baris bertanda, rentang, atau seluruh file. Periksa tujuan, batas permintaan, dan perkiraan token sebelum mengizinkan tinjauan daring. Terima atau tolak tiap saran.

Untuk draf yang ada, pemakaian tinjauan bisa terakumulasi antarsesi. Periksa sisa jatah permintaan dan perkiraan alokasi token. Anda bisa melihat pemakaian terdahulu atau memeriksa kembali balasan tersimpan tanpa permintaan berbayar baru.

<a name="decide-which-suggestions-to-keep"></a>

### Tentukan saran yang akan dipakai

Jika peninjau memindahkan kata antarsegmen berdekatan, menerima separuh koreksi bisa membuat frasa terulang atau hilang sama sekali. Tinjau perubahan terkait bersama-sama. Jeda adegan untuk membandingkan draf, saran, dan alasannya. Anda bisa menunda baris yang meragukan, membuka kembali file yang sama, dan menyimpan perubahan yang diterima sebagai subtitle baru.

Untuk berkonsultasi dengan agen sendiri, salin hingga sepuluh baris sumber beserta terjemahannya. Periksa tujuan pengiriman. Tempel kembali balasan JSON ke SubNyx untuk validasi sebelum menentukan yang akan dipakai.

<a name="video-playback-and-track-matching"></a>

### Pemutaran video dan pencocokan trek

Pilih trek tertanam atau subtitle yang cocok di samping video, atau gunakan **Tambah subtitel** untuk membuka file terpisah. Jika satu trek memecah kalimat menjadi dua baris, nomor segmennya bisa bergeser dari trek lain. SubNyx memasangkan kedua sisi berdasarkan waktu. Tanda pisah berarti tidak ada pasangan yang meyakinkan. Periksa trek dan waktu sebelum menyunting.

SubNyx bisa menyiapkan salinan pemutaran sementara secara lokal jika diperlukan peramban. ASS dan SSA menggunakan libass untuk menampilkan teks bergaya. Fon yang hilang bisa mengubah tampilan. Baris SRT dan WebVTT yang waktunya bertumpang tindih ditumpuk sebagai teks biasa.

<a name="follow-playback-or-jump-to-a-line"></a>

### Ikuti pemutaran atau lompat ke baris tertentu

Dengan **Gulir otomatis** aktif, daftar mengikuti video dan mempertahankan segmen saat ini dalam tampilan. Klik salah satu sisi baris untuk melompat ke momen tersebut dan menjeda video. Menyunting, mencari, atau menggulir akan menjeda gulir otomatis agar baris tetap di tempatnya. Aktifkan kembali Gulir otomatis untuk mengikuti pemutaran.

<a name="apply-an-edit-and-save-a-copy"></a>

### Terapkan suntingan dan simpan salinan

Perbaiki terjemahan lalu klik **Terapkan perubahan**. Pemutar langsung menampilkan perubahan dan SubNyx menyimpan draf pemulihan lokal. Putar ulang baris itu atau gunakan **Urungkan** dan **Ulangi**. Pilih **Simpan subtitel** untuk menulis file `.reviewed` terpisah, atau **Simpan semua trek yang disunting** untuk beberapa trek. Subtitle asli dan video tetap utuh.

<a name="recover-a-review-draft"></a>

### Pulihkan draf tinjauan

Buka kembali video dan trek yang sama. Jika beberapa draf lokal cocok, periksa versi yang ingin dipulihkan. Bandingkan baris bertanda dalam draf lama dengan sumber saat ini sebelum mengonfirmasinya. Perubahan tetap dalam draf sampai Anda menyimpan salinan hasil tinjauan.

<a name="review-two-files-without-video"></a>

### Tinjau dua file tanpa video

Buka **Teks saja**, muat sumber dan terjemahannya, lalu filter menurut peringatan atau cari di kedua sisi. Perluas baris untuk melihat dialog sekitar, informasi penutur, dan istilah yang disetujui. Editor ini juga menampilkan tag yang mengatur posisi ASS atau anotasi ruby. Periksa kembali tampilan baris setelah menyunting tag. [Kontrol dan pintasan tinjauan](WEB_GUI_GUIDE.md)

<a name="fix-repeated-wording-and-check-spelling"></a>

### Perbaiki kata berulang dan periksa ejaan

Di **Teks saja**, pilih segmen tertentu, hasil filter, atau semua segmen. Masukkan pengganti atau muat preset JSON. Aturan dijalankan dari atas ke bawah. Pilih **Pratinjau perubahan**, periksa kecocokan, lalu pilih **Terapkan hasil pratinjau**. Batalkan seluruh kelompok bila perlu. Simpan aturan sebagai preset untuk episode selanjutnya.

Periksa ejaan secara lokal hingga 100 segmen sekaligus. Kamus Inggris AS sudah disertakan. Untuk bahasa lain, pilih file Hunspell `.aff` di samping `.dic` yang sesuai lalu konfirmasikan bahasanya. Muat glosarium yang disetujui dan masukkan ID segmen sumber untuk mencari kemungkinan bentuk kata.

<a name="start-with-a-file-or-a-season"></a>

## Mulai dari satu file atau satu musim

1. Di **Terjemahkan**, pilih **Berkas subtitel**, **Subtitel dalam video**, atau **Folder berisi berkas**. Pilih sumber lalu tekan **Periksa**. Untuk episode, pastikan trek terpilih berisi seluruh dialog. Trek berlabel forced mungkin hanya berisi tulisan layar.
2. Tetapkan bahasa sumber dan sasaran. Jika label trek salah, pilih trek secara manual. Untuk subtitle gambar, periksa OCR lokal dan data bahasa dahulu. Nama yang salah terbaca bisa terbawa hingga tahap akhir.
3. Pilih penerjemah dan preset kualitas. Periksa rencana kelompok serta informasi yang mungkin dikirim keluar komputer. Untuk perencanaan saja, pilih **Hanya perkirakan biaya, jangan terjemahkan**. Untuk menerjemahkan, hapus centang opsi ini dan mulai setelah memeriksa tujuan serta biaya.
4. Untuk satu musim, periksa file terpilih, subtitle yang ada, dan alasan file dilewati. Tugas folder selalu mempertahankan file yang ada. Pilih **Terjemahkan semua** untuk membuat salinan baru. Pantau tiap episode di **Tugas**. Setelah itu buka lokasi hasil yang dilaporkan SubNyx, terutama jika perlu salinan bernomor.

<a name="choose-a-track-and-read-picture-subtitles"></a>

### Pilih trek dan baca subtitle gambar

Atur **Dari** sebelum memilih trek video. **Otomatis** mencari label bahasa yang cocok dahulu, lalu mempertimbangkan trek tanpa label. Pilih sendiri nomor trek jika labelnya salah. Untuk teks yang kacau, bandingkan sampel pengodean lokal sebelum menerjemahkan.

Untuk PGS atau SUP, pilih bahasa yang terlihat pada gambar. Di **Tinjauan Langsung → Dengan video**, pilih trek gambar lalu **Jalankan OCR**. Gunakan **Masalah OCR berikutnya** dan **Periksa bitmap asli** untuk memeriksa kata meragukan. Isi segmen kosong, simpan SRT yang diperbaiki lalu gunakan sebagai sumber terjemahan.

Untuk gambar yang sulit dibaca, SubNyx dapat mencoba lagi dengan kontras dan tata letak berbeda. Pilih bahasa yang tertulis di layar, termasuk aksara Tionghoa yang benar. Gunakan kembali hasil OCR tersimpan untuk terjemahan lain atau pakai SRT yang telah dikoreksi agar kesalahan pengenalan tidak terulang.

<a name="folder-filters-and-multilingual-output"></a>

### Filter folder dan keluaran multibahasa

Pilih apakah subfolder disertakan dan kapan terjemahan yang ada dilewati. Setelah pemindaian, filter menurut status untuk melihat alasan SubNyx melewati episode. Menyembunyikan file yang dicentang tidak membatalkan pilihannya. Kembali ke **Semua status** untuk memeriksa semua pilihan.

Atur **Berkas sekaligus** ke 1–4. OCR, memori terjemahan bersama, dan beberapa penyedia memerlukan pemrosesan berurutan. Masukkan kode seperti `fr, ja` di **Bahasa sasaran lainnya**. Tiap bahasa menambah satu proses terjemahan dan file terpisah. Di **Gaya dan diksi**, tampilkan sumber di atas tiap terjemahan tanpa permintaan tambahan ke penyedia.

<a name="protect-existing-subtitles"></a>

### Lindungi subtitle yang ada

Biasanya SubNyx menulis subtitle UTF-8 di samping sumber dengan bahasa sasaran dalam nama file. Subtitle teks mempertahankan formatnya. Subtitle gambar dan mov_text yang diekstrak menggunakan SRT. Untuk tugas folder, cari salinan bernomor jika nama yang direncanakan sudah dipakai. Periksa lokasi yang ditampilkan untuk tiap sasaran sebelum membukanya.

<a name="choose-a-translation-service"></a>

## Pilih layanan terjemahan

<a name="can-i-translate-an-srt-file-into-arabic-for-free-or-offline"></a>

### Bisakah saya menerjemahkan file SRT ke bahasa Indonesia secara gratis atau offline?

Buka file SRT, pilih **Bahasa Indonesia** sebagai bahasa sasaran, lalu pilih layanan. Beberapa layanan AI daring mengenakan biaya sesuai pemakaian.

- **Free** mengirim dialog ke penerjemah daring tanpa kunci API.
- Untuk **menerjemahkan secara offline**, pasang paket Argos untuk pasangan bahasa Anda atau gunakan model yang mendukung kedua bahasa melalui Ollama atau server lokal. Unduh dahulu semua yang diperlukan. Gunakan peninjau dan penerjemah cadangan lokal atau nonaktifkan keduanya.

<a name="which-service-fits-your-project"></a>

### Layanan mana yang cocok untuk proyek Anda?

| Jika Anda ingin… | Pilih | Periksa dahulu |
| --- | --- | --- |
| Terjemahan cepat tanpa kunci | Free | Dialog dikirim daring ke Google Translate tidak resmi dan mungkin MyMemory. Instruksi prompt tidak tersedia. |
| Mengatur model dan instruksinya | OpenAI, OpenRouter, Gemini, atau endpoint yang kompatibel | Model, harga, rute host, dan layanan cadangan opsional. |
| API terjemahan langsung | DeepL, Google Cloud, Azure, atau LibreTranslate | Dukungan pasangan bahasa, tingkat akun, batas, dan status uji rute saat ini. |
| Memakai sesi agen yang ada | Codex, Hermes, atau Claude Code | Status login, kuota, dan informasi yang bisa diterima layanan agen. |
| Menerjemahkan di komputer sendiri | Pasangan Argos terpasang atau server model lokal | Periksa endpoint dan nonaktifkan cadangan eksternal, analisis AI, dan tinjauan daring. Instalasi model mungkin perlu internet. |

<a name="check-a-provider-before-translating"></a>

### Periksa penyedia sebelum menerjemahkan

Di **Penyedia**, periksa dukungan bahasa lalu pilih endpoint dan model. Simpan kunci untuk sesi ini atau gunakan brankas kredensial sistem jika didukung. Kunci tersimpan, koneksi yang berhasil, dan uji terjemahan terdahulu menunjukkan hal yang berbeda. Uji terjemahan opsional tiga segmen mengirim sampel ke penyedia dan bisa mengurangi kuota.

Untuk OpenRouter, periksa urutan host dan izin host lain untuk mengambil alih. Bila didukung, menaikkan tingkat penalaran dapat memperpanjang waktu tunggu dan menambah pemakaian berbayar. Periksa kembali harga setelah mengganti model.

<a name="compare-translators-and-choose-backups"></a>

### Bandingkan penerjemah dan pilih cadangan

Buka proyek lalu pilih **Bandingkan penerjemah**. Pilih subtitle teks, satu bahasa sasaran, dan minimal dua penyedia yang sudah dikonfigurasi. Tinjau perkiraan sebelum mengonfirmasi. Tiap penyedia menerima 3–20 segmen pertama yang sama dan bisa mengenakan biaya untuk sampel tersebut. Nilai hasilnya lalu pilih penerjemah bawaan proyek.

Di **Penerjemah, kecepatan, dan biaya**, isi **Penerjemah cadangan** dengan daftar yang dipisahkan koma. Penerjemah cadangan mungkin menerima dialog jika layanan utama gagal. **Perutean OpenRouter** mengatur host yang melayani model yang sama. Tentukan urutan host atau prioritaskan harga lebih murah atau balasan lebih cepat.

<a name="estimate-costs-and-see-what-leaves-your-computer"></a>

### Perkirakan biaya dan lihat data yang dikirim keluar komputer

**Contoh nyata perkiraan untuk 522 segmen.** Dengan Inggris → Arab, OpenRouter, Seimbang, dan Cerdas, SubNyx memperkirakan **35 kelompok tahap pertama** untuk episode 15 *Let This Grieving Soul Retire!*. Karena harga tidak diisi, biaya ditampilkan sebagai tidak diketahui. Tangkapan layar ini diambil sebelum pengiriman. Perubahan model, konteks, sasaran tambahan, atau percobaan ulang dapat mengubah total.

![Perkiraan lokal 35 kelompok untuk 522 segmen. Harga tidak diketahui dan opsi perkiraan saja dicentang.](../assets/nyx/estimate-id.png)

Buka **Data yang dikirim → Perincian transfer** untuk tiap sasaran. Dialog, ID, penanda format, metadata terpilih, dan konteks terkait bisa dikirim ke layanan yang dikonfigurasi. Tinjauan bisa mengirim sumber sekaligus draf. Video tetap di komputer. Bandingkan laporan pemakaian setelah proses selesai dengan catatan tagihan penyedia. [Kesiapan dan batas penyedia](PROVIDER_STATUS.md)

Untuk harga khusus, masukkan tarif terpisah per sejuta token masukan dan keluaran. Setelah menerjemahkan, bandingkan pemakaian tercatat dengan perkiraan dan tagihan penyedia. Jika data penggunaan tidak lengkap, sebagian biaya bisa tetap tidak diketahui.

<a name="when-a-job-goes-wrong"></a>

## Jika tugas bermasalah

| Yang terjadi | Tindakan SubNyx | Yang perlu diperiksa selanjutnya |
| --- | --- | --- |
| Subtitle tersimpan tetapi tinjauan belum selesai | SubNyx menyimpan terjemahan valid dan suntingan yang diterima. Tinjauan opsional terhenti. | Buka file tersimpan. Jika balasan hilang, periksa pemakaian penyedia sebelum meminta tinjauan lagi. |
| File selesai muncul lagi di antrean folder | Teks pendek sulit dikenali. Pemindaian dwibahasa juga harus mencocokkan baris asli dan tidak bisa memverifikasi trek tertanam atau subtitle gambar. | Periksa file tersimpan dan batalkan pilihan masukan yang sudah selesai sebelum mulai agar tidak membayar dua kali. |
| Satu terjemahan hilang | SubNyx mempertahankan balasan valid bila memungkinkan dan menargetkan ID yang hilang. Kelompok gagal bisa dipecah. | Periksa segmen belum selesai dan jumlah percobaan ulang. Panggilan berulang bisa berbayar. |
| Layanan membatasi permintaan | Rute yang didukung mengikuti jeda percobaan ulang dan mengurangi pemrosesan paralel. | Periksa kuota dan cadangan aktif sebelum mencoba lagi. Penerjemah cadangan bisa menjadi penerima lain. |
| Koneksi putus setelah pengiriman | Penyedia mungkin tetap memproses permintaan. | Periksa aktivitas penyedia sebelum mengirim ulang. Tanpa tanda terima pun biaya mungkin tetap dikenakan. |
| Anda berhenti di tengah jalan | Titik simpan yang kompatibel mempertahankan pekerjaan selesai per sasaran. | Lanjutkan dengan masukan dan setelan yang sama. Simpan progres yang tidak kompatibel dan periksa biaya sebelum memulai dari awal. |
| Terjemahan selesai tetapi lokasi tujuan tidak tersedia | Tugas satu file yang gagal mungkin memiliki salinan pemulihan terverifikasi. | Di **Tugas**, gunakan **Cari salinan yang dipulihkan** dan **Simpan salinan yang dipulihkan** sebelum **Coba lagi**. Simpan file pemulihan jika verifikasi gagal. |
| Kalimat terasa janggal | Pemeriksaan lokal mungkin menandainya atau membiarkannya. | Bandingkan sumber, OCR, penutur, istilah, draf, dan teks tersimpan. Perbaiki baris dalam tinjauan. Koreksi fakta proyek yang akan digunakan kembali hanya jika ada bukti pendukung. |

[Pemulihan dan kembali ke versi sebelumnya](ADVANCED_USAGE.md) · [Batasan yang diketahui](../KNOWN_LIMITATIONS.md) · [Diagnostik dan dukungan](DIAGNOSTICS_AND_SUPPORT.md)

<a name="when-a-reply-skips-a-line"></a>

### Jika balasan melewatkan satu baris

Bila satu kelompok kembali dengan baris hilang, tiap balasan lain tetap membawa ID sendiri. SubNyx bisa mempertahankan balasan valid, meminta ID yang hilang, dan memecah permintaan gagal menjadi kelompok lebih kecil. SubNyx juga memeriksa ID tak terduga, penanda rusak, dan komentar model yang terselip. Periksa baris belum selesai untuk mencari teks asli yang masih perlu diterjemahkan.

Periksa jumlah percobaan ulang tugas. Percobaan ulang jaringan mengulang permintaan, percobaan ulang validasi meminta balasan yang dapat digunakan, dan pemecahan membuat beberapa permintaan lebih kecil. Semuanya bisa memengaruhi tagihan.

<a name="resume-a-season-or-retry-selected-files"></a>

### Lanjutkan satu musim atau ulangi file terpilih

Setelah mulai ulang, periksa dahulu file selesai dan salinan pemulihan. Untuk tugas folder yang terputus, gunakan ID proses sebelumnya dengan masukan dan setelan yang sama. SubNyx memeriksa progres tersimpan sebelum melanjutkan. Jika hanya beberapa episode gagal, pilih file itu setelah mengatasi masalah seperti data OCR yang belum ada. Menjalankan kembali tugas selesai memulai terjemahan terpisah.

<a name="job-history-reports-and-benchmarks"></a>

### Riwayat tugas, laporan, dan tolok ukur

Saat penerjemahan berlangsung, buka tugas untuk mempratinjau draf dan memeriksa progres tiap file. Anda bisa menjeda, melanjutkan, atau menghentikan tugas. Pastikan file mana yang selesai sebelum mengulangi hanya yang gagal.

Untuk satu masukan, persentase menghitung segmen yang diterima di semua bahasa sasaran. Percobaan ulang tidak dihitung dua kali. Progres tetap di bawah 100% selama pemeriksaan kualitas dan penyimpanan, lalu mencapai 100% setelah semua hasil tersimpan tanpa segmen yang belum selesai. Tugas folder menampilkan jumlah file.

Jika peramban kehilangan koneksi, pilih **Hubungkan kembali** untuk memeriksa tugas yang sama. Jika balasan pengajuan tidak pernah tiba, buka **Tugas** dan cari tugas awal sebelum mencoba lagi. Mengabaikan peringatan membiarkan tugas yang sudah dimulai tetap berjalan di server. Mengirim ulang file bisa membuat Anda membayar dua kali.

Cari di **Tugas** menurut nama file atau filter menurut status. Perluas tugas untuk melihat file dan biayanya. Sebelum menerjemahkan, pilih laporan CSV, JSON, atau HTML jika tersedia di **Berkas keluaran**. Dalam proyek, **Bandingkan penerjemah → Matriks tolok ukur penyedia** menunjukkan permintaan, token, dan biaya yang tercatat per penyedia. Pemakaian tak diketahui tetap bisa dikenai biaya.

Untuk [tolok ukur pribadi](BENCHMARK.md) dari catatan koreksi, jalankan `subnyx benchmark verify --data FOLDER` sebelum membandingkan skor. Secara bawaan, penilaian menggunakan hasil dalam cache. Nilai `--max-usd` positif mengizinkan permintaan berbayar ke OpenRouter.

<a name="install"></a>

## Instalasi

[Yang baru di 0.22.0](../CHANGELOG.md) · **Sebelumnya bernama Nyx AI Translator.** [Lihat perubahan di 0.21.0](MIGRATION_V0.21.0.md).

Pilih `SubNyx-0.22.0-Public-Source.zip` dari [GitHub Releases](https://github.com/nawaf-ao/SubNyx-AI-Subtitle-Translator/releases/latest), bandingkan SHA-256 dengan `SHA256-DOWNLOADS.txt` di halaman itu lalu ekstrak ke folder dengan izin tulis. Instalasi memerlukan internet untuk mengunduh dependensi. [Ingin memperbarui? Buat cadangan dahulu.](#upgrade-an-existing-python-installation)

**Windows** · Klik dua kali `1 - Install SubNyx.cmd`. Penginstal memasang dependensi dan membuka antarmuka web lokal. Selanjutnya, gunakan `2 - Open SubNyx Web GUI.cmd` atau `3 - Open SubNyx CLI Menu.cmd`. Lihat [panduan cepat Windows](../WINDOWS_QUICK_START.md).

**macOS dan Linux** · Gunakan CPython 3.11–3.13 dengan `venv`. Di macOS dengan Homebrew, gunakan `brew install python@3.12` dan pakai `python3.12` sebagai pengganti `python3` di bawah. Di Debian dengan Python yang didukung, pasang `python3-venv`. Jalankan dari folder hasil ekstraksi.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade -c constraints/release.txt pip setuptools
python -m pip install -c constraints/release.txt ".[gui,ocr,agent]"
subnyx --version
subnyx-gui
```

Untuk video dan trek tertanam, tambahkan FFmpeg dan FFprobe. MKVToolNix bersifat opsional. Subtitle gambar PGS/SUP memerlukan Tesseract dan data bahasa yang sesuai untuk OCR lokal ke SRT. Instalasi lengkap Windows menyertakan alat ini dan OCR bahasa Inggris. Lihat [alat bawaan sistem](ADVANCED_USAGE.md#native-media-tools) dan [batasan platform](../KNOWN_LIMITATIONS.md).

Untuk paket Python, pilih `nyx_ai_translator-0.22.0-py3-none-any.whl` atau distribusi sumber `nyx_ai_translator-0.22.0.tar.gz`. Pasang [wheel lokal](ADVANCED_USAGE.md#install-or-repair-a-local-wheel) di lingkungan virtual. Unduh ZIP lengkap untuk mendapatkan peluncur Windows.

<a name="upgrade-an-existing-python-installation"></a>

### Perbarui instalasi Python yang ada

Perintah baru `subnyx`, `subnyx-gui`, dan `subnyx-mcp` dapat digunakan berdampingan dengan `nyx-translator`, `nyx-translator-gui`, dan `nyx-translator-mcp`. Peluncur, profil, proyek, dan riwayat yang ada tetap di tempatnya. Pertahankan nama paket Python `nyx-ai-translator` dan nama folder Anda saat ini.

**Kembali ke 0.20.4?** Pembaca lama mungkin melewatkan kredit SRT baru, terutama setelah pindah komputer. Biarkan penimpaan nonaktif, kecualikan file yang selesai, dan pratinjau kelompok sebelum mengirim apa pun. Lihat [migrasi dan pemulihan versi](MIGRATION_V0.21.0.md) untuk menghindari tagihan berulang.

Simpan draf, hentikan SubNyx, lalu cadangkan profil, proyek, subtitle, dan progres secara privat. Simpan penginstal lama. Ikuti [panduan pembaruan, perbaikan, dan pemulihan versi](ADVANCED_USAGE.md#upgrade-an-existing-python-installation) dan periksa preferensi tersimpan sebelum melanjutkan. Lihat [migrasi versi lama](MIGRATION_V0.3.1.md) dan [catatan rilis](../CHANGELOG.md).

<a name="settings-tools-and-support"></a>

### Setelan, alat, dan dukungan

Di **Pengaturan**, simpan setelan bawaan untuk tugas berikutnya. Sesuaikan satu tugas di **Terjemahkan**. Untuk memindahkan preferensi, ekspor ke file JSON baru. File ini menyertakan endpoint dan model penyedia tanpa kunci. Periksa ukuran penyimpanan sebelum membersihkan cache yang boleh dihapus.

Buka **Bantuan → Alat opsional** untuk memeriksa alat media dan mengunduh bahasa OCR sebelum bekerja luring. Di **Bantuan → Pemeriksaan sistem**, jalankan diagnostik dan tinjau isi ZIP dukungan. Pilih tujuan lalu **Ekspor paket dukungan**. ZIP tidak menyertakan teks subtitle dan kunci.

<a name="trace-a-failed-job"></a>

### Telusuri tugas yang gagal

Salin ID dukungan yang ditampilkan untuk tugas gagal agar dapat menemukan peristiwanya di log lokal. Tinjau paket dukungan sebelum membagikannya. Pisahkan laporan terjemahan karena bisa memuat dialog dan lokasi file.

<a name="use-subnyx-with-an-ai-agent"></a>

## Gunakan SubNyx dengan agen AI

Tentukan apakah agen hanya mengelola tugas atau juga menerjemahkan dialog. Jika sesi Claude Code, Codex, atau Hermes yang sudah login menjadi penerjemah, agen mengambil kelompok kecil dan mengembalikan jawaban berdasarkan ID. SubNyx memvalidasi lalu menyusun ulang subtitle. Sesi menggunakan kuota dan mengikuti kebijakan data layanan.

Berikan **[panduan penggunaan SubNyx untuk agen AI](AGENT_INTEGRATION.md)** kepada agen. Panduan mencakup CLI untuk mesin, opsi JSON, seluruh 23 alat MCP, pemeriksaan biaya dan privasi, tugas, pemulihan, serta cara memverifikasi hasil. Agen bisa mengoperasikan SubNyx meskipun layanan lain yang menerjemahkan dialog.

> Periksa trek subtitle di folder ini. Perkirakan biaya menerjemahkan dialog bahasa Inggris ke bahasa Indonesia. Tunjukkan episode yang akan dilewati, layanan yang mungkin menerima teks, biaya yang belum pasti, dan rencana file keluaran. Berhenti sebelum mengirim dialog atau mulai menerjemahkan.

Untuk menu terminal, jalankan `subnyx`. Untuk menelusuri kemampuan dalam format terbaca mesin, gunakan `subnyx agent capabilities`. Lihat [referensi perintah](../examples/COMMANDS.md), [keterampilan agen](../agent-skills/nyx-translate-subtitles/SKILL.md), dan [skema](../nyx_ai_translator/agent/schemas).

<a name="reconnect-to-an-automated-job"></a>

### Sambungkan kembali ke tugas otomatis

Simpan kunci pengajuan dan ID tugas. Jika koneksi putus, periksa tugas sebelum mengirim ulang apa pun. Gunakan kunci yang sama hanya untuk permintaan mulai yang identik. Untuk suntingan massal, pratinjau hasil pencocokan dan gunakan ID pratinjau yang diterima untuk menerapkan perubahan yang disepakati ke salinan terpisah. [Perintah dan contoh untuk agen](AGENT_INTEGRATION.md)

<a name="more-help"></a>

## Bantuan lainnya

Antarmuka web menyediakan seluruh fungsi terjemahan, peninjauan, dan pengelolaan proyek untuk pengguna umum. Buka **Bantuan → Semua fitur** untuk mencari kontrol, melihat perintah yang menyediakannya, dan mempelajari pemeriksaan keandalan otomatis di latar belakang. Antarmuka tersedia dalam bahasa Inggris, Arab, Persia, Indonesia, Prancis, Vietnam, Portugis Brasil, Denmark, Spanyol, dan Italia. Dukungan bahasa subtitle bergantung pada penerjemah pilihan Anda.

[Panduan antarmuka web](WEB_GUI_GUIDE.md) · [Penggunaan lanjutan](ADVANCED_USAGE.md) · [Catatan rilis](../CHANGELOG.md) · [Keamanan](../SECURITY.md) · [Lisensi MIT](../LICENSE) · [Pemberitahuan pihak ketiga](../THIRD_PARTY_NOTICES.md)
