Welcome to the tekweb_buku-alamat_1800016042 wiki!
MEMBUAT BUKU-ALAMAT
langkah- langkah:
1. Pengantar
   Kita akan membuat Aplikasi yaitu aplikasi buku alamat yang memenuhi 
   fungsional dasar CRUD (Create, Read, Update, 
   Delete) data. Dengan menggunakan angular. Mengapa Angular?
   Angular adalah framework berbasis NodeJS untuk membangun sistem 
   berorientasi klien yang dibuat oleh Google. Aplikasi 
   yang dibuat menggunakan angular dapat di deploy ke berbagai macam 
   perangkat (cross platform). Aplikasi yang dibuat 
   menggunakan Angular dapat di distribusikan melalui website , 
   Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga 
   desktop (Linux, Mac, Windows).
2. aplikasi sebelum menginstal angular  adalah node js.
3. memulai membuat project baru Angular dilakukan menggunakan command 
   line (cmd) NodeJs jika menggunakan Windows atau 
   aplikasi Terminal jika menggunakan Linux. Tulislah perintah 
   berikut:
   **ng new buku-alamat**
   ![](![1](https://user- 
   images.githubusercontent.com/62323333/80113346-62ff7780-85ac-11ea- 
   9a68-24cced8ac83d.jpg))
   Perintah tersebut akan menghasilkan output Would you like to add 
   Angular routing? (y/N). Ketik y untuk membuat Angular 
   Routing yang berfungsi untuk mengatur navigasi halaman.
   Selanjutnya akan muncul pertanyaan Which stylesheet format would 
   you like to use?. Pilihlah CSS untuk membuat 
   pengaturan style desain menggunakan CSS.
4. Setelah terminal masuk kedalam folder aplikasi Angular tulislah 
   perintah ng serve seperti pada gambar berikut:
   Tanda proses ini berhasil adalah munculnya informasi Compiled 
   successfully. Buka browser Anda dan arahkan ke alamat 
   localhost:4200. Artinya sistem Angular membuat server portable yang 
   dapat diakses pada alamat domain localhost dengan 
   port 4200.
   ![2](https://user-images.githubusercontent.com/62323333/80113731- 
   e1f4b000-85ac-11ea-8a5e-e192e1229ded.jpg)
5. Struktur File Angular
   File utama pengembangan ada pada folder app. Folder tersebut berisi 
   beberapa file diantaranya:
•	app-routing-module.ts untuk mengatur navigasi.
•	app.component.css untuk membuat style desain user interface
•	app.component.html untuk membuat desain user interface.
•	app.component.spec.ts
•	app.component.ts untuk menuliskan perintah-perintah program 
        termasuk algoritma.
•	app.module.ts file utama aplikasi untuk mengatur library- 
        libary yang digunakan termasuk mengatur routing dan 
        component yang digunakan.
6. Memasang Template
   Material desain dapat diakses melalui http://material.angular.io. 
   Untuk mengintegrasikan MD kedalam project Angular 
   tulis perintah berikut ini:
   ![3 2](https://user-images.githubusercontent.com/62323333/80114828- 
   38162300-85ae-11ea-9f50-8a6cbfcba5d2.jpg)
7. Menerapkan Template dalam Aplikasi
   Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi 
   dengan langkah berikut ini:
8. Memasukkan modul komponen Material Desain kedalam modul 
   app.module.ts
   Buka file app.module.ts dan import modul maerial desain seperti 
   pada kode program berikut:
   ![4](https://user-images.githubusercontent.com/62323333/80133734- 
   e084b100-85c7-11ea-9dad-a15121ef6596.jpg)
9. Memasukkan komponen desain pada app.component.html
   Modul Toolbar sudah dimasukkan pada tahap pertama. Selanjutnya 
   adalah memasukkan komponen MD kedalam file app.component.html. 
   Hapus semua yang ada pada file tersebut dan ganti dengan 
   komponen toolbar dibawah ini:
   ![5](https://user- 
   images.githubusercontent.com/62323333/80134167-89cba700-85c8- 
   11ea-8274-a0369ed602aa.jpg)
