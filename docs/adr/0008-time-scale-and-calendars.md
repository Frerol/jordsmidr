# ADR-0008: Escala de tempo única com vários calendários

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Culturas diferentes de um mesmo mundo podem contar o tempo de formas diferentes. Fronteiras, nomes e relações mudam ao longo da história. Datas históricas costumam ser imprecisas.

## Decisão

- Todas as datas são guardadas numa **escala interna única**: dias inteiros (`i64`) desde a época do mundo, podendo ser negativos.
- Cada data guarda também sua **precisão** (`day`, `month`, `year`, `decade`, `century`, `era`, `unknown`).
- **Calendários** são conversões de e para a escala interna, definidos em `calendars/<nome>.toml`. Um mundo pode ter vários.
- Intervalos de validade (`valid_from`, `valid_to`) podem ter extremos abertos.

## Consequências

- Comparar e ordenar datas é trivial, independentemente do calendário.
- Qualquer data pode ser exibida em qualquer calendário.
- Datas mais finas que um dia (horas) ficam fora do escopo por enquanto.

## Alternativas consideradas

- **Datas guardadas no calendário de origem**: comparar datas entre calendários exigiria conversões o tempo todo.
