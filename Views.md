# Fasty - the fast and simple PHP framework
## Views

(If you are reading this, it's considered that you have read the previous page: https://github.com/FastyPHP/fasty/wiki/Routing)

Fasty currently supports only one template engine - [Smarty](http://www.smarty.net/)<br/>
It's very fast, reliable, and on top of that, it has a rich syntax<br/>

Views (template files) are stored inside _public/Templates/Views_ directory and have a _.tpl_ file extension

To display a view, you can use the helper function `view();`

By default, Fasty comes with a template called _welcome.tpl_ <br/>
To display it, simply add the following code to your web controller class (the one we created in the previous page):

```php
public function index() {

    return view('welcome');
}
```

The view helper function accepts 2 parameters, the first one is mandatory while the second one is optional
```php
view(string $templateName, array $arguments);
```

The $templateName is obviously the template you want to load<br/>
If you want to load a template inside a folder, you can use the traditional folder/template
```php
view('folder/template');
```
or you could use a . separator
Like so:
```php
view('folder.template');
```

The $arguments param is an array that contains variables that you want to pass to a template you're loading<br/>
So for example, you want to pass a variable $hello to the template welcome<br/>
You would do so by typing
```php
view('welcome', [
    'hello' => 'Hello world!'
]);
```
And inside the welcome.tpl file, you would access the hello variable by using the following

```html
{$hello}
```

For a more detailed syntax documentation, please visit the official smarty docs here: http://www.smarty.net/docsv2/en/

### Next

[Using Fasty's database interface](#)