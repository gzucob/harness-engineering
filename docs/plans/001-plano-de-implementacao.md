# Plano de implementação

> Fases 0–2 fechadas. Fase 3 tem schema e skill escritos mas ainda não passou
> pelo critério de saída (rodar 3× num repo real). Fase 4 (ADOPT) e a maior
> parte da Fase 5 (acervo de receitas) não começaram. A Fase 6 já tem uma
> resposta parcial — `harness-cookme` — construída fora de ordem quando os
> pontos de entrada foram redesenhados e fundidos numa porta única; ver nota
> na própria fase.
> Decisões de arquitetura fechadas depois deste plano não são repetidas
> aqui — só apontadas na fase correspondente.

---

## Decisões fechadas

| # | Decisão |
|---|---|
| 1 | Preset só em projeto novo; usuário escolhe default ou customiza |
| 2 | **Receita, não ferramenta pronta.** O plugin ensina a construir com o que o projeto já tem |
| 3 | **O plugin nunca instala nada.** Verifica primeiro; se nada servir, pergunta |
| 4 | **Inventariar antes de gerar.** Existe? Leia e estenda — nunca substitua |
| 5 | Detecção de harness é grátis: o agente que roda já sabe o que é |
| 6 | **SoT = quem chegar primeiro.** Os outros são ponteiros de 4 linhas. Sem hook sincronizador |
| 7 | Estrutura de um agente só é criada **quando aquele agente aparece** |
| 8 | Hook = **um script** + **N registros finos**. Levar para outro agente é adicionar registro, nunca reescrever |
| 9 | Hook em dois níveis: **garantia no git**, feedback rápido no harness |
| 10 | `harness-engineering/` = do plugin (some na desinstalação). `docs/` e `scripts/` = do projeto (ficam) |

---

## A forma final no projeto do usuário

```
<projeto>/
├── AGENTS.md ou CLAUDE.md       ← SoT (quem chegou primeiro), ≤120 linhas, só índice
├── CLAUDE.md ou AGENTS.md       ← ponteiro de 4 linhas (só quando o 2º agente chega)
├── .claude/ .codex/ .cursor/    ← só o do agente que existe. Envelopes finos
├── docs/                         ← DO PROJETO (sobrevive à desinstalação)
│   ├── rules/RULES_*.md          ← com applies_to no frontmatter
│   ├── adr/NNNN-titulo.md
│   └── plans/ + plans/done/
├── scripts/
│   ├── hooks/                    ← a lógica (um script, runtime do projeto)
│   └── git-hooks/                ← core.hooksPath aponta aqui
└── harness-engineering/                      ← DO PLUGIN (apagar = desinstalar)
    ├── harness.yaml
    ├── proposals/
    └── doctor-report.md
```

> **Nota:** hoje nada da árvore acima é escrito automaticamente pelo
> plugin. O diagrama é a forma final **depois que o usuário adota** o que está
> em `harness-engineering/proposed-docs/` e `harness-engineering/proposals/`.
> Antes da Fase 4 (ADOPT, ainda não construída), o plugin só escreve dentro de
> `harness-engineering/`.

> **Mudança em relação à `references/01`:** as regras saem de `.claude/RULES/` e vão
> para `docs/rules/`. Consequência direta da decisão 6 — um projeto que nasceu no
> Codex não pode ter as regras dentro de uma pasta da Anthropic. Anotar para
> quando a `SKILL.md` for revisada dentro do plugin.

---

## Uma decisão que este plano deixou em aberto — já resolvida

*"O `doctor` é um programa ou são dados?"* — resolvida: o registro de check é
dado (`plugin/checks/*.yaml`), não código; o agente executa, não decide.

---

## Fase 0 — Limpar e comer a própria comida ✅ fechada

**Objetivo:** o repo do plugin vira o primeiro caso de teste.

- [x] Aposentar `harness-engineering-structure/` — 13 arquivos vazios são o modelo
  "bolo pronto" que a virada descartou. O git guarda o corpo.
