# Minha Literatura Matemática

**Disciplina:** Cálculo Numérico — UNIFESP SJC  
**Docente:** Profª. Raquel J. Lobosco  
**Aluno:** Breno Porto Pinheiro do Prado — RA: 185196

---

## A obra escolhida

Para esta atividade, escolhi o poema ***"O Binómio de Newton"***, escrito por **Fernando Pessoa** (1888–1935) sob o heterônimo de **Álvaro de Campos** — justamente o heterônimo engenheiro da obra pessoana. O poema faz parte da coletânea [Poemas Completos de Álvaro de Campos](./Poemas_Completos_Alvaro_de_Campos_Fernando_Pessoa.pdf) (página 205 do PDF em português disponível nesta pasta, em domínio público):

> *O Binómio de Newton é tão belo como a Vénus de Milo.*  
> *O que há é pouca gente para dar por isso.*  
> *óóóó — óóóóóóóóó — óóóóóóóóóóóóóóó*  
> *(O vento lá fora.)*  
> — Fernando Pessoa (Álvaro de Campos)

Em apenas quatro linhas, o texto coloca lado a lado um resultado clássico da matemática e uma das esculturas mais conhecidas da arte ocidental. O contraste com o vento lá fora reforça a provocação central do poema: a beleza da matemática está ali, mas passa despercebida por quase todo mundo.

---

## A matemática por trás do poema

Para expoentes inteiros não negativos $n$, o **Binômio de Newton** expande qualquer potência de uma soma de forma fechada e simétrica:

$$
(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k, \qquad \binom{n}{k} = \frac{n!}{k!(n-k)!}
$$

Os coeficientes $\binom{n}{k}$ formam o **Triângulo de Pascal**, cuja simetria $\binom{n}{k} = \binom{n}{n-k}$ e recorrência $\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ condensam propriedades de álgebra e combinatória em uma única estrutura.

O grande salto de Isaac Newton (por volta de 1665) foi generalizar essa expressão para expoentes reais $\alpha$ (não apenas inteiros positivos), transformando a soma finita em uma série infinita válida para $|x| < 1$:

$$
(1 + x)^\alpha = 1 + \alpha x + \frac{\alpha(\alpha - 1)}{2!}x^2 + \frac{\alpha(\alpha - 1)(\alpha - 2)}{3!}x^3 + \cdots
$$

---

## Relação com Cálculo Numérico

O que mais me chamou atenção ao ligar esse poema à disciplina é o quanto o Binômio de Newton aparece nos problemas práticos que resolvemos em Cálculo Numérico:

- **Propagação de erros (Atividade Prática I):** ao analisar a vazão $Q \propto r^4$ em um nanocateter, expandimos $\left(1 + \frac{\Delta r}{r}\right)^4 - 1 = 4\frac{\Delta r}{r} + 6\left(\frac{\Delta r}{r}\right)^2 + 4\left(\frac{\Delta r}{r}\right)^3 + \left(\frac{\Delta r}{r}\right)^4$, justificando diretamente a aproximação linear $\frac{\Delta Q}{Q} \approx 4\frac{\Delta r}{r}$ e evitando cancelamento catastrófico.
- **Aproximação polinomial e erro de truncamento:** truncar a série binomial generalizada no termo de grau $N$ permite calcular raízes e potências apenas com somas e multiplicações. Para $\sqrt{1{,}2} = (1 + 0{,}2)^{1/2} \approx 1{,}0954451150$:

| Grau $N$ | Aproximação $P_N(0{,}2)$ | Erro Absoluto $\lvert P_N(0{,}2) - \sqrt{1{,}2} \rvert$ |
| :---: | :---: | :---: |
| 0 | `1.0000000000` | `9.545e-02` |
| 1 | `1.1000000000` | `4.555e-03` |
| 2 | `1.0950000000` | `4.451e-04` |
| 3 | `1.0955000000` | `5.488e-05` |
| 4 | `1.0954375000` | `7.615e-06` |
| 5 | `1.0954462500` | `1.135e-06` |

Com poucos termos, o erro de truncamento cai rapidamente de $10^{-2}$ para a ordem de $10^{-6}$.

---

## Por que escolhi este texto

Escolhi esse poema porque ele diz de forma direta algo que normalmente fica escondido atrás das contas da disciplina. Em Cálculo Numérico passamos a maior parte do tempo lidando com tolerâncias, erros e algoritmos; ler um poema curto em português — escrito justamente pelo heterônimo engenheiro de Fernando Pessoa — tratando uma fórmula matemática como algo esteticamente belo muda a maneira de olhar para o assunto.

---

## Referências

- PESSOA, Fernando (Álvaro de Campos). *Poemas Completos de Álvaro de Campos*. Domínio Público (edição digital em português disponível nesta pasta em [Poemas_Completos_Alvaro_de_Campos_Fernando_Pessoa.pdf](./Poemas_Completos_Alvaro_de_Campos_Fernando_Pessoa.pdf), poema *"O Binómio de Newton"* na p. 205; acervo Internet Archive, Public Domain Mark 1.0).
- PESSOA, Fernando. *Poesias de Álvaro de Campos*. Lisboa: Ática, 1944.
- BURDEN, R. L.; FAIRES, J. D. *Análise Numérica*. 8ª ed. São Paulo: Cengage Learning, 2008.
