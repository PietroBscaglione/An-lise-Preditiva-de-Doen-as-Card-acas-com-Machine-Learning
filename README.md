# Análise Preditiva de Doenças Cardíacas com Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=for-the-badge&logo=TensorFlow&logoColor=white)

**Status do Projeto: ✔️ Concluído**

## Descrição

As doenças cardiovasculares são uma das principais causas de morte globalmente. A detecção precoce é crucial para aumentar as chances de tratamento e recuperação do paciente.

Este projeto acadêmico explora a aplicação de modelos de Machine Learning supervisionado para prever a presença de doenças cardíacas com base em um conjunto de dados clínicos. O objetivo principal é construir e avaliar diferentes algoritmos de classificação, identificando o modelo com o melhor desempenho para um cenário de diagnóstico médico, onde a capacidade de identificar corretamente os casos positivos (alta revocação) é de extrema importância.

## Tecnologias Utilizadas

- **Python:** Linguagem principal do projeto.
- **Pandas:** Para manipulação e análise dos dados.
- **Scikit-learn:** Para pré-processamento, treinamento e avaliação dos modelos de Machine Learning.
- **Matplotlib & Seaborn:** Para visualização de dados e criação de gráficos.
- **TensorFlow & Keras:** Para a implementação do modelo de Rede Neural.
- **Google Colab:** Ambiente de desenvolvimento utilizado para executar o notebook.

## Dataset

O estudo utiliza o conjunto de dados **"Heart Failure Prediction"**, disponível publicamente no Kaggle. Ele contém 918 registros e 12 atributos clínicos que servem como preditores.

- **Link para o dataset:** [Kaggle: Heart Failure Prediction](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Variável Alvo:** `HeartDisease` (1 para presença de doença cardíaca, 0 para ausência).

## Pipeline do Projeto

O desenvolvimento seguiu as seguintes etapas:

1.  **Análise Exploratória e Pré-processamento:** Investigação inicial dos dados, tratamento de valores inconsistentes (como pressão arterial e colesterol zerados) e análise da distribuição das variáveis.
2.  **Encoding de Variáveis Categóricas:** Conversão de atributos nominais (ex: `Sex`, `ChestPainType`) em formato numérico utilizando `OneHotEncoder` para que possam ser utilizados pelos modelos.
3.  **Normalização dos Dados:** Aplicação de `StandardScaler` nas variáveis numéricas para padronizar a escala dos dados, garantindo que nenhuma característica domine o processo de aprendizado.
4.  **Treinamento e Avaliação:** Os modelos foram treinados e avaliados utilizando **validação cruzada de 10 folds** para garantir a robustez dos resultados.

## Modelos Avaliados

Foram implementados e comparados quatro algoritmos de classificação distintos:

- **K-Nearest Neighbors (KNN):** Um modelo baseado em instância que classifica um ponto de dado com base na classe de seus "vizinhos" mais próximos.
- **Rede Neural (MLPClassifier):** Um modelo de deep learning com camadas de neurônios para aprender padrões complexos.
- **Naive Bayes (GaussianNB):** Um classificador probabilístico baseado no Teorema de Bayes com uma suposição de independência entre os atributos.
- **Árvore de Decisão:** Um modelo que cria uma estrutura de árvore para tomar decisões com base nas características dos dados.

## Resultados e Conclusão

A performance de cada modelo foi medida utilizando Acurácia, Revocação (Recall), Precisão e F1-Score.

| Modelo | Acurácia | Revocação | Precisão | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| 🥇 **K-Nearest Neighbors (KNN)** | 0.86 | **0.91** | 0.85 | 0.88 |
| 🥈 Rede Neural (MLP) | 0.85 | 0.88 | 0.85 | 0.86 |
| 🥉 Naive Bayes | 0.84 | 0.87 | 0.84 | 0.85 |
| 🏅 Árvore de Decisão | 0.79 | 0.81 | 0.80 | 0.80 |

### Escolha do Melhor Modelo

No contexto de diagnóstico médico, minimizar a quantidade de falsos negativos (pacientes doentes classificados como saudáveis) é a prioridade máxima. Portanto, a **revocação (recall)** é a métrica mais importante.

O modelo **K-Nearest Neighbors (KNN)** foi o escolhido, pois alcançou a **maior revocação (0.91)**, demonstrando ser o mais confiável para identificar corretamente os pacientes que de fato possuem uma doença cardíaca.

## Como Executar o Projeto

Este projeto foi desenvolvido para ser executado no ambiente Google Colab.

1.  **Faça o download do dataset** a partir do link do Kaggle e salve o arquivo `heart.csv`.
2.  **Abra o notebook `T1_AM.ipynb`** no Google Colab.
3.  **Faça o upload do arquivo `heart.csv`** para o ambiente do Colab (ou monte seu Google Drive e ajuste o caminho do arquivo no código).
4.  **Execute todas as células** do notebook em ordem para replicar a análise e os resultados.

## 👨‍💻 Autores

- **Renato Dias Ferreira Campos**
- **Samuel Gerga Martin**
- **Pietro Bernardo Dutra Scaglione**
- **Lucas Castellari Casadei**
