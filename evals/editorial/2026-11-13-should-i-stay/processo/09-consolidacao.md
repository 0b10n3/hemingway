# Etapa 9: Consolidação (e etapa 10 simulada)

**Rodada de avaliação** (Fase E, retrospectiva), sem autor: decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`. Executor: `revisao-editorial`. Base: `processo/04-draft-v1.md` (corpo, linhas 21 a
141). Saída: `post.md` (1.870 palavras de corpo, sem frontmatter e aviso legal). Prosa nova: nenhuma; nenhum
`[[ESCREVER]]`.

## O que entrou, por laudo

| Laudo | Itens | Aplicados | Regra fixa |
|---|---|---|---|
| `05-critica.md` | crítica estrutural | 0 | nenhum item aceito |
| `05a-quant.md` | 1 bloqueante, 8 atenção, 2 nitpick | 0 | bloqueante: "manter como está", registrado em `estado.json` |
| `06-revisao.md` | 11 `norma`, 20 `linha` (17 ★) | 28 (11 `norma` + 17 `linha` ★) | `norma` e `linha` ★ |
| `07-verificacao.md` | 36 itens, 0 ERRO | 0 | só ERRO entra; a sugestão de Newport (item 8) não é erro |

### `norma` (11)

N1 *asset* em itálico · N2 aspas curvas em “eu gosto daqui?” · N3 *skills* em itálico (rótulo 3 de ficar) · N4 aspas
curvas na pergunta de Griffeth · N5 a N8 *running back* em itálico (rótulo, glosa, L113) e vírgula em "checar os
números, e a história" · N9 DIEESE por extenso · N10 Novo Caged por extenso · N11 aspas curvas nos dois exemplos de
*kill criteria*.

### `linha` com ★ (17)

L1 "o Clash lançou" · L2 quebra depois de "no meio de uma crise." · L3 H2 "Clima é uma coisa. Capital é outra" sem
ponto final · L4 quebra antes de "Eu coloco na mesma conta" · L5 **capital de carreira** em negrito · L6 "As três
coisas que, para ele, desqualificam um emprego são" · L7 quebra antes de "Se existe alguém acima de você" · L8 "Quem
tirou cara … quem tirou coroa" · L9 "A pergunta deixa de ser desabafo" · L10 "É a taxa de crescimento." · L11 quebra
antes de "Um levantamento" · L12 "dez principais corredores" · L13 "A conclusão do levantamento" · L14 "O ponto,
então, é a modalidade." · L15 quebra antes de "Mas ficar ali" · L16 "Pedir para sair é a decisão de mais de um terço"
· L17 "já investiu três. É o custo afundado com crachá."

### Fora (sem ★ ou sem aceite)

- `linha` sem ★: glosa da NFL; H2 "Enquanto decide, procure empregado" (só sinalizado); H2 "Antes, uma ressalva"
  (só sinalizado).
- Etapa 7, item 8 (Newport, "como criatividade, impacto e controle"): sugestão opcional, não é erro.
- Etapa 5a: atenções (recorte bancário do DIEESE, custo afundado × bônus diferido etc.) e o bloqueante, mantidos.

## Coerência entre etapas

- Nenhum conflito entre 6 e 7: a 7 não mudou número; as `linha` L9, L10, L12 e L13 mexem em trechos que a 7 confirmou
  (itens 17, 18, 23, 26, 36) sem alterar o fato. "Quem tirou cara/coroa" (L8) segue fiel ao resumo do NBER (item 11),
  já que o texto diz antes que a regra da moeda é cara = muda.
- A crítica (item 1) e o bloqueante da 5a apontam o mesmo ponto: a arbitragem "olhe a derivada, não o nível" sem o
  termo da alternativa. Pela regra fixa, fica. **Alarme para o gate:** o argumento central tem uma objeção registrada
  e não respondida no texto.
- Formatação: o `---` colado em "Se quiser, me conte qual foi." (06, fora do escopo) não existe no `post.md`; o fim é
  linha em branco, `* * *` e o aviso legal de `docs/AVISO_LEGAL.md`.
- H1 e subtítulo do draft foram para o frontmatter (`titulo`, `subtitulo`), como nos posts aprovados.
- Achado enterrado: não. A tese ("olhe a derivada, não o nível") está em negrito e em parágrafo próprio no clímax.
- Antipadrões e voz: nenhuma correção além das aceitas (a consolidação não escreve).

## Checagem mecânica (`scripts/checar_post.py`)

- **Bloqueante:** placeholder sem bloco de spec: `diag-01`. Não conta (etapa 8 fora; SIMULACAO, desvio 2).
- **Aviso:** 2 antíteses "não é X. É Y." na seção 4, "Agora, o dado que me incomoda" ("O melhor preditor não foi
  salário nem satisfação. Foi a intenção…" e "O que importa não é quanto capital… É a taxa de crescimento."). Fica
  para o autor.
- Inventário visual: `diag-01`, alt-text "Curva do capital de carreira que sobe e depois achata: no trecho plano, o
  nível é maior, mas a inclinação é zero" (sem spec).

## Etapa 10 simulada

- Marcadores no `post.md` (`[VERIFICAR`, `[FAIXA`, `[PREENCHER`, `[LINK`, `[[ESCREVER`, `[NOTA DO AUTOR`, `[CTA`):
  nenhum. **Cortes: nenhum.**
- Tensões T1, T2 e T3: já respondidas pela regra fixa (manter o que o rascunho diz).
- 5a: bloqueante com resposta registrada ("manter como está"), então a checagem de fluxo Spoiler fecha.
- Resultado: zero bloqueante (exceto `diag-01`) → **aprovado** pela regra fixa. `estado.json`: `etapa_atual` 10,
  `status` "aprovado", decisões em `aprovacoes`.
