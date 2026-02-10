# Marketing Customer Segmentation & Classification 🎯

Este projeto foca na segmentação de clientes de cartão de crédito para apoiar estratégias de marketing personalizadas. O notebook utiliza técnicas de clustering (não supervisionado) para identificar perfis de consumo e, posteriormente, modelos de classificação (supervisionado) para prever esses segmentos.

## 📋 Descrição do Projeto
O notebook `marketing-dep-customer-segmentation-kmeans.ipynb` analisa um conjunto de dados com o comportamento de uso de aproximadamente 9.000 portadores de cartão de crédito ativos. Através da análise de variáveis como saldo, frequência de compras e adiantamentos em dinheiro, o projeto agrupa os clientes em clusters distintos e treina modelos para classificar novos clientes nesses perfis.

## 🌍 Contexto
Os dados abrangem os últimos seis meses de atividade dos clientes. Variáveis chave incluem:
- `BALANCE`: Saldo na conta.
- `PURCHASES`: Valor total de compras.
- `CASH_ADVANCE`: Valor de saques em dinheiro antecipados.
- `CREDIT_LIMIT`: Limite do cartão de crédito.
- `PAYMENTS`: Valor total pago.

## 🎯 Objetivo
- Realizar limpeza e imputação de dados (tratamento de valores nulos em `MINIMUM_PAYMENTS` e `CREDIT_LIMIT`).
- Explorar correlações e distribuições das variáveis.
- Determinar o número ideal de segmentos de clientes.
- Reduzir a dimensionalidade dos dados para melhorar a clusterização.
- Construir modelos preditivos para classificar clientes nos segmentos identificados.

## 🚀 Fluxo de Trabalho
1.  **Aquisição e Limpeza**: Download via Kaggle API, remoção de colunas irrelevantes (`CUST_ID`) e imputação de valores ausentes pela média.
2.  **EDA (Análise Exploratória)**: Visualização de histogramas e matriz de correlação para entender o comportamento de gastos e pagamentos.
3.  **Clustering (Não Supervisionado)**:
    - **PCA**: Análise de componentes principais para redução de dimensionalidade e visualização.
    - **K-Means**: Teste do método Elbow para definir o número de clusters (testado com 7 e refinado para 4).
    - **Autoencoders**: Uso de Redes Neurais (Deep Learning com TensorFlow/Keras) para extração de features e redução de dimensionalidade não linear.
4.  **Definição de Perfil**: Análise das características de cada um dos 4 clusters finais (ex: "Transatores Prudentes").
5.  **Classificação (Supervisionado)**:
    - Uso dos clusters gerados como *target* (rótulos).
    - Treinamento de modelos **Random Forest**, **SVM** e **XGBoost** para prever o segmento do cliente.

## 🛠️ Técnicas e Bibliotecas Utilizadas
- **Python**: Linguagem base.
- **Pandas & NumPy**: Manipulação de dados.
- **Seaborn & Matplotlib**: Visualização gráfica.
- **Scikit-learn**: PCA, K-Means, StandardScaler, Random Forest, SVM e métricas de avaliação.
- **TensorFlow/Keras**: Construção de Autoencoders (Camadas Dense).
- **XGBoost**: Algoritmo de Gradient Boosting para classificação.

## 📈 Principais Resultados
- A análise definiu **4 clusters** principais de clientes como a segmentação ideal após o uso de Autoencoders.
- Os modelos de classificação alcançaram alta acurácia na previsão desses segmentos, demonstrando que os perfis são bem definidos e distinguíveis pelas variáveis comportamentais.

## 💻 Como executar o notebook
1.  Instale as dependências:
    ```bash
    pip install -r requirements.txt
    ```
2.  Configure o arquivo `kaggle.json` para o download automático dos dados ou baixe o dataset `Customer_Data.csv` manualmente.
3.  Execute o notebook passo a passo em um ambiente Jupyter.