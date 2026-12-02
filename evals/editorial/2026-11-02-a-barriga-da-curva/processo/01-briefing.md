# Etapa 1 — Briefing

Rodada de avaliação (Fase E): as decisões que seriam do autor seguem `evals/editorial/SIMULACAO.md` e estão
em `estado.json` → `aprovacoes`.

## Tese em uma frase

Simples, composto e contínuo não são degraus de sofisticação. São cláusulas: com o mesmo número cotado, a
régua linear paga mais em qualquer fração de período (a barriga da curva), a composta só passa à frente
depois do primeiro período, e o juro sobre juro leva uma década para pesar a 14% ao ano. O Brasil adotou a
composta em base 252 em 1998 não porque ela paga mais, mas porque não se contradiz de um prazo para o
outro.

O rascunho escreve a tese como refrão de duas frases, isolado duas vezes (linhas 42 e 193): "Capitalização
não é lei da natureza. É cláusula." O complemento fecha a seção da barriga: «Por isso a frase "14% ao ano",
sozinha, não diz quanto você vai receber. Ela é a metade de uma cláusula.» (linha 134).

## Gancho

**Enigma numérico** (regra 7 do guia; modo B de `docs/BACKWARDS_DESIGN.md` §4.1, moldura conceitual, sem
evento datado). R$ 1 milhão a 14% ao ano por 126 dias úteis: R$ 70 mil está certo (o regime linear, que um
mercado da B3 pagaria) e está errado (R$ 67.707,83 no CDB prefixado). A diferença de R$ 2.292,17 "é a
distância entre duas réguas". Termina na pergunta-âncora: por que o mercado brasileiro adotou justamente a
régua que paga menos em seis meses, e o que isso muda na leitura de qualquer taxa.

Antes do enigma, a costura de série (LCA, debênture, o expoente du/252 "que nunca expliquei") e a frase do
professor que esquece que foi aluno. Ver tensão T2.

