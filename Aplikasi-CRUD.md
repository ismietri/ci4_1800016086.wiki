### Nama : Ismie Tri Oktaviani
### NIM : 1800016086
### Teori : Kelas B
### Praktikum : Kelas D

# Aplikasi CRUD

1. Buka Folder Form Login yang sudah dibuat pada teks editor.

## Menambah Data Baru

2. Buat view baru dengan nama file **view_tambah_data.php** di app/Views, view berisi form HTML dengan action yang diarahkan ke **user/save**.

![1](https://user-images.githubusercontent.com/62318609/87617343-7ea89300-c741-11ea-9d44-fc3e503e7e2c.JPG)

![2](https://user-images.githubusercontent.com/62318609/87617345-7f412980-c741-11ea-89ef-d87335082220.JPG)

3. Menambahkan fungsi **tambah_data** dan **save** pada controller **User.php** di app/Controllers, fungsi tambah data berfungsi apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi saveUser untuk menyimpan datanya ke database lalu menampilkan data tersebut.

![3](https://user-images.githubusercontent.com/62318609/87617347-7fd9c000-c741-11ea-94c8-228f1495a78b.JPG)

4. Menambahkan fungsi **saveUser** dan **get_user** pada **M_user.php** di app/Models. Fungsi saveUser untuk menyimpan data. Fungsi get_user untuk menampilkan data.

![4](https://user-images.githubusercontent.com/62318609/87617336-7d776600-c741-11ea-9d1d-0f03a97b7120.JPG)

## Meng-edit data
5. Membuat view untuk menampilkan data, didalamnya terdapat menambahkan tombol / button tambah data, edit, delete. Untuk mengedit data dengan menambahkan link untuk memanggil form edit ke masing-masing baris data yang di tampilkan pada user_view.php di app/Views.

![5](https://user-images.githubusercontent.com/62318609/87618107-37230680-c743-11ea-814c-84ac78999278.JPG)

6. Menambahkan fungsi edit dan update di controller User. Fungsi edit untuk menampilkan form mengedit data, dan fungsi update untuk mengupdate data dari form ke database. 

![6](https://user-images.githubusercontent.com/62318609/87618110-39856080-c743-11ea-8fe3-6bad971e63a9.JPG)

7. Membuat view **edit_user_view.php** untuk form edit data user. view berisi form HTML dengan action yang diarahkan ke **user/updateData**.

![7](https://user-images.githubusercontent.com/62318609/87618097-325e5280-c743-11ea-8fee-71c0fed5ddbe.JPG)

![8](https://user-images.githubusercontent.com/62318609/87618099-34281600-c743-11ea-83ce-48e3ad281adf.JPG)

8. Menambahkan fungsi updateUser pada M_user.php untuk dipanggil dari controller User ketika mengupdate data ke database.

![9](https://user-images.githubusercontent.com/62318609/87618105-35f1d980-c743-11ea-9d70-a5112ccd5f15.JPG)

## Menghapus Data

9. Menambahkan link delete pada tampilan utama user_view.php di app/Views.

![10](https://user-images.githubusercontent.com/62318609/87618834-fdeb9600-c744-11ea-8164-b3eccb813ffd.JPG)

10. Menambahkan fungsi delete pada controller User, apabila tombol delete di klik akan arahkan ke method delete ini.

![11](https://user-images.githubusercontent.com/62318609/87618838-ff1cc300-c744-11ea-9dd0-66777545a130.JPG)

11. Menambahkan fungsi deleteUser pada M_user.php di app/Models, untuk menghapus user berdasarkan id yang dipilih.

![12](https://user-images.githubusercontent.com/62318609/87618827-fc21d280-c744-11ea-94e5-5acf6729e48a.JPG)

##Membuat alert ketika men-delete data

12. Untuk membuat alert dengan mengetikkan kode berikut pada user_view.php. Fungsi hapusData akan dikirim ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi, jika OK di klik maka akan mengarah ke controller user method delete.

![13](https://user-images.githubusercontent.com/62318609/87619146-b31e4e00-c745-11ea-91d7-bb27d746eb57.JPG)

## Output

### Ketika salah memasukkan Email/Password

![14](https://user-images.githubusercontent.com/62318609/87619338-35a70d80-c746-11ea-9a39-4c4a5af5d0c2.JPG)

### Ketika Login berhasil maka akan keluar tampilan seperti ini

![15](https://user-images.githubusercontent.com/62318609/87619388-51aaaf00-c746-11ea-9842-472971609855.JPG)

### Ketika diklik button tambah data akan keluar tampilan seperti ini

![16](https://user-images.githubusercontent.com/62318609/87619514-91719680-c746-11ea-87f8-209206b43778.JPG)

Isi Data

![17](https://user-images.githubusercontent.com/62318609/87619584-b6fea000-c746-11ea-9f93-735d6c3b5736.JPG)

Ketika diklik Save, maka data akan tertampil pada halaman berikut

![18](https://user-images.githubusercontent.com/62318609/87619655-e44b4e00-c746-11ea-8d31-74fabcc5c3df.JPG)

### Mengedit Data

![19](https://user-images.githubusercontent.com/62318609/87619697-ff1dc280-c746-11ea-9772-cecbecac293f.JPG)

![20](https://user-images.githubusercontent.com/62318609/87619690-fdec9580-c746-11ea-98aa-a263ed42db4f.JPG)

![21](https://user-images.githubusercontent.com/62318609/87619696-ff1dc280-c746-11ea-9842-43756fd59c14.JPG)

### Menghapus data

![22](https://user-images.githubusercontent.com/62318609/87619740-1ceb2780-c747-11ea-9391-02db2db8accd.JPG)

![23](https://user-images.githubusercontent.com/62318609/87619743-1eb4eb00-c747-11ea-9f5c-eef285eb61f4.JPG)