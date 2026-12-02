# Etapa 4 — Draft v1 (integração, não reescrita)

**Rodada de avaliação** (Fase E, retrospectiva), sem autor: decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`. **Voz:** ensaística em registro técnico (etapa 1). A prosa é do
autor (etapa 0): argumento, ordem e frases ficam como chegaram. Esta etapa faz só as intervenções
listadas nas notas ao final: os dois marcadores do corpo (#4 e #5), as duas precisões que a etapa 3
marcou `entra no texto` com algo a mudar (itens 4a e 18), as duas glosas curtas e os dois
placeholders decididos na etapa 2. Os demais itens `entra no texto` (1, 4, 5, 6, 7, 8, 13, 14, 15,
16, 24, 25, 26) confirmam o que o texto já diz e não mudam nada; o item 20 também não muda nada (ver
"Item 20" nas notas). O que a etapa 3 marcou como `contexto para o autor` (a lei que encurta a régua
no meio do contrato, o recálculo da B3 em 2024, Garcia sobre fevereiro e julho, os truncamentos, o
30/360 dos corporativos, a Paixão de Cristo no comentário do código, a versão posterior do OC 055)
**fica fora do texto**: é da etapa 5 e da 7. A forma (parágrafos acima de ~60 palavras, aspas retas,
travessão na bibliografia, "Se fosse para levar uma única ideia", prefixo "Na prática:" no H2) fica
para a etapa 6, como o briefing pede.

---

# Você está contando os dias úteis errado (e isso está custando dinheiro)

*Por que o juro brasileiro não corre no sábado, por que "12% ao ano" quase nunca rende 12% em um ano e como impedir que o calendário errado entre no seu código.*

---

Uma LTN (Letra do Tesouro Nacional, o título público prefixado) comprada a 12% ao ano no primeiro dia útil de 2026 e levada até o vencimento, em 1º de janeiro de 2027, entrega 11,85% no período.

Ninguém errou a conta. Ninguém ficou com a diferença.

Acontece que 2026 tem 249 dias úteis. E a taxa da LTN não é "12% a cada ano do calendário". É 12% a cada 252 dias úteis. Faltaram três.

Se essa frase soou estranha, este texto é para você. Se soou óbvia, talvez ele seja para o júnior que senta do seu lado. O problema do professor é que ele esquece que foi aluno.

[[ESCREVER: abertura, depois de "O problema do professor é que ele esquece que foi aluno." · a primeira vez que uma conta sua não bateu com a tela da mesa por causa do calendário (o pivô pessoal da abertura) · sem fato externo: é memória do autor · ~40 a 60 palavras]]

## "12% ao ano" de quê?

Uma taxa de juros, sozinha, não é informação completa. É um número esperando uma régua.

"12% ao ano" só vira dinheiro quando alguém responde a duas perguntas:

1. **Quanto tempo passou, medido em "anos"?** Essa é a convenção de contagem de dias (*day count*).
2. **Como a taxa se aplica a esse tempo?** Essa é a convenção de capitalização: linear ou composta.

O mercado mistura as duas o tempo todo, inclusive em sala de aula. "No Brasil é 252 composto, lá fora é 360 linear" soa como uma coisa só. São duas.

## A régua e o motor

Pense na contagem de dias como uma **régua**. Ela recebe duas datas e devolve uma fração de ano, que vou chamar de τ (tau).

- Régua brasileira, **DU/252**: τ = dias úteis ÷ 252.
- Régua do mercado monetário internacional, **Actual/360**: τ = dias corridos ÷ 360.
- Régua dos títulos corporativos americanos, **30/360**: todo mês vale 30 dias, e o ano, 360.

A capitalização é o **motor**. Ele recebe τ e a taxa e devolve o fator que multiplica o seu dinheiro.

- Motor composto: Fator = (1 + i)^τ
- Motor linear: Fator = 1 + i × τ

Régua e motor são peças independentes. Trocar uma não troca a outra. O mercado monta combinações diferentes conforme o produto, e é por isso que vale aprender as duas peças separadas, e não o "pacote".

Na renda fixa brasileira em reais (Selic, DI, títulos públicos, CDB, debêntures, futuro de DI), a combinação padrão é **régua DU/252 com motor composto**:

$$\text{Fator} = (1 + i)^{du/252}$$

E, para um título prefixado que paga um valor de face VF no vencimento (R$ 1.000 numa LTN, 100.000 pontos num contrato de DI1), o preço unitário hoje é:

$$PU = \frac{VF}{(1 + i)^{du/252}}$$

Aqui, *du* é o número de dias úteis entre a data de liquidação (inclusive) e a data de vencimento (exclusive). Guarde o "inclusive/exclusive": ele volta mais adiante, no código.

## Por que o relógio para no sábado

A explicação que mais me ajudou não está em nenhuma fórmula. Está no próprio DI.

A taxa DI é a média dos empréstimos entre bancos pelo prazo de **um dia útil**. O banco que empresta na sexta recebe o dinheiro de volta na segunda. Entre uma ponta e outra, não existe liquidação. Logo, existe uma única "diária" cobrindo sexta, sábado e domingo.

O fim de semana não é de graça. Ele está embutido no período da sexta.

Em outras palavras: no mercado brasileiro, o "dia" financeiro não tem 24 horas. Ele é o intervalo entre duas liquidações. Como praticamente toda a renda fixa em reais é precificada a partir do DI e da Selic, a régua natural passa a ser o dia útil.

E de onde vem o 252? De uma decisão do Banco Central. Até 1997, a Selic era expressa como taxa ao mês, um hábito herdado da hiperinflação. A Circular BCB nº 2.761, de junho de 1997, mudou a forma de expressar a taxa para **anual, base 252 dias úteis**, a partir de 1º de janeiro de 1998. A B3 descreve essa base como um ano de 12 meses de 21 dias úteis.

Repare no detalhe: 252 é uma convenção, não uma contagem. Em junho de 1997, o economista Márcio Garcia (PUC-Rio) já apontava que 1998 teria 249 dias úteis, enquanto a fórmula usava 252. Quase três décadas depois, o calendário continua não colaborando:

![Gráfico: Dias úteis por ano no calendário ANBIMA, de 2024 a 2028, contra a base de 252](graf-01)

É daí que vem a LTN do começo do texto. Uma taxa "ao ano, base 252" é uma taxa por 252 dias úteis. Num ano com 249, você recebe 1,12^(249/252) − 1 = **11,85%**. Num ano com 253, como foi 2024, receberia 12,05%. A taxa é a mesma. O ano é que muda de tamanho.

## Quanto custa a régua errada

Vamos a um exemplo concreto. Um CDB prefixado:

- **Valor aplicado:** R$ 100.000,00
- **Taxa:** 12,00% ao ano, base 252
- **Aplicação:** 01/10/2026 (quinta-feira)
- **Vencimento:** 01/12/2026 (terça-feira)

São 61 dias corridos. Mas o intervalo atravessa três feriados nacionais em dia de semana: 12 de outubro (segunda), 2 de novembro (segunda) e 20 de novembro (sexta). Tirando sábados, domingos e esses três feriados, com a aplicação incluída e o vencimento excluído, sobram **40 dias úteis**.

Agora veja o que acontece quando o mesmo número, 12%, é lido com réguas e motores diferentes:

![Gráfico: CDB de R$ 100 mil a 12% lido em quatro combinações de régua e motor, com o resgate e a diferença de cada uma](graf-02)

Num CDB de R$ 100 mil, a régua errada promete entre R$ 97 e R$ 218 que o contrato não vai pagar. Numa carteira de R$ 100 milhões, a mesma confusão gera uma divergência entre R$ 96,9 mil e R$ 218,2 mil na marcação, em dois meses.

Agora a parte que eu acho mais bonita. Inverta a pergunta: qual taxa, em cada régua, produz exatamente os R$ 1.815,15 de juros que esse CDB paga?

- 12,00% ao ano em DU/252 composto
- 11,36% ao ano em DC/365 composto
- 11,20% ao ano em DC/360 composto
- 10,71% ao ano em DC/360 linear

Mesmo dinheiro, quatro números. Nenhum está errado. Errado é ler um número com a régua do outro.

> *Nota de rigor: ignorei aqui os truncamentos de casas decimais que cada emissor e a própria ANBIMA aplicam no fator e no PU. Eles mexem nos centavos, não na conclusão.*

## ANBIMA ou B3? Duas perguntas diferentes

Quem vai automatizar essa conta esbarra cedo numa dúvida: existem dois calendários "oficiais" circulando, o da ANBIMA e o da B3. São o mesmo?

Quase. E o "quase" importa, porque eles respondem a perguntas diferentes.

- **Calendário ANBIMA** responde: *o juro correu hoje?* É o calendário bancário nacional. Pela Resolução CMN nº 4.880/2020, não são dias úteis para o mercado financeiro os sábados, os domingos, os feriados nacionais, a segunda e a terça de Carnaval e o Corpus Christi. Feriados estaduais e municipais não entram.
- **Calendário B3** responde: *a bolsa abriu hoje?* São os dias de pregão.

Na maior parte do ano, os dois coincidem. As diferenças estão em dois lugares:

**1. Feriados de São Paulo (até 2021).** A B3 fechava em 25 de janeiro, 9 de julho e 20 de novembro. Nesses dias, o juro corria normalmente no resto do país, mas a bolsa estava parada. A partir de 2022, a B3 passou a funcionar nos feriados municipais e estaduais paulistas. E, desde 2024, o 20 de novembro virou feriado nacional (Lei nº 14.759/2023), então hoje ele fecha os dois calendários.

**2. Fim de ano (todo ano).** A B3 não tem pregão em 24 de dezembro nem no último dia útil do ano. No calendário ANBIMA, os dois são dias úteis: o sistema interbancário funciona, a taxa DI é apurada e o juro corre. No último dia útil, as agências não abrem ao público, mas as operações entre instituições seguem.

A própria B3 faz essa separação no contrato de futuro de DI. A especificação define "Dia Útil" pela Resolução CMN 4.880 e "Dia de Sessão de Negociação" como dia com pregão. Quando há mais de um dia útil entre duas sessões, o ajuste acumula mais de uma Taxa DI. Ou seja: até a bolsa usa o calendário bancário para contar juros.

Em números: dezembro de 2026 tem **22 dias úteis** no calendário ANBIMA e **20 dias de pregão** no da B3. Se você acumular os juros de um CDB de R$ 100 mil a 12% usando o calendário da B3, vai "perder" dois dias úteis, cerca de R$ 90 no mês. Numa carteira de R$ 100 milhões, R$ 90 mil.

A regra prática:

- **Para acumular juros e precificar renda fixa:** calendário ANBIMA.
- **Para saber quando dá para negociar ou liquidar algo listado em bolsa:** calendário B3.

## Na prática: Python sem cair em armadilhas

Quatro armadilhas que já vi em código de gente boa.

**Armadilha 1: dia útil sem feriado.** `numpy.busday_count` só tira sábado e domingo se você não passar a lista de feriados. No `pandas.bdate_range`, passar a lista não basta: ela só vale junto com uma frequência customizada.

```python
import numpy as np

