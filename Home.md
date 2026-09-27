# 🛡️ Bem-vindo à Wiki Oficial: Suíte de Prompts & Agent Skills (v2.4.0)

A **Suíte de Prompts & Agent Skills de AppSec, DevSecOps e Engenharia de Software (Yellow Team)** é uma biblioteca aberta de engenharia avançada projetada para capacitar desenvolvedores, arquitetos e agentes autônomos de IA (**Claude Code**, **Google Antigravity**, **Cursor**, **VSCode** / GitHub Copilot e **Windsurf**) a construir sistemas seguros, resilientes e escaláveis, em total conformidade com os mais rigorosos padrões da indústria:
* **OWASP ASTF 2023** (API Security Testing Framework)
* **OWASP ASVS v4.0.3 Nível 2** (Application Security Verification Standard)
* **OWASP Risk Rating Methodology**
* **OWASP Top 10 Proactive Controls 2024** & **WSTG v4.2**
* **Padrão Aberto Agent Skills** ([agentskills.io](https://agentskills.io/specification))

---

## 🌟 Destaques: Validação Holística & Auditoria 360° da Aplicação

> [!TIP]
> ### 🎯 Escolha o tipo de avaliação 360° para o seu projeto:
> 
> 1. **🏥 [Full App Validator 360°](Driven-Development#1-validação-holística-360-zero-overkill--overlap):**
>    - **Propósito:** Diagnóstico holístico de ponta a ponta nas 5 fronteiras herméticas (Borda, Domínio, Banco, Testes e DevOps) com **Zero Overlap** e **Zero Overkill**.
>    - **Entregável:** Health Card 360° com pontuação de maturidade (0-100) e Top 3 a 5 ações prioritárias imediatas.
>    - **Invocação via Prompt:** `@[.claude/prompts/driven-development/full_app_validator.md]`
>    - **Invocação via Skill:** `full-app-validator`
> 
> 2. **🛡️ [AppSec Auditor 360°](Seguranca-AppSec#1-auditoria-appsec-360-em-profundidade):**
>    - **Propósito:** Auditoria minuciosa de vulnerabilidades e pentest de código em 5 fases (Superfície, Inspeção, Crítica Mantis, Risco Calibrado 1-10 e PoCs), eliminando falsos positivos.
>    - **Entregável:** Matriz calibrada de vulnerabilidades, patches defensivos (*drop-in*) e relatórios **SARIF 2.1.0** para o GitHub Code Scanning / GitLab SAST.
>    - **Invocação via Prompt:** `@[.claude/prompts/security/appsec_auditor.md]`
>    - **Invocação via Skill:** `appsec-auditor`

---

## ⚡ Instalação Rápida (Prompts + Agent Skills)

Instale todos os **41 prompts** e as **4 Agent Skills** com um único comando no terminal do seu projeto:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash
```

> **Dica por IDE:**
> * **Claude Code (padrão oficial):** `curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash` *(instala em `.claude/prompts/` e `.claude/skills/`)*
> * **VSCode / Copilot:** `curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . vscode` *(instala em `.agent/prompts/` e `.agent/skills/`)*
> * **Cursor:** `curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . cursor` *(instala em `.cursor/rules/`, `.cursor/skills/` e `.agent/skills/`)*
> * **Todas as Ferramentas:** `curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . all`

Consulte o [⚡ Guia de Instalação e Integração](Instalacao) para parâmetros avançados e modo Git Submodule.

---

## 📚 Categorias do Ecossistema

* **[🧠 Agent Skills Nativas (agentskills.io)](Agent-Skills):** 4 Agent Skills com ativação semântica autônoma, Progressive Disclosure e scripts CLI determinísticos (`appsec-auditor`, `driven-development`, `full-app-validator` e `jev-system-one`).
* **[🎯 1. Driven Development (12 Prompts)](Driven-Development):** Metodologias formais para eliminar alucinações e spec drift (Full App Validator 360°, SDD, SecDD, BDD, TDD, CDD, DDD, TypeDD, DataDD, Gerador de Testes, Docs-as-Code e Contexto).
* **[🔒 2. Segurança & AppSec (19 Prompts)](Seguranca-AppSec):** Auditorias de vulnerabilidades (AppSec Auditor 360°, OWASP API Top 10 ASTF, Access Control BOLA, Authn/Identity, Input Validation, Secure Config, SSRF, Business Logic, Banco, Frontend, Secrets, Supply Chain, Threat Modeling, LLM AppSec, Mantis Adversarial Patching, Exploit Chaining, VCS Mining e Sec Advisor).
* **[⚙️ 3. DevOps, CI/CD & SRE (3 Prompts)](DevOps-SRE):** Hardening de pipelines (OIDC, SHA Pinning), segurança de Docker/Kubernetes, resiliência/observabilidade SRE e modelos de integração CI/CD com GitHub Issues, GitLab Boards e Jira.
* **[⚡ 4. Jev & System One (8 Prompts)](Jev-System-One):** Arquiteturas de inferência rápida (<100ms), primitivas tipadas (`Choice`, `Score`, `Noul`), Two-Model Cascades, guardrails de agentes, triagem de segredos, PII e cálculo determinístico de CVSS.

---

## 💡 Como Usar no Chat da sua Ferramenta

Basta referenciar o arquivo do prompt ou da skill no chat do agente:

```markdown
# Exemplo 1: Validação 360° da Saúde da Aplicação
@[.claude/prompts/driven-development/full_app_validator.md]
Faça a validação holística 360° desta aplicação e apresente o Health Card executivo.

# Exemplo 2: Auditoria Profunda de Segurança AppSec
@[.claude/prompts/security/appsec_auditor.md]
Execute a auditoria de segurança em profundidade nesta aplicação e gere a matriz calibrada com SARIF.

# Exemplo 3: Invocação via Agent Skill Autônoma
Use a skill @[skills/appsec-auditor] para auditar este repositório.
```
