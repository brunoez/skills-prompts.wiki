# 🔒 Segurança & Application Security (AppSec)

Auditorias especializadas linha a linha para blindar a aplicação contra ataques reais, fraudes e vulnerabilidades conhecidas, 100% alinhadas ao **OWASP ASTF 2023** e ao **OWASP Cheat Sheet Series**.

---

## 1. OWASP API Security Top 10 (ASTF Suite)
* **Arquivo:** `prompts/security/api.md`
* **Escopo:** Suíte de 16 módulos de teste do OWASP ASTF, autorização cruzada com 2 tokens (BOLA/BFLA), BOPLA (Mass Assignment & Excessive Data Exposure), GraphQL Security, gRPC reflection/interceptors, GenAI/LLM prompt injection, SSRF, detecção de Shadow/Zombie APIs e geração de relatório SARIF v2.1.0.

---

## 2. Business Logic Flaws & Idempotência
* **Arquivo:** `prompts/security/business.md`
* **Escopo:** OWASP Business Logic Security, integridade de preços/quantidades, validação mandatória de chaves de idempotência (`Idempotency-Key`) com locks distribuídos, pulo de etapas (*skip-step*), TOCTOU, poluição de parâmetros HTTP (HPP) e trilhas de auditoria imutáveis.

---

## 3. Banco de Dados & Concorrência (OWASP DB Security)
* **Arquivo:** `prompts/security/db.md`
* **Escopo:** OWASP Database Security & Access Control, princípio do menor privilégio (roles DML segregadas), transporte seguro (`sslmode=verify-full`), criptografia de campos sensíveis (KMS), injeções em procedures dinâmicas, NoSQL operator injection, N+1 queries, deadlocks e limites transacionais DDD.

---

## 4. Frontend & SPAs (OWASP Client-Side Security)
* **Arquivo:** `prompts/security/frontend.md`
* **Escopo:** OWASP Client-Side Security & DOM XSS, suporte a **Trusted Types API** (`require-trusted-types-for 'script'`), validação estrita de `window.postMessage`, prefixos de cookies seguros (`__Host-` / `__Secure-`), Clickjacking Defense (`frame-ancestors`), CSP estrito e Core Web Vitals.

---

## 5. Gestão de Segredos & Criptografia (OWASP Standards)
* **Arquivo:** `prompts/security/secrets.md`
* **Escopo:** Scanner automatizado de credenciais com `trufflehog3`, padrão ouro de hashing de senhas (**Argon2id** $\ge 64\,\text{MB}$, 3 iterações, 4 threads / bcrypt $\ge 12$), arquitetura de Salt + Pepper com KMS, mitigação de Timing Attacks (`crypto.timingSafeEqual`) e limpeza de memória (*zeroization*).

---

## 6. Supply Chain & SCA (OWASP SCVS)
* **Arquivo:** `prompts/security/supply_chain.md`
* **Escopo:** Prevenção contra **alucinação de pacotes por IA (*Slopsquatting*)**, geração de SBOM padronizados (**CycloneDX** e **SPDX**), prevenção de Dependency Confusion, scripts maliciosos de ciclo de vida (`postinstall`), builds determinísticos com `--ignore-scripts` e CVEs.

---

## 7. Modelagem de Ameaças (STRIDE/PASTA)
* **Arquivo:** `prompts/security/threat_modeling.md`
* **Escopo:** Mapeamento formal de fronteiras de confiança (*Trust Boundaries*), as 4 Perguntas Fundamentais do Threat Modeling Manifesto, decomposição **STRIDE-per-Element** e matriz de contramedidas arquiteturais com scoring CVSS/DREAD.

---

## 8. Aplicações de IA (OWASP LLM Top 10)
* **Arquivo:** `prompts/security/ai_appsec.md`
* **Escopo:** Prompt Injection direto/indireto, Insecure Output Handling, Excessive Agency, vazamento de system prompt e isolamento multi-tenant em vetores/RAG.
