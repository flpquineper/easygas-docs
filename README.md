# **🔗 EasyGas - Links Principais**

[🌐 EasyGas - Repository]() 

📖 Documentação - Wiki

[🎨 Prototipação - Figma](https://www.figma.com/design/xQJxy8UNjnzo3MdDd0iKtb/EasyGas---App-Web-Gest%C3%A3o-de-G%C3%A1s?node-id=35-755&t=p04QVd8Eq6FgNgVV-1)

[👨🏽‍💻 Board de tarefas - Trello](https://trello.com/invite/b/67e1eaaa72abff16f3c97c3e/ATTIffe0c93bacddaa53534e49d04229f4c0D5388857/meu-quadro-do-trello)

[📖 Diagrama de casos de uso - LucidChart](https://lucid.app/lucidchart/fdbef950-3665-4f5b-9008-c12a6ee872d3/edit?viewport_loc=-1614%2C-420%2C2157%2C960%2C0_0&invitationId=inv_201c76fc-35ef-49b2-96c8-1e14180b27e2)
## 👨🏽 **Discentes**

- Luis Felipe Quineper Junior
- Guilherme da Rosa Silva

### Visão Geral do Projeto

O EasyGas é um sistema web e móvel projetado para distribuidoras de gás, com um aplicativo móvel para clientes finais realizarem compras online e um painel administrativo web para gestão de pedidos, finanças, estoque, clientes e cadastros. O foco inicial é em um MVP simplificado, com pagamento offline e catálogo básico.

### Objetivos do Projeto

- Prover uma experiência de compra simples e eficiente para clientes via aplicativo móvel.
- Oferecer ferramentas robustas para administração e monitoramento do processo de distribuição.
- Assegurar a precisão e atualização das operações através de um sistema de gestão integrado.
- Trazer para a distribuidora uma experiência completa e intuitiva para acelerar as suas vendas Online

### Escopo do Projeto

**Incluído:**

- Desenvolvimento de um aplicativo móvel para clientes, com login, pedido sem cadastro, catálogo, carrinho e checkout
- Painel administrativo web para gestão de pedidos, controle financeiro, estoque, clientes e entregadores.
- Funcionalidades como atualização de status de pedidos, relatórios financeiros e alertas de estoque baixo.

### Requisitos Detalhados

Os requisitos são divididos em duas áreas principais: a experiência do cliente (app web) e a gestão administrativa (painel web).

### Requisitos do Aplicativo Web do Cliente

1. **Catálogo de Produtos:**
    - Exibir produtos disponíveis, incluindo tipo de gás, tamanho em kg e preço.
    - Permitir filtragem ou busca por tipo ou preço.
    - Garantir que apenas itens em estoque sejam exibidos.
2. **Carrinho de Compras:**
    - Clientes podem adicionar produtos variados e ajustar quantidades.
    - * Verificar se o cliente tem ou não o galão para a troca de um com o refil completo, pois caso não tenha o galão, o valor é outro * (entender como adicionar esse fluxo no checkout)
    - Calcular custo total, sem incluir taxas de pagamento online.
    - Permitir remoção de itens antes do checkout.
3. **Processo de Checkout:**
    - Oferecer opção de cadastro (nome, e-mail, endereço, método de pagamento), login ou compra como convidado (sempre inserindo todos os dados manualmente) .
    - Coletar método de pagamento (sem processamento online).
    - Validar informações e processar o pedido, enviando confirmação por e-mail/whatsapp.

### Requisitos do Painel Administrativo

1. **Gestão de Pedidos:**
    - Listar todos os pedidos, com opção de filtrar por data, status, cliente, etc.
    - Atualizar status (pendente, processando, enviado, entregue) e atribuir a pessoal de entrega.
    - Possibilidade de cancelar pedidos dentro de um prazo definido.
2. **Controle Financeiro:**
    - Rastrear receitas de vendas e despesas (ex.: custos de entrega).
    - Gerar relatórios financeiros, como vendas diárias, semanais ou mensais, e lucro/prejuízo.
    - Integrar com sistemas contábeis, se necessário.
3. **Gestão de Estoque:**
    - Monitorar níveis de estoque para cada produto (tipo e tamanho).
    - Configurar alertas para estoque baixo (ex.: menos de 10 unidades).
    - Registrar pedidos de reposição e atualizar estoque ao receber novos itens.
4. **Gestão de Clientes:**
    - Visualizar e editar perfis de clientes (nome, contato, histórico de compras).
    - Lidar com consultas ou reclamações via sistema, registrando interações.
5. **Gestão de Usuários:**
    - Criar e gerenciar contas para administradores e colaboradores.
    - Definir papéis e permissões (ex.: admin tem acesso total, colaborador só visualiza pedidos).

## Monetização

O projeto será monetizado oferecendo diferentes planos de assinatura, com funcionalidades específicas de acordo com o plano selecionado. A proposta é ter pelo menos quatro planos de assinatura diferentes:

- **Plano Mensal**:
    - Permite que a distribuidora tenha um site exclusivo para encaminhar através de mídias sociais e aplicativos de mensagens
    - Disponibiliza uma área de gestão e administração das vendas e entregas, possibilitando um melhor controle da operação

# Personas

## Persona 1: Cliente Final

- **Nome:** Ana Souza
- **Idade:** 32 anos
- **Ocupação:** Profissional de Marketing Digital

**Perfil:**
Ana é uma profissional moderna e conectada, que prefere realizar suas compras de forma rápida e prática, sem precisar sair de casa. Ela mora em um apartamento na cidade e tem uma rotina bastante ocupada com seu trabalho remoto. Para ela, a conveniência e o tempo são fundamentais. Prefere usar seu smartphone para resolver tudo, desde compras até pagamentos. Ana já tem o hábito de comprar produtos e serviços online e gosta de soluções que simplifiquem sua vida.

**Objetivos:**

- Realizar a compra de gás de forma simples, rápida e sem complicação.
- Garantir que a entrega do gás chegue no prazo e de forma segura.
- Monitorar o status do pedido e ser notificada com clareza sobre o andamento da entrega.
- Preferir opções de pagamento offline, como dinheiro ou cartão na entrega, pois não tem o hábito de pagar online.

**Desafios:**

- Tem pouco tempo para gastar com processos complicados ou demorar em sites e apps.
- Busca sempre preços acessíveis, mas não abre mão de um bom atendimento e entrega rápida.
- Algumas vezes se esquece de realizar pedidos de gás e fica sem estoque, necessitando de soluções rápidas e eficientes para reposição.

---

## Persona 2: Administrador do Sistema

- **Nome:** João Pereira
- **Idade:** 45 anos
- **Ocupação:** Gerente de Operações de uma distribuidora de gás

**Perfil:**
João é um gerente responsável pela coordenação da operação de uma distribuidora de gás de médio porte. Ele é bastante experiente em gestão e está sempre em busca de novas ferramentas para otimizar as operações. Sua rotina envolve supervisão de equipes, acompanhamento de pedidos e controle de estoque. João não é muito técnico, mas tem um bom conhecimento de ferramentas administrativas e financeiras. Ele usa principalmente um computador para gerenciar tudo no painel administrativo.

**Objetivos:**

- Gerenciar o fluxo de pedidos de forma eficiente, mantendo o controle sobre o estoque e entregas.
- Garantir que os relatórios financeiros e de vendas estejam atualizados e de fácil acesso.
- Atribuir tarefas para entregadores e colaboradores de maneira eficaz.
- Acompanhar o status dos pedidos e atualizar as informações sempre que necessário, assegurando que os clientes estejam satisfeitos com a entrega.

**Desafios:**

- Gerenciar múltiplos pedidos ao mesmo tempo, o que pode ser desafiador quando o volume de vendas aumenta.
- Lidar com problemas de estoque e reposição, garantindo que os produtos estejam sempre disponíveis.
- Acompanhar o status financeiro da distribuidora e gerar relatórios precisos para tomada de decisões.

## Regras de Negócio

1. **Disponibilidade de Produto:**
    - O sistema verifica estoque antes de permitir a compra; itens sem estoque não aparecem no catálogo.
    - Se o estoque for insuficiente durante o checkout, o cliente é notificado e pode ajustar a quantidade.
2. **Processamento de Pagamento:**
    - Cliente seleciona método de pagamento (ex.: dinheiro, cartão), registrado no sistema.
    - Entrega e coleta de pagamento são responsabilidades do entregador, com atualização do status no painel.
3. **Gestão de Status de Pedido:**
    - Pedidos passam por estágios: pendente (aguardando entrega), processando (em preparação), enviado (despachado), entregue (concluído).
    - Administradores podem atualizar o status, e o sistema notifica o cliente via e-mail.
4. **Reserva de Estoque:**
    - Ao confirmar o pedido, o sistema reserva o estoque necessário para evitar vendas excessivas.
    - Se o estoque for insuficiente, o pedido é bloqueado, e o cliente é informado.
5. **Cadastro e Acesso de Cliente:**
    - Clientes podem se registrar com e-mail e senha, salvando endereço e método de pagamento para futuras compras.
    - Compras como convidado requerem detalhes na hora, com confirmação por e-mail para rastreamento.
6. **Controle de Acesso:**
    - Administradores têm acesso total a todas as funcionalidades.
    - Colaboradores têm acesso limitado, configurável por papel (ex.: só visualizar pedidos, não editar).
7. **Status de Pagamento:**
    - O sistema registra o método de pagamento selecionado pelo cliente.
    - Após a entrega, o entregador atualiza o status do pagamento (pendente, recebido, falhou), com opção de adicionar notas para falhas.
8. **Opções de Entrega:**
    - Oferecer entrega em domicílio, com custos variáveis por localização (a ser definido).
    - Estimar tempo de entrega com base na área do cliente e agenda da distribuidora.
9. **Cancelamento de Pedido:**
    - Clientes podem cancelar pedidos pendentes dentro de um prazo (ex.: 24 horas antes da entrega).
    - Após esse prazo, cancelamentos podem incorrer em taxas ou não ser permitidos.
10. **Relatórios:**
    - Gerar relatórios regulares de vendas, estoque e desempenho financeiro, personalizáveis por administrador.

### Requisitos Funcionais

Os requisitos funcionais detalham as funcionalidades específicas que o sistema EasyGas deve oferecer para atender às necessidades dos clientes e administradores.

### Aplicativo Web do Cliente

**RF01 - Visualizar Catálogo de Produtos**

- O sistema deve exibir um catálogo simplificado com opções de gás (com ou sem casco), tamanho em kg e preço.
- Apenas produtos com estoque disponível devem ser exibidos.

**RF02 - Adicionar Produtos ao Carrinho**

- O cliente deve poder selecionar produtos, especificar a quantidade e adicioná-los ao carrinho.
- O sistema deve calcular o custo total com base na quantidade e preço unitário.

**RF03 - Realizar Checkout**

- O cliente deve fornecer nome, endereço de entrega e método de pagamento (ex.: dinheiro, cartão) no checkout.
- O sistema deve permitir checkout como visitante ou usuário registrado.
- Após confirmação, o sistema deve gerar um número de pedido e enviar um e-mail de confirmação.

**RF04 - Criar Conta de Usuário**

- O cliente deve poder criar uma conta com e-mail, senha, nome, endereço e método de pagamento padrão.
- Dados salvos devem ser reutilizados em pedidos futuros.

**RF04.1 - Realizar Login** 

- O cliente deve realizar o login no app com os dados previamente cadastrados
- O cliente visitante deve rastrear o pedido usando o número do pedido e e-mail.

**RF04.2 - Realizar pedido como ‘Visitante’**

- O cliente deve inserir todos os dados manualmente(Nome, email, telefone, endereço, cpf e etc…)
- O cliente visitante deve rastrear o pedido usando o número do pedido e e-mail.

**RF05 - Rastrear Pedido**

- O cliente registrado deve visualizar o histórico e status atual dos pedidos na conta.
- O cliente visitante deve rastrear o pedido usando o número do pedido e e-mail.

### Painel Administrativo Web

**RF06 - Gerenciar Pedidos**

- O sistema deve listar todos os pedidos, permitindo filtragem por data, status ou cliente.
- Administradores devem atualizar o status do pedido (pendente, processando, enviado, entregue).
- Deve ser possível atribuir pedidos a entregadores.

**RF07 - Controlar Estoque**

- O sistema deve exibir o nível de estoque por produto (tipo, tamanho).
- Administradores devem registrar entrada de novos itens e atualizar o estoque.
- O sistema deve reservar estoque ao confirmar pedidos.

**RF08 - Gerenciar Clientes**

- O sistema deve listar clientes registrados, exibindo nome, e-mail, endereço e histórico de pedidos.
- Administradores devem poder editar informações de clientes.

**RF09 - Controlar Finanças**

- O sistema deve registrar receitas de vendas e despesas (ex.: custos de entrega).
- Administradores devem atualizar o status de pagamento (pendente, recebido, falhou) após entrega.
- O sistema deve gerar relatórios financeiros (vendas diárias, semanais, mensais).

**RF10 - Gerenciar Usuários Administrativos**

- O sistema deve permitir criação de contas para administradores e colaboradores.
- Administradores devem definir papéis e permissões (ex.: acesso total, apenas visualização).

**RF11 - Enviar Notificações**

- O sistema deve enviar e-mails ao cliente ao confirmar o pedido e ao atualizar o status (ex.: enviado, entregue).

---

### Requisitos Não Funcionais

Os requisitos não funcionais definem as qualidades e restrições do sistema, como desempenho, segurança e usabilidade, garantindo que ele atenda às expectativas de operação.

### Desempenho

1. **RNF01 - Tempo de Resposta**
    - O aplicativo móvel e o painel web devem responder a ações do usuário (ex.: carregar catálogo, confirmar pedido) em até 2 segundos em condições normais de rede.
2. **RNF02 - Capacidade de Usuários**
    - O sistema deve suportar até 100 usuários simultâneos (clientes e administradores) sem degradação significativa no desempenho.
3. **RNF03 - Atualização de Estoque**
    - O estoque deve ser atualizado em tempo real ao confirmar pedidos, com latência máxima de 1 segundo.

### Usabilidade

1. **RNF04 - Interface Intuitiva**
    - O aplicativo móvel deve ter uma interface simples, permitindo que clientes concluam um pedido em até 5 cliques/telas.
    - O painel web deve ser claro, com acesso às funções principais em até 2 cliques.
2. **RNF05 - Compatibilidade**
    - O aplicativo deve ser compatível com Android (versão 9.0 ou superior) e iOS (versão 13 ou superior), cobrindo 90% dos dispositivos móveis atuais.

### Segurança

1. **RNF06 - Proteção de Dados**
    - Dados sensíveis (nome, endereço, e-mail) devem ser criptografados no banco de dados PostgreSQL (usando Neon).
    - O acesso ao painel administrativo deve exigir autenticação com senha forte (mínimo de 8 caracteres, com letras e números).
2. **RNF07 - Controle de Acesso**
    - O sistema deve restringir funcionalidades com base em papéis (ex.: colaboradores não podem editar estoque ou finanças).

### Confiabilidade

1. **RNF08 - Disponibilidade**
    - O sistema deve estar disponível 99% do tempo, exceto por manutenções programadas, garantindo acesso contínuo para clientes e administradores.
2. **RNF09 - Recuperação de Falhas**
    - Em caso de falha (ex.: queda do servidor), o sistema deve restaurar o estado anterior dos pedidos e estoque sem perda de dados.

### Escalabilidade

1. **RNF10 - Hospedagem na Nuvem**
    - O sistema deve ser hospedado no Vercel e Neon, permitindo escalabilidade horizontal para suportar crescimento futuro
2. **RNF11 - Suporte a Múltiplos Endpoints**
    - O sistema deve gerenciar endpoints personalizados para cada distribuidora, escalando recursos (banco, API) conforme o número de distribuidoras aumenta.

### Portabilidade

1. **RNF12 - Banco de Dados**
    - O sistema deve usar PostgreSQL como banco principal, garantindo compatibilidade com outras plataformas de hospedagem no futuro.

### Restrições

1. **RNF13 - Pagamento Offline**
    - O sistema não deve processar pagamentos online, limitando-se a registrar o método escolhido pelo cliente para acerto offline



### Estado da Arte

O presente trabalho propõe o desenvolvimento de uma plataforma digital para gestão de pedidos e entregas de gás, integrando perfis distintos de usuários — clientes, entregadores e administradores. Diante disso, é fundamental compreender o estado atual das soluções tecnológicas já existentes nesse setor e identificar os principais avanços, limitações e oportunidades de inovação.

Atualmente, o mercado de delivery e logística urbana passou por uma transformação significativa impulsionada por tecnologias web e mobile. Aplicativos como iFood, Rappi e Uber Eats consolidaram-se como líderes em entregas de refeições, mas modelos semelhantes vêm sendo adaptados para outros segmentos, como supermercados, farmácias e, mais recentemente, gás de cozinha. Plataformas como Zé Delivery (de bebidas) e Preço do Gás (comparador de preços de botijões) ilustram esse movimento de nicho, oferecendo soluções geolocalizadas, rastreamento de pedidos e integração com meios de pagamento.

No entanto, embora existam iniciativas focadas na venda e entrega de gás, grande parte dessas soluções apresenta limitações importantes: ausência de painéis administrativos robustos, dificuldade de escalabilidade para múltiplas distribuidoras, ou falta de controle logístico para entregadores. Além disso, muitos aplicativos priorizam o consumidor final e negligenciam as necessidades operacionais do negócio — como controle de estoque, métodos de pagamento integrados, acompanhamento de status de pedidos e cadastro de entregadores.

A literatura técnica destaca ainda a importância da usabilidade, da segurança de dados e da interoperabilidade entre plataformas no desenvolvimento de sistemas web e mobile modernos. Ferramentas como Next.js, Prisma ORM, JWT para autenticação e bancos de dados relacionais com tipagem segura (ex: PostgreSQL) são amplamente empregadas para garantir escalabilidade e confiabilidade das aplicações.

Assim, esta proposta busca preencher uma lacuna real do setor ao desenvolver uma solução personalizada, segura, escalável e centrada nos diferentes perfis de usuários. Ao unir funcionalidades administrativas, operacionais e de usabilidade, o projeto contribui não apenas com a modernização do segmento de gás, mas também com a consolidação de boas práticas no desenvolvimento de plataformas multiplataforma.