E aí, pensaram se nossa conta será do tipo String ou int? Faz sentido ser de algum destes dois tipos? O que queremos, na verdade, é mapear um relacionamento entre as duas entidades, Movimentacao e Conta. Basta indicarmos a cardinalidade deste relacionamento para o JPA.

Neste caso, várias movimentações podem pertencer a uma única conta. Ou seja, a cardinalidade é de muitos para um e, para indicarmos este tipo de relacionamento no atributo Conta, precisaremos utilizar @ManyToOne ("muitas movimentações para uma conta"):

@ManyToOne
private Conta conta;
Criaremos getters e setters também, não esquecendo de colocar a entidade Movimentacao no arquivo de configuração do JPA persistence.xml, incluindo ali a linha <class>br.com.caelum.financas.modelo.Movimentacao</class>.

Vamos criar uma classe por motivos de teste, no pacote br.com.caelum.financas.teste, a qual denominaremos TesteJPARelacionamento. Esta classe precisará de um método main, e copiaremos de TesteConta a criação do EntityManager.

Queremos criar uma movimentação para associá-la à conta, portanto setaremos algumas informações:

public static void main(String[] args) {

    Conta conta = new Conta();
    conta.setAgencia("0102");
    conta.setBanco("Itau");
    conta.setNumero("1234");
    conta.setTitular("Leonardo");

    Movimentacao movimentacao = new Movimentacao();
    movimentacao.setData(Calendar.getInstance());
    movimentacao.setDescricao("Churrascaria");
    movimentacao.setTipo(TipoMovimentacao.SAIDA);
    movimentacao.setValor(new BigDecimal("200.0"));

    movimentacao.setConta(conta);

    EntityManager em = new JPAUtil().getEntityManager();
    em.getTransaction().begin();

    em.persist(movimentacao);

    em.getTransaction().commit();
    em.close();
}
Vamos testar para verificar seu funcionamento. Recebemos uma exceção, que nos informa que o objeto referencia uma instância Transient, então, quando persistimos movimentacao, ao setarmos Conta, este é seu estado. Será que faz sentido persistirmos uma conta em Transient?

A chave estrangeira que você usa não é a chave primária de um registro pré existente? Sim, faz sentido. Como é que vamos inserir uma movimentação com uma conta que ainda não existe no banco? Qual o valor que deverá ser colocado como chave estrangeira, se o registro ainda não existe?

Para resolvermos isto, precisaremos primeiramente persistir conta para que ela exista no banco (tenha representação) a partir do id. Assim, conseguimos persistir a movimentacao:

em.persist(conta);
em.persist(movimentacao);
Vamos testar para ver se conseguimos inserir a movimentação? Veremos que é realizado o insert da conta para depois haver o mesmo para Movimentacao. No banco de dados, verificaremos isto pelo comando use financas; e show tables; e, depois, desc Movimentacao;.

Temos conta_id, que é a chave estrangeira da entidade Conta. Vamos solicitar ao terminal para que se mostrem os resultados a partir de select * from Movimentacao;. Nossa Movimentacao é mostrada (Churrascaria), e veremos que seu id é 7. Confirmaremos esta informação digitando select * from Conta;.