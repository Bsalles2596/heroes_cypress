# Cypress Heroes

Aplicação demo com frontend em React/Vite e backend em NestJS. O foco desta aplicação é demonstrar testes automatizados usando Cypress (E2E, component e API tests) junto com um fluxo de desenvolvimento completo.

## Estrutura do projeto

- `client/` - frontend React usando Vite
- `server/` - backend NestJS com Prisma e SQLite/PostgreSQL conforme configuração
- `cypress/` - testes de ponta a ponta e páginas de suporte
- `package.json` - scripts de workspace para iniciar e testar o projeto

## Pré-requisitos

- Node.js 18+ ou compatível
- npm 9+ (ou versão compatível com workspaces)

## Instalação

No diretório raiz do projeto, execute:

```sh
npm install
```

Em seguida, prepare o banco de dados e gere os dados iniciais:

```sh
npm run setup
```

> O script `setup` executa `npm run resetdb` no `server`, que reinicia e semeia o banco de dados via Prisma.

## Executando em desenvolvimento

Para iniciar o frontend e o backend juntos:

```sh
npm run dev
```

- Frontend: normalmente disponível em `http://localhost:3000`
- Backend: normalmente disponível em `http://localhost:3001`

## Build

Para gerar o build de produção dos dois pacotes:

```sh
npm run build
```

## Scripts úteis

- `npm run dev` - inicia `client` e `server` em modo de desenvolvimento com `concurrently`
- `npm run build` - build do `client` e do `server`
- `npm run setup` - reinicia o banco de dados e repopula os dados de exemplo
- `npm run resetdb` - reseta o banco de dados via script do `server`
- `npm run start:ci` - inicia o frontend em preview e o backend em modo CI
- `npm run test:e2e:ci` - executa testes E2E do cliente
- `npm run test:api:ci` - executa testes de API do servidor
- `npm run test:ct:ci` - executa testes de componentes do cliente

## Configuração de ambiente

O frontend utiliza a variável `VITE_API_URL` para apontar a URL do backend.

Por padrão, em desenvolvimento, ele pode assumir `http://localhost:3001`.

Se necessário, crie ou ajuste o arquivo `.env` no diretório `client/` com algo como:

```env
VITE_API_URL=http://localhost:3001
```

## Detalhes do backend

- `server/` é uma aplicação NestJS
- usa Prisma para acesso ao banco de dados
- o schema do Prisma está em `server/prisma/schema.prisma`
- o seed inicial fica em `server/prisma/seed.ts`

## Detalhes do frontend

- `client/` é um app React com Vite
- contém páginas e componentes para gerenciar heróis
- integra com o backend para autenticação e CRUD de heróis

## Testes

Os testes estão localizados em `cypress/` e cobrem o fluxo de usuário para criação, edição, exclusão e compra de heróis.

## Contribuição

Sinta-se à vontade para abrir issues ou pull requests. Este repositório é útil para aprender práticas de testes automatizados com Cypress em uma aplicação fullstack.
