# Plano de implementação

> Fases 0–2 fechadas. Fase 3 tem schema e skill escritos mas ainda não passou
> pelo critério de saída (rodar 3× num repo real). Fase 4 (ADOPT) tem a skill
> escrita e validada uma vez contra um fixture externo real (`docauto`) —
> falta pelo menos mais um fixture de stack diferente pra fechar de verdade.
> Fase 5 (acervo de receitas) mudou de forma nesta rodada: em vez de uma lista
> fixa de 19 receitas a escrever, todo check sem receita dedicada cai num
> fallback genérico (`bespoke-fix`), e uma receita nomeada só nasce depois de
> 2+ fixtures reais provarem a mesma técnica — decisão 11. Hoje: 5 receitas
> dedicadas escritas (predatam essa regra, mantidas), 2 validadas de verdade
> contra `docauto`. A Fase 6 já tem uma resposta parcial —
> `harness-cookme` — construída fora de ordem quando os pontos de entrada foram
> redesenhados e fundidos numa porta única; ver nota na própria fase.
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
| 11 | **Receita nomeada nasce por evidência, não por lista a priori.** Todo check sem receita dedicada cai no fallback genérico `bespoke-fix`; promoção só depois de 2+ fixtures reais confirmarem a mesma técnica |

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

## Fase 4 — Executar receita + ADOPT 🟡 desenhada e validada uma vez, ainda não fechada

**Objetivo:** a segunda primitiva.

- `executar receita`: inventaria → escolhe runtime (nunca instala) → constrói →
  verifica o critério de pronto → reporta
- ADOPT: uma proposta = um commit; só toca no que a proposta declarou
- Geração de envelope quando um agente novo aparece (é uma receita como outra)

`harness-advise/SKILL.md` dizia isso com todas as letras: "Applying an accepted
proposal is `adopt`, and it does not exist yet." O adiamento era deliberado, não
rejeitado — ADOPT era o próximo passo natural depois que a Fase 3 estivesse
validada, não algo que perdeu prioridade.

**Status real:** `plugin/skills/harness-adopt/SKILL.md` escrito. Lê uma
proposta `accepted`, carrega a receita que ela referencia (para e reporta se
não existir), segue Inventory/Runtime/Build da receita só tocando o que
`touches` declarou, roda o `## Done criterion` de verdade antes de marcar
`applied`, um commit por proposta, revertível sozinho. "Geração de envelope"
não ganhou receita própria nesta rodada — o desenho do ADOPT já é agnóstico
ao nome da receita, então cobre isso estruturalmente no dia em que essa
receita existir.

**Validação real feita nesta rodada:** contra `docauto` (repo externo, real,
monorepo poliglota), numa branch descartável (`test/harness-adopt-validation`,
nunca mesclada) — procedimento em `docs/rules/RULES_FIXTURE_TESTING.md` (regra
nova, nascida desta rodada). Duas propostas reais aceitas e adotadas de
verdade (`git-hooks-versioned` → `git-hook-tier`; `commit-convention-documented`
→ `commit-convention`), cada uma seu próprio commit, critério de pronto
conferido rodando o comando de verdade, `git show --stat` confirmando que
nada além do `touches` declarado mudou. Resultado reportado ao dono do
`docauto` antes de qualquer decisão sobre a branch — ele decide o que fazer
com ela.

**O que ainda falta para fechar de verdade:** uma fixture só prova o desenho
uma vez, contra um tipo de projeto. `boundary-test-exists` e
`coverage-gate-reachable` são `scope: package` e nunca foram exercitados por
`adopt` (as receitas que respondem a eles — `boundary-test`,
`coverage-ratchet` — continuam `pending`); "geração de envelope" nunca teve
uma receita própria pra testar o caminho `scope: package` do jeito que o
Objetivo original desta fase previa. Fechar de verdade pede rodar contra pelo
menos mais um fixture de stack bem diferente (Java, ou um legado bagunçado,
per Fase 5).

**Critério de saída:** aceitar uma proposta gera exatamente os arquivos que ela
declarou, o critério de pronto passa, e o commit é revertível sozinho.

---

## Fase 5 — O acervo de receitas 🟡 fallback genérico + 5 receitas dedicadas, promoção por evidência

**Pivô desta rodada:** ao planejar o próximo passo desta fase — que seria
escrever `boundary-test`, item 3 do Objetivo abaixo — ficou claro que uma
lista fixa de receitas nomeadas nunca cobre todo projeto real (decisão 11).
A partir de agora, todo check sem receita dedicada resolve pelo fallback
genérico `bespoke-fix` (`plugin/recipes/bespoke-fix.md`, mecanismo descrito
em `schemas/recipe.md`, "The generic fallback"), que pesquisa a técnica certa
pra aquele projeto específico em vez de seguir um padrão provado noutro
lugar. Uma receita nomeada só nasce depois que esse caminho resolveu o mesmo
check, com a mesma técnica concreta, em **2+ fixtures reais e diferentes** —
`harness-contribution` (categoria `recipe-ready-to-promote`) é o canal que
reporta essa segunda ocorrência. Isso muda a leitura da lista de 19 nomes:
deixam de ser "a escrever nesta ordem" e passam a ser nomes aspiracionais —
ver `plugin/recipes/README.md`.

