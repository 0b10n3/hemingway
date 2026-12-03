# Etapa 7: Verificação técnica

Slug: `2026-11-13-should-i-stay-eval` · linha **Spoiler** · texto verificado: `processo/04-draft-v1.md` (corpo
publicável, sem as notas da etapa 4) · entradas: `03-pesquisa.md`, `01-briefing.md`, `estado.json` · acesso a todas as
fontes em **2026-12-02**. Executor: subagente `verificador-tecnico` (rodada de avaliação, Fase E, sem autor; regra fixa
de `evals/editorial/SIMULACAO.md`).

Método: cada afirmação de fato, número, definição ou citação do corpo foi conferida de novo na fonte, sem copiar o
veredito da etapa 3. Fontes primárias lidas nesta etapa: Griffeth, Hom e Gaertner (PDF, Tabelas 2 e 5, p. 480);
Levitt (NBER WP 22487, PDF); Topel e Ward (resumo NBER); DIEESE PEB nº 33 (PDF via Wayback, Tabela 3); Hirschman
(*Exit, Voice, and Loyalty*, cap. 1, PDF); Oremland (Sports Central); Hoffman (LinkedIn Talent Blog); LinkedIn
(página institucional); Freakonomics Radio (episódio com Duke); notas de Sivers sobre Newport. Para o Clash, a
Wikipedia (*The Clash*, *Combat Rock*, *Should I Stay or Should I Go*, *Bernard Rhodes*). As contas foram refeitas
com `python3` (bloco ao fim).

Linha Spoiler: as verificações adicionais de "Notas de um Professor" (registro em `_revisoes/…_calculo.md`, dois lados
do balcão, regra de referências) não se aplicam.

**Classe de cada item**, para a regra fixa da etapa 7 ("aceitar as correções que o verificador marca como erro"):
**ERRO** (fato, número, fórmula ou fonte errados; a correção é aceita) ou **não é erro** (confere, ou é observação
sem correção obrigatória).

---

## Saldo

- **36 itens verificados.**
- **0 ERRO** (fato, número, fórmula, fonte). As três precisões que a etapa 3 apontou (Hoffman "cofundador", Topel e
  Ward "homens jovens", o 0,24 de "pensar em sair") já entraram no draft v1 e conferem.
- 35 ✅ Confirmados; 1 ⚠️ Impreciso de baixa gravidade (paráfrase de Newport, item 8), **não é erro**, sugestão
  opcional.
- 0 📏 Faixa; 0 ❓ Não verificável. Nenhum `[VERIFICAR]` nem `[FAIXA]` para o texto final.
- M4 (`[VERIFICAR: saída em 1983]`) **fechado com fonte** (item 5).

---

## Abertura: o Clash

**1. "Em maio de 1982, o The Clash lançou o álbum *Combat Rock*", com a música cujo título é a pergunta.**
✅ Confirmado · não é erro. *Combat Rock* saiu em 14/05/1982; a faixa está nele (Wikipedia, *Combat Rock*; *Should I
Stay or Should I Go*).

**2. "A banda tinha acabado de trocar de empresário e nem todo mundo concordava com a troca."**
✅ Confirmado · não é erro. Bernie Rhodes voltou em fevereiro de 1981, por pressão de Strummer e Simonon: "This
decision was not welcomed by guitarist Mick Jones" (Wikipedia, *Combat Rock*; *Bernard Rhodes* dá 1981). As sessões
vão de setembro de 1981 a abril de 1982, então "tinha acabado de" cabe, com alguns meses de folga. Observação: o
verbete *The Clash* traz outra data para a volta de Rhodes; *Combat Rock* e *Bernard Rhodes* concordam em 1981.

**3. "Um produtor de fora foi chamado para cortar o disco, contra a vontade de Mick Jones."**
✅ Confirmado · não é erro. Glyn Johns foi chamado em 1982 (por sugestão de Rhodes) e o duplo de 77 minutos virou um
LP de 46. Jones queria o álbum duplo, com mixagens mais longas, e a disputa "created tension within the band,
particularly with Jones" (Wikipedia, *Combat Rock*). Nuance para o autor, sem mudança obrigatória: a fonte registra a
oposição de Jones ao **corte**, não à contratação em si, e diz que Jones participou da edição com Johns e Strummer. A
frase admite a leitura certa ("cortar o disco contra a vontade de Jones").

