# 📌 Aula 04 – Ambientes Virtuais e Deploy com Streamlit

**Criar ambiente virtual**

`python3 -m venv .venv`

**Ativar ambiente (Windows)**

`.venv\Scripts\Activate`

**Liberar execução no PowerShell**

`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

**Arquivo requirements.txt**

`pandas==2.2.3`

`streamlit==1.44.1`

`plotly==5.24.1`

**Instalação das dependências**

`pip install -r requirements.txt`

**Configuração do Streamlit**

`import streamlit as st`

`st.set_page_config(`

    `page_title="Dashboard de Salários na Área de Dados",`

    `page_icon="📊",`

    `layout="wide",`
`)`

**Executar aplicação**

`streamlit run app.py`

ou

`python -m streamlit run app.py`
