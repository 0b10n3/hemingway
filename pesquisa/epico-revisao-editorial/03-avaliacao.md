# Fase E — Avaliação antes × depois

2026-11-16. Protocolo escrito ao fim da Fase D; os resultados entram nas seções 4 e 5 conforme
as medições acontecem. Script: `scripts/avaliar.py` (com teste).

## 1. O problema do vazamento, declarado

O prompt do épico previa testar nos posts de 30/10, 02/11, 09/11 e 13/11, desde que a Fase D não
os usasse como evidência. **A Fase D usou os quatro.** Eles entraram:
- nas extrações e na agregação que sustentam o guia v2.0.0;
- nos pares reais de `voz-syntaxis/references/antipadroes.md` e `exemplos-pareados.md`;
- no registro `estilo/preferencias-de-edicao.md`.

Não existe outro corte retrospectivo limpo: todo post publicado entrou no corpus. Por isso a
avaliação tem duas partes, com pesos diferentes.

| Parte | O que mede | Limpa? | Peso na decisão |
|---|---|---|---|
| A. Prospectiva | Os próximos posts publicados, medidos pela colheita contra a linha de base dos 16 posts | sim | decide |
| B. Retrospectiva | Reexecução do pipeline novo nos 4 rascunhos de teste, contra o publicado | não | testa a mecânica (travessão, parágrafo, ênfase, marcadores), não a generalização |

## 2. Métricas

- **Principal:** quanto o autor edita. É a similaridade por palavra `post.md`→site e o número de
  edições de estilo por mil palavras, que é o custo de edição do CIPHER. Menos edição é melhor.
- Distância nas métricas de forma (parágrafo, travessão, negrito, itálico, perguntas, aspas)
  entre o `post.md` e o site.
- Construções "— não / — a / — o" por mil palavras, da lista calibrada da B2.
- Bloqueantes e avisos do `checar_post.py`.
- Sobrevivência no site do texto escrito nas etapas 9 e 10 (meta do P6: ≥ 92%). Medida pela
  B1 (`python3 scripts/diagnostico_edicoes.py atribuicao`) quando houver posts novos.
- CTA e alt-text: botões aceitos que aparecem no site; imagens com alt-text no site.
- Juiz pareado cego (seção 3.B.4) e teste cego com o autor (3.B.5).

**Linha de base** (16 posts, até 2026-11-16, de `python3 scripts/avaliar.py prospectivo`):
similaridade `post.md`→site com mediana de 0,964 (faixa de 0,847 a 0,994); edições de estilo com
mediana de 16,8 por mil palavras (faixa de 1,8 a 62,1). Outras referências: sobrevivência das
etapas 9 e 10 de 89% e 80%; 0 de 48 imagens com alt-text; 0 de 5 botões aceitos colocados;
10 marcadores no `post.md` aprovado.

## 3. Como rodar

### A. Prospectiva (a cada post publicado)

1. Publique o post normalmente.
2. `/forja-de-voz colher <slug>` (captura, tripla, preferências, checagem do publicado).
3. `python3 scripts/avaliar.py prospectivo` — compara o post novo com a linha de base.
4. Registre o resultado na seção 4. Decisão depois de **3 posts** publicados com o pipeline novo.

### B. Retrospectiva (uma vez, numa sessão nova)

As skills e os agentes editados só carregam numa sessão nova. Abra-a dentro do repositório:

```bash
cd ~/Projects/Syntaxis/pipelines/hemingway
git worktree add ../hemingway-eval -b eval/fase-e epico/revisao-editorial-2026-11
cd ../hemingway-eval && claude
```

Na sessão nova, para cada um dos 4 rascunhos (`_arquivo/drafts/` de 30/10, 02/11, 09/11, 13/11):

1. Copie o rascunho para `evals/editorial/<slug>/rascunho.md`, trocando só o `slug:` do
   frontmatter para `<slug>-eval`. Não edite o original em `_arquivo/`.
2. Rode `/post-substack evals/editorial/<slug>/rascunho.md`. As decisões do autor são
   simuladas por esta regra fixa, a mesma para os quatro:
   - tensões da etapa 1: manter o que o rascunho diz;
   - bloqueantes da 5a: "manter como está", registrado;
   - etapa 6: aceitar `norma` e as `linha` marcadas com ★;
   - 9a: o parecer não é aplicado, porque fica fora da medida de texto;
   - etapa 10: aprovar só com zero bloqueante e resolver cada marcador cortando o trecho.
