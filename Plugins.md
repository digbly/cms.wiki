Plugin is a Laravel package which was created to manage your large Laravel app using modules. A plugin is like a Laravel package, it has some views, controllers or models. This package is supported and tested in Laravel 6.

- [Create plugin](#create-plugin)
- [Custom namespaces](#custom-namespaces)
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
|-- author/plugin-name/
        |-- src/
            |-- database/
              |-- factories/
              |-- migrations/
              |-- seeders/
            |-- Http/
              |-- Controllers/
              |-- Middleware/
              |-- Requests/
            |-- Models/
            |-- Providers/
              |-- MainServiceProvider.php
              |-- RouteServiceProvider.php
            |-- resources/
              |-- assets/
                  |-- js/
                    |-- app.js
                  |-- sass/
                    |-- app.scss
              |-- lang/
              |-- views/
            |-- Routes/
              |-- api.php
              |-- web.php
      |-- tests/
      |-- composer.json
      |-- module.json
      |-- package.json
      |-- webpack.mix.js
```

## Custom namespaces
When you create a new module it also registers new custom namespace for `Lang, View and Config`. For example, if you create a new module named blog, it will also register new namespace/hint blog for that module. Then, you can use that namespace for calling `Lang, View or Config`. Following are some examples of its usage:
Calling Lang:
```
Lang::get('blog::group.name');

@trans('blog::group.name');
```
Calling View:
```
view('blog::index')

view('blog::partials.sidebar')
```
Calling Config:
```
Config::get('blog.name')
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
- Resource in mymo cms is created to easily create create, update, or delete actions
- It includes components
    - Controller: Include actions
        - index + datatable
        - create
        - edit
        - store
        - update
        - bulk action
    - Model
    - Route

### Resource model
- Make migration
```
php artisan plugin:make-migration create_examples_table author/plugin-name
```
- Make your model by command
```
php artisan plugin:make-model ModelName author/plugin-name
```
- Use trait `PostTypeModel` for your model
```
<?php

namespace Plugins\Example\Models\Movie;

use Illuminate\Support\Arr;
use Illuminate\Database\Eloquent\Model;
use Mymo\PostType\Traits\PostTypeModel;

class Example extends Model
{
    use ResourceModel;

    protected $fieldName = 'name';// Define column to show in breadcrumb
    protected $fillable = [
        'name',
        // Fillable
    ]

    // Define column for seach by keyword
    protected $searchAttributes = [
        'name',
        'other_name'
    ];
    // Your code
}
```

### Resource controller
- Make controller
```
php artisan plugin:make-controller NameController author/plugin-name
```
- Use trait `ResourceController` for your model
```
<?php

namespace Plugins\Example\Http\Controllers\Backend;

use Mymo\Backend\Http\Controllers\BackendController;
use Plugins\Example\Models\Model;

class SliderController extends BackendController
{
    use ResourceController;

    protected $viewPrefix = 'example::slider'; // View prefix for resource

    // Make validator for store and update
    protected function validator(array $attributes)
    {
        $validator = Validator::make($attributes, [
            'name' => 'required|string|max:250',
        ]);

        return $validator;
    }

    // Make data json for index datatable
    public function getDataTable(Request $request) {
        $search = $request->get('search');
        $status = $request->get('status');

        $sort = $request->get('sort', 'id');
        $order = $request->get('order', 'desc');
        $offset = $request->get('offset', 0);
        $limit = $request->get('limit', 20);

        $query = Model::query();

        if ($search) {
            $query->where('name', 'like', '%'. $search .'%');
        }

        if ($status) {
            $query->where('status', '=', $status);
        }

        $count = $query->count();
        $query->orderBy($sort, $order);
        $query->offset($offset);
        $query->limit($limit);
        $rows = $query->get();

        foreach ($rows as $row) {
            $row->edit_url = route('admin.example.edit', [$row->id]);
        }

        return response()->json([
            'total' => $count,
            'rows' => $rows
        ]);
    }

    protected function getModel()
    {
        return Model::class;
    }

    protected function getTitle()
    {
        return trans('example::app.sliders');
    }
}
```
### Resource route
- Add route for resource
```
Route::mymoResource('sliders', 'SliderController');
```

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
@component('mymo_core::components.form', [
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

