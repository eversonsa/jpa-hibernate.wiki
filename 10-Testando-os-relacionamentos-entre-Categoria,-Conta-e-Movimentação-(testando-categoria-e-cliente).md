Vamos criar uma classe chamada TesteMovimentacoesComCategoria no pacote br.com.caelum.financas.teste para testarmos os relacionamentos. Criaremos duas categorias também, passando seus nomes através do construtor.

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria();
        categoria1.setNome("viagem");

        Categoria categoria2 = new Categoria();
        categoria2.setNome("negócios");


    }
}
O problema é que a classe Categoria não possui nenhum construtor que receba um nome, o que significa que precisaremos criá-lo. Para isso, abriremos a classe Categoria pressionando "Ctrl + 3" e digitando GCUF (Generate Constructor using Fields). Na janela que se abriu, selecionaremos o campo nome e clicaremos em "OK".

@Entity
public Categoria {

    // ...

    public Categoria(String nome) {
        super();
        this.nome = nome;
    }

    // ...

}
Além disso, ainda precisamos ter na nossa classe Categoria um construtor padrão a ser utilizado pelo Hibernate. Mas vamos anotá-lo com @Deprecated para indicar que esse construtor não deveria ser usado no nosso projeto.

@Entity
public class Categoria {

    // ...

    @Deprecated
    public Categoria() { 
    }

    public Categoria(String nome) {
        super();
        this.nome = nome;
    }

    // ...

}
Em TesteMovimentacoesComCategoria, vamos criar as movimentações:

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negocios");

        Movimentacao movimentacao1 = new Movimentacao();
        movimentacao1.setData(Calendar.getInstance()); //hoje
        movimentacao1.setDescricao("Viagem à SP");
        movimentacao1.setTipo(TipoMovimentacao.SAIDA);
        movimentacao1.setValor(new BigDecimal("100.0"));

    }
}
Passaremos as categorias para a classe Movimentacao, que ainda não possui o método setCategoria - vamos criá-lo:

public class Movimentacao { 

    // ...

    public void setCategorias(List<Categoria> categoria) { 
        this.categoria = categoria;
    }

    // ...
}
Feito isto, passaremos uma lista de Categoria para a movimentação. Para criarmos esta lista usaremos a classe java.util.Arrays:

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negócios");

        Movimentacao movimentacao1 = new Movimentacao();
        movimentacao1.setData(Calendar.getInstance());
        movimentacao1.setDescricao("Viagem à SP");
        movimentacao1.setTipo(TipoMovimentacao.SAIDA);
        movimentacao1.setValor(new BigDecimal("100.0"));
        movimentacao1.setCategorias(Arrays.asList(categoria1, categoria2));

    }
}
Vamos criar uma movimentacao2:

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negócios");

        Movimentacao movimentacao1 = new Movimentacao();
        movimentacao1.setData(Calendar.getInstance()); // hoje
        movimentacao1.setDescricao("Viagem à SP");
        movimentacao1.setTipo(TipoMovimentacao.SAIDA);
        movimentacao1.setValor(new BigDecimal("100.0"));
        movimentacao1.setCategorias(Arrays.asList(categoria1, categoria2));

        Movimentacao movimentacao2 = new Movimentacao();
        movimentacao2.setData(Calendar.getInstance()); // hoje
        movimentacao2.setDescricao("Viagem ao RJ");
        movimentacao2.setTipo(TipoMovimentacao.SAIDA);
        movimentacao2.setValor(new BigDecimal("300.0"));
        movimentacao2.setCategorias(Arrays.asList(categoria1, categoria2));

    }
}
Antes de inserir as categorias e as contas, é preciso uma conta para associá-las com as movimentações. Vamos criar uma conta e setar o id para 2:

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negócios");

        Conta conta = new Conta();
        conta.setId(2); 

        Movimentacao movimentacao1 = new Movimentacao();
        movimentacao1.setData(Calendar.getInstance()); // hoje
        movimentacao1.setDescricao("Viagem à SP");
        movimentacao1.setTipo(TipoMovimentacao.SAIDA);
        movimentacao1.setValor(new BigDecimal("100.0"));
        movimentacao1.setCategorias(Arrays.asList(categoria1, categoria2));

        movimentacao1.setConta(conta);

        Movimentacao movimentacao2 = new Movimentacao();
        movimentacao2.setData(Calendar.getInstance()); // hoje
        movimentacao2.setDescricao("Viagem ao RJ");
        movimentacao2.setTipo(TipoMovimentacao.SAIDA);
        movimentacao2.setValor(new BigDecimal("300.0"));
        movimentacao2.setCategorias(Arrays.asList(categoria1, categoria2));

        movimentacao2.setConta(conta);

    }
}
Pronto! Agora poderemos trabalhar com JPA efetivamente e, para isso, vamos criar o EntityManager. Feito isso, já podemos passar as movimentações para Managed chamando o método persist:

