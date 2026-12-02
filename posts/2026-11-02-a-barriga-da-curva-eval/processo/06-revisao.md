# Etapa 6: Revisão de linha e norma

Executor: subagente `revisor-gramatical` (rodada de avaliação, Fase E; regra fixa em
`evals/editorial/SIMULACAO.md`). Base: corpo de `processo/04-draft-v1.md`, de "# A Barriga da Curva"
(L14) até a bibliografia (L213). As referências L… são desse arquivo. Também lidos: as notas do v1
(L217 a L309), `01-briefing.md` (tensões T1 a T5 e "Atenção para as etapas seguintes"),
`estilo/estilo-autoral.md` (v2.1.0), `antipadroes.md`, `estilo/preferencias-de-edicao.md`.

**Resumo:** 34 itens. **10 `norma`** e **24 `linha`** (20 com ★, que eu aplicaria; 4 sem).

**Medidas do corpo:** cerca de 2.530 palavras. Travessão: nenhum na prosa, quatro na bibliografia (um por
item, 1,6 por mil, abaixo do teto): ficam. Exclamação: nenhuma. Parágrafos acima de 60 palavras: L20 (65),
L52 (61), L96 (62), L102 (84), L104 (71, com o `[VERIFICAR]`), L118 (67), L195 (62); os sete têm proposta de
quebra. Antítese "não é X. É Y.": L36, L48, L160, L195 e L197; as duas do fecho são seguidas (item 30).
Negrito no corpo: nenhum (itens 4, 5, 9 e 22).

**Não mexi em:** estrutura e ordem; números, fatos e os `[VERIFICAR]` (etapa 7); as figuras que o briefing
manda preservar ("régua", "barriga da curva", "bola de neve", "agiota de bairro", "Eis a peça que separa…",
"Fatiar o prazo vira estratégia.", "falam essa língua"); a frase de Einstein (T5); "Nunca expliquei" e
"Esqueci." (T2); os fragmentos de virada ("Sempre.", "E você errou.", "Seis meses de uma taxa anual."), voz
(regra 1); as perguntas retóricas (L38, L199); "Lá fora", "viram comparáveis", "te ajudou", "encaminhe para"
(coloquial encaixado, regra 18); as glosas do rascunho (LCA, PU, Susep, anatocismo, FRC, cupom cambial);
CDB, CDI, Selic, B3 e PUC-Rio sem extenso (uso corrente na série; B3 e PUC-Rio são nomes próprios); DDI, que
a frase já situa ("contratos futuros da B3"); "Taxa DI" com maiúscula (nome oficial da B3); o subtítulo
(T4); as fórmulas e a planilha (forma de exportação: etapa 9).

**Ordem de aplicação na etapa 9:** os itens G entram primeiro. Onde dois itens tocam o mesmo parágrafo, o de
número menor vai antes: 5→6; 12→13; 15→16; 21→22; 29→30.

## Correções que se repetem

**G1.** `norma`
- Atual: «CDI mais spread» e «quando o spread do devedor abre» (L20); «do overnight ao título de dez anos»
  (L96); «cotava-se a taxa over ao mês» (L100).
- Proposto: *spread*, *spread*, *overnight*, *over*.
- Motivo: estrangeirismo não aportuguesado vai em itálico (regra 4); *spread* é o exemplo da própria
  instrução da etapa.

**G2.** `norma`
- Atual: aspas retas em todo o corpo: 'bola de neve' (L42), 'juro sobre juro' (L60), 'mensalizadas' (L100),
  'gregas' (L118), "14% ao ano" (L140), "14%" (L178), "fim-1" (L189, ver item 26), 'taxa nominal' e
  'taxa efetiva' (L199), "Interest Rates" (L211).
- Proposto: aspas curvas, mantido o tipo: ‘bola de neve’, ‘juro sobre juro’, ‘mensalizadas’, ‘gregas’,
  “14% ao ano”, “14%”, ‘taxa nominal’, ‘taxa efetiva’, “Interest Rates”.
- Motivo: regra 4, nunca aspas retas no texto final. Todas têm função (expressão corrente tomada com
  distância, termo mencionado, título de capítulo), então ficam como aspas, não viram itálico.

