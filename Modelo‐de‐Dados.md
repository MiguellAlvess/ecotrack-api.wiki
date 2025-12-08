# 8. Modelo de Dados  

Este capítulo apresenta o **modelo de dados do sistema RecycleMetrics**, descrevendo as entidades principais, seus relacionamentos e o diagrama entidade–relacionamento (DER).

---

## 8.1 Diagrama Entidade–Relacionamento (DER)

O modelo de dados do sistema é composto por três entidades principais:

- **USER** – representa o usuário do sistema;  
- **PURCHASE** – representa as compras realizadas pelo usuário;  
- **DISPOSAL** – representa os descartes efetuados pelo usuário.  

A seguir está apresentado o Diagrama ER, que representa essas entidades, seus atributos e os relacionamentos entre elas:

<img width="1197" height="651" alt="image" src="https://github.com/user-attachments/assets/8f4c3f5c-48a1-4252-936d-f70c1d300758" />

---

## 8.2 Entidades do Sistema  

### USER  
Entidade responsável por armazenar os dados do usuário, como nome, e-mail e senha.  
Cada usuário é único no sistema e pode registrar compras e descartes.

### PURCHASE  
Entidade responsável pelo registro das **compras** realizadas pelo usuário, contendo informações como produto, tipo de material, quantidade e data da compra.

### DISPOSAL  
Entidade responsável pelo registro dos **descartes** realizados pelo usuário, contendo informações como produto, tipo de material, quantidade, destino e data do descarte.

---

## 8.3 Relacionamentos  

Os relacionamentos definidos no modelo de dados são:

- **USER 1:N PURCHASE**  
  Um usuário pode possuir **várias compras**, enquanto cada compra pertence a apenas um usuário.

- **USER 1:N DISPOSAL**  
  Um usuário pode possuir **vários descartes**, enquanto cada descarte pertence a apenas um usuário.
