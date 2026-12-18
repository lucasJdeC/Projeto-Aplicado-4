# Previsão de Casos de Arboviroses e Demanda Hospitalar

**Projeto Aplicado IV — Tecnologia em Ciência de Dados, Universidade Presbiteriana Mackenzie**

Produto analítico preditivo para apoiar a gestão hospitalar frente a surtos de arboviroses (dengue, zika e chikungunya) no município do Rio de Janeiro. O projeto prevê a evolução semanal de casos e internações a partir de dados epidemiológicos e climáticos e traduz essas previsões em um indicador operacional de nível de alerta hospitalar — **Normal, Atenção ou Crítico** — calibrado com a capacidade instalada de leitos.

## Problema e solução

Surtos de arboviroses pressionam a rede hospitalar de forma sazonal e difícil de antecipar. A solução combina:

- **Previsão de casos** por séries temporais, usando histórico epidemiológico e variáveis climáticas com defasagens (clima e sazonalidade como preditores);
- **Tradução em demanda hospitalar**: conversão das previsões de casos em internações e ocupação de leitos esperadas;
- **Indicador de alerta** (Normal / Atenção / Crítico) baseado na ocupação prevista dos leitos SUS, com priorização por Área de Planejamento (AP) do município.

## Dados e método

- **Fontes**: InfoDengue (casos semanais das três arboviroses), Open-Meteo (clima), SIH-SUS/TabNet (internações e dias de permanência) e CNES (leitos SUS instalados).
- **Alinhamento temporal**: séries organizadas por semana epidemiológica, com tratamento explícito de semanas ausentes (interpolação dentro do período coberto; ausência de dado não é tratada como zero casos).
- **Modelagem**: SARIMAX com variáveis climáticas exógenas, comparado a baselines e validado em esquema *walk-forward* (treino até 2024, validação em 2025).
- **Demanda e alerta**: desagregação das previsões municipais, estimativa de ocupação de leitos e classificação de risco por Área de Planejamento.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `Etapa 1/A1 - PROJETO APLICADO.pdf` | Etapa 1 — proposta e desenho inicial do projeto |
| `Etapa3_EDA_Modelagem_SARIMAX.ipynb` | Etapa 3 — EDA, modelagem preditiva SARIMAX, baselines e validação walk-forward |
| `Etapa4_Demanda_Alerta_AP_Class.ipynb` | Etapa 4 — demanda hospitalar, indicador de alerta e priorização por Área de Planejamento |
| `projeto_aplicado_IV_grupo_15_Final.ipynb` | Notebook final consolidado — documentação, EDA, modelagem e resultados do projeto completo |
| `diagrama_solucao.png` | Diagrama da solução proposta |

## Tecnologias

Python (Jupyter Notebook), pandas, NumPy, Matplotlib, SciPy, statsmodels (SARIMAX), scikit-learn, GeoPandas, PyTorch e Requests — conforme os imports dos notebooks.

## Grupo

- Carla de Jesus Dutra Paula
- Lucas José de Carvalho Anastácio

## Crédito

Este repositório espelha o projeto completo para fins de portfólio. O desenvolvimento foi continuado no repositório da colega de grupo: [CarlaDutra25/PROJETO-APLICADO-IV](https://github.com/CarlaDutra25/PROJETO-APLICADO-IV).
