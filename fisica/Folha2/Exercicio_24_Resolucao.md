![alt text](image-1.png)
![alt text](image.png)

**Matéria:** Temática 2 — Circuitos elétricos em corrente contínua (aulas 4 e 5 de Física Aplicada).

O desenho é uma representação original, eletricamente equivalente à figura do enunciado. As letras A, B, C e D foram atribuídas para facilitar a identificação dos nós. A seta da corrente na fonte indica o sentido de referência positivo; o sentido físico será confirmado no final.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura literal e interpretação

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «A força eletromotriz da fonte ideal é E = 30,0 V» | ✅ (1) $\mathcal E=30,0\ \mathrm{V}$. A fonte fornece energia elétrica por unidade de carga. | Sendo ideal, a tensão nos terminais é igual à força eletromotriz; a lei de Ohm pode ser aplicada à rede resistiva exterior. |
| «R₁ = R₂ = 14 Ω» | ✅ (2) $R_1=14\ \Omega$; ✅ (3) $R_2=14\ \Omega$. | Valores necessários à associação entre A e C, mostrada na figura. |
| «R₃ = R₄ = R₅ = 6,0 Ω» | ✅ (4) $R_3=6,0\ \Omega$; ✅ (5) $R_4=6,0\ \Omega$; ✅ (6) $R_5=6,0\ \Omega$. | Valores para as associações entre C e B e entre D e B. |
| «R₆ = 2,0 Ω» | ✅ (7) $R_6=2,0\ \Omega$. | Faz parte da associação entre D e B. |
| «R₇ = 1,5 Ω» | ✅ (8) $R_7=1,5\ \Omega$. | Liga A a D; está em série com o conjunto equivalente entre D e B. |
| Figura: ligação horizontal entre os pontos médios dos dois ramos da esquerda | (G1) Os terminais inferiores de $R_1,R_2$ e os superiores de $R_3,R_4$ pertencem ao mesmo nó C. | $R_1$ e $R_2$ estão em paralelo; $R_3$ e $R_4$ também. |
| Figura: ligação horizontal entre a junção de $R_7$ e $R_5$ e o topo de $R_6$ | (G2) Nó D comum a $R_7,R_5,R_6$. | $R_5$ e $R_6$ estão em paralelo; o conjunto está em série com $R_7$. |
| Figura: ligações horizontais superior e inferior comuns à fonte e aos dois lados | (G3) Nós A e B comuns às duas redes resistivas e aos terminais da fonte. O terminal positivo está em A. | Os dois conjuntos esquerdo e direito estão em paralelo entre si; ambos recebem a mesma tensão da fonte. |
| «Determine a intensidade de corrente no ramo da fonte.» | 🟧 [7] $I_1=?$ em ampere. | Depois de reduzir a rede exterior à resistência equivalente, aplicar $V=RI$. A lei dos nós permite uma verificação independente. |

### 1.2. Conceitos novos: nó, ramo e resistência equivalente

- **Nó:** ponto ou conjunto de pontos ligados por condutores ideais, todos ao mesmo potencial. Um nó pode aparecer no desenho como uma linha inteira.
- **Ramo:** percurso entre nós. Neste exercício, chamaremos ramo esquerdo e ramo direito às duas redes resistivas completas entre A e B, embora cada uma contenha ramificações internas.
- **Resistências em paralelo:** têm os dois terminais ligados aos mesmos dois nós. Estão sujeitas à mesma diferença de potencial; a corrente pode dividir-se.
- **Resistências em série:** são atravessadas pela mesma corrente, pois o nó intermédio não oferece outro caminho para essa corrente. É possível aplicar esta regra a conjuntos já reduzidos a uma resistência equivalente.
- **Resistência equivalente:** resistência única que, ligada à mesma tensão, consome a mesma corrente que a rede substituída.
- **Fonte ideal:** mantém a tensão entre os terminais igual à sua força eletromotriz, independentemente da corrente exigida pelo circuito, no modelo ideal.

