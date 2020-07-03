Nama : David Edy Kuncoro 

NIM : 1800016058

Kelas Teori : C

Kelas Praktikum : 

Langkah - Langkah Membuat Login Form Menggunakan CI4 : 

Pertama download terlebih dahulu Framework CI4. Setelah selesai download Framework CI4, silahkan di cek versi PHP yang ada pada laptop. Karena untuk Framework CI4 itu memerlukan versi php 7.2 keatas.

Langkah pengecekannya seperti berikut ini :
 
•	Buka text editor kemudian ketiklah kode berikut ini 

![image](https://user-images.githubusercontent.com/62317435/86427356-34bcb780-bd14-11ea-84c9-ca6fbdbf907e.png)

•	Setelah itu simpan ke dalam folder htdoc yang berada di Xampp dengan nama versi.php. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427368-3be3c580-bd14-11ea-9cee-4925967933ac.png)

•	Kemudian buka browser bebas, bisa chrome. Lalu ketik Localhost/namafolder/namafile. Contohnya seperti berikut ini { localhost/quiz/versi.php }, maka web browser akan muncul otomatis tampilan versi php dalam laptop anda. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427383-41d9a680-bd14-11ea-9ef2-27223465c5fd.png)

Setelah mengetahui versi php dalam laptop, kemudian extrak file Framework yang sudah di download tadi. Lalu copy ke dalam folder htdoc yang berada di dalam folder Xampp seperti berikut ini : 

Kemudian buka cmd di dalam folder tersebut, disini sebelum membuka cmd saya mengubah nama foldernya dari [ Framework-4.0-3 ] menjadi [ praktik ] agar mempermudah. Setelah muncul tampilan Cmd, ketik perintah { php sharp serve } untuk mengetes hasil instalasi framework CI4. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427396-4a31e180-bd14-11ea-9e7d-fc3529e6c7fd.png)

Untuk tampilan default CI4 { localhost:8080 }, disini saya menggunakan bukan default dari CI4. Saya mengetes framework menggunakan perintah { localhost/praktik/ } untuk melihat tampilan awal dalam framework CI4. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427428-5ddd4800-bd14-11ea-9983-c3b2edb45d09.png)

Kemudian pilih folder public hingga muncul tampilan seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427455-70578180-bd14-11ea-8d15-0ecc228ca6fa.png)

![image](https://user-images.githubusercontent.com/62317435/86427466-764d6280-bd14-11ea-851a-aa59a8d5004f.png)

Setelah selesai melihat tampilan dalam framework CI4. Selanjutnya kita mempersiapkan database. Kita buat database dengan nama prak. Kemudian kita buat juga tabel dengan nama user.

Input variabel apa saja yang diperlukan nanti dalam proses pembuatan login form. Disini saya menggunakan variabel { firstname, lastname, email(primarykey), password, date_created, date_update } lalu isi seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427479-7baaad00-bd14-11ea-8852-1b98b224b133.png)

Kemudian kita isi database terlebih dahulu dengan query { INSERT INTO `prak`.`user` (`firstname`, `lastname`, `email`, `password`, `date_created`, `date_update`) VALUES ('david', 'kuncoro', 'davidedyk19@gmail.com', '1234', '2020-07-16 08:55:43', '2020-07-10 08:55:47'); }. Nanti akan muncul hasilnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427498-8402e800-bd14-11ea-8f99-50e5769a212f.png)

Buka teks editor, disini saya menggunakan visual studio code. Kemudian buka folder praktik tadi hingga muncul di bagian kiri folder praktik seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427506-89603280-bd14-11ea-97e7-ba58f0902fe3.png)

Klik folder praktik kemudian pilih folder app, pilih lagi folder Config. Lalu buka App.php hingga muncul seperti berikut ini. Jika sudah pilih line 24, kemudian ubah yang ada di (“”) menjadi seperti yang ada di gambar berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427515-8e24e680-bd14-11ea-89d8-43eebfa5c1ba.png)

