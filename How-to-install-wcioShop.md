A lot of steps here....

## Update /inc/db.php line 7
` $dbh = new PDO("mysql:dbname=XXXXXXXXXXXXXX;port=3306;host=XXXXXXXXXXXXXX", "XXXXXXXXXXXXXX", "XXXXXXXXXXXX", array(PDO::MYSQL_ATTR_INIT_COMMAND => "SET NAMES utf8") );
`

Replace XXXX with your informations.