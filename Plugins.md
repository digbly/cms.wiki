## Create plugin
Creating a plugin is simple and straightforward. Run the following command to create a plugin.
```
php artisan plugin:make author/name
```
E.x:
```
php artisan plugin:make theanh/ecommerce
```
## Breadcrumb

## Routes

## Menu

### Add admin menu page
```
HookAction::addAdminMenu(
    trans('movie::app.sliders'),
    'sliders',
    [
        'icon' => 'fa fa-paint-brush',
        'position' => 10,
        'parent' => 'appearance',
    ]);
```

## Assets

## Commands
### Make model
```
php artisan plugin:make-model ModelName author/name
```
### Make controller
```
php artisan plugin:make-controller ModelName author/name
```

