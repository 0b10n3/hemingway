---
titulo: A Barriga da Curva
subtitulo: Juro simples, composto e contínuo além dos livros
slug: 2026-11-02-a-barriga-da-curva-eval
data: 2026-11-02
linha_editorial: Notas de um Professor
tags: [Notas de um Professor, Renda Fixa, Matemática Financeira]
status: aprovado
---

Nos últimos textos desta série, a mesma conta apareceu várias vezes.

Na LCA (Letra de Crédito do Agronegócio), para achar a taxa em que um CDB empata com ela depois do imposto. Na debênture, para converter percentual do CDI em CDI mais *spread* e para estimar quanto o PU (preço unitário, o valor de mercado de cada título) cai quando o *spread* do devedor abre.

Em todas elas havia um expoente: du/252.

Expliquei de onde vem o 252, mas não por que ele vai no expoente.

Esta linha editorial nasceu de uma frase que repito para mim mesmo: o problema do professor é que ele esquece que foi aluno. Esqueci.

Então, antes do FIDC (Fundo de Investimento em Direitos Creditórios), uma pergunta que parece de primeiro período da faculdade.

Você aplica R$ 1 milhão a 14% ao ano por seis meses, ou 126 dias úteis. Quanto rende?

Se a sua resposta foi R$ 70 mil, você acertou. Existe um mercado inteiro na B3 que pagaria pelo menos isso.

E você errou. Num CDB prefixado à mesma taxa, o rendimento é de R$ 67.707,83.

A diferença, R$ 2.292,17, não é arredondamento. É a distância entre duas réguas.

A régua que o mercado brasileiro adotou por norma, há quase trinta anos, é justamente a que paga menos em seis meses. Por quê? E o que isso muda na hora de ler qualquer taxa que alguém coloque na sua frente?

## A versão que se aprende cedo

A história costuma ser contada assim. Juro simples é coisa de livro escolar e de agiota de bairro. Juro composto é o regime dos profissionais, a ‘bola de neve’, a força que uma frase atribuída a Einstein, sem fonte que a sustente, chamaria de oitava maravilha do mundo.

Então o composto rende mais. Sempre. E começa a trabalhar desde o primeiro dia.

As duas afirmações são falsas. A primeira, entre zero e um período. A segunda, por mais tempo do que quase todo mundo imagina.

**Capitalização não é lei da natureza. É cláusula.**

## Três réguas para o mesmo tempo

Um **regime de capitalização** é a regra que diz o que acontece com o juro de cada período: se ele fica parado ao lado do capital ou se passa a render junto.

Nas três fórmulas abaixo, *C* é o capital, *M* o montante (capital mais juros), *i* a taxa por período e *t* o prazo medido em períodos da própria taxa.

Na capitalização simples, ou regime linear, o juro incide só sobre o capital inicial. O montante cresce em progressão aritmética, uma reta:

$$ M = C\,(1 + i\,t) $$

Na capitalização composta, ou regime exponencial, o juro de cada período se incorpora ao saldo e passa a render no período seguinte. É o ‘juro sobre juro’, que o Direito chama de anatocismo. O montante cresce em progressão geométrica:

$$ M = C\,(1 + i)^{t} $$

Na capitalização contínua, o juro é reinvestido a cada instante, como se o número de capitalizações por período tendesse ao infinito. Entra a constante de Euler (*e* ≈ 2,71828) e uma taxa instantânea, *r*:

$$ M = C\,e^{r\,t}, \qquad r = \ln(1 + i) $$

A segunda igualdade importa. Com *r* = ln(1,14) = 13,10%, a régua contínua dá exatamente o mesmo montante que 14% compostos. Quem eleva *e* a 0,14 vezes *t*, usando o número cotado como se fosse taxa instantânea, está calculando 15,03% ao ano sem perceber.

