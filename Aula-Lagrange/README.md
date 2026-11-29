 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1E1B4B,30:4C1D95,65:7C3AED,100:C4B5FD&height=210&section=header&text=INTERPOLA%C3%87%C3%83O%20DE%20LAGRANGE&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=36&desc=INTERPOLA%C3%87%C3%83O%20POLINOMIAL&descSize=18&descAlignY=60" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=3000&pause=1000&color=C4B5FD&center=true&vCenter=true&width=650&lines=C%C3%81LCULO+NUM%C3%89RICO;INTERPOLA%C3%87%C3%83O+POLINOMIAL;POLIN%C3%94MIOS+FUNDAMENTAIS;PYTHON+%7C+GOOGLE+COLAB" />

<br>

<img src="https://img.shields.io/badge/DISCIPLINA-C%C3%81LCULO%20NUM%C3%89RICO-4C1D95?style=for-the-badge"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-6D28D9?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TURMA-NB-8B5CF6?style=for-the-badge"/>

<br><br>

# VICTORIA BARBOSA

**Bacharelado em Ciência e Tecnologia — UNIFESP**

</div>

---

<div align="center">

<kbd> CADERNO DIGITAL </kbd>
<kbd> INTERPOLAÇÃO POLINOMIAL </kbd>
<kbd> MÉTODO DE LAGRANGE </kbd>

</div>

# Interpolação Polinomial de Lagrange

*Estudo da construção de polinômios interpoladores, dos polinômios fundamentais de Lagrange e de sua representação computacional.*

## 01. 📖 Visão geral

Nesta aula, foi estudada a **interpolação polinomial de Lagrange**, um método numérico utilizado para construir um polinômio que passa exatamente por um conjunto de pontos conhecidos.

O conteúdo abordou a diferença entre interpolação e ajuste de curvas, a formulação matemática do problema e a construção dos polinômios fundamentais de Lagrange.

Na parte computacional, foi utilizada a linguagem **Python**, com bibliotecas como NumPy e Matplotlib, para implementar o método e visualizar por meio de uma animação como o polinômio interpolador é construído a partir dos pontos fornecidos.

## 02. 🎯 Objetivos de aprendizagem

- 📌 Diferenciar interpolação polinomial e ajuste de curvas;
- 🧮 Compreender a formulação matemática do problema de interpolação;
- 📐 Identificar a função da matriz de Vandermonde;
- 🔍 Compreender a importância de utilizar nós distintos;
- 🧩 Conhecer os polinômios fundamentais de Lagrange;
- 📊 Interpretar a propriedade fundamental dos polinômios interpoladores;
- 💻 Implementar o método utilizando Python;
- 🎞️ Visualizar a construção do polinômio interpolador por meio de uma animação.

## 03. 🧩 Mapa de conteúdos

<details>
<summary><strong>📌 Motivação: interpolação e ajuste de curvas</strong></summary>

- Conceito de interpolação;
- Construção de uma curva que passa pelos pontos conhecidos;
- Diferença entre interpolação e regressão;
- Utilização dos dados como condições para determinar o polinômio.

</details>

<details>
<summary><strong>🧮 O problema matemático da interpolação</strong></summary>

- Definição dos pontos de interpolação;
- Construção de um polinômio de grau menor ou igual a n;
- Determinação dos coeficientes;
- Sistema linear de Vandermonde;
- Condição de existência e unicidade;
- Necessidade de utilizar valores distintos para os nós.

</details>

<details>
<summary><strong>🧩 Polinômios fundamentais de Lagrange</strong></summary>

- Definição dos polinômios fundamentais;
- Construção das funções Lᵢ(x);
- Propriedade seletora dos polinômios;
- Combinação das funções fundamentais;
- Fórmula do polinômio interpolador de Lagrange.

</details>

## 04. 💻 Laboratório prático

A parte prática envolveu a implementação computacional do método de Lagrange utilizando Python.

Foram utilizadas as bibliotecas **NumPy** e **Matplotlib**, juntamente com recursos de animação e exibição do Google Colab.

O exemplo utilizou os pontos correspondentes à função seno:

- x = [-2, -1, 0, 1, 2];
- y = sen(x).

A implementação calcula os polinômios fundamentais e combina seus valores para construir o polinômio interpolador.

Também foi desenvolvida uma animação que acrescenta gradualmente os pontos utilizados, permitindo observar como a curva interpoladora se modifica durante a construção.

O resultado é salvo no arquivo `interpolacao_lagrange.gif`.

## 05. 🚀 Notebook da aula

O desenvolvimento foi realizado no **Google Colab**, reunindo as explicações teóricas, as expressões matemáticas e a implementação computacional do método de Lagrange.

<div align="center">

<a href="https://colab.research.google.com/drive/1ddtx1fq4G5Wl4U33zG11bHVMnMVdcaJE?usp=sharing">
<img src="https://img.shields.io/badge/GOOGLE%20COLAB-ABRIR%20NOTEBOOK-6D28D9?style=for-the-badge&logo=googlecolab&logoColor=white"/>
</a>

<br><br>

<a href="https://colab.research.google.com/drive/1ddtx1fq4G5Wl4U33zG11bHVMnMVdcaJE?usp=sharing">
<img src="https://img.shields.io/badge/▶%20EXECUTAR-INTERATIVO-8B5CF6?style=for-the-badge"/>
</a>

</div>

## 06. 📄 Relatório

O relatório reúne os três tópicos teóricos estudados, as explicações sobre o método de Lagrange, as anotações pessoais e a descrição da implementação computacional desenvolvida durante a aula.

<div align="center">

<a href="./Relatorio_Lagrange.pdf">
<img src="https://img.shields.io/badge/📄%20ABRIR-RELAT%C3%93RIO%20DA%20AULA-6D28D9?style=for-the-badge"/>
</a>

</div>

## 07. 🧭 Percurso da aula

O conteúdo foi desenvolvido em uma sequência que parte da motivação matemática e chega à aplicação computacional do método.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | Interpolação e ajuste de curvas |
| 02 | Formulação matemática do problema |
| 03 | Sistema de Vandermonde e unicidade |
| 04 | Polinômios fundamentais de Lagrange |
| 05 | Construção do polinômio interpolador |
| 06 | Implementação e visualização em Python |

Ao final, foi possível relacionar a construção matemática do polinômio com sua representação computacional, observando como os pontos conhecidos determinam a curva interpoladora.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Apresentação e organização da aula |
| `Relatorio_Lagrange.pdf` | Relatório com os conceitos estudados e as anotações pessoais |
| Google Colab | Notebook com explicações, implementação e visualização do método |
| `interpolacao_lagrange.gif` | Animação gerada pela implementação em Python |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1E1B4B,50:4C1D95,100:C4B5FD&height=3&section=footer&width=100%"/>

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=3000&pause=1200&color=C4B5FD&center=true&vCenter=true&width=550&lines=C%C3%81LCULO+NUM%C3%89RICO;INTERPOLA%C3%87%C3%83O+DE+LAGRANGE;APRENDIZADO+CONT%C3%8DNUO+%7C+UNIFESP"/>

**Interpolação Polinomial de Lagrange**

*Victoria Barbosa · Turma NB*

<br>

<a href="https://github.com/VictoriaBarbosa26/calculo-numerico">
<img src="https://img.shields.io/badge/GITHUB-REPOSIT%C3%93RIO-6D28D9?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E1B4B,50:4C1D95,100:C4B5FD&height=100&section=footer&reversal=false"/>

</div>
