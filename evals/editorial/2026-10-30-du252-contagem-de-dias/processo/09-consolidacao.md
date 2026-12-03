# Etapa 9: Consolidação (e etapa 10 simulada)

**Rodada de avaliação** (Fase E, retrospectiva), sem autor: decisões pela regra fixa de
`evals/editorial/SIMULACAO.md`. Executor: `revisao-editorial` (instrução em
`.claude/agents/revisao-editorial.md`). Base: corpo de `processo/04-draft-v1.md` (L25 a L263).
Entregável: `post.md`. Sem `graficos.md`/`diagramas.md` (etapa 8 fora, desvio 2). Etapa 9a não roda.

## O que mudou desde a etapa 7

### Laudo da etapa 5 (`05-critica.md`): 0 aplicado

Regra fixa: nenhum item aceito. O rascunho fica como está.

### Laudo da etapa 6 (`06-revisao.md`): 29 aplicados, 3 fora

- **`norma` (9 de 9):** 1 (aspas curvas na prosa, nos títulos, no subtítulo e em "Para ir além";
  retas só em código), 4 ("preço unitário (PU)"), 7 ("taxa DI (de Depósito Interfinanceiro)"), 12
  (ANBIMA por extenso na nota de rigor), 13 ("Resolução nº 4.880/2020 do CMN (Conselho Monetário
  Nacional)"), 21 ("Sem a lista de feriados, `numpy.busday_count` tira só sábado e domingo."), 22
  (*stack*), 23 (*Treasuries*), 31 ("chegar à sua mesa").
- **`linha` com ★ (20 de 20):** 2, 3, 5, 8, 9, 10, 11, 14, 16, 17, 18, 19, 20, 24, 25, 26, 27, 28,
  29, 30. Sete delas (9, 14, 16, 19, 24, 26, 28) são só quebra de parágrafo, sem palavra mudada.
- **Fora (`linha` sem ★):** 6 (antítese de abertura da seção do DI), 15 ("no resto do país"), 32
  (travessão nos rótulos de "Para ir além").

### Laudo da etapa 7 (`07-verificacao.md`): 2 aplicados

Os dois únicos itens com "Erro? Sim", ambos de fonte, copiados da "Lista consolidada":

1. Item 31: comentário do Caminho B → `# Feriados bancários nacionais de 2026, conforme o calendário
   ANBIMA (feriados nacionais + Carnaval e Corpus Christi da Resolução CMN 4.880/2020)`.
2. Item 23: "Para ir além" → Ofício Circular 034/2025-VPC, com o link novo. As aspas do rótulo
   ficaram curvas (norma 1) e o travessão ficou (item 32 da etapa 6 sem ★).

Precisões opcionais (itens 10, 26, 32) não entram: não são erro.

### Aplicação, sem prosa

- Frontmatter dos entregáveis: `titulo` (decidido na etapa 1), `subtitulo` (o do autor, com aspas
  curvas), `slug`, `data`, `linha_editorial`, `tags`, `status: aprovado`. O H1 e a linha em itálico
  do subtítulo saíram do corpo (estão no frontmatter).
- Aviso legal: já estava no fim do rascunho, verbatim de `docs/AVISO_LEGAL.md`; o separador
  passou de `---` para `* * *`.
- Prosa nova: nenhuma. Nenhuma correção pediu glosa ou transição; nenhum `[[ESCREVER]]` novo.

## Coerência entre os laudos

- O item 21 (norma) reescreve a frase que a intervenção 6 da etapa 4 já tinha ajustado; o conteúdo
  é o que a etapa 7 confirmou (item 26). Sem conflito.
- O item 25 (DC/360, DU/252 em maiúscula) mexe só na notação; a etapa 7 (itens 33 e 36) confirma o
  conteúdo da tabela da B3, que não muda.
- O item 15 da etapa 6 (sem ★) mandou "no resto do país" à etapa 7; o item 19 dela confirma o fato
  do parágrafo e não aponta erro na expressão. Fica como o autor escreveu.
- Nenhum número mudou na etapa 7 ("Nenhum erro de número, conta ou fórmula"), então nenhuma frase
  revisada na etapa 6 quebrou.

## Checklist do agente

