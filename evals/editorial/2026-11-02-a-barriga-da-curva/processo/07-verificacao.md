# Etapa 7: Verificação técnica

Laudo do agente `verificador-tecnico`, rodada de avaliação (Fase E, `evals/editorial/SIMULACAO.md`), sem autor.
Objeto: `processo/04-draft-v1.md`, com `03-pesquisa.md`, as notas de processo de `00-leitura.md` e os posts
anteriores da série (`2026-09-18`, `2026-10-15`, `2026-10-30`) como entradas. Fontes abertas nesta etapa: acesso em
**02/12/2026**. Fontes *(pesquisa)* foram lidas pela etapa 3 e não foram reabertas.

**Recálculo.** Todas as contas foram refeitas em `python3` com os valores exatos do texto (script no scratchpad da
sessão, fora do repositório). O registro do cálculo vai na tabela do fim deste laudo, não em `_revisoes/`: esta
rodada só pode gravar este arquivo.

**Como ler os vereditos.** A regra da simulação manda aceitar só as correções que este laudo marca como **ERRO**
(fato, número, fórmula, fonte). Cada ⚠️ diz se é ERRO ou não. ✅, ❓ e as ⚠️ "não é erro" não pedem correção pela regra.

**Resultado: 45 itens verificados, 4 ERROS** (3 de fato, 1 de fonte). Nenhum erro de número nem de fórmula: as contas
do texto batem todas. Restam 3 `[VERIFICAR]` (um era do rascunho, já reduzido; dois são novos, nas glosas da
bibliografia). Saem 3 `[VERIFICAR]` do draft (over × 30, Samanez, Hull).

---

## Abertura

1. ✅ **Referências da série** ("Na LCA… Na debênture…"). O post de 18/09 (LCA) compara LCA com CDB depois do IR. O de
   15/10 (debênture) converte percentual do CDI em CDI + *spread* com d = (1 + c)^(1/252) − 1 e mede a
   sensibilidade do preço ao *spread* (*duration* de *spread*).
2. ⚠️ **ERRO (fato): "Nunca expliquei de onde ele vem."** O post de 30/10, da mesma linha (`2026-10-30-du252-contagem-de-dias/post.md`,
   l. 75), diz: "E de onde vem o 252? De uma decisão do Banco Central… A Circular BCB nº 2.761, de junho de 1997…".
   Ele também já separa régua (DU/252) e motor (composto). A afirmação sobre a série é falsa. **Correção proposta:**
   "Expliquei de onde vem o 252, mas não por que ele vai no expoente." Mantém o "Esqueci." do parágrafo seguinte.
   Pendência da etapa 4: decidida como erro.
3. ✅ **R$ 70.000,00 × R$ 67.707,83; diferença R$ 2.292,17.** 1.000.000 × 0,14 × 0,5 = 70.000,00;
   1.000.000 × (1,14^(126/252) − 1) = 67.707,83; diferença 2.292,17.
4. ✅ **"Existe um mercado inteiro na B3 que pagaria pelo menos isso"** (intervenção 4 da etapa 4). O mercado linear da
   B3 é o do cupom cambial (DDI, FRC: linear, base 360 dias corridos; *pesquisa*, páginas da B3). Seis meses têm de 181
   a 184 dc: 181 → R$ 70.388,89; 184 → R$ 71.555,56; 180 → R$ 70.000,00. "Pelo menos" fecha. Nuance, não erro: a
   taxa do cupom cambial é juro em dólar.
5. ✅ **"Há quase trinta anos".** A Circular 2.761 vale desde 1998: 28 anos em 2026.

## A versão que se aprende cedo

6. ✅ **Einstein "sem fonte que a sustente".** Quote Investigator rastreia a frase a anúncios bancários de 1916 e 1925;
   Calaprice a põe entre as "Probably not by Einstein" *(pesquisa)*.
7. ✅ **"Juro sobre juro, que o Direito chama de anatocismo".** Definição correta (STJ, Súmula 539, e Súmula 121 do STF
   tratam de capitalização de juros; *pesquisa*).

## Três réguas para o mesmo tempo / O prazo quebrado

