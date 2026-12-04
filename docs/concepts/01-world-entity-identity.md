# 1.1 Mundo, entidade e identidade

- **Status:** Decidido
- **Data:** 2026-12-04

## 1. Mundo e espaços

O **mundo** é o contêiner de tudo que é compartilhado: entidades, calendários, a linha do tempo, a seed e a época de referência. Um projeto do Jordsmidr contém exatamente um mundo.

Um **espaço** é uma superfície com geometria própria (grade base, áreas de detalhe, camadas): um planeta, uma lua, um plano de existência, um submundo. Um mundo tem **um ou mais** espaços. A maioria dos mundos terá só um.

**Invariantes**
- Toda camada pertence a exatamente um espaço.
- Toda localização de entidade indica o espaço em que está.
- A linha do tempo é única para o mundo inteiro, independentemente do espaço.

**Implementação:** o modelo prevê vários espaços desde o início; a primeira implementação suporta um só.

## 2. Campos e entidades

| | Campo | Entidade |
|---|---|---|
| O que é | Valor definido em todo ponto de um espaço | Coisa identificável |
| Exemplos | Altitude, temperatura, máscara de rios | Personagem, cidade, reino, batalha, Rio Kell, Cordilheira de Orm |
| Representação | Camada | Registro com identidade |
| Tem nome e história? | Não | Sim |

Feições geográficas são entidades. A geometria delas pode ser **derivada** de uma camada (o Rio Kell a partir da máscara de rios importada do Wilbur), mas a entidade existe independentemente da camada: se a camada for refeita, a entidade continua com seu nome, história e texto.

## 3. Entidade

Uma **entidade** é qualquer coisa do mundo que pode ter nome, ser referenciada e ter história.

### Base comum

Toda entidade tem:
- **identificador** (`id`): único e permanente;
- **tipo**;
- **nomes** (seção 5);
- **existência**: intervalo em que existe no mundo, com extremos possivelmente abertos;
- **visibilidade**: público, mestre ou privado;
- **etiquetas** livres;
- **texto livre** escrito pelo autor.

### Facetas

Cada tipo acrescenta **facetas**: conjuntos de propriedades com significado próprio, como geometria, porte de assentamento, controle territorial ou dados biográficos.

## 4. Tipos

- **Tipos base** são definidos pelo núcleo e têm significado conhecido pelas ferramentas (por exemplo: lugar, feição geográfica, assentamento, entidade política, unidade territorial, organização, personagem, evento). A lista definitiva sai dos temas seguintes e do esboço dos módulos.
- **Tipos do usuário** estendem exatamente um tipo base e podem acrescentar campos próprios. "Ducado" estende entidade política; "Ordem de cavalaria" estende organização.

**Invariantes**
- As ferramentas tratam uma entidade de tipo do usuário como o seu tipo base.
- Mudar o tipo de uma entidade é uma operação explícita que preserva o `id`. Mudanças de categoria dentro do mesmo conceito (vila → cidade) são propriedades temporais, não mudanças de tipo.

## 5. Nomes

Uma entidade tem uma **lista de nomes**. Cada nome tem:
- o texto;
- intervalo de validade (opcional);
- cultura ou idioma (opcional);
- tipo: oficial, nativo, estrangeiro (exônimo), apelido, epíteto.

Um dos nomes é o **principal**, usado quando nenhum contexto escolhe outro. O nome exibido é escolhido pela data e pela cultura em foco.

**Invariantes**
- Nomes **não são únicos**: duas cidades podem se chamar Kell. A identidade é sempre o `id`.
- Renomear nunca muda a identidade.

### Desambiguação

Como nomes se repetem, toda interface que lista ou referencia entidades mostra contexto suficiente para distingui-las: tipo, localização e período (por exemplo, "Kell — assentamento, Vale de Orm, 120–812"). Na escrita de links, o autocompletar mostra esse contexto, e o link sempre guarda o `id`, nunca o nome.

## 6. Identidade ao longo do tempo

**Princípio:** se duas fases históricas são "a mesma coisa", quem decide é o autor. O sistema oferece operações explícitas:

| Situação | Operação | Resultado |
|---|---|---|
| Mudança de nome, governo, porte | Mudança de propriedade | Mesma entidade, novo valor numa propriedade temporal |
| "Virou outra coisa" | Sucessão | Entidade nova com relação `sucede` |
| Divisão | Cisão | Entidades novas com `separou-se de`; a original termina ou continua, conforme o autor |
| União | Fusão histórica | Entidade nova com `formada por`, ou uma entidade absorve as outras |

**Invariantes**
- O `id` nunca é compartilhado entre entidades nem reutilizado.
- A continuidade histórica é expressa por **relações de linhagem** (`sucede`, `separou-se de`, `formada por`, `absorveu`).
- Consultas históricas ("a história deste território") podem seguir as relações de linhagem.

A fusão histórica (dois reinos que se unem no mundo) é diferente da fusão de duplicatas (seção 8), que corrige um erro do autor.

## 7. Existência e propriedades temporais

- **Existência** é o intervalo em que a entidade existe no mundo. Os extremos podem ser abertos (uma cordilheira "sempre existiu").
- Uma propriedade pode ser:
  - **estática**: um valor só (espécie de um personagem, cor de exibição);
  - **temporal**: uma lista de valores, cada um com intervalo de validade (porte: vila de 100 a 280, cidade a partir de 280).
- Nomes, porte, governante, capital e controle de unidades territoriais (ADR-0011) são casos do mesmo mecanismo de propriedade temporal.

**Invariantes**
- Os intervalos de uma propriedade temporal ficam dentro da existência da entidade.
- Numa mesma propriedade temporal de valor único, intervalos não se sobrepõem. Lacunas são permitidas e significam "desconhecido".
- Propriedades que admitem vários valores simultâneos (como nomes) podem ter intervalos sobrepostos.

## 8. Fim, exclusão, referências quebradas e duplicatas

Três operações distintas:

### Fim no mundo
A entidade deixa de existir no mundo (a cidade foi destruída em 812). O intervalo de existência é fechado. A entidade continua no projeto com toda a sua história, e as referências a ela continuam válidas.

### Exclusão do projeto
O autor desiste da entidade. Ela vai para a **lixeira**, de onde pode ser restaurada.

- Antes de excluir, o sistema mostra **quem referencia** a entidade.
- Referências a entidades excluídas viram **referências quebradas**, sinalizadas pela validação.

### Resolução de referências quebradas
O sistema oferece, para cada referência quebrada, individualmente ou em lote:
- **restaurar** a entidade da lixeira;
- **redirecionar** a referência para outra entidade;
- **converter em esboço**: criar uma entidade com o nome e o tipo esperados, para ser escrita depois;
- **remover** a referência.

O mesmo vale para referências a entidades que nunca existiram (por exemplo, um link escrito à mão com `id` errado).

### Esboços
O autor pode criar uma entidade só com nome e tipo, para referenciá-la antes de escrevê-la ("o rei Aldric, pai de Halvard", sem artigo ainda). Esboços aparecem marcados como tal até receberem conteúdo.

### Duplicatas
Como nomes se repetem legitimamente, o sistema **nunca funde nada automaticamente** nem trata nomes iguais como erro. Ele oferece **conciliação**:

1. **Detecção de possíveis duplicatas**: entidades do mesmo tipo base com nomes iguais ou parecidos e localização ou período próximos são sugeridas para revisão.
2. **Decisão do autor**, para cada par sugerido:
   - **fundir**: escolher a entidade que fica, combinar nomes, propriedades, relações e texto (com revisão dos conflitos), e registrar o `id` absorvido como **alias** da que ficou;
   - **marcar como distintas**: o par não é mais sugerido;
   - **adiar**.

**Invariantes**
- Um alias sempre resolve para exatamente uma entidade existente (ou na lixeira).
- Links que usam um `id` absorvido continuam funcionando.
- Um `id` absorvido nunca volta a ser usado por outra entidade.

## Impactos na arquitetura

A revisar ao fim dos temas do núcleo:
- `world.toml`: a grade passa a ser declarada por espaço.
- Camadas e localizações ganham a referência ao espaço.
- Entidades: lista de nomes com metadados, propriedades temporais genéricas, aliases, estado de esboço.
- Lixeira e validação de referências no núcleo; ferramentas de resolução na CLI e no aplicativo.
- Novo ADR para o modelo de identidade e linhagem.
