# 🎯 Metodologias Driven Development

As metodologias *Driven Development* atuam como **guardrails formais** que eliminam alucinações, *spec drift* e código descartável gerado por IAs sem planejamento.

---

## 1. SDD (Software Design Doc)
* **Arquivo:** `prompts/driven-development/sdd_spec_driven.md`
* **Objetivo:** Exigir especificação técnica formal prévia (SDD/RFC) com Schemas Zod/TypeBox antes de qualquer linha de código.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/sdd_spec_driven.md]
  Crie o Software Design Document e os Schemas Zod para a nova funcionalidade de [Nome].
  ```

---

## 2. SecDD (Security-Driven Development & Abuse Cases)
* **Arquivo:** `prompts/driven-development/secdd_abuse_cases.md`
* **Objetivo:** Criação de testes automatizados de invasão, simulação de BOLA/IDOR, injeção de campos restritos e testes de concorrência.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/secdd_abuse_cases.md]
  Crie a suíte de testes de abuso para o módulo de pagamentos e transferências.
  ```

---

## 3. BDD (Behavior-Driven Development)
* **Arquivo:** `prompts/driven-development/bdd_behavior_driven.md`
* **Objetivo:** Documentação viva em linguagem Gherkin (`.feature`) e garantia de transições válidas em máquinas de estado.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/bdd_behavior_driven.md]
  Modele as regras de transição de status do pedido em arquivos .feature.
  ```

---

## 4. TDD (Test-Driven Development)
* **Arquivo:** `prompts/driven-development/tdd_test_driven.md`
* **Objetivo:** Ciclo rigoroso Red-Green-Refactor, cobertura de edge cases e eliminação de *over-mocking*.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/tdd_test_driven.md]
  Aplique TDD para criar os testes unitários do serviço de cálculo de impostos.
  ```

---

## 5. CDD (Contract-Driven Development)
* **Arquivo:** `prompts/driven-development/cdd_contract_driven.md`
* **Objetivo:** Contratos OpenAPI e validação Consumer-Driven Contracts (Pact) para impedir breaking changes entre frontend e backend.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/cdd_contract_driven.md]
  Valide os contratos da API e certifique-se de que não há breaking changes.
  ```

---

## 6. Gerador da Pirâmide de Testes
* **Arquivo:** `prompts/driven-development/test_suite_generator.md`
* **Objetivo:** Engenheiro de QA que varre o repositório, identifica código sem testes e **implementa e roda** testes unitários, de integração e E2E.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/test_suite_generator.md]
  Gere a suíte de testes unitários e de integração deste módulo e execute até passar 100%.
  ```

---

## 7. Docs-as-Code & C4 Model
* **Arquivo:** `prompts/driven-development/technical_documentation.md`
* **Objetivo:** Arquiteto que mapeia a stack, diagramas C4 Model, DER do banco de dados, endpoints e gera `docs/architecture/ARCHITECTURE.md`.
* **Comando:**
  ```markdown
  @[.agent/prompts/driven-development/technical_documentation.md]
  Gere a documentação técnica completa da aplicação em docs/architecture/.
  ```
