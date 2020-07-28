Langkah-langkah Membuat Form Login dan CRUD dengan Angular dan Rest Api CodeIgniter:

1. langkah pertama yaitu Instalasi Angular terlebih dahulu caranya ketik ng new buku-tamu pada cmd NodeJs jika menggunakan Windows lalu ketik Y.
2. Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? lalu pilih CSS.
3. Maka akan ada folder baru bernama buku-tamu. Kemudian masuk kedalam folder dengan cmd, caranya cd buku-tamu selanjutnya masuk ke server dengan cara ng serve.
4. Selanjutnya untuk memasang UI yaitu : component buku-tamu, detail-alamat, dialog-konfirmasi, login, dan tambah-alamat Caranya sebagai berikut: 

![1](https://user-images.githubusercontent.com/62325707/88685151-da9af080-d11f-11ea-8509-786262ec49b2.png)

![2](https://user-images.githubusercontent.com/62325707/88685153-db338700-d11f-11ea-9eeb-f20d37d1dff2.png)

![3](https://user-images.githubusercontent.com/62325707/88685156-dbcc1d80-d11f-11ea-8c04-e085e0c2f4d3.png)

![4](https://user-images.githubusercontent.com/62325707/88685158-dc64b400-d11f-11ea-87e0-c4f72356842f.png)

![5](https://user-images.githubusercontent.com/62325707/88685163-dcfd4a80-d11f-11ea-8214-d863e26c2be6.png)

![6](https://user-images.githubusercontent.com/62325707/88685166-dd95e100-d11f-11ea-8bcc-42974841fb55.png)

![7](https://user-images.githubusercontent.com/62325707/88685169-de2e7780-d11f-11ea-9b72-4948b17e6921.png)

![8](https://user-images.githubusercontent.com/62325707/88685170-dec70e00-d11f-11ea-81ca-eee9316eb536.png)

5. Setelah itu lalu lakukan ng serve, dan pastikan folder sebagai berikut:

<img width="157" alt="9" src="https://user-images.githubusercontent.com/62325707/88685173-df5fa480-d11f-11ea-8a25-f03b5022476f.png">

6. Selanjutnya kita buat folder material, dan didalamnya terdapat file material.ts seperti berikut:
![10](https://user-images.githubusercontent.com/62325707/88685175-dff83b00-d11f-11ea-8272-bf2e547aff9b.png)

7. Selanjutnya kita buka file app.module.ts dan import dan setting material desain, juga pada bagian material.ts, buku-tamu.component.css, buku-tamu.component.html,  buku-tamu.component.ts, detail-alamat.component.html, dialog-konfirmasi.component.html, dialog-konfirmasi.component.ts, login.component.css, login.component.html, tambah-alamatcomponent.html, tambah-alamat.component.ts.

8. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut:

![11](https://user-images.githubusercontent.com/62325707/88685176-e090d180-d11f-11ea-85e4-7ba7e63230fa.png)

9. Tuliskan kode sebagai berikut pada file api.service.ts:

![12](https://user-images.githubusercontent.com/62325707/88685178-e1296800-d11f-11ea-8696-8493ba455e0a.png)

10. Selanjutnya kita setting bagian app-routing.module.ts untuk melakukan link, agar bisa berpindah halaman, kodenya sebagai berikut:

![13](https://user-images.githubusercontent.com/62325707/88685182-e25a9500-d11f-11ea-9eb9-60fdda4220b8.png)

![14](https://user-images.githubusercontent.com/62325707/88685123-d53da600-d11f-11ea-9c36-3ea7cc1c407f.png)

11. Apabila kita ng serve, lalu tuliskan localhost:4200 pada browser maka hasilnya sebagai berikut:

<img width="309" alt="15" src="https://user-images.githubusercontent.com/62325707/88685128-d7076980-d11f-11ea-9270-bebfcd4379a0.png">

12. Apabila kita tuliskan email yang tidak terdaftar maka:

![16](https://user-images.githubusercontent.com/62325707/88685133-d7a00000-d11f-11ea-8622-55e10b17ac56.png)

13. Apabila email dan password tidak di isi maka akan muncul tampilan sebagai berikut:

![17](https://user-images.githubusercontent.com/62325707/88685134-d8389680-d11f-11ea-8c7d-da340e82f8d1.png)

![18](https://user-images.githubusercontent.com/62325707/88685135-d8d12d00-d11f-11ea-9eee-1be1c3e692be.png)

14. Apabila login dengan email dan password yang terdaftar maka akan masuk ke halaman seperti berikut tampilannya, tapi karena kita belum membuat database dan rest api codeigniter maka tampilannya hanya seperti berikut:

![19](https://user-images.githubusercontent.com/62325707/88685140-d8d12d00-d11f-11ea-9460-e10a38a25bb9.png)

15. Selanjutnya kita akan membuat Rest-Api dengan ci 3, langkah pertama yaitu buka localhost/phpmyadmin/ untuk membuat database, pastikan xampp sudah dinyalakan.

16. Setelah membuat database, lalu buat table dengan nama user yang berisi id, nama, hp, email, alamat, kota, propinsi, kode pos, dan password.

17. Selanjutnya adalah membuat rest-api, download codeigniter versi 3 lalu pindah ke folder htdocs lalu rename menjadi rest-api.

18. Setelah itu buka dan ubah database.php, autoload.php.

19. Selanjutnya buat file api.php di controller, lalu isikan kodenya.

20. Setelah rest-api selesai di buat maka jalankan xampp, lalu ng serve lagi, selanjutnya coba refres localhost:buku-tamu lalu coba login dan klik tambahkan data, selanjutnya isikan data:

![20](https://user-images.githubusercontent.com/62325707/88685146-d969c380-d11f-11ea-9213-6f8b3e7bdb5d.png)

21. Selanjutnya bisa klik edit untuk mengedit data, detail alamat untuk mengetahui berasal darimana seseorang.

22. Selanjutnya atau yang terakhir fungsi hapus sebagai berikut:

<img width="246" alt="21" src="https://user-images.githubusercontent.com/62325707/88685149-da025a00-d11f-11ea-8c12-c852009a284a.png">



