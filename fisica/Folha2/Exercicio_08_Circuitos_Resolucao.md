![alt text](image-35.png)
![alt text](image-34.png)

## 1. Esboço visual — o que tenho, onde e o que procuro?

O circuito possui quatro nós principais (A, B, C e D), seis ramos resistivos e duas fontes. D é a designação que atribuí ao nó superior central, que não tem nome no enunciado. Os índices das resistências seguem os índices das correntes da figura. As setas laranja reproduzem os sentidos de referência da figura; só o cálculo permite confirmar os sentidos reais.

- **a)** 🟧 [1]–[6] correntes $i_1$ a $i_6$.
- **b)** 🟧 [7] tensão na resistência de 4 Ω; 🟧 [8] potência dissipada.
- **c)** 🟧 [9] $V_{AB}$; 🟧 [10] $V_{AC}$.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou inscrição da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Considere o circuito elétrico representado na figura ao lado.» | Rede fechada com nós, resistências e fontes | Leis de Kirchhoff para as correntes e tensões; lei de Ohm nas resistências |
| Figura: «3,0 Ω» (superior esquerda) | ✅ (1) $R_1=3,0\ \Omega$ | Queda de tensão no ramo A–D |
| Figura: «2,0 Ω» | ✅ (2) $R_2=2,0\ \Omega$ | Queda de tensão no ramo A–C |
| Figura: «4,0 Ω» | ✅ (3) $R_3=4,0\ \Omega$ | Queda de tensão no ramo D–B e potência pedida |
| Figura: «1,0 Ω» | ✅ (4) $R_4=1,0\ \Omega$ | Queda de tensão no ramo C–B |
| Figura: «3,0 Ω» (vertical central) | ✅ (5) $R_5=3,0\ \Omega$ | Queda de tensão no ramo D–C |
| Figura: «3,0 Ω» (inferior) | ✅ (6) $R_6=3,0\ \Omega$ | Queda de tensão no ramo exterior B–A |
| Figura: «5,0 V» | ✅ (7) $\mathcal E_2=5,0\ \mathrm V$; terminal positivo à esquerda | Ao percorrer A→C, atravessa-se a fonte de + para −: variação de −5 V |
| Figura: «10,0 V» | ✅ (8) $\mathcal E_6=10,0\ \mathrm V$; terminal positivo à esquerda | Ao percorrer B→A, atravessa-se de − para +: variação de +10 V |
| Figura: setas $i_1,i_2,i_3,i_4,i_5,i_6$ | ✅ (9) Referências A→D, A→C, D→B, C→B, D→C, B→A, respetivamente | Fixar sinais na lei dos nós e das malhas |
| «Determine a corrente elétrica em cada ramo do circuito.» | 🟧 [1]–[6] seis correntes, a calcular | Sistema de equações de Kirchhoff e lei de Ohm |
| «Qual a potência elétrica dissipada na resistência de 4,0 Ω.» | 🟧 [8] $P_{4\Omega}$, a calcular | Potência elétrica $P=VI$, com $V=RI$ |
| «Qual a tensão elétrica entre os pontos A e B e entre A e C?» | 🟧 [9] $V_{AB}$ e 🟧 [10] $V_{AC}$, a calcular | Soma algébrica das variações de potencial ao longo de um percurso |

**Importante:** as fontes não têm todas as resistências em série ou em paralelo. Por exemplo, no nó D a corrente divide-se pelos ramos D–B e D–C. A resistência central impede que se simplifique indiscriminadamente o circuito. Não se deve substituir a rede por uma única resistência antes de identificar as suas ligações.

### Conceitos das sebentas

- **Aula 4_5.pdf, página 2, diapositivo 6:** lei de Ohm e definição de resistência.
- **Página 2, diapositivo 8:** efeito de Joule e potência dissipada $P=VI$.
- **Página 3, diapositivo 9:** força eletromotriz e diferença de potencial nos terminais de uma fonte; na ausência de resistência interna, a tensão nos terminais coincide com a f.e.m.
- **Página 3, diapositivo 10:** leis dos nós e das malhas; a figura mostra a divisão da corrente num nó e explica que as variações de potencial numa malha fechada somam zero.
- **Página 3, diapositivos 11 e 12:** associações em série e em paralelo.

