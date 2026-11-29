
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=soft&color=0:042F2E,30:0F766E,65:14B8A6,100:A7F3D0&height=210&section=header&text=INTEGRA%C3%87%C3%83O%20NUM%C3%89RICA&fontSize=42&fontColor=FFFFFF&animation=twinkling&fontAlignY=36&desc=APROXIMA%C3%87%C3%83O%20DE%20INTEGRAIS%20DEFINIDAS&descSize=17&descAlignY=60" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=3000&pause=1000&color=5EEAD4&center=true&vCenter=true&width=650&lines=C%C3%81LCULO+NUM%C3%89RICO;REGRA+DO+PONTO+M%C3%89DIO;REGRA+DOS+TRAP%C3%89ZIOS;REGRA+DE+SIMPSON;PYTHON+%7C+GOOGLE+COLAB" />

<br>

<img src="https://img.shields.io/badge/DISCIPLINA-C%C3%81LCULO%20NUM%C3%89RICO-0F766E?style=for-the-badge"/>
<img src="https://img.shields.io/badge/UNIFESP-BCT-0D9488?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TURMA-NB-14B8A6?style=for-the-badge"/>

<br><br>

# VICTORIA BARBOSA

**Bacharelado em Ciência e Tecnologia — UNIFESP**

</div>

---

<div align="center">

<kbd> CADERNO DIGITAL </kbd>
<kbd> INTEGRAÇÃO NUMÉRICA </kbd>
<kbd> MÉTODOS DE QUADRATURA </kbd>

</div>

# Integração Numérica

*Estudo de métodos numéricos para aproximação de integrais definidas, comparação de regras de quadratura e análise dos erros e da convergência.*

## 01. 📖 Visão geral

Nesta aula, foi estudada a **integração numérica**, conteúdo que apresenta métodos matemáticos para aproximar o valor de integrais definidas quando o cálculo analítico não é possível ou quando dispomos apenas de dados experimentais.

O estudo começou pela interpretação geométrica da integral definida como uma área com sinal e pela divisão do intervalo de integração em subintervalos menores.

Em seguida, foram desenvolvidas três regras de integração: **ponto médio, trapézios e Simpson 1/3**, observando suas fórmulas, características e ordens de convergência.

Também foram estudadas a comparação dos métodos, a visualização dos erros em gráficos log-log, a estimativa de erro por Richardson e a integração diretamente a partir de dados tabelados.

Na parte computacional, foi utilizada a linguagem **Python**, com bibliotecas como NumPy, Matplotlib e SciPy, para implementar os métodos, realizar aproximações e analisar os resultados.

## 02. 🎯 Objetivos de aprendizagem

- 📌 Compreender a integral definida como uma acumulação de valores e área com sinal;
- 📐 Entender a divisão do intervalo de integração em subintervalos;
- 🧮 Aplicar a regra do ponto médio;
- 📊 Aplicar a regra dos trapézios;
- 🔍 Compreender e implementar a regra de Simpson 1/3;
- ♻️ Comparar as ordens de convergência dos métodos;
- 📉 Calcular e interpretar erros absolutos;
- 📈 Visualizar a convergência por meio de gráficos em escala log-log;
- 🧪 Utilizar a estimativa de erro por Richardson;
- 📋 Realizar integração numérica a partir de dados tabelados;
- 💻 Implementar os métodos utilizando Python;
- 📝 Comparar aproximações numéricas com valores exatos ou de referência.

## 03. 🧩 Mapa de conteúdos

<details>
<summary><strong>📌 Fundamentos da integração numérica</strong></summary>

- Interpretação da integral definida;
- Integral como área com sinal;
- Divisão do intervalo de integração;
- Definição da largura dos subintervalos;
- Construção dos pontos da malha;
- Relação entre refinamento da malha e precisão.

</details>

<details>
<summary><strong>🟦 Regra do ponto médio</strong></summary>

- Aproximação da integral por retângulos;
- Cálculo dos pontos médios;
- Construção da fórmula composta;
- Implementação em Python;
- Análise do erro global;
- Ordem de convergência O(h²).

</details>

