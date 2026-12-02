# Etapa 2 — Estrutura

A estrutura é a do rascunho: oito H2 de corpo e "Para ir além", nesta ordem. Esta etapa preenche a
Ficha de Saída a partir do que o rascunho já faz (ele não trouxe Ficha), confere se a sequência
entrega a competência de saída e decide os visuais. Não reordena nada. Rodada de avaliação: as
lacunas de forma que normalmente virariam sugestão ao autor ficam como estão, pela regra fixa de
`evals/editorial/SIMULACAO.md`, e seguem para a etapa 5 como observação.

## Ficha de Saída

Preenchida pelo pipeline com o que está no rascunho; nenhum campo acrescenta conteúdo ao texto.

| Campo | Preenchimento |
| --- | --- |
| **1. Competência de saída** | *Calcular* o fator e o PU de um título em reais na régua DU/252 com motor composto, contando os dias úteis no calendário ANBIMA com as pontas certas (início inclusive, vencimento exclusive, vencimento em feriado levado ao dia útil seguinte), à mão ou em Python. *Identificar*, diante de qualquer taxa cotada, a régua, o motor e o calendário que ela pressupõe, para não ler um número com a régua do outro. |
| **2. Teste de transferência** | O cupom cambial (DDI e FRC), que o texto nomeia e não explica ("Isso merece uma nota só para ele", l. 235): taxa linear, base 360 dias corridos. Com as quatro perguntas e as fórmulas de régua e motor, o leitor deve montar sozinho o fator (1 + i × dc/360) e ver por que, num fim de semana, os dias corridos andam e os dias úteis do DI não. Se não consegue, o texto falhou. |
| **3. Tese de fundo** | "Uma taxa de juros, sozinha, não é informação completa. É um número esperando uma régua." (autor, l. 31), com o fecho "antes de perguntar quanto rende, pergunte em que régua" (l. 241). O rascunho abre um fio de matemática de taxa; não há tese-mãe declarada para ele. |
| **4. Erro-alvo** | Que "12% ao ano, base 252" rende 12% num ano do calendário, porque 252 seria o número de dias úteis do ano; e, no código, que dia útil é dia de semana (`numpy`/`pandas` sem feriado) ou que o calendário da B3 serve para acumular juros. Gente competente acredita: "Quatro armadilhas que já vi em código de gente boa" (l. 148); "muita gente experiente só sabe aplicar no automático" (l. 250). |
| **5. Ferramenta prática** | As quatro perguntas (contagem, regime, calendário, pontas); a tabela das quatro leituras do mesmo 12% e a pergunta inversa (a taxa equivalente em cada régua); o código com `bizdays` (`following` antes de contar) ou com `pandas` e `CustomBusinessDay`, `inclusive="left"`. |
| **6. Âncora de autoridade** | Circular BCB nº 2.761/1997 (a base 252); Resolução CMN nº 4.880/2020 (o que é dia útil); Metodologias ANBIMA de precificação (PU em base 252); Ofício Circular B3 055/2024-PRE (Dia Útil × Dia de Sessão de Negociação no DI1); Lei nº 14.759/2023 (20 de novembro); Garcia (PUC-Rio, 1997). |
| **7. Os dois lados do balcão** | Quem aplica (o investidor do CDB e da LTN, que recebe o fator do contrato) × quem calcula e marca (a mesa e o *back-office*, quem escreve o código da carteira de R$ 100 milhões). O "lado de lá", na versão de matemática financeira (`docs/BACKWARDS_DESIGN.md` §4.2), é a origem da régua: o DI de um dia útil e a Circular de 1997. Distribuidor: não se aplica, nenhuma das três condições do §4.3. |
| **8. Ponte de série** | Vem de: o rascunho não costura (tensão "ponte de série" decidida pela regra fixa: manter). O Notas anterior (debêntures, `posts/2026-10-15-renda-fixa-condicoes-variaveis`) anunciou o FIDC. Aponta para: o cupom cambial, no corpo (l. 235), sem promessa formal no fecho. |

