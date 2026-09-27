# 🔒 Segurança & Application Security (19 Prompts)

Auditorias especializadas linha a linha para blindar a aplicação contra ataques reais, fraudes e vulnerabilidades conhecidas, 100% alinhadas ao **OWASP ASTF 2023**, **OWASP ASVS v4.0.3 Nível 2**, **OWASP Risk Rating Methodology**, **OWASP WSTG v4.2** e **OWASP Top 10 Proactive Controls 2024**.

---

## 1. Auditoria AppSec 360° em Profundidade
* **Arquivo:** `prompts/security/appsec_auditor.md`
* **Escopo:** Pentest de código e auditoria em 5 fases (Mapeamento de Superfície, Inspeção Sistemática, Crítica Mantis de Viabilidade de Release, Calibração de Risco 1.0 a 10.0 e PoCs com SARIF). Elimina falsos positivos teóricos e gera artefatos prontos para o GitHub Code Scanning.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/appsec_auditor.md]
  Execute a auditoria de segurança em profundidade nesta aplicação e gere a matriz calibrada com SARIF.
  ```

---

## 2. OWASP API Security Top 10 (ASTF Suite)
* **Arquivo:** `prompts/security/api.md`
* **Escopo:** 16 módulos de teste do OWASP ASTF, autorização cruzada com 2 tokens (BOLA/BFLA), BOPLA (Mass Assignment & Excessive Data Exposure), Magic Bytes em uploads, Directory Traversal, SSTI, WebSockets/CSWSH, GraphQL Security, gRPC e exportação SARIF v2.1.0.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/api.md]
  Execute a auditoria de APIs neste repositório e gere o relatório em PDF e SARIF.
  ```

---

## 3. Controle de Acesso & BOLA (OWASP Proactive C1)
* **Arquivo:** `prompts/security/access_control.md`
* **Escopo:** Deny-by-default, autorização centralizada, BOLA/IDOR com checagem de titularidade e escopo de tenancy na consulta, escalada vertical/BFLA, isolamento multi-tenant e testes negativos de autorização.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/access_control.md]
  Audite o controle de acesso e autorização deste repositório contra BOLA, IDOR e escalada de privilégio.
  ```

---

## 4. Identidades Digitais & Sessões (OWASP Proactive C7)
* **Arquivo:** `prompts/security/authn_identity.md`
* **Escopo:** Autenticação e hashing de senha (**Argon2id**), regeneração de sessão pós-login (anti-session fixation), MFA/2FA, JWT estrito (rejeição de `alg:none`), OAuth2/OIDC com PKCE e fluxos de recuperação de senha seguros.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/authn_identity.md]
  Audite os fluxos de autenticação, gerenciamento de sessões e emissão de tokens JWT.
  ```

---

## 5. Validação de Entrada & Exceções (OWASP Proactive C3)
* **Arquivo:** `prompts/security/input_validation.md`
* **Escopo:** Validação positiva (allow-list) em todas as fronteiras de confiança, canonicalização Unicode, schemas estritos contra Mass Assignment, deserialização segura (XXE, zip slip) e tratamento centralizado de erros sem vazamento de stack traces.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/input_validation.md]
  Audite os endpoints e DTOs contra Mass Assignment, injeções e vazamento de stack traces.
  ```

---

## 6. Configuração Segura por Padrão (OWASP Proactive C5)
* **Arquivo:** `prompts/security/secure_config.md`
* **Escopo:** Secure-by-default, desativação de debug em produção, headers de segurança (`HSTS`, `CSP`, `X-Content-Type-Options: nosniff`, `frame-ancestors`), CORS restritivo com allow-list estrita e atributos de cookies (`Secure`, `HttpOnly`, `SameSite`).
* **Comando:**
  ```markdown
  @[.claude/prompts/security/secure_config.md]
  Audite as configurações de segurança, headers HTTP, CORS e cookies da aplicação.
  ```

---

## 7. SSRF & Egress Filtering (OWASP Proactive C10)
* **Arquivo:** `prompts/security/ssrf.md`
* **Escopo:** Mapeamento de sinks de saída (webhooks, geração de PDF, proxies de imagem), allow-list de protocolos (bloqueando `file://`, `gopher://`), resolução de DNS contra rebinding, bloqueio de metadados de nuvem (`169.254.169.254`) e filtragem de IPs privados (RFC 1918).
* **Comando:**
  ```markdown
  @[.claude/prompts/security/ssrf.md]
  Audite todas as chamadas HTTP externas e webhooks contra Server-Side Request Forgery (SSRF).
  ```

---

