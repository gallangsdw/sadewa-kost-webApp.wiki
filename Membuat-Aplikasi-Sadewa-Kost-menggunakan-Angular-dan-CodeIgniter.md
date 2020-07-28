Nama: Gallang Sadewa

NIM: 1800016063

Hallo Gallang disini, dan ini adalah langkah-langkah Membuat Aplikasi Sadewa Kost menggunakan Angular dan CodeIgniter. Aplikasi yang kita buat kali ini memiliki fitur login dan beberapa fungsi dasar yang biasa dikenal dengan istilah CRUD (create, read, update, delete). Aplikasi ini akan membantu pemilik/pengelola kost dalam mencatat kwitansi pembayaran, pasti ibu saya akan sangat senang dengan adanya aplikasi ini.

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

### Membuat Component Login dan Admin

Karena kita akan membuat fitur login, maka yang pertama kita lakukan adalah membuat component loginnya. Caranya cukup mudah, tinggal ketikkan perintah dibawah ini pada `terminal` atau `command prompt`
```
ng g c login
```
kode diatas adalah penyederhanaan dari `ng generate component login` jika berhasil maka akan muncul folder baru pada project seperti dibawah ini

<img width="204" alt="component login" src="https://user-images.githubusercontent.com/62320260/88559071-909a0800-d056-11ea-9aa8-3bc3b998b828.PNG">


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

Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang.

Buat folder `material` dan buat file `material.ts` didalam folder tersebut. Kemudian masukkan kode seperti berikut
```
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatRadioModule } from '@angular/material/radio';
import { MatSelectModule } from '@angular/material/select';
import { MatSliderModule } from '@angular/material/slider';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatMenuModule } from '@angular/material/menu';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatListModule } from '@angular/material/list';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatCardModule } from '@angular/material/card';
import { MatStepperModule } from '@angular/material/stepper';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatDialogModule } from '@angular/material/dialog';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';

export const MaterialDesign = [
   MatCheckboxModule,
   MatCheckboxModule,
   MatButtonModule,
   MatInputModule,
   MatAutocompleteModule,
   MatDatepickerModule,
   MatFormFieldModule,
   MatRadioModule,
   MatSelectModule,
   MatSliderModule,
   MatSlideToggleModule,
   MatMenuModule,
   MatSidenavModule,
   MatToolbarModule,
   MatListModule,
   MatGridListModule,
   MatCardModule,
   MatStepperModule,
   MatTabsModule,
   MatExpansionModule,
   MatButtonToggleModule,
   MatChipsModule,
   MatIconModule,
   MatProgressSpinnerModule,
   MatProgressBarModule,
   MatDialogModule,
   MatTooltipModule,
   MatSnackBarModule,
   MatTableModule,
   MatSortModule,
   MatPaginatorModule
]
```

<img width="659" alt="material ts" src="https://user-images.githubusercontent.com/62320260/88620447-494c5f80-d0c8-11ea-8ca0-f866f660367d.png">

Lalu buka `app.module.ts` dan sesuaikan kodenya seperti berikut
```
...
import { MaterialDesign} from './material/material';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
...
@NgModule({
  declarations: [
    AppComponent,
    LoginComponent,
    AdminComponent
  ],

  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
    FormsModule

  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }

```
kode diatas kita memasukkan/import material design yang sudah kita install tadi dan juda FormsModule untuk membuat Form

### Mengatur Router

Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman `app.component.ts`. Oleh sebab itu, file HTML terkait yakni `app.component.html` akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.

Buka file app.component.html dan sesuaikan kode seperti berikut:
```
<mat-toolbar>
  <span>Sadewa Kost</span>
</mat-toolbar>

<router-outlet></router-outlet>
```

<img width="492" alt="app html" src="https://user-images.githubusercontent.com/62320260/88620918-5f0e5480-d0c9-11ea-8bb4-897d2ac20896.PNG">

Kemudian buka file `app.routing-module.ts` dan sesuaikan kode menjadi seperti berikut:
```
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { LoginComponent } from './login/login.component'
import { AdminComponent } from './admin/admin.component'


const routes: Routes = [
  {
    path: 'login',
    component: LoginComponent
  },
  {
    path: '',
    redirectTo: 'login',
    pathMatch: 'full'
  },
  {
    path: 'admin',
    component: AdminComponent
  }
];


@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }

```

<img width="544" alt="app routing" src="https://user-images.githubusercontent.com/62320260/88621103-cfb57100-d0c9-11ea-87ef-5417ddfd0531.PNG">