**G3.** `linha` ★
- Atual: variáveis em redondo na prosa: «C é o capital, M o montante (…), i a taxa por período e t o prazo»
  (L52); «uma taxa instantânea r» (L66); «Com r = ln(1,14)», «vezes t» (L72); «Resta medir t», «t = du/252»
  (L74); «uma parte inteira n e uma fração f» (L78); «Em t = 0, as duas valem C. Em t = 1, as duas valem C
  vezes (1 + i)» (L128).
- Proposto: *C*, *M*, *i*, *t*, *r*, *n*, *f* em itálico na prosa (e *e* no item 7). "du/252" fica como
  está: é a notação da série.
- Motivo: regra 4, itálico em variável (16 de 16 posts). Sem o itálico, "i" e "e" se confundem com palavras
  (ver itens 7 e 8).

**G4.** `norma`
- Atual: «antes do FIDC» (L28); «A Circular BCB nº 2.761» (L102); «a Resolução CMN nº 5.171» (L114); «A ANBIMA
  usa» (L120).
- Proposto: «antes do FIDC (Fundo de Investimento em Direitos Creditórios)»; «A Circular nº 2.761 do Banco
  Central do Brasil (BCB)», o que deixa o «Comunicado BCB nº 7.684» de L104 legível; «a Resolução CMN nº 5.171
  (do Conselho Monetário Nacional)»; «A ANBIMA (Associação Brasileira das Entidades dos Mercados Financeiro e
  de Capitais)».
- Motivo: sigla por extenso na primeira ocorrência (regra 14). FIDC é o tema anunciado do próximo texto e
  volta no fecho (L201); o briefing pede a glosa. BCB, CMN e ANBIMA não são uso corrente para quem está
  "saindo do primeiro período", público do gancho.

## Diff comentado

### Abertura

**¶ L20** «Nos últimos textos desta série…»

**1.** `linha` ★
- Atual: um parágrafo de 65 palavras.
- Proposto: «Nos últimos textos desta série, a mesma conta apareceu várias vezes.» ¶ «Na LCA (Letra de Crédito do
  Agronegócio), para achar a taxa […]. Na debênture, para converter […] quando o *spread* do devedor abre.»
- Motivo: parágrafo acima de ~60 palavras; a primeira frase conclui sozinha e anuncia a enumeração.

**¶ L38** «A régua que o mercado brasileiro adotou…»

**2.** `norma`
- Atual: «qualquer taxa que alguém coloca na sua frente»
- Proposto: «qualquer taxa que alguém coloque na sua frente»
- Motivo: oração adjetiva com antecedente indefinido ("qualquer") pede subjuntivo.

### A versão que se aprende cedo

**¶ L42** «A história costuma ser contada assim…»

**3.** `linha`
- Atual: «a força que uma frase atribuída a Einstein, sem fonte que a sustente, chamaria de oitava maravilha do
  mundo»
- Proposto: «a força que uma frase atribuída a Einstein, sem fonte que a sustente, chama de oitava maravilha do
  mundo»
- Motivo: a frase existe e circula; o condicional sugere uma frase hipotética. Sem ★: o condicional pode ser
  a distância deliberada da ironia (T5).

**¶ L48** «Capitalização não é lei da natureza. É cláusula.»

**4.** `linha` ★
- Atual: «Capitalização não é lei da natureza. É cláusula.»
- Proposto: «**Capitalização não é lei da natureza. É cláusula.**» (só na primeira ocorrência; em L197, a
  repetição fica em redondo ou recebe o mesmo negrito, a critério do autor)
- Motivo: negrito na frase-tese (regra 4). É o refrão da voz técnica (§4.2), e o corpo não tem nenhum
  negrito; "acrescenta negrito" é a segunda edição mais frequente do autor nos posts Notas.

### Três réguas para o mesmo tempo

**¶ L52** «Um regime de capitalização é a regra…»

**5.** `linha` ★
- Atual: «Um regime de capitalização é a regra que diz…»
- Proposto: «Um **regime de capitalização** é a regra que diz…»
- Motivo: negrito no termo-chave na primeira definição (regra 4).