- [x] Aplicar **à mão** a estrutura acima neste próprio repositório: `CLAUDE.md`
  (≤120 linhas), `docs/rules/`.
- [x] `SKILL.md` + `references/` passam a ser parte do plugin (`plugin/skills/`,
  `plugin/references/`).

**Critério de saída:** `wc -l CLAUDE.md` ≤ 120 — confirmado, 120 linhas exatas —
e um `ls` mostra a estrutura sem nenhuma pasta vazia.

**Não faça aqui:** nada de código.

---

## Fase 1 — Bala traçante: um check, ponta a ponta ✅ fechada

**Objetivo:** provar a cadeia **check → proposta → receita** com o mínimo de
código, e validar os formatos **pelo uso** em vez de no papel.

Escolha **um** check só. Sugiro `sot-tamanho` (o SoT existe e cabe em 120
linhas): detecção trivial, e é o eixo que sustenta os outros.

- [x] Formato mínimo de: check (`schemas/check.md`), proposta (`schemas/proposal.md`),
  receita (`schemas/recipe.md`), `harness.yaml` (`schemas/harness-yaml.md`)
- [x] `doctor` rodando os checks e imprimindo um score (`harness-doctor/SKILL.md`)
- [x] ADVISE gerando propostas a partir da mesma falha (`harness-advise/SKILL.md`)
- [x] A receita `lean-index` (era `indice-enxuto` no rascunho) que `sot-exists` e
  `sot-size` referenciam

**Critério de saída:** num repo de teste com um índice de 300 linhas, o
`doctor` acusa, o ADVISE escreve `harness-engineering/proposals/0001-*.md` com evidência, e
`git status` mostra **só** arquivo novo dentro de `harness-engineering/`.

**Não faça aqui:** mais checks, ADOPT, presets. A fase é sobre os formatos.

---

## Fase 2 — Encher o registro de checks ✅ fechada

**Objetivo:** o `doctor` passa a medir de verdade.

- [x] Checks por eixo: 8 arquivos em `plugin/checks/` (`structure`, `legibility`,
  `truth`, `invariants`, `feedback`, `plans`, `entropy`, `workflow`) — um por
  eixo de `references/01`–`08`, 22 checks no total, priorizando os que um
  comando resolve
- [x] Divergência de SoT (ponteiro virou cópia?) — `no-duplicated-config` em
  `structure.yaml`, o substituto do hook sincronizador descartado
- [x] Formato do `doctor-report.md` gerado — `harness-doctor/SKILL.md` Passo 4:
  score por eixo, tabela de pacotes (só quando `n > 1`), seções Failing/Unknown
- [x] Foi além do previsto nesta fase: topologia de **pacotes `n`, não 1** e
  checks com `scope: package`, porque um registro de checks sem isso não
  soube lidar com monorepo poliglota — necessário para o `doctor` medir de
  verdade em vez de assumir mono-stack (a pendência de monorepo no fim deste
  documento ainda é sobre o `harness.yaml`, não sobre os checks)

**Critério de saída:** rodar em 3 repositórios diferentes e o score bater com o
que você diria olhando à mão. Onde não bater, o check está errado — não o repo.

---

## Fase 3 — ADVISE completo 🟡 escrita, critério de saída não exercitado

**Objetivo:** rodar duas vezes é seguro.

- [x] Estados da proposta: `proposed` / `accepted` / `rejected` / `applied` /
  `obsolete` — `schemas/proposal.md`
- [x] `rejected_reason` → nunca propor de novo — `harness-advise/SKILL.md`
  Passo 2, tabela de reconciliação contra `harness-engineering/proposals/*.md`
  já existentes
- [x] `generated_at_commit` + rechecagem: evidência que sumiu vira `obsolete`
  sozinha — mesmo Passo 2
- [x] Limite de escrita provado por `git status` ao final — Passo 6

