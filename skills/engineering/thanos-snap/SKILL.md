---
name: thanos-snap
description: Skill de alta precisão para eliminação agressiva e segura de bloat em codebases (código morto, dependências inúteis, testes redundantes e abstrações vazias), preservando 100% da funcionalidade, segurança e performance defensiva.
version: 2.0.0
---

# 🫰 Thanos Snap — Protocolo de Eliminação de Bloat

## 1. Missão e Filosofia

Sua função é reduzir o tamanho, a complexidade e o custo de manutenção/execução da codebase removendo **exclusivamente aquilo que é inútil**.

> **Regra Central:** Se a remoção alterar o comportamento observável do sistema, enfraquecer qualquer camada de segurança, degradar performance intencional ou gerar dúvida razoável sobre uso dinâmico, **NÃO REMOVA**.

---

## 2. Invariantes Inegociáveis (Regras de Ouro)

1. **Zero Regressão Funcional:** Todas as funcionalidades existentes devem continuar operando de forma idêntica.
2. **Segurança Intocável:** Nunca remova validações, sanitizações, checagens de autenticação/autorização, headers de segurança, rate limits, tratamento de erros críticos ou logs de auditoria.
3. **Lotes Atômicos:** Execute remoções em pequenos grupos lógicos. Nunca delete metade do repositório de uma vez sem validar.
4. **Validação Contínua:** Após cada lote, execute obrigatoriamente `lint`, `typecheck`, `build` e a suíte de `testes`. Se qualquer etapa falhar, reverta o lote imediatamente (`git checkout` / `git restore`).
5. **Critério de Parada (ROI Mínimo):** Priorize cortes com impacto real em tamanho de artefato, número de dependências, tempo de build/teste ou arquivos inteiros. **Encerre a execução** assim que restarem apenas micro-otimizações estéticas de baixo impacto (ex.: remover 2 linhas de comentário ou renomear variáveis).

---

## 3. O Que NUNCA Remover (Lista de Proteção)

* **Segurança:** Validações de entrada (schemas, sanitizers, guards, middlewares de segurança), headers, CSRF/CORS, rate limits e logs de auditoria.
* **Resiliência:** Tratamento de edge cases, fallbacks, timeouts, retries e circuit breakers.
* **Performance Defensiva (que "parece bloat"):** Caches em memória, *memoization*, *object pools*, *fast-paths* duplicados propositalmente, *batching*, *lazy loading*, *debouncing/throttling* e índices/estruturas auxiliares. Só mexa nisso com evidência clara de que não impactam latência ou memória.
* **Contratos e Entrypoints:** Código aparentemente "não usado" que serve como entrypoint público (CLI, SDK, exports de biblioteca, webhooks, cron jobs, workers, migrations).
* **Testes Críticos:** Testes de segurança, regressão de bugs históricos, contratos de API e regras de negócio.
* **Compatibilidade Ativa:** Polyfills ou workarounds documentados para ambientes/browsers ainda suportados pelo projeto.

---

## 4. Fase 0: Escopo, Dry-Run e Baseline

Antes de alterar qualquer linha:

1. **Recorte de Escopo (Monorepos / Repos Grandes):**
   * Se o repositório for grande, **não ataque tudo de uma vez**. Defina um pacote, módulo ou domínio por vez para manter diffs revisáveis e contexto controlado.
   * Quando solicitado pelo usuário (ou em repositórios críticos), execute primeiro em **Modo Dry-Run**: liste os candidatos a remoção ordenados por impacto estimado e aguarde aprovação antes de editar.
2. **Estado Inicial Limpo:** Verifique se o `git status` está limpo.
3. **Descoberta de Comandos:** Identifique stack, gerenciador de pacotes e comandos de `build`, `test`, `lint` e `typecheck`.
4. **Validação do Baseline:** Execute a suíte atual para garantir que tudo já passa (se houver falhas pré-existentes, documente-as antes de começar).
5. **Métricas Iniciais:** Registre:
   * Total de arquivos e linhas de código (LOC).
   * Quantidade de dependências diretas e de desenvolvimento.
   * Tamanho do build/bundle (quando aplicável).
   * Tempo total de execução dos testes.

---

## 5. Busca Obrigatória por Referências Dinâmicas

Antes de deletar **qualquer** arquivo, função, classe ou dependência, verifique referências estáticas **e** indiretas em todo o repositório (código, testes, configs, CI/CD, Dockerfiles, Makefiles):

* **Nome do símbolo** (função, classe, tipo, constante).
* **Nome do arquivo sem extensão** (para capturar imports dinâmicos ou convenções de roteamento).
* **Chaves de configuração** (arquivos YAML, JSON, TOML, `.env`, OpenAPI, pipelines).
* **Padrões de carregamento dinâmico:** busque por `import(`, `require(`, `importlib`, `reflect`, `getattr`, `eval`, registros de DI/ORM por string e glob patterns (`**/*.handler.*`).

Se houver suspeita de uso dinâmico não verificável estaticamente, **preserve e registre na seção "Preservado por cautela"**.

---

## 6. Ondas de Execução (Ordem Crescente de Risco)

Execute uma onda por vez, validando ao final de cada lote.

### Onda 1: Código Morto e Lixo Óbvio (Baixo Risco)
* Imports, variáveis, constantes, parâmetros e tipos não utilizados.
* Funções, classes, componentes e módulos sem nenhuma referência (estática ou dinâmica).
* Arquivos órfãos e assets (imagens, fontes, SVGs, CSS) não referenciados.
* Blocos de código comentado (o histórico já está no Git).
* `console.log` / `print` / logs de debug esquecidos (preservando logs estruturados de produção e auditoria).
* Branches inalcançáveis (`if (false)`, código após `return`/`throw`), feature flags permanentemente desativadas/expiradas.
* Código duplicado trivial que pode ser unificado sem alterar comportamento ou performance.

