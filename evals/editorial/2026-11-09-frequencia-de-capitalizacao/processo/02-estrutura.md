# Etapa 2 — Estrutura

O rascunho já chega estruturado, e o pipeline não reordena a argumentação. Esta etapa confere a
Ficha de Saída contra a estrutura, mapeia os movimentos e decide os visuais pelo critério.
Rodada de avaliação: proposta de mudança estrutural, se houvesse, seria respondida pela regra
fixa (`evals/editorial/SIMULACAO.md`) com "manter o que o rascunho diz". Não houve nenhuma.

## Ficha de Saída (`docs/BACKWARDS_DESIGN.md` §2)

O rascunho traz a Ficha preenchida (M3). Os oito campos ficam como ele os escreveu; a coluna da
direita é a conferência desta etapa.

| Campo | Conteúdo (do rascunho) | Conferência |
| --- | --- | --- |
| 1. Competência de saída | *Converter* uma taxa entre nominal com m capitalizações, efetiva anual e contínua; *avaliar* se a diferença de frequência é relevante para a taxa e o prazo em jogo; *traduzir* a taxa do DI para a entrada de um modelo (r = ln(1 + i), T = du/252). | Verbos de ação, objeto concreto. Ok. |
| 2. Teste de transferência | A poupança: 0,5% ao mês, mais TR, quando a meta da Selic está acima de 8,5% ao ano (Lei nº 12.703/2012). O leitor deve dizer sozinho por que "6% ao ano" é uma taxa nominal, quanto ela vale efetiva (6,17%) e quanto vale contínua (5,99%). | O texto não explica a poupança: é teste de verdade. Contas conferidas (6,168% e 5,985%). |
| 3. Tese de fundo | "O contínuo não compete com o composto. É o limite dele." Mesma família da tese-mãe da série: a frequência é uma cláusula de cotação, não uma lei da natureza. | Família de "Capitalização não é lei da natureza. É cláusula." (texto anterior). Ok. |
| 4. Erro-alvo | Que a capitalização contínua é um regime à parte, mais agressivo ou mais preciso que o composto, e que capitalizar com mais frequência ("rende todo dia") sempre aumenta o rendimento de forma relevante. | Específico e crível: é a apresentação de livro-texto (regimes em capítulos separados) e a frase de propaganda. Dois erros num campo; o texto trata cada um numa seção. |
| 5. Ferramenta prática | Quarta pergunta antes de qualquer taxa (efetiva, nominal ou contínua?); conversões nominal ↔ efetiva ↔ contínua; funções EFETIVA, NOMINAL, LN e EXP; r = ln(1 + i) e T = du/252 para Black-Scholes; regra de bolso: dobrar a frequência corta pela metade a distância até o teto. | Tudo está em "Uma pergunta antes das outras três". O truncamento da LTN é extra, fora da Ficha. |
| 6. Âncora de autoridade | Jacob Bernoulli, 1683 (MacTutor, Universidade de St Andrews); Manual de Apreçamento de Opções da B3, eq. (1.5); especificação do DI1 (taxa efetiva anual, base 252); Hull, cap. 4. | O corpo não cita o número da equação (M8). Etapa 7. |
| 7. Os dois lados do balcão | Quem cota a taxa (credor que cota nominal, B3 e tesourarias em efetiva 252, mesa de opções em contínua) × quem paga ou recebe a diferença (tomador do financiamento, investidor, quem compra ou vende a opção). Distribuidor: só de passagem, no "rende todo dia". | No corpo: "De um lado do balcão, a tesouraria… Do outro, a mesa de opções…". O lado do tomador do financiamento só aparece na abertura e no quadro final (os 68 pontos-base). Distribuidor: ver alerta no briefing. |
| 8. Ponte de série | Vem de "A Corda e o Arco" (o gancho prometia frequência, 12,68% e o teto de 15,03%) → aponta para o FIDC, adiado lá em uma frase. | "Vem de" conferido no `post.md` de 02/11. "Adiado lá em uma frase" não está nesse `post.md` (ver briefing). Etapa 7. |

**Verificação: a sequência entrega o campo 1?**

