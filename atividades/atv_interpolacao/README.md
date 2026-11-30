# Atividade Explanatória — Interpolação Polinomial

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  
> • Lorenzo Faria Girardi — RA: 188195  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_interpolacao/Atividade_Explanatoria_Interpolacao_Polinomial.ipynb)

---

## 🎯 Objetivo

Compreender, construir e analisar criticamente a **interpolação polinomial** por meio de experimentos guiados em Python e ferramentas externas, abordando:
- distinção entre **interpolação** e **extrapolação**;
- unicidade do polinômio interpolador de grau no máximo $m - 1$ para $m$ nós distintos ($P(x_i) = y_i$);
- interpretação de resíduos de ponto flutuante nos coeficientes numéricos;
- sensibilidade global a perturbações em um único dado;
- **Fenômeno de Runge** em polinômios de grau elevado com nós equiespaçados;
- contraste conceitual entre **interpolação** e **regressão**.

---

## 📊 Etapas e Principais Resultados

### 1. Conjunto A — Construção, Conferência e Extrapolação
Dados os nós $\{(-2,\,9),\ (-1,\,4),\ (0,\,1),\ (1,\,0)\}$, o ajuste via `numpy.polynomial.Polynomial.fit` retornou:

$$
P(x) = 1{,}0 - 2{,}0x + 1{,}0x^2 + (7{,}44 \times 10^{-16})x^3 \approx x^2 - 2x + 1
$$

- O coeficiente de $x^3$ ($\sim 10^{-16}$) corresponde a zero na precisão de máquina; o polinômio real tem **grau 2**.
- A verificação nos nós confirmou $|y_i - P(x_i)| \le 5{,}33 \times 10^{-15}$.

| $x$ consultado | Estimativa $P(x)$ | Classificação |
| :---: | :---: | :---: |
| $-1{,}5$ | `6.250000` | Interpolação |
| $-0{,}5$ | `2.250000` | Interpolação |
| $0{,}5$ | `0.250000` | Interpolação |
| $0{,}9$ | `0.010000` | Interpolação |
| $2{,}0$ | `1.000000` | **Extrapolação** |

### 2. Comparação de Ferramentas
Os mesmos pontos foram testados no **GeoGebra** (`Polinômio(...)`) e no **WolframAlpha** (`interpolate ...`). Ambas as ferramentas concordaram exatamente com o Python, simplificando o resíduo cúbico para $y = x^2 - 2x + 1$ ($P(-1{,}5) = 6{,}25$ e $P(0{,}5) = 0{,}25$).

### 3. Conjunto B e Sensibilidade a Alterações
Para as medições $\{(0;\, 1{,}2),\ (1;\, 2{,}0),\ (2;\, 2{,}7),\ (3;\, 4{,}1)\}$:
- Polinômio original: $P_B(x) = 1{,}2 + 1{,}1167x - 0{,}45x^2 + 0{,}1333x^3$, com $P_B(1{,}5) = 2{,}3125$.
- Ao perturbar **somente** $y(2)$ em $+0{,}5$, a estimativa em $x = 1{,}5$ saltou para **$2{,}59375$** e **toda a curva foi alterada**, evidenciando o acoplamento global da interpolação polinomial.

### 4. Fenômeno de Runge e Interpolação vs. Regressão
- Testando $f(x) = \frac{1}{1 + 25x^2}$ em $[-1, 1]$ com $n \in \{5, 9, 15\}$ nós equiespaçados, observou-se o **Fenômeno de Runge**: oscilações cada vez mais severas próximo às extremidades ao aumentar o grau do polinômio.
- Em cenários com muitos pontos, recomenda-se interpolação por partes (**Splines Cúbicas**); na presença de ruído de medição, a **regressão** (ajuste de curvas) é preferível por não forçar a curva a reproduzir erros experimentais.

---

## 💡 Principais Conclusões

1. Passar exatamente pelos nós não garante boa aproximação entre os pontos nem validade fora do intervalo (**extrapolação**).
2. A interpolação polinomial global é altamente sensível a ruído e a alterações pontuais em medições.
3. Aumentar o número de nós equiespaçados pode piorar drasticamente a aproximação nas bordas devido ao **Fenômeno de Runge**.

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`Atividade_Explanatoria_Interpolacao_Polinomial.ipynb`](Atividade_Explanatoria_Interpolacao_Polinomial.ipynb) | Notebook guiado completo com códigos, gráficos, tabelas, comparações e síntese do grupo |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy matplotlib
jupyter notebook Atividade_Explanatoria_Interpolacao_Polinomial.ipynb
```
