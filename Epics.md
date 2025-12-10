As epics representam grandes blocos de funcionalidades do sistema. Cada epic agrupa requisitos em user stories(descrição e critérios de aceitação) que fazem parte de um mesmo objetivo geral.

- EPIC 01 - Gestão de Usuários
- EPIC 02 - Gestão de Compras
- EPIC 03 - Gestão de Resíduos
- EPIC 04 - Dashboard
- EPIC 05 - Chat


# EPIC 01 - GESTÃO DE USUÁRIO

**US 1.1 – CRIAR CONTA NO SISTEMA**

**Descrição:**
> Como um novo usuário<br>
> Quero me cadastrar no RecycleMetrics<br>
> Para acessar as funcionalidades da aplicação<br>
> Dado que estou na tela de cadastro<br>
> Quando eu informar nome, e-mail válido e senha válida<br>
> E clicar em criar conta<br>
> Então minha conta deve ser criada<br>
> E eu devo ser redirecionado para o meu dashboard sem dados<br>

**1. Critérios de Aceitação - Front**
* Exibir mensagens claras de erro para:
   * E-mail inválido
   * Senha menor que o número necessário de caracteres
   * Senha e confirmação de senha que não conferem
   * E-mail já cadastrado 
* Após cadastro bem-sucedido, usuário deve ser autenticado automaticamente e redirecionada para o dashboard


**2. Critérios de Aceitação - Back**
* Validar formato de e-mail e verificar duplicidade no banco para o e-mail
* Validar senha conforme política definida.
* Criar registro do usuário no banco.
* Retornar token de autenticação (JWT) no sucesso.
* Retornar erros padronizados:
    * Status code 409 para e-mail já cadastrado
    * Status code 400: para campos inválidos


***
**US 1.2 - LOGIN NO SISTEMA**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero fazer login na minha conta<br>
> Para acessar meus dados e registros pessoais.<br>

**1. Critérios de Aceitação - Front:**
* Validar dados do formulário antes do envio<br>
Em caso de erro:
    * Mostrar mensagem adequada (email não cadastrado, senha incorreta)
    * Armazenar token de autenticação recebido da API
* Redirecionar para o dashboard após sucesso

**2. Critérios de Aceitação – Back:**
* Autenticar usuário via e-mail e senha.
* Retornar token JWT válido e dados do usuário para serem exibidos no front
Retornar:
    * Status Code 401 quando credenciais forem inválidas
    * Status Code 400 quando payload estiver incorreto


***


**US 1.3 – ALTERAR DADOS DO USUÁRIO**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero alterar meus dados de cadastro<br>
> E quando clicar no botão “salvar alterações”<br>
> Gostaria de atualizar minhas informações pessoais<br>

1. **Critérios de Aceitação – Front:**
* Validar campos (nome, e-mail e senha) 
* Mostrar uma mensagem: “Usuário atualizado com sucesso”

2. **Critérios de Aceitação – Back:**
* Deve receber os dados atualizados pelo usuário
* Deve salvar dos dados atualizados no banco
* Retornar:
    * Status Code 200 e retornar o objeto do usuário alterado
    * Status Code 404 caso usuário não seja encontrado



# EPIC 02 - GESTÃO DE COMPRAS

**US 2.1 – CRIAR REGISTRO DE COMPRA**

**Descrição:**
> Como um usuário<br>
> Quero registrar minhas compras<br>
> Para entender o impacto ambiental dos produtos adquiridos.<br>


**1. Critérios de Aceitação - Front**
* Validar os campos do formulário conforme regras de negócio
* Exibir mensagens de erro relacionadas a validação do campo do formulário específico
* Caso aconteça algum erro retornar mensagem  “Erro ao adicionar a compra” 
* Caso todos os dados sejam válidos e a compra foi criada com sucesso retornar uma mensagem “Compra adicionada com sucesso”
* Atualizar lista de compras após sucesso.
* Atualizar os dados do dashboard após sucesso

**2. Critérios de Aceitação - Back**
* Validar os dados enviados conforme as regras de negócio
* Caso os dados sejam válidos o registro deve ser salvo ao usuário correspondente
* Os dados das métricas relacionados às compras deve ser atualizado.

* Retornar erros padronizados:
    * Status code 201 para compra criada com sucesso
    * Status code 400: caso o request tenha campos inválidos


***
**US 2.2 - ALTERAR REGISTRO DE COMPRA**<br>
**Descrição:**
> Como usuário<br>
> Quero alterar uma compra já registrada<br>
> Para garantir as informações corretas<br>


