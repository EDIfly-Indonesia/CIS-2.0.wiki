[Home](https://github.com/EDIfly-Indonesia/CIS-2.0/wiki) > [Tutorial](https://github.com/EDIfly-Indonesia/CIS-2.0/wiki/Tutorial) > Cargo Agent

<h2> A. Halaman Login dan Registrasi</h2>

![Halaman Login](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/69_login_page.png)

Untuk dapat menggunakan aplikasi ini, pengguna harus mendaftarkan diri menggunakan alamat email yang valid. Email ini akan digunakan sebagai identifikasi pengguna saat login ke dalam aplikasi. *Role* admin dan *role* pengguna biasa akan memiliki akses yang berbeda tergantung pada peran dan izin yang telah ditetapkan.

Adapun pentingnya memasukkan email dan password dengan benar adalah untuk memastikan keamanan dan melindungi akses ke dalam aplikasi. Dengan memasukkan informasi login dengan benar, pengguna dapat memastikan bahwa hanya mereka yang memiliki izin yang dapat mengakses aplikasi dan menggunakan fungsi-fungsinya.

<h5>Langkah-langkah masuk ke aplikasi :</h5>

1. Masukan alamat email pada kolom input email dan password pada kolom input password.
2. Lakukan verifikasi *captcha* dengan mencentang *I'm not a robot*. ![Captcha](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/70_recaptcha.png).
3. Klik tombol  ![Login](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/71_button_login.png)


<h5>Langkah-langkah melakukan pendaftaran pengguna aplikasi CIS 2.0 :</h5>


1. Klik link <em>Register</em>
2. Setelah itu akan tampil halaman untuk melakukan pendaftaran. ![Formulir Registrasi](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/72_register_page.png).
3. Masukkan alamat email yang valid dan password kedalam kolom input yang tersedia.
4. Masukkan kembali password pada kolom input konfirmasi password.
5. Lakukan verifikasi <em>captcha</em> dengan mencentang <em>I'm not a robot</em>. ![Captcha](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/70_recaptcha.png).
6. Klik tombol ![Registrasi](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/73_button_register.png) atau tekan tombol enter pada <em>keyboard</em> untuk melanjutkan registrasi ke dalam Aplikasi CIS 2.0 (Cargo Integrated System).

<a href="https://youtu.be/W-mcTovntjw" alt="Register" title="Register"><img src="https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/youtube_thumbnail_register.png" width="480"></a>

<h2> B.	<em>Sidebar Menu</em></h2>

*Sidebar Menu*, juga dikenal sebagai menu samping. Adalah daftar halaman yang terletak di sebelah kiri lapisan antarmuka CIS 2.0. *Sidebar Menu* berfungsi sebagai navigasi yang memudahkan pengguna untuk beralih antar halaman. Dalam konteks yang disebutkan, *Sidebar Menu* memiliki tiga halaman utama berikut:

1.	**Halaman Booking**: halaman ini berfungsi untuk mengelola proses pemesanan atau *booking*. 
2.	**Halaman Reservasi Kargo**: halaman ini untuk melihat *reserve incoming cargo*. 
3.	**Halaman Tracking**: halaman ini untuk melakukan pelacakan pengiriman barang/kargo. 

![Sidebar Menu](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/74_sidebar_menu_agent.png).


<h2>C.	Halaman Booking </h2>

Halaman *Booking* adalah sebuah halaman yang menyediakan informasi terkait dengan booking, termasuk daftar booking, status booking, detail dari setiap booking, dan informasi lainnya. Halaman ini juga memiliki menu yang memungkinkan pengguna untuk membuat booking jika mereka sudah memiliki nomor Airway Bill.
![Booking List](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/75_booking_list.png)

1. **Booking List**: tabel yang berisi daftar pemesanan berdasarkan nomor Airway Bill.
2. **Airway Bill Number Search**: kolom pencarian untuk mencari data booking menggunakan nomor Airway Bill.
3. **Create Booking**: tombol untuk pembuatan *booking*.
4. **Filter**: tombol untuk membuka formulir penyaringan data.
5. **Action**: tombol untuk membuka pilihan menu print barcode dan print PTI.

<h5>Langkah-langkah membuat <em>Booking</em>:</h5>

1.	Klik Tombol ![Create Booking](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/76_button_create_booking.png) untuk membuka form pembuatan booking. ![Form Booking](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/77_form_create_booking.png)
2.	Masukan nomor Airway Bill pada kolom input AWB Number. 
3.	Masukan airport tujuan pada kolom input *Destination*. 
4.	Klik icon pesawat yang ada pada kolom input *Flight Number* untuk membuka menu pilihan nomor penerbangan yang tersedia. Lakukan pencarian nomor penerbangan dan pilih nomor penerbangan yang sesuai.
5.	Masukan tanggal penerbangan pada kolom input *Flight Date*.
6.	Masukan jumlah koli pada kolom input *Pieces* dan berat pada kolom input *Weight*.
7.	Pilih Jenis Komoditi barang yang akan dikirim pada kolom input *Commodity*.
8.	Pilih jasa *Regulated Agent* pada kolom input RA dan Ekspedisi Muatan Pesawat Udara yang akan digunakan pada kolom input Empu.
9.	Isi nama pengirim pada pada kolom input *Shipper Name* dan alamat pengirim pada kolom input *Shipper Address*.
10.	Isi nama penerima pada kolom input *Consignee Name* dan alamat penerima pada kolom input *Consignee Address*.
11.	![Back](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/80_button_back.png) untuk kembali ke halaman booking.
12.	![Clear](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/79_button_clear.png) untuk menghapus semua kolom input formulir.
13.	![Process](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/78_button_process.png) untuk melanjutkan proses pembuatan booking.

<h5>Langkah-langkah mencetak Barcode atau Pemberitahuan Tentang Isi (PTI) :</h5>

1. Klik tombol *Action* dari daftar booking.
2. Klik tombol Print Barcode atau Print PTI. ![Print Barcode](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/82_print_options.png)
3. Pastikan anda memilih printer yang tepat sebelum melakukan Print Barcode atau PTI.  ![Print Barcode](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/84_print_barcode_dialog.png) ![Print PTI](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/85_print_pti_dialog.png) 
4. Klik tombol print untuk melanjutkan.

<h2>D.	<em>Reserve Cargo</em></h2>

*Reserve Cargo* adalah halaman yang menampilkan semua informasi tentang *reserve incoming cargo* seperti daftar reservasi, status reservasi, detail dari setiap reservasi dan informasi lainnya yang terkait dengan reservasi. Pada halaman ini juga terdapat menu untuk membuat reservasi jika sudah mempunyai nomor Airway Bill.
![Reserve Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/86_reserve_incoming_cargo.png)

1.	**AWB Number Search**: kolom untuk mencari data *reserve incoming cargo* berdasarkan nomor Airway Bill.
2.	**Reserve Cargo List**: tabel yang berisi daftar reservasi kargo masuk.
3.	**Reserve Cargo**: tombol untuk membuat *reserve incoming cargo*.

<h5>Langkah-langkah membuat <em>Reserve Cargo Incoming</em> :</h5>

1. Klik tombol ![Reserve Cargo Button](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/87_button_reserve_cargo.png)
2. ![Form Reserve Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/88_form_reserve_cargo.png)
    - Isi Nomor Airway Bill.
    - Pilih airport *Origin* sesuai dengan kota asal penerbangan.
    - Pilih EMPU yang digunakan.
    - Klik tombol *Save* untuk menyimpan perubahan.
3.	Setelah melakukan reservasi maka dalam *Reserve Cargo List* akan muncul data reservasi yang baru ditambahkan.

> Tips : jika EMPU telah melakukan reserve, maka agen tidak perlu melakukan reserve. Sebaliknya jika agen sudah melakukan reserve maka EMPU tidak perlu melakukan reserve AWB yang sama.

<h2>E.	<em>Tracking</em></h2>

*Tracking* adalah halaman untuk melacak status keberadaan kargo berdasarkan nomor Airway Bill. Dalam halaman ini terdapat 2 tab yaitu *Outgoing* dan *Incoming*.

![Tracking List](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/89_tracking_list.png)

<h5>Langkah-langkah melakukan <em>Tracking Cargo Incoming</em> :</h5>

1.	Tekan tab Incoming untuk memilih data pencarian Incoming Cargo
2.	Tekan tab Outgoing untuk memilih data pencarian Outgoing Cargo
3.  Isi nomor Airway Bill pada kolom pencarian Airway Bill.
4.  Detail data Incoming/Outgoing Cargo akan muncul dibawah kotak pencarian. ![Tracking Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/90_tracking_incoming.png)
