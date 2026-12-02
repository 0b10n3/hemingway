# Etapa 4 — Draft v1 (integração, não reescrita)

**Voz:** ensaística em registro técnico (etapa 1). Pela tensão T1 (regra fixa), o rascunho é tratado como
do autor: argumento, ordem e frases ficam como chegaram. Esta etapa faz só as intervenções listadas nas
notas ao final: a montagem de título e visuais pedida em `02-estrutura.md` e os itens `entra no texto` de
`03-pesquisa.md` que corrigem ou completam o que o rascunho já diz. O que a etapa 3 marcou como `contexto
para o autor` (Einstein no Quote Investigator, Súmulas 539 e 541 do STJ, a equação de Cauchy, o contraponto
da curva, a mesma resolução com duas réguas, a década em períodos) **fica fora**. A forma (aspas, antítese,
H2 "Fechamento:", glosa de FIDC, fórmulas em `$$`, escapes de exportação) fica para as etapas 6 e 9.
Mesmo precedente de `2026-12-02-explicito-e-melhor-que-implicito`.

---

# A Barriga da Curva

*Juro simples, composto e contínuo além dos livros*

---

Nos últimos textos desta série, a mesma conta apareceu várias vezes. Na LCA (Letra de Crédito do Agronegócio), para achar a taxa em que um CDB empata com ela depois do imposto. Na debênture, para converter percentual do CDI em CDI mais spread e para estimar quanto o PU (preço unitário, o valor de mercado de cada título) cai quando o spread do devedor abre.

Em todas elas havia um expoente: du/252.

Nunca expliquei de onde ele vem.

Esta linha editorial nasceu de uma frase que repito para mim mesmo: o problema do professor é que ele esquece que foi aluno. Esqueci.

Então, antes do FIDC, uma pergunta que parece de primeiro período da faculdade.

Você aplica R$ 1 milhão a 14% ao ano por seis meses, ou 126 dias úteis. Quanto rende?

Se a sua resposta foi R$ 70 mil, você acertou. Existe um mercado inteiro na B3 que pagaria pelo menos isso.

E você errou. Num CDB prefixado à mesma taxa, o rendimento é de R$ 67.707,83.

A diferença, R$ 2.292,17, não é arredondamento. É a distância entre duas réguas.

A régua que o mercado brasileiro adotou por norma, há quase trinta anos, é justamente a que paga menos em seis meses. Por quê? E o que isso muda na hora de ler qualquer taxa que alguém coloca na sua frente?

## A versão que se aprende cedo

A história costuma ser contada assim. Juro simples é coisa de livro escolar e de agiota de bairro. Juro composto é o regime dos profissionais, a 'bola de neve', a força que uma frase atribuída a Einstein, sem fonte que a sustente, chamaria de oitava maravilha do mundo.

Então o composto rende mais. Sempre. E começa a trabalhar desde o primeiro dia.

As duas afirmações são falsas. A primeira, entre zero e um período. A segunda, por mais tempo do que quase todo mundo imagina.

Capitalização não é lei da natureza. É cláusula.

## Três réguas para o mesmo tempo

Um regime de capitalização é a regra que diz o que acontece com o juro de cada período: se ele fica parado ao lado do capital ou se passa a render junto. Nas três fórmulas abaixo, C é o capital, M o montante (capital mais juros), i a taxa por período e t o prazo medido em períodos da própria taxa.

Na capitalização simples, ou regime linear, o juro incide só sobre o capital inicial. O montante cresce em progressão aritmética, uma reta:

```latex
M = C\,(1 + i\,t)
```

Na capitalização composta, ou regime exponencial, o juro de cada período se incorpora ao saldo e passa a render no período seguinte. É o 'juro sobre juro', que o Direito chama de anatocismo. O montante cresce em progressão geométrica:

```latex
M = C\,(1 + i)^{t}
```

Na capitalização contínua, o juro é reinvestido a cada instante, como se o número de capitalizações por período tendesse ao infinito. Entra a constante de Euler, e ≈ 2,71828, e uma taxa instantânea r:

```latex
M = C\,e^{r\,t}, \qquad r = \ln(1 + i)
```

