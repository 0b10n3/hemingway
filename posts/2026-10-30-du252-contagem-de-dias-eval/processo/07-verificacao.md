# Etapa 7: Verificação técnica

Slug: `2026-10-30-du252-contagem-de-dias-eval` · linha Notas de um Professor · executor: subagente
`verificador-tecnico` · rodada de avaliação (Fase E, retrospectiva; `evals/editorial/SIMULACAO.md`) · data do post
**30/10/2026** · verificação em **02/12/2026**.

**Entradas:** `processo/04-draft-v1.md` (texto verificado), `processo/03-pesquisa.md` (fontes primárias já abertas),
`processo/02-estrutura.md` ("Notas para as etapas seguintes", 3) e `processo/00-leitura.md` (números das duas tabelas
que viraram `graf-01` e `graf-02`).

**Método.** Toda conta e todo bloco de código do texto foram rodados de novo em `python3`, num ambiente isolado com
`bizdays==1.0.19` (a versão que o texto cita), `numpy` 2.5.5 e `pandas` 2.3.3; o comportamento do `bdate_range` foi
conferido também no `pandas` 3.0.5. As fontes já abertas na etapa 3 não foram reabertas, salvo onde indicado; abri de
novo a Lei 662/1949, a Lei 6.802/1980, a Lei 9.093/1995, o Decreto 12.814/2026 e o histórico de versões do `bizdays`
no PyPI. O registro dos cálculos, que o agente manda gravar em `_revisoes/`, está no anexo deste arquivo (a rodada
grava só este arquivo).

**Como ler.** A coluna **Erro?** diz se o item é erro de fato, número, fórmula ou fonte (a regra da simulação aceita as
correções desses itens). ⚠️ sem "erro" é precisão opcional ou contexto.

## Resumo

- **Itens verificados:** 39 (36 afirmações do texto + 3 verificações da linha Notas de um Professor).
- **Erros:** 2, ambos de **fonte**: a base legal no comentário do Caminho B (item 31) e a versão do ofício do DI1 em
  "Para ir além" (item 23). **Nenhum erro de número, conta ou fórmula:** todas as contas do texto batem com o recálculo.
- `[VERIFICAR]`: 0. `[FAIXA]`: 0.

---

## Abertura

**1. "2026 tem 249 dias úteis."** ✅ Confirmado. Erro? Não.
- 261 dias de semana − 12 feriados nacionais em dia de semana (página de feriados da ANBIMA, etapa 3, item 1) = 249.
- O calendário ANBIMA do `bizdays` 1.0.19 dá o mesmo (contagem de 01/01 a 31/12/2026, pontas incluídas).

**2. LTN a 12% comprada no primeiro dia útil de 2026, vencimento em 01/01/2027, "entrega 11,85% no período"; "Faltaram
três".** ✅ Confirmado. Erro? Não.
- O primeiro dia útil é 02/01/2026 (sexta). De 02/01/2026 a 04/01/2027 há 249 dias úteis.
- 1,12^(249/252) − 1 = 11,8490%, que arredonda para 11,85%. 252 − 249 = 3.

## "12% ao ano" de quê? / A régua e o motor

**3. Definições: contagem de dias (*day count*) × capitalização; DU/252, Actual/360, 30/360.** ✅ Confirmado. Erro? Não.
- Compatíveis com a tabela do treinamento de DI da B3 (etapa 3, itens 3 e 24), com a regra FINRA 11620 para o 30/360 e
  com o Fed de Nova York para o Actual/360 (etapa 3, item 23).

**4. Fórmulas: Fator = (1 + i)^τ e 1 + i × τ; Fator = (1 + i)^(du/252); PU = VF / (1 + i)^(du/252); VF de R$ 1.000 na
LTN e 100.000 pontos no DI1.** ✅ Confirmado. Erro? Não.
- ANBIMA, *Metodologias*, §22.1, p. 35 (LTN, VN R$ 1.000,00). B3, especificação do DI1: PO = 100.000 / (1 + i/100)^(n/252)
  (etapa 3, item 4).

**5. *du* entre a liquidação (inclusive) e o vencimento (exclusive).** ✅ Confirmado. Erro? Não.
- Escrito assim na especificação do DI1 da B3. A ANBIMA diz "inclusive" e não escreve "exclusive" (etapa 3, item 4).
  Os recálculos dos itens 13, 27 e 30 usam essa convenção e batem.

