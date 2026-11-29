# 🌡️ Tarefa Investigativa — Erros em Métodos de Interpolação

![Cálculo Numérico](https://img.shields.io/badge/UNIFESP-C%C3%A1lculo%20Num%C3%A9rico-6C63FF?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Turma](https://img.shields.io/badge/Turma-NB-00A6A6?style=for-the-badge)

---

## 👩‍🎓 Identificação

| Informação | Dados |
|:---|:---|
| **Aluna** | Victoria Antônia Brito Barbosa |
| **Turma** | NB |
| **Curso** | Bacharelado em Ciência e Tecnologia |
| **Instituição** | Universidade Federal de São Paulo (UNIFESP) |
| **Disciplina** | Cálculo Numérico |
| **Data** | 18/11/2026 |
| **Ambiente** | Python / Google Colab |

---

## 📑 Sumário

1. [📖 Sobre a atividade](#-sobre-a-atividade)
2. [🎯 Objetivos](#-objetivos-da-atividade)
3. [📚 Métodos de interpolação](#-métodos-de-interpolação)
4. [📐 Modelo físico e matemático](#-modelo-físico-e-matemático)
5. [📊 Métricas de erro](#-métricas-de-erro)
6. [🔬 Etapas da investigação](#-etapas-da-investigação)
7. [📝 Análises e conclusões](#-análises-e-conclusões)
8. [🛠️ Ferramentas utilizadas](#️-ferramentas-utilizadas)
9. [📂 Arquivos da atividade](#-arquivos-da-atividade)

---

## 📖 Sobre a atividade

A **Tarefa Investigativa: Erros em Métodos de Interpolação** foi desenvolvida na disciplina de **Cálculo Numérico**, com foco no estudo e na comparação de diferentes métodos de interpolação numérica aplicados à reconstrução da temperatura em uma barra aquecida.

A atividade utiliza um modelo simplificado de transferência de calor em uma barra homogênea de 6 metros, com temperaturas conhecidas nas extremidades e geração interna de calor.

Por meio de implementações em Python, foram analisados os métodos de **Lagrange, spline linear, spline quadrática e spline cúbica natural**, considerando a influência da quantidade e da posição dos sensores na precisão dos resultados.

Também foram investigados os erros de interpolação, a estabilidade numérica, o custo computacional e os efeitos de possíveis ruídos nas medições.

> 💡 **Problema investigativo:** como a quantidade e a posição dos sensores, além do ruído de medição, influenciam a precisão dos métodos de interpolação?

---

## 🎯 Objetivos da atividade

- 🌡️ Compreender a aplicação da interpolação numérica em um problema de transferência de calor;
- 🧮 Implementar diferentes métodos de interpolação utilizando Python;
- 📐 Comparar o polinômio global de Lagrange e os diferentes tipos de splines;
- 🔎 Analisar a influência da quantidade e da posição dos sensores;
- 📊 Calcular e comparar métricas de erro, como erro máximo, MAE e RMSE;
- 📈 Investigar a distribuição de sensores equiespaçados e de Chebyshev;
- ⚙️ Avaliar a estabilidade numérica e o custo computacional dos métodos;
- ⚠️ Compreender os efeitos do ruído nas medições;
- 🎯 Elaborar uma recomendação técnica considerando as características de cada método.

---

## 📚 Métodos de interpolação

A atividade abordou quatro métodos:

| Método | Característica |
|:---|:---|
| **Lagrange global** | Utiliza um único polinômio que passa por todos os pontos conhecidos. |
| **Spline linear** | Conecta os pontos conhecidos por segmentos de reta. |
| **Spline quadrática** | Utiliza polinômios de segundo grau, garantindo continuidade da função e da primeira derivada. |
| **Spline cúbica natural** | Utiliza polinômios de terceiro grau, garantindo continuidade até a segunda derivada e segunda derivada nula nas extremidades. |

---

## 📐 Modelo físico e matemático

O problema considera uma barra sólida homogênea com comprimento de:

**L = 6 metros**

As temperaturas prescritas nas extremidades são:

- Extremidade inicial: **T(0) = 18 °C**
- Extremidade final: **T(L) = 20,4 °C**

Para representar a distribuição de temperatura, foi utilizada a função analítica de referência:

$$
T(x)=18+2,4\\xi+2,5\\sin(\\pi\\xi)
$$

Em que:

$$
\\xi=\\frac{x}{L}
$$

A função representa o perfil de temperatura utilizado como referência para avaliar a precisão dos métodos de interpolação.

---

## 📊 Métricas de erro

Para comparar os resultados dos métodos, foram utilizadas três métricas:

| Métrica | Significado |
|:---|:---|
| **Erro máximo (Emax)** | Identifica o maior erro absoluto encontrado. |
| **MAE** | Calcula a média dos erros absolutos. |
| **RMSE** | Calcula a raiz do erro quadrático médio, atribuindo maior peso aos erros elevados. |

Essas métricas permitem avaliar a precisão das estimativas e comparar o desempenho dos métodos utilizados.

> 📌 Todos os erros de temperatura são expressos em graus Celsius (°C).

---

## 🔬 Etapas da investigação

A atividade foi dividida em quatro etapas principais:

### ① Interpolação com dados exatos

Foram utilizados sete sensores igualmente espaçados, com valores exatos de temperatura.

Os quatro métodos foram aplicados e comparados por meio de gráficos e métricas de erro.

### ② Número e posição dos sensores

Foi investigada a influência da quantidade e da distribuição dos sensores na interpolação global de Lagrange.

Foram comparados:

- Nós equiespaçados;
- Nós de Chebyshev-Lobatto;
- Quantidades de 5, 9, 13 e 17 sensores.

### ③ Comparação de precisão e custo computacional

Foram comparados três métodos:

- Lagrange com nós equiespaçados;
- Lagrange com nós de Chebyshev;
- Spline cúbica natural.

A quantidade de sensores variou de 4 a 40, considerando:

- Erro máximo;
- RMSE;
- Tempo de construção;
- Tempo de avaliação.

### ④ Estudo de caso e decisão técnica

Foi elaborada uma recomendação técnica para estimar temperaturas em uma situação experimental com sensores ruidosos.

Foram considerados aspectos como precisão, estabilidade numérica, distribuição dos sensores, ruído nas medições e limitações das estimativas.

---

## 📝 Análises e conclusões

Durante a atividade, foi possível observar que a quantidade e a posição dos sensores influenciam diretamente a precisão dos métodos de interpolação.

Na comparação entre nós equiespaçados e de Chebyshev, os nós de Chebyshev apresentaram erros menores nos casos analisados.

Também foi observado que a spline cúbica natural apresenta boa estabilidade numérica, enquanto o polinômio global de Lagrange com nós equiespaçados pode apresentar oscilações para quantidades maiores de sensores.

A atividade mostrou que não existe necessariamente um único método superior para todas as situações. A escolha depende da precisão desejada, da distribuição dos sensores, da estabilidade numérica e do custo computacional.

Por fim, foi analisada a diferença entre:

- **Interpolação:** estimativa de valores dentro do intervalo dos pontos conhecidos.
- **Extrapolação:** estimativa de valores fora do intervalo dos pontos conhecidos, apresentando maior incerteza.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta | Aplicação |
|:---|:---|
| 🐍 **Python** | Implementação dos métodos e realização dos cálculos numéricos. |
| 📓 **Google Colab** | Desenvolvimento e execução do notebook. |
| 🔢 **NumPy** | Operações matemáticas e manipulação de vetores. |
| 📊 **Pandas** | Organização e apresentação dos resultados em tabelas. |
| 📈 **Matplotlib** | Construção dos gráficos. |
| 🧮 **SciPy** | Implementação dos métodos de interpolação. |

---

## 📂 Arquivos da atividade

| Arquivo | Descrição |
|:---|:---|
| `README.md` | Documento com informações e organização da atividade. |
| `Tarefa_Interpolacao_Erros - Victoria.ipynb` | Notebook com o modelo físico, implementações, cálculos, tabelas, gráficos e análises. |

---

<div align="center">

![UNIFESP](https://img.shields.io/badge/UNIFESP-S%C3%A3o%20Jos%C3%A9%20dos%20Campos-6C63FF?style=flat-square)

**📐 Cálculo Numérico**

*Tarefa Investigativa — Erros em Métodos de Interpolação*

<br>

[⬅️ Voltar à seção de atividades](../README.md)

</div>

<sub>Desenvolvido por Victoria Antônia Brito Barbosa • Turma NB • 2026</sub>
