# Guia de Teste - AutoMoto

Este documento explica como testar o aplicativo AutoMoto localmente.

## 🧪 Testando Sem Supabase (Mock Data)

O aplicativo está configurado para funcionar com dados mockados (simulados) mesmo sem configurar o Supabase. Isso permite que você teste todas as funcionalidades da interface imediatamente.

### 1. Iniciar o Projeto

```bash
npm run dev
```

### 2. Acessar o App

Abra o navegador em: `http://localhost:5173`

### 3. Testar Funcionalidades

#### 🔐 Autenticação (Mock)

Como o Supabase não está configurado, a autenticação usará valores padrão:

**Para fazer login:**
- Acesse `/login`
- Digite qualquer e-mail e senha
- Se houver erro, verifique o console

**Para se cadastrar:**
- Acesse `/cadastro`
- Preencha o formulário
- Se houver erro, configure o Supabase

> ⚠️ **Importante**: Para usar autenticação real, você DEVE configurar o Supabase seguindo o arquivo `SUPABASE_SETUP.md`

#### 🏠 Página Inicial

- Saudação personalizada
- Cards de filtros rápidos
- Grid de veículos mais recentes
- Banners promocionais

#### 🚗 Catálogos

Teste as seguintes páginas:

1. **Automóveis** (`/automoveis`)
   - Buscar por marca ou modelo
   - Visualizar cards de carros
   - Clicar em "Simular Financiamento"
   - Clicar em "Contato com Concessionária"

2. **Motos** (`/motos`)
   - Buscar por marca ou modelo
   - Visualizar cards de motos
   - Testar funcionalidades similares

3. **Peças** (`/pecas`)
   - Buscar peças
   - Adicionar ao carrinho (notificação toast)

4. **Concessionárias** (`/concessionarias`)
   - Visualizar lista de lojas
   - Ver informações de contato
   - Verificar distância

#### 💰 Financiamento

1. Acesse `/financiamento`
2. Alterne entre "Financiar Carro" e "Financiar Moto"
3. Clique em "Simular Financiamento" em um veículo
4. Preencha:
   - Valor do veículo
   - Entrada
   - Prazo (meses)
5. Veja o cálculo da parcela em tempo real

#### 💳 Checkout

1. Acesse `/checkout`
2. Selecione uma forma de pagamento:
   - **PIX**: Visualize QR Code (mockado)
   - **Cartão de Crédito**: Preencha dados do cartão
   - **Boleto**: Informações de geração
   - **Transferência**: Dados bancários
3. Clique em "Finalizar Pedido"
4. Veja a notificação de sucesso

#### 📱 Menu Lateral

1. Clique no ícone de hambúrguer (☰) no header
2. Veja o drawer lateral abrir
3. Teste a navegação entre páginas
4. Veja informações do usuário logado
5. Teste o botão "Sair"

## 📱 Teste Responsivo

### Mobile

1. Abra DevTools (F12)
2. Clique no ícone de dispositivo móvel
3. Teste em diferentes tamanhos:
   - iPhone SE (375px)
   - iPhone 12 Pro (390px)
   - Pixel 5 (393px)
   - Samsung Galaxy S20 (360px)

### Tablet

- iPad (768px)
- iPad Pro (1024px)

### Desktop

- Laptop (1280px)
- Desktop (1920px)

## 🎨 Componentes a Testar

### Cards de Veículos

Cada card deve exibir:
- ✅ Imagem do veículo
- ✅ Badge do tipo (Carro/Moto)
- ✅ Marca e modelo
- ✅ Preço formatado
- ✅ Especificações técnicas
- ✅ Nome da concessionária
- ✅ Distância
- ✅ Botões de ação

### Modal de Financiamento

- ✅ Abertura/fechamento suave
- ✅ Campos editáveis
- ✅ Cálculo automático
- ✅ Informações do veículo
- ✅ Fechar ao clicar fora

### Formulários

Teste validações:
- ✅ Campos obrigatórios
- ✅ Formato de e-mail
- ✅ Tamanho mínimo de senha
- ✅ Confirmação de senha
- ✅ Mensagens de erro
- ✅ Estados de loading

### Notificações (Toast)

- ✅ Sucesso (verde)
- ✅ Erro (vermelho)
- ✅ Posicionamento (top-right)
- ✅ Auto-dismiss
- ✅ Múltiplas notificações

## 🔍 Checklist de Funcionalidades

### Navegação
- [ ] Header fixo no topo
- [ ] Logo clicável (volta para home)
- [ ] Menu hambúrguer funcional
- [ ] Drawer abre/fecha corretamente
- [ ] Links do menu funcionam
- [ ] Rotas protegidas redirecionam para login

### Autenticação
- [ ] Login funciona (com Supabase configurado)
- [ ] Cadastro funciona
- [ ] Esqueci senha envia e-mail
- [ ] Logout funciona
- [ ] Estado de loading
- [ ] Mensagens de erro

### Catálogos
- [ ] Busca funciona
- [ ] Filtros funcionam
- [ ] Cards renderizam corretamente
- [ ] Imagens carregam
- [ ] Preços formatados corretamente

### Financiamento
- [ ] Cálculo de parcelas correto
- [ ] Modal abre/fecha
- [ ] Campos editáveis
- [ ] Atualização em tempo real

### Checkout
- [ ] Seleção de método de pagamento
- [ ] Formulários condicionais
- [ ] Validação de campos
- [ ] Submissão funciona

### UI/UX
- [ ] Responsivo em mobile
- [ ] Responsivo em tablet
- [ ] Responsivo em desktop
- [ ] Transições suaves
- [ ] Hover states
- [ ] Focus states
- [ ] Loading states
- [ ] Estados vazios

## 🐛 Problemas Comuns

### Erro: "Supabase credentials not found"

**Solução**: Isso é normal se você não configurou o Supabase. O app funcionará com dados mockados. Para resolver:
1. Configure o Supabase (veja `SUPABASE_SETUP.md`)
2. Adicione as credenciais no `.env`

### Autenticação não funciona

**Solução**: Você precisa configurar o Supabase para autenticação real.

### Imagens não carregam

**Solução**: As imagens vêm do Unsplash. Verifique sua conexão com a internet.

### Build falha

**Solução**:
```bash
# Limpar cache
rm -rf node_modules
rm package-lock.json

# Reinstalar
npm install

# Build novamente
npm run build
```

## ✅ Teste de Produção

Antes de fazer deploy:

```bash
# Build
npm run build

# Preview local do build
npm run preview
```

Acesse `http://localhost:4173` e teste tudo novamente.

## 📊 Métricas de Qualidade

### Performance
- [ ] First Contentful Paint < 1.8s
- [ ] Time to Interactive < 3.8s
- [ ] Speed Index < 3.4s
- [ ] Lighthouse Score > 90

### Acessibilidade
- [ ] Textos legíveis
- [ ] Contraste adequado
- [ ] Navegação por teclado
- [ ] Screen reader friendly
- [ ] ARIA labels

### SEO
- [ ] Meta tags presentes
- [ ] Título descritivo
- [ ] Estrutura semântica HTML

## 🎯 Próximos Passos

Após testar localmente:

1. Configure o Supabase (obrigatório para produção)
2. Faça deploy na Vercel
3. Teste em produção
4. Configure domínio customizado
5. Configure analytics
6. Monitore erros

## 📝 Reportar Bugs

Se encontrar problemas:

1. Verifique o console do navegador (F12)
2. Verifique o console do terminal
3. Anote os passos para reproduzir
4. Tire screenshots
5. Crie uma issue no GitHub

---

✨ **Divirta-se testando o AutoMoto!**
