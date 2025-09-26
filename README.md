# Exchange Rate (Câmbio) API & BI Project

Este projeto realiza a coleta, tratamento e visualização de dados de câmbio (possível para qualquer moeda) utilizando a API PTAX oficial do Banco Central do Brasil (BACEN), com o objetivo de disponibilizar informações atualizadas diariamente em um dashboard no Power BI.

## Contexto

Em um dos meus primeiros projetos no Sicredi, havia a necessidade de criar um BI de câmbio. Esse código foi desenvolvido em 29/01/2024. 

Este projeto automatiza a coleta diária das taxas de câmbio, evitando a necessidade de acessar o site do BACEN todos os dias e permitindo análises mais rápidas e visualizações mais ricas.

## Funcionalidades

- **Coleta de dados:** Consome a API PTAX oficial do BACEN.
- **Tratamento de dados:** 
  - Filtra dados intermediários do dia.
  - Organiza séries temporais para Euro (EUR) e Dólar (USD).
- **Visualização:** 
  - Gráfico de série temporal em linha.
  - Gráfico tipo candlestick para análise detalhada do comportamento diário.
- **Automação:** Dados preparados para uso diário no Power BI.

## Como utilizar

1. Clonar o repositório:
```bash
git clone https://github.com/tomas-torre/exchange_rate_api_project.git

