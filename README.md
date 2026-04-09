# NumPy: Análise Numérica Eficiente com Python 📊

![NumPy](https://img.shields.io/badge/NumPy-1.24+-blue.svg)
![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Status](https://img.shields.io/badge/Status-Concluído-green.svg)
![Curso](https://img.shields.io/badge/Curso-NumPy%20Análise%20Numérica-orange)

## 📋 Sobre o Projeto

**NumPy: análise numérica eficiente com Python** é o quinto passo na minha jornada para Engenharia de Inteligência Artificial. Este repositório documenta minha evolução no curso onde aprendo a utilizar a biblioteca **NumPy** para computação numérica eficiente, manipulação de arrays multidimensionais, operações matemáticas vetorizadas e análise de dados em larga escala.

Agora que já dominei os fundamentos do Python, Orientação a Objetos, estruturas de dados e análise básica, é hora de mergulhar na principal biblioteca científica do ecossistema Python, que serve como base para bibliotecas como Pandas, Matplotlib, Scikit-learn, TensorFlow e PyTorch.

## 🎯 Minha Trilha para Engenharia de IA

```
🚀 Python Básico (Sabor Express - Estrutural) ✅ Concluído
   ↓
🧠 Python: Orientação a Objetos (Sabor Express - POO) ✅ Concluído
   ↓
📊 Python: Trabalhando com Dados ✅ Concluído
   ↓
📚 Praticando Python: Estruturas de Dados ✅ Concluído
   ↓
🔢 NumPy: Análise Numérica Eficiente ⬅️ Você está aqui
   ↓
📈 Pandas & Matplotlib (Análise e Visualização)
   ↓
🤖 Fundamentos de Machine Learning
   ↓
🧬 Deep Learning & Redes Neurais
   ↓
⚡ Engenharia de IA (Objetivo Final)
```

## 📁 Estrutura do Projeto

```
numpy-analise-numerica/
│
├── aula01.ipynb          # 🎯 Primeiros passos com NumPy
├── aula02.ipynb          # 🎯 Arrays e operações básicas
├── aula03.ipynb          # 🎯 Indexação e fatiamento
├── aula04.ipynb          # 🎯 Análise de dados reais e Regressão linear e simulações
│
└── README.md             # Documentação do projeto
```

## 📚 O que Aprendi em Cada Aula

### **aula01.ipynb** - Primeiros Passos com NumPy
- **Conceitos:** Importação do NumPy, criação de arrays, diferença entre listas e arrays
- **Operações:** Operações vetorizadas (muito mais rápidas que loops)
- **Habilidade:** Criar e manipular arrays NumPy básicos

### **aula02.ipynb** - Arrays e Operações Básicas
- **Conceitos:** Arrays 1D e 2D, atributos (shape, ndim, size), dtype
- **Operações:** Slicing, indexing, operações matemáticas universais (ufuncs)
- **Habilidade:** Manipular arrays multidimensionais

### **aula03.ipynb** - Indexação e Fatiamento Avançado
- **Conceitos:** Indexação booleana, fancy indexing, broadcasting
- **Operações:** Filtros condicionais, seleção de elementos
- **Habilidade:** Extrair e modificar dados complexos em arrays

### **aula04.ipynb** - Análise de Dados Reais
- **Conceitos:** Carregamento de dados (np.loadtxt), tratamento de valores ausentes (NaN) e Regressão linear (cálculo de coeficientes a e b), erro quadrático médio, norma
- **Análises:** Série temporal de preços de frutas (maçã, toranja, etc.)
- **Visualização:** Plotagem de dados com Matplotlib
- **Habilidade:** Analisar datasets reais com NumPy

### **aula05.ipynb** - Regressão Linear e Simulações
- **Conceitos:** 
- **Simulações:** Geração de coeficientes aleatórios, busca do melhor ajuste
- **Aplicações:** Previsão de preços, análise de correlação
- **Habilidade:** Implementar regressão linear do zero e avaliar modelos

## 📊 Projetos e Análises Realizadas

### 1. Análise de Preços de Frutas (aula04)
- **Dataset:** Preços mensais de frutas em diferentes cidades russas (2013-2020)
- **Cidades:** Moscow, Kaliningrad, Petersburg, Krasnodar, Ekaterinburg
- **Análises:**
  - Evolução temporal dos preços
  - Comparação entre cidades
  - Identificação de tendências
  - Tratamento de dados ausentes (NaN)

### 2. Regressão Linear (aula05)
- **Objetivo:** Encontrar a reta que melhor se ajusta aos dados de preços
- **Método:** Mínimos quadrados (cálculo manual de a e b)
- **Métrica:** Norma euclidiana do erro
- **Otimização:** Busca do melhor coeficiente angular via simulação

### 3. Simulação de Coeficientes (aula05)
- **Técnica:** Geração de 100 coeficientes aleatórios
- **Avaliação:** Cálculo da norma para cada coeficiente
- **Resultado:** Identificação do coeficiente que minimiza o erro

### 4. Dataset de Frutas Cítricas (exercício)
- **Dados:** Diâmetro vs peso de laranjas e toranjas
- **Análise:** Relação entre diâmetro e peso
- **Visualização:** Comparação entre as duas espécies

## 🧠 Conceitos Fundamentais do NumPy

| Conceito | Descrição | Exemplo no Projeto |
|----------|-----------|---------------------|
| **Array** | Estrutura multidimensional homogênea | `dado = np.loadtxt(url, delimiter=',')` |
| **Shape** | Dimensões do array | `dado.shape` → (6, 87) |
| **ndim** | Número de dimensões | `dado.ndim` → 2 |
| **size** | Número total de elementos | `dado.size` → 522 |
| **Transposição** | Trocar linhas por colunas | `dado.T` |
| **Slicing** | Extrair subconjuntos | `dados_transposto[:,0]` |
| **Indexação booleana** | Filtrar com condições | `np.isnan(Kaliningrad)` |
| **Operações ufunc** | Operações vetorizadas | `np.mean()`, `np.sum()`, `np.power()` |
| **Broadcasting** | Operações entre arrays de diferentes shapes | `y = a*X + b` |
| **Norma** | Distância euclidiana | `np.linalg.norm(Moscow-y)` |

## 📈 Visualizações Criadas

1. **Série temporal de preços** (Moscow, Kaliningrad)
2. **Comparação entre anos** (Moscow_ano1, ano2, ano3, ano4)
3. **Regressão linear** (sobreposição da reta de melhor ajuste)
4. **Previsão de valores** (extrapolação para x=41.5 e x=100)
5. **Relação diâmetro-peso** (laranjas vs toranjas)

## 🔗 Conexão com Ciência de Dados e IA

| Conceito NumPy | Aplicação em IA/ML |
|----------------|---------------------|
| **Arrays multidimensionais** | Dados de treino (features, labels) |
| **Operações vetorizadas** | Cálculos eficientes em batches |
| **Indexação booleana** | Filtragem de dados (outliers, condições) |
| **Broadcasting** | Operações com bias em redes neurais |
| **Regressão linear** | Base para modelos de ML supervisionado |
| **Norma/Erro** | Funções de custo (MSE, MAE) |
| **Simulações** | Busca de hiperparâmetros, otimização |

## 🚀 Como Executar

1. **Pré-requisitos:**
   ```bash
   pip install numpy matplotlib
   ```

2. **Abra os notebooks:**
   ```bash
   # No Google Colab
   # Faça upload dos arquivos .ipynb
   
   # Ou localmente
   jupyter notebook aula01.ipynb
   ```

## 📊 Exemplos de Código

### Carregando dados reais
```python
import numpy as np
import matplotlib.pyplot as plt

url = 'https://raw.githubusercontent.com/alura-cursos/numpy/dados/apples_ts.csv'
dado = np.loadtxt(url, delimiter=',', usecols=np.arange(1, 88, 1))
```

### Regressão linear manual
```python
# Cálculo dos coeficientes a e b
a = (n*np.sum(X*Y) - np.sum(X)*np.sum(Y)) / (n*np.sum(X**2) - np.sum(X)**2)
b = np.mean(Y) - a*np.mean(X)

# Reta de regressão
y = a*X + b
```

### Tratamento de dados ausentes
```python
# Identificando NaN
np.isnan(Kaliningrad)

# Substituindo pela média dos vizinhos
Kaliningrad[4] = np.mean([Kaliningrad[3], Kaliningrad[5]])
```

### Simulação de coeficientes
```python
coef_angulares = np.random.uniform(low=0.10, high=0.90, size=100)
norma2 = np.array([])

for i in range(100):
    norma2 = np.append(norma2, np.linalg.norm(Moscow - (coef_angulares[i]*x + b)))
```

## 📈 Estatísticas do Projeto

- **Total de aulas:** 5
- **Datasets analisados:** 2 (frutas russas, frutas cítricas)
- **Arrays criados:** 20+
- **Visualizações:** 10+
- **Conceitos NumPy aplicados:** 15+

## 🔮 Próximos Passos

Com o NumPy dominado, estou pronto para:

1. **Pandas** - Estruturas de dados de alto nível (DataFrames, Series)
2. **Matplotlib/Seaborn** - Visualização de dados avançada
3. **Análise Exploratória de Dados (EDA)** - Limpeza, transformação e análise
4. **Machine Learning** - Scikit-learn, modelos supervisionados e não supervisionados

## 💭 Reflexão

> "Se o Python básico me ensinou a programar e as estruturas de dados me ensinaram a organizar informações, o NumPy me ensinou a **pensar em arrays** e a **operar em vetores** - a essência da computação científica. Cada operação vetorizada que substituiu um loop, cada array multidimensional que simplificou uma análise complexa, foi um passo mais perto de entender como bibliotecas de IA realmente funcionam por baixo dos panos."

---

**Desenvolvido com dedicação durante o curso "NumPy: análise numérica eficiente com Python" da Alura** 🐍

*"Arrays são a linguagem dos dados, e o NumPy é o tradutor."*