3. Ao fim, mova `posts/<slug>-eval/` para `evals/editorial/<slug>/` com `git mv`.
4. `python3 scripts/avaliar.py retro <slug> evals/editorial/<slug>/post.md`.
5. **Juiz pareado cego (P9).** Para cada post, sorteie 8 pares de trechos equivalentes, antigo ×
   novo, com o mesmo trecho do rascunho. Monte duas rubricas a partir do guia v2: o §9 e
   `estilo/preferencias-de-edicao.md`. Rode o juiz nas duas ordens e conte a vitória só quando ela
   vale nas duas. Use dois juízes: um subagente Claude e `/agy:ask` (outra família de modelo).
   Para o autoviés, compare também a crítica da etapa 5 rodada pelo `critico-editorial` e via
   `/agy:ask`, contando quantos achados de cada uma coincidem com edições reais do autor naquele
   post.
6. **Teste cego com o autor.** Os mesmos pares, sem rótulo e em ordem aleatória. O autor escolhe.
   A escolha dele vale mais que a dos juízes.

## 4. Resultados — prospectiva

| Post | Similaridade post.md→site | Edições de estilo por mil | Bloqueantes no aprovado | Alt-text no site | CTA aceitos colocados |
|---|---|---|---|---|---|
| 2026-11-18 cara-eu-ganho (Notas) | 0,996 | 6,0 | 0 | 0 de 3 | 0 de 1 (botão de compartilhar) |
| 2026-11-23 a-peca-mais-simples (Notas) | 1,000 | 0,7 | 0 | 0 de 5 | 1 de 2 (botões de compartilhar) |
| 2026-12-02 explicito-e-melhor (Spoiler) | 0,986 | 7,4 | 0 | 0 de 2 | 1 de 1 (pergunta por e-mail, no texto) |
| **Linha de base (16 posts)** | mediana 0,964 | mediana 16,8 | 10 marcadores | 0 de 48 | 0 de 5 |

Colhido em 2026-12-02 (`python3 scripts/avaliar.py prospectivo`; alt-text e CTA lidos do `body_html`
da captura em `_arquivo/publicados/`; bloqueantes de `scripts/checar_post.py <slug>`).

**Leitura pelo critério da seção 6:**
- **Métrica principal: melhorou nos 3 posts.** A similaridade ficou acima da mediana da base nos três,
  e as edições de estilo ficaram abaixo de metade da mediana. Os três ficam dentro da faixa da base
  (0,847–0,994 e 1,8–62,1), então o sinal é a direção repetida, não um salto fora da faixa.
- **Bloqueantes: sem regressão** (0 nos três, contra 10 marcadores na base). Fica.
- **Alt-text: não se moveu** (0 de 10). O `checar_post.py` imprime a lista para colar, mas ela não
  chega ao Substack. Pelo critério, é item a reverter ou a mudar de forma. **Decisão do autor
  (2026-12-02): manter a lista**; ele passa a colar o alt-text ao subir a imagem.
- **CTA aceitos: 2 de 4**, contra 0 de 5. Melhorou, com n pequeno.
- **Ressalvas.** No post de 23/11, o autor editou o `post.md` no próprio gate, o que puxa p→s para
  cima. A sobrevivência das etapas 9 e 10 não foi
  medida por post (`diagnostico_edicoes.py atribuicao` agrega todos os posts). O teto da antítese
  (regra 20) e o checklist enxuto da consolidação não foram isolados item a item. A mecânica da retrospectiva
  está na seção 5.

## 5. Resultados — retrospectiva

Rodada em 2026-12-02, branch `eval/fase-e`, pipeline de `main` na data (guia v2.1.0 e regra
«prosa nova é do autor»). Regra fixa e desvios: `evals/editorial/SIMULACAO.md`. Saídas:
`evals/editorial/<slug>/` (`post.md`, `processo/`, `avaliacao.json`). «Antigo» é o `post.md` que
serviu de base à publicação; «novo» é o da reexecução; os dois medidos contra o site.

