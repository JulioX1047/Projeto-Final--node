# Guia de Instalação Rápida - Wayne Industries System

## 🚀 Instalação em 5 Passos

### 1️⃣ Extrair o Projeto
```bash
unzip wayne-industries-system.zip
cd wayne-industries-system
```

### 2️⃣ Instalar Dependências
```bash
pnpm install
# ou
npm install
# ou
yarn install
```

### 3️⃣ Configurar Banco de Dados
Crie um arquivo `.env.local` na raiz do projeto:

```env
# Banco de Dados
DATABASE_URL=mysql://root:senha@localhost:3306/wayne_industries

# Autenticação
JWT_SECRET=sua_chave_secreta_muito_longa_aqui

# OAuth (Manus)
VITE_APP_ID=seu_app_id_aqui
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://portal.manus.im

# Aplicação
VITE_APP_TITLE=Sistema Wayne
VITE_APP_LOGO=https://seu-logo.png
```

### 4️⃣ Executar Migrações
```bash
pnpm db:push
```

### 5️⃣ Iniciar o Servidor
```bash
pnpm dev
```

Acesse: **http://localhost:3000**

---

## 📋 Pré-requisitos

- ✅ Node.js 22+
- ✅ pnpm 10+
- ✅ MySQL 8+
- ✅ Git (opcional)

---

## 🔧 Variáveis de Ambiente Detalhadas

### Banco de Dados
```env
DATABASE_URL=mysql://usuario:senha@localhost:3306/nome_banco
```
Formato: `mysql://[user]:[password]@[host]:[port]/[database]`

### Autenticação
```env
JWT_SECRET=chave_muito_longa_e_segura_com_caracteres_especiais_123!@#
```
Recomendado: Mínimo 32 caracteres

### OAuth Manus
```env
VITE_APP_ID=seu_id_de_aplicacao
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://portal.manus.im
```

### Branding
```env
VITE_APP_TITLE=Sistema de Gerenciamento Wayne
VITE_APP_LOGO=https://seu-dominio.com/logo.png
```

---

## 🗄️ Criar Banco de Dados MySQL

```bash
# Conectar ao MySQL
mysql -u root -p

# Criar banco de dados
CREATE DATABASE wayne_industries CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Criar usuário
CREATE USER 'wayne'@'localhost' IDENTIFIED BY 'senha_segura';

# Conceder permissões
GRANT ALL PRIVILEGES ON wayne_industries.* TO 'wayne'@'localhost';
FLUSH PRIVILEGES;

# Sair
EXIT;
```

Depois configure no `.env.local`:
```env
DATABASE_URL=mysql://wayne:senha_segura@localhost:3306/wayne_industries
```

---

## 📝 Scripts Disponíveis

```bash
# Desenvolvimento
pnpm dev              # Inicia servidor de desenvolvimento

# Build
pnpm build            # Compila para produção
pnpm start            # Inicia servidor de produção

# Banco de Dados
pnpm db:push          # Executa migrações
pnpm db:studio        # Abre interface visual do banco

# Linting
pnpm lint             # Verifica código
pnpm type-check       # Verifica tipos TypeScript

# Testes
pnpm test             # Executa testes
```

---

## ✅ Verificação de Instalação

### 1. Verificar Node.js
```bash
node --version  # Deve ser v22+
pnpm --version  # Deve ser 10+
```

### 2. Verificar MySQL
```bash
mysql --version
mysql -u root -p -e "SELECT 1;"
```

### 3. Verificar Projeto
```bash
cd wayne-industries-system
pnpm install
pnpm build
```

### 4. Acessar Aplicação
```
http://localhost:3000
```

---

## 🔑 Usuários Padrão

Após executar as migrações, você pode criar usuários:

### Via Dashboard (Recomendado)
1. Acesse http://localhost:3000
2. Faça login com OAuth
3. Será criado automaticamente

### Via Banco de Dados (Alternativo)
```sql
INSERT INTO users (id, name, email, role, department, isActive, createdAt, lastSignedIn)
VALUES (
  'user-123',
  'João Silva',
  'joao@wayne.com',
  'admin',
  'Segurança',
  true,
  NOW(),
  NOW()
);
```

---

## 🚨 Erros Comuns e Soluções

### ❌ "Cannot find module 'uuid'"
```bash
pnpm add uuid
pnpm add -D @types/uuid
```

### ❌ "ECONNREFUSED - Conexão recusada"
Verifique se MySQL está rodando:
```bash
# Linux/Mac
sudo systemctl start mysql
# ou
brew services start mysql

# Windows
net start MySQL80
```

### ❌ "Port 3000 already in use"
```bash
# Encontre o processo
lsof -i :3000
# Mate o processo
kill -9 <PID>
```

### ❌ "Access denied for user"
Verifique DATABASE_URL no `.env.local`:
```bash
# Teste conexão
mysql -u seu_usuario -p -h localhost -D wayne_industries
```

### ❌ "ENOTFOUND api.manus.im"
Verifique sua conexão com internet e OAUTH_SERVER_URL

---

## 🎯 Próximos Passos

1. **Criar Recursos**
   - Vá para "Recursos"
   - Clique "Novo Recurso"
   - Preencha os dados

2. **Criar Áreas**
   - Vá para "Áreas Restritas"
   - Clique "Nova Área"
   - Defina nível de segurança

3. **Conceder Acesso**
   - Vá para "Controle de Acesso"
   - Clique "Conceder Acesso"
   - Selecione usuário e área

4. **Monitorar Logs**
   - Vá para "Logs de Acesso"
   - Visualize histórico
   - Analise tentativas

---

## 📞 Suporte

### Documentação Completa
Veja `DOCUMENTACAO.md` para documentação detalhada

### Recursos Úteis
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [tRPC Docs](https://trpc.io/docs)
- [Drizzle ORM](https://orm.drizzle.team)

### Troubleshooting
1. Verifique `.env.local`
2. Confirme banco de dados
3. Verifique logs do console
4. Consulte DOCUMENTACAO.md

---

## 🎉 Pronto!

Seu sistema está instalado e pronto para usar!

**Acesse:** http://localhost:3000

Bom desenvolvimento! 🚀

