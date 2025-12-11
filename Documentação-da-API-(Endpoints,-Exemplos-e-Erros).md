Esta página apresenta exemplos reais de requisição e resposta obtidos via Swagger, incluindo casos de sucesso, erros e comportamentos esperados da API.   
 
---

# Auth Controller  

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

---

# Purchase Controller

---

### POST /api/purchases


**Request Body**

```json
{   
  "purchaseProduct": "Garrafa Pet",
  "quantity": 2,
  "materialType": "PLASTIC",
  "purchaseDate": "2025-12-09"
}
```

![alt](https://github.com/user-attachments/assets/759b0017-2537-48ca-88ce-7b0a320e1485)


**Response – 201 CREATED**

![alt](https://github.com/user-attachments/assets/89b21cfd-8f30-43a8-8129-44f7fff08907)

**Erro – 400 (Enum inválido)**

![alt](https://github.com/user-attachments/assets/aeefe12b-ace2-41a2-ad7c-e5d132ae7e96)

![alt](https://github.com/user-attachments/assets/0590bc39-fe47-42ed-8e26-f78d91f48f08)


### GET /api/purchases

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/9fba305c-6ccd-4f15-8005-a2eac8b3b1b7)

---

### GET /api/purchases/{purchaseId}

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/1cb5abc8-0445-42e8-b287-bd4f4d27d2ff)

![alt](https://github.com/user-attachments/assets/ac406b6e-cff1-4d93-bf62-e82dd239be63)

**Erro – 404 (Compra não encontrada)**

![alt](https://github.com/user-attachments/assets/fad1696d-b8ad-4e9f-b667-9db09f835257)

![alt](https://github.com/user-attachments/assets/df12adee-0c15-42e2-890f-4d5de4120bcf)

---

### DELETE /api/purchases/{purchaseId}

**Response – 204 NO CONTENT**

![alt](https://github.com/user-attachments/assets/f61c39b6-ab70-4885-9c42-6acac87ee5e7)

![alt](https://github.com/user-attachments/assets/24c21ada-65c3-4e8e-ab8f-ee1b43f6f4a6)


**Erro – 404 (ID inexistente)**

![alt](https://github.com/user-attachments/assets/217f0b3f-b420-4960-a42f-70bd6ab0187e)

![alt](https://github.com/user-attachments/assets/8f875ae4-67bd-458b-a74d-ea3e9b96e9fa)

---

### PATCH /api/purchases/{purchaseId}

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/07f1c17a-b0c7-4b32-85f4-259ea9cd1d97)

![alt](https://github.com/user-attachments/assets/4d146da1-1127-4ea8-b410-d7fbbf7eae36)

**Erro – 404 (ID inexistente)**

![alt](https://github.com/user-attachments/assets/f8b2b2da-d3b0-4d62-81ae-8c0417768b61)

![alt](https://github.com/user-attachments/assets/3e8fecfe-4f80-4fbf-86a9-2f626d462b76)

---

### GET /api/purchases/dashboard/total-itens-purchased-30-days

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/898371b4-bbc0-46bd-aa37-e02920683791)

![alt](https://github.com/user-attachments/assets/14b4584b-a24f-4892-9e04-630c603ec6e8)

---
### GET /api/purchases/dashboard/purchases-material-summary-30-days

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/91cb446d-b964-4f94-af0d-45baa0521d02)

![alt](https://github.com/user-attachments/assets/6e7a067d-ae35-4217-ac29-40e48cccbeb6)


---


# Disposal Controller

---

### POST /api/disposals


**Request Body**

```json
{   
    "disposalProduct": "Garrafa Pet",
    "quantity": 5,
    "materialType": "PLASTIC",
    "destination": "RECYCLING",
    "disposalDate": "2025-12-09"
}
```

![alt](https://github.com/user-attachments/assets/7bbb99b7-ccd5-416d-a87a-5bb350b50338)

**Response – 201 CREATED**

![alt](https://github.com/user-attachments/assets/34bd12da-5f30-406a-8a8e-7e860734001a)

**Erro – 400 (Enum inválido)**

![alt](https://github.com/user-attachments/assets/128bb162-c9e9-4c4e-868b-96b95c169d3d)

![alt](https://github.com/user-attachments/assets/5dd11ed0-67f7-4fda-85bd-c42c9b53d3d4)


### GET /api/disposals

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/154486bd-8a8b-495c-a9a7-6ae99d3f8a97)

![alt](https://github.com/user-attachments/assets/f94cbba0-bee7-4b4a-9581-9f1df95f086c)

---

### GET /api/disposals/{disposalId}

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/38e409ae-588d-400a-b446-ee6b3b5904d4)

![alt](https://github.com/user-attachments/assets/92b7f71c-f0a9-4db2-a49e-0af56974aa35)

**Erro – 404 (Descarte não encontrado)**

![alt](https://github.com/user-attachments/assets/7ecbe092-ddc5-4173-adb9-9df72fb0693b)

![alt](https://github.com/user-attachments/assets/0f0730f6-8ebc-41a7-acff-e135b31a3405)

---

### DELETE /api/disposals/{disposalId}

**Response – 204 NO CONTENT**


![alt](https://github.com/user-attachments/assets/17b23e9b-217a-464d-81c0-697dd51eb23a)

![alt](https://github.com/user-attachments/assets/5e6036bc-4199-46bb-ad8e-375749215631)

**Erro – 404 (ID inexistente)**

![alt](https://github.com/user-attachments/assets/bcf541a6-4980-4e15-b754-d5256ff25d00)

![alt](https://github.com/user-attachments/assets/bea67558-d4ea-480a-97ca-42ad926796e8)

---

### PATCH /api/disposals/{disposalId}

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/ea438003-7908-41d7-b16a-2f9d3584863c)

![alt](https://github.com/user-attachments/assets/3b930f6b-615e-4d02-a7f8-894cfb1963d9)

**Erro – 404 (ID inexistente)**

![alt](https://github.com/user-attachments/assets/564bfa19-c8ab-4d82-a2a5-1e7d72105cc0)

![alt](https://github.com/user-attachments/assets/3731d991-ab48-4215-8d35-73a14eae67ea)

---

### GET /api/disposals/dashboard/total-itens-disposed-30-days

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/415d5eaf-0279-4d90-9ff1-08eb2aa0a62d)

![alt](https://github.com/user-attachments/assets/8db663aa-72c9-4303-b4ff-9c8d8e7b4b44)

---

### GET /api/disposals/dashboard/percentage-disposals-items-30-days

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/924937b8-0be4-4e3c-b6ab-106de813acb1)

![alt](https://github.com/user-attachments/assets/a4dbd186-84dc-442a-a6a9-060f0bbce80f)

---

### GET /api/disposals/dashboard/disposals-most-discarded-material

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/91fe56f3-2b4a-415a-8690-e38b31298519)

![alt](https://github.com/user-attachments/assets/62f112c1-997d-49d7-9d86-5f7924193bb3)

---

### GET /api/disposals/dashboard/disposals-destination-summary-30-days

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/bcffb9e2-1309-4160-9a13-d1737764cd41)

![alt](https://github.com/user-attachments/assets/3cfe50e4-c48d-4219-9e06-3e9cad2cc66a)

---

### GET /api/disposals/dashboard/disposal-most-frequent-destination

**Response – 200 OK**

![alt](https://github.com/user-attachments/assets/fcd34213-c3c3-493c-a5ee-f921830e6d44)

![alt](https://github.com/user-attachments/assets/b4798558-2fde-4eec-b7dc-65310948caf4)


