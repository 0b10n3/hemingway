# Etapa 3: Pesquisa

Subagente `pesquisador-editorial`, 2026-12-08. Todos os links foram acessados em 2026-12-08. Este
laudo é material de pesquisa e não traz prosa de post. Cada item leva uma etiqueta: `entra no texto`
ou `contexto para o autor`. Seguindo a instrução do pipeline, nenhuma fonte nova vai para o texto,
a não ser que troque uma fonte secundária por uma primária ou sustente algo que hoje está sem fonte.

## Resumo para o pipeline (o que não bate)

| # | Frase do rascunho | O que a fonte diz | Gravidade |
|---|---|---|---|
| D1 | Karpathy "resumiu isso numa frase": "you can outsource your thinking, but you can't outsource your understanding" | A frase **não é de Karpathy**. Na palestra ele diz que é de "um tweet que me impressionou", e no X ele cita o post original de **kache (@yacineMTB)**: "you can outsource your thinking / but you cannot outsource your understanding" (30/04/2026: "This is the the quote I've been citing a lot recently.") | Alta (atribuição) |
| D2 | "A PwC calculou que, em 2025, vagas que pediam skills de IA…" | O relatório é de jun. 2025, mas o prêmio de 56% é calculado sobre **dados de 2024** ("Wage Premium 2024"). A comparação é entre trabalhadores/anúncios da **mesma ocupação** que diferem só por terem skill de IA. | Média (data) |
| D3 | "skills pedidas em vagas mais expostas à IA mudam 66% mais rápido **que nas demais**" | A PwC compara as ocupações **mais** expostas com as **menos** expostas ("most vs least exposed"), não com "as demais". | Média (recorte) |
| D4 | CFA "Mind the Skills Gap": "67%… para a empregabilidade **de quem está começando**" | O comunicado diz que soft skills são "the skill that makes professionals most employable" (67%). A pergunta **não se limita a quem está começando**. O tema "new career professionals" é o da pergunta sobre lacuna (gap), não o da empregabilidade. Amostra: 500 profissionais de finanças em cargo de gestão. | Média (recorte) |
| D5 | CFA/Preece: "IA generativa… na preparação de relatórios (27% dos profissionais) × análise de fundo (16%)"; "Diagramar é justamente o tipo de tarefa que ela faz bem" | 27% é "for analytical roles… preparation of research reports" e 16% é "industry and company analysis", ambos de **pesquisa feita em 2024**. A fonte fala de relatório de pesquisa, **não de slide nem de diagramação**: a ponte para PowerPoint é inferência do autor. | Baixa a média |
| D6 | GPTW 2026: resolução de problemas complexos em 1º "**à frente do conhecimento técnico puro**" | Fonte primária **não encontrada** (ver §3.2). A própria lista do GREED.md põe "Conhecimento do negócio" em 2º, e "soft skills > domínio técnico puro" ali é dado da **Deloitte**, não do GPTW. | Alta (sem fonte) |
| D7 | McKinsey: julgamento é "saber quando confiar… questionar e quando **ignorar**"; o trabalho do júnior "é o que a IA está absorvendo **primeiro**" | O original diz "trust, question, or **override**" (sobrepor ou contrariar, não ignorar). Sobre o júnior, o texto diz que essas tarefas estão "being streamlined or absorbed into AI systems", sem a palavra "primeiro". | Baixa |
| D8 | WEF: "pela primeira vez na série histórica… saldo negativo de demanda" | Correto quanto a ser a 1ª vez **nas edições do Future of Jobs Report**. Mas é **expectativa dos empregadores para 2025–2030**, não demanda observada. | Baixa |
| D9 | Lista de programação "ler código, Git, teste e saber como um projeto bem desenhado se organiza" (base: Copes) | Copes cobre ler código (nº 9), Git (nº 2) e testes (nº 10). **Não tem** "como um projeto se organiza". | Baixa (registro) |

Fontes não verificadas: **GPTW 2026** (primária não encontrada); **preço da linha no mercado paralelo
em dólares** (não há primária, ver §1.3).

---

## 1. Abertura (orelhão, a linha como "investimento", privatização)

### 1.1 Série para o `graf-01`: linhas fixas e acessos móveis no Brasil, 1990–2020 (`entra no texto`, via gráfico)

