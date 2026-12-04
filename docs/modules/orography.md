# Ferramenta: orografia

Crate: `jordsmidr-orography`. Primeira ferramenta a ser implementada.

## Objetivo

Transformar um heightmap rudimentar desenhado à mão num relevo com montanhas minimamente realistas (cristas, cumes, encostas plausíveis), pronto para ser enviado a uma ferramenta externa de hidrologia. Realismo extremo não é meta.

## Entradas e saídas

| Camada | Direção | Tipo | Obrigatória |
|---|---|---|---|
| `sketch` | entrada | `height` (m) | sim |
| `mountain_mask` | entrada | `mask` (0–1) | não; se ausente, é derivada da altitude |
| `orography` | saída | `height` (m) | — |
| `mountain_mask_derived` | saída | `mask` (0–1) | só quando a máscara foi derivada |

O `sketch` geralmente vem de um PNG em tons de cinza importado com `jordsmidr layer import`, que converte para metros a partir de uma faixa informada (por exemplo, preto = −4000 m, branco = 3000 m).

No futuro, a máscara de montanhas poderá vir da ferramenta de tectônica, junto com a orientação das cristas e a idade de cada orogenia. A orografia não depende da tectônica: ela só lê a camada, venha de onde vier.

## Algoritmo

1. **Reamostrar** o `sketch` para a resolução da grade (interpolação bicúbica).
2. **Obter a máscara de montanhas**: usar `mountain_mask` ou derivá-la por limiar de altitude, com transição suave (smoothstep) para evitar bordas duras.
3. **Gerar ruído ridged multifractal**: várias oitavas de `1 - |noise|`, com ganho que reduz as oitavas altas nas regiões baixas. É isso que forma as cristas e os cumes.
4. **Combinar**: `h = base + mascara * amplitude * ridged`.
5. **Erosão térmica**: N iterações em que o material escorre para os vizinhos quando a inclinação passa do ângulo de repouso. Suaviza encostas impossíveis.
6. **Erosão hidráulica leve (opcional)**: poucas gotas, só para marcar ravinas. Não é a hidrologia do mundo.
7. **Gravar** a camada `orography` com metadados e proveniência.

Os passos 3, 5 e 6 são os mais pesados e devem ser paralelizados (por exemplo, com `rayon`).

## Parâmetros (`[tools.orography]` em `world.toml`)

```toml
[tools.orography]
mountain_threshold_m = 800.0   # altitude a partir da qual vira montanha (sem máscara)
mask_transition_m = 300.0      # largura da transição suave da máscara
ridge_octaves = 8
ridge_amplitude_m = 2500.0     # altura máxima acrescentada pelas cristas
ridge_wavelength_m = 40000.0   # comprimento de onda da oitava mais grossa
thermal_iterations = 50
talus_angle_deg = 35.0         # ângulo de repouso
hydraulic_droplets = 0         # 0 desliga a erosão hidráulica leve
```

A seed vem do `seed` do manifesto, combinada com o nome da ferramenta, para que ferramentas diferentes não compartilhem a mesma sequência aleatória.

Os valores padrão serão ajustados no laboratório (`lab/`) antes da implementação em Rust.

## Testes mínimos

- A saída tem a forma da grade e não contém NaN.
- Fora da máscara, o relevo difere do `sketch` só pela erosão.
- A mesma entrada com a mesma seed gera exatamente a mesma saída; seeds diferentes geram saídas diferentes.
- A erosão térmica não deixa inclinações acima do ângulo de repouso (com tolerância).
