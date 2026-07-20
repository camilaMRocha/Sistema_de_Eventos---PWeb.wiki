# Conceitos de **DER** e **DFD**

O Diagrama _**Entidade-Relacionamento**_ **(DER)** é uma representação gráfica utilizada para modelar a estrutura de um banco de dados. Seu objetivo é demonstrar as entidades, seus atributos e os relacionamentos existentes entre elas, permitindo visualizar como as informações do sistema serão organizadas e armazenadas. O DER é elaborado a partir do modelo conceitual e auxilia na identificação das regras de relacionamento entre os dados, servindo como base para a criação do modelo lógico e, posteriormente, do banco de dados físico.

O Diagrama de _**Fluxo de Dados**_ **(DFD)** é uma representação gráfica que descreve como as informações circulam dentro de um sistema. Ele demonstra a origem dos dados, os processos que os transformam, os locais onde são armazenados e os destinos para os quais são enviados. Diferentemente do **DER**, que modela a estrutura dos dados, o **DFD** tem como foco o fluxo das informações e a interação entre usuários, processos e armazenamento de dados, permitindo compreender o funcionamento do sistema sob a perspectiva do processamento das informações.

## Modelo Lógico
<img width="1663" height="886" alt="Captura de tela 2026-07-20 125807" src="https://github.com/user-attachments/assets/9cee87e3-5550-4122-b0f8-a004badd6175" />


***

## Fluxo de dados
                                                +----------------------+
                                                |       USUARIO        |
                                                +----------------------+
                                               /      |        \
                                        (0..1)/  (0..1)| (0..1) \
                                             /         |         \
                                            v          v          v
                                     +-----------+ +-------------+ +---------------+
                                     | CLIENTE   | | FORNECEDOR  | | ADMINISTRADOR |
                                     +-----------+ +-------------+ +---------------+
                                          |               |
                                     (1..*)|         (1..*)|
                                          |               |
                                          v               v
                                    +-----------+   +-------------+
                                    | EVENTO    |   | FUNCIONARIO |
                                    +-----------+   +-------------+
                                   /    |    \             |
                             (1..*)    |    (1..*)    (0..1)|
                                 /     |         \          |
                                v      v          v         v
                     +-------------+ +----------+ +-----------+ +-----------+
                     | EVENTO_IMG  | | RESERVA  | | INGRESSO  | | SERVICO   |
                     +-------------+ +----------+ +-----------+ +-----------+
                                        |   \          |              ^
                                  (1..*)|    \         |(1..*)        |
                                        |     \        v         (1..*)|
                                        |      \ +----------------+    |
                                        |       >|INGRESSO_VENDA |-----+
                                        |        +----------------+
                                        |              |
                                        |         (1..*)|
                                        |              v
                                        |       +-------------+
                                        |       | PAGAMENTO   |
                                        |       +-------------+
                                        |
                                   (1..*)|
                                        v
                               +------------------+
                               | RESERVA_SERVICO  |
                               +------------------+
                                        ^
                                        |
                                  (1..*)|
                                        |
                                   +-----------+
                                   | SERVICO   |
                                   +-----------+

         +-------------+      (1..*)      +-----------+      (1..*)      +---------------+
         | CATEGORIA   |<---------------->|LOCAL_CAT. |<---------------->|    LOCAL      |
         +-------------+                  +-----------+                  +---------------+
                ^                                                           |
          (0..1)|                                                     (1..*)|
          (1..*)|                                                           v
                |                                                    +--------------+
                +----------------------------+                       | LOCAL_IMAGEM |
                                             |                       +--------------+
                                        (1..*)|
                                             |
                                        +-----------+
                                        | EVENTO    |
                                        +-----------+
    +--------+
    |CLIENTE | (1) ---------------------- (1..*) AVALIACAO (1..*) ---------------------- (1) LOCAL
    +--------+                               |
                                             |
                                       (1..*)|
                                             |
                                             v
                                          SERVICO
    +-------+
    |USUARIO|(1) ---------------------- (1..*) NOTIFICACAO
    +-------+

***

# _Explicação do Fluxo de Dados_

### -> Especialização de Usuário

**Usuario (1) <─── é ───> (0..1) Cliente**

**Tipo de Relacionamento:** Especialização (1:1 / Opcional para Usuario, Obrigatório para Cliente)

**Justificativa:** A entidade **Cliente** representa um tipo específico de usuário da plataforma. Ela herda todas as informações de autenticação e cadastro da entidade **Usuario**, como e-mail, senha, foto de perfil e data de cadastro, armazenando apenas os dados específicos do cliente, como CPF, endereço e telefone. Essa abordagem evita redundância de informações e centraliza o gerenciamento de acesso ao sistema.


**Usuario (1) <─── é ───> (0..1) Fornecedor**

**Tipo de Relacionamento:** Especialização (1:1 / Opcional para Usuario, Obrigatório para Fornecedor)

**Justificativa:** O **Fornecedor** é uma especialização da entidade **Usuario**, reutilizando todas as informações de autenticação enquanto mantém seus próprios dados empresariais, como CNPJ, categoria de atuação, endereço e dados bancários. Essa estrutura facilita o controle de permissões e evita duplicação de informações comuns entre os diferentes perfis do sistema.


**Usuario (1) <─── é ───> (0..1) Administrador**

**Tipo de Relacionamento:** Especialização (1:1 / Opcional para Usuario, Obrigatório para Administrador)

