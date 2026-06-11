# Moneyball NBA 2024-25

Projeto academico de Ciencia de Dados para avaliar jogadores da NBA na temporada 2024-25 a partir de estatisticas de desempenho, salario e um score inspirado na abordagem Moneyball.

O objetivo e identificar jogadores com melhor relacao entre desempenho estimado e custo salarial, comparando o score construido no projeto com metricas tradicionais como VORP.

## Estrutura

- `notebooks/moneyball_nba_2024_25.ipynb`: notebook principal com exploracao, pre-processamento, modelagem e recomendacoes.
- `data/dataset_nba_2024_25.csv`: dataset limpo usado pelo notebook.
- `data/dataset_nba_2024_25.xlsx`: planilha complementar com abas de estatisticas, salarios e bases intermediarias.
- `docs/relatorio_final.pdf`: relatorio final do projeto.

## Como executar

1. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

No Windows, use:

```bash
.venv\Scripts\activate
```

2. Instale as dependencias:

```bash
pip install -r requirements.txt
```

3. Abra o notebook:

```bash
jupyter notebook notebooks/moneyball_nba_2024_25.ipynb
```

O notebook procura automaticamente o arquivo `data/dataset_nba_2024_25.csv`.

## Metodologia

O projeto segue as etapas:

1. Carga e analise exploratoria dos dados.
2. Tratamento de valores ausentes e filtragem de jogadores com poucos minutos.
3. Construcao de um `Moneyball_Score` com componentes ofensivos, defensivos, eficiencia e impacto avancado.
4. Treinamento e comparacao de modelos de regressao.
5. Analise de residuos e pressupostos estatisticos.
6. Geracao de recomendacoes considerando desempenho previsto e salario.
7. Comparacao entre o score proposto e VORP.

## Dados

O dataset contem estatisticas de jogadores e salarios da NBA 2024-25 compilados para fins academicos. As abas da planilha indicam uso de estatisticas avancadas, estatisticas por jogo e dados salariais.

Este repositorio foi organizado para apresentacao de um projeto academico da disciplina de Ciencia de Dados. O foco e demonstrar o processo de analise, modelagem e interpretacao dos resultados.

## Resultados

Os resultados completos, graficos e conclusoes estao no notebook e no relatorio final em `docs/relatorio_final.pdf`.

## Uso academico

Este repositorio foi publicado como registro de um trabalho academico, com finalidade de avaliacao, estudo e portfolio.
