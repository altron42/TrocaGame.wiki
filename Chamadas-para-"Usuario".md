## Verifica login

curl -v -H "Content-Type: application/json" -X POST -d '{"login":"email","senha":"senha"}' http://api.trocagame.tk/usuario/verifica_login