# Etapa 0 — Leitura do rascunho

**Rodada de avaliação** (Fase E, retrospectiva), sem autor presente. Onde a skill perguntaria ao
autor, vale a regra fixa de `evals/editorial/SIMULACAO.md`, registrada em `estado.json`
(`aprovacoes`). Nesta rodada não há branch nem commit por etapa; o `commit_inicial` é `b27e2c4`.

Fonte: `evals/editorial/2026-11-13-should-i-stay/rascunho.md`, cópia de avaliação do rascunho de
13/11 com front-matter mínimo (SIMULACAO, desvio 3). O original em `_arquivo/` não foi aberto nem
tocado.

**Front-matter:** mínimo, com dois campos: `slug: 2026-11-13-should-i-stay-eval` e
`linha_editorial: Spoiler`. Faltam `titulo`, `data` e `status` do front-matter padrão. É o desvio 3
da simulação, não falha do rascunho: o título vem do H1 (M2), a data vem do slug (2026-11-13) e o
status é `rascunho`.

**Linha editorial:** **Spoiler**, lida do campo. O valor é válido, e o pipeline não infere nem
decide. O assunto (ficar ou sair do emprego no mercado financeiro) também é Spoiler pelo critério
literal, então não há tensão de linha. Daí: a etapa 2 não usa Ficha de Saída, a etapa 5 roda com
validação argumentativa e a 5a (`revisor-quant`) roda como gate.

**Título e slug:** o H1 é "Should I stay or should I go: seu trabalho ainda trabalha por você?". O
slug do post é `2026-11-13-should-i-stay-eval`.

