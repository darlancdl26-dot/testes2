# 🚀 Guia de Deploy na Vercel

Este guia mostra como fazer deploy do AutoMoto na Vercel em poucos minutos.

## Pré-requisitos

- ✅ Conta no GitHub
- ✅ Conta na Vercel (gratuita)
- ✅ Supabase configurado (veja SUPABASE_SETUP.md)
- ✅ Código funcionando localmente

## Método 1: Deploy via GitHub (Recomendado)

### Passo 1: Criar Repositório no GitHub

```bash
# Inicializar git (se ainda não fez)
git init

# Adicionar arquivos
git add .

# Commit
git commit -m "Initial commit - AutoMoto"

# Criar repositório no GitHub e adicionar remote
git remote add origin https://github.com/seu-usuario/automoto.git

# Push
git push -u origin main
```

### Passo 2: Conectar com Vercel

1. Acesse [vercel.com](https://vercel.com)
2. Faça login com sua conta GitHub
3. Clique em **"Add New..."** → **"Project"**
4. Selecione o repositório `automoto`
5. Clique em **"Import"**

### Passo 3: Configurar Build

A Vercel detectará automaticamente que é um projeto Vite. Verifique se as configurações estão corretas:

- **Framework Preset**: Vite
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

### Passo 4: Adicionar Variáveis de Ambiente

1. Clique em **"Environment Variables"**
2. Adicione as seguintes variáveis:

```
VITE_SUPABASE_URL = sua_url_do_supabase
VITE_SUPABASE_ANON_KEY = sua_chave_anon_do_supabase
```

**Como obter essas variáveis:**
- Acesse seu projeto no Supabase
- Vá em Settings → API
- Copie "Project URL" e "anon public key"

3. Clique em **"Add"** para cada variável

### Passo 5: Deploy

1. Clique em **"Deploy"**
2. Aguarde alguns minutos
3. ✅ Pronto! Seu app está no ar!

### Passo 6: Configurar Domínio (Opcional)

1. Vá em **"Settings"** → **"Domains"**
2. Adicione seu domínio customizado
3. Configure o DNS conforme instruções
4. Aguarde propagação (pode levar até 48h)

---

## Método 2: Deploy via CLI

### Passo 1: Instalar Vercel CLI

```bash
npm install -g vercel
```

### Passo 2: Login

```bash
vercel login
```

Siga as instruções para fazer login.

### Passo 3: Deploy de Desenvolvimento

```bash
vercel
```

Isso criará um deploy de preview.

### Passo 4: Adicionar Variáveis de Ambiente

```bash
vercel env add VITE_SUPABASE_URL
# Cole o valor quando solicitado

vercel env add VITE_SUPABASE_ANON_KEY
# Cole o valor quando solicitado
```

Selecione os ambientes:
- Production
- Preview
- Development

### Passo 5: Deploy de Produção

```bash
vercel --prod
```

---

## Método 3: Deploy Manual (Menos Comum)

### Passo 1: Build Local

```bash
npm run build
```

### Passo 2: Upload Manual

1. Acesse [vercel.com](https://vercel.com)
2. Clique em **"Add New..."** → **"Project"**
3. Clique em **"Browse"**
4. Selecione a pasta `dist`
5. Configure variáveis de ambiente
6. Deploy!

---

## Configuração Pós-Deploy

### 1. Atualizar URLs no Supabase

No painel do Supabase:

1. Vá em **Authentication** → **URL Configuration**
2. Em **Site URL**, adicione:
   ```
   https://seu-app.vercel.app
   ```
3. Em **Redirect URLs**, adicione:
   ```
   https://seu-app.vercel.app/**
   https://seu-app.vercel.app/login
   https://seu-app.vercel.app/cadastro
   ```

### 2. Testar Autenticação

1. Acesse seu app em produção
2. Tente fazer login
3. Tente criar uma conta
4. Verifique se recebe e-mails do Supabase

### 3. Configurar E-mails (Opcional)

Por padrão, o Supabase envia e-mails genéricos. Para personalizar:

1. No Supabase, vá em **Settings** → **Authentication**
2. Configure SMTP customizado (Gmail, SendGrid, etc.)
3. Personalize templates em **Email Templates**

---

## CI/CD Automático

Após o deploy inicial, toda vez que você fizer push para o GitHub:

```bash
git add .
git commit -m "Nova funcionalidade"
git push
```

A Vercel automaticamente:
1. ✅ Detecta o push
2. ✅ Roda o build
3. ✅ Faz deploy
4. ✅ Envia notificação

### Branches

- `main` ou `master` → Deploy de produção
- Outras branches → Deploy de preview

---

## Monitoramento

### Analytics da Vercel

1. Vá em seu projeto na Vercel
2. Clique em **"Analytics"**
3. Veja métricas de:
   - Visitas
   - Performance
   - Core Web Vitals
   - Erros

### Logs

1. Clique em **"Deployments"**
2. Selecione um deploy
3. Clique em **"Functions"**
4. Veja logs em tempo real

---

## Otimizações

### 1. Performance

```json
// vercel.json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

### 2. Redirects

```json
// vercel.json
{
  "redirects": [
    {
      "source": "/home",
      "destination": "/",
      "permanent": true
    }
  ]
}
```

### 3. Rewrites (SPA)

Já configurado em `vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## Troubleshooting

### Erro: "Build failed"

**Solução:**
1. Verifique os logs na Vercel
2. Teste build localmente: `npm run build`
3. Verifique variáveis de ambiente

### Erro: "Function timeout"

**Solução:**
1. Otimize código assíncrono
2. Use serverless functions separadas
3. Aumente timeout nas configurações

### Erro: "Environment variables not found"

**Solução:**
1. Verifique se adicionou as variáveis corretamente
2. Use o prefixo `VITE_` para variáveis do Vite
3. Faça redeploy após adicionar variáveis

### Erro: "Authentication redirect failed"

**Solução:**
1. Adicione URLs no Supabase
2. Verifique configuração de CORS
3. Limpe cache do navegador

---

## Comandos Úteis

```bash
# Ver lista de deploys
vercel ls

# Ver logs de produção
vercel logs

# Ver logs de um deploy específico
vercel logs [deployment-url]

# Remover deploy antigo
vercel rm [deployment-url]

# Ver informações do projeto
vercel inspect

# Abrir deploy no navegador
vercel open

# Adicionar domínio
vercel domains add example.com

# Listar domínios
vercel domains ls

# Remover domínio
vercel domains rm example.com
```

---

## Checklist Pré-Deploy

Antes de fazer deploy para produção:

- [ ] Build funciona localmente: `npm run build`
- [ ] Preview funciona: `npm run preview`
- [ ] Todos os testes passam
- [ ] Variáveis de ambiente configuradas
- [ ] Supabase configurado
- [ ] URLs atualizadas no Supabase
- [ ] .gitignore correto (não commit .env)
- [ ] README.md atualizado
- [ ] Código sem console.log desnecessários
- [ ] Imagens otimizadas
- [ ] Lighthouse score > 90

---

## Checklist Pós-Deploy

Depois do deploy:

- [ ] App carrega corretamente
- [ ] Login funciona
- [ ] Cadastro funciona
- [ ] E-mails são enviados
- [ ] Navegação funciona
- [ ] Responsivo em mobile
- [ ] Sem erros no console
- [ ] Analytics configurado
- [ ] Domínio customizado (se aplicável)
- [ ] SSL/HTTPS ativo
- [ ] SEO tags corretas

---

## Recursos

- [Documentação Vercel](https://vercel.com/docs)
- [Guia Vite + Vercel](https://vercel.com/guides/deploying-vite-with-vercel)
- [Environment Variables](https://vercel.com/docs/concepts/projects/environment-variables)
- [Custom Domains](https://vercel.com/docs/concepts/projects/custom-domains)
- [Serverless Functions](https://vercel.com/docs/concepts/functions/serverless-functions)

---

## Custos

### Plano Hobby (Gratuito)

- ✅ Deploy ilimitados
- ✅ SSL automático
- ✅ 100 GB bandwidth/mês
- ✅ Domínio personalizado
- ✅ Analytics básico

### Plano Pro ($20/mês)

- Tudo do Hobby +
- ✅ Mais bandwidth
- ✅ Analytics avançado
- ✅ Suporte prioritário
- ✅ Colaboradores ilimitados

---

## Próximos Passos

Após deploy bem-sucedido:

1. 📊 Configure Google Analytics
2. 🔍 Configure Google Search Console
3. 📱 Teste em dispositivos reais
4. 🐛 Configure Sentry para tracking de erros
5. 📈 Configure monitoring (UptimeRobot, etc.)
6. 💬 Adicione chat support (Intercom, etc.)
7. 📧 Configure newsletter
8. 🎨 Otimize imagens (Cloudinary, etc.)

---

✨ **Parabéns! Seu AutoMoto está no ar!**

Compartilhe com o mundo: https://seu-app.vercel.app