A segunda igualdade importa. Com r = ln(1,14) = 13,10%, a régua contínua dá exatamente o mesmo montante que 14% compostos. Quem aplica e elevado a 0,14 vezes t, usando o número cotado como se fosse taxa instantânea, está calculando 15,03% ao ano sem perceber.

Resta medir t. No Brasil, para quase toda a renda fixa em reais, t = du/252: dias úteis do período sobre um ano convencional de 252 dias úteis. É o expoente dos textos anteriores. Lá fora, o mais comum é contar dias corridos sobre 360 ou 365.

### O prazo quebrado

Quando o prazo tem uma parte inteira n e uma fração f de período, há duas formas de fechar a conta dentro do regime composto. A convenção linear, ou mista, compõe a parte inteira e aplica juro simples na fração. A convenção exponencial compõe tudo:

```latex
M_{\text{linear}} = C\,(1 + i)^{n}\,(1 + i\,f) \qquad M_{\text{exponencial}} = C\,(1 + i)^{n + f}
```

R$ 1 milhão a 14% ao ano por um ano e meio: R$ 219.800,00 de juros pela convenção linear, R$ 217.186,92 pela exponencial. A fração vale R$ 2.613,08 para um dos lados do contrato.

Até aqui, é o segundo capítulo de qualquer livro de matemática financeira. O interessante começa quando se pergunta por que cada mercado escolheu a sua régua.

## Quem escolhe a régua, e por quê

Cada régua embute uma hipótese. A linear supõe que o juro fica parado até o fim do período. A composta supõe que ele é reinvestido à mesma taxa. Para quem cota juros para muitos prazos ao mesmo tempo, essa diferença não é filosófica.

Volte ao exemplo da abertura. A 14% ao ano no regime linear, quem aplica por seis meses e renova por mais seis termina o ano com um fator de 1,07 × 1,07 = 1,1449. Rendeu 14,49%, contra 14% de quem aplicou direto por um ano, à mesma taxa cotada.

Uma taxa linear única não consegue valer para todos os prazos ao mesmo tempo. Fatiar o prazo vira estratégia.

No regime composto, o fatiamento não muda nada: 1,14 elevado a 0,5, vezes 1,14 elevado a 0,5, dá 1,14. Aplicar por 63 dias úteis e reaplicar por mais 63 gera o mesmo fator que aplicar por 126. É essa propriedade que permite montar uma curva de juros inteira, do overnight ao título de dez anos, sem que um prazo contradiga o outro.

### A virada de 1998

O Brasil chegou a essa régua por decisão do regulador, não por gosto acadêmico. Com a inflação alta, as taxas do mercado de um dia tinham sido 'mensalizadas': cotava-se a taxa over ao mês \[VERIFICAR: convenção da taxa over mensal como taxa por dia útil × 30, com fonte de livro-texto\].

A Circular BCB nº 2.761, divulgada em junho de 1997, mudou isso: a partir de 1º de janeiro de 1998, a taxa Selic passou a ser expressa ao ano, com base em 252 dias úteis. Num texto da época, o economista Márcio Garcia, da PUC-Rio, apontou um efeito colateral curioso. Com a mesma taxa por dia útil, fevereiro de 1998, com 18 dias úteis, renderia 1,42% no mês; julho, com 23, renderia 1,82%. Quarenta pontos-base de diferença que pareciam volatilidade e eram só calendário.

Em julho de 2000, o Comunicado BCB nº 7.684 estendeu a padronização aos títulos públicos, com a taxa expressa como taxa efetiva anual em base 252, exceto nos títulos corrigidos pelo dólar \[VERIFICAR: texto oficial do Comunicado 7.684 (lido só em espelho) e se o Comunicado 7.818, de 31/08/2000, o substituiu\]. Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria das debêntures falam essa língua.

### Onde o linear sobrevive

O regime linear não morreu. Ele ficou onde resolve melhor o problema de quem cota.

No cupom cambial, a taxa de juro em dólar negociada no Brasil, os contratos futuros da B3 (DDI) e o FRC, sua operação a termo, são cotados em taxa linear ao ano, base 360 dias corridos. É a língua do mercado monetário internacional em dólar, onde depósitos de curto prazo sempre foram rateados de forma proporcional ao tempo.

