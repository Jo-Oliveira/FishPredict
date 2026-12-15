# Matriz de rastreabilidade

Liga cada requisito ao caso de uso, ao código e aos testes. Uma célula com "em falta" é trabalho por fazer.

Os testes estão em `tests/test_recomendacao.py`.

## Requisitos funcionais

| Requisito | Caso de uso | História | Código | Testes |
|---|---|---|---|---|
| RF01 | UC01 | US01, US03 | `nota()` em `src/recomendacao.py` | `test_no_centro_devolve_100`, `test_nota_intervalo_de_um_so_valor_nao_rebenta`. **Em falta:** limites e fora do intervalo |
| RF02 | UC01 | US02, US07, US10 | `indice()` em `src/recomendacao.py` | `test_indice_condicoes_perfeitas_devolve_100`, `test_peso_maior_na_ondulacao_baixa_mais_o_indice` |
| RF03 | UC01 | US02 | `Peixe.__init__` em `src/models.py` | `test_pesos_que_nao_somam_1`, `test_pesos_validos` |
| RF04 | UC01 | US05, US07 | `obter_tempo()` em `src/services.py` (parcial) | Em falta |
| RF05 | UC01 | US08 | Por fazer | Por fazer |
| RF06 | UC02 | US04, US06 | `src/databases.py` e opção 2 de `main.py` (parcial) | Em falta |
| RF07 | UC02, UC03 | US13 | Por fazer | Por fazer |
| RF08 | UC03 | US12 | Por fazer | Por fazer |
| RF09 | UC03 | US11 | Por fazer | Por fazer |
| RF10 | UC04 | US14 | Por fazer | Por fazer |
| RF11 | UC05 | US15 | Por fazer | Por fazer |
| RF12 | UC04 | US14 | Por fazer | Por fazer |

## Requisitos não funcionais

| Requisito | Caso de uso | Como se verifica | Estado |
|---|---|---|---|
| RNF01 | Todos | Relatório de cobertura na CI | Por fazer |
| RNF02 | UC01 | Medição do tempo de resposta | Por fazer |
| RNF03 | UC03 | Questionário nos testes de campo | Por fazer |
| RNF04 | UC03, UC04 | Revisão segundo o RGPD | Por fazer |
| RNF05 | UC01 | Teste com a API em falha | `obter_tempo()` devolve `None`; teste em falta |
| RNF06 | Todos | Arranque do contentor | Por fazer |
| RNF07 | UC03 | Conjunto de fotografias de teste | Por fazer |