## 8. Business Logic Flaws, Idempotência & Uploads (WSTG-BUSL)
* **Arquivo:** `prompts/security/business.md`
* **Escopo:** OWASP Business Logic Security, integridade de preços/quantidades, validação de Magic Bytes em uploads, chaves de idempotência (`Idempotency-Key`) com locks distribuídos, pulo de etapas (*skip-step*), TOCTOU e trilhas de auditoria imutáveis.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/business.md]
  Audite as regras de negócio contra fraudes, race conditions (TOCTOU) e falta de idempotência.
  ```

---

## 9. Banco de Dados & Concorrência (OWASP DB Security)
* **Arquivo:** `prompts/security/db.md`
* **Escopo:** Menor privilégio no DB, transporte seguro (`sslmode=verify-full`), criptografia de campos sensíveis (KMS), injeções em procedures dinâmicas, NoSQL operator injection, deadlocks e limites transacionais.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/db.md]
  Audite as queries, permissões de banco e migrações contra SQLi, NoSQL injection e concorrência.
  ```

---

## 10. Frontend & SPAs (Trusted Types & CSP)
* **Arquivo:** `prompts/security/frontend.md`
* **Escopo:** DOM XSS, suporte a **Trusted Types API** (`require-trusted-types-for 'script'`), segurança de WebSockets & CSWSH, validação estrita de `window.postMessage`, prefixos de cookies seguros (`__Host-`), Clickjacking Defense e CSP.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/frontend.md]
  Audite os componentes frontend contra DOM XSS, vazamento de tokens e vulnerabilidades client-side.
  ```

---

## 11. Gestão de Segredos, Criptografia & Sessão
* **Arquivo:** `prompts/security/secrets.md`
* **Escopo:** Scanner automatizado de credenciais com `trufflehog3`, padrão ouro de hashing de senhas (**Argon2id**), arquitetura de Salt + Pepper com KMS, mitigação de Timing Attacks (`crypto.timingSafeEqual`) e limpeza de memória (*zeroization*).
* **Comando:**
  ```markdown
  @[.claude/prompts/security/secrets.md]
  Configure o venv, execute o TruffleHog3 e faça a triagem de segredos e hashing.
  ```

---

## 12. Supply Chain & SCA (OWASP SCVS)
* **Arquivo:** `prompts/security/supply_chain.md`
* **Escopo:** Prevenção contra **alucinação de pacotes por IA (*Slopsquatting*)**, geração de SBOM padronizados (**CycloneDX** e **SPDX**), prevenção de Dependency Confusion e scripts maliciosos de `postinstall`.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/supply_chain.md]
  Audite as dependências contra pacotes alucinados, gere o SBOM e verifique CVEs.
  ```

---

## 13. Modelagem de Ameaças (STRIDE/PASTA)
* **Arquivo:** `prompts/security/threat_modeling.md`
* **Escopo:** Mapeamento formal de fronteiras de confiança (*Trust Boundaries*), as 4 Perguntas Fundamentais do Threat Modeling Manifesto, decomposição **STRIDE-per-Element** e matriz de contramedidas arquiteturais.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/threat_modeling.md]
  Faça a modelagem de ameaças STRIDE e DFD para a arquitetura desta aplicação.
  ```

---

## 14. Aplicações de IA (OWASP LLM Top 10)
* **Arquivo:** `prompts/security/ai_appsec.md`
* **Escopo:** Prompt Injection direto/indireto, Insecure Output Handling, Excessive Agency, vazamento de system prompt e isolamento multi-tenant em vetores/RAG.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/ai_appsec.md]
  Audite as integrações de IA contra Prompt Injection e Insecure Output.
  ```

---

## 15. Correção Adversarial (Red/Blue Loop)
* **Arquivo:** `prompts/security/adversarial_patching.md`
* **Escopo:** Protocolo de remediação com separação estrita de deveres (Patcher vs. Re-Attacker), caça a bypasses de encoding/path e teste de regressão automatizado (*Google Mantis Pattern*).
* **Comando:**
  ```markdown
  @[.claude/prompts/security/adversarial_patching.md]
  Aplique o loop de correção adversarial Red/Blue com re-ataque para eliminar bypasses.
  ```

---

## 16. Exploit Chaining & Kill Chains
* **Arquivo:** `prompts/security/exploit_chaining.md`
* **Escopo:** Composição de múltiplos achados de severidade baixa/média em cadeias de ataque multi-stage (Super Findings), diagramas de sequência de ataque e identificação de choke points defensivos.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/exploit_chaining.md]
  Analise os achados desta aplicação e componha cenários de exploit chaining / kill chains.
  ```

---

## 17. Mineração de Histórico Git (VCS Mining)
* **Arquivo:** `prompts/security/vcs_security_history.md`
* **Escopo:** Rastreamento de patches de segurança anteriores no Git, detecção de regressões acidentais em merges/refatorações e mapeamento de invariantes históricos de segurança.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/vcs_security_history.md]
  Mine o histórico de commits do repositório em busca de regressões e invariantes de segurança.
  ```

---

## 18. Developer Security Advisor (Shift-Left)
* **Arquivo:** `prompts/security/sec_advisor.md`
* **Escopo:** Pair programming defensivo em tempo real durante a escrita de código, consultando modelos de ameaça, regras de arquitetura e propondo correções idiomáticas imediatas.
* **Comando:**
  ```markdown
  @[.claude/prompts/security/sec_advisor.md]
  Atue como Developer Security Advisor e avalie este trecho de código em tempo real.
  ```
