# Gráficos: "Explícito é melhor que implícito"

Uma peça, decidida em `processo/02-estrutura.md` ("Visuais: onde e por quê") e mantida na revisão
pós-etapa 5 ("O `graf-01` não muda."). Não há diagrama nem infográfico neste post.

Os tokens de marca são lidos em runtime de `../../brand/tokens/syntaxis.tokens.json`. O bloco roda a
partir da raiz do repositório (`pipelines/hemingway/`) e foi testado com `python3` (plotly + kaleido)
em 2026-12-02. Montserrat, Source Sans 3 e IBM Plex Mono não estão instaladas nesta máquina; o PNG
sai com as fontes reserva da pilha. Reexportar com as três instaladas, se quiser.

## graf-01

**Onde entra:** na terceira situação, logo depois de "No mesmo período, a fatia com processo
estruturado de feedback caiu de 54% para 44%." e antes de "A conta é simples." O leitor vê as duas
linhas se afastarem antes da conta, que fica com a prosa.

**Por que é graf (`02-estrutura.md`):** série numérica real, dois pontos por série, da mesma
pesquisa em anos consecutivos (critério 1).

**Pergunta que o gráfico responde:** enquanto o PDI ficou mais comum nas empresas, o processo
estruturado de feedback acompanhou?

**Fonte dos dados:** Sólides e Offerwise, Mapa do RH & DP 2026. Aluysio Ferreira, "Exclusivo: 71%
das empresas possuem PDI, mas prática de feedback cai para 44% em 2026", blog da Sólides,
03/11/2026, tabela "Prática / 2025 / 2026":
https://solides.com.br/blog/pdi-e-feedback-mapa-rh-dp-2026/ (acesso em 2026-12-02). Base: 401
profissionais de RH e DP em 2026 (campo de 10 a 17/04/2026) e 400 em 2025, cada um respondendo pela
empresa onde trabalha; sem margem de erro nem ponderação publicadas (`processo/03-pesquisa.md`,
item 7). Os números de 2025 vêm do comparativo do artigo de 2026.

**Dados:** `posts/2026-12-02-explicito-e-melhor-que-implicito/graficos/dados/graf-01.csv`, quatro
linhas. Colunas: `pratica` (rótulo da tabela da Sólides), `ano`, `pct` (% das respostas),
`respondentes`. Valores transcritos do artigo; o bloco abaixo confere os quatro contra o texto com
`assert`.

**Código Plotly executável** (gera `figuras/graf-01.svg` e `figuras/graf-01.png`):

```python
import json
import os

import pandas as pd
import plotly.graph_objects as go

POST_DIR = "posts/2026-12-02-explicito-e-melhor-que-implicito"
TOKENS_PATH = "../../brand/tokens/syntaxis.tokens.json"

with open(TOKENS_PATH, encoding="utf-8") as f:
    tokens = json.load(f)
c = tokens["color"]
bg = c["neutral"]["chalk"]["$value"]
ink = c["neutral"]["ink"]["$value"]
slate = c["neutral"]["slate"]["$value"]
mist = c["neutral"]["mist"]["$value"]
grove = c["grove"]["500"]["$value"]       # a série que é o ponto (DESIGN.md §10)
grove_txt = c["grove"]["700"]["$value"]   # texto em verde: 4,95:1 sobre Chalk (grove.500 dá 3,16:1)
fam = tokens["typography"]["fontFamily"]


def stack(key):
    # pilha inteira de fallback, com aspas: "Source Sans 3" sem aspas invalida a declaração CSS
    return ", ".join(f'"{n}"' if " " in n else n for n in fam[key]["$value"])


font_display, font_body, font_data = stack("display"), stack("body"), stack("data")

df = pd.read_csv(os.path.join(POST_DIR, "graficos/dados/graf-01.csv"))
v = df.pivot(index="pratica", columns="ano", values="pct")
PDI, FEED = "Empresas com PDI", "Empresas com processo estruturado de feedback"
# confere com o texto (04-draft-v2.md) e com 03-pesquisa.md, item 7
assert v.loc[PDI].tolist() == [65, 71] and v.loc[FEED].tolist() == [54, 44]

# (série, cor da linha, cor do texto, espessura, nome no rótulo da direita)
SERIES = [(PDI, slate, slate, 2.5, "com PDI"),
          (FEED, grove, grove_txt, 4, "com processo estruturado<br>de feedback")]

fig = go.Figure()
for nome, cor, cor_txt, larg, rotulo in SERIES:
    a, b = v.loc[nome, 2025], v.loc[nome, 2026]
    fig.add_trace(go.Scatter(x=[0, 1], y=[a, b], mode="lines+markers", showlegend=False,
                             hoverinfo="skip", line=dict(color=cor, width=larg),
                             marker=dict(color=cor, size=11, line=dict(color=bg, width=2))))
    # rótulo direto nas duas pontas, no lugar de legenda: valor à esquerda, valor e nome à direita
    fig.add_annotation(x=0, y=a, xanchor="right", xshift=-14, showarrow=False,
                       text=f"<b>{a}%</b>", font=dict(color=cor_txt, size=17, family=font_data))
    fig.add_annotation(x=1, y=b, xanchor="left", xshift=14, showarrow=False, align="left",
                       text=f"<b style='font-family:{font_data}'>{b}%</b>  {rotulo}",
                       font=dict(color=cor_txt, size=17, family=font_body))

fig.add_annotation(xref="paper", yref="paper", x=0, y=0, yshift=-52, xanchor="left", yanchor="top",
                   showarrow=False, align="left",
                   text="Fonte: Sólides e Offerwise, Mapa do RH & DP 2026 (blog da Sólides, 03/11/2026). "
                        "Base: 401 profissionais de RH e DP em 2026<br>e 400 em 2025, cada um respondendo "
                        "pela empresa onde trabalha. A pesquisa não publica margem de erro.",
                   font=dict(color=slate, size=12, family=font_body))

fig.update_xaxes(range=[-0.32, 1.75], tickvals=[0, 1], ticktext=["2025", "2026"],
                 tickfont=dict(color=ink, size=15, family=font_data),
                 showgrid=False, zeroline=False, showline=False, ticks="")
fig.update_yaxes(range=[0, 80], rangemode="tozero", tickvals=[0, 20, 40, 60, 80],
                 ticktext=[f"{t}%" for t in (0, 20, 40, 60, 80)],
                 tickfont=dict(color=slate, size=13, family=font_data),
                 gridcolor=mist, gridwidth=1, zeroline=False, showline=False)
fig.update_layout(
    paper_bgcolor=bg, plot_bgcolor=bg, width=1000, height=600,
    margin=dict(l=60, r=40, t=100, b=104),
    title=dict(text="Mais empresas com PDI, menos com feedback estruturado<br>"
                    f"<span style='font-size:15px;color:{slate};font-family:{font_body}'>"
                    "empresas com cada prática, em %, segundo profissionais de RH e DP, 2025 e 2026</span>",
               font=dict(color=ink, size=22, family=font_display), x=0.01, xanchor="left",
               y=0.965, yanchor="top"),
    font=dict(family=font_body, color=ink),
)

out_dir = os.path.join(POST_DIR, "figuras")
os.makedirs(out_dir, exist_ok=True)
fig.write_image(os.path.join(out_dir, "graf-01.svg"))
fig.write_image(os.path.join(out_dir, "graf-01.png"), scale=2)
print("ok")
```