Mari kita bahas sebentar tentang kode diatas, jika kita masuk ke localhost:4200 maka halaman akan diarahkan ke `path: 'login'`. Kemudian, `path: 'login'` akan mengarah ke komponen `LoginComponent`. Sehingga secara default halaman yang terbuka adalah halaman login. Jika kita berhasil login maka akan menuju ke `path: 'Admin'` dengan mengarahkan ke komponen `AdminComponent`, Jika login gagal atau kosong maka akan tetap didirect ke halaman login. Seperti itu kira-kira cara kerjanya.

### Membuat UI Login

Langkah berikutnya mari kita buat desain UI dari halaman login. buka file `login.component.html` dan ubah kodenya menjadi seperti dibawah
```
<div class="login-form-flex">
    <mat-card>
      <mat-form-field>
        <mat-label>Admin</mat-label>
        <input matInput [(ngModel)]="data.username">
      </mat-form-field>
      <mat-form-field>
        <mat-label>Password</mat-label>
        <input type="password" matInput [(ngModel)]="data.password">
      </mat-form-field>
      <mat-card-actions>
        <div class="button-flex-container">
          <button mat-raised-button color="primary" (click)="masuk(data)">Login</button>
        </div>
      </mat-card-actions>
    </mat-card>
  </div>
```

<img width="590" alt="login html" src="https://user-images.githubusercontent.com/62320260/88622386-ed380a00-d0cc-11ea-9f93-9f34bf51c90e.PNG">

Kemudian tambahkan kode pada `login.component.css` seperti berikut
```
.login-form-flex {
    display: flex;
    justify-content: center;
    margin-top: 160px;
  }
  
  .button-flex-container {
    display: flex;
    width: 100%;
    justify-content: flex-end;
  }
  
  mat-card {
    width: 30%;
  }
  
  mat-form-field {
    width: 100%;
  }
```
Selanjutnya adalah membuat fungsi login pada `login.component.ts` agar bisa masuk ke komponen admin. Kodenya sebagai berikut
```
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {

  constructor(
    public router: Router
  ) { }

  ngOnInit(): void {
  }

  data: any = {};
  masuk(data) {
    if ((data.username == 'ibu kost') && (data.password == '123')) {
      this.router.navigate(['/admin']);
    }
  }
}
```

<img width="563" alt="login ts 1" src="https://user-images.githubusercontent.com/62320260/88621902-be6d6400-d0cb-11ea-918b-3beb1542f9cc.PNG">

kode `if ((data.username == 'ibu kost') && (data.password == '123'))` berarti username yang digunakan adalah `ibu kost` dan passwordnya adalah `123`

Tampilan dari login seperti berikut

<img width="958" alt="contoh login" src="https://user-images.githubusercontent.com/62320260/88631764-e6b18e80-d0dc-11ea-8021-d849160e26e6.PNG">

### Membuat UI Admin

langsung kita buka file `admin.component.html` kemudian tuliskan kode berikut
```
<div class="container">
    <button class="btn-tambah" mat-flat-button color="accent">Buat Kwitansi</button>
    <mat-card>
      <mat-card-header>
        <mat-card-title>Kwitansi Pembayaran</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <mat-list>
          <mat-list-item>
            <img matListAvatar src="assets/fotoku kotak.jpg" alt="...">
            <h3 matLine> Nama</h3>
            <p matLine>
              <span> Rp.xxx.xxx </span>
            </p>
            <p matLine>
              <span>Tanggal</span>
            </p>
            <button mat-icon-button [matMenuTriggerFor]="menu">
                <mat-icon>menu</mat-icon>
              </button>
            <mat-menu #menu="matMenu">
                <button mat-menu-item >Detail</button>
                <button mat-menu-item >ubah</button>
                <button mat-menu-item >hapus</button>
              </mat-menu>
          </mat-list-item>
        </mat-list>
      </mat-card-content>
    </mat-card>
  </div>
```
> silahkan taruh foto pada folder assets

Lalu untuk file `admin.component.css` kita isikan seperti ini
```
.container {
    padding: 50px 100px 50px 100px;
  }
  
  .btn-tambah {
    margin-bottom: 20px;
  }
```
Jika sudah maka silahkan login dan hasil tampilan dari admin akan sebagai berikut

<img width="959" alt="contoh admin" src="https://user-images.githubusercontent.com/62320260/88632785-478d9680-d0de-11ea-8470-7ab1c0a9ac33.PNG">

