# Cadastro de Agricultores

[![CI](https://github.com/jonidefjan/Teste-Violet/actions/workflows/ci.yml/badge.svg)](https://github.com/jonidefjan/Teste-Violet/actions/workflows/ci.yml)
![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

CRUD de agricultores com validação oficial de CPF, feito para o desafio técnico da Violet.

**▶ No ar:** [teste-violet.vercel.app](https://teste-violet.vercel.app)

## Funcionalidades

- Cadastro, listagem, edição e exclusão de agricultores
- **CPF validado** pelo algoritmo oficial (dígitos verificadores), **único** e **imutável** depois do cadastro
- Exclusão permitida **só para agricultores inativos**
- Tabela com filtros por nome, CPF e status, e ações em cada linha

## Stack

Next.js 15 (App Router e rotas de API) · React 19 · TypeScript · Tailwind CSS 4 · MongoDB com Mongoose · Zod · Jest

## Como rodar

Pré-requisitos: Node.js 20 ou mais recente e um MongoDB (local ou Atlas).

```bash
cd web
cp .env.example .env.local   # ajuste MONGODB_URI
npm install
npm run dev                  # http://localhost:3000
```

| Script | O que faz |
|---|---|
| `npm run dev` | Ambiente de desenvolvimento |
| `npm test` | Testes de CPF e das regras de negócio |
| `npm run lint` | ESLint |
| `npm run build` | Build de produção |

## API

Base: `/api/farmers`. Respostas de sucesso vêm em `{ "data": ... }` e erros em `{ "message": "..." }`.

| Método | Rota | Descrição | Códigos |
|---|---|---|---|
| `GET` | `/api/farmers?fullName=&cpf=&active=` | Lista, com filtros opcionais | 200 |
| `POST` | `/api/farmers` | Cria um agricultor | 201, 400, 409 (CPF já cadastrado) |
| `GET` | `/api/farmers/:id` | Busca por id | 200, 400, 404 |
| `PUT` | `/api/farmers/:id` | Atualiza nome, nascimento, telefone e status. O CPF não muda | 200, 400, 404 |
| `DELETE` | `/api/farmers/:id` | Remove, se estiver inativo | 200, 400, 404, 409 (ativo) |

Exemplo de criação:

```bash
curl -X POST http://localhost:3000/api/farmers \
  -H 'Content-Type: application/json' \
  -d '{"fullName":"Maria da Silva","cpf":"529.982.247-25","birthDate":"1985-04-12","phone":"(11) 98888-7777"}'
```

| Campo | Tipo | Regra |
|---|---|---|
| `fullName` | string | Obrigatório, pelo menos 3 caracteres |
| `cpf` | string | Obrigatório, válido e único. Aceita com ou sem máscara |
| `birthDate` | string (data ISO) | Opcional |
| `phone` | string | Opcional |
| `active` | boolean | Opcional, padrão `true` |

## Regras de negócio

| Regra | Onde |
|---|---|
| RN1 e RN3: campos e CPF válido | `src/lib/cpf.ts` e schemas Zod nas rotas |
| RN2: CPF único | Índice único no Mongo e checagem antes de inserir |
| RN4: CPF imutável | O schema do `PUT` não aceita `cpf` |
| RN5: só exclui inativo | `src/lib/farmer-rules.ts` |
| RN6: listagem com filtros | Página `/farmers` |

## Estrutura

```
web/
  src/app/          páginas e rotas de API
  src/lib/          CPF, regras, conexão com o Mongo
  src/models/       schema Mongoose do agricultor
  src/services/     cliente HTTP usado pela interface
  tests/            testes das regras (CPF, exclusão)
```

O enunciado do desafio está em [desafio-dev-violet.md](desafio-dev-violet.md).
