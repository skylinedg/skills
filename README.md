# Skills

Skills de agente que eu uso no dia a dia para fazer engenharia de verdade, não *vibe coding*.

Inspirado em [mattpocock/skills](https://github.com/mattpocock/skills): cada skill é **pequena, fácil de adaptar e combinável**. Funciona com qualquer modelo e qualquer agente que leia `SKILL.md` (Claude Code, Codex, Copilot, Gemini CLI, Cursor e outros). Copie, mexa, faça a sua versão.

## Skills disponíveis

### Engenharia

| Skill | O que faz |
| :--- | :--- |
| [`thanos-snap`](./skills/engineering/thanos-snap/SKILL.md) | Elimina bloat da codebase (código morto, dependências inúteis, testes redundantes e abstrações vazias) em ondas de risco crescente, validando cada lote e preservando 100% da funcionalidade, segurança e performance defensiva. Termina com um relatório de impacto pronto para PR. |

## Instalação

Escolha **um** método por agente; instalar pelos dois duplica as skills.

<details>
<summary><strong>Claude Code</strong> (plugin, atualiza sozinho)</summary>

```bash
claude plugin marketplace add skylinedg/skills
claude plugin install skylinedg-skills@skylinedg
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add skylinedg/skills
codex plugin add skylinedg-skills@skylinedg
```

</details>

<details>
<summary><strong>Gemini CLI</strong> (atualização manual)</summary>

```bash
gemini skills install https://github.com/skylinedg/skills.git --path skills/engineering
```

</details>

<details>
<summary><strong>Qualquer outro agente, ou arquivos editáveis</strong> (atualização manual)</summary>

```bash
npx skills@latest add skylinedg/skills -a <agente>  # cursor, opencode, windsurf, amp...; omita -a para escolher
```

Ou simplesmente copie a pasta da skill para o diretório de skills do seu agente (ex.: `.claude/skills/thanos-snap/`).

</details>

## Como usar

No seu agente, peça algo como:

- `/thanos-snap` no repositório inteiro
- `/thanos-snap em modo dry-run no pacote packages/api` (lista os candidatos e espera sua aprovação antes de editar)

## Estrutura

```
skills/
  engineering/
    thanos-snap/
      SKILL.md
.claude-plugin/
  plugin.json
  marketplace.json
```

Para adicionar uma skill nova: crie `skills/<categoria>/<nome>/SKILL.md` com o frontmatter `name` e `description`, e registre o caminho em `.claude-plugin/plugin.json`.

## Licença

[MIT](./LICENSE)
