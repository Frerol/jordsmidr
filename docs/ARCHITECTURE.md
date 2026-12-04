# Arquitetura

## Princípios

- **Etapas desacopladas.** Cada etapa lê arquivos e escreve arquivos. Nenhuma depende do estado em memória de outra.
- **Bom o suficiente.** Montanhas convincentes à distância de um mapa, não simulação geológica.
- **Não reinventar a hidrologia.** Rios e bacias vêm de ferramentas externas.
- **Determinismo.** Toda geração procedural recebe uma `seed`, e a mesma entrada gera a mesma saída.
- **Parâmetros em arquivo.** As configurações ficam num arquivo TOML por projeto/mundo, não espalhadas no código.

## Formatos de dados

| Dado | Formato | Observações |
|---|---|---|
| Heightmap de entrada | PNG em tons de cinza, 8 ou 16 bits | Preto = nível mais baixo, branco = mais alto |
| Heightmap interno | `numpy.float32`, normalizado em 0–1 | Salvo como `.npy` ou PNG de 16 bits |
| Máscara de montanhas | PNG em tons de cinza (opcional) | Se ausente, é derivada da altitude do heightmap |
| Hidrologia | PNG/máscara ou vetor (GeoJSON) | Exportado do software externo |
| Camadas renderizadas | PNG RGB/RGBA | hillshade, cores, rios |
| Tiles | `{z}/{x}/{y}.png`, 256×256 | Pirâmide padrão XYZ |
| Elementos do mapa | GeoJSON | Coordenadas em pixels da imagem base, não lat/lon |
| Configuração | TOML | `world.toml` por mundo |

### Sistema de coordenadas

O mundo é plano e não usa projeção geográfica. As coordenadas são **pixels da imagem base em resolução máxima**, com origem no canto superior esquerdo. O Leaflet usa `CRS.Simple`, e o GeoJSON segue o mesmo sistema para que nomes e marcadores fiquem alinhados com o terreno.

Uma escala opcional em `world.toml` (ex.: `km_per_pixel`) permite mostrar distâncias e uma barra de escala.

## Etapa 1: terrain

Entrada: heightmap rudimentar. Saída: heightmap detalhado.

1. **Carregar e normalizar** o heightmap para float32 entre 0 e 1.
2. **Aumentar a resolução** (interpolação bicúbica) até a resolução alvo.
3. **Calcular a máscara de montanhas**: usar a máscara do usuário ou derivá-la de um limiar de altitude, com transição suave (smoothstep) para evitar bordas duras.
4. **Gerar o ruído ridged multifractal**: várias oitavas de `1 - |noise|`, com ganho que reduz as oitavas altas nas regiões baixas. É isso que forma as cristas e os cumes.
5. **Combinar**: `h = base + mascara * amplitude * ridged`.
6. **Aplicar a erosão térmica**: N iterações em que o material escorre para vizinhos quando a inclinação passa do ângulo de repouso (talus). Isso suaviza encostas impossíveis.
7. **Fazer a erosão hidráulica leve (opcional)**: poucas partículas, só para marcar ravinas. Não é a hidrologia do mundo.
8. **Normalizar e salvar** em PNG de 16 bits.

As etapas 4, 6 e 7 são as mais pesadas e devem usar `numba.njit`.

### Parâmetros principais (`[terrain]` em `world.toml`)

```toml
[terrain]
seed = 42
target_size = 4096          # lado da imagem final em pixels
mountain_threshold = 0.55   # altitude a partir da qual vira montanha (se não houver máscara)
ridge_octaves = 8
ridge_amplitude = 0.35
ridge_frequency = 4.0
thermal_iterations = 50
talus_angle = 0.008         # diferença máxima de altura entre vizinhos
hydraulic_droplets = 0      # 0 desliga a erosão hidráulica leve
```

## Etapa 2: hidrologia (externa)

O heightmap da etapa 1 é exportado em PNG de 16 bits e importado num software especializado (Gaea, Wilbur, World Machine). Os rios e lagos voltam como máscara PNG alinhada ao heightmap ou como linhas vetoriais.

O Jordsmidr só **importa e renderiza** esse resultado. Pode ser útil um utilitário para vetorizar uma máscara de rios em GeoJSON.

## Etapa 3: render

Camadas geradas a partir do heightmap final:

- **Hillshade**: iluminação a partir do gradiente, com fonte de luz no noroeste (azimute 315°, altitude 45°). Opcionalmente, multidirecional para ficar mais legível.
- **Mapa de cores**: rampa hipsométrica por altitude, opcionalmente modulada pela inclinação (rocha exposta em encostas íngremes) e por uma máscara de biomas.
- **Água**: nível do mar e rios/lagos importados.
- **Composição**: cores × hillshade (multiply/overlay), com água por cima.

O estilo visual (paleta, intensidade do sombreamento) fica em `[render]` no `world.toml`.

## Etapa 4: tiles

- A imagem composta em resolução máxima é o nível de zoom mais alto.
- Cada nível abaixo reduz a resolução pela metade até a imagem inteira caber em um tile de 256×256.
- Saída em `output/<mundo>/tiles/{z}/{x}/{y}.png`.
- Alternativa: `gdal2tiles.py --profile=raster`.

## Etapa 5: viewer

Site estático, sem backend:

- Leaflet com `CRS.Simple` e `L.tileLayer` apontando para os tiles.
- Uma camada GeoJSON por tipo: cidades, fronteiras, estradas, regiões, pontos de interesse.
- Popups com nome e descrição, e futuramente links para notas de worldbuilding.
- Controle de camadas para ligar e desligar cada grupo.
- Rótulos que aparecem conforme o zoom (cidades pequenas só em zoom alto).
- Pode ser publicado no GitHub Pages.

### Esquema mínimo de uma feature

```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [2048, 1536] },
  "properties": {
    "name": "Nome da cidade",
    "kind": "city",
    "min_zoom": 2,
    "description": "Texto curto exibido no popup."
  }
}
```

## Interface de linha de comando (planejada)

```bash
jordsmidr terrain  world.toml          # etapa 1
jordsmidr render   world.toml          # etapa 3
jordsmidr tiles    world.toml          # etapa 4
jordsmidr build    world.toml          # 1 → 3 → 4
jordsmidr serve    world.toml          # servidor local para o viewer
```
