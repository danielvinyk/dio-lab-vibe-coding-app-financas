# 💰 MeuBolso AI

### Seu dinheiro organizado em uma simples conversa.

O **MeuBolso AI** é um aplicativo de organização financeira pessoal que utiliza Inteligência Artificial para simplificar o controle de receitas, despesas e metas financeiras.

Com uma experiência baseada em conversas naturais, o usuário pode registrar movimentações, consultar seu saldo e receber recomendações personalizadas de economia, sem depender de planilhas ou formulários complexos.

> 🚀 **Status:** Em desenvolvimento | MVP v1.0

---

## 🎯 Objetivo

Democratizar a organização financeira pessoal por meio de uma experiência simples, intuitiva e inteligente.

O MeuBolso AI foi idealizado para ajudar pessoas que desejam controlar melhor seu dinheiro, mas encontram dificuldades com aplicativos financeiros tradicionais.

### Problemas que queremos resolver

- Dificuldade para registrar despesas diariamente.
- Interfaces financeiras complexas.
- Falta de organização das movimentações.
- Pouca personalização das recomendações.
- Abandono do controle financeiro por falta de praticidade.

### Nossa solução

Transformar o gerenciamento financeiro em uma conversa.

---

## 💬 Como funciona?

O usuário conversa naturalmente com o Agente Financeiro.

### Exemplo 1: Registrar despesas

**👤 Usuário:**
> Gastei R$ 35 no almoço hoje.

**🤖 MeuBolso AI:**
> ✅ Despesa registrada!
>
> 💵 Valor: R$ 35,00  
> 🍽️ Categoria: Alimentação  
> 📅 Data: Hoje
>
> Seu resumo financeiro foi atualizado.

### Exemplo 2: Registrar receitas

**👤 Usuário:**
> Recebi R$ 3.500 de salário.

**🤖 MeuBolso AI:**
> ✅ Receita registrada!
>
> 💰 Valor: R$ 3.500,00  
> 📂 Categoria: Salário
>
> Sua receita mensal foi atualizada.

### Exemplo 3: Consultar gastos

**👤 Usuário:**
> Quanto gastei com alimentação este mês?

**🤖 MeuBolso AI:**
> 🍽️ Você gastou R$ 420 com alimentação.
>
> Isso representa 12% da sua receita mensal.

*Os valores apresentados são exemplos ilustrativos.*

---

## ✨ Funcionalidades do MVP

### 💬 1. Chat Financeiro Inteligente

Registro e consulta de movimentações financeiras por linguagem natural.

**Recursos:**
- Registrar receitas.
- Registrar despesas.
- Consultar saldo mensal.
- Consultar gastos por categoria.
- Corrigir transações.
- Consultar histórico financeiro.

### 🧠 2. Classificação Automática

A Inteligência Artificial identifica automaticamente a categoria das movimentações.

**Categorias iniciais:**

| Categoria | Exemplos |
|-----------|----------|
| 🍽️ Alimentação | Restaurantes, mercado, delivery |
| 🏠 Moradia | Aluguel, água, energia |
| 🚗 Transporte | Uber, combustível, ônibus |
| 🏥 Saúde | Farmácia, consultas |
| 📚 Educação | Cursos, livros |
| 🎮 Lazer | Cinema, jogos |
| 🛍️ Compras | Roupas, eletrônicos |
| 📱 Assinaturas | Netflix, Spotify |
| 📦 Outros | Despesas diversas |

O usuário poderá corrigir categorias identificadas incorretamente.

### 📊 3. Dashboard Financeiro

Painel com informações financeiras organizadas.

**Indicadores:**
- Receitas mensais.
- Despesas mensais.
- Saldo do período.
- Gastos por categoria.
- Evolução financeira.
- Progresso das metas.

**Cálculo principal:**

Saldo mensal = Receitas registradas - Despesas registradas

> O saldo mensal não representa necessariamente o saldo bancário real.

### 🎯 4. Metas Financeiras

Criação e acompanhamento de objetivos financeiros.

