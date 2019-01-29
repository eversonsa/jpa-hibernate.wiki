Por padrão, todo banco de dados relacional aceita a Structured Query Language (SQL) para realizar consultas e manipulações em modelos relacionais, montando-se uma query e disparando-a contra o banco de dados para a obtenção de algum resultado - uma inserção, um relatório, ou algo do tipo.

Ao usarmos Java, utilizamos uma API chamada JDBC, o qual permite que, através de um driver, nos comuniquemos com o banco de dados. Nas queries que tínhamos no projeto contas-jdbc, havia aquelas de inserção, update, relatórios, select, entre outras. Todas estas queries têm algo em comum, e você, desenvolvedor, precisa conhecer detalhes de como montar a estrutura de suas tabelas, os nomes das colunas, seus relacionamentos, pois serão necessários à montagem da query.

Quando adotamos o JPA, queremos nos distanciar ao máximo do modelo relacional, focar exclusivamente no modelo orientado a objetos, seus estados e interações. Portanto, é interessante pararmos de utilizar o SQL para estas consultas ou alterações, optando por uma linguagem específica do JPA bem parecida, o JPQL (Java Persistence Query Language), que é o que utilizaremos para manipularmos nossos dados de forma orientada a objetos.

Vamos fazer um pequeno teste para colocar isso em prática? Criaremos uma classe denominada TesteJPQL, e também os métodos main e EntityManager. Precisaremos de uma query para trazer as movimentações, que chamaremos de m, da entidade Movimentacao, em que um id da conta é igual a 2.

public static void main(String[] args) {
    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    String query = "select m from Movimentacao m where conta_id = 2";

    em.getTransaction().commit();
    em.close();
}
Como não estamos trabalhando com SQL aqui, e sim com JPQL, conta_id se refere a uma das colunas da tabela. Porém, neste caso, não trabalharemos mais com colunas e tabelas, e sim com atributos e classes. Queremos acessar o id da conta, em Movimentacao. Queremos que quando o id for 2, a Movimentacao seja retornada.

Substituiremos a linha String query = "select m from Movimentacao m where conta_id = 2" por String query = "select m from Movimentacao m where m.conta.id = 2";. Assim, selecionaremos as movimentações (colocamos m como alias para facilitar) cuja conta possui id 2.

Encapsularemos esta String com um objeto chamado Query. Lembrando que não poderemos ter dois objetos com este nome, o código ficará assim:

public static void main(String[] args) {
    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    String jpql = "select m from Movimentacao m where m.conta.id = 2";
    Query query = em.createQuery(jpql);

    List<Movimentacao> resultados = query.getResultList(); 

    em.getTransaction().commit();
    em.close();
}
Precisaremos percorrer esta lista que acabamos de criar:

public static void main(String[] args) {
    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    String jpql = "select m from Movimentacao m where m.conta.id = 2";
    Query query = em.createQuery(jpql);

    List<Movimentacao> resultados = query.getResultList();

    for (Movimentacao movimentacao : resultados) {
        System.out.println("Descricao: " + movimentacao.getDescricao());
        System.out.println("Conta.id: " + movimentacao.getConta().getId());
    } 

    em.getTransaction().commit();
    em.close();
}
Rodaremos a aplicação e verificamos que ela funciona como esperado; no entanto, ainda há resquícios de modelo relacional. Reparem que ainda precisamos comparar os ids, e seria legal se conseguíssemos comparar os objetos, a conta em si, em vez dos valores das colunas da nossa tabela. Para tal, poderemos deixar uma das linhas assim:

String jpql = "select m from Movimentacao m where m.conta = conta";
Vamos criar uma conta com id 2 para fazermos a comparação na query e trazer os mesmos resultados.

public static void main(String[] args) {
    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    Conta conta = new Conta();
    conta.setId(2);

    String jpql = "select m from Movimentacao m where m.conta.id = 2";
    Query query = em.createQuery(jpql);

    List<Movimentacao> resultados = query.getResultList();

    for (Movimentacao movimentacao : resultados) {
        System.out.println("Descricao: " + movimentacao.getDescricao());
        System.out.println("Conta.id: " + movimentacao.getConta().getId());
    } 

    em.getTransaction().commit();
    em.close();
}
Mas como passamos a conta nova ao JPQL? É para isto que utilizamos os parâmetros nomeados (Named Parameter):

String jpql = "select m from Movimentacao m where m.conta = :pConta";
Nossa conta será igual ao valor deste parâmetro. Agora precisaremos setar o valor do parâmetro propriamente dito:

String jpql = "select m from Movimentacao m where m.conta = :pConta";

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
Vamos testar? Teoricamente, as movimentações devem ser as mesmas, e é o que ocorre. E se quisermos ordenar as movimentações por valor, em ordem decrescente? Adicionaremos mais código ao query:

String jpql = "select m from Movimentacao m where m.conta = :pConta" + " order by m.valor desc";

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
Rodando esta query para verificar seu funcionamento. No caso de querermos adicionar as movimentações de saída, acrescentamos o filtro necessário:

String jpql = "select m from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " order by m.valor desc";

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);
Feito isto, vamos rodá-la mais uma vez. As viagens ao RJ e à SP aparecem conforme esperado. E se trocarmos SAIDA por ENTRADA? Nada deverá ser mostrado, já que não há nenhuma movimentação de entrada no nosso banco, certo? Sim! A consulta foi realizada e nenhum resultado foi mostrado.

Para testarmos o código, criaremos uma movimentação do tipo ENTRADA. E no terminal, digitaremos:

insert into Movimentacao(descricao, tipo, conta_id) values("outra viagem", ENTRADA, 2);
Vamos consultar a conta para ver se esta movimentação foi incluída, por meio do comando select * from Movimentacao:

+----+---------------------+--------------+---------+--------+-----------+
| id | data                | descricao    | tipo    | valor  | conta_id  |
+----+---------------------+--------------+---------+--------+-----------+
|  1 | 2017-01-18 20:34:01 | Viagem à SP  | SAIDA   | 100.00 |        2  |
|  2 | 2017-01-18 20:34:01 | Viagem ao RJ | SAIDA   | 300.00 |        2  |
|  6 | NULL                | Viagem à SP  | ENTRADA | NULL   |        2  |
+----+---------------------+--------------+---------+--------+-----------+
3 rows in set (0,00 sec)
Rodando a aplicação novamente, veremos se isto foi inserido corretamente... Está tudo ok! Sendo assim, neste vídeo vimos que, ao utilizarmos JPA, a ideia é afastarmos o máximo possível o uso do modelo relacional em nosso código, nos preocupando com o mundo orientado a objetos.

Quando falamos em fazer um select from Movimentacao, nos referimos à entidade Movimentacao, e não mais à tabela de mesmo nome. É possível até renomearmos, já que estamos nos referindo à classe Movimentacao, de forma a acessarmos os atributos, as propriedades que existem nesta classe.

Isso é mais vantajoso por trazer uma query mais fácil de ser escrita e, mais uma vez, por estar mais próxima ao modelo orientado a objetos. Além disto, há a questão de portabilidade: não precisaremos trocar a implementação do JPA (de Hibernate para EclipseLink, por exemplo). A forma de escrita de JPQL não muda, pois isto faz parte de sua especificação, que é de padronizar.