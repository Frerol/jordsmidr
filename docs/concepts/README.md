# Modelo conceitual

Esta pasta define os conceitos do domínio do Jordsmidr: o que cada coisa **é**, que propriedades tem, o que é sempre verdade sobre ela (invariantes) e como se relaciona com as outras. É independente de formato de arquivo e de linguagem de programação. A arquitetura (`../ARCHITECTURE.md`) e os ADRs (`../adr/`) implementam o que está aqui.

Cada tema é discutido, decidido e registrado antes de o código correspondente ser escrito.

| Tema | Documento | Status |
|---|---|---|
| 1.1 Mundo, entidade e identidade | [01-world-entity-identity.md](01-world-entity-identity.md) | Decidido |
| 1.2 Espaço: lugares, geometrias, camadas | — | Pendente |
| 1.3 Tempo: datas, intervalos, calendários, eras, datas relativas | — | Pendente |
| 1.4 Relações e eventos | — | Pendente |
| 1.5 Verdade, fontes e versões | — | Pendente |
| 1.6 Proveniência e ciclo de vida dos dados | — | Pendente |

Depois dos temas do núcleo vêm o esboço intermediário de cada módulo e o design completo da orografia e da ponte com a hidrologia. Por fim, a arquitetura e os ADRs são revisados com o que mudou.

## Glossário

Termos definidos até agora. Cada um aponta para o documento que o define.

| Termo | Definição curta | Documento |
|---|---|---|
| Mundo | Contêiner de tudo que é compartilhado: entidades, espaços, calendários, linha do tempo | 01 |
| Espaço | Superfície com geometria própria (grade, camadas) dentro de um mundo | 01 |
| Campo | Valor definido em todo ponto de um espaço (altitude, temperatura); vira camada | 01 |
| Entidade | Coisa identificável do mundo, que pode ter nome, ser referenciada e ter história | 01 |
| Tipo base | Tipo de entidade com significado conhecido pelo núcleo e pelas ferramentas | 01 |
| Tipo do usuário | Tipo criado pelo autor que estende um tipo base | 01 |
| Faceta | Conjunto de propriedades que um tipo acrescenta à base comum | 01 |
| Nome | Denominação de uma entidade, com período, cultura e tipo | 01 |
| Existência | Intervalo em que a entidade existe no mundo | 01 |
| Propriedade temporal | Propriedade cujo valor muda no tempo, como lista de valores com intervalos | 01 |
| Linhagem | Relações de continuidade histórica entre entidades: sucessão, cisão, fusão | 01 |
| Alias | Identificador de uma entidade absorvida numa fusão de duplicatas, que continua resolvendo para a entidade que ficou | 01 |
| Referência quebrada | Referência a uma entidade excluída ou inexistente | 01 |
| Esboço | Entidade criada só com nome e tipo, para ser referenciada antes de ser escrita | 01 |
