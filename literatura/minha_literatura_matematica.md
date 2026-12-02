# Minha Literatura Matemática

**Disciplina:** Cálculo Numérico — UNIFESP SJC  
**Docente:** Profª. Raquel J. Lobosco  
**Aluno:** Breno Porto Pinheiro do Prado — RA: 185196

---

## A obra escolhida

Para esta atividade, escolhi o soneto ***"A la divina proporción"***, do poeta espanhol **Rafael Alberti** (1902–1999), publicado no livro *A la pintura: poema del color y la línea* (Editorial Losada, 1948).

*A la pintura* reúne poemas sobre cor, forma e geometria. Nesse soneto em particular, Alberti faz uma homenagem direta à **razão áurea ($\varphi$)** — a mesma "divina proporção" do tratado homônimo de Luca Pacioli (1509), ilustrado por Leonardo da Vinci. Logo nos primeiros versos, o poeta retoma a definição clássica de Euclides (a divisão em *média e extrema razão*):

> *"A ti, maravillosa disciplina,*  
> *media, extrema razón de la hermosura..."*  
> — Rafael Alberti, *A la pintura* (1948)

Ao longo do poema, Alberti liga essa proporção à harmonia visual (*"cárcel feliz de la retina"*), aos cinco sólidos platônicos e, em especial, ao dodecaedro (*"dodecaedro azul, arco sonoro"*).

---

## Razão áurea e sequência de Fibonacci

Na geometria, um segmento dividido em partes $a$ e $b$ ($a > b > 0$) segue a razão áurea quando:

$$
\frac{a + b}{a} = \frac{a}{b} = \varphi \implies \varphi^2 - \varphi - 1 = 0 \implies \varphi = \frac{1 + \sqrt{5}}{2} \approx 1{,}6180339887\ldots
$$

Esse mesmo número aparece naturalmente na **sequência de Fibonacci** ($F_0 = 0$, $F_1 = 1$, $F_n = F_{n-1} + F_{n-2}$), apresentada por Leonardo de Pisa em *Liber Abaci* (1202). Conforme avançamos na sequência ($1, 1, 2, 3, 5, 8, 13, 21, \ldots$), a razão entre termos consecutivos converge para $\varphi$:

$$
\lim_{n \to \infty} \frac{F_{n+1}}{F_n} = \varphi
$$

Além de aparecer nas faces pentagonais do dodecaedro citado por Alberti (onde a razão entre diagonal e lado é exatamente $\varphi$), os números de Fibonacci também surgem na natureza, como nas espirais de sementes de girassóis e escamas de pinhas, por uma questão prática de eficiência no empacotamento.

---

## Relação com Cálculo Numérico

O que mais me chamou atenção ao relacionar o poema com a disciplina é que $\varphi$ pode ser obtido com os próprios métodos que implementamos nas atividades:

- **Zeros de funções:** $\varphi$ é a raiz positiva de $f(x) = x^2 - x - 1 = 0$ (resolvível por Bisseção, Newton ou Secante).
- **Ponto fixo:** usando $x_{k+1} = 1 + \frac{1}{x_k}$ com $x_0 = 1$, cada iteração gera exatamente um quociente da sequência de Fibonacci:

| $n$ | $F_n$ | $F_{n+1}$ | $F_{n+1} / F_n$ | $\lvert F_{n+1}/F_n - \varphi \rvert$ |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 1 | 1 | `1.0000000000` | `6.180e-01` |
| 3 | 2 | 3 | `1.5000000000` | `1.180e-01` |
| 5 | 5 | 8 | `1.6000000000` | `1.803e-02` |
| 8 | 21 | 34 | `1.6190476190` | `1.014e-03` |
| 10 | 55 | 89 | `1.6181818182` | `1.478e-04` |
| 15 | 610 | 987 | `1.6180327869` | `1.202e-06` |

Como $\varphi$ é irracional, o computador nunca o armazena de forma exata, mas a iteração permite aproximá-lo até o limite da precisão de máquina.

---

## Por que escolhi este texto

Escolhi esse soneto porque ele foge da visão puramente mecânica da matemática. No dia a dia da disciplina, lidamos muito com erros, tolerâncias e algoritmos; ver um poeta tratar uma proporção geométrica — ligada diretamente a Fibonacci e a métodos iterativos — como expressão de beleza mostra um lado diferente e bem mais interessante do mesmo assunto.

---

## Referências

- ALBERTI, Rafael. *A la pintura: poema del color y la línea*. Buenos Aires: Editorial Losada, 1948.
- DEL OLMO ITURRIARTE, Almudena. *Rafael Alberti. A la pintura*. Universidad de las Islas Baleares / RIUMA (Universidad de Málaga), acesso aberto.
- FIBONACCI (Leonardo de Pisa). *Liber Abaci*. 1202. (Ed. moderna: SIGLER, L. E. *Fibonacci's Liber Abaci*. New York: Springer, 2002.)
- PACIOLI, Luca. *De divina proportione*. Veneza: Paganino Paganini, 1509.
- LIVIO, Mario. *Razão Áurea: a história de Fi, um número surpreendente*. Trad. Marco Shinobu Matsumura. Rio de Janeiro: Record, 2006.

### Material em PDF nesta pasta

Como *A la pintura* (1948) segue protegido por direitos autorais, o livro de Rafael Alberti não está incluído em PDF. Para acompanhar a leitura, disponibilizei nesta pasta dois arquivos de acesso livre:

- [De_Divina_Proportione_Luca_Pacioli_1509.pdf](./De_Divina_Proportione_Luca_Pacioli_1509.pdf) — edição veneziana de 1509 de *De divina proportione*, de Luca Pacioli (com ilustrações de Leonardo da Vinci), obra clássica em domínio público que inspira o soneto (digitalização do Getty Research Institute via Internet Archive).
- [Estudo_A_la_Pintura_Rafael_Alberti_UMA.pdf](./Estudo_A_la_Pintura_Rafael_Alberti_UMA.pdf) — estudo acadêmico de acesso aberto sobre *A la pintura*, de Almudena del Olmo Iturriarte, disponibilizado pelo repositório institucional da Universidad de Málaga (RIUMA).
