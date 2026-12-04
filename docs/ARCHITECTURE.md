# Arquitetura

Este documento descreve o núcleo, os contratos de dados e a organização do código. As decisões que levaram a ele estão em [`adr/`](adr/).

## Princípios

- **O mundo é uma pasta.** Todo o estado de um mundo fica em arquivos abertos dentro de uma pasta de projeto. O programa nunca é a única forma de ler os dados.
- **Ferramentas desacopladas.** Cada ferramenta depende só do núcleo e se comunica com as outras exclusivamente por camadas e entidades gravadas no projeto.
- **Contratos versionados.** Manifesto, metadados de camadas e entidades levam `schema_version`. Mudanças de formato vêm com migração explícita.
- **Espaço e tempo como pilares.** Tudo que existe no mundo pode ter localização e intervalo de validade.
- **Determinismo.** Mesma entrada, mesmos parâmetros e mesma `seed` geram a mesma saída, bit a bit.
- **Parâmetros em arquivo.** Configurações ficam no `world.toml`, não no código.
- **Diffs limpos.** Arquivos de texto são gravados de forma determinística (chaves ordenadas, formatação fixa), para que git e ferramentas de sincronização mostrem só o que mudou.

## Organização do código

```
jordsmidr/
├── Cargo.toml                  # workspace
├── crates/
│   ├── jordsmidr-core/         # projeto, espaço, tempo, entidades, proveniência
│   ├── jordsmidr-orography/    # relevo
│   ├── jordsmidr-hydrobridge/  # exportação/importação para hidrologia externa
│   ├── jordsmidr-tectonics/    # (futuro) placas e orogenias
│   ├── jordsmidr-climate/      # (futuro) clima e biomas
│   └── jordsmidr-cli/          # binário `jordsmidr`
├── app/                        # aplicativo Tauri
│   ├── src-tauri/              # lado Rust: comandos que chamam os crates
│   └── ui/                     # interface web
├── lab/                        # laboratório Python (fora do produto)
├── examples/                   # mundos e heightmaps de exemplo
└── docs/
```

### Regras de dependência

```
            jordsmidr-core
           ▲      ▲       ▲
           │      │       │
   orography  hydrobridge  tectonics  …   (ferramentas)
           ▲      ▲       ▲
           └──────┼───────┘
              cli / app                    (composição)
```

- Ferramentas dependem de `jordsmidr-core` e de crates externos. **Nunca** umas das outras.
- `jordsmidr-cli` e `app/src-tauri` são as únicas camadas que conhecem várias ferramentas e as compõem.
- `lab/` não é dependência de nada. Ele lê e escreve os mesmos formatos de arquivo, mas o produto não depende dele.

### Estrutura interna de uma ferramenta

Cada crate de ferramenta separa:
1. **Algoritmo puro**: funções sobre arrays e estruturas em memória, sem E/S. É onde ficam os testes de formato, faixa e determinismo.
2. **Adaptador de projeto**: lê as camadas de entrada, chama o algoritmo, grava as camadas de saída com metadados e proveniência.
3. **Parâmetros**: uma struct `serde` que corresponde à seção da ferramenta no `world.toml`, com valores padrão documentados.

Assim, cada algoritmo pode ser usado tanto dentro de um projeto quanto de forma avulsa (arquivo de entrada → arquivo de saída).

## Projeto de mundo

```
meu-mundo/
├── world.toml                  # manifesto
├── calendars/
│   └── <calendario>.toml
├── layers/
│   ├── <camada>.tif            # raster float32
│   ├── <camada>.geojson        # vetor
│   └── <camada>.layer.json     # metadados de cada camada
├── entities/
│   └── <tipo>/<slug>.md        # uma entidade por arquivo
├── exports/                    # pacotes gerados para ferramentas externas (fora do git)
└── .jordsmidr/                 # cache e índice reconstruíveis (fora do git)
    └── index.sqlite
```

### Manifesto (`world.toml`)