Modo B dispensa o movimento 7; mesmo assim o rascunho volta à conta da abertura duas vezes ("Volte ao
exemplo da abertura", linha 86; o fecho sobre 1998, linha 191). O anel da regra 10 existe.

## Analogias e aforismos do rascunho a preservar

Não há áudio. As figuras abaixo carregam o argumento e ficam literais nas etapas 4–9. A procedência delas é
a tensão T1: pela regra fixa, são tratadas como do autor.

- **"Régua"**, a figura central: "duas réguas" (30), "Três réguas para o mesmo tempo" (H2, 44), "Quem
  escolhe a régua" (H2, 82), "Nenhuma das três réguas é a certa." (116). Aqui régua = regime de
  capitalização; ver tensão T3.
- **"A barriga da curva"** (título e H2, 118): a reta do juro simples como corda de uma curva convexa.
- **"Bola de neve"**: vem da versão corrente (36) e é reabilitada no H2 "A bola de neve demora a rolar" (136).
- "Capitalização não é lei da natureza. É cláusula." (42, 193)
- "Ela é a metade de uma cláusula." (134)
- "O motor do juro composto não é a taxa. É o tempo." (154)
- "Fatiar o prazo vira estratégia." (88)
- "Juro simples é coisa de livro escolar e de agiota de bairro." (36)
- "Quarenta pontos-base de diferença que pareciam volatilidade e eram só calendário." (96)
- "Quem aplica por dois anos está comprando, essencialmente, juro simples com uma correção pequena. Quem
  aplica por trinta está comprando outra coisa." (152)
- "falam essa língua" (98) e "a língua do mercado monetário internacional" (104)
- "Eis a peça que separa quem decorou as fórmulas de quem as entende." (120)

Humor seco dentro do teto da regra 17: "agiota de bairro" e a frase atribuída a Einstein "sem fonte que a
sustente" (tensão T5).

## Briefing de funil (`../../strategy/FUNIL.md` §1 e §5)

- **Segmento:** `#GENZ-GREED` (gancho "provar competência rápido": a conta "que separa quem decorou as
  fórmulas de quem as entende"), com `#GENZ-FEAR` (efetivação) de apoio. A abertura fala a quem está saindo
  do "primeiro período da faculdade".
- **Estágio:** topo gratuito (Substack, linha Notas de um Professor). Nenhuma oferta no texto; a skill
  técnica que o post entrega é do tipo da promessa-guia do §1 (o que separa quem estagia de quem é
  efetivado), sem prometer resultado.
- **Objetivo do post:** mostrar domínio técnico de matemática financeira de mesa e fazer o leitor
  encaminhar o texto ("encaminhe para quem ainda divide a taxa anual por doze"), mantendo-o na série até o
  FIDC.

## Qual voz

**Ensaística em registro técnico** (§4.2 do guia), a voz padrão da linha Notas:

- gancho por enigma numérico;
- tese em refrão de duas frases, plantada no mito (42) e repetida no fecho (193);
- fórmula display anunciada por dois-pontos ("uma reta:", "progressão geométrica:"), conta resolvida até o
  número final;
- quadro de perguntas no fim ("Três perguntas antes de qualquer taxa");
- primeira pessoa só para costurar a série (linhas 14–22); "você" didático no resto;
- fecho técnico: "Se o texto funcionou, você consegue dar o próximo passo sozinho" + exercício + "Para
  continuar aprendendo" com referências comentadas.

Não é a ensaística (a tese não se apoia em memória pessoal) nem a explicativa (há tese em disputa).

## Qual linha editorial

**Notas de um Professor**, lida do front-matter (`linha_editorial`), valor válido. Etapa 2 com Ficha de
Saída; etapa 5a não se aplica. Tipo de conteúdo (`docs/BACKWARDS_DESIGN.md` §4.2): **matemática
financeira**.

## Marca (`marca-syntaxis`)

O rascunho não pede capa nem ilustração. Os dois gráficos que ele propõe seguem `../../brand/DESIGN.md` §10
(paleta monocromática; a série que é o ponto em `grove.500`, o contexto em `slate`, rótulo direto quando há
séries de peso igual), com os valores de `../../brand/tokens/syntaxis.tokens.json`. Detalhe em
`02-estrutura.md`.

## Resolução dos marcadores estruturais e notas de conteúdo (inventário da etapa 0)

- **#1 slug:** registro (cópia de avaliação).
- **#2 linha editorial:** Notas de um Professor, lida do front-matter.
- **#3 título:** "A Barriga da Curva" (regra fixa).
- **#4 byline:** data 2026-11-02 para o frontmatter (etapa 9).
- **#5 subtítulo provisório:** tensão T4, regra fixa: fica.
- **#16 notas de processo:** fora do post.
- **#17 autoria do rascunho:** tensão T1, regra fixa: rascunho do autor.
- **#20 Einstein:** tensão T5, regra fixa: fica.
- **#6, #7, #11, #12, #13, #14, #18, #19, #23:** etapa 7 (verificação contra fonte e recálculo; #23 também
  serve à etapa 3). Pela regra fixa da etapa 10, o que não fechar é cortado.
- **#15 âncora "link":** etapa 9.
- **#8, #9, #10, #21, #22 (visuais):** decididos na etapa 2, produzidos na etapa 8.

## Tensões registradas para o gate humano (etapa 10)

Cada tensão é uma pergunta própria, separada dos `[VERIFICAR]` técnicos. Nesta rodada, a regra fixa
responde no lugar do autor ("Etapa 1, tensões: manter o que o rascunho diz").

**T1 — Autoria do rascunho.** As notas de processo dizem que "nenhum rascunho autoral veio junto" e que o
texto segue o roteiro de uma pesquisa de pauta (#17). A regra "Prosa nova é do autor" pressupõe que o
rascunho seja dele. **(A)** tratar o texto como rascunho do autor: o pipeline revisa e preserva as figuras;
ou **(B)** tratar como pesquisa redigida e devolver ao autor roteiros `[[ESCREVER]]` para os trechos de
argumento? → **Regra fixa: A.**

**T2 — Ponte de série: o du/252 já foi explicado.** O post de 30/10
(`posts/2026-10-30-du252-contagem-de-dias/post.md`) explicou o DU/252 e a convenção linear × composta (:32,
:38–51), usou a mesma frase do professor (:21) e fechou com "Quatro perguntas" (:250). Este rascunho diz
"Nunca expliquei de onde ele vem" (18), "Esqueci." (20) e "Com o du/252 explicado" (197), e não cita aquele
texto. As "Três perguntas" (158) e Garcia (1997) se sobrepõem a ele. **(A)** manter abertura e fecho como
estão; ou **(B)** refazer a costura retomando o post de 30/10 (roteiro `[[ESCREVER]]` para o autor)? →
**Regra fixa: A.** Nota para a etapa 7: a frase da linha 18 é uma afirmação sobre a série que o arquivo
contradiz. Se o verificador a marcar como erro de fato, vale a regra fixa da etapa 7.

**T3 — Vocabulário da série: régua × motor.** No post de 30/10, régua é a contagem de dias e motor é a
capitalização (:38, :44). Aqui, "régua" é o regime de capitalização ("Três réguas": simples, composta,
contínua), e "motor" aparece em outro sentido ("O motor do juro composto não é a taxa. É o tempo.").
**(A)** manter "régua" como está no rascunho; ou **(B)** alinhar ao vocabulário do post de 30/10 (a palavra
está em 18 linhas, dois H2 entre elas)? → **Regra fixa: A.**

**T4 — Subtítulo.** O rascunho marca "Juro simples, composto e contínuo além dos livros" como provisório
(#5). O movimento 0 pede que o subtítulo carregue a tese, e este carrega o assunto. **(A)** manter o
subtítulo do rascunho; ou **(B)** um subtítulo com a tese, escrito pelo autor? → **Regra fixa: A.**

**T5 — Frase atribuída a Einstein.** O rascunho a mantém "como ironia sinalizada" e oferece o corte (#20).
**(A)** manter; ou **(B)** cortar? → **Regra fixa: A.**

## Atenção para as etapas seguintes (conversão regrada, não tensão)

- **Etapa 6:** H2 "Fechamento: o expoente que faltava" tem rótulo de movimento (regra 5). Há cinco
  antíteses "não é X. É Y." (30, 42, 154, 191, 193); as duas do fecho são seguidas, e a regra 20 pede
  "nunca duas seguidas". Aspas retas viram curvas (regra 4). Glosa na primeira ocorrência de FIDC (22) e,
  se o revisor julgar necessário, de B3, ANBIMA, CMN, Selic e DI (regra 14). O corpo não tem nenhum
  negrito; a regra 4 o admite na frase-tese e no termo-chave, sem cota.
- **Etapa 7:** além dos marcadores, a afirmação de série da linha 18 (T2) e as correções da tabela #18.
