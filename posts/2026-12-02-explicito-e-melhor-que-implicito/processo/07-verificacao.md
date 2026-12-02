# Etapa 7: verificação técnica

Executor: subagente `verificador-tecnico`. Texto: corpo de `processo/04-draft-v2.md` (l. 10-185;
os números de linha se referem a esse arquivo). Apoio: `03-pesquisa.md` e o laudo da 5a
(`_revisoes/2026-12-02_2026-12-02-explicito-e-melhor-que-implicito_quant.md`), com a resposta do
autor ao bloqueante. Fontes acessadas em 2026-12-02. Linha Spoiler: sem `_calculo.md`.

Refiz na fonte o que mudou no v2, o que a etapa 3 e a 5a encaminharam e os links. Doran, Locke e
Latham, Mento et al. e Epton et al. foram lidos hoje na etapa 3, com trecho citado. Aqui conferi
se o texto atual diz o que esses trechos sustentam. Não reabri os PDFs.

**Placar:** 45 itens. 36 confirmados (4 com ressalva). 7 imprecisos, cobertos por 6 correções
(C1 a C6). Mais 1 correção opcional sobre item confirmado com ressalva (C7). 2 itens da 5a não
verificados, e o texto não depende deles. Nenhuma divergência numérica. Nenhum `[FAIXA]`. Nenhum
`[VERIFICAR]` no texto final.

## Correções

| # | Trecho (v2) | Fonte | Proposta |
|---|---|---|---|
| C1 | l. 117: "O PDI está cada vez mais presente nas empresas brasileiras. Segundo pesquisa da Sólides, 71% das empresas já têm PDI, contra 65% em 2025." | Sólides: 65% → 71%, amostras de 400 e 401 profissionais de RH e DP, sem painel. Recálculo (item 4): no melhor caso, +6 p.p. com p ≈ 0,07 | "O PDI está presente na maioria das empresas brasileiras pesquisadas. Segundo pesquisa da Sólides com 401 profissionais de RH e DP, 71% das empresas já têm PDI, contra 65% em 2025." |
| C2 | l. 121: "pelo menos 27 de cada 100 empresas têm o plano sem a conversa que deveria acompanhá-lo." | A Sólides mede "processo estruturado de feedback" e fala em "processo formal de feedback". Não mede conversa | "pelo menos 27 de cada 100 empresas têm o plano sem o processo de feedback que deveria acompanhá-lo." |
| C3 | l. 125: "E a conversa com o líder também anda rara." | Gallup, item 6 do Q12: "someone at work who encourages their development". Não é o líder e não mede conversa | "E o incentivo ao desenvolvimento também anda raro." |
| C4 | l. 105: "A maioria agiu em favor do grupo. Mas, [...] passaram a reter informação valiosa, excluíram o membro mais habilidoso e impediram [...]" | Resumo (PubMed 20649369): "In most cases, leaders behaved in a manner consistent with group goals"; "excluded a highly skilled group member". O desenho compara condições | "Na maioria dos casos, os líderes agiram em favor do grupo. Mas, quando a **hierarquia era instável**, os líderes com alta motivação por dominância retiveram informação valiosa, excluíram um membro muito habilidoso e impediram que alguém competente influenciasse a tarefa." |
| C5 | l. 109: "**escondem conhecimento** e **restringem o acesso dos liderados a recursos de desenvolvimento**" | Ishaq et al., resumo: "engage in knowledge hiding [...], restricting subordinates' access to developmental resources". Restringir é efeito de esconder | "**escondem conhecimento** e, com isso, **restringem o acesso dos liderados a recursos de desenvolvimento**" |
| C6 (opcional) | l. 85: "Sem perda de generalidade, como diria a matemática." | Na matemática, a expressão vale quando o caso especial cobre o geral. Aqui a suposição carrega o argumento: é ela que faz do sênior o substituto (T1, l. 103). Com um cargo no meio, a ameaça enfraquece (crítica 6) | Retirar a frase. A expressão é movimento do autor (notas do v2). Se ficar, fica sabendo disso |
| C7 (opcional) | l. 95: "Boa parte da literatura associa o platô a menor satisfação, pior desempenho e maior intenção de pedir as contas." | Yang et al.: o resumo sustenta os três. O corpo diz, sobre desempenho, "findings are mixed" (manuscrito, p. 14) | "Boa parte da literatura associa o platô a menor satisfação e maior intenção de pedir as contas. No desempenho, os achados são mistos." |

