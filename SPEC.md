# Especificação - App Financeiro Pessoal

## 1. Visão Geral do Projeto

**Nome:** FinanceFlow  
**Tipo:** Single Page Application (SPA)  
**Funcionalidade Principal:** Gestão financeira pessoal com registro de receitas/despesas, listagem de gastos, cálculo de saldo e metas de economia  
**Público-alvo:** Pessoas que desejam controlar finanças pessoais de forma simples e elegante

---

## 2. Especificação UI/UX

### Estrutura de Layout

```
┌─────────────────────────────────────────────┐
│  HEADER (Logo + Título + Toggle Dark Mode)  │
├─────────────────────────────────────────────┤
│  RESUMO FINANCEIRO                          │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐        │
│  │Receitas │ │Despesas │ │  Saldo  │        │
│  └─────────┘ └─────────┘ └─────────┘        │
├─────────────────────────────────────────────┤
│  METAS DE ECONOMIA                          │
│  ┌─────────────────────────────────────────┐│
│  │ Barra de progresso + Valor atual/meta  ││
│  └─────────────────────────────────────────┘│
├─────────────────────────────────────────────┤
│  FORMULÁRIO DE CADASTRO                     │
│  ┌─────────────────────────────────────────┐│
│  │ Tipo | Descrição | Valor | Data | Add  ││
│  └─────────────────────────────────────────┘│
├─────────────────────────────────────────────┤
│  LISTAGEM DE TRANSAÇÕES                     │
│  ┌─────────────────────────────────────────┐│
│  │ Filtros (Todos/Receitas/Despesas)       ││
│  └─────────────────────────────────────────┘│
│  ┌─────────────────────────────────────────┐│
│  │ Lista de transações com ícones         ││
│  └─────────────────────────────────────────┘│
└─────────────────────────────────────────────┘
```

### Breakpoints Responsivos

- **Mobile:** < 640px (1 coluna, cards empilhados)
- **Tablet:** 640px - 1024px (2 colunas no resumo)
- **Desktop:** > 1024px (3 colunas no resumo)

### Design Visual - Dark Mode Premium

**Paleta de Cores:**
```
css
/* Dark Mode (Default) */
--bg-primary: #0a0a0f;
--bg-secondary: #12121a;
--bg-card: #1a1a24;
--bg-card-hover: #22222e;

--accent-primary: #8b5cf6;      /* Violet */
--accent-secondary: #06b6d4;    /* Cyan */
--accent-success: #10b981;      /* Emerald */
--accent-danger: #ef4444;       /* Red */

--text-primary: #f8fafc;
--text-secondary: #94a3b8;
--text-muted: #64748b;

--border-color: #2e2e3a;
--glow-violet: 0 0 20px rgba(139, 92, 246, 0.3);
--glow-cyan: 0 0 20px rgba(6, 182, 212, 0.3);
```

**Tipografia:**
- **Headings:** 'Outfit', sans-serif (weights: 600, 700)
- **Body:** 'DM Sans', sans-serif (weights: 400, 500)
- **Numbers/Money:** 'JetBrains Mono', monospace

**Efeitos Visuais:**
- Glassmorphism nos cards (backdrop-filter: blur)
- Bordas sutis com gradiente
- Hover states com glow effect
- Transições suaves (0.3s ease)

### Componentes

1. **Header**
   - Logo estilizado com gradiente
   - Título "FinanceFlow"
   - Botão toggle dark/light mode

2. **Cards de Resumo**
   - Ícone + Label + Valor
   - Efeito de gradiente na borda esquerda
   - Sombra suave

3. **Card de Meta**
   - Barra de progresso animada
   - Porcentagem exibida
   - Valor atual vs meta

4. **Formulário**
   - Select (receita/despesa)
   - Input descrição
   - Input valor (R$)
   - Input data
   - Botão adicionar com ícone

5. **Lista de Transações**
   - Filtros por tipo
   - Cada item: ícone tipo, descrição, data, valor
   - Botão excluir
   - Hover com destaque

---

## 3. Especificação de Funcionalidades

### Cadastro de Despesas/Receitas
- Formulário com validação
- Campos: tipo (receita/despesa), descrição, valor, data
- Salvar no localStorage
- Limpar formulário após adicionar

### Listagem de Gastos
- Mostrar todas as transações ordenadas por data (mais recente primeiro)
- Ícones diferentes para receita (↑) e despesa (↓)
- Exibir cor verde para receitas, vermelho para despesas
- Botão para excluir transação

### Cálculo de Saldo
- Total de receitas
- Total de despesas
- Saldo = Receitas - Despesas
- Atualizar em tempo real

### Metas de Economia
- Meta fixa simulada: R$ 5.000
- Calcular percentage do saldo em relação à meta
- Barra de progresso visual
- Mensagem motivacional basedo no progresso

### Dados Simulados Iniciais
- Preencher com 5-10 transações de exemplo na primeira carga

---

## 4. Critérios de Aceitação

- [ ] Dark mode premium implementado com cores sofisticadas
- [ ] Layout responsivo funciona em mobile, tablet e desktop
- [ ] Formulário adiciona transações corretamente
- [ ] Transações são salvas no localStorage (persistem ao recarregar)
- [ ] Lista exibe transações com ícones e cores corretas
- [ ] Saldo calcula corretamente (receitas - despesas)
- [ ] Meta de economia exibe progresso corretamente
- [ ] É possível excluir transações
- [ ] Animações e transições estão suaves
- [ ] Sem erros no console
