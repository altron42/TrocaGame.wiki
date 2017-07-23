`mysql -h localhost -u USER -pSENHA --default_character_set utf8 NOME_DA_BASE < arquivo.sql`

`mysqldump -h HOST -u USER -p NOME_DA_BASE > arquivo.sql`

### Query para retornoar todos os comentarios
```mysql
SELECT c.id,p.nome,p.imagem,c.id_jogo,c.id_console,c.data,c.mensagem
    FROM Comentario c
    JOIN Jogo j 
        ON c.id_jogo = j.id
    JOIN Pessoa p
        ON c.id_dono = p.id
    JOIN Console con
        ON c.id_console = con.id;
```