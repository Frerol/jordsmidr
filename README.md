# Jordsmidr

> *Jarðsmiðr* — "ferreiro da terra", em nórdico antigo.

Ferramenta para criar mundos de fantasia navegáveis: transforma um heightmap rudimentar em terreno com montanhas convincentes e publica o resultado como um mapa web interativo, no estilo Google Maps (zoom, pan, camadas e marcadores), mas sem a pretensão de chegar no nível de detalhe dele.

## Objetivo

1. Partir de um **heightmap rudimentar** desenhado à mão (PNG em tons de cinza).
2. Gerar **montanhas minimamente realistas**, com cristas, cumes e encostas plausíveis. Realismo extremo não é meta.
3. Importar a **hidrologia** (rios, lagos, bacias) de softwares especializados, sem reimplementá-la aqui.
4. Renderizar **camadas visuais**: relevo sombreado, cores por altitude/bioma, rios.
5. Cortar tudo em **tiles** e exibir num **visualizador web** com camadas de dados editáveis: cidades, fronteiras, estradas, pontos de interesse.

## Pipeline

```
heightmap rudimentar (PNG)
        │
        ▼
[1] terrain   → montanhas: máscara + ruído ridged multifractal + erosão térmica
        │
        ▼
[2] hidrologia externa (Gaea / Wilbur / World Machine) → rios, lagos
        │
        ▼
[3] render    → hillshade, mapa de cores, composição de camadas
        │
        ▼
[4] tiles     → pirâmide de tiles {z}/{x}/{y}.png
        │
        ▼
[5] viewer    → Leaflet (CRS.Simple) + GeoJSON com nomes e marcadores
```

Cada etapa é independente e lê/escreve arquivos. Dá para rodar o visualizador com o heightmap rudimentar desde o início e melhorar o terreno depois, sem refazer o resto.

## Estrutura planejada

```
jordsmidr/
├── jordsmidr/            # pacote Python
│   ├── terrain/          # geração de montanhas, ruído, erosão
│   ├── render/           # hillshade, colormaps, composição
│   ├── tiles/            # geração da pirâmide de tiles
│   └── cli.py            # linha de comando
├── viewer/               # visualizador web estático (Leaflet)
│   ├── index.html
│   └── data/features.geojson
├── examples/             # heightmaps de exemplo
├── docs/                 # arquitetura, roadmap, decisões
└── output/               # resultados gerados (fora do git)
```

## Stack

- **Python 3.11+**: `numpy`, `numba` (desempenho), `Pillow`, `scipy`
- **Tiles**: gerador próprio em Python, ou `gdal2tiles` como alternativa
- **Visualizador**: HTML/JS estático com [Leaflet](https://leafletjs.com/) em `CRS.Simple`

## Status

🚧 Fase inicial: só a documentação. Veja [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Documentação

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): etapas, formatos de dados e algoritmos
- [`docs/ROADMAP.md`](docs/ROADMAP.md): marcos de desenvolvimento
- [`CLAUDE.md`](CLAUDE.md): instruções para agentes de IA que trabalham no repositório
