# Etapa 5a — Revisão quantitativa (`revisor-quant`)

Post: `2026-11-13-should-i-stay-eval` · linha Spoiler · texto revisado: `processo/04-draft-v1.md`.
Rodada de avaliação (Fase E, retrospectiva), sem autor: a resposta aos bloqueantes é a da regra fixa de
`evals/editorial/SIMULACAO.md` ("manter como está", registrado). Desvio desta rodada: o laudo fica aqui,
não em `_revisoes/`.

Modo somente leitura. Nenhum trecho do post foi alterado, e nenhum achado traz redação pronta. O foco é
realismo de mercado e rigor teórico/empírico; a ponte argumentativa é da etapa 5 e a conferência de fonte,
da etapa 7.

## Recálculos (números do draft e do laudo da etapa 3)

| Conta | Resultado | Situação |
|---|---|---|
| DIEESE, 1º sem. 2024: 8.044 / 21.561 | 37,31% | Fecha com o "37,3%" do texto |
| DIEESE, 12 meses: 14.757 / 41.992 | 35,14% | Fecha com o 35,1% do relatório (não usado no texto) |
| Griffeth et al., intenção: r = 0,38 (corrigido) → r² | 0,144 (≈ 14% da variância) | O observado é 0,35 → r² ≈ 0,12 |
| Griffeth et al., "pensar em sair": r = 0,24 → r² | 0,058 (≈ 6% da variância) | K = 10, N = 1.964 |
| Levitt, pergunta do emprego, 1º estágio 0,070 (EP 0,031) → F ≈ t² | ≈ 5,1 | Abaixo da regra de bolso de 10 (instrumento fraco) |
| Levitt, efeito 2SLS na felicidade 5,203 (EP 2,313), IC 95% | ≈ [0,67; 9,74] numa escala de 1 a 10 | Muito impreciso |

## Achados

