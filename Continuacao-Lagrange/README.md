
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:1E1B4B,30:4C1D95,65:7C3AED,100:C4B5FD&height=210&section=header&text=INTERPOLA%C3%87%C3%83O%20NUM%C3%89RICA&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=36&desc=CONTINUIDADE%20%7C%20M%C3%89TODO%20DE%20NEWTON&descSize=18&descAlignY=60" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=3000&pause=1000&color=C4B5FD&center=true&vCenter=true&width=650&lines=C%C3%81LCULO+NUM%C3%89RICO;DIFEREN%C3%87AS+DIVIDIDAS;POLIN%C3%94MIO+DE+NEWTON;ERRO+DE+INTERPOLA%C3%87%C3%83O;PYTHON+%7C+GOOGLE+COLAB" />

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
<kbd> INTERPOLAÇÃO NUMÉRICA </kbd>
<kbd> MÉTODO DE NEWTON </kbd>

</div>

# Continuação: Interpolação Numérica

*Estudo das diferenças divididas, construção do polinômio de Newton, comparação entre métodos interpoladores e avaliação dos erros de aproximação.*

## 01. 📖 Visão geral

Nesta aula, foi dada continuidade ao estudo da **interpolação numérica**, aprofundando a construção de polinômios interpoladores por meio do método de Newton.

O conteúdo abordou as diferenças divididas, a organização de seus coeficientes em uma tabela e a avaliação do polinômio sem a necessidade de expandir toda a expressão. Também foi estudada a possibilidade de atualizar o interpolador com a inclusão de novos pontos.

Na sequência, foram comparadas a interpolação polinomial global e a spline cúbica, observando suas características e diferenças de comportamento entre os nós.

Na parte computacional, foi utilizada a linguagem **Python**, com bibliotecas como NumPy, Pandas, Matplotlib e SciPy, para calcular diferenças divididas, construir polinômios, visualizar curvas e analisar erros de interpolação.

## 02. 🎯 Objetivos de aprendizagem

- 📌 Compreender a construção do polinômio interpolador de Newton;
- 🧮 Calcular diferenças divididas de primeira e de ordens superiores;
- 📊 Organizar os coeficientes em uma tabela de diferenças divididas;
- 🔍 Identificar os coeficientes utilizados na construção do polinômio;
- ♻️ Compreender como atualizar o interpolador com a inclusão de novos dados;
- 📐 Comparar a interpolação global com a spline cúbica;
- 📉 Compreender e calcular o erro de interpolação;
- 💻 Implementar os métodos utilizando Python;
- 🧪 Comparar valores exatos e aproximados para avaliar a qualidade da interpolação.

## 03. 🧩 Mapa de conteúdos

<details>
<summary><strong>📌 Preparação dos dados e retomada da interpolação</strong></summary>

- Organização dos dados em vetores;
- Utilização de pontos conhecidos para interpolação;
- Preparação do ambiente computacional;
- Importação das bibliotecas NumPy, Pandas, Matplotlib e SciPy.

</details>

<details>
<summary><strong>🧮 Diferenças divididas e polinômio de Newton</strong></summary>

- Construção do polinômio de Newton;
- Definição de diferenças divididas de primeira ordem;
- Cálculo de diferenças divididas de ordens superiores;
- Organização da tabela triangular;
- Identificação dos coeficientes na primeira linha da tabela;
- Interpretação dos termos do polinômio;
- Avaliação eficiente por meio de uma forma aninhada.

</details>

<details>
<summary><strong>♻️ Atualização do polinômio interpolador</strong></summary>

- Inclusão de um novo ponto;
- Aproveitamento dos coeficientes anteriores;
- Comparação entre polinômios construídos com diferentes quantidades de nós;
- Visualização das alterações na curva interpoladora.

</details>

<details>
<summary><strong>📈 Interpolação global e spline cúbica</strong></summary>

- Construção de um único polinômio global;
- Características da interpolação polinomial;
- Oscilações e efeito de Runge;
- Divisão do domínio em intervalos;
- Construção de splines cúbicas;
- Continuidade da função e de suas derivadas;
- Comparação visual entre os métodos.

</details>

<details>
<summary><strong>📉 Erro de interpolação</strong></summary>

- Definição do erro entre a função real e o polinômio;
- Erro nos nós de interpolação;
- Diferença entre erro com sinal e erro absoluto;
- Avaliação da precisão em pontos intermediários;
- Importância da análise dos erros para validar aproximações.

</details>

<details>
<summary><strong>🧪 Atividade prática: interpolação da função exponencial</strong></summary>

