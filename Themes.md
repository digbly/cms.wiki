Mymo cms support theme and asset management for your project. You can easily use with any Laravel based project.

## Create a theme
```
php artisan theme:make theme_name
```
## List of all themes:
```
php artisan theme:list

+----------+--------------+---------+----------+
| Name     | Author       | Version | Parent   |
+----------+--------------+---------+----------+
| themeone | Shipu Ahamed | 1.1.0   |          |
| themetwo | Shipu Ahamed | 1.0.0   | themeone |
+----------+--------------+---------+----------+
```

## Example folder structure:
```
|-- themes/
    |-- themeone/
        |-- assets/
            |-- css/
                - app.css
            |-- img/
            |-- js/
        |-- lang/
            |-- en/
                -content.php
        |-- views/
            |-- layouts/
                - master.blade.php
            |-- welcome.blade.php
        - changelog.yml
        - theme.json
    |-- themetwo/
```

## Custom namespaces
```
Lang::get('theme::group.name');

@trans('theme::group.name');
```

```
view('theme::index')

view('theme::partials.sidebar')
```

## Usage
- In frontend controller, you just need extends `Mymo\Theme\Http\Controllers\FrontendController` to your controller

```
<?php

namespace Plugins\Example\Http\Controllers\Frontend;

use Mymo\Theme\Http\Controllers\FrontendController;

class ExampleController extends FrontendController
{
    public function index() {
        // Your code
    }
}
```
