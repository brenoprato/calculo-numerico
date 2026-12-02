# Cálculo Numérico — Repositório do Breno (UNIFESP SJC)

Repositório pessoal de **Breno Porto Pinheiro do Prado** (RA: `185196`) dedicado à Unidade Curricular de **Cálculo Numérico**, cursada na **Universidade Federal de São Paulo (UNIFESP) — Campus São José dos Campos (ICT)**, sob orientação da **Profª. Raquel J. Lobosco**.

> **Nota sobre autoria:** As atividades práticas e investigativas em [`atividades/`](atividades/) foram desenvolvidas em dupla com **Guilherme Bento Ramos** (RA: `185226`) — e, em duas entregas, também com **Lorenzo Faria Girardi** (RA: `188195`), conforme registrado em cada notebook.
---

## Estrutura do Repositório

```text
calculo-numerico/
├── README.md                  # Visão geral e navegação do repositório
├── atividades/                # Atividades práticas e investigativas entregues na disciplina
│   ├── README.md
│   ├── atv_1/                 # Erros numéricos, precisão e Hagen–Poiseuille
│   ├── atv_2/                 # Estabilidade numérica e overflow (Couette / FTCS)
│   ├── atv_3/                 # Zeros de funções: Bisseção, Newton e Secante (+ GIFs)
│   ├── atv_5/                 # Sistemas lineares e Eliminação de Gauss
│   ├── atv_gauss/             # Método iterativo de Gauss-Seidel
│   ├── atv_interpolacao/      # Atividade explanatória de Interpolação Polinomial
│   └── atc_interpolacao_erros/# Tarefa investigativa de erros em Interpolação e Splines
├── aulas/                     # Notebooks das aulas com os exercícios de final de aula resolvidos
│   └── README.md
├── literatura/                # Minha Literatura Matemática + PDF da obra em português
│   ├── README.md
│   ├── minha_literatura_matematica.md
│   └── Poemas_Completos_Alvaro_de_Campos_Fernando_Pessoa.pdf
└── materiais/                 # Materiais de apoio para estudo e consultas rápidas
    ├── README.md
    └── stencil_python_breno_CN.pdf
```

---

## Navegação Rápida

| Pasta | Conteúdo |
| :--- | :--- |
| [atividades/](atividades/README.md) | Todas as 7 atividades avaliativas da disciplina, cada uma com notebook executável (link direto para o Google Colab), enunciado/anexos e `README.md` detalhado. |
| [aulas/](aulas/README.md) | Notebooks das aulas da disciplina com todos os exercícios de final de aula resolvidos e executados em Python. |
| [literatura/](literatura/README.md) | Atividade individual [minha_literatura_matematica.md](literatura/minha_literatura_matematica.md) (sobre *"O Binómio de Newton"*, de Fernando Pessoa / Álvaro de Campos) acompanhada do livro completo em português ([PDF](literatura/Poemas_Completos_Alvaro_de_Campos_Fernando_Pessoa.pdf), domínio público). |
| [materiais/](materiais/README.md) | Guia rápido ([stencil_python_breno_CN.pdf](materiais/stencil_python_breno_CN.pdf)) com comandos de Python, NumPy e Matplotlib para Cálculo Numérico. |

---

## Como Executar os Notebooks

Os notebooks podem ser abertos diretamente no **Google Colab** (pelos badges em cada `README.md`) ou executados localmente com Python 3:

```bash
pip install numpy pandas matplotlib scipy pillow imageio jupyter
jupyter notebook
```
