# Etapa 4 — Draft v1 (integração, não reescrita)

**Rodada de avaliação (Fase E, retrospectiva), sem autor.** Decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`; sem branch e sem commit.

**Voz:** ensaística em registro técnico (§4.2 do guia; etapa 1). A prosa é do autor (etapa 0):
argumento, ordem e frases ficam como chegaram em `00-leitura.md`. Esta etapa faz seis
intervenções, todas listadas nas notas ao final: quatro de forma de entrega (topo, fórmulas, os
dois pedidos de visual) e duas de conteúdo, os dois itens que `03-pesquisa.md` marca
`entra no texto` (14 e 20). Nenhum trecho novo de argumento; nenhum `[[ESCREVER]]` (a única
instrução de escrita, M14, foi resolvida pela T4: não entra). Os itens `contexto para o autor` da
pesquisa ficam fora do texto. A forma que o briefing apontou (H2 com rótulo, aspas retas,
antíteses em série, parágrafos longos, concordância) fica para a etapa 6, como no precedente de
`2026-12-02-explicito-e-melhor-que-implicito`.

---

# Capitalização Contínua vs. Composta

*O Limite Matemático Que Explica as Duas.*

---

No fim do último texto, deixei uma conta para você. Por que 12% ao ano capitalizados mensalmente viram 12,68% efetivos? E qual dos dois números você de fato paga?

A resposta cabe em poucas linhas. 'Capitalizados mensalmente' quer dizer que o contrato divide os 12% por doze, dá 1% ao mês, e compõe esse 1% doze vezes. Cada real vira 1,01 elevado a 12, ou 1,1268.

Você paga os 12,68%. Os 12% são só a forma de cotar.

Agora empurre a pergunta. E se o contrato capitalizasse todo dia? E a cada segundo?

Cada corte a mais põe o juro para render mais cedo, então o rendimento sobe. Mas sobe até onde? Se dá para cortar o ano em pedaços cada vez menores, o rendimento cresce sem limite?

Em 1683, o matemático suíço Jacob Bernoulli fez essa mesma pergunta, com a taxa mais simples que existe: 100% ao ano.

A resposta dele explica duas coisas que parecem não ter relação. Por que o composto que você usa todo dia, o du/252 (dias úteis sobre 252) desta série, é só um caso particular. E por que o manual de opções da B3 faz as contas em outra taxa, que nenhum CDB jamais cotou.

## Dois motores rivais

A versão que circula é mais ou menos esta. O juro composto é o regime do mundo real: CDB (Certificado de Depósito Bancário), Tesouro, financiamento. A capitalização contínua é outro bicho, coisa de modelo e de quem precifica opções.

E, como capitaliza a cada instante, o contínuo seria o mais agressivo dos dois. Ou o mais preciso, conforme quem conta.

No texto anterior, eu mesmo apresentei três motores lado a lado. Devo uma correção: dois deles são o mesmo.

O contínuo não compete com o composto. É o limite dele.

## Nominal, frequência, efetiva

Três nomes resolvem a conta da abertura.

A taxa nominal, j, é o número escrito no contrato. A frequência de capitalização, m, diz quantas vezes por ano o juro é incorporado ao saldo. A taxa de cada subperíodo é a proporcional, j/m, que se compõe m vezes no ano. A taxa efetiva, i, é o que de fato rendeu no fim do ano:

$$
1 + i = \left(1 + \frac{j}{m}\right)^{m}
$$

Com j = 12% e m = 12, sai a conta da abertura: 1,01 elevado a 12, 12,68%.

É a mesma embalagem da *over* ao mês do texto anterior, a taxa do dia multiplicada por 30. Linear por fora, composta por dentro: uma taxa nominal com capitalização diária.

Volte à imagem do último texto. Dentro de cada subperíodo, o juro corre em linha reta: é uma corda. Na passagem para o subperíodo seguinte, o juro vira saldo e passa a render. As cordas se emendam numa linha quebrada, e quanto maior o m, mais curtas elas ficam.

### A escada de Bernoulli

Bernoulli tomou um capital de 1 a 100% ao ano. Com uma capitalização no ano, o capital vira 2. Com duas, de 50% cada, vira 1,5 × 1,5 = 2,25. Com quatro, 2,44. Com doze, 2,61. Com 52, uma por semana, 2,69. Com 365, uma por dia, 2,7146.

Cada degrau sobe menos que o anterior. Do anual para o semestral, o capital ganha 0,25. Do diário para o capitalizado a cada hora, ganha menos de quatro milésimos.

![Gráfico: A 100% ao ano, linhas quebradas de 1, 2, 4 e 12 cordas terminam em 2; 2,25; 2,44 e 2,61, abaixo da curva contínua (2,718).](graf-02)

Bernoulli mostrou, com o binômio de Newton, que a escada nunca passa de 3. A conta cabe em uma linha. Expandido, o fator do ano fica assim:

$$
\left(1 + \frac{1}{n}\right)^{n} = 1 + 1 + \frac{1}{2!}\left(1 - \frac{1}{n}\right) + \frac{1}{3!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) + \cdots
$$

Os parênteses são todos menores que 1, e cada fatorial cresce mais rápido que as potências de 2. A partir do terceiro termo, a soma fica abaixo de 1/2 + 1/4 + 1/8 + …, que dá 1. O total, portanto, nunca passa de 1 + 1 + 1 = 3.

E, quanto maior o n, mais perto de 1 chega cada parêntese: a escada sobe sempre, sem passar de 3. Uma escada assim tem um topo. O topo é 2,71828…, o número que Leonhard Euler, quase cinquenta anos depois, chamaria de e.

Até aqui, é o capítulo de taxas equivalentes de qualquer livro, com uma nota histórica. O interessante começa quando se troca os 100% de Bernoulli por uma taxa qualquer.

## De onde vem o e

Troque os 100% por uma taxa nominal qualquer, j, e chame de n o quociente m/j. Então j/m = 1/n e m = n × j. O fator do ano vira a escada de Bernoulli elevada a j:

$$
\left(1 + \frac{j}{m}\right)^{m} = \left[\left(1 + \frac{1}{n}\right)^{n}\right]^{j} \;\longrightarrow\; e^{j} \qquad (m \to \infty)
$$

Para 14% nominais, o teto é e elevado a 0,14, ou 1,1503: 15,03% ao ano, o número que apareceu duas vezes no texto anterior. Para um prazo t qualquer, o montante no limite é C vezes e elevado a (j × t). É o motor contínuo.

Há outro caminho até a mesma fórmula, e ele mostra a hipótese escondida. Se o juro é incorporado a cada instante, o saldo cresce, em cada instante, a uma velocidade proporcional a ele mesmo: a taxa vezes o saldo.

$$
\frac{dM}{dt} = j\,M \quad\Longrightarrow\quad M(t) = C\,e^{\,j\,t}
$$

O e é a base em que a curva sobe, em cada ponto, na mesma velocidade do próprio valor. Por isso ele aparece sempre que alguma coisa cresce em proporção a si mesma. A hipótese embutida é que nenhum centavo fica parado, nem por um instante, e que tudo é reinvestido à mesma taxa.

### Mesma curva, outra etiqueta

Agora a correção que eu devia ao texto anterior. Pegue a convenção brasileira, 14% ao ano efetivos, e reescreva o fator de um prazo qualquer:

$$
(1 + i)^{t} = e^{\,t\,\ln(1 + i)} = e^{\,r\,t}, \qquad r = \ln(1{,}14) = 13{,}10\%
$$

Não é uma aproximação. É uma identidade. A curva de um CDB prefixado a 14% ao ano, com o prazo medido em du/252, é, ponto a ponto, uma curva do motor contínuo, com taxa de 13,10%.

O mesmo vale para as frequências do meio do caminho. As cinco taxas abaixo entregam o mesmo rendimento, 14% em um ano:

- capitalização anual: 14,000%;
- semestral: 13,542% nominais;
- mensal: 13,175% nominais;
- diária, 252 vezes no ano: 13,106% nominais;
- contínua: 13,103%.

Quanto mais vezes se capitaliza, menor precisa ser o número cotado para entregar o mesmo rendimento. Os números descem e encostam nos 13,10% da taxa contínua.

Não existe uma fronteira entre o composto e o contínuo. Existe uma escada de etiquetas para o mesmo rendimento, e o contínuo é o topo dela.

A fama de 'mais agressivo' vem de comparar o mesmo número nas duas etiquetas: 14% compostos uma vez por ano contra 14% contínuos. É a conta dos 15,03% do texto anterior. O que muda é o número cotado, não o motor.

### Um aviso de vocabulário

No mercado brasileiro, 'exponencial' quase sempre quer dizer composto. A B3 chama a convenção de 252 dias úteis de 'conversão exponencial 252', e foi nesse sentido que o texto anterior falou em regime exponencial. O manual de opções da mesma B3 chama a taxa contínua de 'taxa de juro exponencial, em regime contínuo'.

As duas são exponenciais. É justamente o ponto deste texto.

## Rende todo dia não é render mais

Volte aos 14% nominais e suba com eles a escada de Bernoulli:

![Gráfico: Taxa efetiva de 14% nominais por frequência de capitalização: cada degrau sobe menos e encosta no teto contínuo de 15,03%.](graf-01)

Em R$ 1 milhão por um ano, passar da capitalização anual para a mensal vale R$ 9.342,03. Da mensal para a diária, mais R$ 887,05. Da diária para a contínua, R$ 44,72.

Cada vez que se dobra a frequência, a distância até o teto cai quase exatamente pela metade. O ganho existe, mas some rápido.

Isso desmonta uma frase comum de propaganda: o dinheiro que 'rende todo dia'. Rende mesmo. O CDI (no mercado, o nome da taxa DI, a dos empréstimos de um dia entre bancos) é apurado e incorporado a cada dia útil. Mas a taxa DI é divulgada como taxa efetiva ao ano, base 252, e a própria B3 registra que a capitalização acontece só em dias úteis. A capitalização diária já está dentro dos 14%.

A 14% ao ano, o fator de cada dia útil é 1,14 elevado a 1/252: 0,05201% ao dia. Composto 252 vezes, dá exatamente 14%. Não sobra nada para a frequência acrescentar.

Ela só acrescenta quando o número cotado é nominal. Quem lê os 14% como nominal e divide por 252 chega a 0,05556% ao dia, e a 15,02% no ano. É o erro da etiqueta, em versão de varejo.

Numa taxa efetiva, a frequência já foi paga.

## Por que a mesa de opções fala contínuo

Se composto e contínuo são a mesma curva, por que alguém se daria ao trabalho de trocar a etiqueta?

O Manual de Apreçamento de Contratos de Opções da B3, o documento que define o prêmio de referência das opções listadas, responde na prática. Para opções sobre ações, ETFs (fundos negociados em bolsa) e índices, o manual usa a fórmula de Black-Scholes-Merton, a de preço de opções. A taxa que entra nela não é a do DI futuro como cotada. É a tradução dela:

$$
r_n = \ln\left(1 + \text{TPre}_{n}\right), \qquad T_n = \frac{DU_n}{252}
$$

TPreₙ é a taxa prefixada para o vencimento n, tirada da curva do DI1, o contrato futuro da B3 sobre a taxa DI, cotado em taxa efetiva anual, base 252. DUₙ são os dias úteis até o vencimento.

A régua continua brasileira: o prazo é du/252. A curva também continua a mesma: e elevado a (rₙ × Tₙ) dá exatamente o fator do DI. A B3 não trocou de motor. Trocou de etiqueta.

Troca porque o modelo é escrito em tempo contínuo, e nele a etiqueta contínua facilita três coisas:

1. O retorno vira soma. Em taxa contínua, a taxa de dois anos é a soma das taxas de cada ano: 13,10% + 13,10% = 26,21%, e e elevado a 0,2621 dá 1,2996, que é 1,14 ao quadrado. Na taxa efetiva, dois anos de 14% dão 29,96%, e não 28%. Para tirar de uma curva a taxa a termo (a taxa combinada hoje para um período que começa no futuro), basta subtrair.
2. O cálculo diferencial trabalha. O modelo descreve o preço do ativo mudando instante a instante, e o preço da opção sai de uma equação diferencial. O desconto que encaixa nela é e elevado a (−r × T): a equação dM/dt = r × M, lida de trás para a frente.
3. A volatilidade (a medida de quanto o preço oscila) já é medida assim. Para os ativos sem liquidez, o manual a calcula a partir de retornos logarítmicos, o logaritmo da razão entre dois preços, que é o retorno em taxa contínua.

John Hull, no capítulo de taxas de juros do seu manual de derivativos, um dos mais usados no mercado, registra que as taxas contínuas são usadas extensivamente na análise de derivativos. É conveniência, não precisão.

### Onde mora o erro

De um lado do balcão, a tesouraria cota o DI em taxa efetiva, base 252. Do outro, a mesa de opções precisa de uma taxa contínua. O risco mora na passagem de um lado para o outro.

Quem pega o DI futuro a 14% e coloca direto no modelo, como se fosse r, está usando 15,03% ao ano sem perceber.

Um exemplo simples, em cálculo próprio. Ação a R$ 100,00, sem dividendos. Opção com preço de exercício (o preço fixado no contrato) de R$ 100,00, volatilidade de 25% ao ano e um ano, 252 dias úteis, até o vencimento.

O preço a termo da ação, o preço justo hoje para entregá-la daqui a um ano, é R$ 114,00 com a taxa traduzida e R$ 115,03 sem a tradução. A opção de compra (o direito de comprar a ação pelo preço de exercício) sai a R$ 16,72 com r = 13,10% e a R$ 17,24 com r = 14%: 3,1% mais cara. A opção de venda (o direito de vender a ação pelo preço de exercício) sai 6,0% mais barata, R$ 4,18 contra R$ 4,44.

Na seção anterior, capitalizar a cada instante em vez de todo dia valia menos de meio ponto-base (o centésimo de ponto percentual). Errar a etiqueta vale 103.

O perigo nunca foi a frequência. É a etiqueta.

## Uma pergunta antes das outras três

As três perguntas do texto anterior (motor, base, dias que contam) ganham uma que vem antes delas:

Qual é a etiqueta da taxa? Efetiva, nominal ou contínua? E, se é nominal, capitaliza quantas vezes por ano?

Com a resposta, a decisão fica simples.

Se uma das taxas é nominal e a outra efetiva, converta antes de comparar. Os 12% nominais com capitalização mensal custam 68 pontos-base a mais do que parecem.

Se as duas têm frequências altas, diária contra contínua, a diferença cabe no arredondamento. Pode ignorar.

Se a taxa vai entrar num modelo, traduza sempre. O erro da etiqueta é da ordem de um ponto percentual.

Na planilha, as contas são estas:

```
Nominal (m vezes ao ano) → efetiva:   =EFETIVA(j;m)     ou  =(1+j/m)^m-1
Efetiva → nominal (m vezes ao ano):   =NOMINAL(i;m)     ou  =m*((1+i)^(1/m)-1)
Efetiva → contínua:                   =LN(1+i)
Contínua → efetiva:                   =EXP(r)-1
DI futuro → Black-Scholes:            r: =LN(1+taxa)    T: =du/252
```

E uma regra de bolso: dobrar a frequência corta quase exatamente pela metade a distância até o teto contínuo. Para saber se a frequência importa no seu caso, compare essa distância com a precisão de que você precisa.

No mercado, até a precisão é cláusula. Na metodologia do Tesouro Nacional para a LTN (Letra do Tesouro Nacional, o título público prefixado), o expoente du/252 é truncado na 14ª casa decimal e o preço unitário, na 6ª. Para replicar o preço na planilha:

```
PU da LTN:   =TRUNCAR(1000/(1+i)^TRUNCAR(du/252;14);6)
```

## Fechamento: o topo da escada

Capitalizar com mais frequência rende mais, mas cada corte rende menos que o anterior, e a escada tem topo. Bernoulli provou em 1683 que ela tem topo, e Euler deu a esse topo um nome. Uma taxa efetiva de 14% e uma contínua de 13,10% descrevem o mesmo dinheiro. A frequência não muda o motor. Muda a etiqueta.

O contínuo não compete com o composto. É o limite dele.

Se o texto funcionou, você consegue ler sozinho uma taxa que todo brasileiro já ouviu. Quando a meta da Selic (a taxa básica de juros) está acima de 8,5% ao ano, a poupança paga 0,5% ao mês, mais a TR (Taxa Referencial). Deixe a TR de lado. Por que "a poupança rende 6% ao ano" é uma taxa nominal? Quanto ela vale efetiva? E quanto vale na etiqueta que um modelo usaria?

Com a régua, o motor e agora a etiqueta, o expoente du/252 desta série está explicado de ponta a ponta. No próximo texto, o FIDC (Fundo de Investimento em Direitos Creditórios), que prometi duas vezes: uma carteira de recebíveis dividida em cotas, e a pergunta de quem recebe primeiro.

Se este texto ajudou você a ler uma taxa pela etiqueta, encaminhe para quem ainda acha que o contínuo é o juro mais agressivo.

## Para continuar aprendendo

- Eli Maor, *e: A História de um Número* (Record, 2003) — a biografia do número, dos juros compostos de Bernoulli à notação de Euler; o apêndice sobre a existência do limite de (1 + 1/n)ⁿ é a versão completa da conta deste texto.
- John C. Hull, *Options, Futures, and Other Derivatives*, 11ª ed. (Pearson, 2021), cap. 4, "Interest Rates" — frequência de capitalização, taxa contínua e conversões, e por que os derivativos preferem a etiqueta contínua.
- Alexandre Assaf Neto, *Matemática Financeira e suas Aplicações*, 15ª ed. (GEN Atlas, 2022) — taxas nominais, efetivas e equivalentes, com a nomenclatura e os exemplos do mercado brasileiro.
- J. J. O'Connor e E. F. Robertson, ["The number e"](https://mathshistory.st-andrews.ac.uk/HistTopics/e/) (MacTutor History of Mathematics, Universidade de St Andrews) — o registro histórico curto: Bernoulli em 1683, o binômio, a carta de Euler de 1731.

---

## Notas da etapa 4

### Intervenções (todas as mudanças em relação a `00-leitura.md`)

| # | Trecho | Origem | Mudança |
|---|---|---|---|
| 1 | Topo | T1 (M2, M11) | H1 "Capitalização Contínua vs. Composta" e subtítulo em itálico, como declarados no topo da Ficha. Saem o cabeçalho de exportação ("# Notas de um Professor — Frequência de Capitalização [draft v1]", "Nov 9, 2026 · @0b10n3"), a seção "Ficha de Saída (não publicar)" (conferida em `02-estrutura.md`) e "Notas de processo (não publicar)" (inventariada em M6–M19). Caixa e ponto final do subtítulo: etapa 6. |
| 2 | Fórmulas | Briefing, continuidade (formato publicado da série) | Seis blocos ```` ```latex ```` → `$$ … $$`, conteúdo intacto. Os dois blocos de planilha ficam como bloco de código. |
| 3 | A escada de Bernoulli | `02-estrutura.md`, `graf-02` (M4) | A citação em bloco "[graf-02] Ilustração: …" vira placeholder `![Gráfico: …](graf-02)`, com alt-text de 122 caracteres tirado da descrição do próprio autor. "Cada linha quebrada fica abaixo da seguinte" sai do alt (no primeiro subperíodo as linhas coincidem; ver etapa 2); "abaixo da curva contínua" vale para t > 0. Sem frase de anúncio: a anterior fecha o parágrafo dos degraus, e um anúncio seria frase nova. A etapa 6 ou o autor decidem. |
| 4 | Rende todo dia não é render mais | `02-estrutura.md`, `graf-01` (M5) | "…suba com eles a escada de Bernoulli." → "…de Bernoulli:" (a frase já anunciava a figura). O "[embedded content: …]" vira placeholder `![Gráfico: …](graf-01)`, alt-text de 122 caracteres. |
| 5 | Por que a mesa de opções fala contínuo, item 3 da lista | `03-pesquisa.md`, item 14 (`entra no texto`; não confere como está) | "O manual a calcula a partir de retornos logarítmicos" → "**Para os ativos sem liquidez,** o manual a calcula a partir de retornos logarítmicos". O manual (v26, seção 1.2) usa retornos logarítmicos só na família dos ilíquidos; nos líquidos, a volatilidade é implícita (inversão de Black & Scholes). O argumento (volatilidade em retorno logarítmico = taxa contínua) fica de pé. Ajuste de palavra, sem roteiro. A etapa 7 confere. |
| 6 | Para continuar aprendendo, Maor | `03-pesquisa.md`, item 20 (`entra no texto`); M7 | "(Record) [VERIFICAR: ano da edição]" → "(Record, 2003)": 1ª edição brasileira, trad. Jorge Calife (IME-USP, MAT0341; *Revemat*, 2009). Se o exemplar do autor for a 5ª ed., é 2008. A etapa 7 fecha a pendência de `estado.json`. |

