# 📈 Previsão de Churn de Margem com Inteligência Artificial

Este projeto vai utilizar **Machine Learning (Aprendizado de Máquina)** e análise estatística para prever a **Erosão de Lucro** (Churn de Margem) em uma empresa, utilizando dados financeiros.

O objetivo principal é identificar o momento exato no futuro em que os custos operacionais vão superar o faturamento, permitindo que os gestores tomem decisões antes que o negócio entre no **VERMELHO**.

---

## 🧠 Conceitos Básicos Para Entendimento  do Projeto

Para entender este projeto, é importante conhecer:

### 1. O que é o DRE?
O **DRE (Demonstração do Resultado do Exercício)** é um relatório contábil mensal. Em vez de registrar apenas o dinheiro que entra e sai do banco, o DRE mostra se a operação da empresa está dando lucro ou prejuízo.
*Neste projeto, extraímos duas linhas vitais do DRE:*
*   **Receita Bruta:** Todo o dinheiro que entrou através das vendas. Será o resultado da soma de todas as operações de venda de produto ou serviço da empresa.  
*   **Custos Variáveis:** Os gastos que sobem ou descem junto com as vendas (como impostos, matéria-prima e comissões). Também deve ser um campo de somatória.

### 2. O que é o Churn de Margem (Erosão de Lucro)?
Na tecnologia, *Churn* significa cancelamento ou perda de um cliente. No contexto deste projeto, o **Churn de Margem** é o momento em que a empresa "perde" toda a sua margem de lucro. 
Isso acontece quando a linha de custos cresce mais rápido do que a linha de faturamento. O modelo de Inteligência Artificial calcula o cruzamento dessas duas linhas no futuro, apontando a data exata da zona de perigo.

---

## 📊 Como o Modelo Vai Funcionar

1. O script recebe os dados reais (ou simulados) de **n meses de DRE**.
2. O algoritmo de **Regressão Linear** analisa o comportamento e a velocidade de crescimento da Receita e dos Custos separadamente.
3. O modelo estende essas linhas para os meses futuros (projeção).
4. O código calcula matematicamente o ponto de intersecção das retas e plota um gráfico com um marcador **"X"** indicando o exato momento do Churn de Margem.

---

## 📉 Exemplo de Saída do Modelo

Ao rodar o script com os dados, o sistema emitirá o seguinte alerta no terminal:
> `🚨 ALERTA PREDITIVO: O Churn de Margem acontecerá exatamente no Mês 10.5!`

Este alerta poderá ser enviado por e-mail ou whastapp.
Além do alerta, uma janela será aberta exibindo o gráfico de linhas com a tendência visual e o ponto exato onde a gestão precisa intervir. Conforme modelo abaixo.

![Exmplo de Gráfico: Churn de Margem](Exemplo.png)
