Seria interessante conseguirmos separar as movimentações através de alguma categoria, para que no futuro consigamos buscar as movimentações relacionadas a Viagem ou Lazer, por exemplo. O que faremos é criar uma nova classe denominada Categoria, também no pacote de modelo:

@Entity
public class Categoria {

    @Id
    @GeneratedValue(strategy=GenerationType.IDENTITY)
    private Integer id;
    private String nome;
    // getters e setters omitidos
}
Além disso podemos agregar mais informações à respeito do titular, em vez de salvar apenas seu nome. Vamos criar mais uma classe para representar este Cliente:

@Entity
public class Cliente {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;
    private String nome;
    private String profissao;
    private String endereco;
Agora que as entidades foram criadas, não podemos esquecer de associá-las com a movimentação, usando os relacionamentos. Vamos fazer com que a Movimentacao conheça sua Categoria. Em Movimentacao.java, teremos:

@Entity
public class Movimentacao {

    // ...

    private Categoria categoria;

    // ...
}
Mas será que podemos ter apenas uma categoria por movimentação? Na verdade, poderíamos ter uma movimentação relacionada a viagem e a negócios e, neste caso, teremos uma movimentação com duas categorias. Assim, um atributo Categoria na classe Movimentacao não parece fazer muito sentido.

Se queremos ter mais de uma Categoria associada a uma Movimentacao geralmente utilizamos as listas da API de Collections, e pode-se dizer que queremos na verdade ter uma List<Categoria>:

@Entity
public class Movimentacao {

    // ...

    private List<Categoria> categoria;

    // ...
}
Qual será a cardinalidade desse relacionamento? Para uma movimentação, podemos ter diversas categorias e portanto, utilizaremos a anotação @OneToMany.

Será que isso faz sentido? Ao criarmos uma movimentação com a categoria Viagem apenas ela poderá ter essa categoria? O que queremos é que várias movimentações possam ter esta categoria. Corrigindo nossa frase, teremos:

Para várias movimentações, podemos ter diversas categorias.

Conseguiremos esse efeito utilizando a anotação @ManyToMany:

@Entity
public class Movimentacao {

    // ...

    @ManyToMany
    private List<Categoria> categoria;

    // ...
}
Agora falta dizer ao cliente qual é a sua conta, e para isso, precisaremos criar um atributo do tipo Conta na classe Cliente:

@Entity
public class Cliente {

    // ...

    private Conta conta;

    // ...
}
Relembrando que, sendo um relacionamento entre duas entidades, precisaremos informar ao JPA a cardinalidade deste relacionamento. Em nosso caso, uma conta terá apenas um titular, e isso significa que uma conta não pode pertencer a mais de um cliente. Portanto, o relacionamento entre Cliente e Conta é de "um para um". Usaremos a anotação @OneToOne para representá-lo:

@Entity
public class Cliente {

    // ...
    @OneToOne
    private Conta conta;

    // ...
}
Vamos testar esses relacionamentos no próximo vídeo!