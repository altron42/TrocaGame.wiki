## Verifica login

curl -v -H "Content-Type: application/json" -X POST -d '{"login":"email","senha":"senha"}' http://api.trocagame.tk/usuario/verifica_login

## Cadastrar usuario

curl -v -H "Content-Type: application/json" -X POST -d '{"nome":"João Ninguem","login":"john","senha":"123456","descricao":"Sou um joao ninguem","data_inscricao":"DD-MM-AAAA", "telefone":"92990123456"}' http://api.trocagame.tk/usuario/cadastra_usuario