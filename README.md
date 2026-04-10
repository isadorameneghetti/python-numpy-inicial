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
├── aula01.ipynb          # 🎯 Fundamentos do NumPy (arrays, atributos, transposição)
├── aula02.ipynb          # 🎯 Operações básicas, slicing e visualização
├── aula03.ipynb          # 🎯 Indexação e fatiamento avançado
├── aula04.ipynb          # 🎯 Análise de dados reais, regressão e simulações
│
└── README.md             # Documentação do projeto
```

## 📚 O que Aprendi em Cada Aula

### **aula01.ipynb** - Primeiros Passos com NumPy
- **Conceitos:** Importação do NumPy, criação de arrays, carregamento de dados com `np.loadtxt()`
- **Atributos:** `ndim` (dimensões), `size` (total de elementos), `shape` (formato do array)
- **Operações:** Transposição de arrays (`.T`)
- **Exercício:** Carregamento e exploração do dataset de frutas cítricas
- **Habilidade:** Carregar e explorar datasets estruturados

### **aula02.ipynb** - Visualização e Manipulação de Dados
- **Conceitos:** Arrays 1D e 2D, slicing, indexação
- **Visualização:** Plotagem de séries temporais com Matplotlib
- **Análise:** Comparação de preços entre diferentes cidades
- **Operações:** Extração de subsets (anos 1, 2, 3, 4)
- **Habilidade:** Extrair subsets de dados e visualizar tendências

### **aula03.ipynb** - Indexação e Fatiamento Avançado
- **Conceitos:** Indexação booleana, `np.isnan()`, `np.mean()`
- **Operações:** Tratamento de valores ausentes (NaN)
- **Funções:** `np.array_equal()`, `np.allclose()` para comparação de arrays
- **Habilidade:** Identificar e tratar dados missing, comparar arrays com tolerância

### **aula04.ipynb** - Análise Avançada e Otimização
- **Conceitos:** Regressão linear manual, norma euclidiana (`np.linalg.norm`)
- **Simulações:** Geração de coeficientes aleatórios com `np.random.uniform()`
- **Otimização:** Busca do melhor coeficiente angular via simulação
- **Operações:** `np.column_stack()`, `np.savetxt()` para salvar dados
- **Habilidade:** Implementar regressão linear do zero, otimizar parâmetros

## 📊 Projetos e Análises Realizadas

### 1. Análise de Preços de Frutas (Dataset principal)
- **Dataset:** Preços mensais de frutas em diferentes cidades russas (2013-2020)
- **Cidades:** Moscow, Kaliningrad, Petersburg, Krasnodar, Ekaterinburg
- **Análises:**
  - Evolução temporal dos preços
  - Comparação entre cidades
  - Identificação de tendências sazonais
  - Comparação entre diferentes anos

### 2. Tratamento de Dados Ausentes
- **Problema:** Valor NaN identificado em Kaliningrad (posição 4)
- **Solução:** Substituição pela média dos vizinhos (posições 3 e 5)
- **Verificação:** Uso de `np.isnan()` para identificação

### 3. Regressão Linear Manual
- **Objetivo:** Encontrar a reta que melhor se ajusta aos dados de preços de Moscow
- **Método:** Mínimos quadrados (cálculo manual de coeficientes a e b)
- **Fórmulas:**
  ```
  a = (n*Σxy - Σx*Σy) / (n*Σx² - (Σx)²)
  b = ȳ - a*x̄
  ```
- **Métrica:** Norma euclidiana do erro (`np.linalg.norm`)

### 4. Simulação de Coeficientes (Monte Carlo)
- **Técnica:** Geração de 100 coeficientes aleatórios com `np.random.uniform()`
- **Range:** 0.10 a 0.90 (simulando diferentes inclinações)
- **Avaliação:** Cálculo da norma para cada coeficiente
- **Resultado:** Identificação do coeficiente que minimiza o erro

### 5. Dataset de Frutas Cítricas
- **Dados:** Diâmetro vs peso de laranjas e toranjas
- **Análise:** Relação entre diâmetro e peso para duas espécies
- **Visualização:** Comparação da correlação entre as espécies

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
| **Random** | Geração de números aleatórios | `np.random.uniform(low, high, size)` |
| **Column stack** | Empilhar arrays como colunas | `np.column_stack([norma2, coef_angulares])` |

## 📈 Visualizações Criadas

1. **Série temporal de preços** (Moscow, Kaliningrad)
2. **Comparação entre anos** (Moscow_ano1, ano2, ano3, ano4)
3. **Regressão linear** (sobreposição da reta de melhor ajuste)
4. **Previsão de valores** (extrapolação para x=41.5 e x=100)
5. **Comparação de modelos** (diferentes coeficientes angulares)
6. **Relação diâmetro-peso** (laranjas vs toranjas)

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
| **Álgebra linear** | Operações com matrizes em redes neurais |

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

### Explorando atributos do array
```python
print(f"Dimensões: {dado.ndim}")
print(f"Total de elementos: {dado.size}")
print(f"Formato: {dado.shape}")
# Saída: Dimensões: 2, Total de elementos: 522, Formato: (6, 87)
```

### Transpondo e fatiando dados
```python
dados_transposto = dado.T  # Troca linhas por colunas
datas = dados_transposto[:, 0]  # Primeira coluna (datas)
precos = dados_transposto[:, 1:6]  # Colunas 1 a 5 (preços)
```

### Tratamento de dados ausentes
```python
# Identificando NaN
print(np.isnan(Kaliningrad))
print(f"Total de NaN: {sum(np.isnan(Kaliningrad))}")

