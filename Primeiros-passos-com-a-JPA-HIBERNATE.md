

Estamos usando Eclipse na versão Java EE Developers que pode ser baixado no link indicado. O primeiro passo é criar um projeto Java que chamaremos de financas. É um projeto Java padrão, ainda sem um servidor web. Ao finalizar, a estrutura básica é criada com a pasta src. Além desta, criaremos outra chamada lib que conterá todas as bibliotecas.

Vamos usar o JPA com Hibernate, então precisaremos baixar os JARs no site do Hibernate. Acessando hibernate.org seguiremos o link ORM. Nessa página, você poderá ver um botão com o texto Download.

Com o ZIP em mãos, vamos descompactar o arquivo e entrar na pasta da distribuição. Dessa pasta vamos copiar todos os JARs obrigatórios (required). Basta arrastá-los para pasta lib do nosso projeto. Não podemos esquecer o JAR do JPA, já que faremos uso do Hibernate através dele.

Como vimos, o JPA abstrai do desenvolvedor a camada SQL, mesmo assim é preciso copiar o JAR do driver JDBC. Em nosso caso usaremos o driver do MySQL. O JDBC Driver for MySQL (Connector/J) pode ser baixado aqui.

Todos os JARs foram copiados, agora só falta adicioná-los no classpath do projeto: ao selecionar os JARs, botão direito: "Build Path > Add to Build Path".

Vamos preparar o modelo. Na pasta src criaremos uma nova classe Conta no pacote br.com.caelum.financas.modelo. É essa classe que queremos mapear para uma tabela.

Ela vai definir um atributo id que será do tipo Integer. Esse atributo representa a chave primária. É boa prática usar chaves auxiliares e simples a favor de chaves compostas. Isso facilita não só o trabalho com JPA, como também simplifica o desenvolvimento Web.

Os próximos atributos serão titular, numero, banco e agencia, todos do tipo String. Só falta gerar os getters e setters.

public class Conta {

    private Integer id;
    private String titular;
    private String banco; 
    private String agencia;
    private String numero;
       // getters e setters

Para mapear a classe Conta é preciso anotá-la com @Entity do pacote javax.persistence. Entidades (ou Entities) são as classes que têm uma tabela associada. Além disso, é obrigatório declarar o atributo que representa a chave primária com @Id. A anotação @GeneratedValue é opcional, e é muito comum usá-la com chaves auxiliares. Com ela indicamos que o banco deve atribuir o valor da chave, e não a aplicação. Ao inserir uma conta no banco, automaticamente será alocada uma ID.

@Entity
public class Conta {

    @Id
    @GeneratedValue(strategy=GenerationType.IDENTITY)
    private Integer id;
    private String titular;
    private String numero;
    private String banco;
    private String agencia;

Para criarmos getters e setters, usaremos o atalho Ctrl + 3 + ggas, selecionando todos os atributos. Assim, temos nossa entidade pronta! Vamos partir para as configurações. O Hibernate precisa saber onde se localiza o banco de dados, então definiremos isto usando login e senha, no arquivo persistence.xml.

Pela especificação esse arquivo deve ficar na pasta META-INF. Vamos criá-la no src copiando para dentro dela o arquivo persistence.xml, que você já baixou.

Na unidade de persistência, logo em seu início, está a definição do provedor JPA (JPA Provider), e o Hibernate, bem como o nome da nossa entidade, Conta, com endereço completo. Além disso, declaramos as propriedades de conexão como o driver, URL, login e senha, e algumas propriedades específicas do Hibernate.

Repare que definimos um dialeto para MySQL. Através desta classe o Hibernate será capaz de gerar o SQL específico para nosso banco. Isto quer dizer que há dialetos específicos para os diversos bancos e suas versões.

A propriedade hbm2ddl é muito útil para ambientes de testes e provoca a criação e atualização automática das tabelas e colunas no banco de dados. Com essa configuração habilitada o Hibernate gerará uma tabela com o mesmo nome da entidade, gerando SQL, o qual poderemos pedir que ele o mostre antes de executar. Assim fica mais fácil de entender o trabalho do JPA.

<persistence xmlns="http://java.sun.com/xml/ns/persistence"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/persistence
        http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
    version="2.0">

    <!-- unidade de persistencia com o nome financas -->
    <persistence-unit name="financas">

        <!-- Implementação do JPA, no nosso caso Hibernate -->
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <!-- Aqui são listadas todas as entidades -->
        <class>br.com.caelum.financas.modelo.Conta</class>

        <properties>    
            <!-- Propriedades JDBC -->
            <property name="javax.persistence.jdbc.driver" 
                value="com.mysql.jdbc.Driver" />