C1 a C5 não mexem no argumento. C2 e C3 trocam a palavra "conversa" pelo que a fonte mede. A ponte
"plano sem acompanhamento" (l. 123) continua de pé com C2.

## Números

| # | Afirmação | Recálculo / fonte | Veredito |
|---|---|---|---|
| 1 | Sólides: 71% com PDI em 2026, 65% em 2025 (l. 117) | Tabela do artigo de 03/11/2026: "Empresas com PDI 65% → 71% (+6 p.p.)" | Confirmado |
| 2 | Sólides: feedback estruturado de 54% para 44% (l. 117) | Mesma tabela: 54% → 44% (−10 p.p.). Recálculo: z ≈ −2,85, p ≈ 0,004, IC 95% de −16,9 a −3,1 p.p. (melhor caso, aleatórias simples independentes). "Caiu" resiste | Confirmado |
| 3 | "pelo menos 27 de cada 100" (l. 121) | `python3`: piso max(0; 0,71 + 0,56 − 1) = 0,27; teto min(0,71; 0,56) = 0,56; com independência 0,71 × 0,56 = 0,398. A Sólides chama o 27 de "cenário mais otimista". Denominador do texto: todas as empresas (entre as que têm PDI, o piso seria 38 em 100) | Confirmado |
| 4 | "cada vez mais presente" (l. 117) | `python3`: +6 p.p.; EP ≈ 3,29 p.p.; z ≈ 1,82; p ≈ 0,068; IC 95% de −0,4 a +12,4 p.p. No melhor caso, a alta não se distingue de ruído a 5%. São dois levantamentos de amostras diferentes, sem margem declarada | Impreciso (C1) |
| 5 | Gallup: 31%; 36% em janeiro de 2020 (l. 127) | Página linkada (656192, 12/11/2024): "Thirty-one percent of employees strongly agree that there is someone at work who encourages their development, down from 36% in January 2020." O par do texto é o da página. Queda de 5 p.p. | Confirmado |
| 6 | *Zen of Python*: "Ele lista 19 princípios" (l. 26) | PEP 20: "20 aphorisms, only 19 of which have been written down". `python3 -c "import this"`: título mais 19 linhas | Confirmado |
| 7 | "12 a 24 meses" (l. 146) e "próximos dois anos" (l. 153) | 24 meses = 2 anos. Coerentes | Confirmado |

## Fatos e citações

**8. *Zen of Python* como "princípios orientadores do design da linguagem" (l. 24).** PEP 20:
"guiding principles for Python's design". Autor Tim Peters. Confirmado.

**9. "Explícito é melhor que implícito (*Explicit is better than implicit*)" (l. 28 e 177).** É a
2ª linha da PEP 20 e de `import this`. A tradução é fiel. Confirmado.

**10. "Trocadilho com a fala de Hamlet" (l. 63).** "To be, or not to be, that is the question" é
a fala de Hamlet no Ato III, cena 1 (Folger; poets.org). Confirmado.

**11. Definição de PDI (l. 40).** Compatível com o uso no RH brasileiro: competências técnicas e
comportamentais, ações e prazo (Sólides, "Como fazer um PDI"; Gupy). Não há definição normativa.
Confirmado.

**12. "advisor em um banco de investimentos" (l. 51; 5a, citado de memória).** O assessor de
investimento é regulado pela CVM: Resolução CVM nº 178, de 14/02/2023, em vigor desde 01/06/2023
(art. 44), que revogou a Resolução CVM nº 16/2021. Pelo art. 2º, I, ele atua "como preposto de
intermediário integrante do sistema de distribuição de valores mobiliários". A página da norma
na CVM não mostra revogação. O texto não cita a CVM e não depende disso. O sentido de M&A para
"advisor" (a outra leitura da 5a) não conferi. Confirmado; sem correção.

