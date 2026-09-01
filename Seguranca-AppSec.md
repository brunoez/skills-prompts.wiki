# 🔒 Segurança & Application Security (AppSec)

Auditorias especializadas linha a linha para blindar a aplicação contra ataques reais, fraudes e vulnerabilidades conhecidas.

---

## 1. OWASP API Security Top 10
* **Arquivo:** `prompts/security/api.md`
* **Escopo:** BOLA/IDOR, BFA, Mass Assignment, Rate Limiting, Timeouts e vazamento de dados em APIs.

---

## 2. Business Logic Flaws & Fraudes
* **Arquivo:** `prompts/security/business.md`
* **Escopo:** Manipulação de preços/quantidades, pulo de etapas no checkout (*skip-step*), cupons infinitos e *Race Conditions* (TOCTOU).

---

## 3. Banco de Dados & Concorrência
* **Arquivo:** `prompts/security/db.md`
* **Escopo:** Limites DDD, Dual Write, N+1 queries, índices, locks pessimistas/otimistas, deadlocks e SQL Injection.

---

## 4. Frontend & SPAs
* **Arquivo:** `prompts/security/frontend.md`
* **Escopo:** XSS, CSRF, Open Redirect, armazenamento inseguro de sessão, vazamento no bundle JS, CSP e Core Web Vitals.

---

## 5. Gestão de Segredos & TruffleHog3
* **Arquivo:** `prompts/security/secrets.md`
* **Escopo:** Scanner automatizado de credenciais e chaves expostas em código, `.env` e histórico git usando `trufflehog3`.

---

## 6. Supply Chain & SCA
* **Arquivo:** `prompts/security/supply_chain.md`
* **Escopo:** Prevenção contra **alucinação de pacotes por IA (*Slopsquatting*)**, scripts de `postinstall` maliciosos e integridade de lockfiles.

---

## 7. Threat Modeling STRIDE
* **Arquivo:** `prompts/security/threat_modeling.md`
* **Escopo:** Modelagem formal de ameaças STRIDE e definição de fronteiras de confiança (*Trust Boundaries*) antes da implementação.

---

## 8. Aplicações de IA (OWASP LLM)
* **Arquivo:** `prompts/security/ai_appsec.md`
* **Escopo:** Prompt Injection direto/indireto, Insecure Output Handling, Excessive Agency e isolamento de tenants em vetores/RAG.
