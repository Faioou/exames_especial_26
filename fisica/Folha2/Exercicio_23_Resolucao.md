![alt text](image-3.png)
![alt text](image-2.png)

*Esquema original. Azul: rede superior; verde: rede inferior; laranja: incógnitas e sentidos de referência. Os pontos C, D e E e os índices R1 a R7 são etiquetas introduzidas nesta resolução, não dados adicionais.*

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura do texto e da figura

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Calcule a resistência equivalente entre os pontos A e B» | 🟧 [6] $R_{eq}=?$ | Substituir conjuntos em série/paralelo sem alterar o comportamento elétrico entre A e B. |
| «e a corrente que circula por cada uma das resistências» | 🟧 [8], [9], [11], [12], [14], [15]: correntes individuais a calcular | Depois de simplificar, recuperar as tensões e correntes de cada ramo pela lei de Ohm e pelas propriedades das associações. |
| «quando a diferença de potencial $V_{AB}$ é igual a 12V» | ✅ (1) $V_{AB}=V_A-V_B=12\,\mathrm V$ | A tensão é conhecida; permite aplicar a lei de Ohm à rede equivalente e aos dois ramos completos. |
| Figura: «4 Ω» no ramo superior à esquerda | ✅ (2) $R_1=4\,\Omega$ | Entre A e C; em série com o bloco C–B. |
| Figura: «10 Ω» no caminho superior entre C e B | ✅ (3) $R_2=10\,\Omega$ | Em paralelo com o caminho C–D–B. |
| Figura: «5 Ω» no caminho C–D–B | ✅ (4) $R_3=5\,\Omega$ | Em série com $R_4$. |
| Figura: «10 Ω» imediatamente à direita de $R_3$ | ✅ (5) $R_4=10\,\Omega$ | Em série com $R_3$; a corrente é comum. |
| Figura: «5 Ω» no ramo inferior à esquerda | ✅ (6) $R_5=5\,\Omega$ | Entre A e E; em série com o bloco E–B. |
| Figura: «10 Ω» no caminho superior do bloco E–B | ✅ (7) $R_6=10\,\Omega$ | Em paralelo com $R_7$. |
| Figura: «10 Ω» no caminho inferior do bloco E–B | ✅ (8) $R_7=10\,\Omega$ | Em paralelo com $R_6$. |

A figura contém **sete resistências físicas**. Não se deve confundir a resistência de 5 Ω do ramo inferior com a de 5 Ω que está em série com a de 10 Ω no ramo superior. O mesmo se aplica às quatro resistências de 10 Ω: têm o mesmo valor, mas não necessariamente a mesma corrente.

### 1.2. Conceitos novos: como ler um circuito

- **Nó:** conjunto de pontos unidos por condutores ideais, com o mesmo potencial. Num nó de derivação a corrente pode dividir-se. D é apenas uma ligação intermédia sem derivação.
- **Série:** dois elementos são atravessados pela mesma corrente quando o nó que os une não permite desvios para outros caminhos.
- **Paralelo:** dois elementos ou conjuntos estão ligados aos mesmos dois nós e têm a mesma diferença de potencial. Não basta estarem desenhados lado a lado.
- **Resistência equivalente:** resistência única que, aos mesmos terminais e sob a mesma tensão, absorve a mesma corrente total da associação original.
- **Corrente convencional:** no exterior de uma rede passiva, vai do potencial mais elevado para o mais baixo. As setas de referência são escolhidas de A para B; o sinal dos resultados confirma-as.

Fundamentação: *Aula 4_5.pdf*, p. 2, diapositivos 5–6 (lei de Ohm); p. 3, diapositivo 10 (nós e malhas de Kirchhoff), 11 (série) e 12 (paralelo).

### 1.3. Topologia — verificar os nós antes de calcular

| Elemento | Terminais | Relação |
|---|---|---|
| $R_1$ | A–C | Em série com a rede C–B, não com $R_2$ isoladamente |
| $R_2$ | C–B | Paralelo com o conjunto $R_3+R_4$ |
| $R_3$ | C–D | Série com $R_4$ |
| $R_4$ | D–B | Série com $R_3$ |
| $R_5$ | A–E | Série com a rede E–B |
| $R_6$ | E–B | Paralelo com $R_7$ |
| $R_7$ | E–B | Paralelo com $R_6$ |

