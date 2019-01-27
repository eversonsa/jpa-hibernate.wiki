Criamos uma conta da seguinte forma:

Conta conta = new Conta();
conta.setTitular("Leonardo");
conta.setBanco("Caixa Econômica");
conta.setAgencia("123");
conta.setNumero("456");

EntityManager em = new JPAUtil().getEntityManager();

em.getTransaction().begin();
em.persist(conta);
em.getTransaction().commit();

em.close();
Depois chamamos o método persist() para que a conta fosse inserida ao banco de dados. Sem isto, ela não seria salva e sumiria completamente caso a aplicação terminasse. Esse estado é chamado Transiente(ou Transient) e a tarefa do método persist() é justamente alterar esse estado para Gerenciado(Managed).



Ou seja, a nova conta passou para Managed só após ter chamado o método persist() e, a partir de agora, o JPA vai sincronizar todas as suas alterações. Podemos provar isso alterando o nome do banco, após ter chamado o persist():

em.persist(conta);

conta.setBanco("Bradesco");
Ao executar esse código, percebemos na view console do Eclipse que foi gerado automaticamente um insert e depois um update para a conta. Novamente o JPA cuidou da entidade e sincronizou todas as suas alterações. É importante frisar que o estado Managed da entidade dura enquanto o EntityManager estiver aberto.