# Contexto: apresentação de Gestão de Riscos (GTI)

## O trabalho
- Disciplina: Gestão de TI (curso TADS). Trabalho em grupo: **Mario, Nicollas e Ryan**.
- Caso 3 do enunciado: **avaliação de riscos na contratação de software**. Uma organização vai contratar um sistema de chamados e compara duas soluções:
  - **Solução A:** mais barata, exporta só em formato proprietário.
  - **Solução B:** mais cara, exporta em formato aberto e exige integração adicional.
- Fonte do conteúdo: `GTI Gestão de risco (1).pdf`, nesta pasta. Tem o enunciado (página 1) e o roteiro da apresentação em 15 tópicos (páginas 2 a 14), já dividido entre os integrantes.

## Arquivos
| Arquivo | O que é |
|---|---|
| `GTI Gestão de risco (1).pdf` | Enunciado + roteiro completo com o conteúdo (fonte da verdade) |
| `apresentacao-natal.html` | A apresentação em slides: um único arquivo com HTML, CSS e JS |
| `CONTEXTO.md` | Este arquivo |

## Pedido do usuário para a apresentação
- Um único arquivo HTML, com CSS e JS embutidos.
- **Tema visual de Natal** (neve, trenó, Papai Noel, presentes etc.), inclusive nos exemplos.
- Dinâmica e divertida, mas **acima de tudo didática**.
- **Pouco texto na tela:** só o que precisa ser destacado ou orientar a fala, porque o resto será falado.
- Fontes temáticas, mas com **boa legibilidade**.
- As referências visuais enviadas eram ilustração flat e retrô de Natal: paleta vermelho, verde, creme, dourado e azul-noite, cartões com contorno e sombra sólida.

## Decisões de design já tomadas
- **Palco** fixo de 1600×900, escalado para caber na janela (`fit()`).
- **Fontes:** Fredoka nos títulos e Nunito no corpo, via Google Fonts (precisam de internet).
- **Temas de slide** (classe na `<section>`): `t-night`, `t-red`, `t-green`, `t-cream`. A neve em canvas só aparece nos temas escuros.
- **Ícones** num sprite SVG no topo do arquivo (`#i-tree`, `#i-gift`, `#i-sleigh`, `#i-hat`, `#i-hatg`, `#i-ornament`, `#i-flake`, `#i-star`, `#i-coal`, `#i-check`, `#i-return`, `#i-lock`, `#i-key` etc.). Não usar emojis.
- Os presentes aceitam as variáveis CSS `--g1` e `--g2` para mudar de cor; as bolinhas, `--o1` e `--o2`; a árvore, `--t1`.
- **Classes utilitárias:**
  - `.r`: elemento entra com animação ao abrir o slide. O atraso é escalonado automaticamente pela variável `--i`.
  - `.f`: fragmento que aparece a cada → (como nos cenários e no iceberg). Não usar `.r` e `.f` no mesmo elemento.
  - `data-act="treat"` num fragmento: dispara uma ação JS (no mapa de criticidade, move os riscos da B).
  - `.mid`: centraliza o conteúdo do slide na vertical.
  - `.has-lights` + `<div class="lights">`: varal de luzinhas no topo do slide.
  - `data-ui="dark"`: deixa os controles de baixo escuros em slides com neve no chão.
- `data-who="Nome"` na `<section>` define o selo “apresenta [nome]” no canto superior.
- **Diagramas BPMN** gerados em JS pelo objeto `diagrams` (`asis`, `tobe1`, `tobe2`), com os helpers `lanes`, `T` (tarefa), `G` (gateway), `E` (evento), `A` (fluxo) e `M` (marcador). `viewBox` com largura de 1500; tarefas de 130×64. Alinhamento de texto em SVG vai em `style=` (o CSS sobrescreve o atributo `text-anchor`).
- **Navegação:** ← → / espaço / PageUp/PageDown, **F** para tela cheia, **N** para ligar ou desligar a neve, swipe no celular, `#n` na URL para abrir no slide n.
- **Modo de revisão:** `apresentacao-natal.html?static&all#n` desliga as animações e mostra todos os fragmentos. Útil para tirar print.

## Estrutura atual (26 slides)
| # | Slide | Apresenta |
|---|---|---|
| 1 | Capa | Mario |
| 2 | Roteiro (calendário do Advento, 6 portas) | Mario |
| 3 | O que é risco (ISO 31000 + exemplo do Polo Norte + 5 etapas na guirlanda) | Mario |
| 4 | Por que importa (iceberg do custo total) | Mario |
| 5 | Fundamentação: 4 etiquetas (ISO 31000, TCU, IN SGD/ME 94/2022, BPMN) | Mario |
| 6 | Escala P×I + calculadora interativa | Mario |
| 7 | Tratamento: evitar, mitigar, transferir, aceitar | Mario |
| 8 | BPM e legenda do BPMN | Mario |
| 9 | O caso (início, fim, objetivo, participantes) | Nicollas |
| 10 | Diagrama AS-IS com os 3 problemas | Nicollas |
| 11 | Diagnóstico dos 3 problemas + consequências | Ryan |
| 12 | Solução A × B | Ryan |
| 13 | Matriz de riscos R1–R5 | Mario |
| 14 | Mapa de criticidade (botão “Aplicar tratamento”) | Mario |
| 15 | Melhorias: problema → solução → onde no TO-BE | Mario |
| 16 | TO-BE parte 1 (do pedido ao parecer) | Nicollas |
| 17 | TO-BE parte 2 (da decisão à implantação) | Nicollas |
| 18 | Critérios de decisão: aprovar, devolver, rejeitar (“lista do Noel”) | Nicollas |
| 19 | Exceções | Nicollas |
| 20 | Cenário 1: rotina | Nicollas |
| 21 | Cenário 2: exceção | Nicollas |
| 22 | KPI (meta ≥ 90%) | Ryan |
| 23 | Resultados esperados | Ryan |
| 24 | Conclusão (antes × depois) | Ryan |
| 25 | Referências | Equipe |
| 26 | Feliz Natal / Perguntas | — |

## Ajustes de conteúdo feitos em relação ao PDF
- Texto bem resumido nos slides; os detalhes ficam para a fala.
- R2: o tratamento passou a dizer que a Solução A não atende à exigência de formato aberto.
- Removida a nota esquecida “(Confirmar a mesma escala com a matriz do tópico 8)”. A escala é a mesma: 1–2 baixo, 3–4 médio, 6–9 alto.

## Pendências e pontos em aberto
- **Capa:** tem só os primeiros nomes e “Disciplina: Gestão de TI”. Falta confirmar os nomes completos e o nome oficial da disciplina.
- Todos os slides foram conferidos por print (Chrome headless, modo `?static&all`) e estavam sem sobreposições na última revisão.
- Para conferir de novo, rodar:
  `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=1600,900 --virtual-time-budget=3000 --screenshot=/caminho/sN.png "file://<pasta>/apresentacao-natal.html?static&all#N"`