**13. Platô hierárquico, "o ponto em que uma nova promoção se torna pouco provável" (l. 93).**
Yang et al., manuscrito, p. 3: "a stage where the probability of receiving promotion in the
future is unlikely" (Ference, Stoner e Warren, 1977). Confirmado.

**14. Menor satisfação, pior desempenho, maior intenção de sair (l. 95).** O resumo diz que os 72
estudos "revealed that career plateaued individuals generally report [...] poorer satisfaction
[...] poorer job performance [...] enhanced turnover intentions". O corpo gradua: intenção de
sair, "relatively strong evidence"; desempenho, "findings are mixed" (p. 14). Confirmado com
ressalva (C7, opcional).

**15. "A pessoa passa a sentir que a empresa não a apoia" (l. 97).** Resumo: "plateaued
individuals perceive a lack of support from their organisation". Confirmado.

**16. "Sem perda de generalidade" (l. 85).** Uso técnico impreciso depois do T1 (ver C6).
Impreciso.

**17. Maner e Mead: autores, "experimentos", papel de líder (l. 105).** Jon K. Maner e Nicole L.
Mead, *Journal of Personality and Social Psychology* 99(3), 482-497, 2010. São cinco
experimentos ("Five experiments"). O texto não dá o número. Se der, é cinco. O resumo trata os
participantes como líderes. Como o papel foi atribuído não está no resumo (texto completo
fechado). Confirmado.

**18. "A maioria agiu em favor do grupo" (l. 105).** O original fala em "In most cases", isto é,
de condições, não de pessoas. Impreciso (C4).

**19. Gatilho (l. 105).** "when their power was tenuous due to instability within the hierarchy,
leaders high (but not low) in dominance motivation prioritized their own power over group
goals". Confirmado.

**20. As três condutas (l. 105).** "They withheld valuable information from the group, excluded a
highly skilled group member, and prevented a proficient group member from having any influence
over a group task." A 1ª e a 3ª conferem. "O membro mais habilidoso" diz mais do que "a highly
skilled group member". "Passaram a" sugere mudança no tempo; o estudo compara condições.
Impreciso (C4).

**21. Rival externo (l. 107).** "These self-interested actions were eliminated when the group was
competing against a rival outgroup." Confirmado.

**22. Ishaq et al.: chefe ameaçado esconde conhecimento (l. 109).** Resumo via Crossref:
"supervisors who feel their hierarchical position threatened engage in knowledge hiding as a
resource-conserving behavior". 233 díades, dados defasados e de múltiplas fontes. Confirmado.

**23. "e restringem o acesso [...]" (l. 109).** No resumo, restringir o acesso é efeito de esconder
conhecimento, não uma segunda conduta. Impreciso leve (C5).

**24. "Os subordinados mais movidos por realização reagiram tomando a carreira nas próprias
mãos" (l. 109).** Resumo: os de alta "achievement striving" "adopt protean, self-directed
approaches". O próprio resumo usa "respond", então "reagiram" é fiel. Recorte, sem correção: o
texto omite a outra metade (os movidos por status reagem com condutas carreiristas). Confirmado.

**25. "sem a conversa que deveria acompanhá-lo" (l. 121).** A Sólides mede processo estruturado
(formal) de feedback. Conversa informal fica fora da medida, nos dois sentidos. Impreciso (C2).

**26. "Nas pesquisas de engajamento do Gallup, nos Estados Unidos" (l. 127).** O item é o nº 6
do Q12, que mede engajamento (Gallup 237047). A página linkada não diz o país. O rótulo "EUA" se
apoia em outras páginas do Gallup sobre o mesmo item: Harter (13/01/2025), EUA, 2024, n = 79.087,
± 0,5 p.p.: "Only 30% [...], down from 36% in March 2020"; e o PDF de 2026 e o artigo 712895,
EUA, 31% em fevereiro e maio de 2026 (etapa 3). Confirmado com ressalva. Alternativa, se o autor
quiser que o leitor ache o país no link: trocar o link para o artigo de Harter e o par para "só
30% [...]. Em março de 2020, eram 36%". Não misturar os dois pares.

