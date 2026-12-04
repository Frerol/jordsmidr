# ADR-0004: Grade abstrata: plana primeiro, equirretangular depois

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Mundos regionais (um continente) cabem bem numa grade plana. Tectônica de placas e clima pressupõem uma esfera. As ferramentas externas de hidrologia trabalham no plano.

## Decisão

O núcleo define uma **grade abstrata** (conversão entre coordenadas de mundo e células, distâncias e áreas) com duas implementações:

- `flat`: coordenadas em metros, com x para leste, y para norte e origem no canto inferior esquerdo, como no QGIS. Implementada primeiro.
- `equirectangular`: longitude e latitude. Implementada junto com a tectônica.

Camadas vetoriais usam coordenadas de mundo, nunca pixels. A inversão entre o eixo y (para norte) e a ordem das linhas do raster (que começa no topo) fica escondida na grade. Um projeto pode ter, além da grade base, áreas de detalhe em resolução maior (ADR-0010). A tectônica pode simular internamente numa malha geodésica e rasterizar o resultado na grade do projeto. A exportação para hidrologia sempre gera recortes planos.

## Consequências

- Ferramentas são escritas contra a interface da grade, não contra uma geometria específica.
- A interface precisa ser desenhada com cuidado já no primeiro marco, mesmo com uma só implementação.
- Seguir a convenção dos mapas facilita a troca de dados com o QGIS e outras ferramentas de geografia.
- A projeção equirretangular distorce perto dos polos; ferramentas sensíveis a isso precisam considerar a área real das células.

## Alternativas consideradas

- **Só plano**: mais simples, mas tectônica e clima viram aproximações sem polos.
- **Só esfera**: coerente, mas complica todos os casos regionais.
- **Cubemap**: pouca distorção, mas emendas entre faces complicam todas as ferramentas.
