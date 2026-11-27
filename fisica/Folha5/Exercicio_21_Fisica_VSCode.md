![alt text](image-8.png)
![alt text](image-7.png)

**Leitura do desenho:** o calor atravessa, de fora para dentro, a **madeira** e depois a **espuma**. O desenho representa uma secção de uma face da caixa; na alínea **c)** é preciso contabilizar o calor que entra pelas **seis faces**.

**O que se pede, associado à ordem de cálculo:**

- **a)** taxa de transferência de calor por face: $q_{\mathrm{face}}=?$ → **🟧 [4]**;
- **b)** temperatura de separação madeira/espuma: $T_{m/e}=?$ → **🟧 [5]**;
- **c)** duração do gelo: $\Delta t=?$ → **🟧 [7]**.

As referências intermédias **[1]**, **[2]**, **[3]** e **[6]** serão calculadas antes de serem utilizadas. O esquema não está à escala.

---

## 2. Fundamentação física — Provar as fórmulas pelo enunciado

### 2.1. Excertos literais, dados numerados e consequências

| Excerto do enunciado | Significado físico, símbolo e dado | Consequência para a fórmula |
|---|---|---|
| «arestas são todas iguais» | ✅ **(1)** A caixa é cúbica. | A geometria permite dividir a área total pelas seis faces iguais. **Não justifica, por si só, a fórmula da condução.** |
| «área superficial total de 0,75 m²» | ✅ **(2)** $A_{\mathrm{total}}=0,75\ \mathrm{m^2}$. | Com **(1)**, permite determinar $A_{\mathrm{face}}$, necessário em $R=\Delta x/(kA)$. |
| «madeira com uma espessura de 1 cm» | ✅ **(3)** $\Delta x_m=1\ \mathrm{cm}$. | A espessura aparece na resistência térmica por condução. |
| «espuma de poliuretano com uma espessura de 2 cm» | ✅ **(4)** $\Delta x_e=2\ \mathrm{cm}$. | Permite calcular a resistência da segunda camada. |
| «mantidas a 0 °C» | ✅ **(5)** $T_i=0\ ^\circ\mathrm C$ (interior). | Permite obter a diferença de temperatura na parede. |
| «calor de fusão do gelo é de 3,34×10⁵ J/kg» | ✅ **(6)** $\lambda=3,34\times10^5\ \mathrm{J/kg}$. | Com a massa do gelo, justifica usar **$Q=m\lambda$**. |
| «condutividade térmica da madeira é de 0,12 W/(m·K)» | ✅ **(7)** $k_m=0,12\ \mathrm{W/(m\cdot K)}$. | Juntamente com **(2)** e **(3)**, permite calcular $R_m$. |
| «condutividade térmica da espuma ... 0,10 W/(m·K)» | ✅ **(8)** $k_e=0,10\ \mathrm{W/(m\cdot K)}$. | Juntamente com **(2)** e **(4)**, permite calcular $R_e$. |
| «temperatura exterior mantém-se a 30 °C» | ✅ **(9)** $T_o=30\ ^\circ\mathrm C$. | Com **(5)**, determina $\Delta T=30\ \mathrm K$. |
| «só coloca 2,5 kg de gelo» | ✅ **(10)** $m=2,5\ \mathrm{kg}$. | Com **(6)**, permite calcular a energia para derreter o gelo. |
| «fluxo de calor através de uma face» | Pretende-se **potência térmica por face**, $q_{\mathrm{face}}$. | A combinação **área + espessuras + condutividades + temperaturas** justifica a condução térmica. |
| «temperatura na zona de interface madeira/espuma» | Incógnita $T_{m/e}$. | A partir da taxa de calor, calcularemos a queda de temperatura na madeira. |
| «durante quanto tempo (em horas)» | Incógnita $\Delta t$. | É preciso relacionar energia de fusão e taxa de entrada de calor: **$q=\Delta Q/\Delta t$**. |

**Porque são duas camadas em série?** «Exterior de madeira» e «internamente revestidas com espuma» implicam que o calor que entra pela mesma face atravessa primeiro a madeira e depois a espuma. Isto justifica estudar as duas resistências em série **sob as hipóteses abaixo**.

**Conceitos:**

