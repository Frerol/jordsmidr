# Jordsmidr

> *Jarðsmiðr* — "ferreiro da terra", em nórdico antigo.

Suíte de ferramentas para criar e gerenciar mundos de fantasia. Cada ferramenta resolve uma parte do mundo (relevo, tectônica, clima, geografia política, história, personagens) e todas conversam entre si por um formato de projeto comum.

O diferencial é que **tudo tem lugar e data**. A geografia é dado de verdade, não uma imagem decorativa, e a história é uma linha do tempo estruturada. Isso permite ver as fronteiras de um ano qualquer, saber onde um personagem estava num evento ou listar o que aconteceu numa região.

## Módulos

| Módulo | O que faz |
|---|---|
| **Geografia física** | Gera e processa dados: orografia a partir de um heightmap rudimentar, tectônica de placas, ponte com ferramentas externas de hidrologia, clima |
| **Geografia política** | Entidades políticas, fronteiras que mudam no tempo, assentamentos, estradas |
| **Crônica** | Calendários customizados (vários por mundo), eras, eventos, linha do tempo |
| **Códex** | Entidades escritas pelo usuário: personagens, facções, culturas, religiões, espécies, artefatos, ligadas entre si, a lugares e a datas |

A geração automática de nomes e textos não está excluída, mas fica para depois do núcleo.

## Princípios

- **O mundo é uma pasta.** Arquivos de texto e rasters abertos, legíveis sem o programa, versionáveis em git e sincronizáveis por Dropbox, Drive ou Syncthing.
- **Ferramentas independentes, contrato comum.** Cada ferramenta lê e escreve camadas e entidades do projeto. Nenhuma depende de outra.
- **Base, não produto final.** As ferramentas físicas entregam dados (alturas em metros, máscaras, vetores) para o usuário usar onde quiser, inclusive no QGIS.
- **Realismo suficiente.** Plausibilidade, não simulação científica.
- **Não reinventar a hidrologia.** Rios e bacias vêm de ferramentas especializadas (Gaea, World Machine, Wilbur). Aqui eles são exportados, importados e gerenciados.
- **Determinismo.** Todo processo aleatório recebe uma `seed`.

## Stack

- **Rust**: núcleo e ferramentas (workspace Cargo), CLI.
- **Tauri**: aplicativo desktop, com a interface em tecnologias web.
- **Python**: só como laboratório para prototipar algoritmos (`lab/`), fora do produto distribuído.

## Status

🚧 Fase de escopo e arquitetura. Ainda não há código. Veja [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Documentação

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): núcleo, contratos de dados e organização do código
- [`docs/adr/`](docs/adr/): registro das decisões de arquitetura
- [`docs/modules/`](docs/modules/): documentação de cada ferramenta
- [`docs/ROADMAP.md`](docs/ROADMAP.md): marcos de desenvolvimento
- [`CLAUDE.md`](CLAUDE.md): instruções para agentes de IA que trabalham no repositório
