### Nama : Ismie Tri Oktaviani
### NIM : 1800016086
### Teori : Kelas B
### Praktikum : Kelas D

## Mengecek versi PHP
1. Sebelum mendownload Framework CI4, mengecek versi PHP yang ada pada laptop. Karena untuk Framework CI4 itu memerlukan versi php 7.2 keatas. Dengan mengetik kode berikut.

![1](https://user-images.githubusercontent.com/62318609/86860249-b171dc00-c0ee-11ea-8867-93340980d892.JPG)

2. Setelah itu simpan ke dalam folder htdoc yang berada di Xampp dengan nama versi.php.

![2](https://user-images.githubusercontent.com/62318609/86860251-b20a7280-c0ee-11ea-8cb6-31a0aa1d7928.JPG)

3. Kemudian buka browser. Lalu ketik Localhost/namafolder/namafile. Contohnya seperti berikut ini **localhost/Versi/versi.php**, maka web browser akan muncul otomatis tampilan versi php dalam laptop anda.

![3](https://user-images.githubusercontent.com/62318609/86860253-b2a30900-c0ee-11ea-8245-59868ca60dcc.JPG)

## Instalasi Framework CI4

4.  Buka browser, kemudian masuk ke website **codeigniter.com/download**, kemudian download **Codeigniter 4**

![4](https://user-images.githubusercontent.com/62318609/86860254-b33b9f80-c0ee-11ea-8536-fc1dce6e9759.JPG)

5. Kemudian ekstrak hasil download.

![5](https://user-images.githubusercontent.com/62318609/86860257-b3d43600-c0ee-11ea-985b-66062f7944b7.JPG)

![6](https://user-images.githubusercontent.com/62318609/86860260-b46ccc80-c0ee-11ea-95ce-f607e08b605c.JPG)

6. Copy semua isi file, kemudian buat folder baru di xampp/htdocs dengan nama ci4APP, kemudian paste file.

![7](https://user-images.githubusercontent.com/62318609/86860264-b59df980-c0ee-11ea-923b-d2beb6ee6100.JPG)

7. Buka cmd, kemudian ketik kode berikut **c:\xampp\php\php spark serve** untuk menjalankan Framework CI4

![8](https://user-images.githubusercontent.com/62318609/86860266-b6369000-c0ee-11ea-9112-22807bbb56e4.JPG)

8. Untuk melihat dengan membuka browser, dengan mengetik **localhost:8080**

![9](https://user-images.githubusercontent.com/62318609/86860242-acad2800-c0ee-11ea-9b03-2074c7f4cce2.JPG)

## Membuat Form Login

1. Membuat database dengan nama **tekweb_form**, kemudian membuat table dengan nama **userform** yang berisi email dan password.

![1](https://user-images.githubusercontent.com/62318609/86862113-c3557e00-c0f2-11ea-8135-cbe39972dd83.JPG)

![2](https://user-images.githubusercontent.com/62318609/86862098-bc2e7000-c0f2-11ea-9fad-46a357993d07.JPG)

2. Buka folder yang tadi dibuat pada teks editor

![3](https://user-images.githubusercontent.com/62318609/86862408-555d8680-c0f3-11ea-85c6-4d709a220fa9.JPG)

3. Menghubungkan project CI4 dengan database yang dibuat. Buka folder app/config kemudian buka file database.php. Pada public default isi data seperti pada gambar.

![6a](https://user-images.githubusercontent.com/62318609/86862662-d288fb80-c0f3-11ea-8b32-320669adae82.JPG)

![6b](https://user-images.githubusercontent.com/62318609/86862661-d157ce80-c0f3-11ea-8929-7868dfc9b91f.JPG)

4. Buat sebuah model, buka folder app/models buat file baru dengan nama M_user.php. Buat struktur dari file seperti pada gambar.

![13a](https://user-images.githubusercontent.com/62318609/86862962-72df2000-c0f4-11ea-9c1d-0999c40b58a6.JPG)

![13b](https://user-images.githubusercontent.com/62318609/86862964-7377b680-c0f4-11ea-9482-c2f44dcf2073.JPG)

![13c](https://user-images.githubusercontent.com/62318609/86862960-71adf300-c0f4-11ea-8d0b-74a8ef2dc4e2.JPG)

5. Buat sebuah controller, buka folder app/controller buat file baru dengan nama Login.php. Buat struktur dari file seperti pada gambar.

![14](https://user-images.githubusercontent.com/62318609/86863416-555e8600-c0f5-11ea-9dfb-d9e6fdbbbffd.JPG)

![15a](https://user-images.githubusercontent.com/62318609/86863411-5394c280-c0f5-11ea-81c9-e39a43bde681.JPG)

![15b](https://user-images.githubusercontent.com/62318609/86863413-555e8600-c0f5-11ea-949e-2fa0042856df.JPG)

6. Buat sebuah view , buka folder app/view buat file baru dengan nama user_form.php. Kemudian isi dengan kode html form login, disini saya menggunakan bootstrap. Copy Started template bootstrap, ubah title menjadi Login Form.

![16](https://user-images.githubusercontent.com/62318609/86863551-9eaed580-c0f5-11ea-8d4e-19ef3a6415cc.JPG)

![17](https://user-images.githubusercontent.com/62318609/86863658-d9187280-c0f5-11ea-92eb-b7737cc0f56e.JPG)

![17b](https://user-images.githubusercontent.com/62318609/86863660-d9b10900-c0f5-11ea-9311-5cb5cc023beb.JPG)

![17c](https://user-images.githubusercontent.com/62318609/86863656-d74eaf00-c0f5-11ea-92da-79c0480e5b27.JPG)

7. Untuk membuat form-nya, copy dari bootstrap.

![18a](https://user-images.githubusercontent.com/62318609/86863973-84292c00-c0f6-11ea-941c-bd4d82e19da0.JPG)

![18b](https://user-images.githubusercontent.com/62318609/86863975-85f2ef80-c0f6-11ea-9bb7-45f3fedff7ed.JPG)

![18c](https://user-images.githubusercontent.com/62318609/86863979-87241c80-c0f6-11ea-9414-f1f053576935.JPG)

8. Mengecek hasil dengan membuka cmd

![19a](https://user-images.githubusercontent.com/62318609/86864104-c18db980-c0f6-11ea-8a7c-9d39db97834e.JPG)

![19b](https://user-images.githubusercontent.com/62318609/86864108-c3577d00-c0f6-11ea-8493-19a02f5ebb91.JPG)

9. Untuk mengakses view yang telah dibuat, ketik localhost:8080/Login.php

![19c](https://user-images.githubusercontent.com/62318609/86864351-3bbe3e00-c0f7-11ea-8238-322928ba8835.JPG)

10. Untuk merapihkan, dengan mengantur padding.

![20a](https://user-images.githubusercontent.com/62318609/86864503-7c1dbc00-c0f7-11ea-917d-3834b9c838e4.JPG)

![20b](https://user-images.githubusercontent.com/62318609/86864496-7aec8f00-c0f7-11ea-8858-87ffa0235948.JPG)

11. Pada form tambahkan action dan method. pada action arahkan pada base_url kemudian arahkan kepada login action.

![21](https://user-images.githubusercontent.com/62318609/86864667-cbfc8300-c0f7-11ea-8289-4ebde8982620.JPG)

12. Membuat function di Login.php dengan nama login_action

![22](https://user-images.githubusercontent.com/62318609/86864747-ef273280-c0f7-11ea-8ab3-4efc36c5765e.JPG)

13. Buat sebuah view , buka folder app/view buat file baru dengan nama user_view.php. Jadi ketika pengguna berhasil login, pengguna akan diarahkan ke user_view.php. Untuk isinya dapat menggunakan bootstrap Jumbrotron sebagai contoh halamannya. Copy kode, kemudian paste pada user_view.php

![23](https://user-images.githubusercontent.com/62318609/86865210-c6536d00-c0f8-11ea-956c-0eedd4cae859.JPG)

![23b](https://user-images.githubusercontent.com/62318609/86865219-c7849a00-c0f8-11ea-876c-eed34e761dc0.JPG)

![23c](https://user-images.githubusercontent.com/62318609/86865220-c81d3080-c0f8-11ea-9650-c98e08bd5cc7.JPG)

14. Buat sebuah controller, buka folder app/controller buat file baru dengan nama User.php. Buat struktur dari file seperti pada gambar.

![24](https://user-images.githubusercontent.com/62318609/86865483-4548a580-c0f9-11ea-9e37-1682c80faf6c.JPG)

![24b](https://user-images.githubusercontent.com/62318609/86865485-45e13c00-c0f9-11ea-9401-3f4937b0174d.JPG)

![24c](https://user-images.githubusercontent.com/62318609/86865481-44b00f00-c0f9-11ea-811d-950a7a203959.JPG)

15. Untuk mengecek hasilnya, buka browser. Ketik localhost:8080/User.php

![24d](https://user-images.githubusercontent.com/62318609/86865612-88a31400-c0f9-11ea-8648-29ad1400e14e.JPG)

16. Menambahkan alert jika user gagal login.

![25](https://user-images.githubusercontent.com/62318609/86865791-e59eca00-c0f9-11ea-909e-68fec742715f.JPG)

![26](https://user-images.githubusercontent.com/62318609/86865838-02d39880-c0fa-11ea-8a17-b92764b0bbdd.JPG)

![a](https://user-images.githubusercontent.com/62318609/86869158-44ffd880-c100-11ea-826e-c031c7817fc3.jpeg)

![b](https://user-images.githubusercontent.com/62318609/86869154-43ceab80-c100-11ea-9e04-8f45da490c0f.jpeg)

