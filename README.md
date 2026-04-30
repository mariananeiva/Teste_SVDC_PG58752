# Teste_SVDC_PG58752

## 1. Transformação de Dados (ETL – Power Query)

O processo de preparação dos dados foi realizado no Power Query com o objetivo de garantir consistência, qualidade e adequação à análise.

### Importação e Estruturação

O dataset foi importado a partir de um ficheiro CSV contendo informação energética por país e por ano. Após a importação:

- Foram promovidos os cabeçalhos corretamente  
- Ajustado o tipo de dados das colunas  

---

### Limpeza de Dados

#### Tratamento de Tipos de Dados

- Colunas numéricas (ex: `gdp`, `population`, consumos energéticos) foram convertidas para número decimal  
- Colunas categóricas (ex: `country`) mantidas como texto  
- Coluna `year` convertida para número inteiro  

#### Tratamento de Valores Nulos

- Identificados valores `null` em várias colunas  
- Mantidos quando não comprometiam a análise global  
- Evitou-se imputação artificial para não enviesar resultados  

#### Seleção de Colunas Relevantes

Foram removidas colunas irrelevantes ou redundantes para simplificar o modelo, mantendo apenas:

- `country`  
- `year`  
- `population`  
- `gdp`  
- `coal_consumption`  
- `gas_consumption`  
- `oil_consumption`  
- `renewables_consumption`  
- `solar_consumption`  
- `electricity_generation`  

---

### Criação de Métricas Derivadas

Foram criadas medidas para enriquecer a análise:

#### Total Energy

```DAX
Total Energy = 
[coal_consumption] + 
[gas_consumption] + 
[oil_consumption] + 
[renewables_consumption]
```

#### Total Fossil

```DAX
Total Fossil = 
[coal_consumption] + 
[gas_consumption] + 
[oil_consumption]
```

#### Renewable %

```DAX
Renewable % = 
DIVIDE([renewables_consumption], [Total Energy])
```

Estas métricas permitem comparar consumo total, dependência de fósseis e nível de sustentabilidade.

---

## 2. Análise e Visualização

O relatório foi dividido em dois dashboards com objetivos distintos.

---

## Dashboard 1 – Global Energy Overview

### Objetivo

Fornecer uma visão global da evolução e composição do consumo energético.

### KPIs Principais

- Total Energy Consumption  
- Total Fossil Consumption  
- Renewable Energy (%)  

Permitem uma leitura rápida do estado energético global.

---

### Gráfico de Linha (Evolução Temporal)

- Eixo: `year`  
- Valores: Total Energy e Total Renewable  

Mostra o crescimento do consumo energético ao longo do tempo e a evolução das energias renováveis.

---

### Gráfico Donut (Mix Energético)

Comparação entre:

- Energia fóssil  
- Energia renovável  

Evidencia a forte dependência global de combustíveis fósseis.

---

### Interatividade (Bookmarks)

Foram implementados bookmarks para alternar entre:

- Energy View (foco no consumo total)  
- Sustainability View (foco nas renováveis)  

Melhora a experiência do utilizador e permite diferentes perspetivas de análise.

---

## Dashboard 2 – Country Energy Analysis

### Objetivo

Analisar o comportamento energético por país e comparar desempenho.

---

### Mapa (Top Países)

- Localização: `country`  
- Tamanho: Total Energy  
- Filtro: Top 10 países  

Identifica os maiores consumidores globais.

---

### Gráfico de Barras

- Eixo: `country`  
- Valor: Renewable %  
- Filtro: Top 10  

Mostra os países mais sustentáveis.

---

### Tabela Analítica

Inclui:

- Country  
- Total Energy  
- Renewable %  
- Population  

Permite análise detalhada e comparação direta.

---

### Tooltips

Foram implementadas tooltips personalizadas com:

- Renewable %  

Permite obter informação adicional ao passar o rato sobre os elementos.

---

### Interatividade

- Filtros por país e ano  
- Navegação dinâmica entre visualizações  

---

## Insights Principais

- O consumo energético global tem vindo a aumentar ao longo do tempo  
- A dependência de combustíveis fósseis continua dominante  
- As energias renováveis apresentam crescimento, mas ainda com peso reduzido  
- Existe grande variação entre países no que diz respeito à sustentabilidade energética  

---

## Conclusão

O relatório permite analisar o consumo energético sob duas perspetivas:

- Global (tendências e composição)  
- Local (comparação entre países)  

A utilização de métricas derivadas, filtros interativos e visualizações adequadas possibilita uma análise clara, dinâmica e orientada a insights.
