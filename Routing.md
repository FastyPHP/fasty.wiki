# Fasty - the fast and simple PHP framework
## Routing

Fasty uses a simple routing system based on symfonys http components<br/>
It supports both a closure call or a _controller::method_ combo

To create a route, navigate to _~/routes_

### Routing to closures

Open _GetRoutes.php_ and add the following

```php
$this->get('/', function() {

    return 'Hello world!';
});
```

Lets say we have a domain called **fasty.com**<br/>
With these 3 lines of code, we've added a route to the root of fasty.com with a message saying "Hello world!"


### Routing to controllers

Routing to controllers is a bit bit more difficult because you need to edit two files - the _.routes.php_ and a controller file

Open up _GetRoutes.php_ and add the following

```php
$this->get('/', 'Web@index');
```

Next, create a file named _web.php_ in the _~/controllers_ folder with the following content

```php
<?php
class Web
{
    public function index() {

        return 'Hello world!';
    }
}
?>
```

Navigate to your domain and you should see a "Hello world!" message<br/>

### End

There's not much more to it, it's easy as that !

Next: [Displaying views using Fasty's template engine](#)
