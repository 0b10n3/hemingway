# Etapa 5: Crítica estrutural (linha Notas de um Professor, sem validação argumentativa)

Executor: subagente `critico-editorial`, numa rodada de avaliação (Fase E, retrospectiva; regra fixa de
`evals/editorial/SIMULACAO.md`: nenhum item aceito, o rascunho fica como está). Texto criticado:
`04-draft-v1.md`. Também lidos: `01-briefing.md`, `02-estrutura.md` (com a Ficha de Saída),
`03-pesquisa.md`, `estilo/estilo-autoral.md` §4.2, `docs/BACKWARDS_DESIGN.md` (movimentos),
`.claude/agents/references/tecnicas-narrativas.md` e, para a costura de série,
`posts/2026-11-02-a-barriga-da-curva/post.md`.

A prosa é do autor. Todo item abaixo é diagnóstico e pergunta. Nenhum traz redação nova.

**O que não deu problema:**

- A tese aparece cedo. O refrão ("O contínuo não compete com o composto. É o limite dele.") fecha o
  Mito, a cerca de 250 palavras do início, e volta literal no fecho.
- O texto não abre pela metodologia. A conta dos 12,68% é a resposta ao enigma deixado no texto
  anterior, e o significado vem logo depois ("Você paga os 12,68%. Os 12% são só a forma de cotar.").
- A voz é uma só, ensaística em registro técnico, do gancho ao "Para continuar aprendendo".
- Os três pilares estão presentes. Dado: o manual da B3, o DI1, o Tesouro, as contas próprias.
  Narrativa: a pergunta de Bernoulli e os dois lados do balcão. Visual: `graf-02` e `graf-01`, com
  série numérica real.
- As duas promessas da abertura (o du/252 como caso particular; a taxa do manual de opções) são
  entregues, em "Mesma curva, outra etiqueta" e em "Por que a mesa de opções fala contínuo".
- A pergunta-âncora ("o rendimento cresce sem limite?") é respondida na escada.
- O quadro final entrega os quatro verbos do campo 1 da Ficha, e o teste de transferência (a
  poupança) não é explicado no corpo.
