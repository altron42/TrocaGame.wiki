## Numeração dos Consoles

`PS4 = 1;`  
####  PS3 = 2;
####  XBOX360 = 3;
####  XBOXONE = 4;
####  WII = 5;
####  SWITCH = 6;

## BUSCA "TODOS" OS CONSOLES CADASTRADOS NO BANCO

 `curl -v -H "Content-Type: application/json" -X POST -d '{}' http://api.trocagame.tk/console/busca_all_console`

## Cadastrar console no sistema

 `curl -v -H "Content-Type: application/json" -X POST -d '{"nome_console":"PlayStation 3","ano_lancamento":"2006","descricao":"O PlayStation 3 (oficialmente abreviado como PS3[7]) é o terceiro console de videogame produzido pela Sony Computer Entertainment e o sucessor do PlayStation 2 como parte da série PlayStation. O PlayStation 3 compete contra o Xbox 360 e o Nintendo Wii como parte da sétima geração de consoles de videogame."}' http://api.trocagame.tk/console/cadastra_console`