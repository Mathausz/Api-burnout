# FlowAI — Análise de Risco de Burnout com Machine Learning

## Descrição

Este projeto tem como objetivo analisar dados relacionados ao ambiente de trabalho para identificar padrões associados ao **risco de burnout em funcionários**.

A partir de uma análise exploratória dos dados (EDA), foram definidos dois problemas de aprendizado de máquina:

* **Classificação:** prever o nível de risco de burnout de um funcionário.
* **Regressão:** prever o nível de bem-estar do funcionário.

O projeto realiza todo o pipeline de Machine Learning, desde o carregamento e análise dos dados até o treinamento, avaliação e salvamento dos modelos treinados.

---

# Estrutura do Projeto

```
flowai/
│
├── flowai.py                     # Script principal com todo o pipeline de ML
├── dados_risco_burnout.csv       # Dataset utilizado
├── classification_model.joblib   # Modelo treinado para classificação
├── regression_model.joblib       # Modelo treinado para regressão
└── README.md                     # Documentação do projeto
```

---

# Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

---

# Pipeline de Machine Learning

## 1. Carregamento dos Dados

O dataset `dados_risco_burnout.csv` é carregado utilizando a biblioteca **Pandas**.

## 2. Análise Exploratória de Dados (EDA)

A análise inclui:

* inspeção das primeiras e últimas linhas
* análise da estrutura do dataset
* estatísticas descritivas
* verificação de valores ausentes
* distribuição das variáveis numéricas
* análise das variáveis categóricas
* matriz de correlação entre variáveis

Essa etapa permite compreender melhor os dados e definir os modelos a serem utilizados.

---

# Pré-processamento dos Dados

As variáveis categóricas são transformadas utilizando **One-Hot Encoding**, permitindo que os modelos de Machine Learning processem essas informações.

Colunas transformadas:

* Tipo_Contrato
* Cargo
* Area_Atuacao

---

# Modelos de Machine Learning

## 1. Classificação — Risco de Burnout

**Objetivo:**
Prever o nível de risco de burnout do funcionário.

**Variável alvo:**

```
risco_burnout
```

**Algoritmo utilizado:**

Random Forest Classifier

**Métricas avaliadas:**

* Acurácia
* Precisão
* Recall
* F1-Score
* Matriz de Confusão

---

## 2. Regressão — Nível de Bem-Estar

**Objetivo:**
Prever o nível de bem-estar do funcionário.

**Variável alvo:**

```
Nivel_Bem_Estar
```

**Algoritmo utilizado:**

Random Forest Regressor

**Métricas avaliadas:**

* MAE (Mean Absolute Error)
* MSE (Mean Squared Error)
* RMSE (Root Mean Squared Error)
* R² (Coeficiente de determinação)

---

# Resultados

## Classificação — Risco de Burnout

* Acurácia: **0.60**
* Precisão: **0.49**
* Recall: **0.60**
* F1-Score: **0.53**

O modelo conseguiu identificar padrões moderados nos dados para classificação de risco.

---

## Regressão — Nível de Bem-Estar

* MAE: **2.48**
* MSE: **8.09**
* RMSE: **2.84**
* R²: **-0.11**

O desempenho indica que o modelo ainda pode ser aprimorado com:

* engenharia de features
* ajuste de hiperparâmetros
* novos algoritmos

---

# Salvamento dos Modelos

Os modelos treinados são persistidos utilizando **Joblib**:

```
classification_model.joblib
regression_model.joblib
```

Esses arquivos permitem reutilizar os modelos posteriormente, por exemplo em uma **API REST com Flask**.

---

# Como Executar o Projeto

## 1. Instalar dependências

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## 2. Executar o script

```bash
python flowai.py
```

Após a execução, os modelos treinados serão gerados na pasta do projeto.

---

# Possíveis Melhorias Futuras

* ajuste de hiperparâmetros dos modelos
* engenharia de novas features
* teste com outros algoritmos
* criação de uma API com Flask para disponibilizar as previsões
* criação de dashboard para visualização dos dados

---

# Autor

Mathaus Victor Souza Marcelino**.
# Nota 
projeto ainda em desevolvimento
