![alt text](image-37.png)
![alt text](image-36.png)

## 1. Esboço visual — o que temos e o que procuramos?

O circuito tem cinco resistências, quatro nós e uma corrente total conhecida. A corrente entra pelo nó A e sai pelo nó D. O desenho conserva as ligações e os sentidos das setas do enunciado. Acrescentei as letras A, B, C e D e os nomes $R_1$ a $R_5$ para facilitar a resolução; não são dados adicionais do professor.

As setas das correntes são sentidos de referência, não resultados. Uma corrente positiva confirmará a seta; uma negativa indicará o sentido contrário. As cinco incógnitas são $i_1$ [1], $i_2$ [2], $i_3$ [3], $i_4$ [4] e $i_5$ [5], todas em amperes (A) no SI.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou indicação da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma corrente de 1,0 mA vai circular na associação de resistências da figura.» | ✅ (1) Corrente total de entrada $I=1,0\,\mathrm{mA}$ | A corrente divide-se no nó A; aplicar a lei dos nós. |
| Figura: «2,0 kΩ» no ramo superior, com seta $i_1$ | ✅ (2) $R_1=2,0\,\mathrm{k\Omega}$, entre A e C | Permite escrever a queda de tensão $R_1i_1$ pela lei de Ohm. |
| Figura: «1,0 kΩ» à esquerda, com seta $i_2$ | ✅ (3) $R_2=1,0\,\mathrm{k\Omega}$, entre A e B | Permite escrever $R_2i_2$. |
| Figura: «1,0 kΩ» ao centro, com seta $i_3$ | ✅ (4) $R_3=1,0\,\mathrm{k\Omega}$, entre B e C | Permite escrever $R_3i_3$; esta resistência participa nas duas malhas. |
| Figura: «2,0 kΩ» no ramo inferior, com seta $i_4$ | ✅ (5) $R_4=2,0\,\mathrm{k\Omega}$, entre B e D | Permite escrever $R_4i_4$. |
| Figura: «1,0 kΩ» à direita, com seta $i_5$ | ✅ (6) $R_5=1,0\,\mathrm{k\Omega}$, entre C e D | Permite escrever $R_5i_5$. |
| Figura: setas $i_1,i_2,i_3,i_4,i_5$ para a direita | ✅ (7) Sentidos de referência indicados na figura | Determinam os sinais das correntes nas equações dos nós e das variações de potencial nas malhas. |
| «Determine a corrente em cada uma das resistências.» | 🟧 [1] a [5]: cinco correntes desconhecidas | Precisamos de cinco equações independentes. Usamos três equações de nós e duas de malhas. |

### 2.1. Conceitos necessários — sebenta do professor

- **Corrente elétrica:** fluxo de carga através de uma secção de um condutor. A corrente não é consumida por uma resistência; a resistência dissipa energia. Ver `Aula 4_5.pdf`, página 1, diapositivos 3–4, sobre corrente elétrica.
- **Lei de Ohm:** relaciona a diferença de potencial nos terminais de um resistor óhmico com a corrente. Ver `Aula 4_5.pdf`, página 2, diapositivos 5–6.
- **Nó:** ponto onde se pode dividir a corrente. Ver página 3, diapositivo 10, «Leis de Kirchhoff». A figura nesse diapositivo ilustra a igualdade das correntes que entram e saem de um nó.
- **Malha:** percurso fechado do circuito. No mesmo diapositivo, a lei das malhas estabelece que a soma algébrica das variações de potencial num percurso fechado é nula.
- **Série e paralelo:** página 3, diapositivos 11–12. Em série existe a mesma corrente; em paralelo os componentes partilham os mesmos dois nós e a mesma diferença de potencial.

### 2.2. Porque não podemos começar por simplificar tudo em série e paralelo?

| Resistência | Nós dos terminais | Corrente |
|---|---|---|
| $R_1$ | A–C | $i_1$ |
| $R_2$ | A–B | $i_2$ |
| $R_3$ | B–C | $i_3$ |
| $R_4$ | B–D | $i_4$ |
| $R_5$ | C–D | $i_5$ |