Resta medir *t*. No Brasil, para quase toda a renda fixa em reais, *t* = du/252: dias úteis do período sobre um ano convencional de 252 dias úteis. É o expoente dos textos anteriores. Lá fora, o mais comum é contar dias corridos sobre 360 ou 365.

### O prazo quebrado

Quando o prazo tem uma parte inteira *n* e uma fração *f* de período, há duas formas de fechar a conta dentro do regime composto. A **convenção linear**, ou mista, compõe a parte inteira e aplica juro simples na fração. A **convenção exponencial** compõe tudo:

$$ M_{\text{linear}} = C\,(1 + i)^{n}\,(1 + i\,f) \qquad M_{\text{exponencial}} = C\,(1 + i)^{n + f} $$

R$ 1 milhão a 14% ao ano por um ano e meio: R$ 219.800,00 de juros pela convenção linear, R$ 217.186,92 pela exponencial. A fração vale R$ 2.613,08 para um dos lados do contrato.

Até aqui, é o segundo capítulo de qualquer livro de matemática financeira.

## Quem escolhe a régua, e por quê

Cada régua embute uma hipótese. A linear supõe que o juro fica parado até o fim do período. A composta supõe que ele é reinvestido à mesma taxa. Para quem cota juros para muitos prazos ao mesmo tempo, essa diferença não é filosófica.

Volte ao exemplo da abertura. A 14% ao ano no regime linear, quem aplica por seis meses e renova por mais seis termina o ano com um fator de 1,07 × 1,07 = 1,1449. Rendeu 14,49%, contra 14% de quem aplicou direto por um ano, à mesma taxa cotada.

Uma taxa linear única não consegue valer para todos os prazos ao mesmo tempo. Fatiar o prazo vira estratégia.

No regime composto, o fatiamento não muda nada: 1,14 elevado a 0,5, vezes 1,14 elevado a 0,5, dá 1,14. Aplicar por 63 dias úteis e reaplicar por mais 63 gera o mesmo fator que aplicar por 126.

É essa propriedade que permite montar uma curva de juros inteira, do *overnight* ao título de dez anos, sem que um prazo contradiga o outro.

### A virada de 1998

O Brasil chegou a essa régua por decisão do regulador, não por gosto acadêmico. Com a inflação alta, as taxas do mercado de um dia tinham sido ‘mensalizadas’: cotava-se a taxa *over* ao mês.

A Circular nº 2.761 do Banco Central do Brasil (BCB), divulgada em junho de 1997, mudou isso: a partir de 1º de janeiro de 1998, a taxa Selic passou a ser expressa ao ano, com base em 252 dias úteis.

Num texto da época, o economista Márcio Garcia, da PUC-Rio, apontou um efeito colateral curioso. Com a mesma taxa por dia útil, fevereiro de 1998, com 18 dias úteis, renderia 1,42% no mês; julho, com 23, renderia 1,82%. Quarenta pontos-base de diferença que pareciam volatilidade e eram só calendário.

Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria das debêntures falam essa língua.

### Onde o linear sobrevive

O regime linear não morreu. Ele ficou onde resolve melhor o problema de quem cota.

No cupom cambial (a taxa de juro em dólar negociada no Brasil), os contratos futuros da B3 (DDI) e o FRC (sua operação a termo) são cotados em taxa linear ao ano, base 360 dias corridos. É a língua do mercado monetário internacional em dólar, onde o juro de depósitos de curto prazo sempre foi calculado de forma proporcional ao tempo.

Nos títulos do Tesouro americano, o juro acumulado entre dois pagamentos de cupom, o que o comprador paga ao vendedor pelos dias já corridos, também é apropriado de forma linear.

E há um caso recente, aqui mesmo. Em 2024, a Resolução CMN nº 5.171 (do Conselho Monetário Nacional) definiu o cálculo da taxa legal, a taxa de juros de uma dívida civil quando o contrato não fixa juros (art. 406 do Código Civil). O art. 6º da resolução manda acumulá-la em juros simples, com a fração do mês apropriada por dias corridos.

