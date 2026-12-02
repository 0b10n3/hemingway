# Etapa 2 — Estrutura

A estrutura é a do rascunho: o pipeline não reordena nem acrescenta seção. O rascunho não traz Ficha de
Saída, então esta etapa a preenche a partir do próprio texto (citação verbatim quando o campo já está
escrito nele), confere se a sequência entrega a competência de saída e decide os visuais. Nas tensões do
briefing (T1–T5), vale a regra fixa da simulação: o rascunho fica como está.

## Ficha de Saída (`docs/BACKWARDS_DESIGN.md` §2)

| Campo | Preenchimento |
| --- | --- |
| **1. Competência de saída** | *Converter* uma taxa cotada em outra régua (linear ou exponencial; base 252, 360 ou 365; dias úteis ou corridos) para a taxa exponencial base 252, igualando os fatores do mesmo período. *Prever*, antes da conta, qual régua paga mais com o mesmo número cotado num prazo dado: a linear abaixo de um período da taxa, a composta acima dele, com o juro sobre juro pequeno por anos. (Pipeline, a partir das seções "A barriga da curva" e "Três perguntas antes de qualquer taxa".) |
| **2. Teste de transferência** | Taxa nominal × taxa efetiva num contrato de financiamento: "Por que 12% ao ano capitalizados mensalmente viram 12,68% efetivos? E qual dos dois números é o que você de fato paga?" (rascunho, linha 195). O texto não ensina a taxa nominal; o leitor precisa reconhecer nela 1% ao mês (divisão linear da taxa anual) composto mês a mês, (1,01)¹² − 1 = 12,68%. As duas peças estão no texto (regimes e igualdade de fatores). |
| **3. Tese de fundo** | "Capitalização não é lei da natureza. É cláusula." (rascunho, 42 e 193). Família da tese-mãe da série: o que decide é o contrato, não o número da tela (na debênture, "Há contrato."; aqui, "14% ao ano" sozinho "é a metade de uma cláusula"). |
| **4. Erro-alvo** | "Então o composto rende mais. Sempre. E começa a trabalhar desde o primeiro dia." (rascunho, 38). Gente competente acredita nas duas metades: a "bola de neve" desde o dia 1 é o jeito corrente de ensinar juro composto. |
| **5. Ferramenta prática** | A igualdade de fatores (1 + i₂₅₂)^(du/252) = 1 + i₃₆₀ · dc/360; as quatro contas de planilha; as três perguntas (regime, base, dias). Exemplo resolvido: 91 dc / 63 du a 14% linear base 360 → 14,92% exponencial 252. (Rascunho, 158–187.) |
| **6. Âncora de autoridade** | Circular BCB nº 2.761/1997 e a nota de Márcio Garcia (PUC-Rio, 1997) para a virada de 1998; B3 (FRC/DDI de cupom cambial, linear 360); Resolução CMN nº 5.171/2024, art. 6º; ANBIMA (metodologia da ETTJ, base 252); Assaf Neto como livro-texto. O bloco central (a barriga) se apoia na própria matemática (convexidade, desigualdade de Bernoulli) e em cálculo próprio declarado. |
| **7. Os dois lados do balcão** | Quem aplica × quem toma: "a régua linear paga mais a quem aplica e cobra mais de quem toma sempre que o prazo é menor que o período da taxa" (128). Do lado de quem cota e regula: a curva inteira precisa não se contradizer entre prazos ("Para quem cota juros para muitos prazos ao mesmo tempo", 84; o regulador em 1998). Distribuidor: não tratado; nenhuma das três condições do §4.3 se verifica, então omitir é correto. |
| **8. Ponte de série** | Vem de: LCA e debênture, onde o du/252 apareceu sem explicação (rascunho, 14–18). O post de 30/10 sobre DU/252 não é citado (tensão T2, mantido pela regra fixa). Aponta para: o FIDC, que o post da debênture anunciou como próximo ("Então, antes do FIDC", 22; "Agora, sim, o FIDC", 197). |

## Subtítulos, o que cada seção prova, movimento e ato do arco

Arco na versão completa (post longo, várias fontes; `.claude/agents/references/tecnicas-narrativas.md`).

