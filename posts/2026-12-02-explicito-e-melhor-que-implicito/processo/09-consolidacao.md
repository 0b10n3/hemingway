# Etapa 9: Consolidação

Executor: subagente `revisao-editorial`. Base: corpo de `04-draft-v2.md` (L16 a L185; as referências
L… são desse arquivo). Decisões: `estado.json`, "aprovacoes" (autor, 2026-12-02). Laudos lidos:
`05-critica.md`, `06-revisao.md`, `07-verificacao.md`, `graficos.md`, `02-estrutura.md` e a resposta
do autor ao bloqueante da 5a (`_revisoes/2026-12-02_…_quant.md`). A consolidação aplicou texto dos
laudos e não escreveu prosa nova. A única peça acrescentada é o aviso legal de `docs/AVISO_LEGAL.md`,
depois de `* * *`.

## O que foi aplicado

**`06-revisao.md`, 16 `norma`:** G1 (itálico em *skill*, *skills*, *hard skills*, *soft skills*,
*backoffice*, *advisor*, *dashboard*), G2 (aspas curvas em todo o corpo), G3 ("onde" → "em que" em L36,
L67, L69, L75), 1 (já estava no v2, nada a aplicar), 3, 5 ("frente às", a primeira forma proposta), 6,
9, 11 (H2 sem a vírgula: "Ter ou não ter não pode ser uma questão"), 12, 13 (a primeira forma proposta,
"sem que exista a vaga de próximo nível"), 19, 22 (absorvido pela T1.7), 28, 39, 40.

**`06-revisao.md`, 29 `linha`:** as 28 com ★ (7, 10, 15, 17, 18, 20, 21, 23, 24, 26, 27, 29, 30, 32,
33, 34, 35, 36, 37, 38, 41, 42, 43, 44, 47, 48, 49, 50) e o item 46, ★ condicional satisfeita: o
laudo diz que ele passa a ★ com o item 44 ou com T1.4 e T1.8, e os três entraram. O item 49 já tinha
★. O item 23 entrou pela T1.7; o 24, pelo texto da C4 ("retiveram"), que é o mesmo. No item 26, a
forma com o bloco T1 aceito: "No estudo,".

**Tensão T1, bloco inteiro:** T1.1 (Yang, Niven e Johnson, 2019), T1.2 (forma "com T1.1"), T1.3, T1.4,
T1.5, T1.6, T1.7 e T1.8.

**`07-verificacao.md`:** C1, C2, C3, C4, C5 e C7, com o texto exato do laudo.

**Ordem:** G primeiro; depois por número, nas cadeias indicadas pelo laudo: 27→28→29; 35→36→37;
40→41→42→43; 44→46; 47→48→49.

## Fusões (duas correções aceitas no mesmo trecho)

| Trecho | Correções | Resultado | Redação própria? |
|---|---|---|---|
| L93 | T1.1 + item 18 | "…sobre o tema (a revisão de Yang, Niven e Johnson, de 2019, reúne 40 anos de pesquisa), isso tem nome claro: **platô hierárquico**, o ponto em que…" | Não. O laudo manda somar. |
| L95 | T1.2 × C7 | "Boa parte dos estudos dessa revisão associa o platô a menor satisfação e maior intenção de pedir as contas. No desempenho, os achados são mistos." O sujeito vem da T1.2; o corte de "pior desempenho" e a frase nova vêm da C7. | Não. As duas mexem em partes diferentes da frase. |
| L105 | T1.7 × C4 (absorvem os itens 22, 23 e 24) | 1ª frase da T1.7 ("Em cinco experimentos publicados em 2010, Jon Maner e Nicole Mead colocaram…"); 2ª e 3ª frases da C4, palavra por palavra. | Não. Uma frase para cada uma. |
| L109 | T1.3 + C5 + item 26 | Parêntese da T1.3 depois de "dados"; "e, com isso," da C5 entre os dois negritos; "No estudo," do item 26 abre a frase dos subordinados, dentro do negrito que já a cobria. | Não. Três pontos diferentes do parágrafo. |
| L117 | C1 × linhas na frase da Sólides | A única `linha` da frase é o item 31 (glosa da Sólides), sem ★ e fora. A C1 entrou sozinha, com o texto exato. | Não houve fusão. |
| L170 (passo 2) | 44 → 46, T1.4, T1.8, G2 | Glosa do SMART, ano de Doran, Locke e Latham no fim; segundo parágrafo do item a partir de "Na prática". | Não. |
| L173 (passo 5) | T1.6, 47 → 48 → 49 | Epton et al. no lugar de "Evidências"; ressalva estendida à 1ª situação; "A primeira conversa pode ser com…"; segundo parágrafo do item a partir de "Se você está". | Não. |

