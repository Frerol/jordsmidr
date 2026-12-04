# ADR-0001: Suíte de ferramentas desacopladas com núcleo comum

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

O Jordsmidr precisa cobrir partes muito diferentes de um mundo: geração de relevo, tectônica, clima, geografia política, história e personagens. Cada parte evolui num ritmo próprio, e algumas (como a tectônica) só serão feitas bem depois de outras (como a orografia).

## Decisão

O programa é uma **suíte de ferramentas independentes** sobre um **núcleo comum** (`jordsmidr-core`) que define o projeto de mundo, a grade, o tempo, as entidades e a proveniência.

- Ferramentas dependem só do núcleo e nunca umas das outras.
- A comunicação entre ferramentas acontece só por camadas e entidades gravadas no projeto.
- Só a CLI e o aplicativo compõem várias ferramentas.

## Consequências

- Uma ferramenta pode ser escrita, testada, substituída ou removida sem afetar as outras.
- A orografia aceita uma máscara de montanhas pintada à mão hoje e gerada pela tectônica no futuro, sem mudanças.
- O núcleo vira o ponto crítico: mudanças nele afetam tudo e precisam de cuidado e versionamento de schema.

## Alternativas consideradas

- **Aplicação monolítica** com estado compartilhado em memória: mais simples no início, mas acopla as partes e dificulta evoluir cada uma separadamente.
- **Pipeline linear fixo** (o desenho original do projeto): adequado só para a cartografia, não para a gestão do mundo inteiro.
