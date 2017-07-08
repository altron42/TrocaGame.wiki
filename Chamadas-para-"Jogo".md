## Cadastrar Jogo no sistema

    curl -v -H "Content-Type: application/json" -X POST -d \
    '{ \
        "nome":"FIFA 14", \
        "console":"1", \
        "descricao":"FIFA 15 é um jogo eletrôo de Futebol desenvolvido pela EA Sports. É um jogo que foi lançado nas plataformas: Microsoft Windows, Nintendo 3DS, Playstation 3, Playstation 4, Playstation Vita, Xbox 360, Xbox One, Wii, iOS e Android.", \
        "ano_lancamento":"2014", \
        "distribuidor":"EA Sports", \
        "produtor":"EA Sports" \
    }' http://api.trocagame.tk/jogo/cadastra_jogo`