Scroll kebawah kemudian di line 36 hapus index.html . Jadi nanti isinya kosong. 

![image](https://user-images.githubusercontent.com/62317435/86427524-95e48b00-bd14-11ea-8ef2-44266fa92f60.png)

Setelah itu masih di folder Config, pilih database.php . Lalu akan muncul tampilan seperti berikut ini, nah disini kita isi beberapa data { username = ‘root’ , database=’prak’ }. Data yang kita isi yaitu username yang kita pakai { root } dan nama database yang telah kita buat tadi { prak }. Seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427532-9c730280-bd14-11ea-8533-38424648fca0.png)

Kemudian pilih file yang bernama env. Lalu rename file tersebut menjadi { .env } seperti contoh di gambar berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427557-ab59b500-bd14-11ea-8eb0-c8e49180618b.png)

Pada line 17 kita mengubah data menjadi { CI_ENVIRONMENT = development }. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427568-b1e82c80-bd14-11ea-9c4a-3ff9911affc2.png)

Kita buat folder baru di dalam folder public. Folder baru tersebut diberi nama { template } dimana di fodler ini nantinya akan berisi template login form. 

![image](https://user-images.githubusercontent.com/62317435/86427582-b9a7d100-bd14-11ea-8be2-69159c1bc118.png)

Setelah selesai membuat folder template, download template login form bebas ( disini saya menggunakan stisla ). Kemudian pindahkan seluruh file ke dalam folder (template), seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427608-c3313900-bd14-11ea-8e67-953045eb21d3.png)

Kemudian pilih folder app/config/Views , setelah di dalam folder Views buatlah folder dengan nama { templates } yang dimana disini akan berisi beberapa file. Setelah itu kita buat file didalam folder tersebut { content.php, footer.php, header.php, wrapper.php }. Jadi didalam folder { templates } terdapat 4 file php yaitu { header, content, footer, dan wrapper }. Seperti contoh berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427614-cb897400-bd14-11ea-98af-35b654fa23f9.png)

Kemudian masih di dalam folder Views, kita membuat 2 file baru yaitu login.php dan register.php . Dimana code dalam file ini nantinya akan kita panggil menjadi tampilan awal login form dan register. 

