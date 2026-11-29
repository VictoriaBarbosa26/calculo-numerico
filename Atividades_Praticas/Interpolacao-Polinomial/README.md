
# 📘 Atividade — Interpolação Polinomial

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:500724,35:BE185D,70:EC4899,100:FBCFE8&height=220&section=header&text=Interpolação%20Polinomial&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Cálculo%20Numérico%20%7C%20Atividade%20Explicativa&descSize=16&descAlignY=60" width="100%"/>

<img src="https://img.shields.io/badge/UNIFESP-Universidade%20Federal-9D174D?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TURMA-NB-DB2777?style=for-the-badge"/>
<img src="https://img.shields.io/badge/PYTHON-Programação-EC4899?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/GOOGLE%20COLAB-Notebook-F9A8D4?style=for-the-badge&logo=googlecolab&logoColor=white"/>

<br/>

👩‍🎓 **Victoria Antônia Brito Barbosa**

🏫 **Turno: Noturno**

🎓 **Bacharelado em Ciência e Tecnologia — UNIFESP**

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:500724,50:BE185D,100:FBCFE8&height=3&section=header&width=100%"/>

</div>

---

## 📖 Sobre a atividade

Atividade explicativa sobre **Interpolação Polinomial**, desenvolvida no Google Colab para compreender, explorar e comparar a construção e o comportamento de polinômios interpoladores.

A atividade apresenta os conceitos de interpolação e extrapolação, a identificação dos nós e a construção de um polinômio que reproduz exatamente os pontos fornecidos.

Ao longo do desenvolvimento, foram utilizados recursos do **NumPy** e do **Matplotlib** para construir polinômios, calcular estimativas, conferir resultados numericamente e visualizar o comportamento das curvas.

Também foram realizados experimentos para observar como a alteração de uma medição modifica o polinômio interpolador e como o aumento da quantidade de nós pode provocar oscilações, relacionadas ao fenômeno de Runge.

Por fim, foram comparadas ferramentas externas, como GeoGebra e WolframAlpha, além de discutidas as diferenças entre interpolação e regressão e as limitações dos métodos interpoladores.

## 🎯 Objetivos

- 📌 Distinguir interpolação de extrapolação;
- 🧮 Compreender o conceito de nós e polinômios interpoladores;
- 📐 Construir e avaliar polinômios que passam por pontos dados;
- 🔍 Conferir numericamente os valores reproduzidos nos nós;
- 📊 Calcular estimativas em pontos intermediários;
- ♻️ Investigar como alterações nos dados afetam a curva;
- 📉 Observar o comportamento de polinômios com muitos nós;
- ⚠️ Compreender o fenômeno de Runge e as limitações da interpolação polinomial;
- 🛠️ Comparar diferentes ferramentas de interpolação;
- 💻 Utilizar Python para implementar e visualizar os resultados;
- 📖 Diferenciar interpolação polinomial e regressão.

## ⚙️ Etapas desenvolvidas

| Etapa | Descrição |
|---|---|
| 01 — Fundamentos | Compreensão da interpolação, extrapolação e estimativa entre medições. |
| 02 — Nós e grau | Identificação dos pontos e do grau máximo do polinômio interpolador. |
| 03 — Primeiro exemplo | Visualização dos dados e observação da tendência dos pontos. |
| 04 — Construção do polinômio | Utilização do NumPy para obter o polinômio interpolador. |
| 05 — Conferência numérica | Verificação de que o polinômio reproduz os valores nos nós. |
| 06 — Visualização | Análise da curva interpoladora dentro e fora do intervalo dos dados. |
| 07 — Valores intermediários | Cálculo e classificação de estimativas como interpolação ou extrapolação. |
| 08 — Comparação de ferramentas | Testes com GeoGebra e WolframAlpha. |
| 09 — Segundo conjunto | Construção de um interpolador para dados de medição. |
| 10 — Alteração dos dados | Investigação do efeito de modificar uma medição na curva. |
| 11 — Fenômeno de Runge | Observação de oscilações com o aumento do número de nós. |
| 12 — Interpolação e regressão | Comparação entre os dois métodos e suas aplicações. |
| 13 — Síntese | Organização das conclusões e limitações observadas. |

## 🧮 Conceitos explorados

### Interpolação e extrapolação

A interpolação permite estimar valores dentro do intervalo coberto pelos nós conhecidos.

A extrapolação utiliza o polinômio para estimar valores fora desse intervalo, exigindo maior cautela, pois não existem dados que garantam a continuidade do comportamento observado.

### Construção do polinômio

Com m nós distintos, existe um único polinômio de grau máximo m − 1 que passa por todos os pontos fornecidos.