```toml
schema_version = 1
name = "Meu Mundo"
seed = 42

[grid]
kind = "flat"            # "flat" ou "equirectangular"
width = 4096             # células
height = 4096
cell_size_m = 250.0      # só para "flat"
# planet_radius_m = 6.371e6   # só para "equirectangular"

[elevation]
sea_level_m = 0.0

[time]
default_calendar = "reckoning-of-kings"

[tools.orography]
# parâmetros da ferramenta (ver docs/modules/orography.md)
```

## Pilar 1: espaço

### Grade

O núcleo define uma **grade abstrata** que converte entre coordenadas de mundo e células e sabe calcular distâncias e áreas. Há duas implementações:

| Tipo | Coordenadas de mundo | Uso |
|---|---|---|
| `flat` | metros (x para leste, y para sul, origem no canto superior esquerdo) | mundos regionais; implementada primeiro |
| `equirectangular` | longitude/latitude em graus | planetas inteiros; implementada junto com a tectônica |

Todas as camadas raster de um projeto usam a grade do manifesto. Recortes regionais em resolução maior são **subprojetos** com grade própria e referência ao projeto pai.

Ferramentas externas de hidrologia trabalham no plano. Num mundo esférico, a exportação sempre gera recortes planos projetados.

### Camadas raster

- Formato: **TIFF float32** de uma banda, lido e gravado pelo crate `tiff`.
- Alturas e profundidades em **metros**, com sinal (batimetria negativa).
- Máscaras em float32 de 0 a 1. Camadas categóricas em inteiros com tabela de classes nos metadados.
- `nodata` declarado nos metadados quando aplicável.

### Camadas vetoriais

- Formato: **GeoJSON**, com coordenadas no sistema de coordenadas de mundo da grade (metros ou graus), nunca em pixels. Assim, as camadas vetoriais sobrevivem a mudanças de resolução.

### Metadados de camada (`<camada>.layer.json`)

```json
{
  "schema_version": 1,
  "name": "orography",
  "kind": "height",
  "dtype": "float32",
  "unit": "m",
  "nodata": null,
  "grid": "world",
  "provenance": {
    "tool": "jordsmidr-orography",
    "tool_version": "0.1.0",
    "seed": 42,
    "params": { "ridge_octaves": 8 },
    "inputs": [
      { "layer": "sketch", "sha256": "…" },
      { "layer": "mountain_mask", "sha256": "…" }
    ]
  }
}
```

`kind` pode ser `height`, `mask`, `scalar`, `categorical` ou `vector`. A origem pode ser uma ferramenta, uma pintura manual (`"tool": "manual"`) ou uma importação (`"tool": "import"`, com a ferramenta externa indicada).

A proveniência permite detectar camadas **desatualizadas**: se o hash de uma entrada não bate mais com a camada atual, a saída precisa ser refeita. Isso substitui um sistema de build.

## Pilar 2: tempo

### Escala interna

Todas as datas são guardadas numa escala única: **dias inteiros (`i64`) desde a época do mundo**, que pode ser negativa. A época é um ponto arbitrário escolhido pelo usuário.

Datas históricas costumam ser imprecisas, então uma data guarda também a precisão:

```toml
date = { day = 109574, precision = "year" }     # "por volta do ano 300"
```

Precisões: `day`, `month`, `year`, `decade`, `century`, `era`, `unknown`.

Intervalos de validade (`valid_from`, `valid_to`) usam o mesmo formato, e qualquer extremo pode ficar em aberto.

### Calendários

Um mundo pode ter **vários calendários simultâneos**. Cada um é uma conversão de e para a escala interna, definida em `calendars/<nome>.toml`: dias por semana, meses e suas durações, regra de anos bissextos, eras e o dia da escala interna que corresponde ao início do calendário. A interface exibe qualquer data em qualquer calendário.

## Pilar 3: entidades

### Arquivo de entidade

Cada entidade é um **arquivo Markdown com frontmatter**, um arquivo por entidade, em `entities/<tipo>/<slug>.md`:

