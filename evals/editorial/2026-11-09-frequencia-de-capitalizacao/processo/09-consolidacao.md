# Etapa 9: Consolidação (e etapa 10 simulada)

**Rodada de avaliação (Fase E, retrospectiva), sem autor.** Decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`; sem branch e sem commit. Executor: `revisao-editorial`, lido como
instrução por um general-purpose.

Base: corpo de `processo/04-draft-v1.md` (L24 a L235). Saída: `post.md` (frontmatter, corpo, aviso legal).
Aplicação mecânica por script (scratchpad, `freq-eval-9/aplicar.py`): 53 trocas literais, cada uma
conferida para casar uma única vez. Nenhuma prosa nova; nenhum `[[ESCREVER]]` aberto.

## O que entrou, por laudo

| Laudo | Aceito pela regra fixa | Aplicado |
|---|---|---|
| `05-critica.md` | nenhum item | 0 |
| `06-revisao.md` | as 6 `norma` e as 25 `linha` com ★ | 31 (G1, 2, 7, 10, 14, 21; G2, 1, 3, 5, 6, 8, 9, 12, 13, 15, 18, 19, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33) |
| `07-verificacao.md` | só ERRO (fato, número, fórmula, fonte) | 1 (item 28, número), na mesma troca do item 22 de 06 |

`linha` sem ★, fora: 4 (H2 "Nominal, frequência, efetiva"), 11, 16, 17, 34.

### Escolhas onde o laudo deu duas opções

- **Item 1 (subtítulo):** a primeira opção, caixa alta de título com "que" minúsculo, sem itálico e sem
  ponto: "O Limite Matemático que Explica as Duas" (frontmatter).
- **Item 14 (H2):** a primeira opção, "Render todo dia não é render mais".
- **07, item 28:** a correção principal, "13,103% + 13,103% = 26,21%" (idêntica ao item 22 de 06).

### Ordem e sobreposições

G1 e G2 antes dos itens numerados. 7→8: a concordância entra e a frase sai inteira (fica "Até aqui, é o
capítulo de taxas equivalentes de qualquer livro, com uma nota histórica."). G2 e 5 na mesma frase (L58);
G2 e 9 na mesma frase (L92); 2 e 3 na mesma frase (L36); 21 e 22 na mesma frase (L166); 25, 26 e 27 no
mesmo parágrafo; 31 e 32 no mesmo parágrafo; 13 refina G1 nas duas citações da B3.

G2 estendido, pelo princípio do próprio item, às ocorrências de variável que a lista não enumerou: *j*/*m*
e "*m* vezes" (L52), "quanto maior o *n*" (L80), *m*/*j* e o resto da conta de L86, d*M*/d*t* (L167). Ficam
em redondo: TPreₙ e DUₙ (nomes de série do manual), du/252 (convenção da série), os blocos de planilha e
"(1 + 1/n)ⁿ" na bibliografia.

## Coerência entre etapas

- **06 × 07:** a única divergência numérica (26,21% com parcelas arredondadas) é o mesmo trecho nos dois
  laudos; uma troca resolve os dois. 07 item 34 confirma o 6,0% da opção de venda (−5,97%), então o item 27
  de 06 entra só como reordenação, sem mexer no número.
- **06 item 28 × 06 item 14:** "Na escada dos 14%" aponta para a conta de "Render todo dia não é render
  mais"; o novo H2 não quebra a remissão.
- **05 × 06:** a crítica não foi aceita, mas o item 8 de 06 corta a frase que o item 4 da crítica cita ("o
  interessante ainda não começou"). Coincidência de diagnóstico, não aceite da crítica.
- **Frontmatter:** título e subtítulo pela T1 (etapa 1) e pelo item 1; H1 e subtítulo em itálico saem do
  corpo. `tags` como os dois posts anteriores da série. Aviso legal copiado de `docs/AVISO_LEGAL.md`, depois
  de `* * *`.

## Checklist do agente

1. **Aplicar sem escrever:** cumprido. As duas glosas novas (ln, item 10; binômio e fatorial, item 6) vêm
   redigidas no laudo de norma/linha aceito; não houve glosa pedida fora dele.
2. **Voz (§9, julgamento):** voz única preservada; o refrão fica nos dois pontos. Antíteses: depois dos
   itens 12, 19 e 32, uma por bloco (o checador não acusa). Metadiscurso de anúncio removido (item 8).
3. **Checador:** ver abaixo.
4. **Antipadrões:** o teaser "O interessante começa…" saiu (§7.2); o rótulo "Fechamento:" saiu (§7.1).
5. **Achado enterrado:** não. A ideia de etiqueta está no gancho ("Os 12% são só a forma de cotar") e o
   refrão fecha o Mito (05, "O que não deu problema").
6. **Notas de um Professor:** Ficha de Saída preenchida em `02-estrutura.md` e entregue pela estrutura
   (05); dois lados do balcão (07, item 51); bibliografia com 4 itens e 3 livros (07, item 50); a única
   divergência do cálculo (07, anexo A, item 28) está aplicada.

### Ficam para o autor (sem correção nesta etapa)

- 06, "Problemas que passaram" A: a frase-tópico do item 3 das conveniências ("já é medida assim") vale em
  geral; a prova, depois da etapa 4, só para os ilíquidos.
- 06, "Problemas que passaram" B: `graf-02` sem frase de anúncio (seria prosa nova).
- 07, item 32: a paráfrase de Hull foi confirmada só por resultado de busca.

## `scripts/checar_post.py`

```
BLOQUEANTE  placeholder sem bloco de spec: graf-01
BLOQUEANTE  placeholder sem bloco de spec: graf-02
aviso       exclamação no corpo: 1 (regra 6)
```

- Os dois bloqueantes são placeholders sem spec: a etapa 8 não roda (SIMULACAO.md, desvio 2). Não contam.
- O aviso é falso positivo: o "!" é o fatorial da glosa do item 6 ("3! = 1 × 2 × 3"), não exclamação.
- `post.md`: 2.780 palavras (corpo, bibliografia e aviso legal; sem frontmatter).

## Etapa 10 simulada

Regra fixa: aprovar só com zero bloqueante; marcador resolvido cortando o trecho; placeholder
`graf-/diag-/info-` sem spec não conta.

- **Marcadores de pendência** (`[VERIFICAR`, `[FAIXA`, `[PREENCHER`, `[LINK`, `[[ESCREVER`) e jargão do
  pipeline: nenhum no `post.md`.
- **Cortes:** nenhum. O checador ficou só com os dois placeholders excetuados; não houve segunda rodada.
- **Tensões da etapa 1 (T1 a T5):** decididas pela regra fixa ("manter o que o rascunho diz"), já em
  `estado.json`.
- **Parecer de marketing (9a):** não roda nesta rodada.
- **Decisão:** aprovado.
