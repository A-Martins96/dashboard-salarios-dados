# Dashboard de Salários na Área de Dados

Dashboard interativo em Python que explora 133 mil registros de salários na área de dados (2020 a 2025), com filtros por ano, senioridade, tipo de contrato e tamanho da empresa.

**Stack:** Python · Streamlit · pandas · Plotly

![Dashboard com filtros, métricas gerais e gráficos de salários](docs/dashboard.jpg)

## Sobre

Feito durante a **Imersão Dados com Python II, da Alura**. A estrutura do app segue a aula; a partir dela, ajustei o projeto para rodar só com os arquivos deste repositório e corrigi o caso em que os filtros não retornam nenhum registro.

## Funcionalidades

- Filtros na barra lateral: ano, senioridade, tipo de contrato e tamanho da empresa
- Métricas gerais: salário médio, salário máximo, total de registros e cargo mais frequente
- Gráficos: top 10 cargos por salário médio, distribuição salarial, proporção de trabalho remoto e mapa do salário médio de cientistas de dados por país
- Tabela com os dados filtrados

## Como executar

**Requisitos:** Python 3.12 (as versões fixadas de pandas ainda não têm pacote para o 3.14).

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   ·   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

O app abre em `http://localhost:8501`.

## Estrutura

```
app.py                     o dashboard (filtros, métricas, gráficos e tabela)
dados-imersao-final.csv    base tratada usada pelo app
requirements.txt           dependências com versões fixas
docs/dashboard.jpg         captura da tela
```

## Dados e créditos

- Conteúdo e estrutura do projeto: Imersão Dados com Python II, [Alura](https://www.alura.com.br).
- Base de dados: versão tratada publicada em [vqrca/dashboard_salarios_dados](https://github.com/vqrca/dashboard_salarios_dados), a partir de uma base pública de salários na área de dados. Valores em dólar (USD), salário anual.

## Autor

**André Martins** · [Portfólio](https://andre-smartins.vercel.app) · [LinkedIn](https://www.linkedin.com/in/andre-smartins/) · [GitHub](https://github.com/A-Martins96)
