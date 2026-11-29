
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:042F2E,30:0F766E,65:0D9488,100:5EEAD4&amp;height=210&amp;section=header&amp;text=M%C3%89TODO%20SOR&amp;fontSize=55&amp;fontColor=FFFFFF&amp;animation=twinkling&amp;fontAlignY=36&amp;desc=SOBRE-RELAXA%C3%87%C3%83O%20SUCESSIVA&amp;descSize=18&amp;descAlignY=58" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=17&amp;duration=3000&amp;pause=1000&amp;color=99F6E4&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=C%C3%81LCULO+NUM%C3%89RICO;M%C3%89TODOS+ITERATIVOS;RESOLU%C3%87%C3%83O+DE+SISTEMAS+LINEARES;PYTHON+%7C+GOOGLE+COLAB" />

<br>

<img src="https://img.shields.io/badge/DISCIPLINA-C%C3%81LCULO%20NUM%C3%89RICO-0F766E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-0D9488?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TURMA-NB-14B8A6?style=for-the-badge"/>

<br><br>

<img src="./calculo_numerico.gif" width="560px"/>

<br>

# VICTORIA BARBOSA

**Bacharelado em Ciência e Tecnologia — UNIFESP**

</div>

---

<div align="center">

<kbd> CADERNO DIGITAL </kbd>
<kbd> MÉTODOS ITERATIVOS </kbd>
<kbd> SISTEMAS LINEARES </kbd>

</div>

# Método SOR — Sobre-Relaxação Sucessiva

*Estudo do método SOR, do parâmetro de relaxação e da convergência na resolução numérica de sistemas lineares.*

## 01. 📖 Visão geral

Nesta aula, foi estudado o **método SOR (Sobre-Relaxação Sucessiva)**, uma extensão do método de Gauss-Seidel utilizada para resolver sistemas de equações lineares por meio de aproximações sucessivas.

Por meio de explicações teóricas, exemplos e atividades utilizando **Python e Google Colab**, foram explorados o funcionamento do método e a influência do parâmetro de relaxação na velocidade de convergência e na precisão das soluções obtidas.

Também foram analisadas as condições que favorecem a convergência, os critérios de parada e a influência de diferentes tolerâncias e características das matrizes no desempenho do algoritmo.

## 02. 🎯 Objetivos de aprendizagem

- 🔄 Compreender o funcionamento do método SOR;
- 🧮 Revisar o método de Gauss-Seidel e sua relação com o SOR;
- ⚙️ Compreender a função do parâmetro de relaxação \( \omega \);
- 📉 Diferenciar sub-relaxação, Gauss-Seidel e sobre-relaxação;
- 📐 Identificar condições que favorecem a convergência;
- 🔍 Analisar diagonal dominante e matriz simétrica definida positiva;
- 📏 Compreender os critérios de parada, erro e resíduo;
- 📊 Comparar a convergência utilizando diferentes valores de \( \omega \);
- 🎯 Avaliar a influência das tolerâncias numéricas;
- 💻 Implementar e aplicar o método utilizando Python.

## 03. 🧩 Mapa de conteúdos

<details>
<summary><strong>🔄 Método de Gauss-Seidel e método SOR</strong></summary>

- Revisão do método de Gauss-Seidel;
- Funcionamento do método SOR;
- Relação entre os dois métodos;
- Atualização sucessiva das aproximações;
- Fórmula do método SOR.

</details>

<details>
<summary><strong>⚙️ Parâmetro de relaxação</strong></summary>

- Definição do parâmetro \( \omega \);
- Sub-relaxação;
- Relaxação padrão;
- Sobre-relaxação;
- Influência do parâmetro na velocidade de convergência;
- Comparação entre diferentes valores de \( \omega \).

</details>

<details>
<summary><strong>📐 Condições de convergência</strong></summary>

- Matrizes diagonalmente dominantes;
- Matrizes simétricas definidas positivas;
- Critério de Sylvester;
- Características dos sistemas lineares;
- Condições que favorecem a convergência.

</details>

<details>
<summary><strong>📏 Erros, resíduos e critérios de parada</strong></summary>

- Tolerância numérica;
- Diferença entre aproximações consecutivas;
- Cálculo do resíduo;
- Critérios de parada;
- Precisão das soluções aproximadas;
- Influência das tolerâncias no número de iterações.

</details>

<details>
<summary><strong>📊 Análise computacional e convergência</strong></summary>

- Implementação do algoritmo SOR em Python;
- Histórico das iterações;
- Gráficos de convergência;
- Redução dos resíduos;
- Comparação entre parâmetros de relaxação;
- Análise de diferentes sistemas lineares.

