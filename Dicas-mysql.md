`mysql -h localhost -u USER -pSENHA --default_character_set utf8 NOME_DA_BASE < arquivo.sql`

`mysqldump -h HOST -u USER -p NOME_DA_BASE > arquivo.sql`

### Query para retornoar todos os comentarios

```mysql
SELECT c.id,p.nome AS nome_usuario,p.imagem AS foto_uri,c.id_jogo,c.id_console,c.data,c.mensagem
    FROM Comentario c
    JOIN Jogo j 
        ON c.id_jogo = j.id
    JOIN Pessoa p
        ON c.id_dono = p.id
    JOIN Console con
        ON c.id_console = con.id;
```

Vai retornoar alguma coisa mais ou menos assim

```
+----+-----------------+----------+---------+------------+------------+-----------------------+
| id | nome_usuario    | foto_uri | id_jogo | id_console | data       | mensagem              |
+----+-----------------+----------+---------+------------+------------+-----------------------+
|  1 | victor          |          |     180 |          3 | 22-07-2017 | Muito legal esse jogo |
|  4 | Micael Pimentel |          |     180 |          3 | 22-07-2017 | Ja zerei duas vezes   |
+----+-----------------+----------+---------+------------+------------+-----------------------+
2 rows in set (0.00 sec)
```

### Query para retornar todas ofertas

```mysql
SELECT
    o.id,
    p.id AS id_dono,
    p.nome AS nome_usuario,
    p.imagem AS foto_uri,
    o.id_jogo,
    o.estado_jogo,
    o.ano_compra,
    o.data_cadastro_sistema 
    FROM Oferta o
    JOIN Pessoa p
        ON o.id_dono = p.id;
```

Retorna

```
+----+---------+--------------+----------+---------+------------------------+------------+-----------------------+
| id | id_dono | nome_usuario | foto_uri | id_jogo | estado_jogo            | ano_compra | data_cadastro_sistema |
+----+---------+--------------+----------+---------+------------------------+------------+-----------------------+
|  8 |      76 | victor       |          |     180 | jogo t interao         |       2015 | 2017                  |
|  9 |      76 | victor       |          |     180 | jogo tá interaço     |       2015 | 23-07-2017            |
| 10 |      76 | victor       |          |     180 | TA SHOVSKY             |       2018 | 23-07-2017            |
| 11 |      76 | victor       |          |      26 | ta top demaissssssssss |       2014 | 23-07-2017            |
| 12 |      76 | victor       |          |      29 | ta bom bacarai         |       2016 | 23-07-2017            |
| 13 |      76 | victor       |          |      29 | ta bom bacarai         |       2016 | 23-07-2017            |
| 14 |      76 | victor       |          |     149 | ta baum                |       2012 | 23-07-2017            |
| 15 |      76 | victor       |          |     149 | ta baum                |       2012 | 23-07-2017            |
| 16 |      76 | victor       |          |      14 | interaum               |       2018 | 23-07-2017            |
| 17 |      76 | victor       |          |      14 | interaum               |       2018 | 23-07-2017            |
| 18 |      76 | victor       |          |     150 | esse colection         |       2018 | 23-07-2017            |
+----+---------+--------------+----------+---------+------------------------+------------+-----------------------+
```