**Status real (de antes deste pivô, mantido):** `plugin/recipes/README.md`
rastreava 19 receitas (a lista original de 18 mais `commit-convention`, ver a
lacuna fechada numa rodada anterior) — 5 escritas: `lean-index` (**sem
fixture ainda**), `quality-gate`, `git-hook-tier`, `precommit-guard` e
`commit-convention`. `git-hook-tier` e `commit-convention` foram validadas de
verdade contra `docauto` (monorepo poliglota real e externo) — critério de
pronto conferido de verdade, um commit cada, boundary provado por `git show
--stat`; `quality-gate` e `precommit-guard` ficam **Hypothesis** porque os
dois checks que respondem já passavam nesse mesmo fixture — não havia nada lá
pra adotar, então nada foi provado ainda para essas duas. Essas 5 continuam
como estão — predatam a regra de promoção da decisão 11 e não foram
desfeitas por causa dela.

**Lacuna fechada numa rodada anterior:** o item 5 do Objetivo abaixo
("convenção de commit") não tinha check nem receita em lugar nenhum do
registro de 22 checks que a Fase 2 fechou — uma inconsistência real entre a
narrativa desta fase e o que a Fase 2 de fato construiu. Corrigido:
`commit-convention-documented` (check novo, axis `workflow`,
`plugin/checks/workflow.yaml`) + a receita `commit-convention`, informados
pelo `git log` real do `docauto` (Conventional Commits já em uso na prática,
não documentado em lugar nenhum ali).

**Objetivo:** o conteúdo real do plugin continua a mesma prioridade
conceitual, mas os 6 itens não são mais uma ordem de escrita — cada um só
vira receita nomeada depois de promovido:

1. Quality gate único — já tem receita dedicada (`quality-gate`)
2. Pre-commit (nível git + registro por harness) — já tem receita dedicada
   (`precommit-guard`)
3. Fitness function — tabela por stack, Java primeiro — **era o próximo item
   a escrever antes deste pivô; hoje resolve por `bespoke-fix` até promoção**
4. `RULES_*.md` com `applies_to` — resolve por `bespoke-fix` até promoção
5. Convenção de commit — já tem receita dedicada (`commit-convention`)
6. ADR + gatilho de decisão importante — resolve por `bespoke-fix` até
   promoção

**Critério de saída — ainda pendente, agora lido através da promoção:** o
critério original ("2 ou 3 repos de fixture — um Java, um Node, um legado
bagunçado — onde cada receita roda e o critério de pronto é conferido")
continua de pé, mas a unidade de prova mudou: não é mais "rodar a receita X"
e sim "rodar `bespoke-fix` contra o mesmo check, em 2+ desses fixtures, e
ver se a mesma técnica concreta se repete o bastante pra virar receita
nomeada". `docauto` já conta como o primeiro fixture real (monorepo
Python+Node); falta pelo menos mais um stack bem diferente — e, além disso,
falta rodar `bespoke-fix` de verdade contra pelo menos um check que ainda
não tem receita dedicada nenhuma.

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
- **Um plano de implementação — e, desde esta rodada, também execução sob
  autorização.** As regras confirmadas que caem em `golden-principles.md`
  — mecânicas, verificáveis por definição — viram itens em
  `harness-engineering/action-plan.md`, cada uma apontando a receita de
  `plugin/recipes/` que a construiria (`quality-gate` para CI/CD e testes
  automatizados, `boundary-test` para comunicação só por evento,
  `coverage-ratchet` para cobertura mínima) e um critério de pronto.

