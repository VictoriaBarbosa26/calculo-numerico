
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:022C22,30:065F46,65:059669,100:6EE7B7&amp;height=210&amp;section=header&amp;text=AULA%2008&amp;fontSize=55&amp;fontColor=FFFFFF&amp;animation=twinkling&amp;fontAlignY=36&amp;desc=METODO%20DE%20NEWTON%20%7C%20METODO%20DAS%20SECANTES&amp;descSize=14&amp;descAlignY=64" width="100%"/>

<img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&amp;weight=700&amp;size=16&amp;duration=2600&amp;pause=900&amp;color=A7F3D0&amp;center=true&amp;vCenter=true&amp;width=650&amp;lines=METODO+DE+NEWTON;METODO+DAS+SECANTES;RAIZES+E+CONVERGENCIA+NUMERICA" alt="Animação da aula"/>

<br/><br/>

<img src="https://img.shields.io/badge/C%C3%81LCULO%20NUM%C3%89RICO-AULA%2008-059669?style=for-the-badge&amp;labelColor=022C22"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-065F46?style=for-the-badge&amp;labelColor=022C22"/>
<img src="https://img.shields.io/badge/TURMA-NB-6EE7B7?style=for-the-badge&amp;labelColor=022C22"/>

<br/><br/>

<img src="./calculo_numerico.gif" width="560px" alt="Cálculo Numérico"/>

<br/><br/>

**VICTORIA BARBOSA**

*Bacharelado em Ciência e Tecnologia — UNIFESP*

</div>

---

<div align="center">

<kbd>CADERNO DIGITAL</kbd> &nbsp; <kbd>CAPÍTULO 08</kbd> &nbsp; <kbd>MÉTODOS ITERATIVOS</kbd>

# 📘 Método de Newton e Método das Secantes

*Da interpretação geométrica à aproximação de raízes de equações não lineares.*

</div>

## 01. 📖 Visão geral

Nesta aula, foram estudados os métodos numéricos de **Newton e das Secantes**, utilizados para encontrar aproximações de raízes de equações não lineares.

Por meio de explicações teóricas, exemplos e implementações utilizando **Python e Google Colab**, pude compreender o funcionamento desses métodos, suas interpretações geométricas, seus critérios de parada e as condições que influenciam a convergência.

Também foi realizada uma comparação entre os dois métodos, considerando as aproximações obtidas, os resíduos finais e a quantidade de iterações. Além disso, foi demonstrada a relação entre o método babilônico e o método de Newton, mostrando que o cálculo de raízes quadradas pode ser interpretado como um caso particular desse método.

## 02. 🎯 Objetivos de aprendizagem

- 🧮 Compreender o problema de encontrar raízes de equações não lineares;
- 📐 Entender a interpretação geométrica do método de Newton por meio das retas tangentes;
- 🔁 Aplicar o método de Newton utilizando a derivada da função;
- 📊 Compreender o funcionamento do método das secantes;
- 📈 Interpretar geometricamente as aproximações obtidas pelas retas secantes;
- 🎯 Analisar os critérios de parada, as tolerâncias e os resíduos;
- 🔍 Identificar situações que podem prejudicar a convergência dos métodos;
- ⚖️ Comparar o desempenho e o custo computacional dos métodos de Newton e das secantes;
- √ Compreender a relação entre o método babilônico e o método de Newton;
- 💻 Implementar e analisar os métodos utilizando Python.

## 03. 🧩 Mapa de conteúdos

<details>
<summary>📐 <b>Parte I — Método de Newton-Raphson</b></summary>

- Problema de encontrar raízes de equações não lineares;
- Interpretação geométrica do método de Newton;
- Método de Newton-Raphson e sua fórmula iterativa;
- Influência da derivada e da estimativa inicial;
- Critérios de parada, tolerância e resíduo;
- Convergência, divergência e limitações do método de Newton;
- Visualização gráfica das retas tangentes.

</details>

<details>
<summary>📊 <b>Parte II — Método das Secantes</b></summary>

- Método das secantes e aproximação da derivada;
- Interpretação geométrica das retas secantes;
- Convergência superlinear do método das secantes;
- Comparação entre Newton e secantes;
- Análise de aproximações, resíduos e número de atualizações.

</details>

<details>
<summary>√ <b>Parte III — Relações e aplicações computacionais</b></summary>

- Método babilônico como caso particular do método de Newton;
- Aplicação dos métodos em funções matemáticas;
- Implementação computacional e análise de resultados utilizando Python.

</details>

## 04. 💻 Laboratório prático

A aula contou com exemplos guiados e atividades práticas envolvendo a implementação e a análise dos métodos de Newton e das secantes.