Os dois ramos completos ligam A a B; por isso, estão em paralelo. C e E **não** são o mesmo nó, pois não existe fio a ligá-los diretamente.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condutores de ligação ideais, com resistência desprezável | A figura dá apenas as resistências dos componentes | Identificar corretamente os nós equipotenciais. |
| (Y) | Resistores óhmicos lineares com valores constantes | São fornecidos valores de resistência fixos, sem outras características | Aplicar $V=RI$ e as fórmulas de associação. |
| (Z) | Regime de corrente contínua estacionário, ou situação resistiva equivalente com tensão constante | Rede exclusivamente resistiva, com uma diferença de potencial especificada; não há elementos de armazenamento nem indicação de variação temporal | Usar as relações algébricas de Ohm e Kirchhoff. A ausência de tempo, isoladamente, não prova o regime. |
| (W) | Convenção $V_{AB}=V_A-V_B$; correntes de referência A → B | Notação habitual da diferença de potencial | Interpretar os sinais e sentidos das correntes. |

Não é preciso supor uma fonte ideal específica: basta que a tensão efetiva entre A e B seja a fornecida. O enunciado não especifica a tensão de uma bateria interna nem a sua resistência interna.

## 3. Fórmulas originais do formulário e unidades SI

As expressões seguintes constam todas de **Formulário.pdf, p. 1**. As relações adicionais são deduzidas destas expressões e das propriedades dos nós; não se introduz nenhuma fórmula física externa.

### 3.1. Resistências em série

$$R_{eq}=\sum_i R_i$$

**Justificação:** figura ✅ (4), (5): caminho sem derivação em D. Após a redução das redes C–B e E–B, também ✅ (2), (6) ficam em série com as respetivas equivalentes. Hipóteses (X), (Y), (Z). Sebenta *Aula 4_5.pdf*, p. 3, diap. 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente do conjunto | Ω |
| $R_i$ | Resistência do elemento/conjunto i | Ω |
| $i$ | Índice de soma, não intensidade de corrente | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_i$ | Ω | Ω | $R_3=5$ ✅ (4), $R_4=10$ ✅ (5); depois $R_1=4$ ✅ (2), $R_{CB}$ [2] a calcular; $R_5=5$ ✅ (6), $R_{EB}$ [4] a calcular |
| $R_{eq}$ | Ω | Ω | [1], [3], [5] a calcular |
| $i$ | — | — | Dois elementos/conjuntos em cada aplicação |

**Porque se somam:** pela lei dos nós, a corrente é a mesma nos componentes em série. Pela lei das malhas, as quedas de tensão somam-se. Usando a lei de Ohm, $R_{eq}I=R_a I+R_b I$. Dividindo pela corrente não nula, resulta $R_{eq}=R_a+R_b$. A propriedade continua válida para a resistência equivalente mesmo se a corrente for zero.

### 3.2. Resistências em paralelo

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

**Justificação:** figura ✅ (3), (4), (5) define dois caminhos C–B; ✅ (7), (8) define dois caminhos E–B. Os dois ramos completos ligam A e B. Hipóteses (X), (Y), (Z). Sebenta, p. 3, diap. 12.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R_{eq}$ | Resistência equivalente | Ω |
| $R_i$ | Resistência de cada caminho | Ω |
| $i$ | Índice de soma | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R_i$ | Ω | Ω | $R_2=10$ ✅ (3), $R_{34}$ [1] a calcular; $R_6=10$ ✅ (7), $R_7=10$ ✅ (8); $R_{sup}$ [3] e $R_{inf}$ [5] a calcular |
| $R_{eq}$ | Ω | Ω | [2], [4], [6] a calcular |
| $i$ | — | — | Dois caminhos em cada aplicação |

**Porque se somam os inversos:** em paralelo, ambos os caminhos têm a mesma tensão $V$. Kirchhoff dá $I=I_a+I_b$; Ohm dá $V/R_{eq}=V/R_a+V/R_b$. Dividindo pela tensão não nula, obtém-se a fórmula do formulário. É essencial inverter o resultado da soma dos inversos para voltar à resistência em Ω.

### 3.3. Lei de Ohm

$$V=RI$$

**Justificação:** ✅ (1) fornece a tensão e ✅ (2)–(8) fornecem os resistores. A questão pede as correntes individuais. Hipóteses (X), (Y), (Z), (W). Sebenta, p. 2, diap. 5–6.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial entre terminais do elemento | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Intensidade de corrente | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | $V_{AB}=12$ ✅ (1); $V_{CB}$ [10] e $V_{EB}$ [13] a calcular |
| $R$ | Ω | Ω | ✅ (2)–(8); equivalentes [1]–[6] a calcular |
| $I$ | A | A | Total [7], ramos [8], [9], resistores restantes [11], [12], [14], [15] a calcular |

