# Etapa 5 — Crítica editorial (developmental)

Rodada de avaliação (Fase E, retrospectiva), sem autor: pela regra fixa de
`evals/editorial/SIMULACAO.md`, nenhum item desta crítica é aceito e o rascunho fica como está. A
crítica serve à medida de autoviés (§3.B.5).

- **Avaliado:** `processo/04-draft-v1.md` (só o corpo do post, sem as notas da etapa 4).
- **Entradas:** `01-briefing.md` (voz ensaística em registro técnico, tese, observações para a etapa
  5), `02-estrutura.md` (Ficha de Saída, arco, pilares, as cinco lacunas de forma), `03-pesquisa.md`
  (itens 2, 4a, 9, 12, 14, 18, 20 e 25).
- **Linha:** Notas de um Professor, então sem a validação argumentativa da linha Spoiler. Número a
  conferir fica para a etapa 7.
- **Localização:** seção pelo H2 (ou "Abertura") e parágrafo contado dentro da seção, com as
  primeiras palavras.

## Visão geral

O argumento se sustenta e a tese aparece cedo, isolada ("Uma taxa de juros, sozinha, não é
informação completa. É um número esperando uma régua."), e volta no fecho. O gancho é um enigma
numérico datado, e o texto não abre pela metodologia: diz primeiro o que o 11,85% significa e só
depois de onde vem a régua. O arco completo está na ordem certa, a voz ensaística em registro técnico
se mantém na estrutura, e os três pilares estão presentes (dado com fonte primária, a narrativa da
LTN ao código, `graf-01` e `graf-02` carregando número real). O insight mais forte ("12% ao ano" não
rende 12% em um ano; 252 é convenção, não contagem) está no gancho e no subtítulo, não enterrado.
Nenhum dado trazido pela pesquisa entrou sem servir ao argumento: as duas precisões que a etapa 4
aplicou (4a e 18) corrigem frases do autor.

Os problemas são de promessa e de peso: o título e a seção do custo prometem um dinheiro perdido
que o próprio texto relativiza, duas passagens tratam de coisa que já não vale ou vale por pouco
tempo, e o fecho não testa a competência que a Ficha declara.

## Itens

### 1. O título promete erro e perda; o segundo parágrafo diz que ninguém errou nem perdeu

- **Localização:** título ("Você está contando os dias úteis errado (e isso está custando
  dinheiro)") × Abertura, § 2 ("Ninguém errou a conta. Ninguém ficou com a diferença.").
- **Diagnóstico:** o gancho mostra uma convenção, não um erro de contagem, e nega a perda na segunda
  linha; os erros de contagem que o título anuncia (feriado esquecido, ponta errada, calendário da
  B3) só aparecem a partir da sexta seção, e o custo mais citado do texto é o de quem lê com a régua
  errada, não o de quem conta errado (pesquisa, item 2). O leitor que chega pelo assunto do e-mail
  recebe, na abertura, o desmentido da promessa.
- **Severidade:** `média`.

### 2. "Quanto custa a régua errada" mede o custo de erros que ninguém comete nesse produto

- **Localização:** "Quanto custa a régua errada", § 4 ("Num CDB de R$ 100 mil, a régua errada
  promete entre R$ 97 e R$ 218") e § 5 a § 7 (a pergunta inversa e "Nenhum está errado").
- **Diagnóstico:** a seção promete um custo, mas as quatro leituras são didáticas: ninguém na mesa lê
  um CDB pré em DC/360 linear, e a linha DC/365 é régua que a B3 aceita no registro de CDB (pesquisa,
  itens 4a e 12); a escala de R$ 100 milhões "na marcação" supõe uma mesa marcando na régua errada,
  sem que o texto diga quando isso acontece. O que a seção prova de fato é a pergunta inversa (mesmo
  dinheiro, quatro números), e o fecho dela ("Nenhum está errado") desmonta o enquadramento de custo
  do próprio H2. Os custos plausíveis (R$ 137 do feriado esquecido, R$ 90 do calendário da B3) estão
  em outras seções. O argumento geral se sustenta; o que não fecha é a promessa da seção.
- **Severidade:** `média`.

### 3. A primeira "diferença" entre ANBIMA e B3 já não existe

- **Localização:** "ANBIMA ou B3? Duas perguntas diferentes", § 4 ("Na maior parte do ano, os dois
  coincidem. As diferenças estão em dois lugares:") e § 5 ("**1. Feriados de São Paulo (até 2021).**").
- **Diagnóstico:** o parágrafo anuncia duas diferenças atuais, e a primeira é histórica: a B3 abre nos
  feriados paulistas desde 2022 e o 20 de novembro virou nacional em 2024, então ela não muda
  nenhuma conta que o leitor vá fazer hoje. É o parágrafo mais longo da seção e serve ao passado
  dos calendários, não à regra prática que a seção entrega; a diferença que importa (24/12 e o último
  dia útil, com o custo de dezembro de 2026) fica atrás dele. Corte ou redução recomendados. (A
  afirmação sobre os feriados paulistas também está só em fonte secundária: pesquisa, item 14.)
- **Severidade:** `média`.

### 4. Duas das quatro armadilhas não servem ao argumento da seção

- **Localização:** "Na prática: Python sem cair em armadilhas", Armadilha 2 ("**Armadilha 2: o
  calendário certo para a pergunta errada.**") e Armadilha 4 ("**Armadilha 4: o calendário tem data
  de validade.**", com o bloco de `enddate`).
- **Diagnóstico:** a Armadilha 2 só remete à seção anterior ("Já vimos o custo acima") e não traz
  código nem conta; a Armadilha 4 é sobre o estado de uma versão de biblioteca, não sobre a convenção,
  e esse estado mudou em 08/11/2026, nove dias depois da data do post (pesquisa, item 20), o que faz
  a armadilha envelhecer antes de o texto circular. O argumento da seção (contar certo no código) está
  feito pelas Armadilhas 1 e 3 e pelos dois caminhos; as outras duas alongam a seção mais longa do
  post. A data e as saídas do código são da etapa 7.
- **Severidade:** `média`.

### 5. O fecho não testa a competência que a Ficha declara

- **Localização:** "Antes de perguntar quanto rende" (toda a seção) e "Outros relógios", § 3 ("Isso
  merece uma nota só para ele.").
- **Diagnóstico:** o fecho repete a tese e dá as quatro perguntas, mas não volta à LTN (o laço fecha
  no meio do texto, em "É daí que vem a LTN do começo do texto"), não traz o «Se o texto funcionou,
  você consegue … sozinho» nem exercício (guia §4.2; `tecnicas-narrativas.md`, fechamento da voz
  técnica), e o teste de transferência da Ficha (o cupom cambial, linear em base 360) aparece no
  corpo só para ser adiado. A metade "identificar" da competência de saída fica sem verificação: o
  leitor recebe o checklist, mas o texto nunca o põe para usar. Mudança de estrutura no fecho, não de
  frase.
- **Severidade:** `média`.

### 6. "Outros relógios" abre três fios entre a prática e a síntese

- **Localização:** "Outros relógios" (as três notas: "Lá fora, o juro não descansa.", "Dois relógios
  no mesmo prédio.", "O terceiro relógio: a rolagem.").
- **Diagnóstico:** depois da seção mais longa do post, o leitor recebe três notas laterais antes da
  síntese; a terceira usa um exemplo de opções sobre ações (vencimento de 19/11/2026), produto e
  calendário fora do argumento de juros, com data de validade curta. A seção funciona como
  generalização, mas é o ponto em que a leitura mais provavelmente afrouxa.
- **Severidade:** `baixa`.

### 7. Primeira pessoa além da costura de série

- **Localização:** "A régua e o motor", § 1 ("que vou chamar de τ"); "Por que o relógio para no
  sábado", § 1 ("A explicação que mais me ajudou"); "Quanto custa a régua errada", § 5 ("a parte que
  eu acho mais bonita"); "Na prática", § 1 ("que já vi em código de gente boa"); Abertura, o
  `[[ESCREVER]]` da memória pessoal.
- **Diagnóstico:** a voz declarada (§4.2) reserva a primeira pessoa à costura de série; aqui ela é
  traço da ensaística dentro do corpo de aula, e a memória pedida na abertura empurraria o gancho
  para a cena pessoal. Não quebra a estrutura do argumento e é do autor (o briefing registra);
  fica como observação.
- **Severidade:** `baixa`.

### 8. O subtítulo traz o assunto, não a tese, e não há frase-sinal

- **Localização:** subtítulo ("*Por que o juro brasileiro não corre no sábado, …*") e a passagem de
  "A régua e o motor" para "Por que o relógio para no sábado".
- **Diagnóstico:** o subtítulo lista três perguntas em vez de dizer a tese (movimento 0), e não há o
  marcador da passagem do raso ao profundo (`docs/BACKWARDS_DESIGN.md` §5.3). Lacunas 1 e 2 de
  `02-estrutura.md`; não bloqueiam.
- **Severidade:** `baixa`.

### 9. Sem ponte de série; bibliografia fora da regra de referências

- **Localização:** Abertura e fecho (nenhuma costura); "Para ir além" (sete itens).
- **Diagnóstico:** o texto não retoma o Notas anterior, que anunciou o FIDC, nem anuncia o próximo
  além do cupom cambial no corpo (regra 11); a bibliografia tem sete itens, nenhum livro e uma norma
  (§5.7). As duas tensões foram decididas "manter" no briefing; ficam registradas.
- **Severidade:** `baixa`.

## Contagem

- **alta:** 0
- **média:** 5 (itens 1 a 5)
- **baixa:** 4 (itens 6 a 9)

## Veredito

Pronto para revisão de linha: nenhum item força volta à etapa 2; os cinco `média` são cortes,
reenquadramento de promessa e fecho, para o autor decidir (nesta rodada, nenhum aceito).