Nos títulos do Tesouro americano, o juro acumulado entre dois pagamentos de cupom, o que o comprador paga ao vendedor pelos dias já corridos, também é apropriado de forma linear.

E há um caso recente, aqui mesmo. Em 2024, a Resolução CMN nº 5.171 definiu o cálculo da taxa legal, a que corrige uma dívida civil quando o contrato não fixa juros (art. 406 do Código Civil). O art. 6º manda acumulá-la em juros simples, com a fração do mês apropriada por dias corridos.

### E o contínuo

A régua contínua é a dos modelos. Ela torna os retornos aditivos no tempo e deixa o cálculo diferencial trabalhar, e por isso aparece no modelo de Black-Scholes-Merton e no cálculo das 'gregas', as sensibilidades do preço de uma opção. A Susep (Superintendência de Seguros Privados), por exemplo, estima sua estrutura a termo pelo modelo de Svensson em taxa contínua e depois converte para a taxa discreta.

A ANBIMA usa o mesmo modelo de Svensson para a curva que publica todo dia, mas já na régua local: o fator de desconto é 1 sobre (1 + r) elevado ao prazo em anos de 252 dias úteis.

Nenhuma das três réguas é a certa. Cada uma é a que resolve o problema de quem está cotando.

## A barriga da curva

Eis a peça que separa quem decorou as fórmulas de quem as entende.

As duas réguas passam pelos mesmos dois pontos. Em t = 0, as duas valem C. Em t = 1, as duas valem C vezes (1 + i): no fim do primeiro período ainda não há juro anterior para render juro.

Entre esses dois pontos, a reta do juro simples é a corda de uma curva convexa. E a corda de uma curva convexa passa por cima dela. Para qualquer fração de período, o juro composto rende menos que o simples. Quem fez cálculo reconhece a desigualdade de Bernoulli; quem não fez, pode confiar no desenho.

![Gráfico: montante de R$ 1.000 a 14% ao ano entre zero e dois anos, em três réguas: a reta do juro simples, a curva do juro composto e, tracejada, a contínua com a taxa cotada usada como instantânea. Entre zero e um ano, a reta fica acima da curva composta, com a maior distância perto de seis meses (R$ 1.070,00 contra R$ 1.067,71). As duas se encontram em um ano, em R$ 1.140,00, e a curva composta passa por cima da reta dali em diante. A contínua fica acima das duas o tempo todo.](graf-01)

Na prática, isso quer dizer que, com o mesmo número cotado, a régua linear paga mais a quem aplica e cobra mais de quem toma sempre que o prazo é menor que o período da taxa. Seis meses de uma taxa anual. Quinze dias de uma taxa mensal. A fração de mês de uma dívida em atraso.

O contraste com um vizinho deixa isso concreto. Ponha lado a lado um CDB prefixado a 14% ao ano e uma operação cotada a 14% ao ano, linear, base 360. O número na tela é o mesmo. Em seis meses, a operação linear paga mais.

E a base ainda acrescenta uma camada. Num ano civil de 365 dias corridos, 14% ao ano na base 360 rendem 14% × 365/360 = 14,19%. Mesmo em um ano inteiro, o número cotado não é o número recebido.

Por isso a frase "14% ao ano", sozinha, não diz quanto você vai receber. Ela é a metade de uma cláusula.

## A bola de neve demora a rolar

Depois do primeiro período, o composto passa à frente. A pergunta seguinte é quanto do rendimento é, de fato, juro sobre juro.

O montante composto se decompõe em três camadas: o capital; o juro simples sobre o capital, que cresce em linha reta; e o juro sobre juro, a parte que só existe porque o juro anterior foi reinvestido.

```latex
J_{\text{juro sobre juro}} = C\,\left[(1 + i)^{t} - 1 - i\,t\right]
```

Em dois anos a 14% ao ano, R$ 1.000 rendem R$ 299,60. Desses, R$ 280,00 são juro linear. O juro sobre juro responde por R$ 19,60.

