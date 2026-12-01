# MeuSaldo — Controle financeiro pessoal

Projeto full stack desenvolvido para a avaliação de Desenvolvimento de Sistemas Web (DSW). O MeuSaldo permite que cada usuário organize suas entradas e despesas, acompanhe seu resumo financeiro e realize o fechamento mensal.

Após o encerramento de um mês, as movimentações daquele período ficam disponíveis apenas para consulta, não podendo ser criadas, editadas ou excluídas.

## Aplicação publicada

- **Frontend:** https://meusaldo-frontend.onrender.com/
- **Backend/API:** https://meusaldo-g4rn.onrender.com
- **Banco de dados:** TiDB Cloud (compatível com MySQL).

## Tecnologias utilizadas

**Backend**
- Node.js
- Express
- Arquitetura MVC
- Serviços para regras de negócio
- JWT para autenticação
- Bcrypt para hash de senhas

**Banco de dados**
- MySQL/MariaDB
- Prisma ORM 7.10.0
- `@prisma/client` 7.10.0

**Frontend**
- React
- Vite
- Tailwind CSS 4.3.0
- Axios
- Lucide React
- Recharts

## Requisitos para execução

- Node.js em versão compatível com o `package.json` do projeto.
- npm.
- MySQL ou MariaDB em execução.

## 1. Configuração do banco de dados

Crie um banco de dados vazio chamado `meusaldo` no MySQL/MariaDB.

## 2. Configuração do backend

No terminal, entre na pasta do backend:

```bash
cd backend
npm install
```

Copie o arquivo `.env.example` para `.env` e configure as variáveis de ambiente conforme sua instalação:

```env
PORT=3000
DATABASE_URL="mysql://USUARIO:SENHA@localhost:3306/meusaldo"
DB_HOST=localhost
DB_PORT=3306
DB_USER=USUARIO
DB_PASSWORD=SENHA
DB_NAME=meusaldo
JWT_SECRET=coloque-uma-chave-longa-e-aleatoria-aqui
JWT_EXPIRES_IN=1d
CLIENT_URL=http://localhost:5173
```

Gere o Prisma Client e execute as migrations para criar as tabelas:

```bash
npm run prisma:generate
npm run prisma:migrate
```

Inicie o servidor:

```bash
npm run dev
```

A API estará disponível em:

`http://localhost:3000`

## 3. Configuração do frontend

Abra outro terminal e entre na pasta do frontend:

```bash
cd frontend
npm install
```

Copie o arquivo `.env.example` para `.env` e configure a URL da API. No ambiente local, utilize:

```env
VITE_API_URL=http://localhost:3000/api
```

Inicie o frontend:

```bash
npm run dev
```

A aplicação estará disponível no endereço informado pelo Vite, normalmente:

`http://localhost:5173`

## 4. Principais funcionalidades

- Cadastro de usuários e autenticação.
- Registro de entradas e despesas.
- Edição e exclusão de movimentações.
- Organização por categorias.
- Filtro por tipo de movimentação e pesquisa.
- Consulta do saldo, total de entradas e total de despesas.
- Gráfico com a distribuição das movimentações.
- Fechamento mensal.
- Histórico de meses encerrados.
- Proteção dos dados de cada usuário.

## 5. Principais rotas da API

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/auth/register` | Cadastro de usuário |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Consultar usuário autenticado |
| GET | `/api/movimentacoes` | Listar movimentações |
| POST | `/api/movimentacoes` | Criar movimentação |
| GET | `/api/movimentacoes/:id` | Consultar movimentação |
| PUT | `/api/movimentacoes/:id` | Editar movimentação |
| DELETE | `/api/movimentacoes/:id` | Excluir movimentação |
| GET | `/api/dashboard` | Consultar resumo financeiro |
| GET | `/api/fechamentos` | Listar fechamentos |
| POST | `/api/fechamentos` | Encerrar mês |

As rotas protegidas exigem autenticação por meio do cabeçalho:

`Authorization: Bearer TOKEN`

As rotas de cadastro e login não exigem autenticação.

## 6. Regra de negócio: fechamento mensal

O sistema permite que o usuário encerre um mês.

Após o encerramento:
- As movimentações daquele mês podem continuar sendo consultadas.
- Não é permitido cadastrar novas movimentações naquele período.
- Não é permitido editar ou excluir movimentações daquele período.

Essa validação é realizada no backend, considerando o usuário autenticado e o mês e ano da movimentação.

## 7. Segurança

- As senhas são armazenadas utilizando hash com bcrypt.
- A autenticação utiliza JWT.
- Cada usuário acessa somente suas próprias movimentações e fechamentos.
- As variáveis de ambiente são utilizadas para configurações sensíveis.
- O arquivo `.env` não deve ser enviado ao GitHub.
- O token é armazenado no `localStorage` do navegador para autenticação no frontend.

## 8. Testes e validação

O projeto possui testes automatizados para funções auxiliares de valores e datas, executados pelo comando:

```bash
npm test
```

Também devem ser verificados os seguintes fluxos funcionais:

- Cadastro e login de usuários.
- Validação de campos obrigatórios.
- Persistência das movimentações no banco de dados.
- Criação, edição e exclusão de entradas e despesas.
- Atualização do resumo financeiro.
- Isolamento dos dados entre usuários.
- Bloqueio de alterações após o fechamento mensal.
- Funcionamento do frontend integrado à API.
- Execução do build de produção.

## 9. Publicação

A aplicação está publicada utilizando o Render para hospedagem do frontend e backend, e o TiDB Cloud para o banco de dados.

- **Frontend:** https://meusaldo-frontend.onrender.com/
- **Backend/API:** https://meusaldo-g4rn.onrender.com
- **Verificação da API:** https://meusaldo-g4rn.onrender.com/api/health
- **Banco de dados:** TiDB Cloud.

## 10. Observações

Este projeto foi desenvolvido como atividade acadêmica para a avaliação de DSW. Seu objetivo é aplicar conhecimentos de desenvolvimento frontend e backend, integração com banco de dados, autenticação, organização de código e implementação de regras de negócio.

Para executar o projeto em outro ambiente, é necessário instalar as dependências, configurar as variáveis de ambiente e preparar o banco de dados.