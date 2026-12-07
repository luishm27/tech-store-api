# Tech Store

Sistema web de **loja virtual de tecnologia** com painel administrativo, composto por um frontend em React e uma API em Node.js. O cliente navega pelo catálogo, monta o carrinho e finaliza a compra; o administrador controla produtos, estoque, vendas, empresas e orçamentos.

> Repositório: <https://github.com/luishm27/tech-store-api>
>
> Site publicado: <https://tech-store-api.greeysky07.workers.dev/>
> API publicada: <https://tech-store-api-6as4.onrender.com>
>
> A API roda no plano gratuito do Render: após 15 minutos sem uso ela hiberna, e o primeiro acesso pode levar cerca de 1 minuto. Os dados são apagados a cada reinício (os produtos de demonstração voltam sozinhos). Detalhes em [`deploy.md`](deploy.md).

---

## Sumário

1. [Descrição do projeto](#1-descrição-do-projeto)
2. [Tecnologias utilizadas](#2-tecnologias-utilizadas)
3. [Estrutura do projeto](#3-estrutura-do-projeto)
4. [Instruções para execução](#4-instruções-para-execução)
5. [Integrantes do grupo](#5-integrantes-do-grupo)

---

## 1. Descrição do projeto

A **Tech Store** simula a operação completa de uma loja de produtos de tecnologia (computadores, smartphones, áudio e periféricos), com duas áreas:

### Loja (área do cliente)

- Catálogo de produtos com **busca por nome** e **filtro por categoria**.
- **Carrinho de compras**, com controle de quantidade limitado ao estoque disponível.
- **Checkout** com dados do cliente (nome, e-mail, telefone, CPF) e endereço de entrega.
- Confirmação do pedido com número e valor total.

### Painel administrativo (área protegida por login)

Acessado pelo botão **⚙ Painel administrativo** da loja, com usuário e senha do administrador.

| Aba | O que faz |
| **Dashboard** | Visão geral da operação. |
| **Produtos** | Cadastro de produtos (nome, marca, modelo, categoria, SKU, preços, estoque mínimo, imagem). |
| **Estoque** | Consulta do estoque atual e lançamento de movimentações (**entrada**, **saída** e **ajuste**). |
| **Movimentações** | Histórico de todas as movimentações de estoque, com saldo anterior e posterior. |
| **Vendas** | Lista de vendas, detalhes de cada pedido e atualização do status (**Confirmada → Em preparação → Enviada → Entregue**). |
| **Empresas** | Cadastro de clientes pessoa jurídica, com **consulta automática de CNPJ** pela BrasilAPI. |
| **Orçamentos** | Criação de orçamentos para empresas (com desconto e validade), análise (**Aprovado** ou **Rejeitado**) e **conversão do orçamento aprovado em venda**. |

### Regras de negócio principais

- Toda venda **dá baixa automática no estoque** e registra uma movimentação de saída; vendas com quantidade acima do estoque são recusadas.
- Rotas administrativas exigem **autenticação**: o login gera um token assinado (HMAC-SHA256) com validade de 8 horas.
- Orçamentos só podem ser convertidos em venda depois de aprovados.
- O banco é criado automaticamente na primeira execução, com as categorias padrão e **4 produtos de demonstração** quando está vazio.

---

## 2. Tecnologias utilizadas

### Frontend

| Tecnologia | Uso |
| **React 19** | Interface da loja e do painel administrativo |
| **Vite 8** | Servidor de desenvolvimento e build de produção |
| **JavaScript (ES Modules)** + **CSS** | Lógica e estilização |
| **ESLint** | Análise estática do código |

### Backend

| Tecnologia | Uso |
| **Node.js** (22 recomendado; mínimo 20.19) | Ambiente de execução |
| **Express 5** | API REST |
| **sql.js (SQLite)** | Banco de dados, salvo no arquivo `backend/tech_store.db` |
| **cors** | Liberação de acesso do frontend à API |
| **dotenv** | Leitura das variáveis de ambiente (`.env`) |
| **crypto** (nativo do Node) | Assinatura do token de login |

### Serviços externos e hospedagem

| Serviço | Uso |
| **BrasilAPI** | Consulta de dados de empresas pelo CNPJ |
| **Cloudflare (Workers)** | Hospedagem do frontend |
| **Render** | Hospedagem do backend |
| **GitHub** | Versionamento e deploy automático |

---

## 3. Estrutura do projeto

```
tech-store-api/
├── index.html
├── package.json              ← frontend (scripts: dev, build, lint, preview)
├── vite.config.js
├── eslint.config.js
├── public/                   ← favicon e ícones
├── src/                      ← frontend (React)
│   ├── main.jsx
│   ├── App.jsx               ← loja: catálogo, carrinho e checkout
│   ├── Login.jsx             ← login do administrador
│   └── Admin.jsx             ← painel administrativo
├── backend/                  ← API (Node.js + Express)
│   ├── package.json          ← scripts: start, dev
│   └── src/
│       ├── server.js         ← inicialização, CORS e rotas
│       ├── config/db.js      ← criação do banco, tabelas e produtos de demonstração
│       ├── middleware/auth.js← token e validação de login
│       └── routes/           ← auth, produtos, estoque, vendas, empresas, orcamentos
├── deploy.md                 ← como o deploy (Cloudflare + Render) está estruturado
└── estrutura.md              ← este documento
```

### Principais rotas da API

| Rota | Acesso | Descrição |
| `POST /api/auth/login` | Público | Login do administrador (retorna o token) |
| `GET /api/produtos` · `GET /api/categorias` | Público | Catálogo da loja |
| `POST /api/vendas` | Público | Finalização da compra |
| `POST /api/produtos` · `GET /api/vendas` · `PATCH /api/vendas/:id/status` | Administrador | Gestão de produtos e vendas |
| `GET /api/estoque` · `POST /api/estoque/:produtoId/movimentacoes` | Administrador | Estoque e movimentações |
| `/api/empresas` · `/api/orcamentos` | Administrador | Empresas (com consulta de CNPJ) e orçamentos |
| `GET /api/status` | Público | Verifica se o servidor e o banco estão no ar |

---

## 4. Instruções para execução

### Pré-requisitos

- [Node.js](https://nodejs.org) 22 (ou 20.19 ou superior) com npm
- [Git](https://git-scm.com)

### Passo 1 — Baixar o projeto

```bash
git clone https://github.com/luishm27/tech-store-api.git
cd tech-store-api
```

### Passo 2 — Rodar o backend (API)

```bash
cd backend
npm install
```

Crie o arquivo `backend/.env` com as credenciais do administrador e a chave de assinatura do login:

```env
ADMIN_USER=admin
ADMIN_PASSWORD=defina-uma-senha
JWT_SECRET=um-texto-longo-e-aleatorio
```

> O arquivo `.env` não é enviado ao GitHub. Para gerar um `JWT_SECRET` seguro:
> `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

Inicie a API:

```bash
npm run dev      # com reinício automático (nodemon)
# ou
npm start        # execução normal
```

A API fica em **http://localhost:3001**. Ao abrir <http://localhost:3001/api/status> deve aparecer `"servidor":"online"`. No primeiro início o banco (`backend/tech_store.db`) é criado automaticamente, já com 4 produtos de demonstração.

### Passo 3 — Rodar o frontend

Em **outro terminal**, na pasta raiz do projeto:

```bash
npm install
npm run dev
```

Abra no navegador o endereço exibido no terminal (normalmente **http://localhost:5173**).

### Passo 4 — Usar o sistema

1. Na loja, escolha produtos, adicione ao carrinho e finalize a compra.
2. Clique em **⚙ Painel administrativo** e entre com o `ADMIN_USER` e a `ADMIN_PASSWORD` definidos no `.env`.

### Outros comandos úteis

| Comando | Onde | Para que serve |
| `npm run build` | raiz | Gera a versão de produção do frontend na pasta `dist` |
| `npm run preview` | raiz | Serve localmente a versão de produção |
| `npm run lint` | raiz | Verifica o código com o ESLint |

### Usando uma API em outro endereço (opcional)

Por padrão o frontend fala com `http://localhost:3001`. Para apontar para outra API (por exemplo, a publicada no Render), defina a variável `VITE_API_URL` antes de rodar ou construir o frontend:

```bash
# Linux / macOS / Git Bash
VITE_API_URL=https://tech-store-api-6as4.onrender.com npm run dev

# Windows PowerShell
$env:VITE_API_URL="https://tech-store-api-6as4.onrender.com"; npm run dev
```

### Publicação (deploy)

O passo a passo de como o frontend (Cloudflare) e o backend (Render) estão publicados está em [`deploy.md`](deploy.md).

---

## 5. Integrantes do grupo

| Nome | GitHub | Link |
| Antonio Geraldes | [antonioagf466](https://github.com/antonioagf466) |
| Luis Henrique Padilha | [@luishm27](https://github.com/luishm27) |
| Douglas Matos | [odudi](https://github.com/odudi) |

**Curso/disciplina:** *Programação Full Stack*
**Professor(a):** *Romulo Reis*
