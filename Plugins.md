
- [Create plugin](#create-plugin)
- [Hook actions](#hook-actions)
- [Resource](#resource)
    - [Resource model](#resource-model)
    - [Resource controller](#resource-controller)
    - [Resource route](#resource-route)
- [Post type](#post-type)
- [Breadcrumb](#breadcrumb)
- [Menu](#menu)
    - [Add admin menu](#add-admin-menu)
- [Assets](#assets)
    - [Libs added](#libs-added)
- [Commands](#commands)

## Create plugin
Creating a plugin is simple and straightforward. Run the following command to create a plugin.
```
php artisan plugin:make author/plugin-name
```
E.x:
```
php artisan plugin:make theanh/ecommerce
```
- Plugin folder truck
```
plugins/
├── author/plugin-name/
      ├── Assets/
      ├── Config/
      ├── Console/
      ├── Database/
          ├── Migrations/
          ├── Seeders/
      ├── Entities/
      ├── Http/
          ├── Controllers/
          ├── Middleware/
          ├── Requests/
      ├── Providers/
          ├── BlogServiceProvider.php
          ├── RouteServiceProvider.php
      ├── Resources/
          ├── assets/
              ├── js/
                ├── app.js
              ├── sass/
                ├── app.scss
          ├── lang/
          ├── views/
      ├── Routes/
          ├── api.php
          ├── web.php
      ├── Repositories/
      ├── Tests/
      ├── composer.json
      ├── module.json
      ├── package.json
      ├── webpack.mix.js
```

## Hook actions
### About
- Actions and filters in Laravel. WordPress-style.
- Actions are pieces of code you want to execute at certain points in your code. Actions never return anything but merely serve as the option to hook in to your existing code without having to mess things up.
- Filters are made to modify entities. They always return some kind of value. By default they return their first parameter and you should too.
- [Read more about filters](http://www.wpbeginner.com/glossary/filter/)
- [Read more about actions](http://www.wpbeginner.com/glossary/action/)

### Helpers
[Read document and example](Hook-Actions)

## Routes
Add admin routes you can use middleware `admin` and config `config('mymo_core.admin_prefix', 'admin-cp')`
E.x:
```
$adminPrefix = config('mymo_core.admin_prefix', 'admin-cp');

Route::group([
    'prefix' => $adminPrefix,
    'middleware' => ['web', 'admin']
], function () {
    // Your code
});
```

## Resource

### Resource model

### Resource controller

### Resource route

## Post type
### Register post type
```
use Mymo\Core\Facades\HookAction;

// Example
HookAction::registerPostType('movies', [
    'label' => trans('movie::app.movies'),
    'model' => \Plugins\Movie\Models\Movie\Movie::class,
    'menu_icon' => 'fa fa-film',
    'menu_position' => 10,
    'supports' => ['tag'],
]);
```
- Supports options: tag, category
## Register Taxonomy for Post Type
```
HookAction::registerTaxonomy('genres', 'movies', [
    'label' => trans('movie::app.genres'),
    'menu_icon' => 'fa fa-edit',
    'menu_position' => 6,
    'supports' => [
        'thumbnail'
    ],
]);
```
Or
```
HookAction::registerTaxonomy('genres', ['movies', 'tv-series'], [
    'label' => trans('movie::app.genres'),
    'menu_icon' => 'fa fa-edit',
    'menu_position' => 6,
    'supports' => [
        'thumbnail'
    ],
]);
```

## Breadcrumb
Add Breadcrumb admin panel, you can extends `Mymo\Backend\Http\Controllers\BackendController` for your controller in admin and add by code:
```
$this->addBreadcrumb([
    'title' => 'Title',
    'url' => 'Url',
]);
```
E.x:
```
<?php

// Your code

use Mymo\Backend\Http\Controllers\BackendController;

class YourController extends BackendController
{
    // Your code

    public function index()
    {
        // Your code
        $this->addBreadcrumb([
            'title' => 'Title',
            'url' => 'Url',
        ]);
        // Your code
    }

    // Your code
}
```

## Menu

### Add admin menu
Add to your file actions
```
HookAction::addAdminMenu(
    trans('movie::app.sliders'), // Label menu
    'sliders', // Menu key
    [
        'icon' => 'fa fa-paint-brush', // Icon
        'position' => 10, // Position item
        'parent' => 'appearance', // parent (default: null)
    ]);
```

## Assets
### Libs added
- Jquery
- Bootstrap
- select2
- bootstrap-datepicker
- font-awesome
- sweetalert2
- toastr
### Support
#### Form ajax
- Add class `form-ajax` to your form to use ajax send form
```
<form action="" method="post" class="form-ajax">
// Your code
</form>
```
- Else use component
```
@component('mymo_core::components.form_resource', [
    'method' => 'method: post, put, get, ...',
    'action' => 'action url'
])
```

- Use component for form resource
```
@component('mymo_core::components.form_resource', [
    'method' => $model->id ? 'put' : 'post',
    'action' =>  $model->id ?
        route('admin.posts.update', [$model->id]) :
        route('admin.posts.store')
])
```
#### Select image from file manager
- by component
```
@component('mymo_core::components.form_image', [
    'label' => trans('mymo_core::app.thumbnail'), // Label
    'name' => 'thumbnail', // Name for input
    'value' => $model->thumbnail, // Value to show image
])@endcomponent
```

- by element: Add class `file-manager` to element select file:
    - data-input: id input get path file
    - data-preview: id div show preview image

E.x:
```
<div class="form-group">
    <label class="col-form-label" for="logo">Logo <span class="float-right"><a href="javascript:void(0)" data-input="logo" data-preview="preview-logo" class="file-manager"><i class="fa fa-edit"></i> Change image</a></span></label>
    <div id="preview-logo">
        <img src="{{ asset('mymo/styles/images/thumb-default.png') }}" alt="" class="w-25">
    </div>
    <input id="logo" class="form-control" type="hidden" name="logo" value="">
</div>
```

## Commands
### Make model
```
php artisan plugin:make-model ModelName author/plugin-name
```
### Make controller
```
php artisan plugin:make-controller ModelName author/plugin-name
```