Um **nó** é um ponto de ligação onde a corrente pode dividir-se; um **ramo** liga dois nós; uma **malha** é um percurso fechado. A corrente convencional positiva segue o sentido de referência escolhido. Um resultado negativo indica que o sentido real é o oposto, não que o cálculo esteja errado.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fontes ideais, sem resistência interna | Figura não indica resistências internas | Usar as f.e.m. como tensões nos terminais |
| (Y) | Fios ideais e resistências óhmicas constantes | Componentes indicados apenas pelos valores de resistência | Identificar nós equipotenciais e aplicar $V=RI$ |
| (Z) | Regime estacionário de corrente contínua | Fontes contínuas, rede exclusivamente resistiva, pedido de correntes sem dependência temporal | Aplicar conservação de carga nos nós e energia nas malhas |
| (W) | $V_{XY}=V_X-V_Y$; setas de corrente da figura | Convenção explícita de notação; a figura fixa as referências das correntes | Interpretar sinais na alínea c) sem ambiguidades |

Não se impõe que todas as correntes sejam positivas. A ordem dos potenciais na alínea c) é especificada por (W); a expressão «entre» não explicita a polaridade de um voltímetro. A resposta impressa usa, aparentemente, ordens diferentes para os dois pares de pontos.

## 4. Fórmulas do formulário, símbolos e unidades

Todas as expressões físicas originais usadas abaixo constam do **Formulário.pdf, página 1**, consultado diretamente. As expressões específicas dos ramos são deduções algébricas dessas fórmulas, não fórmulas adicionais a memorizar.

### 4.1. Lei de Ohm

**Original (p. 1):**

$$V=RI$$

