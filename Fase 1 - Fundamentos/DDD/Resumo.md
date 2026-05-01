# Introdução ao Domain-Driven Design (DDD)

> **Aula 01 — Software Architecture | Fase 1** Resumo de estudo

---

## 📌 O que é DDD?

**Domain-Driven Design** é uma abordagem de desenvolvimento de software focada em alinhar a arquitetura ao **negócio**. A ideia central é construir soluções que "falem a língua do negócio", aproximando o código da realidade do domínio.

> 💡 DDD **não é uma metodologia de projeto**, mas cria uma cultura de comunicação e documentação entre o time técnico e os especialistas de negócio.

### Por que usar DDD?

> "O conhecimento do negócio nunca é centralizado, times de desenvolvimento precisam balancear e priorizar as necessidades e requisições de negócios de múltiplos membros do time, além de se engajar com diversas pessoas que possuem habilidades muito distintas, tudo isso com o objetivo de descobrir os requerimentos funcionais e não funcionais do software." — _Vernon, 2013_

DDD nos ajuda a definir **o quê**, **por quê** e **quando** (prioridade) fazer.

---

## 🎯 Design Estratégico

O Design Estratégico é a aplicação de estratégia ao DDD. Sabendo:

- **O que** queremos fazer
- **Por que** queremos fazer

…conseguimos entender **onde queremos chegar**.

---

## 🌍 Domínio

O **Domínio** é a área de atuação ou interesse à qual o software se aplica. É o "guarda-chuva" amplo do negócio.

> "Todo programa se alinha com alguma atividade ou interesse de seu usuário. Esta área a qual o usuário aplica o programa é o Domínio do programa." — _Evans, 2003_

### Tipos de Domínio:

- **Físicos** → ex.: reserva de passagens aéreas (envolve pessoas e aviões reais)
- **Intangíveis** → ex.: contabilidade (dinheiro e finanças)

### Exemplos de Domínio:

|Negócio|Domínio|
|---|---|
|Escola|Educação|
|Netflix|Entretenimento|
|Azul|Transporte aéreo|
|DHL|Logística|

---

## 🧩 Subdomínios

Um Domínio é grande demais para ser tratado como uma única peça. Por isso, ele é **dividido em Subdomínios** — partes menores e mais gerenciáveis.

Existem **3 tipos** de Subdomínio:

### 1. 🏆 Subdomínio Principal (Core)

É o **diferencial competitivo** do negócio — o que faz a empresa ser especial e diferente das outras no mercado.

**Pergunta-chave:** _O que faz o negócio ser único?_

|Negócio|Subdomínio Principal|
|---|---|
|Escola|Aulas e Metodologias|
|Netflix|Vídeos|
|Azul|Voos|
|DHL|Serviços logísticos|

---

### 2. ⚙️ Subdomínio Genérico

São processos **comuns no mercado** — existem soluções prontas que podem ser compradas ou integradas (bibliotecas, SaaS, etc.).

**Características:**

- Naturalmente complexos
- Difíceis de implementar do zero
- **Não diferenciam o negócio**
- Vale mais a pena comprar do que construir

|Negócio|Subdomínio Genérico|
|---|---|
|Escola|Criptografia de dados|
|Netflix|Faturamento|
|Azul|Autenticação do portal|
|DHL|Contabilidade|

> ⚠️ **Atenção ao contexto:** o que é Genérico para um negócio pode não ser para outro.

---

### 3. 🔧 Subdomínio de Suporte

Apoia o negócio como um todo, mas **não dá vantagem estratégica**. Geralmente são sistemas de **operações básicas** — os famosos **CRUDs** (Create, Read, Update, Delete).

**Características:**

- Lógica simples
- Específico do negócio (não dá pra comprar pronto)
- Não diferencia a empresa

|Negócio|Subdomínio de Suporte|
|---|---|
|Escola|Gestão de dados de pais e alunos|
|Netflix|Cadastro de filmes e séries|
|Azul|Cadastro de pessoas no portal|
|DHL|Integração com outros sistemas logísticos|

---

## 📊 Comparativo Rápido

|Tipo|Diferencia o negócio?|Lógica complexa?|Dá pra comprar pronto?|
|---|:-:|:-:|:-:|
|**Principal**|✅ Sim|✅ Sim|❌ Não|
|**Genérico**|❌ Não|✅ Sim|✅ Sim|
|**Suporte**|❌ Não|❌ Não (CRUD)|❌ Não|

---

## 🔀 Fluxograma de Identificação de Subdomínios

