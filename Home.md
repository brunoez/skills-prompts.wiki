# 🛡️ Bem-vindo à Wiki Oficial: Suíte de Prompts

A **Suíte de Prompts de AppSec, DevSecOps e Engenharia de Software (Yellow Team)** é uma biblioteca aberta de prompts estruturados, projetada para capacitar desenvolvedores, arquitetos e agentes de Inteligência Artificial (Antigravity, Cursor, Windsurf, Claude Code, GitHub Copilot) a construir sistemas seguros, resilientes e escaláveis, em total conformidade com o **OWASP ASTF 2023** e o **OWASP Cheat Sheet Series**.

---

## ⚡ Instalação Rápida

Você pode instalar toda a suíte de prompts na raiz de qualquer projeto com um único comando:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash
```

> **Cursor:** `curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . cursor`  
> **Windsurf:** `curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . windsurf`  
> **Todas as ferramentas:** `curl -sSL https://raw.githubusercontent.com/brunoez/prompts/main/install.sh | bash -s -- . all`

---

## 📚 Categorias de Prompts

* **[🎯 Driven Developments](Driven-Development):** Metodologias formais para evitar alucinação e spec drift (SDD, SecDD, BDD, TDD, CDD, Gerador de Testes e Docs-as-Code).
* **[🛡️ Segurança & AppSec](Seguranca-AppSec):** Auditorias profundas de segurança (OWASP API Top 10 / ASTF, Lógica de Negócio & Idempotência, Concorrência de Banco, Frontend & Trusted Types, TruffleHog3 & Argon2id, Supply Chain & SCVS, STRIDE-per-Element e LLM AppSec).
* **[⚙️ DevOps, CI/CD & SRE](DevOps-SRE):** Hardening de esteiras de CI/CD (OIDC, SHA Pinning), segurança de Docker/Kubernetes e observabilidade/resiliência SRE.
* **[📖 Contexto & Regras para IAs](Contexto-IA):** Criação e padronização dos arquivos `CONTEXT.md`, `CLAUDE.md`, `.cursorrules` e `.github/copilot-instructions.md`.

---

## 💡 Como Usar os Prompts no Chat da IDE / Agente

Basta mencionar o caminho do prompt no chat do seu agente e dar a instrução desejada:

```markdown
@[.agent/prompts/security/api.md]
Execute a auditoria de APIs neste repositório e gere o relatório em PDF e SARIF.
```
