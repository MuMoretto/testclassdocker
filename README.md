Cenário 1
Tarefa: Alterar o banco de dados para o MariaDB
- Altera o "postgres" por "mariadb". E váriaveis: MYSQL_DATABASE ; MYSQL_USER ; MYSQL_PASSWORD ; MYSQL_ROOT_PASSWORD. Trocar o driver de "psycopg2" --> "mysqlclient". "postgresql://" --> "mariadb://".
- A aplicação não conectou.


Cenário 2
Tarefa: Alterar a porta da aplicação de 8000 para 9000
- No "docker-compose.yml" alterar "ports:" para "9000:9000". Depois, via terminal, usar "uvicorn main:app --host 0.0.0.0 --port 9000" para mudar a porta interna.
- A aplicação continua funcionando normalmente, só que desta vez, com a porta 9000.


Cenário 3
Tarefa: Alterar a porta padrão do banco de dados
- Alterar o "ports:" "5433:5432" e depois atualizar a porta na string de conexão.
- Caso a porta não for atualizada inteiramente a aplicação não funciona.


Cenário 4
Tarefa: Delete o volume do container do banco de dados
- Banco iniciado totalmente vazio na aplicação. Ou seja, perdeu todos os dados do banco.
- Se perde todos os dados, ou seja, prejuízo financeiro total.


Cenário 5
Tarefa: Parar apenas o container do banco de dados
- API roda, porém, retorna erro ao acessar o banco. Após subir o banco, a aplicação volta a funcionar. Não existe "retry" a não ser que use alguma biblioteca com retry automático.


Cenário 6
Tarefa: Criar uma nova rede e mover apenas a API para ela. Após isso, testar a comunicação com o banco de dados.
Perguntas
A API conseguiu acessar o banco de dados?
Qual a importância disso no aspecto de segurança?


Cenário 7
Atualmente o banco de dados está na mesma rede interna do Docker e não está exposto publicamente.Imagine que um desenvolvedor decide expor a porta do banco no docker compose para facilitar testes externos.
Perguntas
Quais riscos essa decisão pode gerar em um ambiente real?
Como um invasor poderia descobrir essa porta aberta?
Como você mitigaria esse risco?
Que tipo de ataque pode acontecer?
