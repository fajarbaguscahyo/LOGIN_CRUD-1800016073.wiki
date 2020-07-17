Welcome to the LOGIN_CRUD-1800016073 wiki!
*langkah awal yang harus kita lakukan sebelum nya membuka xampp

![1](https://user-images.githubusercontent.com/62321614/87800892-2c6a8d80-c879-11ea-83d0-bf0abd46514e.PNG)

* selanjutnya Kita akan menggunakan database yang sebelumnya kita buat pada  form login dimana halaman login ini akan di arahkan pada CRUD.


* Untuk tampilan dari halaman user sendiri  untuk memuat tombol  tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan 
  menampilkan dialog konfirmasi sebelum data dihapus.
![2](https://user-images.githubusercontent.com/62321614/87800894-2d032400-c879-11ea-8e01-414f6eb12618.PNG)
![3 2](https://user-images.githubusercontent.com/62321614/87800871-2674ac80-c879-11ea-9e8f-4f2ba4b5bc15.PNG)
![3 1](https://user-images.githubusercontent.com/62321614/87800896-2d9bba80-c879-11ea-8f5e-b5ab65ef5547.PNG)
![3 3](https://user-images.githubusercontent.com/62321614/87800879-28d70680-c879-11ea-9c80-66ca0829bd02.PNG)
*tampilan dari database yang saya buat berisi  
![Database](https://user-images.githubusercontent.com/62321614/87800888-2b396080-c879-11ea-8cb9-c945f7a8ee3c.PNG)
*. Membuat fungsi untuk menampilkan data
Kita akan membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut dimana di dalam tersebut berisi code sebagai berikut
*.adapun fungsi controller untuk menampilkan viewnya /hasil yang akan di tampilkan,dimana didlam controller ini terdapat fungsitambah data, save data, update data,delate data  
*.Sekarang kita akan membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode berikut.
Kita menggunakan html untuk membuat viewnya. Pada kode diatas menggunakan framework bootstrap untuk menyusun halaman tersebut supaya lebih rapi. Lalu kita juga sudah menambahkan tombol / button tambah data, edit, delete, dan juga logout. Kemudian kita juga menambahkan fungsi pada kode javascriptnya untuk memunculkan dialog konfirmasi apabila tombol hapus di klik.

Bila kita perhatikan pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambahdata akan kita buat juga nantinya.

Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.
![4 1](https://user-images.githubusercontent.com/62321614/87800883-296f9d00-c879-11ea-8856-a681eff4e042.PNG)
![42](https://user-images.githubusercontent.com/62321614/87800887-2a083380-c879-11ea-86bb-0656f5ffd079.PNG)
*
*.Membuat fungsi gunanya untuk menghapus data pada model yang 
Masih di dalam model M_user , fungsinya untuk menghapus data
*.hasil
![hasil1](https://user-images.githubusercontent.com/62321614/87801904-9f283880-c87a-11ea-9cf2-b9a769087ae0.PNG)
![hasil2](https://user-images.githubusercontent.com/62321614/87801910-a0596580-c87a-11ea-9ffa-7dd63590fc10.PNG)
![2](https://user-images.githubusercontent.com/62321614/87801914-a0f1fc00-c87a-11ea-86cd-abfffa0dcba5.PNG)




