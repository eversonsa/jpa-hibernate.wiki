Já sabemos como fazer consultas ao banco de dados utilizando JPQL. Neste vídeo aprenderemos algumas melhorias e complexidades das queries. Para isto, precisaremos popular novamente a tabela Movimentacoes, então copiaremos a classe TesteMovimentacoesComCategoria, incluindo-a no pacote br.com.caelum.financas.util.

Abrindo-a, vamos alterar o nome da classe para PopulaMovimentacoesComCategoria. Em vez de criarmos duas movimentações com a data de hoje, que é o que está sendo feito aqui, a segunda movimentação terá a data de amanhã:

Calendar amanha = Calendar.getInstance();
amanha.add(Calendar.DAY_OF_MONTH, 1);

movimentacao2.setData(amanha); //amanha
Vamos executar para testar, não esquecendo de conferir se está tudo correto no banco também, com select * from Movimentacao;. Confirmando o bom funcionamento, copiaremos a classe TesteJPQL, e criaremos TesteFuncoesJPQL.

Na classe criada anteriormente, usamos o JPQL para buscar todas as movimentações cuja :pConta seja igual a Conta(), nos afastando do mundo relacional. Neste caso, será procurada a conta com id 2. Além disso, será buscada a movimentação de tipo SAIDA, ordenada de forma decrescente pelo valor.

String jpql = "select m from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " order by m.valor desc";

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);
Vamos supor que queiramos a soma dos valores dos preços da movimentação. Conseguiremos isto a partir do método sum():

String jpql = "select sum(m.valor) from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " order by m.valor desc";
Assim, deixamos de trazer as movimentações desta conta e tipo, e sim a soma delas. Nesse caso, não precisaremos mais receber uma lista (getResultList()), pois haverá apenas um resultado. Portanto, substituiremos as linhas de código referentes a List<Movimentacao> por getSingleResult();.

Isto nos retornará um object, já que o JPA não saberá que se trata da representação de uma soma. Na classe Movimentacao, o valor está em BigDecimal, portanto a soma será deste tipo também. Precisaremos fazer um cast para BigDecimal:

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);

BigDecimal soma = (BigDecimal) query.getSingleResult();

System.out.println("A soma é: " + soma);

em.getTransaction().commit();
em.close();
Rodaremos a aplicação e veremos que obteremos a soma, como desejávamos. E se quisermos a média dos valores das movimentações? Algo que some todos os valores e divida este total pela quantidade de movimentações - no nosso caso, 2.

Para isto, existe a função avg(), que nos retornará a média dos valores das nossas movimentações. O nosso código ficará assim:

BigDecimal media = (BigDecimal) query.getSingleResult();

System.out.println("A média é: " + media);

em.getTransaction().commit();
em.close();
Vamos executar? É retornada uma exceção ClassCastException, um Double, que estamos tratando como se fosse um BigDecimal. A função avg() que utilizamos acima trabalha com Double, não com BigDecimal. Corrigindo o código, então, teremos:

Double media = (Double) query.getSingleResult();

System.out.println("A média é: " + media);

em.getTransaction().commit();
em.close();
Desta vez, ao rodarmos novamente, teremos a média correta. No banco de dados há uma movimentação com valor de 100.00 e outra de 300.00. A média recebida na aplicação é de 200.00.