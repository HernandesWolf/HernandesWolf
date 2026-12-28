<!--
  Perfil profissional — Hernandes Zion
  Repositório especial: o README.md deste repositório é exibido no perfil GitHub.
  Reformulação 2026-12-27: trabalho primeiro, formação discreta no fim.
  Alegações de FlowDesk e StockFlow conferidas em auditoria código contra README.
-->

<p align="center">
      <img src="assets/banner-github-backend-v6.svg" width="100%" alt="Banner de apresentação de Hernandes Zion" />
</p>

<h1 align="center">Hernandes Zion</h1>

<p align="center">
  <strong>Backend Developer | Java &amp; Spring Boot</strong>
</p>

<p align="center">
  Construo APIs e sistemas com regras de negócio que precisam funcionar de verdade:<br />
  multitenancy, transações, concorrência, segurança e testes automatizados.
</p>

<p align="center">
  São 19 anos em operações críticas traduzidos em engenharia —<br />
  auditoria, SLA, rastreabilidade e decisão sob pressão.
</p>

<p align="center">
  Brasil · oportunidades remotas ·
  <a href="https://www.linkedin.com/in/ernandes-j-barboza-a455232b5/">LinkedIn</a> ·
  <a href="mailto:jussieromenssageiro@gmail.com">E-mail</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker" />
</p>

---

## Trabalho em destaque

### 01 · FlowDesk — backend multiempresa para operações de serviço

<p align="center"><a href="https://github.com/HernandesWolf/Flowdesk_26"><img src="https://raw.githubusercontent.com/HernandesWolf/Flowdesk_26/main/docs/flowdesk-banner.svg" alt="FlowDesk — service desk, work orders and SLA" width="640" /></a></p>

API backend multiempresa de ordens de serviço: máquina de estados validada, isolamento entre empresas imposto no servidor e testado contra vazamento, acesso por perfil com JWT, trilha de auditoria transacional, alertas de SLA, notificações internas assíncronas e relatórios. Mais de 50 casos de teste, incluindo integração em PostgreSQL real via Testcontainers e CI no GitHub Actions.

**Stack:** Java 21 · Spring Boot · Spring Security · JWT · PostgreSQL · Flyway · Testcontainers · Docker

[Examinar o código e as decisões técnicas →](https://github.com/HernandesWolf/Flowdesk_26)

---

### 02 · StockFlow — vendas e estoque com integridade transacional

<p align="center"><a href="https://github.com/HernandesWolf/StockFlow-H1"><img src="https://raw.githubusercontent.com/HernandesWolf/StockFlow-H1/main/docs/stockflow-banner.svg" alt="StockFlow — vendas, estoque e integridade" width="640" /></a></p>

API de vendas e estoque que não vende o que não tem: lock pessimista (`SELECT … FOR UPDATE`) contra concorrência, vendas idempotentes por `Idempotency-Key` com unicidade no banco, ledger de movimentações append-only e 67 testes, incluindo concorrência e idempotência contra PostgreSQL real via Testcontainers.

**Stack:** Java 21 · Spring Boot · Spring Data JPA · Spring Security · PostgreSQL · Flyway · JUnit · Mockito · Testcontainers · Docker

[Examinar o código →](https://github.com/HernandesWolf/StockFlow-H1)

---

### 03 · PRF TÁTICO — produto no ar para preparação à PRF 2027

<p align="center"><a href="https://prf-tatico.vercel.app"><img src="assets/prf-tatico-capa-oficial.svg" alt="PRF TÁTICO — Estude com método. Avance com precisão. Clique para testar a plataforma" width="640" /></a></p>

Plataforma de preparação para concursos públicos em operação, começando pela PRF 2027: edital verticalizado, banco de questões em expansão contínua, resolução com histórico, caderno de erros, revisões, flashcards e simulado completo no estilo CEBRASPE. Produto em evolução contínua; código-fonte privado.

**Stack:** React 19 · TypeScript · TanStack · Tailwind CSS 4 · Supabase/PostgreSQL · Drizzle · Vitest · GitHub Actions

[▶ Testar a plataforma](https://prf-tatico.vercel.app)

---

## Também construindo

- **VYBRA EMOTION** — rotina, emoções e finanças numa única experiência. Java 21, Spring Boot, PostgreSQL/Flyway, JWT com refresh rotativo e revogação, app Flutter conectado à API. Código privado.
- **NORTE** — orientação e organização pessoal. API Java 21/Spring Boot com JWT e PostgreSQL/Flyway, cliente Flutter. [Ver o repositório →](https://github.com/HernandesWolf/NORTE)

## Base técnica

| Área | Tecnologias e práticas |
|---|---|
| **Backend** | Java 21, Spring Boot, Spring Web, Spring Data JPA, Spring Security, APIs REST, DTOs, validação, OpenAPI |
| **Dados** | PostgreSQL, SQL, Hibernate, Flyway, transações, concorrência, idempotência |
| **Segurança** | JWT, autorização por perfil, isolamento multiempresa, RLS |
| **Qualidade** | JUnit 5, Mockito, MockMvc, Testcontainers, Vitest, GitHub Actions |
| **Infraestrutura** | Docker, Docker Compose, Maven, Git |
| **Produto** | React/TypeScript e Flutter quando o produto pede interface; Python para automação e APIs |

Meu eixo é **backend Java/Spring Boot**. O restante entra a serviço do produto — e cada repositório mostra o nível real de cada tecnologia.

## Formação

Tecnólogo em Análise e Desenvolvimento de Sistemas.

## Vamos conversar?

Se você procura um desenvolvedor backend que entrega APIs consistentes, documentadas e testadas, com código aberto para examinar — fale comigo no LinkedIn ou por e-mail.

<p align="center">
  <a href="https://www.linkedin.com/in/ernandes-j-barboza-a455232b5/"><strong>Conecte-se comigo no LinkedIn</strong></a>
  ·
  <a href="mailto:jussieromenssageiro@gmail.com"><strong>Entre em contato por e-mail</strong></a>
</p>

---

<p align="center">
  <em>Software que aguenta regra de negócio, concorrência e auditoria.</em>
</p>
