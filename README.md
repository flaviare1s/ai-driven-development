# AI DRIVEN DEVELOPMENT

## Como rodar o projeto localmente
Este projeto está organizado em monorepo com TurboRepo, contendo:

- Frontend com Next.js
- Backend com Nest.js
- Banco de dados PostgreSQL via Docker
- Prisma para acesso e migrações do banco

## Pré-requisitos

Antes de começar, tenha instalado na sua máquina:
- Node.js
- Docker Desktop
- Visual Studio Code

Plugins recomendados no VS Code:
- Docker
- REST Client

1. Baixe e extraia o projeto
Comece baixando o arquivo .zip do projeto e extraindo em uma pasta da sua preferência. Depois, abra essa pasta no Visual Studio Code.

2. Instale as dependências do monorepo
No terminal, na raiz do projeto, execute:
```
npm install
```

3. Inicializando o ambiente e executando o backend
Execute os comandos abaixo para subir o banco de dados, preparar o Prisma e iniciar o servidor backend localmente.
```
cd apps/backend
docker compose up -d
npx prisma generate
npx prisma migrate dev
cd ../..
npm run dev --filter=back
```

4. 4. Teste o backend com REST Client no VS Code
Para testar a API, abra no VS Code o arquivo de teste de integração HTTP do módulo de autenticação:
```
apps/backend/src/modules/auth/auth.integration.http
```

Com a extensão REST Client instalada, você poderá executar as requisições diretamente pelo editor.
