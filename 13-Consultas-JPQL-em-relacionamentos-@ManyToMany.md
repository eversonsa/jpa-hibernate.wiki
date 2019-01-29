Como poderemos fazer para trazer as movimentações de uma categoria específica? Para descobrir, vamos fazer um teste criando uma classe chamada TesteMovimentacoesPorCategoria no pacote br.com.caelum.financas.teste.

Lembrando que o relacionamento entre Movimentacao e Categoria é do tipo @ManyToMany, o que significa que ele é mapeado em outra tabela - sendo assim, de que forma utilizaremos esse relacionamento no filtro (where)?

Precisaremos juntar as duas entidades (as movimentações com as respectivas categorias) na query e, para isso, temos uma palavra-chave, join, para o qual passaremos um apelido para podermos referenciá-lo mais adiante, no filtro:

public class TestaConsulta {

    public static void main(String[] args) {

        EntityManager em = new JPAUtil().getEntityManager();
        em.getTransaction().begin();

        Categoria categoria = new Categoria();
        categoria.setId(1);

        String jpql = "select m from Movimentacao m join m.categoria c where c = :pCategoria";

        Query query = em.createQuery(jpql);
        query.setParameter("pCategoria", categoria);

        List<Movimentacao> resultados = query.getResultList();

        //...
        }

    }
}
Ao executar este código verificaremos que há duas movimentações com a categoria de id 1 (Viagem).

Portanto, concluímos que é possível realizar buscas em relacionamentos @ManyToMany de forma fácil apenas usando a palavra-chave join. É importante frisar que por estarmos usando JPA, manteremos o modelo orientado à objetos, abstraindo-se a responsabilidade de manipularmos a tabela de relacionamento.