# Atividade Prática III — Zeros de Funções (Bisseção, Newton e Secante)

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  
> • Lorenzo Faria Girardi — RA: 188195  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_3/resolucao.ipynb)

---

## 🎯 Objetivo

Implementar em Python, de forma modular e com tratamento explícito de falhas, três métodos numéricos iterativos para aproximação de raízes de equações não lineares ($f(r) = 0$) — **Bisseção**, **Newton-Raphson** e **Secante** —, comparar seu desempenho em quatro funções distintas e gerar **animações didáticas em GIF** da construção geométrica de cada método.

---

## ⚙️ Metodologia e Critério de Parada

- **Tolerância padrão:** `tol = 1e-6`
- **Limite máximo de iterações:** `max_iter = 100`
- **Critério de convergência:** baseado no resíduo $|f(x)| < \text{tol}$ (um passo pequeno entre iterados, por si só, não declara convergência).
- **Tratamento de falhas:** todas as funções (`bissecao`, `newton`, `secante`) retornam um dicionário padronizado com aproximação, número de iterações, histórico completo e status, detectando:
  - ausência de mudança de sinal na bisseção ($f(a)f(b) > 0$);
  - derivada próxima de zero no método de Newton ($|f'(x_k)| < 10^{-14}$);
  - denominador próximo de zero no método da secante;
  - avaliações não finitas (`NaN`/`Inf`) e excesso de iterações.

---

## 📊 Resultados das 12 Execuções

| Função | Método | Valores Iniciais | Raiz Aproximada | $\lvert f(x) \rvert$ Final | Iterações / Resultado |
| :--- | :--- | :---: | :---: | :---: | :--- |
| $f_1(x) = x^2 - 2$ | Bisseção | $[1,\ 2]$ | `1.4142136574` | `2.687e-07` | 21 — convergiu |
| $f_1(x) = x^2 - 2$ | Newton | $1{,}5$ | `1.4142135624` | `4.511e-12` | 3 — convergiu |
| $f_1(x) = x^2 - 2$ | Secante | $(1,\ 2)$ | `1.4142135621` | `8.931e-10` | 5 — convergiu |
| $f_2(x) = x^3 - x - 2$ | Bisseção | $[1,\ 2]$ | `1.5213797092` | `1.450e-08` | 22 — convergiu |
| $f_2(x) = x^3 - x - 2$ | Newton | $1{,}5$ | `1.5213798060` | `5.894e-07` | 2 — convergiu |
| $f_2(x) = x^3 - x - 2$ | Secante | $(1,\ 2)$ | `1.5213797080` | `7.015e-09` | 6 — convergiu |
| $f_3(x) = e^{-x} - x$ | Bisseção | $[0,\ 1]$ | `0.5671434402` | `2.348e-07` | 20 — convergiu |
| $f_3(x) = e^{-x} - x$ | Newton | $0{,}5$ | `0.5671431650` | `1.965e-07` | 2 — convergiu |
| $f_3(x) = e^{-x} - x$ | Secante | $(0,\ 1)$ | `0.5671433066` | `2.538e-08` | 4 — convergiu |
| $f_4(x) = x^3 - 2x + 2$ | Bisseção | $[-2,\ -1]$ | `-1.7692923546` | `2.551e-09` | 21 — convergiu |
| $f_4(x) = x^3 - 2x + 2$ | Newton | $-2{,}0$ | `-1.7692923542` | `5.054e-13` | 4 — convergiu |
| $f_4(x) = x^3 - 2x + 2$ | Secante | $(-2,\ -1)$ | `-1.7692922786` | `5.594e-07` | 6 — convergiu |

---

## 🎞️ Animações Didáticas

### Bisseção em $f_1(x) = x^2 - 2$
Mostra a redução sucessiva do intervalo $[a, b]$ contendo a raiz $\sqrt{2}$ a cada iteração:

![Animação Bisseção em f1](animacao_bissecao_f1.gif)

### Newton em $f_2(x) = x^3 - x - 2$
Mostra a construção das retas tangentes à curva a partir de $x_0 = 1{,}5$ até a interseção com $y = 0$:

![Animação Newton em f2](animacao_newton_f2.gif)

### Secante em $f_3(x) = e^{-x} - x$
Mostra as retas secantes traçadas pelos dois iterados anteriores sem a necessidade de calcular $f'(x)$:

![Animação Secante em f3](animacao_secante_f3.gif)

---

## 💡 Análise Comparativa

- **Bisseção:** método mais previsível e robusto (garantido pelo Teorema de Bolzano quando $f(a)f(b) < 0$), mas com convergência linear mais lenta (20 a 22 iterações).
- **Newton-Raphson:** apresentou a convergência mais rápida (2 a 4 iterações) graças à convergência quadrática local, porém exige o cálculo analítico da derivada e uma boa aproximação inicial.
- **Secante:** atingiu convergência rápida (4 a 6 iterações) sem exigir derivada explícita, embora também possa falhar se o denominador $f(x_k) - f(x_{k-1})$ se aproximar de zero.

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`atividade_3.pdf`](atividade_3.pdf) | Enunciado oficial da Atividade Prática III |
| [`resolucao.ipynb`](resolucao.ipynb) | Notebook com a implementação dos três métodos, testes comparativos e gerador de GIFs |
| [`dashboard_mathcha.md`](dashboard_mathcha.md) | Conteúdo estruturado do dashboard entregue no Mathcha |
| [`requirements.txt`](requirements.txt) | Dependências Python para execução local e exportação dos GIFs |
| [`animacao_bissecao_f1.gif`](animacao_bissecao_f1.gif) | Animação da bisseção aplicada a $f_1(x) = x^2 - 2$ |
| [`animacao_newton_f2.gif`](animacao_newton_f2.gif) | Animação de Newton aplicada a $f_2(x) = x^3 - x - 2$ |
| [`animacao_secante_f3.gif`](animacao_secante_f3.gif) | Animação da secante aplicada a $f_3(x) = e^{-x} - x$ |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente:

```bash
pip install -r requirements.txt
jupyter notebook resolucao.ipynb
```
