# Etapa 6: Revisão de linha e norma

**Rodada de avaliação (Fase E, retrospectiva), sem autor.** Decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`: entram as `norma` e as `linha` com ★.

Executor: subagente `revisor-gramatical`. Base: corpo de `processo/04-draft-v1.md`, de
"# Capitalização Contínua vs. Composta" (L18) até "Para continuar aprendendo" (L235). As referências
L… são desse arquivo. Também lidos: as notas do v1 (L239 a L308); os alertas de `01-briefing.md`
(L187 a L225); `estilo/estilo-autoral.md` (v2.1.0); `antipadroes.md`; `exemplos-pareados.md`; títulos
e subtítulos dos outros posts em `estilo/corpus/publicados/`. **Não lido:** `estilo/preferencias-de-edicao.md`,
porque é gerado post a post e pode trazer as edições deste post (vazamento).

**Resumo:** 36 itens. **6 `norma`** e **30 `linha`** (25 com ★, que eu aplicaria; 5 sem).

**Vazamento a registrar:** a regra 5 do guia e `exemplos-pareados.md` citam o H2 publicado deste post.
O item 14 coincide com ele; a correção se sustenta sozinha (ver o motivo), mas a coincidência não
conta como acerto independente.

**Não mexi em:** estrutura e ordem; números e fatos (etapa 7); o H1 em caixa alta e o "vs." (o autor
usa caixa alta em títulos: "A Corda e o Arco", "A Peça Mais Simples"); "## Dois motores rivais" (o
H2 do mito nomeia a versão corrente, regra 9); o refrão (L46, L222); os fragmentos "Por que…" e "E
por que…" (L36), "Rende mesmo." (L142), "O cálculo diferencial trabalha." (L167), voz (regra 1); as
perguntas retóricas; o coloquial encaixado ("outro bicho", "coloca direto", "encaminhe para quem",
regra 18); as glosas funcionais de CDI, Selic, ETFs e TR (regra 14 aceita definição funcional); "DI
futuro" sem glosa (a taxa DI está glosada em L142, e o DI1 em L160); "mesa" sem glosa (leitor da
linha Notas); as antíteses de L162 ("A B3 não trocou de motor. Trocou de etiqueta.", vocabulário da
série), L170 e L184, uma por bloco depois dos itens 12, 19 e 32; os travessões da bibliografia
(quatro em ~2.700 palavras, 1,5 por mil, abaixo do teto); "quase exatamente" (L140, L210); os
blocos de planilha; os placeholders `graf-02` e `graf-01` (etapa 8); o item 1 da lista das
conveniências (L166, ~70 palavras): é item de lista, e o item 21 já parte a frase mais longa.

**Ordem de aplicação na etapa 9:** os itens G entram primeiro. Onde dois itens tocam o mesmo trecho,
o de número menor vai antes: 7→8 (o 8 corta a frase que o 7 corrige; se o 8 for recusado, o 7
vale); 18→19; 21→22; 25→26→27; 31→32. O item 13 refina o G1 nas duas citações da B3.

## Correções que se repetem

**G1.** `norma`
- Atual: aspas retas em todo o corpo: «'Capitalizados mensalmente'» (L26); «'mais agressivo'» (L124);
  «'exponencial'», «'conversão exponencial 252'», «'taxa de juro exponencial, em regime contínuo'»
  (L128); «'rende todo dia'» (L142); «"a poupança rende 6% ao ano"» (L224); «"Interest Rates"»
  (L233); «["The number e"]» e «O'Connor» (L235, apóstrofo).
- Proposto: aspas curvas (‘ ’ e “ ”) e apóstrofo curvo (O’Connor).
- Motivo: regra 4, nunca aspas retas no texto final. O tipo (simples ou duplas) fica como está,
  salvo o item 13.

**G2.** `linha` ★
- Atual: variáveis e o número e em redondo na prosa: «A taxa nominal, j, … A frequência de
  capitalização, m, … A taxa efetiva, i,» (L52); «Com j = 12% e m = 12» (L58); «chamaria de e» (L80);
  «## De onde vem o e» (L84); «j», «n», «m/j» (L86); «o teto é e elevado a 0,14», «t», «C», «e
  elevado a (j × t)» (L92); «O e é a base» (L100); «e elevado a (rₙ × Tₙ)» (L162); «e e elevado a
  0,2621» (L166); «e elevado a (−r × T)», «r × M» (L167); «como se fosse r» (L176); «com r = 13,10% e
  a R$ 17,24 com r = 14%» (L180).
- Proposto: *j*, *m*, *i*, *n*, *t*, *C*, *M*, *r*, *T* e *e* em itálico na prosa (as fórmulas em
  `$$` já saem em itálico).
- Motivo: regra 4, itálico em variável. No número *e*, é também leitura: em português, «o teto é e
  elevado», «De onde vem o e» e «e e elevado» se confundem com a conjunção. Os blocos de planilha
  ficam como estão.

## Diff comentado

### Topo

**¶ L20** subtítulo

**1.** `linha` ★
- Atual: «*O Limite Matemático Que Explica as Duas.*»
- Proposto: «O Limite Matemático que Explica as Duas» (ou, em caixa de frase, «O limite matemático que
  explica as duas»)
- Motivo: mesmo na caixa alta de título, o pronome relativo átono fica em minúscula, como «as» na
  própria frase e «de»/«em» nos títulos do autor. O itálico e o ponto não vão para o frontmatter
  (etapa 9); os subtítulos do autor variam no ponto final. A caixa de frase é o que ele usa na
  maioria dos subtítulos recentes; fica como alternativa.

### Abertura

**¶ L36** «A resposta dele explica duas coisas…»

**2.** `norma`
- Atual: «E por que o manual de opções da B3 faz as contas em outra taxa, que nenhum CDB jamais cotou.»
  (L36) … «o regime do mundo real: CDB (Certificado de Depósito Bancário), Tesouro, financiamento.»
  (L40)
- Proposto: «que nenhum CDB (Certificado de Depósito Bancário) jamais cotou.» (L36) … «o regime do
  mundo real: CDB, Tesouro, financiamento.» (L40)
- Motivo: sigla por extenso na primeira ocorrência (regra 14). O CDB aparece em L36, quatro
  parágrafos antes da glosa.

**3.** `linha` ★
- Atual: «o manual de opções da B3 faz as contas»
- Proposto: «o manual de opções da B3 (a bolsa brasileira) faz as contas»
- Motivo: primeira ocorrência de B3, que o texto cita como fonte cinco vezes (regra 14). O leitor da
  série provavelmente conhece; a glosa custa três palavras.

### Nominal, frequência, efetiva

**¶ L48** subtítulo

**4.** `linha`
- Atual: «## Nominal, frequência, efetiva»
- Proposto: «## Três nomes resolvem a conta» (a frase de L50, que pode ficar ou sair)
- Motivo: lista de termos, não frase-tese (regra 5). Sem ★: não é rótulo de movimento, que é o
  caso que o autor corrige no site, e a frase de abertura da seção já faz o papel.

**¶ L58** «Com j = 12% e m = 12…»

**5.** `linha` ★
- Atual: «sai a conta da abertura: 1,01 elevado a 12, 12,68%.»
- Proposto: «sai a conta da abertura: 1,01 elevado a 12 dá 1,1268, ou 12,68%.»
- Motivo: em voz alta, «12, 12,68%» soa como dois números em série. O fator e a taxa são coisas
  diferentes (L26 diz «1,01 elevado a 12, ou 1,1268»).

### A escada de Bernoulli

**¶ L72 e L78** «Bernoulli mostrou, com o binômio de Newton…»; «Os parênteses são todos menores…»

**6.** `linha` ★
- Atual: «com o binômio de Newton» (L72); «e cada fatorial cresce mais rápido» (L78)
- Proposto: «com o binômio de Newton (a regra que expande uma soma elevada a uma potência)»; «e cada
  fatorial (3! = 1 × 2 × 3) cresce mais rápido»
- Motivo: regra 14. A demonstração fica no corpo (T3); sem as duas glosas, o leitor que não lembra
  o binômio nem o «!» perde a conta que o texto diz caber «em uma linha».

**¶ L82** «Até aqui, é o capítulo de taxas equivalentes…»

**7.** `norma`
- Atual: «O interessante começa quando se troca os 100% de Bernoulli»
- Proposto: «O interessante começa quando se trocam os 100% de Bernoulli»
- Motivo: concordância na passiva sintética; o sujeito é «os 100%».

**8.** `linha` ★
- Atual: «Até aqui, é o capítulo de taxas equivalentes de qualquer livro, com uma nota histórica. O
  interessante começa quando se troca os 100% de Bernoulli por uma taxa qualquer.»
- Proposto: «Até aqui, é o capítulo de taxas equivalentes de qualquer livro, com uma nota histórica.»
- Motivo: teaser de anúncio («O interessante começa…», `antipadroes.md`, §7.2). A frase repete o
  que L86 faz logo abaixo do H2 («Troque os 100% por uma taxa nominal qualquer»). A primeira frase
  fica: é ela que marca a passagem do livro para o texto.

### De onde vem o e

**¶ L92** «Para 14% nominais, o teto é…»

**9.** `linha` ★
- Atual: «Para um prazo t qualquer, o montante no limite é C vezes e elevado a (j × t).»
- Proposto: «Para um prazo *t* qualquer, o montante no limite, *M*, é o capital, *C*, vezes *e* elevado
  a (*j* × *t*).»
- Motivo: C e M aparecem sem nome; M entra na fórmula logo abaixo (L97) e volta em L167. O texto
  só falou em «capital de 1» (L66).

### Mesma curva, outra etiqueta

**¶ L104** «Agora a correção que eu devia…»

**10.** `norma`
- Atual: «e reescreva o fator de um prazo qualquer:» (fórmula com «r = ln(1,14)», L107)
- Proposto: «e reescreva o fator de um prazo qualquer com o logaritmo natural (ln, o expoente a que se
  eleva *e* para chegar ao número):»
- Motivo: glosa ausente na primeira ocorrência de termo central (regra 14). O ln é a conversão que
  sustenta a segunda metade do texto (L107, L157, a planilha) e nunca é nomeado na prosa; «LN» só
  aparece no bloco de planilha.

**¶ L122** «Não existe uma fronteira…»

**11.** `linha`
- Atual: «Não existe uma fronteira entre o composto e o contínuo. Existe uma escada de etiquetas para o
  mesmo rendimento, e o contínuo é o topo dela.»
- Proposto: «Entre o composto e o contínuo, o que existe é uma escada de etiquetas para o mesmo
  rendimento, e o contínuo é o topo dela.»
- Motivo: segunda antítese da seção, depois de «Não é uma aproximação. É uma identidade.» (L110),
  acima do teto da regra 20. Sem ★: a frase responde diretamente ao mito («dois motores rivais») e,
  com o item 12, deixa de vir colada a outra.

**¶ L124** «A fama de 'mais agressivo'…»

**12.** `linha` ★
- Atual: «É a conta dos 15,03% do texto anterior. O que muda é o número cotado, não o motor.»
- Proposto: «É a conta dos 15,03% do texto anterior.»
- Motivo: antítese colada à de L122 (duas seguidas, regra 20) e fecho automático de bloco. A mesma
  ideia volta em L162 («A B3 não trocou de motor. Trocou de etiqueta.») e em L220.

### Um aviso de vocabulário

**¶ L128** «No mercado brasileiro, 'exponencial'…»

**13.** `linha` ★
- Atual: «de 'conversão exponencial 252'»; «de 'taxa de juro exponencial, em regime contínuo'»
- Proposto: «de “conversão exponencial 252”»; «de “taxa de juro exponencial, em regime contínuo”»
- Motivo: são citação literal da B3, e citação vai em aspas duplas (regra 4). ‘exponencial’, termo
  mencionado, fica em simples curvas (G1).

### Rende todo dia não é render mais

**¶ L132** subtítulo

**14.** `norma`
- Atual: «## Rende todo dia não é render mais»
- Proposto: «## Render todo dia não é render mais» (ou «## ‘Rende todo dia’ não é render mais»)
- Motivo: o sujeito da frase é uma forma verbal finita («Rende todo dia») sem marca de citação; lido
  sem aspas, falta sujeito a «Rende» e o paralelo com «render mais» quebra. O infinitivo resolve e
  mantém a simetria; as aspas mantêm a referência ao slogan de L142. Ver a nota de vazamento no topo.

**¶ L142** «Isso desmonta uma frase comum de propaganda…»

**15.** `linha` ★
- Atual: um parágrafo de ~75 palavras, de «Isso desmonta» a «já está dentro dos 14%.»
- Proposto: quebrar em três: «Isso desmonta … ‘rende todo dia’. Rende mesmo. O CDI (…) é apurado e
  incorporado a cada dia útil.» ¶ «Mas a taxa DI é divulgada como taxa efetiva ao ano, base 252, e a
  própria B3 registra que a capitalização acontece só em dias úteis.» ¶ «A capitalização diária já
  está dentro dos 14%.»
- Motivo: parágrafo acima de ~60 palavras (regra 1). A virada é o «Mas»; a frase que conclui fica
  sozinha.

**¶ L144** «A 14% ao ano, o fator de cada dia útil…»

**16.** `linha`
- Atual: «o fator de cada dia útil é 1,14 elevado a 1/252: 0,05201% ao dia.»
- Proposto: «o fator de cada dia útil é 1,14 elevado a 1/252, um juro de 0,05201% ao dia.»
- Motivo: o fator é 1,00052; 0,05201% é a taxa. Sem ★: o leitor entende, e o texto usa o mesmo atalho
  em outros pontos.

### Por que a mesa de opções fala contínuo

**¶ L154** «O Manual de Apreçamento de Contratos de Opções da B3…»

**17.** `linha`
- Atual: «O Manual de Apreçamento de Contratos de Opções da B3»
- Proposto: «O *Manual de Apreçamento de Contratos de Opções* da B3»
- Motivo: título de documento (regra 4, itálico em título de obra). Sem ★: o autor não italiza nome
  de lei nem de norma («Lei nº 6.404/1976»), e um manual de bolsa fica no meio do caminho.

**18.** `linha` ★
- Atual: um parágrafo de ~68 palavras, de «O Manual» a «É a tradução dela:».
- Proposto: quebrar depois de «responde na prática.»; o segundo parágrafo começa em «Para opções
  sobre ações».
- Motivo: parágrafo acima de ~60 palavras (regra 1). A primeira frase anuncia a fonte; a segunda
  parte entra na fórmula.

**19.** `linha` ★
- Atual: «A taxa que entra nela não é a do DI futuro como cotada. É a tradução dela:»
- Proposto: «A taxa que entra nela é a do DI futuro, traduzida:»
- Motivo: a seção tem três antíteses (L154, L162, L170), acima do teto da regra 20. Esta é a que
  menos carrega: só anuncia a fórmula. A de L162 é o vocabulário da série e fica.

**¶ L160** «TPreₙ é a taxa prefixada…»

**20.** `linha` ★
- Atual: «tirada da curva do DI1, o contrato futuro da B3 sobre a taxa DI, cotado em taxa efetiva anual,
  base 252.»
- Proposto: «tirada da curva do DI1 (o contrato futuro da B3 sobre a taxa DI), cotado em taxa efetiva
  anual, base 252.»
- Motivo: três apostos em série; com a glosa em parêntese (regra 3), «cotado» se liga ao DI1 sem
  esforço.

**¶ L166** item 1 da lista

**21.** `norma`
- Atual: «13,10% + 13,10% = 26,21%, e e elevado a 0,2621 dá 1,2996, que é 1,14 ao quadrado.»
- Proposto: «13,10% + 13,10% = 26,21%. O fator, *e* elevado a 0,2621, dá 1,2996, que é 1,14 ao
  quadrado.»
- Motivo: ambiguidade que atrapalha a leitura em voz alta: «e e elevado» junta conjunção e número. O
  ponto também encurta o item (~70 palavras).

**22.** `linha` ★
- Atual: «13,10% + 13,10% = 26,21%»
- Proposto: «13,103% + 13,103% = 26,21%»
- Motivo: como está, a soma visível dá 26,20%. A lista de L114 a L118 já usa 13,103%. A etapa 7
  confere.

**¶ L168** item 3 da lista

**23.** `linha` ★
- Atual: «A volatilidade (a medida de quanto o preço oscila) já é medida assim.»
- Proposto: «A volatilidade (quanto o preço oscila) já é medida assim.»
- Motivo: «medida … medida» na mesma frase, em sentidos diferentes.

**¶ L170** «John Hull, no capítulo de taxas de juros…»

**24.** `linha` ★
- Atual: «registra que as taxas contínuas são usadas extensivamente na análise de derivativos.»
- Proposto: «registra que as taxas contínuas são amplamente usadas na análise de derivativos.»
- Motivo: «extensivamente» é calque de *used extensively*; em português, «amplamente» é o natural.

### Onde mora o erro

**¶ L180** «O preço a termo da ação…»

**25.** `linha` ★
- Atual: um parágrafo de ~80 palavras, do preço a termo às duas opções.
- Proposto: quebrar depois de «sem a tradução.»; o segundo parágrafo começa em «A opção de compra».
- Motivo: parágrafo acima de ~60 palavras (regra 1). O preço a termo e as opções são dois passos da
  conta.

**26.** `linha` ★
- Atual: «O preço a termo da ação, o preço justo hoje para entregá-la daqui a um ano, é R$ 114,00»
- Proposto: «O preço a termo da ação (o preço justo hoje para entregá-la daqui a um ano) é R$ 114,00»
- Motivo: a glosa vai em parêntese (regras 3 e 14), como as de preço de exercício, opção de compra e
  opção de venda no mesmo trecho.

**27.** `linha` ★
- Atual: «A opção de venda (…) sai 6,0% mais barata, R$ 4,18 contra R$ 4,44.»
- Proposto: «A opção de venda (…) sai a R$ 4,44 com r = 13,10% e a R$ 4,18 com r = 14%: 6,0% mais
  barata.»
- Motivo: a frase da compra põe primeiro o preço certo e depois o errado; a da venda inverte, e o
  leitor tem de adivinhar qual é qual. Com os valores arredondados, 4,18/4,44 dá 5,9% (etapa 7).

**¶ L182** «Na seção anterior…»

**28.** `linha` ★
- Atual: «Na seção anterior, capitalizar a cada instante em vez de todo dia valia menos de meio
  ponto-base»
- Proposto: «Na escada dos 14%, capitalizar a cada instante em vez de todo dia valia menos de meio
  ponto-base»
- Motivo: dentro do H3, «a seção anterior» é o começo de «Por que a mesa de opções fala contínuo»,
  não «Render todo dia…», onde está a conta (L138).

### Uma pergunta antes das outras três

**¶ L212** «No mercado, até a precisão é cláusula.»

**29.** `linha` ★
- Atual: «o expoente du/252 é truncado na 14ª casa decimal e o preço unitário, na 6ª.»
- Proposto: «o expoente du/252 é truncado na 14ª casa decimal e o preço unitário (PU), na 6ª.»
- Motivo: o bloco de planilha logo abaixo chama de «PU da LTN» o que a prosa chamou de preço
  unitário.

### O topo da escada

**¶ L218** subtítulo

**30.** `linha` ★
- Atual: «## Fechamento: o topo da escada»
- Proposto: «## O topo da escada»
- Motivo: rótulo de movimento em H2 (regra 5; §7.1). O autor tira «Fechamento:» no site em três posts.

**¶ L220** «Capitalizar com mais frequência rende mais…»

**31.** `linha` ★
- Atual: «mas cada corte rende menos que o anterior, e a escada tem topo. Bernoulli provou em 1683 que ela
  tem topo, e Euler deu a esse topo um nome.»
- Proposto: «mas cada corte rende menos que o anterior. Bernoulli provou em 1683 que a escada tem topo, e
  Euler deu a esse topo um nome.»
- Motivo: «tem topo» duas vezes em seguida, dizendo a mesma coisa.

**32.** `linha` ★
- Atual: «descrevem o mesmo dinheiro. A frequência não muda o motor. Muda a etiqueta.» ¶ «O contínuo não
  compete com o composto. É o limite dele.»
- Proposto: «descrevem o mesmo dinheiro.» ¶ «O contínuo não compete com o composto. É o limite dele.»
- Motivo: duas antíteses seguidas (regra 20). O refrão é a tese e fica; a outra repete L162 e L184.
  «Etiqueta» continua no fecho («Com a régua, o motor e agora a etiqueta», L226).

**¶ L224** «Se o texto funcionou…»

**33.** `linha` ★
- Atual: um parágrafo de ~85 palavras, o maior do texto.
- Proposto: quebrar em três: «Se o texto funcionou, você consegue ler sozinho uma taxa que todo
  brasileiro já ouviu.» ¶ «Quando a meta da Selic (…) mais a TR (Taxa Referencial). Deixe a TR de
  lado.» ¶ «Por que “a poupança rende 6% ao ano” é uma taxa nominal? Quanto ela vale efetiva? E quanto
  vale na etiqueta que um modelo usaria?»
- Motivo: parágrafo acima de ~60 palavras (regra 1): promessa, enunciado e perguntas do exercício.

**34.** `linha`
- Atual: «Quanto ela vale efetiva?»
- Proposto: «Quanto ela vale como taxa efetiva?»
- Motivo: elipse um pouco seca. Sem ★: a pergunta seguinte («na etiqueta que um modelo usaria») tem o
  mesmo corte e o ritmo de série funciona.

## Para a etapa 7 (só registro)

- Item 22: 26,21% com 13,103%.
- Item 27: 6,0% ou 5,9% na opção de venda.
- L212: «a LTN (…, o título público prefixado)»: a NTN-F também é prefixada; «um título público
  prefixado» ou «o prefixado sem cupom» seria exato.

## Problemas que passaram (sem correção)

**A. O item 3 da lista depois da intervenção 5 do v1 (L168).** A frase-tópico diz que a volatilidade
«já é medida assim» em geral; a prova agora vale só para os ativos sem liquidez. Nos líquidos, a
volatilidade é implícita (inversão do Black-Scholes), o que também é taxa contínua, mas o texto não
diz. O leitor atento vê a lacuna entre a afirmação e a evidência. Decisão do autor; a etapa 7 confere.

**B. `graf-02` sem frase de anúncio (L70).** A figura entra depois do parágrafo dos degraus, sem a
frase com dois-pontos que o autor usa para anunciar figura (§8 do guia, em observação). Escrever a
frase seria prosa nova; fica para o autor ou para a etapa 8.