Nenhuma outra palavra mudou. Ids dos gráficos como na etapa 2 (`graf-02` aparece antes de `graf-01`);
renumerar é decisão da etapa 8.

**Por tipo:** forma de entrega 4 (1–4, das quais uma pontuação, em 4); ajuste de conteúdo vindo da
pesquisa 2 (5, 6); prosa nova 0.

### Itens de `03-pesquisa.md`

| Item | Marca | Nesta etapa |
|---|---|---|
| 14 (volatilidade e retornos logarítmicos) | `entra no texto` | Aplicado (intervenção 5). |
| 20 (Maor, Record, 2003) | `entra no texto` | Aplicado (intervenção 6). |
| 1–13, 15–19, contrapontos e "o que ninguém está dizendo" | `contexto para o autor` | Fora do texto. Ficam para a etapa 7 os pontos listados em "Para a etapa 7" (Hull "used extensively" sem trecho visto; taxa DI "ao ano, base 252" literal; funções de planilha em pt-BR, sobretudo EFETIVA; LTN sem truncar a taxa na 6ª casa; os "100% ao ano" de Bernoulli como forma didática; Black-Scholes-Merton × "Black & Scholes"). |

### Marcadores da etapa 0

| # | Marcador | Estado |
|---|---|---|
| M1 | Front-matter (slug, linha) | Resolvido (etapa 1). |
| M2, M11 | Título e subtítulo | Aplicado (intervenção 1). |
| M3 | Ficha de Saída | Conferida na etapa 2; fora do draft. |
| M4–M6 | Pedidos de visual | Placeholders (intervenções 3 e 4); a peça é da etapa 8 (fora desta rodada). |
| M7 | `[VERIFICAR: ano da edição]` | Aplicado com o item 20 (intervenção 6); a etapa 7 confirma. |
| M8, M9, M15, M17, M19 | Fontes e contas | Etapa 7. Sem efeito no texto desta etapa. |
| M10 | "Rende todo dia" genérico | T5: fica como está. |
| M12 | "Devo uma correção" | T2: fica como está. |
| M13 | Profundidade (binômio, Black-Scholes) | T3: ficam no corpo, como estão. |
| M14 | Linha pessoal sobre o e (instrução de escrita) | T4: não entra; sem `[[ESCREVER]]`. |
| M16 | Frase para a nota do Substack | Fora deste pipeline (`/distribuir`). |
| M18 | Insumo e continuidade | Resolvido (etapa 1). |

