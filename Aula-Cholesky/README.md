
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:2E1065,30:5B21B6,65:7C3AED,100:C4B5FD&amp;height=210&amp;section=header&amp;text=DECOMPOSICAO%20DE%20CHOLESKY&amp;fontSize=45&amp;fontColor=FFFFFF&amp;animation=twinkling&amp;fontAlignY=36&amp;desc=FATORACAO%20DE%20MATRIZES%20%7C%20SISTEMAS%20LINEARES&amp;descSize=14&amp;descAlignY=64" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&amp;weight=700&amp;size=16&amp;duration=2600&amp;pause=900&amp;color=DDD6FE&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=DECOMPOSICAO+DE+CHOLESKY;FATORACAO+MATRICIAL;RESOLUCAO+DE+SISTEMAS+LINEARES" alt="Animação da aula"/>

<br/><br/>

<img src="https://img.shields.io/badge/C%C3%81LCULO%20NUM%C3%89RICO-CHOLESKY-7C3AED?style=for-the-badge&amp;labelColor=2E1065"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-5B21B6?style=for-the-badge&amp;labelColor=2E1065"/>
<img src="https://img.shields.io/badge/TURMA-NB-C4B5FD?style=for-the-badge&amp;labelColor=2E1065"/>

<br/><br/>

<img src="./gi_cholesky.gif" width="560px" alt="Decomposição de Cholesky"/>

<br/><br/>

**VICTORIA BARBOSA**

*Bacharelado em Ciência e Tecnologia — UNIFESP*

</div>

---

<div align="center">

<kbd>CADERNO DIGITAL</kbd> &nbsp; <kbd>DECOMPOSIÇÃO MATRICIAL</kbd> &nbsp; <kbd>SISTEMAS LINEARES</kbd>

# 🧩 Decomposição de Cholesky

*Da fatoração de matrizes à resolução de sistemas de equações lineares.*

</div>

## 01. 📖 Visão geral

Nesta aula, foi estudada a **Decomposição de Cholesky**, um método numérico direto utilizado para resolver sistemas de equações lineares cuja matriz dos coeficientes é simétrica e definida positiva.

Por meio de explicações teóricas, demonstrações matemáticas, exemplos e implementações utilizando **Python e Google Colab**, pude compreender como fatorar uma matriz quadrada em duas matrizes triangulares, de modo que a matriz original seja representada pelo produto de uma matriz triangular inferior por sua transposta.

Também foram analisadas as condições necessárias para aplicar o método, com destaque para a simetria da matriz e o critério de Sylvester, utilizado para verificar se ela é definida positiva.

Por fim, foi realizada a resolução de um sistema linear utilizando substituições progressiva e regressiva, além da verificação dos resultados por meio da reconstrução da matriz e do cálculo do resíduo.

## 02. 🎯 Objetivos de aprendizagem

- 🧮 Compreender o conceito de decomposição de Cholesky;
- 📐 Identificar matrizes simétricas;
- 🔎 Compreender o conceito de matriz definida positiva;
- 📊 Aplicar o critério de Sylvester por meio dos menores principais;
- 🧩 Compreender a fatoração de uma matriz na forma \(A = LL^T\);
- 🔢 Construir a matriz triangular inferior \(L\);
- ➗ Calcular os elementos da matriz utilizando raízes quadradas e operações algébricas;
- 🔁 Resolver sistemas por substituição progressiva e regressiva;
- 🎯 Verificar a fatoração por meio do produto \(LL^T\);
- 📉 Calcular e interpretar o resíduo da solução;
- 💻 Implementar e verificar a decomposição utilizando Python e NumPy.

## 03. 🧩 Mapa de conteúdos

<details>
<summary>📐 <b>Parte I — Fundamentos e condições da decomposição</b></summary>

- Decomposição de Cholesky e suas aplicações;
- Matrizes simétricas e a condição \(A = A^T\);
- Matrizes definidas positivas;
- Critério de Sylvester e cálculo dos menores principais;
- Condições para a existência da fatoração.

</details>

<details>
<summary>🔢 <b>Parte II — Fatoração matricial</b></summary>

- Fatoração \(A = LL^T\);
- Construção dos elementos da matriz triangular inferior \(L\);
- Cálculo dos elementos diagonais e não diagonais;
- Utilização de raízes quadradas e operações algébricas.

</details>

<details>
<summary>🔁 <b>Parte III — Resolução e verificação do sistema</b></summary>

- Substituição progressiva para resolver \(Ly = b\);
- Substituição regressiva para resolver \(L^Tx = y\);
- Reconstrução da matriz e verificação da fatoração;
- Cálculo do resíduo \(r = b - Ax\);
- Implementação computacional utilizando Python e NumPy.

</details>

## 04. 💻 Laboratório prático

