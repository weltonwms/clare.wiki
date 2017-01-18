## Utililização do Model Generic

Existem 3 tipos de Models Generic: o **Generic_model**, **Generic_dao** e **Generic_manager**. Essas classes servem para agilizar o processo do dao (acesso aos objetos ou objeto que pode ser uma composição de objetos), processo do manager (intermédio do controller com o model) e processo do model (objeto em si. Ações de crud com o objeto em si).
### Generic_model
     Para utilizar o Generic_model basta estende-la e observar alguns detalhes: Todos os atributos devem ser declarados com seus respectivos get e set, sendo que o primeiro atributo deve ser a chave primária. O atributo tabela deve ser criado com o valor da tabela correspondente. 
     Observando todos os detalhes não há necessidade de se preocupar com o crud. Os métodos cadastrar, alterar e excluir já estão implementados.