## Verificação: a estrutura entrega a competência de saída?

Arco na versão completa (`.claude/agents/references/tecnicas-narrativas.md`), porque o post é longo
e tem várias fontes.

| Seção (H2 do rascunho) | O que prova | Movimento | Ato do arco |
| --- | --- | --- | --- |
| Abertura, sem H2 (l. 19–27) | "12% ao ano" entrega 11,85% num ano e ninguém errou: 2026 tem 249 dias úteis, a taxa é por 252. | 1 (modo B, com caso datado) | Gancho |
| "12% ao ano" de quê? (l. 29–38) | Uma taxa só vira dinheiro com duas respostas (contagem e capitalização), e o mercado as funde ("São duas."). Tese isolada. | 2 (O Mito) | Contexto |
| A régua e o motor (l. 40–63) | Três réguas, dois motores, a combinação brasileira, Fator e PU, as pontas ("inclusive/exclusive"). | 3 (A Anatomia) | Contexto |
| Por que o relógio para no sábado (l. 65–87) | De onde vem a régua (DI de um dia útil; Circular nº 2.761/1997; 12 × 21) e por que 252 é convenção (Garcia, 1997; dias úteis de 2024 a 2028). Fecha o laço da LTN (l. 87). | 4 (O Lado de Lá: de onde vem a fórmula e que hipótese embute) + 7 curto | Ação crescente |
| Quanto custa a régua errada (l. 89–120) | O mesmo 12% lido em quatro combinações dá de R$ 97 a R$ 218 a mais em R$ 100 mil; ao contrário, quatro taxas pagam o mesmo dinheiro. | 5 (O Ponto Cego, por contraste com vizinhos nomeados: DC/365, DC/360 composto e linear) + 6 (escala de carteira, cálculo próprio) | Clímax |
| ANBIMA ou B3? Duas perguntas diferentes (l. 122–144) | Qual calendário responde a qual pergunta (o juro correu × a bolsa abriu), onde diferem, e quanto custa trocar (22 × 20 dias em dezembro de 2026). | 5 (segundo ponto cego, contraste com o vizinho B3) + 8 (regra prática) | Resolução |
| Na prática: Python sem cair em armadilhas (l. 146–227) | Quatro armadilhas e dois caminhos de código que reproduzem os 40 dias úteis e os R$ 101.815,15. | 8 (A Prateleira: a conta que o leitor refaz com os parâmetros do trabalho) | Resolução |
| Outros relógios (l. 229–237) | O DU/252 é uma escolha entre várias (EUA, cupom cambial, rolagem). | 9 (generalização lateral) + ponte (cupom cambial) | Fechamento |
| Antes de perguntar quanto rende (l. 239–252) | A tese de novo, isolada, e a competência em checklist (as quatro perguntas); CTA. | 9 (A Síntese) | Fechamento |
| Para ir além (l. 256–264) | Onde está a fonte primária de cada afirmação central. | 10 | Fechamento |

**Conclusão:** a sequência produz as duas metades do campo 1. "Calcular": régua e motor → por que
252 → o CDB com 40 dias úteis → o código que reproduz a conta. "Identificar": as quatro leituras do
mesmo 12% → ANBIMA × B3 → outros relógios → as quatro perguntas. O teste de transferência (campo 2)
é alcançável: o rascunho dá a régua Actual/360 e o motor linear (l. 45 e 51), que é o que o cupom
cambial pede. A tese aparece isolada no início (l. 31) e no fim (l. 241) (§5.4). ✓

**Lacunas de forma, mantidas pela regra fixa** (vão à etapa 5 como observação, sem mudança aqui):

1. O subtítulo traz o assunto (três perguntas), não a tese (movimento 0).
2. Não há frase-sinal entre o raso e o profundo (§5.3).
3. O fecho não volta à LTN (regra 10): o laço fecha no meio, na l. 87. Também não há o «Se o texto
   funcionou, você consegue … sozinho» nem exercício (guia §4.2); o cupom cambial do campo 2 seria
   o exercício natural, mas pediria prosa nova (roteiro `[[ESCREVER`).