| Competência | Onde o texto a produz |
|---|---|
| converter nominal ↔ efetiva | "Nominal, frequência, efetiva" (j, m, j/m, i; a fórmula; os 12,68%; a *over* como nominal diária) → as cinco taxas equivalentes em "Mesma curva, outra etiqueta" → EFETIVA e NOMINAL na planilha |
| converter efetiva ↔ contínua | "De onde vem o e" (o limite e^j; dM/dt = jM) → "Mesma curva, outra etiqueta" (r = ln(1,14) = 13,10%, identidade, não aproximação) → LN e EXP na planilha |
| avaliar se a frequência pesa | "Rende todo dia não é render mais" (R$ 9.342,03 → R$ 887,05 → R$ 44,72; a distância cai à metade; numa taxa efetiva a frequência já foi paga) → "Onde mora o erro" (menos de meio ponto-base contra 103) → os três casos do quadro final (converter, ignorar, traduzir) e a regra de bolso |
| traduzir o DI para o modelo | "Por que a mesa de opções fala contínuo" (rₙ = ln(1 + TPreₙ), Tₙ = DUₙ/252; três conveniências) → "Onde mora o erro" (o exemplo de opção) → a linha "DI futuro → Black-Scholes" da planilha |
| teste de transferência (poupança) | Fecho. Exige reconhecer uma nominal construída por multiplicação (0,5% × 12, o mesmo gesto da *over*: taxa do dia × 30, já visto na Anatomia), compor (1,005^12) e passar ao contínuo (ln). O leitor viu os três passos. |

Entrega. Ponto possível para a etapa 5: todos os exemplos de nominal partem de uma taxa "ao ano"
(12%, 14%) dividida por m; a poupança parte de uma taxa mensal que o leitor multiplica. O gesto
inverso aparece uma vez, na *over*. É raciocínio a transferir, não conteúdo que falte.

## Mapa de movimentos

| Seção do rascunho | Movimento | Ato do arco | O que prova |
|---|---|---|---|
| Abertura (sem H2) | 1 — Abertura (modo B, com caso histórico) | Gancho → contexto | A conta pendente (12% → 12,68%; "Você paga os 12,68%"); a pergunta empurrada (todo dia, cada segundo); Bernoulli, 1683, com 100% ao ano; a promessa de explicar o du/252 como caso particular e a taxa do manual de opções. Pergunta-âncora: "o rendimento cresce sem limite?" |
| Dois motores rivais | 2 — O Mito | Setup | A versão que circula (composto é o mundo real; contínuo é outro bicho, mais agressivo ou mais preciso); a autocorreção da série ("Devo uma correção"); tese isolada: "O contínuo não compete com o composto. É o limite dele." |
| Nominal, frequência, efetiva | 3 — A Anatomia (matemática) | Contexto | Os três nomes (j, m, i) e a fórmula; a conta da abertura; a *over* como nominal; as cordas emendadas numa linha quebrada. |
| ↳ A escada de Bernoulli | 3 (cont.) | Ação crescente | A escada (2 → 2,7146), degraus cada vez menores, o teto de 3 pelo binômio, o topo e = 2,71828; `graf-02`. Fecha com a frase-sinal (§5.3). |
| De onde vem o e | 4 — De onde vem a fórmula e a hipótese | Ação crescente | Com taxa qualquer, o limite é e^j (15,03% para 14% nominais); pela equação dM/dt = jM, a hipótese embutida: nenhum centavo parado, tudo reinvestido à mesma taxa. |
| ↳ Mesma curva, outra etiqueta | 5 — Ponto Cego, contra o vizinho (composto efetivo × contínuo) | Clímax conceitual | (1 + i)^t = e^(rt) é identidade; as cinco etiquetas para 14% efetivos; a fama de "mais agressivo" vem de comparar o mesmo número em duas etiquetas. Nasce a etiqueta. |
| ↳ Um aviso de vocabulário | 5 (cont.) | Clímax | "Exponencial" quer dizer composto na B3 e contínuo no manual de opções da mesma B3: "As duas são exponenciais." |
| Rende todo dia não é render mais | 5 — a segunda metade do erro-alvo (nominal × efetiva) | Resolução do primeiro ciclo | Quanto vale cada degrau em R$ 1 milhão; a regra da metade; o CDI capitaliza todo dia, mas a taxa DI já é efetiva: a frequência já foi paga; o erro de varejo (14%/252 → 15,02%); `graf-01`. |
| Por que a mesa de opções fala contínuo | 4 — no bloco de modelagem: quem usa, para quê | Ação crescente (segundo ciclo) | O manual da B3 traduz o DI1 para r = ln(1 + TPre), T = DU/252; mesma curva, outra etiqueta; três conveniências (soma, cálculo diferencial, volatilidade); Hull: conveniência, não precisão. |
| ↳ Onde mora o erro | 5 — no bloco de modelagem: a passagem de etiqueta | Clímax prático | Os dois lados do balcão; o DI a 14% posto direto como r vale 15,03%; o exemplo da opção (+3,1% na compra, −6,0% na venda); menos de meio ponto-base contra 103. "O perigo nunca foi a frequência. É a etiqueta." |
| Uma pergunta antes das outras três | 8 — A Prateleira (a conta na planilha) | Resolução prática | A quarta pergunta; três casos (converter, ignorar, traduzir); as fórmulas de planilha; a regra de bolso; o truncamento da LTN ("até a precisão é cláusula"). |
| Fechamento: o topo da escada | 9 — Síntese + ponte (absorve o 7) | Fechamento | Retoma Bernoulli, Euler e a escada; os 14% e os 13,10% como o mesmo dinheiro; refrão isolado; exercício da poupança; ponte para o FIDC; CTA de encaminhamento. |
| Para continuar aprendendo | 10 | — | Quatro itens, três livros (Maor, Hull, Assaf Neto) e o MacTutor. Atende a §5.7. |

