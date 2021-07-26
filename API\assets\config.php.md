(page last updated on v0.1-beta.1, information may be incorrect)

The API/assets/config.php file contains the following:
```php
<?php
/*
  File Name: config.php
  Original Location: /API/assets/config.php
  Description: Config file for the Database and APIs.
  Author: Mitchell (Creaous)
  Copyright (C) RED7 STUDIOS 2021
*/

/* Database credentials. */
define('DB_SERVER', '127.0.0.1');
define('DB_USERNAME', 'communitysite_main');
define('DB_PASSWORD', 'c0mmun1tys1te');
define('DB_NAME', 'red7community');
 
/* Attempt to connect to MySQL database with the credentials. */
$link = mysqli_connect(DB_SERVER, DB_USERNAME, DB_PASSWORD, DB_NAME);
 
// Check connection
if($link === false){
	// Kill it, if it cannot connect.
    die("ERROR: Could not connect. " . mysqli_connect_error());
}
?>
```

Database Credentials:
* The DB_SERVER variable should be the server the site will use for data.
* The DB_USERNAME variable is the username of the database.
* The DB_PASSWORD variable is the password of the user for the database.
* The DB_NAME variable is the name of the database that will be used.