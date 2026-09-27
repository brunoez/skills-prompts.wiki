# ⚡ Guia de Instalação e Integração (v2.4.0)

A instalação da suíte é feita através de um script automatizado (`install.sh`) que instala simultaneamente os **41 prompts especializados** e as **4 Agent Skills oficiais** nos diretórios corretos de cada IDE, de forma 100% não-destrutiva.

---

## 💻 Modos de Instalação

### 1. Padrão Oficial: Claude Code (`.claude/`)
Instala os prompts em `.claude/prompts/` e as Agent Skills em `.claude/skills/`:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash
```

---

### 2. Para VSCode / GitHub Copilot (`.agent/`)
Instala os prompts em `.agent/prompts/` e as Agent Skills em `.agent/skills/`:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . vscode
```

---

### 3. Para Cursor (`.cursor/` e `.agent/`)
Instala os prompts em `.cursor/rules/` e as skills em `.cursor/skills/` e `.agent/skills/`:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . cursor
```

---

### 4. Para Windsurf Cascade (`.windsurf/` e `.agent/`)
Instala os prompts em `.windsurf/rules/` e as skills em `.windsurf/skills/` e `.agent/skills/`:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . windsurf
```

---

### 5. Universal (Todas as Ferramentas)
Instala simultaneamente em todas as pastas suportadas (`.claude`, `.agent`, `.cursor`, `.windsurf`):

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . all
```

---

## 🔧 Parâmetros Avançados do Instalador

Você pode passar 3 parâmetros para o script:

```bash
bash install.sh [DIRETORIO_ALVO] [MODO_IDE] [COMPONENTE]
```

* **`DIRETORIO_ALVO`:** Caminho onde instalar (padrão: `.`).
* **`MODO_IDE`:** `claude` (padrão), `vscode`, `cursor`, `windsurf`, `all`, `submodule`.
* **`COMPONENTE`:**
  * `all` (padrão): instala Prompts + Agent Skills.
  * `prompts`: instala somente os 41 prompts markdown.
  * `skills`: instala somente as 4 Agent Skills (`appsec-auditor`, `driven-development`, `full-app-validator`, `jev-system-one`).

**Exemplo:** Instalar apenas as Agent Skills para o Cursor no diretório atual:
```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . cursor skills
```

---

## 📦 Modo Git Submodule

Para incluir a suíte como submódulo rastreável no Git:

```bash
curl -sSL https://raw.githubusercontent.com/brunoez/skills-prompts/main/install.sh | bash -s -- . submodule
```

Ou manualmente via Git:
```bash
git submodule add https://github.com/brunoez/skills-prompts.git .agent/prompts
git submodule update --init --recursive
```

---

## 📁 Estrutura de Diretórios Resultante

```plaintext
seu-projeto/
├── .claude/                      # Ou .agent/, .cursor/, .windsurf/
│   ├── prompts/                  # 41 Prompts Especializados
│   │   ├── driven-development/   # 12 Prompts de Metodologias & Testes
│   │   ├── security/             # 19 Prompts de AppSec & Pentest
│   │   ├── devops/               # 3 Prompts de Infraestrutura & SRE
│   │   └── jev/                  # 8 Prompts de TypeSafe AI & Guardrails
│   └── skills/                   # 4 Agent Skills Nativas (agentskills.io)
│       ├── appsec-auditor/       # Auditoria OWASP, SARIF builder e PoCs
│       ├── driven-development/   # Ciclo Driven Design e test_runner.py
│       ├── full-app-validator/   # Validação 360° e health_card.py
│       └── jev-system-one/       # Cascades System 1 e guardrails <100ms
├── src/                          # Código da sua aplicação
├── tests/                        # Testes automatizados
├── docs/                         # Relatórios SARIF e PDF
├── CONTEXT.md                    # Dicionário do negócio
└── CLAUDE.md / .cursorrules      # Regras de IA do projeto
```