**Correções vindas de rodar contra projetos reais.** Rodar o `cookme` de
verdade (`harness-contribution`, issues #2 e #5, ambas fechadas) expôs quatro
lacunas, todas corrigidas:

- A Seção 2 permitia pergunta fechada — um caso real virou múltipla escolha
  genérica ("Ferramenta de automação"), que se propagou sem correção até a
  Seção 3. As duas perguntas-semente agora são **obrigatoriamente abertas**.
- Projeto sem repositório git ainda — o caso mais comum para esta fase — não
  tinha previsão nem na Seção 1 do `cookme` nem no `git status --short` final
  da Fase 4 do `harness-engineering`. Os dois agora sabem lidar com isso.
- `QUALITY.md` era escrito literalmente vazio em vez de nomear a lacuna — hoje
  leva a mesma linha honesta ("not graded yet") que `action-plan.md` já usava
  para receita faltando.
- O `harness-herald`, despachado pela seção que hoje é a Seção 8 (renumerada
  nesta rodada — ver abaixo), identificava o harness errado ao checar a
  presença de `~/.claude/` na máquina em vez do próprio autoconhecimento —
  descoberto justamente rodando o caminho de escrita real do `cookme` sob um
  harness que não era Claude Code.

**Levantamento de requisitos mais completo — extensão pedida depois do desenho
original.** A Seção 2 ganhou uma segunda etapa: depois da pergunta aberta "o
que é o projeto", o agente itera sobre a resposta com perguntas de
acompanhamento adaptativas — público-alvo, integrações externas, restrições
fortes — só fechando o que a resposta inicial deixou em aberto. Sem número
fixo de rodadas: para assim que der para nomear os domínios candidatos e
aplicar os gates de `default-architecture-template.md` sem chutar. Mantém o
espírito "mais leve que o caminho de projeto existente" — um número pequeno e
limitado de perguntas, nunca um questionário de requisitos aberto.

**Por que isto fica só no plano.** O `cookme` reabre parte de um comportamento
anterior (parou de escrever direto no projeto) — e mesmo depois da rodada de
correções acima, o desenho da interview (que lacunas perguntar, quando parar)
ainda pode mudar com mais uso real. Fica registrado aqui, no plano, até parar
de mudar.

**Ligação com `harness-adopt`, feita nesta rodada.** A lacuna deliberada —
`cookme` nunca invocava `harness-adopt`, só apontava o caminho — foi
fechada, com a mesma disciplina de autorização explícita que já regia a
escrita real de docs (Seção 4): `cookme` agora escreve, pra cada item de
`golden-principles.md`, além da linha em `action-plan.md`, uma proposta real
em `harness-engineering/proposals/` (`schemas/proposal.md`, campo `origin:
cookme` novo — `evidence` cita a decisão da entrevista em vez de
`file:line`, e `generated_at_commit` aceita `none` quando ainda não existe
git). Uma nova Seção 7 pergunta, uma vez por execução e só quando a Seção 1
deu leitura limpa, se algum item deve ser construído agora de verdade — só
os itens nomeados viram `status: accepted` e disparam `harness-adopt` de
verdade, seguindo os Passos 1–6 dele sem atalho. Zero mudança em
`harness-adopt` — o desenho inteiro depende de reaproveitar o mecanismo que
`advise` já usa, mesmo princípio que guiou o `bespoke-fix` na rodada
anterior.

Junto disso, os dois princípios que não tinham **nenhum check** —
"getters/setters proibidos" e "migrações obrigatórias" — ganharam checks
(`getters-setters-forbidden-documented`, `mandatory-migrations-documented`,
`plugin/checks/invariants.yaml`). Diferente de `commit-convention-documented`
(nasceu de um gap achado rodando contra o fixture real `docauto`), estes
dois nasceram de completar o mapeamento do `default-architecture-template.md`
por leitura, não de uma fixture real — vale essa ressalva.

**O que ainda falta para fechar de verdade:** nada disso rodou de ponta a
ponta contra um projeto pré-código real ainda — é desenho e mecanismo,
igual o `bespoke-fix` também é até ter fixture. `action-plan.md` aponta para
`quality-gate` (Fase 5, **Hypothesis**, sem fixture), e o resto
(`boundary-test`, `coverage-ratchet`, e agora `getters-setters-forbidden`,
`mandatory-migrations`) resolve por `bespoke-fix` até promoção
(`plugin/recipes/README.md`) — nenhum tem receita dedicada hoje. Uma
proposta do `cookme` que resolve por `bespoke-fix` declara `touches` antes
da pesquisa do `bespoke-fix` acontecer (que só roda na hora do `adopt`) —
se a técnica escolhida precisar tocar algo fora do declarado, `adopt` para
e reporta em vez de escrever — comportamento correto, mas uma fricção
conhecida, não resolvida nesta rodada.

**Critério de saída original:** pasta vazia → projeto com estrutura, quality
gate rodando e primeiro ADR escrito, em menos de 10 perguntas. **Critério de
saída atual:** pasta vazia → 2 perguntas-semente abertas + acompanhamento
adaptativo fechando lacunas (sem número fixo) + 1 pergunta de autorização
pra docs + 1 pergunta de autorização pra construir agora → docs (reais ou
propostos) + top-level + `action-plan.md` com proposta real e critério de
pronto para cada item de ferramental, construído de verdade para os itens
autorizados. O motor (`harness-adopt`) e a ligação existem; o que falta é
rodar isso de ponta a ponta contra pelo menos um projeto pré-código real, e
as receitas que `action-plan.md` aponta terem fixture completo, não só a de
`git-hook-tier`/`commit-convention`.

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
