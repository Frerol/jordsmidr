# CLAUDE.md

Instruções para agentes de IA (Claude Code, Codex etc.) que trabalham neste repositório.

## Contexto

Jordsmidr transforma um heightmap rudimentar num mundo de fantasia navegável na web. Leia `README.md` e `docs/ARCHITECTURE.md` antes de mudanças estruturais. O plano de trabalho está em `docs/ROADMAP.md`.

## Idioma

- Converse com o usuário em **português**.
- Documentação em português.
- Código, nomes de variáveis, funções e mensagens de commit em **inglês**.

## Regras do projeto

- **Etapas desacopladas**: terrain, render, tiles e viewer se comunicam só por arquivos.
- **Não implementar hidrologia completa.** Rios vêm de ferramentas externas; aqui só se importam e renderizam.
- **Realismo suficiente, não extremo.** Prefira soluções simples e rápidas.
- **Determinismo**: todo processo aleatório recebe `seed`.
- **Parâmetros no `world.toml`**, não fixos no código.
- Laços pesados sobre arrays usam `numba.njit`. O resto fica em numpy vetorizado.
- Heightmaps internos em `float32` normalizados entre 0 e 1. Exportação em PNG de 16 bits.
- Coordenadas do viewer e do GeoJSON = pixels da imagem base (Leaflet `CRS.Simple`).
- O viewer é estático (HTML/JS puro, sem build step), publicável no GitHub Pages.
- Não versionar `output/` nem arquivos gerados grandes.

## Fluxo de trabalho

- Trabalhe um marco do roadmap por vez e marque as caixas concluídas em `docs/ROADMAP.md`.
- Ao adicionar um algoritmo, documente os parâmetros em `docs/ARCHITECTURE.md`.
- Toda função de geração deve ter um teste mínimo com `pytest` (formato, faixa de valores, determinismo com a mesma seed).
- Para mudanças visuais, gere uma imagem de comparação em `output/` e mostre ao usuário.
