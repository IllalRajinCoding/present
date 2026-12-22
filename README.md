# Pembagian Presenter & Panduan Bicara — Final Project GROUP-01 / SOC-1

Dokumen ini berisi pembagian slide untuk **5 orang presenter** beserta panduan/catatan pembaca (*talking points*) untuk **18 slide** pada [Final-Project-SOC1-Blue-Team.pptx](file:///c:/Kuliah/msib/fp/ppt/Final-Project-SOC1-Blue-Team.pptx).  
Estimasi durasi total presentasi: **12–15 menit**.

---

## Ringkasan Pembagian 5 Orang

| Presenter | NIM | Slide | Fokus Bagian | Estimasi Waktu |
|---|---|---|---|---|
| **Robbanie Hillaly Kurniadien** | `0110224189` | Slide 1 – 3 & 18 | Pembuka, Perkenalan Tim, Konteks & Penutup | ± 2,5 menit |
| **Nabib Khalish Alfayadh** | `0110224077` | Slide 4 – 6 | Metodologi, Capaian & Bukti Visual Cyber Lab | ± 2,5 menit |
| **Iqbal Dwi Kurniawan** | `0110224039` | Slide 7 – 10 | Kronologi 39 Detik, Q1–Q10, Analisis Q1–Q12 & Transisi TTX | ± 3 menit |
| **Ali Mahbub Al Huwaidi** | `0110224054` | Slide 11 – 13 | TTX Skor 891/990, Modul 1 & 2, Modul 3 (AD Lateral) | ± 3 menit |
| **Satya Fadhilah Hamdy** | `0110224137` | Slide 14 – 17 | TTX Modul 4, Sintesis & Pelajaran, Rekomendasi & Demo | ± 3 menit |

---

## Panduan Pembaca per Slide

### 1. Robbanie Hillaly Kurniadien (`0110224189`) — Slide 1, 2, 3, dan 18

- **Slide 1 — Cover**
  > *"Selamat pagi/siang Bapak/Ibu mentor serta rekan-rekan sekalian. Kami dari GROUP-01 / SOC-1 Program Keamanan Siber MSIB NF Academy akan memaparkan Final Project Blue Team dengan topik Active Directory Lateral Movement dan Credential Dumping, yang mencakup investigasi Cyber Lab SOC-1 serta simulasi Tabletop Exercise 'Malam Panjang di SOC'."*
- **Slide 2 — Tim GROUP-01 / SOC-1**
  > *"Berikut anggota tim kami: saya sendiri Robbanie Hillaly Kurniadien (0110224189), kemudian Nabib Khalish Alfayadh (0110224077), Iqbal Dwi Kurniawan (0110224039), Ali Mahbub Al Huwaidi (0110224054), dan Satya Fadhilah Hamdy (0110224137)."*
- **Slide 3 — Konteks & Ruang Lingkup**
  > *"Mengapa topik ini krusial? Di lingkungan Active Directory, satu akun dengan hak replikasi yang disalahgunakan setara dengan penguasaan seluruh kredensial domain. Karena itu, kami mengerjakan dua misi yang saling melengkapi: Misi pertama adalah Cyber Lab SOC-1 pada skenario PT Nusantara Digital Prima (IR-2026-6519) untuk rekonstruksi forensik, dan Misi kedua adalah Tabletop Exercise pada skenario PT Kirana Niaga Digital untuk melatih pengambilan keputusan saat krisis. Selanjutnya, alur kerja investigasi akan dijelaskan oleh rekan saya, Nabib."*

*(Untuk **Slide 18 — Terima Kasih**, Robbanie menutup presentasi setelah Satya selesai pada Slide 17:)*
- **Slide 18 — Terima Kasih**
  > *"Demikian pemaparan Final Project dari GROUP-01 / SOC-1. Seluruh rangkaian investigasi 39 detik, verifikasi 10/10 soal lab, dan kelulusan TTX dengan skor 891/990 telah kami sampaikan. Terima kasih atas perhatiannya, kami persilakan apabila ada pertanyaan atau masukan."*

---

### 2. Nabib Khalish Alfayadh (`0110224077`) — Slide 4, 5, dan 6

- **Slide 4 — Metodologi: Alur Kerja Investigasi**
  > *"Terima kasih Robbanie. Dalam mengerjakan proyek ini, kami menerapkan empat tahap kerja sistematis: pertama, inventarisasi seluruh bukti beserta hash SHA-256; kedua, triase awal untuk memisahkan noise dari sinyal insiden; ketiga, korelasi lintas sumber log Sysmon, Security, PCAP, dan IOC; dan keempat, validasi jawaban serta eksekusi playbook. Prinsip kami jelas: setiap temuan wajib dikonfirmasi silang minimal dari dua sumber bukti yang independen."*
- **Slide 5 — Ringkasan Capaian**
  > *"Dari metodologi tersebut, kami berhasil menyelesaikan seluruh target: 10 dari 10 pertanyaan Cyber Lab terverifikasi pada 26 November 2026 pukul 11.19 WIB, paket analisis mendalam Q1–Q12 telah disusun lengkap, dan pada simulasi TTX kami dinyatakan Lulus dengan skor 891 dari 990 atau 90%."*
- **Slide 6 — Cyber Lab: Pemetaan Aset & Anomali Awal**
  > *"Masuk ke bagian Cyber Lab. Sebelum menyentuh ribuan baris log, kami memeriksa dua bukti visual utama. Pertama, `topology.png` yang merupakan satu-satunya sumber alamat IP WS-200 (`10.10.14.88`) dan DC01 (`10.10.10.5`) karena kolom IP di `assets.csv` kosong. Kedua, `soc-alert.png` untuk konfirmasi PID, layanan, akun, dan hash. Kami juga menemukan selisih waktu sekitar 18 menit antara gambar (`09:42`) dan log asli (`09:24 UTC`), serta mengabaikan string `FLAG{DECOY_...}` yang sengaja ditanam sebagai jebakan. Kronologi detailnya akan dilanjutkan oleh Iqbal."*

---

### 3. Iqbal Dwi Kurniawan (`0110224039`) — Slide 7, 8, 9, dan 10

- **Slide 7 — Cyber Lab: Rantai Serangan dalam 39 Detik**
  > *"Terima kasih Nabib. Seluruh serangan terjadi sangat cepat, hanya 39 detik pada 3 November 2026 dari pukul 09:24:14 hingga 09:24:53 UTC, dan seluruhnya terhubung oleh satu proses PowerShell dengan PID 5789. Dimulai dari eksekusi `Invoke-Mimikatz` di WS-200, dua detik kemudian membaca memori LSASS (`0x1010`) dan membuat file dump, lalu pemasangan layanan `WinUpd109` di DC01 dari folder Temp, replikasi DCSync oleh `svc_backup`, hingga koneksi egress ke `ad-sync-44131e.example` port 443. Menariknya, Zeek dan Suricata pada paket ini tidak merekam rantai ini — seluruh bukti berasal dari log endpoint Sysmon dan Security."*
- **Slide 8 — Cyber Lab: Rekap Jawaban Q1–Q10**
  > *"Berikut rekap kesepuluh jawaban tervalidasi dari Q1 hingga Q10 beserta sumber buktinya. Seluruhnya lolos uji validator portal pada 26 November 2026 pukul 11.19 WIB, dan nilai flag tetap kami jaga sesuai ketentuan lab."*
- **Slide 9 — Cyber Lab: Analisis Lanjutan Q1–Q12**
  > *"Pada paket analisis Q1–Q12, kami memisahkan 3.180 peristiwa baseline normal dari 8 peristiwa serangan, serta menyaring 267 raw alert menjadi 3 true positive pada Q4–Q6. Kami juga bersikap transparan mengenai batas klaim: tidak ada logon 4624 awal, PCAP bukan rekaman tanggal kejadian, sehingga hubungan antara dump LSASS dan akun `svc_backup` dicatat sebagai korelasi waktu, bukan bukti langsung. Untuk perbaikan prioritas, kami merekomendasikan agar Security 4662 DCSync dari non-DC dijadikan alert mandiri critical."*
- **Slide 10 — Transisi: Dari Forensik ke Keputusan Krisis**
  > *"Jika Cyber Lab melatih kami sebagai analis forensik untuk menjawab 'apa yang telah terjadi', maka Tabletop Exercise menguji kami sebagai analis SOC di tengah shift aktif untuk menjawab 'keputusan apa yang paling aman'. Pembahasan TTX akan dilanjutkan oleh Ali."*

---

### 4. Ali Mahbub Al Huwaidi (`0110224054`) — Slide 11, 12, dan 13

- **Slide 11 — TTX: Hasil Skenario (Lulus 891 / 990)**
  > *"Terima kasih Iqbal. Pada platform Cyber TTX skenario 'Malam Panjang di SOC', kelompok kami menyelesaikan 4 dari 4 modul dan dinyatakan Lulus dengan skor total 891 dari 990 atau 90%, dengan capaian tertinggi pada Modul 3 sebesar 272 dari 290."*
- **Slide 12 — TTX Modul 1 & 2: Dari Webshell hingga Beacon C2**
  > *"Pada Modul 1, dari 536 request dan 313 alert WAF yang didominasi scanner seperti sqlmap dan masscan, kami mengisolasi satu kompromi nyata: unggahan `invoice-shell.php` berstatus HTTP 200. Celah fatalnya adalah rule `webshell_upload` bertingkat critical tetapi beraksi `alert-only`. Di Modul 2, user terjebak trik ClickFix melalui `Win+R` (RunMRU, Sysmon 13) yang memicu `mshta.exe` dan PowerShell RAT dengan beacon periodik setiap ±20 detik ke `sync.kirana-cdn.co:8443`."*
- **Slide 13 — TTX Modul 3: Eskalasi ke Domain Controller**
  > *"Di Modul 3, lima artefak membentuk rantai serangan Active Directory yang utuh: Kerberoasting Event 4769 dengan enkripsi lemah RC4 (`0x17`) pada akun `svc-sql`, akses LSASS oleh `LsassAccess.exe` (Sysmon 10), logon Type 3 oleh `it.admin`, instalasi `PsExecService` di folder Temp (7045), hingga DCSync Event 4662. Respons yang tepat adalah mengisolasi workstation, mereset kredensial terdampak serta menjadwalkan reset `krbtgt` dua kali, tanpa me-reboot DC maupun menghapus log. Bagian penutup TTX hingga rekomendasi akan disampaikan oleh Satya."*

---

### 5. Satya Fadhilah Hamdy (`0110224137`) — Slide 14, 15, 16, dan 17

- **Slide 14 — TTX Modul 4: Triage Prioritas & Keputusan Akhir**
  > *"Terima kasih Ali. Pada Modul 4, dari 12 alert gabungan, Domain Controller `TTX-DC01` ditetapkan sebagai prioritas Tier 0 (P0). Melalui playbook 5 tahap — Preserve, Isolate, Revoke, Block, Escalate — kami memilih opsi keputusan terbaik (+40 poin): mendeklarasikan major incident, mengisolasi workstation, mempertahankan DC tetap online sambil mencabut kredensial serta hak replikasi, dan menjadwalkan update ke manajemen, sekaligus menghindari tindakan destruktif seperti reboot DC atau menutup alert."*
- **Slide 15 — Sintesis & 4 Pelajaran Utama**
  > *"Bila kedua skenario disandingkan, baik PT Nusantara maupun PT Kirana memiliki pola serangan yang seragam: eksekusi PowerShell tersembunyi, akses LSASS, instalasi layanan dari folder Temp, DCSync oleh akun non-DC, dan penyamaran nama. Dari sini kami merangkum empat pelajaran utama: korelasi lebih bernilai dari alert tunggal, deteksi harus fokus pada perilaku bukan nama, alert tanpa mode block tidak cukup, dan bukti harus diamankan sebelum isolasi."*
- **Slide 16 — Rekomendasi: Rencana Penguatan Keamanan**
  > *"Rekomendasi kami susun dalam tiga horizon: jangka segera (0–24 jam) untuk isolasi dan reset kredensial termasuk reset `krbtgt` dua kali di jendela pemeliharaan; jangka menengah (1–4 minggu) untuk audit hak replikasi, admin tiering, gMSA, RunAsPPL, serta alert mandiri DCSync; dan jangka panjang (1–3 bulan) untuk DNS filtering, WAF mode block, log forwarding immutable, serta latihan TTX berkala."*
- **Slide 17 — Demo & Dokumentasi**
  > *"Sebagai bukti pelaksanaan, rekaman video demo investigasi Cyber Lab SOC-1, verifikasi flag, serta dokumentasi penyelesaian TTX telah kami siapkan pada tautan Google Drive yang tertera di slide ini. Saya kembalikan ke Robbanie untuk menutup presentasi."*