            <property name="javax.persistence.jdbc.url" 
                value="jdbc:mysql://localhost/financas" />

            <property name="javax.persistence.jdbc.user" value="root" />
            <property name="javax.persistence.jdbc.password" value="" />

            <!-- Configurações específicas do Hibernate -->
            <property name="hibernate.dialect" 
                value="org.hibernate.dialect.MySQL5InnoDBDialect" />

            <property name="hibernate.hbm2ddl.auto" value="update" />
            <property name="hibernate.show_sql" value="true" />
            <property name="hibernate.format_sql" value="true" />
        </properties>
    </persistence-unit>
</persistence>

Chegou a hora de testar o JPA. Para isso criaremos uma classe auxiliar chamada TesteConta no pacote br.com.caelum.financas.teste, com um simples método main.

public class TesteConta {

    public static void main(String[] args) {

        Conta conta = new Conta();
        conta.setTitular("Leonardo");
        conta.setBanco("Caixa Economica");
        conta.setAgencia("123");
        conta.setNumero("456");

    }
}

Agora precisaremos chamar o JPA para de fato persistirmos estes dados no banco, a partir de @EntityManager, classe principal para a operação de tudo que quisermos em nossas entidades:

EntityManagerFactory emf =  Persistence.createEntityManagerFactory("financas");
EntityManager em = emf.createEntityManager();

Para instanciarmos o EntityManagerFactory usaremos a classe Persistence, que representa o persistence.xml, a partir do qual criaremos o EntityManagerFactory passando o nome da unidade de persistência (aquele que agrupa todas as configurações que fizemos, de Provider, conta). Podemos querer fazer integração com o MySQL, com o Postgre, bastando criar mais de uma unidade de persistência.

Em nosso caso, por ora teremos apenas uma, chamada financas, e criaremos uma EntityManager utilizando a nossa Factory. Feito isto, sabemos que depois que o usarmos é preciso fechá-lo em nosso sistema. Solicitaremos ao EntityManager, ou seja, ao JPA, para que esta conta seja persistida, e para isto, abriremos e comitaremos uma transação:

EntityManagerFactory emf =  Persistence.createEntityManagerFactory("financas");
EntityManager em = emf.createEntityManager();


em.getTransaction().begin();
em.persist(conta);
em.getTransaction().commit();

em.close();
emf.close();

Vamos testar! Mas antes disso abriremos persistence.xml para verificarmos o nome do banco que usaremos (financas). Acessaremos o terminal e digitaremos mysql -u root para entrarmos no MySQL.

Depois, digitaremos create database financas; para criar o banco, e use financas; para usá-lo. Veremos suas tabelas por meio de show tables;. Como não há nenhuma, nada será mostrado.

Executaremos a classe TesteConta e veremos que foi feito create table Conta, ou seja, a tabela antes inexistente foi criada, inserindo-se a conta. Vamos ver se deu certo? No terminal, digitaremos show tables; novamente. Obteremos:

+--------------------+
| Tables_in_financas |
+--------------------+
| Conta              |
+--------------------+
1 row in set (0.00 sec)

Usando select * from Conta;, teremos o registro abaixo:

+----+---------+------------------+--------+----------+
| id | agencia | banco            | numero | titular  |
+----+---------+------------------+--------+----------+
|  1 | 123     | Caixa Economica  | 456    | Leonardo |
+----+---------+------------------+--------+----------+
1 row in set (0.00 sec)

Recapitulando, o que fizemos foi usar o Hibernate para persistir e gerenciar as entidades no banco de dados. Não há uma linha de MySQL neste projeto, pois quem o gerenciou para nós foi o próprio Hibernate, o qual cria as queries e as envia ao banco.

Relembrando que o Hibernate é uma biblioteca externa, portanto precisamos baixar seu zip colocando os arquivos JARs nela, que se encontram em "lib > required". A partir daí, configuramos o Hibernate com tudo que é necessário para seu funcionamento.

Já que utilizamos o Hibernate, usamos também o JPA, uma especificação; por trás dele estamos usando a implementação, o Hibernate. Cada uma das nossas entidades precisam estar entre tags <class>, e as configurações relativas ao local do banco, quais deles utilizamos (com os respectivos login e senha), e aquelas próprias do Hibernate, a linguagem utilizada, estratégia de criação de tabelas, se as queries serão mostradas no console ou não.

Definem-se configurações acerca da Entity para que o Hibernate saiba o que deve ser gerenciado, com @Id para informar que o atributo private Integer id; é uma chave primária, e que estamos usando a estratégia de auto increment (IDENTITY).

