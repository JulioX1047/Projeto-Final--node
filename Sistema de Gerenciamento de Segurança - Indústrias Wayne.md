# Sistema de Gerenciamento de Segurança - Indústrias Wayne

## 📋 Índice
1. [Visão Geral](#visão-geral)
2. [Requisitos do Projeto](#requisitos-do-projeto)
3. [Arquitetura do Sistema](#arquitetura-do-sistema)
4. [Tecnologias Utilizadas](#tecnologias-utilizadas)
5. [Instalação e Configuração](#instalação-e-configuração)
6. [Estrutura do Projeto](#estrutura-do-projeto)
7. [Funcionalidades Principais](#funcionalidades-principais)
8. [Banco de Dados](#banco-de-dados)
9. [API REST (tRPC)](#api-rest-trpc)
10. [Interface do Usuário](#interface-do-usuário)
11. [Autenticação e Autorização](#autenticação-e-autorização)
12. [Como Usar](#como-usar)
13. [Deployment](#deployment)

---

## 🎯 Visão Geral

O **Sistema de Gerenciamento de Segurança das Indústrias Wayne** é uma aplicação web full-stack desenvolvida para otimizar os processos internos e melhorar a segurança de Gotham City. O sistema permite o controle de acesso a áreas restritas, gerenciamento de recursos (equipamentos, veículos e dispositivos de segurança) e fornece um dashboard de visualização de dados de segurança.

### Objetivo Principal
Criar uma plataforma que aborde:
- **Controle de Acesso**: Autenticação e autorização para diferentes tipos de usuários
- **Gestão de Recursos**: Interface para gerenciar inventário de equipamentos, veículos e dispositivos
- **Dashboard de Visualização**: Painel de controle com dados de segurança e atividades

---

## 📝 Requisitos do Projeto

### Requisitos Funcionais

#### 1. Sistema de Controle de Acesso
- ✅ Autenticação de usuários via OAuth
- ✅ Autorização baseada em roles (Funcionário, Gerente, Administrador)
- ✅ Controle de acesso a áreas restritas
- ✅ Permissões com data de expiração opcional
- ✅ Logs de todas as tentativas de acesso

#### 2. Gestão de Recursos
- ✅ Adicionar, remover e atualizar recursos
- ✅ Tipos de recursos: Equipamentos, Veículos, Dispositivos de Segurança
- ✅ Rastreamento de status (Disponível, Em Uso, Manutenção, Aposentado)
- ✅ Alocação e devolução de recursos
- ✅ Número de série e localização

#### 3. Dashboard de Visualização
- ✅ Estatísticas em tempo real
- ✅ Histórico de acessos
- ✅ Recursos ativos
- ✅ Usuários cadastrados
- ✅ Interface visualmente atraente

---

## 🏗️ Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (React)                         │
│  ┌──────────────┬──────────────┬──────────────────────────┐  │
│  │  Dashboard   │  Recursos    │  Controle de Acesso      │  │
│  │  Áreas       │  Logs        │  Autenticação            │  │
│  └──────────────┴──────────────┴──────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓
                    tRPC API Gateway
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   Backend (Node.js)                          │
│  ┌──────────────┬──────────────┬──────────────────────────┐  │
│  │  Resources   │  Areas       │  Access Control          │  │
│  │  Logs        │  Allocations │  Authentication          │  │
│  └──────────────┴──────────────┴──────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   Banco de Dados (MySQL)                    │
│  ┌──────────────┬──────────────┬──────────────────────────┐  │
│  │  Users       │  Resources   │  Access Permissions      │  │
│  │  Areas       │  Logs        │  Allocations             │  │
│  └──────────────┴──────────────┴──────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 💻 Tecnologias Utilizadas

### Frontend
- **React 19**: Framework JavaScript para UI
- **TypeScript**: Tipagem estática
- **Tailwind CSS 4**: Estilização responsiva
- **shadcn/ui**: Componentes de UI reutilizáveis
- **tRPC**: Type-safe API calls
- **Wouter**: Roteamento SPA
- **Vite**: Build tool moderno

### Backend
- **Node.js 22**: Runtime JavaScript
- **Express 4**: Framework web
- **tRPC 11**: RPC framework type-safe
- **Drizzle ORM**: ORM para MySQL
- **Zod**: Validação de dados
- **UUID**: Geração de IDs únicos

### Banco de Dados
- **MySQL**: Banco de dados relacional
- **Drizzle Kit**: Migrations e schema management

### Ferramentas
- **pnpm**: Package manager
- **TypeScript**: Linguagem de tipagem
- **Vite**: Build tool
- **esbuild**: Bundler

---

## 🚀 Instalação e Configuração

### Pré-requisitos
- Node.js 22+
- pnpm (ou npm/yarn)
- MySQL 8+
- Git

### Passos de Instalação

1. **Clone o repositório**
```bash
git clone <seu-repositorio>
cd wayne-industries-system
```

2. **Instale as dependências**
```bash
pnpm install
```

3. **Configure as variáveis de ambiente**
Crie um arquivo `.env.local` na raiz do projeto:
```env
DATABASE_URL=mysql://usuario:senha@localhost:3306/wayne_industries
JWT_SECRET=sua_chave_secreta_aqui
VITE_APP_ID=seu_app_id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://portal.manus.im
VITE_APP_TITLE=Sistema Wayne
VITE_APP_LOGO=https://seu-logo.png
```

4. **Execute as migrações do banco de dados**
```bash
pnpm db:push
```

5. **Inicie o servidor de desenvolvimento**
```bash
pnpm dev
```

O aplicativo estará disponível em `http://localhost:3000`

---

## 📁 Estrutura do Projeto

```
wayne-industries-system/
├── client/                          # Frontend React
│   ├── src/
│   │   ├── pages/                  # Páginas da aplicação
│   │   │   ├── Home.tsx            # Dashboard principal
│   │   │   ├── Resources.tsx       # Gerenciamento de recursos
│   │   │   ├── Areas.tsx           # Áreas restritas
│   │   │   ├── Access.tsx          # Controle de acesso
│   │   │   ├── Logs.tsx            # Logs de acesso
│   │   │   └── NotFound.tsx        # Página 404
│   │   ├── components/             # Componentes reutilizáveis
│   │   │   ├── DashboardLayout.tsx # Layout principal
│   │   │   └── ui/                 # Componentes shadcn/ui
│   │   ├── lib/
│   │   │   └── trpc.ts             # Cliente tRPC
│   │   ├── App.tsx                 # Roteamento principal
│   │   ├── main.tsx                # Entrada da aplicação
│   │   └── index.css               # Estilos globais
│   ├── public/                     # Arquivos estáticos
│   └── vite.config.ts              # Configuração Vite
│
├── server/                          # Backend Node.js
│   ├── routers.ts                  # Definição de APIs tRPC
│   ├── db.ts                       # Funções de banco de dados
│   ├── storage.ts                  # Integração com S3
│   └── _core/                      # Infraestrutura interna
│       ├── trpc.ts                 # Setup tRPC
│       ├── context.ts              # Contexto de requisição
│       ├── oauth.ts                # Autenticação OAuth
│       └── ...
│
├── drizzle/                         # Schema e migrações
│   ├── schema.ts                   # Definição das tabelas
│   ├── 0001_organic_hercules.sql   # Migração principal
│   └── config.ts                   # Configuração Drizzle
│
├── shared/                          # Código compartilhado
│   ├── const.ts                    # Constantes
│   └── types.ts                    # Tipos compartilhados
│
├── package.json                     # Dependências do projeto
├── tsconfig.json                    # Configuração TypeScript
├── vite.config.ts                   # Configuração Vite
└── drizzle.config.ts                # Configuração Drizzle
```

---

## ⚙️ Funcionalidades Principais

### 1. Dashboard de Segurança
- **Estatísticas em Tempo Real**
  - Total de usuários cadastrados
  - Total de recursos
  - Alocações ativas
  - Últimos acessos

- **Histórico de Atividades**
  - Tentativas de acesso (Entrada/Saída)
  - Status (Permitido/Negado)
  - Timestamp de cada evento

### 2. Gerenciamento de Recursos
- **CRUD Completo**
  - Criar novo recurso
  - Visualizar detalhes
  - Editar informações
  - Deletar recurso

- **Tipos de Recursos**
  - Equipamentos (máquinas, ferramentas, etc.)
  - Veículos (carros, motos, etc.)
  - Dispositivos de Segurança (câmeras, alarmes, etc.)

- **Rastreamento de Status**
  - Disponível: Pronto para uso
  - Em Uso: Alocado a um usuário
  - Manutenção: Sob manutenção
  - Aposentado: Fora de serviço

### 3. Áreas Restritas
- **Criação de Áreas**
  - Nome e descrição
  - Nível de segurança (Baixa, Média, Alta, Crítica)

- **Gerenciamento de Acesso**
  - Conceder permissões por usuário
  - Revogar acesso
  - Definir data de expiração

### 4. Controle de Acesso
- **Permissões de Usuário**
  - Visualizar permissões ativas
  - Conceder novo acesso
  - Revogar permissões

- **Logs de Acesso**
  - Rastreamento de entrada/saída
  - Status de cada tentativa
  - Histórico completo por usuário

### 5. Autenticação e Autorização
- **Tipos de Usuários**
  - Funcionário: Acesso limitado
  - Gerente: Gerenciamento de recursos e acesso
  - Administrador: Controle total

- **Controle de Acesso Baseado em Roles**
  - Diferentes permissões por tipo de usuário
  - Proteção de rotas no frontend e backend
  - Validação em cada operação

---

## 🗄️ Banco de Dados

### Tabelas Principais

#### 1. **users**
Armazena informações dos usuários do sistema.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| name | TEXT | Nome completo |
| email | VARCHAR(320) | Email |
| role | ENUM | Tipo de usuário |
| department | VARCHAR(255) | Departamento |
| isActive | BOOLEAN | Status ativo/inativo |
| createdAt | TIMESTAMP | Data de criação |
| lastSignedIn | TIMESTAMP | Último login |

#### 2. **resources**
Gerencia equipamentos, veículos e dispositivos de segurança.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| name | VARCHAR(255) | Nome do recurso |
| type | ENUM | Tipo (equipment/vehicle/security_device) |
| description | TEXT | Descrição |
| location | VARCHAR(255) | Localização |
| status | ENUM | Estado (available/in_use/maintenance/retired) |
| serialNumber | VARCHAR(255) | Número de série |
| acquisitionDate | TIMESTAMP | Data de aquisição |
| createdAt | TIMESTAMP | Data de criação |
| updatedAt | TIMESTAMP | Data de atualização |

#### 3. **restrictedAreas**
Define áreas com acesso controlado.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| name | VARCHAR(255) | Nome da área |
| description | TEXT | Descrição |
| securityLevel | ENUM | Nível (low/medium/high/critical) |
| createdAt | TIMESTAMP | Data de criação |

#### 4. **accessPermissions**
Armazena permissões de acesso dos usuários.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| userId | VARCHAR(64) | Usuário |
| areaId | VARCHAR(64) | Área |
| grantedBy | VARCHAR(64) | Quem concedeu |
| grantedAt | TIMESTAMP | Data de concessão |
| expiresAt | TIMESTAMP | Data de expiração |
| createdAt | TIMESTAMP | Data de criação |

#### 5. **accessLogs**
Registra todas as tentativas de acesso.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| userId | VARCHAR(64) | Usuário |
| areaId | VARCHAR(64) | Área |
| accessType | ENUM | Tipo (entry/exit) |
| status | ENUM | Resultado (granted/denied) |
| timestamp | TIMESTAMP | Data/hora |

#### 6. **resourceAllocations**
Rastreia alocação de recursos para usuários.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| id | VARCHAR(64) | Identificador único |
| resourceId | VARCHAR(64) | Recurso |
| userId | VARCHAR(64) | Usuário |
| allocatedAt | TIMESTAMP | Data de alocação |
| returnedAt | TIMESTAMP | Data de devolução |
| notes | TEXT | Notas |

---

## 🔌 API REST (tRPC)

### Endpoints Disponíveis

#### **Auth**
```typescript
trpc.auth.me.useQuery()                    // Obter usuário atual
trpc.auth.logout.useMutation()             // Fazer logout
```

#### **Resources**
```typescript
trpc.resources.list.useQuery()             // Listar todos
trpc.resources.getById.useQuery()          // Obter por ID
trpc.resources.create.useMutation()        // Criar
trpc.resources.update.useMutation()        // Atualizar
trpc.resources.delete.useMutation()        // Deletar
```

#### **Areas**
```typescript
trpc.areas.list.useQuery()                 // Listar todas
trpc.areas.getById.useQuery()              // Obter por ID
trpc.areas.create.useMutation()            // Criar
```

#### **Access Control**
```typescript
trpc.access.grantPermission.useMutation()  // Conceder acesso
trpc.access.getUserPermissions.useQuery()  // Permissões do usuário
trpc.access.checkAccess.useQuery()         // Verificar acesso
trpc.access.revoke.useMutation()           // Revogar acesso
```

#### **Logs**
```typescript
trpc.logs.list.useQuery()                  // Listar logs
trpc.logs.getUserLogs.useQuery()           // Logs do usuário
trpc.logs.logAccess.useMutation()          // Registrar acesso
```

#### **Allocations**
```typescript
trpc.allocations.allocate.useMutation()    // Alocar recurso
trpc.allocations.return.useMutation()      // Devolver recurso
trpc.allocations.getUserAllocations.useQuery()  // Alocações do usuário
trpc.allocations.getActive.useQuery()      // Alocações ativas
```

#### **Dashboard**
```typescript
trpc.dashboard.getStats.useQuery()         // Obter estatísticas
```

---

## 🎨 Interface do Usuário

### Páginas Principais

#### 1. **Dashboard** (`/`)
Página inicial com visão geral do sistema
- Cards com estatísticas
- Histórico de atividades
- Acesso rápido a funcionalidades

#### 2. **Recursos** (`/resources`)
Gerenciamento de equipamentos, veículos e dispositivos
- Listagem completa
- Criar novo recurso
- Editar e deletar
- Filtros por tipo e status

#### 3. **Áreas Restritas** (`/areas`)
Gerenciamento de áreas com acesso controlado
- Listagem de áreas
- Criar nova área
- Nível de segurança
- Gerenciar acessos

#### 4. **Controle de Acesso** (`/access`)
Gerenciamento de permissões
- Conceder acesso
- Visualizar permissões
- Revogar acesso
- Datas de expiração

#### 5. **Logs de Acesso** (`/logs`)
Histórico de acessos
- Listagem completa
- Filtros por usuário
- Status (Permitido/Negado)
- Timestamps detalhados

---

## 🔐 Autenticação e Autorização

### Fluxo de Autenticação OAuth

```
Usuário → Clica "Entrar" → OAuth Portal → Login → Callback → Session Cookie → Dashboard
```

### Roles e Permissões

| Funcionalidade | Funcionário | Gerente | Admin |
|---|---|---|---|
| Ver Dashboard | ✅ | ✅ | ✅ |
| Criar Recurso | ❌ | ✅ | ✅ |
| Editar Recurso | ❌ | ✅ | ✅ |
| Deletar Recurso | ❌ | ❌ | ✅ |
| Criar Área | ❌ | ❌ | ✅ |
| Conceder Acesso | ❌ | ✅ | ✅ |
| Ver Logs | ❌ | ✅ | ✅ |
| Gerenciar Usuários | ❌ | ❌ | ✅ |

---

## 📖 Como Usar

### Fluxos de Usuário

#### Criar Recurso
```
1. Vá para "Recursos"
2. Clique "Novo Recurso"
3. Preencha formulário
4. Clique "Criar"
```

#### Criar Área Restrita
```
1. Vá para "Áreas Restritas"
2. Clique "Nova Área"
3. Defina nível de segurança
4. Clique "Criar"
```

#### Conceder Acesso
```
1. Vá para "Controle de Acesso"
2. Clique "Conceder Acesso"
3. Selecione usuário e área
4. Clique "Conceder"
```

#### Visualizar Logs
```
1. Vá para "Logs de Acesso"
2. Veja histórico completo
3. Filtre se necessário
4. Analise status
```

---

## 🚀 Deployment

### Build para Produção
```bash
pnpm build
```

### Variáveis de Ambiente
```env
NODE_ENV=production
DATABASE_URL=mysql://user:pass@host:3306/db
JWT_SECRET=chave_secreta_longa
VITE_APP_ID=seu_app_id
```

### Iniciar em Produção
```bash
pnpm start
```

### Plataformas Recomendadas
- **Frontend**: Vercel, Netlify
- **Backend**: Railway, Heroku
- **Banco de Dados**: AWS RDS, PlanetScale

---

## 🐛 Troubleshooting

### Erros Comuns

**Erro: Cannot find module 'uuid'**
```bash
pnpm add uuid
```

**Erro: Conexão com banco de dados**
- Verifique DATABASE_URL
- Confirme que MySQL está rodando
- Teste: `mysql -u user -p`

**Porta 3000 em uso**
```bash
lsof -i :3000
kill -9 <PID>
```

**OAuth não funciona**
- Verifique VITE_APP_ID
- Confirme OAUTH_SERVER_URL
- Valide redirect URI

---

## 📚 Recursos Adicionais

### Documentação
- [React](https://react.dev)
- [TypeScript](https://www.typescriptlang.org)
- [Tailwind CSS](https://tailwindcss.com)
- [tRPC](https://trpc.io)
- [Drizzle ORM](https://orm.drizzle.team)

### Padrões
- Componentes em `client/src/components`
- Hooks em `client/src/hooks`
- Tipos em `shared/types.ts`
- Constantes em `shared/const.ts`

---

## ✅ Checklist de Implementação

- [x] Autenticação OAuth
- [x] Autorização por roles
- [x] CRUD de recursos
- [x] Áreas restritas
- [x] Controle de acesso
- [x] Logs de acesso
- [x] Dashboard
- [x] Interface responsiva
- [x] Banco de dados
- [x] APIs tRPC
- [x] Validação de dados
- [x] Documentação

---

**Desenvolvido com ❤️ para as Indústrias Wayne**

Versão: 1.0.0 | Data: Outubro 2025 | Status: ✅ Completo