**Referências teóricas:** `Aula 4_5.pdf`, página PDF 2, diapositivos 5–6 (lei de Ohm e resistência); página PDF 3, diapositivos 9–10 (fonte e leis de Kirchhoff), 11–12 (associação de resistências). A página PDF conta a folha do ficheiro, que contém vários diapositivos.

### 1.3. Leitura do circuito pelos nós

| Resistência | Primeiro terminal | Segundo terminal | Consequência |
|---|---|---|---|
| $R_1$ | A | C | Paralelo com $R_2$ |
| $R_2$ | A | C | Paralelo com $R_1$ |
| $R_3$ | C | B | Paralelo com $R_4$ |
| $R_4$ | C | B | Paralelo com $R_3$ |
| $R_7$ | A | D | Em série com o equivalente $R_{56}$, depois da redução |
| $R_5$ | D | B | Paralelo com $R_6$ |
| $R_6$ | D | B | Paralelo com $R_5$ |
| Fonte | A (+) | B (−) | Aplica a tensão a toda a rede exterior |

**Atenção para o exame:** $R_1$ e $R_3$ não estão em série no circuito original, apesar de estarem desenhadas na mesma vertical. O nó C permite que a corrente se distribua pelos outros resistores. Também não se pode somar diretamente $R_5$ e $R_7$, porque no nó D existe a ligação a $R_6$.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese / condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condutores de ligação ideais, com resistência desprezável | Modelo habitual de esquema elétrico sem resistências atribuídas aos fios | Considerar equipotenciais todos os pontos de um mesmo nó |
| (Y) | Fonte ideal: resistência interna nula | É condição expressa no enunciado, não uma hipótese inventada | Igualar a tensão da rede a $\mathcal E$ |
| (Z) | Resistências óhmicas de valores constantes; circuito em corrente contínua estacionária | Só existem resistores e uma fonte ideal de polaridade fixa, sem componentes de armazenamento nem indicação de variação temporal | Usar a lei de Ohm e as associações resistivas do formulário |
| (W) | A corrente convencional no ramo da fonte tem referência positiva de B para A | Escolha de referencial coerente com a polaridade da fonte | Interpretar o sinal da corrente; o módulo pedido não depende desta escolha |

A condição (Y) é um facto do enunciado. As condições (X) e (Z) correspondem ao modelo de circuito resistivo idealizado. (W) é uma convenção de sinais. Não estamos a supor que todas as resistências recebem 30 V individualmente.

## 3. Fórmulas originais do formulário, símbolos SI e aplicação

Só são usadas as expressões físicas presentes em `Formulário.pdf`, página 1. As relações adicionais são deduções algébricas e aplicações das ligações geométricas entre nós.

### 3.1. F1 — Associação em paralelo

**Fórmula original (Formulário.pdf, p. 1):**

$$
\boxed{\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}}
$$

**Justificação:** ✅ (2)–(7), juntamente com (G1) e (G2), identificam pares de resistências entre os mesmos dois nós. (G3) permite também associar os dois conjuntos completos em paralelo. Hipóteses (X), (Z). Sebenta: `Aula 4_5.pdf`, p. 3, diapositivo 12.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente do conjunto em paralelo | $\Omega$ |
| $R_i$ | Resistência de cada elemento ou conjunto já reduzido | $\Omega$ |
| $i$ | Índice que identifica cada resistência | Adimensional |
| $1/R$ | Inverso da resistência (condutância) | S = $\Omega^{-1}$ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $R_1,R_2$ | Ω | Ω | 14; 14 — ✅ (2), (3) |
| $R_3,R_4$ | Ω | Ω | 6,0; 6,0 — ✅ (4), (5) |
| $R_5,R_6$ | Ω | Ω | 6,0; 2,0 — ✅ (6), (7) |
| $R_{12}$ | Ω | Ω | 🟧 [1] a calcular |
| $R_{34}$ | Ω | Ω | 🟧 [2] a calcular |
| $R_{56}$ | Ω | Ω | 🟧 [4] a calcular |
| $R_e,R_d$ | Ω | Ω | 🟧 [3], [5] a calcular; serão usados na associação final |
| $R_{eq}$ | Ω | Ω | 🟧 [6] a calcular |
| $i$ | — | — | Índice dos dois termos em cada aplicação |
| $1/R$ | S | $\Omega^{-1}$ | A calcular na substituição correspondente |