![Gráfico: parcela do juro sobre juro no juro total de R$ 1.000 aplicados a 6%, 10% e 14% ao ano, juros compostos, prazos de 1 a 30 anos. Fonte: cálculo próprio.](graf-02)

A virada, o prazo em que o juro sobre juro passa a valer mais que o juro linear, chega depois de uma década a 14% ao ano. A 6%, uma taxa na ordem de grandeza de um juro real, leva mais de duas.

Quem aplica por dois anos está comprando, essencialmente, juro simples com uma correção pequena. Quem aplica por trinta está comprando outra coisa.

O motor do juro composto não é a taxa. É o tempo.

## Três perguntas antes de qualquer taxa

Como nos textos anteriores, quase todo erro de leitura nasce de misturar três perguntas. Aqui, elas são:

qual é o regime, linear ou exponencial;

qual é a base, 252, 360 ou 365;

que dias contam, os úteis ou os corridos.

Com as três respondidas, duas taxas de réguas diferentes viram comparáveis. Basta igualar os fatores do mesmo período:

```latex
(1 + i_{252})^{du/252} = 1 + i_{360}\,\frac{dc}{360}
```

Uma operação de 91 dias corridos, que no calendário contém 63 dias úteis, cotada a 14% ao ano linear base 360, tem fator de 1 + 0,14 × 91/360 = 1,035389. Na régua brasileira, isso equivale a 1,035389 elevado a 252/63, menos 1: 14,92% ao ano. O mesmo "14%" virou quase 15%.

Na planilha, as quatro contas que resolvem quase tudo:

```
Fator exponencial 252:     =(1+i)^(du/252)
Fator linear 360:          =1+i*dc/360
Linear 360 → exponencial:  =(1+i_lin*dc/360)^(252/du)-1
Dias úteis entre datas:    =DIATRABALHOTOTAL(início;fim-1;feriados)
```

O "fim-1" da última linha existe porque a função conta as duas pontas, e o mercado conta a data inicial e exclui a final.

A quarta conta é a que mais erra na prática. Um calendário de feriados desatualizado muda o du, e o du está no expoente.

## Fechamento: o expoente que faltava

O juro simples ganha do composto em qualquer fração de período. O composto só começa a ganhar depois do primeiro período, e a bola de neve leva anos para valer mais que o juro linear. O que o mercado brasileiro escolheu em 1998 não foi a régua que paga mais. Foi a que não se contradiz de um prazo para o outro.

Capitalização não é lei da natureza. É cláusula.

Se o texto funcionou, você consegue dar o próximo passo sozinho. Pegue um contrato de financiamento que mostre, lado a lado, uma 'taxa nominal' e uma 'taxa efetiva'. Faça as três perguntas. Por que 12% ao ano capitalizados mensalmente viram 12,68% efetivos? E qual dos dois números é o que você de fato paga?

Agora, sim, o FIDC. Com o du/252 explicado, dá para olhar uma carteira de devedores dividida em cotas e perguntar quem recebe primeiro, e quanto isso vale hoje.

Se este texto te ajudou a destravar uma conta que você fazia no automático, encaminhe para quem ainda divide a taxa anual por doze.

## Para continuar aprendendo

Alexandre Assaf Neto, *Matemática Financeira e suas Aplicações* (15ª ed., GEN Atlas, 2022) — a referência brasileira para regimes, convenção linear e exponencial em prazos quebrados, taxa over e a decomposição do montante composto usada no gráfico.

José Carlos Samanez, *Matemática Financeira* (Pearson) \[VERIFICAR: edição e ano\] — tratamento paralelo, com mais exercícios de taxas equivalentes e nominais; bom para o teste de transferência.

John C. Hull, *Options, Futures, and Other Derivatives* (11ª ed., Pearson, 2021), cap. 4, "Interest Rates" \[VERIFICAR: número e título do capítulo\] — frequência de capitalização, taxa contínua e conversões, na língua do mercado internacional.

Márcio G. P. Garcia, [“Efeitos da anualização da taxa Selic”](https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf) (PUC-Rio, 30 de junho de 1997) — o registro de época da mudança de régua de 1998 e de seus efeitos nas taxas mensais.

