Parece que ainda há algo de estranho com nossas queries, pois recebemos as movimentações de um mesmo titular três vezes. Por que será que isso acontece? Vamos descobrir mandando a seguinte query ao banco:

select conta.titular from Conta conta inner join Movimentacao movimentacao on conta.id=movimentacao.conta_id

Reparem que no resultado desta query também recebemos três Paulo Roberto Souza. Isso ocorre porque quando utilizamos inner join estamos, na verdade, fazendo um produto cartesiano. Quer dizer que ele irá trazer uma conta para cada movimentação relacionada a ela. Mas não queremos linhas duplicadas, e sim uma distinção. Para isso, adicionaremos a palavra-chave distinct:

select distinct conta.titular from Conta conta inner join Movimentacao movimentacao on conta.id=movimentacao.conta_id

Dessa forma, ao dispararmos a query contra o banco teremos apenas um resultado. Também colocaremos essa palavra chave no JPQL:

String jpql = "select distinct c from Conta c join fetch c.movimentacoes";

Ao executarmos o teste recebemos apenas uma conta - no entanto, precisamos de um relatório com todas as contas e suas movimentações, e apenas a do Paulo Roberto Souza é retornada. Por que isso acontece nesta query?

Por padrão, quando usamos um join, o Hibernate dispara no banco um inner join, o qual irá trazer apenas as contas com movimentação, ignorando as que não possuem. Para que todas as contas sejam trazidas, inclusive as que não possuem movimentações, utilizamos left join:

String jpql = "select distinct c from Conta c left join fetch c.movimentacoes";

Pronto! Ao dispararmos novamente a query, conseguimos trazer todas as contas do banco, tudo aquilo que estiver na entidade, ao lado esquerdo do join, ou seja, a Conta.

Será que se deixarmos de usar distinct o Hibernate trará os resultados desejados da mesma maneira? Rodamos a aplicação e verificamos que não é o caso, ainda ocorre repetição, portanto seguiremos utilizando-o no código.