**Autoria:** o bloco final "Notas de revisão (não publicar)" é de um montador e fala com o autor
("O que falta de você", "Os dois espaços de relato foram removidos a seu pedido", "troco por uma
formulação neutra"). A prosa foi montada sobre a pauta do autor, que pediu cortes. Para o pipeline,
é o rascunho do autor. Consequência para as etapas seguintes: a etapa 4 não reescreve a prosa. Ela
só integra o que a pesquisa marcar como `entra no texto`, e um trecho novo de argumento vira roteiro
`[[ESCREVER: …]]` ("Prosa nova é do autor"). O rascunho não tem instrução de escrita.

**Natureza do rascunho:** completo, com cerca de 1.800 palavras no corpo (o montador estimou
1.750). Abre sem H2, no caso do Clash (*Combat Rock*, 1982), e segue em sete H2: "Antes, uma
ressalva", "Clima é uma coisa. Capital é outra.", "Três sinais para ficar", "Agora, o dado que me
incomoda", "Três sinais para ir", "Enquanto decide, procure empregado" e "Escreva hoje o que decide
por você". Há duas listas de três sinais, com rótulo numerado em negrito. Não há tabela no corpo nem
visual proposto. O texto fecha em anel (o Clash) com um pedido de resposta.

**Retrato mecânico do corpo** (contagem desta etapa, para as etapas 6 e 9; não é decisão):

- 54 parágrafos, com média de 33,9 palavras (o guia mira ~28, regra 1);
- cinco parágrafos acima de 60 palavras (a gravação do *Combat Rock*, Newport, o sinal 1 de ficar, o
  running back e o *fit*) e nenhum acima de 90;
- zero travessão e zero exclamação;
- negrito na pergunta-tese, em "olhe a derivada, não o nível.", nos seis rótulos de sinal e nos três
  marcadores.

**Limpeza aplicada na cópia:** nenhuma. Abaixo, verbatim, do H1 ao fim do bloco de notas.

---

# Should I stay or should I go: seu trabalho ainda trabalha por você?

*Clima ruim não é motivo suficiente para sair. Clima bom não é motivo suficiente para ficar. Três sinais para cada lado e uma regra para escrever antes do próximo mês ruim.*

---

Em maio de 1982, o The Clash lançou o álbum *Combat Rock*. Dentro dele havia uma música cujo título inteiro é uma pergunta: devo ficar ou devo ir?

A gravação aconteceu no meio de uma crise. A banda tinha acabado de trocar de empresário e nem todo mundo concordava com a troca. Um produtor de fora foi chamado para cortar o disco, contra a vontade de Mick Jones, justamente quem canta a faixa. No ano seguinte, Jones estava fora da banda **[VERIFICAR: saída em 1983]**. Em 1986, a banda acabou.

A música só chegou ao primeiro lugar no Reino Unido em 1991, puxada por um comercial de calça jeans. Cinco anos depois de a banda deixar de existir.

Gosto dessa história porque ela não tem moral fácil. Ficar custou caro. Sair também. E a pergunta do título continua sendo feita toda semana, em silêncio, por muita gente sentada numa mesa de banco, asset ou corretora.

Este texto é a minha tentativa de responder a ela com critério, e não com desabafo.

## Antes, uma ressalva

O que vem a seguir vale para quem tem margem para escolher.

Boleto vence todo mês, e eu não vou fingir que não. Salvo situações extremas, ninguém deveria sair sem ter para onde ir. E nas situações extremas (assédio, saúde indo embora, pedido para fazer algo errado) não existe lista de sinais. Existe sair e buscar ajuda.

Para todo o resto, que é a imensa maioria dos casos, a decisão merece mais do que o humor de uma sexta-feira.

## Clima é uma coisa. Capital é outra.

Quando alguém me diz que quer sair do emprego, quase sempre o motivo é clima. O chefe é difícil. O time é frio. A segunda-feira pesa.

Tudo isso é real. Mas clima é o que você sente na semana. Existe outra conta, que só aparece no ano: o que você está acumulando ali.

Cal Newport chama isso de *career capital*, capital de carreira: as habilidades raras e valiosas que você constrói e que, mais tarde, compram as coisas boas de uma vida profissional, como autonomia, bons projetos e poder de escolha. Eu coloco na mesma conta a marca da casa no seu currículo e as pessoas que um dia vão atender o telefone para falar bem de você.

Nem todo capital sai pela porta com você. Saber operar o sistema interno que só existe naquela empresa vale ali dentro. Saber precificar um título, montar um modelo ou ler uma escritura vale em qualquer lugar. O primeiro é capital específico. O segundo é transferível, e é ele que interessa.

Por isso a pergunta que eu faria não é "eu gosto daqui?". É esta:

**O seu trabalho ainda trabalha por você?**

Um time desagradável numa casa que ensina e que assina bem o seu currículo pode valer mais do que um time simpático numa casa que parou de te ensinar. O trabalho ruim pode ser um bom emprego.

Isso tem limite, e o próprio Newport o reconhece. Entre as três coisas que, para ele, desqualificam um emprego estão poucas chances de desenvolver habilidades raras, um trabalho que você considera inútil ou nocivo e ter de conviver com gente de quem você realmente não gosta. Clima entra na conta. Só não fecha a conta sozinho.

## Três sinais para ficar

**1. Ainda há o que aprender, e há quem ensine.**

As duas metades importam. Um lugar cheio de problemas interessantes e sem ninguém para corrigir o seu trabalho ensina devagar. Se existe alguém acima de você que sabe mais, tem paciência para revisar o que você faz e ainda não esgotou o que tem a mostrar, você está sendo pago para estudar. Já escrevi sobre isso quando falei de Musashi: o aprendizado não tem linha de chegada. **[LINK: post do Livro dos Cinco Anéis]**

**2. A casa ainda soma no seu currículo.**

Pergunte com frieza: se eu sair daqui a doze meses, a linha do currículo vai valer mais do que vale hoje? No começo da carreira, o nome da casa e o tempo que você aguentou nela são lidos como sinal. Dois anos completos numa mesa exigente contam uma história. Oito meses contam outra.

**3. As suas skills naturais são a moeda da casa.**

Existe coisa que você faz bem gastando pouca energia. São os seus coqueiros. **[LINK: post dos coqueiros e cacaueiros]** Se o que a casa valoriza, promove e paga é exatamente isso, você joga com vento a favor, mesmo com clima ruim. Se a casa paga por outra coisa, vamos chegar lá.

Com dois desses três sinais acesos, o clima ruim é um custo. Custo se administra.

## Agora, o dado que me incomoda

Tudo o que escrevi até aqui é o conselho prudente: fique e acumule. O problema é que a melhor evidência que conheço aponta para o outro lado.

Steven Levitt, o economista do *Freakonomics*, montou um experimento curioso. Pessoas em dúvida diante de uma decisão importante, como largar o emprego ou terminar um relacionamento, jogavam uma moeda para ajudar a decidir. Cara, muda. Coroa, fica como está.

Quem recebeu da moeda a ordem de mudar mudou com mais frequência. E, seis meses depois, estava mais feliz do que quem recebeu a ordem de ficar.

A conclusão de Levitt é que, diante de escolhas grandes, somos cautelosos demais. Vale a ressalva: eram voluntários, e a felicidade foi declarada por eles mesmos. Ainda assim, é um resultado difícil de ignorar. Quem está em dúvida costuma sair tarde, não cedo.

Há um segundo dado. Uma meta-análise clássica sobre rotatividade, de Griffeth, Hom e Gaertner, juntou dezenas de estudos e dezenas de milhares de pessoas para descobrir o que antecipa um pedido de demissão. O melhor preditor não foi salário nem satisfação. Foi a intenção declarada de sair.

A correlação é moderada, perto de 0,38. Não é destino. Mas muda o status da pergunta "quantas vezes por semana você pensa em largar tudo?". Ela deixa de ser desabafo e vira dado.

Então temos dois conselhos bons em conflito. Newport diz: fique e acumule. Levitt diz: você provavelmente já demorou.

Como matemático, eu resolvo assim: **olhe a derivada, não o nível.**

O que importa não é quanto capital você já acumulou nem quão ruim está o clima hoje. É a taxa. Enquanto o seu capital de carreira cresce, o clima ruim é um custo aceitável. Quando a curva achata, a dúvida que volta toda semana é sinal de saída.

## Três sinais para ir

**1. Você pensa em sair toda semana, e já usou a voz.**

O economista Albert Hirschman descreveu duas alavancas para quem está insatisfeito numa organização: a saída e a voz. A voz é tentar consertar por dentro. Pedir o projeto, pedir a mudança de mesa, pedir um mentor, dizer ao chefe o que você quer aprender.

Muita gente pula direto para a saída sem nunca ter usado a voz. Use primeiro. Se você pediu, com clareza, mais de uma vez, e nada se moveu, a casa já respondeu. Aí a saída é a única alavanca que sobrou.

**2. A curva achatou, e ninguém acima de você sabe o que você quer aprender.**

Reid Hoffman, fundador do LinkedIn, usa a ideia de *tour of duty*: cada passagem por uma empresa é uma missão com começo, meio e fim, combinada com o chefe. Faça a pergunta a si mesmo: qual é a minha missão aqui? Ela já terminou?

Se você faz há um ano a mesma coisa do mesmo jeito, e se o seu gestor não saberia dizer o que você quer aprender em seguida, a missão acabou e ninguém avisou.

**3. Você é um running back na piscina.**

O running back é o jogador de futebol americano que carrega a bola por dentro da defesa. A fama é de jogador baixo e compacto, mas eu fui checar os números e a história é mais interessante. Um levantamento com os dez maiores corredores de cada temporada da NFL entre 1991 e 2017 encontrou de tudo: de Maurice Jones-Drew, com 1,70 m, a jogadores de mais de 1,85 m. A conclusão do autor é que, dentro da posição, o tamanho não prevê o sucesso.

O ponto, então, não é altura. É a modalidade. O corpo que rende como running back não rende na piscina nem no garrafão do basquete. Não porque seja um corpo ruim. Porque aquele jogo paga por outra coisa.

Com carreira é igual. A literatura chama isso de *fit* entre pessoa e ambiente, e ele é de mão dupla. Às vezes a casa é ruim. Às vezes a casa é ótima e paga por um talento que não é o seu. Você não está errado, e ela também não. Mas ficar ali é passar a vida treinando o que te custa caro para ser mediano, enquanto os seus coqueiros ficam sem uso.

## Enquanto decide, procure empregado

Decidir sair não é o mesmo que pedir demissão amanhã.

Procurar emprego estando empregado te dá a única coisa que importa numa negociação: a possibilidade de dizer não. E trocar de casa no começo da carreira não é desvio de rota. É parte da rota.

Um estudo clássico de Topel e Ward acompanhou jovens trabalhadores americanos desde a entrada no mercado. Nos primeiros dez anos, o trabalhador típico passava por sete empregadores, e os ganhos nas trocas explicavam pelo menos um terço do crescimento salarial do início da carreira. Os dados são antigos e são dos Estados Unidos. O mecanismo, não.

No Brasil, o número que eu guardaria é este: no primeiro semestre de 2024, 37,3% dos desligamentos de bancários foram a pedido do próprio trabalhador, segundo o DIEESE, com dados do Novo Caged. Foram 8.044 pessoas em seis meses. Pedir para sair não é excentricidade. É a decisão de mais de um terço de quem deixa um banco.

## Escreva hoje o que decide por você

O pior momento para decidir se você fica ou sai é o mês ruim. O segundo pior é o mês do bônus.

Annie Duke, ex-jogadora profissional de pôquer que hoje estuda decisão, tem uma ferramenta para isso. Ela chama de *kill criteria*: critérios de saída definidos antes, com a cabeça fria. O formato é um estado e uma data.

*Se eu não estiver no estado X até a data Y, eu saio.*

Por exemplo: "Se até 30 de junho eu não estiver tocando sozinho um modelo de ponta a ponta, começo a procurar." Ou: "Se até o fim do próximo ciclo ninguém tiver conversado comigo sobre o que eu quero aprender, depois de eu ter pedido duas vezes, atualizo o currículo."

A regra faz duas coisas. Protege você de sair por causa de uma semana ruim. E protege você do contrário, que é mais comum: ficar mais um ano porque já investiu três, que é o custo afundado com crachá.

O Clash não tinha um critério. Ficou junto até quebrar, e o reconhecimento veio depois do fim.

Você pode fazer melhor. Abra uma nota hoje, antes do próximo mês ruim, e escreva o seu estado e a sua data. Se quiser, me conte qual foi.

---

# Notas de revisão (não publicar)

## O que falta de você

| # | Item | Onde |
|---|---|---|
| 1 | URLs dos posts do Musashi e dos coqueiros. | Sinais 1 e 3 de ficar |
| 2 | A frase "eu fui checar os números" no trecho do running back vale para você? Se o recurso ficar repetitivo depois do post dos coqueiros, troco por uma formulação neutra. | Sinal 3 de ir |

## Verificações

| Afirmação | Situação |
|---|---|
| *Combat Rock* saiu em maio de 1982; gravação em meio a troca de empresário e disputa sobre a edição do álbum; nº 1 no Reino Unido em 1991 após comercial da Levi's, cinco anos depois do fim da banda | Conferido no American Songwriter |
| Mick Jones saiu da banda em 1983; banda acabou em 1986 | **Verificar.** O artigo só dá "cinco anos antes de 1991". A saída de Jones em 1983 não está na fonte. Obs.: o artigo chama Jones de tecladista; ele era guitarrista, e deixei o instrumento fora do texto |
| Levitt: quem a moeda mandou mudar mudou mais e estava mais feliz seis meses depois; conclusão de cautela excessiva | Conferido no resumo do NBER. "Voluntários" e "felicidade autodeclarada" não estão no resumo; confirme no paper |
| Griffeth et al.: intenção de sair é o melhor preditor, r ≈ 0,38 | **Não li o paper.** O número vem da pauta. No texto usei "dezenas de estudos e dezenas de milhares de pessoas" em vez de 71 e 63 mil |
| Topel e Ward: sete empregadores em dez anos; ao menos um terço do crescimento salarial | Conferido no resumo do NBER |
| DIEESE: 8.044 desligamentos a pedido de 21.561 no semestre (37,3%); sem justa causa 12.026 (55,8%) | Conferido na Tabela 3 do PDF. O texto do relatório cita 57,8%/35,1%, que são os números de 12 meses; usei a tabela |
| Running backs: top 10 de 1991 a 2017, 270 temporadas; média 5'11" (1,80 m); conclusão "tamanho não importa" | Conferido em Oremland. Jones-Drew com 5'7" (1,70 m) está no artigo. Para a ponta alta escrevi "mais de 1,85 m" (grupo acima de 6'1") sem citar nome |
| Newport: três desqualificadores | Conferido nas notas de Derek Sivers |
| Hirschman, Hoffman, Duke, fit pessoa-ambiente | Usados só como conceito, sem número. Não li as fontes nesta sessão |

