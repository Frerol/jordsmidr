# Registro de decisões de arquitetura (ADRs)

Cada decisão estrutural fica registrada num arquivo curto com contexto, decisão, consequências e alternativas. Uma decisão nunca é apagada: quando muda, um ADR novo a substitui e o antigo é marcado como "Substituído por ADR-XXXX".

| ADR | Decisão | Status |
|---|---|---|
| [0001](0001-suite-of-decoupled-tools.md) | Suíte de ferramentas desacopladas com núcleo comum | Aceito |
| [0002](0002-rust-tauri-python-lab.md) | Rust no núcleo, Tauri no desktop, Python como laboratório | Aceito |
| [0003](0003-entities-as-markdown.md) | Entidades em Markdown com frontmatter + índice SQLite | Aceito |
| [0004](0004-abstract-grid.md) | Grade abstrata: plana primeiro, equirretangular depois | Aceito |
| [0005](0005-heights-in-meters.md) | Alturas em metros, float32 | Aceito |
| [0006](0006-tiff-float32-rasters.md) | Rasters internos em TIFF float32 | Aceito |
| [0007](0007-sharing-via-sync-and-git.md) | Compartilhamento por sincronização de pastas e git | Aceito |
| [0008](0008-time-scale-and-calendars.md) | Escala de tempo única com vários calendários | Aceito |
| [0009](0009-text-generation-deferred.md) | Geração de nomes e textos adiada | Aceito |
| [0010](0010-base-grid-and-detail-areas.md) | Grade base, áreas de detalhe e generalização por zoom | Aceito |
| [0011](0011-political-geography-territorial-units.md) | Geografia política por unidades territoriais | Aceito |
| [0012](0012-staleness-is-a-warning.md) | Camadas desatualizadas geram só aviso | Aceito |

## Modelo

```markdown
# ADR-XXXX: título

- **Status:** Proposto | Aceito | Substituído por ADR-YYYY
- **Data:** AAAA-MM-DD

## Contexto
## Decisão
## Consequências
## Alternativas consideradas
```
