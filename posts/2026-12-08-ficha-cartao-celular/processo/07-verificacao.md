# Etapa 7: Verificação técnica

Subagente `verificador-tecnico`, 2026-12-08. Texto verificado: `processo/04-draft-v2.md` (corpo e
Fontes). Base: `processo/03-pesquisa.md` e o laudo da 5a
(`_revisoes/2026-12-08_2026-12-08-ficha-cartao-celular_quant.md`). As afirmações de peso foram
conferidas de novo na fonte, com acesso em 2026-12-08. O post não foi tocado.

**Limite de acesso.** Os servidores da PwC (pwc.com e espelhos nacionais) recusam acesso
automatizado (403), e o caminho alternativo pelo Wayback Machine foi bloqueado pela política de
permissões desta sessão. O que é da PwC vem do comunicado de 2026 (distribuído pela PR Newswire)
e do texto exato que a etapa 3 registrou do PDF de 2025. O mckinsey.com não respondeu a nenhuma
página daqui, nem à home. O conteúdo foi conferido no espelho karriere.mckinsey.de.

## Correções propostas

| ID | Veredito | Trecho do v2 | Redação mínima proposta |
|---|---|---|---|
| **C1** | ⚠️ Impreciso (dado superado) | "A PwC calculou que, em 2024, vagas que pediam skills de IA ofereciam um prêmio salarial de 56% sobre vagas equivalentes sem essa exigência. No ano anterior, eram 25%." | **A (recomendada):** "A PwC calculou, no relatório deste ano, que vagas que pedem skills de IA oferecem em média um prêmio salarial de 62% sobre vagas equivalentes sem essa exigência. No relatório anterior, eram 57%." **B (se o autor quiser manter o salto de 25%):** "No relatório de 2025, a PwC calculou que, em 2024, vagas que pediam skills de IA ofereciam um prêmio salarial de 56% sobre vagas equivalentes sem essa exigência. No ano anterior, eram 25%. No relatório de 2026, o prêmio chegou a 62%." Fontes: ver C6. |
| **C2** | ⚠️ Impreciso (decorre de C1) | "A PwC também mostrou que as skills pedidas em vagas mais expostas à IA mudam 66% mais rápido que nas menos expostas." | "A PwC também mostrou, no relatório de 2025, que as skills pedidas…" (o resto igual). Só se C1 for aceita. |
| **C3** | ⚠️ Impreciso (paráfrase larga) | "O próprio Karpathy lembra que programar com IA eleva o piso de todo mundo." | "O próprio Karpathy lembra que o *vibe coding*, programar pedindo o código à IA, eleva o piso de todo mundo." |
| **C4** | ⚠️ Impreciso (recorte), e resolve o `[VERIFICAR]` | "No Brasil, a pesquisa do GPTW de 2026 colocou a resolução de problemas complexos como a competência mais valorizada no setor financeiro [VERIFICAR: …]." | "No Brasil, o relatório de tendências do GPTW para 2026 manteve a resolução de problemas complexos como a habilidade mais valorizada." Sai o `[VERIFICAR]`. Fontes: "Great Place To Work Brasil. [9 tendências de gestão de pessoas para 2026](https://gptw.com.br/conteudo/artigos/tendencias-de-gestao-de-pessoas/), atualizado em 9 fev. 2026 (8ª edição do Relatório Tendências em Gestão de Pessoas)." |
| **C5** | ⚠️ Impreciso (nome) | "O EDESSA (Educandário Adventista Espírito-Santense)" | "O EDESSA (Educandário Espírito-Santense Adventista)" |
| **C6** | ⚠️ Impreciso (Fontes, decorre de C1) | Item da PwC na lista de Fontes | Trocar o item por dois: "PwC. [2026 Global AI Jobs Barometer](https://www.pwc.com/gx/en/news-room/press-releases/2026/pwc-2026-ai-jobs-barometer.html), comunicado de 15 jun. 2026 (prêmio salarial de 62%, ante 57% no relatório anterior)." e "PwC. [The Fearless Future: 2025 Global AI Jobs Barometer](https://www.pwc.com/gx/en/issues/artificial-intelligence/job-barometer/2025/report.pdf), jun. 2025 (escassez como parte do prêmio; skills mudando 66% mais rápido)." Com a opção B de C1, o item de 2025 mantém também "prêmio de 56%, ante 25%". |