Na atividade, foi utilizado o recurso `numpy.polynomial.Polynomial.fit`, com conversão para a forma usual do polinômio.

### Alteração dos dados

Foi realizado um experimento modificando a medição correspondente a x = 2, aumentando seu valor em 0,5.

A alteração modificou não apenas a região próxima ao ponto, mas também o comportamento do polinômio em outras regiões, demonstrando a influência dos dados na construção do interpolador.

### Fenômeno de Runge

Foi realizada uma demonstração com uma função de referência e polinômios construídos com quantidades crescentes de nós igualmente espaçados.

A visualização permitiu observar oscilações mais intensas próximas às extremidades, mostrando que aumentar a quantidade de pontos não garante necessariamente uma aproximação melhor em todo o intervalo.

## 🛠️ Ferramentas utilizadas

<div align="center">

<img src="https://skillicons.dev/icons?i=python" height="50"/>

<br/><br/>

<img src="https://img.shields.io/badge/NumPy-Cálculo%20Numérico-4DABCF?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-Gráficos-11557C?style=flat-square"/>
<img src="https://img.shields.io/badge/Google%20Colab-Execução-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
<img src="https://img.shields.io/badge/GeoGebra-Interpolação-8B5CF6?style=flat-square"/>
<img src="https://img.shields.io/badge/WolframAlpha-Comparação-DD1100?style=flat-square"/>

</div>

## 📊 Resultados e observações

Durante a atividade, foram utilizados dois conjuntos de dados para explorar a construção e o comportamento dos polinômios interpoladores.

**Primeiro conjunto:**

- x = [-2, -1, 0, 1]
- y = [9, 4, 1, 0]

O polinômio obtido foi:

**P(x) = x² − 2x + 1**

O termo cúbico apresentou um coeficiente extremamente pequeno, próximo de zero, decorrente de arredondamentos numéricos. Portanto, o polinômio efetivo é de segundo grau.

A conferência numérica mostrou que o polinômio reproduz os valores dos quatro nós, com diferenças da ordem de 10⁻¹⁵.

**Comparação entre ferramentas:**

| Ferramenta | Resultado |
|---|---|
| Google Colab / NumPy | P(x) = x² − 2x + 1 |
| GeoGebra | P(x) = x² − 2x + 1 |
| WolframAlpha | P(x) = x² − 2x + 1 |

As três ferramentas apresentaram os mesmos resultados, incluindo as estimativas:

- P(−1,5) = 6,25;
- P(0,5) = 0,25.

**Segundo conjunto:**

Foram utilizados os dados:

- x = [0, 1, 2, 3]
- y = [1,2; 2,0; 2,7; 4,1]

A estimativa obtida em x = 1,5 foi:

**P(1,5) = 2,225**

Ao aumentar a medição em x = 2 de 2,7 para 3,2, a estimativa em x = 1,5 passou para aproximadamente 2,4125.

Esse experimento demonstrou como pequenas alterações nos dados podem modificar o polinômio e suas estimativas.

## 📓 Acesso à atividade

<div align="center">

[![ABRIR ATIVIDADE NO GOOGLE COLAB](https://img.shields.io/badge/📓_ABRIR_ATIVIDADE_NO_GOOGLE_COLAB-DB2777?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1vWkOatvuCLL6yJmZzrXje5uQjRutOhps)

</div>

## 📝 Síntese e conclusão

A atividade permitiu compreender como a interpolação polinomial constrói uma curva que passa pelos pontos conhecidos e possibilita estimar valores intermediários.

Também foi possível diferenciar interpolação de extrapolação, comparar ferramentas externas e observar que alterações nas medições podem modificar o comportamento do polinômio.

A demonstração com muitos nós evidenciou uma limitação importante: polinômios de grau elevado podem apresentar oscilações, especialmente próximas às extremidades do intervalo, como observado no fenômeno de Runge.

Por fim, a comparação entre interpolação e regressão mostrou que os métodos possuem objetivos diferentes e que a escolha depende das características dos dados e da finalidade da análise.

## 📂 Arquivos

- 📄 `README.md` — documentação e apresentação da atividade;
- 📓 `Atividade_Explanatoria_Interpolacao_Polinomial - Victoria.ipynb` — notebook com explicações, códigos, gráficos, experimentos e respostas.

---

<div align="center">

### 💗 Matemática, programação e aprendizado contínuo.

**Atividade — Interpolação Polinomial**

[![VOLTAR AO REPOSITÓRIO](https://img.shields.io/badge/⬅️_VOLTAR_AO_REPOSITÓRIO-9D174D?style=for-the-badge&logo=github&logoColor=white)](../README.md)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FBCFE8,50:EC4899,100:500724&height=120&section=footer" width="100%"/>

</div>

