* Membuat project baru Angular dilakukan menggunakan command line (cmd) dengan menuliskan **ng new buku-alamat**
![buku_alamat_1](https://user-images.githubusercontent.com/62318730/79343344-7aa98100-7f58-11ea-9fb2-c60306e1af0e.png)

* Menggunakan Material Desain sebagai framework UI dengan menuliskan pada menggunakan command line (cmd) **ng add @angular/material**

![buku_alamat_3](https://user-images.githubusercontent.com/62318730/79344535-2bfce680-7f5a-11ea-977f-7302d032ce8e.png)

* Memasukkan modul komponen Material Desain kedalam modul **app.module.ts**
![buku_alamat_4](https://user-images.githubusercontent.com/62318730/79350133-46868e00-7f61-11ea-929c-6dcd860df90c.png)

* Memasukkan komponen desain pada app.component.html
![buku_alamat_5](https://user-images.githubusercontent.com/62318730/79350741-0673db00-7f62-11ea-8194-bb8b7211d4eb.png)

* Menambahkan CSS pada file app.component.css dengan kode
![buku_alamat_6](https://user-images.githubusercontent.com/62318730/79352626-4cca3980-7f64-11ea-9fb9-84196bef2a94.png)

* Membuat Component baru untuk membuat desain dialog. Melalui command line (cmd) dengan menuliskan **ng generate component tambah-alamat**

![buku_alamat_7](https://user-images.githubusercontent.com/62318730/79362457-d3851380-7f70-11ea-867b-2d91b82be815.png)

* Membuat desain HTML untuk menambahkan alamat baru. Pada file **tambah-alamat/tambah-alamat.component.html**
![buku_alamat_9](https://user-images.githubusercontent.com/62318730/79406836-436fba00-7fc2-11ea-8b84-213d951b5f11.png)

* Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**
![buku_alamat_8](https://user-images.githubusercontent.com/62318730/79406424-3e5e3b00-7fc1-11ea-9a78-6671fdf60b0b.png)

* Membuat Component baru untuk membuat desain dialog. Melalui command line (cmd) dengan menuliskan **ng generate component detail-alamat**

![buku_alamat_10](https://user-images.githubusercontent.com/62318730/79407729-ea088a80-7fc3-11ea-94b8-c67111c334c2.png)

* Menambahkan kode HTML berikut ini pada **detail-alamat.component.html**
![buku_alamat_11](https://user-images.githubusercontent.com/62318730/79409567-7c129200-7fc8-11ea-9410-d739bd257860.png)

* Membuat komponen dialog-konfirmasi menggunakan perintah **ng g c dialog-konfirmasi**. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular

![buku_alamat_12](https://user-images.githubusercontent.com/62318730/79412020-9ea7a980-7fce-11ea-927a-99ff14a1af8e.png)

* Menambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**

![buku_alamat_13](https://user-images.githubusercontent.com/62318730/79412146-f47c5180-7fce-11ea-8612-3aa5144074e2.png)

* menambahkan fungsi konfirmasi() pada **dialog-konfirmasi/dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol **Ya, Hapus!**

![buku_alamat_14](https://user-images.githubusercontent.com/62318730/79412681-483b6a80-7fd0-11ea-876a-b967408995fd.png)

* Memasang Codeigniter pada folder htdocs pada XAMPP,Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API

![buku_alamat_15](https://user-images.githubusercontent.com/62318730/79414195-322fa900-7fd4-11ea-9c4c-71c8906859ef.png)

* Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui command line (cmd)

![buku_alamat_16](https://user-images.githubusercontent.com/62318730/79451590-f961f500-8010-11ea-9336-e1aed315b704.png)

* Menuliskan kode berikut ini pada file **api.service.ts**
![buku_alamat_17](https://user-images.githubusercontent.com/62318730/79454348-4051e980-8015-11ea-937e-19d1d35f85ed.png)


* Membuat Mysql database baru dengan nama buku_alamat
![buku_alamat_18](https://user-images.githubusercontent.com/62318730/79453403-de44b480-8013-11ea-899b-e6f3498ee1db.png)

* Mengisi sample pada table yang telah di buat tadi
![buku_alamat_19](https://user-images.githubusercontent.com/62318730/79454483-81e29480-8015-11ea-9e10-4df2279987e1.png)

* Mengubah file pada application/config/database.php dan mengisikan buku_alamat pada atribut database
![buku_alamat_21](https://user-images.githubusercontent.com/62318730/79458822-937b6a80-801c-11ea-8266-b80dc0ea252c.png)

* Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![buku_alamat_22](https://user-images.githubusercontent.com/62318730/79459685-d853d100-801d-11ea-9375-bce010cb06c2.png)

* Memeriksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
![buku_alamat_20](https://user-images.githubusercontent.com/62318730/79459840-1d780300-801e-11ea-8725-7a5dcf0abd3f.png)

* Menambahkan kode pada tambah-alamat.component.ts untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data)
![buku_alamat_23](https://user-images.githubusercontent.com/62318730/79463127-a133ee80-8022-11ea-8488-5541b6c1cfff.png)

* Menambahkan kode pada detail-alamat.component.ts untuk membaca pada komponen HTML
![buku_alamat_25](https://user-images.githubusercontent.com/62318730/79464276-105e1280-8024-11ea-907e-0aa9b6af6bc8.png)

* Setelah Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini  **ng build --base-href ./**  Perintah tersebut akan menciptakan folder dist pada proyek Angular.