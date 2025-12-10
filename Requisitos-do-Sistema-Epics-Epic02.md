# EPIC 02 - GESTÃO DE COMPRAS

**US 2.1 – CRIAR REGISTRO DE COMPRA**

**Descrição:**
> Como um usuário<br>
> Quero registrar minhas compras<br>
> Para entender o impacto ambiental dos produtos adquiridos.<br>


**1. Critérios de Aceitação - Front**
* Validar os campos do formulário conforme os requisitos do sistema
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
> Para garantir informações ou atualizar detalhes da compra<br>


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

**US 2.4 – ECLUIR REGISTRO DE COMPRA**<br>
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


