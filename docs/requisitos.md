# Requisitos

Prioridade MoSCoW: **M** obrigatório, **S** importante, **C** se houver tempo.

## Funcionais

| ID | O sistema deve... | Prioridade | Estado |
|---|---|---|---|
| RF01 | Dar uma nota de 0 a 100 a cada variável, conforme a distância ao centro do intervalo ideal da espécie | M | Feito |
| RF02 | Calcular um índice de 0 a 100 por espécie, com a média ponderada das notas | M | Feito |
| RF03 | Recusar uma espécie cujos pesos não somem 1 | M | Feito |
| RF04 | Obter as condições atuais do tempo e do mar para um local e usá-las no índice | M | Parcial |
| RF05 | Incluir a maré, a pressão atmosférica e a hora do dia no índice | M | Por fazer |
| RF06 | Mostrar os dados de uma espécie, incluindo o tamanho mínimo legal | M | Parcial |
| RF07 | Destacar as espécies invasoras presentes na zona | S | Por fazer |
| RF08 | Identificar a espécie a partir de uma fotografia | S | Por fazer |
| RF09 | Avisar quando o comprimento indicado pelo pescador é inferior ao mínimo legal | M | Por fazer |
| RF10 | Permitir criar uma pescaria e convidar amigos | C | Por fazer |
| RF11 | Sugerir receitas para a espécie capturada | C | Por fazer |
| RF12 | Autenticar o utilizador | C | Por fazer |

Notas sobre os estados parciais:

- **RF04:** `obter_tempo()` já consulta a Open-Meteo, mas o resultado ainda não é convertido em `Condicoes` nem chega a `indice()`.
- **RF06:** os dados aparecem no menu, mas há tamanhos mínimos que não coincidem com a tabela da DGRM.

## Não funcionais

| ID | Categoria | Requisito | Como se mede | Estado |
|---|---|---|---|---|
| RNF01 | Qualidade | Cobertura de testes do backend superior a 80% | `pytest-cov` na CI | Por fazer |
| RNF02 | Desempenho | Resposta da API inferior a 500 ms | TODO: em que condições e com que ferramenta? | Por fazer |
| RNF03 | Usabilidade | Fácil de usar no pesqueiro | System Usability Scale. TODO: meta | Por fazer |
| RNF04 | Privacidade e segurança | Localização e fotografias só com consentimento; comunicação por HTTPS | Revisão segundo o RGPD | Por fazer |
| RNF05 | Fiabilidade | Uma falha de uma API externa não pode parar a aplicação | Teste com a API simulada em falha | Parcial |
| RNF06 | Portabilidade | O backend corre em Docker | Arranque num computador limpo | Por fazer |
| RNF07 | Precisão | Identificação correta da espécie por fotografia | TODO: meta e conjunto de fotografias de teste | Por fazer |

## Critérios de aceitação

Formato: **Dado** um contexto, **quando** acontece algo, **então** obtém-se um resultado que se pode verificar.

**RF01**
- Dado o intervalo 20 a 30, quando o valor é 25, então a nota é 100.
- Dado o intervalo 20 a 30, quando o valor é 20 ou 30, então a nota é 0.
- Dado o intervalo 20 a 30, quando o valor é 35, então a nota é 0.

**RF03**
- Dados pesos que somam 1,5, quando se cria a espécie, então é lançado um `ValueError`.

**RF04**
- TODO: o que acontece quando a API devolve todos os valores? E quando falta a temperatura da água?

**RF09**
- TODO: escreve três casos: abaixo do mínimo, exatamente no mínimo e acima.
