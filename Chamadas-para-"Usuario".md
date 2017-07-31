#### Verifica login

`curl -v -H "Content-Type: application/json" -X POST -d '{"login":"email","senha":"senha"}' http://api.trocagame.tk/usuario/verifica_login`

#### Cadastrar usuario

`curl -v -H "Content-Type: application/json" -X POST -d '{"nome":"João Ninguem","login":"john","senha":"123456","descricao":"Sou um joao ninguem","data_inscricao":"DD-MM-AAAA", "telefone":"92990123456","cep":"69098305","cidade":"Manaus"}' http://api.trocagame.tk/usuario/cadastra_usuario`

#### Altera Usuario

`curl -v -H "Content-Type: application/js'{"id":"73","nome":"João Victor","login":"jvllopess@gmail.com","senha":"123bb","descricao":"Sou um joao gatao","data_inscricao":"08-07-2017","telefone":"92 991454758","cep":"69098305","cidade":"Manaus"}' http://api.trocagame.tk/usuario/altera_usuario`

#### Busca usuario por ID

`curl -v -H "Content-Type: application/json" -X POST -d '{"id":"49"}' http://api.trocagame.tk/usuario/busca_usuario_por_id`