# Modelagem conceitual

 O modelo conceitual é uma representação de alto nível da estrutura de dados do sistema. Seu objetivo é identificar e descrever as principais entidades envolvidas no domínio da aplicação, seus atributos e os relacionamentos existentes entre elas, sem considerar detalhes de implementação ou de um Sistema Gerenciador de Banco de Dados (SGBD).

# Entidades, atributos, chaves e restrições de integridade


## _Levantamento das entidades_

1. Usuario
2. Cliente
3. Fornecedor
4. Funcionario 
5. Administrador 
6. Categoria 
7. Local
8. Local_Imagem 
9. Local_Categoria 
10. Servico
11. Evento
12. Evento_Imagem 
13. Ingresso 
14. Ingresso_Venda 
15. Reserva
16. Reserva_Servico 
17. Pagamento
18. Avaliacao
19. Notificacao

## _Levantamento dos atributos_

* **Usuario**: id_usuario, email, senha, tipo_usuario, foto_perfil, data_cadastro
* **Cliente**: id_cliente, id_usuario, nome, cpf, data_nascimento, telefone, rua, numero, bairro, cidade, estado, cep, complemento
* **Fornecedor**: id_fornecedor, id_usuario, nome_fornecedor, cnpj, data_nascimento_responsavel, telefone, categoria_atuacao, rua, numero, bairro, cidade, estado, cep, complemento, nome_banco, agencia, tipo_conta, titular_conta
* **Funcionario**: id_funcionario, id_fornecedor, nome_completo, email, cpf_cnpj, data_nascimento, telefone, rua, numero, bairro, cidade, estado, cep, funcao_exercida, descricao_funcao, foto_perfil, nome_banco, agencia, tipo_conta, titular_conta
* **Administrador**: id_administrador, id_usuario, nome, nivel_acesso
* **Categoria**: id_categoria, nome_categoria, id_categoria_pai
* **Local**: id_local, id_fornecedor, nome, rua, numero, bairro, cidade, estado, cep, complemento, capacidade, preco_diaria, descricao, quartos, banheiros, vagas_estacionamento, metragem
* **Local_Imagem**: id_imagem, id_local, url_imagem, ordem
* **Local_Categoria**: id_local, id_categoria
* **Servico**: id_servico, id_fornecedor, id_funcionario, nome, categoria, preco, descricao
* **Evento**: id_evento, id_cliente, id_categoria, nome_evento, formato, visibilidade, data_hora_inicio, data_hora_termino, descricao_evento, orcamento_estimado
* **Evento_Imagem**: id_imagem, id_evento, url_imagem, ordem
* **Ingresso**: id_ingresso, id_evento, titulo_ingresso, tipo_ingresso, preco, quantidade_total, quem_pode_comprar, permite_troca_titularidade, inicio_vendas_por, quantidade_min_compra, quantidade_max_compra, data_hora_inicio_vendas, data_hora_termino_vendas
* **Ingresso_Venda**: id_venda, id_ingresso, id_cliente, quantidade, valor_total, data_compra, codigo_ingresso
* **Reserva**: id_reserva, id_evento, id_local, status_reserva, data_hora_inicio, data_hora_fim, valor_total
* **Reserva_Servico**: id_reserva_servico, id_reserva, id_servico, quantidade, valor_contratado
* **Pagamento**: id_pagamento, id_reserva, id_venda_ingresso, valor, data_pagamento, metodo_pagamento, status_pagamento
* **Avaliacao**: id_avaliacao, id_cliente, id_local, id_servico, nota, comentario, data_avaliacao
* **Notificacao**: id_notificacao, id_usuario, mensagem, data_envio, visualizada

## _Definições das chaves_