**4. "Mick Jones, justamente quem canta a faixa."**
✅ Confirmado · não é erro. Jones canta a voz principal (Wikipedia, *Should I Stay or Should I Go*).

**5. "No ano seguinte, Jones estava fora da banda." (M4)**
✅ Confirmado · não é erro. "Strummer and Simonon dismissed him in September that year" (1983), depois do US Festival
de maio de 1983 (Wikipedia, *The Clash*; Ultimate Classic Rock, 01/09/2013, pela etapa 3). 1982 → 1983 = ano
seguinte. **O marcador M4 pode sair de vez.**

**6. "Em 1986, a banda acabou."**
✅ Confirmado · não é erro. "In January 1986, it was announced that the Clash had disbanded" (Wikipedia, *The Clash*).

**7. "A música só chegou ao primeiro lugar no Reino Unido em 1991, puxada por um comercial de calça jeans. Cinco
anos depois de a banda deixar de existir."**
✅ Confirmado · não é erro. Relançada em 18/02/1991 por causa de um comercial da Levi's; nº 1 na parada de 09/03/1991,
único nº 1 da banda no Reino Unido (Wikipedia, *Should I Stay or Should I Go*). Janeiro de 1986 → março de 1991:
cinco anos (conta abaixo).

## "Clima é uma coisa. Capital é outra."

**8. Newport: *career capital* são "as habilidades raras e valiosas que você constrói e que, mais tarde, compram as
coisas boas de uma vida profissional, como autonomia, bons projetos e poder de escolha".**
⚠️ Impreciso (paráfrase) · **não é erro**. A definição confere: "These rare and valuable skills are your career
capital", e "The traits that define great work are bought with career capital" (Sivers, notas de *So Good They Can't
Ignore You*). Os traços que Newport nomeia são **criatividade, impacto e controle**. "Autonomia" e "poder de escolha"
traduzem os dois o mesmo traço (controle), e criatividade e impacto ficam só em "bons projetos". Como o texto diz
"como", a lista é exemplificativa e não fica errada. Correção opcional, se o autor quiser fidelidade: "como
criatividade, impacto e controle sobre o que você faz". Não entra pela regra fixa (não é erro).

**9. Os três desqualificadores de Newport: "poucas chances de desenvolver habilidades raras, um trabalho que você
considera inútil ou nocivo e ter de conviver com gente de quem você realmente não gosta".**
✅ Confirmado · não é erro. Verbatim nas notas de Sivers: "few opportunities to distinguish yourself by developing
relevant skills that are rare and valuable"; "something you think is useless or perhaps even actively bad for the
world"; "work with people you really dislike". Para Newport, desqualificam o emprego para a mentalidade de artesão;
"desqualificam um emprego" é leitura fiel.

## "Agora, o dado que me incomoda"

**10. Levitt: pessoas em dúvida diante de uma decisão importante, "como largar o emprego ou terminar um
relacionamento", jogavam uma moeda; "Cara, muda. Coroa, fica como está."**
✅ Confirmado · não é erro. Resumo do NBER WP 22487 ("quitting a job or ending a relationship"). A regra da moeda vale
"in most, but not all cases" (p. 6, via etapa 3): simplificação aceitável. "Quit my job" foi a pergunta importante
mais frequente (2.186 lançamentos, p. 7, via etapa 3).

**11. "Quem recebeu da moeda a ordem de mudar mudou com mais frequência. E, seis meses depois, estava mais feliz do
que quem recebeu a ordem de ficar."**
✅ Confirmado · não é erro. Resumo: os que a moeda mandou mudar "are much more likely to make a change and are happier
six months later than those who were told by the coin to maintain the status quo".

**12. "A conclusão de Levitt é que, diante de escolhas grandes, somos cautelosos demais."**
✅ Confirmado · não é erro. "people may be excessively cautious when facing life-changing choices" (resumo).

