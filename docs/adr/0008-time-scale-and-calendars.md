# ADR-0008: Escala de tempo única com vários calendários

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Culturas diferentes de um mesmo mundo podem contar o tempo de formas diferentes. Fronteiras, nomes e relações mudam ao longo da história. Datas históricas costumam ser imprecisas.

## Decisão

- Todas as datas são guardadas numa **escala interna única**: segundos inteiros (`i64`) desde a época do mundo, podendo ser negativos.
- A **duração do dia** é configurável no manifesto (`seconds_per_day`, padrão 86400).
- Cada data guarda também sua **precisão** (`hour`, `day_part`, `day`, `month`, `year`, `decade`, `century`, `era`, `unknown`). `day_part` são blocos de 1/4 de dia (madrugada, manhã, tarde, noite).
- **Calendários** são conversões de e para a escala interna, definidos em `calendars/<nome>.toml`. Um mundo pode ter vários.
- Intervalos de validade (`valid_from`, `valid_to`) podem ter extremos abertos.

## Consequências

- Comparar e ordenar datas é trivial, independentemente do calendário.
- Qualquer data pode ser exibida em qualquer calendário.
- É possível ordenar acontecimentos dentro de um mesmo dia ("o cerco começou de manhã, a cidade caiu à noite").
- Um `i64` em segundos cobre centenas de bilhões de anos, sem limite prático.

## Alternativas consideradas

- **Datas guardadas no calendário de origem**: comparar datas entre calendários exigiria conversões o tempo todo.