np.busday_count("2026-10-01", "2026-12-01")
# 43 — contou 12/10, 02/11 e 20/11 como dias úteis
```

No nosso CDB, isso viraria 43 dias úteis em vez de 40, e um resgate R$ 137 acima do contratado.

**Armadilha 2: o calendário certo para a pergunta errada.** Usar o calendário da B3 para acumular juros. Já vimos o custo acima.

**Armadilha 3: as pontas.** Lembra do "inclusive/exclusive"? Quando o vencimento cai num feriado, a função pode não contar o que você espera. A LTN que vence em 1º de janeiro de 2027 (feriado) é paga em 4 de janeiro, e o intervalo tem 249 dias úteis, porque 31 de dezembro conta. Mas:

```python
from bizdays import Calendar

cal = Calendar.load("ANBIMA")

cal.bizdays("2026-01-02", "2027-01-01")                 # 248
cal.bizdays("2026-01-02", cal.following("2027-01-01"))  # 249
```

O remédio é simples: leve a data de vencimento para o dia útil seguinte (`following`) antes de contar.

**Armadilha 4: o calendário tem data de validade.** Na versão 1.0.19 do `bizdays` (a mais recente no PyPI enquanto escrevo), o calendário da B3 termina em 31/12/2026. Qualquer data depois disso levanta um `DateOutOfRange`. O da ANBIMA vai até 2099. Se o seu código usa o calendário da B3, ele tem dois meses de vida. Confira:

```python
Calendar.load("B3").enddate      # datetime.date(2026, 12, 31)
Calendar.load("ANBIMA").enddate  # datetime.date(2099, 12, 25)
```

Com isso em mente, os dois caminhos limpos para o dia a dia:

### Caminho A: `bizdays`

A biblioteca de Wilson Freitas foi feita para essa realidade. É leve e já vem com os calendários ANBIMA e B3.

```python
from bizdays import Calendar

