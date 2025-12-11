# 9. Implementação

Este capítulo descreve como o sistema foi implementado na prática, abordando as tecnologias utilizadas, a organização do código no frontend e backend, bem como os principais padrões adotados no desenvolvimento.

---

## 9.1 Tecnologias utilizadas

### Frontend

- React
- TypeScript
- React Query
- React Hook Form
- Zod
- TailwindCSS
- Shadcn/UI
- Axios
- React Router DOM

### Backend

- Java
- Spring Boot
- Spring Data JPA
- Spring Security
- JWT
- PostgreSQL
- Spring AI
- OpenAI API

### Infraestrutura

- Docker

- Docker Compose

- Render (deploy do backend)

- Vercel (deploy do frontend)

- Neon (PostgreSQL serverless em produção)

- GitHub Actions (pipelines de CI/CD)

### Padronização e qualidade de código

No frontend foram utilizadas ferramentas voltadas para padronização do código e melhoria da experiência de desenvolvimento:

- Prettier
- ESLint
- Husky
- Lint-staged
- Commitlint
- EditorConfig

Essas ferramentas garantem padronização automática de código, validação antes dos commits e maior qualidade no versionamento.

---

## 9.2 Organização do código no frontend

A estrutura do frontend foi organizada de forma modular, visando separação de responsabilidades, reutilização de código e fácil manutenção.

### Estrutura geral

- `api/`
  - `services/` → Service Layer (comunicação com API)
  - `hooks/` → Hooks de queries e mutations com React Query

- `components/`
  - `ui/` → Componentes do Shadcn/UI
  - Demais arquivos → Componentes customizados da aplicação

- `context/`
  - Contém o contexto de autenticação (`AuthContext`)

- `pages/`
  - Páginas principais da aplicação

- `routes/`
  - Contém o controle de rotas privadas com autenticação (`PrivateRoute`)

- `forms/`
  - `hooks/` → Hooks de formulários
  - `schemas/` → Schemas de validação com Zod

- `helpers/`
  - Funções utilitárias do sistema

- `hooks/`
  - Hooks auxiliares (ex: controle da sidebar)

- `constants/`
  - Constantes globais da aplicação

Essa organização permite manter o frontend bem estruturado, com fluxo claro entre:
  
Componente → Form Hook → Mutation Hook → Service → API

---

## 9.3 Organização do código no backend

O backend também foi estruturado em camadas bem definidas dentro do padrão do Spring Boot.

### Estrutura geral

- `config/`
  - Configurações gerais da aplicação

- `controller/`
  - Camada responsável por receber as requisições HTTP, validar os dados de entrada e encaminhar as solicitações para a camada de service.

- `dto/`
  - Objetos de transferência de dados utilizados para controlar e filtrar as informações enviadas e recebidas pelo sistema, evitando a exposição de dados 
    sensíveis (como senhas) e definindo exatamente quais campos são trafegados entre frontend e backend.

- `domain/`
  - `entity/` → Entidades do sistema
  - `enums/` → Enumerações

- `mapper/` 
   - Conversão entre Entity e DTO

- `repository/`
  - Interfaces JPA para acesso ao banco

- `service/`
  - Camada de regras de negócio

- `resources/`
  - Arquivo de configuração da aplicação

- `test/`
  - Arquivo de testes da aplicação
---

## 9.4 Padrões adotados no desenvolvimento

Durante a implementação do projeto, foram adotados os seguintes padrões:

- Arquitetura em camadas (Controller, Service, Repository e Domain)
- Service Layer no frontend para centralizar chamadas HTTP
- Uso de DTOs no backend para comunicação com a API
- Validação de dados com Zod no frontend
- Autenticação via JWT
- Rotas protegidas com React Router e Context API
- Padronização do banco com PostgreSQL via Docker Compose
- Organização modular do código
- Separação entre rotas públicas e privadas

### Padrão de commits

O versionamento do projeto seguiu o padrão de **Conventional Commits**, tanto no frontend quanto no backend, utilizando prefixos como:

- `feat`
- `test`
- `fix`
- `chore`
- `refactor`
- `docs`

Esse padrão facilita o entendimento do histórico de commits e a manutenção do projeto.

### Padrão de branches

As branches eram criadas a partir de uma issue previamente registrada. O nome da branch seguia o seguinte padrão:

`<prefixo>/<numero-da-issue>/<descricao-da-tarefa>`

Exemplo:

`feature/12/criar-tela-de-login`

Esse fluxo garantiu maior organização, rastreabilidade das tarefas e controle do desenvolvimento.

### WorkFlow
O workflow de desenvolvimento adotado segue um fluxo ilustrado na figura abaixo. 
<img width="656" height="533" alt="image" src="https://github.com/user-attachments/assets/669284f5-4c80-4b4f-9fce-33684886d89a" />

Esse modelo proporciona redução de riscos de bugs, incentiva boas práticas como versionamento adequado e revisão colaborativa, além de garantir que apenas código validado e estável chegue ao ambiente principal do projeto(main).

---

## 9.5 Considerações sobre a implementação

A implementação foi realizada com foco em:

- Código limpo e organizado
- Separação de responsabilidades
- Segurança na autenticação
- Facilidade de manutenção
- Padronização do ambiente de desenvolvimento
- Padronização do versionamento do código

Essa abordagem garante que o sistema seja estável, escalável e preparado para futuras evoluções.
