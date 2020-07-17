Welcome to the LOGIN_CRUD-1800016073 wiki!
*langkah awal yang harus kita lakukan sebelum nya membuka xampp
* selanjutnya Kita akan menggunakan database yang sebelumnya kita buat pada  form login dimana halaman login ini akan di arahkan pada CRUD.
* Untuk tampilan dari halaman user sendiri  untuk memuat tombol  tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan 
  menampilkan dialog konfirmasi sebelum data dihapus.
*tampilan dari database yang saya buat berisi  
*. Membuat fungsi untuk menampilkan data
Kita akan membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut dimana di dalam tersebut berisi code sebagai berikut
*.adapun fungsi controller untuk menampilkan viewnya /hasil yang akan di tampilkan,dimana didlam controller ini terdapat fungsitambah data, save data, update data,delate data  
*.Sekarang kita akan membuat halaman untuk menampilkan datanya, di folder Views buat file dengan nama user_view kemudian tambahkan kode berikut.
Kita menggunakan html untuk membuat viewnya. Pada kode diatas menggunakan framework bootstrap untuk menyusun halaman tersebut supaya lebih rapi. Lalu kita juga sudah menambahkan tombol / button tambah data, edit, delete, dan juga logout. Kemudian kita juga menambahkan fungsi pada kode javascriptnya untuk memunculkan dialog konfirmasi apabila tombol hapus di klik.

Bila kita perhatikan pada button tambah data terdapat href="/user/tambahdata" yang artinya apabila tombol tersebut di klik, maka akan mengarah pada controller user kemudian memanggil fungsi tambahdata. Fungsi tambahdata akan kita buat juga nantinya.

Lalu dibagian button edit ada atribut href="/user/edit/<?= $row['user_id']; ?>" yang artinya ketikan button edit di klik akan mengarah ke controller user dan memanggil fungsi edit dengan mambawa parameter id sesuai dengan data yang dipilih.
*
*.Membuat fungsi gunanya untuk menghapus data pada model yang 
Masih di dalam model M_user , fungsinya untuk menghapus data
*.hasil

