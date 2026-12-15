# Documentação do projeto

Cada ficheiro responde a uma pergunta. Lê-os por esta ordem.

| # | Ficheiro | Pergunta a que responde | Quando o atualizar |
|---|---|---|---|
| 1 | [visao.md](visao.md) | Porque existe o projeto e até onde vai? | Quando o âmbito mudar |
| 2 | [stakeholders.md](stakeholders.md) | Quem tem interesse nele? | Quando surgir alguém novo |
| 3 | [requisitos.md](requisitos.md) | O que tem de fazer e com que qualidade? | Antes de começar cada funcionalidade |
| 4 | [requisitos-rejeitados.md](requisitos-rejeitados.md) | O que decidi não fazer e porquê? | Quando disseres "não" a uma ideia |
| 5 | [casos-de-uso.md](casos-de-uso.md) | Como é usado, passo a passo? | Antes de programar um ecrã ou endpoint |
| 6 | [backlog.md](backlog.md) | O que falta fazer e por que ordem? | Todas as semanas |
| 7 | [rastreabilidade.md](rastreabilidade.md) | Que código e que testes cumprem cada requisito? | Em cada pull request |
| 8 | [riscos.md](riscos.md) | O que pode correr mal? | Uma vez por mês |
| 9 | [processo.md](processo.md) | Como trabalho? | Quando a forma de trabalhar mudar |
| 10 | [dod.md](dod.md) | Quando é que uma tarefa está mesmo feita? | Raramente |

## Convenções

- **Identificadores:** `RF` requisito funcional, `RNF` requisito não funcional, `UC` caso de uso, `US` história de utilizador, `R` risco, `REJ` requisito rejeitado.
- Um identificador nunca muda nem é reutilizado, mesmo que o item seja apagado.
- **Estados:** Feito, Parcial, Por fazer.
- `TODO` marca o que ainda falta escrever. Para os encontrar: `grep -rn "TODO" docs/`
