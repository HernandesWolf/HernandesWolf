<!-- Perfil profissional — Hernandes Zion | revisão editorial 2026-12 -->
<p align="center">
  <img src="assets/banner-github-backend-v6.svg" width="100%" alt="Hernandes Zion — Backend Developer" />
</p>

<h1 align="center">Hernandes Zion</h1>

<p align="center">
  <strong>Backend Developer | Java &amp; Spring Boot</strong>
</p>

<p align="center">
  Desenvolvo APIs e sistemas orientados a regras de negócio, integridade de dados,
  segurança e confiabilidade. Minha experiência anterior em operações e liderança
  reforça uma abordagem prática: rastreabilidade, processos claros e responsabilidade sobre resultados.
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
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose" />
</p>

---

## Projetos em destaque

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/HernandesWolf/Flowdesk_26"><img src="https://raw.githubusercontent.com/HernandesWolf/Flowdesk_26/main/docs/flowdesk-banner.svg" alt="FlowDesk" width="100%" /></a><br />
      <strong><a href="https://github.com/HernandesWolf/Flowdesk_26">FlowDesk</a></strong><br />
      Backend multiempresa para ordens de serviço, com fluxo de estados, autorização por perfil, auditoria e SLA.<br />
      <sub>Java 21 · Spring Boot · PostgreSQL · Testcontainers</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/HernandesWolf/StockFlow-H1"><img src="https://raw.githubusercontent.com/HernandesWolf/StockFlow-H1/main/docs/stockflow-banner.svg" alt="StockFlow" width="100%" /></a><br />
      <strong><a href="https://github.com/HernandesWolf/StockFlow-H1">StockFlow</a></strong><br />
      API de vendas e estoque com controle de concorrência, idempotência e histórico de movimentações.<br />
      <sub>Java 21 · Spring Boot · PostgreSQL · Testcontainers</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://prf-tatico.vercel.app"><img src="assets/prf-tatico-capa-oficial.svg" alt="PRF TÁTICO" width="100%" /></a><br />
      <strong><a href="https://prf-tatico.vercel.app">PRF TÁTICO</a></strong><br />
      Plataforma de estudos para concursos, com foco inicial na preparação para a PRF. Disponível para testes; código-fonte privado.<br />
      <sub>React · TypeScript · Supabase · PostgreSQL</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/HernandesWolf/NORTE"><img src="assets/norte-capa.svg" alt="NORTE" width="100%" /></a><br />
      <strong><a href="https://github.com/HernandesWolf/NORTE">NORTE</a></strong><br />
      Aplicação de orientação pessoal em desenvolvimento, com backend e experiência mobile.<br />
      <sub>Java 21 · Spring Boot · Flutter · PostgreSQL</sub>
    </td>
  </tr>
</table>

### Outros projetos

- **[VagaRadar](https://github.com/HernandesWolf/VagaRadar_H1)** — API e interface para organizar candidaturas e comparar competências com requisitos de vagas.
- **[Restaurante — Landing Page + API](https://github.com/HernandesWolf/Restaurante-landing-page)** — aplicação full-stack com pedidos, estoque, reservas e área administrativa.
- **VYBRA EMOTION** — projeto privado em desenvolvimento; não listado como código público.

---

## Engenharia aplicada

### FlowDesk — regras de negócio e isolamento multiempresa

API de ordens de serviço com máquina de estados explícita, isolamento por empresa derivado da identidade autenticada, autorização por papéis, trilha de auditoria transacional, alertas de SLA e notificações assíncronas. A suíte inclui testes unitários e de integração com PostgreSQL via Testcontainers.

**Stack:** Java 21 · Spring Boot · Spring Security · JWT · PostgreSQL · Flyway · Testcontainers · Docker.

[Ver código, testes e documentação](https://github.com/HernandesWolf/Flowdesk_26)

### StockFlow — concorrência e integridade transacional

API de vendas e estoque que protege operações concorrentes com bloqueio pessimista (SELECT FOR UPDATE), exige chave de idempotência para criação de vendas e registra movimentações sem apagar o histórico. Valores monetários usam BigDecimal no Java e NUMERIC no banco.

**Stack:** Java 21 · Spring Boot · Spring Data JPA · Spring Security · PostgreSQL · Flyway · JUnit · Mockito · Testcontainers.

[Ver código, testes e documentação](https://github.com/HernandesWolf/StockFlow-H1)

### PRF TÁTICO — produto digital

Plataforma web disponível para testes, construída para apoiar uma rotina de preparação para concursos. O produto está em evolução; o repositório é privado, portanto o código não está disponível para avaliação pública.

[▶ Acessar a plataforma](https://prf-tatico.vercel.app)

---

## Base técnica

| Área | Tecnologias e práticas |
|---|---|
| **Backend** | Java 21, Spring Boot, Spring Web, Spring Data JPA, Spring Security, APIs REST, validação, OpenAPI |
| **Dados** | PostgreSQL, SQL, Hibernate, Flyway, transações, concorrência e idempotência |
| **Segurança** | JWT, autorização por perfil, isolamento multiempresa |
| **Qualidade** | JUnit 5, Mockito, MockMvc, Testcontainers, Vitest, GitHub Actions |
| **Infraestrutura** | Docker, Docker Compose, Maven e Git |
| **Interfaces** | React, TypeScript e Flutter em projetos específicos |

Meu foco principal é **backend com Java e Spring Boot**. As demais tecnologias aparecem conforme a necessidade de cada produto e estão demonstradas nos respectivos repositórios.

## Formação

Tecnólogo em Análise e Desenvolvimento de Sistemas.

## Contato

Estou aberto a oportunidades em desenvolvimento backend, especialmente com Java e Spring Boot.

<p align="center">
  <a href="https://www.linkedin.com/in/ernandes-j-barboza-a455232b5/"><strong>LinkedIn</strong></a>
  ·
  <a href="mailto:jussieromenssageiro@gmail.com"><strong>E-mail</strong></a>
</p>

<p align="center"><em>APIs confiáveis. Regras claras. Dados consistentes.</em></p>
