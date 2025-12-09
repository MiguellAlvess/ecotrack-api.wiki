# 10. Testes

Esta seção apresenta os testes realizados no sistema, com foco nos testes do backend. Os testes foram implementados com o objetivo de garantir o correto funcionamento da API, das regras de negócio e da persistência de dados.

---

## 10.1 Tipos de testes realizados

No backend foram utilizados dois tipos principais de testes:

- **Testes unitários**  
  Aplicados principalmente na camada de service, com uso de mocks para simular dependências como repositórios e serviços auxiliares.

- **Testes de integração**  
  Aplicados nas camadas de controller e repository, validando o funcionamento real dos endpoints da API e da comunicação com o banco de dados.

---

## 10.2 Testes de API 

Os testes de API foram realizados na camada de controllers utilizando:

- MockMvc para simulação de requisições HTTP;
- Autenticação simulada com usuários mockados;
- Validação de status HTTP, corpo das respostas e regras de acesso.

Foram testados, entre outros:

- Criação de registros;
- Listagem de dados;
- Atualização;
- Exclusão;

---


## 10.2 Testes da camada de controller (API)

Os testes da camada de controller validam diretamente os endpoints da API REST. Para isso, foram utilizados recursos como:

- Simulação de requisições HTTP;
- Autenticação simulada com usuários mockados;
- Verificação de status HTTP;
- Validação do corpo das respostas;
- Testes de cenários de sucesso e erro.

---

## 10.3 Testes da camada de service

Os testes da camada de service foram do tipo **unitário**, utilizando mocks para:

- Repositórios;
- Mappers;
- Serviço de usuário autenticado.

Esses testes validam:

- Regras de negócio;
- Tratamento de exceções;
- Validação de dados;
- Cálculos de métricas.

---

## 10.4 Testes da camada de repository

A camada de repository foi testada utilizando testes de persistência com banco em ambiente controlado, validando:

- Criação de registros;
- Restrições de integridade;
- Busca por identificador;
- Remoção de dados.

---

## 10.6 Cobertura de testes

---

## 10.5 Testes de frontend


---



