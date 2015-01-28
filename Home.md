# Välkommen

## Hur skapar man ett spel?
1. Skapa en fil som heter `server.php` som kommer att hantera anslutningen mellan servern och din spelserver.
```php
<?php 
DEFINE('GAME_KEY', 'My Super Secret Key');
//Databasanslutning $db = ....
//Kontrollera om det är servern som skickat förfrågan.
if (isset($_POST['token']) && $_POST['token'] === GAME_KEY){
    //Nu vet vi att servern har skickat förfrågan samt att vi nu måste lägga till spelarna i vår databas.
    $players = isset($_POST['players']) && is_array($_POST['players']) ? $_POST['players']: null;
    foreach($players as $player){
        //lägg till spelarna i databasen
    }
}






```


