# Etapa 6: Revisão de linha e norma

**Rodada de avaliação** (Fase E, retrospectiva), sem autor: decisões pela regra fixa de
`evals/editorial/SIMULACAO.md` (aplicar as `norma` e as `linha` com ★).

Base: corpo de `04-draft-v1.md`, de "# Você está contando os dias úteis errado" até "Para ir além"
(L19 a L259). Aviso legal fora (etapa 9). As referências de linha (L…) são do `04-draft-v1.md`.
Também lidos: as notas da etapa 4 ("Para as etapas seguintes"), `estilo/estilo-autoral.md` (v2.1.0),
`voz-syntaxis/references/antipadroes.md` e `estilo/preferencias-de-edicao.md`.

**Resumo:** 32 itens. **9 `norma`**, **23 `linha`** (20 com ★, que eu aplicaria). Problemas de
estrutura e de fato que passaram vão no fim, sem correção.

**Medidas do corpo** (`checar_post.checar` numa cópia do corpo): ~2.330 palavras com código;
travessão na prosa: zero (6 nos rótulos de "Para ir além", 1 num comentário de código). Parágrafos
acima de ~60 palavras: L81 (72), L128 (71), L132 (61), L228 (64), L230 (67), L232 (81); na borda,
L130 (59) e L134 (59). Bloqueante: 1, o `[[ESCREVER]]` de L33 (fica para a etapa 10). Aviso
"exclamação no corpo: 2": falso positivo, são os `!` da URL de Garcia (L256).

Não mexi em: estrutura e ordem; números, datas e código (etapa 7); fórmulas em `$$`, blocos de
código e placeholders (os dois alt-texts cabem em 125 caracteres); os negritos do autor; as glosas
em parêntese, inclusive a da intervenção 7 da etapa 4 (11 palavras, o autor mantém glosa); os
fragmentos de virada ("Faltaram três.", "Quase.", "São duas."); as perguntas retóricas; a antítese
do refrão (L29) e a virada de L77; "Agora a parte que eu acho mais bonita." (teaser isolado, voz);
"Lembra do…?" (L158) e "te poupou" (L247), coloquialismo encaixado (regra 18); o CTA, verbatim do
autor.

## Diff comentado

### Transversal

**1.** `norma`
- Atual: aspas retas (`"…"`) na prosa e nos títulos: L21, L29, L35 (H2), L39, L41, L44, L59, L69,
  L75, L79, L87, L119, L121, L132, L134, L158, L222 (fora do código), L254, L255, L258.
- Proposto: aspas curvas (“…”), mantendo as duplas que o autor escolheu.
- Motivo: regra 4, "nunca aspas retas no texto final". Ficam retas só dentro de bloco de código e
  de código inline (`inclusive="left"`, `Calendar.load("ANBIMA")`). Dupla ou simples em termo
  tomado com distância ("pacote", "perder", "oficiais") é escolha do autor e não entra aqui.

### Abertura