// TesteMovimentacoesComCategoria.java

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negócios");

        Conta conta = new Conta();
        conta.setId(2); 

        Movimentacao movimentacao1 = new Movimentacao();
        movimentacao1.setData(Calendar.getInstance()); // hoje
        movimentacao1.setDescricao("Viagem à SP");
        movimentacao1.setTipo(TipoMovimentacao.SAIDA);
        movimentacao1.setValor(new BigDecimal("100.0"));
        movimentacao1.setCategorias(Arrays.asList(categoria1, categoria2));

        movimentacao1.setConta(conta);

        Movimentacao movimentacao2 = new Movimentacao();
        movimentacao2.setData(Calendar.getInstance()); // hoje
        movimentacao2.setDescricao("Viagem ao RJ");
        movimentacao2.setTipo(TipoMovimentacao.SAIDA);
        movimentacao2.setValor(new BigDecimal("300.0"));
        movimentacao2.setCategorias(Arrays.asList(categoria1, categoria2));

        movimentacao2.setConta(conta);

        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        em.persist(movimentacao1);
        em.persist(movimentacao2);

        em.getTransaction().commit();    
        em.close();    

    }
}
Rodando-se o teste, na view console veremos que foi disparada a seguinte exceção:

Caused by: org.hibernate.TransientObjectException: object references an unsaved transient instance
Isto acontece porque as nossas movimentações referenciam algumas categorias que estão no estado Transient. Precisamos trazê-las para Managed, e faremos isso chamando o método persist antes da persistência das movimentações.

public class TesteMovimentacoesComCategoria {

    public static void main(String[] args) { 

        Categoria categoria1 = new Categoria("Viagem");
        Categoria categoria2 = new Categoria("Negócios");

        Conta conta = new Conta();
        conta.setId(2); 

        // códigos referentes a movimentacao1 e movimentacao2 omitidos

        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        em.persist(categoria1); // Agora a 'categoria1' é Managed
        em.persist(categoria2); // Agora a 'categoria2' é Managed

        em.persist(movimentacao1);
        em.persist(movimentacao2);

        em.getTransaction().commit();    
        em.close();    

    }
}
Ao rodar esse teste percebemos que se faz o insert de Movimentacao_Categoria. Vamos dar uma olhada no nosso MySQL pra confirmar que está tudo certo, com show tables;. Reparamos que as tabelas foram criadas, e verificaremos se os dados da tabela Movimentacao estão corretos com o comando select * from Movimentacao. Nosso próximo passo será verificar se os dados das categorias estão corretos, com select * from Categoria.

Parece que tudo funciona como esperávamos. Mas como será que é implementado o relacionamento entre as movimentações e a categoria? Quando usamos show tables; no banco, vimos que há uma tabela extra chamada Movimentacao_Categoria. Com select * from Movimentacao_Categoria;, teremos:

+-----------------+--------------+
| Movimentacao_id | categoria_id |
+-----------------+--------------+
|               6 |            1 |
|               6 |            2 |
|               7 |            1 |
|               7 |            2 |
+-----------------+--------------+
4 rows in set (0,00 sec)
Repare que é uma tabela que guarda as chaves estrangeiras das duas tabelas. A movimentação que possui o id 6 tem duas categorias, da mesma forma que a movimentação de id 7.

Esta tabela, com a função de relacionar duas entidades, recebe um nome especial do JPA: Tabela de Relacionamento. Ela serve para relacionamentos Many to many, criada para estas associações, já que uma movimentação pode ter diversas categorias, e estas podem pertencer a diversas movimentações.