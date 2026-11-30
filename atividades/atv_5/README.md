# Atividade Prática V — Sistemas Lineares e Eliminação de Gauss

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_5/resolucao.ipynb)

---

## 🎯 Objetivo

Consolidar a representação matricial de sistemas lineares ($A\mathbf{x} = \mathbf{b}$), a classificação quanto ao número de soluções pelo **Teorema de Rouché–Capelli**, a resolução manual e computacional pelo método direto da **Eliminação de Gauss sem pivoteamento** (com substituição regressiva) e sua aplicação em um **modelo de balanço térmico**.

---

## 📚 Estrutura da Atividade e Principais Resultados

### Parte 1 — Conceitos e Resolução Manual
- **Exercício 1 (Forma Matricial):** escrita de dois sistemas lineares ($2 \times 2$ e $3 \times 3$) na forma $A\mathbf{x} = \mathbf{b}$, identificando matriz de coeficientes, vetor de incógnitas e vetor independente.
- **Exercício 2 (Eliminação de Gauss Manual):** escalonamento passo a passo da matriz aumentada $[A|\mathbf{b}]$ e substituição regressiva para o sistema:

$$
\begin{cases}
2x + y - z = 8 \\
-3x - y + 2z = -11 \\
-2x + y + 2z = -3
\end{cases}
\implies (x,\ y,\ z) = (2,\ 3,\ -1)
$$

### Parte 2 — Propriedades e Interpretação (Exercício 3)
Classificação de três sistemas $2 \times 2$ via redução da matriz aumentada e validação em Python com `np.linalg.matrix_rank`:

| Sistema | $\text{posto}(A)$ | $\text{posto}(A \mid \mathbf{b})$ | Classificação | Interpretação Geométrica |
| :--- | :---: | :---: | :---: | :--- |
| a) $x + y = 3$, $2x + 2y = 6$ | 1 | 1 | **SPI** (infinitas soluções) | Retas coincidentes: $(x,\, 3 - x)$ |
| b) $x + y = 3$, $2x + 2y = 7$ | 1 | 2 | **SI** (nenhuma solução) | Retas paralelas distintas |
| c) $x + y = 3$, $2x - y = 0$ | 2 | 2 | **SPD** (solução única) | Retas concorrentes em $(1,\ 2)$ |

### Parte 3 — Implementação Numérica em Python (Exercício 4)
- Implementação da função `eliminacao_gauss(A, b, verbose=True)` sem pivoteamento:
  1. Monta a matriz aumentada $[A|\mathbf{b}]$;
  2. Verifica pivô nulo ou próximo de zero ($|a_{ii}| < 10^{-12}$);
  3. Zera os elementos abaixo de cada pivô exibindo as matrizes intermediárias;
  4. Resolve o sistema triangular superior por **substituição regressiva**.
- Validação com o sistema do Exercício 2 comparando o resultado com `numpy.linalg.solve` e calculando a norma do resíduo $\|A\mathbf{x} - \mathbf{b}\|_2$.

### Parte 4 — Aplicação: Modelo de Balanço Térmico (Exercício 5)
Resolução manual e computacional de uma rede térmica simplificada com três temperaturas nodais desconhecidas:

$$
\begin{bmatrix}
4 & -1 & 0 \\
-1 & 4 & -1 \\
0 & -1 & 3
\end{bmatrix}
\begin{bmatrix}
T_1 \\
T_2 \\
T_3
\end{bmatrix}
=
\begin{bmatrix}
15 \\
10 \\
10
\end{bmatrix}
$$

- **Resultado obtido (manual e em Python):** equilíbrio térmico uniforme com $T_1 = 5^\circ\text{C}$, $T_2 = 5^\circ\text{C}$ e $T_3 = 5^\circ\text{C}$.

---

## 💡 Principais Conclusões

1. A **Eliminação de Gauss** transforma o sistema em uma forma triangular superior em $\mathcal{O}(n^3)$ operações, permitindo a resolução direta por substituição regressiva em $\mathcal{O}(n^2)$, evitando o cálculo explícito de $A^{-1}$.
2. O algoritmo implementado reproduz com exatidão a solução de `numpy.linalg.solve` dentro da precisão de máquina ($\sim 10^{-16}$).
3. A comparação entre $\text{posto}(A)$, $\text{posto}(A|\mathbf{b})$ e o número de incógnitas $n$ caracteriza integralmente a existência e unicidade de soluções.

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`calculo_numerico-atividade-5-10.pdf`](calculo_numerico-atividade-5-10.pdf) | Lista de exercícios oficial de Sistemas Lineares |
| [`resolucao.ipynb`](resolucao.ipynb) | Notebook com a resolução manual em LaTeX, implementação da Eliminação de Gauss e validação com NumPy |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy
jupyter notebook resolucao.ipynb
```
