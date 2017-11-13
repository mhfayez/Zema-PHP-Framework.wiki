# Zema PHP Framework #

[Home](https://github.com/mhfayez/Zema-PHP-Framework/wiki/Home)

[Samples](https://github.com/mhfayez/Zema-PHP-Framework/wiki/Samples)

## Documentation ##

* [configuration](#configuration)
* [View](#view)
* [Tags](#tags)
    * [Data Tags](#data-tags)
    * [Partial Tags](#partial-tags)
    * [Menu Tags](#menu-tags)
* [Lists and Menus](#lists-and-menus)
* [Controllers](#controllers)
* [Models](#models)
* [Usage](#usage)
* [Scaffolding](#scaffolding)

## Server Requirements ##

* PHP >= 7.0.0
* PDO PHP Extension
* Mysql >= 5.7

## Installation ##

Clone / Download, unzip and put in the root directory of your web server e.g www or htdocs

### First Usage ###

After download, you first need to configure the system by setting dbname, username and password in config.php [configuration](#configuration).

Now you can launch the application from the browser by typing ``` http://localhost/{your-folder-name-in-www}/public ```

This will result in ``` [docs] Malformed rout, rout is not created in rout.php or Controller and Action method does not exist ```

To solve this: you can either manually create a Home controller in the ***controller*** folder or you can use scafolding to create one for you or run the following command to create the whole application.

If you run ``` php make.php app ``` from the scaffold folder then it automatically generate the views folder and some controllers and models. For this to work you first need to configure the system by setting dbname, username and password in config.php

To use scaffolding: go to [Scaffolding](#scaffolding)

Now it should work if you launch the application again ``` http://localhost/{your-folder-name-in-www}/public ```


***Directory structure***

- app
    - controllers
    - core
        - exceptions
    - models
    - views
        - partials
            - element
            - form
            - menu
- public
- scaffold

## Configuration ##

[Back](#documentation)

1. Set the database information (host, username, password, database etc.) in config.php

set Development environment, Database name, database user-name and password in config.php file as follows

```php
<?php 
/**
*config.php
*/
const ZEMA_ENVIRONMENT = 'development' //or 'production';
const DB_DSN = "mysql:host=localhost;dbname=your-db-name;charset=utf8";
const DRIVER = 'mysql';
const HOST = 'localhost';
const USERNAME = 'root'; //your db username
const PASSWORD = '';//your db user password
const DATABASE = 'your-db-name';
```

2. Change the path of RewriteBase in .htaccess file to public folder of  your application

Zema Framework includes a public/.htaccess file. Set the RewriteBase to point to Zema pbublic directory. 

In the following exaple the Zema Framework is in the zemacms folder in Apache www folder. The RewriteBase will be as follows

```
RewriteBase /zemacms/public
```
Be sure to enable the mod_rewrite module in apache

And from a browser you will use the service as :

```html

    http://localhost/path_to_your_mvc_public_folder

    e.g http://localhost/zemacms/public/

```

## View ##

[Back](#documentation)

View is generated from template files that contains ZEMA data tags and Partial tags. Following is an example of a template. 

#### Example of a main template #####

```html
 <!DOCTYPE html>
 <html lang="en">
 <head>
     <link rel="stylesheet" href="{ZEMA_ROOT}/css/app.css">
 </head>
 <body>
 
 <div class="row">
     <div class="large-10 columns">
         {_MAIN_MENU}
     </div>
     <div class="large-2 columns">
         <h4>{ZEMA_USER}</h4>
     </div>
 </div>
 
 <div class="row">
     <div class="large-9 columns" role="content">
         {_HOME}
         {_ARTICLE}
     </div>
     {_ASIDE_LIST}
 </div>
 <script src="{ZEMA_ROOT}/js/app.js"></script>
 </body>
 </html>

```

Creating a Zema template is very simple. Use any html framewok (bootstrp/foundation/etc) to design your application. When finished just remove the hardcoded/static menus, lists or content and just use the relevent ZEMA_TAGS instead. 

## TAGS ##

[Back](#documentation)

Tags are defined as an array in the config.php file. Tags are embedded in Zema templates which are plain html files. The value of these tags are set in the controllers. 

##### Setting Tags #####

Controllers use the ***Tagger*** Class' setter methods to set the values of TAGS. The Tagger Class' setTag methods take 2 arguments. 

e.g setTag($tag, $value);

First argument is the TAG

Second arguemtn is the VALUE we want to set for that TAG

For example, the following will substitute any instance of ***ASIDE-MENU*** Tag, found in the partial template loaded by a controller, with the list {'Zema PHP framework', 'Ruby on Rails', 'AngularJS'}

```php
<?php
         $menu = $this->setTag(TAGS['aside_menu'], {'Zema PHP framework', 'Ruby on Rails', 'AngularJS'});

```

There exist two types of tags in Zema Framework.

* Data Tags
* Partial Tags

Partial tags and data tags both are capitalized and enclosed in curly brackets e.g. `{ZEMA-USER}` and `{_MAIN-MENU}`

* Data Tags are in uppercase e.g. {ZEMA_USER}
* Data Tags are always prefixed with ZEMA
* Partial Tags always start with an underscore

### Data Tags ###

[Back](#documentation)

You can find a list of data tags as an associative array constant in the config.php file.

```php
<?php
//Tags used in views  and  partials
const TAGS = [
    'user'              =>  'zema_user',
    'login_logout'      =>  'zema_login_logout',
    'auth_path'         =>  'zema_auth_path',
    'main_menu'         =>  'zema_main_menu',
    'aside_menu'        =>  'zema_aside_menu',
    'article_id'        =>  'zema_article_id',
    'article_title'     =>  'zema_article_title',
    'article_image'     =>  'zema_article_image',
    'article'           =>  'zema_article',
    'content_id'        =>  'zema_content_id',
    'content_title'     =>  'zema_content_title',
    'content'           =>  'zema_content',
    'content_image'     =>  'zema_content_imgae',
    'auther'            =>  'zema_author',
    'created'           =>  'zema_created',
    'updated'           =>  'zema_updated',
    'doc_title'         =>  'zema_doc_title',
    'default_content'   =>  'zema_default_content',
];

```

#### Example ####

In your PHP code (e.g controllers) you can use the correspondig array keys to set the value of a tag e.g to set the value of zema_main_menu TAG you will do the following. 

```php
<?php

$this->setTag(TAGS['main_menu'], {'Home', 'About', 'Contact Us'});

```

### Partial Tags ###

[Back](#documentation)

Before knowing Partial Tags you need to know what a Partial is. If you have worked with Zurb Foundation or a ruby on rails application then you know what a partial is.
It's an html file which contains a part of your application. like a single page application where the main.html file contains the header and footer section and some other necessory html tags
and contents are loaded within this main.html when needed.

#### Example of a partial #####

_main-menu.html partial

```html
<div class="nav-bar right">
    <ul class="button-group">
        {ZEMA_MAIN_MENU}
    </ul>
</div>
```

Partial tags are the tags which are replaced by the content of a partial template. They are embedded in the main templates or in other partials as TAGS, thus the name Partial-tags.

* Partial Tags are also in uppercase e.g {_MAIN_MENU}
* Partial Tags always start with an Underscore

Note: The partial filename could be of any format. It is recommended to prefix the filename with an underscore (_) and use hyphen(-) for word separation e.g _main-menu.html

The above _main-menu.html partial can be used in the main.html template as follows

```html
 <!DOCTYPE html>
 <html lang="en">
 <head>  
 </head>
 <body>
     <div>
         {_MAIN_MENU} <!-- The above _main-menu.html partial will be rendered here -->
     </div>
    .
    .
    .
 </body>
 </html>

```

#### Menu Tags

[Back](#documentation)

For brevity the outermost html tags like <UL>, <OL> or <TABLE> are not generated by the back-end. It makes it more readable and easy to set/change classes and IDs on the outer tags if they are lift for the front-end. 

For example its easier to understand and manipulate the following code.

```html
<div class="nav-bar right">
    <ul class="button-group">
        {ZEMA_MAIN_MENU}
    </ul>
</div>
```

Instead of the following where the front-end developer would not know if it will render the menu in a list or table or ... and for setting the class one would need to change the back-end code.

```html
<div class="nav-bar right">
    {ZEMA_MAIN_MENU}
</div>
```

### Lists and Menus ###

[Back](#documentation)

1. Lists and Menus
    
    As opposed to other template engines, Zema Framework does not send data from the controller to the template. Lists and menus are instead created at back-end 
    
   For Example

```php
<?php
     $menu = $this->make($titles, 'a', 'href = '.ZEMA_ROOT.'/articles')->get();
```
   Where $titles is an array of some title e.g [0=>['id'=>1, 'title'=>'Zema PHP framework'], 1=>['id'=>2, 'title'=>'Python']], Will generate something like the following

```html
    <a href="http://localhost/zemacms/public/articles/1">Zema PHP framework</a>
    <a href="http://localhost/zemacms/public/articles/2">Python</a>
    <a href="http://localhost/zemacms/public/articles/3">Ruby on rails</a>
```

This anchor tag can then be wrapped in any other tag e.g ***li***, or inner and outer tags like ***td*** wrapped in ***tr*** etc.

For example:

```php
<?php
        $menu->addTag('td')->addTag('tr');
```

Then the ZEMA_TAG which will be used in the template kan be assigned the value of $menu. For example the aside_menu is set like this

```php
<?php    
        $this->setTag(TAGS['aside_menu'], $menu);
```
which can be used in the template as follows.

```html

<table>
      {ZEMA-ASIDE-MENU}
</table>
```

OR if ***li*** is added to the menu items then {ZEMA-ASIDE-MENU} will be use inside <ul>
    
    
```html
<ul class="menu">
 {ZEMA-ASIDE-MENU}
</ul>       
```

2. Classes and IDs
    
    As the lists and Menu items are generated by back-end therefore ID's and css classes can only be added from within controllers.
    e.g. on an <li> tag or an achor <a href> tag
    
```php
        <?php
           $menu = $this->make($titles, 'a', 'class = "someClass" href = "#"');
```
 
 This will generate something like the following where class="myclass" attribute is added to the anchor tag: 
 
```html
            <a class="someClass" href="http://localhost/zemacms/public/articles/1">Zema PHP framework</a> 
```
    
3. Extra buttons

     To create buttons (e.g edit and/or delete buttons) for each item in a list generated by Back-end then those buttons should be created at back-end and add them to the menu items.
 
###### Generating Extra Buttons ######

Two different aproaches to add ekstra elements(buttons etc) to any list generated by using make() method.

I. Directly using html in the controller

```php
<?php
    $deleteButton = ' <form action="'.ZEMA_ARTICLES.'delete/$id" method="post" style="display:inline;">'.
                '<input type="hidden" name="_METHOD" value="DELETE">'.
                '<input type="submit" name="submit" value="Delete" class="button no-margin tiny alert" onClick="javascript: return confirm(\'Please confirm deletion\');">'.
                '</form>';
    $editButton = '<a href="'.ZEMA_ARTICLES.'edit/$id" class="button no-margin tiny success">Edit</a>';
    
    $buttons = [$editButton, $deleteButton];
```
This approach will polute controller with html code 

II. Create a partial and put it in the views/partials/elements folder and user getContent() method

```php
<?php

     $buttons[] = $this->getContents('elements/_button-group');

```

The following code will add these buttons to the ***$menu***. item

```php
<?php
    //in a real implementation the menu array will come from a Database
    $menu = $this->make({'Zema PHP framework', 'Ruby on Rails', 'AngularJS'}, 'a', 'href = '.ZEMA_ROOT.'/articles')
    $aside_menu = $menu->add($buttons, 'td', 'tr'); //The add method adds the $buttons to the $menu
    $this->setTag(TAGS['aside-menu'], $aside_menu);
```

This will add the ***Delete*** and ***Edit*** buttons to the **$menu** in a table when the Tag is used in the template. 

***For Example***

```html

<table>
    {ZEMA-ASIDE-MENU}
</table> 
```

It will look like this: 

![buttons.PNG](https://github.com/mhfayez/Zema-PHP-Framework/wiki/buttons.PNG)


### Controllers ###

[Back](#documentation)


Controllers in Zema PHP Framework are the same as in other MVC frameworks. A controller contains Action methods, chooses the view, fetches data from a model, prepares the data and sets the ZEMA_TAGS.
Controllers use the Base Controller to inherit some functionality. Following is an example of a controller.

```php
    <?php

        class Articles extends Controller
        {
                private $articleModel;
                private $titles;

                function __construct()
                {
                    $this->articleModel =  $this->model('Article');
                    $this->view('main');
                    $this->partial(['menu/_main-menu', 'menu/_aside-list']);
                }
                
                public function getTitles()
                {
                    //get articles titles from model
                     $this->titles = $this->articleModel->getArticleList();
                     $menu = $this->make($this->titles)->addTag('li')->get();
                     $this->setTag(TAGS['aside_menu'], $menu);
                    
                    exit($this->create());
                }

                public function getOne($id)
                {
                    echo "GetOne is invoked";                   
                    exit($this->create());
                }
        }
```

* If you create something in the constructor it will be available for all the methods of the controller.

* If you create something (menu, list etc) inside a method e.g add() method, then it will be available only if you 
invoke the add() method e.g ``` localhost/zemacms/articles/add ```

Now if you route to another method e.g. by clicking on Edit button (localhost/zemacms/articles/edit), the menu or list you
had created in the add() method will disappear. 


### Models ###

[Back](#documentation)

The Zema PHP Models are simple models like all other models. They use the DB singleton to get a PDO and do their job.

it looks like this

```php
<?php

class Article {

    public function __construct() {
        Db::connect();
    }
//ToDo Exception handling

    /**
     * Public getArticle method
     * @param $id
     * @return mixed
     */
    public function getArticle($id) {
        $query = "SELECT id, title, body, image FROM articles WHERE id = ?";
        try {
            $stmt = Db::prepareAndExecute($query, $id, PDO::FETCH_ASSOC);
            $article = $stmt->fetch();
        }catch (PDOstatementException $e){
            echo $e->getMessage();
        }
        return $article;
    }

    /**
     * Public getArticleList method
     * @return mixed
     */
    public function getArticleList() {
        try {
            $query = 'SELECT id, title FROM articles';
            $stmt = Db::setFetchMode($query, PDO::FETCH_ASSOC);
            $list = $stmt->fetchAll();
        }catch (PDOstatementException $e) {
            echo $e->getMessage();
        }
        return $list;
    }


    public function save($resource){
        try {
            $query = 'INSERT INTO articles (title, body) VALUES(:title, :body) ';
            Db::prepareAndExecute($query, $resource, false);
        }catch (PDOstatementException $e) {
            echo $e->getMessage();
        }
    }
    
  }
```

### init.php ###

init.php auto loads whenever a file is required.


```php
<?php
session_start();
'ERROR_REPORTING';

spl_autoload_register(function ($class){
    require_once realpath(__DIR__).DIRECTORY_SEPARATOR."core".DIRECTORY_SEPARATOR."$class.php";
});

require_once realpath(__DIR__).'/config.php';
require_once realpath(__DIR__) . '/routs.php';

```

### Usage ###

[Back](#documentation)

##### To get a resource

```html

    http://localhost/zemacms/public/{resource name}
    
    Example : To get a list of all articles: http://localhost/zemacms/public/articles
    
    Example : To go to  home: http://localhost/zemacms/public/home
  
```

##### To get a resource by ID

```html
    http://localhost/zemacms/public/{resource name}/{id}
 
    Example: To get article  by id: http://localhost/zemacms/public/articles/1
```


How to set a path to a resourc?
-------------------------------

You can create path to  a resource by adding a route in route.php file by calling the get($rout, $resource) method
of the Router class.

Example

```php
<?php

    Router::get('articles', 'Articles@getList');
    Router::get('articles/$id', 'Articles@getOne');
```

You must pass 2 arguments to  get method.


* First argument is the rout you want to  use in your get calls. you can name it  anything you wish. 
* Second argument is the  controller name and method name separated by @. 

for example 'Articles@getList': Where 'Articles' is the name of the controller and 'getList' is the name of a method in the 
Article controller.

Now the following url will invoke the getList method of Articles controller

```html

http://localhost/zemacms/public/articles

```

The same apply for put, post and delete

How to define get put post and delete in rout.php
--------------------------------------------------
Firs : call Router::parseUrl();

Then : define your routs in rout.php as shown bellow 

Last : call Router::notFound();

```php
<?php

Router::parseUrl();
if($_SERVER['REQUEST_METHOD'] == 'GET') {

    Router::get('home', 'Homes@home');
    Router::get('about', 'Homes@about');
    Router::get('articles', 'Articles@getTitles');
    Router::get('articles/add', 'Articles@getAddArticleForm');
    Router::get('articles/$id', 'Articles@getOne');
    Router::get('articles/edit/$id', 'Articles@getEditArticleForm');
}
if($_SERVER['REQUEST_METHOD'] == 'POST') {
    Router::post('articles/save', 'Articles@saveArticle');
    Router::post('users/save', 'Users@addUser');
}

if($_SERVER['REQUEST_METHOD'] == 'PUT') {
    Router::put('articles/edit', 'Articles@editArticle');
}

if($_SERVER['REQUEST_METHOD'] == 'DELETE') {
    Router::delete('articles/delete/$id', 'Articles@confirmDelete');
}

Router::notFound();
```

### How to use PUT from a Form ###

Form's request method is normally GET or POST. To send a PUT resquest you must use method="post" and send a hidden <INPUT> ellement with name="_METHOD" and value="PUT".

```html
<form action="{ZEMA_ROOT}/articles/edit" method="post">
    <label> Title
        <input type="text" name="title" value="{ZEMA_ARTICLE_TITLE}">
    </label>
    <input type="hidden" name="_METHOD" value="PUT"/><!-- Here we send the hidden PUT value så the router can treat it as a PUT request-->
    <label>
        Body
        <textarea rows="6" placeholder="None" name="body">
            {ZEMA_ARTICLE}
        </textarea>
    </label>
    <input type="submit" name="submit" value="Update">
</form>
```

### Scaffolding ###

Zema PHP Framework has a basic scaffolding which can generate controllers, models, view-templates and a full application.

creating a model

``` php make.php model article ```

creating a controller

``` php make.php controller articles ```

creating a view-template 

``` php make.php view main ```

creating an entire application with model, controller and view-template

``` php make.php app ```

### Conventions ###

[Back](#documentation)

* model name starts with Capital letter and in singular form e.g Post
* controller name starts with Capital letter and in plural form e.g Posts
* all file names in lowercase
* partial names always start with an underscore e.g _about.html, _aside-list.html
* data tags inside the templates always in Capital letters inclosed in {} e.g {ZEMA_ARTICLE}
* partial tags start with an underscore always in Capital letters inclused in {} e.g {_ABOUT}