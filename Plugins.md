## Create plugin
Creating a plugin is simple and straightforward. Run the following command to create a plugin.
```
php artisan plugin:make <plugin-name>
```
Replace `<plugin-name>` by your desired name.
It is also possible to create multiple plugins in one command.
```
php artisan plugin:make Blog User Auth
```

View all commands here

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

