# Upgrade fr 2.7 to 2.8

## composer.json

- Change every typicms packages from 2.7 to ~2.8.0
- Change typicms/groups to typicms/roles
- Add "spatie/laravel-permission": "~1.3.4"
- Add "roumen/feed": "~2.10.1"

## config/app.php

- Add ```Spatie\Permission\PermissionServiceProvider::class,```
- Add ```Roumen\Feed\FeedServiceProvider::class,```

## config/laravel-permission.php

- Create a file called laravel-permission.php in config directory filled with this content: https://github.com/TypiCMS/Base/blob/master/config/laravel-permission.php

## app/Http/Kernel.php

Replace ```[…]/PublicLocale::class``` by ```[…]/SetLocale::class```

## app/Providers/AuthServiceProvider.php

Add this in boot method:

```php
	    $gate->before(function ($user, $ability) {
	        if ($user->isSuperUser()) {
	            return true;
	        }
	    });
```

## Migrations

- Run ```php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider" --tag="migrations"```
- Run ```php artisan migrate```

## Views
Remove the directory ```/resources/views/vendor/core``` and republish views: 

```php
php artisan vendor:publish --provider="TypiCMS\Modules\Core\Providers\ModuleProvider" --tag="views"
```

All admin views also need to be republished or adapted.

## Assets

Copy these 3 files from https://github.com/TypiCMS/Base/tree/master/resources/assets/js/admin

- delete-attachment.js
- enable-selectize.js
- lang-switcher-active.js

to /resources/assets/js/admin/ and run gulp all.

## Custom modules

### Models

In models, if ```$append``` property is filled with ```title```, ```thumb``` or ```status```, add some of these methods, because they where removed from Base model:

```php
    /**
     * Append status attribute from translation table.
     *
     * @return string
     */
    public function getStatusAttribute()
    {
        return $this->status;
    }

    /**
     * Append title attribute from translation table.
     *
     * @return string title
     */
    public function getTitleAttribute()
    {
        return $this->title;
    }

    /**
     * Append thumb attribute.
     *
     * @return string
     */
    public function getThumbAttribute()
    {
        return $this->present()->thumbSrc(null, 22);
    }
```
 
### Admin routes
  
Admin routes names have changed, you will have to change RouteServiceProviders and every admin routes name, according to this example table for module Projects: 

| Old routes name       | New routes name       |
|-----------------------|-----------------------|
| admin.projects.index  | admin::index-projects |
| admin.projects.create | admin::create-project |
| admin.projects.store  | admin::store-project  |
| admin.projects.edit   | admin::edit-project   |
| admin.projects.update | admin::update-project |
| admin.projects.show   | admin::show-project   |
| admin.projects.delete | admin::delete-project |
| admin.projects.sort   | admin::sort-project   |
| api.projects.index    | api::index-projects   |
| api.projects.create   | api::create-project   |
| api.projects.store    | api::store-project    |
| api.projects.edit     | api::edit-project     |
| api.projects.update   | api::update-project   |
| api.projects.show     | api::show-project     |
| api.projects.delete   | api::delete-project   |
| api.projects.sort     | api::sort-project     |


### Controllers

In ```Modules/[Module]/Http/Controllers/AdminController.php```, add an ```index()``` method as it is no more implemented in ```BaseAdminController```, default is:

```php
    /**
     * List models.
     *
     * @return \Illuminate\View\View
     */
    public function index()
    {
        $models = $this->repository->all([], true);
        app('JavaScript')->put('models', $models);

        return view('[module]::admin.index');
    }
```

In ```create()``` method of admin controllers, replace ```return view('core::admin.create')``` by ```return view('name_of_module::admin.create')```, do the same for ```edit()``` method.

### Views

Rename /resources/views/vendor/[module]/admin/_index.blade.php to index.blade.php and add

```php
@extends('core::admin.master')

@section('title', trans('projects::global.name'))

@section('main')

[content goes here]

@endsection
```

Replace the create button by:

```php
@include('core::admin._button-create', ['module' => 'name_of_your_module'])
```

Replace ```@include('core::admin._button-edit')```by ```@include('core::admin._button-edit', ['module' => 'name_of_your_module'])```

Update content of ```/Modules/[Module]/Composers/SidebarViewComposer.php``` it should not extends ```BaseSidebarViewComposer``` and authorization is defined by Gate facade, exemple for a module called Projects:

```php
<?php

namespace TypiCMS\Modules\Projects\Composers;

use Illuminate\Contracts\View\View;
use Illuminate\Support\Facades\Gate;
use Maatwebsite\Sidebar\SidebarGroup;
use Maatwebsite\Sidebar\SidebarItem;

class SidebarViewComposer
{
    public function compose(View $view)
    {
        $view->sidebar->group(trans('global.menus.content'), function (SidebarGroup $group) {
            $group->addItem(trans('projects::global.name'), function (SidebarItem $item) {
                $item->icon = config('typicms.projects.sidebar.icon', 'icon fa fa-fw fa-cube');
                $item->weight = config('typicms.projects.sidebar.weight');
                $item->route('admin::index-projects');
                $item->append('admin::create-project');
                $item->authorize(
                    Gate::allows('index-projects')
                );
            });
        });
    }
}
```

Create ```/resources/views/vendor/[module]/admin/edit.blade.php``` with this content (example for a module called Projects):

```php
@extends('core::admin.master')

@section('title', $model->present()->title)

@section('main')

    @include('core::admin._button-back', ['module' => 'projects'])
    <h1 class="@if(!$model->present()->title)text-muted @endif">
        {{ $model->present()->title ?: trans('core::global.Untitled') }}
    </h1>

    {!! BootForm::open()->put()->action(route('admin::update-project', $model->id))->multipart()->role('form') !!}
    {!! BootForm::bind($model) !!}
        @include('projects::admin._form')
    {!! BootForm::close() !!}

@endsection
```

Create ```/resources/views/vendor/[module]/admin/create.blade.php``` with this content (example for a module called Projects):

```php
@extends('core::admin.master')

@section('title', trans('blocks::global.New'))

@section('main')

    @include('core::admin._button-back', ['module' => 'blocks'])
    <h1>
        @lang('blocks::global.New')
    </h1>

    {!! BootForm::open()->action(route('admin::index-blocks'))->multipart()->role('form') !!}
        @include('blocks::admin._form')
    {!! BootForm::close() !!}

@endsection
```