### Instruções de escrita

Uma no inventário (M14), resolvida pela T4 sem trecho novo. Nenhum `[[ESCREVER]]` aberto.

### Checklist de aderência (`estilo/estilo-autoral.md` §9), para as etapas 5 e 6

1. Voz única (ensaística em registro técnico): sim. Refrão de duas frases no Mito e no fecho.
2. Parágrafo: média perto de 32 palavras (briefing), acima do alvo de ~28; cinco acima de 60, o
   maior com cerca de 85 ("Se o texto funcionou…"). A intervenção 5 soma cinco palavras a um item de
   lista. → etapa 6 e `scripts/checar_post.py`.
3. Travessão: nenhum na prosa; os da bibliografia separam obra e comentário. → etapa 6.
4. Negrito: nenhum (sem cota). Itálico em *over*, títulos de obra e "e". Aspas: seis pares de aspas
   simples retas; duas são citação da B3 ("conversão exponencial 252", "taxa de juro exponencial,
   em regime contínuo") e pedem duplas curvas. → etapa 6.
5. H2: "Fechamento: o topo da escada" traz rótulo de movimento; "Nominal, frequência, efetiva" é
   lista de termos. → etapa 6.
6. Exclamação: nenhuma.
7. Abre no enigma da série e em Bernoulli (1683); fecha voltando à escada e aos 12,68%. Ok.
8. Glosa: sem glosa B3, ln (logaritmo natural; "LN" só na planilha), binômio de Newton, fatorial.
   → etapa 6 decide o que o leitor da linha domina.
9. Fonte nomeada: B3 (manual, DI1, treinamento DI), Tesouro, Bernoulli/Euler (MacTutor), Hull. A
   paráfrase do Hull segue sem trecho visto (item 15). → etapa 7.
10. Antítese "não é X. É Y.": em série em "Mesma curva, outra etiqueta" (três) e duas em "Por que a
    mesa de opções fala contínuo"; no fecho, "Muda a etiqueta." colado ao refrão. Metadiscurso de
    anúncio uma vez ("O interessante começa quando…", com "se troca" → "se trocam"). → etapa 6.
11. Resíduo do processo: nenhum `[VERIFICAR]`, `[PREENCHER]`, `[LINK` nem `[[ESCREVER` no corpo.