Ciamik bukan? mari lanjut kelangkah berikutnya

### Komunikasi Angular dengan Server

Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

### Memasang API menggunakan Codeigniter

Kali ini kita akan menggunakan XAMPP unutk membuat web service, selengkapnya bacalah panduan https://www.niagahoster.co.id/blog/cara-instal-xampp/. 

API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk menggunakan API menggunakan Codeigniter. Kali ini kita akan menggunakan rest-api CI 3, jika anda ingin menggunakan CI 4 silahkan anda unduh pada [Rest-api CI 4](https://github.com/gallangsdw/rest-api-codeigniter-4) yang sudah saya buat sebelumnya, silahkan lakukan konfigurasi secara mandiri.

Silahkan anda download atau clone rest-api pada repository ini kemudian ekstrak lalu letakkan folder rest-api tersebut pada folder `xampp/htdocs/` 

### Membuat dan Mengkonfigurasikan Database dengan Rest-api

selanjutkan kita buat terlebih dahulu database yang kita butuhkan, kali ini saya membuat database bernama `sadewa_kost` dan tabel `kwitansi` dengan struktur sebagai berikut

<img width="666" alt="struktur db" src="https://user-images.githubusercontent.com/62320260/88637103-ecf73900-d0e3-11ea-8afd-13359ca1865e.PNG">

Jika Database sudah ada, selanjutnya adalah mengkonfigurasikannya dengan API. Silahkan buka Rest-api pada htdocs kemudian menuju file `config\database.php` lalu sesuaikan dengan kode berikut
```
$db['default'] = array(
	'dsn'	=> '',
	'hostname' => 'localhost',
	'username' => 'root',
	'password' => '',
	'database' => 'sadewa_kost',
	'dbdriver' => 'mysqli',
	'dbprefix' => '',
	'pconnect' => FALSE,
	'db_debug' => (ENVIRONMENT !== 'production'),
	'cache_on' => FALSE,
	'cachedir' => '',
	'char_set' => 'utf8',
	'dbcollat' => 'utf8_general_ci',
	'swap_pre' => '',
	'encrypt' => FALSE,
	'compress' => FALSE,
	'stricton' => FALSE,
	'failover' => array(),
	'save_queries' => TRUE
);
```

<img width="647" alt="api db" src="https://user-images.githubusercontent.com/62320260/88638142-46139c80-d0e5-11ea-8e7b-2e9a8dd0439b.PNG">

Selanjut, silahkan masuk folder `controllers` kemudian `Api.php` kemudian konfigurasikan tabel database seperti berikut
```
class Api extends BD_Controller {
    function __construct()
    {
        parent::__construct();
        header("Access-Control-Allow-Origin: *");
        $this->methods['users_get']['limit'] = 500; // 500 requests per hour per user/key
        $this->methods['users_post']['limit'] = 100; // 100 requests per hour per user/key
        $this->methods['users_delete']['limit'] = 50; // 50 requests per hour per user/key
        
        $this->load->helper(array('form', 'url'));
        
        date_default_timezone_set('Asia/Jakarta');
	}
	
	public function status_get()
    {
    		$this->response('OK',200);
    }
    
	public function data_get()
	{
		$data=$this->db->get('kwitansi');
		$this->response($data->result(),200);
	}
	public function data_post()
	{
		$data=$this->post();
		$result=$this->db->insert('kwitansi',$data);
		$this->response($result,200);
	}
	public function data_put()
	{
		$data=$this->put();
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->update('kwitansi',$data);
		$this->response($result,200);
	}
	public function data_delete()
	{
		$id=$this->uri->segment(3);
		$this->db->where('id',$id);
		$result=$this->db->delete('kwitansi');
		$this->response($result,200);
	}
	
	
}
```

<img width="554" alt="api controller" src="https://user-images.githubusercontent.com/62320260/88638146-4744c980-d0e5-11ea-8ad4-39e04a15f922.PNG">

Konfigurasi REST-API dengan database sudah berhasil dilakukan, mari kita lanjut kelangkah berikutnya\

### Mengatur Koneksi HTTP Angular

Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.

Pertama, kita perlu untuk memasang/import modul HTTP pada `app.module.ts` seperti tampak pada kode berikut
```
...
import { HttpClientModule } from '@angular/common/http';
...
...
imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
    FormsModule,
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### Membuat API service

Setelah itu, kita buat `api.service.ts` dengan menjalankan perintah berikut ini melalui `terminal`.
```
ng g service api
```

hasil dari perintah tersebut akan menghasilkan 2 file, buka file `api.service.ts` kemudian tulis kode seperti berikut
```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class ApiService {
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  constructor(private http: HttpClient) { }
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  baca()
  {
    return this.http.get(this.apiUrl+'data');
  }
  simpan(data)
  {
    return this.http.post(this.apiUrl+'data',data);
  }  
  ubah(data)
  {
    return this.http.put(this.apiUrl+'data/' + data.id ,data);
  }
  hapus(id)
  {
    return this.http.delete(this.apiUrl+'data/' + id);
  }
}
```

mari kita lihat kode diatas, disana kita tulis berbagai fungsi seperti `baca()`,`simpan()`,`ubah()`,`hapus()`,`status()` yang berguna untuk menjalankan CRUD (Create, Read, Update, Delete) dan menghubungkannya dengan REST-API ke database. 

### Menampilkan Data dari Database ke Angular

Langkah kali ini akan menampilkan data dari database ke angular. Silahkan buka `admin.component.ts`, disini kita akan membuat beberapa fungsi sekaligus biar lebih cepat, sesuaikan dengan kode dibawah
```
...
import {ApiService} from '../api.service';

@Component({
  selector: 'app-admin',
  templateUrl: './admin.component.html',  styleUrls: ['./admin.component.css']
})
export class AdminComponent implements OnInit {

  constructor(
    public dialog: MatDialog,
    public api:ApiService
  ) {
    this.getData(); //kode tambahan
  }
   //mengambil data pada server (kode tambahan)
   dataKwitansi:any=[];
   getData()
   {
     this.api.baca().subscribe(res=>{
       this.dataKwitansi=res;
     })
   }

  ngOnInit(): void {
  }

buatKwitansi() {
  const dialogRef = this.dialog.open(TambahDataComponent, {
    width: '450px',
  });
  dialogRef.afterClosed().subscribe(result => {
    this.getData();
  });
}


detailKwitansi(item)
{
  const dialogRef = this.dialog.open(DetailDataComponent, {
    width: '450px',
    data:item // tambahan kode
  });
  dialogRef.afterClosed().subscribe(result => {
    console.log('The dialog was closed');     
  });
}

konfirmasiHapus(id)
 {
		const dialogRef = this.dialog.open(DialogKonfirmasiComponent, {
			width: '450px',      
		});
		dialogRef.afterClosed().subscribe(result => {
			if(result == true)
			{
				console.log('Menghapus data');
        this.api.hapus(id).subscribe(res=>{
          this.getData();
        })
      }   
    });
  }

 editKwitansi(data)
 {
   const dialogRef = this.dialog.open(TambahDataComponent, {
     width: '450px',
     data:data
   });
   dialogRef.afterClosed().subscribe(result => {
     this.getData();    
   });
 }
}
```
<img width="582" alt="admin ts" src="https://user-images.githubusercontent.com/62320260/88666954-f47e0880-d10a-11ea-8550-3b9c820e9e19.PNG">

pada kode diatas kita langsung menambahkan beberapa fungsi seperti `public api:ApiService` untuk memanggil REST-API, `getData()` untuk menampilkan data dari database, `buatKwitansi()` yang nanti akan digunakan untuk menambahkan (Create) data, `detailKwitansi(item)` untuk menampilkan data secara lengkap, `konfirmasiHapus(id)` berguna untuk menghapus (delete) data sesuai dengan id nya, `editKwitansi(data)` sebagai fungsi Update data.

Apakah hanya itu saja? hohoho tentu saja tidak, langkah selanjutnya adalah melakukan perubahan kode pada `admin.component.html` seperti berikut
```
<div class="container">
    <button class="btn-tambah" mat-flat-button color="accent" (click)="buatKwitansi()">Buat Kwitansi</button>
    <mat-card>
      <mat-card-header>
        <mat-card-title>Kwitansi Pembayaran</mat-card-title>
      </mat-card-header>
      <mat-card-content>
        <mat-list>
          <mat-list-item *ngFor="let item of dataKwitansi">
            <img matListAvatar src="assets/fotoku kotak.jpg" alt="...">
            <h3 matLine> {{item.nama}}</h3>
            <p matLine>
              <span> {{item.terbilang}} </span>
            </p>
            <p matLine>
              <span>{{item.tanggal}}</span>
            </p>
            <button mat-icon-button [matMenuTriggerFor]="menu">
                <mat-icon>menu</mat-icon>
              </button>
            <mat-menu #menu="matMenu">
                <button mat-menu-item (click)="detailKwitansi(item)">Detail</button>
                <button mat-menu-item (click)="editKwitansi(item)">ubah</button>
                <button mat-menu-item (click)="konfirmasiHapus(item.id)">hapus</button>
              </mat-menu>
          </mat-list-item>
        </mat-list>
      </mat-card-content>
    </mat-card>
  </div>
```

<img width="649" alt="admin html 2" src="https://user-images.githubusercontent.com/62320260/88670657-86881000-d10f-11ea-88bf-bd41ee0838f9.PNG">

Ada beberapa penambahan kode yang dilakukan, yang pertama adalah `*ngFor="let item of dataKwitansi"` untuk memanggil data item pada dataKwitansi, lalu `{{item.nama}}` untuk menampilkan nama yang ada pada tabel database. Pada `button mat-menu-item`, kita sekaligus menuliskan (click) namun hal itu belum dapat dijalankan karena kita belum membuat componentnya. kalau kita lihat maka hasilnya akan seperti berikut

<img width="959" alt="hasil awal" src="https://user-images.githubusercontent.com/62320260/88667414-8b4ac500-d10b-11ea-9bc6-2a48fb87d5e9.PNG">

### Membuat Penambahan Data (Create)

Kali ini kita akan membuat dialog penambahan data, buka `cmd` atau `terminal` lalu ketikkan perintah berikut
```
ng g c tambah-data
```
setelah folder `tambah-data` sudah terbuat, lalu buka file `tambah-data.component.ts` disini kita akan menambahkan `ApiService`, dan fungsi `simpan(data)`. Kode sebagai berikut
```
import { MatDialogRef, MAT_DIALOG_DATA} from '@angular/material/dialog';
import {ApiService} from '../api.service';

@Component({
  selector: 'app-tambah-data',
  templateUrl: './tambah-data.component.html',
  styleUrls: ['./tambah-data.component.css']
})
export class TambahDataComponent implements OnInit {
  data:any={};
  constructor(
    public api:ApiService, 
    public dialogRef:MatDialogRef<TambahDataComponent>,
    @Inject(MAT_DIALOG_DATA) public itemData:any
    ) { 
      if(itemData != null){
        this.data=itemData;
      }
    }
  ngOnInit() {
  }
  simpan(data){
    if(data.id == undefined){
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }
}
```

Lalu kita akan membuat desain UI dari dialog penambahan data pada file `tambah-data.component.html`. kodenya seperti berikut
```
<h3 mat-dialog-title>Kwitansi Kost Sadewa</h3>
<div mat-dialog-content>
  <mat-form-field style="width: 100%;">
    <mat-label>Nama</mat-label>
    <input matInput [(ngModel)]="data.nama">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>terbilang (Rp)</mat-label>
    <input matInput [(ngModel)]="data.terbilang">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Perihal</mat-label>
    <input matInput [(ngModel)]="data.perihal">
  </mat-form-field>

  <mat-form-field style="width: 100%;">
    <mat-label>Tanggal</mat-label>
    <input matInput [(ngModel)]="data.tanggal">
  </mat-form-field>
</div>
<mat-dialog-actions>
  <span class="spacer"></span>
  <button mat-button mat-dialog-close>Cancel</button>
  <button mat-raised-button color="primary" [mat-dialog-close]="true" (click)="simpan(data)">Save</button>
</mat-dialog-actions>
```
<img width="650" alt="tambah html" src="https://user-images.githubusercontent.com/62320260/88670052-cf8b9480-d10e-11ea-9432-d357feb81ae1.PNG">

### Memperbarui Data (Update)

pada dasarnya, cara kerja dari Update data hampir sama dengan penambahan data, kita menggunakan form yang sama yaitu `tambah-data` sehingga kita hanya perlu menambahkan script pada `tambah-data.component.ts` seperti berikut
```
...
...
 simpan(data){
    if(data.id == undefined){
      this.api.simpan(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    } else {
      this.api.ubah(data).subscribe(res=>{
        this.dialogRef.close(true);
      })
    }
  }
}
```
<img width="616" alt="tambah ts" src="https://user-images.githubusercontent.com/62320260/88671704-d1eeee00-d110-11ea-9214-c82627f0680f.PNG">

### Menghapus data (Delete)

Untuk menghapus data, yang pertama kita buat adalah dialog konfirmasi hapus data dengan perintah seperti berikut
```
ng g c dialog-konfirmasi
```

jika sudah, langsung saja meluncur ke `dialog-konfirmasi.component.html` dengan kode seperti berikut
```
<div mat-dialog-content>   
    <p>Apakah Anda yakin akan menghapus data?</p>
    </div>
    <mat-dialog-actions>
        <span class="spacer"></span>
        <button mat-button mat-dialog-close>Batal</button>    
        <button mat-raised-button color="warn" (click)="konfirmasi()">Ya, hapus!</button>
    </mat-dialog-actions>
```
<img width="618" alt="hapus html" src="https://user-images.githubusercontent.com/62320260/88674604-3495b900-d114-11ea-8348-a0e6921ce9af.PNG">

Kemudian buka file `dialog-konfirmasi.component.ts` dan sesuaikan kode berikut
```
import { Component, OnInit } from '@angular/core';
import { MatDialogRef} from '@angular/material/dialog';

@Component({
  selector: 'app-dialog-konfirmasi',
  templateUrl: './dialog-konfirmasi.component.html',
  styleUrls: ['./dialog-konfirmasi.component.css']
})
export class DialogKonfirmasiComponent implements OnInit {

  constructor(
    public dialogRef:MatDialogRef<DialogKonfirmasiComponent>
  ) { }

  ngOnInit(): void {
  }
  konfirmasi()
  {
    	this.dialogRef.close(true);
  }
}
```

<img width="562" alt="hapus ts" src="https://user-images.githubusercontent.com/62320260/88674607-35c6e600-d114-11ea-9e5a-b1730400d4da.PNG">

Selesai! Mari kita lakukan testing terhadap webapp yang telah kita buat

### Hasil

Login dengan Username: ibu kost dan password: 123

<img width="960" alt="hasil login" src="https://user-images.githubusercontent.com/62320260/88674892-8dfde800-d114-11ea-956a-0a7837a9c7ff.PNG">

Hasil halaman admin

<img width="959" alt="hasil awal" src="https://user-images.githubusercontent.com/62320260/88675079-c1d90d80-d114-11ea-9b01-a61189b3bc31.PNG">

Hasil dialog Penambahan data

<img width="959" alt="hasil buat kwitansi" src="https://user-images.githubusercontent.com/62320260/88675171-dae1be80-d114-11ea-977a-1644867649d3.PNG">

Hasil simpan penambahan data

<img width="956" alt="hasil save buat" src="https://user-images.githubusercontent.com/62320260/88675877-a02c5600-d115-11ea-8abb-732a9385583d.PNG">

Hasil dari testing network saat post data

<img width="950" alt="testing network" src="https://user-images.githubusercontent.com/62320260/88677495-8db31c00-d117-11ea-9358-5d2262bab8ff.PNG">

Hasil Detail data

<img width="950" alt="hasil detail" src="https://user-images.githubusercontent.com/62320260/88676187-f8fbee80-d115-11ea-8497-2dc9825e8c53.PNG">

hasil dialog edit/update data

<img width="957" alt="hasil edit" src="https://user-images.githubusercontent.com/62320260/88676017-c94ce680-d115-11ea-89c7-67374853c8cb.PNG">

hasil simpan edit/update data

<img width="956" alt="hasil save edit" src="https://user-images.githubusercontent.com/62320260/88676080-dbc72000-d115-11ea-9743-a271d087cd54.PNG">

Kita coba menambah data baru lagi atas nama narenda wicaksono

<img width="957" alt="tambah narenda" src="https://user-images.githubusercontent.com/62320260/88676331-234dac00-d116-11ea-953f-d559a0b4c7df.PNG">

hasil dialog hapus data

<img width="959" alt="hapus narenda" src="https://user-images.githubusercontent.com/62320260/88676415-39f40300-d116-11ea-8a59-0256d9af593b.PNG">

hasil setelah menghapus data

<img width="956" alt="hasil save edit" src="https://user-images.githubusercontent.com/62320260/88676425-3e202080-d116-11ea-8410-4a4f9419d202.PNG">

### Tentang Penulis
> Wiki ini ditulis oleh Gallang Sadewa, beberapa langkah yang disertai dengan screenshot ada yang sedikit berbeda dari modul karena ada penyesuaian agar tidak terjadi error

> Made with love by [@gallangsdw](https://www.instagram.com/gallangsdw/)