Nenhum par de resistências tem exatamente os mesmos dois nós. Além disso, os nós B e C possuem derivações; por exemplo, $R_2$ e $R_3$ não estão simplesmente em série, pois parte da corrente de $R_2$ pode seguir por $R_4$. Assim, não existe uma redução direta inicial por série ou paralelo. A estratégia mais segura é aplicar Kirchhoff.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fios ideais, resistência desprezável | O desenho apenas indica resistências nos cinco componentes | Considerar cada nó equipotencial. |
| (Y) | Resistores óhmicos, valores constantes | Os componentes são apresentados como resistências fixas | Aplicar a lei de Ohm. |
| (Z) | Corrente contínua em regime estacionário, sem acumulação de carga nos nós | A corrente de entrada é indicada como fixa e só existem resistores no esquema | Aplicar a lei dos nós e tratar as cinco correntes como constantes. |
| (W) | Modelo de circuito concentrado, sem f.e.m. induzida nas malhas | Não há indicação de indução eletromagnética nem componentes indutivos | Aplicar a lei das malhas tal como consta do formulário. |

A fonte que faz circular a corrente não está desenhada. Não é necessário inventar a sua tensão: a corrente total é um dado suficiente. Os valores a obter são correntes, não cargas elétricas nem diferenças de potencial.

## 4. Fórmulas do formulário, símbolos e unidades SI

### 4.1. Fórmula 1 — Primeira lei de Kirchhoff (lei dos nós)

**Expressão original — `Formulário.pdf`, página 1:**

$$\sum_i I_i=0$$

**Justificação pelo enunciado:** a corrente de entrada ✅ (1) encontra derivações na figura ✅ (2)–(7); é necessário determinar quanto passa em cada ramo. Hipóteses (X), (Z).

A soma é algébrica: escolhemos entradas positivas e saídas negativas. Equivalentemente, soma das entradas = soma das saídas. Esta é a convenção usada abaixo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica do ramo de índice $i$ | A |
| $i$ | Índice dos ramos | Adimensional |
| $\sum_i I_i$ | Soma algébrica das correntes num nó | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | A | mA | 1,0 ✅ (1) |
| $i_1$ | A | mA | A calcular [1] |
| $i_2$ | A | mA | A calcular [2] |
| $i_3$ | A | mA | A calcular [3] |
| $i_4$ | A | mA | A calcular [4] |
| $i_5$ | A | mA | A calcular [5] |
| $i$ | — | — | Índice do ramo |
| $\sum_i I_i$ | A | mA | 0, condição de Kirchhoff |

### 4.2. Fórmula 2 — Lei de Ohm

**Expressão original — `Formulário.pdf`, página 1:**

$$V=RI$$

**Justificação pelo enunciado:** são conhecidas as cinco resistências ✅ (2)–(6) e queremos as correntes. As quedas de tensão serão expressas em função das correntes desconhecidas. Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial nos terminais da resistência, segundo a convenção passiva | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Corrente no resistor | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_j$ | V | V | Queda de tensão, expressa como $R_ji_j$; inicialmente desconhecida |
| $R_1,R_4$ | Ω | kΩ | 2,0 ✅ (2), (5) |
| $R_2,R_3,R_5$ | Ω | kΩ | 1,0 ✅ (3), (4), (6) |
| $i_j$ | A | mA | A calcular [1]–[5] |
| $j$ | — | — | Índice do resistor |

### 4.3. Fórmula 3 — Segunda lei de Kirchhoff (lei das malhas)

**Expressão original — `Formulário.pdf`, página 1:**

$$\sum_i V_i=0$$

**Justificação pelo enunciado:** a figura apresenta dois percursos fechados independentes, formados por resistores ✅ (2)–(6). Os sentidos das setas ✅ (7) permitem determinar o sinal das variações. Hipóteses (X), (Y), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial ao atravessar o elemento $i$ | V |
| $i$ | Índice dos elementos | Adimensional |
| $\sum_i V_i$ | Soma algébrica das variações numa malha fechada | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_i$ | V | V | $-R_ji_j$ no sentido da seta ou $+R_ji_j$ no sentido contrário (dedução da lei de Ohm e convenção) |
| $i$ | — | — | Índice dos elementos |
| $\sum_i V_i$ | V | V | 0, lei das malhas |

**Regra de sinais:** atravessar uma resistência no sentido da corrente de referência implica uma variação $-Ri$; atravessá-la no sentido contrário implica $+Ri$. Se a corrente calculada for negativa, o próprio produto incorpora a inversão do sentido real. Não se deve trocar as setas a meio do sistema.

## 5. Unidades e organização por componente

Em vez de transformar todos os dados em números muito pequenos, vamos resolver em kΩ e mA. A escolha é coerente porque:

$$1\,\mathrm{k\Omega}=10^3\,\Omega,\qquad 1\,\mathrm{mA}=10^{-3}\,\mathrm{A}$$

$$1\,\mathrm{k\Omega}\times1\,\mathrm{mA}=10^3\Omega\times10^{-3}\mathrm A=1\,\mathrm V$$

Estas são conversões de unidades, não novas fórmulas físicas. Os fatores $10^3$ e $10^{-3}$ cancelam-se na lei de Ohm. Para a lei dos nós, todas as correntes têm de estar na mesma unidade.

### 5.1. Corrente de alimentação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Corrente de entrada | $I$ | 1,0 mA ✅ (1) | $1,0\times10^{-3}\,\mathrm A$ | 0,0010 A = 1,0 mA |

### 5.2. Resistência superior A–C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_1$ | 2,0 kΩ ✅ (2) | $2,0\times10^3$ Ω | 2000 Ω |
| Corrente | $i_1$ | 🟧 [1] | Kirchhoff | A calcular |

### 5.3. Resistência esquerda A–B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | 1,0 kΩ ✅ (3) | $1,0\times10^3$ Ω | 1000 Ω |
| Corrente | $i_2$ | 🟧 [2] | Kirchhoff | A calcular |

### 5.4. Resistência central B–C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_3$ | 1,0 kΩ ✅ (4) | $1,0\times10^3$ Ω | 1000 Ω |
| Corrente | $i_3$ | 🟧 [3] | Kirchhoff | A calcular |

### 5.5. Resistência inferior B–D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_4$ | 2,0 kΩ ✅ (5) | $2,0\times10^3$ Ω | 2000 Ω |
| Corrente | $i_4$ | 🟧 [4] | Kirchhoff | A calcular |

### 5.6. Resistência direita C–D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_5$ | 1,0 kΩ ✅ (6) | $1,0\times10^3$ Ω | 1000 Ω |
| Corrente | $i_5$ | 🟧 [5] | Kirchhoff | A calcular |

## 6. Resolução — calcular as cinco correntes

### 🟧 [1] Determinar a corrente $i_1$ na resistência superior

**Objetivo:** construir e resolver o sistema de equações para obter a primeira corrente. As restantes serão calculadas uma a uma a partir do resultado [1].

**Fórmulas originais — `Formulário.pdf`, p. 1:**

$$\sum_i I_i=0\qquad V=RI\qquad\sum_i V_i=0$$

