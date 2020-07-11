<br>
====================================<br><br>
<b>MEIDA SAFIRA_1800016025_TEKWEBLANJUT A</b>
<br><br>
====================================<br>


<h2>Langkah Membuat CRUD dengan CodeIgniter4</h2>
Ganti terlebih dahulu <b>return view(‘home_user’);</b> menjadi <b>return view(‘user_view’);</b> pada <b>Controlller/userr.php</b> agar saat kita nanti berhasil login akan langsung masuk ke <b>user_view</b><br><br>

![1](https://user-images.githubusercontent.com/62318532/87220854-ae4a4a80-c391-11ea-9499-0aeae4869bd4.png)<br><br>


<h1>MEMBUAT READ DATA</h1><br>

1. Buat sebuah Models yaitu <b>UserModel.php</b> pada folder <b>app/Models</b> kemudian ketik kode berikut :<br>
   
   ![2](https://user-images.githubusercontent.com/62318532/87220834-9c68a780-c391-11ea-86b0-ef53d84ecf1b.png)<br><br>
   keterangan :<br>
   * Menampilkan data tabel barang, dengan function **getUser()** dengan parameter $id<br>
   * Jika  parameter **$id === false** atau parameter tersebut diartikan jika <b>$id sama dengan salah</b> atau <b> $id tidak bernilai/not value</b>, maka table barang akan ditampilkan semua dengan **fungsi findAll()**<br>
   * Lalu else nya jika <b> $id != false</b>, atau memiliki nilai atau value, maka kembalikan data berdasarkan <b>id = $id</b> dengan fungsi <b>getWhere()</b><br>
   * Pada kode <b>$table = 'admin';</b> menunjukan bahwa model ini menggunakan table user, pada database.

2. Buat sebuah **Controller** yaitu **User.php** pada folder **app/Controller** kemudian ketik kode berikut :<br><br>
![3](https://user-images.githubusercontent.com/62318532/87220836-9f639800-c391-11ea-9faa-75a6070ba180.png)<br><br>

3. Buat sebuah **Views** yaitu **user_view.php** pada folder **app/Views** kemudian ketik kode berikut :<br><br>
![4](https://user-images.githubusercontent.com/62318532/87220837-a12d5b80-c391-11ea-817b-8f78d62b1622.png)<br><br>
   Data hasil query dalam variabel<b> $user</b> akan ditampilkan setiap barisnya dengan perintah <b>foreach</b>. Untuk menampilkan data dalam suatu kolom, menggunakan nama kolom dalam table di database.<br><br>

5. Kemudian Coba testing project kita ke url:<b> http://localhost:8080/user</b><br><br>
![5](https://user-images.githubusercontent.com/62318532/87220841-a2f71f00-c391-11ea-9a22-94b5fb2b7bf7.png)<br><br>


<h1>MEMBUAT CREAT DATA</h1><br>

1. Buka <b>app/views/user_view.php</b>, lalu tambahkan kodingan seperti tampilan dibawah ini:<br><br>
![6](https://user-images.githubusercontent.com/62318532/87220842-a4c0e280-c391-11ea-8804-7401fa321cca.png)<br><br>

2. Tambahkan fungsi **add_new** dan save pada controller **User.php di app/Controllers**<br><br>
![7](https://user-images.githubusercontent.com/62318532/87220845-a68aa600-c391-11ea-8dd6-c09d12228b26.png)<br><br>

3. Tambahkan function **saveUser** pada **app/Models/UserModel.php**<br><br>
![8](https://user-images.githubusercontent.com/62318532/87220847-a9859680-c391-11ea-90d8-648cee5d55f3.png)<br><br>

4. Saat kita **klik** tambah maka akan muncul **halaman add_user_view**<br><br>
![sblm9](https://user-images.githubusercontent.com/62318532/87220882-dc2f8f00-c391-11ea-87e7-5695ee2f5cca.png)<br><br>

5. Akan tampil<br><br>
![9](https://user-images.githubusercontent.com/62318532/87220851-ab4f5a00-c391-11ea-93ba-96cbf87a5378.png)<br><br>

6. Coba kita isikan datanya<br><br>
![10](https://user-images.githubusercontent.com/62318532/87220853-ad191d80-c391-11ea-8166-e7871a48bdeb.png)<br><br>


7. Lalu datanya akan ditambahkan, akan muncul seperti tampilan seperti berikut ini,<br><br>
![11](https://user-images.githubusercontent.com/62318532/87220862-c0c48400-c391-11ea-9e6f-a72850dcd75e.png)<br><br>


<h1>MEMBUAT UPDATE/EDIT DATA</h1><br>

1. Untuk update data, kita akan tambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada <b>user_view</b> di **app/Views**, sehingga menjadi sebagai berikut : <br><br>
![12](https://user-images.githubusercontent.com/62318532/87220865-c326de00-c391-11ea-82e6-b5aec4d52787.png)<br><br>

2. Tampilanya setelah ditambah edit<br><br>
![13](https://user-images.githubusercontent.com/62318532/87220866-c4f0a180-c391-11ea-82c7-63aa65dd148a.png)<br><br>

3. Kemudian kita tambahkan fungsi **edit dan update di controller User**. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate data dari form ke database.<br><br>
![14](https://user-images.githubusercontent.com/62318532/87220868-c621ce80-c391-11ea-9423-54c4ad0b98b0.png)<br><br>

4. Kita buat **view edit_user_view.php** untuk form edit data user sebagai berikut<br><br>
![15](https://user-images.githubusercontent.com/62318532/87220870-c7eb9200-c391-11ea-81a6-e0433d7bebe1.png)<br><br>

5. kita klik <b>edit</b><br><br>
![16](https://user-images.githubusercontent.com/62318532/87220872-cc17af80-c391-11ea-9bce-f50c2077c9fe.png)<br><br>

6. Setelah klik edit akan muncul seperti tampilan dibawah ini<br><br>
![17](https://user-images.githubusercontent.com/62318532/87220875-cd48dc80-c391-11ea-90ef-726c43e4bb27.png)<br><br>

7. Kita coba edit datanya seperti ini<br><br>
![18](https://user-images.githubusercontent.com/62318532/87220877-cf12a000-c391-11ea-8d86-119111d358e2.png)<br><br>

8. Setelah kita klik update<br><br>
![19](https://user-images.githubusercontent.com/62318532/87220878-cfab3680-c391-11ea-83d0-13ffe876e5db.png)<br><br>


<h1>MEMBUAT DELETE DATA</h1><br>

1. Tambahkan link untuk aksi Delete di tampilan utama <b>user_view.php</b>, sebagai berikut :<br><br>
![20](https://user-images.githubusercontent.com/62318532/87220879-d0dc6380-c391-11ea-8aaf-d94b767b3987.png)<br><br>

2. Tampilan setelah ditambahkan aksi delete<br><br>
![21](https://user-images.githubusercontent.com/62318532/87220883-dd60bc00-c391-11ea-9da3-0d4e6a4e22dd.png)<br><br>

3. Kemudian pada controller <b>User.php</b> tambahkan fungsi <b>delete</b><br><br>
![22](https://user-images.githubusercontent.com/62318532/87220885-de91e900-c391-11ea-825f-c3acb1fd27b1.png)<br><br>

4. Tambahkan fungsi <b>deleteUser</b> pada <b>ModelUser.php</b> untuk menghapus user berdasarkan id yang dipilih pada link<br><br>
![delete](https://user-images.githubusercontent.com/62318532/87221574-3717b500-c397-11ea-8b6c-0eea42c6f30d.png)

5. Tampilan saat delete diklik maka akan muncul <b>alert Apakah ianda yakin akan menghapus ?</b><br><br>
![23](https://user-images.githubusercontent.com/62318532/87220887-e05bac80-c391-11ea-865b-5ea3f501dab4.png)<br><br>

6. Setelah di klik Ok maka akan terhapus, seperti tampilan dibawah ini<br><br>
![24](https://user-images.githubusercontent.com/62318532/87220881-d9cd3500-c391-11ea-8648-370795275368.png)<br><br>


<h1>TAMPILAN KESELURUHAN</h1><br>

1. Pertama masuk login<br><br><br>
![sebeluma1](https://user-images.githubusercontent.com/62318532/87220995-e9994900-c392-11ea-8601-02b66a9439b6.png)<br><br>

2. Kemuadian setelah <b>berhasil login</b> maka akan masuk ke tampilan tabel user seperti tampilan dibawah ini<br><br><br>
![a](https://user-images.githubusercontent.com/62318532/87220955-9c1cdc00-c392-11ea-8f86-89d8ec3bcabc.png)<br><br>

3. Coba klik <b>Tambah</b><br><br>
![a](https://user-images.githubusercontent.com/62318532/87220955-9c1cdc00-c392-11ea-8f86-89d8ec3bcabc.png)<br><br>

4. Isikan datanya<br><br>
![b](https://user-images.githubusercontent.com/62318532/87220956-9f17cc80-c392-11ea-8179-b273ebd613f8.png)<br><br>


5. Setelah <b>klik save</b> maka data akan ditambahkan pada kolom user<br><br>
![c](https://user-images.githubusercontent.com/62318532/87220957-a2ab5380-c392-11ea-9bd7-f441e18a995c.png)<br><br>

6. Sekarang<b> klik Edit</b> maka akan muncul tampilan edit_user sepeti tampilan dibawah ini<br><br>
![d](https://user-images.githubusercontent.com/62318532/87220959-a3dc8080-c392-11ea-9a52-bd173ceba5b9.png)<br><br>

7. Edit datanya lalu <b>klik update</b><br><br>
![e](https://user-images.githubusercontent.com/62318532/87220960-a5a64400-c392-11ea-9283-6de67d74a50b.png)<br><br>

8. Tampilan setelah update data<br><br>
![f](https://user-images.githubusercontent.com/62318532/87220962-a6d77100-c392-11ea-913b-633cafb8b67c.png)<br><br>
<br><br>

9. Selanjutnya kita coba <b>klik delete</b>, Tampilan saat delete diklik maka akan muncul <b>alert Apakah ianda yakin akan menghapus ?</b><br><br>
![g](https://user-images.githubusercontent.com/62318532/87220968-b2c33300-c392-11ea-9d15-657ce5cef7c8.png)
<br><br>

10. Setelah di <b>klik OK</b> maka akan terhapus, seperti tampilan dibawah ini<br><br>
![h](https://user-images.githubusercontent.com/62318532/87220967-b0f96f80-c392-11ea-8398-77c02dc3dff4.png)<br><br>
<br><br><br><br>



<h1>LANGKAH PUSH FILE KE GITHUB</h1><br>

Pertama kita klik kanan pada folder file <b>CI, lalu klik “Git Bash Here"</b><br><br>
![git1](https://user-images.githubusercontent.com/62318532/87222950-8dd6bc00-c3a2-11ea-837c-d85002dfc045.png)<br><br>

Maka akan tampil command git bash seperti dibawah ini, dan ketik perintah  <b>git init</b><br><br>
![git2](https://user-images.githubusercontent.com/62318532/87222952-9202d980-c3a2-11ea-98cb-23534685b211.png)<br><br>

Lanjut ketik perintah <b>git add .</b><br><br>
![git3](https://user-images.githubusercontent.com/62318532/87222954-93340680-c3a2-11ea-846c-b533e07ba8eb.png)<br><br>

Selanjutnya ketik: <b>git commit –m Tekweblanjut_Login_CRUD_1800016025</b><br><br>
![git4](https://user-images.githubusercontent.com/62318532/87222956-962ef700-c3a2-11ea-952f-8c4a0fe29192.png)<br><br>

Berikutnya ketikkan <b>git remote add origin https://github.com/MeidaSafira/Tekweblanjut_Login_CRUD_1800016025.git</b><br><br>
![git5](https://user-images.githubusercontent.com/62318532/87222970-b363c580-c3a2-11ea-8781-e5a0536c2db2.png)<br><br>

Lalu ketik <b>git push -u origin master</b>, Sesaat kemudian, proses upload pun berlangsung.<br><br>
![git6](https://user-images.githubusercontent.com/62318532/87222971-b494f280-c3a2-11ea-8fe5-f66888af9870.png)<br><br>

Hasilnya dapat dilihat pada guthub, seprti tampilan dibawah ini<br><br>
![git7](https://user-images.githubusercontent.com/62318532/87222965-aba42100-c3a2-11ea-9871-2648040257d1.png)<br><br>






