# Atividade Prática — Método de Gauss-Seidel

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_gauss/atividade_gauss.ipynb)

---

## 🎯 Objetivo

Aplicar o **método iterativo de Gauss-Seidel** na resolução de um sistema linear $3 \times 3$, verificando teoricamente a garantia de convergência pelo **critério das linhas** (dominância diagonal estrita), executando manualmente as três primeiras iterações e validando numericamente a convergência e o decaimento do erro em Python.

---

## 🧮 Questões 1 a 4 — Formulação, Convergência e Iterações Manuais

### Questão 1 — Sistema Linear ($A\mathbf{x} = \mathbf{b}$)

$$
\begin{bmatrix}
10 & -1 & 2 \\
-1 & 11 & -1 \\
2 & -1 & 10
\end{bmatrix}
\begin{bmatrix}
x \\
y \\
z
\end{bmatrix}
=
\begin{bmatrix}
6 \\
22 \\
-10
\end{bmatrix}
$$

### Questão 2 — Critério de Convergência (Critério das Linhas)
A matriz $A$ é **estritamente diagonalmente dominante por linhas** ($|a_{ii}| > \sum_{j \neq i} |a_{ij}|$):
- **Linha 1:** $|10| > |-1| + |2| \implies 10 > 3$ ✓
- **Linha 2:** $|11| > |-1| + |-1| \implies 11 > 2$ ✓
- **Linha 3:** $|10| > |2| + |-1| \implies 10 > 3$ ✓

Essa é uma condição suficiente que garante a convergência do método de Gauss-Seidel para a solução exata $\mathbf{x}^* = (1,\ 2,\ -1)$ independentemente da aproximação inicial $\mathbf{x}^{(0)}$.

### Questões 3 e 4 — Equações Iterativas e Primeiras Iterações
Partindo de $\mathbf{x}^{(0)} = (0,\ 0,\ 0)$ e reutilizando imediatamente os valores recém-atualizados dentro da mesma iteração $k$:

$$
x^{(k)} = \frac{6 + y^{(k-1)} - 2z^{(k-1)}}{10}, \qquad
y^{(k)} = \frac{22 + x^{(k)} + z^{(k-1)}}{11}, \qquad
z^{(k)} = \frac{-10 - 2x^{(k)} + y^{(k)}}{10}
$$

As três primeiras iterações foram calculadas manualmente (ver seção **Resolução Manuscrita** abaixo).

---

## 📌 Questão 5 — Convergência e Solução Computacional

- **Tolerância ($\epsilon$):** $10^{-5}$
- **Critério de parada:** $\lVert \mathbf{x}^{(k)} - \mathbf{x}^{(k-1)} \rVert_\infty < \epsilon$
- **Número de iterações realizadas:** 6
- **Solução aproximada obtida:**
  - $x \approx 1.00000003$
  - $y \approx 1.99999998$
  - $z \approx -1.00000001$

---

## 📊 Questão 6 — Tabela de Iterações

| $k$ | $x^{(k)}$ | $y^{(k)}$ | $z^{(k)}$ | $\lVert \mathbf{x}^{(k)} - \mathbf{x}^{(k-1)} \rVert_\infty$ |
| :-: | :---: | :---: | :---: | :---: |
| **0** | 0.00000000 | 0.00000000 | 0.00000000 | — |
| **1** | 0.60000000 | 2.05454545 | -0.91454545 | 2.05454545 |
| **2** | 0.98836364 | 2.00671074 | -0.99700165 | 0.38836364 |
| **3** | 1.00007140 | 2.00027907 | -0.99998637 | 0.01170777 |
| **4** | 1.00002518 | 2.00000353 | -1.00000468 | 0.00027554 |
| **5** | 1.00000129 | 1.99999969 | -1.00000029 | 0.00002389 |
| **6** | 1.00000003 | 1.99999998 | -1.00000001 | 0.00000126 |

---

## 📈 Questão 7 — Gráficos de Convergência

![Gráficos de Convergência](graph.png)

---

<details>
<summary>📝 <b>Resolução Manuscrita — Questões 1 a 4 (Fotos)</b></summary>
<br>

<p align="center">
  <img src="1.jpeg" alt="Resolução Página 1" width="48%">
  <img src="2.jpeg" alt="Resolução Página 2" width="48%">
</p>

</details>

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`atividade_gauss.ipynb`](atividade_gauss.ipynb) | Notebook com a implementação do método de Gauss-Seidel, tabela de iterações e geração dos gráficos |
| [`graph.png`](graph.png) | Gráficos de evolução das incógnitas e do erro $\lVert \mathbf{x}^{(k)} - \mathbf{x}^{(k-1)} \rVert_\infty$ em escala logarítmica |
| [`1.jpeg`](1.jpeg) | Resolução manuscrita — Questões 1, 2 e 3 |
| [`2.jpeg`](2.jpeg) | Resolução manuscrita — Questão 4 (iterações manuais $k = 1, 2, 3$) |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy pandas matplotlib
jupyter notebook atividade_gauss.ipynb
```
