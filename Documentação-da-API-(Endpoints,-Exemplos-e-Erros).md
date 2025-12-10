# Documentação dos Endpoints (Exemplos e Retornos – Swagger)


## Esta página apresenta exemplos reais de requisição e resposta obtidos via Swagger, incluindo casos de sucesso, erros e comportamentos esperados da API.   
 
---

## Auth Controller  

---

### POST /api/users/auth/register    

**Request Body**

```json
{
  "name": "Nome teste",
  "email": "nomeTeste@gmail.com",
  "password": "12345678"
}
```

![alt](https://github.com/user-attachments/assets/0373787c-6cce-4a26-bb90-b7742c5251e3)

**Response – 201 CREATED**

![alt](https://github.com/user-attachments/assets/ad3da546-6140-45ef-9c67-5c038ac9c614)

**Erro – 500 (Email já existe)**

![alt](https://github.com/user-attachments/assets/5fdbb57b-fc15-42f1-8744-8c96f6e2e557)

---

### POST /api/users/auth/login

**Request Body**

```json
{   
  "email": "nomeTeste@gmail.com",
  "password": "12345678"
}
```

![alt](https://github.com/user-attachments/assets/84ca2ec1-956f-4f05-a222-68ed7193b171)


**Response – 201 CREATED**

![alt](https://github.com/user-attachments/assets/9c2e6b31-5d9f-408c-b172-57cd9e53b8b9)


**Erro – 500 (E-mail não encontrado)**

![alt](https://github.com/user-attachments/assets/d2d1fea2-0b43-4280-b129-405d356dee5d)

![alt](https://github.com/user-attachments/assets/63b847da-7dd3-4d99-b5a0-15f5f2c7ba68)
