# FindAFriend API

API REST em **Node.js + TypeScript + Fastify + Prisma** para cadastro de ONGs e busca de pets disponíveis para adoção por cidade e características, estruturada com princípios de SOLID, Factory Pattern e testes unitários com repositórios em memória.

## Stack

- **Runtime & HTTP:** Node.js, TypeScript, Fastify (`@fastify/jwt`)
- **Banco de dados & ORM:** PostgreSQL, Prisma
- **Validação & Integrações:** Zod, `bcryptjs`, `cep-promise` (preenchimento automático de cidade/estado por CEP)
- **Testes:** Vitest + `@vitest/coverage-v8`

## Funcionalidades

- Cadastro e autenticação JWT de ONGs (`POST /orgs`, `POST /sessions`)
- Cadastro, consulta, filtragem por cidade/características e remoção de pets
- Cadastro de requisitos de adoção vinculados ao pet
- Consulta automática de cidade e estado a partir do CEP da ONG

## Variáveis de Ambiente

Copie `.env.example` para `.env` e configure:

```env
NODE_ENV=dev
PORT=3333
JWT_SECRET="sua-chave-secreta"
DATABASE_URL="postgresql://docker:docker@localhost:5432/findafriend?schema=public"
```

## Como Executar Localmente

```bash
git clone https://github.com/DanielLopes41/FindAFriendApi.git
cd FindAFriendApi
npm install
npx prisma migrate deploy
npm run dev
```

## Testes e Build

```bash
npm test
npm run build
```