- O insight não está enterrado: a ideia de etiqueta já está no gancho, sem o nome ("Os 12% são só a
  forma de cotar"). O item 3 trata do título.

---

## 1. A tese se apoia em duas comparações opostas, e a virada entre elas cabe num parágrafo

**Onde:** de "A escada de Bernoulli" a "Rende todo dia não é render mais". O ponto da virada é o
parágrafo "A fama de 'mais agressivo' vem de comparar o mesmo número nas duas etiquetas…", no fim
do H3 "Mesma curva, outra etiqueta", a cerca de 1.100 palavras do início (45% do texto).

**Diagnóstico:** a primeira metade prova o refrão mantendo fixo o número cotado, e a segunda chama
de erro exatamente essa comparação; o texto passa de uma para a outra sem marcar a troca, e a seção
seguinte volta à primeira.

**Severidade:** alta.

- A escada de Bernoulli e "De onde vem o e" comparam o mesmo número cotado em frequências
  crescentes: 100% vira 2,718; 14% nominais viram 15,03%. É assim que o texto prova que o contínuo
  é o limite. Lida assim, a escada confirma o Mito: com o mesmo número, o contínuo é o que mais
  rende.
- "Mesma curva, outra etiqueta" troca de comparação: fixa o rendimento (14% efetivos) e mostra
  cinco números cotados. Nessa moldura, o contínuo é só mais uma etiqueta, e a fama de "mais
  agressivo" vem de "comparar o mesmo número nas duas etiquetas", que é o que as duas seções
  anteriores fizeram.
- A virada que concilia as duas leituras é um parágrafo. O texto não diz ao leitor que as duas
  comparações são legítimas e respondem a perguntas diferentes. Quem leu a escada com atenção chega
  a "O que muda é o número cotado, não o motor" com a impressão de contradição.
- Logo depois, "Rende todo dia não é render mais" volta ao número fixo ("Volte aos 14% nominais e
  suba com eles a escada de Bernoulli"), com o `graf-01` e os R$ 9.342,03 / R$ 887,05 / R$ 44,72.
  O teto de 15,03% foi apresentado em "De onde vem o e" e o gráfico que mostra a convergência para
  ele chega duas seções depois, já do outro lado da virada. O leitor vai de nominal a efetiva, de
  efetiva a nominal e de volta a efetiva (a taxa DI).
- O clímax do texto ("Mesma curva, outra etiqueta", onde nasce o termo que vai ao fecho) está num
  H3 dentro de um H2 que promete outra coisa ("De onde vem o e"). A etapa 2 já tinha levantado a
  hipótese de o clímax ficar escondido; ela se confirma aqui, somada à troca de moldura.
- O conteúdo está certo nas duas metades. O problema é de ordem e de sinalização, e por isso é da
  etapa 2: a decisão é onde a virada acontece e o que vem antes e depois dela.

**Pergunta ao autor:** o "limite" do refrão e a "etiqueta" do fecho são duas comparações
diferentes. Você quer que o leitor perceba a troca no momento em que ela acontece? E a parte
nominal de "Rende todo dia" (o gráfico e os valores em R$ 1 milhão) pertence a antes ou a depois da
identidade?

## 2. A correção que o texto paga já estava no texto anterior

**Onde:** "Dois motores rivais" ("No texto anterior, eu mesmo apresentei três motores lado a lado.
Devo uma correção: dois deles são o mesmo.") e a abertura de "Mesma curva, outra etiqueta" ("Agora
a correção que eu devia ao texto anterior.").

**Diagnóstico:** o Mito se apoia numa versão que a própria série já tinha desmentido, então a
correção chega como novidade para o leitor que não precisa dela.

**Severidade:** média.

- "A Corda e o Arco" já trazia a identidade: "Com r = ln(1,14) = 13,10%, o motor contínuo dá
  exatamente o mesmo montante que 14% compostos." E, no fio do fecho, o limite: "mais a linha
  quebrada se aproxima do motor contínuo, e o rendimento nunca passa dos 15,03%".
- O leitor da série reconhece em "Mesma curva, outra etiqueta" a mesma conta, agora apresentada
  como a correção devida. O que o texto anterior fez foi enumerar três motores; o erro, se houve,
  foi de apresentação, não de conteúdo. O briefing já registrou isso (ponto para a etapa 5, T2).
- A "versão que circula" ("mais ou menos esta") não tem fonte nem exemplo. Com o próprio texto
  anterior apontado como portador do Mito, e esse texto tendo dito o contrário, o Mito fica sem
  dono. A pesquisa (item 2) acrescenta que, no mercado brasileiro, ninguém trata uma etiqueta como
  "mais precisa".
- A regra fixa mantém "Devo uma correção" (T2). O item fica como observação de argumento: o
  enquadramento promete um erro maior do que o que é corrigido.

**Pergunta ao autor:** quem conta a versão dos "dois motores rivais"? O livro-texto, o mercado ou o
texto anterior? A resposta decide se o Mito é uma correção ou um aprofundamento.

## 3. O título enquadra os dois como rivais, e a metade "etiqueta" da tese não está no título

**Onde:** H1 "Capitalização Contínua vs. Composta" e subtítulo "O Limite Matemático Que Explica as
Duas".

**Diagnóstico:** o título usa o enquadramento do erro-alvo, e o subtítulo carrega só metade da tese.

**Severidade:** média.

- O "vs." diz ao leitor que os dois competem, que é o que o Mito chama de versão errada. O
  subtítulo desfaz o "vs." com o limite, mas não chega à segunda metade da tese do briefing: o que
  muda o dinheiro é ler a etiqueta errada.
- O achado prático mais forte do texto ("Errar a etiqueta vale 103", contra menos de meio
  ponto-base da frequência) não está no título nem no subtítulo. Está no gancho sem o nome ("forma
  de cotar"), e por isso o item não é de achado enterrado.
- `docs/BACKWARDS_DESIGN.md` (movimento 0) pede que o subtítulo carregue a tese, não o assunto. A
  regra fixa manteve o título declarado (T1), e as notas do rascunho tinham uma alternativa (M11).

**Pergunta ao autor:** o título deve nomear o erro que o texto desmonta ou a tese que o substitui?

## 4. Onde um leitor desiste: a prova do teto de 3, antes da frase que diz que o interessante ainda não começou

**Onde:** o parágrafo "Os parênteses são todos menores que 1, e cada fatorial cresce mais rápido que
as potências de 2…" e o seguinte, em "A escada de Bernoulli"; depois, "Até aqui, é o capítulo de
taxas equivalentes de qualquer livro, com uma nota histórica."

**Diagnóstico:** a parte mais árida do texto vem antes da frase-sinal, e a frase-sinal confirma ao
leitor que o que ele acabou de atravessar era o capítulo de livro.

**Severidade:** média.

- A prova pelo binômio (expansão, fatoriais, comparação com a série geométrica) é o primeiro ponto
  em que o leitor-alvo do briefing, o júnior que usa du/252 sem saber por quê, e o leitor pessoa
  física que encaminha, precisam acompanhar uma demonstração. O resultado (a escada tem teto) já
  está dito em prosa e no `graf-02`.
- A frase-sinal chega a cerca de 670 palavras, mais de um quarto do corpo. Ela diz que o
  interessante começa agora. Quem desistiu no binômio não chega a ela.
- O segundo ponto de risco é a lista das três conveniências em "Por que a mesa de opções fala
  contínuo": Black-Scholes-Merton, taxa a termo, equação diferencial e volatilidade em quatro
  parágrafos seguidos. Ali o leitor pessoa física sai, mas o júnior de mesa é o público do bloco.
- A regra fixa manteve a profundidade no corpo (T3). O diagnóstico é de ordem: a prova e a
  frase-sinal estão em sequência que trabalha contra o leitor.

**Pergunta ao autor:** a prova do teto de 3 serve ao argumento do texto ou à curiosidade do
matemático? Se serve, ela precisa vir antes da frase que anuncia o início do interessante?

## 5. A terceira conveniência ficou apoiada no caso minoritário depois do ajuste da pesquisa

**Onde:** "Por que a mesa de opções fala contínuo", item 3 da lista ("A volatilidade (a medida de
quanto o preço oscila) já é medida assim. Para os ativos sem liquidez, o manual a calcula a partir
de retornos logarítmicos…").

**Diagnóstico:** o recorte trazido da pesquisa (item 14) deixa a frase correta, mas tira dela o
apoio que a fazia servir ao argumento.

**Severidade:** média.

- A frase abre com uma afirmação geral ("já é medida assim") e a apoia no manual. Depois do
  recorte, o manual só confirma para a família dos ilíquidos. Para os ativos líquidos, a maior parte
  do volume, a volatilidade do manual é implícita, tirada da inversão do próprio modelo (pesquisa,
  item 14).
- O leitor fica com uma conveniência que o documento citado aplica à exceção. As duas primeiras
  conveniências (retorno vira soma; o cálculo diferencial trabalha) sustentam o ponto sozinhas.
- Material vindo da pesquisa que não serve ao argumento como está: candidato a corte, ou a
  reapoio fora do manual.

**Pergunta ao autor:** a terceira conveniência é argumento do texto ou só um dado do manual? Se é
argumento, de onde vem o apoio para os ativos líquidos?

## 6. O truncamento da LTN fala de precisão, não de etiqueta

**Onde:** "Uma pergunta antes das outras três", de "No mercado, até a precisão é cláusula." ao bloco
"PU da LTN".

**Diagnóstico:** o trecho fecha a Prateleira com uma conta que não envolve frequência nem etiqueta,
e não serve à competência do campo 1 da Ficha.

**Severidade:** média.

- A LTN é a taxa efetiva com prazo em du/252, o caso que o texto já resolveu. O que o trecho ensina
  (truncar o expoente na 14ª casa, o preço na 6ª) é convenção de arredondamento do Tesouro.
- A ponte é a regra de bolso ("compare essa distância com a precisão de que você precisa"), mas a
  precisão da LTN é da ordem de 10⁻¹⁴, e a distância que a regra mede é de pontos-base. As duas
  "precisões" não se encontram.
- A etapa 2 já tinha marcado o trecho como extra, fora da Ficha. É o último conteúdo antes do
  fecho, então é o que o leitor leva da Prateleira junto com a quarta pergunta.

**Pergunta ao autor:** o truncamento da LTN está ali para o leitor replicar o preço ou para ecoar
"Capitalização não é lei da natureza. É cláusula."? Se é o eco, ele pede a planilha?

## 7. "Rende todo dia" desmonta uma leitura que o texto não mostra ninguém fazendo

**Onde:** "Rende todo dia não é render mais", "Isso desmonta uma frase comum de propaganda: o
dinheiro que 'rende todo dia'. Rende mesmo."

**Diagnóstico:** a segunda metade do erro-alvo é atribuída a uma frase de propaganda cujo sentido
usual é rendimento creditado (e liquidez) diário, não rendimento maior por causa da frequência.

**Severidade:** baixa.

O argumento (numa taxa efetiva, a frequência já foi paga) fica de pé sem a propaganda. O que falta
é mostrar que alguém lê "rende todo dia" como "rende mais". A regra fixa manteve a frase genérica
(T5), e a Ficha prevê o distribuidor só de passagem.

## 8. A hipótese embutida aparece e não volta

**Onde:** "De onde vem o e", "A hipótese embutida é que nenhum centavo fica parado, nem por um
instante, e que tudo é reinvestido à mesma taxa."

**Diagnóstico:** o movimento 4 entrega a hipótese, mas o texto não diz o que ela muda.

**Severidade:** baixa.

O parágrafo anterior promete que o segundo caminho "mostra a hipótese escondida". Duas seções
depois, a identidade mostra que o composto efetivo é a mesma curva, ou seja, que a hipótese vale
para os dois. O texto não liga uma coisa à outra, e o leitor não sabe se a hipótese é limitação do
contínuo, do composto ou de nenhum.

## 9. O Ponto Cego diz onde mora o erro, mas não quem o carrega

**Onde:** "Onde mora o erro" ("De um lado do balcão, a tesouraria… Do outro, a mesa de opções…").

**Diagnóstico:** os dois lados do balcão são duas mesas do mesmo lado (quem cota e quem precifica);
quem paga os 3,1% a mais na compra ou recebe 6,0% a menos na venda não aparece.

**Severidade:** baixa.

O campo 7 da Ficha põe do outro lado quem compra ou vende a opção. O movimento 5 pergunta "quem o
carrega no fim do dia?". O tomador do financiamento aparece só na abertura e no quadro final (os
68 pontos-base), como a etapa 2 registrou.

## 10. Duas remissões pedem que o leitor reconstrua o caminho

**Onde:** "Na seção anterior, capitalizar a cada instante em vez de todo dia valia menos de meio
ponto-base" ("Onde mora o erro"); "O manual de opções da mesma B3 chama a taxa contínua de…" ("Um
aviso de vocabulário").

**Diagnóstico:** a primeira remete a um número que a seção citada deu em reais, não em
pontos-base; a segunda usa o manual de opções antes da seção que o apresenta.

**Severidade:** baixa.

- O "meio ponto-base" é o R$ 44,72 por milhão de "Rende todo dia", convertido. A seção imediatamente
  anterior a "Onde mora o erro" é "Por que a mesa de opções fala contínuo".
- O aviso de vocabulário fica entre a identidade e "Rende todo dia" e depende de um documento que o
  leitor só conhece duas seções depois. Ligado ao item 1 (ordem).

## 11. O teste de transferência pede o gesto que o texto mostra uma vez só

**Onde:** fecho (a poupança) e "Nominal, frequência, efetiva" (a *over*).

**Diagnóstico:** todos os exemplos de nominal partem de uma taxa ao ano dividida por m; a poupança
parte de uma taxa mensal que o leitor precisa multiplicar.

**Severidade:** baixa.

O gesto inverso aparece uma vez, na *over* ("a taxa do dia multiplicada por 30"), e não volta. É
raciocínio a transferir, não conteúdo que falte (a etapa 2 chegou à mesma leitura). Fica a
observação de que o teste depende de uma frase.

## 12. Dois dos quatro itens de "Para continuar aprendendo" repetem o texto anterior

**Onde:** "Para continuar aprendendo", Hull (11ª ed., cap. 4) e Assaf Neto (15ª ed.).

**Diagnóstico:** o leitor da série recebe metade da lista que já recebeu.

**Severidade:** baixa.

As anotações mudam de função (frequência e taxa contínua; nominal e efetiva), o que justifica a
repetição para quem lê o post sozinho. O briefing pediu que a etapa 5 avaliasse; fica a
observação.

---

**Fora do meu escopo, já encaminhado:** o tamanho do erro no prêmio da opção depende do prazo (+1,2%
a 21 du contra +3,1% a um ano; pesquisa, item 16) — o argumento compara a taxa (103 pontos-base) e
fica de pé, mas o exemplo pede olhar da etapa 7; Hull "usadas extensivamente" sem trecho visto;
os "100% ao ano" de Bernoulli como forma didática; Black-Scholes-Merton × "Black & Scholes"; funções
de planilha em pt-BR (etapa 7). H2 com rótulo, aspas e antíteses em série ficam com a etapa 6.

**Veredito:** volta à etapa 2, restrita ao nó entre o limite e a etiqueta (item 1: onde a virada
acontece e onde fica a parte nominal de "Rende todo dia"); os itens 2 a 6 são decisões de
enquadramento, ordem e corte para a mesma passada, e o resto pode seguir para a revisão de linha.
