Quando trabalhamos com contas e bancos, é bem comum realizarmos saques, transferências, pagamentos e afins. Chamamos estas operações de movimentações, que podem ser tanto de entrada quanto de saída. Começaremos a modelar esta movimentação em nosso sistema.

Para isto criaremos uma classe denominada Movimentacao no pacote br.com.caelum.financas.modelo. Ela será uma entidade do nosso sistema, portanto utilizaremos a anotação @Entity. Tratando-se de uma entidade, é muito comum que se possua um id, uma chave privada e primária.

Para que este id seja reconhecido pelo JPA, anotamos com @Id, e precisaremos informar também a estratégia de Auto Incremento, por meio de @GeneratedValue:

@Entity
public class Movimentacao {

    @Id
    @GeneratedValue(strategy=GenerationType.IDENTITY)
    private Integer id;
}
Que atributos esta movimentação terá? Cada movimentação terá um valor, e seria legal se conseguíssemos ter uma descrição para saber com que exatamente gastamos ou recebemos dinheiro. Além disso, poderemos ter data e tipo (entrada ou saída).

private Integer id;

private valor;
private tipo;
private data;
private descricao;
Para modelar estes tipos, como valor é dinheiro, por exemplo, poderíamos usar Double. Porém ele não possui tanta precisão para lidar com números relacionados a dinheiro. Outra opção seria o BigDecimal.

Para tipo, podemos deixar String, mas esta acabaria não sendo a melhor opção, por precisarmos validá-lo o tempo todo caso decidamos deixar "Alura", "ENTRADA" ou "SAÍDA". Optaremos por int, em que 1 representa uma entrada e 0 uma saída.

O problema é que caso queiramos utilizar 200, por exemplo, esta especificidade não funciona adequadamente. Para definirmos o tipo da movimentação de forma simples e consistente, sem a necessidade de validações e documentação, podemos utilizar um recurso muito interessante introduzido no Java 5, que nos permite criar objetos que representam constantes: as Enums.

Dessa forma, vamos criar uma Enum chamada TipoMovimentacao, que define duas constantes: ENTRADA e SAIDA.

public enum TipoMovimentacao {

   ENTRADA, SAIDA;
}
O código ficará assim, com ENTRADA podendo ser substituído por SAIDA:

private BigDecimal valor;
private TipoMovimentacao tipo = TipoMovimentacao.ENTRADA;
private data;
private descricao;
Como agora o atributo é uma Enum, precisaremos anotá-lo com @Enumerated. Além disso, queremos mapeá-lo no banco de dados como sendo do tipo String. Precisaremos então definir o parâmetro EnumType para STRING. Isso significa que no registro do banco ficará gravado o varchar: SAIDA ou ENTRADA.

@Entity
public class Movimentacao {

   // demais atributos omitidos

   @Enumerated(EnumType.STRING)
   private TipoMovimentacao tipoMovimentacao;

}
No Java, quando trabalhamos com datas, normalmente usamos o tipo Calendar. Mas como cada banco lida de formas diferentes com dados deste tipo, precisaremos indicar ao JPA a forma que queremos armazenar a data no banco.

Devemos então anotar o atributo com @Temporal, depois definir o parâmetro de precisão desejado (TemporalType). Aqui, temos três opções:

DATE: somente a data, sem a hora;
TIME: somente a hora, sem data;
TIMESTAMP: tanto data quanto hora.
No nosso caso deixaremos assim:

@Entity
public class Movimentacao {

   // demais atributos omitidos

   @Temporal(TemporalType.TIMESTAMP)
   private Calendar data;

}
Ainda falta informarmos a conta em que esta movimentação pertence e, para tal, criaremos o atributo private Conta conta;. Sabemos que o JPA sempre mapeará os tipos do mundo Java para os do seu banco. Em relação a Conta, o que será utilizado? String? varchar? int? Vamos ver a resposta para esta pergunta no próximo vídeo.