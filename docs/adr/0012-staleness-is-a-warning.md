# ADR-0012: Camadas desatualizadas geram só aviso

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Cada camada gerada guarda na proveniência o hash das camadas de entrada. Quando uma entrada muda, a camada gerada pode estar desatualizada. Era preciso decidir se o sistema refaz camadas automaticamente, bloqueia o uso ou só avisa.

## Decisão

Camadas desatualizadas geram **só um aviso** (em `jordsmidr status` e na interface). Nada é bloqueado nem refeito automaticamente. As ferramentas sempre rodam com as entradas atuais e funcionam normalmente mesmo com discrepâncias.

## Consequências

- O usuário mantém controle sobre quando refazer operações pesadas.
- Não é preciso manter um grafo de dependências entre ferramentas nem reexecução automática.
- É possível trabalhar com combinações inconsistentes de camadas; a interface deve deixar isso visível.

## Alternativas consideradas

- **Sistema de build** com reexecução automática das dependências: mais pesado e tira o controle do usuário.
- **Bloquear** ferramentas com entradas desatualizadas: atrapalha a experimentação.
