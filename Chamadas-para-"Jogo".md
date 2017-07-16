## Cadastrar Jogo no sistema

`curl -v -H "Content-Type: application/json" -X POST -d '{"nome":"Call of Duty Black Ops II","console":"3","descricao":"Call of Duty Black Ops II é um videojogo de tiro em primeira pessoa, desenvolvido pela Treyarch e publicado pela Activision (Square Enix no Japão). Black Ops II foi um dos videojogos mais esperados de 2012, e editado a 13 de novembro de 2011 para Microsoft Windows, PlayStation 3, Xbox 360. Para Wii U foi lançado a 18 de Novembro na América do Norte, 30 de Novembro de 2012 na Europa e 20 de Dezembro de 2012 no Japão. É o nono jogo da série Call of Duty e a sequencia de Call of Duty: Black Ops (2010). Um jogo correspondente, Call of Duty: Black Ops: Declassified, foi lançado simultaneamente e em exclusivo para a PlayStation Vita.","ano_lancamento":"2012","distribuidor":"Activision","produtor":"Treyarch","genero":"Ação","src_imagem":"http://trocagame.tk/API/Imagens/call_of_duty_black_ops_II-xbone.jpg"}' http://api.trocagame.tk/jogo/cadastra_jogo`

### Busca jogos por console

`curl -v -H "Content-Type: application/json" -X POST -d '{"id":"3" }' http://api.trocagame.tk/jogo/busca_jogos_por_console`