# Credit Card Fraud Detection

Projeto de Machine Learning desenvolvido em Python para identificar possíveis fraudes em transações financeiras utilizando técnicas de classificação.

## Objetivo

Desenvolver e avaliar modelos de Machine Learning capazes de identificar transações fraudulentas, considerando o desafio do desbalanceamento entre transações legítimas e fraudulentas.

## Dataset

Foi utilizado o dataset Credit Card Fraud Detection, disponibilizado pelo TensorFlow.

**Fonte:** [Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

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
3. Transformação da variável `Amount` utilizando `np.log1p()`.
4. Separação dos dados em treino e teste com estratificação (80% treino e 20% teste).
5. Padronização das variáveis com `StandardScaler`.
6. Treinamento dos modelos de classificação.
7. Avaliação utilizando Precision, Recall e F1-score.
8. Análise da matriz de confusão.
9. Visualização e comparação dos resultados.

A divisão dos dados foi realizada com `random_state=42` para garantir a reprodutibilidade da separação entre treino e teste.

## Modelos avaliados

Foram utilizados três modelos:

- Regressão Logística
- Random Forest
- Random Forest Balanceado (`class_weight="balanced"`)

## Resultados

| Modelo | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Regressão Logística | 83,12% | 65,31% | 73,14% |
| Random Forest | 94,12% | 81,63% | 87,43% |
| Random Forest Balanceado | 96,05% | 74,49% | 83,91% |

## Conclusão

O modelo Random Forest apresentou o melhor desempenho geral nesta execução, alcançando Precision de 94,12%, Recall de 81,63% e F1-score de 87,43%.

Embora o Random Forest Balanceado tenha apresentado maior Precision (96,05%), o Random Forest convencional obteve maior Recall e F1-score, demonstrando melhor equilíbrio entre a identificação de fraudes e a confiabilidade dos alertas.

Os resultados reforçam a importância de avaliar diferentes métricas em conjuntos de dados desbalanceados.

## Aprendizados

Durante o desenvolvimento, foram aplicados conceitos de:

- Análise e preparação de dados.
- Pré-processamento e padronização.
- Machine Learning supervisionado.
- Classificação binária.
- Avaliação de modelos.
- Matriz de confusão.
- Detecção de fraudes.

## Autora

Projeto desenvolvido como parte da minha jornada de estudos em Ciência de Dados e Segurança da Informação.

**Tecnologias:** Python | Machine Learning | Data Analysis | Cybersecurity
