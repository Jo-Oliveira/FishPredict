# Backlog

Ordenado por prioridade: o que está em cima faz-se primeiro. Uma história só passa a "Feito" quando cumpre a [definição de feito](dod.md).

**Tamanho:** P até um dia, M alguns dias, G mais de uma semana (dividir antes de começar).

## Feito

| ID | História | Requisitos |
|---|---|---|
| US01 | Como pescador, quero uma nota para cada condição, para perceber o que está bom ou mau | RF01 |
| US02 | Como pescador, quero um índice único por espécie, para decidir depressa | RF02, RF03 |

## A seguir

| ID | História | Requisitos | Tamanho | Mês |
|---|---|---|---|---|
| US03 | Como autor, quero testar os limites e os valores fora do intervalo em `nota()`, para confiar no índice | RF01 | P | Dez. |
| US04 | Como pescador, quero tamanhos mínimos iguais aos da DGRM, para não infringir a lei | RF06 | P | Dez. |
| US05 | Como pescador, quero o índice calculado com as condições reais do local | RF04, RNF05 | M | Jan. |

## Mais tarde

| ID | História | Requisitos | Tamanho | Mês |
|---|---|---|---|---|
| US06 | Como autor, quero os dados em PostgreSQL, para os gerir fora do código | RF06 | G | Fev. |
| US07 | Como aplicação móvel, quero pedir a previsão a uma API | RF02, RF04, RNF02 | G | Fev. |
| US08 | Como pescador, quero que a maré, a pressão e a hora contem para o índice | RF05 | G | Mar. |
| US09 | Como autor, quero correr o backend em Docker, para o instalar em qualquer lado | RNF06 | M | Mar. |
| US10 | Como pescador, quero ver a previsão no telemóvel | RF02, RNF03 | G | Mar. |
| US11 | Como pescador, quero saber se posso ficar com o peixe que medi | RF09 | M | Abr. |
| US12 | Como pescador, quero identificar um peixe por fotografia | RF08, RNF04, RNF07 | G | Abr. |
| US13 | Como pescador, quero ver as espécies invasoras da zona | RF07 | M | Abr. |
| US14 | Como pescador, quero combinar uma pescaria com amigos | RF10, RF12, RNF04 | G | Mai. |
| US15 | Como pescador, quero receitas para o que pesquei | RF11 | M | Mai. |

## Tarefas técnicas

- [ ] Medir a cobertura de testes na CI (RNF01)
- [ ] Juntar uma auditoria de segurança das dependências à CI
- [ ] TODO: dividir a US05 em tarefas de menos de um dia