**Justificativa:** O **Administrador** também deriva da entidade **Usuario**, compartilhando o mecanismo de autenticação e cadastro. São armazenadas apenas as informações exclusivas da administração, como nome e nível de acesso, permitindo o gerenciamento do sistema sem replicar dados básicos.

***
### -> Gerenciamento de Fornecedores

**Fornecedor (1) ─── possui ───> (1..*) Funcionario**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um fornecedor pode cadastrar diversos funcionários responsáveis pela execução de serviços. Cada funcionário pertence exclusivamente a um fornecedor, permitindo organizar equipes e controlar os profissionais disponíveis para atender eventos.


**Fornecedor (1) ─── possui ───> (1..*) Local**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Cada fornecedor pode disponibilizar diversos locais para locação. Cada local pertence a apenas um fornecedor, permitindo controlar disponibilidade, preços e características individuais de cada espaço.

**Fornecedor (1) ─── oferece ───> (1..*) Servico**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um fornecedor pode oferecer vários serviços aos clientes da plataforma, enquanto cada serviço é cadastrado por apenas um fornecedor responsável.

**Funcionario (0..1) ─── executa ───> (1..*) Servico**

**Tipo de Relacionamento:** Um para Muitos (Opcional)

**Justificativa:** Um funcionário pode ser responsável pela execução de diversos serviços. Entretanto, um serviço pode existir inicialmente sem um funcionário associado, permitindo que a atribuição seja realizada posteriormente.

***
### -> Organização dos Locais

**Local (1) ─── possui ───> (1..*) Local_Imagem**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Cada local pode possuir diversas imagens para melhor apresentação aos clientes, enquanto cada imagem pertence exclusivamente a um único local.


**Local (1..*) <─── classificado por ───> (1..*) Categoria**

**Tipo de Relacionamento:** Muitos para Muitos (N:N)

**Justificativa:** Um local pode pertencer a diversas categorias, como salão, chácara ou auditório, e cada categoria pode ser utilizada para classificar vários locais. Essa relação é implementada pela entidade associativa **Local_Categoria**.


**Categoria (1) ─── possui ───> (0..*) Categoria**

**Tipo de Relacionamento:** Autorrelacionamento (1:N)

**Justificativa:** As categorias foram estruturadas de forma hierárquica, permitindo a criação de categorias principais e subcategorias, facilitando a organização e a filtragem dos locais e eventos.
***
### -> Gerenciamento de Eventos

**Cliente (1) ─── cria ───> (1..*) Evento**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um cliente pode criar diversos eventos ao longo do tempo. Cada evento possui apenas um cliente responsável pela sua criação e gerenciamento.

**Categoria (1) ─── classifica ───> (1..*) Evento**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Todo evento pertence a uma categoria específica, permitindo organizar e facilitar pesquisas dentro da plataforma.

**Evento (1) ─── possui ───> (1..*) Evento_Imagem**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um evento pode conter diversas imagens para divulgação, enquanto cada imagem pertence exclusivamente a um evento.
***
### -> Venda de Ingressos

**Evento (1) ─── possui ───> (1..*) Ingresso**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um evento pode disponibilizar diferentes tipos de ingressos, como VIP, pista ou camarote.

**Ingresso (1) ─── gera ───> (1..*) Ingresso_Venda**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um mesmo tipo de ingresso pode ser vendido diversas vezes para diferentes clientes.

**Cliente (1) ─── compra ───> (1..*) Ingresso_Venda**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** O cliente pode adquirir vários ingressos ao longo do tempo, enquanto cada registro de venda pertence a apenas um comprador.
***
### -> Reservas e Serviços

**Evento (1) ─── possui ───> (1..*) Reserva**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um evento pode gerar uma ou mais reservas relacionadas aos locais utilizados.

**Local (1) ─── recebe ───> (1..*) Reserva**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Um local pode ser reservado para diferentes eventos em períodos distintos.

**Reserva (1) <─── utiliza ───> (1..*) Servico**

**Tipo de Relacionamento:** Muitos para Muitos (N:N)

**Justificativa:** Uma reserva pode contratar diversos serviços, enquanto um mesmo serviço pode participar de várias reservas. Essa associação é realizada pela entidade **Reserva_Servico**, que registra quantidade e valor contratado.
***
### -> Pagamentos

**Reserva (1) ─── gera ───> (1..*) Pagamento**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Uma reserva pode possuir um ou mais pagamentos, permitindo parcelamentos ou pagamentos complementares.

**Ingresso_Venda (1) ─── gera ───> (1..*) Pagamento**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Cada venda de ingresso pode originar registros de pagamento, armazenando método utilizado, data e situação da transação.
***
### -> Avaliações

**Cliente (1) ─── realiza ───> (1..*) Avaliacao**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Após utilizar os serviços da plataforma, o cliente pode registrar avaliações relacionadas aos locais ou aos serviços contratados.

**Local (1) ─── recebe ───> (1..*) Avaliacao**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Os locais podem receber diversas avaliações dos clientes, contribuindo para a reputação e transparência da plataforma.

**Servico (1) ─── recebe ───> (1..*) Avaliacao**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Da mesma forma, os serviços oferecidos podem ser avaliados pelos clientes, auxiliando futuros usuários na tomada de decisão.
***
### -> Notificações

**Usuario (1) ─── recebe ───> (1..*) Notificacao**

**Tipo de Relacionamento:** Um para Muitos (1:N)

**Justificativa:** Todos os perfis do sistema podem receber notificações referentes a reservas, pagamentos, eventos, alterações cadastrais e demais atividades realizadas na plataforma, centralizando a comunicação com os usuários.
