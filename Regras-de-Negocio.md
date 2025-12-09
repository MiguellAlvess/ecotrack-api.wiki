# 4. Regras de Negócio

Este capítulo apresenta as **regras de negócio** que definem os comportamentos, restrições e validações do sistema **RecycleMetrics**, garantindo a integridade das informações e o correto funcionamento das funcionalidades.

---

## 4.1 Regras relacionadas aos usuários

- O usuário **deve possuir um e-mail válido** para realizar o cadastro no sistema;
- O usuário **não poderá registrar uma conta com um e-mail já cadastrado**;
- A senha do usuário **deve possuir no mínimo 8 caracteres**;
- Cada usuário **tem acesso apenas aos seus próprios registros** de compras, descartes e métricas;
- Todos os campos obrigatórios dos formulários **devem ser devidamente preenchidos**.

---

## 4.2 Regras relacionadas às compras

- O usuário **não poderá registrar uma compra com data futura**;
- A quantidade informada em uma compra **não pode ser negativa ou igual a zero**;
- Toda compra registrada deve conter, obrigatoriamente:
  - Nome do produto;
  - Quantidade;
  - Tipo de material.
  - Data da compra

---

## 4.3 Regras relacionadas aos descartes

- Todo descarte **deve possuir obrigatoriamente um destino**;
- O usuário **não poderá registrar um descarte com data futura**;
- A quantidade informada em um descarte **não pode ser negativa ou igual a zero**;
- Todo descarte registrado deve conter, obrigatoriamente:
  - Nome do produto;
  - Quantidade;
  - Tipo de material (plástico, papel, metal, vidro ou não reciclavél;
  - Destino do descarte (reciclagem, rejeito, doação ou compostagem).
  - Data do descarte

---

## 4.4 Regras relacionadas aos indicadores e métricas

- A porcentagem de reciclagem **é baseada na quantidade total de descartes cujo destino seja reciclagem**;
- Compras **não entram no cálculo direto da porcentagem de reciclagem**, sendo utilizadas apenas para fins de controle de consumo;
- As métricas apresentadas no dashboard **devem refletir apenas os dados do usuário autenticado**.

---

## 4.5 Regras relacionadas ao assistente virtual

- O usuário **não poderá realizar perguntas ao assistente virtual fora do escopo de sustentabilidade e reciclagem**;
- O assistente virtual **deve responder apenas a perguntas relacionadas a:**
  - Sustentabilidade;
  - Consumo consciente;
  - Reciclagem;
  - Destinação correta de resíduos;
  - Impactos ambientais.

---