| Trecho citado | Tipo de fragilidade | Severidade | Pergunta dirigida ao autor |
|---|---|---|---|
| "Como matemático, eu resolvo assim: **olhe a derivada, não o nível.** O que importa não é quanto capital você já acumulou nem quão ruim está o clima hoje. É a taxa. […] Quando a curva achata, a dúvida que volta toda semana é sinal de saída." (l. 89-91) | arcabouço teórico | bloqueante | A regra compara a inclinação de hoje com a de ontem, mas a decisão de ficar ou sair, em busca de emprego e em finanças, é de custo de oportunidade: a taxa daqui contra a taxa da melhor alternativa, menos o custo de trocar. Como capital de aprendizado é côncavo em quase todo emprego (a curva achata em toda casa, com o tempo), a regra como está não manda sair de todo lugar depois de alguns anos, e não deixa ficar quem está numa curva que ainda sobe, só que mais devagar do que subiria fora? Onde entra, na frase-tese, a derivada da alternativa? E o nível sai da conta inteiro, ou só a parte transferível (que vai com você em qualquer caso), ficando a específica como custo de sair? |
| "O primeiro é capital específico. O segundo é transferível, e é ele que interessa." (l. 47) | arcabouço teórico | atenção | Na teoria do capital humano (Becker; Lazear, na versão de pesos de habilidades), o capital específico é justamente o que faz o salário de dentro passar o de fora e o que se perde ao sair. No mercado brasileiro, parte do que um junior acumula numa mesa ou numa asset (relação com os clientes da casa, conhecimento do livro, posição na trilha de sócio) é específica e paga. "É ele que interessa" vale para quem pensa em sair, mas o específico não é exatamente o peso do lado do ficar que o texto quer pesar? |
| "Eu coloco na mesma conta a marca da casa no seu currículo e as pessoas que um dia vão atender o telefone para falar bem de você." (l. 45) | arcabouço teórico | nitpick | O texto soma habilidade (capital humano), marca (sinal, à Spence) e rede (capital social) num estoque só, e depois pede para olhar a "taxa" desse estoque. Os três crescem e se depreciam de jeitos diferentes (o sinal da marca é quase um degrau, a rede cresce devagar). A derivada da regra é a do agregado ou a da parte de habilidade? |
| "Pessoas em dúvida diante de uma decisão importante, como largar o emprego […] Quem recebeu da moeda a ordem de mudar mudou com mais frequência. E, seis meses depois, estava mais feliz […]" (l. 77-79) | evidência empírica | atenção | O resultado citado é o agregado de todas as decisões. Na pergunta do emprego (Tabela 3 do WP), a moeda moveu cerca de 7 em 100 pessoas (1º estágio 0,070, EP 0,031, F ≈ 5, instrumento fraco), e o efeito estimado na felicidade é de 5,2 pontos numa escala de 1 a 10, com IC de 95% de ≈ 0,7 a 9,7, um tamanho pouco crível. O próprio Levitt diz que o 1º estágio deve estar exagerado. Abrir com "como largar o emprego" não faz o leitor crer que a evidência é mais forte justo no caso do emprego, quando ali ela é a mais frágil? |
| "Quem está em dúvida costuma sair tarde, não cedo." (l. 81) | evidência empírica | atenção | O estudo mede se a pessoa mudou em até seis meses e se ficou mais feliz; não mede o momento da saída nem compara sair cedo com sair tarde. A frase de tempo vem da leitura de Annie Duke no Freakonomics, não do paper ("excessively cautious"). O texto quer atribuir a afirmação de tempo ao experimento, ou ela é inferência sua (ou de Duke) a partir dele? |
| "O melhor preditor não foi salário nem satisfação. Foi a intenção declarada de sair." (l. 83) | arcabouço teórico | nitpick | Nos modelos de rotatividade em que a meta-análise se apoia (Mobley; a intenção como último passo antes do comportamento), a intenção é o mediador próximo, e salário e satisfação agem por meio dela. Comparar um preditor distal com o próximo não é quase tautológico? E "dezenas de estudos" é, na tabela, 71 amostras: o leitor precisa da diferença? |
| "A correlação é moderada, perto de 0,38. Não é destino. Mas muda o status da pergunta […] (o simples pensar em sair, medido à parte, também prevê a saída, com correlação menor: 0,24). Ela deixa de ser desabafo e vira dado." (l. 85) | evidência empírica | atenção | O 0,38 é corrigido por erro de medida (o observado é 0,35), e explica ≈ 14% da variância; o 0,24 de "pensar em sair", que é o que a pergunta da frequência semanal mede, explica ≈ 6%, com só 10 amostras. E as duas correlações preveem que a pessoa vai sair, não que sair seja bom para ela. "Vira dado" de quê: da probabilidade de você sair, ou de que você deveria sair? Com r² de 6%, para uma pessoa só, o dado sustenta o peso que a frase lhe dá? |
| "um levantamento com os dez maiores corredores de cada temporada da NFL entre 1991 e 2017 […] A conclusão do autor é que, dentro da posição, o tamanho não prevê o sucesso." (l. 111) | evidência empírica | atenção | A amostra só tem os 270 casos de sucesso (top 10 de cada ano): não há fracassos para comparar, e todos já passaram pela seleção para a posição (amplitude restrita). Isso é seleção pela variável dependente: o dado não testa se o tamanho prevê o sucesso. Com "eu fui checar os números" na frente, o texto assume a inferência como sua; ela se sustenta, ou o ponto do texto (a seleção já fez o trabalho, "aquele jogo paga por outra coisa") é justamente o que o dado mostra e a frase diz o contrário? |
| "Os dados são antigos e são dos Estados Unidos. O mecanismo, não." (l. 123) | realidade de mercado | atenção | Topel e Ward medem homens jovens nos EUA, num mercado sem os custos de sair que o CLT impõe a quem pede demissão: sem saque do FGTS, sem a multa de 40%, sem seguro-desemprego, com aviso prévio a cumprir. No Brasil a rotatividade é alta, mas boa parte dela é dispensa, não troca voluntária com ganho. Que evidência sustenta que o ganho salarial nas trocas voluntárias de início de carreira tem, aqui e no mercado financeiro, a ordem de grandeza de "pelo menos um terço"? Ou "o mecanismo, não" é afirmação sua, sem número? |
| "no primeiro semestre de 2024, 37,3% dos desligamentos de bancários foram a pedido do próprio trabalhador […] É a decisão de mais de um terço de quem deixa um banco." (l. 125) | realidade de mercado | atenção | A conta fecha (8.044 / 21.561 = 37,3%). Mas "bancário" no DIEESE/Caged é o setor bancário (agência, caixa, gerente de relacionamento, retaguarda), não "mesa de banco, asset ou corretora", que é o leitor do texto; assets e corretoras ficam fora da categoria. E 2024 foi ano de mercado de trabalho apertado, o que eleva a fatia de pedidos; a janela de 12 meses dá 35,1%. O número representa o leitor-alvo, ou é a melhor aproximação disponível e o texto deveria dizer isso? |
| "ficar mais um ano porque já investiu três, que é o custo afundado com crachá." (l. 137) | realidade de mercado / arcabouço teórico | atenção | Em banco e asset no Brasil, parte do que prende quem tem três anos de casa não é afundada: bônus ou PLR pagos só a quem está na casa na data, remuneração variável diferida, trilha de sócio (o modelo de *partnership* é comum em bancos de investimento e gestoras). Isso é fluxo futuro que depende de ficar, e entra na decisão de forma racional. O texto separa o custo afundado de verdade (os três anos) do valor que se perde ao sair (o bônus que ainda não veio)? O "mês do bônus" da l. 129 sugere que sim; a frase da l. 137 não perde essa distinção? |

## Resumo

- **Bloqueante:** 1 (a regra "olhe a derivada, não o nível" sem o termo da alternativa, l. 89-91).
- **Atenção:** 8 (capital específico; Levitt na pergunta do emprego; Levitt e o "sair tarde"; Griffeth, o que o r prevê; Oremland e a seleção pela variável dependente; Topel e Ward no Brasil; DIEESE e o recorte bancário; custo afundado × bônus diferido).
- **Nitpick:** 2 (capital como agregado de habilidade, marca e rede; a intenção como preditor próximo).
- **Total:** 11 achados.

Nesta rodada, o bloqueante segue com "manter como está" (regra fixa de `SIMULACAO.md`, etapa 5a), registrado
como decisão simulada, não do autor.
