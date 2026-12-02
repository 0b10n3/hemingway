# Etapa 3 — Pesquisa

Laudo do agente `pesquisador-editorial`, rodada de avaliação (Fase E, `evals/editorial/SIMULACAO.md`), sem autor.
Fontes abertas nesta etapa: acesso em **02/12/2026**. Fontes marcadas *(herdada)* foram lidas e citadas no laudo do
post de 30/10 (`posts/2026-10-30-du252-contagem-de-dias/processo/03-pesquisa.md`, acesso em 30/10/2026) e não
foram reabertas aqui. "Cálculo próprio" = conta do pesquisador em Python, a refazer na etapa 7.

**Critério das etiquetas neste laudo.** `entra no texto` marca (a) a fonte ou a conta que sustenta uma afirmação
que o rascunho já faz e que a estrutura promete provar, e (b) a correção de uma afirmação que, como está, não se
sustenta. Material novo, que o rascunho não traz, fica como `contexto para o autor`, mesmo quando é forte (regra
"Prosa nova é do autor"; na dúvida, contexto).

---

## Abertura (sem H2): o enigma R$ 70 mil × R$ 67.707,83

1. **As contas fecham** (cálculo próprio). Linear: 1.000.000 × 0,14 × 0,5 = R$ 70.000,00. Composta DU/252:
   1.000.000 × (1,14^(126/252) − 1) = R$ 67.707,83. Diferença R$ 2.292,17. `entra no texto`
2. **"Existe um mercado inteiro na B3 que pagaria exatamente isso": não fecha como está.** O mercado linear da
   B3 é o do cupom cambial (DDI e FRC), em taxa linear base **360 dias corridos** (item F1). Seis meses que
   contêm 126 dias úteis têm, no calendário, 181 a 184 dias corridos (2/1/2026 a 2/7/2026 = 181). A 14% linear
   base 360: 181 dc → R$ 70.388,89; 182 → R$ 70.777,78; 184 → R$ 71.555,56 (cálculo próprio). "Exatamente
   R$ 70 mil" só com 180 dias corridos. Nenhum mercado da B3 encontrado cota linear sobre dias úteis. A conta da
   abertura usa "seis meses, ou 126 dias úteis"; a operação linear vizinha pagaria **mais** que R$ 70 mil, o que
   reforça o argumento, mas não "exatamente isso". Decisão do pipeline (etapa 7). `entra no texto`
3. "Há quase trinta anos": a Circular 2.761 vale desde 1998; em 2026 são 28 anos. `contexto para o autor`

## "A versão que se aprende cedo"

1. **Einstein, "sem fonte que a sustente": confirmado.** Quote Investigator rastreia "oitava maravilha do mundo"
   a anúncios bancários dos EUA (1916 e 1925), sem ligação com Einstein; a variante "força mais poderosa do
   universo" também não tem evidência. *The Ultimate Quotable Einstein* (Calaprice) a põe em "Probably not by
   Einstein" (via QI e Big Think). https://quoteinvestigator.com/2019/09/09/interest/ ;
   https://quoteinvestigator.com/2011/10/31/compound-interest/ `contexto para o autor`
2. **"Juro sobre juro, que o Direito chama de anatocismo": consistente com a jurisprudência.** STJ, Súmula 539
   (2015): "É permitida a capitalização de juros com periodicidade inferior à anual em contratos celebrados com
   instituições integrantes do Sistema Financeiro Nacional a partir de 31/3/2000 (MP n. 1.963-17/2000, reeditada
   como MP n. 2.170-36/2001), desde que expressamente pactuada."
   https://scon.stj.jus.br/SCON/sumstj/toc.jsp?sumula=539 . A Súmula 121 do STF ("É vedada a capitalização de
   juros, ainda que expressamente convencionada") e o art. 4º do Decreto 22.626/1933 (Lei de Usura) são o
   outro lado do debate; **não abertos** nesta etapa, só citados em fonte secundária da busca. `contexto para o autor`

## "Três réguas para o mesmo tempo" + "O prazo quebrado"

1. **Números das fórmulas conferem** (cálculo próprio): r = ln(1,14) = 13,10%; e^0,14 − 1 = 15,03%; um ano e meio
   a 14%: convenção linear 1,14 × 1,07 → R$ 219.800,00; exponencial 1,14^1,5 → R$ 217.186,92; diferença
   R$ 2.613,08. `entra no texto`
