
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:500724,35:BE185D,70:EC4899,100:FBCFE8&height=210&section=header&text=INTERPOLAÇÃO%20POLINOMIAL&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=36&desc=ATIVIDADE%20EXPLICATIVA&descAlignY=60&descSize=18" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&size=17&duration=3000&pause=1000&color=EC4899&center=true&vCenter=true&width=650&lines=Explorando+a+interpolação+polinomial;Construindo+e+avaliando+polinômios;Comparando+resultados+e+visualizações" />

<br>

<img src="https://img.shields.io/badge/UNIFESP-São%20José%20dos%20Campos-831843?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Turma-NB-DB2777?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Python-NumPy%20%7C%20Matplotlib-EC4899?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Google-Colab-FBCFE8?style=for-the-badge&logo=googlecolab&logoColor=831843"/>

<br><br>

**VICTORIA ANTÔNIA BRITO BARBOSA**

<kbd>BACHARELADO EM CIÊNCIA E TECNOLOGIA</kbd>
<kbd>PERÍODO NOTURNO</kbd>

</div>

---

## 🌸 Sobre a atividade

Esta atividade tem como objetivo compreender e explorar a **interpolação polinomial**, estudando como construir um polinômio que passe por um conjunto de pontos conhecidos e como utilizá-lo para estimar valores.

Durante o desenvolvimento, foram realizadas implementações em Python, análises gráficas e comparações com ferramentas externas, como GeoGebra e WolframAlpha.

Também foram exploradas as diferenças entre interpolação e extrapolação, a influência da alteração dos dados e o fenômeno de Runge.

## 🎯 Objetivos

- Compreender a diferença entre interpolação e extrapolação.
- Construir e avaliar polinômios interpoladores.
- Analisar o comportamento das funções interpoladas.
- Comparar resultados numéricos e representações gráficas.
- Investigar a influência da escolha dos nós.
- Identificar limitações da interpolação polinomial.

## 📚 Etapas desenvolvidas

| Etapa | Conteúdo |
|---|---|
| 01 | Introdução à interpolação polinomial |
| 02 | Construção do polinômio a partir dos pontos |
| 03 | Avaliação do polinômio em diferentes valores |
| 04 | Análise gráfica e extrapolação |
| 05 | Comparação com GeoGebra e WolframAlpha |
| 06 | Alteração dos dados e análise dos resultados |
| 07 | Investigação do fenômeno de Runge |
| 08 | Comparação entre interpolação e regressão |

## 🧮 Resultados obtidos

### 1. Primeiro conjunto de dados

Foram utilizados os pontos:

- x = [-2, -1, 0, 1]
- y = [9, 4, 1, 0]

O polinômio interpolador encontrado foi:

\[
P(x)=x^2-2x+1
\]

A representação numérica apresentou pequenos resíduos, próximos de zero, devido à precisão de ponto flutuante.

### 2. Avaliação do polinômio

Foram calculados valores em diferentes pontos, incluindo valores dentro e fora do intervalo original.

Alguns resultados:

| x | P(x) |
|---|---:|
| -1,5 | 6,25 |
| -0,5 | 2,25 |
| 0,5 | 0,25 |
| 0,9 | 0,01 |
| 2 | 1 |

Os valores dentro do intervalo correspondem à interpolação. Já os valores fora dele representam extrapolação, que exige maior cuidado, pois não há dados conhecidos que garantam a precisão da estimativa.

### 3. Comparação com ferramentas externas

O resultado obtido no Google Colab foi comparado com o GeoGebra e o WolframAlpha.

As ferramentas apresentaram o mesmo polinômio:

\[
P(x)=x^2-2x+1
\]

Essa comparação ajudou a confirmar os resultados encontrados por meio da implementação em Python.

### 4. Alteração dos dados

Foi utilizado um segundo conjunto de pontos:

- x = [0, 1, 2, 3]
- y = [1.2, 2.0, 2.7, 4.1]

Inicialmente, o valor calculado foi:

\[
P(1.5)=2.225
\]

Depois, o valor de y correspondente a x = 2 foi alterado de 2,7 para 3,2.

Com essa mudança, o resultado passou a ser:

\[
P(1.5)=2.4125
\]

Foi possível observar que a alteração de apenas um dado modifica o polinômio interpolador e pode influenciar os valores estimados em outros pontos.

### 5. Fenômeno de Runge

Foi explorado o fenômeno de Runge utilizando a função:

\[
f(x)=\frac{1}{1+25x^2}
\]

Foram comparados polinômios interpoladores construídos com diferentes quantidades de nós igualmente espaçados.

A análise gráfica demonstrou que polinômios de grau elevado podem apresentar oscilações, principalmente nas extremidades do intervalo.

## 💡 Conceitos explorados

- **Interpolação:** estimativa de valores dentro do intervalo dos dados conhecidos.
- **Extrapolação:** estimativa de valores fora do intervalo conhecido.
- **Polinômio interpolador:** função polinomial que passa pelos pontos fornecidos.
- **Nós de interpolação:** pontos utilizados na construção do polinômio.
- **Fenômeno de Runge:** oscilações que podem surgir na interpolação polinomial de grau elevado.
- **Regressão:** método que busca ajustar uma função aos dados, sem necessariamente passar por todos os pontos.

## 🛠️ Ferramentas utilizadas

<div align="center">

<img src="https://skillicons.dev/icons?i=python,vscode" />

<br><br>

<img src="https://img.shields.io/badge/NumPy-Cálculo%20numérico-013243?style=flat-square&logo=numpy"/>
<img src="https://img.shields.io/badge/Matplotlib-Visualização-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
<img src="https://img.shields.io/badge/GeoGebra-Visualização-8B5CF6?style=flat-square"/>
<img src="https://img.shields.io/badge/WolframAlpha-Verificação-DD1100?style=flat-square"/>

</div>

## 📌 Conclusão

A atividade permitiu compreender, na prática, como funciona a interpolação polinomial e como construir polinômios a partir de pontos conhecidos. Também foi possível perceber a diferença entre interpolar e extrapolar, verificar os resultados com ferramentas externas e observar como a alteração de um único dado pode modificar toda a curva interpoladora.

Por fim, a análise do fenômeno de Runge mostrou que aumentar o grau do polinômio nem sempre significa obter melhores resultados, sendo importante considerar a distribuição dos nós e as limitações do método.

## 📂 Arquivos

| Arquivo | Descrição |
|---|---|
| `Atividade_Explanatoria_Interpolacao_Polinomial - Victoria.ipynb` | Notebook com os códigos, cálculos, gráficos e respostas da atividade |

## 🚀 Acesso à atividade

<div align="center">

<a href="https://colab.research.google.com/drive/1vWkOatvuCLL6yJmZzrXje5uQjRutOhps">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Abrir no Google Colab"/>
</a>

<br><br>

**Acesse o notebook completo no Google Colab.**

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:500724,35:BE185D,70:EC4899,100:FBCFE8&height=100&section=footer"/>

**VICTORIA BARBOSA**

<sub>UNIFESP · Bacharelado em Ciência e Tecnologia · Cálculo Numérico</sub>

</div>