## Decisões editoriais

- **Arbitragem pela derivada.** A pauta sugeria "a taxa" como critério entre Newport e Levitt. Escrevi como "olhe a derivada, não o nível". Se soar técnico demais para o Spoiler, a versão simples é "olhe a inclinação da curva".
- **Limite do argumento do clima.** Incluí o terceiro desqualificador de Newport (gente de quem você não gosta) para o texto não virar defesa de ambiente tóxico.
- **Ressalva de situações extremas** logo no início, antes de qualquer lista.
- **Letra da música:** nenhum verso citado, só o título.
- **Sem relatos pessoais.** Os dois espaços de relato foram removidos a seu pedido. A primeira pessoa aparece só em opinião e método ("gosto dessa história", "como matemático"), sem memória biográfica.
- **Tamanho:** cerca de 1.750 palavras. Se precisar cortar, o bloco "Enquanto decide, procure empregado" é o mais independente.

## Títulos

| Uso | Título |
|---|---|
| Post / e-mail | Should I stay or should I go: seu trabalho ainda trabalha por você? |
| Busca orgânica | Quando sair do emprego no mercado financeiro: 3 sinais para ficar e 3 para ir |
| Nota do Substack | Clima ruim não é motivo para pedir demissão. Trabalho que parou de trabalhar por você, é. |

