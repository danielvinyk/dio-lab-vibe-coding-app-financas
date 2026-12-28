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


Resultado: https://lovable.dev/projects/27086979-32d8-40cb-ab6e-ad5e58ded5f6?magic_link=mc_b3a7deb9-d534-4b51-a6db-901453f96def

<img width="1907" height="841" alt="image" src="https://github.com/user-attachments/assets/19b0459d-fee6-4dce-96f0-390c0325d45b" />

💰 1. Resumo do aplicativo | Profissional

O MeuBolso AI é um aplicativo de organização financeira pessoal que busca transformar a maneira como as pessoas administram seu dinheiro.

Por meio de uma interface conversacional com inteligência artificial, o aplicativo permitirá registrar receitas e despesas, acompanhar metas financeiras, visualizar relatórios e receber recomendações personalizadas de economia.

Seu principal diferencial é a simplicidade: em vez de preencher formulários ou utilizar planilhas complexas, o usuário poderá organizar suas finanças conversando naturalmente com um assistente inteligente.

O projeto tem como objetivo democratizar o acesso à organização financeira, tornando o controle do dinheiro mais prático, intuitivo e acessível, principalmente para iniciantes.

🧠 2. Reflexão sobre o projeto | Humana e inspiradora

Organizar o dinheiro não deveria ser complicado.

Muitas pessoas não enfrentam dificuldades financeiras apenas pela falta de recursos, mas também pela ausência de ferramentas simples que as ajudem a compreender seus próprios hábitos de consumo.

O MeuBolso AI surge dessa reflexão: e se cuidar das finanças fosse tão natural quanto conversar com alguém?

A proposta vai além de registrar números ou apresentar gráficos. O objetivo é ajudar as pessoas a desenvolver consciência financeira, reconhecer seus hábitos, estabelecer objetivos e tomar decisões mais responsáveis.

A inteligência artificial entra como uma ponte entre a tecnologia e a educação financeira, transformando informações complexas em orientações simples e compreensíveis.

O verdadeiro valor do MeuBolso AI não está apenas na tecnologia utilizada, mas na possibilidade de ajudar pessoas a construírem uma relação mais saudável e consciente com o dinheiro.

🚀 3. Visão do criador | Para README ou apresentação

MeuBolso AI: tecnologia a serviço da liberdade financeira.

O MeuBolso AI nasceu da percepção de que muitas pessoas desejam organizar suas finanças, mas acabam desistindo diante da complexidade das ferramentas disponíveis.

A ideia é criar uma experiência diferente, na qual a tecnologia se adapte ao usuário, e não o contrário.

Com o auxílio da inteligência artificial, queremos transformar pequenas conversas do cotidiano em oportunidades de aprendizado, planejamento e economia.

Mais do que um aplicativo de controle de gastos, o MeuBolso AI pretende ser um companheiro na jornada de organização financeira.

Acreditamos que pequenas atitudes, quando realizadas com consistência, podem gerar grandes transformações.

Nossa missão é simples: fazer com que qualquer pessoa consiga entender, organizar e cuidar melhor do próprio dinheiro, independentemente do seu conhecimento financeiro.

💰 Análise do MeuBolso AI
🎨 1. Interface e identidade visual

O aplicativo apresenta uma interface mobile com:

Tema escuro: proporciona uma aparência moderna.
Textos em azul-claro: destacam as informações.
Organização por seções: facilita a leitura das políticas de privacidade.
Layout minimalista: evita elementos visuais desnecessários.

A identidade visual transmite uma proposta de simplicidade e organização.

Ponto de melhoria: os textos estão pequenos na visualização apresentada. Recomendo utilizar fontes de pelo menos 14 a 16 px para o conteúdo principal, além de aumentar o espaçamento entre as seções.

🔐 2. Privacidade e transparência

Este é o aspecto mais interessante do print.

A tela apresenta informações sobre:

✅ Quais dados são coletados.
✅ Como os dados são utilizados.
✅ Como a inteligência artificial processa mensagens.
✅ O que o aplicativo não faz.
✅ Segurança das informações.
✅ Tempo de armazenamento.
✅ Direitos previstos na LGPD.

Isso demonstra uma preocupação importante com a transparência, especialmente porque o aplicativo pretende trabalhar com informações financeiras pessoais.