- **Condução:** passagem de energia através de um material devido a diferenças de temperatura; consultar `Aula_10_11_12.pdf`, **página 5**.
- **Resistência térmica:** dificuldade oferecida à condução; as associações em série aparecem em `Aula_10_11_12.pdf`, **página 7**.
- **Calor latente de fusão:** energia absorvida para transformar gelo em água sem alterar a temperatura durante a mudança de estado; consultar `Aula_10_11_12.pdf`, **página 4**.

### 2.2. Hipóteses implícitas

| Referência | Hipótese (não é um facto dado) | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | A área de condução é aproximadamente a mesma na madeira e na espuma de cada face; desprezam-se os cantos e as diferenças entre a área externa e interna. | O enunciado dá apenas a área superficial total. | Para usar $A_{\mathrm{face}}$ nas duas resistências. |
| **(Y)** | Transferência aproximadamente unidimensional e estacionária em cada face, com contacto térmico perfeito; desprezam-se as resistências de convecção superficial. | Não se fornecem propriedades de contacto, convecção ou evolução temporal. | Para somar as resistências em série e igualar as taxas em ambas as camadas. |
| **(Z)** | Na alínea c), as seis faces recebem calor nas mesmas condições de temperatura e materiais. | A caixa é cúbica, toda revestida e tem a área total fornecida. | Para escrever $q_{\mathrm{total}}=6q_{\mathrm{face}}$. |
| **(W)** | Enquanto há gelo, o interior mantém-se a 0 °C; todo o calor que entra é usado para fundir os 2,5 kg de gelo, desprezando o aquecimento da caixa, das bebidas e outras trocas. | O problema descreve gelo e água a 0 °C e pede um tempo aproximado. | Para identificar a energia recebida com o calor latente de fusão. |

A constância das temperaturas e o regime estacionário são aproximações do **modelo**, e não consequências demonstradas pela ausência de informação temporal.

---

## 3. Fórmulas do `Formulário.pdf`: primeiro SI, depois valores

### 3.1. Resistência térmica por condução — página 2

**Expressão original:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

Justificação: pedido de fluxo pela parede e dados **(2), (3), (4), (7), (8)**; hipóteses **(X)** e **(Y)**.

**Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular à condução | m² |

**Unidades escolhidas, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $R$ | K/W | K/W | Madeira **🟧 [2]**, espuma **🟧 [3]**: a calcular. |
| $\Delta x$ | m | m | Madeira: 1 cm **(3)**, a converter; espuma: 2 cm **(4)**, a converter. |
| $k$ | W/(m·K) | W/(m·K) | Madeira 0,12 **(7)**; espuma 0,10 **(8)**. |
| $A$ | m² | m² | **🟧 [1]**: área de uma face, ainda a calcular de **(1)** e **(2)**. |

### 3.2. Taxa de condução — página 2

**Expressão original:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

Justificação: «fluxo de calor através de uma face», temperaturas **(5)** e **(9)**, e dimensões e condutividades **(2), (3), (4), (7), (8)**; hipóteses **(X)** e **(Y)**.

**Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |

**Unidades escolhidas, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | W | W | **🟧 [4]**: taxa de calor por face, a calcular. |
| $k$ | W/(m·K) | W/(m·K) | **(7)** ou **(8)**. |
| $A$ | m² | m² | **🟧 [1]**, a calcular. |
| $\Delta T$ | K | K | Diferença total: **(9) − (5)**; diferença de cada camada ainda desconhecida. |
| $\Delta x$ | m | m | **(3)** ou **(4)**, após conversão. |

**Dedução da soma em série, a partir das duas fórmulas do formulário:**

$$
R=\frac{\Delta x}{kA}\quad\Rightarrow\quad kA=\frac{\Delta x}{R}
$$

$$
q=kA\frac{\Delta T}{\Delta x}=\frac{\Delta T}{R}
\quad\Rightarrow\quad\Delta T=qR
$$

Pela hipótese **(Y)**, a mesma taxa $q$ atravessa a madeira e a espuma, e as duas quedas de temperatura somam-se:

$$
qR_{\mathrm{eq}}=qR_m+qR_e
\quad\Rightarrow\quad
\boxed{R_{\mathrm{eq}}=R_m+R_e}
$$

