# 🚀 Documentação da Minha API REST (Projeto IoT)

Este projeto é uma API simples que eu criei para receber e organizar os dados de temperatura e umidade que vêm de um sensor ESP32.

---

# 📘 1. Entendendo o Básico

##  1.1) O que é uma API?

**API (Interface de Programação de Aplicativos)** é basicamente um conjunto de regrinhas que deixa dois sistemas diferentes conversarem entre si.

> **Exemplo do Caixa Eletrônico:**  
> Pensa num caixa eletrônico. Você não entra lá no cofre do banco ou mexe nos computadores deles para pegar seu dinheiro. Você só interage com a tela e os botões da máquina.

---

##  1.2) O que é REST e API REST?

O **REST** é tipo um manual de boas práticas da internet. Ele serve para padronizar como a gente compartilha dados na web.

Uma **API REST** é a API que segue essas regras, usando os "verbos" do HTTP para organizar as ações:

- **GET:** Para buscar informações.
- **POST:** Para criar ou enviar dados novos.
- **PUT:** Para atualizar dados que já existem.
- **DELETE:** Para apagar alguma coisa.

---

##  1.3) O que é CRUD?

**CRUD** é a sigla para as 4 operações básicas que qualquer sistema que guarda dados precisa ter:

- **C - Create (Criar / POST):** Salva uma informação nova. (Quando o ESP32 manda a temperatura).

- **R - Read (Ler / GET):** Pega os dados para a gente ver. (Quando listamos no Postman).

- **U - Update (Atualizar / PUT ou PATCH):** Arruma um dado que já existe.

- **D - Delete (Apagar / DELETE):** Apaga um registro para sempre.

> **💡 Importante:** No nosso projeto, a gente só usou o **C (POST)** e o **R (GET)**.

---

# 📄 2. Documentação das Rotas (Endpoints)

## 📊 1. Buscar o Histórico Todo

### **Rota:** `GET /api/dados`

**O que faz:**  
Traz a lista com todas as leituras salvas.

### Exemplo:

```bash
http://localhost:3000/api/dados
```

---

## 🔍 2. Buscar por um ID Específico

### **Rota:** `GET /api/dados/:id`

**O que faz:**  
Procura só a leitura que tem o ID que você colocou no link.

### Exemplo:

```bash
http://localhost:3000/api/dados/2
```

---

## 📥 3. Cadastrar Leitura Nova

### **Rota:** `POST /api/dados`

**O que faz:**  
Recebe os dados do sensor e cria um registro novo.

### Body (JSON):

```json
{
  "temperatura": 25,
  "umidade": 60,
  "hora": "12:00"
}
```

---

## 🔄 4. Atualizar um Registro

### **Rota:** `PUT /api/dados/:id`

**O que faz:**  
Substitui as informações de uma leitura que já existe.

---

## ❌ 5. Apagar Registro

### **Rota:** `DELETE /api/dados/:id`

**O que faz:**  
Exclui uma leitura do sistema de vez.

---

# 🏗️ 3. Como a Arquitetura Funciona

- **ESP32:** É a plaquinha que lê a temperatura e a umidade.

- **POST /api/dados:** A plaquinha manda essas leituras pro servidor.

- **API Node.js + Express:** É o cérebro. Ele recebe o pedido, processa e guarda.

- **Banco de Dados:** Usamos uma lista na memória RAM pra guardar o histórico.

- **Postman:** O programa que a gente usa pra testar se as rotas estão funcionando.

---

# 🚀 4. Como Rodar o Projeto

## ✅ O que precisa ter:

- Node.js instalado no PC.

---

## 1️⃣ Instalando

```bash
npm install
```

---

## 2️⃣ Ligando o servidor

```bash
node server.js
```

Se deu bom, vai aparecer:

```bash
Servidor rodando na porta 3000
```

---

# 💻 Tecnologias Usadas

- Node.js (Servidor)

- Express (Rotas)

- CORS (Segurança)

- JSON (Troca de dados)

- Postman (Testes)

---

# 💭 Reflexão Pessoal

O que eu mais curti foi ver o CRUD funcionando na prática, principalmente a parte do POST e do GET. É muito legal ver os dados chegando, sendo alterados ou apagados em tempo real.

A parte mais chatinha foi me acostumar a fazer as edições direto no código pelo VS Code, mas no fim deu tudo certo e eu consegui pegar o jeito.
