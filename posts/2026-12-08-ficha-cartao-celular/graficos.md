# Gráficos — "Ficha, cartão, celular"

Uma peça, decidida em `processo/02-estrutura.md` ("Visuais: onde e por quê") e posicionada em
`processo/04-draft-v2.md`, depois de "Antes da privatização de 1998, a espera por uma podia levar
anos." e antes de "Ter uma linha telefônica saiu do status de quase investimento para item comum".
Tokens de marca lidos em runtime de `../../brand/tokens/syntaxis.tokens.json`; forma de ênfase de
`../../brand/DESIGN.md` §10. O bloco roda a partir da raiz do repositório (`pipelines/hemingway/`)
e foi testado com `python3` nesta etapa (plotly + kaleido instalados).

**Dados no próprio bloco, não em CSV.** Esta etapa foi restrita a `graficos.md` e ao PNG; a série
(31 anos × 2 indicadores) está inline no código, transcrita de `processo/03-pesquisa.md` §1.1 e
conferida linha a linha contra aquela tabela antes de gravar. Para seguir a convenção do agente
(`graficos/dados/graf-01.csv`), basta gravar `ANOS`, `FIXAS` e `MOVEIS` num CSV e trocar as três
listas por `pd.read_csv`. Pelo mesmo motivo, o bloco exporta só `figuras/graf-01.png` (sem SVG).

## graf-01

**Pergunta que o gráfico responde:** quando o celular passou a linha fixa no Brasil, e o que a
privatização de 1998 mudou no ritmo das duas?

