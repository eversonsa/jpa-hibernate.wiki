Quando solicitamos ao Hibernate para que os relacionamentos sejam gerenciados, utilizamos a anotação @ManyToOne ou @ManyToMany. Foi o que fizemos na classe Movimentacao, em que @ManyToOne indica que muitas movimentações fazem parte de apenas uma conta.

Vamos comprovar isto criando uma classe TesteMovimentacaoConta no package br.com.caelum.financas.teste. No método main abriremos o EntityManager e buscaremos a movimentação com o id 3.

Feito isto, falta mostrarmos o resultado no console. Com a movimentação carregada, vamos imprimir o titular usando o relacionamento movimentacao.getConta().getTitular():

public class TesteMovimentacaoConta {

    public static void main(String[] args) {
        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        Movimentacao movimentacao = em.find(Movimentacao.class, 3);
        Conta conta = movimentacao.getConta();

        System.out.println(conta.getTitular()); 
    }
}
Ao executarmos o código, será impresso o nome do titular. Imagine que agora queremos saber quantas movimentações uma determinada conta possui. Pensando de uma maneira mais orientada a objetos, seria natural pedirmos à conta todas as suas movimentações pelo método getMovimentacoes(), verificando-se depois o tamanho de itens da lista retornada pelo método size().

System.out.println(conta.getMovimentacoes().size());
Esta lista, porém, ainda não existe. Precisaremos criar o getMovimentacoes(), que nos devolverá uma lista de Movimentacao, assim:

public List<Movimentacao> getMovimentacoes() {
    //TODO Auto-generated method stub
    return null;
}
É necessário criarmos também um atributo do tipo List de Movimentacao, o qual chamaremos de movimentacoes. No entanto, o JPA não saberá que simplesmente criamos um atributo, tampouco de que isto deve representar as movimentações daquela conta específica.

É necessário indicar isso através de um relacionamento; se de um lado utilizamos @ManyToOne, do outro usamos a anotação @OneToMany, para indicar que uma conta possui várias movimentações.

@OneToMany
private List<Movimentacao> movimentacoes;
Com isto, temos um relacionamento bidirecional, em que duas partes conhecem o relacionamento. Vamos testar o código abaixo?

public class TesteMovimentacaoConta {

    public static void main(String[] args) {
        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        Movimentacao movimentacao = em.find(Movimentacao.class, 3);
        Conta conta = movimentacao.getConta();

        System.out.println(conta.getTitular()); 
        System.out.println(conta.getMovimentacoes().size());
    }
}
A aplicação lança um NullPointerException!

Analisando-se getMovimentacoes(), veremos que não trocamos return null; para return movimentacoes;. O código correto, então, é este:

public List<Movimentacao> getMovimentacoes() {
    //TODO Auto-generated method stub
    return movimentacoes;
}
Rodaremos mais uma vez e... Vejam que estranho! A nossa lista de movimentações retorna 0. Será que isto faz sentido? Vamos conferir no terminal, digitando select * from Movimentacao;.

Como resultado, teremos três movimentações associadas à conta de id 2. Posteriormente, confirmamos que esta conta corresponde ao titular obtido anteriormente (Paulo Roberto Souza), a partir do comando select titular from Conta where id=2;.

Por quê, então, 0 movimentações, quando na realidade temos três?

Trata-se de uma diferença interessante entre o modelo relacional e o orientado a objetos. No primeiro, basta termos a coluna de chave estrangeira (conta_id) para que as duas entidades se conheçam. No modelo orientado a objetos, isto não ocorre de forma implícita, tanto que precisamos colocar, na classe Conta, a lista de movimentações para que a conta também as conheça.

O que tínhamos anteriormente? Apenas Movimentacao conhecendo sua conta, aquela a que ela pertence. A Conta por si só não conhecia suas movimentações, algo que só acontece após incluirmos List<Movimentacao>.

Então, temos duas anotações de relacionamento (@ManyToOne e @OneToMany), o que faz com que o JPA conheça-as como dois relacionamentos independentes, o que na verdade não é o que queremos.

Queremos que @OneToMany represente o mesmo relacionamento que estávamos fazendo anteriormente com @ManyToOne na classe Movimentacao. Esta anotação serve apenas para refletir um relacionamento que existe na outra parte.

Isto se confirma ao digitarmos show tables; no terminal, pois vimos que foi criada uma nova classe, Conta_Movimentacao, para representar o relacionamento @OneToMany que acabamos de criar.

O que queremos é que ambas as partes representem o mesmo relacionamento. Para isto, precisaremos escolher "a parte forte", que cria o relacionamento, a coluna de chave estrangeira (conta_id), que no nosso caso é @ManyToOne na classe Movimentacao.

@OneToMany, a parte que reflete, já foi mapeada por uma coluna chamada conta, do outro lado, na classe Movimentacao.

@OneToMany(mappedBy="conta")
private List<Movimentacao> movimentacoes;
Ao rodarmos a aplicação novamente, verificaremos que o getMovimentacoes() foi reconhecido como estando no mesmo relacionamento do atributo Conta na classe Movimentacao.