![image](https://user-images.githubusercontent.com/62317435/86427625-d2b08200-bd14-11ea-8889-7b35580761fb.png)


•	Membuat tampilan Login Form

Buka folder public/template/pages kemudian pilih { auth-login.html }, isi code ini adalah untuk tampilan login form. 


![image](https://user-images.githubusercontent.com/62317435/86427633-da702680-bd14-11ea-9ac3-d8f3e7fdc517.png)

Copy semua data yang ada di { auth-login.html }, kemudian paste di app/Config/Views login.php . Seperti berikut ini, lalu copy dari line 1 – 18. 

![image](https://user-images.githubusercontent.com/62317435/86427643-e52abb80-bd14-11ea-95b3-550f2f57b06f.png)

Kemudian buka file header.php , paste code seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427649-eb209c80-bd14-11ea-8428-604a3bc94369.png)

Lalu Copy dari line 101 -117, buka file footer dan paste codenya ke dalam file footer.php. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427656-f1af1400-bd14-11ea-8c77-d3252e512d54.png)

Kita tadi telah memisahkan 3 bagian dalam login form yaitu header untuk bagian atas, login untuk body, dan footer untuk bagian bawah. Selanjutnya buka folder Controllers kemudian  buat file { User.php } fungus file ini yaitu sebagai controllers . 

![image](https://user-images.githubusercontent.com/62317435/86427663-f83d8b80-bd14-11ea-81ce-6170ecf85c10.png)


Lalu pindah ke folder Views/templates/content.php . Isi code seperti berikut ini di dalam file content.php : 

![image](https://user-images.githubusercontent.com/62317435/86427676-0390b700-bd15-11ea-8c8f-3ecad6b37c72.png)

Kemudian pindah ke file { wrapper.php } , tambahkanlah code seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427682-08ee0180-bd15-11ea-8e05-9d5f75727791.png)


Sekarang kembali lagi kedalam folder Controllers/User.php, tambahkanlah code seperti berikut ini : 

[fungsi code disini merupakan untuk mengatur data yang akan tampil ]

![image](https://user-images.githubusercontent.com/62317435/86427691-0e4b4c00-bd15-11ea-9b89-2aa98e207c36.png)

Kemudian buka folder Config dan pilih file Router.php. Ubah file pada line ke 19 dan 33 { dari Home menjadi User } disini penggantian Controllers dilakukan karena fungsi tampil sudah dibuat didalam file User.php 

![image](https://user-images.githubusercontent.com/62317435/86427701-14412d00-bd15-11ea-827c-83e66e334a72.png)

Kemudian buka file header.php, buat link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 14 dan 15 yang diblok biru. { <?= base_url('template') ?> } maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

![image](https://user-images.githubusercontent.com/62317435/86427716-1b683b00-bd15-11ea-97e0-4fbb16a44a46.png)
Kemudian buka file footer.php, buat link_url untuk menyesuaikan file yang berada di folder lain seperti pada line 12 dan 13 yang diblok biru. { <?= base_url('template') ?> } maksudnya link url buat menyamakan data yang berada di folder template agar sesuai dengan css ataupun js nya.

![image](https://user-images.githubusercontent.com/62317435/86427730-23c07600-bd15-11ea-8663-1554b2bfeac6.png)

Setelah selesai, kita mencoba mengakses localhost:8080 untuk melihat hasil dari codingan login form. Seperti berikut ini  tampilannya : 

![image](https://user-images.githubusercontent.com/62317435/86427737-2a4eed80-bd15-11ea-8cad-e58081f5bc4e.png)


•	Membuat Tampilan Register

Kemudian kita akan membuat menu register, pertama pilih file { auth-register.html } yang berada di folder Public/pages. Kemudian salin seluruh code dan paste ke dalam file { register } dalam folder app/Views

![image](https://user-images.githubusercontent.com/62317435/86427745-32a72880-bd15-11ea-8350-a716a36362a5.png)

Setelah data di copy, kita akan menghapus bagian header dan footer. Karena bagian header dan footer tadi sudah dibuat pada file header.php dan footer.php 

![image](https://user-images.githubusercontent.com/62317435/86427762-405cae00-bd15-11ea-9fa0-6bff38fd8465.png)

![image](https://user-images.githubusercontent.com/62317435/86427771-481c5280-bd15-11ea-8db8-204ce1dc5d30.png)

![image](https://user-images.githubusercontent.com/62317435/86427792-5ff3d680-bd15-11ea-9047-d8a468b7e939.png)

Buka folder Controllers kemudian tambahkan code berikut pada file User.php. Penambahan method ini berfungsi agar dapat menampilkan menu register.

![image](https://user-images.githubusercontent.com/62317435/86427804-67b37b00-bd15-11ea-90ab-3f4f1d2c11e2.png)

Setelah selesai kita coba mengaksenya dengan localhost/praktik/public/user/register .php , nanti akan muncul tampilan seperti berikut ini. Jika tampilannya tidak sesuai bisa diatur sesuai dengan keinginan kita di folder app/config/Views/register.php . 

![image](https://user-images.githubusercontent.com/62317435/86427823-700bb600-bd15-11ea-9a1b-9f724dddddc5.png)

Kemudian kita membuat link url untuk pindah dari login form ke menu register { jadi ketika kita di dalam menu login kita cukup menekan buat akun untuk secara otomatis pindah ke laman register } seperti contoh gambar yang diberi tanda hijau : 

![image](https://user-images.githubusercontent.com/62317435/86427832-7732c400-bd15-11ea-8d77-614426af962b.png)

Caranya dengan menambahkan sedikit code {<a href="<?= base_url('user/register') ?>"> } pada bagian buat akun. Tujuan dari menambahkan code tersebut agar ketika kita mengklik  { Buat Akun } maka akan secara otomatis berpindah ke laman register. 

![image](https://user-images.githubusercontent.com/62317435/86427845-7d28a500-bd15-11ea-87f9-a2d832118bd7.png)

Contohnya seperti berikut ini ketika kita klik { Buat Akun } 

![image](https://user-images.githubusercontent.com/62317435/86427854-8285ef80-bd15-11ea-9405-2c6e5f75efc3.png)

Maka akan secara otomatis pindah ke laman register. 

![image](https://user-images.githubusercontent.com/62317435/86427860-89acfd80-bd15-11ea-9aaf-936bb4ecadad.png)

•	Membuat login form terhubung ke database

Pertama karena pada template tidak ada { name } pada tombol button, maka kita beri name terlebih dahulu. Untuk code nya cukup { name=”login” } , seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427865-8dd91b00-bd15-11ea-916c-27128cd3c4d6.png)

Kemudian kita mengecek apakah tombol button berfungsi jika kita klik tombol Login . Yaitu dengan memberi code logika { <? if (isset($_POST[‘login’])) { echo”Tombol berhasil”; ?> } seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427870-95002900-bd15-11ea-9103-49c2b5754be7.png)

Kemudian kita mengakses login form, dan isi email dan kata sandinya. Dikarenakan disini belum masuk pada koneksi dengan data yang berada di database. Jadi datanya bisa sembarang seperti dicontoh berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427881-9c273700-bd15-11ea-9ae1-bdbfc82a07b5.png)

Kemudian klik button Login, dan lihat di bagian bawah ada tulisan { Tombol berhasil } ini artinya tombol button bisa digunakan dan siap kedalam logika untuk menghubungkan data ke dalam database. Contoh berhasil seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427893-a0ebeb00-bd15-11ea-9f1f-761f93e68f4d.png)

Setelah itu kita membuat file koneksi terlebih dahulu. Untuk codenya  { <?php $conn = mysqli_connect("localhost","root","","prak");?> } , disini perintah mysqli_connect itu menghubung kan ke sql atau database. Kemudian (“localhost”,”root”,””,”prak”) itu maksudnya localhost karena kita berada di dalam folder htdoc xampp, root itu user dari database, yang kosong itu merupakan katasandi database { jika ada diisi, dan jika tidak ada bisa dikosongkan } , dan prak itu adalah nama database yang kita buat tadi. Contohnya kurang lebih seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427901-a5180880-bd15-11ea-8890-93231237a456.png)

Kemudian kita buat button login jika diklik maka akan mengakses koneksi yang telah kita bua tadi. Yaitu dengan code { include"../koneksi.php";} , ../ itu maksudnya letak file koneksi.php berada di luar folder Views. Contohnya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86427960-c842b800-bd15-11ea-9fa1-a002d1639d2e.png)

Kemudian kita membuat variabel inputan data, dengan code {$email        = $_POST['email'];$password     = $_POST['password'];} , $email dan $password merupakan variabel. Kemudian [‘email] dan [‘password’] itu merupakan data yang nantinya kita input di login form. Jadi pada proses ini juga dilakukan penyimpanan data yang diPOST melalui kolom email dan password. Untuk contoh kodingannya kurang lebih seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427969-ce389900-bd15-11ea-81cb-3ff831aca37c.png)

Lanjut ke dalam proses pengecekan data yang diinput dengan yang ada didatabase. Codenya  {$cek_email  = mysqli_query( $conn," Select * FROM user WHERE email ='$email'");} ,pada proses ini terdapat query { select * FROM user Where email =’$email’” } maksudnya query ini mengecek dalam tabel user dimana email yang ada didatabase apakah sama dengan email yang diinputkan pada variabel email.

![image](https://user-images.githubusercontent.com/62317435/86427977-d4c71080-bd15-11ea-8925-90674dbbfe29.png)

Lalu proses menghitung row, dimana dalam proses ini jika email yang diinput sama dengan yang didatabase akan diberi nilai = 1, jika email yang diinputkan tidak ada maka akan diberi nilai = 0. Codenya { $row    = mysqli_num_rows($cek_email);} ,contohnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86427983-d85a9780-bd15-11ea-830d-c9ef10f78700.png)

kemudian lanjut kedalam proses logika pengecekan data didalam row. Jika data dalam row == 1 atau ditemukan maka akan lanjut ke dalam proses seleksi password, dan jika data dalam row != 1 atau data tidak ditemukan maka akan ada alert/pemberitahuan bahwa email yang diinputkan salah atau tidak terdaftar. 
Codenya { if ( $row === 1 ) {} else { 
//alert username salah 
echo"<script> alert('Email salah atau Email tidak terdaftar')</script>"; }} ,seperti contoh berikut ini :  		

![image](https://user-images.githubusercontent.com/62317435/86427995-dd1f4b80-bd15-11ea-9a3d-c158ce0d8299.png)

Kemudian buat code untuk prosedur seleksi password, dengan fungsi { $fetch_password = mysqli_fetch_assoc($cek_email); } ,fungsi fetch ini untuk mengambil password dari database. Untuk contohnya kurang lebih seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428006-e6101d00-bd15-11ea-94f7-b8ba96cf32ac.png)

Kemudian lanjut ke perintah untuk mengecek password yang diinput itu sama atau tidak dengan password yang ada didalam database. Dengan code { $cek_password  = $fetch_password['password']; } ,seperti contoh berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428021-f627fc80-bd15-11ea-9f4b-6d2573cfcca5.png)

Lanjut kelogika pengecekan password yang diinput dengan yang ada didatabase,dengan 

code { 
if ( $cek_password <> $password ) {echo"<script>alert('Kata Sandi Salah')</script>";} 

else {echo"<script>document,location.href='maxim.php'</script>";} } 


disini jika $cek_password <> $password maka akan otomatis menampilkan alert/pemberitahuan bahwa Kata Sandi Salah. Sedangakan jika katasandi benar maka akan secara otomatis berpindah ke laman Maxim.com. Contohnya seperti berikut ini :


![image](https://user-images.githubusercontent.com/62317435/86428037-00e29180-bd16-11ea-81c4-a902e0975e3e.png)

Jika sudah menyelesaikan logika koneksi kedalam database. Sekarang kita lihat dahulu isi dalam tabel user yang ada di database kita. Dengan query { SELECT * FROM USER; } ,jika query tersebut dieksekusi maka akan tampil seluruh data yang ada di tabel user. Contohnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428051-08a23600-bd16-11ea-8ac7-fcfa7346f6e2.png)

Data yang ada didalam tabel User :

Email = caca@gmail.com password = 123456789

Email = davidedyk@gmail.com password = 12345qwer

Email = tekwebdb@yahoo.com password = prakci4

Kemudian kita akses lagi localhost:8080, setelah itu akan muncul tampilan seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428058-0d66ea00-bd16-11ea-8e75-66123aa0904c.png)

Jika kita langsung klik tombol login tanpa mengisi data email dan kata sandi. Maka akan muncul peringatan untuk wajib mengisi email dan kata sandi, seperti contoh berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428065-12c43480-bd16-11ea-9e0f-cc8222a009d1.png)

Sekarang kita mencoba mengisi data dengan kata sandi yang salah. Disini kita menggunakan email = davidedyk@gmail.com dan menggunakan katasandi = 1234. Contohnya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428069-1788e880-bd16-11ea-8dbe-0f33af83d1f8.png)

Muncul alert yang berisi “localhost:8080 says Kata sandi salah”, seperti contoh berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428076-1b1c6f80-bd16-11ea-8958-35071a8370db.png)

Sekarang kita coba untuk login tapi email yang kita inputkan itu tidak terdaftar dalam database. Disini kita menginput email = davidedyk19@gmail.com dan untuk katasandi = 12345qwer. Disini kita menggunakan katasandi yang benar namun email yang kita inputkan tidak sesuai yang ada didatabase, seperti contoh berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428081-1eaff680-bd16-11ea-8114-f7c467f27b8f.png)

Hasilnya akan memunculkan sebuah alert/peringatan bahwa Email salah atau Email tidak terdaftar. Seperti contoh berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428086-22dc1400-bd16-11ea-9f8d-f1b58961307d.png)

Kemudian kita mencoba login dengan data yang benar dan yang ada didalam database. Kita menggunakan email = tekwebdb@yahoo.com dan katasandi = . prakci4, seperti contoh berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428097-27a0c800-bd16-11ea-8dc3-710c36e994f7.png)

Klik button login, maka secara otomatis proses koneksi kedb berjalan dan akan muncul hasil nya “localhost:8080/maxim.php”, tampilan yang akan pindah ke Maxim.php jika database benar. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428105-2bcce580-bd16-11ea-8a8c-14f5dd80ad89.png)

•	Membuat data registrasi tersimpan kedalam database 

Pertama buka app/Models, kemudian bikin new file dengan nama M_user.php, dan masukkan code seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428113-31c2c680-bd16-11ea-92e4-33b86c854a83.png)

Kemudian tambahkan code { use CodeIgniter\Controller; use App\Models\M_user; } ,seperti contoh berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428211-68004600-bd16-11ea-869a-fcf4dc5e03f9.png)