Para dois elementos $R_a,R_b$, a fórmula desenvolve-se como:

$$
\frac{1}{R_{ab}}=\frac{1}{R_a}+\frac{1}{R_b}
=\frac{R_a+R_b}{R_aR_b}
\quad\Longrightarrow\quad R_{ab}=\frac{R_aR_b}{R_a+R_b}.
$$

Esta última expressão é uma dedução matemática de F1, não uma nova fórmula física. Para evitar erros, vamos usar a soma dos inversos em cada conta.

### 3.2. F2 — Associação em série

**Fórmula original (Formulário.pdf, p. 1):**

$$
\boxed{R_{eq}=\sum_i R_i}
$$

**Justificação:** (G1) permite reduzir o lado esquerdo a dois conjuntos ligados consecutivamente (A–C e C–B), sem outra ligação ao nó C. (G2) permite reduzir o lado direito a $R_7$ seguido do equivalente entre D e B. Usa ✅ (8) e os valores calculados em F1. Hipóteses (X), (Z). Sebenta: `Aula 4_5.pdf`, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente de elementos em série | Ω |
| $R_i$ | Cada resistência ou conjunto em série | Ω |
| $i$ | Índice de cada elemento | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $R_{12},R_{34}$ | Ω | Ω | 🟧 [1], [2] a calcular |
| $R_e$ | Ω | Ω | 🟧 [3] a calcular |
| $R_7$ | Ω | Ω | 1,5 — ✅ (8) |
| $R_{56}$ | Ω | Ω | 🟧 [4] a calcular |
| $R_d$ | Ω | Ω | 🟧 [5] a calcular |
| $i$ | — | — | Dois elementos em cada associação |

### 3.3. F3 — Lei de Ohm

**Fórmula original (Formulário.pdf, p. 1):**

$$\boxed{V=RI}$$

**Justificação:** ✅ (1) fornece a força eletromotriz da fonte ideal. Pela condição (Y), $V_{AB}=\mathcal E$; (G3) liga a rede resistiva aos dois terminais. Depois de obter $R_{eq}$, podemos calcular a corrente que a rede exige. Hipóteses (X), (Y), (Z). Sebenta: `Aula 4_5.pdf`, p. 2, diapositivos 5–6; p. 3, diapositivo 9 (fonte).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial entre os terminais da resistência equivalente | V |
| $R$ | Resistência equivalente | Ω |
| $I$ | Intensidade de corrente | A |
| $\mathcal E$ | Força eletromotriz da fonte (dado aplicado a $V$ pela condição Y) | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V=V_{AB}$ | V | V | 30,0 — ✅ (1), (Y) |
| $\mathcal E$ | V | V | 30,0 — ✅ (1) |
| $R=R_{eq}$ | Ω | Ω | 🟧 [6] a calcular |
| $I=I_1$ | A | A | 🟧 [7] a calcular, corrente da fonte em módulo |

### 3.4. F4 — Lei dos nós de Kirchhoff (verificação)

**Fórmula original (Formulário.pdf, p. 1):**

$$\boxed{\sum_i I_i=0}$$

O somatório é algébrico: escolhemos um sinal para as correntes que entram no nó e o sinal oposto para as que saem. Na sebenta `Aula 4_5.pdf`, p. 3, diapositivo 10, a lei dos nós é apresentada como a igualdade entre a soma das correntes que entram e a soma das que saem. Justificação: a figura (G3) mostra que no nó A a corrente fornecida pela fonte se divide nas duas redes resistivas. Hipóteses (X), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica de cada ligação ao nó | A |
| $i$ | Índice da ligação | — |
| $I_1$ | Corrente da fonte, entra no nó A | A |
| $I_e,I_d$ | Correntes que saem de A para os conjuntos esquerdo e direito | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_1$ | A | A | 🟧 [7] a calcular |
| $I_e$ | A | A | a calcular apenas na verificação (lei de Ohm) |
| $I_d$ | A | A | a calcular apenas na verificação (lei de Ohm) |
| $i$ | — | — | Três ligações à rede equivalente no nó A |
| $\sum_i I_i$ | A | A | 0 — lei dos nós |

