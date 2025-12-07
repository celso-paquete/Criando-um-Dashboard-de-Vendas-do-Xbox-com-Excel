# Criando-um-Dashboard-de-Vendas-do-Xbox-com-Excel
Criar um dashboard de vendas, com foco na organização e visualização de dados. O objetivo é transformar dados brutos em informações visuais claras e úteis, permitindo uma análise eficaz do desempenho de vendas e a tomada de decisões baseadas em dados.
DASH BOARD XBOX Readme

🚨Aplicação do método ABCD com quatro abas (A - Assets, B - Base de dados, C - Calculos em tabelas dinamicas e D - Dashboard)

🚨Pergunta de Negócio 1 - Qual faturamento Total de vendas de planos anuais (contendo todas as assinaturas agregadas) e Pergunta de Negócio 2 - Qual Faturamento Total de vendas de planos anuais , separado por auto renovação não é por auto renovação
=> Tabela dinamica com os seguintes campos:
Filtro -  Subscription Type (com o filtro marcado em anual)
Linhas - Auto Renewal
Valores - Total Value (Resumidos como Soma)

🚨Pergunta de Negócio 3 - Total de Vendas de Assinaturas do EA Play em todas às subscrições/planos
=> Tabela dinamica com os seguintes campos: 
Filtro -  Subscription Type (sem opções marcadasl)
Linhas - Plan
Valores - EA Play Season PassPrice (valores Resumidos como Soma) - OBS - Referenciar o total em uma celula o valor formatado com tipo moeda

🚨Pergunta Negócio 4 - Total de Vendas de Assinaturas do Minecraft Season Pass em todas às subscrições/planos
=> Tabela dinamica com os seguintes campos: 
Filtro -  Subscription Type (sem opções marcadasl)
Linhas - Plan
Valores - Minecraft Season Pass Price  (Valores Resumidos como Soma) - OBS - Referenciar o total em uma celula o valor formatado com tipo moeda

🚨Pergunta Negócio 5 -Pergunta Negócio 5 - Qual a diferença entre o EA Play e o Minecraft em termos percentuais
Calculo
Diferença entre vendas do  EA Play e do Minecraft = Celula com a soma do total de vendas da EA play - (Subtração) Celula com a Soma do total de vendas do Minecraft
Variação Percentual = (( Total de Vendas de Assinaturas do EA Play - Total de Vendas de Assinaturas do Minecraft Season Pass)/ Total de Vendas de Assinaturas do Minecraft Season Pass)*100

DASHBOARD
1 - Segmentação de dados (Slicer) Subscription Type
2 - Catões com Big Nunbers (Total de Vendas de Assinaturas do EA Play, Total de Vendas de Assinaturas do Minecraft, Dieferença EA e Minecraft, Percentual EA e
Minecraft)
3 - Grafico de Barras total sbscriptions xbox game pass
4 - na aba Dshabordr - Ocultar as planilhas (abas) Assets, Bases,  Cálculos, barra de formulas, letras das colunas e numeros das linhas; 
