Enfatizando que a tarefa do desenvolvedor ao trabalhar com JPA é transformar o status das entidades em Managed, para conseguir utilizar a sincronização, já conhecemos o método persist(), capaz de transformar uma entidade Transient em Managed, e agora aprendemos sobre o método merge(), para uma entidade que já foi Managed, é Detached, e é transformada em Managed de novo.

Falta entendermos como remover uma entidade. Em nosso banco, há uma conta com Id 1: conta.setId(1);. Vamos removê-la utilizando remove() em vez de persist():

Conta conta = new Conta();
conta.setId(1);
// outros setters

EntityManager em = new JPAUtil().getEntityManager();
em.getTransaction().begin();

em.remove(conta);

em.getTransaction().commit();
em.close();
Ao executá-lo, para nossa surpresa, recebemos uma exceção:

Exception in thread "main" java.lang.IllegalArgumentException: Removing a detached instance br.com.caelum.financas.modelo.Conta#1

A mensagem indica que a conta está desatachada (Detached) e, sendo assim, não pode ser removida. Para remover qualquer entidade, ela precisa estar gerenciada (Managed). Então vamos carregar a conta antes com o método find() deletando-a em seguida.

em.getTransaction().begin();

conta = em.find(Conta.class, 1);

em.remove(conta);
Após a chamada de remove(), o objeto não tem mais representação no banco, já que foi removido. Porém, ele continua existindo na memória, em um estado conhecido como Removed.