- Utilização da função f(x) = eˣ;
- Escolha dos nós x = 0, 0.5 e 1;
- Cálculo das diferenças divididas;
- Construção do polinômio de Newton de segundo grau;
- Avaliação nos pontos x = 0.25 e x = 0.75;
- Comparação entre valores exatos e aproximados;
- Cálculo dos erros absolutos;
- Identificação do ponto com menor erro.

</details>

## 04. 💻 Laboratório prático

A parte prática envolveu a implementação computacional do método de Newton utilizando Python.

Foram utilizadas as bibliotecas **NumPy**, **Pandas**, **Matplotlib** e recursos do **SciPy** para realizar os cálculos, organizar os resultados em tabelas e visualizar as curvas interpoladoras.

Inicialmente, foram utilizados dados experimentais:

- x = [0, 1, 2, 3, 4];
- y = [1.0, 2.2, 1.8, 3.4, 3.0].

A partir desses valores, foi construída uma tabela de diferenças divididas, permitindo identificar os coeficientes necessários para formar o polinômio de Newton.

Também foi realizada uma comparação entre o interpolador construído com quatro nós e aquele atualizado com cinco nós, observando como a inclusão de um novo dado modifica a curva.

Na sequência, foram comparadas a interpolação polinomial global e a spline cúbica, utilizando representações gráficas para observar seus comportamentos.

Por fim, foi desenvolvido um exemplo com a função exponencial:

**f(x) = eˣ**

Utilizando os nós 0, 0.5 e 1, foi construído um polinômio de segundo grau e realizada a comparação com os valores exatos nos pontos intermediários 0.25 e 0.75.

Os resultados permitiram observar que a aproximação apresenta erros diferentes conforme o ponto avaliado, reforçando a importância de verificar a precisão do interpolador.

## 05. 🚀 Notebook da aula

O desenvolvimento foi realizado no **Google Colab**, reunindo as explicações teóricas, as expressões matemáticas, os exemplos numéricos e as implementações computacionais do método de Newton.

<div align="center">

<a href="https://colab.research.google.com/drive/1s5oATqm8U9NaT4xv3h5hGoTVyPGzMR0W?usp=sharing">
<img src="https://img.shields.io/badge/GOOGLE%20COLAB-ABRIR%20NOTEBOOK-6D28D9?style=for-the-badge&logo=googlecolab&logoColor=white"/>
</a>

</div>

## 06. 📄 Relatório

O relatório reúne os conteúdos teóricos estudados, as explicações sobre o método de Newton, a comparação entre interpolação global e spline cúbica, a análise dos erros e a resolução da atividade prática com a função exponencial.

<div align="center">

<a href="./Relatorio_Continuacao_Interpolacao_Numerica.pdf">
<img src="https://img.shields.io/badge/📄%20ABRIR-RELAT%C3%93RIO%20DA%20AULA-6D28D9?style=for-the-badge"/>
</a>

</div>

## 07. 🧭 Percurso da aula

O conteúdo foi desenvolvido em uma sequência que parte da retomada dos dados de interpolação e chega à avaliação da precisão dos resultados obtidos.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | Preparação e organização dos dados |
| 02 | Diferenças divididas |
| 03 | Construção do polinômio de Newton |
| 04 | Avaliação eficiente do interpolador |
| 05 | Atualização com novos pontos |
| 06 | Interpolação global e spline cúbica |
| 07 | Conceito e avaliação do erro |
| 08 | Atividade com a função exponencial |

Ao final, foi possível relacionar a construção matemática do polinômio com sua implementação computacional, compreendendo como os coeficientes são determinados e como os erros ajudam a avaliar a qualidade da aproximação.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Apresentação e organização da aula |
| `Relatorio_Continuacao_Interpolacao_Numerica.pdf` | Relatório com os conceitos estudados e as anotações pessoais |
| Google Colab | Notebook com explicações, cálculos e implementações dos métodos |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:1E1B4B,50:4C1D95,100:C4B5FD&height=3&section=footer&width=100%"/>

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=3000&pause=1200&color=C4B5FD&center=true&vCenter=true&width=550&lines=C%C3%81LCULO+NUM%C3%89RICO;CONTINUA%C3%87%C3%83O+DA+INTERPOLA%C3%87%C3%83O;APRENDIZADO+CONT%C3%8DNUO+%7C+UNIFESP"/>

**Continuação: Interpolação Numérica**

*Victoria Barbosa · Turma NB*

<br>

<a href="https://github.com/VictoriaBarbosa26/calculo-numerico">
<img src="https://img.shields.io/badge/GITHUB-REPOSIT%C3%93RIO-6D28D9?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E1B4B,50:4C1D95,100:C4B5FD&height=100&section=footer&reversal=false"/>

</div>

