# PT

# Industrial VFFS Film Waste & Maintenance Analytics Dashboard

## Resumo do Projeto
Modelo analítico desenvolvido em **Microsoft Excel** para monitorizar e auditar o desperdício de filme plástico e taxas de não-conformidade em máquinas ensacadoras automáticas (VFFS) no setor alimentar, com um dashboard interativo de quatro páginas. O projeto cruza dados operacionais de produção com o comportamento mecânico da linha para otimizar os ciclos de manutenção preventiva.

**Nota sobre os dados:** o conjunto de dados (1.792 registos de produção, out/2023 a set/2026, 13 produtos) é sintético. Foi gerado para refletir a estrutura, a escala e os modos de falha de linhas VFFS reais, com base nos meus 15 anos de experiência na indústria alimentar. Os valores ilustram o método de custeio e os dados de manutenção são um cenário simulado.

---

## Pré-visualização do Dashboard

![Descrição da Imagem](imagens/analise_geral.png)

![Descrição da Imagem](imagens/analise_geral_filtro.png)

![Descrição da Imagem](imagens/nao_conformidade.png)

![Descrição da Imagem](imagens/totais.png)

![Descrição da Imagem](imagens/totais_filtro.png)

---

## O que o modelo faz
* Converte cada registo de produção num custo de desperdício: metros de filme rejeitado × custo do filme por metro.
* Classifica as embalagens rejeitadas por causa (desvio de peso, embalagem danificada, defeito de impressão).
* Mostra o custo por produto, mês e ano, e o custo por saco produzido.
* Testa, como cenário simulado, o comportamento da taxa de rejeição à medida que aumentam os dias desde a última manutenção.

---

## Principais métricas

| Métrica | Valor | Definição |
| :--- | :--- | :--- |
| Custo total de desperdício | 16.972 € | Metros de filme rejeitado × custo do filme por metro |
| Filme desperdiçado | 123.845 m | Soma do filme rejeitado |
| Embalagens rejeitadas | 397.453 (7,4%) | Embalagens não conformes ÷ total de embalagens |
| Custo de desperdício por saco produzido | 0,0034 € | Custo total de desperdício ÷ embalagens produzidas |
| Média de dias entre manutenções (simulado) | ~52 | Média dos dias decorridos antes de cada nova manutenção |

### Resultados do modelo (dados sintéticos)

* Os desvios de peso são **86,5%** das embalagens não conformes; as embalagens danificadas **10%** e os defeitos de impressão **3,5%**.
* O custo de desperdício reparte-se de forma uniforme pelos produtos: nenhum ultrapassa cerca de **11%** do total.
* No cenário de manutenção simulado, a taxa de rejeição sobe de **5,8%** (até 15 dias desde a manutenção) para **9,4%** (45 a 60 dias). Mostra o teste que o modelo faria com dados reais de fábrica.

---

## Funcionalidades do Excel utilizadas

* Tabelas estruturadas, PROCV para associar atributos do produto e colunas calculadas.
* SE para isolar os eventos de manutenção, com médias nas tabelas dinâmicas que ignoram células vazias.
* Tabelas e gráficos dinâmicos, com segmentadores de ano, mês e produto.
* Cartões de KPI alimentados por OBTERDADOSDIN (GETPIVOTDATA).
* Quatro folhas de dashboard com botões de navegação e grelhas ocultas.

---

## Estrutura do Repositório
* `Projeto_Desperdicio_Ensacadora.xlsx`: O ficheiro Excel completo com o modelo analítico e interativo.
* `imagens/`: Pasta com as imagens utilizadas na documentação.

# EN

# Industrial VFFS Film Waste & Maintenance Analytics Dashboard

## Project Summary
An analytical model developed in **Microsoft Excel** to monitor and audit plastic film waste and non-compliance rates on automatic bagging machines (VFFS) within the food sector, featuring an interactive four-page dashboard. The project correlates operational production data with the mechanical performance of the line to optimize preventive maintenance cycles.

**About the data:** The dataset (1,792 production records, Oct 2023 – Sep 2026, covering 13 products) is synthetic. It was generated to reflect the structure, scale, and failure modes of actual VFFS lines, drawing on my 15 years of experience in the food industry. The figures illustrate the costing methodology, and the maintenance data represents a simulated scenario.

---

## Dashboard Preview

![Descrição da Imagem](imagens/vffs_general.jpeg)

![Descrição da Imagem](imagens/vffs_costs.jpeg)

![Descrição da Imagem](imagens/vffs_non_conformances.jpeg)

![Descrição da Imagem](imagens/vffs_totals.png)

---

## What the model does
* Converts each production record into a waste cost: meters of rejected film × cost of film per meter.
* Categorizes rejected packaging by cause (weight deviation, damaged packaging, printing defect).
* Displays the cost by product, month, and year, as well as the cost per bag produced.
* Simulates a scenario to test how the rejection rate behaves as the number of days since the last maintenance increases.

---

## Key Metrics

| Metric | Value | Definition |
| :--- | :--- | :--- |
| Total waste cost | €16,972 | Rejected film meters × film cost per meter |
| Wasted film | 123,845 m | Sum of rejected film |
| Rejected packages | 397,453 (7.4%) | Non-conforming packages ÷ total packages |
| Waste cost per bag produced | €0.0034 | Total waste cost ÷ bags produced |
| Average days between maintenance (simulated) | ~52 | Average number of days elapsed before each new maintenance |

### Model Results (Synthetic Data)

* Weight deviations account for **86.5%** of non-conforming packages; damaged packages **10%**, and print defects **3.5%**.
* Waste cost is evenly distributed across products: none exceeds roughly **11%** of the total.
* In the simulated maintenance scenario, the rejection rate rises from **5.8%** (up to 15 days since maintenance) to **9.4%** (45 to 60 days). This demonstrates the test the model would run with real factory data.

---

## Excel features used

* Structured tables, VLOOKUP to associate product attributes, and calculated columns.
* IF functions to isolate maintenance events, with averages in PivotTables that ignore empty cells.
* PivotTables and PivotCharts, with slicers for year, month, and product.
* KPI cards powered by GETPIVOTDATA.
* Four dashboard sheets featuring navigation buttons and hidden gridlines.

---

## Repository Structure
* **Projeto_Desperdicio_Ensacadora.xlsx**  
The complete Excel file containing the analytical and interactive model.

* **imagens/:**  
Folder containing the images used in the documentation.
