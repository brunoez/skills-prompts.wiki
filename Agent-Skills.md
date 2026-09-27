# 🧠 Agent Skills Nativas (Padrão agentskills.io)

Além dos prompts estruturados, a suíte disponibiliza **4 Agent Skills oficiais** em conformidade com o padrão aberto da indústria [Agent Skills Specification](https://agentskills.io/specification).

Elas habilitam:
* **Ativação Semântica Autônoma:** O agente inspeciona o frontmatter YAML da skill e carrega o workflow automaticamente quando a demanda do usuário bate com os gatilhos (`Use when...`).
* **Progressive Disclosure:** As instruções detalhadas e scripts são carregados sob demanda, poupando tokens de contexto.
* **Ferramentas Determinísticas Integradas:** Scripts em Python puro (sem dependências externas) para auditoria, testes e geração de relatórios.

---

## 📋 Catálogo das 4 Agent Skills

| Skill | Especialidade | Entregáveis & Ferramentas Integradas |
| :--- | :--- | :--- |
| **[`appsec-auditor`](https://github.com/brunoez/skills-prompts/tree/main/skills/appsec-auditor)** | **Auditoria de Segurança AppSec (OWASP ASTF, ASVS L2 & Mantis-Enhanced)** | • Fluxo em 5 fases com Crítica de Viabilidade Mantis e Calibração de Risco (1-10)<br/>• `sarif_builder.py`: Gerador de relatórios SARIF 2.1.0 para GitHub Security<br/>• `report_generator.py`: Gerador de relatórios em Markdown e issues<br/>• `references/`: Guias modulares (ASTF, ASVS L2, BOLA, SSRF, Viability Critique, PoCs)<br/>• `examples/`: Teste de abuso BOLA em pytest e client fetch seguro em TypeScript |
| **[`driven-development`](https://github.com/brunoez/skills-prompts/tree/main/skills/driven-development)** | **Engenharia de Software & Suíte Driven Design (DDD, DataDD, TypeDD, SDD, CDD, BDD, SecDD, TDD)** | • Ciclo em 6 fases: Domínio → Storage → Tipos → Contratos → Aceite/Abuso → TDD<br/>• `test_runner.py`: Executor universal com detecção automática de stack (Node, Python, Go, Rust)<br/>• `references/`: Guias modulares de DDD, DataDD, TypeDD, Matriz de Pipeline, SDD, TDD, BDD, CDD, SecDD e Pirâmide<br/>• `examples/`: Máquinas de estado TypeDD, DDL DataDD, schemas Zod e fixtures |
| **[`full-app-validator`](https://github.com/brunoez/skills-prompts/tree/main/skills/full-app-validator)** | **Validação Holística 360° (Zero Overkill & Zero Overlap)** | • Avaliação integrada de Arquitetura, Segurança, Testes e SRE em 3 fases<br/>• `health_card.py`: Gerador determinístico de Health Card e pontuação de maturidade (0-100)<br/>• `references/`: Matriz de 5 fronteiras herméticas e cascata de triagem progressiva<br/>• Top 3 a 5 ações prioritárias imediatas |
| **[`jev-system-one`](https://github.com/brunoez/skills-prompts/tree/main/skills/jev-system-one)** | **Decisões Estruturadas & Guardrails System One (TypeSafe AI)** | • Padrão Two-Model Cascade (<100ms para System 1 + System 2 para raciocínio)<br/>• Primitivas tipadas: `Choice`, `Score` e `Noul` com calibração de probabilidade<br/>• `references/`: HTTP API Reference, Primitivas e Anti-Patterns de Jaggedness<br/>• `examples/`: Guardrails LangChain, cascade TypeScript, scanner de segredos, auditor MCP e cálculo de CVSS |

---

## 🛠️ Ferramentas CLI Executáveis Integradas

### 1. Gerador de Health Card 360° (`health_card.py`)
Inspeciona estruturalmente o repositório em menos de 1 segundo e gera o Health Card da aplicação:

```bash
# Exibir Health Card em Markdown no terminal:
python3 skills/full-app-validator/scripts/health_card.py . --format markdown

# Salvar relatório em arquivo:
python3 skills/full-app-validator/scripts/health_card.py . --output docs/health-card.md

# Gerar JSON para dashboards e CI/CD:
python3 skills/full-app-validator/scripts/health_card.py . --json
```

---

### 2. Gerador de Relatórios SARIF 2.1.0 (`sarif_builder.py`)
Converte vulnerabilidades identificadas em arquivo SARIF compatível com GitHub Code Scanning e GitLab SAST:

```bash
python3 skills/appsec-auditor/scripts/sarif_builder.py \
  --input findings.json \
  --output results.sarif
```

---

### 3. Gerador de Relatórios Executivos & Issues (`report_generator.py`)
Produz o relatório executivo completo em Markdown e cria arquivos de issues individuais para sincronização:

```bash
python3 skills/appsec-auditor/scripts/report_generator.py \
  --input findings.json \
  --output docs/security-audit-report.md \
  --issues-dir docs/issues/
```

---

### 4. Executor Universal de Testes (`test_runner.py`)
Detecta automaticamente a linguagem e framework do projeto e executa os testes retornando status determinístico:

```bash
python3 skills/driven-development/scripts/test_runner.py --root .
```

---

## 💡 Como Usar as Skills no seu Ambiente

### 1. No Claude Code
As skills instaladas em `.claude/skills/` são carregadas nativamente pelo Claude Code em cada sessão de terminal.
Você pode ativá-las:
* **Automaticamente:** Faça qualquer pedido relacionado ao escopo da skill (ex: *"faça uma auditoria de segurança das rotas da aplicação"*).
* **Explicitamente:**
  ```markdown
  Use a skill @[skills/appsec-auditor] para auditar a segurança deste repositório e gerar os artefatos SARIF.
  ```

### 2. No VSCode / Cursor / Windsurf
* **No Cursor:** O Cursor detecta em `.cursor/skills/` e `.agent/skills/`.
* **No VSCode:** Disponíveis em `.agent/skills/`.
* **Invocação:** Basta mencionar a pasta da skill no chat ou invocar seu arquivo `SKILL.md`.