**6.** `linha` ★
- Atual: um parágrafo de 61 palavras.
- Proposto: quebra antes de «Nas três fórmulas abaixo, *C* é o capital…».
- Motivo: parágrafo acima de ~60 palavras; a definição fecha sozinha, e a legenda das variáveis é outro
  movimento.

**¶ L66** «Na capitalização contínua…»

**7.** `norma`
- Atual: «Entra a constante de Euler, e ≈ 2,71828, e uma taxa instantânea r:»
- Proposto: «Entra a constante de Euler (*e* ≈ 2,71828) e uma taxa instantânea, *r*:»
- Motivo: ambiguidade em voz alta: a variável "e" entre vírgulas, seguida da conjunção "e", lê-se como
  "Euler, e, e uma taxa". O parêntese isola a glosa (regra 3). O nome da constante vai para a etapa 7 (ver
  "Cruzamento").

**¶ L72** «A segunda igualdade importa…»

**8.** `norma`
- Atual: «Quem aplica e elevado a 0,14 vezes t, usando o número cotado como se fosse taxa instantânea, está
  calculando 15,03% ao ano sem perceber.»
- Proposto: «Quem eleva *e* a 0,14 vezes *t*, usando o número cotado como se fosse taxa instantânea, está
  calculando 15,03% ao ano sem perceber.»
- Motivo: ambiguidade sintática. Num texto sobre aplicação financeira, "Quem aplica" lê-se "quem investe", e
  "aplica e elevado" soa como dois verbos coordenados. "Eleva *e* a" diz a conta sem duplo sentido.

### O prazo quebrado

**¶ L78** «Quando o prazo tem uma parte inteira…»

**9.** `linha` ★
- Atual: «A convenção linear, ou mista, compõe […]. A convenção exponencial compõe tudo:»
- Proposto: «A **convenção linear**, ou mista, compõe […]. A **convenção exponencial** compõe tudo:»
- Motivo: termo-chave na primeira definição (regra 4); os dois nomes voltam na bibliografia (L207) e são os
  que o leitor vai procurar no livro.

**¶ L86** «Até aqui, é o segundo capítulo…»

**10.** `linha` ★
- Atual: «Até aqui, é o segundo capítulo de qualquer livro de matemática financeira. O interessante começa quando
  se pergunta por que cada mercado escolheu a sua régua.»
- Proposto: «Até aqui, é o segundo capítulo de qualquer livro de matemática financeira.»
- Motivo: teaser de anúncio ("O interessante começa…" é o exemplo literal de `antipadroes.md`). O H2
  seguinte, «Quem escolhe a régua, e por quê», já faz a pergunta; a frase que fica funciona como virada.

### Quem escolhe a régua, e por quê

**¶ L96** «No regime composto, o fatiamento não muda nada…»

**11.** `linha` ★
- Atual: um parágrafo de 62 palavras.
- Proposto: quebra antes de «É essa propriedade que permite montar uma curva de juros inteira […] sem que um
  prazo contradiga o outro.»
- Motivo: parágrafo acima de ~60 palavras. A última frase é a conclusão da seção e a ponte para o fecho
  (L195); sozinha, ganha peso.

**¶ L102** «A Circular BCB nº 2.761…»

**12.** `linha` ★
- Atual: um parágrafo de 84 palavras (o maior do texto).
- Proposto: quebra depois de «…com base em 252 dias úteis.»; Garcia abre o parágrafo seguinte («Num texto da
  época, o economista Márcio Garcia…»).
- Motivo: parágrafo acima de ~60 palavras; a regra e o efeito colateral são dois movimentos. «Quarenta
  pontos-base de diferença que pareciam volatilidade e eram só calendário.» fica fechando o segundo; se o
  autor quiser, vai sozinha (regra 1).

**¶ L104** «Em julho de 2000, o Comunicado BCB nº 7.684…»

**13.** `linha` ★
- Atual: um parágrafo de 71 palavras (cerca de 55 sem o `[VERIFICAR]`).
- Proposto: quebra antes de «Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria
  das debêntures falam essa língua.»
- Motivo: a frase conclui a seção e fecha melhor sozinha, como virada.

