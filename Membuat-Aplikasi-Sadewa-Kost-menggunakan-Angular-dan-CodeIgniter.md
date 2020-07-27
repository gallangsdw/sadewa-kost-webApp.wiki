Hallo Gallang disini, dan ini adalah langkah-langkah Membuat Aplikasi Sadewa Kost menggunakan Angular dan CodeIgniter. Aplikasi yang kita buat kali ini memiliki fitur login dan beberapa fungsi dasar yang biasa dikenal dengan istilah CRUD (create, read, update, delete). Aplikasi ini akan membantu pemilik/pengelola kost dalam mencatat kwitansi pembayaran, pasti ibu saya akan sangat senang dengan adanya aplikasi ini.

### Daftar Isi


### Apa yang dibutuhkan?

1. Node Js
2. Angular CLI
3. Material design for Angular
4. XAMPP

### Membuat Project Angular

Cukup mudah untuk membuat project angular, silahkan buka `terminal` atau `command prompt` lalu ketikkan
```
ng n sadewa-kost
```
<img width="768" alt="ng n" src="https://user-images.githubusercontent.com/62320260/88557643-ad354080-d054-11ea-986e-0b2095bcbd16.PNG">

kemudian masuk ke folder project tersebut dan tulis perintah dibawah ini untuk menjalankan project
```
ng s
```
Jika sudah berhasil mari langsung ke step berikutnya

### Membuat Component Login

Karena kita akan membuat fitur login, maka yang pertama kita lakukan adalah membuat component loginnya. Caranya cukup mudah, tinggal ketikkan perintah dibawah ini pada `terminal` atau `command prompt`
```
ng g c login
```
kode diatas adalah penyederhanaan dari `ng generate component login` jika berhasil maka akan muncul folder baru pada project seperti dibawah ini

<img width="204" alt="component login" src="https://user-images.githubusercontent.com/62320260/88559071-909a0800-d056-11ea-9aa8-3bc3b998b828.PNG">

### Membuat Component Admin

Setelah membuat component login, lalu kita membuat component admin. Mirip seperti langkah sebelumnya, tinggal ketikkan perintah dibawah ini pada `terminal` atau `command prompt`
```
ng g c Admin
``` 
Sehingga akan muncul folder baru seperti berikut

<img width="202" alt="c admin" src="https://user-images.githubusercontent.com/62320260/88559069-90017180-d056-11ea-933e-042fe8d3b52c.PNG">

### Memasang Material Design

Setelah selesai membuat 2 component diatas, mari kita pasang MD terlebih dahulu, tuliskan perintah dibawah ini pada `cmd` atau `terminal`
```
ng add @angular/material
```

dalam pemasangan tersebut, anda bisa memilih berbagai theme. Preview dan Documentation bisa dilihat di [Angular Material UI](https://material.angular.io/) 