# 11. Implantação

Este capítulo descreve o processo de implantação do sistema, apresentando as instruções para execução do backend, frontend, configuração das variáveis de ambiente e utilização do Docker.

---

## 11.1 Implantação do backend

Esta seção apresenta as instruções completas para clonar, configurar e executar a API do projeto em ambiente local.

---

### 11.1.1 Pré-requisitos

Antes de iniciar a execução do backend, é necessário ter as seguintes ferramentas instaladas:

- **Git**
- **JDK 21 (Java Development Kit)**  
- **Docker**  
- **Docker**  
- **Chave de API da OpenAI (opcional, para uso do assistente virtual)**

---

### 11.1.2 Clonagem do Repositório

No terminal, execute:

```bash
git clone https://github.com/MiguellAlvess/ecotrack-api.git  
```
Depois, entre no diretório do projeto:

```bash
cd ecotrack-api  
```

---

### 11.1.3 Execução do banco de dados com Docker

O banco de dados PostgreSQL é executado via Docker Compose. Para iniciá-lo, utilize:

```bash
docker-compose up -d  
```

Este comando irá:

- Baixar a imagem do PostgreSQL, caso não exista localmente;
- Criar e iniciar o contêiner automaticamente;
- Disponibilizar o banco para uso do backend.

Para verificar se o contêiner está ativo:

```bash
docker ps  
```

---

### 11.1.4 Configuração das variáveis de ambiente

Para utilização do assistente virtual com a OpenAI, é necessário configurar a seguinte variável de ambiente:

`OPENAI_API_KEY`

No Linux/macOS:

```bash
export OPENAI_API_KEY="sua-chave-aqui"
```

No Windows (PowerShell):

```bash
$env:OPENAI_API_KEY="sua-chave-aqui"
```

Caso essa variável não seja configurada, a aplicação irá funcionar normalmente, porém as rotas relacionadas ao assistente virtual retornarão erro.

---

### 11.1.5 Execução da aplicação backend

Para iniciar a aplicação backend, é necessário estar na raiz do projeto e executar o seguinte comando:

```bash
mvn spring-boot:run  
```

Após a inicialização, a aplicação estará disponível no endereço:

`http://localhost:8080`

---

### 11.1.6 Execução dos testes da aplicação

Para executar a suíte de testes automatizados do backend, utilize o comando:

```bash
mvn test  
```

Esse comando irá:

- Compilar a aplicação;
- Executar todos os testes configurados no projeto;
- Exibir no terminal o resultado da execução.

### 11.1.7 Documentação da API (Swagger)

A documentação interativa da API pode ser acessada em:

`http://localhost:8080/swagger-ui.html` 

Nesta interface é possível:

- Visualizar todas as rotas;
- Testar requisições diretamente;
- Visualizar os modelos de dados.

Para visualizar exemplos reais de requisições, respostas e erros retornados pela API, acesse a página:

[Documentação dos Endpoints (Exemplos e Retornos – Swagger)](Documenta%C3%A7%C3%A3o-da-API-%28Endpoints%2C-Exemplos-e-Erros%29)

---

## 11.2 Implantação do Frontend

Esta seção apresenta as instruções para execução do frontend em ambiente local.

---

### 11.2.1 Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- **Node.js versão 20 ou superior** 
- **npm** 
- **Git**  

---

### 11.2.2 Clonagem do repositório

```bash
git clone https://github.com/seu-usuario/recyclemetrics-frontend.git  
```

Depois, entre no diretório do projeto:
```bash
cd recyclemetrics-frontend  
```
---

### 11.2.3 Instalação das dependências

```bash
npm install  
```

---

### 11.2.4 Execução do frontend

```bash
npm run dev  
```

Após a execução, o sistema estará disponível em:


`http://localhost:5173` 

---