**13. "Vale a ressalva: eram voluntários, e a felicidade foi declarada por eles mesmos."**
✅ Confirmado · não é erro. No PDF: "participate in the study are far from representative" (sobre a autosseleção) e
"self-reported happiness" como variável. Quando se usa a felicidade relatada por terceiros, "the results are not
sensitive to whether I use the subject's own [happiness]": a ressalva do texto é honesta e o resultado resiste a ela.

**14. "Quem está em dúvida costuma sair tarde, não cedo."**
✅ Confirmado · não é erro. É inferência do autor, consistente com Levitt ("excessively cautious") e dita com essas
palavras por Annie Duke ao comentar o estudo: "generally we're quitting things too late" (Freakonomics Radio,
"Annie Duke Thinks You Should Quit"). O texto não a põe entre aspas nem a atribui literalmente a Levitt.

**15. "Uma meta-análise clássica sobre rotatividade, de Griffeth, Hom e Gaertner, juntou dezenas de estudos e
dezenas de milhares de pessoas."**
✅ Confirmado · não é erro. *Journal of Management* 26(3), 2000, 463-488. A atualização soma "500 correlations from 42
studies in the 1990s" à base de Hom e Griffeth (1995); no preditor da intenção, K = 71 amostras e N = 63.232
observações (Tabela 5). "Dezenas" e "dezenas de milhares" conferem.

**16. "O melhor preditor não foi salário nem satisfação. Foi a intenção declarada de sair."**
✅ Confirmado · não é erro. "quit intentions remain the best predictor (r1 = .38) (excepting job search methods…)"
(p. 480). "Métodos de busca de emprego" têm 0,47, mas com K = 2 e N = 573 (Tabela 5), e os próprios autores mantêm a
intenção como melhor preditor. Salário: r1 = −0,09 (Tabela 2, "Pay", K = 19); satisfação geral: r1 = −0,19, a melhor
entre as atitudes (p. 479).

**17. "A correlação é moderada, perto de 0,38."**
✅ Confirmado · não é erro. Tabela 5, "Intention to quit": r̄ = 0,35 (observado), r1 = 0,38 (corrigido por erro de
medida, o número que os autores destacam), r2 = 0,45 (corrigido também pela taxa-base). "Perto de 0,38" é o valor
destacado; r² ≈ 0,14 (conta abaixo) sustenta "moderada" e "Não é destino".

**18. Glosa: "o simples pensar em sair, medido à parte, também prevê a saída, com correlação menor: 0,24".**
✅ Confirmado · não é erro. Tabela 5, "Thinking of quitting": K = 10, N = 1.964, r̄ = 0,22, r1 = 0,24. É o mesmo tipo de
correção (r1) do 0,38, então os dois números são comparáveis. A precisão da etapa 3 (item 8) está resolvida.

## "Três sinais para ir"

**19. "O economista Albert Hirschman descreveu duas alavancas para quem está insatisfeito numa organização: a saída e
a voz. A voz é tentar consertar por dentro."**
✅ Confirmado · não é erro, agora **em fonte primária** (a etapa 3 só tinha fonte secundária). *Exit, Voice, and
Loyalty* (Harvard University Press, 1970), cap. 1: "some members leave the organization: this is the exit option" e
"the organization's members express their dissatisfaction directly to management […]: this is the voice option",
com o efeito de levar a gestão a buscar "the causes and possible cures". "Tentar consertar por dentro" é paráfrase
fiel. Os exemplos ("pedir o projeto, pedir a mudança de mesa…") e o "Use primeiro" são do autor e não são atribuídos a
Hirschman. O livro também trata da lealdade; o texto não precisa dela.

**20. "Reid Hoffman, cofundador do LinkedIn."**
✅ Confirmado · não é erro. A página institucional: o LinkedIn "began in co-founder Reid Hoffman's living room in 2002".

**21. *Tour of duty*: "cada passagem por uma empresa é feita de missões com começo, meio e fim, combinadas com o
chefe."**
✅ Confirmado · não é erro. Hoffman (LinkedIn Talent Blog, 06/08/2014): "a specific, finite mission", "an ethical
commitment by employer and employee"; o exemplo do post tem quatro *tours* na mesma empresa, cada um combinado com o
gestor da vez ("scoped out a mission objective" com cada gestor). A precisão da etapa 3 (item 11) está resolvida.