**14.** `linha`
- Atual: «Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB…»
- Proposto: «Hoje, Taxa DI, títulos públicos (LTN, NTN-B, LFT), contrato futuro de DI, CDB…»
- Motivo: três siglas seguidas sem glosa (regra 14). Sem ★: são nomes de produto citados como lista, não
  termos centrais; a glosa completa de cada um quebraria a enumeração.

### Onde o linear sobrevive

**¶ L110** «No cupom cambial…»

**15.** `norma`
- Atual: «No cupom cambial, a taxa de juro em dólar negociada no Brasil, os contratos futuros da B3 (DDI) e o FRC,
  sua operação a termo, são cotados…»
- Proposto: «No cupom cambial (a taxa de juro em dólar negociada no Brasil), os contratos futuros da B3 (DDI) e o
  FRC (sua operação a termo) são cotados…»
- Motivo: ambiguidade sintática. Com as glosas entre vírgulas, «a taxa de juro em dólar negociada no Brasil»
  lê-se como primeiro item de uma enumeração, e o sujeito de «são cotados» fica indefinido. Glosa vai em
  parêntese (regras 3 e 14).

**16.** `linha` ★
- Atual: «onde depósitos de curto prazo sempre foram rateados de forma proporcional ao tempo»
- Proposto: «onde o juro de depósitos de curto prazo sempre foi calculado de forma proporcional ao tempo»
- Motivo: clareza. O que se rateia pelo tempo é o juro, não o depósito.

**¶ L114** «E há um caso recente, aqui mesmo…»

**17.** `norma`
- Atual: «(art. 406 do Código Civil). O art. 6º manda acumulá-la em juros simples…»
- Proposto: «(art. 406 do Código Civil). O art. 6º da resolução manda acumulá-la em juros simples…»
- Motivo: ambiguidade de referência: logo depois de "do Código Civil", «O art. 6º» lê-se como artigo do
  Código.

### E o contínuo

**¶ L118** «A régua contínua é a dos modelos…»

**18.** `linha` ★
- Atual: um parágrafo de 67 palavras.
- Proposto: quebra antes de «A Susep (Superintendência de Seguros Privados), por exemplo, estima…».
- Motivo: parágrafo acima de ~60 palavras. Susep e ANBIMA (L120) ficam como dois parágrafos curtos em
  paralelo, contínua × régua local.

**19.** `linha`
- Atual: «no cálculo das ‘gregas’, as sensibilidades do preço de uma opção»
- Proposto: «no cálculo das ‘gregas’ (as sensibilidades do preço de uma opção)»
- Motivo: glosa vai em parêntese (regra 3). Sem ★: no fim da frase, a vírgula não cria ambiguidade.

### A barriga da curva

**¶ L128** «As duas réguas passam pelos mesmos dois pontos…»

**20.** `linha` ★
- Atual: «As duas réguas passam pelos mesmos dois pontos.»
- Proposto: «A reta do juro simples e a curva do composto passam pelos mesmos dois pontos.»
- Motivo: clareza. O parágrafo anterior (L122) fecha em «Nenhuma das três réguas»; "as duas" não diz quais.
  A frase seguinte (L130) já usa "a reta do juro simples", então o termo fica plantado aqui.

**¶ L130** «Entre esses dois pontos…»

**21.** `norma`
- Atual: «quem não fez, pode confiar no desenho»
- Proposto: «quem não fez pode confiar no desenho»
- Motivo: vírgula entre sujeito ("quem não fez", oração subjetiva) e verbo. Não há elipse de verbo que a
  justifique: o verbo "pode" está presente.

**22.** `linha` ★
- Atual: «Para qualquer fração de período, o juro composto rende menos que o simples.»
- Proposto: «**Para qualquer fração de período, o juro composto rende menos que o simples.**»
- Motivo: frase-tese da seção que dá título ao post (regra 4).

**¶ L136** «O contraste com um vizinho…»

**23.** `linha`
- Atual: «O contraste com um vizinho deixa isso concreto.»
- Proposto: «O contraste com o mercado vizinho deixa isso concreto.»
- Motivo: "um vizinho" sozinho não diz vizinho de quê. Sem ★: a frase seguinte resolve.

### A bola de neve demora a rolar

**¶ L156** «A virada, o prazo em que…»

