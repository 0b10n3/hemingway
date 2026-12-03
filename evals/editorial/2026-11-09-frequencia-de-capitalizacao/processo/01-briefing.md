# Etapa 1 — Briefing

Rodada de avaliação (Fase E, retrospectiva), sem autor. Toda pergunta que esta etapa faria ao
autor foi respondida pela regra fixa de `evals/editorial/SIMULACAO.md` ("Etapa 1, tensões: manter
o que o rascunho diz"). As respostas estão em "Tensões registradas" e em `estado.json` →
`aprovacoes`.

## Linha editorial

**Notas de um Professor**, lida do frontmatter da cópia de avaliação (M1). Não foi decidida aqui:
o H1 do rascunho já abria com o nome da linha. O tipo, pela tabela de `docs/BACKWARDS_DESIGN.md`
§4.2, é **matemática financeira** (taxa nominal, efetiva e contínua; o limite de Bernoulli), com
um bloco de **modelagem financeira** no fim (a taxa que entra no Black-Scholes). O que muda nos
movimentos:

- o 4 vira "de onde vem a fórmula e qual hipótese ela embute": "De onde vem o e" (o limite, a
  equação dM/dt = jM e a hipótese de que nenhum centavo fica parado). No bloco de modelagem, vira
  "quem usa o modelo, para decidir o quê": "Por que a mesa de opções fala contínuo";
- o 5 vira "onde a intuição comum falha": "Mesma curva, outra etiqueta" (composto efetivo ×
  contínuo, uma identidade) e "Rende todo dia não é render mais" (nominal × efetiva). No bloco de
  modelagem, a passagem de etiqueta: "Onde mora o erro";
- o 8 vira "a conta que o leitor refaz na planilha": "Uma pergunta antes das outras três".

A etapa 5 roda sem validação argumentativa, e a 5a não roda.

## Voz

**Ensaística em registro técnico** (§4.2 do guia), a voz padrão da linha. Sinais no rascunho:

- **tese em refrão de duas frases**, isolada no Mito e repetida literal no fecho: "O contínuo não
  compete com o composto. É o limite dele.";
- gancho por **enigma numérico** (a conta deixada no texto anterior) seguido de **caso datado**
  (Bernoulli, 1683);
- fórmula display anunciada por dois-pontos e glosada depois ("A taxa efetiva, i, é o que de fato
  rendeu no fim do ano:"); conta resolvida até o número final (1,1268; 2,7146; 15,03%; 13,10%;
  R$ 16,72 contra R$ 17,24);
- **vocabulário de série** retomado (motor, régua, corda, linha quebrada) e um termo novo,
  **etiqueta** (o mesmo rendimento cotado em convenções diferentes), que nasce em "Mesma curva,
  outra etiqueta" e vai ao fecho ("A frequência não muda o motor. Muda a etiqueta."); a **escada**
  de Bernoulli como figura central, do H3 ao último H2 ("o topo da escada");
- primeira pessoa só para costurar a série ("deixei uma conta para você", "eu mesmo apresentei",
  "Devo uma correção", "prometi duas vezes"); "você" didático; imperativo que conduz ("Agora
  empurre a pergunta", "Volte à imagem do último texto", "Troque os 100%", "Deixe a TR de lado");
- quadro de perguntas no fim: a quarta pergunta, antes das três do texto anterior;
- humor seco, pontual: "Rende mesmo."; "É o erro da etiqueta, em versão de varejo.";
- fecho técnico: «Se o texto funcionou, você consegue ler sozinho…» + exercício (a poupança) +
  "Para continuar aprendendo".

**Etapa 4:** confere o texto contra `estilo/estilo-autoral.md` §3, §4.2 e §7.2 e contra
`estilo/preferencias-de-edicao.md`, sem reordenar o argumento e sem prosa nova (T4).

## Tese em uma frase

A capitalização contínua não é um regime rival do composto, é o limite dele quando a frequência
cresce sem fim; taxa composta efetiva, nominal com m capitalizações e contínua são etiquetas
diferentes para a mesma curva, e o que muda o dinheiro é ler a etiqueta errada (nominal como
efetiva, efetiva como contínua), não a frequência.

Aforismo do texto: "O contínuo não compete com o composto. É o limite dele." Aparece no Mito e no
fecho, de propósito (§5.4). Variações de apoio: "A B3 não trocou de motor. Trocou de etiqueta.";
"O perigo nunca foi a frequência. É a etiqueta."

## Gancho

**A conta deixada no texto anterior** (enigma numérico): por que 12% ao ano capitalizados
mensalmente viram 12,68% efetivos, e qual dos dois se paga. O rascunho resolve em três parágrafos
("Você paga os 12,68%. Os 12% são só a forma de cotar.") e empurra a pergunta: e se capitalizasse
todo dia? A cada segundo? Aí entra Bernoulli, em 1683, com a taxa mais simples (100% ao ano), e a
promessa de explicar duas coisas: por que o du/252 é caso particular e por que o manual de opções
da B3 usa uma taxa que nenhum CDB cotou.

Pergunta-âncora, explícita: "Se dá para cortar o ano em pedaços cada vez menores, o rendimento
cresce sem limite?"

Gancho e tese são coisas diferentes: o gancho é a conta pendente; a tese é que o contínuo é o
limite do composto, e o risco está na etiqueta.

**Modo de abertura** (`docs/BACKWARDS_DESIGN.md` §4.1): **B, moldura conceitual**, com o caso
histórico como veículo. Não há evento de mercado datado; o movimento 7 é opcional e o 9 absorve a
função: o fecho volta a Bernoulli e Euler ("o topo da escada"), e o quadro de perguntas volta aos
12,68% ("Os 12% nominais com capitalização mensal custam 68 pontos-base a mais do que parecem").

## Continuidade de série

O texto continua "A Corda e o Arco" (`posts/2026-11-02-a-barriga-da-curva/post.md`, aprovado em
02/11). O que o rascunho diz sobre ele, conferido no `post.md`:

- **O gancho bate.** Lá, o exercício do fecho: "Por que 12% ao ano capitalizados mensalmente viram
  12,68% efetivos? E qual dos dois números é o que você de fato paga?" e "Os 12,68% são o fio do
  próximo texto: a frequência de capitalização. […] o rendimento nunca passa dos 15,03% que já
  apareceram aqui." Coerente.
- **"15,03%, o número que apareceu duas vezes no texto anterior"**: lá, na seção dos motores
  ("é calcular 15,03% ao ano sem perceber") e no fio do fecho. Bate.
- **"três motores lado a lado"**: lá, o H2 "Três motores para o mesmo tempo" e "Nenhum dos três
  motores é o certo." Bate. **Ponto para a etapa 5:** o texto anterior já trazia, numa linha, a
  identidade que este texto chama de correção ("Com r = ln(1,14) = 13,10%, o motor contínuo dá
  exatamente o mesmo montante que 14% compostos."). A "correção" é sobre apresentar os três como
  motores distintos, não sobre a conta. A regra fixa mantém o enquadramento (T2).
- **A *over***: lá, "a convenção de mercado para a *over* ao mês multiplica a taxa do dia por 30:
  linear por fora, composta por dentro". O rascunho repete a fórmula da série. Bate.
- **"regime exponencial"**: lá, "Na capitalização composta, ou regime exponencial…" e o
  "Fator exponencial 252" da planilha. O aviso de vocabulário deste texto se apoia nisso. Bate.
- **As três perguntas** (motor, base, dias que contam): lá, "Qual é o motor?", "Qual é a base?",
  "Que dias contam?". Bate.
- **Vocabulário**: régua ("Chamamos essa contagem de régua."), motor, corda e arco, linha quebrada
  ("mais a linha quebrada se aproxima do motor contínuo"). Bate.
- **Bibliografia**: Hull (11ª ed., cap. 4) e Assaf Neto (15ª ed.) estão também na lista do texto
  anterior, com anotação diferente. Dois dos quatro itens se repetem; a etapa 5 avalia.
- **Formato de fórmula**: o `post.md` anterior usa `$$ … $$`; o rascunho usa blocos
  ```` ```latex ````. A etapa 4 converte.
- **Ponte para a frente: o FIDC.** O rascunho diz "que prometi duas vezes" e, na Ficha, "adiado
  lá em uma frase". No repositório, a promessa aparece no `post.md` de 15/10
  (`2026-10-15-renda-fixa-condicoes-variaveis`) e, pelo briefing de 02/11, no du252 ("O próximo
  volta à série de crédito com o FIDC"). O `post.md` de 02/11 não menciona o FIDC: a frase "Agora,
  sim, o FIDC" dos drafts não chegou ao final. A etapa 7 confere contra o texto publicado.

## Briefing de funil (`../../strategy/FUNIL.md` §1 e §5)

- **Segmento:** `#GENZ-GREED`, com `#GENZ-FEAR` junto: o estagiário ou analista júnior de
  tesouraria, mesa de derivativos ou *research* que usa du/252 e DI futuro sem saber por que o
  modelo de opções pede outra taxa. Gancho da promessa: "provar competência rápido" (converter a
  etiqueta e traduzir o DI para r é tarefa cobrada de júnior). A poupança e o "rende todo dia"
  falam também com o leitor pessoa física, que é quem encaminha.
- **Estágio:** topo gratuito (§5).
- **Objetivo do post:** educar e fazer a lista crescer por encaminhamento (CTA do rascunho:
  "encaminhe para quem ainda acha que o contínuo é o juro mais agressivo"). Sem oferta no corpo.
  A etapa 9a não roda nesta avaliação.

## Analogias e movimentos a preservar

Vieram do rascunho, não deste pipeline:

- **A escada de Bernoulli**: degraus que sobem cada vez menos; "Uma escada assim tem um topo."
- **Corda e linha quebrada**: dentro de cada subperíodo o juro corre em linha reta; com m maior,
  cordas mais curtas. Continua o título do texto anterior.
- **Etiqueta**: o mesmo rendimento com número cotado diferente; "Mesma curva, outra etiqueta";
  "A B3 não trocou de motor. Trocou de etiqueta."
- **"Linear por fora, composta por dentro"** (a *over*), da série.
- **"Numa taxa efetiva, a frequência já foi paga."**
- **"O erro da etiqueta, em versão de varejo"** (os 14% lidos como nominais).
- **Os dois lados do balcão**: a tesouraria cota em efetiva 252, a mesa de opções precisa da
  contínua; "O risco mora na passagem de um lado para o outro."
- **A quarta pergunta antes das três.**
- **"No mercado, até a precisão é cláusula."** (eco de "Capitalização não é lei da natureza. É
  cláusula.", do texto anterior).

## Resolução dos marcadores da etapa 0

| # | Marcador | Resolução nesta etapa |
|---|---|---|
| M1 | Front-matter: slug e linha | Resolvido: lidos. Notas de um Professor; slug `2026-11-09-frequencia-de-capitalizacao-eval`. |
| M2 | Título e subtítulo declarados no topo da Ficha | Resolvido pela regra fixa (T1): "Capitalização Contínua vs. Composta" / "O Limite Matemático Que Explica as Duas." vão para o frontmatter na etapa 9. Caixa e ponto final do subtítulo: etapa 6. |
| M3 | Ficha de Saída do rascunho | Vai para a etapa 2, que a confere contra a estrutura. |
| M4–M6 | Pedidos de visual (`graf-02`, `graf-01`, estado das peças) | Etapa 2 decide o tipo pelo critério; etapa 8 produz (fora desta rodada, `SIMULACAO.md` desvio 2). |
| M7 | `[VERIFICAR: ano da edição]` do Maor | Etapa 3 levanta; etapa 7 fecha. Se não fechar, a etapa 10 corta o trecho (regra fixa). |
| M8 | Número da equação no manual da B3 (v26) | Etapa 7. O corpo não cita o número da equação, só a Ficha (não publicar): sem efeito no texto. A etapa 7 confere a fórmula e a citação "taxa de juro exponencial, em regime contínuo". |
| M9 | Seção do Hull, 11ª ed. | Etapa 7. O corpo cita "o capítulo de taxas de juros"; a bibliografia, "cap. 4". O número da seção não aparece no texto. Ponto real para a 7: a paráfrase ("usadas extensivamente") vem da 10ª ed. (O'Reilly), e a bibliografia cita a 11ª. |
| M10 | "Rende todo dia" sem instituição nomeada | Resolvido pela regra fixa (T5): fica genérico. |
| M11 | Título alternativo "Quantas Cordas Cabem num Ano?" | Resolvido pela regra fixa (T1): fica o título declarado. |
| M12 | "Devo uma correção" × aprofundamento | Resolvido pela regra fixa (T2): fica "Devo uma correção". |
| M13 | Profundidade (binômio, Black-Scholes) | Resolvido pela regra fixa (T3): os dois ficam no corpo, como estão. Resolve a decisão 3 do `docs/BACKWARDS_DESIGN.md` §7 só para este post. |
| M14 | Linha pessoal sobre o e na graduação | Resolvido pela regra fixa (T4): não entra. A etapa 4 não abre `[[ESCREVER]]` para ela. |
| M15 | Ajustes à pauta | Resolvido: as seis decisões de fonte e escopo ficam como o rascunho as tomou. A etapa 7 confere as fontes novas (Tesouro, B3 eq. 1.5, Hull 11ª ed.). |
| M16 | Frase sugerida para a nota do Substack | Fora deste pipeline: é peça de distribuição. Registrada em `estado.json` → `pendencias` para `/distribuir`. |
| M17 | Contas conferidas em Python | Etapa 7 recalcula tudo. A conferência rápida desta etapa (abaixo) não achou divergência. |
| M18 | Insumo (só a pauta) e continuidade | Resolvido: continuidade conferida acima. Não há pauta anexa nesta rodada; o texto segue como está. |
| M19 | Fontes consultadas | Ponto de partida das etapas 3 e 7. Não entram no `post.md`. |

## Tensões registradas (perguntas nomeadas) e resposta da regra fixa

Cada tensão seria pergunta própria no gate (etapa 10). Nesta rodada, a regra fixa responde.

- **T1 — Título.** O rascunho declara "Capitalização Contínua vs. Composta", subtítulo "O Limite
  Matemático Que Explica as Duas." (M2); as notas propõem "Quantas Cordas Cabem num Ano?" (M11) e
  lembram os títulos da pauta. Manter o declarado ou trocar? **Regra fixa: manter o declarado.**
  Nota para a etapa 5: o "vs." enquadra os dois como rivais, que é o erro-alvo; o subtítulo desfaz.
- **T2 — Enquadramento do Mito.** "Devo uma correção: dois deles são o mesmo" ou enquadrar como
  aprofundamento (M12)? **Regra fixa: fica "Devo uma correção".**
- **T3 — Profundidade.** A demonstração do teto de 3 pelo binômio e o exemplo de Black-Scholes
  ficam no corpo, encurtam ou vão para nota (M13)? **Regra fixa: ficam no corpo, como estão.**
- **T4 — Linha pessoal sobre o e (M14).** Abre roteiro `[[ESCREVER]]` depois da escada de
  Bernoulli ou o texto segue sem ela? **Regra fixa: segue sem ela.** O rascunho não tem a linha, e
  um roteiro aberto seria cortado na etapa 10 pela mesma regra.
- **T5 — "Rende todo dia" (M10).** Nomear a instituição da propaganda ou deixar genérico?
  **Regra fixa: genérico, como está.**

## Alertas para as etapas seguintes (não são decisões)

- **H2 com rótulo** (regra 5; §7.1 do guia; `docs/BACKWARDS_DESIGN.md` §3): "Fechamento: o topo
  da escada" traz o nome do movimento. "Nominal, frequência, efetiva" é lista de termos, não
  frase-tese. Etapa 6.
- **Aspas** (regra 4): seis pares de aspas simples retas. "conversão exponencial 252" e "taxa de
  juro exponencial, em regime contínuo" são citação da B3 (pedem duplas); "capitalizados
  mensalmente", "mais agressivo", "exponencial" e "rende todo dia" são termo mencionado. Etapa 6;
  aspas curvas no final.
- **Antítese em série** (regra 20: uma por seção, nunca duas seguidas). Contagem preliminar: "Mesma
  curva, outra etiqueta" tem três ("Não é uma aproximação. É uma identidade."; "Não existe uma
  fronteira… Existe uma escada de etiquetas…"; "O que muda é o número cotado, não o motor.");
  "Por que a mesa de opções fala contínuo" tem duas ("A B3 não trocou de motor. Trocou de
  etiqueta."; "É conveniência, não precisão."); no fecho, "A frequência não muda o motor. Muda a
  etiqueta." fecha um parágrafo e o refrão abre o seguinte. Etapa 6.
- **Frase-sinal** (§5.3): "Até aqui, é o capítulo de taxas equivalentes de qualquer livro, com uma
  nota histórica. O interessante começa quando se troca os 100% de Bernoulli por uma taxa
  qualquer." Uma vez, no fim da Anatomia: correto. Dois pontos para a etapa 6: "se troca os 100%"
  (concordância: "se trocam") e o teto de metadiscurso de anúncio (§7.2).
- **Parágrafos** (regra 1): média de cerca de 32 palavras, contra o alvo de ~28; cinco acima de
  60 ("Isso desmonta uma frase comum de propaganda…", "O Manual de Apreçamento…", o item 1 da
  lista das conveniências, "O preço a termo da ação…", "Se o texto funcionou…"), o maior com 85.
  Etapa 6 e `scripts/checar_post.py`.
- **Travessão:** zero na prosa do corpo. **Negrito:** zero (regra 4 não tem cota). **Exclamação:**
  nenhuma.
- **Glosas na primeira ocorrência** (regra 14; §5.1). Glosados: CDB, du/252, CDI e taxa DI, DI1,
  ETFs, Black-Scholes-Merton, taxa a termo, volatilidade, retorno logarítmico, preço de exercício,
  preço a termo, opção de compra, opção de venda, ponto-base, LTN, preço unitário, Selic, TR,
  FIDC, *over* (pelo uso). Sem glosa: B3, ln (o logaritmo natural aparece em r = ln(1 + i) sem
  nome; "LN" só na planilha), binômio de Newton, fatorial, taxa proporcional (definida pelo uso).
  Etapa 6 decide o que o leitor da linha já domina.
- **Distribuidor** (`docs/BACKWARDS_DESIGN.md` §4.3): a Ficha diz "só de passagem, no 'rende todo
  dia'". Nenhuma das três condições do §4.3 se verifica, e a menção tem consequência para o leitor
  (a frequência não acrescenta nada numa taxa efetiva). Etapa 5 confere.
- **Números.** Conferência rápida em Python nesta etapa, todos bateram: 1,01^12 = 1,1268 (68
  pontos-base); a escada 2 / 2,25 / 2,44 / 2,61 / 2,69 / 2,7146 e o degrau diário → por hora de
  0,0036; e^0,14 = 1,1503; ln(1,14) = 13,10%; as cinco taxas equivalentes (13,542%, 13,175%,
  13,106%, 13,103%); R$ 9.342,03, R$ 887,05 e R$ 44,72 (com "diária" = 252 vezes, coerente com a
  lista); a regra de bolso (a distância cai à metade a cada dobra de m: 1,03 → 0,54 → 0,28 →
  0,14 p.p.); 0,05201% e 0,05556% ao dia, 15,02% no ano; 26,21% e 1,2996; preço a termo R$ 114,00
  e R$ 115,03; compra R$ 16,72 e R$ 17,24 (+3,1%); venda R$ 4,18 e R$ 4,44 (−6,0%); 0,45 ponto-base
  e 103 pontos-base; poupança 6,17% e 5,99%; 1683 → 1731, "quase cinquenta anos". A etapa 7
  recalcula tudo e confere as fontes (manual da B3, metodologia do Tesouro, DI1, Lei nº
  12.703/2012, MacTutor, Hull) e os nomes das funções de planilha em português (EFETIVA, NOMINAL,
  LN, EXP, TRUNCAR).
- **Referências** (§5.7): quatro itens, três livros (Maor, Hull, Assaf Neto) e o MacTutor. Dentro
  da regra.
- **Tamanho:** cerca de 2.400 palavras de prosa. Sem pedido de corte.
