[Home](https://github.com/EDIfly-Indonesia/CIS-2.0/wiki) > [Tutorial](https://github.com/EDIfly-Indonesia/CIS-2.0/wiki/Tutorial) > EMPU

# Ekspedisi Muatan Pesawat Udara

<h2> A. Halaman Login</h2>

![Halaman Login](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/91_portal_EMPU.png)

Untuk mengakses setiap fungsi pada aplikasi ini, pengguna harus memiliki akun yang sudah didaftarkan terlebih dahulu. Pengguna harus memastikan melakukan input username dan password dengan benar.
> Password: Dapat berisi gabungan karakter, numerik ataupun simbol

## Sidebar Menu
![Sidebar Menu](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/112_EMPU_sidebar_menu.png)

Pada halaman awal setelah proses login, terdapat *sidebar menu*. Apabila kita klik pada nominal saldo, maka kita akan membuka halaman deposit.

<h2>B. Saldo Deposit</h2>

![Deposit Balance](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/110_EMPU_deposit_balance.png)

Pada halaman deposit ini akan ditampilkan nominal saldo apabila pengguna telah melakukan deposit.
Terdapat 3 kelompok tampilan pada halaman deposit. 
1. **Account Name**	: nama user EMPU yang sudah didaftarkan.
2. **Account Code** : kode EMPU
3. **Cash Statement** : informasi mutasi deposit yang digunakan oleh EMPU pada periode tertentu.

Klik tombol ![Filter](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/31_button_filter.png) untuk menampilkan pilihan filter yang dapat digunakan untuk menyaring data Cash Statement.

![Filter Options](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/111_EMPU_deposit_filter_options.png)

Pada halaman filter ini terdapat beberapa pilihan diantaranya:
- *Create Date*, digunakan untuk menyaring data berdasarkan tanggal transaksi cash dilakukan.
- *Description*, digunakan untuk menyaring data berdasarkan deskripsi transaksi cash yang dilakukan.
- *Category*, berisikan pilihan kategori yang dapat dipilih untuk menyaring data seperti *incoming*, *outgoing*, *topup*, dan *refund*

<h2>C.	Halaman Booking </h2>

Halaman *Booking* adalah sebuah halaman yang menyediakan informasi terkait dengan booking, termasuk daftar booking, status booking, detail dari setiap booking, dan informasi lainnya. Halaman ini juga memiliki menu yang memungkinkan pengguna untuk membuat booking jika mereka sudah memiliki nomor Airway Bill.
![Booking List](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/92_booking_list_EMPU.png)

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
8.	Pilih jasa *Regulated Agent* pada kolom input RA dan Ekspedisi Muatan Pesawat Udara yang akan digunakan pada kolom input EMPU. *apabila booking melalui portal EMPU maka kolom input EMPU akan terisi secara otomatis sesuai dengan informasi akun pada saat proses login.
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
![Reserve Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/93_reserve_incoming_cargo_list_EMPU.png)

1.	**AWB Number Search**: kolom untuk mencari data *reserve incoming cargo* berdasarkan nomor Airway Bill.
2.	**Reserve Cargo List**: tabel yang berisi daftar reservasi kargo masuk.
3.	**Reserve Cargo**: tombol untuk membuat *reserve incoming cargo*.

<h5>Langkah-langkah membuat <em>Reserve Cargo Incoming</em> :</h5>

1. Klik tombol ![Reserve Cargo Button](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/87_button_reserve_cargo.png)
2. ![Form Reserve Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/88_form_reserve_cargo.png)
    - Isi Nomor Airway Bill.
    - Pilih airport *Origin* sesuai dengan kota asal penerbangan.
    - Pilih EMPU yang digunakan. (* kolom EMPU akan terisi secara otomatis sesuai dengan informasi akun pada saat proses login)	
    - Klik tombol *Save* untuk menyimpan perubahan.
3.	Setelah melakukan reservasi maka dalam *Reserve Cargo List* akan muncul data reservasi yang baru ditambahkan.

> Tips : jika EMPU telah melakukan reserve, maka agen tidak perlu melakukan reserve. Sebaliknya jika agen sudah melakukan reserve maka EMPU tidak perlu melakukan reserve untuk nomor Airway Bill yang sama.


<h2>D.	Dashboard</h2>

> Dashboard menyajikan informasi mengenai indikator utama dari aktifitas kargo secara sekilas dalam layar tunggal dan berisi beberapa penyajian data/informasi baik (berupa summary data, grafik atau chart). Terdapat 2 halaman *Dashboard* yaitu *Dashboard Incoming* dan *Dashboard Outgoing*. 
>
> **Fungsi dashboard hanya diberikan pada user dengan level supervisor atau admin.**

<h3>1. Dashboard Outgoing Domestic</h3>

![Dashboard Outgoing Domestic](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/94_dashboard_EMPU_summary_outgoing_domestic.png)

> *Dashboard Outgoing Domestic* menampilkan informasi rekapitulasi produksi barang / kargo dengan tujuan airport domestik. Penyajian informasi dikelompokkan menjadi : 
> 1. [*Production Daily*](#production-daily)  
> 1. [*Monthly Summary*](#monthly-summary)
> 1. [*Top Agents Chart*](#top-agents-chart)
> 1. [*Top Commodity Chart*](#top-commodity-chart)

#### *Production Daily*

![Production Daily](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/95_dashboard_EMPU_SOD_daily_production.png)

Pada kelompok ini menampilkan hasil rekapitulasi barang / kargo harian yang dapat dipilih sesuai dengan kolom input tanggal berdasarkan :
- *Airway Bill*, nomor Airway Bill
- *Weight*, berat dalam satuan kg
- *Pieces*, jumlah banyaknya satuan barang
- *Transactions*, banyaknya transaksi
- PJKP2U, Pelayanan Jasa Kargo dan Pos Pesawat Udara


#### *Monthly Summary*

![Production Monthly](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/96_dashboard_EMPU_SOD_monthly_production.png)

Pada kelompok ini menampilkan informasi hasil rekapitulasi barang dalam 1 bulan, sesuai data bulan yang dapat dipilih pada kolom input bulan dalam bentuk grafik.
- *Daily Production Charts*, grafik berdasarkan rekapitulasi produksi harian.
- *Destination Charts*, grafik berdasarkan hasil rekapitulasi berdasarkan airport tujuan.


#### *Top Agents Chart*

![Production by Agent](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/97_dashboard_EMPU_SOD_top_agents_production.png)

Pada kelompok ini menampilkan informasi rekapitulasi barang / kargo berdasarkan agent kargo yang lebih banyak melakukan pengiriman barang.
Pengguna dapat mencari agent kargo yang diinginkan menggunakan kolom pencarian dengan memasukkan nama agent kargo tersebut.


#### *Top Commodity Chart*

![Production by Commodity](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/98_dashboard_EMPU_SOD_top_commodity_production.png)

Pada kelompok ini menampilkan informasi rekapitulasi barang / kargo berdasarkan *commodity* atau jenis komoditas.

### 2. Dashboard Outgoing International 

![Dashboard Outgoing International](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/113_dashboard_EMPU_summary_outgoing_international.png)

> *Dashboard Outgoing International* menampilkan informasi rekapitulasi produksi barang / kargo dengan tujuan airport internasional. Penyajian informasi dikelompokkan menjadi : 
> 1. [*Production Daily*](#production-daily)  
> 1. [*Monthly Summary*](#monthly-summary)
> 1. [*Top Agents Chart*](#top-agents-chart)
> 1. [*Top Commodity Chart*](#top-commodity-chart)


### 3. Dashboard Incoming Domestic 

![Dashboard Incoming Domestic](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/114_dashboard_EMPU_summary_incoming_domestic.png)

> *Dashboard Incoming Domestic* menampilkan informasi rekapitulasi produksi barang / kargo yang masuk dari airport domestic. Penyajian informasi dikelompokkan menjadi : 
> 1. [*Production Daily*](#production-daily)  
> 1. [*Monthly Summary*](#monthly-summary)
> 1. [*Top Agents Chart*](#top-agents-chart)
> 1. [*Top Commodity Chart*](#top-commodity-chart)

### 4. Dashboard Incoming International

![Dashboard Incoming International](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/114_dashboard_EMPU_summary_incoming_domestic.png)

> *Dashboard Incoming International* menampilkan informasi rekapitulasi produksi barang / kargo yang masuk dari airport international. Penyajian informasi dikelompokkan menjadi : 
> 1. [*Production Daily*](#production-daily)  
> 1. [*Monthly Summary*](#monthly-summary)
> 1. [*Top Agents Chart*](#top-agents-chart)
> 1. [*Top Commodity Chart*](#top-commodity-chart)
 
## E. Cargo Plan

> Halaman yang berfungsi untuk melihat perkiraan sementara jumlah koli / berat barang / kargo yang akan keluar atau masuk.

Cargo plan dibagi menjadi 2 :

### 1. Cargo Plan Outgoing

![Cargo Plan Outgoing](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/115_EMPU_cargo_plan_outgoing.png)

Cargo Plan Outgoing menampilkan informasi perkiraan sementara barang / kargo *outgoing*. Dimana didalamnya terdapat informasi 
- Jumlah Airway Bill, 
- Jumlah *Pieces* dalam satuan koli, 
- Jumlah *Weight* berat dalam satuan kg, 
- dan perkiraan jumlah *Amount*.

Informasi *Cargo Plan Outgoing* dapat disaring berdasarkan tanggal tertentu.


### 2. Cargo Plan Incoming

![Cargo Plan Incoming](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/116_EMPU_cargo_plan_incoming.png)

Cargo Plan Incoming menampilkan informasi perkiraan sementara barang / kargo *incoming*. Dimana didalamnya terdapat informasi
- Jumlah Airway Bill, 
- Jumlah *Pieces* dalam satuan koli, 
- Jumlah *Weight* berat dalam satuan kg, 
- dan perkiraan jumlah *Amount*.

Informasi *Cargo Plan Incoming* dapat disaring berdasarkan tanggal tertentu.


## F. Users

> Fungsi untuk membuat pengguna EMPU yang dapat membuka Portal Agent. 
> Hanya *user role* Super User yang dapat membuat pengguna EMPU.

#### Create Users
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.

#### Edit User
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.

## G.	Tracking

*Tracking* adalah halaman untuk melacak status keberadaan kargo berdasarkan nomor Airway Bill. Dalam halaman ini terdapat 2 tab yaitu *Outgoing* dan *Incoming*.

![Tracking List](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/89_tracking_list.png)

<h5>Langkah-langkah melakukan <em>Tracking</em> :</h5>

1.	Tekan tab Incoming untuk memilih data pencarian Incoming Cargo
2.	Tekan tab Outgoing untuk memilih data pencarian Outgoing Cargo
3.  Isi nomor Airway Bill pada kolom pencarian Airway Bill.
4.  Detail data Incoming/Outgoing Cargo akan muncul dibawah kotak pencarian. ![Tracking Incoming Cargo](https://github.com/EDIfly-Indonesia/CIS-2.0/blob/main/images/90_tracking_incoming.png)


### Transaction Domestic
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.

### Transaction International
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.

### Tracking
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.

### Report
Lorem ipsum dolor sit amet consectetur adipisicing elit. Id, distinctio soluta minus magni autem ut vel dignissimos adipisci pariatur. Aliquam ea eligendi voluptas inventore a, magni, doloribus nihil mollitia ipsam numquam perferendis nisi quidem aspernatur ullam rem. Quasi, officiis et, at possimus iste iure enim nisi saepe libero quod aspernatur.
- #### Summary Cargo Plan
Lorem ipsum dolor sit amet consectetur, adipisicing elit. Neque, tempora ea. Debitis quisquam impedit officiis, accusamus nobis earum vitae minus, molestias recusandae odio amet ullam deleniti commodi omnis sed ab!

- #### Summary Incoming Domestic
Lorem ipsum dolor sit amet consectetur, adipisicing elit. Neque, tempora ea. Debitis quisquam impedit officiis, accusamus nobis earum vitae minus, molestias recusandae odio amet ullam deleniti commodi omnis sed ab!

- #### Summary Incoming International
Lorem ipsum dolor sit amet consectetur, adipisicing elit. Neque, tempora ea. Debitis quisquam impedit officiis, accusamus nobis earum vitae minus, molestias recusandae odio amet ullam deleniti commodi omnis sed ab!

- #### Summary Outgoing domestic
Lorem ipsum dolor sit amet consectetur, adipisicing elit. Neque, tempora ea. Debitis quisquam impedit officiis, accusamus nobis earum vitae minus, molestias recusandae odio amet ullam deleniti commodi omnis sed ab!

- #### Summary Outgoing International
Lorem ipsum dolor sit amet consectetur, adipisicing elit. Neque, tempora ea. Debitis quisquam impedit officiis, accusamus nobis earum vitae minus, molestias recusandae odio amet ullam deleniti commodi omnis sed ab!
