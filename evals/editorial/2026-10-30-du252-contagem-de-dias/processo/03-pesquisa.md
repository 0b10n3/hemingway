# Etapa 3: Pesquisa

Slug: `2026-10-30-du252-contagem-de-dias-eval` · linha Notas de um Professor · acesso a todas as fontes em
**2026-12-02** · executor: subagente `pesquisador-editorial`. Esta é uma rodada de avaliação (Fase E, retrospectiva), sem
autor (`evals/editorial/SIMULACAO.md`).

**Escopo.** O rascunho já traz fonte para quase tudo (`02-estrutura.md`, nota 1). Este laudo confere em fonte primária
o que o texto afirma, aponta o que mudou ou pede precisão e traz contrapontos. Não acrescenta dado de que o argumento
não precisa. As contas do texto ficam para a etapa 7. Cada conta que fiz para conferir vai marcada **[cálculo do
pesquisador; recalcular na etapa 7]**.

**Três ressalvas de método:**

- **Data.** O texto é de 30/10/2026; as fontes foram acessadas em 02/12/2026. Fato posterior a 30/10 aparece com a data
  dele (item 20).
- **Corte.** O acesso à web acabou no meio da rodada (limite de uso da ferramenta) e a pesquisa foi retomada depois,
  no mesmo dia, para fechar as lacunas. O que ainda ficou sem fonte aberta está em "Não confirmado nesta rodada", no
  fim. Nada ali foi aproximado.
- **Bibliografia.** Não busquei livros: a tensão "bibliografia" foi decidida "manter os sete" (`01-briefing.md`).

---

## Abertura (sem H2)

**1. 2026 tem 249 dias úteis no calendário ANBIMA.** `entra no texto` (já está no texto; a fonte confirma; nada a
acrescentar)
- A página da ANBIMA traz 13 feriados nacionais em 2026. Doze caem em dia de semana (15/11 é domingo): 01/01 (qui),
  16 e 17/02 (Carnaval), 03/04 (Paixão de Cristo), 21/04, 01/05, 04/06 (Corpus Christi), 07/09, 12/10, 02/11,
  20/11 (sex) e 25/12 (sex). A página não informa o total de dias úteis.
  https://www.anbima.com.br/feriados/fer_nacionais/2026.asp
- 2026 começa numa quinta e tem 261 dias de semana; 261 − 12 = **249** **[cálculo do pesquisador; recalcular na etapa
  7]**. 1,12^(249/252) − 1 ≈ 11,849% e 1,12^(253/252) − 1 ≈ 12,050% **[cálculo do pesquisador; recalcular na etapa 7]**.
- O primeiro dia útil de 2026 é 02/01 (sexta). 01/01/2027 é sexta e feriado; o dia útil seguinte é 04/01/2027.

**2. Contraponto: "Ninguém ficou com a diferença" × o título "isso está custando dinheiro".** `contexto para o autor`
- **O que um crítico diria:** o investidor da LTN não perde nada. Todo ativo em DU/252 (CDI, Selic, LTN, CDB pré) anda
  os mesmos 249 dias úteis em 2026, então a comparação entre eles continua justa. A "perda" só aparece contra uma
  régua de dias corridos: a inflação do ano, um ativo lá fora, uma meta de "12% no ano".
- **Onde ele tem razão:** em parte. O custo que o texto mede ("Quanto custa a régua errada") é de quem lê o número com
  a régua errada, não do contrato. O corpo já diz isso ("Ninguém errou a conta"). A tensão fica no título, escolhido
  pela regra fixa.

## "12% ao ano" de quê?

**3. O próprio mercado junta régua e motor no mesmo nome.** `contexto para o autor`
- O treinamento de DI da B3 (módulo "Taxas de Juros", seção "Conversão Exponencial em 252 dias úteis") diz: "No
  Brasil, taxas de juros são baseadas em um ano de 252 dias úteis composto por 12 meses de 21 dias úteis, a chamada
  conversão exponencial 252."
- O rótulo junta contagem (252 dias úteis) e capitalização (exponencial). A tabela da mesma página separa "ano base"
  de "cálculo do número de dias", mas não separa o regime.
- Isso sustenta "O mercado mistura as duas o tempo todo". O texto afirma isso sem fonte, e a frase se sustenta sem
  ela. https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/s_di_train_prog/02-taxas-de-juros.htm

## A régua e o motor