## 4. Tabelas por objeto e conversões

Todos os dados estão já expressos em unidades SI. Não é necessária qualquer conversão; os cálculos de resistências equivalentes serão efetuados na secção seguinte, sem antecipar resultados.

### 4.1. Conjunto esquerdo — entre A e B, com nó intermédio C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência superior esquerda | $R_1$ | ✅ (2) | Nenhuma | 14 Ω |
| Resistência superior direita | $R_2$ | ✅ (3) | Nenhuma | 14 Ω |
| Resistência inferior esquerda | $R_3$ | ✅ (4) | Nenhuma | 6,0 Ω |
| Resistência inferior direita | $R_4$ | ✅ (5) | Nenhuma | 6,0 Ω |
| Equivalente superior A–C | $R_{12}$ | (G1) | F1 | 🟧 [1] a calcular |
| Equivalente inferior C–B | $R_{34}$ | (G1) | F1 | 🟧 [2] a calcular |
| Equivalente esquerdo A–B | $R_e$ | [1], [2] | F2 | 🟧 [3] a calcular |

### 4.2. Conjunto direito — entre A e B, com nó intermédio D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência superior | $R_7$ | ✅ (8) | Nenhuma | 1,5 Ω |
| Resistência inferior interior | $R_5$ | ✅ (6) | Nenhuma | 6,0 Ω |
| Resistência inferior exterior | $R_6$ | ✅ (7) | Nenhuma | 2,0 Ω |
| Equivalente D–B | $R_{56}$ | (G2) | F1 | 🟧 [4] a calcular |
| Equivalente direito A–B | $R_d$ | ✅ (8), [4] | F2 | 🟧 [5] a calcular |

### 4.3. Fonte ideal e rede exterior total

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Força eletromotriz | $\mathcal E$ | ✅ (1) | Nenhuma | 30,0 V |
| Tensão entre A e B | $V_{AB}$ | ✅ (1), (Y) | Igual à força eletromotriz | 30,0 V |
| Equivalente total exterior | $R_{eq}$ | (G3), [3], [5] | F1 | 🟧 [6] a calcular |
| Corrente no ramo da fonte | $I_1$ | [6], ✅ (1) | F3 | 🟧 [7] a calcular |

## 5. Resolução — fórmula primeiro em cada conta

**Cadeia de cálculo:** [1] → [2] → [3] → [4] → [5] → [6] → [7].

### 🟧 [1] Resistência equivalente entre A e C

**Objetivo:** substituir $R_1$ e $R_2$ por uma única resistência $R_{12}$. Os dois resistores partilham ambos os nós, A e C (G1); aplicam-se (X), (Z).

**Fórmula original F1 (Formulário.pdf, p. 1):**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}=R_{12}$ | Ω | [1] a calcular |
| $R_1$ | Ω | 14 — ✅ (2) |
| $R_2$ | Ω | 14 — ✅ (3) |
| $i$ | — | Índices 1 e 2 |
| $1/R_{12}$ | $\Omega^{-1}$ | a calcular |

**Substituição:**

$$\frac{1}{R_{12}}=\frac{1}{14\ \Omega}+\frac{1}{14\ \Omega}$$

**Cálculos:**

$$\frac{1}{R_{12}}=\frac{2}{14}\ \Omega^{-1}=\frac{1}{7}\ \Omega^{-1}$$

Invertemos os dois membros (não esquecer esta operação):

$$R_{12}=\left(\frac{1}{7}\ \Omega^{-1}\right)^{-1}$$

**Resultado [1]:**

$$\boxed{R_{12}=7\ \Omega}$$

O equivalente é inferior a cada resistência de 14 Ω, como se espera num paralelo. Segue-se o conjunto inferior esquerdo.

### 🟧 [2] Resistência equivalente entre C e B

**Objetivo:** substituir $R_3,R_4$ por $R_{34}$. Estes resistores partilham os nós C e B (G1); hipóteses (X), (Z).