**Nota:** a associação em série e $q=\Delta T/R$ são **relações deduzidas**, não novas fórmulas físicas introduzidas de fora do formulário.

### 3.3. Calor de fusão — página 2

**Expressão original:**

$$
\boxed{Q=m\lambda}
$$

Justificação: «calor de fusão do gelo» **(6)** e «2,5 kg» **(10)**; hipótese **(W)**.

**Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $Q$ | Energia para a mudança de estado | J |
| $m$ | Massa de gelo | kg |
| $\lambda$ | Calor latente de fusão | J/kg |

**Unidades escolhidas, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $Q$ | J | J | **🟧 [6]**: a calcular. |
| $m$ | kg | kg | 2,5 kg — **(10)**. |
| $\lambda$ | J/kg | J/kg | $3,34\times10^5$ — **(6)**. |

### 3.4. Taxa de calor e intervalo de tempo — página 2

**Expressão original:**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

Justificação: «durante quanto tempo» e a energia necessária à fusão **(6)**. Aqui, $\Delta Q$ será numericamente igual ao calor de fusão $Q$ calculado em **[6]**, por **(W)**.

**Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Taxa de entrada de calor | W = J/s |
| $\Delta Q$ | Energia transferida durante o intervalo | J |
| $\Delta t$ | Intervalo de tempo | s |

**Unidades escolhidas, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | W | W | Entrada total pelas seis faces: a calcular em **[7]** a partir de **[4]** e **(Z)**. |
| $\Delta Q$ | J | J | Igual a $Q$ de fusão, que será **[6]**, sob **(W)**. |
| $\Delta t$ | s | s, depois h | **🟧 [7]**: incógnita final, a calcular. |

---

## 4. Tabelas por objeto e conversões

### 4.1. Caixa cúbica

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Número de faces iguais | $n$ | Cubo — **(1)** | Relação geométrica | 6 |
| Área total | $A_{\mathrm{total}}$ | 0,75 m² — **(2)** | Nenhuma | 0,75 m² |
| Área de uma face | $A_{\mathrm{face}}$ | Não fornecida | **🟧 [1]**: $A_{\mathrm{total}}/6$ | A calcular |

### 4.2. Madeira (camada exterior de cada face)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_m$ | 1 cm — **(3)** | $1/100$ | 0,010 m |
| Condutividade | $k_m$ | 0,12 W/(m·K) — **(7)** | Nenhuma | 0,12 W/(m·K) |
| Área | $A$ | Área por face | **🟧 [1]** | A calcular |
| Resistência | $R_m$ | Não fornecida | **🟧 [2]** | A calcular |

### 4.3. Espuma de poliuretano (camada interior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_e$ | 2 cm — **(4)** | $2/100$ | 0,020 m |
| Condutividade | $k_e$ | 0,10 W/(m·K) — **(8)** | Nenhuma | 0,10 W/(m·K) |
| Área | $A$ | Área por face | **🟧 [1]** | A calcular |
| Resistência | $R_e$ | Não fornecida | **🟧 [3]** | A calcular |

### 4.4. Interior, exterior e gelo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Temperatura exterior | $T_o$ | 30 °C — **(9)** | Nenhuma | 30 °C |
| Temperatura interior | $T_i$ | 0 °C — **(5)** | Nenhuma | 0 °C |
| Diferença exterior–interior | $\Delta T$ | **(9)** e **(5)** | $30-0$ | 30 K |
| Massa de gelo | $m$ | 2,5 kg — **(10)** | Nenhuma | 2,5 kg |
| Calor latente | $\lambda$ | $3,34\times10^5\ \mathrm{J/kg}$ — **(6)** | Nenhuma | $3,34\times10^5\ \mathrm{J/kg}$ |
| Calor de fusão | $Q$ | Não fornecido | **🟧 [6]** | A calcular |

**Conversões importantes:** $1\ \mathrm{cm}=0,01\ \mathrm m$ e uma **diferença** de $30\ ^\circ\mathrm C$ equivale a $30\ \mathrm K$; não estamos a converter uma temperatura absoluta.

---

## 5. Resolução — fórmula, valores, substituição, cálculo, resultado e ligação

### 🟧 [1] Área de uma face

**Objetivo:** obter a área usada nas resistências da madeira e da espuma.

