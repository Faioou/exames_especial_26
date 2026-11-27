![alt text](image-7.png)
![alt text](image-6.png)

**Física Aplicada — Temática 2: circuitos elétricos e condensadores (aulas 4 e 5).**

## 1. Leitura do esquema visual

O desenho reproduz os três condensadores do enunciado. Atribuímos os nomes $C_1$ (4 µF), $C_2$ (15 µF) e $C_3$ (12 µF) e a letra M ao nó intermédio do ramo esquerdo. Estes nomes são escolhas didáticas, não dados novos.

- **Nó A:** todas as ligações superiores pertencem ao mesmo potencial.
- **Nó B:** todas as ligações inferiores pertencem ao mesmo potencial.
- **Nó M:** ligação interna entre $C_1$ e $C_2$, sem outro ramo ligado.
- **Ramo esquerdo:** $C_1$ e $C_2$ em série.
- **Ramo direito:** $C_3$ diretamente entre A e B, em paralelo com o conjunto esquerdo.

A polaridade A (+) e B (−) no desenho indica apenas que $V_A-V_B=+200\ \mathrm{V}$ na alínea b), condição mantida na alínea c). Não representa um valor de potencial absoluto. O desenho não está à escala.

**Conceito novo:** um condensador é um componente que armazena cargas de sinais opostos nas suas duas placas e energia no campo elétrico entre elas. A capacidade elétrica $C$ indica a carga que o componente pode armazenar para determinada diferença de potencial. A carga $Q$ usada neste exercício é o módulo da carga de uma das placas, e não a soma algébrica das cargas das duas placas. Ver **Aula 4_5.pdf**, p. 4, diapositivos 14–16.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou indicação da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Considere o circuito aqui representado e calcule» | A topologia é dada pelo desenho | É necessário identificar os nós para determinar se as associações são em série ou em paralelo |
| Figura: «4 µF» | ✅ (1) $C_1=4\ \mu\mathrm F$ | Capacidade do primeiro condensador do ramo esquerdo |
| Figura: «15 µF» | ✅ (2) $C_2=15\ \mu\mathrm F$ | Capacidade do segundo condensador do ramo esquerdo; ligado a $C_1$ pelo nó M |
| Figura: «12 µF» | ✅ (3) $C_3=12\ \mu\mathrm F$ | Capacidade do condensador diretamente ligado entre A e B |
| «A capacidade equivalente entre A e B» | 🟧 [2] $C_{eq}=$ a calcular; 🟧 [1] $C_{12}=$ a calcular | Usar as expressões de associação em série e em paralelo, na ordem ditada pelos nós |
| «A carga armazenada em cada condensador» | 🟧 [3] $Q_3=$ a calcular; 🟧 [4] $Q_{12},Q_1,Q_2=$ a calcular | Utilizar a relação capacidade–carga–tensão e a igualdade dos módulos das cargas em série |
| «quando a diferença de potencial é $V_{AB}=200V$» | ✅ (4) $V_{AB}=V_A-V_B=200\ \mathrm V$ | A tensão é conhecida nos dois ramos, mas não individualmente em $C_1$ e $C_2$ |
| «A energia total armazenada no circuito» | 🟧 [10] $U_{tot}=$ a calcular; [5] a [9] são grandezas intermédias | Usar a expressão da energia armazenada em cada condensador e somar; manter a condição de tensão da alínea b) |

**Atenção:** a alínea a) não necessita do valor da tensão para determinar a capacidade equivalente. As alíneas b) e c) necessitam dele.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Condensadores ideais, lineares, com capacidades constantes; fios ideais | O enunciado só fornece as capacidades e as ligações, sem perdas ou resistências parasitas | Aplicar as associações do formulário e as relações eletrostáticas |
| (Y) | Nó interno M inicialmente neutro e isolado do exterior | É a condição usual de carga de condensadores em série; não se indicam cargas iniciais | Igualdade dos módulos das cargas $Q_1$ e $Q_2$; se M tivesse carga líquida prévia, estas cargas não seriam determinadas individualmente pelos dados |
| (Z) | A diferença de potencial de 200 V está estabelecida e mantém-se na alínea c) | A energia é pedida imediatamente após a condição da alínea b) | Calcular cargas e energias armazenadas no estado considerado; não se está a calcular um transitório de carga |

