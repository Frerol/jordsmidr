# ADR-0009: Geração de nomes e textos adiada

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Ferramentas de worldbuilding costumam oferecer geradores de nomes, histórias e mitologias. O foco inicial do Jordsmidr é dar ao usuário controle sobre o próprio mundo: a lore é escrita por ele, e a suíte organiza, relaciona e localiza esse conteúdo.

## Decisão

A geração de nomes e textos **não está excluída**, mas fica fora do escopo inicial. Quando vier, será uma ferramenta como as outras: lê dados do projeto (por exemplo, culturas e fonologias definidas pelo usuário) e grava sugestões, sem alterar o que o usuário escreveu.

## Consequências

- O núcleo não precisa prever geração de texto agora.
- O modelo de entidades deve permitir, no futuro, guardar definições usadas por geradores (como a fonologia de uma cultura) como campos comuns.
