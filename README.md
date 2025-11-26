Projeto Y.Afisha - Análise de Métricas de Negócio e Marketing
📝 Descrição do Projeto
Este projeto tem como objetivo realizar uma análise detalhada dos dados de utilização, vendas e custos de marketing de um serviço digital (Y.Afisha) ao longo de um período. O foco é calcular e interpretar métricas chave de negócios e marketing, como Atividade do Usuário, Custo de Aquisição (CAC) e Valor Vitalício do Cliente (LTV), para fornecer recomendações estratégicas visando a otimização do investimento em marketing e o aumento da rentabilidade.

📊 Conjunto de Dados
A análise foi conduzida com base nos seguintes três arquivos CSV:

visits_log_us.csv: Log de visitas (sessões, dispositivos, fontes de tráfego).

orders_log_us.csv: Log de pedidos/compras (carimbo de data/hora, receita, ID do usuário).

costs_us.csv: Custos de marketing diários discriminados por fonte de tráfego.

💻 Tecnologias Utilizadas
Python

Pandas: Manipulação e análise de dados.

Matplotlib e Seaborn: Visualização de dados (gráficos de retenção, LTV, etc.).

Numpy: Suporte para operações numéricas.

🛠️ Etapas da Análise
Pré-processamento de Dados: Limpeza, padronização de colunas e conversão de tipos de dados (datetime).

Análise de Atividade e Comportamento: Cálculo de DAU, WAU, MAU e Taxa de Retenção por coorte.

Métricas de Aquisição e Financeiras: Cálculo do CAC por fonte, Volume Médio das Compras (AOV) e Lifetime Value (LTV) por coorte.

Avaliação da Rentabilidade: Comparação final entre LTV e CAC para direcionamento de investimento.

✨ Resultados Chave e Recomendações
💰 Canais de Marketing e Rentabilidade
Rentabilidade Geral: O LTV médio total é superior ao CAC médio, indicando que o negócio é rentável de forma geral. ✅

Canais Eficientes: Os canais 1 e 2 são os mais eficientes. Manter ou aumentar o investimento. 👍

Canais de Prejuízo: Os canais 3, 4, 9 e 10 estão gerando prejuízo (CAC > LTV). Reavaliação ou corte das campanhas. ❌

Canal Mediano: O canal 5 apresentou desempenho mediano e necessita de otimização. 📈

🛒 Otimização de Vendas e Comportamento
Valor Médio de Compra (AOV): A mediana de compras é de apenas $3 por usuário. É crucial focar em estratégias para aumentar o AOV (ex: promoções por compra em volume). 🎯

Frequência de Compra: Clientes demoram quase um mês e meio para voltar a comprar. ⏳

Retenção: Reforçar campanhas de marketing focadas na retenção e investigar por que muitos clientes fazem apenas uma compra. 🔄

📱/🖥️ Desempenho por Dispositivo
Desktop vs. Mobile: A quantidade de clientes que compram no desktop é quase 4 vezes maior do que no mobile. ⚠️

Otimização Mobile: O tempo de acesso na versão mobile é consideravelmente menor. Priorizar a otimização da versão mobile do site e do aplicativo para melhorar a experiência e aumentar a conversão. 📲