Isolando algebricamente a corrente, $I=V/R$ para $R\neq0$. Para recuperar a tensão de um bloco conhecido usamos a forma original $V=RI$.

### 3.4. Leis de Kirchhoff

$$\sum_i I_i=0\qquad\text{(nó)}$$

$$\sum_i V_i=0\qquad\text{(malha)}$$

**Justificação:** as derivações visíveis nos nós A, C, E e B exigem conservação de corrente; os caminhos fechados permitem verificar as tensões. Hipóteses (X), (Z), (W). Sebenta, p. 3, diap. 10.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica no ramo i, positiva ou negativa conforme a convenção | A |
| $V_i$ | Variação algébrica de potencial ao percorrer um elemento | V |
| $i$ | Índice dos ramos/elementos | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_i$ | A | A | [7]–[9], [11], [12], [14], [15] a calcular |
| $V_i$ | V | V | $V_{AB}=12$ ✅ (1); quedas internas de tensão obtidas pela lei de Ohm |
| $i$ | — | — | Índices das ligações de cada nó/malha |

Nos nós, adota-se corrente a entrar positiva e a sair negativa. Na malha, uma elevação de potencial é positiva e uma queda é negativa. Não significa que todas as correntes ou tensões sejam zero: **a soma algébrica é que é zero**.

## 4. Organização das unidades e incógnitas

Não são necessárias conversões de unidades: Ω e V já pertencem ao SI. As correntes serão calculadas em A. A ordem é reduzir a rede (componentes → blocos → ramos → total) e depois regressar do total aos componentes.

| Referência | Grandeza | Estado antes dos cálculos |
|---|---|---|
| 🟧 [1] | $R_{34}$ | A calcular |
| 🟧 [2] | $R_{CB}$ | A calcular |
| 🟧 [3] | $R_{sup}$ | A calcular |
| 🟧 [4] | $R_{EB}$ | A calcular |
| 🟧 [5] | $R_{inf}$ | A calcular |
| 🟧 [6] | $R_{eq}$ | A calcular — primeira resposta |
| 🟧 [7] | $I$ | A calcular — corrente total auxiliar |
| 🟧 [8] | $I_1=I_{sup}$ | A calcular |
| 🟧 [9] | $I_5=I_{inf}$ | A calcular |
| 🟧 [10] | $V_{CB}$ | A calcular |
| 🟧 [11] | $I_2$ | A calcular |
| 🟧 [12] | $I_3=I_4$ | A calcular |
| 🟧 [13] | $V_{EB}$ | A calcular |
| 🟧 [14] | $I_6$ | A calcular |
| 🟧 [15] | $I_7$ | A calcular — última corrente |

## 5. Tabelas por objeto e conjunto

### 5.1. Componentes individuais

#### Resistor R1 (A–C)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_1$ | 4 Ω ✅ (2) | Já no SI | 4 Ω |
| Corrente | $I_1$ | 🟧 [8] | Lei de Ohm e topologia | A calcular |

#### Resistor R2 (C–B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_2$ | 10 Ω ✅ (3) | Já no SI | 10 Ω |
| Corrente | $I_2$ | 🟧 [11] | Lei de Ohm e topologia | A calcular |

#### Resistor R3 (C–D)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_3$ | 5 Ω ✅ (4) | Já no SI | 5 Ω |
| Corrente | $I_3$ | 🟧 [12] | Lei de Ohm e topologia | A calcular |

#### Resistor R4 (D–B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_4$ | 10 Ω ✅ (5) | Já no SI | 10 Ω |
| Corrente | $I_4$ | 🟧 [12] | Lei de Ohm e topologia | A calcular |

#### Resistor R5 (A–E)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_5$ | 5 Ω ✅ (6) | Já no SI | 5 Ω |
| Corrente | $I_5$ | 🟧 [9] | Lei de Ohm e topologia | A calcular |

#### Resistor R6 (E–B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_6$ | 10 Ω ✅ (7) | Já no SI | 10 Ω |
| Corrente | $I_6$ | 🟧 [14] | Lei de Ohm e topologia | A calcular |

#### Resistor R7 (E–B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Resistência | $R_7$ | 10 Ω ✅ (8) | Já no SI | 10 Ω |
| Corrente | $I_7$ | 🟧 [15] | Lei de Ohm e topologia | A calcular |

