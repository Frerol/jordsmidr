# ADR-0005: Alturas em metros, float32

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O desenho original guardava alturas normalizadas entre 0 e 1. Tectônica, clima (gradiente térmico com a altitude), medições e a ponte com ferramentas externas precisam de valores físicos.

## Decisão

Alturas e profundidades são guardadas em **metros, float32, com sinal**. O nível do mar é configurável no manifesto (`sea_level_m`). A normalização para 0–1 ou 0–65535 acontece só na exportação.

## Consequências

- Ferramentas usam os valores diretamente nas contas físicas.
- Parâmetros de ferramentas ficam em unidades físicas (`ridge_amplitude_m`, `talus_angle_deg`), mais intuitivos.
- A importação de um PNG exige informar a faixa de altitudes que ele representa.

## Alternativas consideradas

- **Normalizado 0–1 com escala no manifesto**: compatível com PNG, mas obriga toda ferramenta a converter.