A aula contou com exemplos guiados e uma atividade prática envolvendo a aplicação da decomposição de Cholesky na resolução de um sistema de equações lineares.

**Análise das condições da matriz**

- Verificação da simetria da matriz;
- Análise da condição de definida positiva;
- Aplicação do critério de Sylvester e cálculo dos menores principais.

**Fatoração da matriz**

- Fatoração na forma \(A = LL^T\);
- Determinação dos elementos da matriz triangular inferior \(L\) por meio de cálculos algébricos.

**Resolução do sistema linear**

- Substituição progressiva para encontrar o vetor intermediário \(y\);
- Substituição regressiva para determinar o vetor solução \(x\).

**Verificação dos resultados**

- Reconstrução da matriz original;
- Comparação dos valores obtidos;
- Cálculo do resíduo;
- Implementação da decomposição utilizando NumPy para verificar computacionalmente a solução encontrada.

## 05. 🚀 Notebook da aula

<div align="center">

<img src="https://img.shields.io/badge/AMBIENTE-GOOGLE%20COLAB-0E7490?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=2E1065"/>

<br/><br/>

<a href="https://colab.research.google.com/drive/1MHlNhMizT38UX28lF2COJd7mSWdK5msH?usp=sharing">
<img src="https://img.shields.io/badge/▶%20ABRIR%20AULA- NOTEBOOK%20INTERATIVO-7C3AED?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=2E1065" alt="Abrir aula de Decomposição de Cholesky no Google Colab"/>
</a>

<br/><br/>

<sub>Códigos · Explicações · Demonstrações matemáticas · Cálculos · Resultados</sub>

</div>

## 06. 📄 Relatório

O relatório apresenta os conteúdos estudados, as condições de aplicação da decomposição de Cholesky, o desenvolvimento da fatoração, a resolução do sistema linear, as verificações realizadas e as conclusões obtidas durante a aula.

<div align="center">

[![Relatório Cholesky](https://img.shields.io/badge/📄_CONSULTAR_RELATÓRIO-DECOMPOSIÇÃO_DE_CHOLESKY-5B21B6?style=for-the-badge&labelColor=2E1065)](./Relatorio_Aula_Cholesky.pdf)

</div>

## 07. 🧭 Percurso da aula

O desenvolvimento da aula seguiu uma sequência de conteúdos, partindo das condições necessárias para a decomposição até a resolução e verificação computacional do sistema linear.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | **Matrizes simétricas** — identificação da condição \(A = A^T\) |
| 02 | **Matrizes definidas positivas** — aplicação do critério de Sylvester |
| 03 | **Fatoração de Cholesky** — representação da matriz na forma \(A = LL^T\) |
| 04 | **Construção da matriz \(L\)** — cálculo dos elementos diagonais e não diagonais |
| 05 | **Substituição progressiva** — resolução de \(Ly = b\) |
| 06 | **Substituição regressiva** — resolução de \(L^Tx = y\) |
| 07 | **Verificação da solução** — reconstrução da matriz e cálculo do resíduo |
| 08 | **Implementação computacional** — utilização de Python e NumPy |

Ao final, foi possível compreender o processo completo da decomposição de Cholesky, desde a verificação das condições de aplicação até a obtenção e validação da solução do sistema linear.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Informações e organização da aula |
| `Relatorio_Aula_Cholesky.pdf` | Relatório da aula |
| **Google Colab** | Códigos, exemplos, demonstrações matemáticas, atividades práticas e resultados |
| `gi_cholesky.gif` | Representação visual relacionada ao conteúdo da aula |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:2E1065,50:7C3AED,100:C4B5FD&amp;height=4" width="75%"/>

<br/><br/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&amp;weight=600&amp;size=15&amp;duration=2800&amp;pause=900&amp;color=DDD6FE&amp;center=true&amp;vCenter=true&amp;width=500&amp;lines=FIM+DA+AULA;DECOMPOR+PARA+RESOLVER!" alt="Encerramento da aula"/>

### 📐 CÁLCULO NUMÉRICO

**Decomposição de Cholesky — Fatoração e resolução de sistemas lineares**

Victoria Barbosa · Turma NB

*Bacharelado em Ciência e Tecnologia — UNIFESP*

<br/>

[![Voltar ao repositório](https://img.shields.io/badge/⬅_VOLTAR_AO_REPOSIT%C3%93RIO-5B21B6?style=for-the-badge&amp;logo=github&amp;logoColor=white)](https://github.com/VictoriaBarbosa26/calculo-numerico/blob/main/README.md)

<br/>

<img src="https://capsule-render.vercel.app/api?type=wave&amp;color=0:2E1065,40:5B21B6,75:7C3AED,100:C4B5FD&amp;height=100&amp;section=footer" width="100%" alt="Rodapé violeta"/>

</div>