**1. Critérios de Aceitação - Front:**
* Ao clica no botão editar abrirá um modal com um formulário contendo os campos
* Os dados inseridos devem seguir os mesmos critérios de validação que os de criação
* Exibir mensagens de erro específicas abaixo dos campos que contém dados inválidos
* Caso a compra não seja atualizada com sucesso exibir mensagem: “Erro ao atualizar a compra”
* Em caso de sucesso, atualizar a tabela de compras e exibir a mensagem: “Compra atualizada com sucesso”

**2. Critérios de Aceitação – Back:**
* Validar os dados recebidos conforme regra de negócio
* Atualizar os dados da compra existente para o usuário autenticado
* Recalcular e atualizar métricas relacionadas às compras.
Retornar:
    * Status Code 200 quando a compra é atualizada com sucesso.
    * Status Code 400 se os dados enviados forem inválidos.
    * Status Code 404 se a compra não existir ou não pertencer ao usuário autenticado
    * Status Code 500 em caso de erro inesperado


***

**US 2.3 – LISTAR REGISTROS DE COMPRAS**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero visualizar minhas compras registradas<br>
> Para acompanhar meu histórico<br>

1. **Critérios de Aceitação – Front:**
* Deve exibir a lista de todas as compras cadastradas pelo usuário em uma tabela com os seguintes dados:
    * Nome do Produto
    * Quantidade
    * Tipo de material
    * Data da compra
    * Botão de Ações disponíveis: Alterar e Excluir
* A lista deve ser atualizada automaticamente após:
    * Criar uma compra
    * Atualizar uma compra
    * Excluir uma compra
* Caso o usuário não tenha compras cadastradas mostrar mensagem na tabela: "Nenhuma compra cadastrada"

2. **Critérios de Aceitação – Back:**
* Retornar a lista de compras pertencente ao usuário autenticado
* Caso o usuário não tenha compras cadastradas enviar uma lista vazia
* Retornar:
    * Status Code 200 e retornar a lista de compras.
    * Status Code 500 em caso de erro inesperado

***

**US 2.4 – EXCLUIR REGISTRO DE COMPRA**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero excluir uma compra registrada<br>
> Para remover itens que não fazem mais sentido no meu histórico<br>

1. **Critérios de Aceitação – Front:**
* Ao clicar no botão o registro é removido com sucesso da lista de compra e a mensagem: “Compra deletada com sucesso” é exibida.
* A listagem de registros de compra deve ser atualizada automaticamente após a exclusão 
* Caso o usuário não tenha compras cadastradas mostrar mensagem na tabela: "Nenhuma compra cadastrada"
* Os dados do dashboard devem ser atualizados

2. **Critérios de Aceitação – Back:**
* Validar que a compra existe no banco de dados e parte a esse usuário
* Remover o registro de compra do bd
* Atualizar as métricas relacionadas às compras após a exclusão

* Retornar:
    * Status Code 204 caso a exclusão do registro tenha sido efetivada
    * Status Code 404 se a compra não existir ou não pertencer ao usuário autenticado
    * Status Code 500 em caso de erro inesperado

# EPIC 03 - GESTÃO DE DESCARTES

**US 3.1 – CRIAR REGISTRO DE DESCARTE**

**Descrição:**
> Como um usuário<br>
> Quero registrar meus resíduos gerados<br>
> Para acompanhar o impacto das minhas ações de descarte.<br>


**1. Critérios de Aceitação - Front**
* Validar os campos do formulário conforme regras de negócio
* Exibir mensagens de erro relacionadas a validação do campo do formulário específico
* Caso aconteça algum erro retornar mensagem  “Erro ao adicionar descarte” 
* Caso todos os dados sejam válidos e o descarte foi criado com sucesso retornar uma mensagem “Descarte adicionado com sucesso”
* Atualizar lista de descartes e os dados do dashboard após sucesso.

**2. Critérios de Aceitação - Back**
* Validar os dados enviados conforme as regras de negócio
* Caso os dados sejam válidos o registro deve ser salvo ao usuário correspondente
* Os dados das métricas relacionados aos descartes devem ser atualizados.

* Retornar erros padronizados:
    * Status code 201 para resíduo criado com sucesso
    * Status code 400: caso o request tenha campos inválidos


***
**US 3.2 - ALTERAR REGISTRO DE DESCARTE**<br>
**Descrição:**
> Como usuário<br>
> Quero alterar um resíduo já registrado<br>
> Para garantir informações corretas no registro de descarte<br>


**1. Critérios de Aceitação - Front:**
* Ao clica no botão editar abrirá um modal lateral com um formulário contendo os campos
* Os dados inseridos devem seguir os mesmos critérios de validação conforme regra de negócio
* Exibir mensagens de erro específicas abaixo dos campos que contém dados inválidos
* Caso o registro de resíduo não seja atualizado com sucesso exibir mensagem: “Erro ao atualizar descarte”
* Em caso de sucesso, atualizar a tabela de resíduos e exibir a mensagem: “Descarte atualizado com sucesso”

