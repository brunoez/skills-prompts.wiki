# ⚡ Jev & System One Models (TypeSafe AI)

A suíte **Jev & System One** introduz padrões arquiteturais de IA estruturada e determinística, projetados para **eliminar a fragilidade do parsing de JSON livre**, reduzir latência para sub-100ms e blindar fluxos de agentes contra alucinações e *Excessive Agency*.

Inspirado no conceito cognitivo de Daniel Kahneman (*System 1: rápido, intuitivo e calibrado; System 2: analítico e profundo*), o framework aplica **Two-Model Cascades**: modelos System 1 rápidos e econômicos tomam decisões estruturadas imediatas, acionando modelos System 2 mais pesados apenas quando estritamente necessário.

---

## 🧩 Primitivas Centrais da Arquitetura

1. **`Choice` (Classificação Estrita de Probabilidade):** Seleciona opções de um vocabulário fechado com calibração probabilística e cálculo de dispersão ($\Delta P = P_1 - P_2$).
2. **`Score` (Avaliação Contínua e Calibrada):** Produz pontuações numéricas delimitadas e normalizadas (0 a 1 ou 1 a 10) sem alucinações de formato.
3. **`Noul` (Extração Estruturada Tipada):** Extração direta em tipos primitivos tipados sem risco de quebra de sintaxe JSON.

---

## 📋 Catálogo dos 8 Prompts da Suíte Jev

### 1. Arquitetura System One & Anti-Overkill
* **Arquivo:** `prompts/jev/system_one_architecture.md`
* **Escopo:** Diagnóstico de gargalos em pipelines de IA, eliminação de LLM-as-a-judge dispendiosos e substituição por Two-Model Cascades com primitivas tipadas.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/system_one_architecture.md]
  Analise este pipeline de IA e desenhe uma arquitetura em cascata Two-Model Cascade com Jev.
  ```

---

### 2. Guardrails de Agentes & Excessive Agency (OWASP LLM06)
* **Arquivo:** `prompts/jev/agent_guardrails_safety.md`
* **Escopo:** Interceptação pré-execução de chamadas de ferramentas (*tool calling*) em agentes autônomos em <100ms, bloqueando comandos destrutivos (SQL `DROP`/`DELETE`, `rm -rf`, alterações de permissão) com aprovação condicional por confiança.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/agent_guardrails_safety.md]
  Implemente um guardrail de execução de tools em tempo real com Jev antes de comandos sensíveis.
  ```

---

### 3. Roteamento de Intenção & Speculative Fan-out
* **Arquivo:** `prompts/jev/intent_routing_dispatch.md`
* **Escopo:** Despacho dinâmico e classificação de intenções de alta velocidade para triagem de requisições, direcionando para lógica determinística, modelos leves ou modelos frontier.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/intent_routing_dispatch.md]
  Projete uma camada de despacho dinâmico para triagem de requisições com Jev.
  ```

---

### 4. Verificação de RAG & Fidedignidade de Citações (OWASP LLM09)
* **Arquivo:** `prompts/jev/rag_verification_guardrails.md`
* **Escopo:** Re-ranking de passagens recuperadas do vector store, descarte de ruído irrelevante pré-geração e validação factual estrita de citações sem o custo de um segundo LLM.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/rag_verification_guardrails.md]
  Audite o pipeline de RAG adicionando re-ranking e verificação de citações pós-geração com Jev.
  ```

---

### 5. Triagem Semântica de Segredos (OWASP ASVS V14)
* **Arquivo:** `prompts/jev/secret_detection_triage.md`
* **Escopo:** Pipeline híbrido combinando expressões regulares com validação semântica rápida do Jev para eliminar falsos positivos (hashes git, UUIDs, seeds de teste) e capturar senhas em configs de baixa entropia.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/secret_detection_triage.md]
  Construa um pipeline de triagem de segredos combinando regex e validação semântica com Jev.
  ```

---

### 6. Auditoria de Agent Skills & MCP (OWASP LLM01/LLM06)
* **Arquivo:** `prompts/jev/mcp_agent_security_scan.md`
* **Escopo:** Varredura estática e semântica de definições `SKILL.md` e servidores MCP contra *prompt injection*, descrições envenenadas (*tool description poisoning*) e ferramentas com privilégios excessivos.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/mcp_agent_security_scan.md]
  Escaneie os diretórios de Agent Skills e configurações MCP para detectar comportamentos suspeitos.
  ```

---

### 7. Sanitização & Mascaramento de PII em Três Camadas (ASVS V8)
* **Arquivo:** `prompts/jev/pii_sanitization_guardrail.md`
* **Escopo:** Portão multicategórico para 13 classes de dados pessoais (CPF, e-mail, cartões, senhas, telefones, RG), cálculo de score de sensibilidade IBM, desambiguação de sequências numéricas e mascaramento determinístico irreversível.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/pii_sanitization_guardrail.md]
  Implemente um guardrail de PII em três camadas com Jev antes de enviar dados a LLMs externos.
  ```

---

### 8. Triagem de Falhas & Cálculo Determinístico de CVSS v3.1/v4.0
* **Arquivo:** `prompts/jev/vulnerability_triage_cvss.md`
* **Escopo:** Elicitação paralela de métricas base com Jev Choice, análise de dispersão de certeza ($\Delta P$), detecção de ambiguidade qualitativa e cálculo estrito em código usando as equações oficiais da FIRST.
* **Comando:**
  ```markdown
  @[.claude/prompts/jev/vulnerability_triage_cvss.md]
  Construa uma esteira de triagem de segurança extraindo métricas qualitativas e calculando a pontuação CVSS.
  ```