**Fonte dos dados:** ITU, *World Telecommunication/ICT Indicators Database*, distribuída pelo
Banco Mundial (World Development Indicators, atualização de 11/11/2026), Brasil, valores de fim
de ano. Fixas: `IT.MLT.MAIN`, "Fixed telephone subscriptions"
(<https://data.worldbank.org/indicator/IT.MLT.MAIN?locations=BR>; inclui telefones públicos).
Móveis: `IT.CEL.SETS`, "Mobile cellular subscriptions"
(<https://data.worldbank.org/indicator/IT.CEL.SETS?locations=BR>). Série de
`processo/03-pesquisa.md` §1.1; 2002 e 2003 reconferidos pela API em `07-verificacao.md`
(2026-12-08).
**Só ITU nas duas séries**, e o rodapé do gráfico diz isso: as móveis da ITU divergem da Anatel
a partir de ~2017 (202,0 × 226,7 mi em 2019), e a etapa 3 desaconselha misturar fontes. As duas
anotações (1998 e 2003) não mudam com a fonte. Privatização: leilão do Sistema Telebras em
29/07/1998 (BNDES, `03-pesquisa.md` §1.1).

**Dados:** inline no bloco abaixo (ver nota no topo).

**Código Plotly executável** (gera `figuras/graf-01.png`):

```python
import json
import os

import plotly.graph_objects as go

POST_DIR = "posts/2026-12-08-ficha-cartao-celular"
TOKENS_PATH = "../../brand/tokens/syntaxis.tokens.json"

with open(TOKENS_PATH, encoding="utf-8") as f:
    tokens = json.load(f)
c = tokens["color"]
bg = c["neutral"]["chalk"]["$value"]
ink = c["neutral"]["ink"]["$value"]
slate = c["neutral"]["slate"]["$value"]
mist = c["neutral"]["mist"]["$value"]
grove = c["grove"]["500"]["$value"]
fam = tokens["typography"]["fontFamily"]


def stack(key):
    # pilha inteira de fallback, com aspas: "Source Sans 3" sem aspas invalida a declaração CSS
    return ", ".join(f'"{n}"' if " " in n else n for n in fam[key]["$value"])


font_display, font_body, font_data = stack("display"), stack("body"), stack("data")

# ITU, World Telecommunication/ICT Indicators Database, via Banco Mundial (WDI, atualização de
# 11/11/2026): IT.MLT.MAIN (fixas) e IT.CEL.SETS (móveis), Brasil, fim de ano.
# Transcrito de processo/03-pesquisa.md §1.1; 2002 e 2003 conferidos em 07-verificacao.md.
# ponytail: série inline porque esta etapa só escreve graficos.md e o PNG; vira CSV em
# graficos/dados/graf-01.csv quando o autor liberar o arquivo.
ANOS = list(range(1990, 2021))
FIXAS = [9409000, 10075924, 10841000, 11303000, 12269000, 13263000, 15105886, 17038823,
         19986556, 24985000, 30926272, 37430779, 38810685, 39205000, 39578903, 39852600,
         38800200, 39399622, 41235247, 41496998, 42141418, 43025835, 44305294, 45038117,
         44128188, 43677141, 42003948, 40375700, 38311924, 33712877, 30653813]
MOVEIS = [667, 6700, 32000, 182000, 574009, 1285533, 2498154, 4550000, 7368218, 15032698,
          23188171, 28745769, 34880964, 46373266, 65605000, 86210336, 99918621, 120980103,
          150641403, 169385584, 196929978, 234357507, 248323703, 271099799, 280728796,
          257814274, 244067356, 221269215, 209410048, 202009209, 205834781]
assert len(ANOS) == len(FIXAS) == len(MOVEIS) == 31
# o cruzamento que a anotação afirma: primeiro fim de ano com mais móveis que fixas
CRUZA = next(a for a, f_, m in zip(ANOS, FIXAS, MOVEIS) if m > f_)
assert CRUZA == 2003, CRUZA

# valores de fim de ano: cada ponto fica em 31/12, para a privatização (29/07/1998) cair no
# lugar certo entre dez/1997 e dez/1998
x = [f"{a}-12-31" for a in ANOS]
fixas_mi = [v / 1e6 for v in FIXAS]
moveis_mi = [v / 1e6 for v in MOVEIS]


def mi(v):
    return f"{v:.1f}".replace(".", ",")


fig = go.Figure()
# contexto: fixas em slate; ênfase: móveis em grove.500 (a série que vira o jogo)
fig.add_trace(go.Scatter(x=x, y=fixas_mi, mode="lines", line=dict(color=slate, width=2.5),
                         name="Linhas fixas", hovertemplate="%{y:.1f} mi<extra></extra>"))
fig.add_trace(go.Scatter(x=x, y=moveis_mi, mode="lines", line=dict(color=grove, width=3.5),
                         name="Acessos móveis", hovertemplate="%{y:.1f} mi<extra></extra>"))

# rótulo direto na ponta de cada linha, no lugar da legenda
fig.add_annotation(x=x[-1], y=moveis_mi[-1], xanchor="left", yanchor="middle", xshift=8,
                   showarrow=False, align="left",
                   text=f"<b>Acessos móveis</b><br>{mi(moveis_mi[-1])} mi",
                   font=dict(color=grove, size=15, family=font_body))
fig.add_annotation(x=x[-1], y=fixas_mi[-1], xanchor="left", yanchor="middle", xshift=8,
                   showarrow=False, align="left",
                   text=f"<b>Linhas fixas</b><br>{mi(fixas_mi[-1])} mi",
                   font=dict(color=slate, size=15, family=font_body))

# anotação 1: privatização do Sistema Telebras, 29/07/1998
fig.add_vline(x="1998-07-29", line=dict(color=slate, width=1, dash="dot"))
fig.add_annotation(x="1998-07-29", y=270, xanchor="right", yanchor="top", xshift=-6,
                   showarrow=False, align="right",
                   text="Privatização do<br>Sistema Telebras<br>(29/07/1998)",
                   font=dict(color=slate, size=14, family=font_body))

# anotação 2: o cruzamento, no ponto de dez/2003
i = ANOS.index(CRUZA)
fig.add_trace(go.Scatter(x=[x[i]], y=[moveis_mi[i]], mode="markers", showlegend=False,
                         marker=dict(color=grove, size=10), hoverinfo="skip"))
# texto no vão entre as duas linhas, à direita, para não cruzar a linha da privatização
fig.add_annotation(x=x[i], y=moveis_mi[i], ax=175, ay=-30, showarrow=True, arrowhead=2,
                   arrowwidth=1.5, arrowcolor=ink, xanchor="left", align="left",
                   text=f"Dez/{CRUZA}: as móveis passam as fixas<br>"
                        f"({mi(moveis_mi[i])} mi de acessos móveis,<br>"
                        f"{mi(fixas_mi[i])} mi de linhas fixas)",
                   font=dict(color=ink, size=14, family=font_body))

# fonte e ressalvas
fig.add_annotation(xref="paper", yref="paper", x=0, y=0, yshift=-58, xanchor="left",
                   yanchor="top", showarrow=False, align="left",
                   text="Fonte: ITU (World Telecommunication/ICT Indicators), via Banco Mundial, "
                        "indicadores IT.MLT.MAIN e IT.CEL.SETS. Valores de fim de ano.<br>"
                        "Conta linhas e acessos, não pessoas: uma pessoa pode ter mais de um chip. As fixas "
                        "incluem telefones públicos.",
                   font=dict(color=slate, size=12, family=font_body))

fig.update_layout(
    paper_bgcolor=bg, plot_bgcolor=bg, width=1000, height=560, showlegend=False,
    margin=dict(l=70, r=150, t=90, b=120),
    title=dict(text="Linhas fixas e acessos móveis no Brasil, 1990–2020",
               font=dict(color=ink, size=22, family=font_display), x=0.04, xanchor="left"),
    xaxis=dict(dtick="M60", tickformat="%Y", tick0="1990-12-31", showgrid=False,
               linecolor=mist, tickfont=dict(color=slate, size=13, family=font_data),
               range=["1989-07-01", "2021-03-01"]),
    yaxis=dict(rangemode="tozero", title=dict(text="milhões de linhas / acessos",
               font=dict(color=slate, size=13, family=font_body)),
               gridcolor=mist, gridwidth=1, zeroline=True, zerolinecolor=mist,
               tickfont=dict(color=slate, size=13, family=font_data)),
)

out_dir = os.path.join(POST_DIR, "figuras")
os.makedirs(out_dir, exist_ok=True)
fig.write_image(os.path.join(out_dir, "graf-01.png"), scale=2)
```

**Escolha de tipo:** linha, duas séries no mesmo eixo, porque a pergunta é um cruzamento no tempo
e as duas grandezas têm a mesma unidade (linhas/acessos). Ênfase: acessos móveis em `grove.500`
(a série que vira o jogo), linhas fixas em `slate` como contexto, rótulo direto na ponta de cada
linha, sem legenda. Descartados: barras agrupadas por ano (62 barras para uma virada que a linha
mostra num ponto) e eixo log (mostraria o crescimento dos anos 90, mas esconderia a escala da
virada, que é o ponto do texto).

**Linha do total: fica de fora.** O autor sugeriu; `02-estrutura.md` deixou a decisão para esta
etapa pelo critério "com as móveis dominando a partir de ~2003, a linha do total quase coincide
com a das móveis e pode só poluir". A série confirma: de 2004 em diante as fixas são no máximo
38% do total, e de 2011 em diante menos de 16%, então a terceira linha correria colada à das
móveis (ressalva 4 de `03-pesquisa.md` §1.1). Além disso, uma terceira série brigaria pela ênfase
(`checklist-graficos.md`, revelação progressiva) e somaria grandezas que o post trata em separado.
Se o autor quiser o total no texto, ele cabe numa frase (236,5 milhões de linhas e acessos em 2020).

**Rótulos: linhas e acessos, não pessoas.** Título, eixo e rótulos dizem "linhas fixas" e "acessos
móveis"; o eixo é "milhões de linhas / acessos". O rodapé diz que a série conta linhas e acessos,
não pessoas (uma pessoa pode ter mais de um chip), achado da etapa 5a registrado em
`07-verificacao.md` ("acessos móveis acima da população: assunto da legenda, na etapa 8").

**Anotação:** (1) linha vertical pontilhada em 29/07/1998 com "Privatização do Sistema Telebras
(29/07/1998)"; os pontos ficam em 31/12 de cada ano, então a data cai entre dez/1997 e dez/1998,
onde de fato ocorreu. (2) Marcador e seta no ponto de dez/2003 com "as móveis passam as fixas
(46,4 mi de acessos móveis, 39,2 mi de linhas fixas)". Na série anual o cruzamento é em 2003
(dez/2002: 38,8 mi fixas × 34,9 mi móveis); pela Anatel mensal, a virada foi em meados de 2003. O
`assert` do bloco recalcula o ano do cruzamento a partir dos dados.

**Gate de Tufte:** eixo Y com `rangemode="tozero"` (contagem; zero é a referência natural). Sem 3D,
sombra ou moldura; grid em `mist`. A ênfase é só cor e espessura de traço (3,5 × 2,5 px), que não
codificam magnitude, então não há Lie Factor a declarar. Duas séries, abaixo do limiar de small
multiples.

**Alt-text (para o placeholder `graf-01` em `post.md`):** o do placeholder já cabe no limite, com
exatamente 125 caracteres; fica como está.

> Gráfico: linhas fixas e acessos móveis no Brasil, 1990–2020, com a privatização em 1998 e as móveis passando as fixas em 2003

Se uma edição futura do placeholder passar do limite, a versão curta (113 caracteres) é:

> Gráfico: linhas fixas e acessos móveis no Brasil, 1990–2020; privatização em 1998; móveis passam as fixas em 2003

**Legenda:**

> Depois da privatização de 1998, os acessos móveis passaram as linhas fixas em 2003. Fonte: ITU,
> via Banco Mundial; conta linhas e acessos, não pessoas.
