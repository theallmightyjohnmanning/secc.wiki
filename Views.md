### Summary
Views in SECC are handled by a modified version of Laravel's blade template engine. This package is from duncan3dc. Click [here](https://github.com/duncan3dc/blade) for duncan3dc/blade documentation. All of SECC's views are stored in the `app/views` directory. If you want to change this, you will need to modify the service's initialization. The view service is located at `app/models/services/View.php`. This file is a class that extends the duncan3dc Blade library.

### Creating A View
The recommended way to create a view is to the LACE command `view make:name`. This will allow you to create a blade file with boiler plate code anywhere within the `app/views` directory. It also uses the `File` utilities service which requires you to use a `/` if you intend to create a view at any directory deeper than the `app/views` directory itself. An example would be that you wanted to create a page in the `app/views/templates/frontend/pages` directory. You would need to pass the name of the view that you wish to create into LACE like this...   
 `view make:/templates/frontend/pages/about`.  

### Accessing The View Class
The most common way to use views is to display them from a controller. The View class is a model in the services layer. It can be accessed by using the namespace `SECC\Models\Services\View` or a better practice would be to use the SECC singleton. All models in the services layer are registered as singletons and can be accessed via the App container class. Use the namespace `SECC\App` and use the service method to access the View singleton class...   
```php 
App::service('View') 
```  
Now you can access any methods on the view class. You may even want to store it in a variable like this 
```php 
$view =  App::service('View'); 

// Now you can access it's methods like 

$view->render('path.to.view')
```

### Rendering VS Storing
There may be a case where you want to simply use a view to be returned as a string instead of actually displaying the view in the browser. An example of this is the `view make:name` command. It uses the "make" method to generate a string using a code template stored in `app/views/templates/code/view-empty.blade.php`. This file uses the Blade syntax and logic to generate a string of boiler plate code that will generate a view. The method stores the template in a variable using the make method like this 
```php
$template = App::service('View')->make('templates/code/view-empty');
```
On the other hand, if you simply want to use the view to be displayed in the browser the render method is preferred. It echos the view for you so you can simply call 
```php
App::service('View')->render('path.to.view')
```   
and the contents of your view will be displayed.