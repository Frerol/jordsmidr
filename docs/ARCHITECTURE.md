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

[[detail_areas]]         # opcional, zero ou mais
id = "kell-city"
origin_m = [512000.0, 230000.0]   # canto inferior esquerdo, em coordenadas de mundo
width = 4000
height = 3000
cell_size_m = 2.0

[elevation]
sea_level_m = 0.0

[time]
seconds_per_day = 86400  # duração do dia no mundo
default_calendar = "reckoning-of-kings"

[tools.orography]
# parâmetros da ferramenta (ver docs/modules/orography.md)
```

## Pilar 1: espaço

### Grade

O núcleo define uma **grade abstrata** que converte entre coordenadas de mundo e células e sabe calcular distâncias e áreas. Há duas implementações:

| Tipo | Coordenadas de mundo | Uso |
|---|---|---|
| `flat` | metros (x para leste, y para norte, origem no canto inferior esquerdo, como no QGIS) | mundos regionais; implementada primeiro |
| `equirectangular` | longitude/latitude em graus | planetas inteiros; implementada junto com a tectônica |

A ordem das linhas num raster começa no topo (norte). Essa inversão em relação ao eixo y fica escondida dentro da grade: ferramentas e entidades só lidam com coordenadas de mundo.

### Resolução: grade base e áreas de detalhe

O mundo pode ter precisão até o nível de prédio, mas isso vale de formas diferentes para cada tipo de dado:

- **Vetores e entidades** usam coordenadas de mundo em `f64`, sem grade. Uma casa pode ser um ponto ou polígono com precisão de centímetros em qualquer lugar.
- **Rasters** não podem ter essa resolução no mundo inteiro (um continente de 4.000 km a 10 m por célula teria centenas de GB por camada). Por isso, um projeto tem:
  - uma **grade base**, que cobre o mundo inteiro numa resolução moderada;
  - zero ou mais **áreas de detalhe**, retângulos com resolução maior (por exemplo, uma cidade a 2 m por célula), declaradas no manifesto.

Tudo fica no **mesmo projeto** e no mesmo sistema de coordenadas. Cada camada raster declara a que grade pertence (`"grid": "base"` ou o `id` da área de detalhe). As ferramentas trabalham sobre uma grade por vez.

### Generalização por zoom

A visualização abstrai o mundo conforme o zoom, como em qualquer mapa:
- cada entidade tem uma **escala mínima** (`min_scale`) a partir da qual aparece: o reino em qualquer zoom, a cidade a partir de um nível, a casa só de perto;
- uma cidade aparece como ponto no zoom afastado e como bairros e prédios no zoom próximo;
- os rasters usam automaticamente a grade base ou uma área de detalhe, conforme o zoom.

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
  "grid": "base",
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

A proveniência permite detectar camadas **desatualizadas**: se o hash de uma entrada não bate mais com a camada atual, a saída provavelmente precisa ser refeita. Isso é **só um aviso** (no `status` e na interface): nada é bloqueado nem refeito automaticamente, e as ferramentas sempre rodam com as entradas atuais, funcionando normalmente mesmo com camadas desatualizadas.

## Pilar 2: tempo

### Escala interna

Todas as datas são guardadas numa escala única: **segundos inteiros (`i64`) desde a época do mundo**, que podem ser negativos. A época é um ponto arbitrário escolhido pelo usuário. Um `i64` em segundos cobre centenas de bilhões de anos.

A duração do dia é configurável (`seconds_per_day` no manifesto), já que um mundo de fantasia pode ter um dia diferente de 24 horas.

Datas históricas costumam ser imprecisas, então uma data guarda também a precisão:

```toml
date = { t = 9467280000, precision = "year" }     # "por volta do ano 300"
```

Precisões: `hour`, `day_part` (blocos de 1/4 de dia: madrugada, manhã, tarde, noite), `day`, `month`, `year`, `decade`, `century`, `era`, `unknown`.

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
valid_from: { t: 8485344000, precision: year }
valid_to:   { t: 10500192000, precision: year }
location: { entity: 1a7e… }    # ou coordenadas de mundo
min_scale: 4                   # nível de zoom a partir do qual aparece
relations:
  - { type: member_of, target: 0b44…, valid_from: { t: 9521280000, precision: year } }
  - { type: born_in,   target: 1a7e… }
---

Texto livre escrito pelo usuário.
```

- **`id` é a identidade**: UUID estável. Todos os links usam o `id`, então renomear o arquivo ou a entidade não quebra nada.
- **Relações** são guardadas na entidade de origem e podem ter intervalo de validade. Relações inversas são derivadas pelo índice, não duplicadas em arquivo.
- **`visibility`** permite exportar versões para jogadores sem o conteúdo do mestre.
- **Tipos de entidade** e seus campos são definidos por schemas no núcleo, com campos extras livres para o usuário.

### Geografia política

Fronteiras não são desenhadas por reino e por data. Elas são **derivadas** (ADR-0011):

1. **Unidades territoriais**: o autor divide o mapa uma vez em unidades pequenas e estáveis (províncias, condados, vales), guardadas como polígonos.
2. **Histórico de controle**: cada unidade tem uma lista de "quem controla, de quando até quando".
3. **Fronteiras derivadas**: a fronteira de uma entidade política numa data é a união das unidades que ela controla naquela data.
4. **Eventos**: um evento (um tratado, uma conquista) pode registrar transferências de unidades, de modo que a história política nasce dos eventos.
5. **Exceções**: zonas disputadas, territórios nômades e fronteiras vagas podem ter geometria desenhada à mão com intervalo de validade.

Assentamentos são entidades com fundação e abandono, **porte** que varia por períodos e, opcionalmente, **versões da mancha urbana** desenhadas em momentos-chave. Entre duas versões vale a mais recente, sem interpolação.

O autor registra só o que lhe interessa. Períodos sem informação ficam em branco. O detalhamento fica para o marco de geografia política.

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

- No Tauri, a janela é desenhada com HTML, CSS e JavaScript por um componente do próprio sistema operacional. O aplicativo roda offline, sem navegador e sem servidor. Isso permite usar bibliotecas prontas de mapa (MapLibre, Leaflet), linha do tempo e grafo.
- O lado Rust (`app/src-tauri`) expõe comandos que chamam os crates diretamente, sem processo auxiliar.
- A interface web mostra o mapa (camadas raster e vetoriais), a linha do tempo, o editor de entidades e o grafo de relações.
- Operações pesadas (gerar relevo, por exemplo) rodam em segundo plano com progresso e cancelamento.
- O framework da interface (JS puro ou um framework com build, como Svelte ou React) será decidido no marco do aplicativo e registrado num ADR.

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
