# Casos de uso

**Ator principal:** pescador.
**Atores secundários:** API do tempo e do mar, serviço de identificação por imagem.

| ID | Caso de uso | Requisitos | Prioridade |
|---|---|---|---|
| UC01 | Consultar a previsão de um pesqueiro | RF01, RF02, RF03, RF04, RF05, RNF02, RNF05 | M |
| UC02 | Consultar uma espécie | RF06, RF07 | M |
| UC03 | Verificar uma captura | RF07, RF08, RF09, RNF03, RNF04, RNF07 | M |
| UC04 | Combinar uma pescaria | RF10, RF12, RNF04 | C |
| UC05 | Ver receitas para a captura | RF11 | C |

O UC01 está completo e serve de modelo para os restantes.

## UC01: Consultar a previsão de um pesqueiro

- **Pré-condição:** o pesqueiro existe na base de dados.
- **Pós-condição:** o pescador vê o índice de cada espécie comum nesse local.

**Fluxo principal**

1. O pescador escolhe um pesqueiro.
2. O sistema obtém as condições atuais do tempo e do mar.
3. O sistema calcula o índice de cada espécie comum no local.
4. O sistema mostra as espécies, do índice mais alto para o mais baixo.

**Fluxos alternativos**

- **1a. O pesqueiro não existe:** o sistema informa o pescador e volta ao passo 1.
- **2a. A API não responde:** o sistema informa que não há dados atuais e não mostra nenhum índice.
- **2b. Falta um dos valores:** TODO: decidir. Não mostras o índice, ou calculas sem essa variável? Que efeito tem isso nos pesos, que têm de somar 1?

## UC02: Consultar uma espécie

- **Pré-condição:** TODO
- **Pós-condição:** TODO

**Fluxo principal:** TODO. Começa pela opção 2 do menu em `main.py`, que já faz isto.

**Fluxos alternativos:** TODO. Que acontece se o nome não existir?

## UC03: Verificar uma captura

- **Pré-condição:** TODO
- **Pós-condição:** TODO

**Fluxo principal:** TODO. Da fotografia até ao aviso de tamanho mínimo.

**Fluxos alternativos:** TODO. Pensa em pelo menos três: sem rede, espécie não reconhecida, espécie mal identificada.

## UC04: Combinar uma pescaria

TODO: escrever só quando o UC03 estiver feito.

## UC05: Ver receitas para a captura

TODO: escrever só quando o UC03 estiver feito.