Não se pressupõe a existência de uma resistência, uma corrente permanente ou um tempo de carga. Não se calculam forças nem campos entre placas porque não são pedidos e não são dadas as suas dimensões.

## 4. Fórmulas originais do formulário e unidades

As expressões físicas seguintes constam todas do **Formulário.pdf, p. 1**, na secção dos condensadores. A teoria das associações encontra-se na **Aula 4_5.pdf, p. 5, diapositivos 17 e 18**; a energia armazenada no campo elétrico é abordada na **p. 6, diapositivo 24**. Utilizamos $U$ para energia armazenada, correspondente a $E$ no formulário, de modo a não confundir a energia com o campo elétrico.

### 4.1. Condensadores em série

**Fórmula original (p. 1):**

$$
\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}
$$

**Justificação:** ✅ (1) e (2), ligados consecutivamente pelo nó interno M; hipótese (X) e condição (Y) para o modelo de carga em série.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C_{eq}$ | Capacidade equivalente do conjunto em série | F |
| $C_i$ | Capacidade de cada condensador | F |
| $i$ | Índice dos componentes | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $C_{eq}=C_{12}$ | F | µF | 🟧 [1] A calcular |
| $C_1$ | F | µF | 4 ✅ (1) |
| $C_2$ | F | µF | 15 ✅ (2) |
| $i$ | — | — | 1 e 2, topologia do circuito |

### 4.2. Condensadores em paralelo

**Fórmula original (p. 1):**

$$
C_{eq}=\sum_i C_i
$$

**Justificação:** o conjunto de ✅ (1), (2) e o condensador ✅ (3) partilham exatamente os terminais A e B. Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $C_{eq}$ | Capacidade equivalente em paralelo | F |
| $C_i$ | Capacidade de cada ramo equivalente | F |
| $i$ | Índice dos ramos | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $C_{eq}$ | F | µF | 🟧 [2] A calcular |
| $C_{12}$ | F | µF | 🟧 [1] A calcular |
| $C_3$ | F | µF | 12 ✅ (3) |
| $i$ | — | — | Dois ramos, conforme figura |

### 4.3. Capacidade, carga e tensão

**Fórmula original (p. 1):**

$$
V=\frac{Q}{C}
$$

Por álgebra, podemos escrever $Q=CV$. Não é uma fórmula física nova: é a mesma igualdade com outra incógnita isolada.