### E o contínuo

A régua contínua é a dos modelos. Ela torna os retornos aditivos no tempo e deixa o cálculo diferencial trabalhar, e por isso aparece no modelo de Black-Scholes-Merton e no cálculo das ‘gregas’, as sensibilidades do preço de uma opção.

A Susep (Superintendência de Seguros Privados), por exemplo, estima sua estrutura a termo pelo modelo de Svensson em taxa contínua e depois converte para a taxa discreta.

A ANBIMA (Associação Brasileira das Entidades dos Mercados Financeiro e de Capitais) usa o mesmo modelo de Svensson para a curva que publica todo dia, mas já na régua local: o fator de desconto é 1 sobre (1 + r) elevado ao prazo em anos de 252 dias úteis.

Nenhuma das três réguas é a certa. Cada uma é a que resolve o problema de quem está cotando.

## A barriga da curva

Eis a peça que separa quem decorou as fórmulas de quem as entende.

A reta do juro simples e a curva do composto passam pelos mesmos dois pontos. Em *t* = 0, as duas valem *C*. Em *t* = 1, as duas valem *C* vezes (1 + *i*): no fim do primeiro período ainda não há juro anterior para render juro.

Entre esses dois pontos, a reta do juro simples é a corda de uma curva convexa. E a corda de uma curva convexa passa por cima dela. **Para qualquer fração de período, o juro composto rende menos que o simples.** Quem fez cálculo reconhece a desigualdade de Bernoulli; quem não fez pode confiar no desenho.

![Gráfico: montante de R$ 1.000 a 14% ao ano entre zero e dois anos, em três réguas: a reta do juro simples, a curva do juro composto e, tracejada, a contínua com a taxa cotada usada como instantânea. Entre zero e um ano, a reta fica acima da curva composta, com a maior distância perto de seis meses (R$ 1.070,00 contra R$ 1.067,71). As duas se encontram em um ano, em R$ 1.140,00, e a curva composta passa por cima da reta dali em diante. A contínua fica acima das duas o tempo todo.](graf-01)

Na prática, isso quer dizer que, com o mesmo número cotado, a régua linear paga mais a quem aplica e cobra mais de quem toma sempre que o prazo é menor que o período da taxa. Seis meses de uma taxa anual. Quinze dias de uma taxa mensal. A fração de mês de uma dívida em atraso.

O contraste com um vizinho deixa isso concreto. Ponha lado a lado um CDB prefixado a 14% ao ano e uma operação cotada a 14% ao ano, linear, base 360. O número na tela é o mesmo. Em seis meses, a operação linear paga mais.

E a base ainda acrescenta uma camada. Num ano civil de 365 dias corridos, 14% ao ano na base 360 rendem 14% × 365/360 = 14,19%. Mesmo em um ano inteiro, o número cotado não é o número recebido.

Por isso a frase “14% ao ano”, sozinha, não diz quanto você vai receber. Ela é a metade de uma cláusula.

## A bola de neve demora a rolar

Depois do primeiro período, o composto passa à frente. A pergunta seguinte é quanto do rendimento é, de fato, juro sobre juro.

O montante composto se decompõe em três camadas: o capital; o juro simples sobre o capital, que cresce em linha reta; e o juro sobre juro, a parte que só existe porque o juro anterior foi reinvestido.

$$ J_{\text{juro sobre juro}} = C\,\left[(1 + i)^{t} - 1 - i\,t\right] $$

Em dois anos a 14% ao ano, R$ 1.000 rendem R$ 299,60. Desses, R$ 280,00 são juro linear. O juro sobre juro responde por R$ 19,60.

![Gráfico: parcela do juro sobre juro no juro total de R$ 1.000 aplicados a 6%, 10% e 14% ao ano, juros compostos, prazos de 1 a 30 anos. Fonte: cálculo próprio.](graf-02)