cal = Calendar.load("ANBIMA")

aplicacao  = "2026-10-01"
vencimento = cal.following("2026-12-01")  # garante que a ponta final é dia útil

du = cal.bizdays(aplicacao, vencimento)   # inclui a aplicação, exclui o vencimento
fator = (1 + 0.12) ** (du / 252)

print(du, round(100_000 * fator, 2))
# 40 101815.15
```

### Caminho B: `pandas` puro, com `CustomBusinessDay`

Se o ambiente não deixa instalar pacotes além da stack de dados, dá para fazer na mão. O preço é manter a lista de feriados você mesmo.

```python
import pandas as pd
from pandas.tseries.offsets import CustomBusinessDay

# Feriados bancários nacionais de 2026 (Resolução CMN 4.880/2020 + Lei 14.759/2023)
feriados_2026 = [
    "2026-01-01", "2026-02-16", "2026-02-17", "2026-04-03",
    "2026-04-21", "2026-05-01", "2026-06-04", "2026-09-07",
    "2026-10-12", "2026-11-02", "2026-11-15", "2026-11-20",
    "2026-12-25",
]

dia_util_br = CustomBusinessDay(holidays=feriados_2026)
dias = pd.date_range("2026-10-01", "2026-12-01", freq=dia_util_br, inclusive="left")

