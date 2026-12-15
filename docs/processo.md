# Processo de desenvolvimento

Trabalho sozinho, de forma iterativa: uma funcionalidade pequena de cada vez, do requisito até ao teste.

## Ciclo de uma funcionalidade

1. **Escolher** a primeira história do [backlog](backlog.md).
2. **Especificar** o requisito e os critérios de aceitação em [requisitos.md](requisitos.md).
3. **Desenhar** o caso de uso em [casos-de-uso.md](casos-de-uso.md), se houver interação com o pescador.
4. **Testar e programar:** escrever o teste, vê-lo falhar e programar até passar.
5. **Rever** num pull request, com a CI a verde.
6. **Fechar:** confirmar a [definição de feito](dod.md) e atualizar a [rastreabilidade](rastreabilidade.md).

## Git

- A `main` tem de funcionar sempre. O trabalho faz-se num ramo.
- **Ramos:** `feat/indice-condicoes-reais`, `fix/tamanhos-minimos`, `docs/casos-de-uso`.
- **Commits:** `tipo(âmbito): o que muda`, por exemplo `test(recomendacao): cobre os limites da nota`.
- **Tipos:** `feat`, `fix`, `test`, `docs`, `refactor`, `ci`.

## Integração contínua

O GitHub Actions corre `ruff check .` e `pytest` em cada push e em cada pull request para a `main`.

## Ritmo

TODO: define o dia da semana em que revês o backlog e quantas horas por semana tens para o projeto.

## Registo para o relatório

Depois de cada funcionalidade, guarda no Diário de Investigação uma captura de ecrã com legenda e duas frases: o que fizeste e que dificuldade tiveste.
