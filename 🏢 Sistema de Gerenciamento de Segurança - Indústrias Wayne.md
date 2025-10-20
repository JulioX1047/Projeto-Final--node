# 🏢 Sistema de Gerenciamento de Segurança - Indústrias Wayne

> Uma aplicação web full-stack para controle de acesso, gerenciamento de recursos e monitoramento de segurança

[![Status](https://img.shields.io/badge/status-completo-brightgreen)]()
[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Node.js](https://img.shields.io/badge/node-22+-green)]()
[![React](https://img.shields.io/badge/react-19-blue)]()

## 📸 Screenshots

```
Dashboard → Recursos → Áreas Restritas → Controle de Acesso → Logs
```

## ✨ Características

### 🔐 Segurança
- ✅ Autenticação OAuth integrada
- ✅ Autorização baseada em roles (Funcionário, Gerente, Admin)
- ✅ Controle de acesso granular
- ✅ Logs de auditoria completos

### 📦 Gerenciamento de Recursos
- ✅ CRUD completo de recursos
- ✅ Tipos: Equipamentos, Veículos, Dispositivos de Segurança
- ✅ Rastreamento de status
- ✅ Alocação e devolução

### 📊 Dashboard
- ✅ Estatísticas em tempo real
- ✅ Histórico de acessos
- ✅ Visualização de recursos
- ✅ Monitoramento de atividades

### 🎨 Interface
- ✅ Design moderno e responsivo
- ✅ Componentes reutilizáveis
- ✅ Navegação intuitiva
- ✅ Acessibilidade WCAG 2.1

## 🚀 Quick Start

### Instalação
```bash
# 1. Clone o repositório
git clone <seu-repositorio>
cd wayne-industries-system

# 2. Instale dependências
pnpm install

# 3. Configure variáveis de ambiente
cp .env.example .env.local
# Edite .env.local com suas configurações

# 4. Execute migrações
pnpm db:push

# 5. Inicie o servidor
pnpm dev
```

Acesse: **http://localhost:3000**

Para mais detalhes, veja [GUIA_INSTALACAO.md](./GUIA_INSTALACAO.md)

## 📚 Documentação

- **[DOCUMENTACAO.md](./DOCUMENTACAO.md)** - Documentação completa do projeto
- **[GUIA_INSTALACAO.md](./GUIA_INSTALACAO.md)** - Guia de instalação passo a passo
- **[API.md](./API.md)** - Referência de APIs (tRPC)

## 🏗️ Arquitetura

```
Frontend (React + TypeScript)
        ↓
    tRPC Gateway
        ↓
Backend (Node.js + Express)
        ↓
Banco de Dados (MySQL)
```

### Stack Tecnológico

| Camada | Tecnologia |
|--------|-----------|
| Frontend | React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Node.js, Express, tRPC, Drizzle ORM |
| Banco de Dados | MySQL 8+ |
| Build | Vite, esbuild |
| Package Manager | pnpm |

## 📁 Estrutura do Projeto

```
wayne-industries-system/
├── client/                 # Frontend React
│   ├── src/
│   │   ├── pages/         # Páginas da aplicação
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── lib/           # Utilitários
│   │   └── App.tsx        # Roteamento principal
│   └── vite.config.ts
├── server/                 # Backend Node.js
│   ├── routers.ts         # APIs tRPC
│   ├── db.ts              # Funções de banco de dados
│   └── _core/             # Infraestrutura
├── drizzle/               # Schema e migrações
├── shared/                # Código compartilhado
└── package.json
```

## 🔌 API Endpoints (tRPC)

### Resources
```typescript
trpc.resources.list.useQuery()
trpc.resources.create.useMutation()
trpc.resources.update.useMutation()
trpc.resources.delete.useMutation()
```

### Areas
```typescript
trpc.areas.list.useQuery()
trpc.areas.create.useMutation()
```

### Access Control
```typescript
trpc.access.grantPermission.useMutation()
trpc.access.revoke.useMutation()
trpc.access.checkAccess.useQuery()
```

### Logs
```typescript
trpc.logs.list.useQuery()
trpc.logs.logAccess.useMutation()
```

### Dashboard
```typescript
trpc.dashboard.getStats.useQuery()
```

Veja [DOCUMENTACAO.md](./DOCUMENTACAO.md) para referência completa.

## 🔐 Autenticação

O sistema usa OAuth para autenticação. Tipos de usuários:

| Tipo | Permissões |
|------|-----------|
| **Funcionário** | Visualizar dashboard, ver seus logs |
| **Gerente** | Gerenciar recursos, conceder acesso, ver logs |
| **Administrador** | Controle total do sistema |

## 📊 Banco de Dados

### Tabelas Principais
- `users` - Usuários do sistema
- `resources` - Equipamentos, veículos, dispositivos
- `restrictedAreas` - Áreas com acesso controlado
- `accessPermissions` - Permissões de acesso
- `accessLogs` - Histórico de acessos
- `resourceAllocations` - Alocação de recursos

## 🛠️ Desenvolvimento

### Scripts Disponíveis

```bash
# Desenvolvimento
pnpm dev              # Inicia servidor de desenvolvimento
pnpm build            # Build para produção
pnpm start            # Inicia servidor de produção

# Banco de Dados
pnpm db:push          # Executa migrações
pnpm db:studio        # Interface visual do banco

# Qualidade de Código
pnpm lint             # Verifica código
pnpm type-check       # Verifica tipos TypeScript
pnpm test             # Executa testes
```

### Variáveis de Ambiente

```env
# Banco de Dados
DATABASE_URL=mysql://user:pass@localhost:3306/wayne

# Autenticação
JWT_SECRET=sua_chave_secreta

# OAuth
VITE_APP_ID=seu_app_id
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://portal.manus.im

# Aplicação
VITE_APP_TITLE=Sistema Wayne
VITE_APP_LOGO=https://seu-logo.png
```

## 🚀 Deployment

### Build para Produção
```bash
pnpm build
```

### Iniciar em Produção
```bash
pnpm start
```

### Plataformas Recomendadas
- **Frontend**: Vercel, Netlify
- **Backend**: Railway, Heroku, AWS
- **Banco de Dados**: AWS RDS, PlanetScale

## 🐛 Troubleshooting

### Erro: "Cannot find module 'uuid'"
```bash
pnpm add uuid
```

### Erro: Conexão com banco de dados
- Verifique `DATABASE_URL` em `.env.local`
- Confirme que MySQL está rodando
- Teste conexão: `mysql -u user -p`

### Erro: Porta 3000 em uso
```bash
lsof -i :3000
kill -9 <PID>
```

Veja [GUIA_INSTALACAO.md](./GUIA_INSTALACAO.md) para mais soluções.

## 📖 Como Usar

### Criar um Recurso
1. Vá para "Recursos"
2. Clique "Novo Recurso"
3. Preencha os dados
4. Clique "Criar"

### Criar Área Restrita
1. Vá para "Áreas Restritas"
2. Clique "Nova Área"
3. Defina nível de segurança
4. Clique "Criar"

### Conceder Acesso
1. Vá para "Controle de Acesso"
2. Clique "Conceder Acesso"
3. Selecione usuário e área
4. Clique "Conceder"

### Visualizar Logs
1. Vá para "Logs de Acesso"
2. Veja histórico completo
3. Filtre se necessário

## 📚 Recursos Adicionais

### Documentação Oficial
- [React](https://react.dev)
- [TypeScript](https://www.typescriptlang.org)
- [Tailwind CSS](https://tailwindcss.com)
- [tRPC](https://trpc.io)
- [Drizzle ORM](https://orm.drizzle.team)

### Comunidade
- [React Community](https://react.dev/community)
- [TypeScript Community](https://www.typescriptlang.org/community)
- [tRPC Discord](https://trpc.io/discord)

## ✅ Checklist de Implementação

- [x] Autenticação OAuth
- [x] Autorização por roles
- [x] CRUD de recursos
- [x] Áreas restritas
- [x] Controle de acesso
- [x] Logs de acesso
- [x] Dashboard
- [x] Interface responsiva
- [x] Banco de dados relacional
- [x] APIs type-safe (tRPC)
- [x] Validação de dados
- [x] Documentação completa

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📝 Licença

Este projeto foi desenvolvido como atividade final de um curso de desenvolvimento full-stack.

## 👨‍💻 Autor

Desenvolvido com ❤️ para as Indústrias Wayne

---

## 📞 Suporte

Dúvidas? Consulte:
- [DOCUMENTACAO.md](./DOCUMENTACAO.md) - Documentação completa
- [GUIA_INSTALACAO.md](./GUIA_INSTALACAO.md) - Guia de instalação
- Issues do repositório

---

**Versão:** 1.0.0  
**Status:** ✅ Completo e Testado  
**Última Atualização:** Outubro 2025

Feito com ❤️ para Gotham City 🦇