2. **t = du/252 no Brasil, 360 corridos lá fora.** B3, Programa de Treinamento DI, módulo "02 - Taxas de Juros":
   "No Brasil, taxas de juros são baseadas em um ano de 252 dias úteis composto por 12 meses de 21 dias úteis" e
   "As taxas de juros no mercado financeiro internacional são baseadas em um ano de 360 dias corridos"; "a
   chamada conversão exponencial 252".
   https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/s_di_train_prog/02-taxas-de-juros.htm
   `entra no texto`
3. Livro-texto para "convenção linear e exponencial em prazo quebrado" (o rascunho atribui a Assaf Neto na
   bibliografia): **cobertura não confirmada por sumário** nesta etapa; o laudo de 30/10 também não a
   confirmou. `contexto para o autor`

## "Quem escolhe a régua, e por quê"

1. **1,07 × 1,07 = 1,1449** e 1,14^0,5 × 1,14^0,5 = 1,14 (cálculo próprio). `entra no texto`
2. **O que ninguém está dizendo: a composta não é só "a que não se contradiz", é a única.** Exigir que fatiar o
   prazo não mude o fator, f(s + t) = f(s) · f(t), com f contínua, só admite f(t) = (1 + i)^t (equação funcional
   de Cauchy, resultado padrão de análise; fonte não aberta nesta etapa). `contexto para o autor`
3. **Contraponto genuíno.** Convenção de cotação não cria nem elimina arbitragem: quem monta curva converte tudo em
   fator de desconto. A própria ANBIMA estima a ETTJ como função desconto, 1/(1 + r)^T (item G2), e a curva
   americana de curto prazo é cotada em linear Actual/360 sem "contradizer" os prazos, porque cada prazo tem a sua
   taxa linear. O ponto do rascunho vale para **uma taxa única** valendo para todos os prazos (é o que ele diz:
   "Uma taxa linear única"); um crítico apontaria que nenhuma curva real é plana. `contexto para o autor`

### "A virada de 1998"

1. **Motivo documentado da mudança: o do rascunho ("Com a inflação alta... 'mensalizadas'").** Márcio G. P.
   Garcia, "Efeitos da anualização da taxa Selic", Depto. de Economia da PUC-Rio, 30/06/1997, p. 1: "A medida de
   anualização da taxa SELIC objetivou adequar nossos mercados de renda fixa à nova realidade de inflação baixa e
   estável. Afinal, as taxas tornaram-se mensalizadas no Brasil devido à megainflação; nada mais natural,
   portanto, que voltem a ser cotadas em termos anuais". A Circular "altera a forma de expressão" da taxa (p. 1).
   https://www.econ.puc-rio.br/mgarcia/Artigos/Macrometrica/!MACROMT.RIC/!anuliz.pdf `entra no texto`
2. **Fevereiro × julho: confirmado palavra por palavra** (Garcia, p. 2): "Fevereiro, com apenas 18 dias úteis,
   teria uma taxa de 1,42%; enquanto julho, com 23 dias úteis, teria uma taxa de 1,82%. A diferença é de 40
   pontos-base". O aforismo "pareciam volatilidade e eram só calendário" tem lastro na p. 3: "tal volatilidade é
   mero fruto da variação do número de dias úteis em cada mês, ou seja, estritamente, não se trata de
   volatilidade por serem as variações conhecidas a priori". Taxa implícita: 0,0784% por dia útil = 21,84% a.a.
   (Garcia; recálculo próprio dá 21,8%). `entra no texto`
3. **Circular BCB nº 2.761** *(herdada)*: 18/06/1997; Selic "expressa sob a forma anual", 252 dias úteis; art. 4º,
   efeito "a partir de 01.01.98". Nuance: a Circular 2.780, de 12/11/1997, fixou o efeito "a partir de 02.01.98,
   inclusive" (primeiro dia útil). https://www.bcb.gov.br/pre/normativos/circ/1997/pdf/circ_2761_v1_o.pdf ;
   https://www.bcb.gov.br/pre/normativos/circ/1997/pdf/circ_2780_v1_o.pdf `entra no texto`
