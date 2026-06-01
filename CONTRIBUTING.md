# 🤝 Guia de Contribuição - AutoMoto

Obrigado por considerar contribuir com o AutoMoto! Este documento fornece diretrizes para contribuir com o projeto.

## 📋 Índice

1. [Código de Conduta](#código-de-conduta)
2. [Como Contribuir](#como-contribuir)
3. [Padrões de Código](#padrões-de-código)
4. [Processo de Pull Request](#processo-de-pull-request)
5. [Reportar Bugs](#reportar-bugs)
6. [Sugerir Features](#sugerir-features)

## 🤗 Código de Conduta

### Nosso Compromisso

Estamos comprometidos em tornar a participação neste projeto uma experiência livre de assédio para todos.

### Padrões

Exemplos de comportamento que contribuem para um ambiente positivo:

- ✅ Usar linguagem acolhedora e inclusiva
- ✅ Respeitar pontos de vista e experiências diferentes
- ✅ Aceitar críticas construtivas com elegância
- ✅ Focar no que é melhor para a comunidade
- ✅ Mostrar empatia com outros membros

Exemplos de comportamento inaceitável:

- ❌ Uso de linguagem ou imagens sexualizadas
- ❌ Comentários insultuosos ou depreciativos
- ❌ Assédio público ou privado
- ❌ Publicar informações privadas de outros
- ❌ Outras condutas antiéticas ou não profissionais

## 🚀 Como Contribuir

### 1. Fork o Projeto

```bash
# Clique em "Fork" no GitHub
# Clone seu fork
git clone https://github.com/seu-usuario/automoto.git
cd automoto
```

### 2. Configure o Ambiente

```bash
# Instale dependências
npm install

# Configure variáveis de ambiente
cp .env.example .env

# Inicie o servidor
npm run dev
```

### 3. Crie uma Branch

```bash
# Para nova feature
git checkout -b feature/minha-feature

# Para bugfix
git checkout -b fix/corrigir-bug

# Para documentação
git checkout -b docs/melhorar-readme
```

### 4. Faça suas Alterações

Siga os [Padrões de Código](#padrões-de-código) abaixo.

### 5. Commit

```bash
git add .
git commit -m "Add: Minha feature incrível"
```

### 6. Push

```bash
git push origin feature/minha-feature
```

### 7. Abra um Pull Request

No GitHub, abra um PR do seu fork para o repositório principal.

## 📝 Padrões de Código

### TypeScript

```typescript
// ✅ BOM
interface User {
  id: string;
  name: string;
  email: string;
}

const getUser = async (id: string): Promise<User> => {
  const { data } = await supabase.from('users').select('*').eq('id', id);
  return data;
};

// ❌ EVITE
const getUser = async (id) => {
  const data = await supabase.from('users').select('*').eq('id', id);
  return data;
};
```

### React Components

```typescript
// ✅ BOM - Functional Component com TypeScript
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

const Button: React.FC<ButtonProps> = ({ label, onClick, disabled = false }) => {
  return (
    <button onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
};

// ❌ EVITE - Sem tipos
const Button = ({ label, onClick, disabled }) => {
  return <button onClick={onClick} disabled={disabled}>{label}</button>;
};
```

### Naming Conventions

```typescript
// Componentes: PascalCase
const VehicleCard = () => {};

// Funções: camelCase
const calculateDistance = () => {};

// Constantes: UPPER_SNAKE_CASE
const MAX_VEHICLES = 100;

// Arquivos de componentes: PascalCase.tsx
VehicleCard.tsx

// Arquivos de utils: camelCase.ts
calculateDistance.ts
```

### Estrutura de Pastas

```
src/
├── components/
│   ├── ui/              # Componentes base
│   └── [Feature].tsx    # Componentes específicos
├── pages/               # Páginas/Rotas
├── hooks/               # Custom hooks
├── contexts/            # React Contexts
├── utils/               # Funções utilitárias
├── types/               # TypeScript types
└── lib/                 # Configurações
```

### Imports

```typescript
// Ordem de imports
// 1. React e libs externas
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';

// 2. Componentes internos
import { Button } from '../components/ui/button';
import VehicleCard from '../components/VehicleCard';

// 3. Hooks e contexts
import { useAuth } from '../contexts/AuthContext';

// 4. Types
import { Vehicle } from '../types';

// 5. Utils e libs
import { supabase } from '../lib/supabase';
import { cn } from '../utils/cn';
```

### CSS/Tailwind

```tsx
// ✅ BOM - Classes organizadas
<div className="flex flex-col items-center justify-center gap-4 p-6 bg-white rounded-lg shadow-md">

// ✅ BOM - Usando cn() para classes condicionais
<button className={cn(
  "px-4 py-2 rounded-md",
  isActive ? "bg-blue-600 text-white" : "bg-gray-200 text-gray-900"
)}>

// ❌ EVITE - Classes desorganizadas
<div className="p-6 flex bg-white rounded-lg flex-col shadow-md items-center gap-4 justify-center">
```

### Comentários

```typescript
// ✅ BOM - Comentários descritivos quando necessário
/**
 * Calcula a distância entre dois pontos geográficos
 * @param lat1 Latitude do ponto 1
 * @param lon1 Longitude do ponto 1
 * @param lat2 Latitude do ponto 2
 * @param lon2 Longitude do ponto 2
 * @returns Distância em quilômetros
 */
const calculateDistance = (lat1: number, lon1: number, lat2: number, lon2: number): number => {
  // Implementação
};

// ❌ EVITE - Comentários óbvios
// Define a variável nome
const name = "João";
```

## 🔄 Processo de Pull Request

### Checklist

Antes de submeter um PR, verifique:

- [ ] Código segue os padrões do projeto
- [ ] Build funciona: `npm run build`
- [ ] Sem erros no console
- [ ] TypeScript sem erros
- [ ] Componentes são responsivos
- [ ] Funciona em mobile e desktop
- [ ] Commit messages seguem o padrão
- [ ] PR tem descrição clara
- [ ] Screenshots (se aplicável)

### Template de PR

```markdown
## Descrição
Breve descrição das mudanças

## Tipo de Mudança
- [ ] Bug fix
- [ ] Nova feature
- [ ] Breaking change
- [ ] Documentação

## Como Testar
1. Passo 1
2. Passo 2
3. ...

## Screenshots (se aplicável)
![Screenshot](url)

## Checklist
- [ ] Build funciona
- [ ] Responsivo
- [ ] TypeScript OK
- [ ] Código revisado
```

### Padrões de Commit

Use prefixos semânticos:

```bash
# Nova funcionalidade
git commit -m "Add: Filtro de busca por ano"

# Correção de bug
git commit -m "Fix: Erro ao calcular parcelas"

# Atualização
git commit -m "Update: Melhorar performance do filtro"

# Refatoração
git commit -m "Refactor: Simplificar lógica de autenticação"

# Documentação
git commit -m "Docs: Adicionar guia de contribuição"

# Estilo/Formatação
git commit -m "Style: Formatar código com Prettier"

# Testes
git commit -m "Test: Adicionar testes para VehicleCard"
```

### Review Process

1. **Automated Checks**: CI/CD roda automaticamente
2. **Code Review**: Mantenedor revisa o código
3. **Feedback**: Pode haver sugestões de mudanças
4. **Approval**: PR é aprovado
5. **Merge**: PR é mesclado ao main

## 🐛 Reportar Bugs

### Antes de Reportar

1. Verifique se o bug já foi reportado
2. Use a versão mais recente
3. Verifique a documentação

### Como Reportar

Abra uma issue com:

```markdown
## Descrição do Bug
Descrição clara do que aconteceu

## Passos para Reproduzir
1. Vá para '...'
2. Clique em '...'
3. Veja o erro

## Comportamento Esperado
O que deveria acontecer

## Screenshots
Se aplicável

## Ambiente
- OS: [e.g. Windows 11]
- Browser: [e.g. Chrome 120]
- Versão: [e.g. 1.0.0]

## Informações Adicionais
Qualquer contexto adicional
```

## 💡 Sugerir Features

### Template de Feature Request

```markdown
## Resumo da Feature
Descrição breve e clara

## Problema que Resolve
Qual problema esta feature resolve?

## Solução Proposta
Como você imagina que funcione?

## Alternativas Consideradas
Outras formas de resolver?

## Informações Adicionais
Mockups, exemplos, etc.
```

## 🧪 Testes

### Estrutura de Testes (Futuro)

```typescript
// VehicleCard.test.tsx
import { render, screen } from '@testing-library/react';
import VehicleCard from './VehicleCard';

describe('VehicleCard', () => {
  it('should render vehicle information', () => {
    const vehicle = {
      id: '1',
      brand: 'Toyota',
      model: 'Corolla',
      // ...
    };

    render(<VehicleCard vehicle={vehicle} />);
    
    expect(screen.getByText('Toyota Corolla')).toBeInTheDocument();
  });
});
```

## 📚 Recursos Úteis

### Documentação
- [React](https://react.dev)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Supabase](https://supabase.com/docs)

### Ferramentas
- [VS Code](https://code.visualstudio.com/)
- [React DevTools](https://react.dev/learn/react-developer-tools)
- [Git](https://git-scm.com/doc)

### Comunidade
- GitHub Discussions
- Stack Overflow
- Discord

## ❓ Dúvidas?

Se tiver dúvidas sobre como contribuir:

1. Leia a documentação
2. Procure em issues fechadas
3. Abra uma issue com a tag `question`
4. Entre em contato com os mantenedores

## 🎉 Agradecimentos

Obrigado por contribuir com o AutoMoto! Cada contribuição, por menor que seja, é muito valiosa.

### Top Contributors

<!-- Lista será atualizada automaticamente -->

---

**Happy Coding! 🚀**
