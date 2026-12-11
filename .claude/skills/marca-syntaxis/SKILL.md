---
name: marca-syntaxis
description: Identidade visual e design tokens do Syntaxis (DESIGN.md v5.0, tokens v4.0.0 — Forest/Grove/Lime, Plus Jakarta Sans / Inter / Plex Mono, raio por papel, sombra só em app e site, patterns Arranjo e Sinal). Use sempre que for gerar prompt de imagem, código de gráfico Plotly, ou qualquer decisão de cor/tipografia/proporção para os visuais de um post.
---

**Nota de 31/08/2026 (atualizada em 11/12/2026 — sincronização com a v5.0 da marca):** este
repositório não mantém cópia própria de tokens. A fonte é `../../../../../brand/DESIGN.md`
(regras e racional) + `../../../../../brand/tokens/syntaxis.tokens.json` (valores exatos,
formato DTCG). **Não recrie identidade visual**: leia os dois arquivos, não repita cores
literais de memória — inclusive as usadas em posts já publicados, que refletem o sistema em
vigor quando foram gerados (não a versão atual) e não devem servir de referência para trabalho
novo.

## Estrutura de `../../../../../brand/tokens/syntaxis.tokens.json` (formato DTCG)

- `color.forest` / `color.grove` / `color.lime` — escalas 100–900. **Forest** é a âncora
  institucional; **Grove** é estrutura em movimento (links, progresso); **Lime** é o único
  acento de ação/conquista — "o sinal no escuro" desta versão do sistema.
- `color.neutral` — chalk (fundo light), ink (fundo dark e texto sobre lime), slate (único
  cinza de texto permitido), mist (hairlines), mint, deepForest (banda escura).
- `color.theme.light` / `color.theme.dark` — mapeamento semântico já resolvido (background,
  foreground, primary, accent etc.) — prefira usar esses aliases a montar a cor na mão.
- `typography.fontFamily` — **tela e social** (gráfico de post incluído): display Plus Jakarta
  Sans; body Inter; data IBM Plex Mono (números, rótulos de eixo, eyebrow). O trio antigo
  (Montserrat / Source Sans 3) vive em `typography.fontFamily.print.*` e só vale no LaTeX
  (`brand/DESIGN.md` §4.2). As duas famílias nunca se misturam na mesma peça.
- `radius` — escala arredondada por papel (`brand/DESIGN.md` §4.3): `pill` em botão, tag e
  cápsula; `xl` (20 px) em card; `sm`/`md` em controle; `none` em divisor e célula de tabela.
  O símbolo nunca ganha raio nem moldura. Cada valor tem `$value` (o que usar) e, quando
  aplicável, `$description` (quando/por quê).
- `elevation` — sombra existe, mas **só em app e site**. Gráfico, peça social, ilustração e
  LaTeX não têm sombra.
- `pattern.arranjo` / `pattern.sinal` — os dois patterns da marca (`brand/DESIGN.md` §6): um
  por bloco, na borda, nunca atrás de texto, desenhados pelos componentes de `brand/sistema`
  (nunca à mão). **Não entram em gráfico.** `pattern.mesh` está depreciado (não use);
  `pattern.reticula.fine` é textura auxiliar de interface de dado, não pattern. `growthLine` é
  **marca de dado**, não pattern — só em conquista real (certificados, badges).
- `illustration.*` — tokens da camada de ilustração/collage de `brand/`. **Nota de
  2026-09-09:** este repo não gera mais capa/ilustração (ver `.claude/agents/prompts-visuais.md`), então
  esta skill não consome mais `illustration.*` — o token continua existindo em `brand/` para o
  projeto que assumir essa peça no futuro.

## Quando usar

- **Código Plotly em `graficos.md`:** o bloco Python deve importar as cores de
  `../../../../../brand/tokens/syntaxis.tokens.json` (ex.: lendo o JSON em runtime, ou copiando
  os valores `$value` exatos com comentário apontando a origem) — nunca hardcode um hex que
  não esteja no arquivo.
- **Qualquer decisão de proporção/grid:** `spacing.*` (em rem; 1rem = 16 px) e `radius.*` de
  `syntaxis.tokens.json` são os valores canônicos para espaçamento e raio de borda, quando
  relevante para composição de imagem.
- **Fonte no Plotly:** `font.family` com `typography.fontFamily.body` (Inter) no texto e
  `typography.fontFamily.data` (IBM Plex Mono) em números e eixos. O `kaleido` usa as fontes
  instaladas no sistema (Jakarta e Plex Mono em `~/.local/share/fonts/syntaxis`, Inter no
  sistema): fonte ausente cai em fallback sem erro — `pdffonts` no PDF exportado confere.

- **Gráfico (DESIGN.md §10):** a paleta é monocromática — nenhum par de tokens serve de paleta
  categórica. A forma é **ênfase**: a série que é o ponto em `color.grove.500`, contexto em
  `color.neutral.slate`, sobre Chalk; duas séries de peso igual viram dois gráficos ou rótulo
  direto. Nenhuma sombra no gráfico (`elevation.*` é só de app e site).

## Regra de ouro

Se o token que você precisa não existe no `tokens.json`, **pare e pergunte** antes de
inventar um hex novo — não é decisão de skill, é decisão de marca.