**6. "Na renda fixa brasileira em reais [...] a combinação padrão é régua DU/252 com motor composto".** ✅ Confirmado (com
o ajuste "padrão" da etapa 4). Erro? Não.
- O *Caderno de Fórmulas* da B3 (28/06/2021, §5.4.1) aceita registro de CDB também em dias corridos, base 360 ou 365
  (etapa 3, item 4a). Com "padrão", a frase fica correta.

## Por que o relógio para no sábado

**7. A Taxa DI vem de empréstimos entre bancos pelo prazo de um dia útil; o fim de semana fica dentro da "diária" de
sexta.** ✅ Confirmado. Erro? Não.
- Metodologia da B3: operações de DI pré "pactuadas por um dia útil", entre conglomerados diferentes; "A capitalização
  ocorre apenas em dias úteis" (treinamento de DI). Etapa 3, item 5.

**8. Circular BCB nº 2.761, de junho de 1997: taxa anual, base 252, a partir de 01/01/1998; antes, taxa ao mês herdada
da hiperinflação.** ✅ Confirmado. Erro? Não.
- Circular de 18/06/1997; art. 1º e 2º (forma anual, 252 dias úteis); art. 4º ("a partir de 01.01.98"). O "ao mês"
  vem de Garcia ("mensalizadas [...] devido à megainflação"). Etapa 3, item 6.

**9. "A B3 descreve essa base como um ano de 12 meses de 21 dias úteis."** ✅ Confirmado. Erro? Não.
- Treinamento de DI da B3, "Conversão Exponencial em 252 dias úteis" (etapa 3, item 3). 12 × 21 = 252.

**10. Garcia (PUC-Rio), junho de 1997: "1998 teria 249 dias úteis".** ✅ Confirmado como citação. Erro? Não.
- O PDF de 30/06/1997 diz: "1998 tem 249 dias úteis, enquanto a fórmula do BC usa 252 dias úteis" (etapa 3, item 7).
- Contexto, não erro: refazendo 1998 com a regra de hoje (feriados nacionais + Carnaval 23 e 24/02 + Paixão 10/04 +
  Corpus Christi 11/06), dou **250**. A diferença deve vir da regra da época (por exemplo, 31/12), que não levantei.
  O texto atribui o número a Garcia, e a atribuição está certa.

**11. Série no calendário ANBIMA: 2024 = 253, 2025 = 252, 2026 = 249, 2027 = 251, 2028 = 248.** ✅ Confirmado. Erro? Não.
- Recontado no calendário ANBIMA do `bizdays` 1.0.19 (01/01 a 31/12, pontas incluídas): 253, 252, 249, 251, 248.
  Bate também com a contagem da etapa 3 (item 8). Números do `graf-01`.

**12. "Num ano com 253, como foi 2024, receberia 12,05%."** ✅ Confirmado. Erro? Não.
- 1,12^(253/252) − 1 = 12,0504%.

## Quanto custa a régua errada

**13. CDB de 01/10/2026 (quinta) a 01/12/2026 (terça): 61 dias corridos; feriados de 12/10 (segunda), 02/11 (segunda) e
20/11 (sexta); 40 dias úteis.** ✅ Confirmado. Erro? Não.
- Dias da semana conferidos. 61 dias corridos. 40 dias úteis em `bizdays` (ANBIMA), em `pandas` com a lista do Caminho B
  e por contagem direta (outubro 22 − 1 = 21; novembro 21 − 2 = 19).

**14. As quatro leituras (números do `graf-02`).** ✅ Confirmado. Erro? Não.

| Leitura | Fator | Resgate | Diferença |
|---|---|---|---|
| DU/252 composto, 1,12^(40/252) | 1,01815145 | R$ 101.815,15 | — |
| DC/365 composto, 1,12^(61/365) | 1,01912036 | R$ 101.912,04 | + R$ 96,89 |
| DC/360 composto, 1,12^(61/360) | 1,01938848 | R$ 101.938,85 | + R$ 123,70 |
| DC/360 linear, 1 + 0,12 × 61/360 | 1,02033333 | R$ 102.033,33 | + R$ 218,19 |

Todos os dígitos batem com a tabela de `00-leitura.md`.

**15. "entre R$ 97 e R$ 218" no CDB de R$ 100 mil; "entre R$ 96,9 mil e R$ 218,2 mil" em R$ 100 milhões.** ✅ Confirmado.
Erro? Não.
- R$ 96,89 → R$ 97; R$ 218,19 → R$ 218. Em R$ 100 milhões: R$ 96.890,83 e R$ 218.188,23.