4. **[VERIFICAR] #6, taxa over mensal = taxa por dia útil × 30: sem fonte.** Quatro buscas (livro-texto, B3, BCB,
   ENAP) não acharam a convenção descrita com fonte citável. O que se achou é outra coisa: o "mês padrão" de 30
   dias corridos ou 21 úteis em cadernos de fórmulas da B3 (critério de contrato, não cotação da over). O próprio
   exemplo de Garcia trata a taxa mensal de 1997 como **efetiva** (1,66% a.m. ≡ 21,84% a.a., composta), sem ×30.
   A frase do rascunho se sustenta com o verbo de Garcia ("mensalizadas") sem o detalhe do colchete. **Fica
   aberto.** `contexto para o autor`
5. **[VERIFICAR] #7, Comunicado BCB nº 7.684: data confirmada em fonte secundária; alcance parcial.** Espelho
   okai.com.br (página deu 403 na leitura; dados vêm dos trechos da busca): **11/07/2000**; padroniza a expressão
   da taxa nas operações de compra e venda de títulos públicos federais do BC: "A taxa de juros será expressa na
   forma de taxa efetiva anual (i), considerando-se 252 dias úteis para o ano"; perguntas e respostas no mesmo
   documento dão início em 01/08/2000. **Exceção:** títulos corrigidos pelo dólar, "expressa como taxa nominal
   anual (i)", obtida por fórmula própria. O **Comunicado 7.818, de 31/08/2000** (vigência 01/09/2000), refaz os
   critérios para títulos registrados no Selic, com convenção 30/360 para os cambiais, e **parece revogar o
   7.684** (trecho cortado; não confirmado). Texto oficial no site do BCB não lido (página em JavaScript).
   https://okai.com.br/documento/2000-07-11/comunicado-n-007684 ;
   https://okai.com.br/documento/2000-08-31/comunicado-n-007818 . Para o texto: a data "julho de 2000" fecha;
   "estendeu a padronização aos títulos públicos" fecha com a ressalva dos cambiais; a norma vigente pode ser a
   7.818. **Parcialmente aberto.** `entra no texto`
6. "Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria das debêntures falam essa
   língua": Taxa DI "apurada de forma exponencial, por meio de fator diário de capitalização, considerando um ano
   padrão de 252 dias úteis" (B3, Glossário Taxas DI Over, 15/12/2025,
   https://www.b3.com.br/data/files/6A/F7/3F/35/2654D9101BEEB2D9AC094EA8/Glossario_Taxas_DI_Over_balcao%204.pdf);
   títulos públicos e DI1 em DU/252 *(herdada: ANBIMA, Tesouro, OC 055/2024-PRE)*. Ressalva *(herdada)*: o
   Caderno de Fórmulas B3 aceita CDB em DC/360 e DC/365 compostos, então para CDB é padrão, não regra.
   `contexto para o autor`

### "Onde o linear sobrevive"

1. **Cupom cambial linear base 360** *(herdada)*: DDI, "Taxa de juro, expressa em percentual ao ano, linear, base
   360 dias corridos"; FRC, "linear, base 360 dias corridos, com até duas casas decimais".
   https://b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/futuro-de-cupom-cambial-de-depositos-interfinanceiros-de-um-dia.htm ;
   https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/operacoes-estruturadas-de-forward-rate-agreement-de-cupom-cambial.htm
   . Garcia (p. 4) já ligava isso ao exterior: "o número de dias corridos é o que determina o custo de
   oportunidade do dinheiro nos mercados estrangeiros". `entra no texto`
2. **Juro acumulado de Treasuries, linear dentro do período** *(herdada)*: slides de curso baseados em Hull, cap. 6
   (FIU): Treasury bonds Actual/Actual, exemplo "$4 × (31/184)"; money market Actual/360. Livro não lido.
   https://faculty.fiu.edu/~dupoyetb/Financial_Risk_Mgt/lectures/Ch06.pdf `entra no texto`
