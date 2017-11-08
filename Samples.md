# Following sample applications  will help you to understand how to use Zema PHP Framework to create an application. #

[Home](https://github.com/mhfayez/Zema-PHP-Framework/wiki/Home)

[Documentaion](https://github.com/mhfayez/Zema-PHP-Framework/wiki/Documentation)


## Zema CMS ##

We will start building our CMS in the following order.

* [configuration](#markdown-header-configuration)
* [Routs](#markdown-header-routs)
* [Controller](#markdown-header-controller)
* [View](#markdown-header-view)
* [Partial](#markdown-header-partial)
* [Model](#markdown-header-model)


### configuration ###

Zema PHP Framework uses REST style resource identifiers aka pretty URIs to invoke the action methods of a controller. To achieve this the framework uses Apaches mod_rewrite rules and conditions in .htaccess file.

#### .htaccess ####

A .htaccess file with the rewrite conditions and rewrite rules ships with the Framework. You can find it inside the public folder. You only need to edit the RewrireBase path, so it points to the public directory.

In the following example the public folder is inside the zemacms folder which in turn is in www directory of my Wamp/apache server.

```
#!html

RewriteBase /zemacms/public
```
 
#### config.php ####

In this version config.php file is used for quite a few things. One of these things is Database information e.g database name, database user, database password etc. Set the values of these constants according to your own database. 


```
#!php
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
create a database and change your-db-name to the name of yor database, the username and the password to whatever it is.

Now that we have done the configuration, the framework is ready to use the database. Let us create a menus a users and an article table. 


```
#!sql

CREATE TABLE `menu` (
  `menu_id` smallint(5) UNSIGNED NOT NULL AUTO_INCREMENT,
  `menu` varchar(255) NOT NULL,
  `path` varchar(255) NOT NULL,
   PRIMARY KEY (`menu_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
Now let us insert some data in menus table


```
#!sql

INSERT INTO `menu` (`menu_id`, `menu`, `path`) VALUES
(1, 'Articles', '/articles'),
(2, 'About', '/about'),
(3, 'Contact', '/contact'),
(4, 'Tutorials', '/tutorials'),
(5, 'Docs', '/docs'),
(6, 'Home', '/home');
```

Create article table


```
#!sql

CREATE TABLE `articles` (
  `id` smallint(5) UNSIGNED NOT NULL AUTO_INCREMENT,
  `title` varchar(255) NOT NULL,
  `summary` tinytext,
  `body` mediumtext NOT NULL,
  `image` varchar(50) NOT NULL DEFAULT 'placeholder.png',
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
   PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Now let us put some data in articles table


```
#!sql

INSERT INTO `articles` (`id`, `title`, `summary`, `body`, `image`, `created_at`, `updated_at`) VALUES
(1, 'Zema PHP framework', '', 'Zema PHP Framework is an easy to use  PHP framework created  by Homayoon Fayez.\r\nIt is written in PHP and uses PDO\r\n', 'php_framework.png', '2017-06-05 19:06:31', '2017-09-07 15:20:53'),
(2, 'Ruby on Rails', '', 'Ruby on rails is the web Framework of Ruby.\r\n', 'ruby_on_rails.jpg', '2017-06-05 19:06:31', '2017-08-20 19:43:44'),
(3, 'AngularJS', '', ' AngularJS is a JavaScript-based open-source front-end web application framework mainly maintained by Google.\r\n', 'angular.png', '2017-06-05 19:06:31', '2017-09-14 21:11:21'),
(4, 'Concrete5 ', '', 'Concrete5 is another innovative PHP Framework. It  has an inline editor \r\n                ', 'concreate5.jpg', '2017-06-05 19:06:31', '2017-09-14 21:12:31'),
(5, 'Python', '', '<h3>This is <b>Python </b> </h3>\r\n', 'python-logo.png', '2017-06-05 19:06:31', '2017-09-14 21:13:55'),
(6, 'JS Injection', '', '<script>alert(\'you are bugged\')</script>\r\n<p style="color: red">I leave it up to you! If you wish you can allow tags </p>\r\notherwise you can call htmlspecialchars() on it, when displaying or strip the tags when saving to DB\r\n', 'placeholder.png', '2017-06-05 19:06:31', '2017-09-14 21:03:28'),
(7, 'Router', '', '<h4> creating a router is a pain in the Nick.</h4>\r\n', 'router.jpg', '2017-06-05 19:06:31', '2017-09-14 21:15:08');

```

Create users table


```
#!sql

CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user_name` varchar(150) NOT NULL,
  `password` varchar(150) NOT NULL,
  `first_name` varchar(150) NOT NULL,
  `last_name` varchar(150) NOT NULL,
  `avatar` text,
  `email` varchar(150) NOT NULL,
  `role_id` int(11) NOT NULL,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
   PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Create a role table


```
#!sql

CREATE TABLE `roles` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `role_name` varchar(150) NOT NULL,
   PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Now put some roles in roles table


```
#!sql

INSERT INTO `roles` (`id`, `role_name`) VALUES
(1, 'Administrator'),
(2, 'Author');
```

Create users_roles table


```
#!sql

CREATE TABLE `users_roles` (
  `user_id` int(11) NOT NULL,
  `role_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

ALTER TABLE `users_roles`
  ADD PRIMARY KEY (`user_id`,`role_id`),
  ADD KEY `role_id` (`role_id`);
```

Great! Now the Framework is ready to rumble :)

Let us create some routs, controller and the rest

***Folder structure***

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

### Routs ###

[Back](#markdown-header-zema-cms)

Open app\routs.php file and add the following code to it. If you have directly come to this page and do not to know what this code does then please go to documentation


```
#!php

<?php
/**
 * Author: Mohammad Homayoon Fayez
 * Date: 02-05-2017
 * Time: 08:07
 */

//Note: in this version the routes with variables like $id should always be at the end
Router::parseUrl();
if($_SERVER['REQUEST_METHOD'] == 'GET') {
    Router::get('home', 'Homes@home');
    Router::get('about', 'Homes@about');
    Router::get('articles', 'Articles@getTitles');
    Router::get('articles/add', 'Articles@getAddArticleForm');
    Router::get('users/add', 'Users@getAddUserForm');
    Router::get('users/login', 'Users@getLoginForm');
    Router::get('users/logout', 'Users@logout');
    Router::get('articles/$id', 'Articles@getArticle');
    Router::get('articles/edit/$id', 'Articles@getEditArticleForm');
}
if($_SERVER['REQUEST_METHOD'] == 'POST') {
    Router::post('articles/save', 'Articles@saveArticle');
    Router::post('users/save', 'Users@addUser');
    Router::post('users/login', 'Users@login'); //Todo: Should be get. its not creating a resource
}
if($_SERVER['REQUEST_METHOD'] == 'PUT') {
    Router::put('articles/edit', 'Articles@editArticle');
}
if($_SERVER['REQUEST_METHOD'] == 'DELETE') {
    Router::delete('articles/delete/$id', 'Articles@confirmDelete');
}

Router::notFound();
```

We can see that the first rout is of type get, it uses the'articles' rout to invoke the 'getTitles' method of ***Articles*** controller.


```
#!php
<?php

Router::get('articles', 'Articles@getTitles');
```

So let us give it the Articles controller and the getTitles method

### Controller ###

[Back](#markdown-header-zema-cms)

In the app/controllers folder create Articles.php file and paste the following code in it. 

Note: controller filename and class name must start with a capital letter.

***Articles controller***

```php

<?php
/**
 * Author: Mohammad Homayoon Fayez
 * Date: 01-05-2017
 * Time: 15:50
 * Articles controller
 * Uses core Controller's model Method to get an instance
 * of the model it wants to use.
 **/

class Articles extends Controller
{
    private $articleModel;
    private $titles;
    /**
     * Article constructor.
     */
    function __construct()
    {
        //Zema PHP Framework expects that the id and title in Article table are called 'id' and 'title'
        //If you have named them otherwise e.g 'article_id' and 'article_title' then you must call the parent constructor as following.
       // parent::__construct('article_id', 'article_title');
        $this->init();
        //gets the model
        $this->articleModel =  $this->model('Article');
        $this->view('main');
        //enable  the partials you want to  use on this page.
        //the partials must exist in the partial folder
        $this->partial(['menu/_main-menu', 'menu/_aside-list']);
        //It's better to create the article list in constructor, otherwise we have to repeat it in each method
        //get articles titles
        $this->titles = $this->articleModel->getArticleList();
        //create Menu using articles titles
        $this->createMenu($this->titles);

    }
    /**
     *Method articles gets all the articles titles
     */
    public function getTitles()
    {
        //the list is already generated in the controller, so we just call the $this->create() to create the view
        //But if you want to show some default text then do the following
        $this->partial('_article');
        //hide the article_title tag or set its value to empty
        //$this->hide([TAGS['article_title']]);
        $this->setTag(TAGS['article_title'],'');
        $this->setTag(TAGS['article'],'Default text: </br> To show'.
        'some default text, you can use the _article partial, which you will create anyway for showing the articles'.
        ' and then set it\'s TAGS values to whatever you want to show here OR you can create '.
        ' a _default.html partial in views\partials\ folder and use it');

        exit($this->create());
    }

    /**
     * Gets article  by id
     * Then sets the title and body of the article in  the view and partial templates
     * @param $id
     */
    public function getArticle($resource)
    {
        //ToDo: Error handling e.g if $id != numeric
        $this->partial('_article');
    //    $this->createMenu($this->titles);
        $article = $this->articleModel->getArticle($resource);
        $this->setTag(TAGS['article_title'],$article['title']);
        // concerned with security? then either htmlspecialchars it on saving or
        // on displaying or allow only specific tags only if you trust the users
        $this->setTag(TAGS['article'],$article['body']);
        //$this->setArticle(htmlspecialchars($article['body']));
        $this->setTag(TAGS['article_image'],$article['image']);

        exit($this->create());
    }

    /**
     * @param $title
     * @param $body
     */
    public function getAddArticleForm()
    {
        //ToDo: set the partial only  if the user is  logged in
        $this->partial('form/_add-article-form');
        exit($this->create());
    }

    /**
     * @param $request
     */
    public function getEditArticleForm($request)
    {
        //ToDo: set the partial only  if the user is  logged in
        $this->partial('form/_edit-article-form');
        $article = $this->articleModel->getArticle($request);
        $this->setTag(TAGS['article_id'],$article['id']);
        $this->setTag(TAGS['article_title'],$article['title']);
        $this->setTag(TAGS['article'],trim($article['body']));
        exit($this->create());
    }

    /**
     * saves the submitted article
     * @param $request
     */
    public function saveArticle($request)
    {
        //ToDo: Allow  save only  if  the user is  logged in
        $this->articleModel->save($request);
        $this->redirect("articles");
        exit($this->create());
    }

    /**
     * @param $resource
     */
    public function editArticle($resource)
    {
        //ToDo: Allow  update only  if  the user is  logged in
        $this->articleModel->update($resource);
        $this->redirect("articles/".$resource['id']);
        exit($this->create());
    }

    /**
     * @param $resource
     */
    public function confirmDelete($resource)
    {
        $this->hide([TAGS['article_title'], TAGS['article']]);
        //  $this->partial('_delete-article');
        $this->articleModel->delete($resource);
        $this->redirect("articles");
        exit($this->create());
    }

    /**
     * private local method
     * Sets the articles list in  an aside-menu
     * @param $titles
     */
    private function createMenu($titles){
        $buttons[] = $this->getContents('elements/_button-group');
        $menu = $this->make($titles, 'a', 'href = '.ZEMA_ROOT.'/articles')->addTag('td');
        if(isset($_SESSION['user_name']) and $_SESSION['user_name'] !== 'Guest' ) {
           //add buttons to all the menu items
            $menu = $menu->add($buttons, 'td')->addTag('tr')->get();
            $this->setTag(TAGS['aside_menu'], $menu);
        } else {
            //Now wrap each <td> in a <tr> and get the finished htmlized menu.
           $menu = $menu->addTag('tr')->get();
           //and Finally set the {ZEMA-ASIDE-MENU} tag in the template with the $menu
           $this->setTag(TAGS['aside_menu'], $menu);
        }
    }

}

```

You might have noticed that in the constructor we have passed the 'main' string to the view method. It means that the view method will try to find a main.html file in the app/view folder.

Let us create the main.html file in the app/views folder 

### View ###

[Back](#markdown-header-zema-cms)

Folder structure for the views and partials:

- Views
    - partials
        - element
        - form
        - menu

Create the main.html file in app/views and copy paste the following code to it

note: in this example I am using foundation.css which can be downloaded from Zurb Foundation's page
alternatively you can use bootstrap or your own css. Just put your stylesheet file in the public/css folder.

The JavaScript files must go into public/js folder.


```
#!html

<!DOCTYPE html>
<!--[if IE 9]><html class="lt-ie10" lang="en" > <![endif]-->
<html class="no-js" lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zema CMS</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/foundation/6.2.4/foundation.min.css">
    <link rel="stylesheet" href="{ZEMA_ROOT}/css/app.css">
</head>
<body>
<div class="row">
    <div class="large-8 columns">
        {_MAIN-MENU}
        <hr/>
    </div>
    <div class="large-4  columns">
            {ZEMA_USER}
            <a style="float:right" class = "button primary tiny" href="{ZEMA_ROOT}/users/{ZEMA_AUTH_PATH}">{ZEMA_LOGIN_LOGOUT}</a>
    </div>
</div>

<div class="row">
    <div class="large-8 columns" role="content">
        {_ARTICLE}
        {_ADD-ARTICLE-FORM}
        {_EDIT-ARTICLE-FORM}
    </div>
    <aside class="large-4 columns">
        {_ASIDE-LIST}
    </aside>
</div>


<footer class="row">
    <div class="large-12 columns">
        <hr/>
        <div class="row">
            <div class="large-6 columns">
                Powerd by <strong> Zema Framework</strong>
            </div>
        </div>
    </div>
</footer>
<script src="{ZEMA_ROOT}/js/app.js"></script>
</body>
</html>

```

We have {_MAIN-MENU}, {_ARTICLE}, {_ADD-ARTICLE-FORM}, {_EDIT-ARTICLE-FORM} and {_ASIDE-LIST} partial-tags in our main template. Let us create these partilas

### Partial ###

[Back](#markdown-header-zema-cms)


```
#!html
<!--  app/views/partials/_article.html -- >
<article>
    <h3>{ZEMA_ARTICLE_TITLE}</h3>
    <h6>Written by <a href="#">Author</a> on May 12, 2017.</h6>
    <div class="row">
        <div class="large-6 columns" contenteditable="true">
            <p>{ZEMA_ARTICLE}</p>
        </div>
        <div class="large-6 columns">
            <img src="{ZEMA_ROOT}/images/{ZEMA_ARTICLE_IMAGE}"/>
        </div>
    </div>
</article>
```

```
#!html
<!-- app/views/partials/form/_add-article-form.html -->
<form action="{ZEMA_ROOT}/articles/save" method="post">
    <div class="row">
        <div class="medium-10 columns">
            <label>Input Label
                <input type="text" name="title" placeholder="Title">
            </label>

            <label>
                Body
                <textarea rows="6" placeholder="None" name="body"></textarea>
            </label>
        </div>
    </div>
    <input type="submit" name="submit" value="submit">
</form>
```

```
#!html
<!-- app/views/partials/form/_edit-article-form.html -->
<form action="{ZEMA_ROOT}/articles/edit" method="post">
    <div class="row">
        <div class="medium-10 columns">
            <label> Title
                <input type="text" name="title" value="{ZEMA_ARTICLE_TITLE}">

            </label>
            <input type="hidden" name="id" value="{ZEMA_ARTICLE_ID}">
            <input type="hidden" name="_METHOD" value="PUT"/>
            <label>
                Body
                <textarea rows="6" placeholder="None" name="body">
                    {ZEMA_ARTICLE}
                </textarea>
            </label>
        </div>
    </div>
    <input type="submit" name="submit" value="Update">
</form>
```

```
#!html
<!-- app/views/partials/menu/_main-menu.html -->
<div class="nav-bar text-center right">
    <ul class="button-group">
        <a class="hollow button" href="http://localhost/zemacms/public/home">Home</a>
        <a class="hollow button" href="http://localhost/zemacms/public/docs">Docs</a>
        <a class="hollow button" href="http://localhost/zemacms/public/tutorials">Tutorials</a>
        <a class="hollow button" href="http://localhost/zemacms/public/contact">Contact</a>
        <a class="hollow button" href="http://localhost/zemacms/public/articles">Articles</a>
        <a class="hollow button" href="http://localhost/zemacms/public/about">About</a>
    </ul>
</div>
```

```
#!html
<!-- app/views/partials/menu/_aside-list.html -->
<div class="row">
    <div class="large-6 columns"><h5>Articles</h5></div>
    <div class="large-6 columns"><a class="float-right" href="{ZEMA_ROOT}/articles/add">Add Article</a></div>
</div>

    <table>
       {ZEMA_ASIDE_MENU}
    </table>

```



```
#!html
<!-- app/views/partials/elements/_button-group.html -->
<div class="input-group-button">
    <a href="{ZEMA_ROOT}/articles/edit/$id" class="button no-margin tiny success">Edit</a>
    <form  action="{ZEMA_ROOT}/articles/delete/$id" method="post" style="display:inline;">
        <input type="hidden" name="_METHOD" value="DELETE">
        <input type="submit" name="submit" value="Delete" class="button no-margin tiny alert" onClick="javascript: return confirm('Please confirm deletion');">
    </form>
</div>

```


Finally we need the Articles model which will be used to get article titles, image and body 


### Model ###

[Back](#markdown-header-zema-cms)

Create the app/model/Article.php file in the models folder and copy paste the following code.

Note: controller file name and class name must start with a capital letter.


```
#!php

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

    public function update($resource){
        try {
            $query = 'UPDATE articles SET title = :title, body = :body WHERE id = :id ';
            Db::prepareAndExecute($query, $resource, false);
        }catch (PDOstatementException $e) {
            echo $e->getMessage();
        }
    }

    public function delete($resource)
    {
        try{
            $query = 'DELETE from articles WHERE id = :id';
            Db::prepareAndExecute($query, $resource, false);
        }catch (PDOstatementException $e){
            echo $e->getMessage();
        }

    }

}
```


### Launching the application ###

[Back](#markdown-header-zema-cms)


Now you are ready to launch the application. Fire it from your browser: (/articles is the route we have defined in our routs.php to invoke the getTitles action.

```
#!html
   http://localhost/zemacms/public/articles
```

## Part II ##

### Create Home Controller ###

Home controller

### Create home partials ###