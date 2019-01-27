Reforçando que o estado Managed só irá durar enquanto não fecharmos o EntityManager - a partir daí, nenhuma das entidades segue neste estado. Imagine que busquemos uma conta, fechando a entidade em seguida, após o término de uma requisição, por exemplo. Abriremos outro EntityManager (em2) e alteramos o titular da conta. Queremos que esta conta seja sincronizada - mas como transformaremos algo em Managed? Pelo persist()!

EntityManager em2 = new JPAUtil().getEntityManager();
em2.getTransaction().begin();

conta.setTitular("Leonardo");
em2.persist(conta);

em2.getTransaction().commit();
em2.close();
Executando-se o código acima, teremos uma exceção: org.hibernate.PersistentObjectException. O que significa isto? Vamos repassar pelo código. Sabemos que a alteração por si só não é o suficiente neste caso. Teremos que transformar esta conta em Managed para que a sincronização ocorra de forma automática.

Neste momento, qual o estado desta conta? Será que é Transient? Utilizamos o find pelo id``1, portanto sabemos que a conta tem este ID. Ela continua existindo no banco? Sim. Porém, ela não é Transient, pois sua característica é justamente nunca ter sido gerenciada pelo banco.

Significa que quando "matamos" a aplicação, a entidade "morre" junto. Esta entidade, então, é Managed? Não, pois o EntityManager que buscou esta entidade já foi fechado. Qual é o estado em que ela se encontra, então?

Trata-se do estado Detached, em que a conta não é mais gerenciada pelo JPA. Há uma representação sua no banco, no entanto a sincronização automática não está ativada, pois o gerenciamento não ocorre mais. Nosso objetivo, então, é transformar esta conta de Detached para Managed para que a sincronização aconteça.

Fazemos isto com o método merge(), responsável por transformar uma conta que já foi gerenciada pelo JPA em um momento anterior, transformando-a em Managed novamente, permitindo a sincronização com o banco de dados:

EntityManager em2 = new JPAUtil().getEntityManager();
em2.getTransaction().begin();

conta.setTitular("Leonardo");
em2.merge(conta);

em2.getTransaction().commit();
em2.close();
Testando a aplicação, veremos que foi realizado um update, justamente para trocar o titular da conta:

Hibernate: 

    update
        Conta 
    set
        agencia=?,
        banco=?,
        numero=?,
        titular=? 
    where
        id=?