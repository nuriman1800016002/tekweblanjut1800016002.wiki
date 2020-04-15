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

