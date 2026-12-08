# Etapa 9: Consolidação

Subagente `revisao-editorial`, 2026-12-08. Base: corpo e Fontes de `processo/04-draft-v2.md`
(L23 a L202). Decisões aplicadas: as do autor em `estado.json` (`aprovacoes`), sobre
`06-revisao.md` e `07-verificacao.md`. Nenhuma prosa nova; nenhum `[[ESCREVER]]` foi necessário.
Saída: `post.md` (raiz do slug).

**Resumo:** 33 decisões aplicadas (9 `norma`, 19 `linha` ★, 5 correções técnicas: C1, C2, C3, C4,
C6). Fora: 13 `linha` sem ★ e C5. Conflito `linha` ★ × correção técnica na mesma frase: nenhum
(ver "Conflitos e interações").

## Forma do `post.md`

- Frontmatter: `titulo: "Ficha, cartão, celular"`, `subtitulo` = o itálico do rascunho (sem
  formatação interna, *skills* em redondo, como pede a etapa 6), `slug`, `data: 2026-12-08`,
  `linha_editorial: Spoiler`, `tags: [Spoiler, Carreira, Mercado Financeiro, Inteligência
  Artificial]` (padrão dos Spoilers recentes; mesmo conjunto de `2026-10-12-coqueiros-e-cacaueiros`),
  `status: em-revisao`.
- O H1 e o subtítulo em itálico do rascunho saem do corpo e ficam só no frontmatter, como nos
  Spoilers anteriores (o corpo começa em "Você já viu um orelhão?").
- `[IMAGEM: orelhão]` fica como está (T1, decidida no gate).
- `![Gráfico: …](graf-01)` fica como está no draft.
- Aviso legal de `docs/AVISO_LEGAL.md` no fim, depois de `* * *`, em itálico.

## Etapa 6: `norma` (9, todas aplicadas)

| Item | Onde | Aplicado |
|---|---|---|
| G1 | Corpo e títulos | Itálico em *skill(s)*, *hard skills*, *soft skills*, *expert*, *script(s)*, *a priori*. Primeira definição em negrito e itálico (***hard skills***, ***soft skills***). Nos títulos (H2 e H3), itálico: o Substack aceita, há precedente publicado (`should-i-stay`, "### 3. As suas *skills* naturais…"). Também nos textos de C1, C2 e na nota da PwC 2025 nas Fontes (C6), por coerência. Não tocados: subtítulo, títulos de fonte em inglês, URLs, "Skill Check" (produto). |
| G2 | Corpo e Fontes | Aspas curvas em todas as ocorrências listadas (L41, L79, L95, L97, L101, L105, L115, L135, L153, L157, L177, Fontes L201); simples em L41 e L97 (itens 1 e 18). O apóstrofo de "can't" na citação de Karpathy fica. |
| G3 | L127, L139 | "pedir a análise à IA"; "o que pede à IA". |
| 9 | L77 | "É sobre ela que mais lemos…". |
| 10 | L79 | "“AI-first mindset”". |
| 13 | L89 | "Esta é a minha aposta para 2027:" (o item 14 ficou fora, então o 13 entra). |
| 20 | L101 | "pedir: “Seguindo as melhores práticas, …”." |
| 35 | L189 | "Responda a este e-mail". |
| 37 | Fontes | "*McKinsey Quarterly*". |

## Etapa 6: `linha` ★ (19, todas aplicadas por decisão do autor)

| Item | Onde | Aplicado |
|---|---|---|
| 1 | L41 | ‘investimento’ (aspas simples). |
| 5 | L61 | "distinguir dois grandes grupos de competências". |
| 6 | L63 | "necessárias para a execução de uma determinada atividade". |
| 8 | L71 | "as *soft skills* tendem a ganhar peso". |
| 11 | L79 | "Aparece até em descrição de vaga." (sem exclamação). |
| 15 | L89 | "A IA transforma inclusive a forma como interagimos com outras *skills* e o valor delas." |
| 16 | L95 | "O uso de ferramentas de IA barateou muito tarefas que antes levavam dias, semanas ou até meses: automatizar processos, escrever pequenos *scripts* em Python ou macros de Excel." |
| 17 | L97 | "construções feitas por ferramentas de IA". |
| 18 | L97 | "prontas para ir para ‘produção’". |
| 21 | L101 | "duas arquiteturas muito diferentes". |
| 22 | L109 | Parágrafo quebrado antes de "Do lado da programação". |
| 26 | L137 | "O próprio setor reconhece o peso dessa habilidade." A parte opcional (tirar "próprio") não foi aplicada: não é a proposta, é sugestão à parte. |
| 27 | L139 | "Tente explicar para alguém de outra área, em uma página e sem planilha, o que mudou…". |
| 28 | L145 | "Tudo começa por observar…". |
| 30 | L157 | "A ferramenta de hoje pode não passar de alguns meses." |
| 31 | L161 | "Aprenda o suficiente para usar a ferramenta. … e quando erra." |
| 32 | L167 | Parágrafo quebrado antes de "Na minha leitura"; "ela" → "a IA". |
| 33 | L185 | "em pouco tempo, usar IA vai ser tão comum quanto…". |
| 34 | L187 | Parágrafo quebrado antes de "No fim, você recebe um mapa…". |

