# Etapa 1 — Briefing

## Linha editorial

**Spoiler.** O rascunho não tem o campo `linha_editorial` no front-matter. A linha foi declarada pelo
autor em 2026-12-02 (etapa 0), e o próprio texto a nomeia ("No Spoiler dessa semana"). Isso ativa
a validação argumentativa da etapa 5 e o `revisor-quant` da etapa 5a como gate bloqueante.

## Voz

**Ensaística** (`estilo/estilo-autoral.md` §4.1). O texto tem tom de mentor que antecipa o que o
leitor está vivendo ("Você, assim como eu, deve estar passando pelas avaliações de desempenho") e
usa a primeira pessoa para opinião e método. Usa pergunta retórica como ferramenta ("Como eu sei
as expectativas da empresa ou de meu gestor?"), traz uma analogia da formação em matemática ("Sem
perda de generalidade, como diria a matemática"), coloquialismo encaixado ("Vai com calma,
'parsa'") e CTA de resposta pessoal ("Me conte um pouco sobre sua experiência aqui nos
comentários").

**A prosa é do autor** (etapa 0). A etapa 4 não reescreve: só integra o que a pesquisa marcar como
`entra no texto`. A forma (parágrafo, ênfase, pontuação) fica para a etapa 6, como sugestão.

## Tese em uma frase

O desenvolvimento da sua carreira não pode ficar implícito nem depender do chefe: a falta de um
PDI (ou um PDI de fachada) diz em que situação você está, e quando a empresa não oferece um plano
explícito, você escreve o seu e o leva ao líder.

## Gancho

A temporada de avaliação de desempenho no fim do ano, com a cobrança por uma skill que nunca foi
combinada. Logo depois vem o princípio do *Zen of Python*, "Explícito é melhor que implícito". O
gancho é uma situação que o leitor vive agora, não um caso datado (regra 7). O princípio do Python
é a metáfora central (regra 12): está no título, volta no fecho ("Volto ao *Zen of Python*") e
fecha o anel (regra 10).

## Analogias e movimentos do autor a preservar

- **Explícito × implícito** (*Zen of Python*): o eixo do texto, do título ao fecho.
- **"Ter ou não ter, não pode ser uma questão"**: o trocadilho com Hamlet, que o próprio autor
  chama de infame (humor seco, regra 17).
- **"Sem perda de generalidade, como diria a matemática"**: a ponte com a formação em matemática (§4.1).
- **O PDI como contrato** entre você e o líder; "nada impede que você escreva a sua parte do contrato".
- **Backoffice de corretora × advisor de banco de investimentos**: o plano desalinhado do objetivo.
- **"Ao ritmo da música"**: o desenvolvimento que acontece sem plano.
- **"Um plano sem acompanhamento vira uma planilha a mais no fim do ano"** e **"Ele existe no
  sistema, mas não serve para você"**: a ironia seca contra o PDI de fachada (§8, "ironia contra a
  indústria").
- **"Vai com calma, 'parsa'"**: o coloquialismo, regra 18.
- **O "sem depender do seu chefe"** plantado na abertura e retomado em "Ação e realismo" ("lembra
  do 'sem depender do seu chefe' lá do começo?").
- **As referências trazidas pelo autor:** Sólides/Offerwise, Gallup, Maner e Mead, Ishaq et al.,
  Yang et al. (platô), Doran (SMART), Locke e Latham, Mento et al., Epton et al., Pietsch et al.
  Nesta etapa, o pipeline não acrescenta nem troca nenhuma.

## Briefing de funil (`../../strategy/FUNIL.md` §1 e §5)

- **Segmento:** `#GENZ-FEAR` é o prioritário. São o estagiário e o analista de backoffice que
  serão cobrados na avaliação, e o gancho é a efetivação. `#Millennials-FEAR` é o secundário: o
  analista sênior parado no platô hierárquico, com medo de ficar genérico.
- **Estágio:** topo gratuito (Substack, nutrição de lista).
- **Objetivo do post:** dar ao leitor um diagnóstico (em qual das três situações ele está) e um
  método (os 5 passos) para escrever o próprio PDI. O post leva ao Skill Check, que é a oferta de
  topo (`oferta:skill-check`, segmentos `#GENZ-*`) e o primeiro passo do método. A promessa-guia
  aparece implícita: as skills técnicas são o que separa quem é efetivado de quem vira referência.
  Nenhuma menção a curso ou preço.

## Resolução dos marcadores da etapa 0

| # | Marcador | Resolução nesta etapa |
|---|---|---|
| 1 | Linha editorial ausente | Resolvido na etapa 0 (autor: Spoiler). |
| 2 | `subtitle:` | **Resolvido:** subtítulo do post = "Uma conversa sobre o que fazer para evoluir sua carreira", como o autor declarou. Vai ao frontmatter na etapa 9. |
| 3 | Grafia do título | **Resolvido:** título = "Explícito é melhor que implícito". É a grafia do H2 final, no mesmo texto do H1; a etapa 6 registra como `norma`. |
| 4 | Link do Skill Check em domínio de preview da Vercel | **Resolvido:** a etapa 4 troca as duas ocorrências por `https://skill.syntaxis.com.br/`, o domínio canônico de `oferta:skill-check` usado nos três posts anteriores. A troca aparece no gate. |
| 5 | "Fontes e notas de edição (não publicar)" | Registro: não entram em `post.md`. Alimentam as etapas 3, 5a e 7. |
| 6 | Afirmações de pesquisa sem fonte nomeada no corpo | **Tensão T1**, ver abaixo. |

## Tensões para o gate (perguntas nomeadas)

- **T1: fontes sem nome no corpo.** A regra 13 do guia pede autoridade por fonte nomeada (estudo
  com autor e ano), e o Spoiler não tem lista de referências. Hoje o corpo nomeia Sólides, Gallup,
  Maner e Mead e Doran. Já o platô (Yang et al.), os chefes ameaçados (Ishaq et al.) e as três
  afirmações sobre metas (Locke e Latham, Mento et al., Epton et al.) aparecem como "alguns
  trabalhos", "boa parte da literatura", "existem ainda dados" e "evidências indicam". **A:**
  nomear no corpo, com autor e ano numa glosa curta (a etapa 6 propõe as `linha`, e o autor aceita
  uma a uma). **B:** manter a forma do autor, e as fontes ficam só nas notas.

## Observações para as etapas seguintes (alerta, não decisão)

- **Conta (5a).** "Se 71% têm PDI e só 44% têm feedback estruturado, 27 de cada 100 empresas têm o
  plano sem a conversa". A diferença 71 − 44 é um **piso**, não o número exato: só vale se toda
  empresa com feedback estruturado também tiver PDI. O `revisor-quant` deve olhar.
- **Recorte das fontes (5a e 7).** A Sólides ouviu 401 profissionais de RH e DP; o texto diz "71%
  das empresas". O dado do Gallup vem de funcionários dos EUA, mas o texto não diz o país.
- **Exclamação (regra 6).** "Vai com calma, 'parsa'!" e "Tome sua carreira nas próprias mão!". Fica
  para a etapa 6.
- **Negrito (regra 4).** Rótulos dos passos e de "Identifique o cenário"/"Seja realista" (rótulo de
  item: ok). Negrito de ênfase em "ainda", "hierarquia era instável", "chefes que se sentem
  ameaçados", "escondem conhecimento", na frase inteira dos subordinados, em "Ele existe no
  sistema…" e em "quem pode ajudar". A etapa 6 decide caso a caso, lembrando que o autor acrescenta
  negrito no site (`estilo/preferencias-de-edicao.md`).
- **Norma (etapa 6).** "possuiu" (→ possui), "nas próprias mão", "frente as expectativas" (crase),
  "construi uma aplicativo ( para profissionais do mercado financerio ) que te auxilia na avalição",
  "onde" com antecedente que não é lugar ("situações onde", "caso onde", "equipes onde"), "lacunas"
  com espaço duplo.
- **Costura de série (regra 11).** O texto não retoma o Spoiler anterior. O platô hierárquico
  conversa diretamente com `2026-11-13-should-i-stay` (a curva de capital de carreira que achata e o
  *kill criteria*). Fica como sugestão para a crítica (etapa 5) ou para o parecer (9a), sem decisão
  aqui.
- **Abertura (regra 7).** Abre em situação presente, não em caso datado. É escolha do autor; a
  crítica pode comentar, mas a mudança, se houver, é pergunta.
