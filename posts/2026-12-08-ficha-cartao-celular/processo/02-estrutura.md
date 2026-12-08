# Etapa 2 — Estrutura

`linha_editorial: Spoiler`: sem Ficha de Saída (exclusiva de "Notas de um Professor",
`docs/BACKWARDS_DESIGN.md` §2). Esta etapa documenta e confirma a estrutura que o rascunho já traz.
O pipeline não reordena argumento por conta própria.

## Subtítulos e o que cada seção prova

| Seção | O que prova |
|---|---|
| Abertura (sem subtítulo): o orelhão, o EDESSA, ficha e cartão; a linha telefônica como "investimento" e status nos anos 80 e 90 (IR, fila de anos, mercado paralelo); depois da privatização, item básico | Uma coisa rara e valiosa vira o mínimo quando a tecnologia a torna comum. Daí a ponte: "Algo semelhante acontece… com as competências" e a escada "Calculadora financeira. Excel. Python. IA." Planta a promessa (apostas para 2027 e as skills em que não pôr força) e costura com o Spoiler de 02/12. |
| "Técnico vs. Comportamental" | Define hard skills e soft skills no contexto de finanças quantitativas. Dá o vocabulário que as apostas usam como rótulo e planta a definição que a aposta 3 retoma ("Lembra da definição lá de cima?"). Fecha com a hipótese: com a IA automatizando a execução, as soft skills ganham peso. |
| "3 skills para investir em 2027" | Primeiro a concessão (regra 9): a IA não está nas apostas porque já é o mínimo (PwC 56%; "virando o que a linha telefônica virou"). Depois as três apostas, cada uma com argumento, fonte e exercício: (1) base técnica sólida para avaliar o que a IA entrega (Karpathy, CFA/Preece; renda fixa e programação); (2) decidir (McKinsey; o júnior perde a escola; GPTW); (3) comunicar (CFA "Mind the Skills Gap" 67% × 49%; escrever). Bônus: criar (o protótipo que sai numa tarde). |
| "3 skills para não investir em 2027" | A ressalva que antecipa a leitura errada (§4.1). (1) Ferramentas da moda (PwC 66%); (2) PowerPoint (CFA/Preece 27% × 16%); (3) automação descartável (WEF, com hedge do autor; Karpathy, "eleva o piso"). Fecha o anel no orelhão e leva ao Skill Check como ponto de partida da aposta 1. Pergunta ao leitor. |
| "Fontes" | Lista de referências, como nos Spoilers de 27/10 e 13/11. |

## Arco narrativo (versão completa: post longo, com mais de cinco fontes)

- **Gancho:** "Você já viu um orelhão?" e a cena do colégio interno.
- **Contexto:** a linha telefônica de investimento a item básico; hard × soft skills.
- **Ação crescente:** "IA. IA. IA." e a concessão de que a IA já é o mínimo.
- **Clímax:** as três apostas, com a aposta 1 como centro (é a que o CTA retoma).
- **Resolução:** as três skills em que não investir, que devolvem à aposta 1 ("Isso nos leva de
  volta à primeira aposta").
- **Fechamento (ensaístico, com CTA):** de volta ao orelhão, Skill Check, pergunta ao leitor.

Apostas e anti-apostas são casos numerados prescritivos (§5, movimento 4). Estão no rascunho.

## Confirmação dos três pilares

- **Dado:** PwC (56%, 66%), CFA (67% × 49%; 27% × 16%), GPTW 2026, WEF 2025; linha telefônica (fila,
  preço no paralelo, IR) e o gráfico de linhas.
- **Narrativa:** o orelhão e as ligações de quinta-feira; a confissão do autor sobre programar "do
  jeito que eu aprendi"; o leitor que alinhou slide de madrugada.
- **Visual:** `graf-01` (abaixo), na abertura.

Cada pilar aparece em pelo menos uma seção.

## Visuais: onde e por quê

**`graf-01`: linhas telefônicas no Brasil, fixas × móveis, ~1990–2020** (marcador 3 do autor).
Duas séries (fixas e móveis em serviço, em milhões de acessos), anotação em 1998 (privatização do
Sistema Telebras) e no ano em que as móveis passam as fixas. O total, que o autor sugere, fica a
critério da etapa 8: com as móveis dominando a partir de ~2003, a linha do total quase coincide com
a das móveis e pode só poluir. Pelo critério da etapa 2:

1. Há série numérica real? **Sim**, anual, de fonte oficial (Anatel/ITU, a confirmar na etapa 3).
   **→ `graf-01`.**
2. Diagrama perde porque há métrica real.
3. Infográfico perde porque uma peça isolada carrega a síntese.

Posição: depois de "…no mercado paralelo o preço podia chegar a alguns milhares de dólares", onde o
autor pôs o marcador, antes de "Ter uma linha telefônica saiu do status de quase investimento para
item comum". O gráfico mostra a virada que a frase seguinte afirma.

Se a etapa 3 não achar série anual confiável para o período inteiro, o gráfico cai para o período
que a fonte cobre, e o título diz isso. Dado sem fonte não entra (vira `[VERIFICAR]`).

### Considerados e descartados

- **Foto do orelhão** (marcador 2): não é peça deste pipeline; tensão T1 no gate.
- **Diagrama hard × soft skills:** a seção já define os dois em prosa; o visual repetiria a
  definição. Fica em prosa.
- **Gráfico 67% × 49% (CFA) ou 27% × 16% (CFA/Preece):** são pares soltos de pesquisas diferentes;
  uma frase carrega cada um. Uma barra de dois valores é decoração (tecnicas-narrativas, "só visual").
- **Linha do tempo calculadora → Excel → Python → IA:** sem métrica; seria `diag`. A escada já está
  no subtítulo e numa linha da abertura; a figura repetiria o texto. Fica em prosa.
- **Tabela de apostas × anti-apostas:** o texto não tem tabela; resumir em tabela é acréscimo do
  pipeline, não do autor.

## O que fica de fora

- **Reordenação de argumento:** nenhuma. A sequência já entrega o arco completo.
- **As notas de edição entre parênteses na seção Fontes** (marcadores 5 a 7) saem do texto na
  consolidação; o conteúdo delas vai para as etapas 3 e 7.

## Retorno pós-etapa 5 (2026-12-08)

Crítica 1 (alta) e o bloqueante da 5a apontaram a mesma premissa: "usar a IA está virando o mínimo"
afirmado contra o dado do próprio texto (PwC, 25% → 56%). **Decisão do autor: é aposta.** A estrutura
não muda de ordem. Muda a função da concessão em "3 skills para investir em 2027": ela passa a
conceder o argumento do outro lado (a IA paga prêmio hoje, e ele subiu) e a apoiar a aposta no
mecanismo da escassez, o mesmo da linha telefônica. O fecho fica no condicional da aposta. O trecho
é redigido pelo pipeline a partir do texto do autor, a pedido dele (`04-draft-v2.md`, nota 1).