**24.** `norma`
- Atual: «uma taxa na ordem de grandeza de um juro real»
- Proposto: «uma taxa da ordem de grandeza de um juro real»
- Motivo: regência; a locução da norma culta é "da ordem de".

### Três perguntas antes de qualquer taxa

**¶ L166 a L170** as três perguntas

**25.** `linha` ★
- Atual: três parágrafos soltos que começam em minúscula e terminam em ponto e vírgula.
- Proposto: lista:
  «- qual é o regime, linear ou exponencial;
  - qual é a base, 252, 360 ou 365;
  - que dias contam, os úteis ou os corridos.»
- Motivo: no Substack, parágrafo que abre em minúscula parece erro de colagem; em lista, a pontuação do
  rascunho (minúscula, ponto e vírgula, ponto final) fica correta.

**¶ L189** «O "fim-1" da última linha…»

**26.** `linha` ★
- Atual: «O "fim-1" da última linha»
- Proposto: «O `fim-1` da última linha»
- Motivo: é trecho de fórmula da planilha logo acima; em código, o leitor o reconhece como tal. Substitui a
  troca de aspas de G2 neste ponto.

**¶ L191** «A quarta conta é a que mais erra…»

**27.** `linha` ★
- Atual: «A quarta conta é a que mais erra na prática.»
- Proposto: «A quarta conta é a que mais dá erro na prática.»
- Motivo: clareza; quem erra é quem faz a conta, e a frase seguinte (calendário desatualizado) diz isso.

### Fecho

**¶ L193** H2

**28.** `linha` ★
- Atual: «## Fechamento: o expoente que faltava»
- Proposto: «## O expoente que faltava»
- Motivo: rótulo de movimento em H2 (regra 5); o autor tira "Fechamento:" no site.

**¶ L195** «O juro simples ganha do composto…»

**29.** `linha` ★
- Atual: um parágrafo de 62 palavras.
- Proposto: quebra antes da frase sobre 1998 (na forma do item 30).
- Motivo: parágrafo acima de ~60 palavras; a recapitulação do juro e a escolha de 1998 são dois passos.

**30.** `linha` ★
- Atual: «O que o mercado brasileiro escolheu em 1998 não foi a régua que paga mais. Foi a que não se contradiz de
  um prazo para o outro.» seguido de «Capitalização não é lei da natureza. É cláusula.»
- Proposto: «Em 1998, o mercado brasileiro não escolheu a régua que paga mais: escolheu a que não se contradiz de um
  prazo para o outro.» seguido do refrão, sem mudança.
- Motivo: duas antíteses de duas frases seguidas (regra 20: "nunca duas seguidas"). O refrão é a tese e
  fica; a outra vira uma frase com dois-pontos, o articulador da voz (regra 2). Mesmas palavras, sem prosa
  nova. Sobre o "mercado brasileiro escolheu", ver "Problemas que passaram", A.

## Cruzamento com a etapa 7

- Item 7: "constante de Euler" costuma nomear outra constante (γ ≈ 0,5772); para *e* ≈ 2,71828, o nome
  usual é "número de Euler". Fato de nomenclatura, não de norma: fica para o verificador.
- Item 30: a reformulação não muda a afirmação; a Divergência 1 do v1 (motivo da mudança de 1998) segue com a
  etapa 7.
- Os quatro `[VERIFICAR]` (L100, L104, L209, L211) não foram tocados; se a etapa 10 cortar o de L104 com o
  trecho, o item 13 continua valendo.

## Problemas que passaram (sem correção)

**A. Quem escolheu a régua de 1998.** L100 diz «por decisão do regulador, não por gosto acadêmico»; o fecho
(L195) diz «O que o mercado brasileiro escolheu em 1998» e o motivo dado (não se contradizer de um prazo
para o outro) não aparece na seção da virada, que fala da Circular e do efeito do calendário. O leitor que
volta à seção não encontra o argumento do fecho. Pela regra fixa da etapa 5, a ordem e o argumento ficam;
registro para o gate.

**B. Escala dos exemplos.** O texto abre com R$ 1 milhão (L30, L84) e passa a R$ 1.000 na bola de neve
(L152) e nos gráficos, sem aviso. Não atrapalha a conta, mas o leitor pode estranhar a troca.
