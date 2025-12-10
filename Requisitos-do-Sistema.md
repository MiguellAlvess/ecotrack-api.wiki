# 5. Requisitos do Sistema

Este capítulo descreve os **requisitos funcionais** e **não funcionais** do sistema **RecycleMetrics**, definindo tanto as funcionalidades que o sistema deve oferecer quanto as restrições técnicas e de qualidade necessárias para seu funcionamento adequado.

---

## 5.1 Requisitos Funcionais

Os requisitos funcionais especificam as ações que o sistema deve ser capaz de executar. O RecycleMetrics deve permitir que o usuário:

- Realizar o **cadastro de usuário** no sistema;
- Realizar **login** por meio de autenticação segura;
- **Cadastrar compras**, informando produto, quantidade e tipo de material;
- **Cadastrar descartes**, informando produto, quantidade, tipo de material e destino;
- **Editar e excluir** registros de compras e descartes;
- **Visualizar o dashboard**, contendo métricas relacionadas às compras e aos descartes;
- **Visualizar a porcentagem de reciclagem**, com base nos descartes registrados;
- **Acessar apenas seus próprios dados**, garantindo privacidade;
- **Interagir com o assistente virtual com inteligência artificial**;
- **Receber orientações sobre sustentabilidade, reciclagem e descarte correto** por meio da IA;
- Navegar pelo sistema por meio de uma **interface simples, clara e intuitiva**.

Para ver o agrupamento dos requisitos em funcionalidades maiores(epics), consulte a página de [EPICS](Requisitos do Sistema/EPICS).
---

## 5.2 Requisitos Não Funcionais

Os requisitos não funcionais definem as **características de qualidade**, **restrições técnicas**, **desempenho**, **segurança** e **tecnologias** utilizadas no sistema.

---

### 5.2.1 Segurança

- O sistema deve utilizar **autenticação baseada em JWT (JSON Web Token)**;
- As rotas protegidas devem ser acessadas **apenas por usuários autenticados**;
- As senhas devem ser armazenadas de forma **criptografada**;
- O usuário deve ter acesso **apenas aos seus próprios dados**.

---

### 5.2.2 Desempenho

- O sistema deve responder às requisições em **tempo adequado ao uso em tempo real**;
- O dashboard deve apresentar as métricas de forma **rápida e eficiente**;
- As operações de cadastro, edição e exclusão devem ocorrer sem atrasos perceptíveis.

---

### 5.2.3 Usabilidade

- A interface deve ser **simples, intuitiva e acessível**;
- Os formulários devem possuir **validação de campos em tempo real**;
- As mensagens de erro e sucesso devem ser **claras ao usuário**.

---

### 5.2.4 Responsividade

- O sistema deve ser **responsivo**, adaptando-se a diferentes tamanhos de tela;
- O frontend deve funcionar corretamente em **dispositivos móveis, tablets e desktops**.

---

### 5.2.5 Tecnologias do back-end

- Linguagem/Framework: **Java 21 com Spring Boot**;
- Persistência de dados: **Spring Data JPA**;
- Banco de Dados: **PostgreSQL**;
- Autenticação: **JWT (JSON Web Token)**;
- Segurança: **Spring Security**;
- Documentação: **Swagger**.

---

### 5.2.6 Tecnologias do front-end

- Linguagem/Biblioteca: **TypeScript e React**;
- Gerenciamento de dados e requisições: **React Query**;
- Biblioteca de componentes: **Shadcn/UI**;
- Estilização: **TailwindCSS**;
- Formulários e validações: **React Hook Form e zod**.

---

### 5.2.7 Integração com Inteligência Artificial

- O sistema deve ser integrado a um serviço de **inteligência artificial**;
- A comunicação com a IA ocorre por meio de **API no backend com Spring Boot**;
- A IA deve responder exclusivamente a perguntas relacionadas ao **tema sustentabilidade**.

---
