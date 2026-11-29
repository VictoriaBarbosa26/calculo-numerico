
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:451A03,30:92400E,65:D97706,100:FDE68A&amp;height=210&amp;section=header&amp;text=AULA%2009&amp;fontSize=55&amp;fontColor=FFFFFF&amp;animation=twinkling&amp;fontAlignY=36&amp;desc=SISTEMAS%20LINEARES%20%7C%20ELIMINACAO%20DE%20GAUSS%20E%20DECOMPOSICAO%20LU&amp;descSize=14&amp;descAlignY=64" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&amp;weight=700&amp;size=16&amp;duration=2600&amp;pause=900&amp;color=FDE68A&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=ELIMINACAO+DE+GAUSS;PIVOTEAMENTO+PARCIAL;DECOMPOSICAO+LU+DE+DOOLITTLE" alt="Animação da aula"/>

<br/><br/>

<img src="https://img.shields.io/badge/C%C3%81LCULO%20NUM%C3%89RICO-AULA%2009-D97706?style=for-the-badge&amp;labelColor=451A03"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-92400E?style=for-the-badge&amp;labelColor=451A03"/>
<img src="https://img.shields.io/badge/TURMA-NB-FDE68A?style=for-the-badge&amp;labelColor=451A03"/>

<br/><br/>

<img src="./calculo_numerico.gif" width="560px" alt="Cálculo Numérico"/>

<br/><br/>

**VICTORIA BARBOSA**

*Bacharelado em Ciência e Tecnologia — UNIFESP*

</div>

---

<div align="center">

<kbd>CADERNO DIGITAL</kbd> &nbsp; <kbd>CAPÍTULO 09</kbd> &nbsp; <kbd>SISTEMAS LINEARES</kbd>

# 📘 Sistemas de Equações Lineares: Métodos Diretos até a Decomposição LU

*Da eliminação de Gauss à fatoração matricial pelo método de Doolittle.*

</div>

## 01. 📖 Visão geral

Nesta aula, foram estudados métodos numéricos diretos para resolver **sistemas de equações lineares**, com foco na eliminação de Gauss, no pivoteamento parcial e na decomposição LU pelo método de Doolittle.

Por meio de explicações teóricas, exemplos e implementações utilizando **Python e Google Colab**, pude compreender como transformar sistemas lineares em estruturas mais simples, realizar operações elementares nas matrizes e encontrar soluções por meio de substituições progressivas e regressivas.

Também foram analisados os cuidados necessários durante os cálculos, como a escolha dos pivôs, a prevenção de divisões por zero e a avaliação da precisão dos resultados por meio do resíduo.

Por fim, foi realizada uma comparação entre a eliminação de Gauss e a decomposição LU, considerando suas características, aplicações e vantagens na resolução de sistemas lineares.

## 02. 🎯 Objetivos de aprendizagem

- 🧮 Compreender a representação matricial de sistemas de equações lineares;
- 📐 Entender as operações elementares realizadas nas linhas de uma matriz;
- 🔁 Aplicar o método da eliminação de Gauss;
- 📊 Compreender a transformação de uma matriz em forma triangular superior;
- 🧩 Aplicar a substituição regressiva para encontrar as incógnitas;
- ⚠️ Entender a importância dos pivôs e os problemas causados por valores nulos ou muito pequenos;
- 🔄 Compreender e aplicar o pivoteamento parcial;
- 🎯 Analisar o resíduo como forma de verificar a qualidade da solução;
- 📚 Compreender a decomposição LU pelo método de Doolittle;
- 🔢 Resolver sistemas utilizando substituição progressiva e regressiva;
- ⚖️ Comparar os métodos de Gauss e LU e identificar suas aplicações;
- 💻 Implementar e verificar os métodos utilizando Python.

## 03. 🧩 Mapa de conteúdos

<details>
<summary>🧮 <b>Parte I — Sistemas lineares e eliminação de Gauss</b></summary>

- Representação matricial de sistemas lineares;
- Matriz dos coeficientes, vetor das incógnitas e termos independentes;
- Operações elementares nas linhas de uma matriz;
- Matriz aumentada e sistemas equivalentes;
- Eliminação de Gauss e escolha dos pivôs;
- Construção da matriz triangular superior;
- Substituição regressiva.

</details>

<details>
<summary>🔄 <b>Parte II — Pivoteamento e análise dos resultados</b></summary>

- Problemas relacionados a pivôs nulos ou muito pequenos;
- Pivoteamento parcial e troca de linhas;
- Cálculo e interpretação do resíduo.

</details>

<details>
<summary>📚 <b>Parte III — Decomposição LU pelo método de Doolittle</b></summary>

- Decomposição LU e suas propriedades;
- Método de Doolittle e construção das matrizes L e U;
- Substituição progressiva na resolução de sistemas;
- Substituição regressiva utilizando a matriz U;
- Comparação entre eliminação de Gauss e decomposição LU;
- Implementação computacional, verificação e análise dos resultados utilizando Python.