**Escolha de tipo:** gráfico de inclinação, duas linhas de dois pontos no mesmo eixo e na mesma
unidade: o que importa é a direção de cada série e o afastamento entre elas, e dois pontos por
série não pedem mais que isso. Descartados: (1) barras agrupadas por ano, que pedem ao leitor
comparar quatro alturas para achar duas direções; (2) a distância entre as séries (11 e 27 pontos)
anotada no gráfico, que é conta derivada e leva o leitor ao "27 de cada 100", que a fonte só
sustenta como piso (`03-pesquisa.md`, item 8; decisão em `02-estrutura.md`); (3) as variações
(+6 e −10 pontos) nos rótulos, pelo mesmo motivo; (4) o Gallup (36% → 31%) no mesmo eixo, que é de
outra população (`02-estrutura.md`).

**Anotação:** rótulo direto nas duas pontas de cada linha, com o valor lido do CSV (65% e 54% à
esquerda; 71% e 44% à direita, com o nome da prática), no lugar de legenda. O ponto que a pergunta
responde, o 44% de 2026, leva o rótulo na cor da série em destaque. Nenhuma anotação afirma
diferença, soma ou cruzamento entre as séries. Posições conferidas no PNG: nenhum texto cobre linha
ou outro rótulo.

**Gate de Tufte:**
- Eixo y em zero, de 0% a 80% (`rangemode="tozero"`). As inclinações ficam suaves (6 e 10 pontos
  num eixo de 80), que é o tamanho real da mudança.
- **Lie Factor:** 1,0. A ênfase é só de cor e espessura, não de tamanho ou área; escala linear,
  igual para as duas séries, então a altura de cada inclinação é proporcional aos pontos
  percentuais.
- Duas séries, abaixo do limiar de três. Só uma tem cor; as duas têm nome e valor ao lado (SC 1.4.1).
- Sem 3D, sombra, textura nem moldura. Grid horizontal em `mist`.
- Unidade declarada: o subtítulo diz "segundo profissionais de RH e DP" e o rodapé dá a base e a
  ausência de margem de erro, porque a Sólides escreve "empresas", mas quem respondeu foram 401
  profissionais (`03-pesquisa.md`, item 7).

**Tokens usados** (de `../../brand/tokens/syntaxis.tokens.json`): `color.neutral.chalk` (fundo,
contorno dos marcadores), `color.grove.500` (linha e marcadores do feedback estruturado, a série
em destaque), `color.grove.700` (rótulos do feedback: 4,95:1 sobre Chalk, contra 3,16:1 do
`grove.500`), `color.neutral.slate` (linha, marcadores e rótulos do PDI; eixo y, subtítulo,
rodapé), `color.neutral.ink` (título, anos), `color.neutral.mist` (grid);
`typography.fontFamily.display` (título), `.body` (subtítulo, nomes das práticas, rodapé), `.data`
(valores e eixos). Sem `lime`.

**Título no gráfico:** "Mais empresas com PDI, menos com feedback estruturado"

**Placeholder para `post.md`** (alt-text com 115 caracteres):

```markdown
![Gráfico: Empresas com PDI sobem de 65% em 2025 para 71% em 2026; com processo estruturado de feedback, caem de 54% para 44%.](graf-01)
```

**Legenda** (a fonte está no rodapé da figura):

> Entre 2025 e 2026, o PDI ficou mais comum nas empresas e o processo estruturado de feedback, mais raro.

**Para o gate:** a frase antes da figura termina em ponto e não anuncia o gráfico; não precisa,
porque a figura repete o que a frase acabou de dizer. Se o autor quiser anunciar, a forma é uma frase
com dois-pontos, nunca "veja o gráfico abaixo".
