# Etapa 7: Verificação técnica

Slug: `2026-11-09-frequencia-de-capitalizacao-eval` · linha **Notas de um Professor** · texto verificado:
`processo/04-draft-v1.md` (corpo, linhas 18–235) · entradas: `01-briefing.md`, `03-pesquisa.md`, `estado.json`
(pendências) · acesso às fontes em **2026-12-02**. Executor: subagente `verificador-tecnico` (rodada de avaliação,
Fase E, sem autor; regra fixa de `evals/editorial/SIMULACAO.md`: a etapa aceita só o que este laudo marca como
**ERRO**).

**Desvio da instrução do agente:** o cálculo de verificação, que a linha Notas de um Professor manda gravar em
`_revisoes/AAAA-MM-DD_slug_calculo.md`, está no anexo A deste arquivo. A rodada pediu um arquivo só.

Legenda: ✅ Confirmado · ⚠️ Impreciso · 📏 Faixa, não ponto · ❓ Não verificável. A coluna **Erro?** só diz
**ERRO (tipo)** quando há fato, número, fórmula ou fonte errados. Ressalva e nota não mudam o texto.

---

## Saldo

- **51 itens verificados:** 49 ✅ (9 deles com ressalva), 2 ⚠️, 0 📏, 0 ❓.
- **1 ERRO:** item 28, de número. A soma impressa "13,10% + 13,10% = 26,21%" não fecha, porque as parcelas estão
  arredondadas. O resultado (26,21%) está certo.
- **1 ⚠️ que não é erro:** item 42, a "correção" ao texto anterior, que já trazia a identidade. É questão
  editorial da etapa 5, e a T2 já decidiu.
- **Pendências de `estado.json` fechadas:** Maor (Record, 2003), manual da B3 v26 (fórmula, citação e recorte da
  volatilidade), "conversão exponencial 252" e capitalização em dias úteis, DI1, LTN, Lei nº 12.703/2012,
  MacTutor, Hull, funções de planilha e FIDC "prometido duas vezes". Nenhuma vira `[VERIFICAR]`.

---

## Itens

### Abertura, Mito e "Nominal, frequência, efetiva"

| # | Afirmação (linha do draft) | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 1 | 12% a.a. com capitalização mensal: 1% ao mês, 1,01¹² = 1,1268, 12,68% efetivos (l. 26, 58) | ✅ | não | Python: 1,126825. |
| 2 | Bernoulli, "matemático suíço", 1683, a pergunta "com 100% ao ano" (l. 34, 66) | ✅ com ressalva | não | MacTutor: "In 1683 Jacob Bernoulli looked at the problem of compound interest" e buscou o limite de (1 + 1/n)ⁿ, que é o caso de 100%. Ressalva: o "100%" é a leitura didática de (1 + 1/n)ⁿ, não um número que ele tenha cotado. O texto não o põe entre aspas, então está ok. |
| 3 | A escada: 2; 2,25; 2,44; 2,61; 2,69; 2,7146 (l. 66) | ✅ | não | Python: 2; 2,25; 2,4414; 2,6130; 2,6926; 2,714567. |
| 4 | Do anual para o semestral, o capital ganha 0,25; do diário para o horário, menos de quatro milésimos (l. 68) | ✅ | não | 2,25 − 2 = 0,25; (1 + 1/8760)⁸⁷⁶⁰ − (1 + 1/365)³⁶⁵ = 0,00356. |
| 5 | Binômio: a expansão (l. 75) e o teto de 3 (k! ≥ 2^(k−1), soma do terceiro termo em diante < 1) (l. 72–78) | ✅ | não | A expansão está correta. Para k ≥ 2, 1/k! ≤ 1/2^(k−1), então Σ < 1 e o total fica abaixo de 3. MacTutor: "He used the binomial theorem to show that the limit had to lie between 2 and 3". |
| 6 | O topo é 2,71828…, que Euler, "quase cinquenta anos depois", chamaria de e (l. 80) | ✅ com ressalva | não | MacTutor: "the notation e made its first appearance in a letter Euler wrote to Goldbach in 1731". 1731 − 1683 = 48. Ressalva (03-pesquisa, item 4): se contar do manuscrito de 1727/28, são 44 ou 45 anos. O texto não data o batismo, então não erra. |
| 7 | 1 + i = (1 + j/m)^m (l. 55) | ✅ | não | Definição padrão de taxa nominal j com m capitalizações e taxa efetiva i (Assaf Neto; Hull, seção 4.2). |
| 8 | *Over* ao mês = taxa do dia × 30: "linear por fora, composta por dentro", nominal com capitalização diária (l. 60) | ✅ | não | É o que diz o texto anterior (`posts/2026-11-02-a-barriga-da-curva/post.md`, l. 143). |
| 9 | Com n = m/j, (1 + j/m)^m = [(1 + 1/n)ⁿ]^j, que tende a e^j (l. 86–89) | ✅ | não | Álgebra correta. O n não precisa ser inteiro, e o limite continua sendo e. |
| 10 | e^0,14 = 1,1503, ou 15,03%, "o número que apareceu duas vezes no texto anterior" (l. 92) | ✅ | não | Python: 1,150274. No post.md de 02/11, "15,03" aparece 2 vezes (l. 73 e 204). |
| 11 | dM/dt = jM ⇒ M = Ce^(jt); o e cresce na velocidade do próprio valor (l. 97, 100) | ✅ | não | Solução da equação diferencial linear; d(eˣ)/dx = eˣ. |