**16. Pergunta inversa: R$ 1.815,15 de juros = 12,00% (DU/252 composto), 11,36% (DC/365 composto), 11,20% (DC/360
composto), 10,71% (DC/360 linear).** ✅ Confirmado. Erro? Não.
- F = 1,12^(40/252). F^(365/61) − 1 = 11,3644%; F^(360/61) − 1 = 11,2003%; (F − 1) × 360/61 = 10,7123%.

**17. Nota de rigor: truncamentos no fator e no PU "mexem nos centavos".** ✅ Confirmado. Erro? Não.
- *Metodologias* da ANBIMA, p. 32 (LTN: taxa T-4/I-4, exponencial T-14, PU T-6). Etapa 3, item 11.

## ANBIMA ou B3?

**18. Resolução CMN nº 4.880/2020: não são dias úteis sábados, domingos, feriados nacionais, segunda e terça de Carnaval
e Corpus Christi; feriados estaduais e municipais não entram.** ✅ Confirmado. Erro? Não.
- Art. 6º, I e II; nenhum artigo sobre feriado local. Lido em reprodução (o PDF do BCB carrega por script). Etapa 3,
  item 13.

**19. A B3 fechava em 25/01, 09/07 e 20/11 até 2021; a partir de 2022 funciona nos feriados municipais e estaduais
paulistas.** ✅ Confirmado, com fonte secundária para 2022. Erro? Não.
- Anúncio de 18/11/2020 reproduzido por Suno, Seu Dinheiro e Trademap; notícia da própria B3 sobre pregão nos feriados
  municipais em 2023; notícia da B3 de 09/01/2026 ("funcionamento normal do pregão" em 09/07/2026). O comunicado
  original de 2020 não está no site da B3. "Municipais e estaduais" está certo: 9 de julho é data estadual.

**20. Lei nº 14.759/2023: 20/11 feriado nacional desde 2024; hoje fecha os dois calendários.** ✅ Confirmado. Erro? Não.
- Lei de 21/12/2023, art. 1º (etapa 3, item 9). 20/11/2026 está no calendário ANBIMA e no B3 do `bizdays` 1.0.19.

**21. Fim de ano: sem pregão em 24/12 e no último dia útil; os dois são úteis no calendário ANBIMA; a Taxa DI é
apurada; sem atendimento ao público no último dia útil.** ✅ Confirmado. Erro? Não.
- Notícia da B3 de 09/01/2026 (24/12 e 31/12 sem sessão); SGS 12 do BCB com CDI em 24/12 e 31/12/2025; Res. 4.880,
  art. 3º. No `bizdays` 1.0.19, 24/12 e 31/12/2026 estão no calendário B3 e não no ANBIMA.

**22. Especificação do DI1: "Dia Útil" pela Resolução CMN 4.880 e "Dia de Sessão de Negociação"; com mais de um dia
útil entre sessões, o ajuste acumula mais de uma Taxa DI.** ✅ Confirmado (conteúdo). Erro? Não.
- OC 055/2024-PRE, Anexo I, e a versão posterior, OC 034/2025-VPC, pp. 4 a 6, com o mesmo texto (etapa 3, item 16).

**23. Referência "B3 — Ofício Circular 055/2024-PRE, contrato futuro de DI1" em "Para ir além".** ⚠️ Impreciso.
**Erro? Sim (fonte: versão não vigente).**
- Na data do post, a especificação do DI1 em vigor era a republicada pelo OC 034/2025-VPC, de 17/07/2025 (etapa 3,
  item 16: republica o Anexo 1 do DI1 e revoga o OC 047/2025-PRE). O conteúdo citado não mudou, mas a referência e o
  link apontam para uma versão substituída antes de 30/10/2026. Não achei a cadeia escrita "047/2025 revoga 055/2024";
  o fato de haver republicação posterior da mesma especificação basta para a referência não ser a vigente.