Aplicam-se os dados ✅ (1)–(7) e as hipóteses (X)–(W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I$ | A | mA | 1,0 ✅ (1) |
| $i_1$ | A | mA | A calcular [1] |
| $i_2$ | A | mA | A calcular [2] |
| $i_3$ | A | mA | A calcular [3] |
| $i_4$ | A | mA | A calcular [4] |
| $i_5$ | A | mA | A calcular [5] |
| $R_1$ | Ω | kΩ | 2,0 ✅ (2) |
| $R_2$ | Ω | kΩ | 1,0 ✅ (3) |
| $R_3$ | Ω | kΩ | 1,0 ✅ (4) |
| $R_4$ | Ω | kΩ | 2,0 ✅ (5) |
| $R_5$ | Ω | kΩ | 1,0 ✅ (6) |
| $V_j$ | V | V | A expressar por $R_ji_j$ com o sinal da travessia |
| $i,j$ | — | — | Índices |
| $\sum I_i,\sum V_i$ | A, V | mA, V | Nulas, por Kirchhoff |

#### 6.1.1. Construir três equações de nós

Olhe para o esquema e conte as setas que entram e saem de cada ponto. Não é necessário conhecer previamente a tensão dos nós.

| Nó | Entradas | Saídas | Equação deduzida de $\sum I_i=0$ |
|---|---|---|---|
| A | $I$ | $i_1,i_2$ | $I-i_1-i_2=0$ |
| B | $i_2$ | $i_3,i_4$ | $i_2-i_3-i_4=0$ |
| C | $i_1,i_3$ | $i_5$ | $i_1+i_3-i_5=0$ |

Substituindo o dado $I=1,0\,\mathrm{mA}$:

$$i_1+i_2=1,0\,\mathrm{mA}\tag{N1}$$

$$i_2=i_3+i_4\tag{N2}$$

$$i_1+i_3=i_5\tag{N3}$$

O nó D fornece $i_4+i_5=I$, mas essa equação já resulta das três anteriores. Será usada para verificar a resolução, não como uma nova equação independente.

#### 6.1.2. Construir a equação da malha superior

Percurso escolhido: A → B → C → A. É um percurso fechado e atravessa $R_2$, $R_3$ e $R_1$.

**Fórmulas:** $\sum V_i=0$ e $V=RI$ (`Formulário.pdf`, p. 1).

| Percurso | Resistência | Valor e origem | Relação com a seta | Variação de potencial |
|---|---|---|---|---|
| A → B | $R_2$ | 1,0 kΩ ✅ (3) | Mesmo sentido de $i_2$ | $-R_2i_2$ |
| B → C | $R_3$ | 1,0 kΩ ✅ (4) | Mesmo sentido de $i_3$ | $-R_3i_3$ |
| C → A | $R_1$ | 2,0 kΩ ✅ (2) | Contrário a $i_1$ | $+R_1i_1$ |

$$-R_2i_2-R_3i_3+R_1i_1=0$$

Substituindo os valores das resistências:

$$-(1,0\,\mathrm{k\Omega})i_2-(1,0\,\mathrm{k\Omega})i_3+(2,0\,\mathrm{k\Omega})i_1=0\,\mathrm V$$

Dividindo por $1,0\,\mathrm{k\Omega}$:

$$2i_1-i_2-i_3=0\tag{M1}$$

Todos os termos desta última equação são correntes.

#### 6.1.3. Construir a equação da malha inferior

Percurso: B → C → D → B.

**Fórmulas:** $\sum V_i=0$ e $V=RI$ (`Formulário.pdf`, p. 1).

| Percurso | Resistência | Valor e origem | Relação com a seta | Variação de potencial |
|---|---|---|---|---|
| B → C | $R_3$ | 1,0 kΩ ✅ (4) | Mesmo sentido de $i_3$ | $-R_3i_3$ |
| C → D | $R_5$ | 1,0 kΩ ✅ (6) | Mesmo sentido de $i_5$ | $-R_5i_5$ |
| D → B | $R_4$ | 2,0 kΩ ✅ (5) | Contrário a $i_4$ | $+R_4i_4$ |

$$-R_3i_3-R_5i_5+R_4i_4=0$$

$$-(1,0\,\mathrm{k\Omega})i_3-(1,0\,\mathrm{k\Omega})i_5+(2,0\,\mathrm{k\Omega})i_4=0\,\mathrm V$$

Dividindo por $1,0\,\mathrm{k\Omega}$:

$$2i_4-i_3-i_5=0\tag{M2}$$

#### 6.1.4. Sistema completo e resolução por substituição

Para simplificar a escrita algébrica, representamos por $x_j$ o valor numérico da corrente $i_j$ expresso em mA, isto é, $i_j=x_j\,\mathrm{mA}$. Não estamos a mudar de grandeza física.

$$\begin{cases}x_1+x_2=1\\x_2=x_3+x_4\\x_1+x_3=x_5\\2x_1=x_2+x_3\\2x_4=x_3+x_5\end{cases}$$

Queremos deixar todas as incógnitas em função de $x_1$.

Da equação (N1):

$$x_2=1-x_1$$

Da equação (M1):

$$x_3=2x_1-x_2=2x_1-(1-x_1)=3x_1-1$$

Da equação (N2):

$$x_4=x_2-x_3=(1-x_1)-(3x_1-1)=2-4x_1$$

Da equação (N3):

$$x_5=x_1+x_3=x_1+(3x_1-1)=4x_1-1$$

Substituímos estas expressões na equação (M2):

$$2(2-4x_1)=(3x_1-1)+(4x_1-1)$$

$$4-8x_1=7x_1-2$$

$$4+2=7x_1+8x_1$$

$$6=15x_1$$

$$x_1=\frac{6}{15}=\frac25=0,4$$

Repondo a unidade:

**Resultado 🟧 [1]:**

$$\boxed{i_1=\frac25\,\mathrm{mA}=0,4\,\mathrm{mA}=4,0\times10^{-4}\,\mathrm A}$$

O sinal positivo confirma o sentido A → C, pela resistência superior de 2,0 kΩ. Coincide com o primeiro valor do professor.

**Próximo passo:** utilizar o nó A para determinar $i_2$.

### 🟧 [2] Calcular $i_2$ na resistência esquerda de 1,0 kΩ

**Fórmula original — `Formulário.pdf`, p. 1:**

$$\sum_i I_i=0$$

Aplicação ao nó A, equação (N1), dados ✅ (1), (7) e hipótese (Z):

$$I-i_1-i_2=0\quad\Longrightarrow\quad i_2=I-i_1$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I$ | A | mA | 1,0 ✅ (1) |
| $i_1$ | A | mA | 2/5 [1] |
| $i_2$ | A | mA | A calcular [2] |
| $i$ | — | — | Índice dos ramos |
| $\sum I_i$ | A | mA | 0, lei dos nós |

**Substituição e cálculos:**

$$i_2=1,0\,\mathrm{mA}-\frac25\,\mathrm{mA}=\frac{5-2}{5}\,\mathrm{mA}$$

**Resultado 🟧 [2]:**

$$\boxed{i_2=\frac35\,\mathrm{mA}=0,6\,\mathrm{mA}=6,0\times10^{-4}\,\mathrm A}$$

O sentido real é A → B. Coincide com o segundo valor do professor. Já sabemos a divisão da corrente à entrada.

**Próximo passo:** aplicar a equação da malha superior para obter $i_3$.

### 🟧 [3] Calcular $i_3$ na resistência central de 1,0 kΩ

**Fórmulas originais — `Formulário.pdf`, p. 1:**

$$\sum_i V_i=0\qquad V=RI$$

Da malha superior (M1), dados ✅ (2)–(4), (7), hipóteses (X), (Y), (W):

$$R_1i_1-R_2i_2-R_3i_3=0$$

Isolando a incógnita:

$$i_3=\frac{R_1i_1-R_2i_2}{R_3}$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_1$ | Ω | kΩ | 2,0 ✅ (2) |
| $R_2$ | Ω | kΩ | 1,0 ✅ (3) |
| $R_3$ | Ω | kΩ | 1,0 ✅ (4) |
| $i_1$ | A | mA | 2/5 [1] |
| $i_2$ | A | mA | 3/5 [2] |
| $i_3$ | A | mA | A calcular [3] |
| $V_i$ | V | V | Termos $+R_1i_1,-R_2i_2,-R_3i_3$ |
| $i$ | — | — | Índice dos elementos |
| $\sum V_i$ | V | V | 0, lei das malhas |

**Substituição e cálculos:**

$$i_3=\frac{(2,0\,\mathrm{k\Omega})(\frac25\,\mathrm{mA})-(1,0\,\mathrm{k\Omega})(\frac35\,\mathrm{mA})}{1,0\,\mathrm{k\Omega}}$$

$$i_3=\frac{\frac45\,\mathrm V-\frac35\,\mathrm V}{1,0\,\mathrm{k\Omega}}=\frac{\frac15\,\mathrm V}{1,0\,\mathrm{k\Omega}}$$

**Resultado 🟧 [3]:**

$$\boxed{i_3=\frac15\,\mathrm{mA}=0,2\,\mathrm{mA}=2,0\times10^{-4}\,\mathrm A}$$

O sentido real é B → C. Coincide com o terceiro valor do professor.

**Próximo passo:** aplicar a lei dos nós em B, onde $i_2$ se divide em $i_3$ e $i_4$.

### 🟧 [4] Calcular $i_4$ na resistência inferior de 2,0 kΩ

**Fórmula original — `Formulário.pdf`, p. 1:**

$$\sum_i I_i=0$$

Aplicação ao nó B, equação (N2), figura ✅ (7) e hipótese (Z):

$$i_2-i_3-i_4=0\quad\Longrightarrow\quad i_4=i_2-i_3$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $i_2$ | A | mA | 3/5 [2] |
| $i_3$ | A | mA | 1/5 [3] |
| $i_4$ | A | mA | A calcular [4] |
| $i$ | — | — | Índice dos ramos |
| $\sum I_i$ | A | mA | 0, lei dos nós |

**Substituição e cálculos:**

$$i_4=\frac35\,\mathrm{mA}-\frac15\,\mathrm{mA}=\frac{3-1}{5}\,\mathrm{mA}$$

**Resultado 🟧 [4]:**

$$\boxed{i_4=\frac25\,\mathrm{mA}=0,4\,\mathrm{mA}=4,0\times10^{-4}\,\mathrm A}$$

O sentido real é B → D. Se a sequência impressa pelo professor corresponde a $i_1,i_2,i_3,i_4,i_5$, o quarto valor diverge. Verificaremos essa diferença no fim.

**Próximo passo:** determinar a corrente da resistência direita, que recebe as correntes $i_1$ e $i_3$.

### 🟧 [5] Calcular $i_5$ na resistência direita de 1,0 kΩ

**Fórmula original — `Formulário.pdf`, p. 1:**

$$\sum_i I_i=0$$

Aplicação ao nó C, equação (N3), figura ✅ (7) e hipótese (Z):

$$i_1+i_3-i_5=0\quad\Longrightarrow\quad i_5=i_1+i_3$$

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $i_1$ | A | mA | 2/5 [1] |
| $i_3$ | A | mA | 1/5 [3] |
| $i_5$ | A | mA | A calcular [5] |
| $i$ | — | — | Índice dos ramos |
| $\sum I_i$ | A | mA | 0, lei dos nós |

**Substituição e cálculos:**

$$i_5=\frac25\,\mathrm{mA}+\frac15\,\mathrm{mA}=\frac{2+1}{5}\,\mathrm{mA}$$

**Resultado 🟧 [5]:**

$$\boxed{i_5=\frac35\,\mathrm{mA}=0,6\,\mathrm{mA}=6,0\times10^{-4}\,\mathrm A}$$

O sentido real é C → D. O quinto valor impresso também diverge se a ordem for a dos índices.

**Próximo passo:** verificar simultaneamente os cinco resultados no circuito original.

### Resposta final do exercício

| Corrente | Resistência e posição | Resultado (mA) | Resultado (A) | Sentido real |
|---|---|---:|---:|---|
| [1] $i_1$ | 2,0 kΩ — superior | 2/5 = 0,4 | $4,0\times10^{-4}$ | A → C |
| [2] $i_2$ | 1,0 kΩ — esquerda | 3/5 = 0,6 | $6,0\times10^{-4}$ | A → B |
| [3] $i_3$ | 1,0 kΩ — central | 1/5 = 0,2 | $2,0\times10^{-4}$ | B → C |
| [4] $i_4$ | 2,0 kΩ — inferior | 2/5 = 0,4 | $4,0\times10^{-4}$ | B → D |
| [5] $i_5$ | 1,0 kΩ — direita | 3/5 = 0,6 | $6,0\times10^{-4}$ | C → D |

$$\boxed{(i_1,i_2,i_3,i_4,i_5)=\left(\frac25,\frac35,\frac15,\frac25,\frac35\right)\,\mathrm{mA}}$$

## 7. Verificação e interpretação

### 7.1. Conservação da corrente nos quatro nós

Reaplicamos a fórmula original $\sum_i I_i=0$ (`Formulário.pdf`, p. 1). As correntes são as obtidas em [1]–[5] e a alimentação é ✅ (1). Todas as operações são efetuadas em mA.

| Nó | Entradas (mA) | Saídas (mA) | Soma algébrica (mA) |
|---|---|---|---|
| A | $1$ | $0,4+0,6$ | $1-0,4-0,6=0$ |
| B | $0,6$ | $0,2+0,4$ | $0,6-0,2-0,4=0$ |
| C | $0,4+0,2$ | $0,6$ | $0,4+0,2-0,6=0$ |
| D | $0,4+0,6$ | $1$ | $0,4+0,6-1=0$ |

### 7.2. Conservação das variações de potencial nas malhas

**Fórmulas originais:** $V=RI$ e $\sum_i V_i=0$ (`Formulário.pdf`, p. 1). Usamos os resistores ✅ (2)–(6) e as correntes [1]–[5].

| Resistência | $R$ (kΩ) | $i$ (mA) | Operação | Queda de tensão (V) |
|---|---:|---:|---|---:|
| $R_1$ | 2,0 | 0,4 | $2,0\times0,4$ | 0,8 |
| $R_2$ | 1,0 | 0,6 | $1,0\times0,6$ | 0,6 |
| $R_3$ | 1,0 | 0,2 | $1,0\times0,2$ | 0,2 |
| $R_4$ | 2,0 | 0,4 | $2,0\times0,4$ | 0,8 |
| $R_5$ | 1,0 | 0,6 | $1,0\times0,6$ | 0,6 |

| Malha | Substituição em volts | Resultado |
|---|---|---|
| A → B → C → A | $-0,6-0,2+0,8$ | 0 V |
| B → C → D → B | $-0,2-0,6+0,8$ | 0 V |

### 7.3. Confirmação por potenciais nodais

Esta verificação usa apenas a lei de Ohm e a lei das malhas. Escolhemos convenientemente $V_D=0$ V como referência de potencial (não significa ligar fisicamente D à terra).

As quedas de tensão já verificadas na tabela anterior dão $V_C-V_D=0,6$ V e $V_B-V_D=0,8$ V. Assim, $V_C=0,6$ V e $V_B=0,8$ V. Por $R_2$, $V_A=0,8+0,6=1,4$ V; por $R_1$, $V_A=0,6+0,8=1,4$ V. Os dois caminhos dão o mesmo potencial. O caminho B → C apresenta $V_B-V_C=0,2$ V, coerente com $i_3>0$.

### 7.4. Comparação com o professor — provável troca dos dois últimos valores

O enunciado imprime a sequência «2/5 mA; 3/5 mA; 1/5 mA; 3/5 mA; 2/5 mA.» Não identifica explicitamente cada parcela por um índice. Se a ordem for $i_1,i_2,i_3,i_4,i_5$, a comparação é a seguinte:

| Corrente | Resposta impressa (mA) | Nossa resolução (mA) | Comparação |
|---|---:|---:|---|
| $i_1$ | 2/5 | 2/5 | Coincide |
| $i_2$ | 3/5 | 3/5 | Coincide |
| $i_3$ | 1/5 | 1/5 | Coincide |
| $i_4$ | 3/5 | 2/5 | Diverge |
| $i_5$ | 2/5 | 3/5 | Diverge |

Para demonstrar a divergência, testemos os valores impressos nessa ordem usando a lei dos nós, $\sum I_i=0$ (p. 1 do formulário).

No nó B, a corrente que entra seria $3/5$ mA; a que sai seria:

$$i_3+i_4=\frac15+\frac35=\frac45\,\mathrm{mA}$$

Não são iguais. No nó C, a corrente que entra seria:

$$i_1+i_3=\frac25+\frac15=\frac35\,\mathrm{mA}$$

mas a corrente que sai seria $i_5=2/5$ mA. Também não são iguais.

**Conclusão:** a ordem impressa é incompatível com a figura se corresponder à numeração crescente das correntes. É provável que os dois últimos valores tenham sido trocados na listagem, ou que o professor tenha listado $i_5$ antes de $i_4$. As correntes obtidas aqui satisfazem todos os nós e ambas as malhas, pelo que não devemos alterar a resolução apenas para coincidir com a ordem impressa.

## 8. Resumo para o exame

| Pergunta | O que identificar neste exercício |
|---|---|
| Matéria? | «Associação de resistências» e «corrente em cada uma»; circuitos em corrente contínua e leis de Kirchhoff. |
| Fórmulas? | $V=RI$ para quedas de tensão; $\sum I_i=0$ para divisão de correntes; $\sum V_i=0$ para percursos fechados. Todas na página 1 do formulário. |
| Hipóteses? | Fios ideais, resistores óhmicos e regime estacionário, sem f.e.m. induzida. |
| Resposta? | $i_1=0,4$ mA; $i_2=0,6$ mA; $i_3=0,2$ mA; $i_4=0,4$ mA; $i_5=0,6$ mA. |
| O que memorizar? | Identificar nós antes de simplificar resistências; entradas = saídas; ao percorrer uma resistência no sentido da corrente usar $-Ri$; no sentido contrário usar $+Ri$; resolver o sistema e verificar cada nó. |

**Erro frequente:** somar as cinco correntes para obter a corrente total. Isso conta duas vezes correntes que atravessam resistências sucessivas. A corrente total verifica-se num corte de entrada ou de saída, por exemplo $I=i_1+i_2=i_4+i_5$.

**Fontes de estudo:** `Formulário.pdf`, p. 1 (lei de Ohm e leis de Kirchhoff); `Aula 4_5.pdf`, p. 2, diapositivos 5–6 (lei de Ohm), p. 3, diapositivos 10–12 (leis de Kirchhoff, série e paralelo). A numeração de páginas refere-se às páginas físicas dos PDF.

## 9. Visualização no VS Code

Extraia o ZIP para uma pasta, mantenha o Markdown e o PNG juntos, abra este ficheiro no VS Code e use **Ctrl + Shift + V**. O JPEG é uma alternativa caso o visualizador de PNG apresente dificuldades.