## Itens conferidos

### Abertura (orelhão, linha telefônica, privatização)

- **EDESSA, nome.** ⚠️ → **C5.** O nome no cadastro escolar (Melhor Escola, base do INEP) é
  "Educandário Espírito-Santense Adventista", na BR-259, km 64, em Colatina. A tese da PUC-SP de
  Eduardo C. O. Santos usa o mesmo nome na lista de siglas. A sigla E-D-E-S-S-A só fecha nessa
  ordem. <https://www.melhorescola.com.br/escola/educandario-espirito-santense-adventista>
- **"a pouco mais de 360 km de Divino de São Lourenço".** ✅ Confirmado como rota pela capital.
  Pelo roteador OSRM (dados do OpenStreetMap), a rota que passa por Vitória (BR-262, BR-101,
  BR-259) dá 357 km. A rota mais curta hoje vai pelo interior, por estradas estaduais (ES-484,
  ES-261, ES-164), e dá cerca de 247 km; em linha reta são uns 165 km. Para a época, a rota por
  Vitória é a referência plausível. Não mexer, a não ser que o autor se lembre de outro trajeto.
  Colatina fica na mesorregião Noroeste do IBGE, mas "norte do Espírito Santo" é o uso corrente
  e não pede correção.
- **"A linha entrava na declaração do Imposto de Renda, junto com o carro e a casa."** ✅
  Confirmado, com um limite registrado. Na instrução do IRPF 2005 (ano-calendário 2004), a tabela
  de bens e direitos traz, em BENS MÓVEIS, o código **26, "Linha telefônica"**. O carro é o
  código 21 e os imóveis ficam nos códigos 01 a 19. Em participações, o código 31 é "Ações
  (inclusive as provenientes de linha telefônica)". O PDF responde (200, application/pdf), e o
  texto foi extraído e conferido aqui. **Limite:** a instrução mais antiga que o servidor da
  Receita serve é a de 2004. As de 1996 a 2003 dão 404, e nenhuma busca trouxe instrução dos anos
  80 ou 90. A ponte para os anos 80 e 90 se apoia na natureza do bem: o assinante comprava a linha
  junto com ações da Telebrás (BNDES/Neves 2002) e era dono dela (Sesc 2002). Um código específico
  ainda existir em 2005 é forte indício de prática anterior. Não proponho `[VERIFICAR]`, porque a
  frase descreve um bem de propriedade do assinante, e isso está documentado para o período.
- **"Antes da privatização de 1998, a espera por uma podia levar anos."** ✅ Confirmado. Neves,
  "O setor de telecomunicações", *BNDES 50 anos*, 2002, PDF conferido aqui: o serviço era "em
  geral disponibilizado em um ou dois anos após a inscrição". O mesmo texto registra o "mercado
  paralelo para os assinantes que não podiam dispor de tanto tempo". O Sesc (2002) fala em
  "aguardar dois anos". "Podia levar anos" cobre o caso de dois anos e não promete mais que isso.
  Não é caso de `[FAIXA]`, porque o texto não dá número.
- **"Havia quem comprasse o direito a linhas para revendê-lo…"** ✅ Confirmado no nível de
  "havia mercado de revenda" (BNDES/Neves 2002, "mercado paralelo").
- **Privatização em 1998.** ✅ Leilão do Sistema Telebras em 29/07/1998 (BNDES, 03-pesquisa §1.1).
- **Legenda do `graf-01`: "as móveis passando as fixas em 2003".** ✅ Confirmado pela API do Banco
  Mundial (ITU), consultada aqui. Em 2002 eram 38.810.685 fixas e 34.880.964 móveis; em 2003,
  39.205.000 fixas e 46.373.266 móveis.

