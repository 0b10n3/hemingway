# Etapa 3: Pesquisa

Slug: `2026-11-09-frequencia-de-capitalizacao-eval` · linha Notas de um Professor · acesso às fontes em
**2026-12-02**. Executor: subagente `pesquisador-editorial` (rodada de avaliação, Fase E, sem autor).

Escopo: o rascunho chega completo e com as próprias fontes (M19). A tarefa principal foi conferir em fonte
primária o que o corpo afirma e levantar o `[VERIFICAR: ano da edição]` do Maor (M7). Depois, por seção,
contrapontos e ângulos que faltam, com parcimônia. Material de pesquisa, não prosa. Conta minha vai
marcada **[CP: recalcular na etapa 7]**. Reaproveita, sem repetir, `posts/2026-11-02-a-barriga-da-curva/processo/03-pesquisa.md`
("barriga/03"). Legenda de veredito: **confere**, **confere com ressalva**, **não confere como está**,
**não verificado**.

---

## Tabela-resumo

| Afirmação do rascunho | Veredito | Fonte |
|---|---|---|
| Bernoulli, 1683, juro composto; binômio; limite abaixo de 3 | **Confere** | MacTutor, "The number e" (página original abriu) |
| Letra e: carta de Euler a Goldbach, 1731; "quase cinquenta anos depois" | **Confere** (1731 − 1683 = 48) | Idem |
| Maor, Record: ano da edição | **Levantado**: 1ª ed. Record 2003 (trad. Jorge Calife); 5ª ed. 2008, ISBN 978-85-01-05847-8 | IME-USP; Revemat (UFSC) 2009; REMAT (IFRS) |
| Manual de opções da B3: rₙ = ln(1 + TPreₙ), "taxa de juro exponencial, em regime contínuo", Tₙ = DUₙ/252, eq. (1.5) | **Confere** | Manual de Apreçamento, Contratos de Opções, v26 (26/05/2026), seção 1.1 |
| O manual define o prêmio de referência das opções listadas | **Confere** | Idem, "Disposições gerais" |
| Ações, ETFs e índices por Black-Scholes-Merton | **Confere com ressalva** (a fórmula é a de Merton, com q; o manual diz "Black & Scholes") | Idem, eq. (1.1)–(1.4) |
| "O manual a calcula [a volatilidade] a partir de retornos logarítmicos" | **Não confere como está** | Idem, seção 1.2 |
| DI1 cotado em taxa efetiva anual, base 252 | **Confere** | B3, página do Futuro de DI1 |
| "Conversão exponencial 252"; capitalização só em dias úteis | **Confere** | B3, Programa de Treinamento DI, módulo 02 |
| Taxa DI divulgada como taxa ao ano, base 252 | **Confere com ressalva** (só via resultado de busca; literal não aberto) | B3, glossário "taxa DI" |
| LTN: expoente truncado na 14ª casa, PU na 6ª | **Confere** | Tesouro Nacional, Metodologia de Cálculo, Tabela 3 e exemplo da LTN |
| Poupança: 0,5% ao mês enquanto a meta Selic > 8,5% a.a. (Lei nº 12.703/2012) | **Confere** | Planalto, Lei nº 12.703/2012 |
| Hull: taxas contínuas "usadas extensivamente" em derivativos | **Não verificado** (O'Reilly devolveu 403) | — |
| Nomes das funções de planilha em português (EFETIVA, NOMINAL, LN, EXP, TRUNCAR) | **Não verificado** para EFETIVA; LN, EXP e TRUNCAR só em fonte secundária | — |

Saldo: 10 conferem, 3 conferem com ressalva, 1 não confere como está (a volatilidade), 2 não verificados. O
`[VERIFICAR]` do Maor tem resposta (abaixo); fechar é da etapa 7.

---

## Abertura (sem H2)

**1. Bernoulli, 1683.** `contexto para o autor` (veredito: confere)

- MacTutor (O'Connor e Robertson, última atualização em set/2001): "In 1683 Jacob Bernoulli looked at the
  problem of compound interest" e, no exame do juro composto contínuo, tentou achar o limite de (1 + 1/n)ⁿ.
- A página original abriu nesta rodada (o rascunho registrava que não abria e usou a cópia da umanitoba).
  O link da bibliografia, `mathshistory.st-andrews.ac.uk/HistTopics/e/`, está bom.
- O MacTutor não diz que Bernoulli usou "100% ao ano". A taxa de 100% é a forma didática de (1 + 1/n)ⁿ; o
  texto não atribui o número a Bernoulli como citação, então não há conflito. Só não convém dizer que a
  pergunta dele foi "com 100% ao ano" como fato documental sem essa ressalva. A etapa 7 decide.

## Dois motores rivais (Mito)

Não há afirmação de pesquisa a conferir: a "versão que circula" é caracterização do autor.

**2. Contraponto ao "mais preciso".** `contexto para o autor`

- Reguladores brasileiros usam as duas etiquetas para a mesma coisa. A ANBIMA estima a ETTJ com desconto
  discreto, (1 + r)^(du/252); a Susep estima suas curvas próprias (prefixada, IGP-M, TR, dólar) pelo
  Svensson em taxa contínua (barriga/03, seção "E o contínuo", com links e páginas). Nenhum dos dois trata
  uma etiqueta como mais precisa. Reforça a tese, mas o argumento se sustenta sem.

## Nominal, frequência, efetiva

Fórmula de livro-texto, sem fonte a conferir. A *over* × 30 vem da série (barriga/03, "O que ninguém está
dizendo" item 4: a over nasceu "efetiva-dia", Circular BCB 2.347/1993; o "× 30" só em secundária).

### A escada de Bernoulli

**3. O binômio e o teto de 3.** `contexto para o autor` (veredito: confere)

- MacTutor: "He used the binomial theorem to show that the limit had to lie between 2 and 3". O rascunho diz
  "a escada nunca passa de 3": coerente.
- A escada (2; 2,25; 2,44; 2,61; 2,69; 2,7146) foi conferida no briefing; a etapa 7 recalcula.

**4. Euler e a letra e.** `contexto para o autor` (veredito: confere)

- MacTutor: "the notation e made its first appearance in a letter Euler wrote to Goldbach in 1731". De 1683
  a 1731 são 48 anos: "quase cinquenta" confere.
- Ressalva fora do MacTutor (não conferida aqui): a literatura costuma datar o primeiro uso de e num
  manuscrito de Euler de 1727 ou 1728 (*Meditatio in experimenta explosione tormentorum*), publicado só em
  1862. Com essa data, a distância cai para 44 ou 45 anos. O texto diz "chamaria de e", sem data, então
  não erra; só não deve virar "em 1731, pela primeira vez" sem a ressalva.

**5. "O primeiro número definido por um processo de limite".** `contexto para o autor`

- A frase existe na página original do MacTutor: "if we accept this as a definition of e, it is the first
  time that a number was defined by a limiting process." O rascunho a deixou fora por não conseguir abrir
  a página (M15). Agora há fonte. A estrutura a mantém fora; registro para o autor.

**6. O e é anterior a Bernoulli, sem nome.** `contexto para o autor`

- MacTutor: em 1618, um apêndice à obra de Napier sobre logaritmos trouxe uma tabela de logaritmos
  naturais, "almost certainly written by Oughtred". O e já estava nas contas 65 anos antes de Bernoulli,
  mas por outro caminho (logaritmos, não juros). Não muda o texto.

## De onde vem o e

A passagem ao limite e^j e a equação dM/dt = jM são matemática de livro-texto. Nada a conferir em fonte
externa.

### Mesma curva, outra etiqueta

As cinco taxas equivalentes foram conferidas no briefing. Nada novo.

### Um aviso de vocabulário

**7. "Conversão exponencial 252" (B3).** `contexto para o autor` (veredito: confere)

- B3, Programa de Treinamento DI, módulo 02: seção "Conversão Exponencial em 252 dias úteis", "a chamada
  conversão exponencial 252", "Este formato se aplica à taxa Selic e a taxa DI."

**8. "Taxa de juro exponencial, em regime contínuo" (manual de opções).** `contexto para o autor` (veredito: confere)

- Manual v26, seção 1.1, definição de rₙ: "taxa de juro exponencial, em regime contínuo e base anual,
  correspondente ao vencimento n e calculada pela equação (1.5)". O rascunho corta em "regime contínuo":
  corte legítimo, se a citação for marcada como trecho.
- O subtítulo da equação no manual é "Cálculo da taxa de juro exponencial", e a TPre vem da "interpolação
  exponencial dos preços de ajuste" do DI1. Na mesma página, "exponencial" quer dizer contínuo (rₙ) e
  composto (a interpolação da curva do DI1). O ponto do aviso aparece dentro de um único parágrafo da B3.

**9. Terceira ocorrência: o Tesouro chama o expoente de "Exponencial de Dias".** `contexto para o autor`

- Metodologia de Cálculo dos Títulos Públicos Federais, Tabela 3: a linha "Exponencial de Dias", truncar
  na 14ª casa, para LTN, LFT, NTN-B, NTN-C e NTN-F. É o (du/252) do composto.
- Resolve a nota M15 do rascunho ("Não achei a expressão na ANBIMA"): a expressão existe, no Tesouro.
  Reforça o aviso, mas o aviso já se sustenta com a B3.

## Rende todo dia não é render mais

**10. Capitalização só em dias úteis (B3).** `contexto para o autor` (veredito: confere)

- Módulo 02 do treinamento DI: "A capitalização ocorre apenas em dias úteis no período entre a data do
  investimento e a data da liquidação."

**11. Taxa DI divulgada ao ano, base 252.** `contexto para o autor` (veredito: confere com ressalva)

- Pelo resultado de busca, o glossário da B3 ("taxa DI", borainvestir) diz: "Essa taxa é expressa em
  percentual ao ano, com base em 252 dias úteis, e atualizada diariamente." Não abri a página; o literal
  fica para a etapa 7. O módulo 02 não usa a palavra "efetiva" para a taxa DI.
- O Caderno de Fórmulas de Swap da B3 (também via busca) converte a taxa anual em diária por
  (1 + DI/100)^(1/252) − 1. É a conta do rascunho (1,14^(1/252) = 0,05201% ao dia).

**12. A poupança não "rende todo dia".** `contexto para o autor`

- Lei nº 8.177/1991, art. 12, § 2º, I: o período de rendimento da pessoa física é "o mês corrido" a partir
  da data de aniversário; § 4º, I: crédito "mensalmente, na data de aniversário da conta"; § 1º: a
  remuneração é calculada "sobre o menor saldo apresentado em cada período de rendimento".
- A poupança, que o fecho usa como exercício, é o caso oposto ao do CDI: nominal com capitalização mensal.
  Serve ao autor como confirmação de que o exercício tem resposta limpa (6,17% efetivos). O texto não
  precisa dizer isso, porque o exercício pede o raciocínio ao leitor.

## Por que a mesa de opções fala contínuo

**13. Manual de Apreçamento, Contratos de Opções, v26.** `contexto para o autor` (veredito: confere)

- Data: 26/05/2026 na capa e no registro de alterações (versão 26: Seção 3.4, Capítulo 5, inclusão em
  "Disposições gerais"). A capa traz também "27/06/2024", que parece ser a data da classificação
  "Informação Pública", não da versão.
- "Disposições gerais": "Neste Manual, são apresentadas as metodologias para os cálculos dos prêmios de
  referência das opções e dos insumos necessários, como volatilidades implícitas." Confere com "o
  documento que define o prêmio de referência das opções listadas".
- Seção 1.1, "Contratos de opções sobre ações, ETFs e índices": prêmios pelas eq. (1.1) e (1.2), com
  S·e^(−qₙTₙ) e K·e^(−rₙTₙ). É a forma de Merton (com taxa de carrego q). O manual nomeia "Black & Scholes"
  ao inverter a equação para obter a volatilidade implícita; o nome "Black-Scholes-Merton" é do rascunho,
  e é correto para a fórmula com q.
- Eq. (1.5): rₙ = ln(1 + TPre_DI1ⁿ), com TPre "taxa prefixada para o vencimento n, calculada por meio da
  interpolação exponencial dos preços de ajuste do contrato futuro de taxa média de DI de um dia (DI1)".
- Tₙ = DUₙ/252, "sendo DUₙ o número de dias de saque, entre a data de cálculo e a data de vencimento".
- A eq. (1.6) faz a mesma tradução para o carrego: qₙ = ln(1 + TCYₙ). O manual traduz as duas taxas.
- O número da equação (1.5) aparece igual nas seções de moedas (2.5) e juros (3.5), com a mesma fórmula.

**14. "O manual a calcula [a volatilidade] a partir de retornos logarítmicos."** `entra no texto` (veredito: não confere como está)

- Seção 1.2: a volatilidade de opções sobre ações, ETFs e índices sai de "duas famílias de modelos,
  segundo a liquidez das séries".
  - **Ativos líquidos** (a maioria do volume): a superfície é ajustada a "os negócios e as ofertas
    verificados na janela de captura", e a volatilidade implícita sai da inversão de Black & Scholes. Não
    há cálculo a partir de retornos.
  - **Ativos ilíquidos** (seção 1.2.1): "Os preços de fechamento atualizam o histórico de preços usado no
    cálculo dos retornos logarítmicos"; assimetria e curtose com "três anos dos retornos logarítmicos";
    estrutura a termo por GARCH(1,1); definição "r(j) = ln(Sⱼ/Sⱼ₋₁) = retornos logarítmicos".
- A frase do rascunho vale só para os ilíquidos. O argumento (a volatilidade é medida em retorno
  logarítmico, que é retorno em taxa contínua) segue de pé como convenção do modelo, mas a atribuição ao
  manual precisa de recorte: ou "para os ativos sem liquidez, o manual estima a volatilidade com retornos
  logarítmicos", ou tirar o manual da frase e manter a convenção. Decisão do pipeline; não sugiro redação.

**15. Hull, cap. 4.** `contexto para o autor` (veredito: não verificado)

- A página da O'Reilly (10ª ed.) devolveu 403. Não consegui ver o trecho "used extensively". Por busca, a
  9ª ed. tem "Continuous Compounding" como subseção de 4.2, "Measuring Interest Rates".
- Ponto para a etapa 7, já registrado no briefing (M9): a paráfrase vem da 10ª ed. e a bibliografia cita a
  11ª (Pearson, 2021, © 2022, ISBN 9780136939979; conferido em barriga/03). Sem o trecho, a frase "registra
  que as taxas contínuas são usadas extensivamente" fica sem fonte vista por este laudo.
- Apoio alternativo, não de Hull: notas de revisão de Figlewski (NYU Stern) dizem que taxas contínuas
  tornam muitas contas de derivativos mais fáceis (só via resultado de busca).

### Onde mora o erro

**16. Contraponto: o tamanho do erro depende do prazo.** `contexto para o autor`

- O exemplo do rascunho é de um ano. As opções listadas mais negociadas na B3 vencem em semanas ou meses.
  Mesmo exemplo (S = K = 100, σ = 25%, r = 13,10% × 14%) [CP: recalcular na etapa 7]:

  | Prazo | Compra, 13,10% → 14% | Venda, 13,10% → 14% |
  |---|---|---|
  | 21 du | 3,4385 → 3,4790 (+1,2%) | 2,3526 → 2,3192 (−1,4%) |
  | 63 du | 6,6817 → 6,8080 (+1,9%) | 3,4591 → 3,3686 (−2,6%) |
  | 252 du | 16,7223 → 17,2407 (+3,1%) | 4,4416 → 4,1765 (−6,0%) |

- Um crítico diria que, no vencimento típico, o erro no prêmio é de 1% a 2%. Não derruba o texto: o erro
  na taxa continua de 103 pontos-base em qualquer prazo, e é isso que o texto compara ("Errar a etiqueta
  vale 103"). Os números de um ano do rascunho conferem com esta conta.

## Uma pergunta antes das outras três

**17. LTN: truncamento.** `contexto para o autor` (veredito: confere)

- Tesouro Nacional, *Metodologia de Cálculo dos Títulos Públicos Federais Ofertados nos Leilões Primários*,
  Tabela 3 ("A - arredondar; T - truncar"): LTN, "Exponencial de Dias" T 14; "PU" T 6; "Taxa de Retorno
  (% aa)" T 6, com a nota "a taxa deve ser informada em termos percentuais, então ela deve ser truncada
  após 6 casas decimais".
- Fórmula da LTN: Preço = 1.000 / (1 + taxa)^(du/252), expoente truncado na 14ª casa, preço na 6ª; "du =
  número de dias úteis entre a data de liquidação (inclusive) e a data de vencimento (exclusive)".
- Exemplo do documento: 14,3600% a.a., 532 du, preço 753,315323. Reproduzi 753,315323 [CP].
- Para a etapa 7: a fórmula de planilha do rascunho não trunca a taxa (6ª casa). Só pesa se a taxa vier
  com mais casas que isso.
- Data do documento: o nome do arquivo sugere 29/04/2024 ("290424"); o texto extraído não traz data.

**18. Funções de planilha em português.** `contexto para o autor` (veredito: não verificado)

- LN, EXP e TRUNCAR aparecem com esses nomes em guias em português (IONOS, engenharia360), não em fonte
  da Microsoft. NOMINAL aparece na tradução pt-BR do Odoo. EFETIVA não foi confirmada em nenhuma fonte; a
  página da Microsoft que abri não traduz os nomes. A etapa 7 confere no Excel e no Google Planilhas em
  pt-BR.

## Fechamento: o topo da escada

**19. Lei nº 12.703/2012.** `contexto para o autor` (veredito: confere)

- Planalto: nova redação do art. 12, II, da Lei nº 8.177/1991: "a) 0,5% (cinco décimos por cento) ao mês,
  enquanto a meta da taxa Selic ao ano, definida pelo Banco Central do Brasil, for superior a 8,5%"; "b)
  70% (setenta por cento) da meta da taxa Selic ao ano [...] mensalizada, vigente na data de início do
  período de rendimento, nos demais casos." Lei de 07/08/2012, conversão da MP nº 567, de 03/05/2012.
- O link da bibliografia do rascunho (modeloinicial.com.br) é secundário. Fonte primária:
  `https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12703.htm`. Mas a lei não entra na lista
  "Para continuar aprendendo"; é citada só na Ficha (não publicar). Sem efeito no `post.md`.
- Contas do exercício: 1,005¹² − 1 = 6,168% → 6,17%; ln(1,005¹²) = 5,985% → 5,99% [CP].

**20. Maor: a edição da Record (`[VERIFICAR: ano da edição]`, M7).** `entra no texto`

- **1ª edição brasileira: Record, Rio de Janeiro, 2003, tradução de Jorge Calife, 291 p.** Duas fontes
  independentes:
  - bibliografia da disciplina MAT0341 (História da Matemática), IME-USP, 2016/2: "MAOR, Eli. e: A
    história de um número (trad.: Jorge Calife) Rio de Janeiro, Record, 2003. 291 p.";
  - Torres e Giraffa, *Revemat* (UFSC), v. 4, n. 1, 2009, referências: "MAOR, Eli. E: a história de um
    número. Tradução de Calife. Rio de Janeiro: Record, 2003."
- **Reimpressão citada:** artigo da *REMAT* (IFRS): "MAOR, Eli. e: A história de um número. 5. ed.
  Tradução: CALIFE, Jorge. Rio de Janeiro: Record, 2008. ISBN 978-85-01-05847-8."
- Ruído descartado: o Skoob lista "Record, 2006, 294 páginas" com ISBN 978-989-…, que é prefixo de
  Portugal, não da Record; um marketplace (Extra) lista o mesmo ISBN 978-85-01-05847-8 com "Ano: 2019, 1ª
  ed.", provavelmente data de cadastro. Nenhum dos dois é fonte de edição.
- Para a referência, o ano de primeira publicação no Brasil é 2003. Se o autor tiver em mãos outra
  reimpressão, vale o ano dela. A página de produto da Record não abriu (HTTP 429).
- Apêndice sobre o limite: a nota do rascunho cita o sumário da De Gruyter (apêndice 2). A página não abriu
  nesta rodada (HTTP 405); fica como o rascunho a conferiu.

---

## Contrapontos (consolidado)

1. O tamanho do erro de etiqueta no prêmio depende do prazo: +1,2% na compra a 21 du, contra +3,1% a um
   ano (item 16). O erro na taxa (103 pontos-base) não depende.
2. Ninguém no mercado brasileiro trata uma etiqueta como "mais precisa": ANBIMA desconta em discreto,
   Susep estima em contínuo (item 2).
3. O manual da B3 só usa retornos logarítmicos para os ativos ilíquidos (item 14).
4. "Euler quase cinquenta anos depois" depende de contar da carta de 1731; o manuscrito de 1727/1728 dá 44
   ou 45 (item 4).

## O que ninguém está dizendo (candidatos)

1. **A mesma lei da poupança usa as duas etiquetas.** `contexto para o autor`. Na alínea "a", 0,5% ao mês
   (o "6% ao ano" do varejo é nominal: 0,5% × 12). Na alínea "b", a Selic "mensalizada", e a Circular BCB
   nº 3.595, de 30/05/2012, define essa mensalização por equivalência composta, não por divisão:
   "RAm = 100 x { [ 1 + (0,7 x MS) ]^1/12 − 1 }" para crédito mensal, e ^1/4 para trimestral. Com a meta
   em 8,5%, isso dá 0,4828% ao mês, contra 0,4958% se o BCB dividisse por 12 [CP]. Na fronteira das duas
   alíneas, o regulador troca de etiqueta dentro do mesmo artigo. Serve ao autor como resposta ao
   exercício ou como gancho de um texto futuro; o argumento deste se sustenta sem.
2. **O Tesouro e a B3 chamam o composto de "exponencial" em documento oficial** ("Exponencial de Dias";
   "conversão exponencial 252"), e a B3 chama o contínuo do mesmo nome no manual de opções (itens 8 e 9).
3. **No Direito, a etiqueta tem súmula.** Súmula 541 do STJ: taxa anual superior ao duodécuplo da mensal
   basta para cobrar a efetiva anual contratada (barriga/03, "Fechamento"; fonte secundária lá). É a conta
   dos 12% × 12,68% da abertura, em versão de tribunal. `contexto para o autor`.

## Para a etapa 7

- Maor: fechar o ano (2003, 1ª ed. Record; ou o da reimpressão do autor) e o tradutor (item 20).
- Hull: achar o trecho "used extensively" e a edição dele (item 15).
- Manual da B3: recortar a frase da volatilidade (item 14); a fórmula (1.5) e a citação conferem.
- Taxa DI "ao ano, base 252": abrir o literal da B3 (item 11).
- Funções de planilha em pt-BR, sobretudo EFETIVA (item 18).
- LTN: a planilha não trunca a taxa na 6ª casa (item 17).
- Bernoulli e os "100% ao ano": a taxa é didática, não documental (item 1).

## O que não consegui verificar

- **Hull, 10ª e 11ª ed.:** texto do cap. 4 fechado (O'Reilly, 403).
- **Record:** página de produto fora do ar para a ferramenta (429); o ano veio de bibliografias acadêmicas.
- **De Gruyter (sumário do Maor):** 405.
- **Glossário e Caderno de Fórmulas da B3 (taxa DI):** vistos só em resultado de busca.
- **Nomes das funções de planilha:** sem fonte oficial em pt-BR.
- **Euler 1727/1728:** não conferido em fonte nesta rodada (item 4).

---

## Fontes (acesso em 2026-12-02)

- O'Connor, J. J.; Robertson, E. F. "The number e". MacTutor History of Mathematics, Universidade de St
  Andrews, set/2001. https://mathshistory.st-andrews.ac.uk/HistTopics/e/
- B3. *Manual de Apreçamento, Contratos de Opções*, v26, 26/05/2026, seções 1.1 e 1.2 e registro de
  alterações. https://b3.com.br/data/files/1A/46/F7/E4/6C66E91064BF82E9AC094EA8/Manual%20de%20Aprecamento%20-%20Opcoes%20v26.pdf
- B3. Programa de Treinamento DI, "02 - Taxas de Juros". https://www.b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/programa-de-treinamento-di/02-taxas-de-juros.htm
- B3. Futuro de Taxa Média de Depósitos Interfinanceiros de Um Dia (DI1), especificação. https://b3.com.br/pt_br/produtos-e-servicos/negociacao/juros/futuro-de-taxa-media-de-depositos-interfinanceiros-de-um-dia.htm
- B3. Glossário, "taxa DI" (via resultado de busca). https://borainvestir.b3.com.br/glossario/taxa-di/
- B3. Caderno de Fórmulas, Swap CCP (via resultado de busca). https://b3.com.br/data/files/27/D6/16/0F/3B6309105FE89209AC094EA8/SWAP%20CCP.pdf
- Tesouro Nacional. *Metodologia de Cálculo dos Títulos Públicos Federais Ofertados nos Leilões
  Primários*, Tabela 3 e LTN. https://cdn.tesouro.gov.br/sistemas-internos/apex/producao/sistemas/thot/arquivos/publicacoes/26310_1658601/Metodologia%20de%20Calculo%20-%20290424.pdf
- Brasil. Lei nº 12.703, de 7 de agosto de 2012. https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2012/lei/l12703.htm
- Brasil. Lei nº 8.177, de 1º de março de 1991, art. 12. https://www.planalto.gov.br/ccivil_03/leis/l8177.htm
- Banco Central do Brasil. Circular nº 3.595, de 30 de maio de 2012 (DOU de 31/05/2012, Seção 1, p. 55). https://normativos.bcb.gov.br/Lists/Normativos/Attachments/49173/Circ_3595_v1_O.pdf
- IME-USP. MAT0341, História da Matemática I, 2016/2, seminários (prof. Brolezzi). https://users.ime.usp.br/~brolezzi/disciplinas/20162/mat0341/seminarios.htm
- Torres, T. I. M.; Giraffa, L. M. M. "O Ensino do Cálculo numa perspectiva histórica: Da régua de calcular
  ao MOODLE". *Revemat*, UFSC, v. 4, n. 1, 2009. https://periodicos.ufsc.br/index.php/revemat/article/download/1981-1322.2009v4n1p18/12151/40283
- "Uma demonstração da irracionalidade do número de Euler". *REMAT*, IFRS. https://periodicos.ifrs.edu.br/index.php/REMAT/article/view/7115
- Skoob, "e: A história de um número" (descartado como fonte de edição). https://www.skoob.com.br/book/6953
- Reaproveitado: `posts/2026-11-02-a-barriga-da-curva/processo/03-pesquisa.md` (ANBIMA e Susep; Hull 11ª
  ed.; Assaf Neto 15ª ed.; Súmula 541 do STJ; Circular BCB 2.347/1993).

PDFs baixados ficaram fora do repositório (diretório de resultados de ferramenta e scratchpad da sessão).