**Justificação:** «carga armazenada em cada condensador» e ✅ (4), juntamente com as capacidades ✅ (1) a (3) e o conjunto [1]. Hipóteses (X), (Y) e (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Diferença de potencial entre placas ou terminais | V |
| $Q$ | Módulo da carga de uma placa, ou carga terminal do conjunto | C (coulomb) |
| $C$ | Capacidade elétrica | F (farad) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{AB}=V_3=V_{12}$ | V | V | 200 ✅ (4); mesmos terminais |
| $C_3$ | F | µF | 12 ✅ (3) |
| $C_{12}$ | F | µF | 🟧 [1] A calcular |
| $C_1,C_2$ | F | µF | 4 e 15 ✅ (1), (2) |
| $Q_3$ | C | µC | 🟧 [3] A calcular |
| $Q_{12},Q_1,Q_2$ | C | µC | 🟧 [4] A calcular |
| $V_1,V_2$ | V | V | 🟧 [5], [6] A calcular |

### 4.4. Energia armazenada no condensador

**Fórmula original (p. 1):**

$$
E=\frac12 QV
$$

Utilizando a notação $U$ para energia e substituindo $Q=CV$ (fórmula 4.3), obtemos por álgebra:

$$
U=\frac12 QV=\frac12 CV^2
$$

**Justificação:** «energia total armazenada no circuito», com ✅ (4) e as capacidades ✅ (1)–(3), requer a energia de cada condensador no estado considerado. Hipóteses (X), (Y), (Z). A soma $U_{tot}=U_1+U_2+U_3$ é a contabilização das energias armazenadas nos três componentes ideais, não uma lei física adicional.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E$ (aqui $U$) | Energia armazenada | J |
| $Q$ | Módulo da carga | C |
| $V$ | Diferença de potencial em cada componente | V |
| $C$ | Capacidade (na forma deduzida) | F |
| $1/2$ | Fator numérico | Sem unidade |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $U_1,U_2,U_3$ | J | J | 🟧 [7], [8], [9] A calcular |
| $U_{tot}$ | J | J | 🟧 [10] A calcular |
| $Q_1,Q_2,Q_3$ | C | C | 🟧 [4], [3] A calcular |
| $V_1,V_2$ | V | V | 🟧 [5], [6] A calcular |
| $V_3$ | V | V | 200 ✅ (4) |
| $C_1,C_2,C_3$ | F | F | ✅ (1), (2), (3), converter na tabela seguinte |
| $1/2$ | — | — | Fator da fórmula original |

### 4.5. Igualdades físicas determinadas pela topologia

A **Aula 4_5.pdf, p. 5, diapositivos 17 e 18**, apresenta as relações de carga e tensão das associações em série e paralelo. Explicação para este circuito:

- **Série:** no nó M, pela hipótese (Y), as cargas das placas que lhe pertencem têm soma algébrica nula. Assim, $-Q_1+Q_2=0$, ou seja, $Q_1=Q_2=Q_{12}$ em módulo. A tensão total resulta da diferença de potenciais: $(V_A-V_M)+(V_M-V_B)=V_A-V_B$. Logo, $V_1+V_2=V_{AB}$. A tensão não é necessariamente igual nos dois condensadores.
- **Paralelo:** $C_3$ e o ramo equivalente $C_{12}$ estão ligados entre os mesmos dois nós. Logo, $V_3=V_{12}=V_{AB}$. A carga terminal total é a soma das cargas dos dois ramos, $Q_{tot}=Q_{12}+Q_3$. Não se soma $Q_1+Q_2$ para obter a carga terminal do ramo em série: as placas internas pertencem ao mesmo nó e as suas cargas cancelam-se.

Estas relações explicam as fórmulas de associação. Por exemplo, substituindo $V=Q/C$ na soma de tensões em série, $Q/C_{12}=Q/C_1+Q/C_2$; para carga de teste não nula, divide-se por $Q$ e obtém-se a fórmula 4.1. Em paralelo, $C_{eq}V=C_{12}V+C_3V$ e, dividindo pela tensão comum não nula, obtém-se 4.2.

## 5. Tabelas por componente e conversões

**Relações de conversão (prefixos do SI; 1_aula inicial.pdf, p. 10, diapositivo 19):**

$$
1\ \mu\mathrm F=10^{-6}\ \mathrm F,\qquad 1\ \mu\mathrm C=10^{-6}\ \mathrm C,\qquad 1\ \mathrm{mC}=10^{-3}\ \mathrm C
$$

Podemos trabalhar em µF nas associações porque todos os termos têm a mesma unidade; para energia em J usaremos C e V em SI. Também é coerente multiplicar µF por V para obter µC, pois $\mathrm F\cdot\mathrm V=\mathrm C$.

### 5.1. Condensador $C_1$ (entre A e M)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_1$ | 4 µF ✅ (1) | $4\times10^{-6}\ \mathrm F$ | $4\times10^{-6}$ F |
| Carga | $Q_1$ | 🟧 [4] | Carga em série | A calcular |
| Tensão | $V_1$ | 🟧 [5] | $V_A-V_M$; usar $Q_1/C_1$ | A calcular |
| Energia | $U_1$ | 🟧 [7] | Fórmula 4.4 | A calcular |

### 5.2. Condensador $C_2$ (entre M e B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_2$ | 15 µF ✅ (2) | $15\times10^{-6}\ \mathrm F$ | $15\times10^{-6}$ F |
| Carga | $Q_2$ | 🟧 [4] | Carga em série | A calcular |
| Tensão | $V_2$ | 🟧 [6] | $V_M-V_B$; usar $Q_2/C_2$ | A calcular |
| Energia | $U_2$ | 🟧 [8] | Fórmula 4.4 | A calcular |

### 5.3. Condensador $C_3$ (entre A e B)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade | $C_3$ | 12 µF ✅ (3) | $12\times10^{-6}\ \mathrm F$ | $12\times10^{-6}$ F |
| Tensão | $V_3$ | 200 V ✅ (4) | Mesmos nós A e B | 200 V |
| Carga | $Q_3$ | 🟧 [3] | Fórmula 4.3 | A calcular |
| Energia | $U_3$ | 🟧 [9] | Fórmula 4.4 | A calcular |

### 5.4. Conjuntos e circuito completo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Capacidade do ramo esquerdo | $C_{12}$ | ✅ (1), (2) | Série | 🟧 [1] A calcular |
| Tensão do ramo esquerdo | $V_{12}$ | ✅ (4) | Mesmos nós A e B | 200 V |
| Carga terminal do ramo esquerdo | $Q_{12}$ | [1], ✅ (4) | Fórmula 4.3 | 🟧 [4] A calcular |
| Capacidade equivalente | $C_{eq}$ | [1], ✅ (3) | Paralelo | 🟧 [2] A calcular |
| Energia total | $U_{tot}$ | [7], [8], [9] | Somar energias | 🟧 [10] A calcular |

## 6. Resolução passo a passo

# Alínea a) Capacidade equivalente entre A e B


## 🟧 [1] Capacidade do ramo em série

**Objetivo:** Substituir os condensadores do ramo esquerdo por um equivalente entre A e B.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
\frac{1}{C_{eq}}=\sum_i\frac{1}{C_i}
$$

✅ (1), (2) e nó M; hipóteses (X), (Y). O nó M não constitui uma derivação externa.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $C_{12}$ | F | µF | A calcular [1] |
| $C_1$ | F | µF | 4 ✅ (1) |
| $C_2$ | F | µF | 15 ✅ (2) |
| $i$ | — | — | 1, 2 |

### 3. Substituição e cálculos

$$
\frac1{C_{12}}=\frac1{4\ \mu\mathrm F}+\frac1{15\ \mu\mathrm F}
=\frac{15+4}{60}\ \mu\mathrm F^{-1}=\frac{19}{60}\ \mu\mathrm F^{-1}
$$

Invertemos os dois membros da igualdade:

$$
C_{12}=\frac{60}{19}\ \mu\mathrm F=3{,}1578947368\ldots\ \mu\mathrm F
$$

### 4. Resultado [1]

$$
\boxed{C_{12}=\frac{60}{19}\ \mu\mathrm F\approx3{,}1579\ \mu\mathrm F}
$$

É inferior às duas capacidades originais, como deve ocorrer numa associação em série.

**Ligação ao próximo passo:** O ramo equivalente de capacidade [1] partilha A e B com $C_3$.


## 🟧 [2] Capacidade equivalente do circuito

**Objetivo:** Calcular a capacidade total vista entre os terminais A e B.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
C_{eq}=\sum_i C_i
$$

[1] e ✅ (3) encontram-se em paralelo, pois estão ligados aos mesmos nós A e B; hipótese (X).

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $C_{eq}$ | F | µF | A calcular [2] |
| $C_{12}$ | F | µF | $60/19$ [1] |
| $C_3$ | F | µF | 12 ✅ (3) |
| $i$ | — | — | Ramos esquerdo e direito |

### 3. Substituição e cálculos

$$
C_{eq}=\frac{60}{19}\ \mu\mathrm F+12\ \mu\mathrm F
=\frac{60+228}{19}\ \mu\mathrm F
=\frac{288}{19}\ \mu\mathrm F
$$

$$
C_{eq}=15{,}1578947368\ldots\ \mu\mathrm F
=1{,}51578947368\ldots\times10^{-5}\ \mathrm F
$$

### 4. Resultado [2]

$$
\boxed{C_{eq}\approx15{,}16\ \mu\mathrm F}
$$

**Ligação ao próximo passo:** Na alínea b), utilizamos a tensão de 200 V para calcular as cargas de cada ramo.


