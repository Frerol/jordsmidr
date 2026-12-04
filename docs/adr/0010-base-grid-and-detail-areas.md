# ADR-0010: Grade base, áreas de detalhe e generalização por zoom

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O mundo deve ter precisão até o nível de prédio: a menor unidade numa região é uma área do tamanho de uma casa. Ao afastar o zoom, a visualização deve abstrair o que não cabe, sem poluir o mapa. Um raster nessa resolução para o mundo inteiro é inviável: um continente de 4.000 km a 10 m por célula teria centenas de GB por camada.

## Decisão

- **Vetores e entidades** usam coordenadas de mundo em `f64`, sem grade, com precisão arbitrária em qualquer lugar.
- **Rasters** têm uma **grade base** para o mundo inteiro e zero ou mais **áreas de detalhe** (retângulos com resolução maior), declaradas no manifesto e no mesmo sistema de coordenadas.
- Tudo fica num **único projeto**. Cada camada raster declara a que grade pertence.
- A visualização faz **generalização por zoom**: cada entidade tem uma escala mínima (`min_scale`), e os rasters usam a grade base ou uma área de detalhe conforme o zoom.

## Consequências

- Entidades de uma cidade detalhada e do mundo inteiro convivem no mesmo projeto.
- Ferramentas trabalham sobre uma grade por vez; combinar a grade base com áreas de detalhe é trabalho da visualização.
- Áreas de detalhe muito grandes podem exigir rasters em blocos (TIFF em tiles) no futuro.

## Alternativas consideradas

- **Subprojetos** com grade própria e referência ao projeto pai: separariam entidades e camadas do mundo principal, sem resposta clara para "a qual projeto pertence esta entidade".
- **Uma só grade em alta resolução**: inviável em tamanho.
