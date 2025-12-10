# 10. Testes

Esta seção apresenta os testes realizados no sistema, com foco nos testes do backend. Os testes foram implementados com o objetivo de garantir o correto funcionamento da API, das regras de negócio e da persistência de dados.

---

## 10.1 Tipos de testes realizados

No backend foram utilizados os seguintes tipos de testes:

- **Testes unitários**  
  Aplicados principalmente na camada de service, utilizando mocks para simular dependências como repositórios, mappers e serviços auxiliares.

- **Testes de integração**  
  Aplicados nas camadas de controller e repository, validando o funcionamento real dos endpoints da API e da comunicação com o banco de dados.

- **Teste End-to-End (E2E)**  
  Aplicado no fluxo completo de criação de usuário, validando desde a requisição HTTP até a persistência real no banco de dados.

---

## 10.2 Testes de API (Camada de Controller)

Os testes de API foram realizados na camada de controllers utilizando:

- Simulação de requisições HTTP;
- Autenticação simulada com usuários mockados;
- Verificação de status HTTP;
- Validação do corpo das respostas;
- Testes de cenários de sucesso e erro.

Foram testados, entre outros:

- Criação de registros;
- Listagem de dados;
- Atualização;
- Exclusão.

Esses testes garantem que os endpoints estejam corretamente integrados com a camada de service e respeitem as regras de autenticação e validação.

---

## 10.3 Testes da camada de service

Os testes da camada de service foram do tipo **unitário**, utilizando mocks para:

- Repositórios;
- Mappers;
- Serviço de usuário autenticado.

Esses testes validam principalmente:

- Regras de negócio;
- Tratamento de exceções;
- Validação de dados;
- Cálculos de métricas do sistema.

---

## 10.4 Testes da camada de repository

A camada de repository foi testada utilizando testes de persistência com banco em ambiente controlado, validando:

- Criação de registros;
- Restrições de integridade;
- Busca por identificador;
- Remoção de dados.

Esses testes garantem a consistência dos dados e o correto funcionamento das consultas ao banco.

---

## 10.5 Teste End-to-End (E2E)

Foi implementado um teste **End-to-End (E2E)** para validar o fluxo completo de **criação de usuário**, desde a requisição HTTP até a persistência real no banco de dados.

Esse teste utiliza:

- **Spring Boot em ambiente real**
- **Porta aleatória**
- **Banco de dados exclusivo para testes**
- **Perfil de aplicação separado (`application-it`)**

Para viabilizar esse teste, foi criado um **segundo container Docker exclusivo para ambiente de testes**, garantindo isolamento total do banco de produção.

Com isso, é possível validar:

- Criação real de usuário;
- Retorno correto da API;
- Geração correta de token;
- Persistência real no banco de dados de testes.

---

## 10.6 Cobertura de testes
**Visão Geral da Cobertura (Jacoco - Projeto Completo)**
![jacoco todos os testes](https://github.com/user-attachments/assets/b8f44420-fa1d-480d-ad86-9e1913cdbad5)

**Cobertura de Testes - Controllers**
![jacoco teste controler](https://github.com/user-attachments/assets/b961672f-159f-424f-8a31-0c740feb27ee)

**Cobertura de Testes - Services**
![jacoco teste service](https://github.com/user-attachments/assets/e5fe46fc-bedd-47bf-b6fb-0144183fc515)

**Resumo da Execução dos Testes (Maven Build)**
![spring todos os testes](https://github.com/user-attachments/assets/a96ee1fa-2bbb-4ff7-b0b5-34645309073c)

---

## 10.7 Testes de frontend

---