**Relação geométrica do cubo** (não é uma fórmula física adicional):

$$
A_{\mathrm{total}}=6A_{\mathrm{face}}
\quad\Rightarrow\quad
A_{\mathrm{face}}=\frac{A_{\mathrm{total}}}{6}
$$

| Símbolo | Valor e origem |
|---|---|
| $A_{\mathrm{face}}$ | **[1]**, a calcular, em m² |
| $A_{\mathrm{total}}$ | 0,75 m² — **(2)** |
| Número de faces | 6 — **(1)** |

**Substituição e cálculo:**

$$
A_{\mathrm{face}}=\frac{0,75\ \mathrm{m^2}}6
$$

$$
\boxed{[1]\quad A_{\mathrm{face}}=0,125\ \mathrm{m^2}}
$$

**Ligação:** entra nas resistências **[2]** e **[3]**, sob **(X)**.

### 🟧 [2] Resistência térmica da madeira

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_m$ | **[2]**, a calcular em K/W |
| $\Delta x_m$ | 0,010 m — **(3)** convertido |
| $k_m$ | 0,12 W/(m·K) — **(7)** |
| $A$ | 0,125 m² — **[1]** |

**Substituição:**

$$
R_m=\frac{0,010\ \mathrm m}{0,12\ \mathrm{W/(m\cdot K)}\times0,125\ \mathrm{m^2}}
$$

**Cálculo:**

$$
R_m=\frac{0,010}{0,015}=0,666666\ldots\ \mathrm{K/W}
$$

$$
\boxed{[2]\quad R_m\approx0,6667\ \mathrm{K/W}}
$$

**Ligação:** será somada à resistência da espuma em **[4]**, sob **(Y)**.

### 🟧 [3] Resistência térmica da espuma

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_e$ | **[3]**, a calcular em K/W |
| $\Delta x_e$ | 0,020 m — **(4)** convertido |
| $k_e$ | 0,10 W/(m·K) — **(8)** |
| $A$ | 0,125 m² — **[1]** |

**Substituição:**

$$
R_e=\frac{0,020\ \mathrm m}{0,10\ \mathrm{W/(m\cdot K)}\times0,125\ \mathrm{m^2}}
$$

**Cálculo:**

$$
R_e=\frac{0,020}{0,0125}
$$

$$
\boxed{[3]\quad R_e=1,6000\ \mathrm{K/W}}
$$

**Ligação:** permite calcular a resistência total de uma face e, daí, o calor que entra.

### 🟧 [4] Alínea a) — Taxa de calor que atravessa uma face

**Objetivo:** determinar o calor recebido por segundo através de **uma face**.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relações deduzidas**, sob **(Y)**:

$$
R_{\mathrm{eq,face}}=R_m+R_e
\qquad\text{e}\qquad
q_{\mathrm{face}}=\frac{\Delta T}{R_{\mathrm{eq,face}}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{eq,face}}$ | A calcular em **[4]** a partir de **[2]** e **[3]** |
| $R_m$ | $2/3\ \mathrm{K/W}$ — **[2]**, sem arredondar |
| $R_e$ | 1,6000 K/W — **[3]** |
| $q_{\mathrm{face}}$ | **[4]**, incógnita da alínea a), em W |
| $\Delta T$ | $30-0=30\ \mathrm K$, dados **(9)** e **(5)** |

**Resistência equivalente (substituição e cálculo):**

$$
R_{\mathrm{eq,face}}=\frac23+1,6
=\frac{34}{15}\ \mathrm{K/W}
\approx2,26667\ \mathrm{K/W}
$$

**Taxa de calor (substituição):**

$$
q_{\mathrm{face}}=
\frac{30\ \mathrm K}{(34/15)\ \mathrm{K/W}}
$$

**Cálculo:**

$$
q_{\mathrm{face}}=\frac{450}{34}\ \mathrm W
=13,235294\ldots\ \mathrm W
$$

$$
\boxed{[4]\quad q_{\mathrm{face}}\approx13,24\ \mathrm W}
$$

**Resposta a):** cerca de **13,24 W por face** (com precisão conservada). A solução do professor indica **13,21**, mas coloca **K/W**, unidade que não corresponde a uma taxa de calor. A comparação detalhada está na secção 6.