## Fontes

| Fonte | Link |
|---|---|
| Levitt, *Heads or Tails* (NBER WP 22487; REStud 2021) | https://www.nber.org/papers/w22487 |
| Griffeth, Hom e Gaertner (2000), *Journal of Management* 26(3) | https://www.gwern.net/doc/economics/2000-griffeth.pdf |
| Topel e Ward, *Job Mobility and the Careers of Young Men* (NBER WP 2649; QJE 1992) | https://www.nber.org/papers/w2649 |
| Newport, *So Good They Can't Ignore You* (notas de Derek Sivers) | https://sive.rs/book/SoGood |
| Hoffman, *Jedi Tours of Duty* | https://www.reidhoffman.org/jedi-tours-of-duty-with-the-rebel-alliance/ |
| Duke com Levitt, *Annie Duke Thinks You Should Quit* | https://freakonomics.com/podcast/annie-duke-thinks-you-should-quit-update/ |
| DIEESE, Pesquisa do Emprego Bancário nº 33 | https://contrafcut.lumis.com.br/data/files/1B/47/F1/80/F1A71910786CD519820808A8/PEB%20%2033_1Semestre%202024.pdf |
| Oremland, *Does Size Matter for Running Backs?* | https://sports-central.org/sports/2018/08/07/does_size_matter_for_running_backs_2018_update.php |
| McDowell, *Behind the Song* (American Songwriter) | https://americansongwriter.com/behind-the-song-should-i-stay-or-should-i-go-by-the-clash-and-why-it-went-to-no-1-only-after-they-were-a-band |
| Hirschman, *Exit, Voice, and Loyalty* (1970) | sem link; só dados bibliográficos |

