# 🏎️ Node.js API - Fórmula 1

Este projeto foi desenvolvido como parte de um **Desafio de Projeto da DIO (Digital Innovation One)**.  
O objetivo é criar uma API simples utilizando **Fastify** para disponibilizar informações sobre equipes e pilotos da Fórmula 1.

---

## 🚀 Tecnologias Utilizadas
- [Node.js](https://nodejs.org/)
- [Fastify](https://fastify.dev/)
- [@fastify/cors](https://github.com/fastify/fastify-cors)
- [TypeScript](https://www.typescriptlang.org/)
- [TSX](https://github.com/esbuild-kit/tsx)
- [Tsup](https://tsup.egoist.dev/)

---

## 📂 Estrutura do Projeto
- `teams`: lista com todas as equipes da Fórmula 1 (2025).
- `drivers`: lista com alguns pilotos e suas respectivas equipes.
- Rotas disponíveis:
  - `GET /teams` → retorna todas as equipes.
  - `GET /drivers` → retorna todos os pilotos.
  - `GET /drivers/:id` → retorna um piloto específico pelo seu `id`.

---

## 📦 Dependências e Scripts

### Dependências principais
- `fastify` ^5.6.2
- `@fastify/cors` ^11.2.0

### Dependências de desenvolvimento
- `typescript` ^5.4.3
- `tsx` ^4.21.0
- `tsup` ^8.0.2
- `@types/node` ^20.11.30

### Scripts disponíveis
- `npm run dist` → gera a build com **tsup**.
- `npm run start:dev` → inicia o servidor em modo desenvolvimento com **tsx**.
- `npm run start:watch` → inicia o servidor em modo watch (hot reload).
- `npm run start:dist` → compila e executa a versão distribuída.

---

## ⚙️ Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/formula-one.git
   ```

2. Acesse a pasta do projeto:
   ```bash
   cd formula-one
   ```

3. Instale as dependências:
   ```bash
   npm install
   ```

4. Execute o servidor em modo desenvolvimento:
   ```bash
   npm run start:dev
   ```

5. Acesse no navegador ou via ferramentas como **Insomnia/Postman**:
   - [http://localhost:3333/teams](http://localhost:3333/teams)
   - [http://localhost:3333/drivers](http://localhost:3333/drivers)
   - [http://localhost:3333/drivers/1](http://localhost:3333/drivers/1)

---

## 🏎️ Exemplo de Resposta

### `GET /teams`
```json
{
  "teams": [
    { "id": 1, "name": "McLaren", "base": "Woking, United Kingdom" },
    { "id": 2, "name": "Mercedes", "base": "Brackley, United Kingdom" },
    ...
  ]
}
```

### `GET /drivers/1`
```json
{
  "driver": {
    "id": 1,
    "name": "Max Verstappen",
    "team": "Red Bull Racing"
  }
}
```

---

## 🔗 Links Úteis
- [Documentação do Fastify](https://fastify.dev/docs/latest/)
- [Documentação do TypeScript](https://www.typescriptlang.org/)

---

## 👨‍💻 Autor
Projeto desenvolvido por [**Tiago**](https://github.com/TiagoLeopoldo) durante o bootcamp da [Digital Innovation One](https://www.dio.me/).

