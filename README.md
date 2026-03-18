# Fraud Detection Pipeline with Databricks

Pipeline de detecção de fraude construído no Databricks com arquitetura **Medallion (Bronze, Silver e Gold)**, análise exploratória, dashboard analítico e modelo de Machine Learning para previsão de transações fraudulentas.

## Visão Geral

Este projeto foi desenvolvido a partir de um dataset transacional sintético com o objetivo de simular um fluxo real de engenharia e análise de dados voltado para **fraude financeira**.

A solução cobre todas as etapas principais de um projeto moderno em lakehouse:

- ingestão de dados brutos
- limpeza e padronização
- construção de KPIs analíticos
- visualização de indicadores
- treinamento de modelo preditivo
- análise das previsões do modelo

## Arquitetura

O projeto segue a arquitetura **Medallion**:

### Bronze
Camada de ingestão bruta com persistência dos dados originais e metadados técnicos.

### Silver
Camada de limpeza e padronização, com correção de tipos, remoção de registros inválidos e deduplicação.

### Gold
Camada analítica com agregações e indicadores para consumo em dashboards e análises de negócio.

## Estrutura do Projeto

```text
01_bronze_ingestion_fraud_dataset
02_silver_data_cleaning
03_gold_fraud_kpis
04_fraud_analysis_dashboard
05_fraud_detection_model
06_model_analysis