### Resposta final da alínea a)

$$
\boxed{C_{AB}=15{,}16\ \mu\mathrm F}
$$

**Comparação com o professor:** coincide com 15,16 µF.

---

# Alínea b) Carga armazenada em cada condensador


## 🟧 [3] Carga do condensador de 12 µF

**Objetivo:** Determinar a carga de cada placa em módulo no ramo direito.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
V=\frac{Q}{C}
$$

✅ (3), ✅ (4); o condensador liga diretamente A e B. Hipóteses (X), (Z). Isolamos $Q=CV$.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $Q_3$ | C | µC / C | A calcular [3] |
| $C_3$ | F | µF | 12 ✅ (3) |
| $V_3$ | V | V | 200 ✅ (4) |

### 3. Substituição e cálculos

$$
Q_3=(12\ \mu\mathrm F)(200\ \mathrm V)=2400\ \mu\mathrm C
$$

$$
2400\times10^{-6}\ \mathrm C=2{,}4\times10^{-3}\ \mathrm C=2{,}4\ \mathrm{mC}
$$

### 4. Resultado [3]

$$
\boxed{Q_3=2{,}4\ \mathrm{mC}}
$$

A placa ligada a A tem carga positiva e a ligada a B tem carga negativa, de igual módulo.

**Ligação ao próximo passo:** Calcular a carga terminal do ramo em série, que também recebe 200 V.