**Ligação:** **[4]** é usado para calcular a queda de temperatura na madeira e, na alínea c), a potência que entra pelas seis faces.

### 🟧 [5] Alínea b) — Temperatura na interface madeira/espuma

**Objetivo:** saber a temperatura depois de o calor atravessar a madeira, do exterior para o interior.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação deduzida:** $\Delta T_m=q_{\mathrm{face}}R_m$. Como a madeira é exterior, sob **(Y)**:

$$
T_{m/e}=T_o-q_{\mathrm{face}}R_m
$$

| Símbolo | Valor e origem |
|---|---|
| $T_{m/e}$ | **[5]**, incógnita em °C |
| $T_o$ | 30 °C — **(9)** |
| $q_{\mathrm{face}}$ | $13,235294\ldots\ \mathrm W$ — **[4]** |
| $R_m$ | $0,666666\ldots\ \mathrm{K/W}$ — **[2]** |

**Substituição:**

$$
T_{m/e}=30-(13,235294\ldots)(0,666666\ldots)
$$

**Cálculo:**

$$
T_{m/e}=30-8,823529\ldots
=21,176470\ldots\ ^\circ\mathrm C
$$

$$
\boxed{[5]\quad T_{m/e}\approx21,18\ ^\circ\mathrm C}
$$

**Resposta b):** **21,18 °C** com precisão conservada. O professor indica **21,15 °C**; a diferença está associada ao arredondamento intermédio da resistência e da taxa de calor (ver secção 6).

**Ligação:** a temperatura da interface confirma onde ocorre a maior queda de temperatura: na espuma, que tem a maior resistência.

### 🟧 [6] Energia necessária para fundir o gelo

**Objetivo:** obter a energia total que o gelo absorve enquanto derrete a 0 °C.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{Q=m\lambda}
$$

| Símbolo | Valor e origem |
|---|---|
| $Q$ | **[6]**, a calcular em J |
| $m$ | 2,5 kg — **(10)** |
| $\lambda$ | $3,34\times10^5\ \mathrm{J/kg}$ — **(6)** |

**Substituição:**

$$
Q=2,5\ \mathrm{kg}\times3,34\times10^5\ \mathrm{J/kg}
$$

**Cálculo:**

$$
\boxed{[6]\quad Q=8,35\times10^5\ \mathrm J=835\,000\ \mathrm J}
$$

**Ligação:** esta energia será dividida pela potência total recebida para determinar a duração do gelo.

### 🟧 [7] Alínea c) — Tempo até à fusão de 2,5 kg de gelo

**Objetivo:** calcular quanto tempo o gelo consegue absorver o calor que entra pelas seis faces.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Ligação geométrica do cubo, sob (Z):** $q_{\mathrm{total}}=6q_{\mathrm{face}}$. Sob **(W)**, $\Delta Q=Q$ de **[6]**.

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{total}}$ | A calcular em W: 6 faces — **(1)** e **(Z)**, cada uma com **[4]** |
| $\Delta Q$ | 835 000 J — **[6]**, sob **(W)** |
| $\Delta t$ | **[7]**, incógnita final em segundos e depois horas |

**Primeiro, potência pelas seis faces:**

$$
q_{\mathrm{total}}=6\times13,235294\ldots\ \mathrm W
=79,411764\ldots\ \mathrm W
$$

**Depois, isolamento do tempo:**

$$
q_{\mathrm{total}}=\frac{\Delta Q}{\Delta t}
\quad\Rightarrow\quad
\Delta t=\frac{\Delta Q}{q_{\mathrm{total}}}
$$

**Substituição:**

$$
\Delta t=\frac{835\,000\ \mathrm J}{79,411764\ldots\ \mathrm{J/s}}
$$

**Cálculo:**

$$
\Delta t=10\,514,81\ldots\ \mathrm s
$$

**Conversão:**

$$
\Delta t=\frac{10\,514,81\ldots}{3600}
=2,92078\ldots\ \mathrm h
$$

$$
\boxed{[7]\quad\Delta t\approx2,92\ \mathrm h\approx3\ \mathrm h}
$$

**Resposta c):** cerca de **3 horas**, como indica o professor, dentro do modelo **(X)–(W)**.

---

## 6. Verificação, interpretação e comparação com o professor

### 6.1. Unidades