### 5.2. Conjuntos resistivos

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Série C–D–B | $R_{34}$ | ✅ (4), (5) | Soma de resistências | A calcular [1] |
| Bloco C–B | $R_{CB}$ | ✅ (3), [1] | Paralelo | A calcular [2] |
| Ramo superior | $R_{sup}$ | ✅ (2), [2] | Série | A calcular [3] |
| Bloco E–B | $R_{EB}$ | ✅ (7), (8) | Paralelo | A calcular [4] |
| Ramo inferior | $R_{inf}$ | ✅ (6), [4] | Série | A calcular [5] |
| Tensão C–B | $V_{CB}$ | [2], [8] | Lei de Ohm | A calcular [10] |
| Tensão E–B | $V_{EB}$ | [4], [9] | Lei de Ohm | A calcular [13] |

### 5.3. Rede completa A–B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Diferença de potencial | $V_{AB}$ | ✅ (1) 12 V | Já no SI | 12 V |
| Resistência equivalente | $R_{eq}$ | [3], [5] | Paralelo | A calcular [6] |
| Corrente total | $I$ | ✅ (1), [6] | Lei de Ohm | A calcular [7] |

## 6. Resolução — primeira questão: resistência equivalente

Todas as contas seguintes utilizam as hipóteses (X)–(Z); a convenção (W) aplica-se às tensões e correntes.

### 🟧 [1] Reduzir R3 e R4 em série

**Objetivo:** D não tem derivação: a mesma corrente atravessa os dois resistores. Obter a resistência do caminho C–D–B.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$R_{eq}=\sum_i R_i$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{34}$ | Ω | Ω | A calcular [1] |
| $R_3$ | Ω | Ω | 5 Ω — ✅ (4) |
| $R_4$ | Ω | Ω | 10 Ω — ✅ (5) |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$R_{34}=R_3+R_4$$

$$R_{34}=5\,\Omega+10\,\Omega=15\,\Omega$$

**4. Resultado [1]**

$$\boxed{R_{34}=15\,\Omega}$$

**5. Ligação ao próximo passo:** O caminho de 15 Ω está em paralelo com R2.

### 🟧 [2] Reduzir o bloco C–B

**Objetivo:** R2 e R34 ligam os mesmos dois nós, C e B.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{CB}$ | Ω | Ω | A calcular [2] |
| $R_2$ | Ω | Ω | 10 Ω — ✅ (3) |
| $R_{34}$ | Ω | Ω | 15 Ω — [1] |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$\frac{1}{R_{CB}}=\frac{1}{R_2}+\frac{1}{R_{34}}$$

$$\frac{1}{R_{CB}}=\frac{1}{10\,\Omega}+\frac{1}{15\,\Omega}=\frac{1}{6}\,\Omega^{-1}$$

Invertendo ambos os membros:

$$R_{CB}=\frac{6}{1}\,\Omega=6\,\Omega$$

**4. Resultado [2]**

$$\boxed{R_{CB}=6\,\Omega}$$

**5. Ligação ao próximo passo:** Substituir o bloco C–B por uma resistência de 6 Ω.

### 🟧 [3] Reduzir o ramo superior A–B

**Objetivo:** Depois de reduzir o bloco, R1 e RCB estão em série.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$R_{eq}=\sum_i R_i$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{sup}$ | Ω | Ω | A calcular [3] |
| $R_1$ | Ω | Ω | 4 Ω — ✅ (2) |
| $R_{CB}$ | Ω | Ω | 6 Ω — [2] |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$R_{sup}=R_1+R_{CB}$$

$$R_{sup}=4\,\Omega+6\,\Omega=10\,\Omega$$

**4. Resultado [3]**

$$\boxed{R_{sup}=10\,\Omega}$$

**5. Ligação ao próximo passo:** O ramo superior está reduzido; passar ao inferior.

### 🟧 [4] Reduzir o bloco E–B

**Objetivo:** R6 e R7 ligam E a B, portanto estão em paralelo.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{EB}$ | Ω | Ω | A calcular [4] |
| $R_6$ | Ω | Ω | 10 Ω — ✅ (7) |
| $R_7$ | Ω | Ω | 10 Ω — ✅ (8) |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$\frac{1}{R_{EB}}=\frac{1}{R_6}+\frac{1}{R_7}$$

$$\frac{1}{R_{EB}}=\frac{1}{10\,\Omega}+\frac{1}{10\,\Omega}=\frac{1}{5}\,\Omega^{-1}$$

Invertendo ambos os membros:

$$R_{EB}=\frac{5}{1}\,\Omega=5\,\Omega$$

**4. Resultado [4]**

$$\boxed{R_{EB}=5\,\Omega}$$

**5. Ligação ao próximo passo:** Substituir o bloco E–B pela sua equivalente.

### 🟧 [5] Reduzir o ramo inferior A–B

