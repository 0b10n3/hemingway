# Etapa 5 — Crítica editorial (developmental)

Subagente `critico-editorial`, rodada de avaliação (Fase E, `evals/editorial/SIMULACAO.md`). Objeto:
`04-draft-v1.md` (linhas citadas são as desse arquivo). Entradas: `01-briefing.md` (voz ensaística em
registro técnico, linha Notas de um Professor), `02-estrutura.md` (Ficha de Saída) e `03-pesquisa.md`.
Linha Notas: a validação argumentativa da Spoiler não se aplica. Diagnóstico, sem redação nova.

O que se sustenta e não vira item: a tese em refrão aparece cedo (48) e volta no fecho (197); a voz é uma
só, com primeira pessoa restrita à costura de série; os três pilares estão presentes (dado com fonte e
cálculo próprio, arco de enigma a fecho, dois gráficos com métrica real); o texto não abre pela
metodologia; o achado mais forte (a régua linear paga mais abaixo de um período) está no título e no
enigma da abertura, não enterrado. A sequência entrega as duas metades da competência de saída.

---

## 1. A resposta à pergunta-âncora não é provada pela seção que deveria prová-la

- **Localização:** abertura (38, "Por quê?"), "A virada de 1998" (100–104) e fecho (195).
- **Diagnóstico:** o gancho promete explicar por que o Brasil adotou por norma a régua composta, mas "A
  virada de 1998" documenta só a anualização da Selic (de taxa mensal para anual em base 252), sem
  estabelecer que régua vigorava antes, e o fecho responde com um motivo ("a que não se contradiz de um
  prazo para o outro") que é propriedade matemática mostrada em 96, não razão do regulador mostrada em
  fonte: é salto da propriedade para o motivo.
- **Severidade:** `alta`.
- **Nota:** o único "antes" da seção é o `[VERIFICAR]` da over mensal × 30 (100), sem fonte segundo a
  etapa 3; pela regra fixa da etapa 10 esse trecho cai, e a seção fica sem o regime anterior. A pesquisa
  (Divergência 1) traz Garcia dando outro motivo (volta à cotação anual com inflação baixa) e dizendo que
  "a medida do BC não alterou os princípios da matemática financeira". A frase de 100 ("O Brasil chegou a
  essa régua por decisão do regulador") tem o mesmo problema. Pede também olhar de fato na etapa 7.

## 2. O enigma da abertura espera mil palavras pela explicação

- **Localização:** do mito (44–46, "As duas afirmações são falsas. A primeira, entre zero e um período")
  até "A barriga da curva" (124).
- **Diagnóstico:** entre a afirmação de que o mito é falso e a prova está toda a seção "Quem escolhe a
  régua" (88–122: fatiamento, 1998, cupom cambial, Treasuries, taxa legal, Susep, ANBIMA), de modo que o
  leitor recebe a história institucional das réguas antes de entender por que a linear pagou R$ 2.292,17
  a mais no próprio exemplo da abertura.
- **Severidade:** `média`.

## 3. "E o contínuo" não serve ao argumento e é onde o leitor desiste

- **Localização:** subseção "E o contínuo" (116–120).
- **Diagnóstico:** Black-Scholes, gregas, a ETTJ da Susep em taxa contínua e o Svensson da ANBIMA em base
  252 não sustentam nem a barriga nem a cláusula, chegam no fim de uma sequência de quatro subseções
  institucionais e são o ponto em que um leitor do `#GENZ-GREED` sem cálculo para de ler antes do clímax.
- **Severidade:** `média`.

## 4. Norma que o argumento não usa, com ressalva trazida pela pesquisa

- **Localização:** "A virada de 1998", segundo parágrafo (104), da abertura até "títulos corrigidos pelo
  dólar".
- **Diagnóstico:** o Comunicado BCB nº 7.684, com data e a exceção dos títulos cambiais acrescidas na
  etapa 4 a partir da pesquisa, é detalhe de norma que o argumento não usa (o mesmo caso das Resoluções
  5.295 e 5.296 em dividir-para-nao-correr-risco); só a frase final ("Hoje, Taxa DI, LTN… falam essa
  língua") serve ao texto.
- **Severidade:** `média`.

## 5. A barriga aparece antes da seção da barriga, sem ligação entre as duas

- **Localização:** "O prazo quebrado" (78–86) e "A barriga da curva" (124–140).
- **Diagnóstico:** os R$ 2.613,08 a favor da convenção linear no ano e meio são o mesmo fenômeno da
  barriga (juro simples na fração paga mais que o composto), mas o texto o apresenta como detalhe de
  livro-texto ("segundo capítulo de qualquer livro") e não o retoma quando explica a barriga, de modo que
  a subseção não prova nada no lugar em que está e a seção da barriga perde um segundo exemplo já pago.
- **Severidade:** `média`.

## 6. A costura de série se contradiz dentro do próprio texto

- **Localização:** abertura (22–26, "Nunca expliquei de onde ele vem"), "Resta medir t" (74), "Três
  perguntas antes de qualquer taxa" (164, "Como nos textos anteriores… três perguntas"; 180–191,
  planilha e calendário) e fecho (201, "Com o du/252 explicado").
- **Diagnóstico:** a premissa da abertura (o du/252 nunca foi explicado) é desmentida pelo próprio texto
  em 164, que atribui aos textos anteriores o quadro de perguntas de regime, base e dias, e a seção de
  ferramenta repete contagem de dias e calendário que o post de 30/10 já cobriu, de modo que a promessa
  "de onde ele vem" vale para o regime composto e não para a contagem.
- **Severidade:** `média`.
- **Nota:** a tensão T2 do briefing (regra fixa: manter) cobre a relação com o post de 30/10; o item aqui
  é a contradição interna, entre 24 e 164, que existe mesmo sem olhar o arquivo da série.

## 7. A prova para quem não fez cálculo é delegada a um gráfico que não a mostra

- **Localização:** "A barriga da curva" (130, "quem não fez, pode confiar no desenho") e `graf-01` (132).
- **Diagnóstico:** o texto entrega a demonstração da tese central ao desenho, mas a distância máxima é de
  R$ 2,29 num eixo de cerca de R$ 323 (nota da etapa 2), invisível na escala verdadeira, então o pilar
  visual do clímax depende de uma decisão de peça ainda não tomada.
- **Severidade:** `média`.
- **Nota:** a etapa 8 não roda nesta rodada (desvio 2 da simulação); o item registra a dependência
  estrutural, não a peça.

## 8. "Três réguas" promete três e o argumento usa duas

- **Localização:** H2 "Três réguas para o mesmo tempo" (50), "A barriga da curva" (128, "As duas
  réguas") e "Três perguntas" (166, "linear ou exponencial").
- **Diagnóstico:** a contínua é definida e ganha subseção, mas fica fora da barriga, da bola de neve e do
  quadro de perguntas; no gráfico ela é só contexto tracejado.
- **Severidade:** `baixa`.

## 9. O "você acertou" da abertura e o vizinho do ponto cego ficam longe do leitor

- **Localização:** abertura (32, "Existe um mercado inteiro na B3 que pagaria pelo menos isso") e
  "A barriga da curva" (136–138).
- **Diagnóstico:** o mercado linear que valida a resposta R$ 70 mil é o cupom cambial (taxa em dólar,
  derivativo de mesa), e o vizinho do contraste é "uma operação" sem nome que mistura o efeito de regime
  com o de base (dias corridos sobre 360), separados só no parágrafo seguinte; o caso linear que toca o
  leitor (a fração de mês de uma dívida, a taxa legal da CMN 5.171) está em outras seções.
- **Severidade:** `baixa`.

## 10. Treasuries como terceiro exemplo de régua linear

- **Localização:** "Onde o linear sobrevive", segundo parágrafo (112).
- **Diagnóstico:** o juro acumulado dos títulos americanos não acrescenta nada que o cupom cambial e a
  taxa legal já não provem, e é o único exemplo da seção sem consequência para quem lê no Brasil.
- **Severidade:** `baixa`.

## 11. O teste de transferência depende de um termo que o texto não ensina

- **Localização:** fecho (199).
- **Diagnóstico:** o exercício pede reconhecer na "taxa nominal" a divisão linear da taxa anual composta
  mês a mês; as peças estão no texto (a divisão linear em 92 e 138, a composição em 96), mas o nome não
  aparece antes do exercício, o que a etapa 2 já tinha registrado como ressalva.
- **Severidade:** `baixa`.

---

**Contagem:** 1 `alta`, 6 `média`, 4 `baixa`.

**Veredito:** precisa voltar para a etapa de estrutura: a pergunta-âncora do gancho (o porquê de 1998)
não é respondida por evidência no corpo.
