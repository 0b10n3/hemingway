# Etapa 2 — Estrutura

`linha_editorial: Spoiler`, então não há Ficha de Saída (ela é exclusiva de "Notas de um
Professor", `docs/BACKWARDS_DESIGN.md` §2). Esta etapa documenta e confirma a estrutura que o
rascunho já traz. O pipeline não reordena argumento por conta própria.

## Subtítulos e o que cada seção prova

| Seção | O que prova |
|---|---|
| Abertura (sem subtítulo): fim de ano, avaliação, cobrança sem alinhamento; *Zen of Python* | A frustração da avaliação nasce de expectativa implícita. Planta a metáfora (explícito × implícito) e a promessa: "um plano de desenvolvimento para a carreira. Sem depender do seu chefe." |
| "O que é (deveria ser) um PDI?" | Define o PDI pelo que ele faz (mapeia competências para metas de carreira com prazo), com quatro exemplos de competência. Dá os três atributos que o resto do texto usa: individual, alinhado ao objetivo, com prazo. Fecha com pergunta ao leitor e pedido de comentário. |
| "Ter ou não ter, não pode ser uma questão" | A falta de PDI é um sinal, e o texto mostra três situações. (1) Equipe sem demanda de desenvolvimento, com o líder com medo de ser substituído. (2) Área que a empresa não pretende expandir: a equipe de backoffice, o rateio de custos, o platô hierárquico e o coordenador sem incentivo (Maner e Mead; chefes ameaçados). (3) Empresa que vai bem, mas com PDI sem conversa (Sólides, Gallup), PDI genérico e a rotina que engole o prazo. Daí sai a virada "Tome sua carreira nas próprias mãos". |
| "Ação e realismo" | Converte o diagnóstico em autoexame com duas atitudes (identificar o cenário, ser realista) e cinco perguntas. Retoma o "sem depender do seu chefe". |
| "Como construir o seu PDI em 5 passos" | Entrega a ferramenta: o PDI como contrato e os quatro pilares (onde está, para onde vai com SMART, mapa, verificação) mais o quinto passo (levar ao líder). Cada passo amarra numa fonte ou numa das três situações. |
| "Explícito é melhor que implícito" | Fecha o anel com o *Zen of Python*: o PDI torna explícito o que se espera de você e até quando. CTA para o Skill Check. |

## Arco narrativo (versão completa: post longo, com mais de cinco fontes)

- **Gancho:** a avaliação de fim de ano e a cobrança que não foi combinada.
- **Contexto:** o *Zen of Python* e a definição do PDI.
- **Ação crescente:** as três situações em que o PDI falta.
- **Conflito / clímax:** o coordenador que não tem incentivo para desenvolver ninguém (platô,
  Maner e Mead) e a virada para "tome sua carreira nas próprias mãos".
- **Resolução:** o autoexame ("Ação e realismo") e os 5 passos.
- **Fechamento (ensaístico, com CTA):** de volta ao *Zen of Python* e ao Skill Check.

As três situações e os cinco passos são casos numerados prescritivos (§5, movimento 4: "hoje a
numeração aparece como passos ou sinais prescritivos"). Estão no rascunho do autor.

## Confirmação dos três pilares

- **Dado:** Sólides/Offerwise (PDI 65% → 71%; feedback estruturado 54% → 44%) e Gallup (36% → 31%)
  na situação 3. Maner e Mead e a pesquisa sobre chefes ameaçados na situação 2. Doran e a pesquisa
  sobre metas nos passos 2, 4 e 5.
- **Narrativa:** a equipe de backoffice imaginada (o exercício de reflexão) e o coordenador sem
  perspectiva. Não há relato pessoal além do "você, assim como eu" da abertura, e o pipeline não
  inventa nenhum.
- **Visual:** `graf-01` (abaixo), na situação 3.

Cada pilar aparece em pelo menos uma seção.

## Visuais: onde e por quê

**`graf-01`: PDI × feedback estruturado, 2025 → 2026 (Sólides/Offerwise).** É um gráfico de
inclinação com duas linhas: o PDI sobe de 65% para 71% e o feedback estruturado cai de 54% para
44%. A distância entre as linhas abre de 11 para 27 pontos. Pelo critério da etapa 2:

1. Há série numérica real? **Sim:** dois pontos por série, da mesma pesquisa, em anos consecutivos.
   **→ `graf-01`.**
2. Diagrama perde porque há métrica real.
3. Infográfico perde porque uma peça isolada carrega a síntese.

Posição: logo depois de "No mesmo período, a fatia com processo estruturado de feedback caiu de
54% para 44%." O leitor vê a tesoura abrir antes de "A conta é simples." O gráfico não afirma o
"27 de cada 100" (ver a observação da conta no briefing). Ele mostra as duas séries, e a leitura da
distância fica com a prosa, depois da etapa 5a.

### Considerados e descartados

- **Diagrama das três situações.** Seria `diag` pelo critério 2, mas cada situação já é um bloco de
  prosa com o próprio caso; o visual repetiria os subtítulos que não existem. Fica em prosa.
- **Gallup (36% → 31%).** É série real, mas tem dois pontos de uma pesquisa de outra população
  (EUA) e não cabe no mesmo eixo da Sólides. Uma frase carrega o dado.
- **Os 5 passos como diagrama de fluxo.** A lista numerada já é o fluxo; o visual repetiria a lista.
- **Matriz SWOT pessoal.** A prosa a descreve em uma frase. Pelo critério 4, não vira peça.

## O que fica de fora

- **Reordenação de argumento:** nenhuma. A sequência já entrega o arco completo.
- **Relato pessoal novo:** nenhum. O pipeline não inventa memória.
- **Lista de referências no fim do post:** não entra. O Spoiler cita a fonte no corpo, e a forma
  dessa citação é a tensão T1 do briefing.

---

## Revisão pós-etapa 5 (2026-12-02): retorno por severidade alta

A crítica (item 1, alta) apontou que as três situações levam todas aos mesmos 5 passos e deixam sem
resposta o caso central: não há vaga acima e a área não cresce. A 5a teve um bloqueante ("Tipicamente",
Maner e Mead e Ishaq et al.). Decisões do autor:

| Item | Decisão do autor | Efeito na estrutura |
|---|---|---|
| Crítica 1: o diagnóstico não muda a receita | **As duas, pelo diagnóstico** | Em "Ação e realismo", as cinco perguntas passam a decidir o destino do PDI. Nas situações 1 e 2 (área de custo, sem vaga acima, líder sem incentivo), o plano mira onde a vaga existe (outra área da mesma empresa ou outra empresa) e, enquanto isso, atribuições novas no cargo atual. Na situação 3 (empresa vai bem, PDI de fachada), os 5 passos valem como estão. O link para o Spoiler anterior (`should-i-stay`) entra no ramo de quem já pensa em sair (regra 11; crítica 12). |
| Crítica 2: o passo 5 leva o plano ao líder ameaçado | **Arrastado pelo item 1** | O passo 5 ganha a ressalva da situação 2: escolher antes quem recebe o plano (mentor, RH ou quem lidera a área de destino). Sai "No pior caso, a conversa mostra em qual das três situações você está.", porque o diagnóstico agora acontece antes, em "Ação e realismo". |
| Crítica 3: a expectativa é de quem? | **Arrastado pelo item 1** | O passo 5 nomeia a parte da empresa no contrato: é na conversa com o líder que ela fica explícita (o que a empresa espera e até quando). O fecho ("Nem para você, nem para o seu chefe") fica como está, porque passa a se apoiar nesse passo. |
| 5a, bloqueante, e crítica 6: "Tipicamente" | **Risco em parte dos líderes** | Ver a resposta registrada em `_revisoes/2026-12-02_…_quant.md`. |
| Crítica 4, 5 e 7 | **Ficam como estão** | Voltam como sugestão na etapa 6, se couber. |
| Redação dos trechos novos | **O pipeline redige** | Etapa 4 (principal + `voz-syntaxis`), só nos três trechos. O autor revisa no gate. |

**Tese revisada (substitui a do briefing para as etapas seguintes):** o desenvolvimento da sua
carreira não pode ficar implícito nem depender do chefe. A falta de um PDI, ou um PDI de fachada,
diz em que situação você está, e a situação decide para onde o plano aponta: para onde a vaga
existe, quando ela não existe na sua equipe, ou para o próprio cargo, quando o problema é o plano.
Em qualquer caso, você escreve o seu.

O `graf-01` não muda.
