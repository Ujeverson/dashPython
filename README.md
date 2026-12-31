# Dashboard de financiamento agropecuário em Goiás (2014–2024)

Protótipo didático de visualização de dados em Python e Streamlit, com foco em séries históricas de financiamento/investimento agropecuário por localidade em Goiás.

## Escopo e funcionalidades

- Leitura de CSV com valores no formato brasileiro.
- Tratamento das colunas anuais e cálculo de médias descritivas.
- Filtro por localidade ou visão geral.
- Gráficos de barras e linhas da evolução temporal.
- Comparação de uma localidade com a média das localidades.
- Identificação do ano de maior valor na localidade selecionada.

## Estrutura

| Arquivo | Finalidade |
|---|---|
| `dashboard_app.py` | Aplicação Streamlit |
| `dasboard_app.ipynb` | Notebook de desenvolvimento |
| `finanAgroGoias2014-2024.csv` | Base usada pelo painel |
| `finanAgroGoias2014-2024.xlsx` | Versão em planilha |
| `indiceIGPM.csv`, `igpm.txt` | Materiais complementares |
| `pdfs/` | Material didático |

## Execução local

```bash
git clone https://github.com/Ujeverson/dashPython.git
cd dashPython
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install streamlit streamlit-folium pandas matplotlib folium
streamlit run dashboard_app.py
```

Abra o endereço local indicado no terminal.

## Limitações e transparência

A base possui uma coluna de localidade e colunas de 2014 a 2024. A proveniência oficial, unidade e definição exata do indicador precisam ser documentadas antes de utilizar o painel em pesquisa ou decisão pública. O script histórico converte o marcador `-` em zero; essa opção deve ser reavaliada para distinguir ausência de observação de valor zero. O painel exibe valores conforme fornecidos pela base e não aplica automaticamente a correção monetária pelo IGP-M. As médias não representam necessariamente totais estaduais.

Este repositório demonstra o fluxo de visualização e não é um painel institucional em produção.

Documentação revisada com apoio de IA generativa; código e dados originais preservados.
