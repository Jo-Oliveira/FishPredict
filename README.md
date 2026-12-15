# Reponta 🎣

[![CI](https://github.com/Jo-Oliveira/Reponta/actions/workflows/ci.yml/badge.svg)](https://github.com/Jo-Oliveira/Reponta/actions/workflows/ci.yml)

**Vale a pena ir pescar hoje?** O Reponta compara as condições do mar e do tempo com as preferências de cada espécie e devolve um índice de 0 a 100%.

É o meu projeto final de licenciatura no ISTEC, pensado para pescadores lúdicos e desportivos de costa em Portugal. O objetivo é chegar a uma aplicação móvel. Para já, existe o motor de cálculo, em Python.

> **Em desenvolvimento.** O índice ainda usa valores introduzidos no código, e não as condições reais do momento.

## Estado do projeto

| Funcionalidade | Estado |
|---|---|
| Nota de 0 a 100 por variável | ✅ Feito |
| Índice por espécie, com pesos validados | ✅ Feito |
| Testes e linter automáticos (CI) | ✅ Feito |
| Índice com dados reais do tempo e do mar | 🚧 Em curso |
| Maré, pressão atmosférica e hora do dia | ⏳ Planeado |
| API (FastAPI), PostgreSQL e Docker | ⏳ Planeado |
| Aplicação móvel (React Native) | ⏳ Planeado |
| Identificação por fotografia e aviso de tamanho mínimo | ⏳ Planeado |
| Espécies invasoras, eventos em grupo e receitas | ⏳ Planeado |

O plano detalhado está no [backlog](docs/backlog.md).

## Como funciona

Cada espécie tem um intervalo ideal para cada variável. O robalo, por exemplo, está configurado para água entre 12 °C e 20 °C.

**1. Cada variável recebe uma nota de 0 a 100.** É 100 no centro do intervalo e desce de forma proporcional até 0 nos limites. Fora do intervalo, é 0.

`nota = (1 - distância ao centro / metade do intervalo) × 100`

| Temperatura da água | Distância ao centro (16 °C) | Nota |
|---|---|---|
| 16 °C | 0 | 100 |
| 19 °C | 3 | 25 |
| 20 °C (limite) | 4 | 0 |
| 22 °C (fora) | 6 | 0 |

**2. As notas juntam-se numa média ponderada.** Cada espécie tem os seus pesos, que têm de somar 1. No robalo, a ondulação é o que mais conta:

| Variável | Nota | Peso | Contributo |
|---|---|---|---|
| Temperatura da água | 25 | 0,25 | 6,25 |
| Vento | 80 | 0,30 | 24 |
| Ondulação | 60 | 0,45 | 27 |
| **Índice** | | **1** | **57,25** |

## Como correr

Precisas de Python 3.12 ou superior.

```bash
git clone https://github.com/Jo-Oliveira/Reponta.git
cd Reponta

python -m venv .venv
source .venv/bin/activate        # em fish: source .venv/bin/activate.fish
pip install -r requirements.txt

python main.py                   # demonstração no terminal
```

Para correr os testes e o linter:

```bash
pip install pytest ruff
pytest
ruff check .
```

## Estrutura

```
src/
  models.py        # Peixe, LocalPesca e Condicoes
  databases.py     # 8 espécies e 6 locais de pesca
  recomendacao.py  # motor de cálculo: nota() e indice()
  services.py      # ligação à API Open-Meteo
tests/             # testes com Pytest
docs/              # documentação do projeto
main.py            # demonstração no terminal
```

## Documentação

Os documentos estão na pasta [`docs`](docs/README.md). Para começar:

- [Visão](docs/visao.md): o problema e o âmbito
- [Requisitos](docs/requisitos.md): o que o sistema tem de fazer
- [Rastreabilidade](docs/rastreabilidade.md): que código e que testes cumprem cada requisito
- [Processo](docs/processo.md): como o projeto é desenvolvido

## Limitações

- Os intervalos ideais e os pesos são estimativas minhas, ainda sem validação científica. O índice é uma orientação, não uma garantia.
- Os tamanhos mínimos estão em revisão. Antes de ficares com um peixe, confirma sempre a tabela oficial da [DGRM](https://www.dgrm.pt/especies).
- O índice não avalia a segurança. Consulta os avisos do [IPMA](https://www.ipma.pt) antes de ires para a costa.

## Autor

João Oliveira, [@Jo-Oliveira](https://github.com/Jo-Oliveira)

Dados meteorológicos e marítimos: [Open-Meteo](https://open-meteo.com)