</details>

## 04. 💻 Laboratório prático

A aula contou com atividades práticas envolvendo a implementação do método SOR, a realização de iterações manuais e a comparação de diferentes configurações do algoritmo.

Entre os exercícios desenvolvidos, foram realizadas a primeira iteração manual do método, a comparação entre diferentes valores do parâmetro \( \omega \) e a análise da influência de tolerâncias de \(10^{-4}\), \(10^{-8}\) e \(10^{-12}\) na quantidade de iterações e na precisão dos resultados.

Também foram construídos gráficos para acompanhar a redução dos resíduos e comparar o comportamento da convergência entre diferentes parâmetros de relaxação.

Nos desafios extras, foram resolvidos dois sistemas lineares: um representando uma rede de quatro nós e outro com coeficientes e incógnitas em escalas diferentes. As matrizes foram analisadas quanto à diagonal dominante, e as soluções aproximadas foram comparadas com valores de referência obtidos por meio da função `numpy.linalg.solve`.

Os experimentos permitiram observar que o desempenho do método depende das características de cada sistema e da escolha adequada do parâmetro de relaxação.

## 05. 🚀 Notebook da aula

O desenvolvimento computacional foi realizado no **Google Colab**, utilizando Python para implementar o método SOR, executar os cálculos, analisar os resultados e construir gráficos de convergência.

<div align="center">

<a href="https://colab.research.google.com/drive/1orZmwz6z3lFO4ds69qoN32hb2Mt_Bu9J?usp=sharing">
<img src="https://img.shields.io/badge/GOOGLE%20COLAB-ABRIR%20NOTEBOOK-0F766E?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white"/>
</a>

<br><br>

<a href="https://colab.research.google.com/drive/1orZmwz6z3lFO4ds69qoN32hb2Mt_Bu9J?usp=sharing">
<img src="https://img.shields.io/badge/▶%20EXECUTAR-INTERATIVO-14B8A6?style=for-the-badge"/>
</a>

</div>

## 06. 📄 Relatório

O relatório apresenta os conteúdos estudados, a fundamentação teórica do método SOR, sua implementação computacional, a análise dos experimentos e as conclusões obtidas durante a aula.

<div align="center">

<a href="./Relatorio_Aula_SOR.pdf">
<img src="https://img.shields.io/badge/📄%20ABRIR-RELAT%C3%93RIO%20DA%20AULA-0F766E?style=for-the-badge"/>
</a>

</div>

## 07. 🧭 Percurso da aula

O percurso foi organizado de forma progressiva, partindo da revisão de Gauss-Seidel até a implementação e análise do método SOR.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | Revisão do método de Gauss-Seidel |
| 02 | Introdução ao método SOR |
| 03 | Estudo do parâmetro de relaxação \( \omega \) |
| 04 | Análise das condições de convergência |
| 05 | Estudo dos critérios de parada, erros e resíduos |
| 06 | Implementação do algoritmo em Python |
| 07 | Comparação de diferentes valores de relaxação |
| 08 | Resolução e análise de sistemas lineares |

Ao final, foi possível compreender como o parâmetro de relaxação influencia o comportamento das iterações e como a análise das características do sistema auxilia na escolha de configurações adequadas para obter soluções numéricas.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Apresentação e organização da aula |
| `Relatorio_Aula_SOR.pdf` | Relatório com a fundamentação teórica, experimentos e conclusões |
| Google Colab | Notebook com códigos, explicações, atividades e resultados |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:042F2E,50:0F766E,100:5EEAD4&amp;height=3&amp;section=footer&amp;width=100%"/>

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=500&amp;size=15&amp;duration=3000&amp;pause=1200&amp;color=99F6E4&amp;center=true&amp;vCenter=true&amp;width=550&amp;lines=C%C3%81LCULO+NUM%C3%89RICO;M%C3%89TODO+SOR;APRENDIZADO+CONT%C3%8DNUO+%7C+UNIFESP"/>

**Método SOR — Sobre-Relaxação Sucessiva**

*Victoria Barbosa · Turma NB*

<br>

<a href="https://github.com/VictoriaBarbosa26/calculo-numerico">
<img src="https://img.shields.io/badge/GITHUB-REPOSIT%C3%93RIO-0F766E?style=for-the-badge&amp;logo=github&amp;logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:042F2E,50:0F766E,100:5EEAD4&amp;height=100&amp;section=footer&amp;reversal=false"/>

</div>
