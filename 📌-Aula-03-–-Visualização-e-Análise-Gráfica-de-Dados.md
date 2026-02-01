# 📌 Aula 03 – Visualização e Análise Gráfica de Dados

**Gráfico de barras simples**

`df_limpo['experience_level'].value_counts().plot(`

    `kind='bar',`

    `title='Distribuição de Experiência'`

`)`

## Bibliotecas

`import seaborn as sns`
`import matplotlib.pyplot as plt`

**Gráfico de barras com Seaborn**

`sns.barplot(data=df_limpo, x='nivel_de_experiencia', y='salario_em_usd')`

**Customização**

`plt.figure(figsize=(5,5))`

`sns.barplot(data=df_limpo, x='nivel_de_experiencia', y='salario_em_usd')`

`plt.title('Distribuição de salário médio')`

`plt.xlabel('Nível do profissional')`

`plt.ylabel('Salário médio em dólar')`

`plt.show()`

**Agrupamento e ordenação**

`Ordem = (`

    `df_limpo.groupby('nivel_de_experiencia')['salario_em_usd']`

    `.mean()`

    `.sort_values(ascending=False)`

    `.round(2)`

    `.index`
`)`

**Histograma**

`sns.histplot(df_limpo['salario_em_usd'], bins=50, kde=True)`

**Boxplot**

`sns.boxplot(x=df_limpo['salario_em_usd'])`

**Gráficos interativos**

`import plotly.express as px`