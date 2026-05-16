# Análise Exploratória de Dados — Sample Superstore

## 1. Identificação do Projeto e do Autor

- **Projeto:** Análise Exploratória de Dados (AED) — Sample Superstore
- **Autor:** Rodrigo Tomazi
- **Curso:** Introdução ao Data Science (IP 20h A) — SCTEC / SENAI-SC
- **Ciclo:** Carreira Tech — Ciclo 2
- **Data de entrega:** 2026-05-16
- **Linguagem:** Python 3.10+
- **Ambiente:** Google Colab / Jupyter Notebook

---

## 2. Descrição das Etapas de Desenvolvimento

### Etapa 1 — Importação e Compreensão dos Dados
O dataset *Sample Superstore* foi carregado a partir do arquivo CSV disponibilizado pelo Kaggle (fonte: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final). Realizou-se a exploração inicial com `.info()`, `.describe()` e `.head()`, identificando as 21 colunas disponíveis, os tipos de dados e a dimensão do dataset (9.994 registros).

### Etapa 2 — Tratamento e Preparação dos Dados
- **Padronização de colunas:** todos os nomes foram convertidos para letras minúsculas com underscores, eliminando espaços e caracteres especiais.
- **Valores nulos:** verificados com `.isnull().sum()`. O dataset não apresentou valores nulos, mantendo-se a integridade total.
- **Duplicatas:** verificadas com `.duplicated()`. Nenhuma linha duplicada foi encontrada.
- **Conversão de tipos:** colunas de data (`Order Date`, `Ship Date`) convertidas para `datetime` via `pd.to_datetime()`. Colunas numéricas (`Sales`, `Profit`, `Discount`, `Quantity`) verificadas e forçadas com `pd.to_numeric()`.
- **Colunas auxiliares criadas:** `ano`, `mes`, `ano_mes` (para análise temporal) e `margem_lucro` (percentual de lucro sobre vendas).
- **Outliers:** detectados pelo método IQR em `Sales` e `Profit`. Optou-se por mantê-los, pois representam pedidos legítimos de alto valor, não erros de entrada. Boxplots gerados para visualização.

### Etapa 3 — Análise Exploratória de Dados (AED)
Foram aplicados filtros, ordenações e agrupamentos (`GroupBy`) para responder às principais perguntas de negócio:

- **Por Categoria:** Technology lidera em vendas e lucro; Furniture tem a menor margem.
- **Por Sub-Categoria:** Tables e Bookcases operam com prejuízo consistente.
- **Por Segmento:** Consumer representa ~50% das vendas; Corporate possui margem superior.
- **Por Região:** West é a região mais lucrativa; Central apresenta menor margem proporcional.
- **Desconto × Lucro:** correlação negativa significativa; descontos acima de 20% levam a lucro médio negativo.
- **Tendência temporal:** crescimento de vendas ano a ano; lucro não acompanha proporcionalmente devido ao aumento de descontos.
- **Sazonalidade:** picos em novembro e dezembro; meses de janeiro e fevereiro são historicamente mais fracos.

### Etapa 4 — Visualizações Geradas
Foram gerados e salvos automaticamente os seguintes gráficos:

| Arquivo                                     | Conteúdo                                         |
|---------------------------------------------|--------------------------------------------------|
| `graficos/outliers_boxplot.png`             | Boxplots das variáveis numéricas                 |
| `graficos/vendas_lucro_categoria.png`       | Barras: vendas e lucro por categoria             |
| `graficos/vendas_lucro_subcategoria.png`    | Barras horizontais: por sub-categoria            |
| `graficos/desempenho_segmento.png`          | Pizza: vendas, lucro e pedidos por segmento      |
| `graficos/vendas_regiao.png`                | Barras agrupadas: vendas vs lucro por região     |
| `graficos/desconto_vs_lucro.png`            | Scatter + linha de tendência; faixas de desconto |
| `graficos/tendencias_temporais.png`         | Série temporal mensal de vendas e lucro          |
| `graficos/sazonalidade_mensal.png`          | Sazonalidade por mês do ano                      |
| `graficos/top_produtos.png`                 | Top 10 produtos por lucro e por prejuízo         |
| `graficos/distribuicoes.png`                | Histogramas: vendas, lucro e desconto            |
| `graficos/correlacao_heatmap.png`           | Mapa de calor de correlações                     |
| `graficos/cruzamento_categoria_segmento.png`| Heatmap cruzado categoria × segmento             |
| `graficos/modo_envio.png`                   | Volume de pedidos por modo de envio              |

---

## 3. Principais Decisões Tomadas Durante o Tratamento dos Dados

