# _**Regras de negócios e cardinalidades**_

## _Relacionamentos e suas cardinalidades_

* **Usuario e Cliente — 1:1** — Cada conta de usuário do tipo cliente pertence a apenas um cliente cadastrado, e um cliente cadastrado possui apenas uma conta de usuário para login.
* **Usuario e Fornecedor — 1:1** — Uma conta de usuário do tipo fornecedor pertence a apenas um parceiro cadastrado, e um fornecedor possui apenas um acesso ao sistema.
* **Usuario e Administrador — 1:1** — Uma conta de usuário do tipo administrador pertence a apenas um administrador, e vice-versa.
* **Fornecedor e Funcionario — 1:N** — Uma empresa (fornecedor) pode cadastrar vários profissionais em seu quadro (decoradores, buffet, fotógrafos), mas cada profissional pertence a apenas uma empresa.
* **Fornecedor e Local — 1:N** — m fornecedor pode cadastrar e administrar mais de um espaço para locação, mas cada local pertence a exatamente um fornecedor proprietário.
* **Fornecedor e Servico — 1:N** — Um único fornecedor pode oferecer e cadastrar vários serviços diferentes em seu catálogo, mas cada serviço cadastrado pertence a apenas um fornecedor.
* **Funcionario e Servico — 1:N** — Um funcionário pode estar responsável por vários serviços cadastrados por sua empresa, mas um serviço tem no máximo um funcionário responsável.
* **Categoria e Categoria — 1:N** — Uma categoria "pai" (ex: Social) pode ter várias subcategorias (Casamento, Aniversário, Bodas, Chá de bebê, Formatura), mas cada subcategoria pertence a apenas uma categoria pai.
* **Categoria e Evento — 1:N** — Uma subcategoria pode classificar vários eventos, mas cada evento pertence a exatamente uma subcategoria.
* **Local e Categoria — N:N** — Um local pode se enquadrar em várias categorias de evento ao mesmo tempo (ex: aceita casamentos, aniversários e eventos culturais), e uma categoria agrupa vários locais diferentes.
* **Cliente e Evento — 1:N** — Um cliente pode planejar e cadastrar vários eventos no sistema (ex: um casamento e depois um aniversário), mas cada evento pertence a apenas um cliente dono.
* **Evento e Evento_Imagem — 1:N** — Um evento pode ter até 10 fotos cadastradas, cada foto pertence a um único evento.
* **Local e Local_Imagem — 1:N** — Um local pode ter várias fotos cadastradas, cada foto pertence a um único local.
* **Evento e Ingresso — 1:N** — Um evento pode ter vários tipos de ingresso configurados.
* **Ingresso e Ingresso_Venda — 1:N** — Um tipo de ingresso pode ser vendido várias vezes (a diferentes compradores, respeitando o limite de quantidade), mas cada venda se refere a um único tipo de ingresso.
* **Cliente e Ingresso_Venda — 1:N** — Um cliente pode comprar ingressos para vários eventos diferentes, mas cada registro de compra pertence a um único cliente comprador.
* **Evento e Reserva — 1:N** — Um evento pode possuir várias reservas contratadas (ex: reserva do espaço e reserva do buffet), mas cada uma dessas reservas está vinculada a apenas um evento específico.
* **Reserva e Pagamento — 1:N** — Uma reserva pode ter seus pagamentos parcelados em várias vezes, gerando mais de um registro de transação, mas cada pagamento pertence a uma única reserva.
* **Ingresso_Venda e Pagamento — 1:N** — Uma compra de ingresso pode ser paga em mais de uma transação (ex: estorno parcial + novo pagamento), mas cada pagamento individual está ligado a apenas uma compra.
* **Cliente e Avaliacao — 1:N** — Um cliente pode enviar várias avaliações de locais ou serviços diferentes pós-evento, mas cada avaliação individual é escrita por um único cliente.
* **Local e Avaliacao — 1:N** — Um local de eventos pode receber diversas avaliações de clientes diferentes, mas cada avaliação registrada aponta para apenas um local específico.
* **Servico e Avaliacao — 1:N** — Um serviço pode receber várias avaliações ao longo do tempo, mas cada comentário de avaliação se refere a apenas um serviço específico.
* **Usuario e Notificacao — 1:N** — Um usuário pode receber diversas notificações do sistema (alertas, lembretes), mas cada notificação enviada é direcionada para apenas um usuário específico.
* **Reserva e Servico — N:N** — Uma reserva de evento pode contratar vários serviços diferentes (buffet, decoração, fotografia), e um mesmo serviço de catálogo pode ser contratado em várias reservas distintas ao longo do tempo. Como não há dependência funcional direta entre as duas entidades, a relação N:N é resolvida através da entidade associativa Reserva_Servico, que também carrega atributos próprios da associação (quantidade, valor_contratado no momento da contratação).

