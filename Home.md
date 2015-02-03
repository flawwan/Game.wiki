# Välkommen

## mysql Tabeller
Klistra in detta i phpmyadmin ****SQL****
```sql
CREATE TABLE IF NOT EXISTS `players` (
`id` int(11) NOT NULL,
  `player` char(128) NOT NULL,
  `last_action` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1 AUTO_INCREMENT=1 ;

ALTER TABLE `players`
 ADD PRIMARY KEY (`id`);

ALTER TABLE `players`
MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

CREATE TABLE IF NOT EXISTS `matches` (
  `match_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

ALTER TABLE `matches` CHANGE `match_id` `match_id` INT(11) NOT NULL AUTO_INCREMENT;
```

## Serveranslutning
Skapa en fil som heter `server.php` som kommer att hantera anslutningen mellan servern och din spelserver.
```php
<?php 
DEFINE('GAME_KEY', 'My Super Secret Key');
//Databasanslutning $db = ....
//Kontrollera om det är servern som skickat förfrågan.
if (isset($_POST['token']) && $_POST['token'] === GAME_KEY){
    //Nu vet vi att servern har skickat förfrågan samt att vi nu måste lägga till spelarna i vår databas.
    //Börjar med att skapa en match
    
    //Lägg sedan till alla spelar i players vektorn med den matchens id som returnerades ovan.
    $players = isset($_POST['players']) && is_array($_POST['players']) ? $_POST['players']: null;
    foreach($players as $player){

    }
}
```


