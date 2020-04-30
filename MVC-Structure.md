# Model
The central component of the pattern. It is the application's dynamic data structure, independent of the user interface. It directly manages the data, logic and rules of the application.

# View
Any representation of information such as a chart, diagram or table. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants.

# Controller
Accepts input and converts it to commands for the model or view.
In addition to dividing the application into these components, the model–view–controller design defines the interactions between them.

The model is responsible for managing the data of the application. It receives user input from the controller.
The view means presentation of the model in a particular format.
The controller responds to the user input and performs interactions on the data model objects. The controller receives the input, optionally validates it and then passes the input to the model.
As with other software patterns, MVC expresses the "core of the solution" to a problem while allowing it to be adapted for each system.
Particular MVC designs can vary significantly from the traditional description here.

### Easy Setup

* Usage Documents:
    * Load the site in your you browser and go to the documentation here: www.example.com/docs
* Dependencies
    * A general understanding of Object-Oriented Programming using PHP.
    * The PHP PDO-Library for database connectivity.
    * PHP 7.2, but should work with minimal change for PHP 5.6.
* Database configuration - see /app/config/database.php
* General Configuration - see /app/config/*


```
root/
    app/
        config/
            config.php - app configuration
            database.php - settings to connect to your database
            routes.php - custom URL routing patterns
        controllers/
            Docs.php - the controller serving up this documentation
        core/
            App.php - all the magic
            Controller.php - Base controller
            Model.php - Base model
        helpers/
            view.php
        /languages
            en_lang.php
            fr_lang.php
            sp_lang.php
        models/
            Users.php - a sample data model
            Sessions.php - database managed PHP Sessions
        views/
            common/
                footer.php - footer of this page
                header.php - header of this page
            docs/
                index.php - this page
        init.php
    public/
        css/ - your styles
        js/ - your scripts
        index.php - the front-loader and environment configurations
        .htaccess - URL routing to the front-loader
        
```

## URL Routing

By default, a URL has a one-to-one relationship to the Controller and Method called which has the following format:

`http://example.com/controller/method/param1/param2`


## Models

Models that you create must be stored in the /app/models/ directory and MUST use a CamelCase.php file naming format. The Class name MUST also be named identically as the file name like so:


The Base Model located here /app/core/Model.php can be extended by your custom models like so: Models

```
class User extends Model
{
    private $db;

    public function __construct()
    {
       $this->db = new Model();
    }

    public function getUsers()
    {
        /* get all users */
        $results = $this->db->select("users");
    }

    public function getMaleUsers()
    {
        /* get a specific user */
        $results = $this->db->select("users", "Gender = 'male'");
    }

    public function addUser($fname, $lname, $age, $gender)
    {
        /* add a new user */
        $data = [
                "fname"  => $fname,
                "lname"  => $lname,
                "age"    => $age,
                "gender" => $gender
                ];
        $this->db->insert("users", $data);
    }
}
```

## Views

Views are the presentation part of the MVC pattern and as such they define design/layout of the page. A typical View might look like the following:


Sometimes you may have reusable parts of your page such as a header and footer. The View Helper loads by default and allows you to "extend" your View. In this example, we are adding the common header and footer View fragments by specifying their location in the sub-directory called "common" within the Views directory, located here:
/app/views/common/

```
extend_view(['common/header'], $data)
... the main body of your html page ...
extend_view(['common/footer'], $data)
```

# Controllers
To understand how Controllers work we need to back up a little bit and recall how we format a URL. For this example lets say we need to query information about a user and display the information on a report.

Our Controller might look like the following:

```
class User extends Controller {

    public function __construct()
    {
        // Load the View Helper other methods in the Class will need.
        $this->load_helper(['view']);
        // You can also preload Models as properties of a Controller Class
        // if they are frequently used by Methods, however, it's more efficent
        // to instanciate a Model from within the method, as shown below.
    }

    // Load the Home Page if the URL does not specify a method
    public function index()
    {
        $this->view('home/index');
    }

    // Get some User data and pass it into the View "user_profile".
    public function report($user_id)
    {
        // Load the User Model so that we can query the database
        $user = $this->model('User');

        // Get this user.
        // Use the selectOne() method for single record returns.
        $bind = [':id' => $user_id];
        $record = $user->select('users','id = :id', $bind);

        // Prepare the values we will pass into the View.
        $data = [
            'users' => $record;
            'is_admin' => 'yes' // some other arbitrary value.
        ];

        // Load the View.
        // The second atribute $data is optional and only required
        // when passing data into a View.
        $this->view('reports/user_profile', $data);
    }
}
```