# Substituindo pela média dos vizinhos
Kaliningrad[4] = np.mean([Kaliningrad[3], Kaliningrad[5]])
```

### Comparando arrays
```python
# Verificando se são idênticos
np.array_equal(Moscow_ano3, Moscow_ano4)  # False

# Verificando com tolerância
np.allclose(Moscow_ano3, Moscow_ano4, 0.01)  # False
np.allclose(Moscow_ano3, Moscow_ano4, 10)    # True
```

### Regressão linear manual
```python
# Cálculo dos coeficientes a e b
n = np.size(X)
a = (n*np.sum(X*Y) - np.sum(X)*np.sum(Y)) / (n*np.sum(X**2) - np.sum(X)**2)
b = np.mean(Y) - a*np.mean(X)

# Reta de regressão
y = a*X + b
```

### Simulação de coeficientes
```python
np.random.seed(84)
coef_angulares = np.random.uniform(low=0.10, high=0.90, size=100)
norma2 = np.array([])

for i in range(100):
    norma2 = np.append(norma2, np.linalg.norm(Moscow - (coef_angulares[i]*x + b)))
```

### Salvando dados
```python
dados = np.column_stack([norma2, coef_angulares])
np.savetxt('dados.csv', dados, delimiter=',')
```

## 📈 Estatísticas do Projeto

- **Total de aulas:** 4
- **Datasets analisados:** 2 (frutas russas, frutas cítricas)
- **Arrays criados:** 20+
- **Visualizações:** 10+
- **Conceitos NumPy aplicados:** 15+
- **Simulações realizadas:** 100 coeficientes testados

## 🔮 Próximos Passos

Com o NumPy dominado, estou pronto para:

1. **Pandas** - Estruturas de dados de alto nível (DataFrames, Series)
2. **Matplotlib/Seaborn** - Visualização de dados avançada
3. **Análise Exploratória de Dados (EDA)** - Limpeza, transformação e análise
4. **Machine Learning** - Scikit-learn, modelos supervisionados e não supervisionados

## 💭 Reflexão

> "Se o Python básico me ensinou a programar e as estruturas de dados me ensinaram a organizar informações, o NumPy me ensinou a **pensar em arrays** e a **operar em vetores** - a essência da computação científica. Cada operação vetorizada que substituiu um loop, cada array multidimensional que simplificou uma análise complexa, foi um passo mais perto de entender como bibliotecas de IA realmente funcionam por baixo dos panos. A regressão linear implementada do zero foi particularmente reveladora - é a mesma matemática que está por trás dos modelos mais simples de Machine Learning."

---

**Desenvolvido com dedicação durante o curso "NumPy: análise numérica eficiente com Python" da Alura** 🐍

*"Arrays são a linguagem dos dados, e o NumPy é o tradutor."*