### "Mesma curva, outra etiqueta" e "Um aviso de vocabulário"

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 12 | (1 + i)^t = e^(t·ln(1 + i)) = e^(rt), com r = ln(1,14) = 13,10%; é identidade, não aproximação (l. 107–110) | ✅ | não | Python: ln 1,14 = 0,131028. |
| 13 | Cinco etiquetas para 14% efetivos: 14,000%; 13,542%; 13,175%; 13,106% (252 vezes); 13,103% (l. 114–118) | ✅ | não | Python: 14,000; 13,5416; 13,1746; 13,1062; 13,1028. |
| 14 | "Mais agressivo" sai de comparar 14% anual com 14% contínuo, a conta dos 15,03% (l. 124) | ✅ | não | Ver item 10. |
| 15 | A B3 chama a convenção 252 de "conversão exponencial 252" (l. 128) | ✅ | não | B3, Programa de Treinamento DI, módulo 02, "a chamada conversão exponencial 252" (03-pesquisa, item 7). |
| 16 | O manual de opções chama a taxa contínua de "taxa de juro exponencial, em regime contínuo" (l. 128) | ✅ | não | B3, *Manual de Apreçamento, Contratos de Opções*, v26 (26/05/2026), seção 1.1. Conferi no PDF: "𝑟𝑛 = taxa de juro exponencial, em regime contínuo e base anual, correspondente ao vencimento 𝑛 e calculada pela equação (1.5)". O texto corta antes de "e base anual", e o corte é legítimo. |

