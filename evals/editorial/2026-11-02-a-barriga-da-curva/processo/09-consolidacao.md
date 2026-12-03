# Etapa 9: Consolidação (e etapa 10 simulada)

**Rodada de avaliação (Fase E, retrospectiva), sem autor.** Decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`; sem branch e sem commit. Executor: `revisao-editorial`, lido como
instrução por um general-purpose.

Base: corpo de `processo/04-draft-v1.md` (L20 a L213). Saída: `post.md` (frontmatter, corpo, aviso legal).
Aplicação mecânica por script (scratchpad, `barriga-eval-9/aplicar.py`): trocas literais, cada uma conferida
para casar uma única vez (a do item 4, só a primeira ocorrência do refrão). Nenhuma prosa nova; nenhum
`[[ESCREVER]]` aberto. Corpo final: 2.436 palavras (2.352 sem fórmulas e planilha), sem o aviso legal.

## O que entrou, por laudo

| Laudo | Aceito pela regra fixa | Aplicado |
|---|---|---|
| `05-critica.md` | nenhum item | 0 |
| `06-revisao.md` | as 10 `norma` e as 20 `linha` com ★ | 30 (norma: G1, G2, G4, 2, 7, 8, 15, 17, 21, 24; linha ★: G3, 1, 4, 5, 6, 9, 10, 11, 12, 13, 16, 18, 20, 22, 25, 26, 27, 28, 29, 30) |
| `07-verificacao.md` | só ERRO (fato, número, fórmula, fonte) | 4 (itens 2, 23, 40, 42) + estado dos marcadores (ver abaixo) |

`linha` sem ★, fora: 3 (Einstein "chamaria"), 14 (siglas dos títulos públicos), 19 (‘gregas’ em parêntese),
23 ("um vizinho"). `07` "não é erro", fora: item 9 ("constante de Euler" → "número de Euler"); a frase fica
com o nome do rascunho, na forma do item 7 de 06.

### Etapa 7: correções e marcadores

- **ERRO, aplicados como o laudo propõe:** item 2 ("Nunca expliquei de onde ele vem." → "Expliquei de onde vem
  o 252, mas não por que ele vai no expoente."; troca de uma frase falsa por uma verdadeira, sem argumento
  novo: o post inteiro é o "por que no expoente"); item 23 ("a que corrige" → "a taxa de juros de"); item 42
  (Carlos Patricio Samanez, 5ª ed., Pearson, 2010).
- **Item 40 × itens 29 e 30 de 06 (mesma frase):** uma troca resolve os três. A correção de fato de 07 ("A
  régua que o Brasil fixou em 1998 não é a que paga mais. É a que…") entra na forma do item 30 (dois-pontos
  no lugar da segunda frase, regra 20), em parágrafo próprio (item 29): "A régua que o Brasil fixou em 1998
  não é a que paga mais: é a que não se contradiz de um prazo para o outro." Palavras dos dois laudos, sem
  prosa nova. Resolve também o "Problema que passou" A de 06 (o fecho deixa de atribuir motivo ao mercado).
- **Marcadores:** a etapa 7 é dona do estado dos `[VERIFICAR]`, então o que ela fechou sai e o que ela abriu
  entra, mesmo nos itens ✅/❓ (não são correção de texto). Saem: over × 30 (item 15), Samanez "edição e ano"
  (item 42), Hull "número e título do capítulo" (item 43). Reduzido: Comunicado 7.684 (item 18, sai a metade
  do 7.818). Entram, na glosa de cada item da bibliografia: cobertura de Assaf Neto (item 41) e de Samanez
  (item 42).

### Ordem e sobreposições

G1 a G4 antes dos numerados. G3 e 7 na mesma frase (L66); G3 e 8 na mesma frase (L72); G3 e 20 no mesmo
parágrafo (L128); 12 e G4 (BCB) no mesmo parágrafo; 13 sobre o marcador já reduzido do 7.684; 21 e 22 no
mesmo parágrafo; 26 substitui G2 no "fim-1"; 29, 30 e 07-40 numa troca só. Item 4: negrito só na primeira
ocorrência do refrão; a do fecho fica em redondo (o laudo deixa "a critério do autor"; sem autor, o mínimo).
G3 aplicado só às ocorrências que o item enumera: o *r* de "1 sobre (1 + r)" (ANBIMA) fica em redondo.

### Forma de exportação

Escapes `\[`/`\]` removidos; blocos ` ```latex ` viram `$$ … $$` numa linha (forma dos posts publicados da
série); a planilha fica em bloco de código. H1, subtítulo em itálico e separador saem do corpo: título e
subtítulo vão ao frontmatter (T4, etapa 1). `tags` como os outros posts da série nesta rodada. Aviso legal
copiado de `docs/AVISO_LEGAL.md`, depois de `* * *`.

