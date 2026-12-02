# Etapa 3: Pesquisa

Slug: `2026-12-02-explicito-e-melhor-que-implicito` · linha Spoiler · acesso a todas as fontes em **2026-12-02**. Executor: subagente `pesquisador-editorial`.

Escopo: o texto é do autor e chega com as próprias fontes. A tarefa principal foi conferir em fonte primária cada afirmação de pesquisa do corpo. Depois, por seção, vêm contrapontos e ângulos que faltam, com parcimônia. O laudo traz material de pesquisa, não prosa. Conta minha vai marcada **[cálculo do pesquisador; recalcular na etapa 5a]**.

---

## Tabela-resumo

| Afirmação | Veredito | Fonte |
|---|---|---|
| Sólides: PDI em 71% (65% em 2025) | **Confere** | [Sólides, blog, 03/11/2026](https://solides.com.br/blog/pdi-e-feedback-mapa-rh-dp-2026/), tabela "Prática / 2025 / 2026" |
| Sólides: feedback estruturado em 44% (54% em 2025) | **Confere** | Idem |
| Sólides: 401 profissionais de RH e DP, campo de 10 a 17/04/2026 | **Confere** | Idem; [página do Mapa 2026](https://solides.com.br/blog/mapa-gestao-pessoas-brasil-2026/) |
| "71% das empresas" (unidade de medida) | **Confere com ressalva** | Idem. A Sólides escreve "empresas", mas quem respondeu foram 401 profissionais, sobre a empresa onde trabalham. Sem margem de erro, sem ponderação declarada |
| "27 de cada 100 empresas têm o plano sem a conversa" | **Não confere como número exato. 27 é piso** | Idem. A Sólides não publica o cruzamento e diz "mesmo no cenário mais otimista" |
| Gallup: 31% concordam totalmente; 36% em janeiro de 2020 | **Confere com ressalva** | [Gallup, 12/11/2024](https://www.gallup.com/workplace/656192/enabling-professional-growth-development.aspx). População: EUA (fontes de 2026). Há uma versão com metodologia que dá 30% em 2024 e 36% em **março** de 2020 |
| Maner e Mead (2010): líder, maioria pró-grupo, hierarquia instável, dominância, três condutas, rival externo | **Confere** (são **cinco** experimentos) | [Resumo no repositório da Erasmus](https://pure.eur.nl/en/publications/the-essential-tension-between-leadership-and-power-when-leaders-s/); DOI 10.1037/a0018559 |
| Ishaq, Zakariya, Bouckenooghe (2026): chefe ameaçado esconde conhecimento; movidos por realização tomam a carreira nas mãos | **Confere com ressalva** | Resumo via [Crossref](https://api.crossref.org/works/10.1002/hrdq.70022). 233 díades, dados defasados no tempo e de múltiplas fontes. País da amostra **não verificável** (texto completo fechado) |
| Yang, Niven, Johnson: definição de platô hierárquico | **Confere** | [Manuscrito aceito, King's College](https://kclpure.kcl.ac.uk/ws/files/138797749/Career_plateau_A_review_YANG_Accepted15Nov2018_Firstonline19Nov2018_GREEN_AAM_CC_BY_NC_ND_.pdf), p. 3 e 6 do manuscrito |
| Yang et al.: menor satisfação, pior desempenho, maior intenção de sair | **Confere com ressalva** (desempenho é a perna fraca: "findings are mixed") | Idem, resumo e seção "Job performance" |
| Yang et al.: a pessoa sente que a empresa não a apoia | **Confere** | Idem, resumo |
| Doran (1981): o A era *assignable* | **Confere** | [Doran, *Management Review*, nov/1981, p. 35-36](https://web.archive.org/web/20250908010801/https://community.mis.temple.edu/mis0855002fall2015/files/2015/10/S.M.A.R.T-Way-Management-Review.pdf) (fac-símile) |
| Locke e Latham (2002): metas específicas e difíceis superam "faça o seu melhor" | **Confere** | [*American Psychologist* 57(9), p. 706](https://web.archive.org/web/20251114052604/http://home.ubalt.edu/tmitch/642/articles%20syllabus/locke%20pract%20goal%20setting%202002%20am%20psy.pdf) |
| Mento, Steel, Karren (1987): metas com feedback superam as mesmas metas sem feedback | **Confere com ressalva** (três estudos, N = 170) | [OBHDP 39(1), p. 73 e 76](https://zenodo.org/records/1258559) |
| Epton, Currie, Armitage (2017): metas assumidas publicamente funcionaram melhor | **Confere com ressalva** (moderador entre estudos de mudança de comportamento, não teste direto) | [Manuscrito aceito, Stirling](https://dspace.stir.ac.uk/bitstream/1893/25978/1/goal%20meta%20%282017.09.25%29.pdf), resumo e seção de moderadores |
| Pietsch et al. (2024): SMART não supera "faça o seu melhor" em tarefa criativa (não usado no texto) | **Confere** | Resumo via [OpenAlex](https://api.openalex.org/works/doi:10.1080/01443410.2024.2420818); DOI 10.1080/01443410.2024.2420818 |
| *Zen of Python*: "Ele lista 19 princípios" | **Confere** (são 20 aforismos, 19 escritos) | [PEP 20](https://peps.python.org/pep-0020/), resumo |
| "Explicit is better than implicit" é um deles | **Confere** (é o 2º) | Idem |

Saldo: 11 conferem, 6 conferem com ressalva, 1 não confere como está (a conta do 27). Não verificáveis: o país da amostra de Ishaq et al. e o perfil dos participantes de Maner e Mead (texto completo fechado nos dois casos).

---

## Abertura (sem H2)

**1. *Zen of Python* (PEP 20).** `contexto para o autor`

- O resumo da PEP 20 diz: "Long time Pythoneer Tim Peters succinctly channels the BDFL's guiding principles for Python's design into 20 aphorisms, only 19 of which have been written down."
- A lista da página tem 19 linhas. "Explicit is better than implicit." é a segunda, logo depois de "Beautiful is better than ugly.". `python3 -c "import this"` devolve as mesmas 19 linhas, sob o título "The Zen of Python, by Tim Peters".
- Metadados: autor Tim Peters; tipo *Informational*; status *Active*; criada em 19/08/2004. A página registra que o texto foi postado originalmente na lista comp.lang.python, num fio chamado "The Way of Python". Não conferi o ano desse post.
- Veredito: "19 princípios" confere, porque são os 19 escritos. "Princípios orientadores do design da linguagem" bate com "guiding principles for Python's design".

---

## "O que é (deveria ser) um PDI?"

Não há afirmação de pesquisa a conferir. A definição de PDI e os três atributos (individual, alinhado, com prazo) são do autor. Não trouxe material novo: nada que achei sustenta a seção melhor do que ela já se sustenta.

---

## "Ter ou não ter, não pode ser uma questão"

### Situação 1 (equipe sem demanda de desenvolvimento)

**2. O outro tipo de platô: o de conteúdo.** `contexto para o autor`

- Yang et al. separam dois platôs. O **hierárquico** é a falta de promoção. O **de conteúdo** (*job content plateau*) é "a lateral stagnation in which individuals do not receive further job responsibilities or they feel that their job is unchallenging" (manuscrito, p. 6).
- A situação 1 (rotina de baixa complexidade, alguém "competente demais para o cargo") junta os dois: falta a vaga acima e falta desafio no cargo. O texto nomeia só o hierárquico, e só na situação 2.

### Situação 2 (área que a empresa não pretende expandir)

**3. Yang, Niven, Johnson: o que a revisão cobre.** `contexto para o autor`

- **Cobertura:** revisão sistemática de estudos empíricos publicados entre 1977 e 2017. Partiu de 141 fontes e ficou com **72 fontes empíricas** (67 artigos e 5 dissertações), quase todas quantitativas (manuscrito, p. 3-4).
- **Ano:** a referência das notas diz 2018. O artigo saiu online em novembro de 2018, mas a edição é de **2019**: *Journal of Vocational Behavior*, v. 110, Parte B, p. 286-302 (Crossref e capa do manuscrito). Vale para a etapa 7.
- **Definição (confere):** "Ference, Stoner, and Warren (1977) referred to career plateau as a stage where the probability of receiving promotion in the future is unlikely" (p. 3). "Hierarchical plateau illustrates the same concept as the initially proposed career plateau, which refers to a lack of promotion in an organisation" (p. 6).
- **Apoio (confere):** o resumo diz que os desfechos "can be explained by the fact plateaued individuals perceive a lack of support from their organisation".

**4. Yang et al.: os três desfechos que o texto cita.** `contexto para o autor` (veredito: confere com ressalva)

- O **resumo** sustenta a frase do texto: "career plateaued individuals generally report unfavourable affective outcomes (e.g., poorer satisfaction and well-being) as well as other undesirable work outcomes (e.g., poorer job performance and organisational commitment, and enhanced turnover intentions)".
- O **corpo** da revisão gradua a força de cada desfecho:
  - **Satisfação:** com platô medido de forma objetiva, os achados são "inconsistent". Com platô percebido (subjetivo), os estudos "consistently reported negative associations" (p. 11-12).
  - **Intenção de sair:** "relatively strong evidence" (p. 13-14).
  - **Desempenho:** "empirical research on this outcome is more complex and findings are mixed" (p. 14). Há estudos nulos (Near, 1985; Nachbagauer e Riedl, 2002). Os desenhos que os autores julgam mais rigorosos (platô percebido e desempenho medido por terceiros) "all indicated that hierarchical plateau negatively affects performance" (p. 16).
- Leitura: "boa parte da literatura associa" se sustenta para satisfação e intenção de sair. Para desempenho, o próprio corpo da revisão chama a evidência de mista.

**5. Maner e Mead (2010).** `contexto para o autor` (veredito: confere)

- Referência: *Journal of Personality and Social Psychology*, 99(3), 482-497. DOI 10.1037/a0018559. Li só o resumo (repositório da Erasmus). O texto completo está fechado: OpenAlex marca o artigo como "closed", e o repositório de Tilburg devolveu HTTP 403.
- **Número de experimentos: cinco.** "Five experiments identified factors within both the person and the social context that determine whether leaders wield their power to promote group goals versus self-interest."
- Cada parte da frase do texto tem trecho correspondente no resumo:
  - maioria pró-grupo: "In most cases, leaders behaved in a manner consistent with group goals." O original diz "na maioria dos casos" (das condições), não "a maioria das pessoas". A diferença é pequena;
  - gatilho: "when their power was tenuous due to instability within the hierarchy, leaders high (but not low) in dominance motivation prioritized their own power over group goals";
  - as três condutas: "They withheld valuable information from the group, excluded a highly skilled group member, and prevented a proficient group member from having any influence over a group task.";
  - rival externo: "These self-interested actions were eliminated when the group was competing against a rival outgroup."
- **Não verificado:** quem eram os participantes, como a instabilidade foi manipulada e qual conduta apareceu em qual experimento. O resumo não diz se as três condutas saíram do mesmo experimento ou de experimentos diferentes.
- **Recorte (para o autor):** o gatilho no estudo é a **instabilidade** da posição do líder, isto é, o risco de perder o posto. Não é a **pouca perspectiva de crescimento**. A ponte entre os dois (o coordenador sem para onde subir só pode ser substituído) é inferência do texto, não achado do estudo. Ishaq et al. (item 6) medem algo mais próximo: a ameaça percebida à posição hierárquica, em chefes reais.

**6. Ishaq, Zakariya, Bouckenooghe (2026).** `contexto para o autor` (veredito: confere com ressalva)

- Referência: "Hierarchy-Threatened Supervisors and Knowledge Hiding: Implications for Subordinates' Career Self-Management", *Human Resource Development Quarterly*. Saiu online em **19/05/2026** e ainda não tem volume nem páginas (Crossref). O título das notas omite o subtítulo.
- **Desenho:** "time-lagged, multi-source data from **233 supervisor–subordinate dyads**". A teoria é a da Conservação de Recursos (COR). O estudo é correlacional (levantamento em ondas), não experimento.
- **País:** **não verificável.** O resumo não diz. As afiliações são Bahria University e National University of Modern Languages (Islamabad, Paquistão) e Brock University (Canadá). O texto completo está fechado (Wiley HTTP 403; OpenAlex marca "closed"). Nenhum resumo ou citação que achei informa o país da coleta.
- **O que confere:** "supervisors who feel their hierarchical position threatened engage in knowledge hiding as a resource-conserving behavior, restricting subordinates' access to developmental resources". No resumo, esconder conhecimento é **a** conduta, e restringir o acesso é o efeito dela. O texto apresenta as duas como condutas separadas.
- **O que falta (recorte):** o resumo descreve duas reações, e o texto traz uma. "Subordinates high in status striving respond with **careerist behaviors** aimed at preserving external advancement resources, whereas those high in achievement striving adopt **protean, self-directed approaches** to replenish internal resources." "Tomar a carreira nas próprias mãos" corresponde à segunda. O texto omite a primeira (carreirismo, voltado para fora), que é a reação de quem busca status.

### Situação 3 (empresa vai bem, mas o PDI não funciona)

**7. Sólides/Offerwise, Mapa do RH & DP 2026: números e base.** `contexto para o autor` (veredito: confere; a unidade confere com ressalva)

- Fonte: artigo de Aluysio Ferreira no blog da Sólides, 03/11/2026. Tabela: "Empresas com PDI 65% → 71% (+6 p.p.)" e "Empresas com processo estruturado de feedback 54% → 44% (−10 p.p.)". Também: "Em 2025, a diferença entre os dois indicadores era de 11 pontos. Em 2026, chegou a 27."
- Amostra: "A pesquisa ouviu 401 profissionais de RH e DP de todo o Brasil entre 10 e 17 de abril de 2026". A edição anterior teve 400 respondentes. A página do Mapa diz "Respondentes de empresas de diferentes portes e regiões do Brasil" e "desenvolvido pela Sólides, em parceria com a Offerwise".
- **Empresas ou respondentes?** A unidade é o **respondente**, que informa sobre a empresa onde trabalha. A Sólides escreve "71% das empresas". Não há margem de erro, ponderação ou distribuição por porte, e nada garante um respondente por empresa. O relatório completo fica atrás de formulário. Não o li.
- **Mesma base?** As duas perguntas são da mesma edição e da mesma amostra de 401. A fonte não publica o enunciado nem a tabela cruzada.
- **Os números de 2025:** só os vi no comparativo do artigo de 2026. Não achei a edição de 2025 com o par 65% / 54%.
- **Quem publica:** a Sólides vende software de RH, com módulos de PDI e avaliação. O próprio artigo termina oferecendo um curso de PDI da empresa.
- "Processo estruturado de feedback" é processo formal. Não é o mesmo que "conversa". A fonte usa "processo formal de feedback".

**8. A conta do "27 de cada 100".** `entra no texto` (veredito: não confere como número exato)

- A fonte **não permite** o cruzamento. Ela compara dois percentuais totais e diz isto: "Quando se cruzam os dois indicadores, o retrato fica ainda mais incômodo. Afinal, **mesmo no cenário mais otimista**, mais de um quarto das empresas que têm PDI não conta com um processo formal de feedback para alimentá-lo." A própria Sólides trata o 27 como cenário mais otimista, isto é, como piso.
- Limites **[cálculo do pesquisador; recalcular na etapa 5a]**:
  - **piso de 27 em 100:** vale se toda empresa com feedback estruturado também tiver PDI (71 − 44);
  - **teto de 56 em 100:** vale se nenhuma empresa sem feedback ficar sem PDI, ou seja, se todas as 56 sem feedback tiverem PDI (min(71; 56));
  - **cerca de 40 em 100** se as duas práticas fossem independentes (0,71 × 0,56 = 0,398). É só uma referência, porque a fonte não diz se são independentes.
- O número exato está entre 27 e 56 e não pode ser lido na fonte. O que a fonte sustenta é "pelo menos 27".
- O `graf-01` previsto na etapa 2 mostra as duas séries e não afirma o 27. A observação de recorte não o afeta.

**9. Gallup: população, datas e as duas versões do número.** `entra no texto` (a população); `contexto para o autor` (a escolha entre as versões)

- A página linkada no texto ([656192](https://www.gallup.com/workplace/656192/enabling-professional-growth-development.aspx), 12/11/2024, sem autor) diz: "Thirty-one percent of employees strongly agree that there is someone at work who encourages their development, down from 36% in January 2020." **Não diz a população, o ano da medida de 31% nem a amostra.**
- **Versão com metodologia:** Jim Harter, "U.S. Employee Engagement Sinks to 10-Year Low", 13/01/2025 ([Gallup 654911](https://www.gallup.com/workplace/654911/employee-engagement-sinks-year-low.aspx)): "Only **30%** strongly agree that someone at work encourages their development, down from 36% in **March 2020**." População: adultos que trabalham em tempo integral ou parcial para organizações dos **EUA**, do Gallup Panel. Pesquisa web ao longo de **2024**, com 79.087 respondentes. Erro amostral de ±0,5 p.p. (95%). Ponderação pela Current Population Survey.
- **O 31% reaparece em 2026, sempre nos EUA:**
  - [*Employee Engagement Strategies for 2026*](https://www.gallup.com/file/workplace/704108/Employee%20Engagement%20Strategies%20for%202026.pdf) (PDF de maio/2026, p. 2), no contexto do engajamento nos EUA: "Among the 12 items that collectively measure employee engagement, Gallup found in February 2026 that: [...] Fewer than one in three employees (31%) strongly agree that someone at work encourages their development."
  - [Gallup 712895](https://www.gallup.com/workplace/712895/leaders-improve-employee-engagement-company-culture.aspx) (21/09/2026): "According to May 2026 Gallup research on U.S. employee engagement trends", 31% "strongly agree they have someone at work who encourages their development".
- O item é o nº 6 do Q12 ("Someone Encourages My Development", [Gallup 237047](https://www.gallup.com/workplace/237047/item-someone-encourages-development.aspx)).
- **O que entra:** o dado é de **funcionários dos EUA**, e o texto não diz o país. O leitor da Syntaxis lê o número ao lado de uma pesquisa brasileira (Sólides).
- **O que fica para o autor:** existem dois pares, e não dá para misturar os dois.
  - Par da página linkada: 31% contra 36% em janeiro de 2020. A página não diz população nem data da medida.
  - Par com metodologia: 30% em 2024 contra 36% em março de 2020, nos EUA.
  - O 31% mais recente (fevereiro e maio de 2026, EUA) não vem com a comparação de 2020 nessas duas fontes.

**10. Ângulo que falta: o platô do próprio coordenador.** `contexto para o autor`

- A revisão de Yang et al. aponta um moderador: o efeito do platô pesa mais em quem quer ser promovido. "the extent to which individuals care about being promoted" (resumo). No texto, o coordenador da situação 2 também está em platô. Busquei no manuscrito da revisão termos como "subordinate" e "leader" e não achei discussão do efeito do platô do chefe sobre o desenvolvimento dos liderados. Esse elo só aparece em Ishaq et al., por outro caminho (a ameaça à posição).

---

## "Ação e realismo"

Não há afirmação de pesquisa a conferir. Dois achados de Yang et al. conversam com as perguntas do autoexame.

**11. Proatividade e enfrentamento.** `contexto para o autor`

- Antecedente: "proactivity and additional responsibilities given by the organisation are negatively related to career plateau" (resumo). A relação é correlacional.
- Enfrentamento: Rotondo e Perrewé (2000), citados na revisão (p. 20), mostram que pessoas em platô hierárquico com estratégias adaptativas ("taking other assignments") tinham "higher satisfaction, commitment, and performance" do que as que usavam estratégias desadaptativas ("blaming the organisation for the lack of promotions, withdrawing from the job").

---

## "Como construir o seu PDI em 5 passos"

### Passo 2 (SMART e "faça o seu melhor")

**12. Doran (1981): as cinco letras do original.** `contexto para o autor` (veredito: confere)

- Fac-símile das p. 35-36 de *Management Review*, novembro de 1981, seção "AMA Forum" (cópia de curso da Temple University preservada no Internet Archive). As cinco letras, verbatim (no original, um travessão separa cada palavra da definição; aqui troquei por dois-pontos):
  - "Specific: target a specific area for improvement."
  - "Measurable: quantify or at least suggest an indicator of progress."
  - "**Assignable: specify who will do it.**"
  - "Realistic: state what results can realistically be achieved, given available resources."
  - "Time-related: specify when the result(s) can be achieved."
- A tradução do texto ("quem vai fazer") bate com o original.
- Nuance: o sentido de "atingível" não estava ausente no original. Ele estava no **R** (*Realistic*). O *Achievable* das versões posteriores ocupou o lugar do A e deixou o R redundante. Swann et al. (item 15) apontam essa redundância.
- O próprio Doran: "the suggested acronym doesn't mean that every objective written will have all five criteria" e "Notice that these criteria don't say that all objectives must be quantified on all levels of management."

**13. Locke e Latham (2002).** `contexto para o autor` (veredito: confere)

- *American Psychologist*, 57(9), 705-717, p. 706: "We found that specific, difficult goals consistently led to higher performance than urging people to do their best. The effect sizes in meta-analyses ranged from .42 to .80 (Locke & Latham, 1990). In short, when people are asked to do their best, they do not do so."
- Outra cópia da internet traz ".52 to .82" num trecho vizinho. Esse trecho compara metas difíceis com metas fáceis, não com "faça o seu melhor" (p. 705-706). Não confundir os dois intervalos.

**14. Contraponto ao passo 2: tarefa nova e complexa pede meta de aprendizagem.** `contexto para o autor`

- Na mesma fonte, p. 708-709: em tarefa complexa, o efeito da meta cai ("d of .48 for the most complex tasks versus .67 for the least complex"). Em Kanfer e Ackerman (1989), numa simulação de controle de tráfego aéreo, "having a performance-outcome goal actually interfered with acquiring the knowledge necessary to perform the task. People performed better when they were asked to do their best." A correção veio com outro tipo de meta: "when a specific difficult **learning goal** rather than a performance goal was set [...] high goals led to significantly higher performance on a complex task than did the general goal of urging people do their best" (Winters e Latham, 1996). Metas intermediárias (*proximal goals*) também ajudaram em tarefa nova (Latham e Seijts, 1999).
- Por que importa aqui: o exemplo do passo 2 é uma meta de resultado ("reduzindo o tempo de execução") sobre uma habilidade que a pessoa ainda vai aprender (Python). A literatura citada pelo próprio texto separa os dois casos.

**15. Contrapontos ao SMART e às metas em geral.** `contexto para o autor`

- **Pietsch et al. (2024)**, *Educational Psychology* 44(9-10), 946-962. Autores: Pietsch, Riddell, Semmler, Ntoumanis, Gucciardi (Adelaide, Curtin, Southern Denmark). Experimento pré-registrado com N = 247 (idade média de 30,4 anos) e o *Alternate Uses Task* como medida de criatividade. Desenho 3 × 2 (SMART, "faça o seu melhor" e meta aberta; pré e pós). Resumo: "There were no meaningful differences in creative performance for SMART, DYB, and open goals". O achado confere. Recorte: uma tarefa curta de laboratório, criativa, sem prazo longo. Não é plano de carreira.
- **Swann et al. (2023)**, *Health Psychology Review* 17(2), 211-226, online em 31/01/2022, DOI [10.1080/17437199.2021.2023608](https://doi.org/10.1080/17437199.2021.2023608). Revisão narrativa sobre atividade física. Resumo: o SMART "is not based on scientific theory; is not consistent with empirical evidence; does not consider what type of goal is set; [...] has redundancy in its criteria; is not being used as originally intended". O texto do autor já toca no "originally intended" com a curiosidade de Doran.
- **Ordóñez, Schweitzer, Galinsky, Bazerman (2009)**, "Goals Gone Wild", *Academy of Management Perspectives* 23(1), 6-16, DOI [10.5465/amp.2009.37007999](https://doi.org/10.5465/amp.2009.37007999). Efeitos colaterais de metas: "a narrow focus that neglects nongoal areas, distorted risk preferences, a rise in unethical behavior, inhibited learning, corrosion of organizational culture, and reduced intrinsic motivation". É ensaio crítico, não metanálise.

### Passo 3 (o mapa)

**16. Doran sobre objetivo e plano de ação.** `contexto para o autor`

- Na mesma página do SMART: "It is the combination of the objective and its action plan that is really important." E, em destaque na p. 35: "The establishment of objectives and the development of their respective action plans are the most critical steps in a company's management process."

### Passo 4 (verificação e feedback)

**17. Mento, Steel, Karren (1987).** `contexto para o autor` (veredito: confere com ressalva)

- *Organizational Behavior and Human Decision Processes*, 39(1), 52-83. Cópia integral no Zenodo.
- O resumo confirma "support for the efficacy of combining specific hard goals with feedback versus specific hard goals without feedback".
- **A base é pequena.** A metanálise complementar usou **três estudos** com comparação dentro do mesmo estudo (Becker, 1978; Bandura e Cervone, 1983; Strang, Lawrence e Fowler, 1978), N = 170, d = 0,873 (p. 73). Na discussão, os autores traduzem isso em "a 17.46% increase in productivity" (p. 76).
- Na análise de moderadores da metanálise principal, o próprio artigo diz: "preliminary evidence was lacking for the identification of feedback as a moderator variable" (p. 72).
- Locke e Latham (2002, p. 708) afirmam o mesmo ("the combination of goals plus feedback is more effective than goals alone"), com quatro estudos, três deles iguais aos de Mento.

**18. Contraponto: Epton et al. não acharam o efeito do feedback.** `contexto para o autor`

- Na metanálise de Epton, Currie e Armitage (2017), "Studies that paired feedback and goal setting [...] were not effective compared to the control conditions (k = 25, N = 1071, d = .01, CI = -.27 to .29)". Na conclusão: "there was no evidence to support the hypotheses that that task complexity, feedback and commitment boost the effects of goal setting". Os autores ressalvam: "the sample size was moderate so strong conclusions cannot be drawn".
- Recorte: são ensaios de mudança de comportamento (saúde, esporte, tarefas cognitivas), não metas de carreira.

### Passo 5 (levar ao líder)

**19. Epton, Currie, Armitage (2017).** `contexto para o autor` (veredito: confere com ressalva)

- *Journal of Consulting and Clinical Psychology*, 85(12), 1182-1198. Li o manuscrito aceito no repositório da Universidade de Stirling. Base: 141 artigos, 384 tamanhos de efeito, N = 16.523, só ensaios randomizados. Efeito médio do estabelecimento de metas: d = 0,34.
- **O achado é esse mesmo.** Resumo: "goal setting was particularly effective if the goal was: (a) difficult, (b) set publicly, and (c) was a group goal".
- **Em qual comparação:** é uma análise de moderadores (meta-regressão entre estudos), não um teste direto de meta pública contra meta privada dentro do mesmo estudo. A variável "privacidade" tinha três níveis: privada, conhecida só por quem aplicava a intervenção, e pública. Resultado: "set publicly (β = .41, p < .001, k = 255 of which k = 58 were public)". "Goal is set privately" teve β = −,18, e "set privately but intervention deliverer knows" teve β = −,14, nenhum dos dois significativo (tabela de moderadores).
- **Recorte:** mostrar o plano a uma pessoa (o líder) fica entre "conhecida por um" e "pública". O estudo não isola esse caso. Domínios: saúde, esporte, tarefas cognitivas e produção. O ambiente de trabalho foi moderador positivo (β = ,44, com 30 efeitos).

**20. Dois apoios ao passo 5 que já estão nas fontes do texto.** `contexto para o autor`

- Locke e Latham (2002, p. 707) dão o mecanismo: "Making a public commitment to the goal enhances commitment, presumably because it makes one's actions a matter of integrity in one's own eyes and in those of others (Hollenbeck, Williams, & Klein, 1989)."
- Epton et al. sobre quem define a meta: "there are no differences dependent upon if the goals were set by someone else, self set or participatively set goals". Uma meta escrita pela própria pessoa não funcionou pior do que a atribuída. Isso conversa com "nada impede que você escreva a sua parte do contrato". Mento et al. (p. 73-74) acharam vantagem pequena para metas participativas (d = 0,20, sete estudos) e chamaram o resultado de "inconclusive".

---

## "Explícito é melhor que implícito"

Não há afirmação nova. O *Zen of Python* já foi conferido no item 1.

---

## Para as etapas 5a e 7

- **5a (`revisor-quant`):** item 8. O 27 é piso. O intervalo possível vai de 27 a 56 em 100. A fonte não publica o cruzamento.
- **7 (`verificador-tecnico`):**
  - Yang et al. é 2019, v. 110 (não 2018).
  - Ishaq et al. ainda não tem volume (online em 19/05/2026), e o título tem subtítulo.
  - O Gallup tem duas versões do par: 31% contra janeiro de 2020 (página sem metodologia) e 30% contra março de 2020 (EUA, 2024, n = 79.087).
  - Maner e Mead são cinco experimentos.

## O que não consegui verificar

- **Maner e Mead (2010):** o texto completo está fechado. Vi só o resumo. Não sei quem eram os participantes, como a instabilidade foi manipulada nem qual conduta saiu de qual experimento.
- **Ishaq et al. (2026):** o texto completo está fechado. País da amostra, setor e medidas não verificados. Vi o resumo (Crossref) e as afiliações.
- **Sólides:** o relatório completo fica atrás de formulário. Não vi o enunciado das perguntas, a edição de 2025 nem a distribuição da amostra.
- **Gallup, página de 12/11/2024:** não declara população nem data de campo do 31%.

---

## Fontes (acesso em 2026-12-02)

- Sólides. "Exclusivo: 71% das empresas possuem PDI, mas prática de feedback cai para 44% em 2026". Aluysio Ferreira, 03/11/2026. https://solides.com.br/blog/pdi-e-feedback-mapa-rh-dp-2026/
- Sólides. Mapa RH & DP 2026 (página da pesquisa). https://solides.com.br/blog/mapa-gestao-pessoas-brasil-2026/
- Gallup. "Enabling Professional Growth & Development", 12/11/2024. https://www.gallup.com/workplace/656192/enabling-professional-growth-development.aspx
- Harter, J. "U.S. Employee Engagement Sinks to 10-Year Low". Gallup, 13/01/2025. https://www.gallup.com/workplace/654911/employee-engagement-sinks-year-low.aspx
- Gallup. *Employee Engagement Strategies for 2026* (PDF, maio/2026), p. 2. https://www.gallup.com/file/workplace/704108/Employee%20Engagement%20Strategies%20for%202026.pdf
- Gallup. Artigo de 21/09/2026 sobre cultura e engajamento (dado de maio/2026). https://www.gallup.com/workplace/712895/leaders-improve-employee-engagement-company-culture.aspx
- Gallup. "Item 6: Someone Encourages My Development", 26/04/1999. https://www.gallup.com/workplace/237047/item-someone-encourages-development.aspx
- Maner, J. K.; Mead, N. L. (2010). *Journal of Personality and Social Psychology*, 99(3), 482-497. https://doi.org/10.1037/a0018559. Resumo: https://pure.eur.nl/en/publications/the-essential-tension-between-leadership-and-power-when-leaders-s/
- Ishaq, E.; Zakariya, R.; Bouckenooghe, D. (2026). "Hierarchy-Threatened Supervisors and Knowledge Hiding: Implications for Subordinates' Career Self-Management". *Human Resource Development Quarterly*, online em 19/05/2026. https://doi.org/10.1002/hrdq.70022. Resumo via Crossref: https://api.crossref.org/works/10.1002/hrdq.70022
- Yang, W.-N.; Niven, K.; Johnson, S. (2019). "Career plateau: A review of 40 years of research". *Journal of Vocational Behavior*, 110(B), 286-302. https://doi.org/10.1016/j.jvb.2018.11.005. Manuscrito aceito: https://kclpure.kcl.ac.uk/ws/files/138797749/Career_plateau_A_review_YANG_Accepted15Nov2018_Firstonline19Nov2018_GREEN_AAM_CC_BY_NC_ND_.pdf
- Doran, G. T. (1981). "There's a S.M.A.R.T. way to write management's goals and objectives". *Management Review*, 70(11), 35-36. Fac-símile: https://web.archive.org/web/20250908010801/https://community.mis.temple.edu/mis0855002fall2015/files/2015/10/S.M.A.R.T-Way-Management-Review.pdf
- Locke, E. A.; Latham, G. P. (2002). *American Psychologist*, 57(9), 705-717. https://doi.org/10.1037/0003-066X.57.9.705. Cópia: https://web.archive.org/web/20251114052604/http://home.ubalt.edu/tmitch/642/articles%20syllabus/locke%20pract%20goal%20setting%202002%20am%20psy.pdf
- Mento, A. J.; Steel, R. P.; Karren, R. J. (1987). *Organizational Behavior and Human Decision Processes*, 39(1), 52-83. https://doi.org/10.1016/0749-5978(87)90045-8. Cópia: https://zenodo.org/records/1258559
- Epton, T.; Currie, S.; Armitage, C. J. (2017). *Journal of Consulting and Clinical Psychology*, 85(12), 1182-1198. https://doi.org/10.1037/ccp0000260. Manuscrito aceito: https://dspace.stir.ac.uk/bitstream/1893/25978/1/goal%20meta%20%282017.09.25%29.pdf
- Pietsch, S.; Riddell, H.; Semmler, C.; Ntoumanis, N.; Gucciardi, D. F. (2024). *Educational Psychology*, 44(9-10), 946-962. https://doi.org/10.1080/01443410.2024.2420818. Resumo via OpenAlex: https://api.openalex.org/works/doi:10.1080/01443410.2024.2420818
- Swann, C. et al. (2023). "The (over)use of SMART goals for physical activity promotion: A narrative review and critique". *Health Psychology Review*, 17(2), 211-226. https://doi.org/10.1080/17437199.2021.2023608
- Ordóñez, L. D.; Schweitzer, M. E.; Galinsky, A. D.; Bazerman, M. H. (2009). "Goals Gone Wild". *Academy of Management Perspectives*, 23(1), 6-16. https://doi.org/10.5465/amp.2009.37007999
- Peters, T. PEP 20, "The Zen of Python". https://peps.python.org/pep-0020/