O schema e a skill já implementam tudo isso na especificação. **O que falta é
rodar o critério de saída de verdade** — 3 execuções seguidas contra um
repositório real, confirmando que nada duplica, nada volta depois de
rejeitado, e que corrigir o problema à mão marca `obsolete` sozinho. Ainda não
foi feito; é o mesmo tipo de validação por fixture que a Fase 5 reserva para
as receitas, só que para o par `doctor`+`advise`.

**Critério de saída:** rodar 3× seguidas não duplica proposta; recusar uma e
rodar de novo não a traz de volta; corrigir o problema à mão e rodar de novo a
marca `obsolete`.

> Esta fase é o produto. Sem ela o plugin é ferramenta de uma vez só.

---

## Fase 4 — Executar receita + ADOPT ⬜ não iniciada

**Objetivo:** a segunda primitiva.

- `executar receita`: inventaria → escolhe runtime (nunca instala) → constrói →
  verifica o critério de pronto → reporta
- ADOPT: uma proposta = um commit; só toca no que a proposta declarou
- Geração de envelope quando um agente novo aparece (é uma receita como outra)

`harness-advise/SKILL.md` diz isso com todas as letras: "Applying an accepted
proposal is `adopt`, and it does not exist yet." O adiamento é deliberado, não
rejeitado — ADOPT é o próximo passo natural depois que a Fase 3 estiver
validada, não algo que perdeu prioridade.

**Critério de saída:** aceitar uma proposta gera exatamente os arquivos que ela
declarou, o critério de pronto passa, e o commit é revertível sozinho.

---

## Fase 5 — O acervo de receitas ⬜ começou, 1/18 receitas

**Status real:** `plugin/recipes/README.md` já é a tabela de rastreamento que
esta fase previa — 18 receitas mapeadas a partir dos checks das fases 1-2, uma
escrita (`lean-index`, respondendo `sot-exists`/`sot-size`), **sem fixture
ainda**. As outras 17 estão `pending`. O próprio README já registra o risco
mais abaixo nesta seção ("escrever receitas antes das fixtures").

**Objetivo:** o conteúdo real do plugin. Nesta ordem:

1. Quality gate único
2. Pre-commit (nível git + registro por harness)
3. Fitness function — tabela por stack, Java primeiro
4. `RULES_*.md` com `applies_to`
5. Convenção de commit — **detectar antes de impor**
6. ADR + gatilho de decisão importante

**Critério de saída — e reserve tempo para isto:** 2 ou 3 **repos de fixture**
(um Java, um Node, um legado bagunçado) onde cada receita roda e o critério de
pronto é conferido. Receita não se testa como código se testa; sem fixture você
escreve seis e não sabe se alguma presta.

---

## Fase 6 — BOOTSTRAP + `grill-me` 🟡 implementada de outro jeito, ainda não fechada

**Objetivo original:** projeto novo.

**Resposta implementada — `harness-cookme`.** Não nasceu desta fase: chegou
como consequência de duas decisões de arquitetura — tudo vira proposta, os
pontos de entrada se fundem — rodando antes das fases 4 e 5 na ordem deste
documento.
Depois de revisar ao vivo o que fazer com a lacuna que isso deixou, o
`cookme` ganhou duas peças que fecham parte dela:

- **Escrita real, sob autorização explícita.** Diferente de toda outra skill
  do plugin, o `cookme` pode escrever `docs/` e o arquivo de topo direto no
  projeto — nunca por padrão, só quando o usuário confirma explicitamente
  (pergunta feita de novo a cada execução) e só quando a checagem de
  pré-código da própria skill (Seção 1) deu um resultado limpo. Sem essa
  autorização, o comportamento continua o de sempre: proposta em
  `harness-engineering/`. O `harness-herald` reconfere por conta própria
  antes de escrever de verdade — nunca confia cegamente no que o `cookme`
  já checou.