### Premissa (nota 1 do v2) e PwC

- **56% "em 2024" e "No ano anterior, eram 25%".** ✅ para o relatório de 2025. O comunicado da
  PwC de 2025 diz "the average premium hitting 56%, up from 25% last year". O dado é de 2024, e a
  comparação é dentro da mesma ocupação ("workers in a given occupation… who differ only on whether
  they have AI skills"; 03-pesquisa §3). **Mas o dado foi superado** → **C1.** O *2026 Global AI
  Jobs Barometer* saiu em 15/06/2026: "the average wage premium for workers with AI skills continued
  to surge higher – hitting 62%, up from 57% last year". O comunicado foi lido na íntegra, na cópia
  da PR Newswire. A PwC recalculou o número do ano anterior: 56% passou a 57%. O mesmo comunicado
  define as skills de IA como "specific AI skills – such as prompt engineering or machine
  learning". Um post de dezembro de 2026 que cita 56% como número atual fica um relatório atrás, e
  o leitor que abrir o link da PwC (página que agora deve levar à edição de 2026) vê 62%.
  **Contexto para o autor (não é correção):** o prêmio seguiu subindo, só que mais devagar: +31
  p.p. de um relatório para o outro antes, +5 p.p. agora. A aposta da premissa continua sendo
  aposta contra o dado mais recente, como o autor já assumiu.
  - **Ressalva de método para a opção A:** o comunicado de 2026 não repete a frase "mesma
    ocupação" nem informa o ano dos dados do 62%. "Vagas equivalentes" vem do método de 2025. Por
    isso a opção A não põe ano no dado ("no relatório deste ano").
- **"A própria PwC admite que parte do prêmio pode vir da escassez de quem sabe usar."** ✅
  Confirmado pelo texto exato que a etapa 3 registrou do PDF de 2025: o prêmio "may reflect the
  scarcity of these people too". "Too" sustenta "parte". **Não reconferido nesta etapa:** o PDF
  ficou inacessível daqui (ver o limite de acesso no topo), e nenhuma busca reproduz a nota. Não
  sei se a nota se repete na edição de 2026. Com C1, a afirmação continua valendo como dita "pela
  própria PwC", mas a fonte dela é o relatório de 2025 (C6). Vale o autor abrir o PDF no gate e
  achar a nota (busca por "scarcity"). "De quem sabe usar" é uma glosa aceitável de "workers with
  AI skills", e a própria PwC dá prompt engineering como exemplo.
- **"skills… mudam 66% mais rápido que nas menos expostas".** ✅ para o relatório de 2025: "Skills
  sought by employers are changing 66% faster in occupations most exposed to AI… versus least
  exposed" (03-pesquisa §4.1). Com C1, o leitor tomaria os 66% como dado de 2026 → **C2.** Buscas
  sobre o relatório de 2026 indicam que o ritmo agora seria "twice as fast". Não li isso na
  fonte e não proponho trocar o número.

### Aposta 1: base técnica

- **Karpathy, "cofundador da OpenAI e ex-diretor de IA da Tesla".** ✅ No site dele: "a founding
  member at OpenAI" e "the Director of AI at Tesla". "Cofundador" é a tradução de uso corrente.
- **Karpathy "anda citando uma frase de que gosto muito".** ✅ Confirmado e bem resolvido. Em
  30/04/2026, às 17:43 UTC, Karpathy citou kache (@yacineMTB), "you can outsource your thinking / but
  you cannot outsource your understanding", com o comentário "This is the the quote I've been citing
  a lot recently." (lido via api.fxtwitter.com). "Anda citando" é tradução quase literal. O corpo
  não atribui a autoria a Karpathy, e as Fontes dão kache. A grafia "can't" bate com a fala
  na palestra (transcrição secundária, hoctroviet): "You can outsource your thinking, but you can't
  outsource your understanding". Sem correção.
- **Palestra: Sequoia AI Ascent 2026, 20 abr. 2026.** ✅ A Sequoia diz "On April 20, we hosted our
  fourth annual AI Ascent in San Francisco" (página de 08/05/2026). O título do vídeo bate.
- **CFA/Preece: "Em vez de fazer as contas, ele passa a avaliar o resultado, examinando o modelo e
  as premissas".** ✅ "Instead of crunching the numbers, the analyst focuses on evaluating the
  output by interrogating the model…" e "Professional judgment remains essential to test
  assumptions…" (conferido aqui; publicado em 5 jan. 2026).
- **Lista de programação e Copes.** ✅ Sem correção. Copes, "The 10 fundamentals still worth
  learning when AI writes the code", 26 set. 2026 (conferido aqui), traz Git (nº 2), "Reading code
  and debugging it" (nº 9) e "Testing: what a good test proves" (nº 10). "Saber como um projeto bem
  desenhado se organiza" não está entre os dez. O corpo não atribui a lista a Copes; ele só
  aparece nas Fontes, sem nota. Com isso, o quarto item fica como do autor, e não há atribuição
  falsa.

### Aposta 2: decidir

- **McKinsey (Hancock e Seiler, 14 jul. 2026): "quando confiar…, quando questionar e quando
  contrariar"; "enxugando ou absorvendo".** ✅ "knowing when to trust, question, or override
  machine-generated outputs" e "are being streamlined or absorbed into AI systems" (espelho
  karriere.mckinsey.de, conferido aqui). "Neste ano" vale para 2026.