<details>
<summary><strong>📐 Regra dos trapézios</strong></summary>

- Aproximação da curva por segmentos de reta;
- Construção de trapézios;
- Cálculo das áreas individuais;
- Fórmula composta dos trapézios;
- Implementação em Python;
- Influência da curvatura da função;
- Ordem de convergência O(h²).

</details>

<details>
<summary><strong>🧮 Regra de Simpson 1/3</strong></summary>

- Aproximação da curva por parábolas;
- Utilização de três pontos consecutivos;
- Necessidade de um número par de subintervalos;
- Construção da fórmula composta;
- Padrão de pesos 1, 4, 2, 4, ..., 2, 4, 1;
- Exatidão para polinômios de até terceiro grau;
- Implementação em Python;
- Ordem de convergência O(h⁴).

</details>

<details>
<summary><strong>📊 Comparação e convergência dos métodos</strong></summary>

- Comparação entre ponto médio, trapézios e Simpson;
- Utilização da função e^(−x²);
- Cálculo de um valor de referência com SciPy;
- Avaliação para diferentes quantidades de subintervalos;
- Construção de tabelas de erros absolutos;
- Visualização dos resultados em escala log-log;
- Comparação das ordens teóricas de convergência.

</details>

<details>
<summary><strong>♻️ Estimativa de erro por Richardson</strong></summary>

- Comparação entre malhas com n e 2n subintervalos;
- Relação entre erro e ordem de convergência;
- Estimativa do erro da malha mais fina;
- Aplicação para ponto médio, trapézios e Simpson;
- Comparação entre erros estimados e reais.

</details>

<details>
<summary><strong>📋 Integração com exemplos e dados tabelados</strong></summary>

- Integração de polinômios com resultado conhecido;
- Comparação entre aproximações e valores exatos;
- Integração de dados experimentais;
- Aplicação da regra dos trapézios;
- Interpretação física do deslocamento a partir da velocidade;
- Cuidados com unidades, arredondamento e ruído experimental.

</details>

<details>
<summary><strong>🧪 Atividade prática: comparação de funções senoidais</strong></summary>

- Utilização de duas funções senoidais distintas;
- Cálculo manual das integrais exatas;
- Aplicação das três regras de integração;
- Comparação para n = 2, 4, 8 e 16;
- Construção de tabelas de erros absolutos;
- Gráficos de convergência em escala log-log;
- Comparação com as ordens teóricas;
- Identificação do método mais eficiente nos exemplos.

</details>

## 04. 💻 Laboratório prático

A parte prática envolveu a implementação dos métodos de integração numérica utilizando Python.

Foram utilizadas bibliotecas como **NumPy**, **Matplotlib** e **SciPy** para realizar cálculos, organizar resultados e construir visualizações gráficas.

Inicialmente, foram implementadas três funções principais:

- `ponto_medio`: aproximação utilizando retângulos;
- `trapezios`: aproximação utilizando trapézios;
- `simpson`: aproximação utilizando parábolas.

Para comparar os métodos, foi utilizada a função:

**f(x) = e^(−x²)**

No intervalo [0,1], com valor de referência aproximado de 0,746824132812, foram avaliados diferentes números de subintervalos.

Também foram construídos gráficos de convergência em escala log-log, permitindo observar a redução dos erros conforme a malha é refinada.

Na sequência, foi implementada a estimativa de erro por Richardson, comparando resultados obtidos com n e 2n subintervalos.

Outro exemplo utilizou a função polinomial:

**f(x) = x³**

No intervalo [0,2], cuja integral exata é igual a 4. Esse exemplo permitiu verificar a propriedade de exatidão da regra de Simpson para polinômios de até terceiro grau.

Também foi estudada a integração a partir de dados tabelados, utilizando medições de velocidade ao longo do tempo para estimar o deslocamento de um objeto.

Por fim, foram comparadas duas funções senoidais, com cálculo manual das integrais exatas, aplicação dos três métodos e análise dos erros absolutos para diferentes valores de n.

## 05. 📈 Resultados e análise

A comparação dos métodos permitiu observar diferenças importantes em relação à precisão e à velocidade de convergência.