## Coerência entre etapas

- **06 × 07:** a única colisão é a frase de 1998 (acima). O "Cruzamento" de 06 previa os dois casos: o item 7
  não muda o nome da constante (07 diz "não é erro"), e o item 13 continua valendo depois do corte do 7.684.
- **05 × 06:** a crítica não foi aceita; o item 10 de 06 corta o teaser "O interessante começa…" por conta
  própria (antipadrão), não por aceite da crítica.
- **Números:** nenhuma correção de número ou fórmula em 07 (45 itens, contas todas batem), então nenhuma frase
  de 06 quebrou por número.

## Checklist do agente

1. **Aplicar sem escrever:** cumprido. As glosas novas (FIDC, BCB, CMN, ANBIMA) vêm redigidas no item G4 aceito.
2. **Voz (§9, julgamento):** voz única preservada. Negrito em frase-tese e termos-chave (itens 4, 5, 9, 22);
   itálico em estrangeirismo e variável; aspas curvas com função. Abre no enigma e o retoma ("Volte ao exemplo
   da abertura"). Antíteses: uma por seção, a do fecho virou dois-pontos. Glosa: siglas de produto (LTN,
   NTN-B, LFT, DI) seguem sem glosa (item 14 sem ★).
3. **Checador:** ver abaixo.
4. **Antipadrões:** teaser "O interessante começa…" e rótulo "Fechamento:" saíram.
5. **Achado enterrado:** não. A barriga tem seção e gráfico próprios.
6. **Notas de um Professor:** Ficha de Saída preenchida (`02-estrutura.md`) e entregue pela estrutura; dois
   lados do balcão (quem aplica × quem toma); bibliografia com 4 itens, 3 livros; nenhuma divergência numérica
   sem correção (o registro do cálculo está em 07, não em `_revisoes/`).

## `checar_post.py`, fim da etapa 9

- **Bloqueantes (5):** 3 `[VERIFICAR]` (7.684; glosa de Assaf Neto; glosa de Samanez) e 2 placeholders sem
  spec (`graf-01`, `graf-02`; etapa 8 fora, não contam pela SIMULACAO).
- **Avisos (3):** alt-text de `graf-01` com 474 caracteres e de `graf-02` com 150 (máximo 125; etapa 8);
  exclamação no corpo: 2, falso positivo (os `!` da URL de Garcia, achado de processo já anotado).

## Etapa 10 simulada

Regra fixa: aprovar só com zero bloqueante; cada marcador se resolve cortando o trecho.

| # | Marcador | Trecho cortado |
|---|---|---|
| C1 | `[VERIFICAR: texto oficial do Comunicado BCB 7.684 (lido só em espelho)]` | a frase inteira "Em julho de 2000, o Comunicado BCB nº 7.684 estendeu a padronização aos títulos públicos, com a taxa expressa como taxa efetiva anual em base 252, exceto nos títulos corrigidos pelo dólar." (era um parágrafo depois do item 13). "Hoje, Taxa DI, LTN, NTN-B, LFT… falam essa língua." passa a seguir o parágrafo de Garcia; "essa língua" ainda remete à base 252 da Circular, dois parágrafos acima. |
| C2 | `[VERIFICAR: cobertura de Assaf Neto por sumário…]` | a glosa "— a referência brasileira para regimes, convenção linear e exponencial em prazos quebrados, taxa over e a decomposição do montante composto usada no gráfico"; o item fica só com a referência. |
| C3 | `[VERIFICAR: cobertura de Samanez…]` | a glosa "— tratamento paralelo, com mais exercícios de taxas equivalentes e nominais; bom para o teste de transferência"; o item fica só com a referência. |

Cortes C2 e C3 só na glosa, não no item: cortar o item inteiro deixaria a bibliografia com 1 livro, abaixo do
mínimo de 2 (§5.7). Os quatro itens ficam; dois sem anotação de função.

**`checar_post.py`, depois dos cortes:** 0 bloqueante que conte (só `graf-01` e `graf-02` sem spec); avisos
iguais aos da etapa 9 (2 alt-text longos, exclamação falsa na URL). Aprovado pela regra fixa.

## Para o autor (sem correção)

- B de 06: escala dos exemplos troca de R$ 1 milhão para R$ 1.000 sem aviso.
- C1 tirou a única menção à extensão do padrão aos títulos públicos (2000); a lista "Hoje, Taxa DI, LTN…"
  segue sem a ponte.
- Bibliografia: Assaf Neto e Samanez sem anotação de função depois de C2 e C3; a regra de referências pede
  cada item anotado pela função (`02-estrutura.md`, linha "Para continuar aprendendo").
- Visuais (etapa 8, fora): `graf-01` com a barriga invisível na escala verdadeira; alt-texts acima de 125
  caracteres; `graf-02` sem título do embed.
