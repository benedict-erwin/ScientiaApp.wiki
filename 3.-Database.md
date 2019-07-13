## Database
**ScientiaApp** menggunakan library [Medoo](https://medoo.in/) untuk menghandle database.  
Database dihandle dalam folder `Models` dan masing-masing file model akan meng-extends class wrapper pada `\App\Plugin\DataTablesMysql`   

## Beberapa Method umum pada DataTablesMysql
```php
// Set nama tabel untuk fungsi select, update, dan delete
setTable(string $tablename = '');

// Set kolom yang akan ditampilkan pada select
setColumns(array $columns);

// Set nama kolom primary untuk fungsi getbyid, update dan delete 
setPkey(string $pkey = '');

// Set kolom untuk pencarian string / kolom untuk where
setSearchCols(array $column_search);

// Set default kolom untuk ordering 
setDefaultOrder(array $order);

// Contoh penggunaan
$this->setTable('m_config')
    ->setColumns(['id_config', 'name', 'value', 'description', 'scope'])
    ->setPkey('id_config')
    ->setSearchCols(['name', 'value', 'description'])
    ->setDefaultOrder(['id_config' => 'DESC']);

/* Penjelasan 
 * - Set Tabel m_config
 * - Dengan kolom yang ditampilkan id_config, name, value, description, scope
 * - Primary Key yang digunakan untuk update dan delete adalah id_config
 * - Pencarian tabel berdasarkan kolom name, value, description
 * - Tabel diurutkan DESCending berdasarkan kolom id_config
 */

// Set Query, digunakan untuk join tabel
setQuery(string $sql = '');

// Simpan data, $data berisi associative array ['kolom' => 'data disimpan']
saveData(array $data);

// Update data, $data & $where berisi associative array ['kolom' => 'data']
updateData(aray $data, aray $where);

// Hapus data $pkey merupakan value dari primary key yg akan dihapus
deleteData($pkey);

```