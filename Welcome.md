# Cargo Integrated System 2.0 User Guide

<ol type="I">
<li> <h3> <b>TUJUAN PEMBUATAN DOKUMEN </b> </h3>
 
Dokumen user manual Aplikasi CIS 2.0 (Cargo Integrated System) ini dibuat untuk tujuan sebagai berikut : 
<ol type="1">
<li>Menggambarkan dan menjelaskan penggunaan aplikasi CIS 2.0 (Cargo Integrated System) untuk administrator dan pengguna (user)</li>
<li>Sebagai panduan konfigurasi penggunaan aplikasi CIS 2.0 (Cargo Integrated System)</li>
</ol>

Pihak - pihak yang berkepentingan dan berhak menggunakan dokumen ini yaitu: 
<ol type="1">
<li><b>User</b>, menggunakan dokumen ini untuk mengetahui bagaimana cara penggunaan aplikasi CIS 2.0 (Cargo Integrated System) ini</li>
<li><b>Administrator</b>, menggunakan dokumen ini sebagai panduan untuk mereka bagaimana menggunakan dan melakukan pemeliharaan aplikasi.
</li>
</ol>
</li>


<li> <h3> <b>PENGGUNAAN APLIKASI</b> </h3>

Aplikasi ini dapat dijalankan dengan software browser seperti Mozilla Firefox, Google Chrome, Internet Explorer Edge dan lain sebagainya. 
Dengan alamat URL yang telah di tentukan.
Maka akan muncul halaman <b>Homepage</b> dan di dalamnya terdapat beberapa menu untuk <b>[Login](#login-page)</b> pada aplikasi CIS 2.0 (Cargo Integrated System).

![Homepage](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/01_home_page.png)

<ol type="1">
<li><h3><b>Halaman Jaster (Jasa Terkait)</b></h3>
Pada halaman jaster, terdapat 3 fungsi yaitu <em><a href="#dashboard-page"> Dashboard</a>, <a href="#outgoing-page">Outgoing</a> dan <a href="#incoming-page">Incoming</a></em>. Untuk dapat menggunakan fungsi tersebut pengguna akan diminta untuk melakukan <a href="login-page">login</a> terlebih dahulu.

<ol type="A">
<li><h3 id="login-page"><b>Portal Login</b></h3>
Untuk mengakses setiap fungsi pada aplikasi ini, pengguna harus memiliki akun yang sudah didaftarkan terlebih dahulu. 
Pengguna harus memastikan melakukan input <b>username</b> dan <b>password</b> dengan benar.
<br><br>
<blockquote><b>Password: Dapat berisi gabungan karakter, numerik ataupun simbol</b></blockquote>

![Portal Login](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/02_login_page.png)

</li>
<li><h3 id="dashboard-page"><b>Fungsi Dashboard</b></h3>
Dashboard menyajikan informasi mengenai indikator utama dari aktifitas kargo secara sekilas dalam layar tunggal dan berisi beberapa penyajian data/informasi baik (berupa summary data, grafik atau chart),  kemudian berisi personalisasi dan master data termasuk pengguna. 
<br><br>
<blockquote><b>Fungsi dashboard hanya diberikan pada user dengan level supervisor atau admin.</b></blockquote>

![Dashboard](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/03_dashboard_page.png)

Pada fungsi dashboard terdapat ini beberapa informasi, yaitu diantaranya:
<ol type="1">
<li><b>Total Revenue (Rp)</b><br/>
Kolom pada dashboard yang menampilkan angka Revenue dalam Juta Rupiah dan disertai persentasi kenaikan / penurunan Revenue.
</li>
<li><b>Avg Rev Day (Rp)</b><br/>
Kolom pada dashboard yang menampilkan rata-rata revenue per hari dan disertai persentasi kenaikan / penurunan.
</li>
<li><b>Total Production (Kg)</b><br/>
Kolom pada dashboard yang menampilkan rata-rata produksi per hari dan disertai persentasi kenaikan / penurunan.
</li>
<li><b>Airlines Operated</b><br/>
Angka yang tercantum menunjukkan jumlah keseluruhan maskapai penerbangan yang terlibat dalam operasional.
</li>
<li><b>Connected Cities</b><br/>
Angka ini mengindikasikan jumlah total kota atau destinasi yang dapat dicapai melalui jaringan penerbangan yang tersedia.
</li>
<li><b>Production Trends</b><br/>
Grafik pada dashboard yang merepresentasikan dan memvisualisasikan data tren produksi secara interaktif dalam jangka waktu tertentu dan dalam satuan kilogram.
</li>
<li><b>Top 10 Airlines</b><br/>
Diagram ini memberikan gambaran yang jelas tentang Maskapai penerbangan dengan volume kargo terbesar yang menjadi pilihan utama.
</li>
<li><b>Top 10 Empu</b><br/>
Diagram ini memberikan informasi terperinci tentang Empunya dengan volume kargo terbesar yang berperan penting dalam kegiatan pengiriman.
</li>
<li><b>Top 10 Dest</b><br/>
Diagram ini membantu mengidentifikasi tujuan penerbangan yang menjadi tujuan utama dengan volume kargo yang signifikan.
</li>
<li><b>Top 10 Origin</b><br/>
Diagram ini memberikan informasi penting tentang asal penerbangan dengan volume kargo yang signifikan dalam kegiatan pengiriman.
</li>
</ol>
</li>
<li><h3 id="outgoing-page"><b>Fungsi Outgoing</b></h3>
Fungsi outgoing adalah fungsi dimana proses <em>Capture</em> data berat dari timbangan dan informasi data lainnya yang telah didapat dari data awal yaitu Booking Agent/EMPU. Proses ini dilaksanakan pada saat dilakukannya penimbangan barang. Sebelum masuk ke halaman Outgoing dibutuhkan akses login user Acceptance sesuai Jaster masing-masing. Dalam melakukan proses <em>Weight Capture, AWB dan atau HAWB </em> harus di tetapkan terlebih dahulu.
<ol type="I">
<li>
Langkah-langkah Proses Outgoing
<ol type="1">
<li>Dengan cara Scan Barcode yang ada di dokumen PTI Online atau bisa juga dengan mengisi manual AWB Number di field nya (Auto check length AWB dan validasi)</li>
<li>Saat sudah <em>scan</em> maka data-data yang ada di field lain akan terisi otomatis</li>
<li>Kemudian ketika barang naik ke atas timbangan, maka system akan meng-<em>capture</em> beratnya secara <em>realtime</em></li>
<li>Jika ada tambahan inputan detail barang atau volume, klik tombol detail dan volume dan inputan tersebut akan tersimpan dan muncul pada <em>display detail list</em> dan <em>volume list</em></li>
<li>Klik tombol process jika sudah selesai, dan data akan tersimpan</li>
<li>Pilih tombol Finalisasi maka data akan tersimpan dan Kembali ke halaman outgoing acceptance</li>
<li>Tombol Save Partial untuk mencapture berat barang secara bertahap (barang datang tidak sekaligus) penggunaannya sebagai berikut:
<ul>
<li>Setelah Langkah 1-5 sudah, kemudian pilih tombol save partial</li>
<li>Data akan tersimpan secara temporary</li>
<li>Jika barang lanjutan datang, lakukan langkah 1 </li>
</ul>
</li>
</ol>
</li>
<li>
Form Outgoing

![Outgoing Page](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/06_acceptance_outgoing_page.png)

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Word.Document>
<meta name=Generator content="Microsoft Word 15">
<meta name=Originator content="Microsoft Word 15">
<link rel=File-List
href="file:///C:/Users/DIGITA~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<link rel=themeData
href="file:///C:/Users/DIGITA~1/AppData/Local/Temp/msohtmlclip1/01/clip_themedata.thmx">
<link rel=colorSchemeMapping
href="file:///C:/Users/DIGITA~1/AppData/Local/Temp/msohtmlclip1/01/clip_colorschememapping.xml">
</head>

<body lang=EN-ID style='tab-interval:36.0pt;word-wrap:break-word'>
<!--StartFragment-->

<p class=MsoListParagraph style='margin-top:0cm;margin-right:0cm;margin-bottom:
6.0pt;margin-left:77.95pt;text-indent:-17.85pt;mso-list:l0 level1 lfo1'><![if !supportLists]><b><span
style='font-family:"Candara",sans-serif;mso-fareast-font-family:Candara;
mso-bidi-font-family:Candara;mso-ansi-language:EN-ID;mso-fareast-language:EN-ID'><span
style='mso-list:Ignore'>1.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span></span></b><![endif]><b><span style='font-family:"Candara",sans-serif;
mso-fareast-font-family:"Times New Roman";mso-bidi-font-family:Arial;
mso-ansi-language:EN-ID;mso-fareast-language:EN-ID'>Area Data Inputan
Acceptance</span></b><span style='font-family:"Candara",sans-serif;mso-fareast-font-family:
"Times New Roman";mso-bidi-font-family:Arial;mso-ansi-language:EN-ID;
mso-fareast-language:EN-ID'><o:p></o:p></span></p>

<p class=MsoListParagraph style='margin-top:0cm;margin-right:0cm;margin-bottom:
6.0pt;margin-left:77.95pt'><span style='font-family:"Candara",sans-serif;
mso-fareast-font-family:"Times New Roman";mso-bidi-font-family:Arial;
mso-ansi-language:EN-ID;mso-fareast-language:EN-ID'>Data yang ada di area ini
terisi otomatis pada field nya kecuali <b>Field</b> <b>Pallet</b>, dan
field-field itu diantaranya:<o:p></o:p></span></p>



AWB   (AirWaybill) Number | Nomor   Air waybill yang berisi kode tertentu dan biasanya 3 angka di depan disebut 3   letter codes standar IATA yang memiliki arti kode Airline tertentu
-- | --
HAWB   (House AirWaybill) Number | House   AirWaybill yang dikeluarka oleh perusahaan jasa import-export freight   forwarder yang telah mempunyai izin usaha
Destination | Kota   tujuan pengiriman kargo/barang
Flight   Number | Kode   Maskapai Penerbangan yang digunakan
Flight   Date | Tanggal   Penerbangan
RA (Regulated Agent) | Pilihan   untuk isian Regulated Agent yang digunakan
EMPU | Pilihan   untuk isian EMPU yang digunakan
Shipper   Name | Nama   pengirim
Shipper   Address | Alamat   pengirim
Consignee   Name | Nama   penerima
Consignee   Address | Alamat   penerima
SHC   (Special Handling Code) | Berisikan   Kode khusus yang berstandar IATA untuk komoditas barang/kargo
Commodity | Keterangan   komoditas/keterangan isi dalam barang
Pieces | Isian   mengenai
Weight |  
Pallet   (Kg)   (tidak otomatis, sesuai pemakaian pallet barang) | Pilihan   berat pallet yang digunakan saat menimbang barang.   Dalam   field Pallet ini, maka secara otomati perhitungan berat akan  dikurangi sebanyak angka berat pilihan palet   yang dipilih (Kg)



<!--EndFragment-->
</body>

</html>

</li>
</ol>
</li>
<li><h3 id="incoming-page"><b>Fungsi Incoming</b></h3></li>
</ol>
</li>
</ol>
</li>
Setiap fungsi mempunyai batasan akses untuk user masing-masing sehingga setiap fungsi tersebut sudah dibuatkan hanya dapat diakses pada user tertentu sesuai fungsinya.