```mermaid
flowchart TD
    Start([Analisando um Subdomínio]) --> Q1{A solução pode<br/>ser comprada?}
    Q1 -->|Sim| Q2{Pode arriscar<br/>o negócio?}
    Q1 -->|Não| Q3{A lógica de negócio<br/>é complexa?}
    Q2 -->|Não| Generico[🔧 Subdomínio<br/>GENÉRICO]
    Q2 -->|Sim| Principal[🏆 Subdomínio<br/>PRINCIPAL]
    Q3 -->|Sim| Principal
    Q3 -->|Não| Suporte[⚙️ Subdomínio<br/>DE SUPORTE]

    style Principal fill:#4a90e2,stroke:#2e5c8a,color:#fff
    style Generico fill:#5ba3d0,stroke:#2e5c8a,color:#fff
    style Suporte fill:#5ba3d0,stroke:#2e5c8a,color:#fff
    style Q1 fill:#e8f0fe,stroke:#4a90e2
    style Q2 fill:#e8f0fe,stroke:#4a90e2
    style Q3 fill:#e8f0fe,stroke:#4a90e2
```

### Como ler o fluxograma:

1. **A solução pode ser comprada?**
    
    - **Sim** → vai para a pergunta sobre risco
    - **Não** → vai para a pergunta sobre complexidade
2. **Pode arriscar o negócio?** (caminho do "comprável")
    
    - **Não** → 🔧 **Subdomínio Genérico** (compra pronto)
    - **Sim** → 🏆 **Subdomínio Principal** (precisa controlar)
3. **A lógica de negócio é complexa?** (caminho do "não comprável")
    
    - **Sim** → 🏆 **Subdomínio Principal**
    - **Não** → ⚙️ **Subdomínio de Suporte** (CRUD)

> **Fonte original:** [vladikk.com/2018/01/26/revisiting-the-basics-of-ddd](https://vladikk.com/2018/01/26/revisiting-the-basics-of-ddd/)

---

## 👤 Domain Expert

O **Domain Expert** é quem **conhece o negócio** e ajuda o time técnico a entender o domínio.

### Definição:

> "Domain Expert é a pessoa que inicialmente detectou a necessidade, uma pessoa que conhece do Negócio (Domínio ou Subdomínio), que é capaz de descrever todos os processos e procedimentos por trás do que estamos implementando, é quem conta a história."

### Características importantes:

- ✅ **Não é necessariamente da TI** — pode ser professor, médico, contador, gerente, etc.
- ✅ **Conta a história** do negócio: o que fazem, por que fazem, como fazem
- ✅ Em um Domínio existem **vários Domain Experts** (geralmente um por Subdomínio)

### Por que conversar com vários Domain Experts?

Porque ninguém domina **tudo**. Numa escola, por exemplo:

- Professores conhecem aulas e metodologias
- Coordenadores conhecem processos pedagógicos
- Administradores conhecem matrículas e mensalidades

Cada um traz conhecimento de uma parte específica.

---

## 🧠 Resumo Visual dos Conceitos

```
┌─────────────────────────────────────────────┐
│             DOMÍNIO (Educação)              │
│                                             │
│  ┌─────────────┐  ┌─────────────┐           │
│  │ SUBDOMÍNIO  │  │ SUBDOMÍNIO  │           │
│  │  PRINCIPAL  │  │  GENÉRICO   │           │
│  │             │  │             │           │
│  │  Aulas e    │  │ Criptografia│           │
│  │ Metodologias│  │             │           │
│  └─────────────┘  └─────────────┘           │
│                                             │
│       ┌─────────────────────┐               │
│       │   SUBDOMÍNIO DE     │               │
│       │      SUPORTE        │               │
│       │                     │               │
│       │ Gestão de pais/alunos│              │
│       └─────────────────────┘               │
│                                             │
│  👤 Domain Experts: professores,            │
│     coordenadores, administradores...       │
└─────────────────────────────────────────────┘
```

---

## ✅ Pontos-Chave para Lembrar

1. **DDD não é metodologia** — é uma abordagem/cultura de design alinhada ao negócio
2. **Domínio** = área de atuação ampla (Educação, Saúde, Logística)
3. **Subdomínio** = subdivisão do Domínio (todo Domínio tem vários)
4. Os 3 tipos de Subdomínio:
    - **Principal** → diferencia o negócio
    - **Genérico** → comprável no mercado
    - **Suporte** → CRUD simples
5. **Domain Expert** = especialista do negócio (não da TI), e existem vários por Domínio
6. Tudo depende de **contexto** — o mesmo subdomínio pode ser classificado diferente em negócios diferentes

---

## 📚 Referências

- **EVANS, E.** _Domain-Driven Design: Tackling Complexity in the Heart of Software_. Pearson Education, 2003.
- **VERNON, V.** _Implementing Domain-Driven Design_. Pearson Education, 2013.
- **KHONONOV, V.** _Learning Domain-Driven Design_. O'Reilly Media, 2021.
- **MILLET, S. & TUNE, N.** _Patterns, Principles and Practices of Domain-Driven Design_. Wrox, 2015.
- **FOWLER, M.** _Patterns of Enterprise Application Architecture_. Addison-Wesley, 2002.
- **COCKBURN, A.** _Writing Effective Use Cases_. Addison Wesley, 2001.

---

## 🏷️ Palavras-chave

`DDD` `Modelagem de negócios` `Event Storming` `Design Estratégico` `Domínio` `Subdomínio` `Domain Expert`