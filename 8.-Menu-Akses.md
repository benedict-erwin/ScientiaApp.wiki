Jika Anda ingin menambahkan menu sendiri tanpa melalui CRUD Generator, maka silahkan menuju pada menu dan lengkapi semua field inputannya.  
![Menu](https://raw.githubusercontent.com/benedict-erwin/ScientiaApp/master/screenshoot/menu.png)

* Klik tombol add (tombol plus [+] warna biru) yang berada pada atas tabel.
![Menu Add](https://github.com/benedict-erwin/ScientiaApp/blob/master/screenshoot/Menu-add.png)
* Lengkapi semua field:
  * **Group Menu**  
    Menentukan sebuah menu menjadi sub dari groupmenu.
  * **Nama Menu**  
    Memberi nama/alias pada menu yang akan dibuat.
  * **Menu URL**  
    URL yang akan dijadikan alamat untuk mengakses menu.
  * **Controller**  
    Nama controller yang akan diakses, format `NamaController:method`
  * **Tipe**
    * **APP MENU**  
      Menampilkan menu pada toolbar menu
    * **API GET**  
      API dengan akses GET
    * **API POST**  
      API dengan akses POST
    * **API PUT**  
      API dengan akses PUT
    * **API DELETE**  
      API dengan akses DELETE
  * **Akses**  
    Menentukan menu untuk diakses public atau private
  * **Status**  
    Untuk mengontrol status menu, aktif atau non-aktif
  * **Urut**  
    Untuk menampilkan menu sesuai dengan urutan pada toolbar

### Memberikan Hak Akses
Untuk memberikan hak akses pada menu, klik tombol hijau (paling kiri) pada kolom action.  
Setelah modal Permission tampil, maka tinggal centang pada role yang berhak mengakses menu tersebut.
![Menu Permission](https://github.com/benedict-erwin/ScientiaApp/blob/master/screenshoot/Menu-permission-new.png)