4. Sem costura de série (regra 11; tensão decidida: manter).
5. Bibliografia fora da §5.7 (tensão decidida: manter).

## Subtítulos

Os H2 do rascunho ficam. Para a etapa 6 (regra 5, sem mudança estrutural): "Na prática: Python sem
cair em armadilhas" abre com prefixo de rótulo; os demais são frase ou figura ("Por que o relógio
para no sábado", "Outros relógios"). "Para ir além" é o título de bibliografia, como "Para continuar
aprendendo" nos posts anteriores.

## Onde entra graf-NN / diag-NN / info-NN

O Substack não renderiza tabela Markdown: as duas tabelas do rascunho viram figura. As duas já são
anunciadas por frase com dois-pontos, como o autor faz ("o calendário continua não colaborando:",
l. 77; "lido com réguas e motores diferentes:", l. 100).

| Peça | Onde | Tipo | Por quê (e por que os outros perderam) |
| --- | --- | --- | --- |
| **graf-01** | Tabela "Ano × Dias úteis no calendário ANBIMA", 2024 a 2028 (l. 79–85), em "Por que o relógio para no sábado" | Tabela-imagem (`go.Table`), linha de 2026 (249) em ênfase | Série numérica real (contagem por ano, do calendário ANBIMA) → graf (critério 1). diag perde: há métrica. info perde: a peça se basta. Barras com linha de referência em 252 foram consideradas e descartadas: trocar a forma do autor é mudança de conteúdo (precedente: `posts/2026-10-15-renda-fixa-condicoes-variaveis`, graf-01 e graf-02). |
| **graf-02** | Tabela do CDB, "Cálculo · Fórmula · Fator · Valor de resgate · Diferença" (l. 102–107), em "Quanto custa a régua errada" | Tabela-imagem (`go.Table`), linha DU/252 (o contratado) em ênfase | Números de cálculo próprio, quatro leituras comparadas → graf (critério 1). diag perde: há métrica. info perde: a peça se basta. Barras só com a coluna "Diferença" descartadas: perderiam a fórmula e o fator, que são o ponto da tabela. |
| — | Lista das quatro taxas equivalentes (l. 113–116) | Sem peça | Já é lista, e o Substack tem lista. |
| — | Régua e motor (l. 42–55) | Sem peça | Seria diag pelo critério 2 (datas → régua → τ → motor → fator), mas é a metáfora central do autor e o texto já a carrega em duas listas curtas; o rascunho não pede figura. Critério 4: fica em prosa. |
| — | ANBIMA × B3 em dezembro de 2026 (l. 139) | Sem peça | Um calendário com 24/12 e 31/12 marcados seria diag; o ponto cabe numa frase com dois números. Dado decorativo enfraquece o texto. |
| — info-NN | — | Não se aplica | Nenhuma síntese exige leitura conjunta de duas peças. Padrão: não tem. |

Placeholders para a etapa 4 (alt-text abaixo de 125 caracteres):

```markdown
![Gráfico: Dias úteis por ano no calendário ANBIMA, de 2024 a 2028, contra a base de 252](graf-01)
![Gráfico: CDB de R$ 100 mil a 12% lido em quatro combinações de régua e motor, com o resgate e a diferença de cada uma](graf-02)
```

Fórmulas em `$$ … $$` e os cinco blocos de código ficam como estão (o Substack tem bloco de código).
Marca: `../../brand/DESIGN.md` v4.1 §10 e `../../brand/tokens/syntaxis.tokens.json` (ênfase em
`grove.500`, contexto em `slate`, sobre Chalk). Etapa 8 fora desta avaliação (SIMULACAO.md, desvio 2).

## Confirmação dos três pilares

- **Dado:** dias úteis de 2024 a 2028 (ANBIMA); Circular nº 2.761/1997 e Garcia (1997); o CDB (40
  dias úteis, fatores, resgates, taxas equivalentes); dezembro de 2026 (22 × 20); `bizdays` 1.0.19 e
  as datas de fim dos calendários; o vencimento de opções de 19/11/2026.
