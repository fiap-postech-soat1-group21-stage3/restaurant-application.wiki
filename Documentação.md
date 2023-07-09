# Linguagem Ubíqua
Nesta seção são definidos os termos para nivelamento de entendimento entre todos os envolvidos do projeto e demais interessados.

##### Pedido/ Order
É a solicitação feita por um [cliente](#cliente-customer) de um ou mais [produto(s)](#produto-product) do restaurante. Um pedido passa a ter o [status](#status) apto para ser atendido quando possui [itens](#item) e teve seu [pagamento](#pagamento-payment) realizado.

##### Item
É um componente do [pedido](#pedido-order) e refere-se diretamente ao [produto](#produto-product) escolhido pelo [cliente](#cliente-customer). O [cliente](#cliente-customer) pode definir quais são os itens que estarão no pedido, bem como a quantidade de cada um deles. O [item](#item) é uma das condições para que o [pedido](#pedido-order) possa ser atendido.

##### Status
É o estado atual do [pedido](#pedido-order). O [status](#status) de um pedido pode ser: `Aguardando Pagamento`, `Pagamento Confirmado`, `Recebido`, `Em preparação`, `Pronto`, `Finalizado` e `Cancelado`

##### Cliente/ Customer
É a pessoa/ indivíduo que realiza o [pedido](#pedido-order). O cliente pode escolher se identificar ou não ao fazer um pedido. Caso escolha se identificar, precisará ter um cadastro no sistema com seu nome, [CPF](#cpf) e e-mail.

##### CPF
No sistema governamental do Brasil, são as siglas para 'Cadastro de Pessoa Física', e trata-se da identificação única da pessoa. Para o restaurante, o CPF é uma forma de identificação do [cliente](#cliente-customer). 

##### Pagamento/ Payment
O pagamento de um [pedido](#pedido-order) é transação monetária em troca dos produtos do restaurante. O pagamento é uma das condições para que o [pedido](#pedido-order) possa ser atendido.

##### Produto/ Product
É algo que o restaurante oferece para venda, e que pode ser escolhido pelo [cliente](#cliente-customer) como um item para compor o [pedido](#pedido-order). Os produtos são divididos em [categorias](#categoria-category).

##### Categoria/ Category
É a classificação dos [produtos](#produto-product) do restaurante. As categorias são: `Lanche`, `Bebida`, `Sobremesa` e `Acompanhamento`.


***

# Diagrama DDD


***

# Story Telling
