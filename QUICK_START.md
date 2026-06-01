# ⚡ Quick Start - AutoMoto

Guia rápido para começar em **5 minutos**!

## 🚀 Instalação Rápida

```bash
# 1. Clone o projeto
git clone <seu-repositorio>
cd automoto

# 2. Instale dependências
npm install

# 3. Configure ambiente (opcional para testar)
cp .env.example .env

# 4. Inicie o servidor
npm run dev
```

✅ Pronto! Acesse http://localhost:5173

## 🎯 Primeiros Passos

### 1️⃣ Explorar a Interface (SEM configurar Supabase)

O app funciona com **dados mockados** por padrão!

- Acesse `/login` e tente fazer login
- Navegue pelas páginas usando o menu hambúrguer (☰)
- Teste o simulador de financiamento
- Explore os catálogos de veículos

### 2️⃣ Configurar Supabase (Para produção)

```bash
# 1. Criar conta no Supabase
https://supabase.com

# 2. Criar novo projeto

# 3. Copiar credenciais
Settings → API → copiar URL e anon key

# 4. Adicionar ao .env
VITE_SUPABASE_URL=sua_url
VITE_SUPABASE_ANON_KEY=sua_chave
```

📖 Guia completo: `SUPABASE_SETUP.md`

### 3️⃣ Deploy na Vercel

```bash
# Via GitHub (Recomendado)
1. Push para GitHub
2. Conectar no Vercel
3. Adicionar variáveis de ambiente
4. Deploy!

# Via CLI
npm i -g vercel
vercel login
vercel --prod
```

📖 Guia completo: `DEPLOY.md`

## 📚 Documentação

| Arquivo | Descrição |
|---------|-----------|
| `README.md` | Documentação principal |
| `SUPABASE_SETUP.md` | Configurar banco de dados |
| `SUPABASE_INTEGRATION.md` | Integrar dados reais |
| `DEPLOY.md` | Deploy na Vercel |
| `TESTING_GUIDE.md` | Como testar o app |
| `PROJECT_INFO.md` | Informações do projeto |

## 🛠️ Comandos Úteis

```bash
# Desenvolvimento
npm run dev          # Iniciar servidor dev
npm run build        # Build para produção
npm run preview      # Preview do build

# Deploy
vercel               # Deploy de preview
vercel --prod        # Deploy de produção
```

## 📱 Estrutura de Páginas

| Rota | Descrição | Autenticação |
|------|-----------|--------------|
| `/login` | Tela de login | Pública |
| `/cadastro` | Criar conta | Pública |
| `/` | Página inicial | Protegida |
| `/automoveis` | Catálogo de carros | Protegida |
| `/motos` | Catálogo de motos | Protegida |
| `/pecas` | Catálogo de peças | Protegida |
| `/concessionarias` | Listagem de lojas | Protegida |
| `/financiamento` | Simulador | Protegida |
| `/checkout` | Finalizar compra | Protegida |

## 🎨 Componentes Principais

```typescript
// Header com menu
<Header />

// Card de veículo
<VehicleCard 
  vehicle={vehicle}
  onContact={() => {}}
  onFinance={() => {}}
/>

// Modal de financiamento
<FinanceModal 
  open={true}
  vehicle={vehicle}
  onOpenChange={() => {}}
/>

// Rota protegida
<ProtectedRoute>
  <YourComponent />
</ProtectedRoute>
```

## 🔧 Configuração do Supabase

### Mínimo necessário:

1. **Criar projeto** no Supabase
2. **Copiar credenciais** (URL + anon key)
3. **Adicionar ao .env**
4. **Restart** do servidor dev

### Para dados reais:

Execute no SQL Editor do Supabase:

```sql
-- Criar tabelas
create table vehicles (...);
create table dealerships (...);
create table orders (...);

-- Ativar RLS
alter table vehicles enable row level security;

-- Criar políticas
create policy "..." on vehicles ...;
```

📖 SQL completo em: `SUPABASE_SETUP.md`

## ⚠️ Troubleshooting

### Erro: "Module not found"
```bash
rm -rf node_modules package-lock.json
npm install
```

### Erro: "Supabase not configured"
- É normal! O app funciona com dados mockados
- Configure depois se quiser dados reais

### Erro: "Build failed"
```bash
npm run build
# Veja os erros e corrija
```

### Porta 5173 em uso
```bash
# Edite vite.config.ts
server: {
  port: 3000
}
```

## 🎯 Próximos Passos

### Desenvolvimento
1. ✅ Instalar e rodar local
2. ✅ Explorar interface
3. 📝 Configurar Supabase (opcional)
4. 🎨 Customizar design
5. 💾 Integrar dados reais
6. 🧪 Testar funcionalidades

### Deploy
1. 🔐 Configurar Supabase
2. 📤 Push para GitHub
3. 🚀 Deploy na Vercel
4. ✅ Testar em produção
5. 🌐 Configurar domínio

## 💡 Dicas

### Para Desenvolvedores

```typescript
// Use os hooks customizados
const { user } = useAuth();

// Toast para feedback
toast.success('Sucesso!');
toast.error('Erro!');

// Tipos TypeScript estão em src/types
import { Vehicle, User } from '../types';
```

### Para Designers

- Cores: Edite `src/index.css`
- Componentes: `src/components/ui/`
- Layout: `src/layouts/MainLayout.tsx`

### Para Product Managers

- Mock data: Dentro de cada página
- Fluxos: Veja `TESTING_GUIDE.md`
- Features: Veja `PROJECT_INFO.md`

## 📊 Checklist de Lançamento

- [ ] App roda localmente
- [ ] Supabase configurado
- [ ] Build funciona
- [ ] Deploy na Vercel
- [ ] URLs configuradas no Supabase
- [ ] Autenticação funciona
- [ ] Testado em mobile
- [ ] Testado em desktop
- [ ] Domínio configurado (opcional)
- [ ] Analytics configurado (opcional)

## 🆘 Precisa de Ajuda?

### Documentação
- 📖 `README.md` - Guia completo
- 🔧 `SUPABASE_SETUP.md` - Setup do banco
- 🚀 `DEPLOY.md` - Deploy Vercel
- 🧪 `TESTING_GUIDE.md` - Como testar

### Links Úteis
- [React Docs](https://react.dev)
- [Vite Docs](https://vitejs.dev)
- [Supabase Docs](https://supabase.com/docs)
- [Tailwind Docs](https://tailwindcss.com)
- [Vercel Docs](https://vercel.com/docs)

### Comunidade
- GitHub Issues
- Stack Overflow
- Discord do Supabase
- Reddit r/reactjs

---

## 🎉 Pronto para começar!

```bash
npm run dev
```

Acesse http://localhost:5173 e comece a desenvolver! 🚀

---

**Dúvidas?** Leia os outros guias ou abra uma issue!
