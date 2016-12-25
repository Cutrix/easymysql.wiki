.Pour pouvoir extraire des informations sans options, On fait généralement la requête sql suivant:
SELECT * FROM nom_table; ou SELECT colonne1, colnne2,... FROM nom_table;
Avec easymysql

$easy = new easymysql($db);

$easy->getFromMysql(nom_table, fetch, colonnes...(facultatif));