Kemudian buat method regis yang berfungsi untuk menyimpan data inputan kedalam database. Codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428225-6df62700-bd16-11ea-94d7-5e40c017f9bc.png)

Kemudian tambahkan code { action="<?= base_url('User/regis')?>"} ,tujuannya agar method regis di Controllers berfungsi pada menu register.

![image](https://user-images.githubusercontent.com/62317435/86428233-73ec0800-bd16-11ea-98a2-0daaf6c5c7af.png)

•	Membuat Flash Data 

Pertama buka file User.php difolder app/Controllers. Setelah itu tambahkan code { session()-> setFlashdata('message','Registrasi'); }, dibawah $save. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428249-7a7a7f80-bd16-11ea-93e0-51003d3bc351.png)

Kemudian panggil bagian message yang dibuat pada file User.php di file login.php. Code berikut ini akan menampilkan pemberitahuan jika registrasi berhasil. Contoh codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428266-81a18d80-bd16-11ea-8e2f-64e006fe9fab.png)

Lalu kita buka menu register di localhost/praktik/public/user/register.php. Akan muncul tampilan seperti berikut ini, kemudian isi data seperti berikut ini : 

	Nama depan = Lionel 

	Nama Belakang = Messi


	Email = messi10@gmail.com

	Kata Sandi = messi12345


	Masukkan Lagi Kata Sandi = messi12345

