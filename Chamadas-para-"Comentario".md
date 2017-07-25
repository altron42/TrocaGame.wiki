#### Adiciona um Comentário
`curl -v -H "Content-Type: application/json" -X POST -d '{"id_dono":"76","id_jogo":"180","id_console":"3","data":"24-07-2017","mensagem":"Muito legal esse jogo"}' http://api.trocagame.tk/comentario/adiciona_comentario`


Mantis
=========

Este repositório contém informações referentes ao Sistema de Monitoramento de Issues, [Mantis][mantis-link].
Este sistema é utilizado pelos times de desenvolvimento e teste do Méliuz. O sistema facilita o acompanhamento de problemas e soluções de issues encontradas nos sistemas desenvolvidos.


## Instalação
O processo de instalação do mantis está descrito neste repositório do ansible, o qual deve ser executado, conforme instruções da [home][home-ansible] deste repositório, alterando `<node.yml>` por `mantis.yml`, ficando portanto: `./run.playbook mantis.yml`.

## Requisitos
Antes de fazer uma nova instalação, é necessário atentar para alguns requisitos da instalação, ou seja, o processo de instalação do mantis, via script ansible, deve ser executado somente após os requisitos a seguir estarem todos disponíveis.


### "Hardware"

1.  Banco de dados (PostgreSQL)
O banco de dados é requisito básico para o sistema Mantis. Utilizamos o banco PostgreSQL, sob orientações do DBA. Para este requisito, foi utilizado um banco de dados de serviços internos (um [RDS da AMAZON][rds-amazon]), comum entre aplicações utilizadas somente internamente. Dentro deste banco foi criado um `database` e dado total acesso ao mantis, o qual fará a instalação de suas tabelas. 

<br> No momento da realização desta tarefa, é necessário se atentar aos dados de acesso ao `database`, que serão necessários posteriormente.

1.   Máquina de instalação.

É necessário uma máquina, que será o servidor da aplicação. Utilizamos uma [instância EC2 na Amazon][ec2-amazon] para esta tarefa.

### Parâmetros de Configuração

### Domínio

É necessário também um domínio, o qual deve ser passado na instalação do mantis. Este domínio será usado na instalação, e durante a utilização, o qual será acessado para utilizar dos benefícios do mantis.

1. Um passo importante é preencher o arquivo de variáveis do mantis. É necessário olhar com atenção cada variável, e preenche-la corretaente. Após essa verificação, pode executar o script de instalação [#Instalação][Instalação]. 


[mantis-link]: https://www.mantisbt.org/
[home-ansible]: https://github.com/meliuz/ansible
[rds-amazon]: https://aws.amazon.com/pt/rds/
[ec2-amazon]: https://aws.amazon.com/pt/ec2/