**Fórmula original F1 (Formulário.pdf, p. 1):**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}=R_{34}$ | Ω | [2] a calcular |
| $R_3$ | Ω | 6,0 — ✅ (4) |
| $R_4$ | Ω | 6,0 — ✅ (5) |
| $i$ | — | Índices 3 e 4 |
| $1/R_{34}$ | $\Omega^{-1}$ | a calcular |

**Substituição:**

$$\frac{1}{R_{34}}=\frac{1}{6,0\ \Omega}+\frac{1}{6,0\ \Omega}$$

**Cálculos:**

$$\frac{1}{R_{34}}=\frac{2}{6}\ \Omega^{-1}=\frac{1}{3}\ \Omega^{-1}$$

$$R_{34}=\left(\frac{1}{3}\ \Omega^{-1}\right)^{-1}$$

**Resultado [2]:**

$$\boxed{R_{34}=3\ \Omega}$$

Agora temos apenas dois elementos equivalentes no lado esquerdo.

### 🟧 [3] Resistência equivalente do ramo esquerdo

**Objetivo:** substituir todo o conjunto esquerdo por $R_e$. Depois das duas reduções, toda a corrente que atravessa $R_{12}$ passa em $R_{34}$: não há uma terceira ligação no nó intermédio C. Estão, portanto, em série. Hipóteses (X), (Z).

**Fórmula original F2 (Formulário.pdf, p. 1):**

$$R_{eq}=\sum_i R_i$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}=R_e$ | Ω | [3] a calcular |
| $R_{12}$ | Ω | 7 — 🟧 [1] |
| $R_{34}$ | Ω | 3 — 🟧 [2] |
| $i$ | — | Índice dos dois conjuntos |

**Substituição e cálculos:**

$$R_e=R_{12}+R_{34}=7\ \Omega+3\ \Omega$$

**Resultado [3]:**

$$\boxed{R_e=10\ \Omega}$$

O conjunto esquerdo passa a ser representado por uma resistência de 10 Ω entre A e B. Segue-se o lado direito.

### 🟧 [4] Resistência equivalente entre D e B

**Objetivo:** substituir $R_5,R_6$ por uma única resistência $R_{56}$, dado que ambas ligam D a B (G2). Hipóteses (X), (Z).

**Fórmula original F1 (Formulário.pdf, p. 1):**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}=R_{56}$ | Ω | [4] a calcular |
| $R_5$ | Ω | 6,0 — ✅ (6) |
| $R_6$ | Ω | 2,0 — ✅ (7) |
| $i$ | — | Índices 5 e 6 |
| $1/R_{56}$ | $\Omega^{-1}$ | a calcular |

**Substituição:**

$$\frac{1}{R_{56}}=\frac{1}{6,0\ \Omega}+\frac{1}{2,0\ \Omega}$$

**Cálculos:** usamos 6 como denominador comum:

$$\frac{1}{R_{56}}=\left(\frac{1}{6}+\frac{3}{6}\right)\Omega^{-1}=\frac{4}{6}\ \Omega^{-1}$$

$$R_{56}=\frac{6}{4}\ \Omega$$

**Resultado [4]:**

$$\boxed{R_{56}=1,5\ \Omega}$$

É menor do que 2 Ω, a menor resistência do conjunto. Isto confirma a coerência da associação em paralelo. Segue-se a ligação a $R_7$.

### 🟧 [5] Resistência equivalente do ramo direito

**Objetivo:** obter $R_d$. Depois de reduzir o paralelo, $R_7$ e $R_{56}$ estão em série: toda a corrente que chega a D por $R_7$ atravessa o conjunto equivalente. Hipóteses (X), (Z).

**Fórmula original F2 (Formulário.pdf, p. 1):**

$$R_{eq}=\sum_i R_i$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}=R_d$ | Ω | [5] a calcular |
| $R_7$ | Ω | 1,5 — ✅ (8) |
| $R_{56}$ | Ω | 1,5 — 🟧 [4] |
| $i$ | — | Índice dos dois elementos |

**Substituição e cálculos:**

$$R_d=R_7+R_{56}=1,5\ \Omega+1,5\ \Omega$$