| Seção (H2/H3 do rascunho) | O que prova | Movimento (§3) | Ato do arco |
| --- | --- | --- | --- |
| Título + deck: "A Barriga da Curva" / "Juro simples, composto e contínuo além dos livros" | Nomeia a figura central; o deck traz o assunto, não a tese (T4, mantido). | 0 | — |
| Abertura (sem H2): série, frase do professor, enigma R$ 70 mil × R$ 67.707,83 | Que o mesmo 14% dá dois valores, e que a diferença é de régua, não de arredondamento. Termina na pergunta-âncora. | 1 (modo B) | Gancho |
| "A versão que se aprende cedo" | Enuncia o mito (composto rende mais sempre, desde o primeiro dia) e isola a tese. | 2 | Contexto / conflito posto |
| "Três réguas para o mesmo tempo" + "O prazo quebrado" | Define os três regimes, as fórmulas, r = ln(1 + i), t = du/252 e as duas convenções de prazo quebrado. Fecha com a frase-sinal (§5.3), uma vez: "Até aqui, é o segundo capítulo de qualquer livro de matemática financeira." | 3 (Anatomia) | Contexto |
| "Quem escolhe a régua, e por quê" + "A virada de 1998" + "Onde o linear sobrevive" + "E o contínuo" | Cada régua embute uma hipótese de reinvestimento; a composta é a única consistente entre prazos (1,07² = 1,1449 × 1,14). Quem adotou cada uma e por quê: regulador em 1998, cupom cambial, Treasuries, taxa legal da CMN 5.171, Susep e ANBIMA. | 4 (Lado de Lá, versão matemática financeira: de onde vem a fórmula e que hipótese ela embute) | Ação crescente |
| "A barriga da curva" + `graf-01` | Entre 0 e 1 período, a reta fica acima da curva (a corda de uma curva convexa); com o mesmo número cotado, a linear paga mais. Contraste com o vizinho: CDB prefixado × operação linear base 360. A base acrescenta 14,19%. | 5 (Ponto Cego, por contraste com vizinho nomeado) | Clímax |
| "A bola de neve demora a rolar" + `graf-02` | A segunda metade do erro-alvo: depois do primeiro período, o juro sobre juro é pequeno por anos (R$ 19,60 de R$ 299,60 em dois anos; virada em 10,42 anos a 14%). | 5, segunda metade (derruba a segunda afirmação do mito) | Resolução |
| "Três perguntas antes de qualquer taxa" | A conta que o leitor refaz: igualdade de fatores, exemplo 14% linear 360 → 14,92%, quatro fórmulas de planilha, alerta sobre o calendário. | 8 (Prateleira, versão matemática financeira) | Resolução |
| "Fechamento: o expoente que faltava" | Síntese, tese isolada pela segunda vez, volta a 1998 e ao enigma, teste de transferência, ponte para o FIDC, CTA condicionado. | 9 (+ função do 7, que o modo B não exige) | Fechamento |
| "Para continuar aprendendo" | Quatro itens, três livros, cada um anotado pela função; leis citadas no corpo, não na lista (§5.7 cumprido). | 10 | Fechamento |

Movimento 6 (materialidade) não entra: o tema é conceitual e nenhum número de escala mudaria o argumento.
H2 a cada ~300 palavras (cerca de 2.400 no corpo), dentro da faixa da regra 5. Único H2 fora da regra 5:
"Fechamento:" (etapa 6, ver briefing).

## Verificação: a estrutura entrega a competência de saída?

- *Prever qual régua paga mais*: "A barriga da curva" (abaixo de um período) e "A bola de neve demora a
  rolar" (acima) cobrem os dois lados, cada um com um gráfico. ✓
- *Converter para exponencial 252*: "Três réguas" dá as fórmulas e o t = du/252; "Três perguntas" dá a
  igualdade de fatores, um exemplo resolvido e a planilha. ✓
- A tese aparece isolada no mito e no fecho (§5.4). ✓ Os dois lados do balcão aparecem (128, 84). ✓ O
  ponto cego se estabelece por contraste com um vizinho nomeado (130). ✓

**Conclusão:** a sequência produz a competência do campo 1, na ordem definição → hipótese → barriga → bola
de neve → conversão. Ressalva para a etapa 5, sem mudança de estrutura: o teste de transferência (campo 2)
pede que o leitor reconheça sozinho a divisão linear da taxa nominal. O texto dá as peças, mas não usa o
nome "taxa nominal" antes do exercício.

## Os três pilares

- **Dado:** R$ 67.707,83 e R$ 2.292,17; R$ 219.800,00 × R$ 217.186,92; Circular 2.761 e o exemplo de Garcia
  (1,42% × 1,82%); Resolução CMN nº 5.171; 14,19%; 14,92%; R$ 19,60 de R$ 299,60; virada em 10,42 anos.
- **Narrativa:** enigma → mito → anatomia → quem escolheu cada régua → barriga → bola de neve → perguntas →
  volta a 1998 e ao enigma.
- **Visual:** `graf-01` (a barriga) e `graf-02` (a bola de neve).

## Onde entra graf-NN / diag-NN / info-NN