**4. PU da LTN e do DI1; a ponta "inclusive/exclusive".** `entra no texto` (já está no texto; a fonte confirma) /
`contexto para o autor` (de onde vem o "exclusive")
- **ANBIMA, *Metodologias ANBIMA de Precificação* (capa de 05/05/2021), §22.1, LTN, p. 35.** Valor nominal no
  vencimento de R$ 1.000,00 e PU = VN / [(Taxa/100 + 1)^(du/252)], com "du = Dias úteis entre a data de liquidação
  (inclusive) e a data de vencimento". A ANBIMA não escreve "exclusive".
  https://www.anbima.com.br/data/files/5D/92/EC/E7/E82F971013C70F976B2BA2A8/Metodologias-ANBIMA-de-precificacao.pdf
- **B3, Ofício Circular 055/2024-PRE, Anexo I (DI1).** PO = 100.000 / (1 + i/100)^(n/252), com "n = número de Dias
  Úteis compreendidos no período entre a data da operação, inclusive, e a data de vencimento do contrato, exclusive".
  Cotação: "Taxa de juros efetiva anual, base 252 Dias Úteis, com três casas decimais". Link no item 16.
- **De onde vem o "exclusive":** ele está escrito na B3 e na *Metodologia de Cálculo* do Tesouro (Tabela 3, conferida
  em `posts/2026-11-23-a-peca-mais-simples/processo/03-pesquisa.md` e não reaberta aqui). Na ANBIMA, não.

**4a. O CDB pode ser registrado em outra régua.** `entra no texto` (precisão: DU/252 composto é o padrão, não a única
régua do CDB)
- O *Caderno de Fórmulas* da B3 para CDB, DI, LF e outros (atualização de 28/06/2021, §5.4.1, pp. 36 a 41) traz os
  critérios de cálculo do fator de juros aceitos no registro:
  - **"252 – número de dias úteis entre a data de início [...] e o próximo":** (i/100 + 1)^(dut/252);
  - **"252 – Número de meses [...] x 21":** a mesma base, contando meses de 21 dias úteis;
  - **"360 [...] ou 365 – Número de dias corridos entre a data de início [...] e o próximo":** (i/100 + 1)^(dct/360
    ou 365), com "Taxa de juros expressa em 360 ou 365 dias corridos";
  - **"360 ou 365 – Número de meses [...] x 30".**
  - https://www.b3.com.br/data/files/7D/A3/B2/BB/2054A710D25F12A7AC094EA8/CDBs-DIs-DPGE-LAM-LC-LF-LFS-LFSC-LFSN-IECI-RDB.pdf
- **O que isso muda:** o texto diz que, no CDB e nos outros títulos em reais, "a combinação é régua DU/252 com motor
  composto". Isso vale como padrão de mercado; o registro aceita também dias corridos em base 360 ou 365. Não li se há
  critério linear no caderno.
- O próprio CE 013/2024-VPC (item 9) fala dos instrumentos "com critério de cálculo em base 252 dias", o que pressupõe
  que existem outros.

## Por que o relógio para no sábado

**5. A Taxa DI vem de operações de um dia útil.** `entra no texto` (já está no texto; a fonte confirma)
- Segundo a metodologia de apuração da B3, a Taxa DI é apurada "com base nas operações de emissão de Depósitos
  Interfinanceiros pré-fixados, pactuadas por um dia útil". As operações são registradas e liquidadas na B3, e só
  contam as feitas entre instituições de conglomerados diferentes. A taxa é expressa ao ano, base 252 dias úteis.
  https://b3.com.br/pt_br/market-data-e-indices/indices/indices-de-segmentos-e-setoriais/di/metodologia-de-apuracao-da-taxa/
- O treinamento de DI da B3 diz: "A capitalização ocorre apenas em dias úteis no período entre a data do investimento
  e a data da liquidação." (mesmo link do item 3)

**6. Circular BCB nº 2.761.** `entra no texto` (já está no texto; a fonte confirma)
- A Circular nº 2.761 é de 18/06/1997 (PDF do BCB).
  https://www.bcb.gov.br/pre/normativos/circ/1997/pdf/circ_2761_v1_o.pdf
  - **Art. 1º:** a taxa média ajustada dos financiamentos no SELIC "será expressa sob a forma anual, com 2 (duas)
    casas decimais", por uma fórmula com expoente 252.
  - **Art. 2º:** TBC e TBAN "passarão a ser divulgadas na forma de taxa efetiva anualizada, com duas casas decimais,
    considerando-se 252 (duzentos e cinqüenta e dois) dias úteis para o ano".
  - **Art. 4º:** entra em vigor na publicação, "surtindo efeito a partir de 01.01.98".
