# ✈️ Data Pipeline de Ocorrências Aéreas com Databricks
<div align="center">
  
[![Databricks](https://img.shields.io/badge/Databricks-%23FF3621?style=for-the-badge&logo=databricks&logoColor=white)]()
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)]()

</div>

## 📌 Descrição do Projeto
Este projeto implementa um **pipeline de dados baseado na Arquitetura Medalhão (Bronze, Prata, Ouro)** utilizando **Databricks** e **Delta Lake**.  
O objetivo é realizar a ingestão, transformação e análise de um **dataset público sobre ocorrências aéreas**, explorando conceitos de **engenharia de dados em tempo real**.  

---

## 🔄 Arquitetura do Pipeline

O fluxo de dados foi projetado seguindo boas práticas de **Lakehouse Architecture**, com ingestão simulada em **real-time**.  

```mermaid
flowchart LR
    A[.csv / .parquet / .delta] --> B[Particiona os dados]
    B --> C[Bronze 🥉 - Dados brutos]
    C --> D[Prata 🥈 - Dados tratados]
    D --> E[Ouro 🥇 - Dados analíticos]
````

---

## 📂 Estrutura de Pastas

Abaixo a estrutura do projeto e a função de cada arquivo:

```
00_origem/                           # Dados de origem
    view_full-data                   # Visualização do dataset completo
    create_partition-data            # Criação de partições para simulação

01_bronze-bruto/                     # Camada Bronze (dados brutos)
    simulationStream_loading-partition   # Simulação de ingestão em streaming
    loading-ocorrencia_archive           # Carregamento do dataset de ocorrências

02_prata-tratados/                   # Camada Prata (dados tratados)
    tratamens-silver_layer_ocorrencia    # Tratamento e padronização das ocorrências
    trataments-silver_layer_aero         # Tratamento e padronização dos dados das aeronaves

03_ouro-consumo/                     # Camada Ouro (dados prontos para consumo)
    gold_infos_ocorrencia+aeronaves      # União de ocorrências e aeronaves
    gold_infos-ocorrencias               # Dados consolidados de ocorrências
    gold_infos-aeronaves                 # Dados consolidados de aeronaves

utils/                               # Utilitários do pipeline
    schema_ocorrencia                   # Esquema dos dados de ocorrências
    schema_aeronave                     # Esquema dos dados de aeronaves
    reset-simulation_stream             # Script para resetar simulação em streaming
```

---

## 🎯 Principais Objetivos

* Simular ingestão de dados em **tempo real** no Databricks.
* Implementar a **Arquitetura Medalhão** para organizar o ciclo de vida dos dados.
* Utilizar **Delta Lake** para garantir confiabilidade, versionamento e escalabilidade.
* Realizar análises exploratórias sobre **ocorrências aéreas** a partir de dados públicos.

---

## 🛠️ Tecnologias e Ferramentas

* **Databricks** (ETL, notebooks e pipelines)
* **Delta Lake**
* **Pyhton com PySpark**
* **Arquitetura Medalhão (Bronze, Prata, Ouro)**
* **Simulação de Streaming (Real-Time Ingestion)**

---

## 📊 Resultados Esperados

* Pipeline resiliente e escalável para ingestão de dados.
* Dados organizados em camadas (raw → cleansed → analytics).
* Base confiável para geração de **insights e dashboards** sobre segurança aérea.

## 🚀 Próximos Passos

* Criar dashboards interativos conectados ao **Power BI** ou **Databricks SQL**.