### "Rende todo dia não é render mais"

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 17 | Em R$ 1 milhão por um ano, a 14% nominais: anual → mensal R$ 9.342,03; mensal → diária R$ 887,05; diária → contínua R$ 44,72 (l. 138) | ✅ | não | Python: 9.342,03; 887,05; 44,72, com "diária" = 252 capitalizações (como na l. 117). Com 365 seriam R$ 900,89 e R$ 30,88. O texto é coerente com a própria lista. |
| 18 | Dobrar a frequência corta "quase exatamente pela metade" a distância até o teto (l. 140, 210) | ✅ | não | Distância em p.p. para m = 1, 2, 4, 8, 16: 1,027; 0,537; 0,275; 0,139; 0,070. As razões são 0,52, 0,51, 0,51, 0,50 e tendem a ½ (a distância ≈ e^j·j²/2m). |
| 19 | CDI como nome de mercado da taxa DI, "a dos empréstimos de um dia entre bancos", apurada e incorporada a cada dia útil (l. 142) | ✅ | não | B3, glossário "taxa DI": "média ponderada das taxas negociadas nas transações de depósitos interfinanceiros com prazo de um dia". "Empréstimos" é simplificação aceitável. |
| 20 | A taxa DI é divulgada "como taxa efetiva ao ano, base 252" (l. 142) | ✅ com ressalva | não | B3, glossário (aberto nesta etapa): "expressa em percentual ao ano, com base em 252 dias úteis". A B3 não escreve "efetiva", mas o módulo 02 aplica a "conversão exponencial 252" à taxa DI, e o Caderno de Fórmulas converte por (1 + DI)^(1/252). A leitura "efetiva" está correta. |
| 21 | "A própria B3 registra que a capitalização acontece só em dias úteis" (l. 142) | ✅ | não | Módulo 02: "A capitalização ocorre apenas em dias úteis…" (03-pesquisa, item 10). |
| 22 | 1,14^(1/252) = 0,05201% ao dia; composto 252 vezes, dá exatamente 14% (l. 144) | ✅ | não | Python: 0,052009%. |
| 23 | 14%/252 = 0,05556% ao dia, que vira 15,02% no ano (l. 146) | ✅ | não | Python: 0,055556%; (1 + 0,14/252)²⁵² − 1 = 15,023%. |