**Fonte principal (uma só para as duas séries):** ITU, *World Telecommunication/ICT Indicators
Database*, distribuída pelo Banco Mundial (World Development Indicators), com última atualização em
11/11/2026.
- Fixas: indicador `IT.MLT.MAIN`, "Fixed telephone subscriptions". API:
  <https://api.worldbank.org/v2/country/BRA/indicator/IT.MLT.MAIN?format=json&date=1985:2022&per_page=100>.
  Página: <https://data.worldbank.org/indicator/IT.MLT.MAIN?locations=BR>.
  Definição: soma de linhas fixas analógicas ativas, VoIP, WLL, ISDN e **telefones públicos fixos
  (orelhões entram na série)**.
- Móveis: indicador `IT.CEL.SETS`, "Mobile cellular subscriptions". API:
  <https://api.worldbank.org/v2/country/BRA/indicator/IT.CEL.SETS?format=json&date=1985:2022&per_page=100>.
  Página: <https://data.worldbank.org/indicator/IT.CEL.SETS?locations=BR>.

Valores de fim de ano, em número de linhas ou acessos. A coluna "Teleco/Anatel" serve de conferência
das fixas, de <https://www.teleco.com.br/ntfix.asp> ("acessos fixos em serviço", fonte Anatel, em
milhões, só de 1994 em diante).

| Ano | Fixas (ITU) | Móveis (ITU) | Total (soma) | Fixas Teleco/Anatel (mi) |
|---|---|---|---|---|
| 1990 | 9.409.000 | 667 | 9.409.667 | n/d |
| 1991 | 10.075.924 | 6.700 | 10.082.624 | n/d |
| 1992 | 10.841.000 | 32.000 | 10.873.000 | n/d |
| 1993 | 11.303.000 | 182.000 | 11.485.000 | n/d |
| 1994 | 12.269.000 | 574.009 | 12.843.009 | 12,3 |
| 1995 | 13.263.000 | 1.285.533 | 14.548.533 | 13,3 |
| 1996 | 15.105.886 | 2.498.154 | 17.604.040 | 14,8 |
| 1997 | 17.038.823 | 4.550.000 | 21.588.823 | 17,0 |
| 1998 | 19.986.556 | 7.368.218 | 27.354.774 | 20,0 |
| 1999 | 24.985.000 | 15.032.698 | 40.017.698 | 25,0 |
| 2000 | 30.926.272 | 23.188.171 | 54.114.443 | 30,9 |
| 2001 | 37.430.779 | 28.745.769 | 66.176.548 | 37,4 |
| 2002 | 38.810.685 | 34.880.964 | 73.691.649 | 38,8 |
| **2003** | 39.205.000 | **46.373.266** | 85.578.266 | 39,2 |
| 2004 | 39.578.903 | 65.605.000 | 105.183.903 | 39,6 |
| 2005 | 39.852.600 | 86.210.336 | 126.062.936 | 39,8 |
| 2006 | 38.800.200 | 99.918.621 | 138.718.821 | 38,8 |
| 2007 | 39.399.622 | 120.980.103 | 160.379.725 | 39,4 |
| 2008 | 41.235.247 | 150.641.403 | 191.876.650 | 41,2 |
| 2009 | 41.496.998 | 169.385.584 | 210.882.582 | 41,5 |
| 2010 | 42.141.418 | 196.929.978 | 239.071.396 | 42,0 |
| 2011 | 43.025.835 | 234.357.507 | 277.383.342 | 43,0 |
| 2012 | 44.305.294 | 248.323.703 | 292.628.997 | 44,3 |
| 2013 | 45.038.117 | 271.099.799 | 316.137.916 | 44,9 |
| 2014 | 44.128.188 | 280.728.796 | 324.856.984 | 45,0 |
| 2015 | 43.677.141 | 257.814.274 | 301.491.415 | 43,7 |
| 2016 | 42.003.948 | 244.067.356 | 286.071.304 | 41,8 |
| 2017 | 40.375.700 | 221.269.215 | 261.644.915 | 40,8 |
| 2018 | 38.311.924 | 209.410.048 | 247.721.972 | 37,5 |
| 2019 | 33.712.877 | 202.009.209 | 235.722.086 | 33,5 |
| 2020 | 30.653.813 | 205.834.781 | 236.488.594 | 31,1 |

