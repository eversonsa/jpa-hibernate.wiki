Imaginem que queiramos a média das movimentações, mas não de todas de uma vez, e sim separadamente, por dia, por exemplo. Como faremos isto?

Inicialmente, separaremos as movimentações em grupos: as do primeiro dia ficarão em um canto, e as do segundo, em outro. Poderemos utilizar a função avg() para juntá-las, agregando-as por algum parâmetro, neste caso, valor. Então, usaremos um comando que fará este agrupamento, group by:

String jpql = "select avg(m.valor) from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " group by m.data";
Agrupadas as movimentações, conseguiremos fazer a média de cada um destes grupos. Antes, inserimos mais algumas movimentações no banco:

insert into Movimentacao(data, valor, conta_id, descricao, tipoMovimentacao) values ('2017-01-26 18:01:07', 80.0, 2, "Restaurante", "SAIDA");
insert into Movimentacao(data, valor, conta_id, descricao, tipoMovimentacao) values ('2017-01-26 19:31:12', 100.0, 2, "Cinema", "SAIDA");
insert into Movimentacao(data, valor, conta_id, descricao, tipoMovimentacao) values ('2017-01-27 10:01:54', 40.0, 2, "Café da manhã", "SAIDA");
insert into Movimentacao(data, valor, conta_id, descricao, tipoMovimentacao) values ('2017-01-27 15:20:13', 20.0, 2, "Lanche", "SAIDA");
Agora, vamos executar?

Um erro aparecerá indicando que a query não retorna mais um resultado único, e sim dois - o que faz todo sentido, pois são dois dias de movimentações. Portanto, substituiremos getSingleResult(); por getResultList();, o que nos retorna uma lista. Não é mais necessário fazermos cast para Double:

Query query = em.createQuery(jpql);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);

List media = query.getResultList();

System.out.println("A média é: " + media);
O problema é que ao colocarmos media.get(0); para buscar uma média, será retornado um Object (o que significa que teremos que fazer cast), mais código extra, e não queremos isto. Usaremos o generics do Java 5 e, ao colocarmos este código, será retornado um Double.

Mesmo assim, reparem que continuaremos tendo um aviso, já que não é possível se assegurar de que uma lista de Double seja retornada. Nós sabemos disto por utilizarmos avg(), no entanto o compilador não consegue ter a mesma certeza.

Isto quer dizer que se alguém quiser fazer alguma mudança futuramente, haverá algum problema no momento de execução. O compilador informa que a conversão que estamos tentando fazer não é garantida, mas que irá fazê-la de qualquer forma.

Para assegurar o bom funcionamento, o JPA possui uma versão do objeto Query que permite trabalharmos de forma fortemente tipada: TypedQuery, pelo qual indicamos explicitamente o tipo de query que será retornado. No nosso caso será o Double. Agora, além de jpql, precisaremos passar o tipo com que realmente trabalhamos, Double.class.

Vamos trocar media por medias também, para ficar coerente com o que estamos fazendo, e também imprimir dois System.out.println, um para cada média:

TypedQuery<Double> query = em.createQuery(jpql, Double.class);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);

List<Double> medias = query.getResultList();

System.out.println("A média do dia 26 é: " + medias.get(0));
System.out.println("A média do dia 27 é: " + medias.get(1));
Vamos rodar este código e ver o que acontece. Obteremos o seguinte retorno:

A média do dia 26 é: 100.0
A média do dia 27 é: 100.0
Conferiremos isso no nosso banco de dados, com o comando select * from Movimentacao;, e verificaremos que a média do segundo dia está incorreto, pois deveria ser 300.0, e não 100.0.

Vamos substituir os medias.get() do código acima por um foreach? Desta forma facilitamos o processo, sem precisarmos repetir os syso.

TypedQuery<Double> query = em.createQuery(jpql, Double.class);
query.setParameter("pConta", conta);
query.setParameter("pTipo", TipoMovimentacao.SAIDA);

List<Double> medias = query.getResultList();

for (Double media : medias) {
    System.out.println("A média é: " + media);
}
Feito isto, rodaremos o código novamente, e obteremos o seguinte:

A média é: 100.0
A média é: 100.0
A média é: 300.0
A média é: 300.0
Os resultados são trazidos repetidamente para cada dia. Já vimos isto ocorrer em vídeos anteriores, então sabemos como "enxugar" isso utilizando o distinct:

String jpql = "select distinct avg(m.valor) from Movimentacao m where m.conta = :pConta" + " and m.tipo = :pTipo" + " group by m.data";
Rodaremos o código mais uma vez, e dessa vez teremos os resultados da forma como esperávamos!