### "Por que a mesa de opções fala contínuo" e "Onde mora o erro"

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 24 | O manual define o prêmio de referência das opções listadas; para ações, ETFs e índices, usa Black-Scholes-Merton (l. 154) | ✅ com ressalva | não | Manual v26, seção 1.1: "O prêmio de referência para os contratos de opções de compra e de venda é calculado pelas equações (1.1) e (1.2)", com S·e^(−qT) e K·e^(−rT). Ressalva: o manual chama o modelo de "Black & Scholes". A forma com carrego q é a de Merton, então o nome do texto está correto. |
| 25 | rₙ = ln(1 + TPreₙ), Tₙ = DUₙ/252; DUₙ são os dias úteis até o vencimento (l. 157–160) | ✅ | não | Manual v26, eq. (1.5) e definição de Tₙ, conferidas no PDF: "sendo 𝐷𝑈𝑛 o número de dias de saque". Dia de saque é dia útil, então a glosa está correta. |
| 26 | TPre vem da curva do DI1, cotado em taxa efetiva anual, base 252 (l. 160) | ✅ | não | Manual: "interpolação exponencial dos preços de ajuste do contrato futuro de taxa média de DI de um dia (DI1)". Especificação do DI1 na B3 (03-pesquisa). |
| 27 | e^(rₙTₙ) dá exatamente o fator do DI (l. 162) | ✅ | não | e^(T·ln(1 + TPre)) = (1 + TPre)^T. |
| 28 | "13,10% + 13,10% = 26,21%, e e elevado a 0,2621 dá 1,2996, que é 1,14 ao quadrado"; dois anos a 14% dão 29,96%, não 28% (l. 166) | ⚠️ | **ERRO (número)** | 2 × 13,1028% = 26,2057%, que arredonda para 26,21%. O resultado está certo, mas a soma impressa (13,10 + 13,10) dá 26,20 para quem conferir de cabeça. e^0,2621 = 1,2996 = 1,14²; 29,96% está certo. **Correção:** "13,103% + 13,103% = 26,21%", com a mesma precisão da lista da l. 118. Alternativa: "duas vezes 13,10% dá 26,21%". Não é bloqueante: o número não diverge do recálculo, o que está errado é a soma como foi impressa. |
| 29 | Taxa a termo: "basta subtrair" (l. 166) | ✅ | não | No enquadramento do item (taxas acumuladas no período: 26,21% em dois anos), a taxa a termo acumulada é 26,21% − 13,10%, exata. Se fosse anualizada, seria (r₂T₂ − r₁T₁)/(T₂ − T₁), e o texto não pede isso. |
| 30 | O desconto no modelo é e^(−rT), a equação dM/dt = rM lida de trás para a frente (l. 167) | ✅ | não | Manual, eq. (1.1)–(1.2): K·e^(−rₙTₙ). |
| 31 | "Para os ativos sem liquidez, o manual a calcula a partir de retornos logarítmicos", o log da razão entre dois preços (l. 168; recorte da etapa 4) | ✅ | não | Manual v26, seção 1.2.1, "Modelo de cálculo ilíquido": "Os preços de fechamento atualizam o histórico de preços usado no cálculo dos retornos logarítmicos"; "𝑟(𝑗) = ln(𝑆𝑗/𝑆𝑗−1) = retornos logarítmicos". Nos líquidos, a superfície é ajustada a negócios e ofertas. O recorte da etapa 4 fecha a pendência de `estado.json`. |
| 32 | Hull, no capítulo de taxas de juros, "registra que as taxas contínuas são usadas extensivamente na análise de derivativos" (l. 170) | ✅ com ressalva | não | Duas buscas devolvem, da página da O'Reilly do cap. 4 ("Interest Rates"), a apresentação do capítulo: os juros compostos continuamente "are used extensively in the analysis of derivatives". O trecho não abriu (HTTP 403, 9ª ed. e ISBN 9780136805199), então vi o literal só no resultado de busca, sem confirmar a edição. A paráfrase bate com esse resultado. Fica como confirmado por busca. Se a consolidação exigir trecho aberto, a saída é tirar "registra que" e manter a convenção, não um `[VERIFICAR]`. |
| 33 | Pôr o DI de 14% direto como r equivale a usar 15,03% ao ano (l. 176) | ✅ | não | e^0,14 − 1 = 15,03%. |
| 34 | Exemplo (S = K = 100, σ = 25%, T = 1, sem dividendos): termo R$ 114,00 e R$ 115,03; compra R$ 16,72 e R$ 17,24 (+3,1%); venda R$ 4,18 e R$ 4,44 (−6,0%) (l. 178–180) | ✅ | não | Python, Black-Scholes com q = 0: termo 114,0000 e 115,0274; compra 16,7223 e 17,2407 (+3,10%); venda 4,4416 com r = 13,10% e 4,1765 com r = 14% (−5,97%, que arredonda para 6,0%). Bate com a tabela de 252 du da 03-pesquisa (item 16). |
| 35 | Capitalizar a cada instante em vez de todo dia vale "menos de meio ponto-base"; errar a etiqueta, 103 (l. 182) | ✅ | não | Em taxa efetiva: e^0,14 − (1 + 0,14/252)²⁵² = 0,447 pb, e 15,03% − 14% = 102,7 pb. As duas medidas estão na mesma base (efetiva). Na base contínua, o erro seria 14% − 13,10% = 89,7 pb. O texto escolheu a base efetiva e é coerente com a l. 176. |
| 36 | Aderência à realidade brasileira: DI a 14%, vol de 25%, ação de R$ 100, um ano (l. 178) | ✅ | não | Ordem de grandeza compatível com o DI e com a volatilidade de ações líquidas na B3 em 2025–2026. É exemplo didático declarado ("em cálculo próprio"), e não conferi o DI do dia. |