**Opcionais:** o 6 (Materialidade) não existe, e está certo: o tema é conceitual, a tese não
depende de escala, e a ordem de grandeza vem das contas em R$ 1 milhão e em pontos-base. O 7 não
tem seção própria porque a abertura é modo B; o 9 faz o anel (Bernoulli, os 12,68%).

**Ordem:** 1 → 2 → 3 → 4 → 5 → 5 → 4 → 5 → 8 → 9 → 10. São dois ciclos 4 → 5: o da taxa
(frequência, etiqueta) e o do modelo (a mesa de opções). O segundo usa a identidade provada no
primeiro, então a ordem se sustenta. Nada a propor.

**Arco (versão completa, `references/tecnicas-narrativas.md`):** gancho (a conta pendente) →
contexto (Bernoulli, a anatomia) → ação crescente (a escada, o e) → clímax (mesma curva, outra
etiqueta; onde mora o erro) → resolução (a quarta pergunta) → fechamento técnico (tese, exercício,
ponte). O fechamento é o da voz técnica.

## Subtítulos (como no rascunho)

- H2 "Dois motores rivais" (cerca de 90 palavras)
- H2 "Nominal, frequência, efetiva" (cerca de 440 com o H3) · H3 "A escada de Bernoulli"
- H2 "De onde vem o e" (cerca de 440 com os H3) · H3 "Mesma curva, outra etiqueta" · H3 "Um aviso
  de vocabulário"
- H2 "Rende todo dia não é render mais" (cerca de 250)
- H2 "Por que a mesa de opções fala contínuo" (cerca de 590 com o H3) · H3 "Onde mora o erro"
- H2 "Uma pergunta antes das outras três" (cerca de 195)
- H2 "Fechamento: o topo da escada" (cerca de 215)
- H2 "Para continuar aprendendo"

Dois H2 ficam para a etapa 6 (rótulo de movimento e lista de termos; ver alertas do briefing). O
H3 "Mesma curva, outra etiqueta" carrega o clímax do texto dentro de um H2 que promete outra coisa
("De onde vem o e"); a etapa 5 avalia se o clímax fica escondido.

## Três pilares

- **Dado:** manual de opções e especificação do DI1 (B3), metodologia do Tesouro (LTN), Lei nº
  12.703/2012, Bernoulli e Euler (MacTutor), Hull; contas próprias declaradas como tal.
- **Narrativa:** a pergunta de Bernoulli em 1683, a conta pendente da série e os dois lados do
  balcão (a tesouraria que cota e a mesa que precifica).
- **Visual:** `graf-02` e `graf-01` (abaixo).

## Visuais — decisão pelo critério

Os ids são os do rascunho. No texto, `graf-02` vem antes de `graf-01`.

### `graf-02` — a linha quebrada de Bernoulli (M4)

- **Onde:** H3 "A escada de Bernoulli", onde o rascunho já tem o pedido: depois de "Do diário para
  o capitalizado a cada hora, ganha menos de quatro milésimos." e antes de "Bernoulli mostrou, com
  o binômio de Newton…". O rascunho anuncia a figura sem dois-pontos; a etapa 4 confere o anúncio
  no padrão da série.
