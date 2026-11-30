# Atividade Prática II — Estabilidade Numérica e Overflow em CFD

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_2/resolucao.ipynb)

---

## 🎯 Objetivo

Investigar a relação entre **estabilidade numérica**, **refinamento de malha**, **passo de tempo ($\Delta t$)** e **overflow em ponto flutuante (`float32` e `float64`)** em uma simulação simplificada de Dinâmica dos Fluidos Computacional (CFD) para o **escoamento de Couette transiente** entre placas paralelas.

---

## 🧮 Modelo Físico e Discretização

Considera-se um fluido newtoniano incompressível entre duas placas paralelas separadas por $H = 0{,}01\text{ m}$, com viscosidade cinemática $\nu = 10^{-4}\text{ m}^2/\text{s}$, inicialmente em repouso ($u(y,0) = 0$). Para $t > 0$, a placa inferior ($y = 0$) move-se a velocidade constante $U = 1{,}0\text{ m/s}$ enquanto a placa superior ($y = H$) permanece fixa ($u(H,t) = 0$).

A equação governante de difusão unidimensional de momento é:

$$
\frac{\partial u}{\partial t} = \nu \frac{\partial^2 u}{\partial y^2}
$$

Discretizando pelo esquema explícito **FTCS** (Euler explícito no tempo e diferenças finitas centrais no espaço):

$$
u_i^{n+1} = u_i^n + r\left(u_{i+1}^n - 2u_i^n + u_{i-1}^n\right), \qquad r = \frac{\nu \Delta t}{\Delta y^2}
$$

A condição de estabilidade do método exige:

$$
r \le \frac{1}{2} \implies \Delta t \le \Delta t_{\max} = \frac{\Delta y^2}{2\nu}
$$

---

## 📊 Principais Resultados

### 1. Verificação Teórica e Detecção de Overflow ($N = 21$ pontos)

Para $N = 21$ pontos, tem-se $\Delta y = 5{,}0 \times 10^{-4}\text{ m}$ e $\Delta t_{\max} = 1{,}25 \times 10^{-3}\text{ s}$ ($0{,}00125\text{ s}$). Os quatro cenários foram executados com captura estrita de exceções via `np.errstate(over="raise", invalid="raise")`:

| Tipo Numérico | Passo $\Delta t$ (s) | Parâmetro $r$ | Classificação Teórica | Overflow? | Passo da Falha | Tempo até a Falha / Fim | Velocidade Máx. Final |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `float32` | 0,001 | 0,4 | Estável ($r \le 0{,}5$) | Não | — (Concluído) | 2,000 s | $1{,}0000 \times 10^{0}\text{ m/s}$ |
| `float32` | 0,002 | 0,8 | Instável ($r > 0{,}5$) | **Sim** | **121** | 0,2420 s | $1{,}6659 \times 10^{38}\text{ m/s}$ |
| `float64` | 0,001 | 0,4 | Estável ($r \le 0{,}5$) | Não | — (Concluído) | 2,000 s | $1{,}0000 \times 10^{0}\text{ m/s}$ |
| `float64` | 0,002 | 0,8 | Instável ($r > 0{,}5$) | **Sim** | **917** | 1,8340 s | $4{,}7434 \times 10^{307}\text{ m/s}$ |

### 2. Impacto do Refinamento de Malha ($N = 41$ pontos)

Ao dobrar a resolução espacial ($\Delta y = 2{,}5 \times 10^{-4}\text{ m}$), o passo de tempo crítico cai por um fator de **4** ($\Delta t_{\max} = 3{,}125 \times 10^{-4}\text{ s}$):

| Configuração ($N = 41$, `float32`) | Parâmetro $r$ | Resultado |
| :--- | :---: | :--- |
| $\Delta t = 0{,}001\text{ s}$ | $1{,}60 > 0{,}5$ | **Overflow no passo 56** ($t = 0{,}0560\text{ s}$) |
| $\Delta t = 0{,}0002\text{ s}$ | $0{,}32 \le 0{,}5$ | **Estável** (10.000 passos concluídos, $t = 2{,}000\text{ s}$) |

### 3. Convergência para o Regime Estacionário

Comparação da simulação estável ($N = 21$, $\Delta t = 0{,}001\text{ s}$, `float64`) com o perfil analítico estacionário $u_{\text{est}}(y) = U\left(1 - \frac{y}{H}\right)$, usando $E_\infty(t) = \max_i |u_i(t) - u_{\text{est}}(y_i)|$ (escala característica de difusão $\tau_{\text{dif}} = \frac{H^2}{\pi^2\nu} \approx 0{,}1013\text{ s}$):

| Tempo $t$ (s) | $E_\infty(t)$ (m/s) | Regime |
| :---: | :---: | :--- |
| 0,01 | $6{,}70 \times 10^{-1}$ | Transiente inicial |
| 0,10 | $2{,}36 \times 10^{-1}$ | Transiente inicial |
| 0,50 | $4{,}50 \times 10^{-3}$ | Transiente tardio |
| 1,00 | $3{,}19 \times 10^{-5}$ | Regime estacionário estabelecido |
| 2,00 | $1{,}61 \times 10^{-9}$ | Regime estacionário estabelecido |
| 3,00 | $8{,}08 \times 10^{-14}$ | Regime estacionário (precisão de máquina) |

---

## 💡 Principais Conclusões

1. **Instabilidade numérica $\neq$ Overflow:** a instabilidade é uma falha matemática do esquema discretizado; o overflow é apenas o limite posterior da aritmética de ponto flutuante. Pelo Princípio do Máximo ($0 \le u(y,t) \le 1{,}0\text{ m/s}$), a solução perde significado físico assim que $\max |u| > 1{,}0\text{ m/s}$, muito antes do overflow.
2. **Trocar `float32` por `float64` não resolve a instabilidade:** apenas posterga a falha (do passo 121 para o passo 917) devido ao maior limite representável ($\approx 1{,}80 \times 10^{308}$ contra $\approx 3{,}40 \times 10^{38}$).
3. **Dependência quadrática no refinamento:** reduzir $\Delta y$ pela metade exige dividir $\Delta t_{\max}$ por $4$, pois $\Delta t_{\max} \propto \Delta y^2$.
4. **Causa-raiz corrigida:** a única medida que estabilizou efetivamente a simulação foi escolher $\Delta t \le \Delta t_{\max}$ ($r \le 0{,}5$).

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`atividade-pratica-2.pdf`](atividade-pratica-2.pdf) | Enunciado oficial da Atividade Prática II |
| [`resolucao.ipynb`](resolucao.ipynb) | Notebook completo com fundamentação teórica, simulações, tabelas, gráficos e conclusões |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy pandas matplotlib
jupyter notebook resolucao.ipynb
```