## 🟧 [4] Cargas dos condensadores de 4 µF e 15 µF

**Objetivo:** Determinar a carga do ramo esquerdo e transferir esse valor para cada condensador em série.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
V=\frac{Q}{C}
$$

[1], ✅ (4); hipóteses (X), (Y), (Z). $V_{12}=V_{AB}$; $Q_1=Q_2=Q_{12}$ pelo nó M inicialmente neutro. Isolamos $Q=CV$.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $Q_{12}$ | C | µC | A calcular [4] |
| $Q_1,Q_2$ | C | µC | A calcular [4] |
| $C_{12}$ | F | µF | $60/19$ [1] |
| $V_{12}$ | V | V | 200 ✅ (4) |

### 3. Substituição e cálculos

$$
Q_{12}=\left(\frac{60}{19}\ \mu\mathrm F\right)(200\ \mathrm V)
=\frac{12000}{19}\ \mu\mathrm C
$$

$$
Q_{12}=631{,}578947368\ldots\ \mu\mathrm C
=6{,}31578947368\ldots\times10^{-4}\ \mathrm C
$$

Como o nó M não tem carga líquida inicial, as cargas das duas placas ligadas a M são opostas. Os módulos são iguais:

$$
Q_1=Q_2=Q_{12}
$$

### 4. Resultado [4]

$$
\boxed{Q_1=Q_2\approx632\ \mu\mathrm C}
$$

**Ligação ao próximo passo:** Para calcular a energia individual, precisamos da tensão de cada condensador. Guardamos a fração exata de [4] em vez de arredondar.


### Resposta final da alínea b)

| Condensador | Módulo da carga armazenada | Placa a montante / placa a jusante |
|---|---|---|
| $C_1=4\ \mu\mathrm F$ | 632 µC | A: $+Q_1$; M: $-Q_1$ |
| $C_2=15\ \mu\mathrm F$ | 632 µC | M: $+Q_2$; B: $-Q_2$ |
| $C_3=12\ \mu\mathrm F$ | 2,4 mC | A: $+Q_3$; B: $-Q_3$ |

**Comparação com o professor:** coincide com 2,4 mC e 632 µC. A resposta impressa apresenta dois valores porque os dois condensadores em série possuem cargas de igual módulo; aqui identificámos os três componentes explicitamente.

