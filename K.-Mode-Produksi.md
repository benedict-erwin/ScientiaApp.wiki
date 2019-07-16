Untuk berpindah dari mode develop ke mode produksi, ada beberapa tahap yang harus dilakukan:
* ubah konfigurasi dalam file `env.php`
```php
<?php
$conf=array(
    'APPVER' => 'v1.0', //app version
    'APPNAME' => 'ScientiaAPP', //app name
    'MODE'=>'develop', //develop or production
    ...
);
```

* Minify semua file javascript yang ada dalam folder `public/assets/script/page/`
* Ubah dari script.js menjadi script.min.js 