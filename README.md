# T2 — Associação, Probabilidade e Variáveis Aleatórias Discretas
## Análise Observacional: Los Angeles Lakers (1999–2022)

---

## Integrantes

| Nome | Matrícula |
|---|---|
| Henri Luiz Basilio Garcia | 2420514 |

---

## Pergunta de Pesquisa

> A não permanência observada no mesmo time é mais frequente entre casos jogador-temporada classificados como baixo desempenho ou baixa utilização?

---

## Eventos

**S — Não permanência observada**
Para cada caso jogador-temporada, S ocorre quando o mesmo `id_jogador` **não aparece** no mesmo `sigla_time` na temporada seguinte. Casos da última temporada disponível (2023) foram excluídos da análise por não possuírem temporada seguinte observável.

**B — Baixo desempenho ou baixa utilização**
B ocorre quando a variável aleatória discreta X é maior ou igual a 2, ou seja, quando o caso jogador-temporada apresenta pelo menos dois dos três indicadores abaixo do primeiro quartil simultaneamente: `pontos`, `minutos_totais` e `jogos_disputados`.

---

## Variável Aleatória Discreta X

X conta o número de indicadores baixos observados simultaneamente em cada caso jogador-temporada:

- `pontos` abaixo do Q1
- `minutos_totais` abaixo do Q1
- `jogos_disputados` abaixo do Q1

**X ∈ {0, 1, 2, 3}**

---

## Dataset

O dataset utilizado está disponível em `dataset/nba_stats_preprocessed.csv`.  
Time analisado: **Los Angeles Lakers (LAL)** — 261 casos analisáveis após exclusão da última temporada.

---

## Vídeo Explicativo

[Assistir no YouTube](https://youtu.be/8OGlMBbmkyw)

---

## Estrutura do Repositório

```
├── dataset/
│   └── nba_stats_preprocessed.csv
├── T2_NBA_LAL.ipynb
└── README.md
```