**27. "concordam totalmente que existe alguém no trabalho que incentiva o seu desenvolvimento"
(l. 127).** Tradução fiel de "strongly agree that there is someone at work who encourages their
development". "Concordam totalmente" é a nota máxima da escala, e o texto diz isso. Confirmado.

**28. "E a conversa com o líder também anda rara" (l. 125).** O dado que vem a seguir não é sobre
o líder nem sobre conversa. Impreciso (C3).

**29. SWOT pessoal (l. 169).** Forças e fraquezas são internas; oportunidades e ameaças, externas
(definição corrente; ver Fontes). Confirmado.

**30. Skill Check (l. 169).** Página: "Para quem trabalha ou quer trabalhar no mercado financeiro
brasileiro, de aspirante a analista sênior. As perguntas mudam conforme o nível que você
declara." "15 questões, 3 por dimensão, calibradas para o seu nível." As dimensões são técnicas
(renda fixa, matemática financeira, dados e programação, IA aplicada, risco e regulação). O
relatório traz radar contra a expectativa do nível, 2 prioridades e gabarito. "Pontos fortes" não
aparece na página inicial, mas o código do app (`apps/skill_test`, componente
`StrengthsAndFocus`, seção "Pontos fortes e pontos de atenção") confirma. Confirmado.

**31. Doran: o A era *assignable*, "quem vai fazer" (l. 170).** Etapa 3, fac-símile de
*Management Review*, nov/1981, p. 35-36: "Assignable: specify who will do it." O texto não diz que
o sentido de "atingível" faltava; ele estava no R (*Realistic*). Confirmado.

**32. "Metas específicas e desafiadoras levam a desempenho maior do que o velho 'faça o seu
melhor'" (l. 170).** Locke e Latham (2002), p. 706: "specific, difficult goals consistently led
to higher performance than urging people to do their best". Confirmado. Nota para o autor, sem
correção: o exemplo da mesma linha não diz quanto reduzir o tempo, e é meta de resultado sobre
habilidade ainda não aprendida. Na mesma fonte (p. 708-709), nesse caso funciona melhor meta de
aprendizagem (5a e etapa 3, item 14).

**33. "Metas específicas acompanhadas de feedback funcionam melhor do que as mesmas metas sem
feedback" (l. 172).** Mento et al. (1987): "support for the efficacy of combining specific hard
goals with feedback versus specific hard goals without feedback". A base é de três estudos, N =
170 (p. 73). Epton et al. (2017) não acharam o efeito (d = 0,01). Confirmado com ressalva.

**34. "Evidências indicam que metas assumidas publicamente funcionaram melhor" (l. 173).** Epton
et al. (2017), resumo: "particularly effective if the goal was [...] set publicly". É moderador
entre estudos, e "Evidências indicam" já traz a cautela certa. Confirmado com ressalva.

## Trechos novos do v2

**35. T1 (l. 103).** "Sem cargo entre os dois" é premissa do próprio exemplo (l. 85), não dado.
"Para parte dos líderes" bate com as fontes: em Maner e Mead, a conduta aparece num subgrupo
(alta motivação por dominância) e numa condição (hierarquia instável); Ishaq et al. medem a
ameaça percebida à posição. Proteger o cargo corresponde a "prioritized their own power" e a
"resource-conserving behavior". Com a resposta do autor ao bloqueante, a "tese" da l. 109 passa a
ser a da ameaça, que é a que as fontes medem. Confirmado.

**36. T2: "Elas fazem o cargo crescer mesmo sem promoção" (l. 155).** Confirmado.
- Yang et al. separam o platô hierárquico (falta de promoção) do de conteúdo: "individuals do not
  receive further job responsibilities or they feel that their job is unchallenging" (manuscrito,
  p. 5). Atribuição nova ataca o segundo sem depender do primeiro. Na p. 11: responsabilidades
  adicionais "may reduce job content plateau because they add variety to work and may pose new
  challenges". O resumo: "proactivity and additional responsibilities given by the organisation
  are negatively related to career plateau" (correlacional).