- **O "ao mês" de antes:** a Circular não diz qual era a forma anterior. Garcia (item 7) escreve que as taxas
  "tornaram-se mensalizadas no Brasil devido à megainflação". Confere com o texto, que atribui o hábito à
  hiperinflação.

**7. Garcia (PUC-Rio), 30/06/1997.** `entra no texto` (já está no texto; a fonte confirma) / `contexto para o autor`
(o resto)
- "Efeitos da anualização da taxa Selic", de Márcio G. P. Garcia, datado de 30/junho/97, cita a Circular nº 2761 de
  18/6/97, que vale "a partir de 1/1/98". No item b das consequências: "1998 tem 249 dias úteis, enquanto a fórmula do
  BC usa 252 dias úteis."
  https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf
- `contexto para o autor`: três trechos que tocam o argumento.
  - **A taxa do mês passa a depender dos dias úteis do mês.** Com a mesma taxa por dia útil, "Fevereiro, com apenas
    18 dias úteis, teria uma taxa de 1,42%; enquanto julho, com 23 dias úteis, teria uma taxa de 1,82%."
  - **Uma convenção que mexe no dinheiro.** "A medida do BC não alterou os princípios da matemática financeira. [...]
    O que a medida do BC faz é alterar o fluxo de caixa de alguns ativos".
  - **O investidor estrangeiro.** "o número de dias corridos é o que determina o custo de oportunidade do dinheiro nos
    mercados estrangeiros". Liga com "Dois relógios no mesmo prédio" e com o teste de transferência da Ficha.

