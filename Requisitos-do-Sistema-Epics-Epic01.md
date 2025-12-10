# EPIC 01 - GESTÃO DE USUÁRIO
### ## US 1.1 – CRIAR CONTA NO SISTEMA 
**Descrição:**
_Como um novo usuário_
_Quero me cadastrar no RecycleMetrics_
_Para acessar as funcionalidades da aplicação _

_Dado que estou na tela de cadastro_
_Quando eu informar nome, e-mail válido e senha válida_
_E clicar em criar conta_
_Então minha conta deve ser criada_
_E eu devo ser redirecionado para o meu dashaboard sem dados_

1. Critérios de Aceitação - Front
* Exibir mensagens claras de erro para:
* E-mail inválido
* Senha menor que o número necessário de caracteres
* Senha e confirmação de senha que não conferem
* E-mail já cadastrado 
Após cadastro bem-sucedido, usuário deve ser autenticado automaticamente e redirecionada para o dashboard


2. Critérios de Aceitação - Back
* Validar formato de e-mail e verificar duplicidade no banco para o e-mail
* Validar senha conforme política definida.
* Criar registro do usuário no banco.
* Retornar token de autenticação (JWT) no sucesso.
* Retornar erros padronizados:
 * Status code 409 para e-mail já cadastrado
 * Status code 400: para campos inválidos