**Resultado [5]:**

$$\boxed{R_d=3,0\ \Omega}$$

O conjunto direito passa a ser representado por uma resistência de 3 Ω entre A e B. Restam apenas os dois conjuntos exteriores em paralelo.

### 🟧 [6] Resistência equivalente total vista pela fonte

**Objetivo:** reduzir os conjuntos esquerdo e direito a uma única resistência. Ambos estão ligados aos nós A e B (G3), pelo que estão em paralelo, ainda que a fonte esteja desenhada entre eles. Hipóteses (X), (Z).

**Fórmula original F1 (Formulário.pdf, p. 1):**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{eq}$ | Ω | [6] a calcular |
| $R_e$ | Ω | 10 — 🟧 [3] |
| $R_d$ | Ω | 3,0 — 🟧 [5] |
| $i$ | — | Índices dos dois conjuntos |
| $1/R_{eq}$ | $\Omega^{-1}$ | a calcular |

**Substituição:**

$$\frac{1}{R_{eq}}=\frac{1}{10\ \Omega}+\frac{1}{3\ \Omega}$$

**Cálculos:**

$$\frac{1}{R_{eq}}=\left(\frac{3}{30}+\frac{10}{30}\right)\Omega^{-1}=\frac{13}{30}\ \Omega^{-1}$$

$$R_{eq}=\frac{30}{13}\ \Omega$$

**Resultado [6]:**

$$\boxed{R_{eq}=\frac{30}{13}\ \Omega\approx 2,3076923\ \Omega}$$

Mantemos a fração exata para não acumular arredondamentos. A resistência equivalente é inferior a 3 Ω, como deve acontecer num paralelo. Temos finalmente a carga equivalente da fonte.

### 🟧 [7] Intensidade da corrente no ramo da fonte

**Objetivo:** determinar a corrente total que a fonte fornece à rede exterior. A fonte é ideal (Y), pelo que a tensão aplicada à resistência equivalente é $V_{AB}=\mathcal E=30,0\ \mathrm V$. A corrente na rede equivalente tem o mesmo módulo que a corrente da fonte, por conservação da corrente no nó A. Hipóteses (X), (Y), (Z), (W).

**Fórmula original F3 (Formulário.pdf, p. 1):**

$$V=RI$$

Isolamos $I$ dividindo ambos os membros por $R$, diferente de zero:

$$I=\frac{V}{R}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $I=I_1$ | A | [7] a calcular |
| $V=V_{AB}$ | V | 30,0 — ✅ (1), (Y) |
| $R=R_{eq}$ | Ω | $30/13$ — 🟧 [6] |
| $\mathcal E$ | V | 30,0 — ✅ (1) |

**Substituição:**

$$I_1=\frac{30,0\ \mathrm V}{\frac{30}{13}\ \Omega}$$

**Cálculos:** dividir por uma fração equivale a multiplicar pelo seu inverso.

$$I_1=30,0\times\frac{13}{30}\ \frac{\mathrm V}{\Omega}$$

$$I_1=13\ \mathrm A$$

**Resultado final [7] — resposta à única questão do enunciado:**

$$\boxed{I_1=13\ \mathrm A}$$

A corrente convencional passa pela fonte de B para A (do terminal negativo para o positivo, no interior da fonte), dividindo-se depois pelas duas redes externas, de A para B. O sentido de referência escolhido no esquema é positivo.

**Comparação com o professor:** resposta fornecida: 13 A. Coincide com o resultado obtido, sem arredondamento intermédio.

## 6. Verificação e interpretação física

### 6.1. Verificação independente pela lei dos nós

Em vez de calcular a resistência total, podemos calcular as duas correntes externas usando a mesma tensão de 30 V, pois os conjuntos partilham A e B. Esta verificação não é necessária para obter [7], mas ajuda a identificar erros de topologia.

**Fórmula original F3 (Formulário.pdf, p. 1):** $V=RI$, donde $I=V/R$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $V$ | V | 30,0 — ✅ (1), (Y) |
| $R=R_e$ | Ω | 10 — [3] |
| $R=R_d$ | Ω | 3,0 — [5] |
| $I_e,I_d$ | A | a calcular nesta verificação |