- **Cruzamento:** em dezembro de 2002 ainda havia mais fixas (38,8 mi) que móveis (34,9 mi). Em
  dezembro de 2003 as móveis já passavam (46,4 × 39,2 mi), então **na série anual o cruzamento é
  em 2003**. Pelo relatório mensal da Anatel, a virada foi em meados de 2003: Teletime,
  ["Brasil já tem mais telefones móveis do que fixos"](https://teletime.com.br/12/09/2003/brasil-ja-tem-mais-telefones-moveis-do-que-fixos/),
  12/09/2003, com 40,093 milhões de acessos móveis em agosto de 2003.
- **Privatização:** leilão do Sistema Telebras em **29/07/1998**, na Bolsa de Valores do Rio de
  Janeiro, em 12 leilões (3 holdings de fixa, 1 de longa distância e 8 de celular), coordenado pelo
  BNDES:
  [BNDES, Privatização: Federais, Telecomunicações](https://www.bndes.gov.br/wps/portal/site/home/transparencia/desestatizacao/processos-encerrados/Privatizacao-Federais-Telecomunicacoes).
  Data confirmada também pela Teletime,
  ["Telebrás vai a leilão em 29 de julho"](https://teletime.com.br/28/05/1998/telebras-vai-a-leilao-em-29-de-julho/),
  28/05/1998. Base legal: Lei Geral de Telecomunicações (Lei 9.472, de 16/07/1997).
- **Conferências pontuais das móveis com Anatel/imprensa:** dez/2003, 46,3 mi (Anatel via *Estado de
  S. Paulo*, citado na busca), contra 46,37 mi na ITU; 2004, 65,6 mi
  ([Senado, clipping "Celulares chegam a 65,6 milhões"](https://www2.senado.leg.br/jspui/bitstream/id/314640/1/noticia.htm)),
  contra 65,61 mi; 2005, 86,2 mi
  ([Tribuna do Norte, "País tem 86,2 milhões de celulares"](https://tribunadonorte.com.br/economia/pais-tem-862-milhoes-de-celulares/)),
  contra 86,21 mi. Na privatização (jul/1998), cerca de 20,2 mi de fixos e 5,6 mi de celulares,
  segundo a Teletime (citado na busca), coerente com os dados de fim de ano.

**Ressalvas para a etapa 8:**
1. **As móveis da ITU divergem da Anatel a partir de ~2017.** A Anatel registrou 226,7 mi em
   dez/2019 ([Teletime, 03/02/2020](https://teletime.com.br/03/02/2020/base-movel-encerra-2019-com-avanco-do-pos-pago/))
   e 234,1 mi em dez/2020
   ([InfoMoney](https://www.infomoney.com.br/economia/numero-de-acessos-moveis-no-brasil-cresce-e-fecha-2020-com-234-milhoes/)),
   contra 202,0 e 205,8 mi na ITU. Até 2016 os números coincidem. Provável diferença de método
   (definição da ITU de assinatura ativa e tratamento de M2M), **não confirmada**. Recomendo usar
   **uma só fonte (ITU) nas duas séries** e dizer isso na legenda. Nada muda nas duas anotações
   pedidas (1998 e o cruzamento em 2003).
2. A série móvel começa em 1990 com 667 assinantes, praticamente zero na escala. Se o eixo Y estiver
   em milhões, os anos 1990–1993 aparecem como zero.
3. Fixas: ITU e Teleco/Anatel diferem em até ~0,9 mi em alguns anos (1996, 2014, 2018), dentro do
   esperado para "em serviço" × "assinaturas". Não muda a leitura.
4. O total quase coincide com as móveis depois de 2004, como a etapa 2 já previa.
5. Período: há dado confiável para **1990–2020 inteiro** nas duas séries. Não há lacuna.

### 1.2 Linha declarada no IR como bem: fonte primária encontrada (`entra no texto`, troca a secundária)

Receita Federal, *Instruções para preenchimento da Declaração de Ajuste Anual, modelo completo*,
exercício 2005, ano-calendário 2004:
<https://servicos.receita.fazenda.gov.br/publico/programas/irpf/2005/InstrucoesModeloCompleto.pdf>.
A "Tabela de códigos da declaração de bens e direitos" traz, no grupo **BENS MÓVEIS**, o código
**26: "Linha telefônica"**, junto do código 21 ("Veículo automotor terrestre: caminhão, automóvel,
moto etc."). Os imóveis (casa, apartamento) usam os códigos 01–19. Em PARTICIPAÇÕES SOCIETÁRIAS, o
código **31 é "Ações (inclusive as provenientes de linha telefônica)"**.
- Sustenta "a linha entrava na declaração do Imposto de Renda, junto com o carro e a casa".
- Limite: o documento é de 2005. Não verifiquei instruções dos anos 80 e 90. O código ainda existir em
  2005 é forte indício de prática anterior, mas a frase do rascunho fala dos anos 80 e 90.

### 1.3 Fila de anos e mercado paralelo

**Fila e mercado paralelo, fonte institucional (`entra no texto`, troca a secundária):** Mauricio dos
Santos Neves, "O setor de telecomunicações", em *BNDES 50 anos: histórias setoriais* (org. E. M. de
São Paulo e J. Kalache Filho), Rio de Janeiro: DBA/BNDES, 2002, p. 297–318.
PDF: <https://web.bndes.gov.br/bib/jspui/bitstream/1408/18862/1/PRCapLiv146188_O%20setor%20de%20telecomunica%c3%a7%c3%b5es_compl_P_BD.pdf>.
Ficha: <https://web.bndes.gov.br/bib/jspui/handle/1408/18862>. O texto diz o seguinte:
- os novos assinantes "eram compelidos a comprar ações da Telebrás ou de suas subsidiárias, sendo o
  serviço, em geral, disponibilizado em **um ou dois anos após a inscrição**";
- "configurou-se um **mercado paralelo** para os assinantes que não podiam dispor de tanto tempo até
  o recebimento de uma nova linha, como era o caso das empresas e dos profissionais liberais";
- a "vultosa demanda reprimida" aparece nos anos 80.

Sustenta "a espera… podia levar anos" (1 a 2 anos "em geral") e a existência do mercado paralelo.
**Não dá preço.**

**Preço no mercado paralelo ("alguns milhares de dólares"): sem fonte primária.** O que achei:
- Antonio Graça, ["Oferta de ligações telefônicas explode, mas reclamações persistem"](https://portal.sescsp.org.br/online/artigo/compartilhar/1092_LINHAS+ABERTAS),
  portal do Sesc SP (a página não informa revista nem edição), 01/01/2002. É jornalismo da época,
  portanto secundário. O texto diz: "Antes, para ter uma linha era preciso pagar R$ 1,2 mil e
  aguardar dois anos. Ou então comprar no mercado paralelo por valores que chegavam a R$ 7 mil." E
  também: "o assinante era proprietário da linha e recebia ações da operadora". O valor está em
  reais e sem data exata. Converter para dólar seria aproximação minha: não converti.
- Senador Odacir Soares, discurso no Senado em 09/05/1994 (DCN2, 10/05/1994, p. 2123),
  [texto](https://www25.senado.leg.br/web/atividade/pronunciamentos/-/p/texto/148776): custo de
  instalação **oficial** de um telefone "em torno de U$ 1.232". Isso é o preço do plano de expansão,
  não o do mercado paralelo.
- Minha Operadora (já citada pelo autor) fala em US$ 5 mil e 2 a 5 anos, sem fonte primária. O
  E-Investidor (Estadão) chega a "US$ 5.000", segundo reportagem que o cita, também sem primária.
- **Decisão para o pipeline:** "no mercado paralelo o preço podia chegar a alguns milhares de
  dólares" não tem primária. Há três saídas: `[VERIFICAR]`; manter com a fonte de época (Sesc 2002,
  em reais); ou o autor reformular. Não aproximei.

**"Havia quem comprasse o direito a linhas para revendê-lo… com lucro"** (`contexto para o autor`):
o BNDES (Neves, 2002) confirma o mercado paralelo, e o Sesc 2002 confirma a propriedade da linha com
ações. Nenhuma fonte primária fala de especulação com revenda. A frase fica sustentada no nível "havia
mercado de revenda".

### 1.4 Ângulo que ninguém está dizendo (`contexto para o autor`)

Quem guardava a linha como investimento perdeu: com a oferta explodindo depois de 1998, "o telefone
deixou de ser um ativo para se tornar uma prestação de serviço" (Sesc, 2002). Na analogia, o valor
não foi só para o usuário novo. Quem segurava o ativo escasso viu o preço dele cair. A ITU registra o
choque de oferta: as fixas passam de 20,0 mi (1998) para 37,4 mi (2001) em três anos.

---

## 2. Técnico vs. Comportamental

Seção conceitual: o rascunho não cita fonte e a estrutura não pede dado.

- `contexto para o autor`: Preece (CFA, 05/01/2026) escreve que "Professionals will also need soft
  skills that cannot be outsourced to machines", com exemplos como construir relacionamento e os
  deveres de lealdade, prudência e cuidado. Confirma o fecho da seção, que se sustenta sem isso.
- `contexto para o autor`: o texto da McKinsey (Hancock e Seiler) cita Mäkelä e Stephany (arXiv,
  revisado em 08/06/2026): vagas que pedem skill de IA têm quase o dobro de chance de pedir também
  pensamento analítico, resiliência ou agilidade. A demanda é complementar, não substitutiva.

---

## 3. 3 skills para investir em 2027

### Concessão: a IA já é o mínimo (PwC, 56%)

PwC, *The Fearless Future: 2025 Global AI Jobs Barometer*, publicado em 03/06/2025. Página:
<https://www.pwc.com/gx/en/issues/artificial-intelligence/ai-jobs-barometer.html> (o servidor recusa
acesso automatizado; conferi no PDF integral, espelhado pela PwC Turquia:
<https://www.pwc.com.tr/tr/Hizmetlerimiz/dijital-hizmetler/yayinlar/yapay-zekanin-is-alanlarina-etkisi-arastirmasi/ai-jobs-barometer-2025.pdf>).
- Texto exato: "We compared the wages of workers in a given occupation – logistics managers, for
  example – who differ only on whether they have AI skills. On average, the wages of workers with AI
  skills are 56% higher." O gráfico diz "Average wage premium for jobs listed with AI skills, 2024,
  by sector… Source: PwC analysis, Lightcast data". No resumo: "56% wage premium (up from 25% last
  year)". A base é "close to a billion job ads".
- **Ajuste (`entra no texto`, correção):** o dado é de **2024**, publicado em 2025. "Vagas
  equivalentes" bate com "mesma ocupação". Ver D2.
- Nota de rodapé da própria PwC (`contexto para o autor`): o prêmio "may reflect the scarcity of
  these people too". Isso conversa com a tese: escassez é exatamente o que some quando a skill vira
  comum.
- **Contraponto genuíno (`contexto para o autor`):** o prêmio **subiu** de 25% para 56% de um ano
  para o outro. O dado mais recente mostra a diferenciação por skill de IA aumentando, não caindo. O
  "virando o mínimo" do rascunho é aposta sobre o futuro, não tendência medida. Outros dados na mesma
  direção:
  - CFA "Mind the Skills Gap" (02/07/2026): skills de IA são "the most important emerging skill"
    para quem começa (47%) e o principal conjunto que os gestores estão desenvolvendo para o próximo
    passo da carreira (61%);
  - WEF Future of Jobs 2025: "AI and big data" é a skill de **maior crescimento líquido** esperado
    até 2030;
  - Robert Half, *Guia Salarial 2026* (setor financeiro, Brasil), via
    [InfoMoney, 07/01/2026](https://www.infomoney.com.br/carreira/mercado-financeiro-buscara-profissionais-com-conhecimentos-em-ia-e-compliance-em-2026/):
    "Aplicações de IA Generativa" aparece entre as "competências que garantem salários acima da
    média".

  Um crítico diria que a IA ainda diferencia, e hoje ele tem razão nos dados. A tese do autor se
  defende como antecipação, e a analogia da linha (escassez que acaba) é justamente esse argumento.

### 3.1 Base técnica sólida

**Karpathy, a frase** (`entra no texto`, correção de atribuição, D1):
- Vídeo: ["Andrej Karpathy: From Vibe Coding to Agentic Engineering w/ Stephanie Zhan"](https://www.youtube.com/watch?v=96jN2OCOfLs),
  canal Sequoia Capital. O evento foi o AI Ascent 2026 (IV), em São Francisco, em **20/04/2026**,
  segundo a [Sequoia](https://sequoiacap.com/article/ai-ascent-2026), que publicou o artigo em
  08/05/2026.
- Transcrição (secundária, [hoctroviet](https://hoctroviet.blogspot.com/2026/05/andrej-karpathy-from-vibe-coding-to.html)):
  "There was a tweet that blew my mind recently, and I keep thinking about it every other day…
  You can outsource your thinking, but you can't outsource your understanding."
- Post de Karpathy no X, 30/04/2026, 17:43 UTC
  (<https://x.com/karpathy/status/2049907410303865030>, lido via api.fxtwitter.com): "This is the
  the quote I've been citing a lot recently.", citando **kache (@yacineMTB)**: "you can outsource
  your thinking / but you cannot outsource your understanding".
- Conclusão: Karpathy cita e endossa a frase, mas **não é o autor dela**. "Resumiu isso numa
  frase" atribui a autoria a ele. A grafia "can't" bate com a fala de Karpathy. O original de kache
  diz "cannot".

**CFA/Preece: o analista avalia o resultado** (`entra no texto`, confere):
Rhodri Preece, CFA, ["AI in Finance: Changing Workflows, Growing Demand for Human Judgment"](https://rpc.cfainstitute.org/blogs/enterprising-investor/2026/ai-in-finance-changing-workflows-growing-demand-for-human-judgment),
Enterprising Investor, 05/01/2026. O link do rascunho (blogs.cfainstitute.org) redireciona para este.
- Texto exato: "Instead of crunching the numbers, the analyst focuses on evaluating the output by
  interrogating the model, checking data validity, understanding the limitations of the analysis,
  correcting errors…". O contexto é um estudo de caso de RAG para riscos de governança. "Premissas"
  aparece em outro parágrafo: o julgamento profissional é "essential to test assumptions and validate
  data sources".
- A frase do rascunho ("examinando o modelo e as premissas por trás dele") bate em substância, juntando
  dois parágrafos.

**Copes: lista de programação** (D9): Flavio Copes,
["The 10 fundamentals still worth learning when AI writes the code"](https://flaviocopes.com/fundamentals-ai-era/),
26/09/2026. Os dez são HTTP; Git; SQL; terminal; HTML/CSS no navegador; JS assíncrono; segurança
básica; DNS e redes; "Reading code and debugging it"; "Testing: what a good test proves". Três dos
quatro itens do rascunho estão lá. "Como um projeto bem desenhado se organiza" é do autor.

### 3.2 Capacidade de decidir

**McKinsey** (`entra no texto`, confere com ajustes, D7): Bryan Hancock e Charlotte Seiler,
"Building expertise in the age of AI: Who trains the next generation?", *McKinsey Quarterly*,
**14/07/2026**. O link do rascunho
(<https://www.mckinsey.com/capabilities/people-and-organizational-performance/our-insights/building-expertise-in-the-age-of-ai-who-trains-the-next-generation>)
estava sem resposta no acesso. Li o espelho em
<https://karriere.mckinsey.de/capabilities/people-and-organizational-performance/our-insights/building-expertise-in-the-age-of-ai-who-trains-the-next-generation>.
Há tradução para o português no site da McKinsey ("Construindo expertise na era da IA: quem treinará
a próxima geração?"), que também não respondeu.
- Texto exato: "the goal is no longer just task proficiency, but judgment… knowing when to trust,
  question, or override machine-generated outputs."
- Sobre o júnior: "Tasks such as research, documentation, data cleanup, basic coding, and
  preliminary analysis" estão "being streamlined or absorbed into AI systems"; "These are precisely
  the activities through which young employees have traditionally built instincts". O incentivo que
  daí resulta, "hire seniors, automate juniors", "quietly dismantles the bottom of the talent
  pyramid".
- "Neste ano" vale para 2026. O post sai em 08/12/2026 e fala de 2027, então a data relativa
  funciona, mas fica no limite.

**Contrapontos dentro do próprio texto da McKinsey** (`contexto para o autor`):
- Bank of America mantém cerca de 4.000 estagiários e recém-formados em 2026, o mesmo que no ano
  anterior.
- Strada Education Foundation (19/05/2026): numa pesquisa de mar/2026 com cerca de 1.500 executivos,
  quem espera **mais** contratação de entrada por causa da IA supera quem espera menos por quase 3
  para 1. Por outro lado, um terço diz que a IA já reduziu as tarefas formadoras do júnior.
- Brynjolfsson, Chandar e Chen (Stanford, 13/11/2025): queda relativa de 16% no emprego de 22 a 25
  anos nas ocupações mais expostas. Isso **reforça** o alerta.

**GPTW 2026** (D6): **fonte primária não encontrada.**
- `../../strategy/GREED.md` §4 traz a lista (1. resolver problemas complexos; 2. conhecimento do
  negócio; 3. flexibilidade e resiliência; 4. liderar e influenciar; 5. pensamento crítico), e o item
  17 só diz "verificar link primário".
- Procurei no ranking GPTW Instituições Financeiras (a 7ª edição, de ago/2025, não traz lista de
  competências: [Times Brasil, 13/08/2025](https://timesbrasil.com.br/minhas-financas/sucesso/ranking-mostra-que-inovacao-e-presenca-feminina-crescem-nas-empresas-do-setor-financeiro/))
  e no *Relatório Tendências em Gestão de Pessoas 2026* do GPTW (1.577 respostas, nov–dez/2025;
  [Setcesp/Valor, 10/02/2026](https://setcesp.org.br/noticias/gptw-aponta-as-tendencias-em-gestao-de-pessoas-para-2026/)).
  Nenhum dos dois traz a lista nem o recorte do setor financeiro.
- Observação: os rótulos ("resolução de problemas complexos", "liderança e influência social",
  "resiliência, tolerância ao estresse e flexibilidade", "pensamento crítico") lembram a taxonomia do
  WEF Future of Jobs. A lista pode vir de um estudo que usa essa taxonomia. **Não confirmado.**
- "À frente do conhecimento técnico puro": não está na lista do GREED.md (o 2º é "conhecimento do
  negócio"). A comparação soft × técnico no GREED.md é da Deloitte.
- Para o pipeline: sem link primário, a frase vira `[VERIFICAR]` ou sai. Quem decide é a etapa
  principal ou o autor.

### 3.3 Capacidade de se comunicar

**CFA "Mind the Skills Gap"** (`entra no texto`, confere com ajuste de recorte, D4): CFA Institute,
comunicado ["Mind the skills gap: Soft skills the biggest skills gap amongst new career professionals –
ahead of even AI skills"](https://www.cfainstitute.org/about/press-room/2026/mind-skills-gap-soft-skills-biggest-skills-gap-amongst-new-career-professionals-ahead-even-ai-skills),
Londres, **02/07/2026**. Pesquisa com **500 profissionais de finanças em cargo de gestão**. O
comunicado não informa países nem datas de campo.
- Texto exato: "soft skills have also been identified as the skill that makes professionals most
  employable… (named by 67 percent of respondents). Meanwhile AI skills were called out by only half
  (49 percent) of respondents."
- O comunicado dá como exemplos de soft skills "communication, collaboration and teamwork". A
  comunicação está nomeada, o que sustenta bem a aposta 3.
- Como o recorte do título é "new career professionals", o rascunho escreveu "de quem está
  começando", mas a frase do 67% fala de "professionals" em geral.
- Divergência registrada: um resumo da Kaplan Schweser dá 44% para IA como lacuna. No comunicado,
  44% é o número de **lacuna** (gap) de IA e de criatividade, e 49% é o de **empregabilidade**. Não
  há conflito com o rascunho, que usa os 49% de empregabilidade.
- `contexto para o autor`: o CFA publicou em abr/2026 outra pesquisa, o *Finance Skills Pulse
  Survey* (1.350 profissionais;
  [PDF](https://www.cfainstitute.org/sites/default/files/docs/insights/professional-learning/cfa-institute-skills-pulse-survey-results_april-2026-final.pdf)),
  com números parecidos (68% soft skills × 52% IA para empregabilidade de quem entra, segundo a
  busca; não li o PDF). Não confundir as duas na verificação.

### 3.4 Bônus: criatividade

- `contexto para o autor`: no mesmo comunicado do CFA (02/07/2026), criatividade aparece como lacuna
  em quem começa, citada por 44% dos respondentes, empatada com IA e atrás só das soft skills. O
  argumento da seção se sustenta sem isso.

---

## 4. 3 skills para não investir em 2027

### 4.1 Ferramentas da moda (PwC, 66%)

`entra no texto`, confere com ajuste de recorte (D3). PwC 2025, mesmo PDF. Texto exato: "Skills
sought by employers are changing 66% faster in occupations most exposed to AI (like financial
analyst) versus least exposed (like physical therapist) – up from 25% last year."
- `contexto para o autor`: o exemplo da própria PwC de ocupação mais exposta é o **analista
  financeiro**, que é o leitor deste post. Está na mesma fonte, então não é fonte nova.

### 4.2 PowerPoint (CFA/Preece, 27% × 16%)

`entra no texto`, confere com ressalva (D5). Texto exato: "For analytical roles, GenAI was most used
to assist in the preparation of research reports, cited by 27% of respondents"; "conducting industry
and company analysis, where, at the time our survey was conducted in 2024, 16% of respondents
acknowledged using GenAI in this workflow." A pesquisa citada é Wilson, C-A (2025), *Creating Value
from Big Data in the Investment Management Process: A Workflow Analysis*. O post não informa
amostra.
- "27% dos profissionais": o recorte é "respondentes em funções analíticas", não profissionais em
  geral.
- A fonte não fala de slides. "Diagramar é o tipo de tarefa que ela faz bem" é leitura do autor.

**Contrapontos genuínos** (`contexto para o autor`):
- Preece, mesmo texto: "90% of respondents expressed using Excel for valuation tasks", e 20% usam
  Python. O Excel segue como ferramenta dominante do analista.
- CFA "Mind the Skills Gap" (02/07/2026): as skills técnicas mais importantes "no primeiro dia" são
  análise de demonstrações financeiras (61%), **proficiência em Excel (51%)**, interpretação de bases
  de dados financeiras (36%) e uso de plataformas de dados (35%). "AI for finance" fica em 30%.
  Habilidades quantitativas "such as data analysis and Excel" são lacuna para 40%.
- Um crítico diria que Excel e apresentação seguem sendo cobrados no primeiro dia. O rascunho já se
  protege com a ressalva ("Nenhuma dessas skills é… totalmente inútil") e mira em **automação** de
  Excel e diagramação, não no Excel em si. Não achei dado específico sobre PowerPoint em finanças.

### 4.3 Automação descartável (WEF; Karpathy, "eleva o piso")

**WEF** (`entra no texto`, confere com ressalva, D8): World Economic Forum, *The Future of Jobs Report
2025*, **07/01/2025**, com mais de 1.000 empregadores, 14 milhões de trabalhadores, 22 clusters
setoriais e 55 economias. Capítulo
[3. Skills outlook](https://www.weforum.org/publications/the-future-of-jobs-report-2025/in-full/3-skills-outlook/)
(o servidor recusa acesso automatizado; os trechos abaixo vêm de buscas que reproduzem o capítulo):
- "Manual dexterity, endurance, and precision stands out with a notable anticipated net decline, with
  24% of respondents foreseeing a decrease in its importance."
- "The declining relevance of physical abilities has been a trend in previous Future of Jobs Reports,
  but this is the first time it has seen a net negative decline."
- "As in the two previous editions of this report, analytical thinking remains the top core skill
  for employers, with seven out of 10 companies considering it as essential."
- Ajuste: "série histórica" quer dizer as edições do relatório (desde 2016), e o saldo é a
  **expectativa** dos empregadores para 2025–2030. O próprio autor já marca como leitura dele a
  ligação com planilha.
- `contexto para o autor`: o WEF também lista "reading, writing and mathematics" e "dependability and
  attention to detail" entre as skills com maior queda de demanda projetada, e "AI and big data"
  como a de maior crescimento (o contraponto da §3).

**Karpathy, "programar com IA eleva o piso"** (`entra no texto`, confere com nuance): mesma fala,
mesma transcrição secundária: "So I would say vibe coding is about raising the floor for everyone in
terms of what they can do in software", e "one is about raising the floor, and the other is about
extrapolating upward" (vibe coding × *agentic engineering*). Karpathy diz que o **vibe coding** eleva
o piso e separa isso da engenharia agêntica, que mantém a régua de qualidade profissional. "Programar
com IA" é uma paráfrase aceitável, mas mais larga. A distinção piso × teto reforça a tese da aposta 1.

---

## 5. Fontes (consolidado, com status)

| Fonte do rascunho | Link verificado | Status |
|---|---|---|
| PwC, 2025 Global AI Jobs Barometer, 03/06/2025 | <https://www.pwc.com/gx/en/issues/artificial-intelligence/ai-jobs-barometer.html> (PDF conferido via pwc.com.tr) | Confere, ajustar D2 e D3 |
| Karpathy e Zhan, Sequoia AI Ascent 2026 (20/04/2026) | <https://www.youtube.com/watch?v=96jN2OCOfLs>; <https://x.com/karpathy/status/2049907410303865030> | Frase não é dele (D1) |
| Preece, CFA Institute, 05/01/2026 | <https://rpc.cfainstitute.org/blogs/enterprising-investor/2026/ai-in-finance-changing-workflows-growing-demand-for-human-judgment> | Confere, ressalva D5 |
| Hancock e Seiler, McKinsey Quarterly, 14/07/2026 | link do rascunho (sem resposta em 08/12; conferido no espelho karriere.mckinsey.de) | Confere, ajuste D7 |
| CFA Institute, "Mind the Skills Gap", 02/07/2026 | <https://www.cfainstitute.org/about/press-room/2026/mind-skills-gap-soft-skills-biggest-skills-gap-amongst-new-career-professionals-ahead-even-ai-skills> | Confere, ajuste D4 |
| GPTW, pesquisa 2026 | não encontrado | **Não verificado** (D6) |
| WEF, Future of Jobs Report 2025, 07/01/2025 | <https://www.weforum.org/publications/the-future-of-jobs-report-2025/> | Confere, ressalva D8 |
| Copes, 26/09/2026 | <https://flaviocopes.com/fundamentals-ai-era/> | Confere, registro D9 |
| Minha Operadora (secundária) | <https://www.minhaoperadora.com.br/?p=146801> | Trocar por: Receita Federal IRPF 2005 (IR), BNDES/Neves 2002 (fila e mercado paralelo). Preço em US$ sem primária. |
| (gráfico) ITU via Banco Mundial | <https://data.worldbank.org/indicator/IT.MLT.MAIN?locations=BR>; <https://data.worldbank.org/indicator/IT.CEL.SETS?locations=BR> | Série 1990–2020 completa |
| (gráfico) BNDES, privatização 29/07/1998 | <https://www.bndes.gov.br/wps/portal/site/home/transparencia/desestatizacao/processos-encerrados/Privatizacao-Federais-Telecomunicacoes> | Confere |