## Etapa 7: correções técnicas (5 aplicadas)

| ID | Aplicado |
|---|---|
| C1 (opção A) | L85: "A PwC calculou, no relatório deste ano, que vagas que pedem *skills* de IA oferecem em média um prêmio salarial de 62% sobre vagas equivalentes sem essa exigência. No relatório anterior, eram 57%." |
| C2 | L159: "A PwC também mostrou, no relatório de 2025, que as *skills* pedidas…". |
| C3 | L179: "O próprio Karpathy lembra que o *vibe coding*, programar pedindo o código à IA, eleva o piso de todo mundo." |
| C4 | L125: "No Brasil, o relatório de tendências do GPTW para 2026 manteve a resolução de problemas complexos como a habilidade mais valorizada." Sai "no setor financeiro" e sai o `[VERIFICAR]` do corpo. Nas Fontes, o item com `[VERIFICAR]` vira a referência completa: Great Place To Work Brasil, "9 tendências de gestão de pessoas para 2026", com link, atualizado em 9 fev. 2026 (8ª edição). |
| C6 | Fontes: o item único da PwC vira dois, o comunicado de 2026 (62% ante 57%) e o PDF de 2025 (escassez; 66%). Com a opção A, o item de 2025 não leva 56%/25%. |

## Fora, por decisão do autor

- **`linha` sem ★ (13):** 2, 3, 4, 7, 12, 14, 19, 23, 24, 25, 29, 36, 38. O texto fica como no v2
  nesses pontos (ex.: "## Técnico vs. Comportamental", "performáticos", "na mão", "Git" sem glosa,
  "alerta preocupante", "ITU").
- **Item 14** (aposta → "aposto que"): fora; por isso o item 13 entrou.
- **C5 recusada:** "O EDESSA (Educandário Adventista Espírito-Santense)" fica como o autor escreveu.

## Conflitos e interações

Nenhuma `linha` ★ caiu na mesma frase de uma correção C#. Os pontos de contato:

1. **C1 × G1 e G2.** A frase de C1 entrou com *skills* em itálico (G1). Norma sobre a correção, sem
   mudar o sentido técnico. O mesmo em C2 e na nota de 2025 das Fontes (C6).
2. **C1 × item 15, no mesmo bloco da premissa.** Frases distintas. Com o item 15, o "ela" de "o que
   ela entrega" passa a ter "A IA" como antecedente; C1 não mexe nisso.
3. **C1 ao lado de "prêmio de salário".** A frase do autor anterior ("entrega prêmio de salário")
   fica, e C1 diz "prêmio salarial". O item 12 unificaria, mas está fora (sem ★). Fica para o autor
   ver no gate.
4. **C1 traz data relativa** ("no relatório deste ano"). É a redação aprovada; soma-se às datas
   relativas apontadas pela etapa 6 (problema C: "neste ano", McKinsey; "publicada em julho", CFA).

## Checagens do agente

- **Coerência entre etapas:** nenhuma correção de 07 quebrou frase de 06. Com C1, o dado de
  sustentação da premissa passa a ser 62% ante 57%; a moldura de aposta (item 13) continua valendo
  contra o dado mais recente, como o autor já assumiu (07, "Contexto para o autor").
- **Spoiler, 5a:** o único bloqueante do laudo `_revisoes/2026-12-08_2026-12-08-ficha-cartao-celular_quant.md`
  tem resposta do autor registrada ("Resposta do autor (2026-12-08)"). A etapa fecha.
- **Voz e antipadrões (julgamento):** nada novo introduzido; a frase-golpe em série (L83, L87, L89)
  apontada pela etapa 6 segue como estava, sem proposta.
- **Achado enterrado:** nenhum alarme.

## `checar_post.py`

```
BLOQUEANTE  marcador do processo no texto: [IMAGEM: orelhão
BLOQUEANTE  placeholder sem bloco de spec: graf-01
colar       graf-01 — alt-text: linhas fixas e acessos móveis no Brasil, 1990–2020, com a privatização em 1998 e as móveis passando as fixas em 2003
```

Os dois bloqueantes são esperados e não foram contornados: `[IMAGEM: orelhão]` é a tensão T1
(gate), e o bloco do `graf-01` depende do `graficos.md`, escrito em paralelo. Sem avisos. Nenhum
`[VERIFICAR]`, `[FAIXA]`, `[PREENCHER]` ou `[LINK` restante.

## Para o gate (etapa 10)

- T1: foto do orelhão (A ou B).
- `graf-01`: rodar o `checar_post.py` de novo quando o `graficos.md` existir.
- Links da PwC (comunicado 2026 e PDF 2025) e da McKinsey: conferir no navegador (07, tabela de
  links). A nota da escassez no PDF de 2025 não foi reconferida na etapa 7 (busca por "scarcity").
- Pendências da etapa 6 que seguem: "aposta" com dois sentidos (B), datas relativas (C), Copes nas
  Fontes sem âncora no corpo (A; a etapa 7 não viu atribuição falsa).