Substituição e cálculos:

$$I_e=\frac{30,0\ \mathrm V}{10\ \Omega}=3\ \mathrm A$$

$$I_d=\frac{30,0\ \mathrm V}{3,0\ \Omega}=10\ \mathrm A$$

Resultados auxiliares de verificação: $I_e=3\ \mathrm A$ e $I_d=10\ \mathrm A$.

**Fórmula original F4 (Formulário.pdf, p. 1):**

$$\sum_i I_i=0$$

Escolhendo corrente a entrar em A positiva e corrente a sair negativa:

$$I_1-I_e-I_d=0$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $I_1$ | A | a confirmar — [7] |
| $I_e$ | A | 3 — verificação anterior |
| $I_d$ | A | 10 — verificação anterior |
| $i$ | — | Índice das três ligações equivalentes ao nó A |

Substituição e cálculos:

$$I_1=3\ \mathrm A+10\ \mathrm A=13\ \mathrm A$$

A lei dos nós confirma independentemente o resultado [7]. A corrente não desaparece quando se divide: a soma das correntes nos ramos é igual à corrente fornecida pela fonte.

### 6.2. Verificação dimensional, sinais e grandezas

| Verificação | Interpretação |
|---|---|
| Associação em paralelo | Os inversos têm unidade $\Omega^{-1}$; a inversão final devolve Ω. |
| Associação em série | Somam-se apenas resistências em Ω. |
| Lei de Ohm | $\mathrm V/\Omega=\mathrm A$. |
| Equivalentes parciais | $7<14$, $3<6$, $1,5<2$, em Ω: todos os paralelos estão abaixo da menor resistência associada. |
| Equivalente total | $30/13<3$ Ω: coerente com o paralelo entre 10 Ω e 3 Ω. |
| Correntes | O ramo de menor resistência (direito) recebe a maior corrente, porque ambos têm a mesma tensão. |
| Sinal | O resultado positivo confirma o sentido de referência da corrente da fonte. |
| Conservação | $3+10=13$ A no nó A. |

A fonte ideal não tem resistência interna. Por isso, a resistência equivalente [6] inclui exclusivamente a rede de resistências exteriores, e não a própria fonte. Em uma fonte real, a tensão nos terminais poderia diminuir sob carga.

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Circuitos em corrente contínua: «resistências», «fonte ideal», «intensidade de corrente». |
| **Fórmulas?** | Formulário p. 1: associação em paralelo e em série, lei de Ohm e lei dos nós. A escolha decorre das ligações da figura e da tensão fornecida. |
| **Hipóteses?** | Fios ideais, resistências óhmicas, regime DC estacionário, fonte ideal e sentido de referência escolhido. |
| **Resposta?** | $I_1=13\ \mathrm A$ (corrente convencional de B para A na fonte). |
| **O que memorizar?** | Paralelo: dois nós comuns, mesma tensão; série: mesma corrente, sem ramificação intermédia; reduzir conjuntos, não apenas elementos vizinhos. Num paralelo, o equivalente é menor que a menor resistência. |

**Estratégia reutilizável:** identificar os nós → substituir os paralelos locais → somar os conjuntos em série → reduzir o paralelo final → aplicar a lei de Ohm → verificar pela lei dos nós.

### Referências internas utilizadas

- `Formulário.pdf`, página 1: $V=RI$, $R_{eq}=\sum_i R_i$, $1/R_{eq}=\sum_i 1/R_i$, $\sum_i I_i=0$.
- `Aula 4_5.pdf`, página PDF 2, diapositivos 5 e 6: lei de Ohm e resistência.
- `Aula 4_5.pdf`, página PDF 3, diapositivo 9: fonte e tensão aos terminais; diapositivo 10: leis de Kirchhoff; diapositivos 11 e 12: associações em série e paralelo.

**VS Code:** manter `Exercicio_24_Resolucao.md` e `Esquema_Exercicio_24.png` na mesma pasta. Abrir o Markdown e utilizar `Ctrl + Shift + V`. Existe também uma versão JPEG do esquema para visualização alternativa.
