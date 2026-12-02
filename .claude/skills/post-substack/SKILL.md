---
name: post-substack
description: Pipeline completo de rascunho pré-estruturado do autor a post publicável no Syntaxis, com verificação técnica, visuais e commit por etapa. Use quando o autor pedir para transformar um rascunho em post, retomar um post em andamento, ou continuar o trabalho de um slug existente em posts/.
disable-model-invocation: true
argument-hint: [caminho-do-draft-em-_arquivo/drafts/ | slug-existente-em-posts/]
allowed-tools: Read Write Edit Glob Grep Bash(python3 *) Bash(git add *) Bash(git commit *) Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git checkout -b *) Bash(git branch *)
---

Orquestrador do sistema. Roda na sessão principal (não em subagente) porque a etapa 10 é um
gate humano — um subagente em background não consegue perguntar nada.

## Invocação

- `/post-substack _arquivo/drafts/2026-08-10_titulo.md` — começa um post novo.
- `/post-substack <slug>` — retoma um post existente a partir de `posts/<slug>/estado.json`,
  na última etapa concluída.

## Primeiro ato: branch e estado

Se é post novo: `git checkout -b post/<slug>` a partir de `main` (slug = data + título
resumido em kebab-case). Crie `posts/<slug>/estado.json`:

```json
{
  "etapa_atual": 0,
  "loops_consumidos": 0,
  "aprovacoes": [],
  "pendencias": [],
  "commit_inicial": "<sha curto de main no momento da criação>"
}
```

Se é retomada: `git checkout post/<slug>` e leia `estado.json` para saber onde continuar.
**Nunca refaça uma etapa já marcada concluída sem que o gate humano (etapa 10) tenha pedido
isso explicitamente** — é assim que o pipeline sobrevive a `/clear` e à retomada no dia
seguinte.

## As onze etapas

Ordem fixa: primeiro o que muda estrutura (5), depois o que muda frase (6), por último o que
muda letra (7) — inverter significa revisar gramática de parágrafo que a etapa 5 ainda vai
cortar (ver `pesquisa/frente-c-editoracao.md`).

| # | Etapa | Executor | Saída em `posts/<slug>/processo/` |
|---|---|---|---|
| 0 | Leitura do rascunho | principal | `00-leitura.md` — cópia de trabalho do draft (a original fica intocada em `_arquivo/`) **e** inventário de marcadores, se houver (ver "Etapa 0" abaixo) |
| 1 | Briefing | principal + `voz-syntaxis` + `marca-syntaxis` | `01-briefing.md` — tese em uma frase; gancho escolhido (cena, dado ou pergunta que abre o texto — não é a mesma coisa que a tese); analogias usadas no áudio (preservar, são do autor); **briefing de funil** em três linhas (segmento, estágio, objetivo do post), lendo só `../../strategy/FUNIL.md` §1 e §5, sem carregar a estratégia inteira (quem lê o resto é o subagente da etapa 9a); qual voz (§4 do guia — ensaística, ensaística em registro técnico ou explicativa); **qual linha editorial** (ver abaixo); resolução de todo marcador **estrutural** e **nota de conteúdo** do inventário da etapa 0 (ver "Etapa 0" abaixo) |
| 2 | Estrutura | principal | `02-estrutura.md` — subtítulos; o que cada seção prova; em qual ato do arco cada seção entra (setup/conflito/resolução, ou a versão completa — ver `.claude/agents/references/tecnicas-narrativas.md`); confirmação de que dado, narrativa e visual (os três pilares) estão cada um representados em pelo menos uma seção; onde entra `graf-NN`/`diag-NN`/`info-NN` e por quê, pelo critério da seção "Etapa 2" abaixo; o que fica de fora |
| 3 | Pesquisa | agente `pesquisador-editorial` | `03-pesquisa.md` com fontes — tratamento do tema, dados, contrapontos |
| 4 | Draft | principal, com `voz-syntaxis` | `04-draft-v1.md` — integra de `03-pesquisa.md` só os itens marcados `entra no texto`; toda **instrução de escrita** do inventário da etapa 0 aparece atendida, com nota lateral de como (ver "Etapa 0" abaixo) |
| 5 | Crítica estrutural | agente `critico-editorial` | `05-critica.md` — diagnóstico com severidade por item, não reescreve; se `linha_editorial: Spoiler`, inclui validação argumentativa (ver seção do agente) |
| 5a | Revisão quantitativa (**só Spoiler**) | agente `revisor-quant` | `_revisoes/AAAA-MM-DD_slug_quant.md` — somente leitura, cada achado termina em pergunta ao autor; pula esta etapa se `linha_editorial` não for Spoiler |
| 6 | Linha e norma | agente `revisor-gramatical` | `06-revisao.md` — diff comentado, não toca estrutura |
| 7 | Verificação técnica | agente `verificador-tecnico` | `07-verificacao.md` — veredito por item, fórmulas recalculadas |
| 8 | Visuais | agente `prompts-visuais` | rascunho consolidado em `graficos.md`, `diagramas.md` e, condicional, `infograficos.md` |
| 9 | Consolidação | agente `revisao-editorial` + `scripts/checar_post.py` | aplica 5+6+7 sem escrever prosa nova, roda a checagem mecânica, emite os entregáveis finais (ver "Etapa 9" e "Os entregáveis" abaixo) |
| 9a | Estratégia de marketing | agente `estrategista-marketing` + `scripts/parecer.py` | `marketing.json` e `marketing.md` na raiz de `posts/<slug>/` — parecer com IDs, só sugere, não toca em `post.md` (ver "Etapa 9a" abaixo) |
| 10 | **Gate humano** | principal | apresenta o post, o que mudou, pendências `[VERIFICAR]` e o parecer de marketing; **para e espera** |