---

# Alínea c) Energia total armazenada no circuito


## 🟧 [5] Tensão no condensador de 4 µF

**Objetivo:** Determinar a diferença de potencial individual para a fórmula da energia.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
V=\frac{Q}{C}
$$

✅ (1), [4], hipóteses (X), (Y), (Z). O condensador não está diretamente entre A e B.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $V_1$ | V | V | A calcular [5] |
| $Q_1$ | C | µC | $12000/19$ [4] |
| $C_1$ | F | µF | 4 ✅ (1) |

### 3. Substituição e cálculos

$$
V_1=\frac{\frac{12000}{19}\ \mu\mathrm C}{4\ \mu\mathrm F}
=\frac{3000}{19}\ \mathrm V=157{,}894736842\ldots\ \mathrm V
$$

Os prefixos micro cancelam-se no quociente.

### 4. Resultado [5]

$$
\boxed{V_1\approx157{,}89\ \mathrm V}
$$

**Ligação ao próximo passo:** Determinar a tensão em $C_2$.


## 🟧 [6] Tensão no condensador de 15 µF

**Objetivo:** Determinar a segunda tensão individual.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
V=\frac{Q}{C}
$$

✅ (2), [4], hipóteses (X), (Y), (Z). A carga tem o mesmo módulo que em $C_1$, mas a capacidade é maior.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $V_2$ | V | V | A calcular [6] |
| $Q_2$ | C | µC | $12000/19$ [4] |
| $C_2$ | F | µF | 15 ✅ (2) |

### 3. Substituição e cálculos

$$
V_2=\frac{\frac{12000}{19}\ \mu\mathrm C}{15\ \mu\mathrm F}
=\frac{800}{19}\ \mathrm V=42{,}1052631579\ldots\ \mathrm V
$$

### 4. Resultado [6]

$$
\boxed{V_2\approx42{,}11\ \mathrm V}
$$

**Ligação ao próximo passo:** Já conhecemos as tensões de ambos os condensadores em série.


## 🟧 [7] Energia armazenada em $C_1$

**Objetivo:** Calcular a energia elétrica do condensador 1.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
E=\frac12 QV
$$

Carga e tensão já obtidas para $C_1$; hipóteses (X), (Y), (Z). Usamos $U_1$ como símbolo da energia $E$ do formulário.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $U_1$ | J | J | A calcular [7] |
| $Q_1$ | C | C | $\frac{12000}{19}\times10^{-6}$ [4] |
| $V_1$ | V | V | $3000/19$ [5] |
| $1/2$ | — | — | Fator numérico do formulário |

### 3. Substituição e cálculos

$$
U_1=\frac12\left(\frac{12000}{19}\times10^{-6}\ \mathrm C\right)\left(\frac{3000}{19}\ \mathrm V\right)
=\frac{18}{361}\ \mathrm J
$$

### 4. Resultado [7]

$$
\boxed{U_1\approx 0{,}049861495845\ \mathrm J}
$$

A energia é positiva.

**Ligação ao próximo passo:** Calcular a energia de $C_2$.


## 🟧 [8] Energia armazenada em $C_2$

**Objetivo:** Calcular a energia elétrica do condensador 2.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
E=\frac12 QV
$$

Carga e tensão já obtidas para $C_2$; hipóteses (X), (Y), (Z). Usamos $U_2$ como símbolo da energia $E$ do formulário.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $U_2$ | J | J | A calcular [8] |
| $Q_2$ | C | C | $\frac{12000}{19}\times10^{-6}$ [4] |
| $V_2$ | V | V | $800/19$ [6] |
| $1/2$ | — | — | Fator numérico do formulário |

### 3. Substituição e cálculos

$$
U_2=\frac12\left(\frac{12000}{19}\times10^{-6}\ \mathrm C\right)\left(\frac{800}{19}\ \mathrm V\right)
=\frac{24}{1805}\ \mathrm J
$$

### 4. Resultado [8]

$$
\boxed{U_2\approx 0{,}013296398892\ \mathrm J}
$$

