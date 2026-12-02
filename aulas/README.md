# Aulas — Cálculo Numérico (UNIFESP SJC)

Notebooks das aulas da **Profª. Raquel J. Lobosco** com todos os **exercícios de final de aula** (e itens em aberto) resolvidos, executados em Python e documentados.

> **Nota:** Os dois notebooks standalone de atividade/tarefa do repositório da disciplina (`Atividade_Explanatoria_Interpolacao_Polinomial.ipynb` e `Tarefa_Interpolacao_Erros.ipynb`) ficam organizados em [`../atividades/`](../atividades/README.md), onde já foram entregues separadamente. A cópia duplicada `Aula_7_Introducao_Ponto_Fixo_Babilonico.ipynb` (idêntica à `Aula_5`) também foi removida para evitar redundância.

---

## Índice de Aulas

### 1. Introdução, Erros e Representação Numérica
| Notebook | Tema | Exercícios Resolvidos | Colab |
| :--- | :--- | :--- | :---: |
| [Aula_02_Calculo_Numerico_Aluno.ipynb](Aula_02_Calculo_Numerico_Aluno.ipynb) | Introdução e Erros Computacionais | Interpretação, Seções 10–12 (`calcular_erros`, tarefa de engenharia) e Anexo 1 (turbulência) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_02_Calculo_Numerico_Aluno.ipynb) |
| [aula_03_calculo_numerico_aluno.ipynb](aula_03_calculo_numerico_aluno.ipynb) | Erros e Cancelamento Catastrófico | Seções 10–12, Atividade final $(1-\cos x)/x^2$ (tabela + gráfico log) e Anexo 1 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/aula_03_calculo_numerico_aluno.ipynb) |
| [Aula_4_Base_Numerica_Calculo_Numerico.ipynb](Aula_4_Base_Numerica_Calculo_Numerico.ipynb) | Bases Numéricas e Ponto Flutuante | Atividade 2 (estimativa de dígitos), Atividade de números negativos em 8 bits (S/M, C1, C2, overflow) e fechamento | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_4_Base_Numerica_Calculo_Numerico.ipynb) |

### 2. Zeros de Funções e Métodos Iterativos
| Notebook | Tema | Exercícios Resolvidos | Colab |
| :--- | :--- | :--- | :---: |
| [Aula_5_Introducao_Ponto_Fixo_Babilonico.ipynb](Aula_5_Introducao_Ponto_Fixo_Babilonico.ipynb) | Ponto Fixo e Método Babilônico | Atividade prática final completa (itens 1–8: $\sqrt{37}$, tolerâncias, iterações lineares, gráficos de convergência, diagonal e norma) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_5_Introducao_Ponto_Fixo_Babilonico.ipynb) |
| [Aula_TVI_Bolzano_Bissecao_GeoGebra(1).ipynb](Aula_TVI_Bolzano_Bissecao_GeoGebra%281%29.ipynb) | TVI, Bolzano e Bisseção | Seção 9: $h(x)=\cos(x)-x$ em $[0,1]$, verificação de Bolzano, 4 iterações manuais, tabela para $10^{-2}/10^{-4}/10^{-8}$ e gráfico | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_TVI_Bolzano_Bissecao_GeoGebra%281%29.ipynb) |
| [Aula_8_Newton_Secantes_Calculo_Numerico.ipynb](Aula_8_Newton_Secantes_Calculo_Numerico.ipynb) | Método de Newton e Secantes | Atividade rápida de Newton (tolerâncias, $f'(0)=0$, raiz múltipla vs. simples) e Pergunta de saída | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_8_Newton_Secantes_Calculo_Numerico.ipynb) |

### 3. Sistemas Lineares (Diretos e Iterativos)
| Notebook | Tema | Exercícios Resolvidos | Colab |
| :--- | :--- | :--- | :---: |
| [Sistemas_Lineares_Gauss_LU.ipynb](Sistemas_Lineares_Gauss_LU.ipynb) | Eliminação de Gauss e Decomposição LU | Resolução passo a passo de $L\mathbf{y}=\mathbf{b}$ e $U\mathbf{x}=\mathbf{y}$, execução e conferência de resíduos | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Sistemas_Lineares_Gauss_LU.ipynb) |
| [Aula_Metodo_SOR_Calculo_Numerico.ipynb](Aula_Metodo_SOR_Calculo_Numerico.ipynb) | Método SOR (Sobre-relaxação Sucessiva) | Exercícios guiados 1–4, gráfico de convergência/iterações da Seção 10 e discussões dos Exemplos 5 e 6 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_Metodo_SOR_Calculo_Numerico.ipynb) |
| [Aula_Cholesky_Calculo_Numerico.ipynb](Aula_Cholesky_Calculo_Numerico.ipynb) | Decomposição de Cholesky | Exercício final com conferência em Python e implementação didática própria ($A=LL^T$, substituições e resíduo) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_Cholesky_Calculo_Numerico.ipynb) |

### 4. Interpolação e Integração Numérica
| Notebook | Tema | Exercícios Resolvidos | Colab |
| :--- | :--- | :--- | :---: |
| [Aula_Interpolacao_Lagrange_Calculo_Numerico(7).ipynb](Aula_Interpolacao_Lagrange_Calculo_Numerico%287%29.ipynb) | Interpolação Polinomial de Lagrange | Aula expositiva (sem exercícios pendentes) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Aula_Interpolacao_Lagrange_Calculo_Numerico%287%29.ipynb) |
| [Continuacao_Interpolacao_Calculo_Numerico(2).ipynb](Continuacao_Interpolacao_Calculo_Numerico%282%29.ipynb) | Diferenças Divididas de Newton e Splines | Análise comparativa do erro de $P_2(x)$ vs. $e^x$ em $x=0{,}25$ e $x=0{,}75$ (Passo 6) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Continuacao_Interpolacao_Calculo_Numerico%282%29.ipynb) |
| [Integracao_Numerica_Aula_Calculo_Numerico.ipynb](Integracao_Numerica_Aula_Calculo_Numerico.ipynb) | Integração Numérica (Ponto Médio, Trapézios e Simpson) | Seção 11 — Atividade guiada completa para $\sin(x)$ e $\cos(x)$, tabelas de erros/ordens empíricas e gráfico log-log | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/brenoprato/calculo-numerico/blob/main/aulas/Integracao_Numerica_Aula_Calculo_Numerico.ipynb) |
