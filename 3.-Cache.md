## Default Cache
**ScientiaApp** menggunakan library [PhpFastCache](https://www.phpfastcache.com/) untuk menghandle cache.
Secara default driver yang digunakan adalah files, yang berarti semua cache yang digenerati akan disimpan dalam text file/plain text yang terletak pada `src/ScientiaAPP/App/Cache/Api`

Berikut adalah contoh konfigurasi driver menggunakan `files` dan `redis`

## Driver Files
Contoh konfigurasi yang digunakan, jika tidak ingin mengganti maka abaikan saja.
> File: **src/ScientiaAPP/Bootstrap/App.php**
```php
    /* FastCachePHP - FileDriver
     * Setup cache File Path
     */
    CacheManager::setDefaultConfig(["path" => APP_PATH . "/Cache/Api"]);

    /* Create Instance Cache */
    $cache = CacheManager::getInstance("files");
```

## Driver Redis
Jika ingin menggunakan driver redis, maka konfigurasinya seperti berikut:
> File: **src/ScientiaAPP/Bootstrap/App.php**
```php
    /* FastCachePHP - RedisDriver */
    $cache = CacheManager::getInstance('redis', [
        'host' => $conf['REDIS_HOST'],
        'port' => $conf['REDIS_PORT'],
        'password' => $conf['REDIS_PASS'],
        'database' => $conf['REDIS_DB']
    ]);
```
  


Dan aktifkan konfigurasi redis pada file **env.php**  
Ubah dari yang awalnya seperti berikut:
```php
	// 'REDIS_HOST' => '127.0.0.1',
	// 'REDIS_PORT' => 6379,
	// 'REDIS_PASS' => null,
	// 'REDIS_DB' => null,
```
Menjadi seperti berikut:
```php
	'REDIS_HOST' => '127.0.0.1',
	'REDIS_PORT' => 6379,
	'REDIS_PASS' => null,
	'REDIS_DB' => null,
```
Tentu saja sesuaikan dengan konfigurasi yang ada pada server redis Anda.