---

## Notas da etapa 4

### Intervenções (todas as mudanças em relação ao corpo de `00-leitura.md`)

| # | Trecho | Origem | Mudança | Tipo |
|---|---|---|---|---|
| 1 | Cabeçalho | Marcadores #3, #4, #5 (etapa 1) | H1 "A Barriga da Curva" sem o prefixo da linha e sem "\[draft v1\]"; "Subtítulo provisório: …" vira o subtítulo em itálico (T4: mesmo texto); a byline sai (a data 2026-11-02 vai ao frontmatter na etapa 9). | montagem |
| 2 | Bloco `> &#91;graf-01\] Gráfico: …` | Marcador #8; `02-estrutura.md` | Vira `![Gráfico: …](graf-01)` no mesmo lugar, com a descrição do rascunho verbatim como alt-text. | visual |
| 3 | `&#91;embedded content: …\]` e `> &#91;graf-02\] No post, …` | Marcadores #9, #10, #22; `02-estrutura.md`, nota 1 | O embed vira `![Gráfico: parcela do juro sobre juro no juro total … Fonte: cálculo próprio.](graf-02)`, no lugar dele (antes de "A virada…"). A nota de produção sai do corpo. Título do gráfico: etapa 8. | visual |
| 4 | "Existe um mercado inteiro na B3 que pagaria exatamente isso." | Etapa 3, Abertura 2 (`entra no texto`); Divergência 2 | "exatamente" → "**pelo menos**". O mercado linear da B3 (cupom cambial) cota em base 360 dias corridos; seis meses com 126 du têm 181 a 184 dc, o que paga R$ 70.388,89 a R$ 71.555,56. "Exatamente" só com 180 dc. A etapa 7 confere a conta. | correção de fato (palavra) |
| 5 | "Em 2000, o Comunicado BCB nº 7.684 estendeu … em base 252 \[VERIFICAR: data e alcance exatos…\]" | Etapa 3, Virada 5 (`entra no texto`); Divergência 4; marcador #7 | "Em 2000" → "Em julho de 2000" (11/07/2000); acrescida a ressalva ", exceto nos títulos corrigidos pelo dólar" (taxa nominal anual neles). O `[VERIFICAR]` continua, reduzido ao que segue aberto: texto oficial (lido só em espelho) e a possível substituição pelo Comunicado 7.818, de 31/08/2000. | correção de fato (data e alcance) |
| 6 | Planilha, linha "Dias úteis entre datas", e a frase do "menos 1" | Etapa 3, Três perguntas 2 (`entra no texto`); Divergência 3; marcador #11 | `=DIATRABALHOTOTAL(início;fim;feriados)-1` → `=DIATRABALHOTOTAL(início;fim-1;feriados)`; na frase, "O "menos 1"" → "O "fim-1"". O −1 fora da função tira um dia a mais quando a data final não é dia útil; `fim-1` conta [início, fim) sempre. A convenção (data inicial inclusive, final exclusive) está no Tesouro Nacional e na B3 (OC 055/2024-PRE), e o calendário é o da ANBIMA: o `[VERIFICAR]` #11 sai. Fica para a etapa 7 conferir que DIATRABALHOTOTAL é o nome em português de NETWORKDAYS (não conferido em página da Microsoft). | correção de fórmula |
| 7 | Assaf Neto "(Atlas) \[VERIFICAR: edição e ano\]" | Etapa 3, Para continuar 2 (`entra no texto`); marcador #12 | "(15ª ed., GEN Atlas, 2022)"; o `[VERIFICAR]` sai. Fonte: catálogo de livraria com ISBN 9786559773237, não a editora; a etapa 7 confere. | fonte (edição e ano) |
| 8 | Hull "(Pearson), cap. 4 … \[VERIFICAR: edição e número do capítulo\]" | Etapa 3, Para continuar 4 (`entra no texto`); marcador #14 | "(11ª ed., Pearson, 2021)" (loja da Pearson, ISBN 9780136939979). O `[VERIFICAR]` continua, reduzido a "número e título do capítulo" (o cap. 4 não foi conferido por sumário). | fonte (edição e ano) |
| 9 | Garcia, "nota sobre a anualização da taxa Selic (PUC-Rio, junho de 1997) … [link](…)" | Etapa 3, Para continuar 1 (`entra no texto`); marcador #15 | Título exato, "Efeitos da anualização da taxa Selic", com o link na âncora do título (sai a âncora "link"), e a data, 30 de junho de 1997. | fonte (título e data) |

