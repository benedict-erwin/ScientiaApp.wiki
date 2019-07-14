Fitur CRUD Generator ini akan menggenerate modul CRUD berdasarkan tabel yang sudah dibuat terlebih dahulu.  
Pastikan Anda telah menyiapkan tabel terlebih dahulu menggunakan database management tool favorit Anda, seperti PHPMyadmin, Adminer, MySQL Workbench, dan sebagainya.  

Setelah siap, buka menu CRUD Generator dan lengkapi semua field. 
![CRUD Generator](https://github.com/benedict-erwin/ScientiaApp/blob/master/screenshoot/crudgenerator.png)

### Keterangan
* **Group Menu**  
Mengelompokkan CRUD yang akan dibuat akan masuk dalam groupmenu mana.  

* **Nama Menu**  
Memberikan nama menu pada CRUD yang akan dibuat.  

* **Table Source**  
Tabel sumber yang akan digenerate modul CRUDnya.  

* **URL**  
URL untuk mengakses CRUD yang akan dibuat.  

* **Controller**  
Akan menjadi nama class dan file dari controller yang akan dibuat.  

* **Generate**
  * **BackEnd Only**  
    Akan membuat file Controller dan Model saja tanpa file FrontEnd (template .twig dan javascript) dan mendaftarkannya sebagai API / tanpa akses ke menu. 

  * **BackEnd and FrontEnd**  
    Akan membuat modul CRUD secara lengkap, mendaftarkan sebagai menu dan api, serta membuat file controller, model, template, dan javascript.  

* **Action**  
Memberikan aksi pada CRUD apakah membolehkan Create/Read/Update/Delete atau hanya beberapa aksi saja.  

* **Role**  
Memberikan hak akses CRUD pada role yang terpilih.  

### File
Akan ada beberapa file yang dibuat, yaitu:
* Controller  : Lokasi file `ScientiaApp/App/Controllers/Privates`
* Model       : Lokasi file `ScientiaApp/App/Models`
* Template    : Lokasi file `ScientiaApp/App/Templates/Home/notika`
* Javascript  : Lokasi file `ScientiaApp/public/assets/script/page`