| Método | Aproximação | Ordem teórica |
|:---|:---|:---:|
| Ponto médio | Retângulos | O(h²) |
| Trapézios | Trapézios | O(h²) |
| Simpson 1/3 | Parábolas | O(h⁴) |

Nos exemplos estudados, Simpson apresentou os menores erros absolutos, seguido pelo ponto médio e pela regra dos trapézios.

A análise também demonstrou que, ao dobrar o número de subintervalos, o erro tende a diminuir aproximadamente quatro vezes para ponto médio e trapézios, e dezesseis vezes para Simpson, quando as condições de convergência são satisfeitas.

Na atividade com funções senoidais, os resultados confirmaram esse comportamento, demonstrando a maior precisão da regra de Simpson nos casos avaliados.

## 06. 🚀 Notebook da aula

O desenvolvimento foi realizado no **Google Colab**, reunindo as explicações teóricas, as expressões matemáticas, os exemplos numéricos, as implementações computacionais e as atividades práticas de integração numérica.

<div align="center">

<a href="https://colab.research.google.com/drive/16Ml9HWyF_13C7qBjhU_XjJO20k5z_-_V?usp=sharing">
<img src="https://img.shields.io/badge/GOOGLE%20COLAB-ABRIR%20NOTEBOOK-0F766E?style=for-the-badge&logo=googlecolab&logoColor=white"/>
</a>

</div>

## 07. 📄 Relatório

O relatório reúne os conteúdos teóricos estudados, as fórmulas das três regras de integração, os exemplos resolvidos, as comparações de erros, a estimativa por Richardson e a resolução da atividade guiada com funções senoidais.

<div align="center">

<a href="./integracao_numerica.pdf">
<img src="https://img.shields.io/badge/📄%20ABRIR-RELAT%C3%93RIO%20DA%20AULA-0F766E?style=for-the-badge"/>
</a>

</div>

## 08. 🧭 Percurso da aula

O conteúdo foi desenvolvido em uma sequência que parte dos fundamentos da integral definida e chega à comparação prática dos métodos de integração numérica.

| Etapa | Conteúdo desenvolvido |
|:---:|---|
| 01 | Integral definida e interpretação geométrica |
| 02 | Divisão do intervalo de integração |
| 03 | Regra do ponto médio |
| 04 | Regra dos trapézios |
| 05 | Regra de Simpson 1/3 |
| 06 | Comparação das três regras |
| 07 | Comparação dos erros e convergência |
| 08 | Visualização em escala log-log |
| 09 | Estimativa de erro por Richardson |
| 10 | Exemplo com integral conhecida |
| 11 | Integração a partir de dados tabelados |
| 12 | Cuidados práticos |
| 13 | Atividade com funções senoidais |
| 14 | Conclusão e análise dos resultados |

Ao final, foi possível relacionar os conceitos matemáticos com suas implementações computacionais, compreendendo como cada método aproxima uma integral definida e como os erros permitem avaliar a qualidade dos resultados.

## 09. 🗃️ Arquivos e materiais

| Arquivo | Descrição |
|---|---|
| `README.md` | Apresentação e organização da aula |
| `integracao_numerica.pdf` | Relatório com os conceitos estudados, exemplos e atividade prática |
| Google Colab | Notebook com explicações, cálculos, gráficos e implementações dos métodos |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:042F2E,50:0F766E,100:A7F3D0&height=3&section=footer&width=100%"/>

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=3000&pause=1200&color=5EEAD4&center=true&vCenter=true&width=550&lines=C%C3%81LCULO+NUM%C3%89RICO;INTEGRA%C3%87%C3%83O+NUM%C3%89RICA;APRENDIZADO+CONT%C3%8DNUO+%7C+UNIFESP"/>

**Integração Numérica**

*Victoria Barbosa · Turma NB*

<br>

<a href="https://github.com/VictoriaBarbosa26/calculo-numerico">
<img src="https://img.shields.io/badge/GITHUB-REPOSIT%C3%93RIO-0F766E?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:042F2E,50:0F766E,100:A7F3D0&height=100&section=footer&reversal=false"/>

</div>

