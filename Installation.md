## Requirements
- PHP Version >= 7.2.5
- PDO PHP Extension Enabled
- php_fileinfo Extension Enabled
- MySQL Database

## Install
### Require package with composer
```
composer require mymocms/mymocms
```
### Config your database
```
DB_CONNECTION=mysql
DB_HOST=
DB_PORT=
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```

### Run command install
```
php artisan mymo:install
```
Goto Admin panel: http://yoursite/admin-cp
