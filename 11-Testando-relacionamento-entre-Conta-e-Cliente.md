Agora criaremos uma classe chamada TestaContaCliente no pacote br.com.caelum.financas.teste, para testarmos o relacionamento entre as entidades Conta e Cliente. Nessa classe vamos criar um cliente e passar suas informações:

public class TestaContaCliente {

    public static void main(String[] args) {

        Cliente cliente = new Cliente();
        cliente.setNome("Leonardo");
        cliente.setEndereco("Rua Fulano, 123");
        cliente.setProfissao("Professor");

    }
}
Para informarmos a conta deste Cliente, criaremos também uma nova instância de Conta setando o id para 2 no cliente, lembrando que esta conta se encontra no estado Detached por já possuir um id.

public class TestaContaCliente {

    public static void main(String[] args) {

        Cliente cliente = new Cliente();
        cliente.setNome("Leonardo");
        cliente.setEndereco("Rua Fulano, 123");
        cliente.setProfissao("Professor");

        Conta conta = new Conta();
        conta.setId(2);

        cliente.setConta(conta);

    }
}
Para persistirmos o cliente, utilizaremos EntityManager e chamaremos o método persist. Em seguida, rodaremos o teste.

public class TestaContaCliente {

    public static void main(String[] args) {

        Cliente cliente = new Cliente();
        cliente.setNome("Leonardo");
        cliente.setEndereco("Rua Fulano, 123");
        cliente.setProfissao("Professor");

        Conta conta = new Conta();
        conta.setId(2);

        cliente.setConta(conta);

        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        em.persist(cliente);

        em.getTransaction().commit();        


    }
}
Parece que houve insert normalmente, vamos confirmar se o cliente foi inserido no banco pelo comando select * from Cliente;. Obteremos:

+-----+-----------------+----------+-----------+----------+
|  id | endereco        | nome     | profissao | conta_id |
+-----+-----------------+----------+-----------+----------+
|   1 | Rua Fulano, 123 | Leonardo | Professor |        2 |
+-----+-----------------+----------+-----------+----------+
1 row in set (0,00 sec)
Ótimo, nosso cliente realmente está no banco! Mas será que o teste está correto? Só para lembrarmos, o relacionamento entre Conta e Cliente é @OneToOne. Isso significa que apenas um cliente pode ser dono de uma conta específica.

Vamos verificar se isso é garantido criando uma nova instância de cliente em nosso teste, associando-o à mesma conta do primeiro cliente:

public class TestaContaCliente {

    public static void main(String[] args) {

        Cliente cliente = new Cliente();
        cliente.setNome("Leonardo");
        cliente.setEndereco("Rua Fulano, 123");
        cliente.setProfissao("Professor");

        Cliente cliente2 = new Cliente();
        cliente2.setNome("Douglas");
        cliente2.setEndereco("Rua Fulano, 234");
        cliente2.setProfissao("Professor");

        Conta conta = new Conta();
        conta.setId(2);

        cliente.setConta(conta);
        cliente2.setConta(conta);

        EntityManager em = new JPAUtil().getTransaction();
        em.getTransaction().begin();

        em.persist(cliente);
        em.persist(cliente2);

        em.getTransaction().commit();        


    }
}
Feito o teste, veremos que os dois clientes foram inseridos com sucesso - no entanto, contando com o cliente que tínhamos anteriormente, temos três associados a uma mesma conta:

+-----+-----------------+----------+-----------+----------+
|  id | endereco        | nome     | profissao | conta_id |
+-----+-----------------+----------+-----------+----------+
|   1 | Rua Fulano, 123 | Leonardo | Professor |        2 |
|   2 | Rua Fulano, 123 | Leonardo | Professor |        2 |
|   3 | Rua Fulano, 234 | Douglas  | Professor |        2 |
+-----+-----------------+----------+-----------+----------+
3 rows in set (0,00 sec)
Com certeza não é o que queremos, já que o relacionamento é "one to one". A anotação @OneToOne por padrão não nos garante essa restrição, portanto é necessário adicionarmos a anotação @JoinColumn(unique=true):

@Entity
public class Cliente {

    // ...

    @JoinColumn(unique=true)
    @OneToOne
    private Conta conta;

    // ...
}
Rodando o teste novamente, perceberemos que ainda não resolvemos o problema. Isso acontece porque a anotação @JoinColumn irá adicionar a constraint no momento da criação do schema, quando se criam as tabelas. Quer dizer que precisaremos criar novamente as tabelas para vê-las funcionando.

Removeremos o banco financas, recriando-o em seguida:

drop database financas;
create database financas;
É preciso popular todas as contas novamente, e isto é possível ao executarmos a classe PopulaConta.

Rodando o teste novamente, veremos que, à inserção da segunda conta, receberemos uma exceção dizendo que a chave 2 foi duplicada. Como isto está em uma transação,nada foi inserido, dado o erro.

A partir do comando select * from Cliente; no terminal, comprovamos que não há nada na tabela Cliente.

Vamos então inserir um cliente simplesmente comentando o código em.persist(cliente2); e conferindo isto no terminal depois. O cliente aparece com conta de id 2. Rodamos a classe novamente, e já estamos inserindo o cliente, não precisaremos "descomentar" esta linha. Persistimos a classe mais uma vez, e um erro foi lançado, indicando que já existe um cliente, com conta de id 2.

Neste vídeo vimos os relacionamentos existentes entre as entidades do nosso banco de dados, cujos problemas são resolvidos pelo JPA de forma bastante simples, adicionando-se uma anotação de cardinalidade na entidade para a criação de uma chave estrangeira, ou tabela de relacionamento, por exemplo.

Os relacionamentos vistos aqui foram entre movimentação e conta, já que uma pertence a outra, sendo que uma conta pode possuir várias movimentações também (@ManyToOne). @ManyToMany, por sua vez, indica que uma movimentação pode ter várias categorias, que podem fazer parte de outras movimentações. Estas categorias não se restringem a apenas uma movimentação.

Para modelarmos isto, o JPA criou a tabela de relacionamentos, que em nosso caso é denominada Movimentacao_Categoria, algo que segue o padrão de relacionamento_relacionado.

Também vimos o relacionamento entre conta e cliente; o cliente é dono de uma conta e, por padrão, a anotação @OneToOne não vai limitar o uso de mais de uma conta para um cliente, se utilizarmos a anotação @JoinColumn passando (unique=true). No entanto, isto só funciona quando se cria o schema.

Inclusive, a constraint é adicionada à nossa tabela, o que poderemos conferir por meio de desc Cliente; no terminal. Veremos que a chave (Key) aparece como UNI, de Unique.