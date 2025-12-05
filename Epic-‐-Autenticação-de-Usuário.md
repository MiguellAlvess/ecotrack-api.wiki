# EPIC: Autenticação de Usuário
Esta epic cobre o fluxo de autenticação no sistema, incluindo Login e Criação de Conta

## US01
### **Título:** Validação de Credenciais e Geração de Token
### **Descrição:**
Como usuário registrado, quero realizar login com minhas credenciais (e-mail e senha) para que eu possa acessar as funcionalidades da aplicação.

### **Critérios de Aceitação**
* O endpoint POST api/users/auth/login deve receber o e-mail e senha no corpo da requisição (JSON)
* Em caso de credenciais inválidas, o sistema deve retornar um erro 
* Em caso de sucesso, o sistema deve retornar HTTP 200 e um objeto JSON com o acess_token(JWT) com tempo de expiração de 1 dia
* O token deve conter a id do usuário


## US02
### **Título:** Criação de Novo Usuário 
### **Descrição:**
Como usuário não cadastrado, quero acessar uma tela de cadastro e preencher com meus dados pessoais (username, e-mail, password) para que eu possa criar um conta e ser redirecionado para a página do meu perfil.

### **Critérios de Aceitação**
* O endpoint POST api/users/auth/register deve receber os seguintes campos obrigatórios: username, e-mail e senha no corpo da requisição (JSON)
* O sistema deve validar se o e-mail já está cadastrado
* O sistema deve validar se a senha possui no mínimo 8 caracteres
* A senha deve ser armazenada usando bcrypt
* Em caso de sucesso, o sistema deve retornar HTTP 201 Created e um objeto JSON com o acess_token(JWT) com tempo de expiração de 1 dia e seu user_id, username e e-mail.
* Em caso de falha (e-mail duplicado, formato inválido) deve retornar http Bad Request com uma mensagem clara de erro ("E-mail já cadastrado", "formato de e-mail inválido" ou "Senha deve ter no mínimo 8 caracteres")