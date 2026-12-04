# ADR-0007: Compartilhamento por sincronização de pastas e git

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Usuários podem querer compartilhar ou editar um mundo em grupo. Colaboração em tempo real exige servidor, contas e estruturas de dados especiais (CRDT), um custo desproporcional ao momento do projeto.

## Decisão

O compartilhamento é projetado para **sincronização de pastas** (Dropbox, Drive, Syncthing) e **git**. Colaboração em tempo real fica fora do escopo. Também estão previstos pacotes `.zip` do mundo e publicação somente leitura filtrada por visibilidade.

Regras que decorrem disso:
- um arquivo por entidade;
- IDs estáveis (UUID);
- gravação determinística de texto;
- cache, índice e exportações fora do controle de versão;
- campo `visibility` em todas as entidades desde o início.

## Consequências

- Sem servidor nem contas.
- Edições simultâneas no mesmo arquivo geram conflitos que o usuário resolve, como em qualquer pasta sincronizada.
- O aplicativo pode, no futuro, oferecer botões simples de versão e sincronização sobre o git.

## Alternativas consideradas

- **Serviço multiusuário com tempo real**: descartado pelo custo.
