# ⚡ Guia de Instalação e Integração

A instalação da suíte de prompts é feita com um comando *one-liner* que baixa e organiza os arquivos diretamente no diretório do seu projeto.

---

## 💻 Como Instalar

### 1. Padrão Universal (`.agent/prompts/`)
Ideal para Antigravity, Claude Code, GitHub Copilot e agentes baseados em CLI:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash
```

---

### 2. Para Cursor (`.cursor/rules/`)
Copia os prompts como regras do Cursor:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . cursor
```

---

### 3. Para Windsurf (`.windsurf/rules/`)
Copia os prompts como regras do Windsurf Cascade:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . windsurf
```

---

### 4. Para Todas as Ferramentas
Instala simultaneamente em `.agent/prompts/`, `.cursor/rules/` e `.windsurf/rules/`:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . all
```

---

## 📁 Estrutura Resultante no seu Repositório

```plaintext
seu-projeto/
├── .agent/prompts/
│   ├── driven-development/
│   │   ├── bdd_behavior_driven.md
│   │   ├── cdd_contract_driven.md
│   │   ├── project_context.md
│   │   ├── sdd_spec_driven.md
│   │   ├── secdd_abuse_cases.md
│   │   ├── tdd_test_driven.md
│   │   ├── test_suite_generator.md
│   │   └── technical_documentation.md
│   ├── security/
│   │   ├── ai_appsec.md
│   │   ├── api.md
│   │   ├── business.md
│   │   ├── db.md
│   │   ├── frontend.md
│   │   ├── secrets.md
│   │   ├── supply_chain.md
│   │   └── threat_modeling.md
│   └── devops/
│       ├── cicd_pipeline.md
│       ├── iac_docker_k8s.md
│       └── resilience_observability.md
├── src/
├── tests/
├── docs/
├── CONTEXT.md
└── CLAUDE.md / .cursorrules
```