A energia é positiva.

**Ligação ao próximo passo:** Calcular a energia de $C_3$.


## 🟧 [9] Energia armazenada em $C_3$

**Objetivo:** Calcular a energia elétrica do condensador 3.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
E=\frac12 QV
$$

Carga e tensão já obtidas para $C_3$; hipóteses (X), (Y), (Z). Usamos $U_3$ como símbolo da energia $E$ do formulário.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $U_3$ | J | J | A calcular [9] |
| $Q_3$ | C | C | $2{,}4\times10^{-3}$ [3] |
| $V_3$ | V | V | 200 ✅ (4) |
| $1/2$ | — | — | Fator numérico do formulário |

### 3. Substituição e cálculos

$$
U_3=\frac12(2{,}4\times10^{-3}\ \mathrm C)(200\ \mathrm V)
=240\times10^{-3}\ \mathrm J=0{,}24\ \mathrm J
$$

### 4. Resultado [9]

$$
\boxed{U_3\approx 0{,}24\ \mathrm J}
$$

A energia é positiva.

**Ligação ao próximo passo:** Somar as três energias.


## 🟧 [10] Energia total armazenada

**Objetivo:** Obter a resposta final, somando as energias dos três condensadores.

### 1. Fórmula original e justificação

Formulário.pdf, p. 1:

$$
E=\frac12 QV
$$

Contabilização das energias: $U_{tot}=U_1+U_2+U_3$.

«Energia total armazenada no circuito»; os três valores são as energias dos componentes físicos [7], [8], [9]. Hipótese (X). Não se soma novamente a energia do condensador equivalente, pois isso contaria a mesma energia duas vezes.

### 2. Valores e origens

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $U_{tot}$ | J | J | A calcular [10] |
| $U_1$ | J | J | $18/361$ [7] |
| $U_2$ | J | J | $24/1805$ [8] |
| $U_3$ | J | J | 0,24 [9] |

### 3. Substituição e cálculos

$$
U_{tot}=\frac{18}{361}\ \mathrm J+\frac{24}{1805}\ \mathrm J+0{,}24\ \mathrm J
$$

$$
U_{tot}=0{,}3031578947368\ldots\ \mathrm J
$$

### 4. Resultado [10]

$$
\boxed{U_{tot}\approx0{,}303\ \mathrm J}
$$

**Ligação ao próximo passo:** Confirmar o resultado através do condensador equivalente, dos nós e das unidades.


### Resposta final da alínea c)

$$
\boxed{U_{tot}=0{,}303\ \mathrm J\quad\text{(aproximadamente)}}
$$

**Comparação com o professor:** coincide com 0,303 J.

---

## 7. Verificação e interpretação física

### 7.1. Verificar a soma das tensões e o sinal das cargas

Pela definição de diferença de potencial, $V_{AB}=V_1+V_2$. Valores [5], [6]:

$$
V_1+V_2=\frac{3000}{19}\ \mathrm V+\frac{800}{19}\ \mathrm V=200\ \mathrm V
$$

Coincide com ✅ (4). O condensador menor (4 µF) fica sujeito à maior tensão porque, para a mesma carga em série, $V=Q/C$. Não se deve atribuir 200 V a cada condensador em série.

O nó M permanece neutro: $-Q_1+Q_2=0$. A e B possuem cargas terminais de módulos iguais e sinais contrários.

### 7.2. Verificação independente através do equivalente

