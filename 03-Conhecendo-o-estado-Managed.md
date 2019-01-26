

Já sabemos como persistir uma conta, agora aprenderemos a buscar estas contas no banco de dados utilizando o JPA. Faremos um teste para isto, criando a classe TesteBuscaConta, no mesmo pacote de testes usado anteriormente.

Como se trata de uma classe executável, precisaremos de um método main. Para sua criação, poderíamos usar o Persistence, no entanto já isolamos esta fábrica em uma classe denominada JPAUtil, conforme visto no vídeo anterior.

public static void main(String[] args) {

    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    Conta conta = em.find(Conta.class, 1);


    em.getTransaction().commit();
}

Queremos buscar a conta de id 1, que é o parâmetro da chave primária, o id do registro do banco que queremos buscar, e é importante que ele seja do mesmo tipo colocado na própria classe da entidade (Conta).

Consultando o banco, verificaremos qual o titular desta conta específica: Leonardo. Imprimiremos este nome para ver se o funcionamento está correto:

public static void main(String[] args) {

    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    Conta conta = em.find(Conta.class, 1);

    System.out.println(conta.getTitular());

    em.getTransaction().commit();
}

Executando-a, teremos:

Hibernate: 
    select
        conta0_.id as id1_0_0_,
        conta0_.agencia as agencia2_0_0_,
        conta0_.banco as banco3_0_0_,
        conta0_.numero as numero4_0_0_,
        conta0_.titular as titular5_0_0_ 
    from
        Conta conta0_
    where
        conta0_.id=?
Leonardo

De novo, não há nenhuma linha de SQL neste teste, o select foi feito pelo Hibernate. Seguiremos alterando o nome do título, pois agora queremos que a conta seja do João:

public static void main(String[] args) {

    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    Conta conta = em.find(Conta.class, 1);

    conta.setTitular("João");

    System.out.println(conta.getTitular());

    em.getTransaction().commit();
}

Executando-se a classe, além de buscar e imprimir, o Hibernate realizou um update, que verificamos se está correto no terminal, digitando select * from Conta;. Como será que isto ocorre? A JPA conseguiu sincronizar os dados da Conta com os do registro do banco de dados.

Isto acontece porque o método find() nos devolve uma instância de Conta considerado como estado Managed (gerenciado), estado da entidade da JPA cujos dados são automaticamente sincronizados com o banco de dados.

Caso quiséssemos alterar a agência, por exemplo, por meio de conta.setAgencia("456");, repare que apenas um update será feito, pois será verificado que o nome continua sendo "João", alterando-se apenas a agência.

Se repetirmos a mesma execução, o Hibernate realiza apenas a busca, sem nenhum update, pois nenhuma alteração foi feita, ou seja, a conta em memória é igual à conta no banco de dados.

Com o JPA, o objetivo é sempre trazer os objetos para o estado Managed, já que assim eles serão gerenciados e automaticamente sincronizados com o banco.