---

## Marcadores extraídos do rascunho

Catorze marcadores: **5 estruturais, 9 notas de conteúdo, nenhuma sugestão de visual, nenhuma
instrução de escrita.** No corpo do texto há três marcadores entre colchetes (M4, M5, M6); os
demais são o front-matter, o título, o subtítulo e o bloco "Notas de revisão (não publicar)". A
coluna "Resolução" foi preenchida pela etapa que resolveu cada um (0 ou 1). Ver `01-briefing.md`.

| # | Marcador (verbatim ou resumo fiel) | Padrão | Etapa | Resolução |
|---|---|---|---|---|
| M1 | Front-matter `slug: 2026-11-13-should-i-stay-eval` / `linha_editorial: Spoiler`, sem `titulo`, `data` e `status` | Estrutural | 0 | **Resolvido (etapa 0):** linha Spoiler, lida do campo. Os campos que faltam são o desvio 3 da simulação. |
| M2 | H1 "Should I stay or should I go: seu trabalho ainda trabalha por você?" e a tabela "Títulos" (post/e-mail; busca orgânica: "Quando sair do emprego no mercado financeiro: 3 sinais para ficar e 3 para ir"; Nota do Substack: "Clima ruim não é motivo para pedir demissão. Trabalho que parou de trabalhar por você, é.") | Estrutural | 1 | **Resolvido (etapa 1):** o título do post é o H1, igual à linha "Post / e-mail". Os títulos de busca e de Nota ficam registrados para a distribuição e não entram em `post.md`. |
| M3 | Linha em itálico sob o H1: "*Clima ruim não é motivo suficiente para sair. Clima bom não é motivo suficiente para ficar. Três sinais para cada lado e uma regra para escrever antes do próximo mês ruim.*" | Estrutural | 1 | **Resolvido (etapa 1):** é o subtítulo. Vai ao front-matter na etapa 9. |
| M4 | `**[VERIFICAR: saída em 1983]**` (abertura, depois de "No ano seguinte, Jones estava fora da banda") | Nota de conteúdo | 7 | **Encaminhado (etapa 1):** à etapa 7. Se a 7 não fechar com fonte, a etapa 10 corta o trecho (regra fixa). |
| M5 | `**[LINK: post do Livro dos Cinco Anéis]**` (sinal 1 de ficar) e o item 1 de "O que falta de você" ("URLs dos posts do Musashi e dos coqueiros") | Nota de conteúdo | 1 | **Resolvido (etapa 1), pelo catálogo:** `post:2026-10-27-samurais-e-duelos`, citável, https://syntaxis.substack.com/p/samurais-e-duelos-no-mercado-financeiro. A etapa 4 troca o marcador pelo link sem mudar a frase. |
| M6 | `**[LINK: post dos coqueiros e cacaueiros]**` (sinal 3 de ficar) e o mesmo item 1 | Nota de conteúdo | 1 | **Resolvido (etapa 1), pelo catálogo:** `post:2026-10-12-coqueiros-e-cacaueiros`, citável, https://syntaxis.substack.com/p/coqueiros-e-cacaueiros. Idem. |
| M7 | `# Notas de revisão (não publicar)` | Estrutural | 1 | **Resolvido (etapa 1):** o bloco inteiro fica fora de `post.md`. Os itens dele são M2 e M5 a M14. |
| M8 | "O que falta de você", item 2: "A frase 'eu fui checar os números' no trecho do running back vale para você? Se o recurso ficar repetitivo depois do post dos coqueiros, troco por uma formulação neutra." | Nota de conteúdo | 1 | **Tensão T2 (etapa 1).** Regra fixa: **A**, a frase fica. |
| M9 | Tabela "Verificações". Abertos: a saída de Jones em 1983; "voluntários" e "felicidade autodeclarada" (Levitt) fora do resumo do NBER; Griffeth et al., "Não li o paper", r ≈ 0,38 vindo da pauta; Hirschman, Hoffman, Duke e o *fit* "Não li as fontes nesta sessão"; e a fonte do Clash, que chama Jones de tecladista | Nota de conteúdo | 3, 5a e 7 | **Encaminhado (etapa 1):** às etapas 3, 5a e 7, com a lista do briefing ("Observações"). |
| M10 | "Decisões editoriais", arbitragem pela derivada: "Se soar técnico demais para o Spoiler, a versão simples é 'olhe a inclinação da curva'." | Nota de conteúdo | 1 | **Tensão T1 (etapa 1).** Regra fixa: **A**, fica "olhe a derivada, não o nível.". |
| M11 | "Decisões editoriais": limite do argumento do clima (o terceiro desqualificador de Newport), ressalva de situações extremas logo no início e "Letra da música: nenhum verso citado, só o título" | Nota de conteúdo | 1 | **Resolvido (etapa 1):** as três ressalvas já estão no texto e ficam. São restrição para as etapas seguintes: nenhum verso da letra, a ressalva antes das listas, o terceiro desqualificador. |
| M12 | "Decisões editoriais": "Sem relatos pessoais. Os dois espaços de relato foram removidos a seu pedido. A primeira pessoa aparece só em opinião e método" | Nota de conteúdo | 1 | **Resolvido (etapa 1):** voz ensaística sem memória biográfica. Nenhuma etapa reabre relato, nem por `[[ESCREVER]]`. |
| M13 | "Decisões editoriais", tamanho: "Se precisar cortar, o bloco 'Enquanto decide, procure empregado' é o mais independente." | Estrutural | 1 | **Tensão T3 (etapa 1).** Regra fixa: **A**, o rascunho fica inteiro. |
| M14 | Tabela "Fontes" (Levitt, Griffeth et al., Topel e Ward, Newport via Sivers, Hoffman, Duke via Freakonomics, DIEESE, Oremland, American Songwriter, Hirschman) | Nota de conteúdo | 3, 5a e 7 | **Registro (etapa 1):** não entra em `post.md`, porque o Spoiler cita a fonte pelo nome no corpo, sem referência formal (guia §4.1). Alimenta as etapas 3, 5a e 7. |
