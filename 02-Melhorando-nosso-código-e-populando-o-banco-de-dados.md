

    Você precisará colocar a classe PopulaConta, que será usada no vídeo, dentro do pacote br.com.caelum.financas.teste.

No último vídeo vimos como criar uma entidade e mapeá-la para o banco de dados por meio do Hibernate. Usamos as anotações típicas: @Entity, @Id e @GeneratedValue.

Depois definimos através do persistence.xml as configurações mais genéricas, como o provedor (ou Provider), a conexão com o banco de dados e as propriedades do Hibernate. Criamos o EntityManager persistindo uma conta no banco de dados.

Vimos que a classe Persistence representa o arquivo persistence.xml, que permite a criação da instância de EntityManagerFactory com base no persistence unity configurado na tag <persistence-unit> (neste caso, financas).

Abrimos uma transação, persistimos a conta, será realizado um insert; no console, vimos o porquê de termos habilitado esta função, em hibernate.show_sql, que está como true. Se colocarmos false, ele não irá mais mostrá-la. Comitamos a transação para que de fato esta conta seja inserida.

Esta fábrica precisará ser reutilizada em outros testes e situações que veremos futuramente. Seria interessante, portanto, se conseguíssemos isolá-la em alguma classe para que não precisemos ficar criando-a a todo momento. Não precisamos de mais de uma fábrica para toda a aplicação.

Criaremos, então, uma classe denominada JPAUtil no pacote br.caelum.financas.util. Nela, criaremos um atributo estático para garantir que teremos apenas uma instância desta fábrica em memória, e para a qual solicitaremos a criação de um EntityManager a ser retornado por meio do método getEntityManager():

public class JPAUtil {

    private static EntityManagerFactory emf = Persistence.createEntityManagerFactory("financas");

    public EntityManager getEntityManager() {
         return emf.createEntityManager();
    }
}

Feito isto, em TesteConta poderemos deletar a linha abaixo:

EntityManagerFactory emf = Persistence.createEntityManagerFactory("financas");

para simplesmente instanciarmos o JPAUtil realizando sua importação, assim como o getEntityManager:

EntityManager em = new JPAUtil().getEntityManager();

Desta forma, poderemos também excluir a linha emf.close();, pois não existe nenhuma referência à fábrica. Criaremos mais uma classe, já que para os demais testes precisaremos de outras contas populadas no banco de dados. Esta classe se denominará PopulaConta e se localizará em br.com.caelum.financas.util (o arquivo da classe está disponível no início da transcrição).

Executaremos esta classe, lembrando de iniciarmos nosso banco de dados antes. No terminal, vamos ver se estas contas realmente foram para o banco, repetindo o procedimento de listagem das tabelas feito no vídeo anterior. Obteremos seis contas, as quais usaremos nos próximos testes.
