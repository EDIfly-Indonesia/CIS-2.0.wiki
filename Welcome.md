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
Pada halaman jaster, terdapat 3 fungsi yaitu <em><a href="#fungsi-dashboard"> Dashboard</a>, <a href="#fungsi-outgoing">Outgoing</a> dan <a href="#fungsi-incoming">Incoming</a></em>. Untuk dapat menggunakan fungsi tersebut pengguna akan diminta untuk melakukan <a href="login-page">login</a> terlebih dahulu.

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
<li><h3><b>Fungsi Outgoing</b></h3>
Fungsi outgoing adalah fungsi dimana proses <em>Capture</em> data berat dari timbangan dan informasi data lainnya yang telah didapat dari data awal yaitu Booking Agent/EMPU. Proses ini dilaksanakan pada saat dilakukannya penimbangan barang. Sebelum masuk ke halaman Outgoing dibutuhkan akses login user Acceptance sesuai Jaster masing-masing. Dalam melakukan proses <em>Weight Capture, AWB dan atau HAWB </em> harus di tetapkan terlebih dahulu.
<ol type="I">
<li>
<h4>Langkah-langkah Proses Outgoing</h4>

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
<h4>Form Outgoing</h4>

![Outgoing Page](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/06_acceptance_outgoing_page.png)

Keterangan gambar Acceptance Outgoing

<ol type="1">
<li>Kolom Input <em>Acceptance</em></li>

Data yang ada di kolom input ini akan terisi secara otomatis pada kolomnya kecuali <b>kolom input Pallet</b>, dan
kolom-kolom input itu diantaranya:

AWB   (AirWaybill) Number | Nomor   Air waybill yang berisi kode tertentu dan biasanya 3 angka di depan disebut 3   letter codes standar IATA yang memiliki arti kode Airline tertentu
-- | --
HAWB (Host AirWaybill) Number | Host AirWaybill yang dikeluarkan oleh perusahaan jasa import-export freight forwarder yang telah mempunyai izin usaha
Destination | Kota tujuan pengiriman kargo/barang
Flight Number | Nomor Penerbangan yang digunakan
Flight Date | Tanggal Penerbangan
RA (Regulated Agent) | <em>Regulated Agent</em> yang digunakan
EMPU | Ekspedisi Muatan Pesawat Udara (EMPU) yang digunakan
Shipper Name | Nama  pengirim
Shipper  Address | Alamat pengirim
Consignee   Name | Nama penerima
Consignee   Address | Alamat penerima
SHC   (Special Handling Code) | Berisikan kode penanganan khusus untuk komoditas barang/kargo
Commodity | Keterangan komoditas/keterangan isi dalam barang
Pieces | Jumlah barang/kargo
Weight | Berat barang/kargo 
Pallet   (Kg)   (tidak otomatis, sesuai pemakaian pallet barang) | Pilihan berat pallet yang digunakan saat menimbang barang. Dalam kolom input Pallet ini, maka secara otomatis perhitungan berat akan  dikurangi sebanyak jumlah berat pilihan palet yang dipilih (Kg)

<li>Display Weighing Acceptance</li>

Data yang ditampilkan berasal dari data yang tersimpan di database yang berasal dari proses awal (airlines dan data integrasi) dan pemicunya berasal dari nomor AirWayBill.

![Display Weighing Acceptance](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/07_display_weighing_acceptance_page.png)

Keterangan gambar :
 
<table>
<tr>
  <td>Berat Barang</td>
  <td>Jumlah berat barang secara otomatis yang ada di atas timbangan</td> 
</tr>
<tr>
  <td>Logo A / M</td>
  <td>Menunjukan tipe get weighing secara <em>Automatic (A)</em> dan <em>Manual (M)</em> 
  <br><b>Automatic</b>: kolom input <em>weight</em> akan <em>disable</em> dan akan mengikuti berat riil 
  <br><b>Manual</b>: kolom input <em>weight</em> bisa diinput secara manual (kondisi khusus dan membutuhkan akses supervisor) </td>
</tr>
<tr>
 <td>Book Pcs</td>
 <td>Jumlah pieces/koli yang dipesan dari agent/empu</td>