A virada, o prazo em que o juro sobre juro passa a valer mais que o juro linear, chega depois de uma década a 14% ao ano. A 6%, uma taxa da ordem de grandeza de um juro real, leva mais de duas.

Quem aplica por dois anos está comprando, essencialmente, juro simples com uma correção pequena. Quem aplica por trinta está comprando outra coisa.

O motor do juro composto não é a taxa. É o tempo.

## Três perguntas antes de qualquer taxa

Como nos textos anteriores, quase todo erro de leitura nasce de misturar três perguntas. Aqui, elas são:

- qual é o regime, linear ou exponencial;
- qual é a base, 252, 360 ou 365;
- que dias contam, os úteis ou os corridos.

Com as três respondidas, duas taxas de réguas diferentes viram comparáveis. Basta igualar os fatores do mesmo período:

$$ (1 + i_{252})^{du/252} = 1 + i_{360}\,\frac{dc}{360} $$

Uma operação de 91 dias corridos, que no calendário contém 63 dias úteis, cotada a 14% ao ano linear base 360, tem fator de 1 + 0,14 × 91/360 = 1,035389. Na régua brasileira, isso equivale a 1,035389 elevado a 252/63, menos 1: 14,92% ao ano. O mesmo “14%” virou quase 15%.

Na planilha, as quatro contas que resolvem quase tudo:

```
Fator exponencial 252:     =(1+i)^(du/252)
Fator linear 360:          =1+i*dc/360
Linear 360 → exponencial:  =(1+i_lin*dc/360)^(252/du)-1
Dias úteis entre datas:    =DIATRABALHOTOTAL(início;fim-1;feriados)
```

O `fim-1` da última linha existe porque a função conta as duas pontas, e o mercado conta a data inicial e exclui a final.

A quarta conta é a que mais dá erro na prática. Um calendário de feriados desatualizado muda o du, e o du está no expoente.

## O expoente que faltava

O juro simples ganha do composto em qualquer fração de período. O composto só começa a ganhar depois do primeiro período, e a bola de neve leva anos para valer mais que o juro linear.

A régua que o Brasil fixou em 1998 não é a que paga mais: é a que não se contradiz de um prazo para o outro.

Capitalização não é lei da natureza. É cláusula.

Se o texto funcionou, você consegue dar o próximo passo sozinho. Pegue um contrato de financiamento que mostre, lado a lado, uma ‘taxa nominal’ e uma ‘taxa efetiva’. Faça as três perguntas. Por que 12% ao ano capitalizados mensalmente viram 12,68% efetivos? E qual dos dois números é o que você de fato paga?

Agora, sim, o FIDC. Com o du/252 explicado, dá para olhar uma carteira de devedores dividida em cotas e perguntar quem recebe primeiro, e quanto isso vale hoje.

Se este texto te ajudou a destravar uma conta que você fazia no automático, encaminhe para quem ainda divide a taxa anual por doze.

## Para continuar aprendendo

Alexandre Assaf Neto, *Matemática Financeira e suas Aplicações* (15ª ed., GEN Atlas, 2022).

Carlos Patricio Samanez, *Matemática Financeira* (5ª ed., Pearson, 2010).

John C. Hull, *Options, Futures, and Other Derivatives* (11ª ed., Pearson, 2021), cap. 4, “Interest Rates” — frequência de capitalização, taxa contínua e conversões, na língua do mercado internacional.

Márcio G. P. Garcia, [“Efeitos da anualização da taxa Selic”](https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf) (PUC-Rio, 30 de junho de 1997) — o registro de época da mudança de régua de 1998 e de seus efeitos nas taxas mensais.

* * *

*Os textos publicados na Syntaxis expressam exclusivamente minhas opiniões pessoais, formadas a partir da minha experiência profissional, e não representam a posição de meu empregador atual ou de empregadores anteriores. O conteúdo tem finalidade educacional e informativa: não constitui recomendação de investimento, análise de valores mobiliários ou consultoria financeira.*