**¶ L25** «Uma LTN (Letra do Tesouro Nacional…»

**2.** `linha` ★
- Atual: «(Letra do Tesouro Nacional, o título público prefixado)»
- Proposto: «(Letra do Tesouro Nacional, título público prefixado)»
- Motivo: o artigo definido faz a LTN parecer o único prefixado; a NTN-F também é, e aparece na
  bibliografia (L253). A glosa é da etapa 4, não do autor.

### "12% ao ano" de quê?

**¶ L41-42** (lista das duas perguntas)

**3.** `linha` ★
- Atual: «Essa é a convenção de contagem de dias (*day count*).» / «Essa é a convenção de capitalização:
  linear ou composta.»
- Proposto: «Essa é a **convenção de contagem de dias** (*day count*).» / «Essa é a **convenção de
  capitalização**: linear ou composta.»
- Motivo: termo-chave na primeira definição leva negrito (regra 4). São os dois conceitos que o
  texto inteiro separa; régua e motor, na seção seguinte, já estão em negrito.

### A régua e o motor

**¶ L65** «E, para um título prefixado que paga um valor de face VF…»

**4.** `norma`
- Atual: «o preço unitário hoje é:»
- Proposto: «o preço unitário (PU) hoje é:»
- Motivo: sigla por extenso na primeira ocorrência. "PU" aparece na fórmula logo abaixo e de novo
  em L115 sem nunca ter sido ligado a "preço unitário".

**5.** `linha` ★
- Atual: «100.000 pontos num contrato de DI1»
- Proposto: «100.000 pontos num contrato futuro de DI, o DI1»
- Motivo: "DI1" surge sem ligação com o "futuro de DI" de L61; o leitor júnior não sabe que é o
  código do mesmo contrato.

### Por que o relógio para no sábado

A seção tem quatro antíteses corretivas: L73, L77, L79 e L83 (a de L83 é inline). Teto da regra
20: cerca de uma por seção, nunca duas seguidas. L77 é a virada e fica; L83 fica (é inline).

**¶ L73** «A explicação que mais me ajudou…»

**6.** `linha`
- Atual: «A explicação que mais me ajudou não está em nenhuma fórmula. Está no próprio DI.»
- Proposto: «A explicação que mais me ajudou está no próprio DI, não numa fórmula.»
- Motivo: tira uma antítese da série. Sem ★: abre a seção com força e é do autor; o item 8 já
  resolve a sequência.

**¶ L75** «A taxa DI é a média dos empréstimos…»

**7.** `norma`
- Atual: «A taxa DI é a média dos empréstimos entre bancos»
- Proposto: «A taxa DI (de Depósito Interfinanceiro) é a média dos empréstimos entre bancos»
- Motivo: sigla por extenso; DI é termo central. A primeira ocorrência é a lista entre parênteses
  de L61, onde o extenso criaria parêntese dentro de parêntese; aqui é onde o texto define a taxa.

**¶ L79** «Em outras palavras…»

**8.** `linha` ★
- Atual: «no mercado brasileiro, o "dia" financeiro não tem 24 horas. Ele é o intervalo entre duas
  liquidações.»
- Proposto: «no mercado brasileiro, o “dia” financeiro é o intervalo entre duas liquidações, não um
  período de 24 horas.»
- Motivo: segunda antítese "não é X. É Y." seguida (L77, L79). Numa frase só, o contraste fica e a
  cadência quebra.

**¶ L81** «E de onde vem o 252?…» (72 palavras)

**9.** `linha` ★
- Atual: um parágrafo só.
- Proposto: «E de onde vem o 252? De uma decisão do Banco Central.» ¶ «Até 1997, a Selic era expressa
  como taxa ao mês […] A B3 descreve essa base como um ano de 12 meses de 21 dias úteis.»
- Motivo: parágrafo acima de ~60 palavras; a pergunta com resposta fecha sozinha.

**¶ L87** «É daí que vem a LTN do começo do texto…»

**10.** `linha` ★
- Atual: «É daí que vem a LTN do começo do texto.»
- Proposto: «É isso que explica a LTN do começo do texto.»
- Motivo: o que vem do 252 é o rendimento de 11,85%, não a LTN.

### Quanto custa a régua errada

**¶ L104** «Num CDB de R$ 100 mil…»

**11.** `linha` ★
- Atual: «uma divergência entre R$ 96,9 mil e R$ 218,2 mil na marcação, em dois meses.»
- Proposto: «uma divergência entre R$ 96,9 mil e R$ 218,2 mil na marcação a mercado, em dois meses.»
- Motivo: clareza; "marcação" sozinha é jargão de mesa.

### ANBIMA ou B3? Duas perguntas diferentes

**¶ L115** (nota de rigor)

**12.** `norma`
- Atual: «que cada emissor e a própria ANBIMA aplicam»
- Proposto: «que cada emissor e a própria ANBIMA (Associação Brasileira das Entidades dos Mercados
  Financeiro e de Capitais) aplicam»
- Motivo: sigla por extenso na primeira ocorrência na prosa (o alt-text de L85 não conta); ANBIMA
  é central na seção seguinte. Se o autor preferir o extenso onde o calendário entra, vai em L119
  ("o da ANBIMA (…) e o da B3").

**¶ L123** «**Calendário ANBIMA** responde…»

**13.** `norma`
- Atual: «Pela Resolução CMN nº 4.880/2020»
- Proposto: «Pela Resolução nº 4.880/2020 do CMN (Conselho Monetário Nacional)»
- Motivo: sigla por extenso na primeira ocorrência. As menções seguintes ("Resolução CMN 4.880",
  L132 e L207) ficam.

**¶ L128** «**1. Feriados de São Paulo (até 2021).**…» (71 palavras)

**14.** `linha` ★
- Proposto: quebra antes de «A partir de 2022, a B3 passou a funcionar…»
- Motivo: parágrafo acima de ~60 palavras; a virada é a mudança de 2022.

**15.** `linha`
- Atual: «Nesses dias, o juro corria normalmente no resto do país, mas a bolsa estava parada.»
- Proposto: «Nesses dias, o juro corria normalmente, mas a bolsa estava parada.»
- Motivo: "no resto do país" sugere que o juro não corria em São Paulo, e o calendário ANBIMA
  ignora feriado estadual e municipal (L123). Sem ★: pode ser intenção do autor (agências
  fechadas na cidade); passa à etapa 7.

**¶ L130** «**2. Fim de ano (todo ano).**…» (59 palavras)

**16.** `linha` ★
- Proposto: quebra antes de «No calendário ANBIMA, os dois são dias úteis…»
- Motivo: na borda do teto; separa o lado B3 do lado ANBIMA, como o item 1 depois do item 14.

**¶ L132** «A própria B3 faz essa separação…» (61 palavras)

**17.** `linha` ★
- Atual: «no contrato de futuro de DI»
- Proposto: «no contrato futuro de DI»
- Motivo: nome do contrato; é a forma de L61 e da bibliografia (L255).

**18.** `linha` ★
- Atual: «o ajuste acumula mais de uma Taxa DI»
- Proposto: «o ajuste acumula mais de uma taxa DI»
- Motivo: L75 e L130 escrevem "taxa DI" em minúscula; a maiúscula da especificação não vem entre
  aspas aqui.

**19.** `linha` ★
- Proposto: quebra antes de «Ou seja: até a bolsa usa o calendário bancário para contar juros.»
- Motivo: parágrafo acima de ~60 palavras; a frase que conclui vai sozinha.

### Na prática: Python sem cair em armadilhas

**20.** `linha` ★
- Atual: «## Na prática: Python sem cair em armadilhas»
- Proposto: «## Python sem cair em armadilhas»
- Motivo: prefixo-rótulo no H2 (regra 5); o autor tira "Fechamento:" e encurta subtítulos.

**¶ L145** «**Armadilha 1: dia útil sem feriado.**…»

**21.** `norma`
- Atual: «`numpy.busday_count` só tira sábado e domingo se você não passar a lista de feriados.»
- Proposto: «Sem a lista de feriados, `numpy.busday_count` tira só sábado e domingo.»
- Motivo: ambiguidade sintática. Em voz alta, "só … se você não passar" lê como "somente se você
  não passar", como se, com a lista, a função deixasse de tirar o fim de semana.

**¶ L201** «Se o ambiente não deixa instalar pacotes…»

**22.** `norma`
- Atual: «além da stack de dados»
- Proposto: «além da *stack* de dados»
- Motivo: estrangeirismo não aportuguesado em itálico (regra 4).

### Outros relógios

**¶ L228** «**Lá fora, o juro não descansa.**…» (64 palavras)

**23.** `norma`
- Atual: «Os Treasuries usam Actual/Actual»
- Proposto: «Os *Treasuries* usam Actual/Actual»
- Motivo: estrangeirismo em itálico (regra 4).

**24.** `linha` ★
- Proposto: quebra antes de «O treinamento de DI da B3 resume o contraste numa tabela…»
- Motivo: parágrafo acima de ~60 palavras; a fonte da B3 é outro movimento.

**25.** `linha` ★
- Atual: «base 360 com contagem aproximada 30/360 ou correta dc/360, contra base 252 com du/252.» (e
  «(30/360 e dc/360) e base 252 (du/252)» em L254)
- Proposto: «DC/360» e «DU/252»
- Motivo: o texto escreve "DU/252" e "DC/360" em todo o resto (L50, L61, L109-111, L240); a
  minúscula é a notação do material da B3 e não vem entre aspas.

**¶ L230** «**Dois relógios no mesmo prédio.**…» (67 palavras)

**26.** `linha` ★
- Proposto: quebra antes de «Na virada de um fim de semana, os dias corridos andam e os dias úteis não.»
- Motivo: parágrafo acima de ~60 palavras; a consequência fecha sozinha.

**27.** `linha` ★
- Atual: «Isso merece uma nota só para ele.»
- Proposto: «Isso merece uma nota própria.»
- Motivo: "isso" (o descompasso) e "ele" (o cupom cambial?) não têm o mesmo referente. "Nota"
  fica, com o eco da série.

**¶ L232** «**O terceiro relógio: a rolagem.**…» (81 palavras)

**28.** `linha` ★
- Proposto: quebra antes de «Exemplo fresco: em novembro de 2026…»
- Motivo: maior parágrafo do texto; a regra vem antes, o caso depois.

**29.** `linha` ★
- Atual: «Quem planejou rolar na sexta vai encontrar a série já vencida.»
- Proposto: «Quem planejou rolar a posição na sexta vai encontrar a série já vencida.»
- Motivo: no mesmo parágrafo, "rolagem" é a regra que move a data; aqui "rolar" é rolar a
  posição. O complemento desfaz o duplo sentido.

### Antes de perguntar quanto rende

**¶ L236**

**30.** `linha` ★
- Atual: «Se fosse para levar uma única ideia deste texto: antes de perguntar quanto rende, pergunte em
  que régua.»
- Proposto: «**Antes de perguntar quanto rende, pergunte em que régua.**»
- Motivo: fecho-síntese de fórmula (§7.2, citado literalmente em `antipadroes.md`). A frase-tese
  sustenta-se sozinha e leva negrito (regra 4).

**¶ L238**

**31.** `norma`
- Atual: «a qualquer taxa que chegar na sua mesa»
- Proposto: «a qualquer taxa que chegar à sua mesa»
- Motivo: regência; "chegar" pede "a" (crase com "a sua mesa").

### Para ir além

**32.** `linha`
- Atual: os seis rótulos com travessão («**ANBIMA — Metodologias…**», L253-L259), um com vírgula
  (L256, «Márcio G. P. Garcia (PUC-Rio), 30/06/1997.»).
- Proposto: dois-pontos no lugar do travessão («**ANBIMA: Metodologias ANBIMA de Precificação.**»),
  ou deixar.
- Motivo: a etapa 4 apontou os seis travessões. Sem ★: a prosa tem zero, o total fica abaixo do
  teto e o autor mantém travessão nas listas de referência publicadas (a-corda-e-o-arco,
  frequencia-de-capitalizacao).

## Problemas que passaram (sem correção)

- **Marcador pendente (L33):** `[[ESCREVER]]` da memória da abertura. Pela regra da simulação, a
  etapa 10 corta. Sem ele, L31 passa direto ao primeiro H2 e o texto continua de pé, mas a abertura
  perde o pivô pessoal que a etapa 2 previu.
- **Fecho (etapa 5):** não volta à LTN da abertura (regra 10), não tem o "Se o texto funcionou…" com
  exercício nem a costura de série (§4.2, regra 11). A bibliografia se chama "Para ir além", não
  "Para continuar aprendendo" (§4.2; `docs/BACKWARDS_DESIGN.md` §5.7). Já está na lista da etapa 5.
- **Título × abertura (etapa 5):** "(e isso está custando dinheiro)" contra "Ninguém ficou com a
  diferença" (L27). Já está na lista da etapa 5.
- **Para a etapa 7:** L123 (Carnaval e Corpus Christi na Resolução 4.880); L128 (item 15, juro em
  feriado paulista); L232 (vencimento das opções na terceira sexta-feira).
- **Processo:** o `checar_post.py` conta como exclamação o `!` dentro de URL (L256), o que dá um
  aviso falso de regra 6. Não mexi no script.