**Resumo por tipo:** 3 correções de fato ou fórmula (#4, #5, #6), 3 de fonte na bibliografia (#7, #8, #9),
2 de placeholder de visual (#2, #3), 1 de montagem de cabeçalho (#1). Nenhuma frase de argumento nova; a
única prosa acrescida é a ressalva de seis palavras em #5. Nenhuma outra palavra mudou.

### Itens `entra no texto` sem mudança no texto (a fonte sustenta o que o rascunho já diz)

| Item de `03-pesquisa.md` | Trecho que ele sustenta |
|---|---|
| Abertura 1 (R$ 70.000,00 × R$ 67.707,83; R$ 2.292,17) | enigma da abertura |
| Três réguas 1 (13,10%, 15,03%, R$ 219.800,00 × R$ 217.186,92, R$ 2.613,08) | fórmulas e prazo quebrado |
| Três réguas 2 (B3, Treinamento DI: 252 du no Brasil, 360 dc lá fora) | "Resta medir t." |
| Quem escolhe 1 (1,1449 e 1,14) | fatiamento linear × composto |
| Virada 1 e 2 (Garcia, p. 1–3: "mensalizadas"; fevereiro 1,42% × julho 1,82%, 40 pb; volatilidade "mero fruto da variação do número de dias úteis") | "A virada de 1998" |
| Virada 3 (Circular 2.761, 18/06/1997, art. 4º: a partir de 01.01.98) | "divulgada em junho de 1997… a partir de 1º de janeiro de 1998". A nuance da Circular 2.780 (efeito em 02/01/1998, primeiro dia útil) fica para a etapa 7: a frase reproduz o art. 4º. |
| Linear sobrevive 1, 2, 3 (DDI e FRC linear 360; Treasuries; Resolução CMN 5.171, art. 6º e parágrafo único) | "Onde o linear sobrevive" |
| Contínuo 1 e 2 (Susep, contínua → discreta; ANBIMA, Svensson em 1/(1 + r)^T, base 252) | "E o contínuo" |
| Barriga 1 e 2 (R$ 2,29 em t ≈ 0,505; R$ 1.070,00 × R$ 1.067,71; R$ 1.140,00; 14,19%) | "A barriga da curva" e graf-01 |
| Bola de neve 1 (R$ 299,60 = R$ 280,00 + R$ 19,60; viradas 10,42, 14,02 e 22,39 anos) | "A bola de neve demora a rolar" e graf-02 |
| Três perguntas 1 (1,035389 → 14,92%; 12,68%) | exemplo resolvido e teste de transferência |

### Marcadores da etapa 0

| # | Marcador | Estado na etapa 4 |
|---|---|---|
| 1, 2 | slug, linha editorial | Resolvidos (etapas 0 e 1). |
| 3, 4, 5 | título, byline, subtítulo | Aplicados (intervenção 1). |
| 6 | `[VERIFICAR]` taxa over mensal × 30 | **No texto, sem mudança.** Etapa 3: sem fonte (contexto). Etapa 7 decide; pela regra fixa, a etapa 10 corta o trecho se ficar aberto. |
| 7 | `[VERIFICAR]` Comunicado 7.684 | Data aplicada, marcador reduzido (intervenção 5). Etapa 7. |
| 8, 21 | graf-01 | Placeholder (intervenção 2). Etapa 8 (fora desta rodada). |
| 9, 10, 22 | graf-02 | Placeholder; nota de produção fora (intervenção 3). Etapa 8. |
| 11 | `[VERIFICAR]` pontas e calendário | Resolvido com a correção da planilha (intervenção 6). Etapa 7 confere. |
| 12 | `[VERIFICAR]` Assaf Neto | Resolvido (intervenção 7). Etapa 7 confere. |
| 13 | `[VERIFICAR]` Samanez | **No texto, sem mudança** (edição não encontrada). Etapa 7. |
| 14 | `[VERIFICAR]` Hull | Edição aplicada, marcador reduzido ao capítulo (intervenção 8). Etapa 7. |
| 15 | âncora "link" | Resolvido (intervenção 9). |
| 16, 17, 18, 19, 23 | notas de processo | Fora do draft; servem à etapa 7 (`00-leitura.md`). |
| 20 | Einstein | T5, regra fixa: fica. |

**Marcadores no draft:** 4 `[VERIFICAR]` (#6 e #13 como chegaram; #7 e #14 reduzidos); 2 placeholders de gráfico (`graf-01`, `graf-02`); 0 `[[ESCREVER]]`.

### Instruções de escrita

Nenhuma no rascunho (inventário da etapa 0: 0 instruções de escrita). Nenhuma tensão do briefing foi
resolvida por trecho novo (regra fixa: manter o rascunho). Nenhum `[[ESCREVER]]`.

### Para a etapa 7 (fato, não forma)

- **Divergência 1** (`contexto para o autor`, sem mudança aqui): o fecho atribui a escolha de 1998 a "a que
  não se contradiz de um prazo para o outro"; Garcia (p. 1 e 5) dá outro motivo (volta à cotação anual com
  inflação baixa). Também "O Brasil chegou a essa régua por decisão do regulador, não por gosto acadêmico".
- Linha "Nunca expliquei de onde ele vem" (T2): o post de 30/10 já explicou o DU/252.
- "Hoje, Taxa DI, … CDB … falam essa língua": para CDB, o Caderno de Fórmulas da B3 aceita DC/360 e DC/365
  (etapa 3, contexto).
- O "pelo menos" da intervenção 4 e a ressalva da intervenção 5.

### Checklist de aderência (`estilo/estilo-autoral.md` §9), para as etapas 5 e 6

1. Voz única (ensaística em registro técnico): sim. Primeira pessoa só na costura de série.
2. Parágrafo médio: ~33 palavras (sem fórmulas e blocos de código), acima do alvo de ~28; o maior tem 84
   (o fecho, "O juro simples ganha…"); 7 passam de 60 (abertura sobre a série, definição de regime,
   fatiamento composto, Circular 2.761, Comunicado 7.684, régua contínua, fecho). → etapa 6.
3. Travessão: nenhum na prosa; quatro na bibliografia, um por item. → etapa 6 decide.
4. Negrito: nenhum no corpo (a regra admite na frase-tese e no termo-chave). Aspas retas simples de termo
   ('bola de neve', 'juro sobre juro', 'mensalizadas', 'gregas', 'taxa nominal', 'taxa efetiva') e duplas
   retas ("14% ao ano", "Interest Rates", "menos 1"/"fim-1"). → etapa 6.
5. H2: "Fechamento: o expoente que faltava" é rótulo de movimento. → etapa 6.
6. Exclamação: nenhuma no corpo.
7. Abre em enigma numérico e fecha voltando a 1998 e à tese; o enigma da abertura volta em "Volte ao exemplo
   da abertura". → etapa 5 comenta, se quiser.
8. Glosa: LCA e PU glosados; FIDC sem glosa na primeira ocorrência; B3, ANBIMA, CMN, Selic, DI, DDI, FRC sem
   glosa. → etapa 6.
9. Fonte nomeada: Circular 2.761, Garcia, Comunicado 7.684, Resolução CMN 5.171, Susep, ANBIMA; cálculo
   próprio declarado nos gráficos.
10. Antítese "não é X. É Y.": cinco (abertura, mito, bola de neve, e duas seguidas no fecho, "não foi… Foi…"
    e o refrão). A regra 20 pede "nunca duas seguidas". Tique da §7.2: "O interessante começa quando se
    pergunta…" (teaser). → etapa 6.
11. Resíduo do processo: 4 `[VERIFICAR]` (ver acima); escapes de exportação (`\[`) e blocos `latex` → etapa 9.