- **Voz (§9, itens de julgamento):** voz única (ensaística em registro técnico). Negrito em
  termo-chave e frase-tese (itens 3 e 30); itálico em estrangeirismo; aspas curvas. Abre em caso
  (a LTN) e não fecha voltando a ela (regra 10): lacuna já registrada na etapa 5, não aceita. Glosa
  na primeira ocorrência: LTN, DI, PU, ANBIMA e CMN agora glosados; CDB, Selic e NTN-F seguem sem
  glosa (não há laudo pedindo; glosa nova voltaria à etapa 4). Antítese: o checador não acusa mais
  de uma por seção depois do item 8.
- **Antipadrões:** o fecho-síntese de fórmula ("Se fosse para levar uma única ideia deste texto")
  saiu pelo item 30. Nada mais na lista de `voz-syntaxis/references/antipadroes.md` que os laudos
  não tenham tratado.
- **Achado enterrado:** não. O insight mais forte está no gancho e no subtítulo (etapa 5, visão
  geral).
- **Notas de um Professor:** a Ficha de Saída está em `02-estrutura.md`; a competência *calcular*
  é entregue (fórmulas, CDB, Caminhos A e B), a *identificar* fica no checklist das quatro
  perguntas, sem exercício (etapa 5, não aceita). Dois lados do balcão: observação da etapa 7 (item
  38), não bloqueante. Bibliografia: 7 itens, nenhum livro, fora da §5.7; a tensão foi decidida na
  etapa 1 pela regra fixa (manter os sete). Divergência numérica sem correção: nenhuma (a rodada não
  grava `_revisoes/`; o anexo da etapa 7 registra os cálculos e todos batem).

## `scripts/checar_post.py` depois da etapa 9

```
BLOQUEANTE  marcador do processo no texto: [[ESCREVER: abertura, depois de "O problema do professor…
BLOQUEANTE  placeholder sem bloco de spec: graf-01
BLOQUEANTE  placeholder sem bloco de spec: graf-02
aviso       exclamação no corpo: 2 (regra 6)
```

O aviso de exclamação é falso positivo: são os dois `!` da URL de Garcia em "Para ir além"
(achado de processo já anotado em `SIMULACAO.md`). Nenhum aviso de parágrafo, travessão, rótulo de
H2 ou antítese.

## Etapa 10 simulada

Regra fixa: aprovar só com zero bloqueante; cada marcador se resolve cortando o trecho. Os dois
placeholders sem spec não contam (etapa 8 fora, desvio 2).

### Cortes

1. **`[[ESCREVER]]` da abertura** (memória do autor, depois de "O problema do professor é que ele
   esquece que foi aluno."): cortado o parágrafo inteiro, que era só o marcador. Nenhuma frase do
   autor saiu. Efeito: a abertura passa direto do "O problema do professor…" ao primeiro H2, sem o
   pivô pessoal que a etapa 2 previu (como a etapa 6 já tinha apontado).

### `scripts/checar_post.py` depois dos cortes

```
BLOQUEANTE  placeholder sem bloco de spec: graf-01
BLOQUEANTE  placeholder sem bloco de spec: graf-02
aviso       exclamação no corpo: 2 (regra 6)
colar       graf-01 — alt-text: Dias úteis por ano no calendário ANBIMA, de 2024 a 2028, contra a base de 252
colar       graf-02 — alt-text: CDB de R$ 100 mil a 12% lido em quatro combinações de régua e motor, com o resgate e a diferença de cada uma
```

Zero bloqueante pela regra (os dois restantes são a exceção do desvio 2). **Aprovado.**

### Para o resumo do gate (sem decisão nesta rodada)

- `bizdays`: o texto vale na data do post (30/10/2026); se a publicação passasse de 08/11/2026, a
  Armadilha 4 e as saídas do Caminho A pediriam atualização (etapa 7, itens 28 e 29).
- Inventário visual: `graf-01` e `graf-02`, sem spec (etapa 8 fora).
- Tensões da etapa 1 (título, CTA, bibliografia, ponte de série): decididas pela regra fixa, já em
  `estado.json`.

**Palavras do `post.md`:** 2.462 no corpo, com código (2.302 sem os blocos de código), sem o
frontmatter.
