# AutoMoto - Marketplace de Veículos

Aplicativo web responsivo para venda de automóveis e motos com autenticação e sistema de financiamento.

## 🚀 Tecnologias

- **React 19** com TypeScript
- **Vite** para build e desenvolvimento
- **Tailwind CSS 4** para estilização
- **Supabase** para autenticação e banco de dados
- **React Router** para navegação
- **Shadcn/ui** componentes
- **Lucide React** para ícones
- **Sonner** para notificações

## 📋 Pré-requisitos

- Node.js 18+ instalado
- Conta no Supabase (gratuita)

## 🔧 Configuração Local

### 1. Clone o repositório

```bash
git clone <seu-repositorio>
cd automoto
```

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto baseado no `.env.example`:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

#### Como obter as credenciais do Supabase:

1. Acesse [supabase.com](https://supabase.com) e crie uma conta
2. Crie um novo projeto
3. Vá em **Settings** → **API**
4. Copie a **Project URL** e cole em `VITE_SUPABASE_URL`
5. Copie a **anon/public key** e cole em `VITE_SUPABASE_ANON_KEY`

### 4. Execute o projeto

```bash
npm run dev
```

O aplicativo estará disponível em `http://localhost:5173`

## 🗄️ Estrutura do Banco de Dados (Supabase)

Para configurar o banco de dados no Supabase, execute os seguintes SQL no SQL Editor:

### Tabela de Perfis de Usuário (Opcional)

```sql
-- Criar tabela de perfis
create table profiles (
  id uuid references auth.users on delete cascade,
  full_name text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null,
  primary key (id)
);

-- Habilitar Row Level Security
alter table profiles enable row level security;

-- Políticas de segurança
create policy "Public profiles are viewable by everyone"
  on profiles for select
  using ( true );

create policy "Users can insert their own profile"
  on profiles for insert
  with check ( auth.uid() = id );

create policy "Users can update own profile"
  on profiles for update
  using ( auth.uid() = id );

-- Trigger para criar perfil automaticamente
create function public.handle_new_user()
returns trigger as $$
begin
  insert into public.profiles (id, full_name)
  values (new.id, new.raw_user_meta_data->>'full_name');
  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute procedure public.handle_new_user();
```

### Tabelas de Veículos (Opcional - para dados reais)

```sql
-- Criar tabela de concessionárias
create table dealerships (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  address text not null,
  phone text,
  email text,
  latitude decimal,
  longitude decimal,
  created_at timestamp with time zone default timezone('utc'::text, now())
);

-- Criar tabela de veículos
create table vehicles (
  id uuid default gen_random_uuid() primary key,
  type text check (type in ('car', 'motorcycle')),
  brand text not null,
  model text not null,
  year integer not null,
  price decimal not null,
  image_url text,
  description text,
  specifications jsonb,
  dealership_id uuid references dealerships(id),
  created_at timestamp with time zone default timezone('utc'::text, now())
);

-- Habilitar Row Level Security
alter table dealerships enable row level security;
alter table vehicles enable row level security;

-- Políticas (permitir leitura pública)
create policy "Dealerships are viewable by everyone"
  on dealerships for select
  using ( true );

create policy "Vehicles are viewable by everyone"
  on vehicles for select
  using ( true );
```

## 📱 Funcionalidades

### ✅ Autenticação
- Login com e-mail e senha
- Cadastro de novos usuários
- Recuperação de senha
- Proteção de rotas

### ✅ Catálogos
- **Automóveis**: Listagem de carros com filtros
- **Motocicletas**: Listagem de motos com filtros
- **Peças**: Catálogo de peças automotivas
- **Concessionárias**: Listagem de lojas

### ✅ Financiamento
- Simulador de financiamento
- Cálculo de parcelas
- Suporte para carros e motos

### ✅ Checkout
- Múltiplas formas de pagamento:
  - PIX
  - Cartão de Crédito
  - Boleto
  - Transferência Bancária
- Formulários dinâmicos por método

### ✅ UI/UX
- Design responsivo (Mobile-first)
- Header fixo com menu hambúrguer
- Drawer lateral para navegação
- Cards informativos de veículos
- Notificações toast
- Loading states

## 🚀 Deploy na Vercel

### Método 1: Via GitHub

1. Faça push do código para o GitHub
2. Acesse [vercel.com](https://vercel.com)
3. Clique em "New Project"
4. Importe seu repositório
5. Configure as variáveis de ambiente:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
6. Clique em "Deploy"

### Método 2: Via CLI

```bash
# Instalar Vercel CLI
npm i -g vercel

# Login
vercel login

# Deploy
vercel

# Adicionar variáveis de ambiente
vercel env add VITE_SUPABASE_URL
vercel env add VITE_SUPABASE_ANON_KEY

# Deploy para produção
vercel --prod
```

## 📁 Estrutura de Pastas

```
src/
├── components/        # Componentes reutilizáveis
│   ├── ui/           # Componentes de UI (shadcn/ui)
│   ├── Header.tsx
│   ├── VehicleCard.tsx
│   ├── FinanceModal.tsx
│   ├── ProtectedRoute.tsx
│   └── Toaster.tsx
├── contexts/         # Contexts do React
│   └── AuthContext.tsx
├── layouts/          # Layouts da aplicação
│   └── MainLayout.tsx
├── lib/              # Configurações e utilitários
│   └── supabase.ts
├── pages/            # Páginas da aplicação
│   ├── Login.tsx
│   ├── Register.tsx
│   ├── Home.tsx
│   ├── Financing.tsx
│   ├── Automobiles.tsx
│   ├── Motorcycles.tsx
│   ├── Parts.tsx
│   ├── Dealerships.tsx
│   └── Checkout.tsx
├── types/            # Tipos TypeScript
│   └── index.ts
└── utils/            # Funções utilitárias
    └── cn.ts
```

## 🎨 Componentes Shadcn/ui Criados

- Button
- Card
- Input
- Label
- Badge
- Dialog
- Drawer
- Skeleton

## 🔐 Segurança

- Rotas protegidas com autenticação
- Validação de formulários
- Tratamento de erros
- TypeScript estrito
- Row Level Security no Supabase

## 📝 Próximos Passos (Integração com Banco)

1. Conectar os dados mockados ao Supabase
2. Implementar CRUD de veículos
3. Sistema de favoritos
4. Chat com concessionárias
5. Upload de imagens
6. Sistema de avaliações
7. Histórico de compras
8. Painel administrativo

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT.

## 👨‍💻 Autor

Desenvolvido com ❤️ para o marketplace de veículos AutoMoto.
