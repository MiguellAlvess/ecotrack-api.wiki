# 7. Arquitetura e Design do Software

Este capítulo apresenta a arquitetura geral do projeto, descrevendo a organização do frontend, backend, banco de dados, API REST e a integração com a Inteligência Artificial. Também são apresentados os principais fluxos de funcionamento do sistema.

---

## 7.1 Visão geral da arquitetura

O sistema segue uma arquitetura de aplicação **web em camadas**, com separação clara de responsabilidades entre:

- Frontend (interface com o usuário);
- Backend (processamento e regras de negócio);
- Banco de dados (persistência das informações);
- Serviço de Inteligência Artificial;
- Camada de autenticação baseada em JWT.

De forma geral, o funcionamento ocorre da seguinte maneira:

1. O usuário interage com o frontend;
2. O frontend envia requisições para a API REST;
3. O backend processa as regras de negócio;
4. O backend acessa o banco de dados quando necessário;
5. Quando há interação com IA, o backend envia a pergunta para a OpenAI;
6. O backend devolve a resposta ao frontend;
7. O frontend exibe as informações ao usuário.

<img width="956" height="570" alt="image" src="https://github.com/user-attachments/assets/f9ad9821-6122-4d2d-8bce-e04d3b6efc8f" />

---

## 7.2 Arquitetura do backend

O backend foi desenvolvido utilizando **Java com Spring Boot**, seguindo uma arquitetura em camadas que garante organização, escalabilidade e fácil manutenção.

As principais camadas são:

- **Controller:** responsável por receber as requisições HTTP, validar dados de entrada e retornar respostas ao cliente;
- **Domain:** responsável pelas entidades do sistema
- **Service:** responsável pela aplicação das regras de negócio do sistema;
- **Repository:** responsável pela comunicação com o banco de dados por meio do Spring Data JPA;

### Principais tecnologias utilizadas no backend

- Java  
- Spring Boot  
- Spring Data JPA  
- Spring Security  
- PostgreSQL  
- JWT  
- Spring AI  
- OpenAI API  


### Exemplo de fluxo de rota no backend (atualização de usuário)

<img width="901" height="583" alt="image" src="https://github.com/user-attachments/assets/aae0408a-1c9c-43ae-bd09-0dcfdf73a9a7" />

O fluxo de atualização de um usuário ocorre da seguinte forma:

1. O usuário acessa a tela de perfil no frontend;
2. O usuário altera seus dados (nome, e-mail e/ou senha);
3. O frontend envia uma requisição `PATCH /api/users/{userId}`;
4. O **UserController** recebe a requisição;
5. Os dados recebidos são validados;
6. O **UserService** executa as regras de negócio;
7. Caso a senha seja alterada, ela é criptografada antes de ser salva;
8. O sistema verifica se o novo e-mail já está em uso por outro usuário;
9. O **UserRepository** atualiza os dados do usuário no banco de dados;
10. O banco de dados persiste as alterações;
11. O backend retorna `200 OK` indicando que os dados foram atualizados com sucesso;
12. O frontend atualiza as informações na interface do usuário.

---

## 7.3 Arquitetura do Frontend

O frontend foi desenvolvido utilizando **React com TypeScript**, adotando uma arquitetura baseada em componentes reutilizáveis, organização por páginas, hooks e camada de serviços.

### Principais tecnologias e bibliotecas utilizadas

- React + TypeScript  
- React Query  
- React Hook Form + Zod 
- Shadcn/UI  
- TailwindCSS  

---

### Service Layer 

A aplicação conta com uma **Service Layer**, responsável por centralizar todas as chamadas à API. Essa camada abstrai o acesso HTTP, garantindo organização, reaproveitamento de código e facilidade de manutenção.

Cada entidade do sistema possui um service específico, como por exemplo:

- `UserService`
- `PurchaseService`
- `DisposalService`
- `VirtualAssistantService`

Esses services utilizam uma instância de cliente HTTP configurada com autenticação (`protectedApi`), permitindo que o token JWT seja enviado automaticamente no header das requisições. Se for o caso da rota não precisar de autenticação é utilizada a instância `publicApi`.

---

### Hooks Queries e Mutations (React Query)

O acesso aos serviços é feito por meio de hooks personalizados, construídos com o **React Query**, responsáveis por:

- Buscar dados (`useQuery`);
- Criar registros (`useMutation`);
- Atualizar registros;
- Remover registros;
- Manter o cache sincronizado com o backend.

Exemplo de funcionamento:

- O hook chama uma função da Service Layer;
- Em caso de sucesso, invalida as queries relacionadas;
- O React Query automaticamente atualiza os dados na tela.

---

### Hooks de formulário (React Hook Form + Zod)

Os formulários do sistema são controlados por **hooks personalizados** criados com **React Hook Form** e validações feitas com **Zod**.  

Cada hook de formulário é responsável por:

- Criar e controlar os campos do formulário;
- Aplicar as validações automaticamente;
- Enviar os dados para os hooks de mutation (React Query);
- Tratar sucesso e erro da requisição.

O fluxo funciona da seguinte forma:

1. O componente utiliza um hook de formulário;
2. O hook cria o formulário com `useForm` e `zodResolver`;
3. Ao submeter, o hook chama um hook de mutation;
4. O hook de mutation chama a Service Layer;
5. A Service Layer envia a requisição para a API REST;
6. O backend retorna a resposta e a interface é atualizada.

---

### Contexto de autenticação (AuthContext)

Foi criado um context de autenticação utilizando a Context API do React, responsável por gerenciar o estado global do usuário logado e controlar o fluxo de autenticação da aplicação.

O `AuthContext` é responsável por:

- Armazenar os dados do usuário autenticado;
- Controlar o estado de inicialização da aplicação;
- Executar login, cadastro e logout;
- Gerenciar o token JWT no `localStorage`;
- Buscar automaticamente os dados do usuário ao recarregar a aplicação.

O funcionamento ocorre da seguinte forma:

1. Ao iniciar a aplicação, o sistema verifica se existe um token salvo no `localStorage`;
2. Caso exista, o frontend chama a rota `/me` para recuperar os dados do usuário;
3. Se o token for válido, o usuário é autenticado automaticamente;
4. No login ou cadastro, o token retornado pela API é salvo no navegador;
5. No logout, os dados do usuário e o token são removidos.

Esse controle garante:

- Persistência de sessão;
- Segurança no acesso às rotas protegidas;
- Experiência contínua para o usuário.

---

## 7.4 Fluxo de autenticação no sistema 

O RecycleMetrics utiliza autenticação baseada em **JWT (JSON Web Token)**.

O fluxo ocorre da seguinte forma:

1. O usuário realiza login pelo frontend;
2. O frontend envia e-mail e senha para `POST /api/auth/login`;
3. O backend valida as credenciais;
4. O backend gera um token JWT;
5. O token é retornado ao frontend;
6. O frontend armazena o token localmente;
7. Em cada requisição protegida, o token é enviado no header `Authorization`;
8. O backend valida o token antes de processar a requisição;
9. Caso o token seja inválido, a API retorna erro 401.

---

## 7.5 Arquitetura do Banco de Dados

O sistema utiliza o **PostgreSQL** como banco de dados relacional.

### Principais entidades do modelo de dados

- Usuário (User)  
- Compra (Purchase)  
- Descarte (Disposal)  

A persistência dos dados é realizada utilizando o **Spring Data JPA**, com:

- Mapeamento de entidades via anotações;
- Relacionamentos entre tabelas;
- Repositórios para operações de CRUD.

### Uso do Docker Compose no Banco de Dados

Para facilitar o ambiente de desenvolvimento e padronizar a configuração entre os integrantes da equipe, foi utilizado o **Docker Compose** para subir uma imagem do PostgreSQL em container.

Com essa abordagem, todos os desenvolvedores conseguem:

- Subir o banco de dados localmente de forma rápida;
- Utilizar a mesma versão do PostgreSQL;
- Evitar conflitos de configuração;
- Garantir padronização do ambiente.

---

## 7.6 Arquitetura da Inteligência Artificial

A funcionalidade de assistente virtual do RecycleMetrics foi construída utilizando:

- **Spring AI**
- **OpenAI API**

O fluxo de funcionamento ocorre da seguinte forma:

1. O usuário envia uma pergunta pelo frontend;
2. A pergunta é enviada ao backend;
3. O backend valida se a pergunta está dentro do escopo de sustentabilidade;
4. A pergunta é enviada para a OpenAI;
5. A resposta é retornada ao backend;
6. O backend devolve a resposta ao frontend;
7. O usuário visualiza a resposta no chat.

---