</details>

## 04. 💻 Laboratório prático

A aula contou com exemplos guiados e atividades práticas envolvendo a resolução de sistemas lineares e a implementação dos métodos numéricos estudados.

**Eliminação de Gauss**

- Aplicação do método a um sistema de três equações e três incógnitas;
- Operações elementares para obter uma matriz triangular superior;
- Utilização da substituição regressiva para encontrar a solução.

**Pivoteamento parcial e resíduo**

- Análise de um sistema cujo primeiro pivô era nulo;
- Troca de linhas para permitir a continuidade dos cálculos;
- Estudo do resíduo como ferramenta de verificação das soluções aproximadas.

**Decomposição LU — Método de Doolittle**

- Construção das matrizes triangular inferior L e triangular superior U;
- Fatoração da matriz pelo método de Doolittle;
- Resolução de outro sistema utilizando substituição progressiva e regressiva.

**Implementação computacional**

- Implementação dos métodos em Python;
- Verificação da fatoração;
- Comparação entre os procedimentos de Gauss e LU.

## 05. 🚀 Notebook da aula

<div align="center">

<img src="https://img.shields.io/badge/AMBIENTE-GOOGLE%20COLAB-0E7490?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=451A03"/>

<br/><br/>

<a href="https://colab.research.google.com/drive/1bVV3BsjPgdwNAA2OIQ0UR1Ld1Wae3wW3">
<img src="https://img.shields.io/badge/▶%20ABRIR%20AULA%2009-NOTEBOOK%20INTERATIVO-D97706?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=451A03" alt="Abrir Aula 09 no Google Colab"/>
</a>

<br/><br/>

<sub>Códigos · Explicações · Exemplos · Atividades práticas · Cálculos · Resultados</sub>

</div>

## 06. 📄 Relatório

O relatório apresenta os conteúdos estudados, as demonstrações matemáticas, as explicações dos métodos numéricos, o desenvolvimento dos exemplos e as conclusões obtidas durante a aula.

<div align="center">

[![Relatório Aula Gauss](https://img.shields.io/badge/📄_CONSULTAR_RELATÓRIO-AULA_GAUSS-92400E?style=for-the-badge&labelColor=451A03)](./Relatorio_Aula_GAUSS.pdf)

</div>

## 07. 🧭 Percurso da aula

O desenvolvimento da aula seguiu uma sequência de conteúdos, partindo da representação matricial dos sistemas lineares até a aplicação e comparação dos métodos diretos de resolução.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | **Sistemas lineares** — representação matricial e identificação dos elementos |
| 02 | **Operações elementares** — transformação da matriz aumentada |
| 03 | **Eliminação de Gauss** — construção da matriz triangular superior |
| 04 | **Substituição regressiva** — determinação das incógnitas |
| 05 | **Pivoteamento parcial** — escolha dos pivôs e troca de linhas |
| 06 | **Análise do resíduo** — verificação da qualidade da solução |
| 07 | **Decomposição LU** — fatoração pelo método de Doolittle |
| 08 | **Substituições progressiva e regressiva** — resolução do sistema fatorado |
| 09 | **Comparação computacional** — análise dos métodos de Gauss e LU utilizando Python |

Ao final, foi possível compreender duas abordagens importantes para a resolução de sistemas lineares, identificando suas etapas, condições de aplicação e formas de verificar os resultados obtidos.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Informações e organização da Aula 09 |
| `Relatorio_Aula_GAUSS.pdf` | Relatório da aula |
| **Google Colab** | Códigos, exemplos, atividades práticas e resultados desenvolvidos durante a aula |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:451A03,50:D97706,100:FDE68A&amp;height=4" width="75%"/>

<br/><br/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&amp;weight=600&amp;size=15&amp;duration=2800&amp;pause=900&amp;color=FDE68A&amp;center=true&amp;vCenter=true&amp;width=500&amp;lines=FIM+DA+AULA+09;DECOMPOR+E+RESOLVER!" alt="Encerramento da aula"/>

### 📐 CÁLCULO NUMÉRICO

**Aula 09 — Sistemas de Equações Lineares: Métodos Diretos até a Decomposição LU**

Victoria Barbosa · Turma NB

*Bacharelado em Ciência e Tecnologia — UNIFESP*

<br/>

[![Voltar ao repositório](https://img.shields.io/badge/⬅_VOLTAR_AO_REPOSIT%C3%93RIO-92400E?style=for-the-badge&amp;logo=github&amp;logoColor=white)](https://github.com/VictoriaBarbosa26/calculo-numerico/blob/main/README.md)

<br/>

<img src="https://capsule-render.vercel.app/api?type=wave&amp;color=0:451A03,40:92400E,75:D97706,100:FDE68A&amp;height=100&amp;section=footer" width="100%" alt="Rodapé dourado"/>

</div>