| Peça | Onde | Tipo | Por quê (e por que os outros perderam) |
| --- | --- | --- | --- |
| **graf-01** | "A barriga da curva", depois do parágrafo da corda convexa (marcador #8, linha 126) | Linhas: montante × prazo, 0 a 2 anos, três séries | Critério 1: há série numérica (cálculo próprio pelas fórmulas do texto, R$ 1.000 a 14%), e o texto cita os valores (R$ 1.070,00 × R$ 1.067,71; R$ 1.140,00). **diag perde:** o sinal de diagrama é "duas linhas sem métrica real por trás", e aqui a métrica é o ponto: um esquema exageraria a barriga e apagaria o tamanho dela (R$ 2,29 por R$ 1.000). **info perde:** uma peça só. |
| **graf-02** | "A bola de neve demora a rolar", no lugar do embed (#9, linha 148), antes de "A virada…" | Linhas: parcela do juro sobre juro no juro total × prazo, 1 a 30 anos, 6%, 10% e 14% | Critério 1: série numérica (cálculo próprio) com trajetória e ponto de virada (50%) que o parágrafo seguinte lê. **diag perde:** há métrica. **info perde:** uma peça só. A nota da linha 156 é instrução de produção e sai do corpo. |
| — info-NN | — | Não se aplica | Cada gráfico carrega a sua metade do erro-alvo sozinho. Padrão: não tem. |
| — diag (mapa "quem usa qual régua") | "Quem escolhe a régua" | Sem peça | Seria diagrama pelo critério 2 (relação estrutural mercado → régua, sem métrica), mas o rascunho não o pede e a prosa das subseções já carrega o mapa. Acrescentar peça mudaria o rascunho (regra fixa). Fica em prosa. |
| — diag (linha do tempo 1997–1998–2000) | "A virada de 1998" | Sem peça | Três datas em dois parágrafos; a figura não acrescentaria nada. Fica em prosa. |

### Notas para a etapa 8 (fora da medida desta rodada, `SIMULACAO.md` desvio 2)

- **graf-01, escala.** A distância máxima entre a reta e a curva é de R$ 2,29 em t ≈ 0,51 ano. Num eixo de
  R$ 1.000 a R$ 1.323 (a contínua chega a R$ 1.323,13 em dois anos), isso dá menos de 1% da altura: na
  escala verdadeira, a barriga não se vê. A peça precisa torná-la legível sem distorcer, por exemplo com um
  painel da diferença (simples − composto, em R$), positiva até 1 ano e negativa depois. O eixo que não
  começa em zero pede a exceção escrita que o `checar_post.py` cobra. A descrição do rascunho fica como está.
- **graf-01, marca.** Ênfase na barriga (reta × curva composta entre 0 e 1) em `grove.500`; a contínua
  tracejada em `slate`, como contexto; rótulo direto nas três séries.
- **graf-02, dados e marca.** Parcela = [(1 + i)^t − 1 − i·t] / [(1 + i)^t − 1]. Viradas conferidas nesta
  etapa (a etapa 7 recalcula): 10,42 anos a 14%, 14,02 a 10%, 22,39 a 6%. Ênfase em 14% (`grove.500`); 6%
  e 10% em `slate`, com rótulo direto; linha de referência em 50%.
- **graf-02, título.** O rascunho pede "o mesmo título e a mesma fonte" do embed, mas o título não veio no
  arquivo. Fonte: cálculo próprio.

## Notas para as etapas seguintes

1. **Etapa 4.** Nenhuma instrução de escrita no inventário e nenhuma tensão resolvida por trecho novo:
   nenhum `[[ESCREVER]]` previsto. Os marcadores #5 (subtítulo) e #10 (nota do graf-02) saem do corpo; o
   placeholder do embed vira `![Gráfico: …](graf-02)`.
2. **Etapa 7.** Os seis `[VERIFICAR]` do corpo (#6, #7, #11–#14), as notas #18, #19 e #23 e a afirmação
   de série da linha 18 (T2). Conferência rápida nesta etapa, que não substitui a 7: R$ 67.707,83,
   R$ 217.186,92, 15,03%, 13,10%, 14,19%, 14,92%, R$ 19,60 e as viradas batem com as fórmulas do texto.
3. **Etapa 9.** Fórmulas em `$$ … $$`; escapes de exportação; âncora "link" da bibliografia (#15);
   frontmatter com título, subtítulo e data dos marcadores #3–#5.

## O que fica de fora

- As "Notas de processo (não publicar)" inteiras (correções à pesquisa, pendências, visuais, fontes): fora
  do post; servem às etapas 7 e 8.
- Calendário de feriados, convenção das pontas e código: tratados no post de 30/10; aqui só a linha
  `DIATRABALHOTOTAL` da planilha, como no rascunho.
- Taxa nominal × efetiva: fica como exercício (campo 2), sem seção.
- Cupom cambial em profundidade, materialidade de mercado e o próprio FIDC (anunciado como próximo).
- Peças visuais além das duas do rascunho (ver tabela acima).