1. **Manutenção dos outliers:** valores extremos em `Sales` e `Profit` foram identificados e analisados, mas não removidos, pois representam grandes contratos ou pedidos corporativos legítimos. Removê-los distorceria a análise de negócio.

2. **Criação da coluna `margem_lucro`:** calculada como `(profit / sales) * 100`, permite comparar eficiência entre categorias independentemente do volume absoluto de vendas.

3. **Uso do período mensal (`ano_mes`):** agrupamento por período mensal com `pd.Period` oferece granularidade adequada para identificar sazonalidade e tendências sem ruído excessivo.

4. **Limite de desconto na análise de faixas:** as faixas de desconto foram definidas em intervalos de 10 pontos percentuais (0%, 1–10%, 11–20%...) para facilitar a interpretação gerencial do impacto de cada nível de desconto na rentabilidade.

5. **Codificação `latin-1`:** utilizada no carregamento do CSV para garantir compatibilidade com caracteres especiais presentes no dataset original.

---

## 4. Principais Insights Obtidos

1. **Descontos acima de 20% destroem valor:** a correlação negativa entre desconto e lucro é clara e consistente. Produtos com desconto superior a 20% apresentam lucro médio negativo, indicando que a política de descontos precisa de revisão urgente.

2. **Tables e Bookcases são categorias problemáticas:** mesmo gerando vendas, essas sub-categorias operam com prejuízo, sugerindo custos estruturais incompatíveis com o preço praticado.

3. **Technology é o motor de lucro:** apesar de não ser a categoria com maior número de pedidos, Technology entrega as maiores margens absolutas e percentuais.

4. **Sazonalidade forte no Q4:** novembro e dezembro concentram picos de vendas e lucro, provavelmente relacionados a Black Friday e compras de final de ano. Ações promocionais nesses meses devem ser planejadas com antecedência.

5. **Segmento Corporate merece atenção estratégica:** embora menor em volume, apresenta margem superior ao Consumer, indicando maior qualidade de receita.

6. **Região West lidera em todos os KPIs:** concentra o maior volume de vendas, pedidos e lucro absoluto, sendo a região mais estratégica para o negócio.

---

## 5. Guia Rápido de Execução do Projeto

### Pré-requisitos
- Python 3.8 ou superior
- Bibliotecas: `pandas`, `numpy`, `matplotlib`, `seaborn`

### Instalação das dependências
```bash
pip install pandas numpy matplotlib seaborn
```

### No Google Colab (recomendado)
1. Acesse [https://colab.research.google.com](https://colab.research.google.com)
2. Clique em **"Fazer upload de notebook"** e selecione `analise_superstore.ipynb`
3. Faça upload do arquivo `Sample - Superstore.csv` pelo painel lateral (ícone de pasta) ou descomente as linhas `from google.colab import files` no início do notebook
4. Execute todas as células: menu **"Ambiente de execução" > "Executar tudo"**

### Localmente (Jupyter Notebook / VS Code)
1. Coloque `analise_superstore.ipynb` e `Sample - Superstore.csv` na mesma pasta
2. Execute no terminal:
```bash
jupyter notebook analise_superstore.ipynb
```
3. Execute todas as células sequencialmente

### Resultado esperado
Ao final da execução, serão gerados automaticamente na mesma pasta:
- 13 arquivos de gráficos (`.png`)
- 4 arquivos CSV de resumo (`resumo_categoria.csv`, `resumo_subcategoria.csv`, `resumo_segmento.csv`, `resumo_regiao.csv`)

---

## 6. Estrutura de Arquivos do Projeto

```
Desafio Ciclo 2/
├── analise_superstore.ipynb     # Notebook principal com toda a análise
├── Sample - Superstore.csv      # Dataset original (Kaggle)
├── DOCUMENTACAO.md              # Este arquivo de documentação
├── resumo_categoria.csv
├── resumo_subcategoria.csv
├── resumo_segmento.csv
├── resumo_regiao.csv
└── graficos/
    ├── outliers_boxplot.png
    ├── vendas_lucro_categoria.png
    ├── vendas_lucro_subcategoria.png
    ├── desempenho_segmento.png
    ├── vendas_regiao.png
    ├── desconto_vs_lucro.png
    ├── tendencias_temporais.png
    ├── sazonalidade_mensal.png
    ├── top_produtos.png
    ├── distribuicoes.png
    ├── correlacao_heatmap.png
    ├── cruzamento_categoria_segmento.png
    └── modo_envio.png
```

---

*Projeto desenvolvido para o Desafio Extra do curso Introdução ao Data Science (IP 20h A) — SCTEC / SENAI-SC, Ciclo 2 da Carreira Tech.*
