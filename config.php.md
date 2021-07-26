(page last updated on v0.1-beta.1, information may be incorrect)

The config.php file contains the following:
```php
<?php
/*
  File Name: config.php
  Original Location: /assets/config.php
  Description: Config file for the Database and APIs.
  Author: Mitchell (Creaous)
  Copyright (C) RED7 STUDIOS 2021
*/

// The Domain URL.
$ROOT_URL = "http://localhost";
// The API URL.
$API_URL = $ROOT_URL. "/API";
// The Admin Panel URL.
$ADMIN_URL = "";
// The Storage URL.
$STORAGE_URL = "https://cdn.jsdelivr.net/gh/RED7Studios/RED7Community-CDN@main";
// The CDN URL for assets.
$CDN_URL = "https://cdn.jsdelivr.net/gh/RED7Studios/RED7Community-CDN@main";

// Purchases system using stripe.
$STRIPE_SECRET_KEY = "sk_test_51IhCSFHFvvpJx5JTNNYkrdLu3K5Hep0I80wxHc7XR4moFrbW2HfkkPOsT2jixqzXxIc6666SVC1UBIA0uzymfMib00tV9EajIP";
$STRIPE_PUBLISHABLE_KEY = "pk_test_51IhCSFHFvvpJx5JTi6JC0Gs3vfxkojvppb2T6qnGmMNQgufsGVbeDBGENKZTqaCGMtAijKSgWOealsXfKqzeJbQT00GgXO9hjO";

// Other Options.
$CUSTOM_SESSION_LOCATION = false;
$CSL_PATH = "";
$API_KEY = "ThisIsTheSitesKey";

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

Main Options:
* The Root URL ($ROOT_URL) is the main website root change it to the domain of your website.
* The API URL ($API_URL) is the API website which can be separated from the main website.
* The Admin URL ($ADMIN_URL) is for the admin panel which isn't out at the moment.
* The Storage URL ($STORAGE_URL) is the storage URL for the catalog and other files.
* The CDN URL ($CDN_URL) is the same as the storage URL for the moment.

Purchases System:
* The Stripe Secret Key ($STRIPE_SECRET_KEY) is the purchases secret key using Stripe.
* The Stripe Publishable Key ($STRIPE_PUBLISHABLE_KEY) is the purchases publishable key using Stripe.

Other Options:
* The Custom Session Location ($CUSTOM_SESSION_LOCATION) is defining if PHP should use a custom location for sessions.
* The Custom Session Location Path ($CSL_PATH) is the path of which the Custom Session Location should use.
* The API key ($API_KEY) is what is defined in the database and should be placed inside of there.

Database Credentials:
* The DB_SERVER variable should be the server the site will use for data.
* The DB_USERNAME variable is the username of the database.
* The DB_PASSWORD variable is the password of the user for the database.
* The DB_NAME variable is the name of the database that will be used.