**Resistência:**

$$
[R]=\frac{\mathrm m}{[\mathrm{W/(m\cdot K)}]\,\mathrm{m^2}}=\mathrm{K/W}
$$

**Taxa de calor:**

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W
$$

**Energia de fusão:**

$$
[Q]=\mathrm{kg}\times\mathrm{J/kg}=\mathrm J
$$

**Tempo:**

$$
[\Delta t]=\frac{\mathrm J}{\mathrm{J/s}}=\mathrm s
$$

### 6.2. Sentido e coerência física

- O exterior está a **30 °C** e o interior a **0 °C**; o calor entra na caixa.
- A interface fica a **21,18 °C**, entre as duas temperaturas extremas.
- A queda na madeira é $30-21,18\approx8,82\ \mathrm K$.
- A queda na espuma é $21,18-0\approx21,18\ \mathrm K$.
- A maior queda ocorre na espuma porque $R_e=1,6\ \mathrm{K/W}>R_m\approx0,667\ \mathrm{K/W}$.

### 6.3. Respostas da resolução e do professor

| Alínea | Com os cálculos sem arredondamento prematuro | Solução do professor | Observação |
|---|---|---|---|
| **a)** Taxa por face | **13,24 W** | **13,21 K/W** | O valor é próximo, mas **K/W é uma unidade de resistência, não de taxa de calor**. A unidade correta é W. |
| **b)** Temperatura da interface | **21,18 °C** | **21,15 °C** | Diferença pequena de arredondamentos intermédios. |
| **c)** Duração do gelo | **2,92 h ≈ 3 h** | **≈ 3 horas** | Coincide. |

**Como surgem os valores numéricos aproximados do professor?** Arredondando cedo $R_m\approx0,67\ \mathrm{K/W}$ e $R_e\approx1,60\ \mathrm{K/W}$, obtemos:

$$
R_{\mathrm{eq}}\approx2,27\ \mathrm{K/W},\qquad
q_{\mathrm{face}}\approx\frac{30}{2,27}=13,21586\ldots\ \mathrm W
$$

Se se escrever $q\approx13,21\ \mathrm W$ por truncagem, então:

$$
T_{m/e}\approx30-(13,21\times0,67)
=21,1493\ ^\circ\mathrm C
\approx21,15\ ^\circ\mathrm C
$$

Isto **explica a proximidade com a resposta do professor**, mas os valores obtidos conservando precisão são **13,24 W** e **21,18 °C**. Não se devem forçar arredondamentos para obter uma coincidência.

---

## 7. Resumo para o exame

**Matéria?** Condução térmica através de duas camadas em série, energia latente de fusão e taxa de transferência de calor. Identificámo-la pelos excertos sobre **espessuras, condutividades, temperaturas, gelo e duração**.

**Fórmulas físicas do `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA},\qquad
q=kA\frac{\Delta T}{\Delta x},\qquad
Q=m\lambda,\qquad
q=\frac{\Delta Q}{\Delta t}
$$

**Relações deduzidas:** $R_{\mathrm{eq}}=R_m+R_e$ e $q=\Delta T/R_{\mathrm{eq}}$; geométrica da caixa: $A_{\mathrm{face}}=A_{\mathrm{total}}/6$.

**Hipóteses?** **(X)** área eficaz igual nas duas camadas; **(Y)** condução estacionária unidimensional; **(Z)** seis faces equivalentes; **(W)** calor absorvido apenas na fusão do gelo a 0 °C.

**Respostas por alínea:**

- **a)** **🟧 [4]** $q_{\mathrm{face}}\approx13,24\ \mathrm W$;
- **b)** **🟧 [5]** $T_{m/e}\approx21,18\ ^\circ\mathrm C$;
- **c)** **🟧 [7]** $\Delta t\approx2,92\ \mathrm h\approx3\ \mathrm h$.

**O que memorizar?** Para uma face, **calcular a área, calcular a resistência de cada camada, somar em série e obter a taxa de calor**. Para o tempo do gelo, usar a **taxa total pelas seis faces** e a energia de fusão.

> **Princípio essencial:** cada valor tem origem identificada; cada fórmula é fundamentada nos dados do enunciado; as hipóteses ficam explícitas; as respostas têm unidades corretas.
