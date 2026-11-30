# Tarefa Investigativa — Erros em Métodos de Interpolação

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atc_interpolacao_erros/Tarefa_Interpolacao_Erros.ipynb)

---

## 🎯 Objetivo

Comparar quantitativamente o desempenho, a estabilidade numérica e o custo computacional de diferentes métodos de interpolação (**Lagrange global** em forma baricêntrica, **Spline linear**, **Spline quadrática $C^1$** e **Spline cúbica natural**) na reconstrução do perfil de temperatura de uma barra sólida aquecida.

---

## 🌡️ Problema Físico e Perfil de Referência

Considera-se uma barra homogênea de comprimento $L = 6\text{ m}$ em regime estacionário, com condução unidimensional e geração volumétrica interna de calor:

$$
k\frac{d^2T}{dx^2} + \dot{q}^{\prime\prime\prime}(x) = 0, \qquad 0 < x < L, \qquad T(0) = 18^\circ\text{C}, \quad T(L) = 20{,}4^\circ\text{C}
$$

Como perfil analítico de referência para medição dos erros entre os sensores, adota-se:

$$
T(x) = 18 + 2{,}4\,\xi + 2{,}5\sin(\pi\xi), \qquad \xi = \frac{x}{L}
$$

Os métodos são avaliados em uma malha fina de **2001 pontos** por meio de três métricas sobre $e(x) = p(x) - T(x)$: **Erro Máximo Absoluto ($E_{\max}$)**, **MAE** e **RMSE**.

---

## 📊 Principais Resultados

### Etapa 1 — Dados Exatos com 7 Sensores Equiespaçados

| Método | Erro Máximo $E_{\max}$ (°C) | MAE (°C) | RMSE (°C) |
| :--- | :---: | :---: | :---: |
| **Lagrange global (baricêntrico)** | `0.000085` | `0.000019` | `0.000033` |
| **Spline cúbica natural** | `0.000506` | `0.000184` | `0.000239` |
| **Spline quadrática ($C^1$, $c_0 = 0$)** | `0.023927` | `0.014950` | `0.016466` |
| **Spline linear** | `0.082294` | `0.036510` | `0.043967` |

### Etapa 2 — Lagrange Global: Nós Equiespaçados vs. Chebyshev-Lobatto

Distribuição dos nós de Chebyshev-Lobatto em $[a, b]$:

$$
x_k = \frac{a+b}{2} + \frac{b-a}{2}\cos\left(\frac{k\pi}{N-1}\right), \qquad k = 0, \ldots, N-1
$$

| $N$ | Distribuição | Erro Máximo $E_{\max}$ (°C) | RMSE (°C) |
| :---: | :--- | :---: | :---: |
| 5 | Equiespaçados | `4.530e-03` | `2.160e-03` |
| 5 | Chebyshev-Lobatto | `2.327e-03` | `1.533e-03` |
| 9 | Equiespaçados | `1.044e-06` | `3.438e-07` |
| 9 | Chebyshev-Lobatto | `2.168e-07` | `1.202e-07` |
| 13 | Equiespaçados | `5.913e-11` | `1.546e-11` |
| 13 | Chebyshev-Lobatto | `3.624e-12` | `1.932e-12` |
| 17 | Equiespaçados | `1.990e-12` | `2.445e-13` |
| 17 | Chebyshev-Lobatto | **`1.066e-14`** | **`3.739e-15`** |

### Etapa 3 — Escalabilidade, Estabilidade e Custo ($N = 4$ a $40$)
- **Lagrange equiespaçado:** sofre o **Fenômeno de Runge** a partir de $N \approx 15$, com explosão exponencial do erro nas extremidades.
- **Lagrange com nós de Chebyshev:** mantém estabilidade total e converge rapidamente até o limite de precisão de máquina ($\sim 10^{-14}$).
- **Spline cúbica natural:** inerentemente estável para qualquer $N$, sem oscilações globais, com decaimento polinomial do erro.
- **Custo computacional:** construção e avaliação levam frações de milissegundo nos três casos, não sendo o gargalo principal neste cenário.

---

## 🛠️ Etapa 4 — Recomendação Técnica

1. **Poucos sensores exatos ($N \le 6$):** a **Spline Cúbica Natural** oferece excelente compromisso entre suavidade física e robustez (com $N = 7$, RMSE $\approx 2{,}4 \times 10^{-4}\ ^\circ\text{C}$).
2. **Muitos sensores:** se o espaçamento for necessariamente uniforme, manter **Spline Cúbica** (evitando a divergência de Runge do Lagrange equiespaçado); se for possível escolher as posições dos sensores, **Lagrange com nós de Chebyshev** alcança precisão próxima à da máquina.
3. **Sensores com ruído:** abandonar interpolação exata (que ajusta o ruído gerando picos irreais) e migrar para **Ajuste de Curvas por Mínimos Quadrados**.
4. **Extremidades e campo real:** restringir estimativas à **interpolação** dentro de $[0, L]$ (evitando extrapolação) e empregar **validação cruzada** (*leave-one-out* nos sensores) quando o perfil real $T(x)$ for desconhecido.

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`Tarefa_Interpolacao_Erros.ipynb`](Tarefa_Interpolacao_Erros.ipynb) | Notebook investigativo completo com implementação da spline quadrática, experimentos, métricas, gráficos e recomendação técnica |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy pandas matplotlib scipy
jupyter notebook Tarefa_Interpolacao_Erros.ipynb
```