* **Usuario** — id_usuario (PK)
* **Cliente** — id_cliente (PK) · id_usuario (FK → Usuario)
* **Fornecedor** — id_fornecedor (PK) · id_usuario (FK → Usuario)
* **Funcionario** — id_funcionario (PK) · id_fornecedor (FK → Fornecedor)
* **Administrador** — id_administrador (PK) · id_usuario (FK → Usuario)
* **Categoria** — id_categoria (PK) · id_categoria_pai (FK → Categoria, autorrelacionamento, nulo para categorias-raiz)
* **Local** — id_local (PK) · id_fornecedor (FK → Fornecedor)
* **Local_Imagem** — id_imagem (PK) · id_local (FK → Local)
* **Local_Categoria** — id_local + id_categoria (PK composta) · id_local (FK → Local) · id_categoria (FK → Categoria)
* **Servico** — id_servico (PK) · id_fornecedor (FK → Fornecedor) · id_funcionario (FK → Funcionario, opcional)
* **Evento** — id_evento (PK) · id_cliente (FK → Cliente) · id_categoria (FK → Categoria)
* **Evento_Imagem** — id_imagem (PK) · id_evento (FK → Evento)
* **Ingresso** — id_ingresso (PK) · id_evento (FK → Evento)
* **Ingresso_Venda** — id_venda (PK) · id_ingresso (FK → Ingresso) · id_cliente (FK → Cliente)
* **Reserva** — id_reserva (PK) · id_evento (FK → Evento) · id_local (FK → Local)
* **Pagamento** — id_pagamento (PK) · id_reserva (FK → Reserva, opcional) · id_venda_ingresso (FK → Ingresso_Venda, opcional)
* **Avaliacao** — id_avaliacao (PK) · id_cliente (FK → Cliente) · id_local (FK → Local) · id_servico (FK → Servico)
* **Notificacao** — id_notificacao (PK) · id_usuario (FK → Usuario)
* **Reserva_Servico** — id_reserva_servico (PK) · id_reserva (FK → Reserva) · id_servico (FK → Servico)

## _Restrições de integridade *(UNIQUE E CHECK)*_

* **Usuario** — UNIQUE (email)
* **Cliente** — UNIQUE (cpf)
* **Fornecedor** — UNIQUE (cnpj)
* **Funcionario** — UNIQUE (email); UNIQUE (cpf_cnpj)
* **Categoria** — CHECK (id_categoria_pai <> id_categoria) — impede uma categoria ser pai dela mesma
* **Local** — CHECK (capacidade > 0) · CHECK (preco_diaria >= 0) · CHECK (quartos >= 0) · CHECK (banheiros >= 0) · CHECK (vagas_estacionamento >= 0) · CHECK (metragem > 0)
* **Local_Imagem** — CHECK (ordem >= 1); no máximo 10 registros por id_local, controlado em aplicação (RN14)
* **Servico** — CHECK (preco >= 0)
* **Evento** — CHECK (orcamento_estimado >= 0) · CHECK (data_hora_termino > data_hora_inicio)
* **Evento_Imagem** — no máximo 10 registros por id_evento, controlado em aplicação
* **Ingresso** — CHECK (quantidade_total > 0) · CHECK (quantidade_min_compra > 0) · CHECK (quantidade_max_compra >= quantidade_min_compra) · CHECK (data_hora_termino_vendas > data_hora_inicio_vendas) · CHECK (preco IS NULL quando tipo_ingresso = 'Gratuito' e preco > 0 quando tipo_ingresso = 'Pago')
* **Ingresso_Venda** — CHECK (quantidade > 0) · CHECK (valor_total >= 0)
* **Reserva** — CHECK (valor_total >= 0) · CHECK (data_hora_fim > data_hora_inicio)
* **Pagamento** — CHECK (valor > 0) · CHECK ((id_reserva IS NOT NULL AND id_venda_ingresso IS NULL) OR (id_reserva IS NULL AND id_venda_ingresso IS NOT NULL)) — exclusividade, mesmo padrão da RN09
* **Avaliacao** — CHECK (nota >= 1 AND nota <= 5)
* **Reserva_Servico** — CHECK (quantidade > 0) · CHECK (valor_contratado >= 0)