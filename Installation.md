## Requirements
- PHP Version >= 7.2.5
- PDO PHP Extension Enabled
- php_fileinfo Extension Enabled
- MySQL Database

## Install
```
composer create-project --prefer-dist mymocms/mymocms mymo
```
Go to http://www.yoursite.com/install to install

## Apply to existing laravel project
- Download release [new version here](https://github.com/mymocms/mymocms/releases)
- Copy folder mymocore to your project
- Open file `config/app.php` your project, add line to `providers`
```
Mymo\Core\Providers\MymoCoreServiceProvider::class,
```
