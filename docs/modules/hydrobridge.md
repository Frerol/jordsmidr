# Ferramenta: ponte com a hidrologia

Crate: `jordsmidr-hydrobridge`.

## Objetivo

O Jordsmidr não simula hidrologia. Esta ferramenta cuida das duas pontas da ida e volta com softwares especializados (Gaea, World Machine, Wilbur e outros):

1. **Exportar** uma camada de altura no formato e na escala que a ferramenta externa espera.
2. **Importar** de volta o que ela produziu (relevo erodido, fluxo acumulado, máscaras de rios e lagos) como camadas do projeto, sem sobrescrever o original.

## Exportação

- Formatos: PNG de 16 bits e RAW de 16 bits (little-endian), com a faixa de altitudes mapeada para 0–65535.
- Um arquivo `export.json` acompanha o pacote com a faixa de altitudes, o tamanho da célula e o nível do mar, para que a importação reverta o mapeamento.
- Recortes: exportar só uma região, com borda extra opcional para evitar artefatos nas margens.
- Em mundos esféricos, a exportação sempre gera recortes planos projetados.
- Perfis por ferramenta (`--tool gaea`, `--tool wilbur`…) ajustam resolução, formato e orientação conforme o que cada uma aceita melhor.

## Importação

- Alturas de volta em metros, usando o `export.json` do pacote correspondente.
- Máscaras de rios e lagos como camadas `mask`.
- Fluxo acumulado como camada `scalar`.
- A proveniência registra `"tool": "import"`, a ferramenta externa e o pacote de exportação de origem.
- Utilitário opcional: vetorizar uma máscara de rios em GeoJSON.

## Comparação

`jordsmidr hydro diff` gera uma camada com a diferença entre o relevo enviado e o que voltou, para ver o quanto a ferramenta externa alterou o terreno.

## Pendências

- Um guia de exportação e importação para cada ferramenta externa suportada, em `docs/guides/`.
