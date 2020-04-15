1. Membuat project baru angular di Commandl ine(CMD) jika menggunakan windows atau aplikasi terminal jika menggunakan Linux, kemudian tuliskan perintah : **ng new buku-alamat**
![1](https://user-images.githubusercontent.com/62323154/79305048-cdfdde00-7f1c-11ea-8a2f-ceaa388e1f55.PNG)

2. Arahkan kedalam folder yang sudah dibuat tadi. Karena disini saya menggunakan windows maka dapat dilakukan dengan cara menuliskan perintah **cd /path/to/folder**. Setelah masuk kedalam folder aplikasi angular tulislah perintah **ng serve**, dan tanda proses ini berhasil adalah munculnya informasi **Compiled successfully**. Buka browser Anda dan arahkan ke alamat **localhost:4200**. 
![2](https://user-images.githubusercontent.com/62323154/79305316-609e7d00-7f1d-11ea-8a83-3a90be10e4f7.PNG)

### 3. Memasang template
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulislah perintah: **ng add @angular/material**.
![3](https://user-images.githubusercontent.com/62323154/79305998-9a23b800-7f1e-11ea-99cf-fb7236d7242a.PNG)

### 4. Menerapkan Template dalam Aplikasi
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
![10](https://user-images.githubusercontent.com/62323154/79307567-4a92bb80-7f21-11ea-8ac1-1e63a70dccc1.PNG)

5. Selanjutnya adalah memasukkan komponen MD kedalam file app.component.html. Hapus semua yang ada pada file tersebut dan ganti dengan komponen toolbar dibawah ini:

![11](https://user-images.githubusercontent.com/62323154/79307818-b543f700-7f21-11ea-924a-585d7fc418ae.PNG)

### 6. Membuat Desain UI
Desain User Interface (UI) yang akan kita buat adalah seperti pada gambar berikut:
![12](https://user-images.githubusercontent.com/62323154/79308003-0a800880-7f22-11ea-8e03-768521466f75.PNG)

### 7. Membuat Toolbar
- Tambahkan CSS pada file app.component.css dengan kode berikut ini:

![13](https://user-images.githubusercontent.com/62323154/79308559-00123e80-7f23-11ea-960b-6aed3f9784e6.PNG)
- Tambahkan modul komponen Button pada **app.module.ts**

![14](https://user-images.githubusercontent.com/62323154/79308788-7020c480-7f23-11ea-9fcb-bb2ab625348f.PNG)
- Tambahkan button pada app.component.html didalam Toolbar

![15](https://user-images.githubusercontent.com/62323154/79309089-ef15fd00-7f23-11ea-8969-8c08dded32b1.PNG)

### 8. Membuat Card Daftar Alamat
- Memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**

![16](https://user-images.githubusercontent.com/62323154/79309458-8713e680-7f24-11ea-89cd-d4212c7b3ee6.PNG)
- Membuat desain card pada **app.component.html**

![17](https://user-images.githubusercontent.com/62323154/79309694-e83bba00-7f24-11ea-88d1-4fc56a9dfccc.PNG)
- Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![18](https://user-images.githubusercontent.com/62323154/79309792-128d7780-7f25-11ea-9e33-4871ee71e5ce.PNG)
### Membuat List Menu
 Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. 

![19](https://user-images.githubusercontent.com/62323154/79310035-7adc5900-7f25-11ea-8d16-cb08afcb58dd.PNG)
Tambahkan kode pada bagian berikut ini pada **app.module.ts**:

![20](https://user-images.githubusercontent.com/62323154/79310249-d1e22e00-7f25-11ea-88c0-eab5fb2d3be3.PNG)

Pada **app.component.html**:

![21](https://user-images.githubusercontent.com/62323154/79310384-0bb33480-7f26-11ea-98d5-1ae095157138.PNG)

### 9. Dialog Penambahan Alamat
![23](https://user-images.githubusercontent.com/62323154/79310710-93993e80-7f26-11ea-8be1-e7b8c4aef42d.PNG)

Untuk menambahkan dialog ikuti langkah berikut:

Tambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**
![24](https://user-images.githubusercontent.com/62323154/79310857-c93e2780-7f26-11ea-9379-c598adeae5c5.PNG)

Membuat Component baru untuk membuat desain dialog. Melalui Commandline,tuliskan perintah **ng generate component tambah-alamat**

![4](https://user-images.githubusercontent.com/62323154/79311140-2cc85500-7f27-11ea-9028-18b48e0956a3.PNG)

Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut **EntryComponents** yang ada pada **app.module.ts**.

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/**tambah-alamat.component.html** buatlah kode HTML berikut:

![25](https://user-images.githubusercontent.com/62323154/79311612-e8898480-7f27-11ea-99d7-547acfc943b4.PNG)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file **app.component.ts**.

![26](https://user-images.githubusercontent.com/62323154/79311909-4fa73900-7f28-11ea-98ae-32e97e051037.PNG)

Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file **app.component.html**.

![27](https://user-images.githubusercontent.com/62323154/79312142-a7de3b00-7f28-11ea-882f-c3545b760ed4.PNG)

### 10. Membuat Dialog Detail Alamat
![28](https://user-images.githubusercontent.com/62323154/79312337-f390e480-7f28-11ea-8aa8-63f31bdcc114.PNG)

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal/commandline: **ng generate component detail-alamat**

![5](https://user-images.githubusercontent.com/62323154/79312531-38b51680-7f29-11ea-92f4-b6d06422a4c7.PNG)

Tambahkan kode HTML berikut ini pada **detail-alamat.component.html**:

![29](https://user-images.githubusercontent.com/62323154/79312753-8a5da100-7f29-11ea-83ee-6a98a51ca02e.PNG)

Tambahkan komponen **DetailAlamatComponent** pada EntryComponents dalam **file app.module.ts**. (Lihat langkah serupa pada bagian sebelum ini). Kemudian tambahkan komponen** DetailAlamatComponent** pada app.component.ts dan buat juga fungsi untuk membuka dialog.

![30](https://user-images.githubusercontent.com/62323154/79313064-fe984480-7f29-11ea-9872-c563b0c6c685.PNG)

Panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![31](https://user-images.githubusercontent.com/62323154/79313260-43bc7680-7f2a-11ea-93db-ceb677fdf129.PNG)

### Membuat Dialog Konfirmasi Hapus Data
![32](https://user-images.githubusercontent.com/62323154/79313393-75cdd880-7f2a-11ea-8fde-1a7ae0a8be2a.PNG)

Pertama, membuat komponen dialog-konfirmasi menggunakan perintah: **ng g c dialog-konfirmasi**

![6](https://user-images.githubusercontent.com/62323154/79313532-ad3c8500-7f2a-11ea-8f51-8d4bd95cafc1.PNG)

Kedua, Menambahkan **DialogKonfirmasiComponent** pada atribut entryComponents pada file **app.module.ts**.Import komponen DialogKonfirmasiComponent pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

![33](https://user-images.githubusercontent.com/62323154/79313704-f12f8a00-7f2a-11ea-9f9f-1c299dd648ea.PNG)

Ketiga, tambahkan kode HTML pada file **dialog-konfirmasi/dialog-konfirmasi.html**.

![34](https://user-images.githubusercontent.com/62323154/79313955-4d92a980-7f2b-11ea-8fe4-bd8ae2511db2.PNG)

Keempat, menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![35](https://user-images.githubusercontent.com/62323154/79314159-99455300-7f2b-11ea-8ab8-b81967fb1081.PNG)