**Fórmula original do Formulário.pdf, p. 1:** $E=\frac12 QV$, com $V=Q/C$. Por substituição, $U=\frac12 CV^2$. Aqui usamos o equivalente que representa a mesma rede vista entre A e B, com (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $U$ | J | J | A confirmar [10] |
| $C$ | F | F | $\frac{288}{19}\times10^{-6}$ [2] |
| $V$ | V | V | 200 ✅ (4) |
| $Q$ | C | C | Eliminado por substituição de $Q=CV$ |
| $1/2$ | — | — | Fator da expressão original |

$$
U=\frac12\left(\frac{288}{19}\times10^{-6}\ \mathrm F\right)(200\ \mathrm V)^2
=0{,}3031578947368\ldots\ \mathrm J
$$

O cálculo coincide com [10]. Para o exame, este é o método mais curto para calcular a energia total, quando já se conhece a capacidade equivalente.

### 7.3. Unidades, ordens de grandeza e coerência

| Grandeza | Verificação |
|---|---|
| Capacidade em série | O valor [1] é menor do que 4 µF e 15 µF |
| Capacidade em paralelo | O valor [2] é maior do que 12 µF e do que [1] |
| Carga | F × V = C; µF × V = µC |
| Tensão | C/F = V; as duas tensões em série somam 200 V |
| Energia | C × V = J; F × V² = J; todas as energias são positivas |

**Limitações do modelo:** não se conhecem tensões máximas admissíveis, perdas, fugas ou cargas iniciais. Por isso não se conclui se os condensadores reais suportariam as tensões calculadas. A resolução pressupõe o modelo ideal e o nó M inicialmente neutro, conforme (X), (Y), (Z). Os valores impressos são arredondados; não se arredondaram os resultados intermédios usados nas contas.

## 8. Resumo para o exame

| Pergunta | Resumo |
|---|---|
| Matéria? | Condensadores, associações em série e paralelo, carga elétrica e energia armazenada |
| Excertos relevantes? | «capacidade equivalente», «carga armazenada», «diferença de potencial ... 200V», «energia total armazenada» |
| Fórmulas? | Formulário.pdf, p. 1: $1/C_{eq}=\sum_i1/C_i$ (série); $C_{eq}=\sum_iC_i$ (paralelo); $V=Q/C$; $E=QV/2$ |
| Hipóteses? | (X) componentes ideais; (Y) nó interno neutro; (Z) tensão estabelecida de 200 V na b) e c) |
| Resposta a)? | $C_{eq}\approx15{,}16\ \mu\mathrm F$ |
| Resposta b)? | $Q_1=Q_2\approx632\ \mu\mathrm C$; $Q_3=2{,}4\ \mathrm{mC}$ |
| Resposta c)? | $U_{tot}\approx0{,}303\ \mathrm J$ |

**O que memorizar?**

1. Identificar nós, não apenas a posição dos símbolos no desenho. Dois condensadores em série partilham um nó interno sem derivação; em paralelo partilham os mesmos dois nós.
2. Em série (nó interno neutro), a carga é igual em módulo e as tensões somam-se; em paralelo a tensão é igual e as cargas terminais somam-se.
3. As fórmulas de capacidade equivalente são inversas das usadas para resistências: condensadores em série usam recíprocos; em paralelo somam-se diretamente.
4. Para obter energia em joules, usar unidades SI. A partir de $E=QV/2$ e $V=Q/C$, deduzir $U=CV^2/2$ em vez de memorizar outra expressão.
5. Não usar a tensão total em cada condensador em série; calcular as tensões individuais quando forem necessárias.

## 9. Fontes e utilização no VS Code

- **Formulário.pdf**, p. 1: associações de condensadores, $V=Q/C$ e energia $E=QV/2$.
- **Aula 4_5.pdf**, p. 4 (diapositivos 14–16), p. 5 (diapositivos 17–18), p. 6 (diapositivo 24): conceitos, associações e energia.
- **1_aula inicial.pdf**, p. 10 (diapositivo 19): prefixos do SI.
- Enunciado do exercício 21, fornecido na conversa: topologia, valores e respostas impressas.

Extraia o ZIP para uma pasta, mantendo o ficheiro Markdown e a imagem PNG na mesma localização. Abra `Exercicio_21_Resolucao.md` no VS Code e pressione **Ctrl + Shift + V**. As equações usam delimitadores LaTeX `$...$` e `$$...$$`; caso a matemática não seja renderizada, confirme que a pré-visualização Markdown tem suporte matemático ativo. O JPEG incluído é uma alternativa para abrir o esquema separadamente.