10.Membuat Desain UI
   Desain User Interface (UI) yang akan kita buat adalah seperti 
   gambar berikut ini:
   Alur aktivitas yang akan kita buat adalah sebagai berikut:
11. Pengguna menekan tombol Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir 
    data alamat.
12. Setiap daftar alamat berisi 3 menu yaitu DETAIL, EDIT, dan DELETE. Menu detail akan membuka dialog detail alamat. Menu 
    Edit akan membuka dialog edit data. Menu delete akan membuka dialog konfirmasi penghapusan data.
    ![6](https://user-images.githubusercontent.com/62323333/80135379-5be76200-85ca-11ea-89ee-ccb0c90e5ef2.jpg)
13. Membuat Toolbar
14. Tambahkan CSS pada file app.component.css dengan kode berikut ini:
    ![7](https://user-images.githubusercontent.com/62323333/80136017-55a5b580-85cb-11ea-921a-b0712aed3366.jpg)
15. Tambahkan modul komponen Button pada app.module.ts
    ![8](https://user-images.githubusercontent.com/62323333/80136024-58080f80-85cb-11ea-8a6e-5e8f12ae3afe.jpg)
16. Tambahkan button pada app.component.html didalam Toolbar
    ![9](https://user-images.githubusercontent.com/62323333/80136030-59d1d300-85cb-11ea-83e0-7ca80b282775.jpg)
17. Membuat Card Daftar Alamat
18. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
    ![10](https://user-images.githubusercontent.com/62323333/80136552-0e6bf480-85cc-11ea-9105-1395be600dfe.jpg)
19. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu 
    Anda perlu menambahkan gambar dengan nama avatar.png
    ![11](https://user-images.githubusercontent.com/62323333/80137178-10828300-85cd-11ea-8e84-3f532978ef4b.jpg)
20. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan 
    kiri serta batas 50px di atas dan bawah.
    ![12](https://user-images.githubusercontent.com/62323333/80137182-12e4dd00-85cd-11ea-8412-221d2482db8e.jpg)
21. Membuat List Menu
    aftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE.
    ![13](https://user-images.githubusercontent.com/62323333/80137154-052f5780-85cd-11ea-9929-1b7482fa14d9.jpg)
    Cara membuat list menu adalah 
22. Tambahkan kode pada app.module.ts
    ![14](https://user-images.githubusercontent.com/62323333/80137835-14fb6b80-85ce-11ea-8610-438edbf48fde.jpg)
23. Tambahkan kode pada app.component.html
    ![15](https://user-images.githubusercontent.com/62323333/80137842-175dc580-85ce-11ea-8a03-95539bd57348.jpg)
24. Dialog Penambahan Alamat
    Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti 
    pada gambar berikut:
    ![16](https://user-images.githubusercontent.com/62323333/80138185-9f43cf80-85ce-11ea-9ac9-8af0b2a4e0ce.jpg)
    Untuk menambahkan dialog ikuti langkah berikut:
25. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
    ![17](https://user-images.githubusercontent.com/62323333/80138607-3c9f0380-85cf-11ea-9fad-01bc8b82c46b.jpg)
    Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
    ng generate component tambah-alamat
    Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis 
    seperti tampak pada gambar berikut:
26. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode 
    baru tersebut adalah:
    ![18](https://user-images.githubusercontent.com/62323333/80139033-ff874100-85cf-11ea-9bbb-725956d5fc22.jpg)
27. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada 
    atribut EntryComponents yang ada pada app.module.ts.
    ![19](https://user-images.githubusercontent.com/62323333/80139039-02823180-85d0-11ea-991a-75165bf4a1df.jpg)
28. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode 
    HTML berikut:
    ![20](https://user-images.githubusercontent.com/62323333/80139762-2e51e700-85d1-11ea-9d58-f0d3f7b96691.jpg)
29. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
    ![21](https://user-images.githubusercontent.com/62323333/80140178-cf40a200-85d1-11ea-8ff0-fb6116067119.jpg)
    Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
30. menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi 
    buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file 
    app.component.html.
    ![22](https://user-images.githubusercontent.com/62323333/80140858-c9978c00-85d2-11ea-8381-8474a1acd2fd.jpg)
    Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT 
    ditekan.
31. Dialog Detail Alamat
    Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. 
    ![23](https://user-images.githubusercontent.com/62323333/80141139-54788680-85d3-11ea-94e7-db7a8c672f06.jpg)
32. Proses untuk membuat dialog detail alamat 
    ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. 
    Ikuti langkah berikut:
33. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
    ng generate component detail-alamat
    ![24](https://user-images.githubusercontent.com/62323333/80141361-a4574d80-85d3-11ea-8138-53416606bc5a.jpg)
35. Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
    ![25](https://user-images.githubusercontent.com/62323333/80141659-15970080-85d4-11ea-89dd-5832cd990c3a.jpg)
36. Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada  
    bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk 
    membuka dialog. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
    ![26](https://user-images.githubusercontent.com/62323333/80141990-a968cc80-85d4-11ea-8e37-cd9d89027ade.jpg)
37. Membuat Dialog Konfirmasi Hapus Data
    ![27](https://user-images.githubusercontent.com/62323333/80142215-02386500-85d5-11ea-8307-2e4a9630e164.jpg)
38. Membuat Dialog Konfirmasi Hapus Data 
    Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar- 
    benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita 
    akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.
39. membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk 
    membuat komponen baru pada Angular.
    ng g c dialog-konfirmasi
    ![28](https://user-images.githubusercontent.com/62323333/80142825-0022d600-85d6-11ea-94b4-88b9c6c17397.jpg)
40. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen 
    DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
    ![30](https://user-images.githubusercontent.com/62323333/80143173-9d7e0a00-85d6-11ea-8003-bab7c2e7c22b.jpg)
41. tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
    ![31](https://user-images.githubusercontent.com/62323333/80143636-52182b80-85d7-11ea-80fb-07d01fa0a05f.jpg)
42. menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna 
    menekan tombol Ya, Hapus!.
    ![32](https://user-images.githubusercontent.com/62323333/80143641-55131c00-85d7-11ea-9e1b-6bd8d6aca00c.jpg)
    Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi 
    penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka 
    console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data 
    saat tombol YA, Hapus! maka semua benar-benar sudah benar.
43. Membuat Dialog Edit Data
    Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI 
    membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara 
    spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.
44. Komunikasi Angular dengan Server
    Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan 
    tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk 
    penyimpanan data secara online maka data-data tersebut harus tersedia pada server.Angular menyediakan modul agar 
    aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi 
    Angular dengan server yang akan kita buat menggunakan PHP.
45. Membuat API menggunakan Codeigniter
46. Instalasi Codeigniter dengan cara Unduh file dari repositori github 
    https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada 
    XAMPP. Ubah nama folder menjadi rest-api.
    ![33](https://user-images.githubusercontent.com/62323333/80144288-6f012e80-85d8-11ea-8053-9903fff73f0a.jpg)
47. Pastikan isi folder rest-api adalah seperti berikut ini:
    ![34](https://user-images.githubusercontent.com/62323333/80144294-71638880-85d8-11ea-87a4-bb660891d937.jpg)
48. Mengatur Koneksi HTTP Angular
49. memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
    ![37](https://user-images.githubusercontent.com/62323333/80145244-12067800-85da-11ea-99ac-e75cba55a7dc.jpg)
50. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
    ![36](https://user-images.githubusercontent.com/62323333/80145042-bd62fd00-85d9-11ea-8795-1a23a6baa0fa.jpg)
51. membuat fungsi pada api.service.ts. Perhatikan kode berikut:
    ![38](https://user-images.githubusercontent.com/62323333/80145440-60b41200-85da-11ea-8bb4-60bfcb932d4f.jpg)
52. memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
    ![39](https://user-images.githubusercontent.com/62323333/80145847-08314480-85db-11ea-9d78-9659d2c31400.jpg)
53. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar 
    berikut:
    ![40](https://user-images.githubusercontent.com/62323333/80145986-4890c280-85db-11ea-8727-ddd7c45c0d0f.jpg)
54. Menyediakan Data pada API
55. Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin 
    melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
    ![41](https://user-images.githubusercontent.com/62323333/80151430-40895080-85e4-11ea-9d1c-6e15bfbf3af4.jpg)
56. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama 
    database yang sudah kita buat pada langkah pertama.
    ![42](https://user-images.githubusercontent.com/62323333/80152192-711dba00-85e5-11ea-8139-d8f41949a16d.jpg)
57. buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
    ![43](https://user-images.githubusercontent.com/62323333/80152549-120c7500-85e6-11ea-9f4f-8c24e245793e.jpg)
58. Menampilkan Data pada Aplikasi Angular
59. update file api.service.ts sehingga menjadi seperti kode berikut: 
    ![44](https://user-images.githubusercontent.com/62323333/80152795-83e4be80-85e6-11ea-8b02-c7a2a4bd377d.jpg)
60. Update file app.component.ts kemudian jalankan.
    ![45](https://user-images.githubusercontent.com/62323333/80154093-15edc680-85e9-11ea-94bf-11bdab3e74f7.jpg)
61. update file app.component.html sehingga seperti pada kode berikut:
    ![46](https://user-images.githubusercontent.com/62323333/80154408-b5ab5480-85e9-11ea-97e0-2d36316c29c3.jpg)
62. Menambahkan Data Baru
63. buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
    ![47](https://user-images.githubusercontent.com/62323333/80154851-995be780-85ea-11ea-8668-4b70780b5491.jpg)
64. buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
    ![48](https://user-images.githubusercontent.com/62323333/80155030-fbb4e800-85ea-11ea-97ec-61fc59a79413.jpg)
65. buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini: 
    ![20](https://user-images.githubusercontent.com/62323333/80139762-2e51e700-85d1-11ea-9d58-f0d3f7b96691.jpg)
66. ambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
    import { FormsModule, ReactiveFormsModule } from '@angular/forms';
    @NgModule({
    imports: [
     FormsModule,
     ],
    })
    export class AppModule { }
67. Membuat List Daftar Alamat Otomatis Diperbarui
    Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup 
    otomatis oleh perintah this.dialogRef.close(true);
68. Menampilkan Data
69. sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
70. buka file app.component.ts dan sesuaikan kode dengan module.
71. buka file detail-alamat.component.ts dan sesuaikan kode dengan module.
72. buka file detail-alamat.component.html dan sesuaikan kode dengan module.
    {{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan 
    nama atribut yang ada pada database.
73. Memperbarui Data  buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka 
    dialog, dilengkapi dengan parameter item (editAlamat(item)), sesuaikan kode pada app.component.ts , sesuaikan file 
    tambah-alamat.component.ts
74. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan 
    modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi 
    yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts
75. Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau 
    pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh 
    sebab itu perintah yang diberikan adalah perintah penambahan data baru.
76. Menghapus Data modifikasi pada app.component.ts. Sesuaikan kode sehigga seperti di module.
77. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
78. Mendistribusikan Aplikasi ke Website
    Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar 
    dapat dijalankan pada browser. Jalankan perintah berikut ini: ng build --base-href ./
79. hasil aplikasi Angular berhasil didistribusikan dalam web.
    ![finish](https://user-images.githubusercontent.com/62323333/80156168-767f0280-85ed-11ea-96ce-2c9c2744bb60.jpg)


