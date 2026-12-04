# ADR-0011: Geografia política por unidades territoriais

- **Status:** Aceito
- **Data:** 2026-12-04

## Contexto

Numa geografia política minimamente realista, fronteiras mudam o tempo todo e cidades crescem ou desaparecem. Desenhar a fronteira de cada entidade política em cada momento é inviável de gerenciar.

## Decisão

- O autor divide o mapa uma vez em **unidades territoriais** pequenas e estáveis (províncias, condados, vales).
- Cada unidade tem um **histórico de controle**: quem controla, de quando até quando.
- **Fronteiras são derivadas**: numa data, a fronteira de uma entidade política é a união das unidades que ela controla.
- **Eventos** podem registrar transferências de unidades, ligando a história política à crônica.
- **Exceções** (zonas disputadas, territórios nômades, fronteiras vagas) podem ter geometria desenhada à mão com intervalo de validade.
- **Assentamentos** têm fundação, abandono, porte por período e, opcionalmente, versões da mancha urbana em momentos-chave, sem interpolação.
- O autor registra só o que lhe interessa; períodos sem informação ficam em branco.

## Consequências

- Mudanças políticas viram edições pequenas ("em 312, o Vale de Orm passa ao Reino B"), não redesenhos.
- A precisão das fronteiras depende da granularidade das unidades. Unidades podem ser subdivididas depois, o que exige versionar a própria divisão.
- O cálculo de fronteiras (união de polígonos por data) precisa ser rápido para o controle deslizante de tempo; o índice pode guardar fronteiras pré-calculadas.

## Alternativas consideradas

- **Geometria por entidade política com versões no tempo**: flexível, mas exige redesenhar fronteiras a cada mudança e gera inconsistências entre vizinhos (sobreposições e buracos).
