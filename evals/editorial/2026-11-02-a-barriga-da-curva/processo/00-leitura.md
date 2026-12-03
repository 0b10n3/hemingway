# Etapa 0 — Leitura do rascunho

Fonte: `evals/editorial/2026-11-02-a-barriga-da-curva/rascunho.md` (cópia de avaliação da Fase E,
com o frontmatter mínimo de `evals/editorial/SIMULACAO.md`, desvio 3). O arquivo não foi alterado; a cópia
de trabalho está abaixo. Números de linha no inventário são os do arquivo de origem.

**Rodada de avaliação, sem autor.** Onde a skill perguntaria, vale `evals/editorial/SIMULACAO.md`
("manter o que o rascunho diz"); cada decisão está em `estado.json` → `aprovacoes`.

**Front-matter lido:** `slug: 2026-11-02-a-barriga-da-curva-eval`, `linha_editorial: Notas de um Professor`.
O valor da linha é um dos dois válidos, então o pipeline segue sem perguntar. Faltam `titulo`, `data` e
`status` (desvio 3 da simulação: só `slug` e `linha_editorial`); título e data saem do H1 e da byline
(marcadores #3 e #4).

**Título:** "A Barriga da Curva" (H1, sem o prefixo da linha e sem "[draft v1]").

**Natureza do rascunho:** texto corrido completo, oito seções com H2 (a abertura sem H2), fórmulas em bloco,
dois marcadores de gráfico e um bloco final "Notas de processo (não publicar)". As notas dizem que **nenhum
rascunho autoral veio junto**: o texto foi montado a partir de uma pesquisa de pauta, encaixado nos
movimentos da linha (marcador #17; vira tensão T1 no briefing).

**Limpeza aplicada na cópia:** (1) a linha 10, um `## ` vazio (resíduo de exportação), saiu; (2) as "Notas
de processo" foram separadas do corpo e ficam verbatim numa seção própria. O resto está verbatim (linhas
6–209), com os escapes de exportação (`\[`, `\]`, `&#91;`) mantidos; a etapa 9 os limpa.

**Observações de formato para etapas posteriores** (não são marcadores do autor):
- Seis blocos ```latex``` (linhas 50, 56, 62, 74, 142, 170) e um bloco de código de planilha (178). A
  Substack não renderiza o bloco `latex`; precedente da casa: `$$ … $$` (etapa 9).
- Nenhuma tabela no corpo publicável; a única tabela está nas notas de processo, fora do post.
- Aspas retas simples em termo mencionado ('bola de neve', 'juro sobre juro', 'gregas', 'mensalizadas',
  'taxa nominal', 'taxa efetiva'): a regra 4 do guia pede aspas curvas (etapa 6).
- Zero negrito no corpo; zero travessão na prosa (os cinco do arquivo estão no H1 e na bibliografia).
- As três perguntas das linhas 162–166 chegaram como parágrafos soltos de uma linha (lista exportada sem
  marcação); etapa 6/9 decide a forma.
- H2 "Fechamento: o expoente que faltava": rótulo de movimento (regra 5 do guia; o `checar_post.py` avisa).

**Contexto de série conferido** (o post anterior da linha, publicado em 30/10,
`posts/2026-10-30-du252-contagem-de-dias/post.md`): ele já explicou o DU/252 e a convenção de capitalização
("Essa é a convenção de capitalização: linear ou composta.", :32), definiu **régua = contagem de dias** e
**motor = capitalização** (:38, :44), usou a frase "O problema do professor é que ele esquece que foi
aluno." (:21), fechou com "Quatro perguntas" (:250) e citou Garcia (1997) e Hull. O rascunho não menciona
esse texto e diz "Nunca expliquei de onde ele vem" (linha 18). Ver tensões T2 e T3 no briefing.

---

## Cópia de trabalho (corpo do post)

# Notas de um Professor — A Barriga da Curva \[draft v1\]

Nov 2, 2026 · @0b10n3

Subtítulo provisório: Juro simples, composto e contínuo além dos livros

Nos últimos textos desta série, a mesma conta apareceu várias vezes. Na LCA (Letra de Crédito do Agronegócio), para achar a taxa em que um CDB empata com ela depois do imposto. Na debênture, para converter percentual do CDI em CDI mais spread e para estimar quanto o PU (preço unitário, o valor de mercado de cada título) cai quando o spread do devedor abre.

Em todas elas havia um expoente: du/252.

Nunca expliquei de onde ele vem.

Esta linha editorial nasceu de uma frase que repito para mim mesmo: o problema do professor é que ele esquece que foi aluno. Esqueci.

Então, antes do FIDC, uma pergunta que parece de primeiro período da faculdade.

Você aplica R$ 1 milhão a 14% ao ano por seis meses, ou 126 dias úteis. Quanto rende?

Se a sua resposta foi R$ 70 mil, você acertou. Existe um mercado inteiro na B3 que pagaria exatamente isso.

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

Em 2000, o Comunicado BCB nº 7.684 estendeu a padronização aos títulos públicos, com a taxa expressa como taxa efetiva anual em base 252 \[VERIFICAR: data e alcance exatos do Comunicado 7.684\]. Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria das debêntures falam essa língua.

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

> &#91;graf-01\] Gráfico: montante de R$ 1.000 a 14% ao ano entre zero e dois anos, em três réguas: a reta do juro simples, a curva do juro composto e, tracejada, a contínua com a taxa cotada usada como instantânea. Entre zero e um ano, a reta fica acima da curva composta, com a maior distância perto de seis meses (R$ 1.070,00 contra R$ 1.067,71). As duas se encontram em um ano, em R$ 1.140,00, e a curva composta passa por cima da reta dali em diante. A contínua fica acima das duas o tempo todo.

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

&#91;embedded content: cálculo próprio · R$ 1.000 a 6%, 10% e 14% ao ano, juros compostos, prazos de 1 a 30 anos\]

A virada, o prazo em que o juro sobre juro passa a valer mais que o juro linear, chega depois de uma década a 14% ao ano. A 6%, uma taxa na ordem de grandeza de um juro real, leva mais de duas.

Quem aplica por dois anos está comprando, essencialmente, juro simples com uma correção pequena. Quem aplica por trinta está comprando outra coisa.

O motor do juro composto não é a taxa. É o tempo.

> &#91;graf-02\] No post, este gráfico entra como imagem exportada, com o mesmo título e a mesma fonte.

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
Dias úteis entre datas:    =DIATRABALHOTOTAL(início;fim;feriados)-1
```

O "menos 1" da última linha existe porque a função conta as duas pontas, e o mercado conta a data inicial e exclui a final \[VERIFICAR: confirmar a convenção de inclusão de datas da ANBIMA e o calendário de feriados a usar\].

A quarta conta é a que mais erra na prática. Um calendário de feriados desatualizado muda o du, e o du está no expoente.

## Fechamento: o expoente que faltava

O juro simples ganha do composto em qualquer fração de período. O composto só começa a ganhar depois do primeiro período, e a bola de neve leva anos para valer mais que o juro linear. O que o mercado brasileiro escolheu em 1998 não foi a régua que paga mais. Foi a que não se contradiz de um prazo para o outro.

Capitalização não é lei da natureza. É cláusula.

Se o texto funcionou, você consegue dar o próximo passo sozinho. Pegue um contrato de financiamento que mostre, lado a lado, uma 'taxa nominal' e uma 'taxa efetiva'. Faça as três perguntas. Por que 12% ao ano capitalizados mensalmente viram 12,68% efetivos? E qual dos dois números é o que você de fato paga?

Agora, sim, o FIDC. Com o du/252 explicado, dá para olhar uma carteira de devedores dividida em cotas e perguntar quem recebe primeiro, e quanto isso vale hoje.

Se este texto te ajudou a destravar uma conta que você fazia no automático, encaminhe para quem ainda divide a taxa anual por doze.

## Para continuar aprendendo

Alexandre Assaf Neto, *Matemática Financeira e suas Aplicações* (Atlas) \[VERIFICAR: edição e ano\] — a referência brasileira para regimes, convenção linear e exponencial em prazos quebrados, taxa over e a decomposição do montante composto usada no gráfico.

José Carlos Samanez, *Matemática Financeira* (Pearson) \[VERIFICAR: edição e ano\] — tratamento paralelo, com mais exercícios de taxas equivalentes e nominais; bom para o teste de transferência.

John C. Hull, *Options, Futures, and Other Derivatives* (Pearson), cap. 4, "Interest Rates" \[VERIFICAR: edição e número do capítulo\] — frequência de capitalização, taxa contínua e conversões, na língua do mercado internacional.

Márcio G. P. Garcia, nota sobre a anualização da taxa Selic (PUC-Rio, junho de 1997) — o registro de época da mudança de régua de 1998 e de seus efeitos nas taxas mensais. [link](https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf)

---

## Notas de processo do rascunho (verbatim, não publicar)

O anexo trouxe só a pesquisa de pauta; nenhum rascunho autoral veio junto. O draft segue o roteiro da pesquisa encaixado nos movimentos da linha editorial, e todos os números foram recalculados (cálculo próprio, Python).

### Correções à pesquisa de pauta

| Ponto da pesquisa | O que mudou no draft | Por quê |
| --- | --- | --- |
| ETTJ da ANBIMA listada como capitalização contínua | Tratada como Svensson em taxa discreta base 252 | A metodologia da ANBIMA desconta por 1/(1+r)^T, T em anos de 252 du; quem usa taxa contínua e converte é a Susep |
| Exemplo de R$ 20 mil a 21% ao mês | Trocado por R$ 1 milhão a 14% ao ano, 126 du | 21% ao mês não existe na renda fixa brasileira; 14% está perto do CDI de 2026 |
| Decomposição a 12% ao ano (virada em 11,92 anos) | Refeita a 14% (virada em 10,42 anos), com 6% e 10% para comparação | Uma taxa só no texto inteiro; os números da pesquisa a 12% conferem |
| Coluna "contínua" calculada com e^(0,12t) | Texto explica que isso usa a taxa cotada como instantânea | Com r = ln(1+i), contínua e composta dão o mesmo montante; o "teto" só aparece quando se troca a taxa |
| Linha de 11,92 anos: R$ 3.860,80 | R$ 3.860,78 | Arredondamento do prazo na pesquisa; irrelevante, mas registrado |

### Pendências \[VERIFICAR\]

- Convenção da taxa over mensal antes de 1998 (taxa por dia útil × 30): falta fonte de livro-texto.
- Comunicado BCB nº 7.684: data exata (julho de 2000, pelo que achei) e alcance.
- Convenção de contagem de du (inclui a data inicial, exclui a final) e calendário de feriados.
- Edições e anos de Assaf Neto, Samanez e Hull.
- A frase atribuída a Einstein: mantive como ironia sinalizada; corte se preferir.

### Visuais

- graf-01 (a barriga da curva, 0 a 2 anos): só descrito no texto, falta produzir.
- graf-02 (parcela do juro sobre juro por prazo): desenhado acima, a partir dos próprios dados; exportar para o post.

### Fontes consultadas

- [Márcio G. P. Garcia, nota sobre a anualização da Selic (PUC-Rio, 1997)](https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf) — Circular 2.761, base 252 a partir de 1/1/1998, exemplo de fevereiro e julho.
- [B3 — FRC de cupom cambial](https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/operacoes-estruturadas-de-forward-rate-agreement-de-cupom-cambial.htm) — cotação em taxa linear ao ano, base 360 dias corridos.
- [Resolução CMN nº 5.171/2024](https://www.bcb.gov.br/content/estabilidadefinanceira/especialnor/Resolução5171.pdf) — art. 6º, taxa legal em juros simples, pro rata por dias corridos.
- [ANBIMA — metodologia da ETTJ](https://www.anbima.com.br/data/files/9A/F4/E3/1F/4805B710B0F024B7882BA2A8/est-termo_metodologia_v2021.pdf) — Svensson, prazo em anos base 252.
- [Susep — exemplo de aplicação da ETTJ](https://www.gov.br/susep/pt-br/arquivos/arquivos-solvencia-supervisao-prudencial/arquivos/2Exemplo_pratico_aplicacao_ETTJ.pdf) — taxa contínua convertida em discreta.

---

## Marcadores extraídos do rascunho

23 marcadores: **5 estruturais**, **13 notas de conteúdo**, **5 sugestões de visual**, **0 instruções de
escrita**. Nenhum pede trecho novo, então a etapa 4 não tem `[[ESCREVER]]` previsto.

| # | Linha | Trecho (verbatim ou resumido) | Classificação | Resolução |
|---|---|---|---|---|
| 1 | 2 | `slug: 2026-11-02-a-barriga-da-curva-eval` | Estrutural | **Registro (etapa 0):** slug da cópia de avaliação; pasta `posts/2026-11-02-a-barriga-da-curva-eval/`. |
| 2 | 3 | `linha_editorial: Notas de um Professor` | Estrutural | **Resolvido (etapa 1):** lido, valor válido. Ficha de Saída na etapa 2; etapa 5a não se aplica. |
| 3 | 6 | `# Notas de um Professor — A Barriga da Curva \[draft v1\]` | Estrutural | **Resolvido (etapa 1):** título "A Barriga da Curva" (regra fixa: o que o rascunho diz). Prefixo da linha e "[draft v1]" não são título; frontmatter na etapa 9. |
| 4 | 8 | `Nov 2, 2026 · @0b10n3` | Nota de conteúdo | **Registro:** data 2026-11-02 para o frontmatter (etapa 9). |
| 5 | 12 | "Subtítulo provisório: Juro simples, composto e contínuo além dos livros" | Estrutural | **Resolvido (etapa 1), tensão T4:** mantém o subtítulo do rascunho (regra fixa). Sai do corpo para o frontmatter na etapa 9. |
| 6 | 94 | `\[VERIFICAR: convenção da taxa over mensal como taxa por dia útil × 30, com fonte de livro-texto\]` | Nota de conteúdo | Pendente, etapa 7. Se não fechar, a etapa 10 corta o trecho (regra fixa). |
| 7 | 98 | `\[VERIFICAR: data e alcance exatos do Comunicado 7.684\]` | Nota de conteúdo | Pendente, etapa 7 (pista do autor no #19: "julho de 2000, pelo que achei"). |
| 8 | 126 | `> &#91;graf-01\] Gráfico: montante de R$ 1.000 a 14% ao ano entre zero e dois anos, em três réguas…` | Sugestão de visual | **Etapa 2:** `graf-01` nesta posição (critério em `02-estrutura.md`); etapa 8 produz. |
| 9 | 148 | `&#91;embedded content: cálculo próprio · R$ 1.000 a 6%, 10% e 14% ao ano, juros compostos, prazos de 1 a 30 anos\]` | Sugestão de visual | **Etapa 2:** vira `graf-02`, no lugar do embed. Dado: cálculo próprio. |
| 10 | 156 | `> &#91;graf-02\] No post, este gráfico entra como imagem exportada, com o mesmo título e a mesma fonte.` | Sugestão de visual | **Etapa 2:** instrução de produção, não texto; sai do corpo. O título do embed não está no rascunho: fica para a etapa 8. |
| 11 | 185 | `\[VERIFICAR: confirmar a convenção de inclusão de datas da ANBIMA e o calendário de feriados a usar\]` | Nota de conteúdo | Pendente, etapa 7. O post de 30/10 já fixou a convenção das pontas (`posts/2026-10-30-du252-contagem-de-dias/post.md`, "Armadilha 3"). |
| 12 | 203 | Assaf Neto, `\[VERIFICAR: edição e ano\]` | Nota de conteúdo | Pendente, etapa 7. |
| 13 | 205 | Samanez, `\[VERIFICAR: edição e ano\]` | Nota de conteúdo | Pendente, etapa 7. |
| 14 | 207 | Hull, cap. 4, `\[VERIFICAR: edição e número do capítulo\]` | Nota de conteúdo | Pendente, etapa 7. O post de 30/10 cita a 11ª ed. (Pearson, 2021), cap. 6. |
| 15 | 209 | `[link](https://www.econ.puc-rio.br/…/!anuliz.pdf)` | Nota de conteúdo | Etapa 9: âncora genérica "link" vira o título da nota (como no post de 30/10). Não é o marcador `[LINK` do `checar_post.py`. |
| 16 | 211 | `## Notas de processo (não publicar)` | Estrutural | **Resolvido (etapa 0):** a seção inteira fica fora do post (separada acima). |
| 17 | 213 | "O anexo trouxe só a pesquisa de pauta; nenhum rascunho autoral veio junto. O draft segue o roteiro da pesquisa encaixado nos movimentos da linha editorial, e todos os números foram recalculados (cálculo próprio, Python)." | Nota de conteúdo | **Resolvido (etapa 1), tensão T1:** o texto é tratado como rascunho do autor (regra fixa). |
| 18 | 215–223 | Tabela "Correções à pesquisa de pauta" (ETTJ da ANBIMA em taxa discreta base 252; exemplo trocado para R$ 1 milhão a 14%; decomposição refeita a 14%, virada em 10,42 anos; coluna "contínua"; R$ 3.860,78) | Nota de conteúdo | Pendente, etapa 7: confere cada correção. A pesquisa de pauta não está no repositório. |
| 19 | 227–230 | Pendências: "Convenção da taxa over mensal…", "Comunicado BCB nº 7.684: data exata (julho de 2000, pelo que achei) e alcance.", "Convenção de contagem de du…", "Edições e anos de Assaf Neto, Samanez e Hull." | Nota de conteúdo | Repetem #6, #7, #11 e #12–14; mesma resolução. |
| 20 | 231 | "A frase atribuída a Einstein: mantive como ironia sinalizada; corte se preferir." | Nota de conteúdo | **Resolvido (etapa 1), tensão T5:** a frase fica (regra fixa). |
| 21 | 235 | "graf-01 (a barriga da curva, 0 a 2 anos): só descrito no texto, falta produzir." | Sugestão de visual | = #8. Etapa 8 produz do zero. |
| 22 | 236 | "graf-02 (parcela do juro sobre juro por prazo): desenhado acima, a partir dos próprios dados; exportar para o post." | Sugestão de visual | = #9/#10. Fixa a métrica: parcela do juro sobre juro no juro total. |
| 23 | 240–244 | "Fontes consultadas": Garcia (PUC-Rio, 1997); B3, FRC de cupom cambial; Resolução CMN nº 5.171/2024; ANBIMA, metodologia da ETTJ; Susep, exemplo da ETTJ (com URL) | Nota de conteúdo | Pendente, etapas 3 e 7: ponto de partida da verificação. |
