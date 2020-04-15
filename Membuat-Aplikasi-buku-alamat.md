1. Praktikum kali ini akan membuat aplikasi buku alamat dengan fungsional CRUD (Create, Read, Update, Delete). Pertama-tama masuk ke direktori project kita kemudian ketikkan perintah ng new buku-alamat pilih Y dan CSS. Maka projek baru sudah terbuat.
![a](https://user-images.githubusercontent.com/62329250/79318017-a9abfc80-7f30-11ea-8249-b822bda8a0fd.png)
2. Masuk ke folder buku-alamat dan ketikkan perintah ng serve.
![b](https://user-images.githubusercontent.com/62329250/79318019-aadd2980-7f30-11ea-85e7-7ec82d43859e.png)
3.Kemudian integrasikan material desain kedalam projek angular kita dengan perintah ng add @angular/material.
![c](https://user-images.githubusercontent.com/62329250/79318000-a44eb200-7f30-11ea-86a6-f5e1f52f830d.png)
4.Isi app.module.ts seperti ini. 
![d](https://user-images.githubusercontent.com/62329250/79318009-a7e23900-7f30-11ea-9dcf-0bab838ceb65.PNG)
5.Isi app.component.css seperti ini.
![e](https://user-images.githubusercontent.com/62329250/79318117-cba57f00-7f30-11ea-8471-cd0ab4780c57.PNG)
6.Isi app.component.html seperti ini.
![f](https://user-images.githubusercontent.com/62329250/79318120-cc3e1580-7f30-11ea-8fdd-eaf5f96c5efc.PNG)
7.Untuk membuat component baru untuk mendesain dialog tambah alamat gunakan perintah ng generate component tambah-alamat.
![g](https://user-images.githubusercontent.com/62329250/79318122-ccd6ac00-7f30-11ea-833e-5d3f2ffaaf9b.png)
8.Isi app.component.ts seperti ini.
![h](https://user-images.githubusercontent.com/62329250/79318125-cd6f4280-7f30-11ea-8c8a-3dc99b496fcf.PNG)
9.Buat komponen detail-alamat. Caranya sama seperti membuat komponen tambah-alamat dengan perintah ng generate component detail-alamat.
![i](https://user-images.githubusercontent.com/62329250/79318129-cea06f80-7f30-11ea-8f41-c6eaff6280a2.PNG)
10.Kemudian pada detail-alamat.component.html tambahkan kode berikut.
![j](https://user-images.githubusercontent.com/62329250/79318131-cf390600-7f30-11ea-8d75-82b558828da1.PNG)
11.Pada app.module.ts tambahkan kode seperti ini.
![k](https://user-images.githubusercontent.com/62329250/79318134-cfd19c80-7f30-11ea-8664-7aa7b6d6d6af.PNG)
12.Import komponen detail-alamat pada app.component.ts dan tambahkan fungsi detailAlamat() seperti gambar dibawah.
![l](https://user-images.githubusercontent.com/62329250/79318136-d06a3300-7f30-11ea-8ae0-7a49d8c15781.PNG)
13.Pada app.component.html tambahkan kode untuk memanggil fungsi detailAlamat() di list-menu.
![m](https://user-images.githubusercontent.com/62329250/79318139-d102c980-7f30-11ea-8945-6ad0943552ea.PNG)
14.Buat komponen dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi (ini adalah shortcut).
![n](https://user-images.githubusercontent.com/62329250/79318141-d19b6000-7f30-11ea-8922-448cea64b2cf.PNG)
15.Masukkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
![o](https://user-images.githubusercontent.com/62329250/79318143-d233f680-7f30-11ea-9c14-1735a3878bca.PNG)
16.Tambahkan fungsi konfirmasiHapus() pada app.component.ts dan jangan lupa import komponen DialogKonfirmasiComponent.
![p](https://user-images.githubusercontent.com/62329250/79318145-d3652380-7f30-11ea-9329-d9a3e7e33be0.PNG)
17.Tambahkan kode pada file dialog-konfirmasi.component.html menjadi seperti ini.
![q](https://user-images.githubusercontent.com/62329250/79318150-d3fdba00-7f30-11ea-8e3b-da5ecd22eeb7.PNG)
18.Terdapat error seperti ini pada DialogKonfirmasi.component.ts diperbaiki dengan cara sebagai berikut.
![r](https://user-images.githubusercontent.com/62329250/79318155-d4965080-7f30-11ea-948f-7b2aebfdd407.PNG)
![s](https://user-images.githubusercontent.com/62329250/79318159-d52ee700-7f30-11ea-8dc2-97ea1940a510.PNG)
# Membuat Dialog Edit Data
1.Untuk membuat dialog edit data Membutuhkan tersedianya server untuk penyimpanan data. Untuk menghubungkan antara aplikasi angular dengan server kita akan menggunakan PHP. Sebagai media perantaranya kita menggunakan API. Jangan lupa untuk mengaktifkan xampp. Langkah pertama adalah install Codeigniter(framework php) setelah terdownload taruh folder pada htdocs xampp. 
2.Setelah itu agar aplikasi angular dapat terhubung dengan API Codeigniter pasang modul HTTP pada app.module.ts
![t](https://user-images.githubusercontent.com/62329250/79318162-d5c77d80-7f30-11ea-9b39-6116709a4eb0.PNG)
3.Lalu pada cmd ketikkan perintah ng g service api untuk membuat api.service.ts
![u](https://user-images.githubusercontent.com/62329250/79318168-d6601400-7f30-11ea-8f73-5543306e37fd.PNG)
4.Pada file api.service.ts ketikkan kode seperti berikut.
![v](https://user-images.githubusercontent.com/62329250/79318173-d6f8aa80-7f30-11ea-80b7-fc4f11633d57.PNG)
5.Untuk memanggil data pada server tambahkan kode pada file app.component.ts
![w](https://user-images.githubusercontent.com/62329250/79318178-d7914100-7f30-11ea-9b0b-fb786d307540.PNG)
6.Nyalakan apache dan mysql pada xampp. Buka localhost pada browser. Buka console pada network status. Jika statusnya “OK” seperti gambar dibawah maka permintaan data dari aplikasi angular sudah berjalandan memperoleh respon dari server. 
![x](https://user-images.githubusercontent.com/62329250/79318096-c6e0cb00-7f30-11ea-8e1a-427c66162dab.png)
7.Kemudian buat database dengan nama buku_alamat pada phpmyadmin dengan caraa ketiikkan localhost/phpmyadmin pada browser.
![y](https://user-images.githubusercontent.com/62329250/79318107-c9432500-7f30-11ea-9cb6-3b29a383833f.PNG)
8.Buat tabel alamat secara manual dengan atribut sebagai berikut. 
![y1](https://user-images.githubusercontent.com/62329250/79318111-c9dbbb80-7f30-11ea-8c3b-433b1781a81f.PNG)
9.Lalu masukkan perintah insert into ke SQL seperti berikut ini.
![z](https://user-images.githubusercontent.com/62329250/79318115-ca745200-7f30-11ea-8be4-976712027c18.PNG)
10.Langkah selanjutnya adala pada folder rest-api/application/config/database.php isikan buku_alamat (nama database yang telah kita buat) pada atribut database 
![aa](https://user-images.githubusercontent.com/62329250/79320422-065ce680-7f34-11ea-839f-e186cd60d9a7.PNG)
11.Pada api.service.ts tambahkan kode menjadi seperti berikut
![bb](https://user-images.githubusercontent.com/62329250/79320423-06f57d00-7f34-11ea-902f-bf35d02e2e94.PNG)
12.Ubah fungsi getData() pada file app.component.ts menjadi seperti berikut.
![cc](https://user-images.githubusercontent.com/62329250/79320425-06f57d00-7f34-11ea-9816-221a1f76ee90.PNG)
13.Periksa apakah data alamat yang disediakan oleh API Codeigniter telah tersedia dengan membuat console network pada browser lihat pada data
![dd](https://user-images.githubusercontent.com/62329250/79320427-078e1380-7f34-11ea-9143-648362ada17a.PNG)
14.Ubah app.component.html menjadi seperti berikut.
![ee](https://user-images.githubusercontent.com/62329250/79320430-0826aa00-7f34-11ea-8466-26e2409b9080.PNG)
15.Tambahkan fungsi simpan(data) pada api.service.ts
![ff](https://user-images.githubusercontent.com/62329250/79320432-08bf4080-7f34-11ea-9426-2cff3be4370b.PNG)
16.Import dan tambahkan kode pada file tambah-alamat.component.ts
![gg](https://user-images.githubusercontent.com/62329250/79320435-0957d700-7f34-11ea-8c0d-c2dc59c8127c.PNG)
17.Modifikasi tambah-alamat.component.html menjadi seperti berikut.
![hh](https://user-images.githubusercontent.com/62329250/79320438-09f06d80-7f34-11ea-9fa1-82932ab759ad.PNG)
18.Import dan modifikasi file menjadi seperti berikut.
![ii](https://user-images.githubusercontent.com/62329250/79320440-09f06d80-7f34-11ea-8a4f-c8c01ed75bbc.PNG)
19.Pada app.component.ts ubah fungsi buatAlamat(). This.dialogRef.close(true); ubah menjadi this.getData();
![jj](https://user-images.githubusercontent.com/62329250/79320443-0a890400-7f34-11ea-8c23-917c40058e90.PNG)
20.Modifikasi file app.component.html untuk manampilkan detail data yang tersimpan.
![kk](https://user-images.githubusercontent.com/62329250/79320446-0b219a80-7f34-11ea-9ff4-dace88bd5b6a.PNG)
21.Tambahkan kode data:item pada fungsi detailAlamat(item) di file app.component.ts
![ll](https://user-images.githubusercontent.com/62329250/79320447-0bba3100-7f34-11ea-88ab-964d4cf67d35.PNG)
22.Pada detail-alamat.component.ts  tambahkan kode menjadi seperti berikut.
![mm](https://user-images.githubusercontent.com/62329250/79320448-0c52c780-7f34-11ea-8555-8fb85287293b.PNG)
23.Tambahkan kode pada detail-alamat.component.html menjadi seperti berikut.
![nn](https://user-images.githubusercontent.com/62329250/79320449-0c52c780-7f34-11ea-92ce-6f8e230b255a.PNG)
24.Tambahkan fungsi editAlamat(data) pada app.component.ts menjadi seperti berikut.
![oo](https://user-images.githubusercontent.com/62329250/79320453-0ceb5e00-7f34-11ea-9f37-63b9feb19995.PNG)
25.Modifikasi tambah-alamat.component.ts menjadi seperti berikut.
![pp](https://user-images.githubusercontent.com/62329250/79320455-0d83f480-7f34-11ea-8c9b-f30d9addb024.PNG)
26.Tambahkan kode pada fungsi buatAlamat() pada app.component.ts menjadi seperti berikut.
![qq](https://user-images.githubusercontent.com/62329250/79320457-0e1c8b00-7f34-11ea-8c94-66e046a3da87.PNG)
27.Tambahkan kode pada app.component.ts seperti berikut.
![rr](https://user-images.githubusercontent.com/62329250/79320459-0eb52180-7f34-11ea-9f12-e2da0d5b44bb.PNG)
28.Pastikan pada button delete telah ditambah parameter id
![ss](https://user-images.githubusercontent.com/62329250/79320461-0eb52180-7f34-11ea-9f03-78b4b39ea8e2.PNG)
29.Pada api.service.ts tambahkan fungsi seperti gambar berikut.
![tt](https://user-images.githubusercontent.com/62329250/79320463-0f4db800-7f34-11ea-9c48-3d91e3026b2d.PNG)
30.Langkah terakhir adalah mendistribusikan aplikasi ke website. Jalankan perintah ng build –base-href ./ pada cmd . kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp. Pastikan nama folder adalah buku-alamat. 
![uu](https://user-images.githubusercontent.com/62329250/79320465-0fe64e80-7f34-11ea-9699-35c0e5314e01.PNG)
31.Kemudian buka pada browser anda localhost/buku-alamat.
![vv](https://user-images.githubusercontent.com/62329250/79320418-052bb980-7f34-11ea-83c6-a3dc65f83014.PNG)