</tr>
<tr>
 <td>Book Kgs</td>
 <td>Jumlah berat barang yang dipesan dari agent/empu</td>
</tr>
<tr>
  <td>Real Pcs</td>
  <td>Jumlah pieces/koli final secara riil</td>
</tr>
<tr>
  <td>Real Kgs</td>
  <td>Jumlah berat barang final secara riil</td>
</tr>
</table>

<li>Area Partial list dan Dimension list</li>
<br>
Display <em>partial list</em> dan <em>dimension list</em> yang didapatkan dari kolom input partial dan kolom input volume barang (manual) atau secara otomatis dari autodimensi.

![Display Weighing Acceptance](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/08_display_weighing_acceptance_page.png)

Keterangan gambar
<ol type="a">
<li><b>Partial List</b>, informasi detail jumlah berat barang per koli</li>
<table>
<tr>
  <td>Mode</td>
  <td></td> 
</tr>
<tr>
  <td>Pallet</td>
  <td></td>
</tr>
<tr>
 <td>Pieces</td>
 <td>Jumlah pieces/koli yang ditentukan pada saat input</td>
</tr>
<tr>
 <td>Weight</td>
 <td>Jumlah berat barang yang ditentukan pada saat input</td>
</tr>
<tr>
  <td>Act</td>
  <td>Aksi untuk menghapus data dari <em>partial list</em></td>
</tr>
</table>

<li><b>Dimension List</b>, informasi detail volume barang per pallet</li>
<table>
<tr>
  <td>L</td>
  <td><em>Length</em>, ukuran panjang barang</td> 
</tr>
<tr>
  <td>W</td>
  <td><em>Width</em>, ukuran lebar barang</td>
</tr>
<tr>
 <td>H</td>
 <td><em>Heigth</em>, ukuran tinggi barang</td>
</tr>
<tr>
 <td>P</td>
 <td><em>Pieces</em>, jumlah koli barang</td>
</tr>
<tr>
  <td>Act</td>
  <td>Aksi untuk menghapus data dari <em>volume list</em></td>
</tr>
</table>
</ol>

<li>Tombol Detail <img src="https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/26_button_detail.png" width="70")

<br>Tombol untuk melakukan input detail barang per koli atau gabungan dari beberapa koli. Selanjutnya akan muncul halaman untuk input detail barang seperti gambar di bawah ini:

![Display Weighing Accentance Detail](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/09_display_weighing_acceptance_detail_button.png)
- Masukkan jumlah koli pada kolom input pieces dan jumlah berat barang/kargo pada kolom input weight
- Klik tombol Save untuk menyimpan, data yang telah diinput akan tersimpan dan tampil pada detail list
- Klik tombol Close jika sudah selesai
</li>

<li>Tombol Volume <img src="https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/27_button_volume.png" width="70")
<br>Tombol untuk melakukan inputan manual volume barang. Selanjutnya akan muncul halaman untuk input volume barang seperti di bawah ini:

![Display Weighing Accentance Detail Volume](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/10_display_weighing_acceptance_volume_button.png)

- Input jumlah pieces/koli yang ingin diinput volumenya dan kemudian input Panjang x lebar x tinggi barang
- Klik tombol Save untuk menyimpan, data yang telah diinput akan tersimpan dan tampil pada volume list
- Klik Tombol Close jika sudah selesai

</li>
<li>Tombol Process 
<br>Tombol ini berfungsi untuk menyimpan semua data yang telah terisi di halaman acceptance outgoing, dan AWB number menjadi <em>primary key</em> untuk data tersebut
</li>
<li>Tombol Clear
<br>Tombol ini berfungsi untuk menghilangkan semua data input yang telah terisi di halaman acceptance outgoing (reset kolom input)
</li>

</ol>
</li>
</ol>
</li>
<li><h3><b>Fungsi Incoming</b></h3></li>
</ol>
</li>
</ol>
</li>
Setiap fungsi mempunyai batasan akses untuk user masing-masing sehingga setiap fungsi tersebut sudah dibuatkan hanya dapat diakses pada user tertentu sesuai fungsinya.