**2. Critérios de Aceitação – Back:**
* Validar os dados recebidos conforme regra de negócio
* Atualizar os dados de resíduo existente para o usuário autenticado
* Recalcular e atualizar métricas relacionadas aos descartes.
Retornar:
    * Status Code 200 quando o resíduo é atualizado com sucesso.
    * Status Code 400 se os dados enviados forem inválidos.
    * Status Code 404 se o resíduo não existir ou não pertencer ao usuário autenticado
    * Status Code 500 em caso de erro inesperado


***


**US 2.3 – LISTAR REGISTROS DE DESCARTES**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero visualizar meus descartes registrados<br>
> Para acompanhar meu histórico<br>

1. **Critérios de Aceitação – Front:**
* Deve exibir a lista de todas aos descartes cadastrados pelo usuário em uma tabela com os seguintes dados:
    * Nome do Produto
    * Quantidade
    * Tipo de material
    * Destino
    * Data do descarte
    * Botão de Ações disponíveis: Alterar e Excluir
* A lista deve ser atualizada automaticamente após:
    * Criar um descarte
    * Atualizar um descarte
    * Excluir um descarte
* Caso o usuário não tenha descartes cadastrados mostrar mensagem na tabela: "Nenhuma descarte cadastrado"

2. **Critérios de Aceitação – Back:**
* Retornar a lista de resíduos pertencente ao usuário autenticado
* Caso o usuário não tenha resíduos cadastrados enviar uma lista vazia
* Retornar:
    * Status Code 200 e retornar a llista de resíduos.
    * Status Code 500 em caso de erro inesperado

***

**US 3.4 – EXCLUIR REGISTRO DE DESCARTE**<br>
**Descrição:**
> Como um usuário cadastrado<br>
> Quero excluir um descarte registrado<br>
> Para remover itens que não fazem mais sentido no meu histórico<br>

1. **Critérios de Aceitação – Front:**
* Ao clicar no botão o registro é removido com sucesso da lista de descartes e a mensagem: “Descarte deletado com sucesso” é exibida.
* A listagem de resíduos deve ser atualizada automaticamente após a exclusão 
* Caso o usuário não tenha descartes cadastrados mostrar mensagem na tabela: "Nenhum resíduo cadastrado"
* Os dados do dashboard devem ser atualizados

2. **Critérios de Aceitação – Back:**
* Validar que o registro de resíduo existe no banco de dados e pertence ao usuário
* Remover o registro de descarte do bd
* Atualizar as métricas relacionadas aos descartes após a exclusão

* Retornar:
    * Status Code 204 caso a exclusão do registro tenha sido efetivada
    * Status Code 404 se o registro de descarte não existe ou não pertence ao usuário autenticado
    * Status Code 500 em caso de erro inesperado

# EPIC 04 - DASHBOARD
**US 4.1 – VISUALIZAR DASHBOARD**
**Descrição:**<br>
> Como um usuário <br>
> Quero visualizar um dashboard com métricas atualizadas referentes as minhas compras e descartes<br>
> Para monitorar minha evolução nos últimos 30 dias e melhorar minha gestão das compras e descartes <br>

**1. Critérios de Aceitação – Front:**
* O dashboard deve carregar automaticamente ao acessar o sistema após login ou após criação da conta.
* Exibir cards com métricas principais:
    * Total de itens comprados 
    * Total de  itens descartados
    * Porcentagem de reciclagem (recicláveis, doados, compostagem)
    * Material mais descartado
* Exibir gráficos os gráficos:
    * Gráfico de barras verticais: Comparativo dos materiais das compras nos últimos 30 dias
    * Gráfico de barras horizontais: Comparativo dos destinos dos descartes mais frequentes nos últimos 30 dias
* Caso os dados não estejam disponíveis, exibir mensagem: “Você não possui registros cadastrados”
* Atualizar os dados sempre que o usuário:
    * Criar um registro de compra/descarte
    * Atualizar um registro de compra/descarte
    * Excluir um registro de compra/ descarte

**2. Critérios de Aceitação – Back:**
* Retornar dados consolidados do usuário no recorte de 30 dias:
   * Contagem total de itens comprados
   * Contagem total de itens descartes
   * Porcentual de itens reciclados (descartes destinados para reciclagem/doação/compostagem/ total de descartes totais)
   * Material mais descartado
   * Quantidade de itens comprados agrupados por tipo de material
   * Quantidade de itens descartados agrupados por destino

* Os dados devem estar atualizados com base nos registros presentes no banco
Retornar:
    * Status Code 200 caso quando as métricas forem consultadas com sucesso
    * Status Code 500 em caso de erro inesperado