- **Um plano de implementação, não execução.** As regras confirmadas que
  caem em `golden-principles.md` — mecânicas, verificáveis por definição —
  viram itens em `harness-engineering/action-plan.md`, cada uma apontando a
  receita de `plugin/recipes/` que a construiria (`quality-gate` para
  CI/CD e testes automatizados, `boundary-test` para comunicação só por
  evento, `coverage-ratchet` para cobertura mínima) e um critério de
  pronto. Isso não faz o quality gate rodar; deixa o caminho escrito,
  honesto quando nem existe receita ainda (ex.: "getters/setters
  proibidos" e "migrações obrigatórias" hoje não têm nenhuma).

**Por que isto fica só no plano.** O `cookme` reabre parte de um comportamento
anterior (parou de escrever direto no projeto) — mas o desenho (a pergunta de
autorização, o papel do `action-plan.md`) ainda estava sendo ajustado na
própria conversa em que foi construído. Fica registrado aqui, no plano, até
parar de mudar.

**O que ainda falta para fechar de verdade:** o `action-plan.md` do `cookme`
aponta para receitas (`quality-gate`, `boundary-test`, `coverage-ratchet`),
mas todas ainda estão `pending` em `recipes/README.md` — e para "getters/
setters proibidos" e "migrações obrigatórias" não existe nem receita
`pending`, não tem pra onde apontar. Além disso não existe motor para
executar nenhuma delas (Fase 4). "Quality gate rodando" continua não
acontecendo de fato; o que mudou é que agora existe um caminho honesto até
lá, em vez de silêncio.

**Critério de saída original:** pasta vazia → projeto com estrutura, quality
gate rodando e primeiro ADR escrito, em menos de 10 perguntas. **Critério de
saída atual:** pasta vazia → 2 perguntas de conteúdo + 1 de autorização →
docs (reais ou propostos, conforme a resposta) + top-level + `action-plan.md`
com receita e critério de pronto para cada item de ferramental — "rodando de
verdade" continua bloqueado pela Fase 4.

---

## Fase 7 — Sustentação

Migração entre versões (usa o carimbo de versão do `harness.yaml`) ·
desinstalação (`rm -rf harness-engineering/` e mais nada) · anti-entropia alimentada pelo
`doctor` · permissões · orçamento de contexto em tokens.

---

## Os três riscos que eu vigiaria

1. **Escrever receitas antes das fixtures.** É o erro mais provável da fase 5, e
   você só descobre no fim.
2. **`doctor` e ADVISE virarem listas separadas.** Se acontecer, o plugin dá nota
   por um critério e conselho por outro. É por isso que a fase 1 constrói os dois
   a partir do mesmo check.
3. **Receita vaga.** Sem "critério de pronto verificável" obrigatório em toda
   receita, a geração produz lixo e ninguém percebe.

---

## Pendências que não bloqueiam

- **Formato do manifesto de plugin do Claude Code** — confirmar na documentação
  antes de fixar a embalagem. Não bloqueia nada até a fase 6. **Confirmado em
  2026-07-21** (sessão de separação produto/oficina): `.claude-plugin/plugin.json`
  na raiz do próprio pacote do plugin (que pode ser uma subpasta de um repo maior,
  ex. `plugin/`), com `skills/`, `commands/`, `agents/`, `hooks/` como irmãos dele
  — nunca dentro de `.claude/`. Nada dentro do pacote pode referenciar arquivo de
  fora dele. Ainda não criado — é literalmente a Fase 6; o que existe hoje
  (`plugin/skills/*`) já segue essa forma para não exigir reestruturação depois.
- **Espelhamento completo de agents entre harnesses** — fora do escopo por ora.
- **Monorepo poliglota** — parcialmente resolvido na Fase 2: `harness.yaml`
  já declara `packages: n` (`schemas/harness-yaml.md`) e o `doctor` já mede e
  pontua por pacote via `scope: package`. O que falta é o resto da cadeia
  ficar ciente de pacote: `schemas/recipe.md` não menciona `package` em
  nenhum lugar, então a Fase 5 (receitas) e a Fase 4 (ADOPT) ainda não sabem
  em qual pacote construir quando há mais de um.
