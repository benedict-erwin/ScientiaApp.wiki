### Struktur Folder
Struktur folder pada **ScientiaApp** ini mirip dengan framework [CodeIgniter](https://www.codeigniter.com/) yang menggunakan design pattern [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller).  
Hal ini dikarenakan CodeIgniter menjadi inspirasi dalam pengembangan skeleton ini.

### Gambar Struktur Folder pada ScientiaApp
![ScientiaApp Folder Tree](https://github.com/benedict-erwin/ScientiaApp/blob/master/screenshoot/tree.png)
  
* ScientiaApp
  * App : Folder aplikasi, berisi logic dari aplikasi
    * Controllers : berisi class controller
      * Privates : class controller yg hanya bisa diakses dengan JWT
      * Publics  : class controller yg bisa diakses tanpa perlu JWT
    * Libs    : class library helper, library yg independen tanpa memerlukan akses `\Slim\Container` 
    * Models  : class model, untuk interaksi dengan database
    * Plugins : class helper yg memerlukan akses `\Slim\Container` untuk mengembangkan fitur applikasi
    * Templates : berisi file template untuk tampilan FrontEnd
      * Home : template home
        * klorofil : template [klorofil](https://www.themeineed.com/downloads/klorofil-free-bootstrap-admin-template/) (belum disupport)
        * notika   : template [notika](https://github.com/puikinsh/notika) (template default ScientiaApp)
      * Login : template login
        * default
  * Bootstrap : berisi class core dari ScientiaApp skeleton