**Objetivo:** R5 e o bloco REB estão em série após a redução.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$R_{eq}=\sum_i R_i$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{inf}$ | Ω | Ω | A calcular [5] |
| $R_5$ | Ω | Ω | 5 Ω — ✅ (6) |
| $R_{EB}$ | Ω | Ω | 5 Ω — [4] |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$R_{inf}=R_5+R_{EB}$$

$$R_{inf}=5\,\Omega+5\,\Omega=10\,\Omega$$

**4. Resultado [5]**

$$\boxed{R_{inf}=10\,\Omega}$$

**5. Ligação ao próximo passo:** Ambos os ramos completos ligam A e B.

### 🟧 [6] Calcular a resistência equivalente total

**Objetivo:** Rsup e Rinf têm os mesmos terminais A e B; não se somam diretamente.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$\frac{1}{R_{eq}}=\sum_i\frac{1}{R_i}$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R_{eq}$ | Ω | Ω | A calcular [6] |
| $R_{sup}$ | Ω | Ω | 10 Ω — [3] |
| $R_{inf}$ | Ω | Ω | 10 Ω — [5] |
| $i$ | — | — | Índice: 2 termos |

**3. Substituição e cálculos**

$$\frac{1}{R_{eq}}=\frac{1}{R_{sup}}+\frac{1}{R_{inf}}$$

$$\frac{1}{R_{eq}}=\frac{1}{10\,\Omega}+\frac{1}{10\,\Omega}=\frac{1}{5}\,\Omega^{-1}$$

Invertendo ambos os membros:

$$R_{eq}=\frac{5}{1}\,\Omega=5\,\Omega$$

**4. Resultado [6]**

$$\boxed{R_{eq}=5\,\Omega}$$

**5. Ligação ao próximo passo:** Usar a tensão de 12 V para obter a corrente total e as individuais.

**Resposta à primeira questão:** $\boxed{R_{eq}=5\,\Omega}$. Coincide exatamente com o professor.

## 7. Resolução — segunda questão: correntes em cada resistência

A simplificação anterior preserva a corrente que entra em cada bloco, mas não significa que todos os seus componentes sejam atravessados pela mesma corrente. Agora voltamos ao circuito original, aplicando a lei de Ohm aos ramos e às associações.

### 🟧 [7] Calcular a corrente total

**Objetivo:** Toda a rede equivalente recebe VAB.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I$ | A | A | A calcular [7] |
| $V_{AB}$ | V | V | 12 V — ✅ (1) |
| $R_{eq}$ | Ω | Ω | 5 Ω — [6] |

**3. Substituição e cálculos**

Isolando a corrente: $$I=\frac{V_{AB}}{R_{eq}}$$

$$I=\frac{12\,\mathrm V}{5\,\Omega}=2{,}4\,\mathrm A$$

**4. Resultado [7]**

$$\boxed{I=2{,}4\,\mathrm A}$$

**5. Ligação ao próximo passo:** A corrente divide-se em A pelos ramos superior e inferior.

### 🟧 [8] Calcular a corrente do ramo superior e de R1

**Objetivo:** O ramo superior está diretamente entre A e B. R1 é a primeira resistência e não há derivação antes dela.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_{sup}=I_1$ | A | A | A calcular [8] |
| $V_{AB}$ | V | V | 12 V — ✅ (1) |
| $R_{sup}$ | Ω | Ω | 10 Ω — [3] |

**3. Substituição e cálculos**

Isolando a corrente: $$I_{sup}=I_1=\frac{V_{AB}}{R_{sup}}$$

$$I_{sup}=I_1=\frac{12\,\mathrm V}{10\,\Omega}=1{,}2\,\mathrm A$$

**4. Resultado [8]**

$$\boxed{I_{sup}=I_1=1{,}2\,\mathrm A}$$

**5. Ligação ao próximo passo:** Esta corrente chega ao nó C, onde se divide.

### 🟧 [9] Calcular a corrente do ramo inferior e de R5

**Objetivo:** O ramo inferior também está diretamente entre A e B. R5 é atravessada pela corrente total deste ramo.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_{inf}=I_5$ | A | A | A calcular [9] |
| $V_{AB}$ | V | V | 12 V — ✅ (1) |
| $R_{inf}$ | Ω | Ω | 10 Ω — [5] |

**3. Substituição e cálculos**

Isolando a corrente: $$I_{inf}=I_5=\frac{V_{AB}}{R_{inf}}$$

$$I_{inf}=I_5=\frac{12\,\mathrm V}{10\,\Omega}=1{,}2\,\mathrm A$$

**4. Resultado [9]**

$$\boxed{I_{inf}=I_5=1{,}2\,\mathrm A}$$

