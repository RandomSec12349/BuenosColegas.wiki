# Estructura de un .php

`<!DOCTYPE>`
`<html>`
`<head>`
`<title>Exemple</title>`
`</head>`
`<body>`
`<?php `
`/*Comentari php De diverses línies*/`
`//comentari php d’una sola línia`
 `?>`
`</body>`
`</html>`

# Variables

Variables
En PHP, no hi ha l’apartat de declaració de variables i es fa de forma dinàmica.
Per declarar una variable ho fem com: $nomVariable

`<?php`
`$variable=2;/*declaració d’una variable numèrica*/`
`$cadena=“Aixó és una cadena”; /*declaració d’una cadena*/`
`?>`

Per mostrar per pantalla el contingut d’una variable: funció echo

`<?php`
`echo “aquest és el contingut de la variable:”.$variable;`
`echo “aquest és el contingut de la cadena:”.$cadena;`
`?>`

Tipus de dada escalar

**Enter** Un número enter  15
**Real** Un número en coma flotant 8.23
**Cadena** Una sèrie de caràcters “Hola, món!”
**Booleà** Un valor booleà true
**Taula** Un mapa ordenat, que conté noms i números assignats a valors.
**Objecte** Un tipus de dada que pot contenir propietats i mètodes.
**Recurs** Contenen una referència a un recurs extern, com un arxiu o una base de dades.
**Null** Pot contenir només Null com un valor, cosa que significa que la variable explícitament no conté cap valor.

# Operador
* Operadors aritmètics: + (suma), - (resta), * (producte), / (divisió) i % (percentatge)
* Operadors d’assignació: =(iguala)
* Operadors bit a bit
* Operadors de comparació: == (igual), >, <, >= i <=
* Operadors de control d’errors
* Operadors d’ejecució
* Operadors d’increment/decrement
* Operadors lògics: &&(and) i ||(or)
* Operadors per a strings (cadena): . (concatenació)
* Operadors per a arrays
* Operadors de tipus

# Constants
`<?php`
`define("CONSTANT","Hello world.");`
`echo CONSTANT; // mostra "Hello world."`
`echo Constant; // mostra "Constant" emet un avís.`

`define("GREETING", "Hello you.", true); //true força case-­‐insensitive`
`echo GREETING; // mostra "Hello you."`
`echo Greeting; // mostra "Hello you."`

`//funciona a partir de PHP 7`
`define('ANIMALS', array(`
`’gos',`
`’gat',`
`’ocell'`
`));`
`echo ANIMALS[1]; // mostra ”gat”`
`?>`

**IF, Switch, While, For**

## i pot ser 1,2,3...

utilitzant if

`<?php`
`if ($i == 0) {`
`echo "i és igual a 0";`
`}`
`elseif ($i == 1) {`
`echo "i es igual a 1";`
`}`
`elseif ($i == 2) {`
`echo "i es igual a 2";`
`}`
``?>`

Utilitzant switch

`<?php`
`switch ($i){`
`case 0:`
`echo "i es igual a 0";`
`break;`
`case 1:`
`echo "i es igual a 1";`
`break;`
`}`
`?>`

## Quan a>b

<?php
if ($a > $b) {
echo "a és més gran que b";
} else {
echo ”b és més gran que a”;
}
?>

## repetitives

Utilizant While

`<?php`
`/* exemple 1 */`
`$i = 1;`
`while ($i <= 10) {`
`echo $i++;`
`/* el valor presentat seria $i abans de l’increment (post-­‐increment) */`
`}`

`/* exemple 2 */`
`$i = 1;`
`while ($i <= 10):`
`echo $i;`
`$i++;`
`endwhile;`
`?>`

Utilizant for

`<?php`
`for ($i = 1; $i <= 10; $i++) {`
`echo $i;`
`}`
`?>`


# Funcions

UNa funció está definida per $nom. 

## Conexió amb BBDD

Crearem un php nou amb el nom enllaç.php amb el seguent codi a dins:

`<?php`
`$enllaç = mysql_connect('localhost','user_mysql','passw_mysql');`
`if (!$enllaç) {`
`die('No es pot connectar: ' .mysql_error());`
`}`
`echo 'Connectat correctament’;`
`?>`

En el hpph index posarem el seguent codi: 

`<?php`
`include(enllaç.php); // enllaç amb el servidor`
`//Fem que poo_BD sigui la base de dadesb actual`

`$db_nom="poo_BD";`
`$bd_seleccionada = mysql_select_db($db_nom, $enllaç);`

`if (!$bd_seleccionada) {`
`die ('No es pot fer servir' . $db_nom .mysql_error());`
`}`
`?>`

Come s pot veure mysql_elect_db utiliza la funció $db_nom, $enllaç on enllaç l'hem agafat del enllanç.php graciaes al include. SI no volem utilizar funcions el codi quedaria molt guarro...

`... mysql_select_db("poo_BD", mysql_connect('localhost','user_mysql','passw_mysql'));`

Realitzar cosulta: Buscar el nom fred a la taula (si no et funciona será coses de les ''.

`<?php`
`$nom = 'fred';`

`$consulta = "SELECT * FROM ".$db_table_name."`
`WHERE nom = '".$nom."'”;`
`// Executem la consulta`
`$resultat = mysql_query($consulta,$enllaç);`

`// Per comprovar el resultat, el següent mostra la consulta real enviatda a MySQL i l’error possible. Útil per a depuració.`
`if (!$resultat) {`
`$missatge = 'Consulta no vàlida: ' .mysql_error() . '\n';`
`$missatge .='Consulta completa: ' . $consulta; die($missatge);`
`}``

`// Fem servir el resultat.`
 `// Si intentem mostrar $resultat no serà possible accedir a la informació del recurso. Cal fer servir una de les funcions de resultats de mysql: mysql_result(), mysql_fetch_array(), mysql_fetch_row(),etc.`

`while ($fila = mysql_fetch_array($resultat)) {`
`echo $fila['nom'];`
`echo $fila['cognoms'];`
`echo $fila['adreça'];`
`echo $fila['edat'];`
`}`
`?>`

`<?php mysql_close($enllaç);//acabem tancant la connexió`
`?>`


Amb això ya podem començar a crear la nostra web.