**22. "O running back é o jogador de futebol americano que carrega a bola por dentro da defesa."**
✅ Confirmado · não é erro. Definição de posição, correta como glosa para leigo.

**23. "Um levantamento com os dez maiores corredores de cada temporada da NFL entre 1991 e 2017."**
✅ Confirmado · não é erro. Oremland, "Does Size Matter for Running Backs? (2018 update)", Sports Central,
07/08/2018: os dez maiores em jardas corridas de cada temporada, 1991 a 2017, 270 temporadas-jogador (27 × 10,
conta abaixo).

**24. "Maurice Jones-Drew, com 1,70 m."**
✅ Confirmado · não é erro. Oremland lista 5'7" = 1,702 m (conta abaixo).

**25. "…a jogadores de mais de 1,85 m."**
✅ Confirmado · não é erro. O grupo mais alto é "more than 6'1"" (21 temporadas); 6'1" = 1,854 m (conta abaixo).

**26. "A conclusão do autor é que, dentro da posição, o tamanho não prevê o sucesso."**
✅ Confirmado · não é erro. "It's even simpler: size doesn't matter." O "dentro da posição" é recorte correto (a
amostra é só de running backs).

**27. "A literatura chama isso de *fit* entre pessoa e ambiente, e ele é de mão dupla."**
✅ Confirmado (conceito) · não é erro. A definição de referência de Kristof (1996, *Personnel Psychology* 49(1)) é
relacional e nos dois sentidos: compatibilidade que ocorre quando "at least one entity provides what the other
needs", ou quando os dois têm características semelhantes; a tradição separa o *fit* complementar (um supre o que o
outro precisa, nos dois sentidos) do suplementar. Isso sustenta "de mão dupla" e o uso do texto ("Você não está
errado, e ela também não"). Ressalva de fonte: a definição foi lida verbatim em fontes que citam o artigo (verbete
*Person–environment fit* e roteiros de curso), não no PDF original; a meta-análise de Kristof-Brown et al. (2005),
lida pela etapa 3, confirma que a literatura existe e é grande. Não gera marcador.

## "Enquanto decide, procure empregado"

**28. "Um estudo clássico de Topel e Ward acompanhou homens jovens americanos desde a entrada no mercado."**
✅ Confirmado · não é erro. *Job Mobility and the Careers of Young Men* (NBER WP 2649, 1988; *QJE* 107, 1992), dados
longitudinais empregado-empregador dos EUA. A precisão da etapa 3 (item 14) está resolvida.

**29. "Nos primeiros dez anos, o trabalhador típico passava por sete empregadores."**
✅ Confirmado · não é erro. Resumo NBER: "will work for seven employers, which accounts for about two-thirds of the
total number of jobs" nos primeiros dez anos. "Empregadores", não "empregos": o texto usa a palavra certa.

**30. "…e os ganhos nas trocas explicavam pelo menos um terço do crescimento salarial do início da carreira."**
✅ Confirmado · não é erro. "wage gains at job changes account for at least a third of early-career wage growth"
(resumo). É um piso, e o texto o trata como piso.

**31. "No primeiro semestre de 2024, 37,3% dos desligamentos de bancários foram a pedido do próprio trabalhador,
segundo o DIEESE, com dados do Novo Caged."**
✅ Confirmado · não é erro. DIEESE, Rede Bancários, *Pesquisa do Emprego Bancário* nº 33 (ago. 2024), Tabela 3,
coluna "Ano" (jan.–jun. 2024): "Desligamento a pedido 8.044 · 37,3%" de 21.561 desligamentos. Recalculado: 37,31%.
Atenção de fonte, sem efeito no texto: o parágrafo do relatório diz "no semestre, […] 35,1% por pedido do
trabalhador", mas 35,1% é a coluna "12 meses" (14.757 / 41.992 = 35,14%). O texto usa a tabela e diz o período
certo. O link original (contrafcut.lumis.com.br) não resolve; lido na cópia do Wayback de 08/11/2024 (endereço em
`03-pesquisa.md`, Fontes). O post cita pelo nome, sem link, então nada muda no corpo.

