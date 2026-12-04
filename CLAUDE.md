# CLAUDE.md

Instruções para agentes de IA (Claude Code, Codex etc.) que trabalham neste repositório.

## Contexto

Jordsmidr é uma suíte de ferramentas para criar e gerenciar mundos de fantasia: geografia física, geografia política, história e entidades (personagens, facções, culturas…), tudo ancorado em espaço e tempo. Leia `README.md` e `docs/ARCHITECTURE.md` antes de mudanças estruturais. As decisões estão em `docs/adr/` e o plano de trabalho em `docs/ROADMAP.md`.

## Idioma

- Converse com o usuário em **português**.
- Documentação em português.
- Código, nomes de variáveis, funções e mensagens de commit em **inglês**.

## Stack

- **Rust** (workspace Cargo em `crates/`) para o núcleo, as ferramentas e a CLI.
- **Tauri** (`app/`) para o aplicativo desktop.
- **Python** só em `lab/`, para prototipar algoritmos. Nada fora de `lab/` depende de Python.

## Regras do projeto

- **Ferramentas desacopladas**: cada crate de ferramenta depende só de `jordsmidr-core`, nunca de outra ferramenta. Só a CLI e o app compõem ferramentas.
- **Comunicação por arquivos**: ferramentas trocam dados só por camadas e entidades gravadas no projeto.
- **Algoritmo separado de E/S**: o algoritmo é uma função pura; o adaptador de projeto cuida de leitura, gravação e proveniência.
- **Não implementar hidrologia completa.** Rios vêm de ferramentas externas; aqui só se exportam, importam e gerenciam.
- **Realismo suficiente, não extremo.** Prefira soluções simples e rápidas.
- **Determinismo**: todo processo aleatório recebe `seed`, derivada da seed do mundo e do nome da ferramenta.
- **Parâmetros no `world.toml`**, não fixos no código, com valores padrão documentados.
- **Alturas em metros, float32, com sinal.** Rasters internos em TIFF float32 + `.layer.json`. PNG/RAW 16 bits só na exportação.
- **Coordenadas de mundo** (metros na grade plana, graus na esférica) em vetores e entidades, nunca pixels. Na grade plana: x para leste, y para norte, origem no canto inferior esquerdo.
- **Entidades**: um arquivo Markdown por entidade, identificadas por UUID estável. Os arquivos são a fonte de verdade; o índice SQLite é cache.
- **Datas** na escala interna (segundos desde a época do mundo) com precisão. Calendários são conversões.
- **Camadas desatualizadas só geram aviso**: nunca bloqueie nem refaça nada automaticamente.
- **Gravação determinística** de arquivos de texto (chaves ordenadas, formatação fixa).
- **Schemas versionados**: mudança de formato exige `schema_version` novo e migração.
- Não versionar `output/`, `exports/`, `.jordsmidr/`, `target/` nem arquivos gerados grandes.

## Fluxo de trabalho

- Trabalhe um marco do roadmap por vez e marque as caixas concluídas em `docs/ROADMAP.md`.
- Decisões estruturais novas viram um ADR em `docs/adr/` (e entram no índice `docs/adr/README.md`).
- Ao adicionar ou mudar uma ferramenta, documente entradas, saídas e parâmetros em `docs/modules/<ferramenta>.md`.
- Toda função de geração tem testes com `cargo test`: formato, faixa de valores e determinismo com a mesma seed.
- Antes de concluir: `cargo fmt`, `cargo clippy -- -D warnings` e `cargo test` sem erros.
- Para mudanças visuais, gere uma imagem de comparação em `output/` e mostre ao usuário.