3. **Resolução CMN nº 5.171, de 29/08/2024: confirmada no texto oficial.** Art. 6º: "O regime de juros simples se
   aplica à taxa legal para fins de acumulação de taxas mensais e de apuração de juros proporcionais (fração pro
   rata)." Parágrafo único: juro diário = taxa legal do mês ÷ "número de dias corridos do mês de referência",
   multiplicado "pelo número de dias corridos a ser apropriado". Ementa: "metodologia de cálculo e a forma de
   aplicação da taxa legal, de que trata o art. 406 da Lei nº 10.406 [...] – Código Civil". Vigência na
   publicação (art. 9º).
   https://www.bcb.gov.br/content/estabilidadefinanceira/especialnor/Resolução5171.pdf `entra no texto`
4. **O que ninguém está dizendo: a mesma resolução usa as duas réguas.** Dentro do mês, a Selic é composta por dia
   útil (art. 4º: fator diário (1 + Selic/100)^(1/252); art. 3º: produto dos fatores do mês); entre meses e na
   fração, juros simples (art. 6º). A taxa legal é max(Fator Selic ÷ Fator IPCA-15 − 1; 0) (art. 2º). Uma norma,
   duas réguas, cada uma onde resolve o problema de quem cota. `contexto para o autor`
5. Os títulos cambiais ficaram em taxa nominal 30/360 na própria padronização de 2000 (Comunicados 7.684 e 7.818,
   item 5 da "virada"). `contexto para o autor`

### "E o contínuo"

1. **Susep: taxa contínua convertida em discreta, confirmado.** CGSOA/CORIS, "Exemplo Prático de Utilização da
   ETTJ" (data-base do exemplo 30/12/2010): os parâmetros entram na equação "proposta por Nelson-Siegel e
   estendida por Svensson, para o cálculo da taxa à vista anual composta continuamente"; "A taxa contínua pode ser
   facilmente convertida em discreta", R = exp(y) − 1; prazo em dias úteis/252.
   https://www.gov.br/susep/pt-br/arquivos/arquivos-solvencia-supervisao-prudencial/arquivos/2Exemplo_pratico_aplicacao_ETTJ.pdf
   `entra no texto`
2. **ANBIMA: Svensson em taxa discreta base 252, confirmado.** "Estrutura a Termo das Taxas de Juros Estimada e
   Inflação Implícita – Metodologia", versão ago/2021: função desconto discreta b(T) = 1/(1 + r(T))^T, "T: prazo,
   em anos (dias úteis/252)"; "No modelo proposto por Svensson (1994), a taxa de juros [...] para o prazo, em anos
   (base dias úteis/252)". A correção das notas de processo (#18, primeira linha) procede.
   https://www.anbima.com.br/data/files/9A/F4/E3/1F/4805B710B0F024B7882BA2A8/est-termo_metodologia_v2021.pdf
   `entra no texto`
3. Black-Scholes-Merton e "gregas" em taxa contínua: padrão de livro (Hull), **não conferido** nesta etapa.
   `contexto para o autor`

## "A barriga da curva" (+ graf-01)

1. **Geometria e números conferem** (cálculo próprio). Para 0 < t < 1, (1 + i)^t < 1 + i·t (desigualdade de
   Bernoulli para expoente real; resultado padrão, fonte não aberta). Distância máxima em t = 0,505 ano:
   R$ 2,29 por R$ 1.000. Seis meses: R$ 1.070,00 × R$ 1.067,71; um ano: R$ 1.140,00; contínua com 0,14 como taxa
   instantânea em dois anos: R$ 1.323,13. `entra no texto`
2. **14% × 365/360 = 14,19%** (cálculo próprio). Mesma observação nos slides de Hull *(herdada)*: com Actual/360,
   "the interest earned in an entire year is 365/360 times the quoted rate". `entra no texto`
3. **Os dois lados do balcão no tribunal.** STJ, Súmula 541 (Segunda Seção, 10/06/2015): "A previsão no contrato
   bancário de taxa de juros anual superior ao duodécuplo da mensal é suficiente para permitir a cobrança da taxa
   efetiva anual contratada." O Judiciário lê a diferença entre o número linear (12 × a mensal) e o efetivo como
   prova de que a capitalização foi pactuada. https://scon.stj.jus.br/SCON/sumstj/toc.jsp?livre=%40num%3D541
   `contexto para o autor`

## "A bola de neve demora a rolar" (+ graf-02)