- Rotondo e Perrewé (2000), *Journal of Applied Social Psychology* 30(12), 2622-2646, resumo via
  OpenAlex: "Positive activities, such as expanding job assignments, mentoring, [...] and projects
  or teams, were associated with more positive attitudes and higher perceived performance among
  plateaued employees." Na revisão de Yang (p. 21): "taking other assignments" como estratégia
  adaptativa. Amostra: 224 empregados de uma planta estatal nos EUA (tabela da revisão).
- O texto não promete resultado, só diz que o cargo cresce em conteúdo. A frase fica como está.
- Contexto para o autor, sem correção: no mesmo estudo, "lateral transfers" aparecem entre as
  respostas negativas, associadas a atitudes piores e a desempenho percebido menor entre os que
  estão em platô. O texto manda o plano "onde a vaga existe", não para uma transferência lateral.
  Se o autor quiser falar em mudar de área, vale saber disso.

**37. T2: o mapeamento das situações (l. 153-157).** Área de custo, sem vaga acima e líder sem
incentivo levam às situações 1 e 2, como definidas nas l. 69-113. Empresa que vai bem leva à 3
(l. 115). "Competente demais para o cargo" retoma a l. 75. Coerente. Confirmado.

**38. T3 (l. 173).** Sem dado novo. "O líder que se sente ameaçado pode ler o seu PDI como o plano
do próprio substituto" é inferência com "pode", coerente com Ishaq et al. e Maner e Mead.
Confirmado.

## Links (HTTP 200 em 2026-12-02)

**39. Gallup (l. 127).** Abre a página de 12/11/2024 com a frase dos 31% e dos 36% em janeiro de
2020. Confirmado (ver item 26 sobre o país).

**40. Skill Check (l. 169 e 185).** Abre o Syntaxis Skill Check. Confirmado.

**41. Spoiler anterior (l. 155).** Abre "Should I stay or should I go ...", seção Spoiler,
publicado em 15/11/2026. Pela API do arquivo do Substack, é o último Spoiler antes deste post. O
subtítulo trata de ficar ou sair. Confirmado.

## Pendências da etapa 3 e da 5a

**42. Yang et al. é 2019.** Crossref: *Journal of Vocational Behavior*, v. 110, p. 286-302, emitido
em fev/2019. A capa do manuscrito no King's College diz "110, Part B". O corpo não cita o ano. Se
houver referência: Yang, Niven e Johnson (2019). Confirmado. Nota: pela numeração impressa do
manuscrito, a definição de platô de conteúdo está na p. 5 e Rotondo e Perrewé na p. 21 (a
03-pesquisa diz p. 6 e p. 20). Sem efeito no texto.

**43. Ishaq et al. sem volume.** Crossref hoje: sem volume, número e páginas; online em
19/05/2026; DOI 10.1002/hrdq.70022. Título completo: "Hierarchy-Threatened Supervisors and
Knowledge Hiding: Implications for Subordinates' Career Self-Management". Confirmado.

O par do Gallup está no item 5 e no 26. Os cinco experimentos de Maner e Mead, no item 17.

**44. Composição das empresas brasileiras por porte e presença de RH (5a, de memória).** Não
verificado. Com C1, o texto passa a falar das "empresas pesquisadas" e não depende disso.

**45. Crescimento de risco, compliance e PLD nas instituições financeiras (5a, de memória).** Não
verificado. O texto fala do *backoffice* de uma área que a empresa não pretende expandir (l. 87) e
não afirma que toda área de custo fica parada. Não depende disso.

## Não verificável

Nada que esteja no texto. Ficam fechados, sem afetar nenhuma frase: os participantes e a
atribuição do papel de líder em Maner e Mead; o país da amostra de Ishaq et al.; o cruzamento das
duas perguntas da Sólides (o texto já usa "pelo menos"); o texto completo de Rotondo e Perrewé.

## Fora do escopo (para a etapa 6)

Vi de passagem, sem conferir a norma: "frente as expectativas" (l. 36), "possuiu um PDI" (l. 55),
"Não depende do seu gestor" e "nas próprias mão!" (l. 111), "construi uma aplicativo ( para
profissionais do mercado financerio )", "avalição" e espaço duplo em "e  lacunas" (l. 169).

