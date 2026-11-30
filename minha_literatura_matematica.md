# Minha Literatura Matemática — *"A la divina proporción"*, de Rafael Alberti

> **Disciplina:** Cálculo Numérico — UNIFESP SJC  
> **Docente:** Profª. Raquel J. Lobosco  
> **Literatura escolhida pela dupla:**  
> • Breno Porto Pinheiro do Prado — RA: 185196  
> • Guilherme Bento Ramos — RA: 185226  

---

## 📖 Sobre a Obra Escolhida pela Dupla

Esta referência literária foi escolhida em conjunto pela dupla **Breno Porto Pinheiro do Prado** e **Guilherme Bento Ramos** por traduzir em poesia uma das ideias mais belas da matemática: a **Razão Áurea ($\varphi$)** e sua ligação profunda com a **Sequência de Fibonacci**, com a geometria dos sólidos regulares e com a harmonia presente nas artes e na natureza.

- **Poema:** *"A la divina proporción"* (soneto)
- **Autor:** **Rafael Alberti** (1902–1999) — poeta espanhol da *Geração de 27*, vencedor do Prêmio Miguel de Cervantes (1983)
- **Livro:** *A la pintura: poema del color y la línea* (Buenos Aires: Editorial Losada, 1948)

Escrito durante o exílio de Alberti na Argentina, *A la pintura* é um livro inteiramente dedicado ao diálogo entre a poesia, a cor, a linha e a geometria. Dentro dessa obra, o soneto **"A la divina proporción"** presta homenagem direta à proporção áurea — chamada de *divina proporção* desde o tratado homônimo de **Luca Pacioli** (*De divina proportione*, 1509), ilustrado por **Leonardo da Vinci**.

---

## ✨ Leitura Literária e Trechos Ilustrativos

No soneto, Alberti dirige-se à proporção áurea em tom de ode, transformando definições estritamente geométricas em imagens poéticas luminosas. Logo nos versos iniciais, o poeta invoca o conceito clássico de Euclides — a divisão em *média e extrema razão* — como fundamento da beleza:

> *"A ti, maravillosa disciplina,*  
> *media, extrema razón de la hermosura..."*  
> — Rafael Alberti, *"A la divina proporción"* (*A la pintura*, 1948)

Ao longo dos quartetos e tercetos, o poema associa a razão áurea à "prisão feliz da retina" (*cárcel feliz de la retina*), à fonte de medida que ordena o universo harmônico e aos **cinco sólidos platônicos**, destacando o **dodecaedro** (*"flor de las cinco formas regulares, / dodecaedro azul, arco sonoro"*), até encerrar celebrando a *"divina proporción de oro"*.

---

## 🌀 A Beleza Matemática: De Euclides e Fibonacci à Razão Áurea

A poesia de Alberti toca diretamente em estruturas matemáticas clássicas que encantam cientistas e artistas há séculos:

### 1. A Média e Extrema Razão ($\varphi$)
Dividir um segmento em partes $a$ e $b$ ($a > b > 0$) segundo a **razão áurea** significa impor que a razão entre o todo e a parte maior seja igual à razão entre a parte maior e a menor:

$$
\frac{a + b}{a} = \frac{a}{b} = \varphi
$$

Substituindo $\frac{a}{b} = \varphi$, obtém-se a equação quadrática característica:

$$
\varphi^2 - \varphi - 1 = 0 \implies \varphi = \frac{1 + \sqrt{5}}{2} \approx 1{,}618033988750\ldots
$$

### 2. A Sequência de Fibonacci e a Convergência para $\varphi$
Introduzida no Ocidente por **Leonardo de Pisa (Fibonacci)** em *Liber Abaci* (1202), a sequência definida pela recorrência

$$
F_0 = 0, \qquad F_1 = 1, \qquad F_n = F_{n-1} + F_{n-2} \quad (n \ge 2)
$$

gera os números $0,\ 1,\ 1,\ 2,\ 3,\ 5,\ 8,\ 13,\ 21,\ 34,\ 55,\ 89,\ 144,\ \ldots$ e guarda uma conexão notável com a divina proporção celebrada por Alberti: o quociente entre termos consecutivos converge exatamente para $\varphi$:

$$
\lim_{n \to \infty} \frac{F_{n+1}}{F_n} = \varphi
$$

### 3. Geometria, Natureza e Arte
- **Sólidos Platônicos:** o *dodecaedro* citado por Alberti é composto por 12 faces pentagonais regulares; em qualquer pentágono regular, a razão entre uma diagonal e um lado é exatamente $\varphi$.
- **Padrões Naturais:** números de Fibonacci aparecem de forma verificável na **filotaxia** — a disposição em espirais opostas de sementes de girassóis, escamas de pinhas e folhas ao redor de caules — pois o ângulo áureo ($\approx 137{,}5^\circ$) otimiza o empacotamento e a exposição à luz solar.
- **Harmonia Estética:** ainda que a história da arte exagere por vezes a presença onipresente de $\varphi$, o fascínio renascentista sintetizado por Pacioli e Da Vinci mostra como a matemática inspira o olhar artístico sobre simetria, ritmo e proporção.

---

## 💻 Diálogo com Cálculo Numérico

A escolha deste poema pela dupla também conversa diretamente com os métodos estudados ao longo da disciplina de **Cálculo Numérico**:

1. **Zeros de Funções:** $\varphi$ é a raiz positiva de $f(x) = x^2 - x - 1 = 0$, podendo ser aproximada numericamente pelos métodos da **Bisseção**, **Newton-Raphson** ou **Secante**.
2. **Iteração de Ponto Fixo e Fibonacci:** reescrevendo a equação como $x = g(x) = 1 + \frac{1}{x}$ e iniciando em $x_0 = 1$, cada iterado $x_k = g(x_{k-1})$ reproduz exatamente a razão de Fibonacci $\frac{F_{k+1}}{F_k}$, oscilando alternadamente acima e abaixo de $\varphi$ com erro decrescente:

| $n$ | $F_n$ | $F_{n+1}$ | Razão $F_{n+1} / F_n$ | Erro Absoluto $\lvert F_{n+1}/F_n - \varphi \rvert$ |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | 1 | `1.0000000000` | `6.180e-01` |
| 2 | 1 | 2 | `2.0000000000` | `3.820e-01` |
| 3 | 2 | 3 | `1.5000000000` | `1.180e-01` |
| 5 | 5 | 8 | `1.6000000000` | `1.803e-02` |
| 8 | 21 | 34 | `1.6190476190` | `1.014e-03` |
| 10 | 55 | 89 | `1.6181818182` | `1.478e-04` |
| 13 | 233 | 377 | `1.6180257511` | `8.238e-06` |
| 15 | 610 | 987 | `1.6180327869` | `1.202e-06` |

3. **Aproximação e Limite Computacional:** por ser um número irracional, $\varphi$ nunca é representado exatamente em ponto flutuante finito — mas a convergência iterativa permite aproximá-lo com qualquer precisão desejada até o limite do épsilon de máquina.

---

## 💬 Por que Escolhemos Esta Literatura?

Ao trabalhar juntos nas atividades de Cálculo Numérico, percebemos que a matemática frequentemente parece apenas técnica — feita de tolerâncias, matrizes, erros e algoritmos. O soneto *"A la divina proporción"*, de Rafael Alberti, lembra-nos do outro lado dessa mesma ciência: a capacidade de um único número irracional, nascido de uma soma tão simples quanto a sequência de Fibonacci, conectar a precisão do cálculo numérico à beleza da geometria, da natureza e da poesia.

---

## 📚 Referências Bibliográficas

- **ALBERTI, Rafael.** *A la pintura: poema del color y la línea*. Buenos Aires: Editorial Losada, 1948.
- **FIBONACCI (Leonardo de Pisa).** *Liber Abaci*. 1202. (Edição moderna traduzida: SIGLER, Laurence E. *Fibonacci's Liber Abaci*. New York: Springer, 2002.)
- **PACIOLI, Luca.** *De divina proportione*. Veneza: Paganino Paganini, 1509.
- **LIVIO, Mario.** *Razão Áurea: a história de Fi, um número surpreendente*. Tradução de Marco Shinobu Matsumura. Rio de Janeiro: Record, 2006.
