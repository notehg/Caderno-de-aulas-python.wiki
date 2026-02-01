# 📌 Aula 02 – Tratamento de Dados e Informações
**Identificação de valores nulos**

`df.isnull()`

`df.isnull().sum()`

**Valores únicos**

`df['ano_contratacao'].unique()`

**Filtrar linhas com nulos**

`df[df.isnull().any(axis=1)]`

## Estratégias de tratamento

* Inserir valores

* Remover registros

* Preencher valores

**Criando base simples**

`import numpy as np`

`import pandas as pd`

`df_salarios = pd.DataFrame({`

    `'Nome': ['Felipe Soares', 'Ruan Leite', 'Daniel Soares', 'Alisson Evangelista'],`

    `'Salarios': [2500, np.nan, 23920, np.nan]`

`})`

**Preenchendo nulos com média**

`df_salarios['media_salarial'] = df_salarios['Salarios'].fillna(`

    `df_salarios['Salarios'].mean().round(2)`

`)`

## Funções úteis

* mean() → média

* median() → mediana

* ffill() → valor anterior

* bfill() → valor posterior

* fillna('Não preenchido')

**Removendo nulos**

`df_limpo = df.dropna()`

**Conversão de tipos**

`df_limpo = df_limpo.assign(`

    `ano_contratacao=df_limpo['ano_contratacao'].astype('int64')`

`)`

**Seleção de colunas**

`df['ano_contrato']`