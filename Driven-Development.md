# 🎯 Metodologias Driven Development (12 Prompts)

As metodologias *Driven Development* atuam como **guardrails formais** que eliminam alucinações, *spec drift* e código descartável gerado por IAs sem planejamento prévio.

O catálogo cobre desde a validação holística 360° até as 8 metodologias consagradas de engenharia de software corporativo (inspiradas no guia definitivo de *Driven Design*).

---

## 1. Validação Holística 360° (Zero Overkill & Overlap)
* **Arquivo:** `prompts/driven-development/full_app_validator.md`
* **Objetivo:** Avaliação integrada de maturidade em 5 fronteiras herméticas (API, Domínio, Banco, Testes e SRE) sem redundâncias analíticas (*Zero Overlap*) e sem queimar tokens em arquivos não-críticos (*Zero Overkill*). Gera o **Health Card 360°** executivo (0-100).
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/full_app_validator.md]
  Faça a validação holística 360° desta aplicação e apresente o Health Card executivo.
  ```

---

## 2. SDD (Software Design Doc & Zod Schemas)
* **Arquivo:** `prompts/driven-development/sdd_spec_driven.md`
* **Objetivo:** Exigir especificação técnica formal prévia (SDD/RFC) com Schemas Zod/TypeBox como fonte única da verdade antes de qualquer linha de implementação.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/sdd_spec_driven.md]
  Crie o Software Design Document e os Schemas Zod para a nova funcionalidade de [Nome].
  ```

---

## 3. SecDD (Security-Driven Development & Abuse Cases)
* **Arquivo:** `prompts/driven-development/secdd_abuse_cases.md`
* **Objetivo:** Criação de testes automatizados de invasão, simulação de BOLA/IDOR cross-tenant, injeção de campos restritos e testes de concorrência em saldo.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/secdd_abuse_cases.md]
  Crie a suíte de testes de abuso para o módulo de pagamentos e transferências.
  ```

---

## 4. BDD (Behavior-Driven Development)
* **Arquivo:** `prompts/driven-development/bdd_behavior_driven.md`
* **Objetivo:** Documentação viva em linguagem Gherkin (`.feature`), validação de transições ilegais em máquinas de estado e critérios de aceite executáveis.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/bdd_behavior_driven.md]
  Modele as regras de transição de status do pedido em arquivos .feature com sintaxe Gherkin.
  ```

---

## 5. TDD (Test-Driven Development)
* **Arquivo:** `prompts/driven-development/tdd_test_driven.md`
* **Objetivo:** Ciclo rigoroso Red-Green-Refactor, cobertura rigorosa de *Edge Cases*, eliminação de *over-mocking* e testes determinísticos ultrarrápidos.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/tdd_test_driven.md]
  Aplique TDD para criar os testes unitários do serviço de cálculo de impostos.
  ```

---

## 6. CDD (Contract-Driven Development)
* **Arquivo:** `prompts/driven-development/cdd_contract_driven.md`
* **Objetivo:** Contratos OpenAPI, AsyncAPI e validação Consumer-Driven Contracts (Pact) para impedir *breaking changes* entre serviços e clientes.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/cdd_contract_driven.md]
  Valide os contratos da API e certifique-se de que não há breaking changes com o frontend.
  ```

---

## 7. DDD (Domain-Driven Design)
* **Arquivo:** `prompts/driven-development/ddd_domain_driven.md`
* **Objetivo:** Modelagem estratégica (Bounded Contexts, Context Map, ACL) e tática (Aggregates com regra de 1 aggregate por transação, Entities, Value Objects imutáveis e Domain Events).
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/ddd_domain_driven.md]
  Modele o domínio deste módulo aplicando DDD estratégico e tático.
  ```

---

## 8. TypeDD (Type-Driven Design)
* **Arquivo:** `prompts/driven-development/typedd_type_driven.md`
* **Objetivo:** Aplicar os princípios *"Make illegal states unrepresentable"* e *"Parse, Don't Validate"*, tipagem nominal com Branded Types e máquinas de estado por Discriminated Unions com checagem exaustiva (`assertNever`).
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/typedd_type_driven.md]
  Refatore este modelo de dados aplicando Type-Driven Design para eliminar estados ilegais.
  ```

---

## 9. DataDD (Data-Driven Design)
* **Arquivo:** `prompts/driven-development/datadd_data_driven.md`
* **Objetivo:** Modelagem de banco orientada pela Matriz de Padrões de Acesso (Access Patterns Q1/Q2/Q3), regra ESR (Equality, Sort, Range) para índices compostos, covering indexes (`INCLUDE`) e controle de concorrência otimista.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/datadd_data_driven.md]
  Modele o esquema do banco de dados e os índices a partir dos padrões de acesso da aplicação.
  ```

---

## 10. Gerador da Pirâmide de Testes
* **Arquivo:** `prompts/driven-development/test_suite_generator.md`
* **Objetivo:** Engenheiro de QA autônomo que varre o repositório, identifica código sem cobertura e **implementa e roda** testes unitários, integração (Supertest/Testcontainers) e E2E (Playwright).
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/test_suite_generator.md]
  Gere a suíte de testes unitários e de integração deste módulo e execute até passar 100%.
  ```

---

## 11. Docs-as-Code & C4 Model
* **Arquivo:** `prompts/driven-development/technical_documentation.md`
* **Objetivo:** Arquiteto que mapeia stack, diagramas C4 Model, DER do banco de dados, endpoints, mensageria e gera `docs/architecture/ARCHITECTURE.md`.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/technical_documentation.md]
  Gere a documentação técnica completa da aplicação em docs/architecture/.
  ```

---

## 12. Engenharia de Contexto & Regras IA
* **Arquivo:** `prompts/driven-development/project_context.md`
* **Objetivo:** Engenheiro de Contexto que ensina as regras do negócio à LLM e gera os arquivos `CONTEXT.md`, `CLAUDE.md`, `.cursorrules` e `.github/copilot-instructions.md`.
* **Comando:**
  ```markdown
  @[.claude/prompts/driven-development/project_context.md]
  Crie o CONTEXT.md com o dicionário de negócio deste repositório e os arquivos de configuração para IAs.
  ```