8. ✅ **As três fórmulas** M = C(1 + it), M = C(1 + i)^t, M = Ce^(rt), com r = ln(1 + i). Simbolicamente corretas, com
   as definições de C, M, i, t dadas no texto. "Progressão aritmética/geométrica" também está certo.
9. ⚠️ **Não é erro (terminologia): "a constante de Euler, e ≈ 2,71828".** Na literatura matemática, "constante de
   Euler" costuma ser γ ≈ 0,5772 (Euler-Mascheroni). O nome usual de e é **número de Euler** (ou constante de Napier).
   Sugestão opcional: "o número de Euler, e ≈ 2,71828". O valor está certo.
10. ✅ **r = ln(1,14) = 13,10%; e^0,14 − 1 = 15,03%.** 0,131028 e 0,150274. A afirmação sobre os montantes iguais é
    exata por construção.
11. ✅ **Prazo quebrado.** As fórmulas linear (mista) e exponencial estão corretas. 1.000.000 × (1,14 × 1,07 − 1) =
    R$ 219.800,00; 1.000.000 × (1,14^1,5 − 1) = R$ 217.186,92; diferença R$ 2.613,08.
12. ✅ **t = du/252 no Brasil; dias corridos sobre 360 ou 365 lá fora.** B3, Treinamento DI, "02 - Taxas de Juros": 252
    dias úteis no Brasil, 360 dias corridos no mercado internacional *(pesquisa)*. "360 ou 365" fecha com Actual/360 e
    Actual/365 (slides de Hull, *pesquisa*).

## Quem escolhe a régua, e por quê

13. ✅ **Fatiamento.** 1,07 × 1,07 = 1,1449; 1,14^0,5 × 1,14^0,5 = 1,14; (1,14^(63/252))² = 1,14^(126/252) = 1,067708.
    "Uma taxa linear única" é a formulação correta (ver o contraponto em `03-pesquisa.md`).
14. ✅ **"Por decisão do regulador… as taxas… tinham sido 'mensalizadas'".** Garcia, p. 1: "as taxas tornaram-se
    mensalizadas no Brasil devido à megainflação" *(pesquisa)*.