- **Pergunta:** como as linhas quebradas de 1, 2, 4 e 12 cordas se aproximam, por baixo, da curva
  contínua, sem passar de 2,718?
- **Critério:** há série numérica real (o capital ao longo do ano, de 0 a 1, para cada m, e a
  curva e^t, por conta própria) com métrica central no eixo → **gráfico**. Diagrama perde: as
  formas comparadas são a própria métrica, não geometria sem número. Infográfico perde: uma peça
  carrega o ponto. O rascunho chama a peça de "Ilustração", mas o conteúdo é dado e o id já é
  `graf-02`; este pipeline não produz ilustração (`.claude/agents/prompts-visuais.md`).
- **Forma (sugestão para a etapa 8):** ênfase na curva contínua (`color.grove.500`, o teto que a
  escada persegue), linhas quebradas em `color.neutral.slate`, rótulo direto no fim de cada uma (2;
  2,25; 2,44; 2,61; 2,718), sobre Chalk (`brand/DESIGN.md` §10).
- **Cuidado de precisão:** no primeiro subperíodo todas as linhas coincidem com 1 + t (a 100% ao
  ano, o juro corre igual até o primeiro corte). "Cada linha quebrada fica abaixo da seguinte" vale
  como "nunca acima". O alt-text e a etapa 7 cuidam disso.
- **Dados:** cálculo próprio; CSV gerado na etapa 8.

### `graf-01` — a convergência para o teto (M5)

- **Onde:** H2 "Rende todo dia não é render mais", onde o rascunho tem o "embedded content":
  depois de "Volte aos 14% nominais e suba com eles a escada de Bernoulli." e antes de "Em R$ 1
  milhão por um ano…". A frase de anúncio já existe; a etapa 4 confere os dois-pontos.
- **Pergunta:** quanto rende, efetivo ao ano, uma taxa nominal de 14% capitalizada m vezes, e quão
  rápido isso encosta no teto de 15,03%?
- **Critério:** há série numérica (efetiva por m: anual, semestral, mensal, diária, até o teto
  e^0,14 − 1) → **gráfico**. Diagrama perde: há métrica central. Infográfico perde: uma peça
  carrega o ponto. O rascunho já pede imagem exportada.
- **Para a etapa 8:** o `scripts/checar_post.py` exige `rangemode="tozero"` ou exceção escrita. Com
  o eixo da taxa efetiva a partir de zero, a subida de 14% para 15,03% some. Duas saídas: exceção
  escrita, ou eixo com a distância até o teto (1,03 → 0,54 → 0,28 p.p. …), que começa em zero e
  mostra a regra da metade. Decisão da etapa 8, que não roda nesta avaliação.

### O que não vira visual

- **As cinco taxas equivalentes** (14,000% → 13,103%): ficam como lista. Cinco valores, um por
  linha, e o ponto (os números descem e encostam nos 13,10%) se lê na lista; um terceiro gráfico
  espelharia o `graf-01`. Não é tabela, então não há conversão a fazer.
- **O exemplo de opção** (compra e venda, com 13,10% e 14%): prosa, como no rascunho.
- **Os blocos de planilha:** ficam como bloco de código.
- **Os dois lados do balcão** (tesouraria × mesa de opções): duas entidades e uma passagem; a prosa
  carrega. Um diagrama não acrescentaria relação nova.
- **A escada e a etiqueta como imagem:** metáforas do autor; este pipeline não produz ilustração.

## O que fica de fora

- 252, 360 e 365 como frequência: são régua, já tratada nos dois textos anteriores (M15).
- A frase do MacTutor sobre o "primeiro número definido por limite" (M15).
- O fator "Exponencial de Dias" da ANBIMA, trocado pela metodologia do Tesouro (M15).
- Juro simples e convenção linear: texto anterior.
- A prova formal da existência do limite: fica para o apêndice do Maor, na bibliografia.
- A dedução do Black-Scholes: só a taxa de entrada interessa.
- Taxa a termo e curva: só mencionadas ("basta subtrair").
- O FIDC: próximo texto.
- A linha pessoal sobre o e (T4).
- A nota do Substack (M16): distribuição.

## Tensões registradas nesta etapa

Nenhuma nova. A decisão de profundidade (M13) foi respondida no briefing (T3, regra fixa).
