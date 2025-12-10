As epics representam grandes blocos de funcionalidades do sistema. Cada epic agrupa requisitos e user stories(descrição e critérios de aceitação) que fazem parte de um mesmo objetivo geral.

Cada epic descreve um conjunto de funcionalidades relacionadas, facilitando planejamento e organização do projeto

- EPIC 01 - Gestão de Usuários
- EPIC 02 - Gestão de Compras
- EPIC 03 - Gestão de Resíduos
- EPIC 04 - Dashboard
- EPIC 05 - Chat

***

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