**8. Série de 2024 a 2028 (253, 252, 249, 251, 248).** `entra no texto` (já está no texto; a fonte confirma)
- 2026 está no item 1. Para os outros anos, contei os feriados em dia de semana nas páginas da ANBIMA
  (https://www.anbima.com.br/feriados/fer_nacionais/2024.asp, e a mesma URL com 2025, 2027 e 2028):
  - **2024:** 262 dias de semana − 9 feriados = 253.
  - **2025:** 261 − 9 = 252.
  - **2027:** 261 − 10 = 251 (01/05, 20/11 e 25/12 caem no sábado).
  - **2028:** 260 − 12 = 248.
  - **[cálculo do pesquisador; recalcular na etapa 7]**
- 2024 só dá 253 porque 20/11/2024 (quarta) já era feriado nacional. Sem a Lei 14.759, seriam 254 **[cálculo do
  pesquisador]**. Ver item 9.

**9. O que ninguém está dizendo: a régua muda de tamanho por lei, no meio do contrato.** `contexto para o autor`
- A Lei nº 14.759, de 21/12/2023, diz no art. 1º: "Fica declarado feriado nacional o dia 20 de novembro".
  https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2023/lei/l14759.htm
- **Consequência:** a lei saiu dez dias antes de 2024 começar. Tirou um dia útil de todo contrato em DU/252 que
  atravessasse um 20/11 de 2024 em diante, inclusive dos que já tinham sido negociados.
- **Como o balcão da B3 tratou o caso.** O Comunicado Externo 013/2024-VPC, de 04/04/2024, trata do "Recálculo da
  taxa de juros de ativos emitidos pelo 'Registro Simplificado Prefixado Final' em decorrência do novo feriado
  nacional – 20 de novembro".
  - **CDB e DI registrados só com emissão e resgate:** a B3 recalculou a taxa em 19/04/2024, "de acordo com o novo
    calendário". O valor de resgate não mudou; a taxa "é informativa".
  - **Os demais prefixados e pós-fixados "com critério de cálculo em base 252 dias":** "não serão recalculados, sendo
    impactados pelo novo feriado a partir de 20/11/2024".
  - Ou seja: no mesmo contrato, ou o dinheiro final fica e a taxa muda, ou a taxa fica e o dinheiro final muda.
  - https://www.b3.com.br/data/files/AC/52/46/F9/E6AAE8100E866AE8AC094EA8/CE%20013-2024-VPC%20Feriado%2020Nov_Calculo%20das%20taxas_v02.pdf
- **A B3 tem regra formal para isso.** O Ofício Circular 055/2024-PRE trata da "Adequação dos Contratos de Derivativos
  Listados ao Tratamento de Feriado Extraordinário": feriado "não previsto no calendário [...] instituído por
  autoridade competente". Esse tratamento está nos normativos desde 30/01/2023 (OC 006/2023-PRE) e foi detalhado no OC
  160/2023-PRE, de 10/10/2023 (link no item 16).
- **O ângulo:** o texto diz que "252 é uma convenção, não uma contagem". A contagem também não é fixa.

## Quanto custa a régua errada

**10. Conferência pontual da tabela do CDB.** `contexto para o autor` (a etapa 7 recalcula tudo)
- **Dias úteis.** São 40 dias úteis de 01/10 (inclusive) a 01/12/2026 (exclusive). Outubro tem 22 dias de semana,
  menos 12/10, dá 21. Novembro tem 21, menos 02/11 e 20/11, dá 19. Sem tirar feriados, seriam 43.
- **Fatores e taxas.** Os fatores 1,01815145 (DU/252) e 1,01912036 (DC/365) conferem, e o resgate de R$ 101.815,15
  também. As taxas equivalentes de 11,36%, 11,20% e 10,71% conferem. Com 43 dias úteis, o resgate é R$ 101.952,60,
  R$ 137,45 acima. Não conferi os fatores de DC/360 composto e linear.
- **[cálculo do pesquisador; recalcular na etapa 7]**

**11. A "Nota de rigor": os truncamentos existem e são estes.** `contexto para o autor`
- **O quadro de títulos públicos da ANBIMA (*Metodologias*, p. 32) dá, para a LTN:** taxa T-4/I-4, "Exponencial de
  Dias" T-14, PU T-6/I-6 e valor financeiro T-2 (T = truncado; I = informado).
- **Quem definiu os critérios:** foram "consolidados por meio de uma iniciativa conjunta da ANBIMA, STN, Banco Central
  e B3" (p. 35). Debêntures e CRI/CRA têm quadros próprios (pp. 33 e 34).
- Confirma a nota, que não precisa de número.

**12. Contraponto: as quatro leituras são didáticas, não quatro erros igualmente prováveis.** `contexto para o autor`
- **O que um crítico diria:** ninguém na mesa lê um CDB pré em DC/365 composto.
- **Onde ele tem razão:** em parte. O erro que o texto documenta em código é o do feriado esquecido (43 dias úteis,
  R$ 137; item 18). A tabela serve à pergunta inversa (quatro taxas, mesmo dinheiro), não a dizer com que frequência
  cada erro acontece.
- **Mas a leitura em dias corridos existe no registro:** um CDB pode ser registrado em DC/360 ou DC/365 composto
  (item 4a). A linha DC/365 da tabela é uma régua que a B3 aceita para CDB, não só um erro de leitura.

## ANBIMA ou B3? Duas perguntas diferentes

**13. Resolução CMN nº 4.880/2020.** `entra no texto` (já está no texto; a fonte confirma)
- A Resolução é de 23/12/2020 e vale desde 1º/3/2021 (art. 10).
  - **Art. 6º:** "Não são considerados dias úteis, para fins de operações praticadas no mercado financeiro e de
    prestação de informações ao Banco Central do Brasil, os sábados, domingos e feriados de âmbito nacional, bem como:
    I - a segunda-feira e a terça-feira de Carnaval; e II - o dia dedicado a Corpus Christi."
  - **Feriados locais:** nenhum artigo trata de feriado estadual ou municipal.
  - **Art. 3º:** "Não haverá atendimento presencial no último dia útil do ano, admitindo-se naquele dia somente
    operações entre as instituições referidas no art. 1º."
- **Onde li:** em reprodução, https://www.normaslegais.com.br/legislacao/resolucao-cmn-4880-2020.htm. O link do BCB em
  "Para ir além" carrega o texto por script, e a leitura automática só trouxe o cabeçalho.
- `contexto para o autor`: a Resolução fala em "feriados de âmbito nacional" sem listá-los e não nomeia a Sexta-feira
  da Paixão. A ANBIMA lista a data como feriado nacional ("Paixão de Cristo", 03/04/2026). O comentário do código no
  Caminho B diz que a lista vem da "Resolução CMN 4.880/2020 + Lei 14.759/2023", mas a Paixão não vem de nenhuma das
  duas. Não levantei a base legal dela.

**14. B3 nos feriados paulistas e o 20 de novembro.** `entra no texto` (já está no texto; a Lei está confirmada, a B3
só por trechos de busca)
- Lei 14.759: ver item 9.
- **A B3 abre em 25/01, 09/07 e 20/11 desde 2022.**
  - **Página aberta:** Suno, "B3 (B3SA3) terá pregão em feriados municipais de SP a partir de 2022" (18/11/2020,
    atualizada em 12/05/2021). Diz que "a Bolsa funcionará normalmente" a partir de 2022 em 25 de janeiro, 9 de julho
    e 20 de novembro, e que em 2021 "a B3 ficará fechada nesses dias". A matéria chama as três datas de municipais; o
    texto fala em "feriados municipais e estaduais paulistas" (não conferi a esfera de cada data). Fonte secundária: o comunicado da própria B3 não
    abri. https://www.suno.com.br/noticias/?p=101256
  - **Só por título de busca:** Bloomberg Línea (25/01/2022), "Pela primeira vez, B3 irá funcionar no feriado do aniversário de SP",
    https://www.bloomberglinea.com.br/2022/01/25/pela-primeira-vez-b3-ira-funcionar-no-feriado-do-aniversario-de-sp/
  - B3, "B3 terá pregão nos feriados municipais de São Paulo em 2023",
    https://www.b3.com.br/pt_br/noticias/b3-tera-pregao-nos-feriados-municipais-de-sao-paulo-em-2023.htm
- **Página aberta:** a notícia da B3 de 09/01/2026 (link no item 15) diz que, em 9 de julho de 2026, "haverá
  funcionamento normal do pregão".

**15. Fim de ano: sem pregão em 24/12 e 31/12, mas a Taxa DI é apurada.** `entra no texto` (já está no texto; a fonte
confirma) / `contexto para o autor` (a série do BCB)
- **B3, "Calendário de negociação da B3: confira o funcionamento da bolsa em 2026" (09/01/2026):**
  - Em 24/12: "Não haverá sessão de negociação, mas haverá processo de alocação de registros de Balcão".
  - Em 31/12: há expediente interno nos bancos, mas "não haverá sessão de negociação na B3".
  - https://www.b3.com.br/pt_br/noticias/calendario-de-negociacao-da-b3-confira-o-funcionamento-da-bolsa-em-2026.htm
  - O ofício de origem é o OC 054/2025-VNC, com errata no OC 041/2026-VNC. Não abri nenhum dos dois.
- **BCB, SGS série 12 (CDI diário):** há taxa em 24/12/2025 e em 31/12/2025, e não há em 25/12/2025 nem em 01/01/2026.
  No ano anterior, portanto, o DI correu nos dois dias sem pregão.
  https://api.bcb.gov.br/dados/serie/bcdata.sgs.12/dados?formato=json&dataInicial=20/12/2025&dataFinal=06/01/2026

**16. Ofício Circular 055/2024-PRE: Dia Útil × Dia de Sessão de Negociação.** `entra no texto` (já está no texto; a
fonte confirma)
- O ofício é de 16/04/2024. O Anexo I (DI1) define:
  - **Dia Útil e Dia de Sessão:** "considera-se (i) 'Dia Útil' o dia para fins de operações praticadas no mercado
    financeiro nacional, de acordo com o significado atribuído na Resolução 4.880 de 23 de dezembro de 2020 [...]; e
    (ii) 'Dia de Sessão de Negociação', quaisquer dos dias em que houver sessão de negociação na B3, conforme
    calendário divulgado pela B3."
  - **Ajuste com mais de um dia útil:** "Quando houver mais de um Dia Útil entre a última sessão de negociação e o dia
    do ajuste e, portanto, houver mais de uma Taxa DI divulgada [...], o fator de correção representará a acumulação de
    todas as Taxas DI divulgadas".
  - **Vencimento do DI1:** o "Primeiro Dia de Sessão de Negociação" do mês.
  - https://www.b3.com.br/data/files/FF/C5/51/86/158EE810C54843E8DC0D8AA8/OC%20055-2024%20PRE%20Contratos%20FE%20-%20Juros%20(PT).pdf
- `contexto para o autor`: o assunto do ofício é o Feriado Extraordinário (item 9).
- `contexto para o autor`: **há versão posterior da especificação.** O OC 034/2025-VPC, de 17/07/2025, republica o
  DI1 (Anexo 1) e revoga o OC 047/2025-PRE, de 27/03/2025. A mudança é só o *tick size* acima de 3 meses (0,005%,
  desde 18/08/2025). As definições de "dia útil" (Resolução 4.880) e "dia de sessão de negociação", a fórmula
  PO = 100.000 / (1 + i/100)^(n/252) com n "inclusive" e "exclusive" e o fator de correção com mais de uma Taxa DI
  ficam iguais (pp. 4 a 6). O conteúdo citado no texto continua valendo; o link de "Para ir além" aponta para uma
  versão anterior. Não procurei ofício posterior a 17/07/2025.
  https://www.b3.com.br/data/files/BB/B1/68/03/49818910A3717F79AC094EA8/OC%20034-2025-VPC%20ALTERACAO%20DO%20CONTRATO%20FUTURO%20DE%20DI%20E%20REPUBLICACAO%20DOS%20CONTRATOS%20DE%20JUROS_PT.pdf

**17. Dezembro de 2026: 22 dias úteis × 20 pregões.** `contexto para o autor` (conferência)
- Dezembro de 2026 começa numa terça e tem 23 dias de semana. Menos 25/12, são 22 dias úteis ANBIMA; menos 24/12 e
  31/12 (quintas), são 20 sessões.
- Dois dias úteis a 12% sobre R$ 100 mil rendem cerca de R$ 90.
- **[cálculo do pesquisador; recalcular na etapa 7]**

## Na prática: Python sem cair em armadilhas

**18. Armadilha 1: `numpy` e `pandas` sem feriado.** `entra no texto` (precisão no `pandas`)
- **`numpy.busday_count`:** "Counts the number of valid days between begindates and enddates, not including the day
  of enddates". O `weekmask` padrão é `'1111100'` e `holidays` vem vazio (`[]`). Por isso dá 43 de 01/10 a 01/12/2026
  (item 10). https://numpy.org/doc/stable/reference/generated/numpy.busday_count.html
- **`pandas.bdate_range` (docs do pandas 3.1.2):** o `freq` padrão é "business daily ('B')". Sobre `holidays`:
  "Dates to exclude from the set of valid business days, passed to numpy.busdaycalendar, only used when custom
  frequency strings are passed." https://pandas.pydata.org/docs/reference/api/pandas.bdate_range.html
- **A precisão:** no `pandas`, passar a lista de feriados não basta. Com o `freq` padrão, a lista é ignorada; ela só
  vale com frequência customizada (a doc não diz qual string usar). O texto diz que as duas funções "só tiram sábado e
  domingo se você não passar a lista de feriados". Isso vale para o `numpy` e fica incompleto para o `bdate_range`.

**19. Armadilha 3: vencimento em feriado.** `contexto para o autor` (o mecanismo; o texto já dá o remédio)
- **O que a doc do `bizdays` 2.0 diz** (seção "Adjust maturities first"): "An end date that is not a business day
  moves to the preceding business day". A data inicial que não é dia útil avança para o dia útil seguinte.
  https://wilsonfreitas.github.io/python-bizdays/api.html
- **Por que dá 248:** 01/01/2027 vira 31/12/2026, que fica de fora por ser a ponta final.
- **O remédio:** `following` "Rolls the given date to the next business day, unless it is a business day." A doc
  recomenda ajustar o vencimento antes de contar, que é o remédio do texto.
- **Versão:** isso está na doc da 2.0. Não conferi o comportamento da 1.0.19, mas o CHANGELOG diz que ela tem a mesma
  API da 1.0.20.

**20. Armadilha 4: o `bizdays` mudou em 08/11/2026.** `entra no texto` (precisão que depende da data de publicação)
- **Histórico no PyPI:** a 1.0.19 é de 04/01/2026; a **1.0.20 e a 2.0.0 saíram em 08/11/2026** (o CHANGELOG data a
  2.0.0 de 2026-11-07). Em 30/10/2026, a 1.0.19 era a mais recente, e a frase do texto vale na data dele.
  https://pypi.org/project/bizdays/
- **O que a 1.0.20 mudou, segundo o CHANGELOG:**
  - O calendário B3 foi "estendido até 2099-12-31". Os feriados são oficiais até 2026 e projetados de 2027 em diante
    (feriados ANBIMA, mais 24/12 e o último dia útil do ano). Os anos projetados serão trocados quando a B3 publicar o
    calendário oficial.
  - A 2.0.0 traz o mesmo calendário, e `DateOutOfRange` passa a ser subclasse de `ValueError`.
  - https://raw.githubusercontent.com/wilsonfreitas/python-bizdays/main/CHANGELOG.md
  - Na doc da 2.0, `Calendar.load(name="B3").enddate` é 2099-12-31 (link no item 19). O README do ramo principal no
    GitHub já fala em feriados oficiais da B3 até 2027. https://github.com/wilsonfreitas/python-bizdays
- **Consequência para o texto, se a publicação for depois de 08/11/2026:**
  - Deixam de valer, para quem instala hoje, "a mais recente no PyPI enquanto escrevo", "ele tem dois meses de vida" e
    a saída `datetime.date(2026, 12, 31)`.
  - Tudo continua valendo para quem tem a 1.0.19 instalada.
  - O risco muda de forma: de 2027 em diante, o calendário B3 é uma projeção que pode mudar quando a B3 publicar o
    oficial.
- **Fim dos calendários na 1.0.19:**
  - **B3 em 31/12/2026:** é consistente com o CHANGELOG (feriados oficiais "até 2026"; a 1.0.20 "estendeu" o
    calendário), mas não li isso escrito.
  - **ANBIMA em 2099-12-25:** confirmado na página do PyPI.

**21. As saídas do código dependem da versão.** `contexto para o autor` (para a etapa 7, que roda os blocos)
- Na 2.0, `bizdays` devolve `float64` (o exemplo do PyPI mostra `253.0`). Rodado na 2.0, o Caminho A imprimiria
  `40.0 101815.15`, não `40 101815.15`, e a Armadilha 3 mostraria `248.0` e `249.0`.
- Não conferi o tipo de retorno na 1.0.19.

**22. `pandas`: `CustomBusinessDay` e `inclusive="left"`.** `contexto para o autor` (confirma)
- **`CustomBusinessDay`:** a assinatura é `CustomBusinessDay(n=1, normalize=False, weekmask='Mon Tue Wed Thu Fri',
  holidays=None, calendar=None, ...)`. Sobre `holidays`: "List/array of dates to exclude from the set of valid business
  days". https://pandas.pydata.org/docs/reference/api/pandas.tseries.offsets.CustomBusinessDay.html
- **`date_range`:** `inclusive` aceita "both", "neither", "left" e "right", com padrão "both". No exemplo da doc,
  `inclusive="left"` exclui a ponta final. https://pandas.pydata.org/docs/reference/api/pandas.date_range.html
- As duas páginas são do pandas 3.1.2.
- A lista de feriados de 2026 do Caminho B bate com a da ANBIMA (item 1): 13 datas.

## Outros relógios

**23. Estados Unidos.** `contexto para o autor` (confirma, com uma precisão nos T-bills)
- **Treasuries (notes e bonds):** pelo 31 CFR 306.35, "A semiannual interest period is an exact half-year or 6 months,
  for computation purposes, and may comprise 181, 182, 183 or 184 actual days". O juro corrido usa um "daily interest
  decimal" calculado sobre "the actual number of calendar days in the half-year". Li só o trecho que a busca trouxe,
  sem abrir a página. https://www.law.cornell.edu/cfr/text/31/306.35
- **T-bills:** não têm cupom; a conversão para *money market yield* usa base Actual/360 (aviso no Federal Register,
  só por trecho de busca: https://www.govinfo.gov/content/pkg/FR-2013-07-31/pdf/2013-18178.pdf). Ou seja, "Os
  Treasuries usam Actual/Actual" vale para notes e bonds.
- **30/360:** a regra FINRA 11620(b) (Uniform Practice Code) manda calcular o juro corrido de títulos que pagam juros
  com "every calendar month [...] considered to be 1/12 of 360 days"; de 1 a 1 do mês seguinte contam 30 dias. É a
  regra geral de negociação do balcão americano, sem nomear "corporativos". O vínculo "corporativos = 30/360" está só
  em fontes secundárias (Wikipedia, CFI). https://www.finra.org/rules-guidance/rulebooks/finra-rules/11620
- **Actual/360 no mercado monetário:** o Fed de Nova York, sobre as médias e o índice do SOFR: "In accordance with
  broader U.S. dollar money market convention, interest is calculated using the actual number of calendar days, but
  assuming a 360-day year."
  https://www.newyorkfed.org/markets/reference-rates/additional-information-about-reference-rates

**24. A tabela do treinamento de DI da B3.** `entra no texto` (já está no texto; a fonte confirma)
- A tabela "Ano base taxas de juros × Cálculo do número de dias" tem três linhas:
  - base 360: aproximado 30/360, correto dc/360;
  - base 365: aproximado 30/365, correto dc/365;
  - base 252: aproximado "—", correto du/252.
- O texto cita as linhas de 360 e 252; a de 365 também está lá. Link no item 3.

**25. O cupom cambial é linear, em base 360.** `entra no texto` (já está no texto; a fonte confirma)
- **DDI:** "Taxa de juro, expressa em percentual ao ano, linear, base 360 dias corridos, com até três casas decimais".
  O objeto é a diferença entre "a acumulação da Taxa de DI, no período compreendido entre a data de operação,
  inclusive, e a data de vencimento, exclusive" e a variação cambial (PTAX800).
  https://b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/futuro-de-cupom-cambial-de-depositos-interfinanceiros-de-um-dia.htm
- **FRC:** "Taxa de juro, expressa em percentual ao ano, linear, base 360 dias corridos, com até duas casas
  decimais."
  https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/operacoes-estruturadas-de-forward-rate-agreement-de-cupom-cambial.htm
- `contexto para o autor`: Garcia (item 7) já usava o cupom cambial em 1997 para mostrar o choque entre dias úteis e
  dias corridos.

**26. Vencimento das opções de novembro de 2026.** `entra no texto` (já está no texto; a fonte confirma)
- **As datas no calendário de vencimentos da B3:**
  - opções sobre ações: 16/10/2026, **19/11/2026** e 18/12/2026;
  - opções de Ibovespa: 14/10, 18/11 e 16/12.
  - https://www.b3.com.br/pt_br/solucoes/plataformas/puma-trading-system/para-participantes-e-traders/calendario-de-negociacao/vencimentos/calendario-de-vencimentos-de-opcoes-sobre-acoes-e-indices/
- **Por que 19/11:** 16/10 e 18/12 são terceiras sextas-feiras. Em novembro, a terceira sexta é 20/11, feriado, e o
  vencimento ficou na quinta, 19/11.
- **A regra escrita** ("caso não haja sessão de negociação em tal data, o vencimento ocorrerá na data imediatamente
  anterior e que houver sessão de negociação") só apareceu na busca na página das opções semanais
  (https://b3.com.br/pt_br/produtos-e-servicos/negociacao/renda-variavel/opcoes-semanais-sobre-acoes.htm).
- **Para as mensais,** a tabela da B3 sobre o exercício automático (trecho de busca, página não aberta) dá
  "terceira sexta-feira do mês de vencimento; caso não haja sessão nessa data, ocorrerá na data anterior em que houver
  negociação". https://www.b3.com.br/pt_br/noticias/exercicio-de-opcoes-passa-a-ser-automatico-a-partir-de-maio.htm
- **Último dia de negociação:** desde maio de 2021, é o próprio dia do vencimento, não o pregão anterior (trecho de
  busca do Seu Dinheiro:
  https://www.seudinheiro.com/2021/economia/b3-atualiza-metodologia-sobre-vencimento-de-opcoes-a-partir-de-maio-confira-o-que-muda).
  Quem "planejou rolar na sexta" encontra a série vencida na quinta: confere.

## Antes de perguntar quanto rende

Sem material novo. A seção retoma a tese e as quatro perguntas, que se apoiam nos itens acima.

## Para ir além (os sete links)

| Item | Abriu em 2026-12-02? | Observação |
|---|---|---|
| ANBIMA, *Metodologias* | Sim (PDF) | Capa de 05/05/2021. LTN na p. 35; truncamentos na p. 32. |
| B3, Treinamento DI, "Taxas de Juros" | Sim | Itens 3 e 24. |
| B3, OC 055/2024-PRE | Sim (PDF) | De 16/04/2024. Há versão posterior, o OC 034/2025-VPC, com as mesmas definições: item 16. |
| Garcia, 30/06/1997 | Sim (PDF) | Item 7. |
| `bizdays` no PyPI | Sim | Hoje mostra a 2.0.0, de 08/11/2026: item 20. |
| pandas, `CustomBusinessDay` | Sim | Docs do pandas 3.1.2. |
| BCB, Resolução CMN 4.880 | Sim, sem conteúdo | A página carrega o texto por script e a leitura automática só trouxe o cabeçalho. Conteúdo conferido em reprodução: item 13. |

## Não confirmado nesta rodada

Depois da retomada, estes pontos continuaram sem fonte primária aberta. Não aproximei nenhum deles. O pipeline
principal decide se viram pendência da etapa 7, `[VERIFICAR]` ou mudança na estrutura.

1. **B3 nos feriados paulistas desde 2022:** só por fonte secundária, a Suno, sem o comunicado da B3 (item 14).
2. **Fontes lidas só em trecho de busca:**
   - 31 CFR 306.35 (Treasuries) e o aviso do Federal Register (T-bills), no item 23;
   - a regra das opções mensais, no item 26 (a data de 19/11/2026 está confirmada no calendário da B3).
3. **"Corporativos americanos = 30/360":** a FINRA 11620 dá o 30/360 como regra geral do balcão; o vínculo com
   corporativos está só em fontes secundárias (item 23).
4. **`bizdays` 1.0.19:** o tipo de retorno e o fim do calendário B3 em 31/12/2026 não estão escritos em fonte; o
   PyPI da versão não carregou (itens 20 e 21).
5. **LTN de 01/01/2027 paga em 04/01/2027:** não reabri a Metodologia do Tesouro.
6. **Critério linear no registro de CDB:** não li se existe (item 4a).