## Lista para a consolidação

- **Correções recomendadas:** C1 a C5.
- **Correções opcionais (decisão do autor):** C6 ("sem perda de generalidade") e C7 (desempenho
  em Yang et al.).
- **`[VERIFICAR]` no texto final:** nenhum.
- **`[FAIXA]`:** nenhum. O 27 já vai como piso ("pelo menos").
- **Referências, se o autor nomear as fontes (tensão T1 do gate):** Maner e Mead (2010), *JPSP*
  99(3), 482-497; Ishaq, Zakariya e Bouckenooghe (2026), *HRDQ*, online em 19/05/2026, sem volume;
  Yang, Niven e Johnson (2019), *JVB* 110, 286-302; Rotondo e Perrewé (2000), *JASP* 30(12),
  2622-2646; Doran (1981), *Management Review*, nov/1981, p. 35-36; Locke e Latham (2002), *American
  Psychologist* 57(9), 705-717; Mento, Steel e Karren (1987), *OBHDP* 39(1), 52-83; Epton, Currie e
  Armitage (2017), *JCCP* 85(12), 1182-1198; Gallup, 12/11/2024; Sólides, 03/11/2026.

## Fontes (acessadas em 2026-12-02)

- Sólides, Aluysio Ferreira, 03/11/2026: https://solides.com.br/blog/pdi-e-feedback-mapa-rh-dp-2026/
- Sólides, "Como fazer um PDI": https://solides.com.br/blog/como-fazer-um-pdi/ · Gupy: https://gupy.io/blog/pdi-plano-de-desenvolvimento-individual
- Gallup 656192 (12/11/2024): https://www.gallup.com/workplace/656192/enabling-professional-growth-development.aspx
- Harter, Gallup 654911 (13/01/2025): https://www.gallup.com/workplace/654911/employee-engagement-sinks-year-low.aspx
- Gallup 2026 (PDF e 712895) e item 6 do Q12 (237047): conferidos na etapa 3, URLs em `03-pesquisa.md`
- PEP 20: https://peps.python.org/pep-0020/ · `python3 -c "import this"`
- Hamlet, Ato III, cena 1: https://www.folger.edu/explore/shakespeares-works/hamlet/read/3/1/ · https://poets.org/poem/hamlet-act-iii-scene-i-be-or-not-be
- SWOT: https://ebsco.com/research-starters/economics/swot-analysis · https://www.business.qld.gov.au/starting-business/planning/market-customer-research/swot-analysis/conducting
- Resolução CVM nº 178/2023: https://conteudo.cvm.gov.br/cvm_institucional/export/sites/cvm/legislacao/resolucoes/anexos/100/resol178.pdf · https://conteudo.cvm.gov.br/legislacao/resolucoes/resol178.html
- Maner e Mead (2010), resumo: https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=20649369&rettype=abstract&retmode=text · https://pure.eur.nl/en/publications/the-essential-tension-between-leadership-and-power-when-leaders-s/
- Ishaq et al. (2026), Crossref: https://api.crossref.org/works/10.1002/hrdq.70022
- Yang et al. (2019), Crossref: https://api.crossref.org/works/10.1016/j.jvb.2018.11.005 · manuscrito: https://kclpure.kcl.ac.uk/ws/files/138797749/Career_plateau_A_review_YANG_Accepted15Nov2018_Firstonline19Nov2018_GREEN_AAM_CC_BY_NC_ND_.pdf
- Rotondo e Perrewé (2000), DOI 10.1111/j.1559-1816.2000.tb02453.x, resumo: https://api.openalex.org/works/doi:10.1111/j.1559-1816.2000.tb02453.x
- Doran (1981), Locke e Latham (2002), Mento et al. (1987), Epton et al. (2017): URLs em `03-pesquisa.md`
- Skill Check: https://skill.syntaxis.com.br/ · código em `apps/skill_test/components/result/StrengthsAndFocus.tsx`
- Spoiler anterior: https://syntaxis.substack.com/p/should-i-stay-or-should-i-go · API: https://syntaxis.substack.com/api/v1/archive?sort=new
