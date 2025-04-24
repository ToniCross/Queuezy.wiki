## Vídeo de apresentação

## Tema

  O Queuezy é um sistema que faz a gestão de pedidos para uma empresa familiar de doces, voltado principalmente para atender um problema real dentro da minha realidade. O projeto surge para aumentar a eficiência na gestão de pedidos e tornar o processo mais ágil, visando a substituição do famoso "papel e caneta" para uma alternativa mais moderna e simples que é uma aplicação web.

  Este tema é bastante relevante para mim, pois vivo em um contexto onde meus pais possuem uma empresa familiar de doces e faço parte do dia a dia da empresa, principalmente na área de entregas dos pedidos, e pela minha própria experiência, percebo que posso ajudar com os meus conhecimentos em programação, como: modernizando processos, aumentando também sua eficiência e tornando-os mais simples, e além disso, é claro, busco com este projeto gerar dados valiosos sobre o comportamento de compra dos nossos clientes para posterior aplicação de estratégias de remarketing, aumentando a consistência de vendas para o mesmo cliente, e dessa forma aumentando o nosso ticket médio de forma significativa.

## Descrição

O Queuezy busca oferecer várias funcionalidades que irão facilitar a gestão de pedidos em geral, e na criação de dados dos clientes. Para os atendentes dos pedidos, o sistema permite:

* Criar pedidos contendo: Nome_do_cliente, Data, Hora, Descrição_pedido, valor_do_pedido, telefone_do_cliente;
* Registrar entregadores;
* Atribuir pedidos para cada entregador;
* Calcular rotas de forma inteligente (API Google Maps);
* Gerar dados de clientes (posteriormente gerar dados das viagens*).
  
Os entregadores desempenham um papel muito importante no sistema, por mais que seja apenas uma atribuição. Eles podem:

* Alterar o status do pedido: Pronto para retirada, Entrega pendente, Concluído. (Ao fazer esta alteração, o sistema atualiza o dashboard do atente, o mantendo informado);

Essas funcionalidades têm como objetivo automatizar o processo de controle dos pedidos, reduzir erros de calculo de rota e fornecer dados precisos dos clientes para uso futuro.

O sistema não visa a satisfação do cliente final, mas sim de uma solução interna que permeia os sujeitos da empresa, neste caso, seria o atendente e o entregador.

## Impacto

Com a implementação do Queuezy, espera-se um ganho de eficiência e agilidade na organização e gestão dos pedidos para entrega, trazendo mais clareza e objetividade para a execução correta das rotas, evitando possíveis erros humanos no cálculo dos trajetos, atrasos ou quaisquer outros problemas relacionados ao escopo do projeto. Posteriormente, espera-se também um aumento no número de pedidos, a partir da aplicação de estratégias eficazes de remarketing com base nos dados gerados pelo histórico de consumo dos clientes.

## Requisitos técnicos

O desenvolvimento do Queuezy será realizado utilizando as seguintes tecnologias, conforme solicitado pelo professor:

* Docker e Docker Compose
* PHP e PHPUnit
* Bootstrap
* MySql