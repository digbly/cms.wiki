# Plugins
- [Create plugin](#create-plugin)
- [Hook actions](#hook-actions)
- [Resource](#resource)
    - Resource model(#resource-model)
    - Resource controller(#resource-controller)
    - Resource route(#resource-route)
- [Post type](#post-type)
- [Breadcrumb](#breadcrumb)
- [Menu](#menu)
    - [Add admin menu](#add-admin-menu)
- [Assets](#assets)
- [Commands](#commands)

## Create plugin
Creating a plugin is simple and straightforward. Run the following command to create a plugin.
```
php artisan plugin:make author/name
```
E.x:
```
php artisan plugin:make theanh/ecommerce
```

## Actions / Hook actions

## Routes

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
Add Breadcrumb admin panel, you can `extends BackendController` for your controller in admin and add by code:
```
$this->addBreadcrumb([                                                                       'title' => 'Title',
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
        $this->addBreadcrumb([                                                                       'title' => 'Title',
             'url' => 'Url',
        ]);
        // Your code
    }

    // Your code
}
```

## Menu

### Add admin menu page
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

## Commands
### Make model
```
php artisan plugin:make-model ModelName author/name
```
### Make controller
```
php artisan plugin:make-controller ModelName author/name
```

