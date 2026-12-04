# 📊 Dashboard Analítico de Qualidade e Risco Fiscal (Projeto Integrador V – A)

Solução analítica interativa desenvolvida para o **Projeto Integrador Extensionista V – A** do curso de Big Data e Inteligência Artificial da **PUC Goiás**, integrando os conhecimentos de **Técnicas de Visualização de Dados** e **Business Intelligence (BI)**.

O projeto foi construído a partir de uma necessidade real de negócio no contexto de auditoria fiscal e controle de qualidade no varejo, transformando dados operacionais em indicadores estratégicos para apoio à tomada de decisão.

## 🎯 Objetivo
Desenvolver uma aplicação analítica open source capaz de monitorar a performance de qualidade, identificar divergências tributárias (como ICMS e PIS/COFINS), ranquear clientes por impacto financeiro e conduzir a gestão por meio de uma narrativa clara orientada por dados (**Data Storytelling**).

## Conceitos e Boas Práticas Aplicadas
* **Definição de KPIs:** Indicadores-Chave de Desempenho voltados à performance de qualidade, impacto financeiro e risco tributário.
* **Visualização de Dados:** Seleção adequada de gráficos, hierarquia visual, uso consistente de cores, legibilidade e redução de ruídos gráficos.
* **Data Storytelling:** Organização lógica das informações, conduzindo o usuário desde o diagnóstico do problema até os principais insights e recomendações.
* **Interatividade:** Filtros dinâmicos e gráficos interativos para exploração dos dados pela equipe técnica e gestão.

##  Tecnologias Utilizadas
* **Python** — Linguagem principal
* **Pandas** — Tratamento, organização e agregação da base de dados
* **Streamlit** — Desenvolvimento da interface web do dashboard analítico
* **Plotly** — Construção de gráficos interativos e visualizações dinâmicas

## 📁 Estrutura do Projeto
```text
├── app.py                        # Aplicação principal do dashboard (Streamlit)
├── Performance de Qualidade.csv  # Base de dados utilizada nas análises
└── README.md                     # Documentação do projeto