15. ✅ **Taxa over ao mês como taxa por dia útil × 30** (o `[VERIFICAR]` do draft). A convenção está confirmada:
    "a taxa de juros de um dia útil, multiplicada por 30 (convenção de mercado…)", em glossário didático de matemática
    financeira com remissão a "ASSAF p. 168" (https://bertolo.pro.br/MatFin/HTML/OVER.htm). Bortolon, "Elementos de
    Análise Financeira… Taxas Over", dá a mesma conta, efetiva = (1 + over/30)^du − 1 (docplayer.com.br/7106987).
    Ressalva: a página de Assaf não foi aberta, então a fonte é didática e não livro-texto. Mas a convenção não está
    em dúvida e o texto não cita livro nessa frase. **O `[VERIFICAR]` pode sair**, sem trocar a prosa.
16. ✅ **Circular BCB nº 2.761, junho de 1997, Selic ao ano em base 252 a partir de 1º/1/1998.** 18/06/1997, art. 4º
    "a partir de 01.01.98" *(pesquisa, herdada)*. Nuance, não erro: a Circular 2.780 fixou o efeito em 02/01/1998,
    primeiro dia útil. A frase reproduz o art. 4º.
17. ✅ **Garcia: fevereiro de 1998 com 18 du e 1,42%; julho com 23 du e 1,82%; 40 pb.** Na fonte, palavra por palavra
    (p. 2, *pesquisa*). Recálculo: 0,0784% por du (= 1,2184^(1/252) − 1) dá 1,000784^18 − 1 = 1,421% e
    1,000784^23 − 1 = 1,819%, diferença de 40 pb. Calendário: fevereiro de 1998 tem 20 dias de semana menos o Carnaval
    (23 e 24/02), então 18; julho tem 23 e nenhum feriado nacional. "Pareciam volatilidade e eram só calendário"
    tem lastro em Garcia, p. 3.
18. ❓ **Comunicado BCB nº 7.684, julho de 2000, base 252 efetiva anual, exceto nos títulos corrigidos pelo dólar.**
    Data (11/07/2000), conteúdo ("taxa efetiva anual (i), considerando-se 252 dias úteis para o ano") e exceção
    cambial estão confirmados por espelho (okai.com.br), mas só em trechos de busca. A página deu 403 de novo nesta
    etapa, e a API de normativos do BCB devolveu conteúdo vazio. O texto oficial não foi lido. A possível substituição
    pelo Comunicado 7.818 (31/08/2000) **não afeta a frase**, que diz o que a norma fez em julho de 2000 ("estendeu"),
    então essa metade do marcador pode sair. Fica `[VERIFICAR: texto oficial do Comunicado BCB 7.684 (lido só em espelho)]`.
19. ✅ **"Hoje, Taxa DI, LTN, NTN-B, LFT, contrato futuro de DI, CDB e a imensa maioria das debêntures falam essa
    língua."** Taxa DI exponencial em base 252 (B3, Glossário Taxas DI Over, 15/12/2025); títulos públicos e DI1 em
    DU/252 *(pesquisa)*. Ressalva, não erro: o Caderno de Fórmulas da B3 também aceita CDB em DC/360 e DC/365, então
    para o CDB é o padrão, não regra.

## Onde o linear sobrevive / E o contínuo

20. ✅ **Cupom cambial: DDI e FRC em taxa linear ao ano, base 360 dias corridos.** Páginas dos contratos na B3
    *(pesquisa)*.
21. ✅ **Treasuries: juro acumulado entre cupons apropriado de forma linear.** Actual/Actual dentro do período, exemplo
    "$4 × (31/184)" (slides baseados em Hull, cap. 6, *pesquisa*).
22. ✅ **Resolução CMN nº 5.171 (2024), art. 406 do Código Civil, art. 6º em juros simples com fração por dias
    corridos.** Confirmado no texto oficial, de 29/08/2024 (art. 6º e parágrafo único; ementa; *pesquisa*).
23. ⚠️ **ERRO (fato, definição): "a taxa legal, a que corrige uma dívida civil quando o contrato não fixa juros".** A
    taxa legal é **taxa de juros**, e não índice de correção. O art. 406 do Código Civil ("Quando não forem
    convencionados… os juros serão fixados de acordo com a taxa legal") e a própria Resolução 5.171 a calculam como
    Selic descontado o IPCA-15 (art. 2º; *pesquisa*, item "a mesma resolução usa as duas réguas"). Desde a Lei
    14.905/2024, a correção monetária é feita à parte, por IPCA, no art. 389, parágrafo único. "Corrige" confunde juros
    com correção. **Correção proposta:** "…definiu o cálculo da taxa legal, a taxa de juros de uma dívida civil quando
    o contrato não fixa juros (art. 406 do Código Civil)."
24. ✅ **Contínua em Black-Scholes-Merton e nas gregas; retornos aditivos no tempo.** É o padrão de livro: Hull usa
    taxa livre de risco com capitalização contínua no BSM, e §4.4, "Measuring interest rates", trata de capitalização
    contínua. Capítulo do BSM não reaberto nesta etapa; sem número envolvido.
25. ✅ **Susep: Svensson em taxa contínua, convertida em discreta.** CGSOA/CORIS, "Exemplo prático de utilização da
    ETTJ": "taxa à vista anual composta continuamente"; R = exp(y) − 1 *(pesquisa)*.
26. ✅ **ANBIMA: Svensson, fator 1/(1 + r)^T com T em anos de 252 du, publicado diariamente.** Metodologia da ETTJ,
    ago/2021 *(pesquisa)*. A correção da pesquisa de pauta nas notas de processo (ANBIMA discreta, não contínua)
    procede.

## A barriga da curva

27. ✅ **Geometria.** As duas valem C em t = 0 e C(1 + i) em t = 1. Para 0 < t < 1, (1 + i)^t < 1 + it (desigualdade de
    Bernoulli para expoente em (0, 1); a corda de uma função convexa fica acima dela). Enunciado correto.
28. ✅ **Números do alt-text do graf-01.** R$ 1.070,00 × R$ 1.067,71 em seis meses; R$ 1.140,00 em um ano. A distância
    máxima é R$ 2,29 em t = 0,5055 ("perto de seis meses", ok). A composta passa a reta para t > 1. A contínua com
    e^(0,14t) fica acima das duas em todo (0, 2], conferido em grade de 0,001; dá R$ 1.323,13 em dois anos.
29. ✅ **"A régua linear paga mais a quem aplica e cobra mais de quem toma" quando o prazo é menor que o período.**
    Decorre do item 27. Os dois lados do balcão estão presentes (ver item 44).
30. ✅ **CDB a 14% DU/252 × operação a 14% linear base 360, em seis meses.** R$ 67.707,83 contra R$ 70.388,89 a
    R$ 71.555,56 (181 a 184 dc). A linear paga mais.
31. ✅ **14% × 365/360 = 14,19%.** 0,141944. Mesma observação em Hull (Actual/360: "365/360 times the quoted rate",
    *pesquisa*).

## A bola de neve demora a rolar

32. ✅ **Decomposição e fórmula do juro sobre juro.** C[(1 + i)^t − 1 − it] está correta. Dois anos, R$ 1.000 a 14%:
    juro total R$ 299,60 = R$ 280,00 linear + R$ 19,60 juro sobre juro.
33. ✅ **Viradas: "depois de uma década" a 14% e "mais de duas" a 6%.** Solução de (1 + i)^t = 1 + 2it: 14% → 10,42
    anos; 10% → 14,02; 6% → 22,39. "Na ordem de grandeza de um juro real" é aceitável como ordem de grandeza.
34. ✅ **Notas de processo: virada a 12% em 11,92 anos, montante R$ 3.860,78.** t = 11,9199 → R$ 3.860,78. Com o prazo
    arredondado a 11,92, R$ 3.860,81. A correção de R$ 3.860,80 para R$ 3.860,78 procede.

## Três perguntas antes de qualquer taxa

35. ✅ **Equivalência (1 + i₂₅₂)^(du/252) = 1 + i₃₆₀·dc/360.** Correta: iguala os fatores do mesmo período.
36. ✅ **Exemplo: 91 dc, 63 du, 14% linear base 360.** Fator 1 + 0,14 × 91/360 = 1,035389; 1,035389^(252/63) − 1 =
    14,92%. 91 dc = 13 semanas = 65 dias de semana; 63 du supõe dois feriados no período, o que é plausível num
    exemplo hipotético.
37. ✅ **Fórmulas da planilha.** (1+i)^(du/252), 1+i*dc/360 e (1+i_lin*dc/360)^(252/du)-1 batem com os itens 35 e 36.
38. ✅ **`=DIATRABALHOTOTAL(início;fim-1;feriados)` e "a função conta as duas pontas".** DIATRABALHOTOTAL é o nome
    pt-BR de NETWORKDAYS (Microsoft Suporte pt-BR, família DIATRABALHOTOTAL/DIATRABALHOTOTAL.INTL,
    https://support.microsoft.com/pt-br/Excel/functions/networkdays-intl-function). A função inclui as duas datas
    (exemplo da Microsoft, 110 dias, conferido pela etapa 3). Com fim-1, conta [início, fim), a convenção do Tesouro e
    da B3 (OC 055/2024-PRE) *(pesquisa)*. Pendência da etapa 4 fechada.
39. ✅ **Teste de transferência: 12% ao ano capitalizados mensalmente = 12,68% efetivos.** 1,01^12 − 1 = 12,6825%.

## Fechamento

40. ⚠️ **ERRO (fato, atribuição de motivo): "O que o mercado brasileiro escolheu em 1998 não foi a régua que paga
    mais. Foi a que não se contradiz de um prazo para o outro."** Nenhuma fonte dá esse motivo à escolha de 1998
    (Divergência 1 da pesquisa). Garcia, o registro de época, dá outro: "adequar nossos mercados de renda fixa à nova
    realidade de inflação baixa e estável… nada mais natural… que voltem a ser cotadas em termos anuais" (p. 1). Ele
    diz também que "A medida do BC não alterou os princípios da matemática financeira" (p. 3): a Circular mudou a
    forma de expressar a taxa, e a capitalização por dia útil já existia (item 15). A consistência entre prazos é
    propriedade verdadeira da composta (item 13), não motivo documentado do regulador. **Correção proposta** (troca a
    escolha pela propriedade, sem prosa nova): "A régua que o Brasil fixou em 1998 não é a que paga mais. É a que não
    se contradiz de um prazo para o outro."

## Para continuar aprendendo

41. ✅ / ❓ **Assaf Neto, *Matemática Financeira e suas Aplicações*, 15ª ed., GEN Atlas, 2022.** Edição, editora e ano
    confirmados no catálogo da Martins Fontes Paulista, ISBN 9786559773237 (catálogo de livraria, não da editora).
    Nenhuma edição posterior encontrada. **Glosa não conferida:** a cobertura de "convenção linear e exponencial em
    prazos quebrados, taxa over e a decomposição do montante composto usada no gráfico" não foi confirmada por
    sumário. Há só uma remissão indireta a "ASSAF p. 168" sobre taxa over (item 15), sem saber qual livro.
    → `[VERIFICAR]`.
42. ⚠️ **ERRO (fonte): "José Carlos Samanez, *Matemática Financeira* (Pearson) [VERIFICAR: edição e ano]".** O autor é
    **Carlos Patricio Samanez**. A obra é *Matemática Financeira*, 5ª ed., Pearson (Prentice Hall), 2010, ISBN
    9788576057994, 304 p. Fonte: catálogo da Touché Livros (https://www.touchelivros.com.br/matematica-financeira-11/,
    catálogo de livraria). **Correção proposta:** "Carlos Patricio Samanez, *Matemática Financeira* (5ª ed., Pearson,
    2010)". O `[VERIFICAR: edição e ano]` sai. **Glosa não conferida:** "tratamento paralelo, com mais exercícios de
    taxas equivalentes e nominais" → `[VERIFICAR]`.
43. ✅ **Hull, *Options, Futures, and Other Derivatives*, 11ª ed., Pearson, 2021, cap. 4, "Interest Rates".** Edição:
    loja da Pearson, ISBN 9780136939979 *(pesquisa)*. Capítulo: a lista de capítulos da 11ª ed. no site do autor
    (Rotman, via resultado de busca) põe "Interest Rates" como cap. 4, depois de "Hedging Strategies Using Futures".
    O sumário da Global Edition traz 4.1 Types of Rates, 4.4 Measuring interest rates, 4.12 Theories of the term
    structure. A glosa ("frequência de capitalização, taxa contínua e conversões") bate com §4.4. O
    `[VERIFICAR: número e título do capítulo]` sai.
44. ✅ **Garcia, "Efeitos da anualização da taxa Selic", PUC-Rio, 30/06/1997, com link.** Título e data exatos (lido na
    íntegra pela etapa 3).

## Verificações adicionais (Notas de um Professor)

- ✅ **Fórmula simbólica e numérica:** nenhuma divergência entre o texto e o recálculo (itens 3, 10, 11, 13, 17, 28,
  30–34, 36, 39). Nada bloqueante por conta.
- ✅ **Aderência à realidade brasileira:** 14% ao ano está na faixa dos juros de 2026. O Copom cortou a Selic para
  14% em agosto e a manteve em 13,75% em 04/11/2026 (BCB, nota da 282ª reunião,
  https://www.bcb.gov.br/content/copom/atascopom/Copom282-not20261104282.pdf, via busca). CDB prefixado em DU/252,
  cupom cambial linear 360 e taxa legal em juros simples são instrumentos reais. É um exemplo simplificado, não irreal.
- ✅ **Dois lados do balcão (item 45 da contagem):** o texto trata quem aplica e quem toma ("paga mais a quem aplica e
  cobra mais de quem toma"; a dívida em atraso; o financiamento do teste de transferência). Nada a encaminhar à
  etapa 5.
- ✅ **Regra de referências:** 4 itens, 3 livros (Assaf Neto, Samanez, Hull) e uma nota técnica. Nenhuma lei na
  bibliografia.

## Registro do cálculo (python3, valores do texto)

| Afirmação | Cálculo | Resultado | Texto |
|---|---|---|---|
| Linear 6 meses | 1e6 × 0,14 × 0,5 | 70.000,00 | ok |
| Composta 126 du | 1e6 × (1,14^0,5 − 1) | 67.707,83 | ok |
| Diferença | | 2.292,17 | ok |
| Linear 360, 181/184 dc | 1e6 × 0,14 × dc/360 | 70.388,89 / 71.555,56 | ok ("pelo menos") |
| r contínua | ln 1,14 | 13,10% | ok |
| Contínua com a taxa cotada | e^0,14 − 1 | 15,03% | ok |
| 1,5 ano, linear / exponencial | 1e6 × (1,14 × 1,07 − 1) / 1e6 × (1,14^1,5 − 1) | 219.800,00 / 217.186,92 | ok |
| Diferença no prazo quebrado | | 2.613,08 | ok |
| Fatiamento | 1,07² / (1,14^0,5)² | 1,1449 / 1,14 | ok |
| Garcia | 1,000784^18 − 1 / ^23 − 1 | 1,421% / 1,819% | ok |
| Distância máxima | t* = ln(0,14/ln 1,14)/ln 1,14 | t = 0,5055; R$ 2,29 | ok |
| graf-01 | 1000 × 1,07 / 1000 × 1,14^0,5 / 1000 × 1,14 / 1000 × e^0,28 | 1.070,00 / 1.067,71 / 1.140,00 / 1.323,13 | ok |
| Base 365/360 | 0,14 × 365/360 | 14,19% | ok |
| Juro sobre juro, 2 anos | 1000 × (1,14² − 1 − 0,28) | 19,60 (de 299,60) | ok |
| Viradas | (1 + i)^t = 1 + 2it | 14%: 10,42; 10%: 14,02; 6%: 22,39; 12%: 11,92 | ok |
| Montante na virada a 12% | 1000 × 1,12^11,9199 | 3.860,78 | ok (notas) |
| Linear 360 → 252 | (1 + 0,14 × 91/360)^(252/63) − 1 | 1,035389 → 14,92% | ok |
| Nominal → efetiva | 1,01^12 − 1 | 12,68% | ok |
| Anos desde 1998 | 2026 − 1998 | 28 | ok ("quase trinta") |

---

## Lista consolidada para a consolidação

**Correções aceitas pela regra (ERRO):**

1. Item 2 (fato): "Nunca expliquei de onde ele vem." → "Expliquei de onde vem o 252, mas não por que ele vai no expoente."
2. Item 23 (fato): "a taxa legal, a que corrige uma dívida civil quando o contrato não fixa juros" → "a taxa legal, a
   taxa de juros de uma dívida civil quando o contrato não fixa juros".
3. Item 40 (fato): "O que o mercado brasileiro escolheu em 1998 não foi a régua que paga mais. Foi a que não se
   contradiz de um prazo para o outro." → "A régua que o Brasil fixou em 1998 não é a que paga mais. É a que não se
   contradiz de um prazo para o outro."
4. Item 42 (fonte): "José Carlos Samanez, *Matemática Financeira* (Pearson) [VERIFICAR: edição e ano]" → "Carlos
   Patricio Samanez, *Matemática Financeira* (5ª ed., Pearson, 2010)".

**Marcadores que saem do draft (verificação fechada):**

- `[VERIFICAR: convenção da taxa over mensal como taxa por dia útil × 30, com fonte de livro-texto]` (item 15).
- `[VERIFICAR: edição e ano]` de Samanez (item 42, com a correção do nome).
- `[VERIFICAR: número e título do capítulo]` de Hull (item 43).

**`[VERIFICAR: ...]` que devem aparecer no texto final:**

- `[VERIFICAR: texto oficial do Comunicado BCB 7.684 (lido só em espelho)]`, no lugar do marcador atual do 7.684
  (item 18).
- `[VERIFICAR: cobertura de Assaf Neto por sumário: convenção linear e exponencial em prazo quebrado, taxa over,
  decomposição do montante composto]`, na glosa do item de Assaf Neto (item 41).
- `[VERIFICAR: cobertura de Samanez: exercícios de taxas equivalentes e nominais]`, na glosa do item de Samanez
  (item 42).

**`[FAIXA: ...]`:** nenhum.