- **Narrativa:** a LTN que entrega 11,85% → de onde vem a régua → quanto custa a régua errada → qual
  calendário → como não errar no código → "pergunte em que régua".
- **Visual:** graf-01 e graf-02.

## O que fica de fora

Do próprio rascunho, mantido: o cupom cambial em detalhe ("merece uma nota só para ele"); os
truncamentos da ANBIMA (a "Nota de rigor" avisa); cupons de NTN-F e NTN-B; Actual/Actual em
detalhe; a rolagem além do exemplo das opções; feriados estaduais e municipais na acumulação.
Do pipeline, não acrescentado: os dois diagramas descartados acima e todo trecho novo que as lacunas
de forma pediriam (exercício, frase-sinal, costura de série).

## Notas para as etapas seguintes

1. **Pesquisa (etapa 3).** O rascunho já traz fonte para quase tudo. A pesquisa confirma, e não
   acrescenta dado que não serve ao argumento (guia §7.1: o autor cortou 1.123 palavras assim).
2. **Draft (etapa 4).**
   - Marcador #4 vira roteiro no mesmo lugar (l. 27), sem redação do pipeline:
     `[[ESCREVER: abertura, depois de "O problema do professor é que ele esquece que foi aluno." · a primeira vez que uma conta sua não bateu com a tela da mesa por causa do calendário (o pivô pessoal da abertura) · sem fato externo: é memória do autor · ~40 a 60 palavras]]`.
     Na simulação ninguém escreve; a regra da etapa 10 corta o trecho.
   - Marcador #5: o texto do CTA entra como parágrafo, verbatim, sem colchete, sem o rótulo "CTA —
     sugestão" e sem o negrito e a citação do marcador (decisão da regra fixa, `01-briefing.md`).
   - As duas tabelas saem; entram os placeholders acima, depois da frase com dois-pontos.
   - Glosa curta, sem roteiro: LTN na l. 19; DDI e FRC na l. 235.
3. **Verificação (etapa 7).** Conferir contra fonte ou recalcular:
   - 249 dias úteis em 2026 e a série 2024–2028 (253, 252, 249, 251, 248) no calendário ANBIMA;
     1,12^(249/252) − 1 = 11,85% e 1,12^(253/252) − 1 = 12,05%.
   - Circular BCB nº 2.761 (junho de 1997, efeito em 1º/1/1998); "12 meses de 21 dias úteis" na
     B3; Garcia, 30/06/1997, 249 dias úteis em 1998.
   - O CDB: 40 dias úteis de 01/10 a 01/12/2026 (feriados de 12/10, 2/11 e 20/11), os quatro
     fatores e resgates, as diferenças, as taxas equivalentes (11,36%, 11,20%, 10,71%) e a escala
     de R$ 100 milhões.
   - Resolução CMN nº 4.880/2020 (lista de dias não úteis); Lei nº 14.759/2023; a B3 abrindo em
     feriados paulistas desde 2022; sem pregão em 24/12 e no último dia útil; as definições do
     Ofício Circular 055/2024-PRE.
   - Dezembro de 2026: 22 dias úteis × 20 pregões e "cerca de R$ 90".
   - Código: `busday_count` = 43 e "R$ 137 acima"; `bizdays` 248/249; versão 1.0.19 e as datas de
     fim dos calendários B3 e ANBIMA; a lista de feriados de 2026 do caminho B e o resultado 40.
   - A tabela do treinamento de DI da B3; o cupom cambial linear em base 360; Treasuries em
     Actual/Actual, corporativos em 30/360, mercado monetário em Actual/360.
   - Vencimento de opções sobre ações de novembro de 2026 antecipado para quinta, 19/11.
   - Os sete links de "Para ir além".
4. **Visuais (etapa 8).** Fora desta avaliação: graf-01 e graf-02 ficam como placeholder sem spec.