**5. Ligação ao próximo passo:** A corrente chega ao nó E. Ambos os ramos têm correntes iguais porque as suas resistências equivalentes são iguais.

### 🟧 [10] Determinar a tensão no bloco C–B

**Objetivo:** O conjunto equivalente de 6 Ω transporta a corrente de R1. R2 e R34 recebem a mesma tensão C–B, não 12 V.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $V_{CB}$ | V | V | A calcular [10] |
| $R_{CB}$ | Ω | Ω | 6 Ω — [2] |
| $I_{sup}$ | A | A | 1,2 A — [8] |

**3. Substituição e cálculos**

$$V_{CB}=R_{CB}I_{sup}$$

$$V_{CB}=(6\,\Omega)(1{,}2\,\mathrm A)=7{,}2\,\mathrm V$$

**4. Resultado [10]**

$$\boxed{V_{CB}=7{,}2\,\mathrm V}$$

**5. Ligação ao próximo passo:** Com esta tensão podemos obter as duas correntes do bloco superior.

### 🟧 [11] Calcular a corrente em R2 (10 Ω superior)

**Objetivo:** R2 liga diretamente C e B, pelo que recebe VCB.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_2$ | A | A | A calcular [11] |
| $V_{CB}$ | V | V | 7,2 V — [10] |
| $R_2$ | Ω | Ω | 10 Ω — ✅ (3) |

**3. Substituição e cálculos**

Isolando a corrente: $$I_2=\frac{V_{CB}}{R_2}$$

$$I_2=\frac{7{,}2\,\mathrm V}{10\,\Omega}=0{,}72\,\mathrm A$$

**4. Resultado [11]**

$$\boxed{I_2=0{,}72\,\mathrm A}$$

**5. Ligação ao próximo passo:** Calcular a corrente no caminho alternativo C–D–B.

### 🟧 [12] Calcular a corrente em R3 e R4

**Objetivo:** O caminho C–D–B tem resistência equivalente R34; a corrente não se divide no nó D.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_{34}=I_3=I_4$ | A | A | A calcular [12] |
| $V_{CB}$ | V | V | 7,2 V — [10] |
| $R_{34}$ | Ω | Ω | 15 Ω — [1] |

**3. Substituição e cálculos**

Isolando a corrente: $$I_{34}=I_3=I_4=\frac{V_{CB}}{R_{34}}$$

$$I_{34}=I_3=I_4=\frac{7{,}2\,\mathrm V}{15\,\Omega}=0{,}48\,\mathrm A$$

Pela lei dos nós no ponto D, $I_3-I_4=0$, logo ambos os resistores transportam 0,48 A. A igualdade é consequência da série, não de terem resistências iguais.

**4. Resultado [12]**

$$\boxed{I_{34}=I_3=I_4=0{,}48\,\mathrm A}$$

**5. Ligação ao próximo passo:** As três correntes do bloco superior estão determinadas. Passar ao inferior.

### 🟧 [13] Determinar a tensão no bloco E–B

**Objetivo:** O bloco equivalente de 5 Ω transporta a corrente que chega por R5.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $V_{EB}$ | V | V | A calcular [13] |
| $R_{EB}$ | Ω | Ω | 5 Ω — [4] |
| $I_{inf}$ | A | A | 1,2 A — [9] |

**3. Substituição e cálculos**

$$V_{EB}=R_{EB}I_{inf}$$

$$V_{EB}=(5\,\Omega)(1{,}2\,\mathrm A)=6{,}0\,\mathrm V$$

**4. Resultado [13]**

$$\boxed{V_{EB}=6{,}0\,\mathrm V}$$

**5. Ligação ao próximo passo:** R6 e R7 estão em paralelo e têm esta mesma diferença de potencial.

### 🟧 [14] Calcular a corrente em R6 (10 Ω inferior, acima)

**Objetivo:** R6 está entre E e B.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_6$ | A | A | A calcular [14] |
| $V_{EB}$ | V | V | 6,0 V — [13] |
| $R_6$ | Ω | Ω | 10 Ω — ✅ (7) |

**3. Substituição e cálculos**

Isolando a corrente: $$I_6=\frac{V_{EB}}{R_6}$$

$$I_6=\frac{6{,}0\,\mathrm V}{10\,\Omega}=0{,}60\,\mathrm A$$

**4. Resultado [14]**

$$\boxed{I_6=0{,}60\,\mathrm A}$$

**5. Ligação ao próximo passo:** Falta determinar a corrente na outra resistência de 10 Ω do bloco inferior.

### 🟧 [15] Calcular a corrente em R7 (10 Ω inferior, abaixo)