Atenção: o texto afirma que a comunicação é criptografada e que os dados são apagados após a exclusão da conta. Essas funcionalidades precisam ser verificadas tecnicamente antes da publicação.

📱 3. Experiência do usuário

A tela apresenta uma estrutura coerente, mas pode evoluir em alguns aspectos:

Aumentar a legibilidade dos textos.
Adicionar um botão visível para voltar.
Dividir conteúdos extensos em seções expansíveis.
Disponibilizar um link para a política de privacidade completa.
Facilitar o acesso às configurações de exclusão de dados.

O objetivo deve ser permitir que qualquer pessoa compreenda as informações sem precisar conhecer termos técnicos.

🧠 Reflexão sobre o aplicativo
MeuBolso AI: simplificando as finanças com inteligência e responsabilidade

O desenvolvimento do MeuBolso AI representa uma iniciativa de aproximar a tecnologia das necessidades financeiras do cotidiano.

Mais do que criar um aplicativo para registrar receitas e despesas, o projeto busca construir uma experiência em que a organização financeira seja acessível, intuitiva e personalizada.

A interface apresentada demonstra uma preocupação com um elemento fundamental para qualquer solução financeira: a confiança do usuário.

Ao dedicar uma seção à privacidade, ao tratamento dos dados e ao funcionamento da inteligência artificial, o projeto reconhece que informações financeiras exigem responsabilidade e transparência.

Outro aspecto importante é a proposta de utilizar a inteligência artificial como ferramenta de apoio, e não como substituta das decisões do usuário.

O MeuBolso AI pretende ajudar as pessoas a compreender seus hábitos financeiros, identificar oportunidades de economia e desenvolver maior autonomia sobre o próprio dinheiro.

Entretanto, o verdadeiro desafio do aplicativo não está apenas em oferecer funcionalidades inteligentes. Está em garantir que essas funcionalidades sejam simples, confiáveis e realmente úteis.

A tecnologia deve facilitar a vida do usuário, não criar novas dificuldades.

O projeto apresenta uma direção promissora, especialmente por combinar organização financeira, inteligência artificial e preocupação com a privacidade.

Seu próximo passo será transformar essa proposta em uma experiência validada por usuários reais.

🚀 Minha avaliação do estágio atual

Com base exclusivamente no print:

Aspecto	Avaliação
Identidade visual	Moderna e minimalista
Interface mobile	Estrutura inicial apresentada
Privacidade	Conteúdo bem organizado
Legibilidade	Precisa de melhorias
Transparência	Boa proposta
Funcionalidades financeiras	Não visíveis neste print
Integração com IA	Descrita, mas não verificável
Prontidão para publicação	Ainda precisa de testes
⭐ Minha opinião

Daniel, o aspecto mais positivo do que você apresentou é que o MeuBolso AI já possui uma interface visual e uma proposta clara de tratamento dos dados.

Isso representa um avanço em relação à etapa inicial de planejamento.

Porém, não seria correto afirmar que o aplicativo está funcional ou pronto para lançamento apenas com essa imagem.

Para avaliar o MVP, seria importante observar também as telas de chat, dashboard, metas e relatórios.

📝 Texto resumido para seu README.md
💡 Reflexão sobre o MeuBolso AI

O MeuBolso AI nasceu com o propósito de tornar a organização financeira mais simples, acessível e inteligente.

Durante seu desenvolvimento, buscamos construir uma experiência que vá além do registro de receitas e despesas, valorizando a facilidade de uso, a transparência e a proteção das informações pessoais.

A proposta é utilizar a inteligência artificial para transformar conversas cotidianas em informações financeiras úteis, ajudando os usuários a compreender seus hábitos e tomar decisões mais conscientes.

A evolução do projeto também reforça a importância de desenvolver soluções tecnológicas responsáveis, nas quais inovação e privacidade caminhem juntas.

Nosso objetivo não é apenas criar mais um aplicativo financeiro, mas desenvolver uma ferramenta que ajude as pessoas a conquistar maior controle e autonomia sobre suas finanças.
---

<p align="center">
  <strong>💰 MeuBolso AI</strong><br>
  Seu dinheiro organizado em uma simples conversa.
</p>