## _Regras de negócios_

* RN01 - Unicidade de Cadastro: Não podem existir dois usuários cadastrados com o mesmo e-mail no sistema.
* RN02 - Vínculo de Conta: Um cliente ou fornecedor só pode ser cadastrado no sistema se estiver associado a um usuário de login previamente ativo.
* RN03 - Orçamento Dinâmico: O orçamento estimado de um evento deve ser a soma exata de todos os serviços e locais adicionados ao pacote daquele evento.
* RN04 - Conflito de Agenda (Disponibilidade): Um local ou serviço de fornecedor não pode ser reservado para mais de um evento na mesma data.
* RN05 - Status de Reserva: Toda nova reserva deve iniciar com o status "Pendente" and só mudar para "Confirmado" após o registro do pagamento correspondente.
* RN06 - Histórico de Pagamentos: O valor total registrado em pagamentos não pode ultrapassar o valor total acordado na reserva.
* RN07 - Avaliação Pós-Evento: Um cliente só pode avaliar e comentar sobre um local ou serviço se a data do evento correspondente já tiver passado e a reserva estiver com status "Concluído".
* RN08 - Regra de Cancelamento: O cancelamento de uma reserva altera o status da reserva para "Cancelado" e libera automaticamente as datas do local e dos serviços associados para novas buscas.
* RN09 - Exclusividade da Avaliação: Cada avaliação deve referenciar exatamente um alvo — ou um local (id_local preenchido e id_servico nulo), ou um serviço (id_servico preenchido e id_local nulo) — nunca os dois ao mesmo tempo, nem nenhum dos dois.
* **RN10 — Limite de Estoque de Ingresso**: a soma das quantidades de todas as Ingresso_Venda de um mesmo Ingresso não pode ultrapassar o `quantidade_total` definido para aquele tipo de ingresso.
* **RN11 — Janela de Vendas**: um Ingresso só pode ser vendido (gerar Ingresso_Venda) se a data/hora da compra estiver entre `data_hora_inicio_vendas` e `data_hora_termino_vendas`.
* **RN12 — Limite por Compra**: a `quantidade` de uma Ingresso_Venda deve respeitar o intervalo `quantidade_min_compra` e `quantidade_max_compra` definido no Ingresso correspondente.
* **RN13 — Vínculo do Local**: todo Local só pode ser cadastrado por um usuário do tipo Fornecedor (o "proprietário" do protótipo é, na prática, um Fornecedor com dados bancários próprios para receber os pagamentos das reservas).
* **RN14 — Limite de Imagens**: um Evento não pode ter mais que 10 registros em Evento_Imagem (regra vista no próprio formulário: "Imagens do evento — limite de 10 fotos").
* **RN15 — Exclusividade do Pagamento**: assim como a Avaliacao (RN09), todo Pagamento deve referenciar exatamente uma origem — ou uma Reserva (id_reserva preenchido e id_venda_ingresso nulo), ou uma Ingresso_Venda (id_venda_ingresso preenchido e id_reserva nulo) — nunca as duas, nem nenhuma.
* **RN16 — Categoria Hierárquica**: uma Categoria com `id_categoria_pai` nulo é considerada "tipo de evento" (nível 1, ex: Social, Corporativo, Religioso); uma Categoria com `id_categoria_pai` preenchido é uma "subcategoria" (nível 2, ex: Casamento, Aniversário). O Evento sempre referencia uma subcategoria (nível 2), nunca um tipo de nível 1 diretamente.
* **RN17 — Escopo do Funcionário**: um Funcionario só pode ser vinculado como responsável (`id_funcionario`) a um Servico se ambos pertencerem ao mesmo Fornecedor.
* **RN18 — Acesso do Administrador**: contas do tipo Administrador não realizam reservas, avaliações ou compras de ingresso — seu acesso é restrito a leitura/gestão de dados gerais da plataforma (usuários, fornecedores, denúncias, relatórios)