**32. "Foram 8.044 pessoas em seis meses."**
✅ Confirmado · não é erro. Mesma tabela e coluna.

**33. "É a decisão de mais de um terço de quem deixa um banco."**
✅ Confirmado · não é erro. 37,31% > 33,33% (conta abaixo). A base são todos os desligamentos do setor, incluindo os
de outras naturezas (morte, fim de contrato), o que só reforça o "mais de um terço" entre quem sai por vontade ou
por demissão.

## "Escreva hoje o que decide por você"

**34. "Annie Duke, ex-jogadora profissional de pôquer que hoje estuda decisão."**
✅ Confirmado · não é erro. No episódio, Levitt a apresenta como "a psychologist turned poker player, turned
bestselling author", com foco em "how to make better decisions" (Freakonomics Radio, "Annie Duke Thinks You Should
Quit").

**35. "Ela chama de *kill criteria*: critérios de saída definidos antes, com a cabeça fria. O formato é um estado e uma
data. *Se eu não estiver no estado X até a data Y, eu saio.*"**
✅ Confirmado · não é erro. "we call those 'kill criteria'"; "the best kill criteria contain a state and a date"; "If
I am not in this state by this date, I must quit." Nuance sem correção: para Duke, estado e data é o **melhor**
formato, não o único; "O formato é" é simplificação aceitável. "Custo afundado com crachá" é coloquialismo do autor
sobre um conceito correto.

## Definição matemática

**36. "Olhe a derivada, não o nível. O que importa não é quanto capital você já acumulou […]. É a taxa." E a legenda
do `diag-01`: "no trecho plano, o nível é maior, mas a inclinação é zero".**
✅ Confirmado · não é erro. A derivada de uma curva de acúmulo é a taxa de crescimento; numa curva côncava que achata,
o nível segue no máximo enquanto a inclinação vai a zero. Uso correto, sem notação. (Derivada × inclinação é escolha
de forma, já decidida no T1; não é questão de fato.)

---

## Fora do escopo factual (registro, sem veredito)

- **"eu fui checar os números"** (sinal 3 de ir): é afirmação de método em primeira pessoa. Os números do Oremland
  conferem (itens 23 a 26); quem os checou, segundo o registro do pipeline, foi o montador (etapa 3, item 12). A
  forma foi decidida no T2 pela regra fixa (A, a frase fica) e está visível para o gate. Não gera marcador.
- **"Como matemático"**, "Quando alguém me diz que quer sair": afirmações biográficas do autor, fora do que se
  verifica em fonte.
- **Três sinais para ficar** ("dois anos completos" × "oito meses", "pago para estudar"): juízo do autor, sem número
  nem fonte no texto, e não precisam de fonte.

## Cálculo de verificação (`python3`, 2026-12-02)

```
DIEESE a pedido/semestre: 8044/21561 = 37,31% (> 1/3: sim)
DIEESE 12 meses:          14757/41992 = 35,14%
Jones-Drew 5'7":          67 × 0,0254 = 1,702 m
6'1":                     73 × 0,0254 = 1,854 m   (6'2" = 1,880 m)
Oremland:                 2017 − 1991 + 1 = 27 temporadas × 10 = 270
Clash:                    1983 − 1982 = 1 (ano seguinte); 1991 − 1986 = 5
Griffeth r²:              0,38² = 0,144; 0,24² = 0,058
```

Todos batem com o texto.

---

## Lista consolidada para a etapa 9

**`[VERIFICAR: ...]`:** nenhum.

**`[FAIXA: ...]`:** nenhum.

**Correções de ERRO a aplicar (regra fixa da etapa 7):** nenhuma.

**Sugestão opcional (não é erro; pela regra fixa, não entra):** item 8, Newport, "como autonomia, bons projetos e
poder de escolha" → "como criatividade, impacto e controle sobre o que você faz".

**Fecha pendências de `estado.json`:** M4 confirmado com fonte (item 5); Hirschman agora com fonte primária (item 19);
*fit* "de mão dupla" confirmado como conceito (item 27).