**Aplicação do método de Newton**

- Aplicação à função \(f(x)=\cos(x)-x\), utilizando uma estimativa inicial de 0,5;
- Cálculo das aproximações sucessivas;
- Análise de diferentes tolerâncias, derivada nula e comportamento diante de uma raiz múltipla.

**Implementação do método das secantes**

- Aproximação de raízes sem calcular explicitamente a derivada;
- Organização dos resultados em tabelas e gráficos;
- Comparação da evolução das aproximações e da redução dos resíduos.

**Relação com o método babilônico**

- Demonstração da equivalência entre o método babilônico e o método de Newton aplicado à função \(f(x)=x^2-a\);
- Aplicação ao cálculo de \(\sqrt{10}\);
- Análise das aproximações, dos erros e dos resíduos produzidos pelo método.

## 05. 🚀 Notebook da aula

<div align="center">

<img src="https://img.shields.io/badge/AMBIENTE-GOOGLE%20COLAB-0E7490?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=022C22"/>

<br/><br/>

<a href="https://colab.research.google.com/drive/1GQH-QejjX-2iqy3QPxTEobDTusYSS0eO?usp=sharing">
<img src="https://img.shields.io/badge/▶%20ABRIR%20AULA%2008-NOTEBOOK%20INTERATIVO-059669?style=for-the-badge&amp;logo=googlecolab&amp;logoColor=white&amp;labelColor=022C22" alt="Abrir Aula 08 no Google Colab"/>
</a>

<br/><br/>

<sub>Códigos · Explicações · Exemplos · Tabelas · Gráficos · Resultados</sub>

</div>

## 06. 📄 Relatório

O relatório apresenta os conteúdos estudados, as demonstrações matemáticas, as explicações dos métodos numéricos, minhas interpretações, o desenvolvimento das atividades e as conclusões obtidas durante a aula.

<div align="center">

[![Relatório Aula 08](https://img.shields.io/badge/📄_CONSULTAR_RELATÓRIO-AULA_08-065F46?style=for-the-badge&labelColor=022C22)](./Relatorio_Aula_08.pdf)

</div>

## 07. 🧭 Percurso da aula

O desenvolvimento da aula seguiu uma sequência de conteúdos, partindo do problema de encontrar raízes de equações não lineares até a implementação e comparação dos métodos numéricos.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | **Raízes de equações** — compreensão do problema de encontrar soluções não lineares |
| 02 | **Método de Newton** — interpretação geométrica por retas tangentes e fórmula iterativa |
| 03 | **Convergência** — influência da derivada, estimativa inicial e critérios de parada |
| 04 | **Método das secantes** — aproximação da derivada e interpretação geométrica |
| 05 | **Comparação dos métodos** — desempenho, resíduos e número de iterações |
| 06 | **Método babilônico** — relação com Newton e aproximação de raízes quadradas |
| 07 | **Aplicações computacionais** — implementação, tabelas, gráficos e análise dos resultados |

Ao longo das atividades, foi possível observar as diferenças entre os métodos, compreender suas condições de convergência e avaliar a precisão das aproximações obtidas.

## 08. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Informações e organização da Aula 08 |
| `Relatorio_Aula_08.pdf` | Relatório da aula |
| **Google Colab** | Códigos, exemplos, atividades, tabelas e gráficos desenvolvidos durante a aula |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:022C22,50:059669,100:6EE7B7&amp;height=4" width="75%"/>

<br/><br/>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&amp;weight=600&amp;size=15&amp;duration=2800&amp;pause=900&amp;color=A7F3D0&amp;center=true&amp;vCenter=true&amp;width=500&amp;lines=FIM+DA+AULA+08;ENCONTRAR+RAIZES+E+CONVERGIR!" alt="Encerramento da aula"/>

### 📐 CÁLCULO NUMÉRICO

**Aula 08 — Método de Newton e Método das Secantes**

Victoria Barbosa · Turma NB

*Bacharelado em Ciência e Tecnologia — UNIFESP*

<br/>

[![Voltar ao repositório](https://img.shields.io/badge/⬅_VOLTAR_AO_REPOSIT%C3%93RIO-065F46?style=for-the-badge&amp;logo=github&amp;logoColor=white)](https://github.com/VictoriaBarbosa26/calculo-numerico/blob/main/README.md)

<br/>

<img src="https://capsule-render.vercel.app/api?type=wave&amp;color=0:022C22,40:065F46,75:059669,100:6EE7B7&amp;height=100&amp;section=footer" width="100%" alt="Rodapé verde"/>

</div>
