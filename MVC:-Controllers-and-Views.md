For more advanced users who like to keep things organised and well structured, ProtonSite supports basic MVC principles.

## Controllers

The job of a controller, is to keep the logical code away from the design code. Do all your processing in the controller, and then pass to the view.

Create a file in your private folder with the name of your controller starting with a capital letter, and to help us identify it later, put the word `Controller` after it, with the `.php` extension. (e.g. For a controller called Main, call it MainController.php)

Define a class with the same name that extends `ProtonSite\ProtonController`.

```php
class MainController extends ProtonSite\ProtonController {
    
}
```

Give each view related to this controller its own function within the controller class. You can also create as many other functions as you wish to help you process information and to keep things organised, but in this example, let's just keep it simple.

```php
public function hello() {
    
}
```

## Views

A view is what gets displayed to the user. It would be mostly frontend code like HTML, CSS, JavaScript that goes into a view, but some minimal PHP can also be put there for things like accessing information passed from the controller.

Create a folder inside your `private` folder called `views`, then create a file for one of your views with the `.php` extension. As views are all stored in a separate folder, there are no naming rules, just as long as you remember what you called the file, or your view won't load.

Put any code you want to display in that file and save it.

Back in your controller, in the function you created for this view, execute the `view()` method that belongs to the superclass `ProtonController`. It takes 2 parameters, the path to the view file relative to the `views` folder without the `.php` extension, and an optional array of information you wish to pass to the view. Echo the result.

```php
// views/hello.php
public function hello() {
    echo $this->view('hello');
}
```

To pass information to the view, use Key => Value array like so.

```php
// views/hello.php
public function hello() {
    echo $this->view('hello', ['name' => 'John Doe']);
}
```

Retrieve information passed to the view using the `$data` variable containing the array you passed.

## Full Code Example for a View

> MainController.php

```php
<?php

class MainController extends ProtonSite\ProtonController {
    
    public function hello() {
        echo $this->view('hello', ['name' => 'John Doe']);
    }
    
}
```

> views/hello.php

```php
<p>Hello <?php echo $data['name']; ?></p>
```

## Routing to the Controller

Inside your public `index.php` file, create an instance of the controller.

```php
$mainController = new MainController;
```

Register the route, but instead of putting in a closure function as shown in the [Routing](./Routing) documentation, use an array. The first element of the array is the instance of the Controller, and the second element is the function/method you wish to call.

```php
Route::register('GET', 'hello', [$mainController, 'hello']);
```