**Exemplos:**
- Criar reserva de emergência.
- Economizar para uma viagem.
- Comprar um veículo.
- Organizar o pagamento de dívidas.

**Recursos:**
- Definir valor desejado.
- Estabelecer prazo.
- Atualizar valor acumulado.
- Acompanhar progresso.
- Receber sugestões para alcançar a meta.

### 💡 5. Agente Financeiro

Assistente inteligente que analisa os registros e oferece recomendações educativas.

**Capacidades:**
- Identificar maiores despesas.
- Sugerir oportunidades de economia.
- Comparar períodos.
- Acompanhar metas.
- Explicar hábitos financeiros.

**Exemplo:**

> 💡 Você registrou R$ 480 em delivery neste mês.
>
> Reduzindo esse gasto em 25%, poderá economizar R$ 120 mensais.

As recomendações serão baseadas exclusivamente nos dados disponíveis.

### 📈 6. Relatórios Personalizados

Visualização simples da situação financeira.

**Relatórios:**
- Gastos por categoria.
- Receitas e despesas.
- Comparação mensal.
- Evolução dos gastos.
- Progresso das metas.

---

## 📱 Telas do Aplicativo

O MVP será organizado nas seguintes telas:

| Tela | Descrição |
|------|-----------|
| 🔐 Login | Autenticação e cadastro |
| 👋 Onboarding | Configuração financeira inicial |
| 🏠 Dashboard | Resumo das finanças |
| 💬 Chat | Conversa com o Agente Financeiro |
| 🎯 Metas | Objetivos financeiros |
| 📊 Relatórios | Análise das movimentações |
| ⚙️ Configurações | Perfil, privacidade e preferências |

---

## 🛠️ Tecnologias Planejadas

### Frontend
- React Native
- Expo
- TypeScript
- React Native Paper

### Backend
- Supabase
- PostgreSQL
- Supabase Auth
- Supabase Edge Functions

### Inteligência Artificial
- API da OpenAI
- Processamento de linguagem natural
- Extração estruturada de transações
- Classificação automática
- Recomendações contextualizadas

### Visualização
- Victory Native

### Monitoramento
- Sentry
- PostHog

> A arquitetura poderá ser ajustada durante o desenvolvimento.

---

## 🏗️ Arquitetura do Sistema

```text
USUÁRIO
   |
   v
APLICATIVO MOBILE
React Native + Expo
   |
   v
BACKEND
Supabase Edge Functions
   |
   +-----------------------+
   |                       |
   v                       v
INTELIGÊNCIA ARTIFICIAL    BANCO DE DADOS
OpenAI API                 PostgreSQL
   |                       |
   v                       v
INTERPRETAÇÃO              TRANSAÇÕES
CLASSIFICAÇÃO              METAS
RECOMENDAÇÕES              PERFIS
   |                       |
   +-----------+-----------+
               |
               v
       VALIDAÇÃO E CÁLCULOS
               |
               v
       RESPOSTA AO USUÁRIO
```

### Princípios técnicos

1. A IA interpreta mensagens.
2. O backend valida os dados.
3. O banco armazena as movimentações.
4. Os cálculos financeiros são determinísticos.
5. O aplicativo apresenta os resultados.
6. Operações sensíveis exigem autorização.

---

## 🗄️ Estrutura Inicial do Banco de Dados

### profiles
Armazena informações básicas do usuário.

### transactions
Armazena receitas e despesas.

### categories
Organiza as categorias financeiras.

### goals
Armazena metas financeiras.

### chat_messages
Armazena o histórico de conversas.

### agent_recommendations
Armazena recomendações geradas pelo agente.

Todas as informações financeiras deverão estar associadas ao usuário autenticado.

---

## 🔐 Segurança e Privacidade

A segurança dos dados financeiros é uma prioridade do projeto.

**Requisitos planejados:**

- Autenticação segura.
- Comunicação HTTPS.
- Proteção das chaves de API.
- Isolamento de dados por usuário.
- Row Level Security (RLS).
- Controle de acesso.
- Exclusão de conta.
- Minimização de dados pessoais.
- Tratamento seguro de informações financeiras.
- Adequação à LGPD.

