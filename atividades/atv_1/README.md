# Atividade Prática I — Erros Numéricos, Precisão e Escoamento em Micro/Nanoescala

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Integrantes:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/atividades/atv_1/resolucao.ipynb)

---

## 🎯 Objetivo

Investigar na prática os conceitos fundamentais de **erros numéricos** (absoluto, relativo e percentual), **truncamento vs. arredondamento**, **propagação de incertezas**, **precisão de ponto flutuante (`float32` vs. `float64`)** e **cancelamento catastrófico**, aplicando-os a medições de pressão arterial e ao escoamento laminar governado pela equação de **Hagen–Poiseuille**.

$$
E_a = |x - \tilde{x}|, \qquad E_r = \frac{|x - \tilde{x}|}{|x|}, \qquad E_{\%} = 100 \cdot E_r
$$

---

## 📚 Estrutura da Atividade

### Parte A — Truncamento e Arredondamento
- Comparação entre truncamento e arredondamento para $x_1 = 3{,}14159265$, $x_2 = 98{,}76543$ e $x_3 = 0{,}00498765$, variando $n \in \{0, 1, 2, 3, 4\}$ casas decimais.
- Gráficos em escala logarítmica de $E_a(n)$ confirmando que **o arredondamento sempre produz erro menor ou igual ao truncamento** (limitado a $0{,}5 \times 10^{-n}$, contra $10^{-n}$ no truncamento).

### Parte B — Medidas de Pressão Arterial
- Análise de 10 medições consecutivas de pressão arterial sistólica (em mmHg), comparando os dados **originais**, **arredondados para inteiros** e **truncados para inteiros**.

| Série | Média (mmHg) | Mínimo (mmHg) | Máximo (mmHg) | Amplitude (mmHg) | Desvio-padrão (mmHg) | $E_a$ da Média | $E_{\%}$ da Média |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Originais** | 121,12 | 119,8 | 122,4 | 2,6 | 0,8337 | — | — |
| **2. Arredondados** | 121,10 | 120 | 122 | 2,0 | 0,8756 | 0,02 | 0,0165% |
| **3. Truncados** | 120,70 | 119 | 122 | 3,0 | 0,9487 | 0,42 | 0,3468% |

- A discretização inteira reduz a resolução da amostra, desloca a média (com viés sistemático para baixo no truncamento) e altera a variabilidade (amplitude e desvio-padrão).

### Parte C — Vazão em Tubo de Pequeno Diâmetro
- Modelo de **Hagen–Poiseuille**:

$$
Q = \frac{\pi r^4 \Delta p}{8 \mu L}
$$

- Parâmetros nominais: $r = 0{,}80\text{ mm}$, $L = 0{,}20\text{ m}$, $\mu = 3{,}5 \times 10^{-3}\text{ Pa}\cdot\text{s}$ e $\Delta p = 1200\text{ Pa}$, resultando em $Q_{\text{ref}} \approx 2{,}7574 \times 10^{-7}\text{ m}^3/\text{s}$.
- Truncar $\mu$ para 3 casas ($0{,}003\text{ Pa}\cdot\text{s}$) gera erro de **$16{,}67\%$** na vazão; arredondar ($0{,}004\text{ Pa}\cdot\text{s}$) gera erro de **$12{,}50\%$**.
- A análise de sensibilidade para $r \in [0{,}70;\, 0{,}90]\text{ mm}$ evidencia a amplificação pela quarta potência:

$$
\frac{dQ}{Q} \approx 4\frac{dr}{r}
$$

### Parte D — Escoamento em um Nanocateter
- Modelo em nanoescala: $r = 50\text{ nm}$, $L = 10\ \mu\text{m}$, $\mu = 3{,}5 \times 10^{-3}\text{ Pa}\cdot\text{s}$ e $\Delta p = 5000\text{ Pa}$ ($Q_{\text{ref}} \approx 3{,}5062 \times 10^{-19}\text{ m}^3/\text{s}$).
- **Erro geométrico:** perturbações $\Delta r \in [0{,}1;\, 5{,}0]\text{ nm}$ são comparadas com a aproximação linear $4\Delta r/r$.
- **Precisão computacional (`float32` vs. `float64`):** diferença relativa de $1{,}49 \times 10^{-7}$ (compatível com $\varepsilon_{\text{float32}} \approx 1{,}19 \times 10^{-7}$, frente a $\varepsilon_{\text{float64}} \approx 2{,}22 \times 10^{-16}$).
- **Cancelamento catastrófico:** na comparação entre $\delta_1 = \frac{Q(r+\Delta r)-Q(r)}{Q(r)}$ e $\delta_2 = \left(1+\frac{\Delta r}{r}\right)^4 - 1$, a perda de significância torna-se evidente a partir de $\Delta r / r \le 10^{-11}$, atingindo perda total em $10^{-17}$.
- **Limitação física:** a razão superfície/volume escala como $A/V = 2/r$, fazendo efeitos viscosos e interações moleculares de parede dominarem em nanoescala — demonstrando que **precisão aritmética não implica validade física do modelo contínuo**.

---

## 🖼️ Parte E — Síntese Visual Consolidada

![Quadro Consolidado — Atividade Prática I](quadro.png)

> **Observação:** o notebook também gera dinamicamente a animação `nanocateter.gif` (40 quadros variando o raio de $45\text{ nm}$ a $55\text{ nm}$). Execute o notebook no Google Colab ou localmente para visualizá-la.

---

## 💡 Principais Conclusões

1. O **arredondamento** minimiza o erro e evita o viés sistemático introduzido pelo **truncamento**.
2. Em relações não lineares como $Q \propto r^4$, pequenas imprecisões geométricas são amplificadas aproximadamente em **4 vezes** no erro relativo.
3. Cálculos em nanoescala exigem atenção à precisão de ponto flutuante (`float64`) e à reformulação algébrica para mitigar o **cancelamento catastrófico**.
4. Alta precisão numérica na aritmética computacional não substitui a verificação da **validade física** das hipóteses do modelo.

---

## 📁 Arquivos da Pasta

| Arquivo | Descrição |
| :--- | :--- |
| [`atividade-pratica-1.pdf`](atividade-pratica-1.pdf) | Enunciado oficial da Atividade Prática I |
| [`resolucao.ipynb`](resolucao.ipynb) | Notebook completo com implementações, tabelas, gráficos, análises e geração do GIF |
| [`quadro.png`](quadro.png) | Painel visual consolidado com os principais resultados das Partes A a D |

---

## ▶️ Como Executar

Clique no botão **Open In Colab** no topo deste README ou execute localmente com Jupyter:

```bash
pip install numpy pandas matplotlib imageio
jupyter notebook resolucao.ipynb
```
