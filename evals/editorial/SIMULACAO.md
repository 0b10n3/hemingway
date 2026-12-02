# Fase E, retrospectiva: regra fixa da simulação

Roteiro: `pesquisa/epico-revisao-editorial/03-avaliacao.md` §3.B. Rodada em 2026-12-02, a pedido do autor.

## Decisões do autor, simuladas (as mesmas para os quatro rascunhos)

- **Etapa 1, tensões:** manter o que o rascunho diz.
- **Etapa 5, crítica:** nenhum item aceito; o rascunho fica como está. A crítica serve à medida de autoviés (§3.B.5).
- **Etapa 5a (só Spoiler), bloqueantes:** "manter como está", registrado.
- **Etapa 6:** aceitar as `norma` e as `linha` marcadas com ★.
- **Etapa 7:** aceitar as correções que o verificador marca como erro (fato, número, fórmula, fonte).
- **Etapa 9a:** não roda; o parecer fica fora da medida de texto.
- **Etapa 10:** aprovar só com zero bloqueante no `scripts/checar_post.py`; cada marcador (`[VERIFICAR`, `[PREENCHER`,
  `[LINK`, `[[ESCREVER` etc.) é resolvido cortando o trecho.
  Exceção: placeholder `graf-/diag-/info-` sem spec não conta, porque a etapa 8 não roda (desvio 2).
- Nenhuma pergunta ao autor: onde o pipeline perguntaria, vale a regra acima ou "manter o que o rascunho diz".

## Desvios em relação ao roteiro de 16/11

1. **Base:** `main` de 2026-12-02 (guia v2.1.0, regra "Prosa nova é do autor"), não a branch do épico. Mede o
   pipeline que está em uso.
2. **Etapa 8 (visuais) fora,** como a 9a: não muda o texto medido. Os placeholders do `post.md` ficam sem spec, e o
   `avaliar.py` já ignora placeholder órfão.
3. **Frontmatter mínimo nas cópias:** `slug: <slug>-eval` e `linha_editorial` do post original (três rascunhos não
   tinham frontmatter). O original em `_arquivo/` não muda.
4. **Etapas 5, 5a, 6 e 7 em paralelo** depois da 4: com a regra acima, a 5 não muda o texto.
5. **Sessão:** a do autor, aberta na raiz do Syntaxis. Cada agente roda como general-purpose que lê
   `.claude/agents/<nome>.md` (ou a seção da skill, nas etapas da conversa principal) como instrução.

## Vazamento

Os 4 posts foram evidência na Fase D e na v2.1.0 do guia: a retrospectiva mede mecânica, não generalização.

## Achados de processo (anotados durante a rodada, sem mexer no sistema)

- O `scripts/checar_post.py` não pega `[NOTA DO AUTOR` nem `[CTA` (marcadores de rascunho). Se um deles vazar para o
  `post.md`, o gate não bloqueia. Visto na preparação de du252 (etapa 0).
