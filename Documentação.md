# Introdução
Projeto refere-se a abstração de um sistema de autoatendimento de fast food, o qual seria acionado por uma interface de seleção na qual os clientes podem optar por se identificarem via CPF, se cadastrarem com nome, e-mail ou não se identificar, podendo realizar o pedido na seguinte sequência, sendo todas elas opcionais: Lanche, Acompanhamento, Bebida e Sobremesa. Em cada etapa é exibido o nome, descrição e preço de cada produto. Uma vez que o pedido é confirmado e pago, ele é enviado para a cozinha para ser preparado. Simultaneamente deve aparecer em um monitor para o cliente acompanhar o progresso do seu pedido com as seguintes etapas: Recebido, Em preparação, Pronto. Quando o pedido estiver pronto, o sistema deverá notificar o cliente que ele está pronto para retirada. Ao ser retirado, o pedido deve ser atualizado para o status finalizado.

# O que este projeto possui e faz

☑ Apenas backend e banco de dados;

☑ Utiliza arquitetura hexagonal com conceito de 'Ports & Adapters';

☑ Container para API e banco de dados;

☑ Realização do pedido com fake checkout;

☑ Cadastro do Cliente;

☑ Identificação do Cliente via CPF;

☑ Criar, editar e remover de produto;

☑ Buscar produtos por categoria;

☑ Listar os pedidos;

# Débitos técnicos
☐ Endpoint para atualizar Status do Pedido: Em preparação, Pronto, Finalizado

☐ Testes Automatizados

☐ Ajuste da arquitetura para obedecer as regras de clean architecture

# Dicionário | Linguagem Ubíqua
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

# DDD - Diagrama Storytelling

Os diagramas foram desenhados utilizando a ferramenta [Ergon](https://egon.io/app/)

##### 01 Cadastro Cliente
* História: Cadastro de Cliente
* Atores: Cliente, Sistema Restaurante

![01 cadastro_cliente](https://github.com/b-bianca/soat1-challenge1/assets/83218983/c34b2e89-2220-42fe-97ec-2b33243e354d)

##### 02 Realizar Pedido
* História: Fazer um pedido
* Atores: Cliente, Sistema Restaurante

![02 realizar_pedido](https://github.com/b-bianca/soat1-challenge1/assets/83218983/b82c70f4-b808-4d2c-a292-f95cd2977d9d)

##### 03 Pagamento Pedido
* História: Fazer um pedido
* Atores: Cliente, Sistema Restaurante, Sistema Externo de Pagamento

![03 pagamento](https://github.com/b-bianca/soat1-challenge1/assets/83218983/23b95fde-6226-4ef8-b151-a87fa0fe554f)

##### 04 Recebimento Pedido
* História: Recebimento do Pedido
* Atores: Cliente, Sistema Restaurante, Sistema Externo de Pagamento

![04 recebimento](https://github.com/b-bianca/soat1-challenge1/assets/83218983/316ee288-bf7e-4b74-b457-adccfc7f9b95)

##### 05 Preparação Pedido
* História: Preparação Pedido
* Atores: Cozinha, Sistema Restaurante

![05 preparacao_pedido](https://github.com/b-bianca/soat1-challenge1/assets/83218983/3f8f28a8-5125-4512-87ed-8855ac93b951)

##### 06 Retirada & Finalização Pedido
* História: Retirada & Finalização Pedido
* Atores: Cliente, Balcão Restaurante, Sistema Restaurante

![06 retirada_pedido](https://github.com/b-bianca/soat1-challenge1/assets/83218983/8c58cc14-c9e0-41c5-bdd8-6be8beadaa04)



***

# DDD - Event Storming
Para a realização do Event Storming foi utilizada a ferramente Miro e o diagrama está disponibilizado no seguinte link para melhor entendimento e detalhes:

[https://miro.com/app/board/uXjVMK9e5-Y=/](https://miro.com/app/board/uXjVMK9e5-Y=/)

Brain Storming (após limpeza de duplicadas e semelhantes)
![SOAT 1 - Grupo 21 (3)](https://github.com/b-bianca/soat1-challenge1/assets/83218983/08cb2df3-c7d9-47c7-8af5-1b7b922a21d4)

Eventos pivotais para Realização, Pagamento, Preparação e Entrega do Pedido
![SOAT 1 - Grupo 21](https://github.com/b-bianca/soat1-challenge1/assets/83218983/e2bcc804-f1dd-489b-9b8b-91ea2e2623f9)

Enventos com Contextos
![SOAT 1 - Grupo 21 (2)](https://github.com/b-bianca/soat1-challenge1/assets/83218983/eebd7c58-1267-4579-a0f9-6738ed66f387)
