# 📖 Engenharia de Contexto & Regras para IAs

O prompt `project_context.md` atua como **Engenheiro de Contexto & Onboarding de IA** para ensinar o jargão da sua empresa à LLM e gerar os arquivos de configuração específicos de cada ferramenta.

---

## 📂 Arquivos Gerados Automaticamente

### 1. `CONTEXT.md` (Dicionário do Negócio)
* Glossário com os termos oficiais da sua empresa (eliminando descrições prolixas e alucinações de nomes).
* Invariantes de negócio que a IA **nunca** pode violar.
* Entidades centrais e relacionamentos.

### 2. `CLAUDE.md` (Claude Code)
* Comandos frequentes de teste, build e lint.
* Regras de formatação e tipagem estrita para o Claude.

### 3. `.cursorrules` / `.cursor/rules/` (Cursor)
* Preferência de bibliotecas e padrões de arquitetura.

### 4. `.github/copilot-instructions.md` (Copilot)
* Instruções de estilo e convenções de commit.

---

## ⚡ Como Executar

```markdown
@[.agent/prompts/driven-development/project_context.md]
Atue como Engenheiro de Contexto e gere o CONTEXT.md com o dicionário de negócio deste repositório e os arquivos de configuração para IAs.
```
