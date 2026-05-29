# 🚀 Roteiro de Aula Prática: Construindo uma Pipeline ETL com Python e Pandas

## 🎯 Objetivo da Aula
Compreender o conceito de uma pipeline **ETL** (Extração, Transformação e Carga) na prática, utilizando Python e a biblioteca Pandas, através do desenvolvimento de código ao vivo.

---

## 🛠️ O Conceito: E ─── T ─── L

### 📥 Passo 01: Extração (E)
O professor cria um arquivo CSV simples chamado `dados_originais.csv`.

**Conteúdo do arquivo:**
```csv
id,nome,idade,sexo
1,julio,46,M
2,Mauricio,28,m
3,FELIPE,25,M
4,CriS,39,f
5,samira,37,F
6,maria,,F
7,josé,0,M
```

> **💡 Explicação para a turma:** Este arquivo é o nosso **dataset original**. Ele representa os dados brutos e imutáveis. Nunca alteramos a fonte original diretamente durante o processo de leitura.

---

### ⚙️ Passo 02: Transformação (T)
Carregamento dos dados no Python para iniciar a operação, transformação e sanitização.

#### 1. Leitura Inicial e Check dos Dados
* Ler o arquivo usando `pd.read_csv()`.
* Demonstrar o comando `.dtypes` para checar os tipos de dados.

#### 2. Sanitização de Strings (Textos)
Mostrar as técnicas para padronizar os textos do dataset:
* Remover acentos.
* Deixar tudo em maiúsculo (`.str.upper()`).
* Deixar tudo em minúsculo (`.str.lower()`).
* Primeira letra maiúscula (`.str.title()`).

🙋 **Pergunta para a turma:** *Olhando para o nosso CSV, quais colunas devem sofrer essas transformações de texto? Por quê?*

#### 3. Tratamento de Dados Nulos e Outliers
* **Dados Nulos:** Identificar onde faltam dados usando `.isna().sum()`. (Ex: Linha da Maria com idade vazia).
* **Outliers / Dados Inconsistentes:** Identificar idades irreais. (Ex: Linha do José com idade igual a zero).

🙋 **Desafio para a turma:** *O que faremos com a idade zero do José? Qual a melhor conduta analítica?*
* Opção A: Substituir pela média de idade dos homens.
* Opção B: Excluir a linha com idade igual a zero.
* Opção C: Substituir pela mediana.

---

### 📊 Passo 03: Análise e Carga (L)
Utilizar o Pandas para extrair inteligência do dataset modificado e carregar os dados prontos para a tomada de decisão.

#### 1. Estatísticas Básicas
* Gerar média de idade (`.mean()`).
* Contar linhas e colunas (`.shape`).
* Exibir resumo estatístico (`.describe()`).

#### 2. Discussão e Brainstorm com a Turma
Pedir para os alunos avaliarem o dataset limpo e responderem:
* Quais são as **features** (características) principais deste dataset?
* Quais **gráficos** poderiam ser gerados a partir daqui?
* Quais **fatiamentos** (filtros) de dados fazem sentido? (Ex: filtrar apenas mulheres, filtrar por faixa etária).
* Como poderia ser feita uma **classificação** e quais colunas usar?
* Qual o **principal objetivo** de negócio deste dataset?

---

## 👥 Atividade em Grupo (Mão na Massa)

Após a demonstração ao vivo, a turma será dividida em grupos. Cada grupo receberá um arquivo CSV diferente e desafiador para aplicar o processo completo de ETL sozinho:

1. **Extrair:** Ler o arquivo enviado.
2. **Transformar:** Tratar os textos, nulos e inconsistências discutidos.
3. **Analisar:** Apresentar 3 insights (descobertas) sobre os dados do seu grupo.