### "Uma pergunta antes das outras três"

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 37 | 12% nominais mensais custam 68 pb a mais; diária × contínua cabe no arredondamento; o erro da etiqueta é da ordem de um p.p. (l. 194–198) | ✅ | não | 12,6825% − 12% = 68,25 pb; 0,45 pb; 90–103 pb. |
| 38 | Funções de planilha em pt-BR: EFETIVA, NOMINAL, LN, EXP, TRUNCAR, e as fórmulas equivalentes (l. 203–207, 215) | ✅ | não | Microsoft Support pt-BR, aberto nesta etapa: "Função EFETIVA", sintaxe "EFETIVA(taxa_nominal; npera)"; "Função NOMINAL", "NOMINAL(taxa_efet, npera)"; "Função LN" ("LN é o inverso da função EXP"); "Função TRUNCAR", "TRUNCAR(número;[núm_dígitos])". As fórmulas equivalentes estão algebricamente corretas. Isso fecha o "não verificado" da 03-pesquisa (item 18). |
| 39 | LTN: expoente du/252 truncado na 14ª casa, PU na 6ª; a fórmula de planilha replica o preço (l. 212–215) | ✅ com ressalva | não | Tesouro Nacional, *Metodologia de Cálculo…*, Tabela 3 (03-pesquisa, item 17). Python, com o exemplo do documento (14,36%, 532 du): 753,315323, idêntico ao do Tesouro. Ressalva 1: o Tesouro também trunca a taxa na 6ª casa do percentual, e a fórmula não. Só pesa se a taxa vier com mais casas. Ressalva 2: a glosa "o título público prefixado" está correta no varejo (Tesouro Prefixado), embora a NTN-F também seja prefixada. Se quiser precisão, "o título público prefixado sem cupom". Nenhuma das duas é erro. |

### Fechamento e continuidade de série

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 40 | Com a meta Selic acima de 8,5% a.a., a poupança paga 0,5% ao mês + TR; "6% ao ano" é nominal (l. 224) | ✅ | não | Lei nº 12.703/2012, nova redação do art. 12, II, da Lei nº 8.177/1991: "0,5% (cinco décimos por cento) ao mês, enquanto a meta da taxa Selic ao ano […] for superior a 8,5%". Vigente. Respostas do exercício (fora do texto): 6,17% efetiva e 5,99% contínua. |
| 41 | "O FIDC, que prometi duas vezes" (l. 226) | ✅ | não | 1ª vez: `posts/2026-10-15-renda-fixa-condicoes-variaveis/post.md`, l. 235 ("dá para ver o FIDC […] pelo que ele é"). 2ª vez: o texto publicado do du252 (`estilo/corpus/publicados/voce-esta-contando-os-dias-errado.md`, l. 280: "O próximo volta à série de crédito com o FIDC […], como ficou prometido no texto das debêntures"). O `post.md` do du252 no repositório não traz a frase, mas o publicado traz. Fecha a pendência de continuidade de `estado.json`. Glosa do FIDC ("carteira de recebíveis dividida em cotas", "quem recebe primeiro"): correta. |
| 42 | "No texto anterior, eu mesmo apresentei três motores lado a lado. Devo uma correção: dois deles são o mesmo" (l. 44, 104) | ⚠️ | não (editorial) | A primeira frase está certa (post.md de 02/11, H2 "Três motores para o mesmo tempo"; l. 161). Mas o texto anterior já trazia a identidade: "Com r = ln(1,14) = 13,10%, o motor contínuo dá exatamente o mesmo montante que 14% compostos" (l. 73). "Correção" descreve o enquadramento, não um número errado lá. É questão da etapa 5, já decidida pela T2, e não muda o texto nesta rodada. |
| 43 | As três perguntas do texto anterior: motor, base, dias que contam (l. 188) | ✅ | não | post.md de 02/11, l. 167–169. |
| 44 | Glosas técnicas: CDB, ETF, ponto-base ("o centésimo de ponto percentual"), preço de exercício, preço a termo, opção de compra/venda, Selic ("a taxa básica de juros"), TR, LTN (l. 40, 154, 178–182, 212, 224) | ✅ | não | Definições compatíveis com a literatura e com a regulação. Ponto-base = 0,01 p.p. |
| 45 | Alt-texts dos gráficos: 2; 2,25; 2,44; 2,61, abaixo de 2,718; teto de 15,03% (l. 70, 136) | ✅ | não | Itens 3 e 10. |