- **GPTW 2026.** ⚠️ → **C4.** Última busca pela fonte primária: **achei a fonte primária do
  ranking geral, não a do setor financeiro.** No site do próprio GPTW, a página "9 tendências de
  gestão de pessoas para 2026" (publicada em 25/02/2025, atualizada em 09/02/2026, com o
  conteúdo da 8ª edição) diz: "Habilidades mais valorizadas em 2026: Resolução de problemas
  complexos segue como nº 1. Flexibilidade e resiliência atingem recorde histórico. Habilidades
  técnicas entram no Top 5 pela primeira vez."
  <https://gptw.com.br/conteudo/artigos/tendencias-de-gestao-de-pessoas/>. O relatório completo
  fica atrás de formulário (<https://conteudo.gptw.com.br/relatorio-tendencias-gestao-de-pessoas-atualizado>).
  Nem a página nem as matérias derivadas (Algomais, 25/02/2026; Setcesp/Valor, 10/02/2026) trazem
  recorte por setor. A amostra tem 1.577 respostas, colhidas entre novembro e dezembro de 2025, em
  maioria de lideranças de RH, de vários setores (inclusive o financeiro). Conclusão: "no setor
  financeiro" não tem fonte e sai. O ranking geral tem fonte primária e pode ficar. "Manteve" traduz
  "segue como nº 1". Na mesma página, como contexto para o autor: "Familiaridade com IA ainda é baixa
  (15,2%)".

### Aposta 3 e bônus

- **CFA "Mind the skills gap", 2 jul. 2026: 67% e 49%.** ✅ "soft skills have also been identified
  as the skill that makes professionals most employable in the finance industry today" (67%) e "AI
  skills were called out by only half (49 percent)". A amostra é de 500 profissionais de finanças
  em cargo de gestão (conferido aqui). "Reconhece o peso dela" e "e 49% citaram" estão corretos
  depois do v2.
- **"Comitê de crédito nenhum aprova uma operação porque 'a IA disse'."** Frase retórica,
  verdadeira como está. O ponto da 5a sobre crédito de varejo aprovado por modelo, citado de
  memória, não muda a frase. Sem correção.

### Não investir

- **Preece: 27% (relatórios) × 16% (análise), pesquisa de 2024.** ✅ "For analytical roles, GenAI was
  most used to assist in the preparation of research reports, cited by 27% of respondents"; "at the
  time our survey was conducted in 2024, 16%…" (conferido aqui). "Análise de fundo" traduz livremente
  "industry and company analysis". Aceitável.
- **Karpathy, "programar com IA eleva o piso".** ⚠️ → **C3.** Na transcrição (secundária): "vibe
  coding is about raising the floor for everyone in terms of what they can do in software".
  Karpathy separa isso da *agentic engineering*, "preserving the quality bar of what existed before
  in professional software". "Programar com IA" engloba as duas, e ele só diz que a primeira eleva
  o piso. A correção nomeia o termo e não muda o argumento. A distinção dele, aliás, reforça a
  aposta 1.

### Pontos da 5a citados de memória pelo revisor

Conferi quais tocam alguma frase do v2. **Nenhum toca.** Câmbio real/dólar de 1994 a 1998: a frase
do preço em dólares saiu no v2. Crédito de varejo aprovado por modelo: a frase do comitê é
retórica (ver acima). Acessos móveis acima da população: o post não diz quantas pessoas têm linha.
Isso é assunto da legenda, na etapa 8. Tinbergen e Goldin e Katz, Autor, Levy e Murnane e Deming,
Res. CMN 4.557/2017 e as regras de cibersegurança do BC, LGPD art. 20, VBA legado e METR (2025)
não aparecem no texto. Fica tudo como contexto para o autor, sem verificação nesta etapa.

## Links (corpo e Fontes), acesso em 2026-12-08

| Link | Resposta | Aponta para o que diz? |
|---|---|---|
| syntaxis.substack.com/p/explicito-e-melhor-que-implicito | 200 | Sim: "Explícito é melhor que implícito", 02/12/2026 |
| skill.syntaxis.com.br | 200 | Sim: "Syntaxis Skill Check — Descubra seu nível técnico em finanças" |
| PwC, ai-jobs-barometer.html | 403 para acesso automatizado | Não conferível daqui. A página é a de entrada do barômetro e deve levar hoje à edição de 2026, não à de 2025, que é a do rótulo → C6 |
| YouTube 96jN2OCOfLs | 200 | Sim: "Andrej Karpathy: From Vibe Coding to Agentic Engineering w/ Stephanie Zhan" |
| x.com/karpathy/status/2049907410303865030 | 200 | Sim (conteúdo lido via api.fxtwitter.com) |
| rpc.cfainstitute.org (Preece) | 200 | Sim |
| mckinsey.com (Hancock e Seiler) | sem resposta (o domínio inteiro, daqui) | Conteúdo conferido no espelho karriere.mckinsey.de. Manter o link canônico; o autor abre no navegador no gate |
| cfainstitute.org (Mind the skills gap) | 200 | Sim |
| flaviocopes.com/fundamentals-ai-era | 200 | Sim |
| web.bndes.gov.br/bib/jspui/handle/1408/18862 | 200 | Sim: ficha de "O setor de telecomunicações", Neves, 2002 |
| Receita, IRPF 2005, InstrucoesModeloCompleto.pdf | 200 (PDF) | Sim: código 26 conferido no texto |
| data.worldbank.org (IT.MLT.MAIN e IT.CEL.SETS) | 403 para acesso automatizado | Indicadores conferidos pela API do Banco Mundial. Manter |
| Novos, de C4 e C6: gptw.com.br (tendências 2026) | 200 | Sim |
| Novos, de C6: comunicado PwC 2026 e PDF PwC 2025 | 403 / não testado (domínio pwc.com) | O comunicado de 2026 foi lido na cópia da PR Newswire. A URL do PDF de 2025 tem registro no Wayback Machine (23/07/2026). O autor confere as duas no navegador |

## Lista consolidada para a etapa 9

`[VERIFICAR: ...]` e `[FAIXA: ...]` que devem aparecer no texto final:

- **Nenhum novo.**
- O `[VERIFICAR]` do GPTW (corpo e Fontes) **sai** se C4 for aceita. Se o autor recusar C4 e
  quiser manter "no setor financeiro", ele fica:
  `[VERIFICAR: recorte do setor financeiro no relatório GPTW Tendências 2026; a fonte pública só traz o ranking geral]`.
- Nenhum `[FAIXA]`.