O MeuBolso AI não realizará movimentações bancárias no MVP.

---

## 📋 Regras de Negócio

**RN-001:** Toda transação pertence a um usuário autenticado.

**RN-002:** O saldo mensal considera receitas e despesas registradas.

**RN-003:** Transações devem possuir valores positivos.

**RN-004:** O usuário poderá editar e excluir transações.

**RN-005:** A IA não poderá inventar movimentações financeiras.

**RN-006:** Informações ambíguas deverão ser confirmadas.

**RN-007:** Metas não representam movimentações bancárias.

**RN-008:** Recomendações devem utilizar dados reais.

**RN-009:** O sistema deverá evitar registros duplicados.

**RN-010:** O usuário poderá solicitar exclusão dos seus dados.

---

## 🗺️ Roadmap

### ✅ Fase 1: Planejamento
- [x] Definição da ideia.
- [x] Identificação do público-alvo.
- [x] Definição das funcionalidades.
- [x] Elaboração do PRD.
- [x] Planejamento inicial da arquitetura.

### 🚧 Fase 2: Desenvolvimento do MVP
- [ ] Configuração do projeto.
- [ ] Implementação da autenticação.
- [ ] Desenvolvimento do onboarding.
- [ ] Criação do chat financeiro.
- [ ] Integração com IA.
- [ ] Classificação automática.
- [ ] Dashboard financeiro.
- [ ] Sistema de metas.
- [ ] Relatórios.
- [ ] Testes de segurança.

### 🧪 Fase 3: Validação
- [ ] Testes de usabilidade.
- [ ] Testes de classificação.
- [ ] Correção de problemas.
- [ ] Beta com usuários convidados.
- [ ] Análise de retenção.
- [ ] Coleta de feedback.

### 🔮 Fase 4: Evolução
- [ ] Registro de despesas por áudio.
- [ ] Leitura de recibos por imagem.
- [ ] Notificações inteligentes.
- [ ] Integração com WhatsApp.
- [ ] Integração bancária via Open Finance.
- [ ] Previsões financeiras.
- [ ] Plano Premium.

---

## 📊 Indicadores de Sucesso

O MVP será validado por meio de indicadores de uso.

| Indicador | Meta inicial |
|-----------|--------------|
| Ativação | 70% |
| Retenção na primeira semana | 40% |
| Classificação correta | 90% |
| Satisfação | 4/5 |
| Recomendações consideradas úteis | 60% |

Esses valores representam metas experimentais.

---

## 👥 Público-Alvo

O MeuBolso AI foi pensado especialmente para:

- Pessoas iniciantes em organização financeira.
- Usuários que desejam economizar.
- Pessoas que não gostam de planilhas.
- Quem busca praticidade no controle financeiro.
- Usuários interessados em educação financeira.

---

## 🚀 Visão de Futuro

Nossa visão é transformar o MeuBolso AI em um assistente financeiro pessoal inteligente, acessível e integrado ao cotidiano.

Queremos que organizar o dinheiro seja tão simples quanto enviar uma mensagem.

---

## 📌 Status do Projeto

**Versão:** 1.0.0 (MVP planejado)

**Etapa:** Planejamento e desenvolvimento inicial.

**Plataformas previstas:** Android e iOS.

**Idioma:** Português brasileiro.

**Moeda:** Real brasileiro (BRL).

---

## 👨‍💻 Idealização

**Daniel Vinicius Souza Silva**

Projeto idealizado com foco em tecnologia, inteligência artificial e educação financeira.

---

## 📄 Licença

Licença de software a definir antes da distribuição pública.

INTERAÇÕES COM O LOVABLE 

Crie um app de finanças pessoais com base no seguinte prd

Adicione créditos para continuar
Seu trabalho está pausado porque você está sem créditos.

5 créditos gratuitos chegam em 5 horas.

---

<p align="center">
  <strong>💰 MeuBolso AI</strong><br>
  Seu dinheiro organizado em uma simples conversa.
</p>