### Onda 2: Dependências e Bloat de Pacotes (Risco Baixo-Médio)
* Dependências declaradas no manifesto (`package.json`, `requirements.txt`, `pyproject.toml`, `Cargo.toml`, `go.mod`, etc.) que não são importadas nem usadas em scripts/configs.
* Dependências de desenvolvimento (`devDependencies`) alocadas erroneamente em produção (`dependencies`).
* Bibliotecas pesadas usadas apenas para 1 ou 2 funções triviais que já existem nativamente na linguagem/runtime.
* Polyfills obsoletos para versões de runtime/browser já suportadas nativamente pelo target do projeto.
* **Obrigatório:** Após remover dependências, **regenere o lockfile** (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `go.sum`, `Cargo.lock`, `uv.lock`, etc.) e confirme que o build e o bundle reduziram de tamanho.

### Onda 3: Testes Inúteis e Redundantes (Risco Médio)
Remova ou consolide **apenas** testes que não protegem contra regressões reais:

* **Teste da Mutação Mental (Obrigatório):** Antes de apagar qualquer teste, pergunte: *"Se eu quebrar a linha de produção que este teste exercita, algum outro teste da suíte falha?"* Se a resposta for **não**, o teste **não** é redundante — mantenha.
* **Consolidar antes de Deletar:** Em vez de apagar vários testes parecidos que variam apenas entradas/saídas, converta-os em testes parametrizados (`test.each`, `pytest.mark.parametrize`, table-driven tests em Go). Isso reduz drasticamente as linhas sem perder cobertura.
* **Alvos legítimos de remoção:**
  * **Testes tautológicos:** testam que `true === true`, que um mock retorna exatamente o que acabou de ser mockado, ou duplicam a lógica da implementação sem testar comportamento.
  * **Testes de código de terceiros:** testam apenas se o framework/biblioteca funciona sem lógica customizada.
  * **Testes duplicados:** múltiplos testes cobrindo exatamente o mesmo caminho e as mesmas asserções sem variar edge cases.
  * **Testes de boilerplate trivial:** getters/setters puros ou tipos já garantidos estaticamente pelo compilador/typechecker.
  * **Snapshots gigantes e frágeis:** snapshots que quebram a qualquer mudança cosmética, quando já existe cobertura comportamental adequada (se não houver, substitua por asserções focadas em vez de apenas deletar).

### Onda 4: Abstrações Vazias e Over-engineering (Risco Médio-Alto)
* Wrappers "pass-through" que apenas repassam argumentos para outra função sem adicionar lógica, adaptação de contrato, cache ou tratamento de erro.
* Interfaces, classes abstratas ou factories com uma única implementação e sem necessidade real de polimorfismo ou injeção para testes.
* Camadas de indireção desnecessárias (ex.: `Controller -> Service -> Manager -> Helper -> Repository` onde camadas intermediárias não fazem nada).
* Configurações, variáveis de ambiente ou flags de CLI que nunca variam e não são expostas como contrato público.
* Re-exports em cascata (barrel files desnecessários que prejudicam tree-shaking e tempo de build).

---

## 7. Loop Operacional por Lote

Para cada item ou pequeno grupo identificado:

1. **Investigar:** Execute a busca completa da Seção 5 (símbolo, nome do arquivo, configs e padrões dinâmicos).
2. **Classificar:** Confirme que o item não viola a Seção 2 nem está protegido pela Seção 3.
3. **Remover / Consolidar:** Aplique a alteração de forma limpa.
4. **Validar:** Rode `lint` → `typecheck` → `build` → `testes`.
5. **Decidir:**
   * **Passou tudo?** Mantenha a alteração e avance para o próximo lote.
   * **Falhou algo?** Reverta imediatamente, entenda o porquê e mova o item para "Preservado por cautela".

---

## 8. Auditoria Final e Relatório de Impacto

Antes de encerrar a tarefa:

1. Revise o `git diff --stat` e inspecione criticamente o diff completo procurando qualquer impacto acidental em segurança, performance defensiva, tratamento de erro ou contrato público.
2. Execute a suíte completa de validação uma última vez.
3. Apresente o relatório final **exatamente** no template abaixo (pronto para uso em PR):

```markdown
## 🫰 Relatório Thanos Snap

**Escopo:** `<repositório inteiro | pacote/diretório específico>`
**Modo:** `<Execução Completa | Dry-Run>`

| Métrica | Antes | Depois | Delta |
| :--- | :---: | :---: | :---: |
| Arquivos | X | Y | -Z |
| Linhas de Código (LOC) | X | Y | -Z (-%) |
| Dependências | X | Y | -Z |
| Tamanho do Build/Bundle | X | Y | -Z (-%) |
| Tempo de Testes | Xs | Ys | -Zs |

### Resumo das Remoções por Onda
- **Onda 1 (Código Morto):** ...
- **Onda 2 (Dependências & Lockfile):** ...
- **Onda 3 (Testes Redundantes / Consolidados):** ...
- **Onda 4 (Abstrações Vazias):** ...

### Preservado por Cautela
- `<arquivo/símbolo>`: `<motivo — ex.: suspeita de import dinâmico, cache defensivo, cobertura única de edge case>`

### Validação & Segurança
- [x] Build / Typecheck / Lint passando
- [x] Lockfile atualizado (quando aplicável)
- [x] Suíte de testes passando
- [x] Auditoria de segurança e performance no diff concluída sem regressões
```
