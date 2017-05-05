The register/login page will be structured with PHP and MySQL.

## DATA:

- Username
- Password
- E-mail address
- Gender
- Birth date (if the date is under 16 you can't register on the website).

## Database

Database contains a table named <strong>users</strong> with the data for the registration.

`
<?php     //Connect Database
$connessione_al_server=mysql_connect("localhost","root","root");  // IP, Login e Password
if(!$connessione_al_server){
die ('Error:'.mysql_error()); // Questo apparirà solo se ci sarà un errore
}
 
$db_selected=mysql_select_db("prova",$connessione_al_server);
if(!$db_selected){
die ('Database errato: '.mysql_error());
}
 
?>`

## PHP

`Under construction`