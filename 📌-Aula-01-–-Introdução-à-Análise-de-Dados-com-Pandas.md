# 📌 Aula 01 – Introdução à Análise de Dados com Pandas
**Importação da biblioteca**
`import pandas as pd`

## O que é o Pandas

> Biblioteca focada em análise e manipulação de dados, muito usada com CSVs e planilhas.

**Leitura de dados CSV**


`df = pd.read_csv(`


    `"https://raw.githubusercontent.com/guilhermeonrails/data-jobs/refs/heads/main/salaries.csv"`


`)`

**Visualização inicial**


`df.head()`


`df.head(10)`

**Informações gerais**


`df.info()`

**Estatísticas descritivas**


`df.describe()`

**Dimensões da base**


`df.shape`

`linhas, colunas = df.shape[0], df.shape[1]`


`print('A tabela contém:', linhas, 'linhas e', colunas, 'colunas')`

**Renomeando colunas**


`new_column_names = {`

    `'work_year': 'ano_de_trabalho',`

    `'experience_level': 'nivel_de_experiencia',`

    `'employment_type': 'tipo_de_emprego',`

    `'job_title': 'cargo',`

    `'salary': 'salario',`

    `'salary_currency': 'moeda_do_salario',`

    `'salary_in_usd': 'salario_em_usd',`

    `'employee_residence': 'residencia_do_empregado',`

    `'remote_ratio': 'proporcao_remoto',`

    `'company_location': 'localizacao_da_empresa',`

    `'company_size': 'tamanho_da_empresa'`

`}`


`df.rename(columns=new_column_names, inplace=True)`

**Contagem de valores**


**df['nivel_de_experiencia'].value_counts()**

**Mapeamento de categorias**


`nomenclatura_br = {`

    `'SE': 'senior',`

    `'MI': 'pleno',`

    `'EN': 'junior',`

    `'EX': 'executivo'`

`}`

`df['nivel_profissional'] = df['nivel_profissional'].map(nomenclatura_br)`

`df['nivel_profissional'].value_counts()`

**Dados categóricos**

`df.describe(include='object')`