**Objetivo:** R7 também liga E e B; tem a mesma resistência e tensão de R6.

**1. Fórmula original — Formulário.pdf, p. 1.**

$$V=RI$$

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $I_7$ | A | A | A calcular [15] |
| $V_{EB}$ | V | V | 6,0 V — [13] |
| $R_7$ | Ω | Ω | 10 Ω — ✅ (8) |

**3. Substituição e cálculos**

Isolando a corrente: $$I_7=\frac{V_{EB}}{R_7}$$

$$I_7=\frac{6{,}0\,\mathrm V}{10\,\Omega}=0{,}60\,\mathrm A$$

**4. Resultado [15]**

$$\boxed{I_7=0{,}60\,\mathrm A}$$

**5. Ligação ao próximo passo:** Reunir todas as respostas e verificar a conservação de corrente e tensão.

### Resposta à segunda questão — corrente em cada resistência

| Resistor | Localização | Resistência | Corrente | Sentido convencional | Referência |
|---|---|---:|---:|---|---|
| $R_1$ | Superior, à esquerda | 4 Ω | 1,2 A | A → C | [8] |
| $R_2$ | Superior, caminho C–B direto | 10 Ω | 0,72 A | C → B | [11] |
| $R_3$ | Superior, caminho C–D | 5 Ω | 0,48 A | C → D | [12] |
| $R_4$ | Superior, caminho D–B | 10 Ω | 0,48 A | D → B | [12] |
| $R_5$ | Inferior, à esquerda | 5 Ω | 1,2 A | A → E | [9] |
| $R_6$ | Inferior, caminho E–B acima | 10 Ω | 0,60 A | E → B | [14] |
| $R_7$ | Inferior, caminho E–B abaixo | 10 Ω | 0,60 A | E → B | [15] |

**Corrente total:** $\boxed{I=2{,}4\,\mathrm A}$ [7]. Todos os sinais são positivos no sentido escolhido (W).

### Comparação com a resposta impressa do professor

| Grandeza | Professor (transcrição) | Resultado calculado | Observação |
|---|---|---|---|
| Resistência equivalente | 5 Ω | 5 Ω | Coincide |
| Corrente total | 2,4 Ω | 2,4 A | Número coincide; unidade impressa incorreta |
| Corrente do 10 Ω superior direto | $I_{10}=0{,}71\,\Omega$ | 0,72 A | Diferença de 0,01 A e unidade incorreta; 0,72 A é o valor obtido sem arredondamentos intermédios |
| Corrente do conjunto de 15 Ω | $I_{15}=0{,}48\,\Omega$ | 0,48 A | Número coincide; a unidade deve ser A; atravessa tanto R3 como R4 |
| Correntes nas entradas dos ramos | $I_4=I_5=1{,}2\,\Omega$ | 1,2 A em R1 e R5 | Número coincide, interpretando os índices impressos como os valores das resistências de entrada; unidade incorreta |
| Correntes nas duas resistências de 10 Ω inferiores | Não explicitadas | 0,60 A em cada | A questão pede todas; é necessário apresentá-las |

Os índices usados pelo professor parecem referir-se a valores em Ω, enquanto aqui numerámos os componentes físicos. O valor de 0,71 A não resulta do cálculo exato com os dados fornecidos. Não se deve ajustar a resolução para coincidir com uma provável gralha.

## 8. Verificação e interpretação física

### 8.1. Lei dos nós — verificação independente das correntes

Fórmula original: $\sum_i I_i=0$ (Formulário, p. 1; sebenta, p. 3, diap. 10). Todos os termos estão em A; entra positivo, sai negativo (W).

| Nó | Valores e origem | Substituição e cálculo | Resultado |
|---|---|---|---|
| A | $I$ [7], $I_1$ [8], $I_5$ [9] | $2{,}4-1{,}2-1{,}2$ A | 0 A |
| C | $I_1$ [8], $I_2$ [11], $I_3$ [12] | $1{,}2-0{,}72-0{,}48$ A | 0 A |
| D | $I_3,I_4$ [12] | $0{,}48-0{,}48$ A | 0 A |
| E | $I_5$ [9], $I_6$ [14], $I_7$ [15] | $1{,}2-0{,}60-0{,}60$ A | 0 A |
| B | $I_2$ [11], $I_4$ [12], $I_6$ [14], $I_7$ [15], $I$ [7] | $0{,}72+0{,}48+0{,}60+0{,}60-2{,}4$ A | 0 A |

### 8.2. Lei das malhas e quedas de tensão