Também se combinaram, sem conflito: G3 + 5 (L36), 6 + 7 + G1 (L40), 9 + 10 (L55), G3 + 13 (L75),
17 + G2 (L89), 19 + 20 (L101), 27 + 28 + 29 (L111), 33 + 34 + G1 + G2 (L141), 35 + 36 + 37 (L155),
39 + 40 + 41 + 42 + 43 (passo 1). Nenhuma fusão pediu redação própria; não há trecho devolvido à etapa 4.

## O que ficou fora, e por quê

- **`linha` sem ★ (8 itens):** 2, 4, 8, 14, 16, 25, 31 e 45. Decisão do autor: as `linha` sem ★ ficam
  fora. O nono item sem ★, o 46, entrou pela condição do laudo (acima).
- **C6:** fora por decisão do autor. "Sem perda de generalidade, como diria a matemática." fica.
- **Nota tipográfica do `06-revisao.md` ("Negrito", último item):** o ponto final fica dentro do negrito
  em L109 e fora em L129, e o laudo pede "um padrão só" na etapa 9. Não é item numerado nem está entre
  as decisões do autor; escolher o padrão é decisão. Ficou como está: pergunta para o gate.

## Consistência entre os entregáveis

- `graf-01`: placeholder logo depois de "No mesmo período, a fatia com processo estruturado de feedback
  caiu de 54% para 44%.", com o alt-text de `graficos.md` (115 caracteres). A frase-âncora não mudou com
  a C1, e "401 profissionais de RH e DP" (C1) bate com o subtítulo e o rodapé da figura. `graficos.md`
  não precisou de ajuste.
- A legenda do `graf-01` fica em `graficos.md`, para o campo de legenda do Substack; o `post.md` leva
  só o placeholder, como no último post com gráfico (`2026-11-23-a-peca-mais-simples`).
- Números do corpo conferem com `07-verificacao.md` (71/65, 54/44, 27 como piso, 31/36, 19 princípios,
  12 a 24 meses, cinco experimentos, 233 pares, anos 1981, 1987, 2002, 2010, 2017, 2019, 2026).
- Frontmatter: `tags` seguem o padrão dos Spoiler (`Spoiler, Carreira, Mercado Financeiro` mais um
  tema); a quarta, "Desenvolvimento Profissional", é proposta da montagem. `resumo` sai da tese revisada
  de `02-estrutura.md`. `assunto_email`, `nota_substack` e `busca_organica` omitidos: não há decisão do
  autor.
- Fluxo Spoiler: o único bloqueante da 5a tem resposta do autor registrada no laudo. Passa.

## Checador

`python3 scripts/checar_post.py 2026-12-02-explicito-e-melhor-que-implicito`: **ok**. Nenhum
bloqueante, nenhum aviso. Saída de colar: o alt-text do `graf-01`. Conferido à parte: nenhuma aspa reta,
nenhuma exclamação e nenhum travessão no corpo; "onde" só com sentido de lugar ou direção. Corpo com
cerca de 2.190 palavras (sem frontmatter, placeholder e aviso legal). Maiores parágrafos: 59 palavras
(L105 e L109 do v2) e 61 no passo 1.

## Para o gate (etapa 10)

1. **Tags:** confirmar a quarta ("Desenvolvimento Profissional").
2. **Negrito e ponto:** escolher um padrão para L109 (ponto dentro) e L129 (ponto fora).
3. **Aviso T1.5 × T1.6:** aceito pelo autor ciente do aviso. Fica registrado: quem conferir Epton et
   al. (passo 5) encontra d = 0,01 para meta com feedback, contra a afirmação do passo 4 (Mento et al.).
4. **Voz (§9), para o autor olhar, sem correção:** L109 segue com quatro negritos em série (item 25
   ficou fora); "centro de custo" sem glosa (item 16 fora); o exemplo SMART do passo 2 segue sem o M
   (item 45 fora; crítica 10 aberta).
5. **Já registrados no `06-revisao.md` e ainda abertos:** problemas A a D ("Problemas que passaram") e
   as críticas 8, 10, 11, 13 e 14, sem decisão registrada.
6. **Achado enterrado:** sem alarme. A tese revisada ("a situação decide para onde o plano aponta")
   está em parágrafo próprio, em "Ação e realismo".
7. **Marketing:** `assunto_email`, `nota_substack` e `busca_organica` ficam para a etapa 9a e o autor.
