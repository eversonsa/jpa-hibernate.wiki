Pensando nas formas de organização das queries, com o JPA trabalhamos mais orientados a objetos, pelas buscas baseadas em nosso modelo. Assim, faz sentido colocarmos as consultas junto às entidades (Entity).

O JPA traz um recurso que nos fornece uma maneira diferente de organizar as consultas, denominado Named Query, o qual permite justamente declararmos uma query identificando-a com um nome e, depois, referenciá-la quando formos utilizá-la.

Na classe Movimentacao usaremos a anotação @NamedQuery, passando a mesma query utilizada no método getMediasPorDiaETipo de MovimentacaoDao:

@NamedQuery(query="select distinct avg(m.valor) from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " group by m.data", name="MediasPorDiaETipo")

@Entity
public class Movimentacao {

    // ...

}
Em TesteFuncoesJPQL, não utilizaremos mais a linha MovimentacaoDao dao = new MovimentacaoDao(em);, e precisaremos criar um NamedQuery a partir do EntityManager. Para isto, deixaremos o código da seguinte maneira:

Conta conta = new Conta();
conta.setId(2);

TypedQuery<Double> typedQuery = em.createNamedQuery("MediasPorDiaETipo", Double.class);

typedQuery.setParameter("pConta", conta);
typedQuery.setParameter("pTipo", TipoMovimentacao.SAIDA);

List<Double> medias = typedQuery.getResultList();
Vamos rodar o código e ver se tudo funciona como queremos. As médias de 100.0 e 300.0 continuam sendo retornadas. O interessante nisso tudo é que o select é processado pelo Hibernate assim que ele é iniciado. Caso façamos alguma alteração no modelo sem replicá-la na query, seremos avisados de antemão. Vamos fazer este teste, alterando valor para valor2 no código abaixo, em Movimentacao:

private BigDecimal valor2;
É lançada uma exceção de tipo HibernateException indicando que há um problema em MediasPorDiaETipo, por conta da alteração que acabamos de fazer.

Então, neste vídeo pudemos ver como organizar nossas queries, através de duas opções: o DAO, que isola as queries em um objeto específico com esse propósito, e colocando-se as queries junto ao modelo com o NamedQuery.

Vimos também algumas funções bem legais, como o avg(), que usamos para a obtenção da média entre dois valores, e o group by, com que separamos valores em grupos.

Não se esqueçam de praticar estes conteúdos nos exercícios. Até o próximo vídeo!