Setelah mengisi data tersebut kemudian klik button Daftar. 

![image](https://user-images.githubusercontent.com/62317435/86428282-8a925f00-bd16-11ea-9346-5075bb9ac236.png)

Jika berhasil akan muncul Flashdata/pemberitahuan seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/86428298-92520380-bd16-11ea-81aa-59ba20e25be7.png)

Setelah berhasil, buka kembali sqlyog. Kemudian masukkan query “SELECT * FROM USER” untuk menampilkan semua data yang ada ditabel user. Seperti dicontoh data Lionel Messi yang melakukan registrasi sudah tersimpan didalam database kita. Seperti contoh berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428311-9aaa3e80-bd16-11ea-9236-584ff9892fed.png)

Kemudian kita mencoba login menggunakan akun yang sudah kita registrasi tadi. Kita isi Email = messi10@gmail.com dan katasandi = messi12345, seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428331-a138b600-bd16-11ea-995c-2e452c740531.png)

Kemudian kita mencoba login menggunakan akun yang sudah kita registrasi tadi. Kita isi Email = messi10@gmail.com dan katasandi = messi12345, seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428343-a72e9700-bd16-11ea-889f-7266510cdd66.png)

Secara otomatis karena datanya sudah tersimpan kedalam database. Maka akan langsung masuk ke dalam tampilan Maxim.php seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/86428353-b01f6880-bd16-11ea-951f-bd70d6b85d9f.png)