1. **Decomposição e viradas conferem** (cálculo próprio). Dois anos a 14%: R$ 299,60 = R$ 280,00 linear +
   R$ 19,60 juro sobre juro. Virada (juro sobre juro = juro linear, (1 + i)^t = 1 + 2it): 14% → 10,42 anos;
   10% → 14,02; 6% → 22,39. Notas de processo: 12% → 11,92 anos e R$ 3.860,78 conferem (com o prazo
   arredondado a 11,92, R$ 3.860,81). `entra no texto`
2. **O que ninguém está dizendo: a década é de períodos, não de anos.** A virada depende só da taxa por período: a
   14% **ao mês**, o juro sobre juro passa o linear em 10,4 meses (cálculo próprio). Para quem toma crédito caro, a
   bola de neve rola em menos de um ano. Taxa de mercado de crédito rotativo não pesquisada. `contexto para o autor`

## "Três perguntas antes de qualquer taxa"

1. **Exemplo resolvido confere** (cálculo próprio): 1 + 0,14 × 91/360 = 1,035389; 1,035389^(252/63) − 1 = 14,92%.
   12% a.a. capitalizados mensalmente: 1,01^12 − 1 = 12,68% (teste de transferência). `entra no texto`
2. **[VERIFICAR] #11, pontas e calendário: fechável, com uma correção na planilha.**
   - Convenção *(herdada)*: Tesouro Nacional, metodologia dos títulos em leilão: "bd = number of business days
     between settlement date (inclusive) and maturity date (exclusive)"; B3, OC 055/2024-PRE (DI1): "data da
     operação, inclusive, e a data de vencimento do contrato, exclusive". Calendário: feriados nacionais da
     ANBIMA, 2001 a 2099 (https://www.anbima.com.br/feriados/feriados.asp).
   - **NETWORKDAYS conta as duas pontas:** o exemplo da Microsoft, 01/10/2012 (segunda) a 01/03/2013 (sexta),
     dá 110, que é a contagem com as duas pontas incluídas (conferido em Python).
     https://support.microsoft.com/en-us/office/networkdays-function-48e717bf-a7a3-495f-969e-5005e3eb18e7 .
     Logo o "−1" do rascunho só acerta quando a data final é dia útil; se cair em fim de semana ou feriado, a
     função já não a contou e o −1 tira um dia a mais. `=DIATRABALHOTOTAL(início;fim-1;feriados)` conta
     [início, fim) em qualquer caso. Que DIATRABALHOTOTAL é o nome em português de NETWORKDAYS não foi conferido
     em página da Microsoft. `entra no texto`

## "Fechamento: o expoente que faltava"

1. **"É cláusula", ao pé da letra.** A Súmula 539 do STJ condiciona a capitalização a ser "expressamente pactuada"
   (item 2 da "versão que se aprende cedo"). É o lastro jurídico mais direto da tese de fundo, mas é material
   novo. `contexto para o autor`
2. "O que o mercado brasileiro escolheu em 1998 [...] Foi a que não se contradiz de um prazo para o outro": ver
   Divergência 1. `contexto para o autor`

## "Para continuar aprendendo"

1. **Garcia: título e data exatos** "Efeitos da anualização da taxa Selic", 30/06/1997 (lido na íntegra). A âncora
   "link" pode virar o título (#15). `entra no texto`
2. **[VERIFICAR] #12, Assaf Neto, *Matemática Financeira e suas Aplicações*:** 15ª ed., GEN Atlas, 2022, ISBN
   9786559773237 *(herdada; catálogo de livraria, não da editora)*. Nenhuma edição de 2024–2026 encontrada nesta
   etapa. Existe outro título do autor, *Matemática Financeira – Edição Universitária*, 2ª ed., 2023, ISBN
   9786559774425 (https://www.martinsfontespaulista.com.br/matematica-financeira---edicao-universitaria-1027865/p).
   https://www.martinsfontespaulista.com.br/matematica-financeira-e-suas-aplicacoes-1004941/p `entra no texto`
3. **[VERIFICAR] #13, Samanez, *Matemática Financeira* (Pearson):** busca sem resultado; edição e ano **não
   encontrados**. `contexto para o autor`
4. **[VERIFICAR] #14, Hull:** 11ª ed., Pearson, 2021, ISBN 9780136939979 *(herdada,
   https://www.pearson.com/store/p/options-futures-and-other-derivatives/P200000005938/9780136939979)*. O
   capítulo 4 como "Interest Rates" **não foi conferido por sumário**; o laudo de 30/10 só confirmou o cap. 6
   ("Interest Rate Futures", §6.1, day count). `entra no texto`

---

## Divergências com o rascunho (para o pipeline principal decidir)

1. **O porquê de 1998.** Nenhuma fonte atribui ao BC a escolha da composta "porque não se contradiz de um prazo
   para o outro" (fecho, linha 191 do rascunho; estrutura, linha da "virada"). O motivo documentado é a volta à
   cotação anual com inflação baixa (Garcia, p. 1), e Garcia lê o "espírito da medida" como "afirmar a
   irrelevância das variações de curto prazo. O que importaria numa economia estabilizada são as taxas de mais
   longo prazo" (p. 5). Ele também diz: "A medida do BC não alterou os princípios da matemática financeira" (p. 3).
   A consistência entre prazos é propriedade verdadeira da composta, mas como **motivo do regulador** é inferência
   do rascunho.
2. **"Pagaria exatamente isso"** (abertura): só com 180 dias corridos; ver Abertura, item 2.
3. **"−1" da planilha:** correto só com data final em dia útil; ver "Três perguntas", item 2.
4. **Comunicado 7.684:** pode ter sido substituído pelo 7.818 em 31/08/2000, e não cobriu os títulos cambiais.
5. **Circular 2.761:** "1º de janeiro de 1998" é o art. 4º; a Circular 2.780 fixou 02/01/1998. Nuance.

## [VERIFICAR] que seguem abertos

- **#6** taxa over mensal = taxa por dia útil × 30: sem fonte.
- **#7** Comunicado 7.684: data em fonte secundária; texto oficial não lido; revogação pelo 7.818 não confirmada.
- **#13** Samanez: edição e ano não encontrados.
- **#14** Hull: capítulo 4 não conferido por sumário.
- **#12** Assaf Neto: fechável com catálogo de livraria (15ª ed., 2022); sem confirmação da editora.
- **#11** fechado (com a correção da planilha).

## Fontes

| # | Fonte | Situação |
|---|---|---|
| 1 | Garcia, "Efeitos da anualização da taxa Selic", PUC-Rio, 30/06/1997 | lida na íntegra |
| 2 | Resolução CMN nº 5.171, 29/08/2024 (BCB) | lida na íntegra |
| 3 | ANBIMA, metodologia da ETTJ, ago/2021 | lida (seção 1) |
| 4 | Susep CGSOA/CORIS, Exemplo prático da ETTJ | lida (seções 1–2) |
| 5 | B3, Treinamento DI, "02 - Taxas de Juros" | lida |
| 6 | B3, Glossário Taxas DI Over, 15/12/2025 | lida |
| 7 | okai.com.br, Comunicado BCB 7.684 (11/07/2000) | só trechos de busca (403) |
| 8 | okai.com.br, Comunicado BCB 7.818 (31/08/2000) | só trechos de busca (403) |
| 9 | Quote Investigator (2011 e 2019) | trechos de busca |
| 10 | STJ, Súmulas 539 e 541 (scon.stj.jus.br) | trechos de busca |
| 11 | Microsoft, NETWORKDAYS | trechos de busca + conta conferida |
| 12 | Martins Fontes, Assaf Neto (2 títulos) | catálogo |
| 13 | Circular BCB 2.761/1997 | herdada |
| 14 | Circular BCB 2.780/1997 | herdada |
| 15 | B3, DDI (cupom cambial) | herdada |
| 16 | B3, FRC de cupom cambial | herdada |
| 17 | Slides FIU baseados em Hull, cap. 6 | herdada |
| 18 | Tesouro Nacional, metodologia dos títulos em leilão | herdada |
| 19 | B3, OC 055/2024-PRE | herdada |
| 20 | ANBIMA, feriados nacionais | herdada |
| 21 | Pearson, Hull 11ª ed. | herdada |

PDFs baixados nesta etapa ficaram em `tool-results/` da sessão e no scratchpad, fora do repositório.
