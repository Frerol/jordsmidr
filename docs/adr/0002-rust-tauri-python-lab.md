# ADR-0002: Rust no núcleo, Tauri no desktop, Python como laboratório

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O produto é um aplicativo desktop para outros usuários, com processamento numérico pesado (ruído, erosão, tectônica) e uma interface rica (mapa editável, linha do tempo, grafo de relações). O desenho original previa Python com numpy e numba.

## Decisão

- **Rust** para o núcleo, as ferramentas e a CLI, num workspace Cargo.
- **Tauri** para o aplicativo desktop: interface em tecnologias web, chamando os crates Rust diretamente.
- **Python** apenas como laboratório (`lab/`) para prototipar e ajustar algoritmos, fora do produto distribuído.

## Consequências

- Distribuição em binário único, sem empacotar um runtime Python com numpy e numba.
- A interface chama o núcleo sem processo auxiliar nem protocolo de comunicação.
- Tipos fortes nos contratos de dados (`serde`), verificados pelo compilador.
- Desempenho nativo; paralelismo com `rayon`.
- Iteração de algoritmos mais lenta em Rust, compensada pelo laboratório Python.
- Ecossistema científico menor que o do Python: algumas rotinas serão escritas à mão.
- O mantenedor precisa aprender Rust.

## Alternativas consideradas

- **Tauri + Python como processo auxiliar**: três linguagens e o problema de empacotar Python permanece. Descartada.
- **Electron + Python**: mesmos problemas, com instalador mais pesado.
- **Python + PySide6 (Qt)**: uma linguagem só, mas interface de mapa e linha do tempo mais trabalhosa e empacotamento ainda problemático.