Cada etapa: grava seu arquivo em `processo/`, atualiza `estado.json.etapa_atual`, **commita**
(`feat(<slug>): <nome da etapa>`). Etapas com subagente: push depois do commit (trabalho caro,
não vale perder).

**Se a etapa 5 devolver severidade alta** (tese frágil, seção que não prova o que promete),
volte à etapa 2 antes de seguir, e avise o autor — não maqueie problema estrutural na etapa 6.
Se a decisão do autor pede trecho novo, o draft seguinte leva o roteiro, não a redação (ver "Prosa
nova é do autor").

**Etapa 5a — gate de bloqueantes.** Se `linha_editorial: Spoiler`, dispare `revisor-quant`
depois da etapa 5. O pipeline **não avança para a etapa 6** enquanto houver item marcado
`bloqueante` em `_revisoes/AAAA-MM-DD_slug_quant.md` sem resposta do autor — apresente os
bloqueantes como pergunta nomeada (mesmo padrão de tensão estrutural da etapa 1), espere
resposta, registre a resposta no próprio arquivo de revisão antes de seguir. Itens `atenção`
e `nitpick` não bloqueiam; ficam visíveis para o gate humano (etapa 10) decidir se quer olhar.

## Etapa 0 — leitura do rascunho e inventário de marcadores

O arquivo em `_arquivo/drafts/` é um rascunho escrito pelo autor, com estrutura, ordem de
argumento e voz próprios — às vezes com instruções para o próprio processo embutidas no texto
(caso real: `2026-09-01-quando-os-modelos-se-rebelam`, que já chegou com
`[LINHA EDITORIAL: Spoiler]`, `[CAPA: ...]` e notas como `[escrever um parágrafo sobre X]`).
Colchetes, ou qualquer outra marca visivelmente fora da prosa corrida, são ordem de serviço
para o pipeline, não texto a incorporar literalmente. A etapa 0 é a única que lê o arquivo
cru inteiro, então é dela a responsabilidade de não deixar nenhuma marca se perder.

**O pipeline não reescreve o rascunho do zero nem reordena a argumentação por conta própria**
— um rascunho já traz estrutura e voz do autor; o sistema revisa, verifica, questiona e
sugere. Qualquer proposta de mudança estrutural vira sugestão explícita ao autor (via tensão
registrada, ver Etapa 1) — nunca edição silenciosa.

Além da cópia de trabalho de sempre, `00-leitura.md` ganha uma seção final **"Marcadores
extraídos do rascunho"** (vazia se o arquivo não tiver nenhum): cada marcador citado verbatim,
classificado por um destes quatro padrões observados no corpus real — não é taxonomia fechada
nem sintaxe obrigatória para o autor, é reconhecimento rápido do que já apareceu:

- **Estrutural** — decide algo do pipeline (`[LINHA EDITORIAL: ...]`). Resolvido na etapa 1.
- **Sugestão de visual** — ideia de gráfico, diagrama ou infográfico, marcada ou solta no
  corpo do texto sem marcador formal. Resolvida na etapa 8 (`prompts-visuais`). Uma
  ideia de capa ou ilustração (`[CAPA: ...]`) não é mais resolvida por este pipeline — registre
  como tensão na etapa 1 e leve ao gate humano, já que este sistema não produz mais essa peça.
- **Instrução de escrita** — pede um trecho novo ou revisão de um existente
  (`[escrever um parágrafo sobre X]`, `[tentar reescrever o parágrafo acima]`). Resolvida na
  etapa 4.
- **Nota de conteúdo** — dado, fonte ou ressalva que o autor quer garantir que apareça, sem
  ditar a frase. Resolvida na etapa 1 ou 7, conforme o caso.

Cada marcador tem um campo "resolução", vazio nesta etapa e preenchido pela etapa que o
resolve. Nenhum marcador desaparece silenciosamente entre etapas: se a etapa responsável não
achar solução, ele vira tensão registrada como pergunta nomeada (ver Etapa 1 abaixo) — nunca é
descartado sem registro escrito de por quê.

**Front-matter mínimo.** Todo draft em `_arquivo/drafts/` carrega front-matter YAML:

```yaml
---
titulo:
slug:
data: AAAA-MM-DD
linha_editorial: Spoiler | Notas de um Professor
status: rascunho | em-revisao | aprovado
---
```

A etapa 0 lê esse front-matter junto com o corpo do arquivo. Se `linha_editorial` estiver
ausente ou não for um dos dois valores válidos, **o pipeline para e pergunta ao autor** —
nunca infere pelo assunto do texto (ver Etapa 1 abaixo, é exatamente o erro que aconteceu com
`2026-09-01-quando-os-modelos-se-rebelam`).

## Prosa nova é do autor

O pipeline revisa a prosa do autor; não escreve no lugar dele. Quando o post precisa de um trecho
novo de argumento (parágrafo, transição, ponte ou frase que acrescenta ideia), o padrão é um roteiro
no lugar do trecho:

```
[[ESCREVER: onde entra · o que o trecho precisa resolver · fatos com fonte · ~N palavras]]
```

O autor escreve no próprio `04-draft-vN.md` (ou manda o texto na conversa) e o pipeline segue
dali. O pipeline só redige se o autor pedir, trecho a trecho; registre o pedido em `estado.json`.
Seguem sem roteiro, como sempre: ajuste de palavra, glosa curta, nome e ano de fonte, `norma` e
`linha` aceitas. Um `[[ESCREVER` esquecido é bloqueante no `scripts/checar_post.py`.

Vale para as três entradas de prosa nova: o retorno pós-etapa 5, a redação pedida na consolidação
(etapa 9) e os itens do parecer que pedem redação no gate (etapa 10).

Por quê: decisão do autor em 2026-12-02 (`posts/2026-12-02-explicito-e-melhor-que-implicito`). No
primeiro post escrito por ele de ponta a ponta, a revisão (norma, linha, fontes, correções técnicas)
preservou a voz, e os três trechos redigidos pelo pipeline no retorno da etapa 5 foram o que
destoou numa avaliação externa (fora deste repo). Converge com o dado da casa: o texto escrito nas
etapas 9 e 10 é o que o autor mais edita no site (ver "Etapa 9").

## Etapa 1 — linha editorial é campo lido, não decidido

A Substack tem duas linhas (`PROJECT_DESCRIPTION.md` §Linhas Editoriais):

- **Spoiler** — carreira, relato de jornada pessoal, "spoiler" do que o leitor vai viver.
- **Notas de um Professor** — conceito, produto ou mecanismo explicado com rigor técnico.

O briefing **lê** `linha_editorial` do front-matter do draft (etapa 0) — não decide, não
infere a partir do assunto. É **decisão separada da voz**: já houve post em voz ensaística que
não era Spoiler (`2026-08-25-dividir-para-nao-correr-risco`). Se o front-matter não trouxer o
campo, ou o autor achar que o valor declarado não serve mais depois de ver a estrutura,
**registre a ambiguidade e leve ao gate humano (etapa 10)** — não decida sozinho.

**"Levar ao gate humano" significa uma pergunta nomeada, não uma frase dissolvida numa lista.**
Todo marcador **estrutural** ou **nota de conteúdo** do inventário da etapa 0 (ver acima) que
não tiver resolução clara nesta etapa vira, aqui, uma tensão registrada com essa mesma
exigência: um rótulo curto e uma pergunta do tipo "A ou B?" que a etapa 10 apresenta ao autor
separada de qualquer `[VERIFICAR]` técnico — nunca misturada na mesma lista de pendências. Foi
exatamente isso que faltou no post `2026-09-01-quando-os-modelos-se-rebelam`: a tensão entre a
linha "Spoiler" que o autor já havia declarado no rascunho e o assunto do texto (mais próximo,
pelo critério literal, de "Notas de um Professor") foi registrada em prosa no briefing e
acabou aprovada por inércia — carregada como item de uma lista de pendências genéricas até a
etapa 10, sem nunca virar, de fato, uma pergunta que alguém respondesse.

A linha escolhida vai para o frontmatter de `post.md` como `linha_editorial:` na etapa 9. Ela
segue relevante para frontmatter e encaixe no funil (`../../strategy/FUNIL.md`); não
bloqueia a etapa 8, que desde 2026-09-09 só produz gráfico, diagrama e infográfico — capa e
ilustração saíram do pipeline (ver nota em `prompts-visuais`).

## Etapa 2 — backward design explícito (só `linha_editorial: Notas de um Professor`)

Antes de fechar a estrutura, preencha a **Ficha de Saída** (`docs/BACKWARDS_DESIGN.md` §2,
8 campos — competência de saída, teste de transferência, tese de fundo, erro-alvo,
ferramenta prática, âncora de autoridade, dois lados do balcão, ponte de série) dentro de
`02-estrutura.md`. Isto declara o objetivo de aprendizagem do texto **antes** de escrever
uma linha de prosa — é o backward design da Fase 5 do refactor, não um adorno.

Depois de rascunhar as seções, confira: a sequência de fato entrega a competência de saída
declarada no campo 1? Se não, a estrutura muda agora, na etapa 2 — não na etapa 9. Use os
oito movimentos e as regras transversais de `docs/BACKWARDS_DESIGN.md` §3-§5 como referência
de forma, não como gabarito rígido: nem todo movimento é obrigatório, ver a tabela de
opcionais.

## Etapa 2 — gráfico, diagrama ou infográfico: critério, não gosto

Para cada ponto que a etapa 2 decidir que precisa de visual, decida o tipo por este critério,
nesta ordem — e registre em `02-estrutura.md` por que os outros três perderam:

1. Há série numérica real a comparar/mostrar trajetória? → **`graf-NN`**.
2. Não há série, mas há relação estrutural entre entidades, fluxo, processo ou linha do tempo
   sem métrica central? → **`diag-NN`**. Sinal de que devia ser isto: se o conceito se resolve
   em formas geométricas comparadas — duas linhas, dois blocos — sem uma métrica real por
   trás, é diagrama.
3. Só considere **`info-NN`** se nenhuma peça isolada acima carregar a síntese sozinha — ver
   critério de gatilho em `prompts-visuais`. Padrão: não tem infográfico.
4. Nenhuma das três se aplica, mas o texto tem metáfora/analogia própria do autor que carregaria
   o argumento? Este pipeline não produz mais ilustração (ver nota em
   `prompts-visuais`) — o ponto fica em prosa, sem peça visual, até existir o projeto
   dedicado a isso.

## Etapa 9 — consolidação: aplica, não escreve

O agente `revisao-editorial` aplica sobre o draft todas as `norma` de `06-revisao.md`, as
correções aceitas de `07-verificacao.md` e **só as `linha` que o autor aceitou**. A estrela (★)
do revisor não é aceite: sem decisão do autor, a `linha` fica de fora. Não existe mais "aplicado
pelo orquestrador; o gate pode reverter". O texto escrito nas etapas 9 e 10 é o que o autor mais
edita no site (sobrevive 89% e 80%, contra 92–96% do resto; ver
`pesquisa/epico-revisao-editorial/01-diagnostico.md`, D2).

A consolidação não escreve prosa nova. Se uma correção pede uma glosa curta, ela volta à etapa 4
(principal + `voz-syntaxis`), só no trecho. Se pede transição ou outro trecho de argumento, vira
roteiro `[[ESCREVER: …]]` para o autor (ver "Prosa nova é do autor"). A única peça que ela acrescenta
é o aviso legal, copiado de `docs/AVISO_LEGAL.md` para o fim do `post.md`, depois de `* * *`.

Depois da passada do agente, rode `python3 scripts/checar_post.py <slug>`. Bloqueante de
aplicação (placeholder sem bloco, frontmatter) se corrige aqui. Marcador de pendência
(`[VERIFICAR]`, `[FAIXA]`, `[PREENCHER]`, `[LINK`) nunca se resolve por suposição: fica visível e
vira pergunta na etapa 10. Os avisos vão para o resumo do gate.

## Etapa 9a — estratégia de marketing

Roda depois da 9 porque só ali o `post.md` fica estável: as âncoras dos CTAs e dos links são
copiadas dele e não podem mudar depois. O subagente lê a estratégia (`../../strategy/`) no
contexto dele; a conversa principal recebe só o resumo e o `marketing.md`.

1. `python3 scripts/gerar_catalogo.py` (atualiza `marketing/catalogo.json`).
2. Dispare `estrategista-marketing` com o slug e o caminho de `01-briefing.md`. Ele escreve só
   `posts/<slug>/marketing.json` (um hook bloqueia qualquer outra escrita).
3. `python3 scripts/parecer.py validar <slug>`: confere o JSON contra o esquema, o post e o
   catálogo, e escreve `marketing.md`. Se reprovar, mande os erros ao mesmo subagente e peça
   uma nova versão **uma vez**. Se reprovar de novo, siga: o `marketing.md` sai marcado
   "PARECER INVÁLIDO" com os erros visíveis. A etapa nunca trava o post.
4. Commit `feat(<slug>): etapa 9a — parecer de marketing`.

## Etapa 10 — gate humano

Use `AskUserQuestion` com três saídas: **aprovar**, **ajustar**, **abortar**.

**Parecer de marketing.** Antes da pergunta, mostre `marketing.md`. O autor responde por ID
(`aceito C1, R2; recuso C2; R1 com o texto "…"`). Aplique só o que ele aceitou:

- `python3 scripts/parecer.py aplicar <slug> C1 R2 'R1=…'` insere os CTAs em texto e os links
  aceitos exatamente na âncora e não mexe em mais nada. Mostre `git diff posts/<slug>/post.md`.
- O script imprime a **lista de inserção manual** (botões nativos com o número do parágrafo) e
  os backlinks aceitos, que viram tarefas do autor no Substack. Itens `A`/`X` aceitos pedem
  redação: o padrão é o roteiro `[[ESCREVER: …]]` no trecho citado, para o autor escrever; o
  pipeline redige (etapa 4, principal + `voz-syntaxis`) só se o autor pedir (ver "Prosa nova é do
  autor"). Rode `scripts/checar_post.py` antes de mostrar o resultado. Vale para toda redação nova
  feita no gate.
- Cada rodada que aplica itens do parecer consome **um loop** (conta para
  `MAX_LOOPS_REVISAO`), mesmo sendo reentrada depois da etapa 4. Registre em `estado.json` os
  IDs aceitos e recusados.
- Se `../uther-pendragon/` existir, não o edite: só diga no resumo final que as tarefas de
  backlink podem ir para o ClickUp.

- **Antes da pergunta de aprovação,** rode `python3 scripts/checar_post.py <slug>`. Cada
  bloqueante vira pergunta nomeada, uma por item: resolver, cortar o trecho ou reescrever sem o
  dado. "Aprovar" só aparece com **zero bloqueante**: nenhum `[VERIFICAR]`, `[FAIXA]`,
  `[PREENCHER]` ou `[LINK` chega a um post aprovado (três marcadores e um trecho de jargão do
  pipeline estavam no site em novembro de 2026).
  Os avisos aparecem no resumo, para o autor decidir.
- Aprovar → apresente `post.md` (e `graficos.md`/`diagramas.md`/`infograficos.md` quando
  existirem) prontos para o autor copiar manualmente para a Substack — não há automação de
  publicação neste sistema. Publicar (colar na Substack) e decidir o que fazer com a branch
  (mergear em `main`, deixar como está) são ações manuais do autor, fora deste pipeline.
  Ofereça em seguida **`/distribuir <slug>`**: o kit da esteira v2 (Notes, post do LinkedIn,
  legendas e as datas de cada peça) cita o texto final, então só roda depois da aprovação.
  Termine lembrando: **depois de publicar, rode `/forja-de-voz colher <slug>`** — é assim que as
  edições que o autor fizer no Substack voltam para o guia e para o registro de preferências.
- Ajustar → pergunte o que mudar, reentre no **ponto mais raso que resolve o pedido**:
  - reentrada na etapa 4 ou anterior → **consome um loop** (o texto está sendo refeito);
  - reentrada nas etapas 5-9 → **não consome** (é acabamento, é para isso que o gate serve),
    exceto a aplicação do parecer de marketing, que consome (ver acima).
  Registre a reentrada em `estado.json` (`ponto_retorno`, `motivo`, incrementa
  `loops_consumidos` só se aplicável).
- Esgotado `MAX_LOOPS_REVISAO` (3 por padrão): entregue o estado atual com um resumo honesto
  do que não convergiu e o que o autor precisaria decidir para destravar. **Nunca aprove por
  conta própria.**
- Abortar → deixa a branch `post/<slug>` como está (não deleta — histórico de versões
  descartadas alimenta o modo `atualizar` da forja de voz), avisa o autor onde ela ficou.

Antes do `AskUserQuestion`, apresente também o **inventário visual do post**: a lista de
`graf-NN`/`diag-NN`/`info-NN` com tipo, status e o alt-text de cada figura para colar no editor
do Substack (o `checar_post.py` imprime a lista) — o autor decide com o inventário completo à
vista, não só com o texto.

**Toda tensão estrutural registrada na etapa 1** (ver "Etapa 1" acima) aparece aqui como
pergunta própria, com rótulo (ex.: "Tensão — linha editorial") — nunca dissolvida dentro da
lista de `[VERIFICAR]` técnicos ou do inventário visual. Se houver mais de uma tensão, cada
uma vira uma pergunta separada; não resuma várias em uma só.

## Os entregáveis (etapa 9, na raiz de `posts/<slug>/`)

**`post.md`** — texto revisado, frontmatter (título, subtítulo, data, `linha_editorial`, tags,
status), placeholders `![Gráfico: ...](graf-NN)` / `![Diagrama: ...](diag-NN)` /
`![Infográfico: ...](info-NN)` com alt-text descritivo. **`marketing.json`/`marketing.md`**
— parecer da etapa 9a (o JSON é a fonte; o `.md` é gerado). **`graficos.md`** e **`diagramas.md`**
— presentes quando o post tiver a peça correspondente. **`infograficos.md`** — só quando o
critério de gatilho do infográfico se aplicar (padrão: não existe). Ver skill
`prompts-visuais` para o formato exato de cada um. Capa e ilustração saíram deste pipeline
(ver `prompts-visuais`).

## Regras que valem para toda etapa

- `_arquivo/` nunca é editado (ver `CLAUDE.md`).
- Trecho novo de argumento é roteiro para o autor, não redação do pipeline (ver "Prosa nova é do autor").
- Número, fonte, fórmula ou citação sem verificação vira `[VERIFICAR: ...]` — nunca invente.
- Cada subagente devolve só um laudo (arquivo em `processo/`) — o transcript sujo dele não
  entra no contexto principal.
- Nada de sobrescrita silenciosa: retomar um slug existente sempre mostra o que já foi feito
  antes de prosseguir.