```markdown
---
schema_version: 1
id: 6f1c2a9e-3b7d-4c1e-9a52-8d0f4e7b1c33
type: character
name: Halvard Ironside
visibility: public          # public | gm | private
valid_from: { day: 98210, precision: year }
valid_to:   { day: 121530, precision: year }
location: { entity: 1a7e… }    # ou coordenadas de mundo
relations:
  - { type: member_of, target: 0b44…, valid_from: { day: 110200, precision: year } }
  - { type: born_in,   target: 1a7e… }
---

Texto livre escrito pelo usuário.
```

- **`id` é a identidade**: UUID estável. Todos os links usam o `id`, então renomear o arquivo ou a entidade não quebra nada.
- **Relações** são guardadas na entidade de origem e podem ter intervalo de validade. Relações inversas são derivadas pelo índice, não duplicadas em arquivo.
- **`visibility`** permite exportar versões para jogadores sem o conteúdo do mestre.
- **Tipos de entidade** e seus campos são definidos por schemas no núcleo, com campos extras livres para o usuário.

### Entidades com geometria no tempo

Entidades políticas (reinos, províncias) têm geometria que muda. Elas referenciam **versões de geometria**, cada uma com seu intervalo de validade, guardadas como GeoJSON em `layers/`. O detalhamento fica para o marco de geografia política.

### Índice

`.jordsmidr/index.sqlite` é um **cache reconstruível** a partir dos arquivos: busca por texto, relações inversas, consultas por região e por intervalo de tempo. Ele nunca é a fonte de verdade e fica fora do git. Se for apagado, é recriado.

## Compartilhamento

O modelo de compartilhamento é **sincronização de pastas e git**. Colaboração em tempo real está fora do escopo. Para isso funcionar bem:
- um arquivo por entidade, nunca arquivos gigantes;
- IDs estáveis;
- gravação determinística de texto;
- cache e exportações fora do controle de versão;
- rasters grandes em Git LFS quando o mundo estiver num repositório.

Formas previstas de compartilhar: pasta sincronizada, repositório git, pacote `.zip` do mundo e publicação somente leitura (site estático filtrado por visibilidade).

## Aplicativo (Tauri)

- O lado Rust (`app/src-tauri`) expõe comandos que chamam os crates diretamente, sem processo auxiliar.
- A interface web mostra o mapa (camadas raster e vetoriais), a linha do tempo, o editor de entidades e o grafo de relações.
- Operações pesadas (gerar relevo, por exemplo) rodam em segundo plano com progresso e cancelamento.
- A tecnologia da interface (JS puro ou framework com build) será decidida no marco do aplicativo e registrada num ADR.

## CLI

Toda ferramenta é acessível pela linha de comando, o que permite automação e testes sem a interface:

```bash
jordsmidr new <pasta>                      # cria um projeto
jordsmidr layer import <arquivo> --as sketch
jordsmidr orography run                    # gera a camada de relevo
jordsmidr hydro export --tool gaea
jordsmidr hydro import <arquivo> --as rivers
jordsmidr status                           # camadas desatualizadas, validação
jordsmidr index rebuild
```

## Laboratório Python (`lab/`)

- Notebooks e scripts para prototipar e ajustar algoritmos (ruído, erosão, tectônica) com iteração rápida.
- Lê e grava os mesmos formatos (TIFF float32 + `.layer.json`), então dá para comparar a saída do protótipo com a do crate Rust.
- Um algoritmo validado no laboratório é portado para Rust com os mesmos nomes de parâmetros.
- Pode usar numpy, numba, scipy e o que for útil. Nada do produto depende dele.

## Testes

- **Unidade** (`cargo test`): toda função de geração tem teste de formato, faixa de valores e determinismo com a mesma seed.
- **Contrato**: cada ferramenta lê e grava camadas válidas segundo o schema.
- **Integração**: pipeline mínimo num projeto pequeno em `examples/`.
- **Ida e volta**: ler e gravar entidades e manifestos sem alterar bytes.
- CI no GitHub Actions: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test`.
