# ADR-0003: Entidades em Markdown com frontmatter + índice SQLite

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Personagens, eventos, facções e lugares são escritos pelo usuário e precisam ser buscados, relacionados e filtrados por lugar e tempo. O mundo também precisa ser versionável e compartilhável.

## Decisão

- Cada entidade é **um arquivo Markdown** com frontmatter YAML (`id`, `type`, `name`, `visibility`, datas, localização, relações) e texto livre no corpo.
- Os arquivos são a **fonte de verdade**.
- Um **índice SQLite** em `.jordsmidr/index.sqlite` é um cache reconstruível para buscas, relações inversas e consultas espaciais e temporais. Fica fora do git.

## Consequências

- O mundo é legível sem o programa e compatível com editores de Markdown e com o Obsidian.
- Diffs em git são claros, e conflitos ficam restritos a uma entidade.
- O programa precisa detectar mudanças feitas fora dele e atualizar o índice.
- Consistência (links quebrados, IDs duplicados) é verificada por validação, não garantida por banco.

## Alternativas consideradas

- **SQLite como fonte de verdade**: consultas e consistência mais simples, mas o mundo fica preso ao programa e o diff em git é ilegível.