Fórmulas originais: $V=RI$ e $\sum_i V_i=0$ (Formulário, p. 1). O índice i enumera os elementos; V em volt, R em ohm e I em ampere. Pela lei de Ohm, cada queda de tensão é calculada a partir dos valores já obtidos.

| Elemento | Valores e origem | Substituição | Queda de tensão |
|---|---|---|---|
| R1 | ✅ (2), [8] | $4\,\Omega\times1{,}2\,\mathrm A$ | 4,8 V |
| R2 | ✅ (3), [11] | $10\,\Omega\times0{,}72\,\mathrm A$ | 7,2 V |
| R3 | ✅ (4), [12] | $5\,\Omega\times0{,}48\,\mathrm A$ | 2,4 V |
| R4 | ✅ (5), [12] | $10\,\Omega\times0{,}48\,\mathrm A$ | 4,8 V |
| R5 | ✅ (6), [9] | $5\,\Omega\times1{,}2\,\mathrm A$ | 6,0 V |
| R6 | ✅ (7), [14] | $10\,\Omega\times0{,}60\,\mathrm A$ | 6,0 V |
| R7 | ✅ (8), [15] | $10\,\Omega\times0{,}60\,\mathrm A$ | 6,0 V |

Percorrendo cada caminho A → B e regressando através da diferença de potencial de 12 V ✅ (1), as somas algébricas são:

| Caminho | Soma algébrica de tensões (V) | Resultado |
|---|---|---|
| A–C–B por R2 | $12-4{,}8-7{,}2$ | 0 V |
| A–C–D–B | $12-4{,}8-2{,}4-4{,}8$ | 0 V |
| A–E–B por R6 | $12-6-6$ | 0 V |
| A–E–B por R7 | $12-6-6$ | 0 V |

### 8.3. Verificação dimensional e coerência

- Ohm: $\mathrm V/\Omega=\mathrm A$; portanto, a unidade da corrente nunca é Ω.
- Série: as resistências somam-se, logo o equivalente é maior que cada componente positivo.
- Paralelo: a equivalente é inferior à menor resistência positiva do conjunto (6 Ω < 10 Ω; 5 Ω < 10 Ω nos outros blocos).
- No nó C, o caminho de 10 Ω recebe mais corrente que o caminho de 15 Ω, como esperado sob a mesma tensão.
- No nó E, os dois caminhos de 10 Ω recebem correntes iguais.
- O total de 2,4 A divide-se em 1,2 A em cada ramo principal e volta a reunir-se em B.

## 9. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | Circuitos elétricos: «resistência equivalente», «corrente», «diferença de potencial»; ler os nós da figura. |
| Fórmulas? | Série $R_{eq}=\sum_iR_i$; paralelo $1/R_{eq}=\sum_i1/R_i$; Ohm $V=RI$; Kirchhoff $\sum_i I_i=0$ e $\sum_i V_i=0$. Todas na p. 1 do formulário. |
| Hipóteses? | (X) fios ideais; (Y) resistores óhmicos; (Z) regime resistivo estacionário; (W) tensão positiva A–B e correntes de referência A → B. |
| Primeira resposta | $R_{eq}=5\,\Omega$ [6]. |
| Segunda resposta | $I_1=1{,}2$ A; $I_2=0{,}72$ A; $I_3=I_4=0{,}48$ A; $I_5=1{,}2$ A; $I_6=I_7=0{,}60$ A. Total: 2,4 A. |
| O que memorizar? | Série: corrente igual. Paralelo: tensão igual. Identificar os nós, reduzir do interior para o exterior e regressar aos componentes para calcular correntes. Não confundir A com Ω. |

**Estratégia prática:** reduzir primeiro os elementos de série sem derivação. Depois os paralelos com nós comuns. Repetir até obter uma só resistência. Calcular a corrente total e desfazer as reduções para determinar a corrente de cada resistor. Verificar com Kirchhoff.

## 10. Referências e visualização

- *Formulário.pdf*, p. 1: lei de Ohm, associação em série, associação em paralelo, leis de Kirchhoff.
- *Aula 4_5.pdf*, p. 2, diapositivos 5 e 6: lei de Ohm e resistência; p. 3, diapositivos 10, 11 e 12: Kirchhoff, série e paralelo.
- Enunciado e circuito: imagem fornecida pelo estudante, exercício 23.

Extraia o ZIP para uma pasta. Abra este Markdown no VS Code e pressione **Ctrl + Shift + V**. Mantenha o PNG na mesma pasta, com o nome original. O JPEG é uma alternativa para abrir o esquema diretamente. Os delimitadores das equações são `$...$` e `$$...$$`.