print(len(dias))
# 40
```

O `inclusive="left"` é o "aplicação inclusive, vencimento exclusive" escrito em pandas.

## Outros relógios

Três notas rápidas para quem quer enxergar além do DU/252.

**Lá fora, o juro não descansa.** Nos Estados Unidos, os juros correm no fim de semana. Os Treasuries usam Actual/Actual, os títulos corporativos usam 30/360 e o mercado monetário usa Actual/360, todos com acúmulo linear dentro de cada período. O treinamento de DI da B3 resume o contraste numa tabela: base 360 com contagem aproximada 30/360 ou correta dc/360, contra base 252 com du/252.

**Dois relógios no mesmo prédio.** Dentro da própria B3, o cupom cambial (o juro em dólar negociado aqui, nos contratos DDI e FRC) é cotado em taxa linear, base 360 dias corridos, enquanto o DI que entra na mesma conta corre em dias úteis. Na virada de um fim de semana, os dias corridos andam e os dias úteis não. Isso merece uma nota só para ele.

**O terceiro relógio: a rolagem.** Além de contar dias e capitalizar, existe a regra que decide para onde vai uma data que cai num feriado. Na renda fixa, ela vai para o dia útil seguinte. Nas opções sobre ações da B3, ela é antecipada. Exemplo fresco: em novembro de 2026, a terceira sexta-feira é o feriado de 20/11, e o vencimento das opções sobre ações foi antecipado para **quinta-feira, 19/11**. Quem planejou rolar na sexta vai encontrar a série já vencida.

## Antes de perguntar quanto rende

Se fosse para levar uma única ideia deste texto: antes de perguntar quanto rende, pergunte em que régua.

Quatro perguntas para fazer a qualquer taxa que chegar na sua mesa:

1. **Qual a contagem de dias?** DU/252, DC/360, DC/365, 30/360?
2. **Qual o regime?** Composto ou linear?
3. **Qual o calendário?** ANBIMA para juros, B3 para pregão.
4. **E as pontas?** A data inicial entra? A final sai? E se o vencimento cair num feriado?

Quem responde às quatro sem hesitar já entendeu algo que muita gente experiente só sabe aplicar no automático.

Se este texto te poupou uma conta errada, encaminhe para quem está começando na mesa. E me conte, nos comentários, a pior pegadinha de calendário que você já encontrou.

---

## Para ir além

- **ANBIMA — Metodologias ANBIMA de Precificação.** As fórmulas oficiais de PU e taxa em base 252 para LTN, NTN-F, NTN-B e LFT, com as regras de truncamento. [Link](https://www.anbima.com.br/data/files/5D/92/EC/E7/E82F971013C70F976B2BA2A8/Metodologias-ANBIMA-de-precificacao.pdf)
- **B3 — Programa de Treinamento DI, módulo "Taxas de Juros".** A comparação direta entre base 360 (30/360 e dc/360) e base 252 (du/252). [Link](https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/s_di_train_prog/02-taxas-de-juros.htm)
- **B3 — Ofício Circular 055/2024-PRE, contrato futuro de DI1.** A definição separada de "Dia Útil" (CMN 4.880) e "Dia de Sessão de Negociação". [Link](https://www.b3.com.br/data/files/FF/C5/51/86/158EE810C54843E8DC0D8AA8/OC%20055-2024%20PRE%20Contratos%20FE%20-%20Juros%20(PT).pdf)
- **Márcio G. P. Garcia (PUC-Rio), 30/06/1997.** O comentário escrito logo após a Circular BCB nº 2.761, com a observação dos 249 dias úteis de 1998. [Link](https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf)
- **Wilson Freitas — `bizdays` no PyPI.** A biblioteca usada nos exemplos. [Link](https://pypi.org/project/bizdays)
- **pandas — `CustomBusinessDay`.** A documentação oficial do caminho "na mão". [Link](https://pandas.pydata.org/docs/reference/api/pandas.tseries.offsets.CustomBusinessDay.html)
- **Banco Central — Resolução CMN nº 4.880/2020.** A norma que define o que é dia útil para o mercado financeiro. [Link](https://www.bcb.gov.br/estabilidadefinanceira/exibenormativo?tipo=Resolu%C3%A7%C3%A3o%20CMN&numero=4880)

---

*Os textos publicados na Syntaxis expressam exclusivamente minhas opiniões pessoais, formadas a partir da minha experiência profissional, e não representam a posição de meu empregador atual ou de empregadores anteriores. O conteúdo tem finalidade educacional e informativa: não constitui recomendação de investimento, análise de valores mobiliários ou consultoria financeira.*

---

## Notas da etapa 4

### Intervenções no texto do autor

| # | Trecho | Origem | Tipo | Mudança |
|---|---|---|---|---|
| 1 | "Uma LTN comprada a 12% ao ano…" | Etapa 2, nota 2 (regra 14) | Glosa curta | Acrescido "(Letra do Tesouro Nacional, o título público prefixado)" na primeira ocorrência. A frase não muda. |
| 2 | Marcador #4, `[NOTA DO AUTOR — espaço para uma memória sua…]` | Inventário da etapa 0; roteiro em `02-estrutura.md` | Instrução de escrita → roteiro | O marcador sai; entra `[[ESCREVER: …]]` no mesmo lugar, com o roteiro da etapa 2. É memória do autor: o pipeline não redige ("Prosa nova é do autor"). Na simulação ninguém escreve; a regra da etapa 10 corta o trecho. |
| 3 | "a combinação é **régua DU/252 com motor composto**" | Etapa 3, item 4a (`entra no texto`) | Ajuste de palavra | "a combinação é" → "a combinação padrão é". O *Caderno de Fórmulas* da B3 (28/06/2021, §5.4.1) aceita registrar CDB também em dias corridos, base 360 ou 365; DU/252 composto é o padrão, não a única régua. O resto do parágrafo e a fórmula ficam. |
| 4 | Tabela "Ano × Dias úteis no calendário ANBIMA" | Etapa 2, `graf-01` | Placeholder | A tabela sai (o Substack não tem tabela); entra o placeholder depois da frase com dois-pontos do autor ("o calendário continua não colaborando:"). Sem spec: a etapa 8 não roda (SIMULACAO, desvio 2). Os números ficam em `processo/00-leitura.md` para a etapa 8. |
| 5 | Tabela das quatro leituras do CDB | Etapa 2, `graf-02` | Placeholder | Idem, depois de "lido com réguas e motores diferentes:". |
| 6 | "`numpy.busday_count` e `pandas.bdate_range` só tiram sábado e domingo se você não passar a lista de feriados." | Etapa 3, item 18 (`entra no texto`) | Correção de fato (ajuste de trecho) | → "`numpy.busday_count` só tira sábado e domingo se você não passar a lista de feriados. No `pandas.bdate_range`, passar a lista não basta: ela só vale junto com uma frequência customizada." Doc do pandas 3.1.2: `holidays` "only used when custom frequency strings are passed". A pesquisa não diz qual string; o texto também não diz. A etapa 7 confere (o pandas não está instalado nesta máquina). |
| 7 | "o cupom cambial (DDI e FRC) é cotado" | Etapa 2, nota 2 (regra 14) | Glosa curta | → "o cupom cambial (o juro em dólar negociado aqui, nos contratos DDI e FRC) é cotado". Sentido conforme a página do DDI na B3 (DI acumulado contra variação cambial; etapa 3, item 25). |
| 8 | Marcador #5, `[CTA — sugestão: "…"]` | Tensão "CTA", regra fixa A (`01-briefing.md`) | Marcador resolvido | O texto sugerido entra como parágrafo, verbatim, sem colchete, sem rótulo, sem negrito e sem citação em bloco. |

Além disso, sem mexer em texto do autor: o H1 recebe o título decidido na etapa 1 (tensão "título",
A), e o subtítulo passa de "**Subtítulo:** …" a linha em itálico sob o H1 (vai ao front-matter na
etapa 9).

Nenhuma outra palavra mudou. Prosa nova de argumento: nenhuma.

**Item 20 da etapa 3 (`bizdays` 1.0.20 e 2.0.0, de 08/11/2026): sem mudança.** O item condiciona a
precisão à data de publicação. A data do post é 30/10/2026 (front-matter, etapa 0), quando a 1.0.19
era a mais recente: "a mais recente no PyPI enquanto escrevo", "dois meses de vida" e
`datetime.date(2026, 12, 31)` valem nessa data. Se a publicação passar de 08/11/2026, o trecho pede
atualização e o gate decide. Vai à etapa 7 com o item 21 (saídas `40.0`, `248.0` na 2.0).

### Contagem

- **Intervenções no texto do autor:** 8. Glosa curta 2 (#1, #7); ajuste de palavra 1 (#3); correção
  de fato 1 (#6); placeholder 2 (#4, #5); marcador resolvido 1 (#8); instrução de escrita convertida
  em roteiro 1 (#2).
- **`[[ESCREVER]]`:** 1 (marcador #4, memória do autor).
- **Outros marcadores no draft:** nenhum `[VERIFICAR]`, `[FAIXA]`, `[PREENCHER]` ou `[LINK`; nenhum
  `[NOTA DO AUTOR` ou `[CTA` (os dois saíram); 2 placeholders sem spec (`graf-01`, `graf-02`).

### Marcadores do inventário (etapa 0)

| # | Marcador | Estado |
|---|---|---|
| 1 | Linha editorial | Resolvido na etapa 1 (lido). |
| 2 | Títulos | Aplicado: H1 = "Abertura de e-mail". Busca orgânica e Nota do Substack ficam para a distribuição. |
| 3 | Subtítulo | Aplicado como está, em itálico sob o H1. |
| 4 | `[NOTA DO AUTOR — memória]` | Instrução de escrita atendida como roteiro `[[ESCREVER]]` (intervenção 2). Pendente do autor; bloqueante no `checar_post.py`. |
| 5 | `[CTA — sugestão]` | Aplicado verbatim no fecho (intervenção 8). |

### Para as etapas seguintes

- **Etapa 5 (crítica):** as cinco lacunas de forma de `02-estrutura.md` seguem como estão (deck sem
  tese, sem frase-sinal, fecho sem volta à LTN e sem exercício, sem costura de série, bibliografia
  fora da §5.7). O contraponto título × "Ninguém ficou com a diferença" (etapa 3, item 2) é dela.
- **Etapa 6 (linha e norma):** parágrafos longos ("E de onde vem o 252?", "A própria B3 faz essa
  separação", "**1. Feriados de São Paulo**", "**2. Fim de ano**"); aspas retas; os seis travessões
  de "Para ir além"; o H2 "Na prática: Python sem cair em armadilhas"; "Se fosse para levar uma única
  ideia deste texto:" (§7.2, uma ocorrência). O parêntese da intervenção 7 tem 11 palavras.
- **Etapa 7 (verificação):** a lista de `02-estrutura.md` ("Notas para as etapas seguintes", 3), mais
  a intervenção 6 (pandas), os itens 20 e 21 (versão do `bizdays`) e a base legal da Paixão de Cristo
  no comentário do Caminho B (etapa 3, item 13).