Justificação: resistências ✅ (1)–(6) e pedido de correntes e tensões. Hipótese (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Queda de tensão na resistência, com referência passiva | V |
| $R$ | Resistência elétrica | Ω |
| $I$ | Corrente elétrica | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | A calcular; em cada resistência $R_j i_j$ |
| $R$ | Ω | Ω | 3, 2, 4, 1, 3, 3; ✅ (1)–(6) |
| $I$ | A | A | 🟧 [1]–[6], a calcular |

### 4.2. Primeira lei de Kirchhoff — lei dos nós

**Original (p. 1):**

$$\sum_i I_i=0$$

Justificação: ligações dos seis ramos e setas ✅ (9). Hipóteses (Y), (Z). Escolhemos positivas as correntes que entram e negativas as que saem em cada equação.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I_i$ | Corrente algébrica no ramo $i$ | A |
| $i$ | Índice de ramo | Adimensional |
| $\sum_i I_i$ | Soma algébrica das correntes no nó | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_i$ | A | A | 🟧 [1]–[6], a calcular; referências ✅ (9) |
| $i$ | — | — | Índices dos ramos presentes no nó |
| $\sum_i I_i$ | A | A | 0, pela lei dos nós |

### 4.3. Segunda lei de Kirchhoff — lei das malhas

**Original (p. 1):**

$$\sum_i V_i=0$$

Justificação: rede fechada, fontes ✅ (7), (8) e resistências ✅ (1)–(6). Hipóteses (X), (Y), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i$ | Variação algébrica de potencial em cada elemento atravessado | V |
| $i$ | Índice do elemento | Adimensional |
| $\sum_i V_i$ | Soma das variações ao percorrer a malha | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_i$ | V | V | $\pm R_j i_j$ (Ohm), $\pm 5,0$ e $\pm 10,0$ ✅ (7), (8) |
| $i$ | — | — | Elementos de cada malha |
| $\sum_i V_i$ | V | V | 0, pela lei das malhas |

### 4.4. Potência elétrica

**Original (p. 1):**

$$P=VI$$

Justificação: pedido de potência dissipada na resistência de 4 Ω, ✅ (3). Hipóteses (Y), (Z). A tensão usada é a queda na resistência no sentido de referência da corrente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência dissipada | W |
| $V$ | Tensão na resistência | V |
| $I$ | Corrente na resistência | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P$ | W | W | 🟧 [8], a calcular |
| $V$ | V | V | 🟧 [7], a calcular |
| $I$ | A | A | 🟧 [3], a calcular |

Da substituição de $V=RI$ em $P=VI$ resulta $P=RI^2$. É uma dedução, aplicável a uma resistência óhmica, e não uma fórmula externa.

## 5. Tabelas por objeto — organização dos dados

Os valores das resistências e das fontes já estão no SI. Não há conversões numéricas de unidades a efetuar.

### Resistência R1 — A → D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_1$ | ✅ (1) | Já em SI | 3,0 Ω |
| Corrente | $i_1$ | 🟧 [1] | Sistema de Kirchhoff | A calcular |

### Resistência R2 — A → C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_2$ | ✅ (2) | Já em SI | 2,0 Ω |
| Corrente | $i_2$ | 🟧 [2] | Sistema de Kirchhoff | A calcular |

### Resistência R3 — D → B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_3$ | ✅ (3) | Já em SI | 4,0 Ω |
| Corrente | $i_3$ | 🟧 [3] | Sistema de Kirchhoff | A calcular |

### Resistência R4 — C → B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_4$ | ✅ (4) | Já em SI | 1,0 Ω |
| Corrente | $i_4$ | 🟧 [4] | Sistema de Kirchhoff | A calcular |

### Resistência R5 — D → C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_5$ | ✅ (5) | Já em SI | 3,0 Ω |
| Corrente | $i_5$ | 🟧 [5] | Sistema de Kirchhoff | A calcular |

### Resistência R6 — B → A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Resistência | $R_6$ | ✅ (6) | Já em SI | 3,0 Ω |
| Corrente | $i_6$ | 🟧 [6] | Sistema de Kirchhoff | A calcular |

### Fonte de 5 V (ramo A–C)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_2$ | ✅ (7) | Já em SI | 5,0 V |
| Polaridade | — | ✅ (7) | Leitura da placa longa | + à esquerda, − à direita |
| Corrente | $i_2$ | 🟧 [2] | Mesma corrente que R2, sem nó de divisão | A calcular |

### Fonte de 10 V (ramo exterior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| F.e.m. | $\mathcal E_6$ | ✅ (8) | Já em SI | 10,0 V |
| Polaridade | — | ✅ (8) | Leitura da placa longa | + à esquerda, − à direita |
| Corrente | $i_6$ | 🟧 [6] | Mesma corrente que R6, sem nó de divisão | A calcular |

### Conjunto do circuito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência em R3 | $P_{4\Omega}$ | 🟧 [8] | Lei de Ohm e potência | A calcular |
| Tensão A–B | $V_{AB}$ | 🟧 [9] | Diferença de potenciais | A calcular |
| Tensão A–C | $V_{AC}$ | 🟧 [10] | Diferença de potenciais | A calcular |

## 6. Resolução passo a passo

# Alínea a) Correntes em todos os ramos — 🟧 [1] a [6]

Como as seis correntes estão interligadas, resolvemos um único sistema para as obter em conjunto. Os números [1]–[6] identificam os seus resultados, não seis problemas independentes.

### 6.1. Fórmulas originais primeiro (Formulário, p. 1)

$$\sum_i I_i=0;\qquad \sum_i V_i=0;\qquad V=RI$$

### 6.2. Valores e origem

| Símbolo | Unidade | Valor ou condição | Origem |
|---|---|---|---|
| $i_1$ | A | A calcular | 🟧 [1] |
| $i_2$ | A | A calcular | 🟧 [2] |
| $i_3$ | A | A calcular | 🟧 [3] |
| $i_4$ | A | A calcular | 🟧 [4] |
| $i_5$ | A | A calcular | 🟧 [5] |
| $i_6$ | A | A calcular | 🟧 [6] |
| $R_1$ | Ω | 3,0 | ✅ (1) |
| $R_2$ | Ω | 2,0 | ✅ (2) |
| $R_3$ | Ω | 4,0 | ✅ (3) |
| $R_4$ | Ω | 1,0 | ✅ (4) |
| $R_5$ | Ω | 3,0 | ✅ (5) |
| $R_6$ | Ω | 3,0 | ✅ (6) |
| $\mathcal E_2$ | V | 5,0 | ✅ (7), (X) |
| $\mathcal E_6$ | V | 10,0 | ✅ (8), (X) |
| $V_i$ | V | A calcular: $\pm R_j i_j$ ou $\pm\mathcal E_j$ | Lei de Ohm, polaridades |
| $\sum I_i$ | A | 0 | Lei dos nós, (Z) |
| $\sum V_i$ | V | 0 | Lei das malhas, (Z) |
| $i,j$ (índices) | — | Elementos/ramos de cada equação | Notação auxiliar |

### 6.3. Construção das equações dos nós

**Fórmula original (p. 1):** $\sum_i I_i=0$.

| Nó | Correntes que entram (referência) | Correntes que saem (referência) | Substituição na lei |
|---|---|---|---|
| A | $i_6$ | $i_1,i_2$ | $i_6-i_1-i_2=0$ |
| D | $i_1$ | $i_3,i_5$ | $i_1-i_3-i_5=0$ |
| C | $i_2,i_5$ | $i_4$ | $i_2+i_5-i_4=0$ |
| B | $i_3,i_4$ | $i_6$ | $i_3+i_4-i_6=0$ (verificação) |

Todas as correntes estão ainda a calcular. Os sinais são determinados pelas setas ✅ (9), não pelo resultado que esperamos obter.

Isolamos três correntes para as substituir posteriormente:

$$\begin{aligned}i_6&=i_1+i_2 \\ i_5&=i_1-i_3 \\ i_4&=i_2+i_5=i_1+i_2-i_3\end{aligned}$$

O quarto nó não fornece uma equação independente: substituindo estas relações na equação de B, obtém-se uma identidade. Precisamos de três equações de malha para completar o sistema.

### 6.4. Construção das equações das malhas

**Fórmulas originais (p. 1):** $\sum_i V_i=0$ e $V=RI$.

Ao percorrer uma resistência no sentido de referência da corrente, escrevemos $-Ri$; em sentido contrário, $+Ri$. Ao atravessar uma fonte de − para +, escrevemos $+\mathcal E$; de + para −, $-\mathcal E$. O sentido de percurso é livre, desde que mantido do princípio ao fim.

#### Malha M1: A → D → C → A

| Elemento | Percurso | Variação de potencial | Valor e origem |
|---|---|---|---|
| R1 | A→D, com $i_1$ | $-R_1i_1$ | $-(3,0\ \Omega)i_1$ ✅ (1) |
| R5 | D→C, com $i_5$ | $-R_5i_5$ | $-(3,0\ \Omega)i_5$ ✅ (5) |
| Fonte de 5 V | C→A, − para + | $+\mathcal E_2$ | +5,0 V ✅ (7) |
| R2 | C→A, contra $i_2$ | $+R_2i_2$ | $+(2,0\ \Omega)i_2$ ✅ (2) |

Substituição (cada termo tem unidade V; nas equações seguintes os coeficientes estão em Ω e as correntes em A):

$$-3i_1-3i_5+5+2i_2=0$$

Substituindo $i_5=i_1-i_3$:

$$\begin{aligned}-3i_1-3(i_1-i_3)+5+2i_2&=0\\6i_1-2i_2-3i_3&=5\end{aligned}$$

#### Malha M2: D → B → C → D

| Elemento | Percurso | Variação | Valor e origem |
|---|---|---|---|
| R3 | D→B, com $i_3$ | $-R_3i_3$ | $-(4,0\ \Omega)i_3$ ✅ (3) |
| R4 | B→C, contra $i_4$ | $+R_4i_4$ | $+(1,0\ \Omega)i_4$ ✅ (4) |
| R5 | C→D, contra $i_5$ | $+R_5i_5$ | $+(3,0\ \Omega)i_5$ ✅ (5) |

$$-4i_3+i_4+3i_5=0$$

$$\begin{aligned}-4i_3+(i_1+i_2-i_3)+3(i_1-i_3)&=0\\4i_1+i_2-8i_3&=0\end{aligned}$$

#### Malha M3: A → C → B → A

| Elemento | Percurso | Variação | Valor e origem |
|---|---|---|---|
| R2 | A→C, com $i_2$ | $-R_2i_2$ | $-(2,0\ \Omega)i_2$ ✅ (2) |
| Fonte de 5 V | A→C, + para − | $-\mathcal E_2$ | −5,0 V ✅ (7) |
| R4 | C→B, com $i_4$ | $-R_4i_4$ | $-(1,0\ \Omega)i_4$ ✅ (4) |
| Fonte de 10 V | B→A, − para + | $+\mathcal E_6$ | +10,0 V ✅ (8) |
| R6 | B→A, com $i_6$ | $-R_6i_6$ | $-(3,0\ \Omega)i_6$ ✅ (6) |

$$-2i_2-5-i_4+10-3i_6=0$$

$$\begin{aligned}-2i_2-5-(i_1+i_2-i_3)+10-3(i_1+i_2)&=0\\4i_1+6i_2-i_3&=5\end{aligned}$$

### 6.5. Resolver o sistema — resultados [1]–[6]

As equações resultam das fórmulas do formulário (p. 1). Não há uma nova fórmula física nesta etapa: apenas álgebra. Todas as correntes continuam a calcular.

$$\begin{cases}6i_1-2i_2-3i_3=5 &(M1)\\4i_1+i_2-8i_3=0 &(M2)\\4i_1+6i_2-i_3=5 &(M3)\end{cases}$$

Isolamos $i_2$ em M2:

$$i_2=8i_3-4i_1$$

Substituímos em M1 e M3, respetivamente:

$$\begin{aligned}6i_1-2(8i_3-4i_1)-3i_3&=5\\14i_1-19i_3&=5\\4i_1+6(8i_3-4i_1)-i_3&=5\\-20i_1+47i_3&=5\end{aligned}$$

Multiplicamos a primeira equação reduzida por 10 e a segunda por 7:

$$\begin{cases}140i_1-190i_3=50\\-140i_1+329i_3=35\end{cases}$$

Somando ambas, cancelamos $i_1$ e obtemos $139i_3=85$. Esta relação permite voltar à primeira equação reduzida e calcular $i_1$ sem arredondar:

$$i_1=\frac{5+19(85/139)}{14}=\frac{165}{139}\ \mathrm A$$

🟧 **[1]** $i_1=165/139\ \mathrm A\approx1,187050\ \mathrm A$.

Usamos M2, com $i_3=85/139\ \mathrm A$, para obter:

$$i_2=8\frac{85}{139}-4\frac{165}{139}=\frac{20}{139}\ \mathrm A$$

🟧 **[2]** $i_2=20/139\ \mathrm A\approx0,143885\ \mathrm A$.

Registamos a corrente determinada pela eliminação:

🟧 **[3]** $i_3=85/139\ \mathrm A\approx0,611511\ \mathrm A$.

Pelas relações da lei dos nós (já deduzidas), obtemos as restantes correntes na sequência:

$$i_4=i_1+i_2-i_3=\frac{165+20-85}{139}=\frac{100}{139}\ \mathrm A$$

🟧 **[4]** $i_4=100/139\ \mathrm A\approx0,719424\ \mathrm A$.

$$i_5=i_1-i_3=\frac{165-85}{139}=\frac{80}{139}\ \mathrm A$$

🟧 **[5]** $i_5=80/139\ \mathrm A\approx0,575540\ \mathrm A$.

$$i_6=i_1+i_2=\frac{165+20}{139}=\frac{185}{139}\ \mathrm A$$

🟧 **[6]** $i_6=185/139\ \mathrm A\approx1,330935\ \mathrm A$.

Os seis resultados são positivos: o sentido real de todas as correntes coincide com o sentido indicado pelas setas do enunciado.

### Resposta final da alínea a)

| Corrente | Valor arredondado | Sentido real | Professor |
|---|---:|---|---:|
| 🟧 [1] $i_1$ | 1,19 A | A→D | 1,19 A |
| 🟧 [2] $i_2$ | 0,14 A | A→C | 0,14 A |
| 🟧 [3] $i_3$ | 0,61 A | D→B | 0,61 A |
| 🟧 [4] $i_4$ | 0,72 A | C→B | 0,72 A |
| 🟧 [5] $i_5$ | 0,58 A | D→C | 0,58 A |
| 🟧 [6] $i_6$ | 1,33 A | B→A | 1,33 A |

**Coincidem todas com as respostas publicadas.** Conservamos as frações exatas para as restantes alíneas.

# Alínea b) Potência dissipada na resistência de 4,0 Ω

A resistência de 4 Ω é R3. Não devemos usar a corrente total $i_6$: a corrente que efetivamente atravessa esta resistência é $i_3$.

### 🟧 [7] Determinar a tensão em R3

**Fórmula original (Formulário, p. 1):** $V=RI$.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $V_{DB}$ | V | A calcular [7] |
| $R_3$ | Ω | 4,0 ✅ (3) |
| $i_3$ | A | $85/139$ 🟧 [3] |

Aplicando a hipótese (Y) e o sentido D→B:

$$V_{DB}=R_3i_3=(4,0\ \Omega)\left(\frac{85}{139}\ \mathrm A\right)=\frac{340}{139}\ \mathrm V$$

**Resultado [7]:** $V_{DB}\approx2,446043\ \mathrm V$. D está a potencial superior a B. Este valor será utilizado no cálculo da potência.

### 🟧 [8] Calcular a potência elétrica dissipada

**Fórmula original (Formulário, p. 1):** $P=VI$.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $P_{4\Omega}$ | W | A calcular [8] |
| $V$ | V | $340/139$ 🟧 [7] |
| $I$ | A | $85/139$ 🟧 [3] |

Substituição, cálculo e resultado:

$$P_{4\Omega}=\left(\frac{340}{139}\ \mathrm V\right)\left(\frac{85}{139}\ \mathrm A\right)=\frac{28900}{19321}\ \mathrm W\approx1,49578\ \mathrm W$$

### Resposta final da alínea b)

$$\boxed{P_{4\Omega}\approx1,5\ \mathrm W}$$

🟧 [8] Coincide com o professor. A potência positiva traduz energia elétrica transformada em calor na resistência. Usaremos agora as correntes para determinar os potenciais.

# Alínea c) Tensões entre A e B e entre A e C

A diferença de potencial é uma grandeza com sinal. Adotamos (W): $V_{XY}=V_X-V_Y$. Ao percorrer X→Y, a soma das variações de potencial é $V_Y-V_X$, ou seja, o **oposto** de $V_{XY}$. Esta distinção é essencial neste exercício.

### 🟧 [9] Determinar $V_{AB}$

**Fórmulas originais (Formulário, p. 1):** $V=RI$ e $\sum_i V_i=0$.

Percurso escolhido: A→D→B. Pela lei das malhas, a soma das variações entre dois pontos não depende do percurso (modelo estacionário). Neste percurso só existem R1 e R3.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $V_{AB}=V_A-V_B$ | V | A calcular [9] |
| $R_1$ | Ω | 3,0 ✅ (1) |
| $i_1$ | A | $165/139$ 🟧 [1] |
| $R_3$ | Ω | 4,0 ✅ (3) |
| $i_3$ | A | $85/139$ 🟧 [3] |
| $V_A,V_B$ | V | Potenciais individuais dependem do zero escolhido; cancelados na diferença | Convenção (W) |

Percorrendo A→D→B no sentido das duas correntes, ambas as variações são negativas:

$$V_B-V_A=-R_1i_1-R_3i_3$$

Invertendo a ordem para obter a incógnita:

$$\begin{aligned}V_{AB}&=R_1i_1+R_3i_3\\&=(3\ \Omega)(165/139\ \mathrm A)+(4\ \Omega)(85/139\ \mathrm A)\\&=\frac{495+340}{139}\ \mathrm V=\frac{835}{139}\ \mathrm V\end{aligned}$$

**Resultado [9]:** $V_{AB}\approx+6,007194\ \mathrm V$. Portanto $V_{BA}\approx-6,007194\ \mathrm V$.

### 🟧 [10] Determinar $V_{AC}$

**Fórmulas originais (Formulário, p. 1):** $V=RI$ e $\sum_i V_i=0$.

Percurso A→C pelo ramo que contém a resistência de 2 Ω e a fonte de 5 V. Atravessamos a resistência no sentido de $i_2$ e a fonte do terminal positivo para o negativo.

| Símbolo | Unidade SI/escolhida | Valor e origem |
|---|---|---|
| $V_{AC}=V_A-V_C$ | V | A calcular [10] |
| $R_2$ | Ω | 2,0 ✅ (2) |
| $i_2$ | A | $20/139$ 🟧 [2] |
| $\mathcal E_2$ | V | 5,0 ✅ (7), (X) |
| $V_A,V_C$ | V | Potenciais individuais dependem do zero escolhido; cancelados na diferença | Convenção (W) |

$$V_C-V_A=-R_2i_2-\mathcal E_2$$

Isolamos a diferença pedida:

$$\begin{aligned}V_{AC}&=R_2i_2+\mathcal E_2\\&=(2\ \Omega)(20/139\ \mathrm A)+5,0\ \mathrm V\\&=\frac{40+695}{139}\ \mathrm V=\frac{735}{139}\ \mathrm V\end{aligned}$$

**Resultado [10]:** $V_{AC}\approx+5,287770\ \mathrm V$.

### Resposta final da alínea c)

Com a convenção explícita (W):

$$\boxed{V_{AB}\approx+6,0\ \mathrm V;\qquad V_{AC}\approx+5,3\ \mathrm V}$$

| Grandeza | Nosso resultado | Resposta impressa | Comparação |
|---|---:|---:|---|
| Diferença entre A e B [9] | $V_A-V_B\approx+6,0$ V | −6,0 V | O valor impresso coincide com $V_B-V_A$, não com $V_A-V_B$ |
| Diferença entre A e C [10] | $V_A-V_C\approx+5,3$ V | +5,3 V | Coincide com a convenção (W) |

**Atenção:** o enunciado diz apenas «entre» e não escreve $V_{AB}$ nem especifica a ligação das pontas de um voltímetro. Por isso, não se pode afirmar com certeza que o sinal impresso seja uma gralha; pode representar a ordem B→A. Contudo, não corresponde a uma convenção única de subtração para ambos os pares tal como enumerados. Num exame, escreva explicitamente $V_A-V_B=+6,0\ \mathrm V$ e $V_B-V_A=-6,0\ \mathrm V$, evitando ambiguidades.

## 7. Verificação e interpretação física

### 7.1. Verificação da conservação de carga

Fórmula do formulário, p. 1: $\sum_i I_i=0$. No nó B, que não foi utilizado para resolver o sistema:

$$i_3+i_4-i_6=\frac{85+100-185}{139}\ \mathrm A=0\ \mathrm A$$

Nos outros nós, as relações também se verificam: A: $185-165-20=0$; D: $165-85-80=0$; C: $20+80-100=0$ (numeradores sobre 139 A).

### 7.2. Confirmação das tensões por outros percursos

Pela lei de Ohm e lei das malhas (p. 1), percorrendo o ramo exterior B→A:

$$V_A-V_B=10-3i_6=10-\frac{555}{139}=\frac{835}{139}\ \mathrm V$$

Pelo percurso A→D→C:

$$V_A-V_C=3i_1+3i_5=\frac{495+240}{139}=\frac{735}{139}\ \mathrm V$$

Ambos os resultados são exatamente iguais aos anteriores. Se escolhermos $V_B=0$ V como referência conveniente, então $V_A=835/139$ V, $V_C=100/139$ V e $V_D=340/139$ V. A está a potencial superior a B e C.

### 7.3. Conservação de energia

Dedução de $P=VI$ e $V=RI$ (formulário, p. 1): a potência dissipada em cada resistência é $Ri^2$. As correntes têm os sentidos já confirmados; na fonte de 10 V a corrente entra no terminal negativo, pelo que esta fornece energia. Na de 5 V entra no positivo, pelo que esta absorve energia.

$$P_{\mathrm{fornecida}}=10\frac{185}{139}=\frac{1850}{139}\ \mathrm W$$

$$P_{\mathrm{absorvida,fonte}}=5\frac{20}{139}=\frac{100}{139}\ \mathrm W$$

A soma das potências das seis resistências é:

$$\begin{aligned}P_{\mathrm{res}}&=\frac{3(165)^2+2(20)^2+4(85)^2+1(100)^2+3(80)^2+3(185)^2}{139^2}\ \mathrm W\\&=\frac{243250}{19321}\ \mathrm W=\frac{1750}{139}\ \mathrm W\end{aligned}$$

Logo a potência fornecida é exatamente a soma da potência absorvida pela outra fonte e pelas resistências. Esta verificação confirma inclusive as polaridades.

### 7.4. Unidades e coerência

| Expressão | Unidades | Verificação |
|---|---|---|
| $RI$ | Ω·A = V | Correta |
| $VI$ | V·A = W | Correta |
| Lei dos nós | A | Soma nula |
| Lei das malhas | V | Soma nula |

O modelo considera fontes ideais; resistências internas não indicadas modificariam os resultados. O cálculo foi feito com valores exatos até ao arredondamento final.

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | «Circuito elétrico», «corrente em cada ramo», «potência dissipada» e «tensão entre pontos»: corrente contínua, Kirchhoff, Ohm e efeito de Joule. |
| Fórmulas? | $\sum I_i=0$, $\sum V_i=0$, $V=RI$, $P=VI$ — todas na p. 1 do formulário. |
| Hipóteses? | Fontes e fios ideais, resistências óhmicas constantes, regime estacionário e convenção de sinais explícita. |
| a) | $i_1=1,19$ A; $i_2=0,14$ A; $i_3=0,61$ A; $i_4=0,72$ A; $i_5=0,58$ A; $i_6=1,33$ A. |
| b) | $P_{4\Omega}=1,5$ W. |
| c) | $V_A-V_B=+6,0$ V (ou $V_B-V_A=-6,0$ V); $V_A-V_C=+5,3$ V. |

**O que memorizar?** Identificar os nós e as malhas; a placa longa da fonte é o terminal positivo; nas resistências percorridas no sentido da corrente, o potencial diminui; numa fonte atravessada de − para +, o potencial aumenta. Escrever as leis de Kirchhoff antes de substituir valores. Resolver as equações sem arredondamentos intermédios. Para a potência, usar a corrente do componente pedido. Para uma tensão, definir sempre a ordem dos dois potenciais.

## 9. Entrega para VS Code

Ficheiros: `Exercicio_08_Circuitos_Resolucao.md`, `Esquema_Exercicio_08_Circuitos.png` (referência relativa no início) e `Esquema_Exercicio_08_Circuitos.jpg` (alternativa de visualização). Extraia o ZIP para uma pasta, abra o Markdown e pressione `Ctrl + Shift + V`.