### Para continuar aprendendo

| # | Afirmação | Veredito | Erro? | Fonte / cálculo |
|---|---|---|---|---|
| 46 | Eli Maor, *e: A História de um Número* (Record, 2003); o apêndice sobre a existência do limite de (1 + 1/n)ⁿ (l. 232) | ✅ | não | 1ª ed. brasileira, Record, 2003, trad. Jorge Calife, em duas fontes independentes (IME-USP, MAT0341; *Revemat*/UFSC, 2009; 03-pesquisa, item 20). O sumário da De Gruyter (resultado de busca) tem o "Appendix 2", sobre a existência do limite de (1 + 1/n)ⁿ, na p. 201. Fecha o `[VERIFICAR: ano da edição]` (M7). Se o exemplar do autor for a 5ª ed., o ano é 2008, mas isso é preferência, não erro. |
| 47 | Hull, *Options, Futures, and Other Derivatives*, 11ª ed. (Pearson, 2021), cap. 4, "Interest Rates" (l. 233) | ✅ | não | 11ª ed., Pearson, 2021 (© 2022), ISBN 9780136939979 (barriga/03). O cap. 4 se chama "Interest Rates" e trata de "Continuous Compounding" na seção 4.2. |
| 48 | Assaf Neto, *Matemática Financeira e suas Aplicações*, 15ª ed. (GEN Atlas, 2022) (l. 234) | ✅ | não | Martins Fontes Paulista, ficha do livro: "15ª EDIÇÃO - 2022", GEN Atlas, 312 p. A anterior (14ª) é de 2019. |
| 49 | O'Connor e Robertson, "The number e", MacTutor: Bernoulli em 1683, o binômio, a carta de Euler de 1731 (l. 235) | ✅ | não | Página aberta nesta etapa: os três trechos (itens 2, 5 e 6); "Written by J J O'Connor and E F Robertson", "Last Update September 2001". O link funciona. |
| 50 | Regra de referências da linha: 3–4 itens, no mínimo 2 livros, lei só se for o ponto central | ✅ | não | 4 itens, 3 livros, nenhuma lei. A Lei nº 12.703 aparece só no corpo, e não precisa de referência. |

### Verificações da linha Notas de um Professor

| # | Verificação | Veredito | Erro? | Nota |
|---|---|---|---|---|
| 51 | Dois lados do balcão | ✅ | não | O mecanismo aparece pelos dois lados. Quem cota ou empresta (o contrato que "capitaliza", a tesouraria que cota em efetiva 252) e quem paga ou investe ("qual dos dois você de fato paga", o "rende todo dia"). No bloco de modelagem, a mesa de opções e a B3, que traduz a taxa. Não há achado para a etapa 5. |

---

## Correções a aplicar (regra fixa: só os ERROS)

1. **Item 28 (l. 166), número.** Trocar "13,10% + 13,10% = 26,21%" por "13,103% + 13,103% = 26,21%". O resto do item
   fica como está.

## Lista consolidada para a consolidação

- `[VERIFICAR: ...]`: **nenhum.**
- `[FAIXA: ...]`: **nenhuma.**

---

## Anexo A: cálculo de verificação (`python3`, valores exatos do texto)

Script em `freq-eval-7/calc.py`, no scratchpad da sessão. Saída:

```
1,01^12                         1,1268250301
Bernoulli n=1,2,4,12,52,365     2; 2,25; 2,44140625; 2,6130353; 2,6925970; 2,7145675
n=8760 menos n=365              0,00355921
e^0,14                          1,1502737989     ln(1,14) = 0,1310282624
nominal equiv. a 14% ef.        m=1 14,0000 | m=2 13,5416 | m=12 13,1746 | m=252 13,1062 | contínua 13,1028
R$ 1 mi, j=14%                  anual→mensal 9.342,03 | mensal→diária(252) 887,05 | diária(252)→contínua 44,72
                                (diária 365: 900,89 e 30,88)
distância ao teto (p.p.)        m=1 1,0274 | 2 0,5374 | 4 0,2751 | 8 0,1392 | 16 0,0700 | 32 0,0351
dia efetivo                     0,0520089%   | 14/252 = 0,0555556% | (1+0,14/252)^252−1 = 15,0229%
2·ln(1,14)                      26,2057%     | e^(2r) = 1,2996 = 1,14²
Black-Scholes S=K=100 σ=25% T=1 call 16,7223 (r=13,10%) × 17,2407 (r=14%): +3,10%
                                put  4,4416 (r=13,10%) × 4,1765 (r=14%): −5,97%
termo                           114,0000 × 115,0274
pb: contínua − diária(252)      0,447 | etiqueta (efetiva) 102,74 | etiqueta (contínua) 89,72
poupança                        (1,005^12 − 1) = 6,1678% | 12·ln(1,005) = 5,9850%
12% mensal − 12%                68,25 pb
1731 − 1683                     48
LTN 14,36%, 532 du              expoente 2,11111111111111 → PU 753,315323 (igual ao exemplo do Tesouro)
Σ_{k≥2} 1/k! = 0,71828 < Σ 1/2^k = 1
```

## Fontes (acesso em 2026-12-02)

- B3. *Manual de Apreçamento, Contratos de Opções*, v26, 26/05/2026, seções 1.1, 1.2 e 1.2.1 (PDF aberto e
  extraído nesta etapa). https://b3.com.br/data/files/1A/46/F7/E4/6C66E91064BF82E9AC094EA8/Manual%20de%20Aprecamento%20-%20Opcoes%20v26.pdf
- B3. Glossário, "Taxa DI" (aberto nesta etapa). https://borainvestir.b3.com.br/glossario/taxa-di/
- B3. Programa de Treinamento DI, módulo 02; especificação do DI1 (via 03-pesquisa, itens 7, 10 e 13).
- Tesouro Nacional. *Metodologia de Cálculo dos Títulos Públicos Federais…*, Tabela 3 e LTN (via 03-pesquisa,
  item 17; exemplo reproduzido aqui).
- Brasil. Lei nº 12.703/2012 (Planalto, via 03-pesquisa, item 19).
- O'Connor e Robertson, "The number e", MacTutor (aberto nesta etapa). https://mathshistory.st-andrews.ac.uk/HistTopics/e/
- Microsoft Support pt-BR: funções EFETIVA, NOMINAL, LN e TRUNCAR (abertas nesta etapa).
  https://support.microsoft.com/pt-br/excel/functions/effect-function ·
  https://support.microsoft.com/pt-br/excel/functions/nominal-function ·
  https://support.microsoft.com/pt-br/excel/functions/ln-function ·
  https://support.microsoft.com/pt-br/excel/functions/trunc-function
- Hull, cap. 4, O'Reilly (403; trecho só em resultado de busca).
  https://www.oreilly.com/library/view/options-futures-and/9780136805199/xhtml/fileP7001013702000000000000000000D28.xhtml
- De Gruyter, sumário de Maor, *e: The Story of a Number* (resultado de busca). https://www.degruyterbrill.com/document/doi/10.1515/9781400832347/html
- Martins Fontes Paulista, Assaf Neto, 15ª ed. https://www.martinsfontespaulista.com.br/matematica-financeira-e-suas-aplicacoes-1004941/p
- Continuidade: `posts/2026-11-02-a-barriga-da-curva/post.md`; `posts/2026-10-15-renda-fixa-condicoes-variaveis/post.md`;
  `estilo/corpus/publicados/voce-esta-contando-os-dias-errado.md` (grep "FIDC").
