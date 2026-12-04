# ADR-0006: Rasters internos em TIFF float32

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

As camadas raster precisam de precisão de ponto flutuante, sinal (batimetria) e legibilidade fora do programa, sem dependências pesadas num aplicativo desktop.

## Decisão

- Rasters internos em **TIFF float32 de uma banda**, lidos e gravados pelo crate `tiff`.
- Metadados (tipo, unidade, grade, proveniência) num arquivo `.layer.json` ao lado.
- **PNG/RAW de 16 bits** só na exportação para ferramentas externas.
- **GeoTIFF** como exportação opcional para o QGIS, em versão futura.

## Consequências

- Sem dependência de GDAL no produto.
- Os arquivos abrem em ferramentas científicas e de imagem comuns e no laboratório Python (`tifffile`).
- Mundos muito grandes podem exigir um formato em blocos (por exemplo, Zarr) no futuro; isso seria um ADR novo.

## Alternativas consideradas

- **PNG 16 bits**: inteiro, perde precisão e sinal.
- **NPY**: ilegível fora do Python.
- **GeoTIFF via GDAL**: georreferenciado, mas pesado de empacotar.
- **Zarr**: ótimo para mundos enormes, menos interoperável. Fica como opção futura.
