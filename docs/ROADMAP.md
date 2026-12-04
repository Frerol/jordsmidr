# Roadmap

Os marcos seguem a ordem de interesse: primeiro a orografia e a ida e volta com a hidrologia, depois o aplicativo, e então a gestão do mundo (entidades, tempo, política). A tectônica e o clima vêm depois, junto com a grade esférica.

## M0 — Fundação
- [ ] Workspace Cargo com `jordsmidr-core` e `jordsmidr-cli`
- [ ] CI no GitHub Actions (`fmt`, `clippy`, `test`)
- [ ] Manifesto `world.toml` com `schema_version` (leitura, validação, gravação determinística)
- [ ] Interface da grade abstrata + implementação `flat` (x leste, y norte, origem inferior esquerda)
- [ ] Camadas referenciam sua grade (base ou área de detalhe), mesmo que só a base exista por enquanto
- [ ] Camadas raster: leitura e gravação de TIFF float32 + `.layer.json`
- [ ] Proveniência com hash das entradas e aviso de camadas desatualizadas (sem bloquear nada)
- [ ] Seed derivada por ferramenta a partir da seed do mundo
- [ ] CLI: `new`, `layer import` (PNG 8/16 bits → metros), `layer export`, `status`
- [ ] Projeto de exemplo em `examples/` com um heightmap rudimentar
- [ ] Estrutura do `lab/` (ambiente Python, leitura e gravação dos formatos do projeto)

## M1 — Orografia
- [ ] Protótipo no `lab/` e ajuste dos parâmetros padrão
- [ ] Crate `jordsmidr-orography`: máscara (dada ou derivada), ruído ridged multifractal, combinação
- [ ] Erosão térmica paralelizada
- [ ] Erosão hidráulica leve (opcional)
- [ ] CLI `orography run`
- [ ] Imagem de comparação antes/depois (hillshade) para validação visual
- [ ] Testes de formato, faixa, determinismo e ângulo de repouso

## M2 — Ponte com a hidrologia
- [ ] Exportação PNG/RAW 16 bits + `export.json`, com recorte opcional
- [ ] Importação de relevo, máscaras e fluxo acumulado de volta em metros
- [ ] `hydro diff` entre o relevo enviado e o recebido
- [ ] Guia para pelo menos uma ferramenta externa (Gaea ou Wilbur) em `docs/guides/`
- [ ] (Opcional) vetorizar rios em GeoJSON

## M3 — Aplicativo desktop (casca)
- [ ] ADR do framework da interface (JS puro ou framework com build)
- [ ] Projeto Tauri em `app/` chamando os crates
- [ ] Abrir e criar projetos
- [ ] Visualização de camadas raster (relevo sombreado, máscaras) e vetoriais, com zoom e pan
- [ ] Ferramentas de inspeção: altitude no cursor, perfil de elevação, distância, área, hipsometria
- [ ] Rodar ferramentas em segundo plano com progresso e cancelamento
- [ ] Indicação de camadas desatualizadas

## M4 — Entidades (códex)
- [ ] Schemas de tipos de entidade no núcleo (lugar, personagem, facção, cultura, religião…)
- [ ] Leitura e gravação de entidades Markdown com frontmatter, ida e volta sem alterar bytes
- [ ] Relações tipadas e validação (links quebrados, IDs duplicados)
- [ ] Índice SQLite reconstruível com busca por texto e relações inversas
- [ ] Detecção de mudanças feitas fora do programa
- [ ] Editor de entidades no aplicativo
- [ ] Entidades com localização exibidas no mapa
- [ ] Generalização por zoom com `min_scale`
- [ ] Campo de visibilidade e filtros

## M5 — Crônica
- [ ] Escala de tempo interna em segundos, duração do dia configurável, datas com precisão (de `hour` e `day_part` a `era`)
- [ ] Calendários customizados em TOML, vários por mundo
- [ ] Eventos ligados a lugares e entidades
- [ ] Linha do tempo no aplicativo com filtros por região, entidade e era
- [ ] Intervalos de validade em entidades e relações

## M6 — Geografia política
- [ ] Unidades territoriais (polígonos estáveis) e edição no aplicativo
- [ ] Histórico de controle por unidade e fronteiras derivadas por data
- [ ] Eventos que transferem unidades
- [ ] Geometrias de exceção (zonas disputadas, territórios vagos)
- [ ] Assentamentos com porte por período e versões da mancha urbana
- [ ] Estradas
- [ ] Controle deslizante de tempo no mapa
- [ ] Subdivisão de unidades com versionamento da divisão

## M7 — Tectônica e grade esférica
- [ ] Implementação da grade `equirectangular`
- [ ] Placas desenhadas pelo usuário com tipo de crosta, idade e movimento (polo de Euler)
- [ ] Classificação de fronteiras (convergente, divergente, transformante) e velocidades relativas
- [ ] Máscaras de orogenia com tipo, orientação das cristas e idade, consumíveis pela orografia
- [ ] Exportação de recortes planos projetados para a hidrologia
- [ ] Batimetria: plataforma, talude, dorsais e fossas

## M8 — Clima
- [ ] Temperatura por latitude e altitude
- [ ] Ventos predominantes e chuva orográfica com sombra de chuva
- [ ] Correntes oceânicas simplificadas
- [ ] Classificação de Köppen e máscara de biomas

## Ideias futuras
- Simulação tectônica completa como modo opcional
- Litologia e resistência das rochas alimentando a erosão
- Áreas de detalhe em alta resolução (até o nível de prédio), com rasters em blocos se necessário
- Nível do mar variável (eras glaciais)
- Geradores de nomes e textos a partir de definições do usuário (ADR-0009)
- Grafo de relações no aplicativo
- Exportação de site estático somente leitura, filtrado por visibilidade
- Pacotes `.zip` do mundo
- Integração com git no aplicativo (salvar versão, sincronizar)
- Exportação GeoTIFF para o QGIS
- Integração com o Obsidian
