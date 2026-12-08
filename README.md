# Credit Card Fraud Detection

Projeto de Machine Learning desenvolvido em Python para identificar possíveis fraudes em transações financeiras utilizando técnicas de classificação.

## Objetivo

Desenvolver e avaliar modelos de Machine Learning capazes de identificar transações fraudulentas, considerando o desafio do desbalanceamento entre transações legítimas e fraudulentas.

## Dataset

Foi utilizado o dataset Credit Card Fraud Detection, disponibilizado pelo TensorFlow.

- Total de transações: 284.807
- Transações legítimas: 284.315
- Transações fraudulentas: 492
- Variável-alvo: `Class`
  - `0`: Transação legítima
  - `1`: Transação fraudulenta

As variáveis V1 a V28 são atributos transformados por PCA.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Etapas do desenvolvimento

1. Carregamento e exploração dos dados.
2. Análise da distribuição das classes.
3. Transformação da variável Amount utilizando `np.log1p()`.
4. Separação dos dados em treino e teste com estratificação.
5. Padronização das variáveis com StandardScaler.
6. Treinamento dos modelos de classificação.
7. Avaliação utilizando Precision, Recall e F1-score.
8. Análise da matriz de confusão.
9. Visualização e comparação dos resultados.

## Modelos avaliados

Foram utilizados três modelos:

- Regressão Logística
- Random Forest
- Random Forest Balanceado (`class_weight="balanced"`)

## Resultados

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 89,71% | 62,24% | 73,49% |
| Random Forest | 96,05% | 74,49% | 83,91% |
| Random Forest Balanceado | 94,81% | 74,49% | 83,43% |

## Conclusão

O modelo Random Forest apresentou o melhor desempenho geral nesta execução, alcançando 96,05% de Precision e 83,91% de F1-score.

O projeto demonstrou a importância da avaliação de diferentes métricas em problemas de classificação com dados desbalanceados, especialmente no contexto de detecção de fraudes financeiras.

## Aprendizados

Durante o desenvolvimento, foram aplicados conceitos de:

- Análise e preparação de dados.
- Pré-processamento e padronização.
- Machine Learning supervisionado.
- Classificação binária.
- Avaliação de modelos.
- Matriz de confusão.
- Detecção de anomalias e fraudes.

## Autora

Projeto desenvolvido como parte da minha jornada de estudos em Ciência de Dados e Segurança da Informação.

**Tecnologias:** Python | Machine Learning | Data Analysis | Cybersecurity
