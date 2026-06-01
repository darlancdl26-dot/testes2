# Configuração do Supabase

Este documento contém instruções detalhadas para configurar o Supabase para o projeto AutoMoto.

## 1. Criar Conta e Projeto

1. Acesse [supabase.com](https://supabase.com)
2. Clique em "Start your project"
3. Faça login com GitHub ou e-mail
4. Clique em "New Project"
5. Preencha:
   - **Name**: automoto (ou nome de sua preferência)
   - **Database Password**: Crie uma senha forte
   - **Region**: Escolha a região mais próxima
6. Clique em "Create new project"
7. Aguarde alguns minutos até o projeto ser criado

## 2. Obter Credenciais

1. No painel do projeto, clique em **Settings** (ícone de engrenagem)
2. Clique em **API**
3. Na seção "Project API keys", você verá:
   - **Project URL**: Ex: `https://xxxxxxxxxxxx.supabase.co`
   - **anon public**: Ex: `eyJhbGc...`
4. Copie esses valores para o arquivo `.env`:

```env
VITE_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGc...
```

## 3. Configurar Autenticação

A autenticação já está habilitada por padrão no Supabase!

### Configurações Recomendadas

1. Vá em **Authentication** → **Settings**
2. Em **Email Auth**:
   - ✅ Enable email confirmations (Recomendado para produção)
   - ✅ Enable email change confirmations
3. Em **Site URL**: Adicione a URL do seu app
   - Desenvolvimento: `http://localhost:5173`
   - Produção: `https://seu-dominio.vercel.app`
4. Em **Redirect URLs**: Adicione:
   - `http://localhost:5173/**`
   - `https://seu-dominio.vercel.app/**`

### Personalizar E-mails (Opcional)

1. Vá em **Authentication** → **Email Templates**
2. Você pode personalizar:
   - Confirm signup
   - Invite user
   - Magic Link
   - Change Email Address
   - Reset Password

## 4. Criar Tabelas do Banco de Dados (Opcional)

### 4.1. Tabela de Perfis

Esta tabela armazena informações adicionais dos usuários.

1. Vá em **SQL Editor**
2. Clique em "New query"
3. Cole o SQL abaixo:

```sql
-- Criar tabela de perfis
create table profiles (
  id uuid references auth.users on delete cascade,
  full_name text,
  phone text,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null,
  updated_at timestamp with time zone default timezone('utc'::text, now()) not null,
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

-- Trigger para criar perfil automaticamente quando usuário se registra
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

4. Clique em "Run"

### 4.2. Tabela de Concessionárias

```sql
create table dealerships (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  address text not null,
  city text,
  state text,
  zip_code text,
  phone text,
  email text,
  website text,
  latitude decimal,
  longitude decimal,
  created_at timestamp with time zone default timezone('utc'::text, now()),
  updated_at timestamp with time zone default timezone('utc'::text, now())
);

alter table dealerships enable row level security;

create policy "Dealerships are viewable by everyone"
  on dealerships for select
  using ( true );

-- Apenas admins podem inserir/editar
create policy "Only admins can insert dealerships"
  on dealerships for insert
  with check ( auth.jwt() ->> 'role' = 'admin' );

create policy "Only admins can update dealerships"
  on dealerships for update
  using ( auth.jwt() ->> 'role' = 'admin' );
```

### 4.3. Tabela de Veículos

```sql
create table vehicles (
  id uuid default gen_random_uuid() primary key,
  type text check (type in ('car', 'motorcycle')) not null,
  brand text not null,
  model text not null,
  year integer not null,
  price decimal not null,
  image_url text,
  description text,
  specifications jsonb,
  dealership_id uuid references dealerships(id) on delete set null,
  status text check (status in ('available', 'sold', 'reserved')) default 'available',
  featured boolean default false,
  created_at timestamp with time zone default timezone('utc'::text, now()),
  updated_at timestamp with time zone default timezone('utc'::text, now())
);

alter table vehicles enable row level security;

create policy "Vehicles are viewable by everyone"
  on vehicles for select
  using ( true );

create policy "Only admins can insert vehicles"
  on vehicles for insert
  with check ( auth.jwt() ->> 'role' = 'admin' );

create policy "Only admins can update vehicles"
  on vehicles for update
  using ( auth.jwt() ->> 'role' = 'admin' );
```

### 4.4. Tabela de Peças

```sql
create table parts (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  description text,
  price decimal not null,
  image_url text,
  brand text,
  category text,
  compatible_vehicles jsonb,
  stock integer default 0,
  created_at timestamp with time zone default timezone('utc'::text, now()),
  updated_at timestamp with time zone default timezone('utc'::text, now())
);

alter table parts enable row level security;

create policy "Parts are viewable by everyone"
  on parts for select
  using ( true );

create policy "Only admins can manage parts"
  on parts for all
  using ( auth.jwt() ->> 'role' = 'admin' );
```

### 4.5. Tabela de Pedidos

```sql
create table orders (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users on delete cascade not null,
  vehicle_id uuid references vehicles(id) on delete set null,
  payment_method text,
  total_amount decimal not null,
  down_payment decimal,
  financed_amount decimal,
  installments integer,
  status text check (status in ('pending', 'processing', 'completed', 'cancelled')) default 'pending',
  created_at timestamp with time zone default timezone('utc'::text, now()),
  updated_at timestamp with time zone default timezone('utc'::text, now())
);

alter table orders enable row level security;

create policy "Users can view their own orders"
  on orders for select
  using ( auth.uid() = user_id );

create policy "Users can create their own orders"
  on orders for insert
  with check ( auth.uid() = user_id );

create policy "Admins can view all orders"
  on orders for select
  using ( auth.jwt() ->> 'role' = 'admin' );
```

## 5. Inserir Dados de Exemplo

### Concessionárias de Exemplo

```sql
insert into dealerships (name, address, city, state, phone, email, latitude, longitude) values
  ('Toyota Center', 'Av. Principal, 1000', 'São Paulo', 'SP', '(11) 3000-1000', 'contato@toyotacenter.com', -23.550520, -46.633308),
  ('Honda Premium', 'Rua das Flores, 500', 'São Paulo', 'SP', '(11) 3000-2000', 'vendas@hondapremium.com', -23.553520, -46.636308),
  ('VW Center', 'Av. Brasil, 2500', 'São Paulo', 'SP', '(11) 3000-3000', 'atendimento@vwcenter.com', -23.548520, -46.630308);
```

### Veículos de Exemplo

```sql
insert into vehicles (type, brand, model, year, price, image_url, description, specifications, dealership_id) values
  ('car', 'Toyota', 'Corolla GLi', 2024, 145000, 'https://images.unsplash.com/photo-1621007947382-bb3c3994e3fb?w=800', 'Sedã completo e econômico', 
   '{"engine": "2.0 Flex", "transmission": "Automático CVT", "fuel": "Flex", "mileage": 0, "color": "Prata"}',
   (select id from dealerships where name = 'Toyota Center' limit 1)),
  ('car', 'Honda', 'Civic EXL', 2023, 165000, 'https://images.unsplash.com/photo-1590362891991-f776e747a588?w=800', 'Sedã esportivo premium',
   '{"engine": "2.0 Turbo", "transmission": "Automático", "fuel": "Gasolina", "mileage": 15000, "color": "Preto"}',
   (select id from dealerships where name = 'Honda Premium' limit 1));
```

## 6. Storage (Para Upload de Imagens)

### 6.1. Criar Bucket

1. Vá em **Storage**
2. Clique em "New bucket"
3. Nome: `vehicle-images`
4. Public: ✅ (se quiser que as imagens sejam públicas)
5. Clique em "Create bucket"

### 6.2. Políticas de Storage

```sql
-- Permitir upload de imagens autenticadas
create policy "Authenticated users can upload images"
  on storage.objects for insert
  with check ( bucket_id = 'vehicle-images' and auth.role() = 'authenticated' );

-- Permitir leitura pública
create policy "Public access to images"
  on storage.objects for select
  using ( bucket_id = 'vehicle-images' );
```

## 7. Verificar Conexão

No seu código, você pode testar a conexão:

```typescript
import { supabase } from './lib/supabase';

// Testar conexão
const testConnection = async () => {
  const { data, error } = await supabase.from('vehicles').select('count');
  if (error) {
    console.error('Erro de conexão:', error);
  } else {
    console.log('Conexão bem-sucedida!', data);
  }
};
```

## 8. Dicas de Segurança

1. ✅ Sempre use Row Level Security (RLS)
2. ✅ Nunca exponha a `service_role` key no frontend
3. ✅ Use a `anon` key apenas para operações públicas
4. ✅ Valide dados no backend
5. ✅ Use triggers para auditoria
6. ✅ Faça backup regular dos dados

## 9. Monitoramento

- **Dashboard**: Veja métricas em tempo real
- **Logs**: Monitore erros e queries
- **API Logs**: Veja todas as requisições
- **Database**: Monitore performance

## 10. Recursos Úteis

- [Documentação Oficial](https://supabase.com/docs)
- [Guia de Autenticação](https://supabase.com/docs/guides/auth)
- [Row Level Security](https://supabase.com/docs/guides/auth/row-level-security)
- [Storage](https://supabase.com/docs/guides/storage)
- [Community](https://github.com/supabase/supabase/discussions)

---

✅ Após seguir todos esses passos, seu Supabase estará configurado e pronto para uso!