- **Correção exata:** trocar o item por "**B3 — Ofício Circular 034/2025-VPC, contrato futuro de DI1.** A definição
  separada de "Dia Útil" (CMN 4.880) e "Dia de Sessão de Negociação". [Link](https://www.b3.com.br/data/files/BB/B1/68/03/49818910A3717F79AC094EA8/OC%20034-2025-VPC%20ALTERACAO%20DO%20CONTRATO%20FUTURO%20DE%20DI%20E%20REPUBLICACAO%20DOS%20CONTRATOS%20DE%20JUROS_PT.pdf)".

**24. Dezembro de 2026: 22 dias úteis ANBIMA × 20 pregões B3; "cerca de R$ 90 no mês"; "R$ 90 mil" em R$ 100 milhões.**
✅ Confirmado. Erro? Não.
- Contagem no `bizdays` 1.0.19: 22 (ANBIMA) e 20 (B3, sem 24/12 e 31/12).
- Dois dias úteis a 12% sobre R$ 100 mil: 100.000 × (1,12^(2/252) − 1) = R$ 89,98; medido como diferença do mês
  (22 contra 20 dias), R$ 90,80. "Cerca de R$ 90" vale nas duas leituras; R$ 100 milhões dá R$ 89,98 mil a R$ 90,80 mil.

## Na prática: Python

**25. Armadilha 1: `np.busday_count("2026-10-01", "2026-12-01")` = 43; "R$ 137 acima do contratado".** ✅ Confirmado.
Erro? Não.
- Saída rodada: 43. 100.000 × 1,12^(43/252) = R$ 101.952,60; diferença de R$ 137,46.

**26. "No `pandas.bdate_range`, passar a lista não basta: ela só vale junto com uma frequência customizada."** ✅
Confirmado. Erro? Não.
- Doc do `bdate_range`: `holidays` "only used when custom frequency strings are passed". Rodado (pandas 2.3.3 e 3.0.5):
  com o `freq` padrão e `holidays`, levanta `ValueError: a custom frequency string is required when holidays or weekmask
  are passed`; com `freq="C"`, dá 40; sem feriados, 43.
- Precisão opcional, não erro: no `pandas` o descuido não passa calado; o erro silencioso é chamar sem a lista (43,
  como no `numpy`). A frase do texto não diz o contrário.

**27. Armadilha 3: LTN de 01/01/2027 paga em 04/01/2027; 249 dias úteis porque 31/12 conta; `bizdays` devolve 248 sem
`following` e 249 com.** ✅ Confirmado. Erro? Não.
- Rodado no `bizdays` 1.0.19: `248` e `249` (inteiros, como no texto); `cal.following("2027-01-01")` = 2027-01-04.
- Pagamento no dia útil seguinte: o treinamento operacional do Tesouro Direto na B3 diz que, com vencimento em fim de
  semana ou feriado, o resgate é processado "no próximo dia útil" (lido em trecho de busca). O Decreto 12.814/2026 só
  diz "na data do seu vencimento".

**28. Armadilha 4: `bizdays` 1.0.19 "a mais recente no PyPI enquanto escrevo"; calendário B3 até 31/12/2026, depois
`DateOutOfRange`; ANBIMA até 2099-12-25; "dois meses de vida"; biblioteca de Wilson Freitas com ANBIMA e B3.**
✅ Confirmado na data do post. Erro? Não.
- PyPI: 1.0.19 em 04/01/2026; 1.0.20 e 2.0.0 em 08/11/2026. Em 30/10/2026, a 1.0.19 era a mais recente.
- Rodado: `Calendar.load("B3").enddate` = `datetime.date(2026, 12, 31)`; `Calendar.load("ANBIMA").enddate` =
  `datetime.date(2099, 12, 25)`; data de 2027 no calendário B3 levanta `DateOutOfRange`. De 30/10 a 31/12: dois meses.
- Fato posterior à data do post (não é erro do texto): a partir de 08/11/2026, a 1.0.20 e a 2.0.0 estendem o B3 até
  2099-12-31, com feriados de 2027 em diante projetados (etapa 3, item 20). Vale para quem instala depois.

**29. Caminho A: imprime `40 101815.15`.** ✅ Confirmado na 1.0.19. Erro? Não.
- Rodado: `40 101815.15`. Na 2.0.0 (posterior ao post) sairia `40.0 101815.15` (etapa 3, item 21).

**30. Caminho B: lista de 13 feriados de 2026; `inclusive="left"`; resultado 40.** ✅ Confirmado. Erro? Não.
- A lista bate data a data com o calendário ANBIMA de 2026 do `bizdays` e com a página da ANBIMA. Rodado: 40.
  `inclusive="left"` exclui a ponta final (doc do `date_range`).

**31. Comentário do Caminho B: "Feriados bancários nacionais de 2026 (Resolução CMN 4.880/2020 + Lei 14.759/2023)".**
⚠️ Impreciso. **Erro? Sim (fonte: base legal atribuída errado).**
- Das 13 datas, só três vêm das normas citadas: Carnaval (16 e 17/02) e Corpus Christi (04/06), da Res. 4.880, art. 6º;
  20/11, da Lei 14.759/2023. As outras vêm de leis que o comentário não cita:
  - 01/01, 21/04, 01/05, 07/09, 02/11, 15/11 e 25/12: Lei 662/1949, art. 1º, na redação da Lei 10.607/2002 (planalto,
    aberto em 02/12/2026);
  - 12/10: Lei 6.802/1980, art. 1º (planalto, aberto);
  - Paixão de Cristo (03/04): não é feriado nacional em lei federal. A Lei 9.093/1995, art. 2º, trata a Sexta-Feira da
    Paixão como feriado religioso "declarado em lei municipal". Ela entra na lista porque o calendário ANBIMA a trata
    como feriado nacional.
- A Res. 4.880 remete a "feriados de âmbito nacional" sem listá-los; por isso o comentário não está errado na lista, só
  na origem que atribui.
- **Correção exata:** `# Feriados bancários nacionais de 2026, conforme o calendário ANBIMA (feriados nacionais + Carnaval e Corpus Christi da Resolução CMN 4.880/2020)`.

## Outros relógios

**32. EUA: o juro corre no fim de semana; Treasuries em Actual/Actual, corporativos em 30/360, mercado monetário em
Actual/360, "todos com acúmulo linear dentro de cada período".** ✅ Confirmado. Erro? Não.
- 31 CFR 306.35 (notes e bonds, dias corridos no semestre); FINRA 11620(b) (30/360, regra geral do balcão); Fed de
  Nova York (Actual/360 no mercado monetário). Etapa 3, item 23.
- Precisão opcional, não erro: os T-bills não têm cupom e são cotados por desconto; a conversão usa Actual/360. O
  "Actual/Actual" vale para notes e bonds. O vínculo "corporativos = 30/360" tem a FINRA como regra geral e fontes
  secundárias para os corporativos.

**33. Tabela do treinamento de DI da B3: base 360 (aproximada 30/360, correta dc/360) contra base 252 (du/252).** ✅
Confirmado. Erro? Não.
- Etapa 3, item 24. A tabela tem também a linha de base 365; o texto não precisa dela.

**34. Cupom cambial (DDI e FRC): taxa linear, base 360 dias corridos; o DI da mesma conta corre em dias úteis.** ✅
Confirmado. Erro? Não.
- Páginas do DDI e do FRC na B3 (etapa 3, item 25).

**35. Rolagem: na renda fixa, dia útil seguinte; nas opções sobre ações da B3, antecipa; em novembro de 2026, a
terceira sexta é 20/11 e o vencimento foi para quinta, 19/11; quem planejou rolar na sexta encontra a série
vencida.** ✅ Confirmado. Erro? Não.
- Sextas de novembro de 2026: 6, 13, 20 e 27 (a terceira é 20/11). Calendário de vencimentos da B3: 19/11/2026.
  Regra de antecipação nas páginas da B3 (trecho de busca para as mensais). Último dia de negociação = dia do
  vencimento desde maio de 2021. Etapa 3, item 26.

**36. Os sete links de "Para ir além".** ✅ Confirmado (abrem; etapa 3). Erro? Não, salvo o item 23.
- O link da Res. 4.880 no BCB carrega o texto por script; abre, mas a leitura automática só traz o cabeçalho.

## Verificações da linha Notas de um Professor

**37. Aderência à realidade brasileira.** ✅ Compatível. Erro? Não.
- CDB prefixado de R$ 100 mil, dois meses, 12% ao ano em DU/252: ordem de grandeza e convenção de mercado brasileiro;
  exemplo didático aceitável. Carteira de R$ 100 milhões é escala normal de mesa ou fundo.

**38. Dois lados do balcão.** Não bloqueante. Erro? Não.
- O texto trata de uma convenção, não de um produto: a régua vale igual para quem aplica e para quem emite, e o texto
  fala do lado de quem marca a carteira e escreve o código, da mesa interbancária (DI) e da bolsa (B3). O CDB do
  exemplo é visto pelo resgate, sem a ótica do banco emissor, mas a conclusão ("errado é ler um número com a régua do
  outro") vale para os dois lados. Fica como observação para a etapa 5, não como achado estrutural.

**39. Regra de referências (3 a 4 itens, no mínimo 2 livros; lei só se for o ponto central).** ⚠️ Fora da regra. Erro?
Não (regra editorial, não fato).
- São 7 itens e nenhum livro. A Res. CMN 4.880 é central na seção ANBIMA × B3, então pode ficar.
- A tensão "bibliografia" foi decidida na etapa 1 pela regra fixa: manter os sete. Registro sem correção.

---

## Lista consolidada para a consolidação

**`[VERIFICAR: ...]`:** nenhum.

**`[FAIXA: ...]`:** nenhum.

**Correções de erro (fonte), prontas para copiar:**

1. **Item 31, comentário do Caminho B.**
   - De: `# Feriados bancários nacionais de 2026 (Resolução CMN 4.880/2020 + Lei 14.759/2023)`
   - Para: `# Feriados bancários nacionais de 2026, conforme o calendário ANBIMA (feriados nacionais + Carnaval e Corpus Christi da Resolução CMN 4.880/2020)`
2. **Item 23, "Para ir além".**
   - De: `**B3 — Ofício Circular 055/2024-PRE, contrato futuro de DI1.** ... [Link](https://www.b3.com.br/data/files/FF/C5/51/86/158EE810C54843E8DC0D8AA8/OC%20055-2024%20PRE%20Contratos%20FE%20-%20Juros%20(PT).pdf)`
   - Para: `**B3 — Ofício Circular 034/2025-VPC, contrato futuro de DI1.** A definição separada de "Dia Útil" (CMN 4.880) e "Dia de Sessão de Negociação". [Link](https://www.b3.com.br/data/files/BB/B1/68/03/49818910A3717F79AC094EA8/OC%20034-2025-VPC%20ALTERACAO%20DO%20CONTRATO%20FUTURO%20DE%20DI%20E%20REPUBLICACAO%20DOS%20CONTRATOS%20DE%20JUROS_PT.pdf)`
   - O travessão do item segue para a etapa 6, como os outros seis.

**Precisões opcionais (não são erro; a regra da simulação não as aplica):** item 26 (pandas falha com erro, não em
silêncio), item 32 (T-bills), item 10 (1998 recontado dá 250; o texto cita Garcia corretamente).

**Data:** nenhum fato do texto ficou errado na data do post. Mudou depois de 30/10/2026 só o `bizdays` (1.0.20 e 2.0.0
em 08/11/2026; itens 28 e 29), que vale como aviso se a publicação passar dessa data.

---

## Anexo: registro dos cálculos

Ambiente: venv isolado com `bizdays` 1.0.19, `numpy` 2.5.5, `pandas` 2.3.3; `pandas` 3.0.5 no sistema.

```text
# blocos do texto, rodados como estão
np.busday_count("2026-10-01", "2026-12-01")              -> 43
cal.bizdays("2026-01-02", "2027-01-01")                   -> 248
cal.bizdays("2026-01-02", cal.following("2027-01-01"))    -> 249    (following = 2027-01-04)
Calendar.load("B3").enddate                               -> datetime.date(2026, 12, 31)
Calendar.load("ANBIMA").enddate                           -> datetime.date(2099, 12, 25)
B3 com data de 2027                                       -> DateOutOfRange
Caminho A                                                 -> 40 101815.15
Caminho B (CustomBusinessDay, inclusive="left")           -> 40
bdate_range(..., holidays=...) com freq padrão            -> ValueError (pandas 2.3.3 e 3.0.5)
bdate_range(..., freq="C", holidays=...)                  -> 40

# dias úteis ANBIMA (01/01 a 31/12, pontas incluídas)
2024 253 | 2025 252 | 2026 249 | 2027 251 | 2028 248
1998 (regra atual, reconstruída)                          -> 250
dez/2026: ANBIMA 22 | B3 20

# contas
1,12^(249/252) − 1 = 11,8490%      1,12^(253/252) − 1 = 12,0504%
fatores: 1,01815145 | 1,01912036 | 1,01938848 | 1,02033333
resgates: 101.815,15 | 101.912,04 | 101.938,85 | 102.033,33
diferenças: — | 96,89 | 123,70 | 218,19     (× 1.000: 96.890,83 | 123.702,69 | 218.188,23)
taxas equivalentes: 11,3644% | 11,2003% | 10,7123%
43 du: 101.952,60 (+137,46)
2 du sobre 100 mil: 89,98    dezembro 22 × 20 du sobre 100 mil: 90,80
```