| Post | Similaridade → site (antigo / novo) | Edições de estilo por mil | Distância de forma | Construção «— não/a/o» por mil | Bloqueantes | Avisos |
|---|---|---|---|---|---|---|
| 30/10 du252 (Notas) | 0,973 / 0,775 | 18,3 / 71,3 | 2,57 / 5,66 | 0,4 / 0,0 | 1 / 0 | 5 / 1 |
| 02/11 barriga (Notas) | 0,988 / 0,526 | 6,2 / 54,2 | 0,49 / 4,06 | 0,79 / 0,48 | 1 / 0 | 9 / 3 |
| 09/11 frequência (Notas) | 0,992 / 0,833 | 8,3 / 64,4 | 0,59 / 7,02 | 0,7 / 0,85 | 1 / 0 | 4 / 1 |
| 13/11 should-i-stay (Spoiler) | 0,972 / 0,744 | 19,4 / 71,2 | 2,11 / 1,06 | 0,0 / 0,0 | 0 / 0 | 6 / 1 |

Bloqueantes do novo excluem os placeholders `graf-/diag-` sem spec, porque a etapa 8 não rodou.

**Leitura.**

- **A similaridade não compara pipelines.** O `post.md` antigo já tinha as decisões reais do autor
  (itens da crítica aceitos, trechos que ele escreveu, edições no gate). O novo tem a regra fixa,
  que recusa todo item da etapa 5 e corta cada marcador, e é exatamente o que a seção 1 previa: a
  retrospectiva testa a mecânica, não a edição. Em barriga, a queda maior vem dos 4 erros da
  etapa 7 e dos 3 cortes de `[VERIFICAR]` no gate.
- **Parágrafo: funcionou nos 4.** Média de 34–43 palavras no antigo para 27–31 no novo, contra 28–34
  no site. A fatia de parágrafos de uma frase subiu nos 4 (de 17–35% para 24–31%), na direção do
  site (28–45%).
- **Marcadores e checador: funcionaram nos 4.** Zero bloqueante (antigo: 1 em 3 posts) e menos
  avisos em todos. Os avisos que sobram são falsos positivos (exclamação por `!` em URL ou no
  fatorial `3!`), uma antítese e alt-text longo.
- **Travessão de construção:** caiu ou ficou em zero em 3; subiu em frequência (0,7 → 0,85).
- **Ênfase: regrediu, e explica quase toda a distância de forma.**
  - Itálico em variável na prosa (*j*, *m*, *e*), aplicado pela etapa 6 como `norma` (regra 4 do
    guia): 19,5 por mil em frequência e 12,0 em barriga, contra 1,8 e 4,4 no site. O autor
    escreve a variável sem itálico na prosa publicada («a frequência de capitalização, m»). **A
    parte «variável» da regra 4 contradiz o publicado nesses dois posts:** é item para a forja,
    com confirmação do autor.
  - Negrito em du252 (22,7 por mil, contra 4,2 no site): vem do próprio rascunho (49 negritos),
    que a etapa 6 preservou como «os negritos do autor». O pipeline antigo tirava todos (0,0). Nenhum
    dos dois acerta: o autor mantém parte.
- **Spoiler (should-i-stay):** a distância de forma caiu à metade (2,11 → 1,06), com a média de
  parágrafo saindo de 43,1 para 31,3.

**Achados de processo** (detalhe em `SIMULACAO.md`): vazamento residual por `preferencias-de-edicao.md`
e `exemplos-pareados.md`; pesquisa reaproveitada dos posts anteriores da série; fato posterior à data
do post; colisão de scratchpad entre agentes paralelos; falsos positivos do checador.

**Encerrada em 2026-12-02 por decisão do autor**, sem o juiz pareado cego (3.B.5), o autoviés da
crítica e o teste cego (3.B.6): a prospectiva já decidiu (seção 4), e a retrospectiva fica como
teste de mecânica. Sem o autoviés medido, o modelo da crítica e do juiz não muda (seção 6).
Decorrência: a parte «variável» da regra 4 vai para a forja (decisão do autor, 2026-12-02).

## 6. Critério de decisão

- **Fica:** a mudança cuja métrica melhora na prospectiva, nos 3 primeiros posts, sem regressão
  nos bloqueantes.
- **Reverter:** item cuja métrica não se moveu, ou piorou, em 3 posts. Isso vale em especial
  para o teto da antítese (regra 20) e para o checklist enxuto da consolidação.
- **Autoviés (P9):** trocar o modelo da crítica ou do juiz só se o modelo de outra família
  coincidir mais com as edições do autor nos 4 posts da retrospectiva **e** nos posts da
  prospectiva.
