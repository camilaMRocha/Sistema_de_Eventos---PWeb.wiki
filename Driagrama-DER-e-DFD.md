# Conceitos de **DER** e **DFD**

O Diagrama _**Entidade-Relacionamento**_ **(DER)** é uma representação gráfica utilizada para modelar a estrutura de um banco de dados. Seu objetivo é demonstrar as entidades, seus atributos e os relacionamentos existentes entre elas, permitindo visualizar como as informações do sistema serão organizadas e armazenadas. O DER é elaborado a partir do modelo conceitual e auxilia na identificação das regras de relacionamento entre os dados, servindo como base para a criação do modelo lógico e, posteriormente, do banco de dados físico.

O Diagrama de _**Fluxo de Dados**_ **(DFD)** é uma representação gráfica que descreve como as informações circulam dentro de um sistema. Ele demonstra a origem dos dados, os processos que os transformam, os locais onde são armazenados e os destinos para os quais são enviados. Diferentemente do **DER**, que modela a estrutura dos dados, o **DFD** tem como foco o fluxo das informações e a interação entre usuários, processos e armazenamento de dados, permitindo compreender o funcionamento do sistema sob a perspectiva do processamento das informações.

## Modelo Lógico

## Fluxo de dados

                          +------------------+
                          |     USUÁRIO      |
                          +------------------+
                                   |
             +---------------------+----------------------+
             |                     |                      |
             v                     v                      v
      +-------------+      +---------------+      +---------------+
      |   CLIENTE   |      |  FORNECEDOR   |      | ADMINISTRADOR |
      +-------------+      +---------------+      +---------------+
             |                     |
             |                     +----------------------+
             |                                            |
             |                                   Gerencia funcionários
             |                                            |
             |                                            v
             |                                   +----------------+
             |                                   | FUNCIONÁRIO    |
             |                                   +----------------+
             |                                            |
             |                                            |
             |                                   Executa Serviços
             |                                            |
             |                                            v
             |                                    +---------------+
             |                                    |   SERVIÇO     |
             |                                    +---------------+
             |                                            ^
             |                                            |
             |                                   Oferecido por
             |                                            |
             |                                            |
             |                                   +----------------+
             |                                   |    LOCAL       |
             |                                   +----------------+
             |                                            |
             |                                Possui imagens
             |                                            |
             |                                            v
             |                                  +----------------+
             |                                  | LOCAL_IMAGEM   |
             |                                  +----------------+
             |                                            |
             |                                Classificado por
             |                                            |
             |                                            v
             |                                  +----------------+
             |                                  |  CATEGORIA     |
             |                                  +----------------+
             |                                            ^
             |                                            |
             |                                    Classifica Eventos
             |                                            |
             |                                            |
             v                                            |
      +----------------+                                  |
      |    EVENTO      |----------------------------------+
      +----------------+
             |
     +-------+--------+
     |                |
     v                v
EVENTO_IMAGEM     INGRESSO
                      |
                      v
              INGRESSO_VENDA
                      |
                      v
                 PAGAMENTO

                     |
                     v
                  RESERVA
                     |
              +------+------+
              |             |
              v             v
             LOCAL   RESERVA_SERVIÇO
                            |
                            v
                         SERVIÇO

CLIENTE -----------------------> AVALIAÇÃO
                                     |
                             +-------+-------+
                             |               |
                             v               v
                           LOCAL         SERVIÇO

USUÁRIO ---------------------> NOTIFICAÇÃO