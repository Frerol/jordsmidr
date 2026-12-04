# Roadmap

## M0 — Fundação
- [ ] Estrutura do pacote Python (`pyproject.toml`, `jordsmidr/`)
- [ ] Leitura do `world.toml`
- [ ] Carregar e salvar heightmaps (PNG 8/16 bits ↔ float32)
- [ ] Heightmap de exemplo em `examples/`
- [ ] CLI básica com `typer` ou `argparse`

## M1 — Viewer com o heightmap cru
O objetivo é ver o mundo no navegador o quanto antes.
- [ ] Hillshade simples
- [ ] Rampa de cores por altitude
- [ ] Gerador de tiles
- [ ] `viewer/index.html` com Leaflet `CRS.Simple`
- [ ] `features.geojson` de exemplo com 2 ou 3 cidades
- [ ] Comando `serve`

## M2 — Montanhas
- [ ] Máscara de montanhas (do usuário ou por limiar de altitude)
- [ ] Ruído ridged multifractal com seed
- [ ] Erosão térmica com `numba`
- [ ] Comparação lado a lado antes/depois
- [ ] Ajuste dos parâmetros padrão

## M3 — Hidrologia importada
- [ ] Guia de exportação e importação no Gaea/Wilbur (em `docs/`)
- [ ] Importar a máscara de rios e lagos
- [ ] Renderizar a água nas camadas
- [ ] (Opcional) vetorizar os rios em GeoJSON

## M4 — Mapa rico
- [ ] Camadas de fronteiras, estradas e regiões
- [ ] Rótulos dependentes do zoom
- [ ] Barra de escala (`km_per_pixel`)
- [ ] Busca de lugares por nome
- [ ] Publicação no GitHub Pages

## Ideias futuras
- Erosão hidráulica leve para ravinas
- Máscara de biomas pintável
- Estilos de mapa alternativos (pergaminho, topográfico, satélite)
- Editor de features no próprio viewer
- Integração com o vault do Obsidian (popups com links para as notas)
- Migração das partes pesadas para Rust/GPU, se o desempenho exigir
