# Dashboard de Vendas - Assinaturas Xbox 🎮

Este repositório contém os dados e o dashboard interativo para análise de vendas de assinaturas Xbox, gerado a partir da base de subscritores e dos ativos de marca.

## 📁 Ficheiros

* `Dashboard_Vendas_Xbox.xlsx`: O ficheiro principal. Contém um dashboard formatado com métricas principais e gráficos, além da base de dados limpa.
* `805d54f9-6d53-4246-bed7-4aa2da615923.xlsx - B̳ases.csv`: Ficheiro de origem com os dados em bruto dos subscritores.
* `805d54f9-6d53-4246-bed7-4aa2da615923.xlsx - A̳ssets.csv`: Ficheiro de origem com o guia de estilo e cores da marca (utilizado para contextualização do design).

## 📊 Visão Geral do Dashboard

O dashboard incluído no ficheiro Excel (`Dashboard_Vendas_Xbox.xlsx`) foi concebido para fornecer uma visão rápida e clara sobre a performance do negócio. É composto por:

### KPIs (Indicadores-Chave de Desempenho)
* **Receita Total**: O valor financeiro total gerado por todos os subscritores.
* **Total de Assinaturas**: O volume total de utilizadores registados na base de dados.
* **Renovações Automáticas**: O número de utilizadores que optaram por manter a faturação recorrente ativa.

### Gráficos
1.  **Receita por Plano (Gráfico de Barras)**: Compara o volume financeiro gerado entre os planos `Core`, `Standard` e `Ultimate`.
2.  **Distribuição de Planos (Gráfico Circular)**: Demonstra a quota de utilizadores subscritos em cada um dos escalões de assinatura.
3.  **Estado da Renovação Automática (Gráfico Circular)**: Ilustra a proporção de clientes com a renovação automática ativa vs. inativa, útil para prever a retenção de utilizadores a longo prazo.

## 🚀 Como Utilizar

1.  Descarregue o ficheiro `Dashboard_Vendas_Xbox.xlsx`.
2.  Abra o ficheiro no Microsoft Excel (ou num software de folhas de cálculo compatível, como o Google Sheets).
3.  A primeira folha, **"Dashboard"**, apresenta a visão de gestão (gráficos e KPIs).
4.  A segunda folha, **"Base de Dados"**, contém os dados originais estruturados, permitindo realizar filtros personalizados e Tabelas Dinâmicas adicionais.

---
*Dashboard gerado automaticamente com recurso a Python (`pandas` e `openpyxl`).*
