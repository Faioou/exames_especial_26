![alt text](image-4.png)
![alt text](image-3.png)


**Ler o esquema:** o calor atravessa sucessivamente o **cubo de cobre (Cu)** e o **cubo de alumínio (Al)**, da face quente a $100\,^{\circ}\mathrm C$ para a face fria a $20\,^{\circ}\mathrm C$.

**O que se pede, representado na imagem:**

- **a)** Resistência equivalente dos dois cubos, $R_{\mathrm{eq}}=?$ — 🟧 **[4]**.
- **b)** Taxa de transferência de calor, $q=?$ — 🟧 **[6]**.
- **c)** Temperatura no contacto cobre–alumínio, $T_{\mathrm{Cu-Al}}=?$ — 🟧 **[7]**.

**Grandeza auxiliar marcada no desenho:** área da face de contacto, $A=?$ — 🟧 **[1]**. Cada cubo tem **aresta de 3,0 cm**. O sentido da seta resulta das temperaturas indicadas; não é uma hipótese inventada.

**Atenção:** os dois cubos estão **em série**, não em paralelo: o calor atravessa primeiro o cobre e depois o alumínio. Por esse motivo, a taxa de transferência é a mesma nos dois cubos, desde que se verifiquem as hipóteses da secção 3.

---

## 2. FUNDAMENTAÇÃO — Provar a escolha das fórmulas pelo enunciado

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «Dois cubos metálicos, com 3,0 cm de aresta» | ✅ **(1)** Aresta de cada cubo: $\ell=3,0\,\mathrm{cm}$. | Como o calor atravessa uma face quadrada de cada cubo, teremos de determinar a **área $A$** e a espessura $\Delta x$ a partir da aresta. Esses valores entram na resistência térmica. |
| «um é de cobre (Cu) e o outro é de alumínio (Al)» | Identifica os dois materiais. | **A identificação dos objetos, isoladamente, não justifica a fórmula.** Temos de combinar os materiais com as condutividades, dimensões e aquilo que é pedido. |
| «Os cubos são posicionados conforme indica a figura» | A figura mostra **Cu → Al**, um a seguir ao outro e em contacto. | Permite reconhecer uma **associação em série**, cuja relação iremos deduzir da fórmula do formulário, sob as hipóteses apropriadas. |
| «$k_{\mathrm{Cu}}=401$» | ✅ **(2)** $k_{\mathrm{Cu}}=401\,\mathrm{W/(m\cdot K)}$. | A condutividade, em conjunto com a espessura e a área, permite calcular a resistência do cobre. |
| «$k_{\mathrm{Al}}=237$» | ✅ **(3)** $k_{\mathrm{Al}}=237\,\mathrm{W/(m\cdot K)}$. | Permite calcular a resistência do alumínio. |
| Figura: «100 °C» | ✅ **(4)** Temperatura da face quente, $T_q=100\,^{\circ}\mathrm C$. | Entra na diferença de temperatura total e no cálculo da temperatura da interface. |
| Figura: «20 °C» | ✅ **(5)** Temperatura da face fria, $T_f=20\,^{\circ}\mathrm C$. | Permite calcular $\Delta T=T_q-T_f$. |
| «resistência térmica (do sistema formado pelos dois cubos)» | **Alínea a)**, $R_{\mathrm{eq}}=?$. | **Este pedido, associado à aresta (1) e às condutividades (2) e (3), justifica** $R=\Delta x/(kA)$ para cada cubo e a associação em série para o conjunto. |
| «fluxo de calor [...] em regime permanente» | ✅ **(6)** Regime permanente **expressamente indicado** na alínea b). O professor pretende o valor da taxa $q$ em **W**. | Permite relacionar a diferença de temperatura (4), (5) e a resistência [4], através da fórmula $q=kA\Delta T/\Delta x$. |
| «temperatura na zona de interface dos cubos» | **Alínea c)**, $T_{\mathrm{Cu-Al}}=?$. | Precisamos da queda de temperatura no cobre, calculada a partir da sua resistência e da taxa de transferência. |

**Conceito novo — resistências em série:** o calor percorre **um material e depois o outro**. No modelo estacionário, a energia que sai do cobre por segundo entra no alumínio por segundo; caso contrário, acumular-se-ia energia na zona de contacto. Daí resulta $q_{\mathrm{Cu}}=q_{\mathrm{Al}}$.

**Porque não usamos convecção?** O enunciado apresenta **dois sólidos em contacto**, fornece a **condutividade** de cada um e pede resistência e passagem de calor através deles: são as pistas físicas para usar a **condução térmica**.

**Conferência nas sebentas:** `Aula_10_11_12.pdf`, **diapositivo 18** (condução e dependência de área, espessura, condutividade e diferença de temperatura) e **diapositivos 25–26** (resistência térmica e associação em série).

---

## 3. HIPÓTESES IMPLÍCITAS

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Condução aproximadamente unidimensional, das faces dos cubos a 100 °C e 20 °C, sem perdas laterais relevantes. | É apresentada uma montagem entre duas faces a temperaturas distintas, sem dados sobre perdas para o ambiente. | Para aplicar $R=\Delta x/(kA)$ à secção transversal de cada cubo. |
| **(Y)** | Contacto térmico perfeito entre os cubos: não existe resistência de contacto adicional nem acumulação de energia na interface. | O enunciado não fornece qualquer resistência de contacto. | Para admitir uma temperatura única de interface e somar as resistências. |
| **(Z)** | Condutividades constantes; mesmas áreas de passagem do calor nos dois cubos. | Cada material tem uma só condutividade fornecida, e os cubos têm arestas iguais. | Para utilizar diretamente os valores de $k$ e uma área comum $A$. |

**Facto, não hipótese:** o **regime permanente** consta expressamente da alínea b) — ✅ **(6)**. Aplicamo-lo também às alíneas a) e c), que se referem à mesma situação física.

---

## 4. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

### 4.1. Resistência térmica por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** pedido da **alínea a)**, aresta ✅ **(1)**, condutividades ✅ **(2)** e ✅ **(3)**, sob **(X)** e **(Z)**.

**Primeiro — símbolos e unidades SI:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica do cubo | K/W |
| $\Delta x$ | Espessura atravessada pelo calor | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área da face perpendicular ao calor | m² |

**Depois — unidades e valores/referências a utilizar:**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $R$ | K/W | K/W | 🟧 **[2]** cobre; 🟧 **[3]** alumínio; **a calcular**. |
| $\Delta x$ | m | m | ✅ **(1)**, $3,0\,\mathrm{cm}$, a converter para metros. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(2)** $401$ para Cu; ✅ **(3)** $237$ para Al. |
| $A$ | m² | m² | 🟧 **[1]** — área da face quadrada, **a calcular** a partir da aresta **(1)**. |

### 4.2. Taxa de transferência de calor por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Justificação:** «fluxo de calor em regime permanente» ✅ **(6)**, temperaturas ✅ **(4)** e ✅ **(5)**, geometria ✅ **(1)** e condutividades ✅ **(2)**, ✅ **(3)**.

**Primeiro — símbolos e unidades SI:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W = J/s |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área atravessada pelo calor | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |

**Depois — unidades e valores/referências a utilizar:**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $q$ | W | W | 🟧 **[6]** — **a calcular**. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(2)** ou ✅ **(3)**, conforme o cubo. |
| $A$ | m² | m² | 🟧 **[1]** — **a calcular**. |
| $\Delta T$ | K | K | 🟧 **[5]** — diferença total a calcular; para um cubo, depende da temperatura da interface 🟧 **[7]**. |
| $\Delta x$ | m | m | ✅ **(1)**, após conversão. |

### 4.3. Dedução da associação em série

**Partimos exclusivamente das fórmulas físicas do formulário:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}.
$$

Substituindo $kA=\Delta x/R$ na segunda expressão:

$$
q=\frac{\Delta x}{R}\frac{\Delta T}{\Delta x}
=\frac{\Delta T}{R}.
$$

Logo:

$$
\boxed{\Delta T=qR}.
$$

Em série, sob **(X)**, **(Y)**, **(Z)** e regime permanente **(6)**:

$$
q_{\mathrm{Cu}}=q_{\mathrm{Al}}=q
$$

E as quedas de temperatura somam-se:

$$
\Delta T_{\mathrm{total}}
=qR_{\mathrm{Cu}}+qR_{\mathrm{Al}}
=q(R_{\mathrm{Cu}}+R_{\mathrm{Al}}).
$$

Comparando com $\Delta T_{\mathrm{total}}=qR_{\mathrm{eq}}$:

$$
\boxed{R_{\mathrm{eq}}=R_{\mathrm{Cu}}+R_{\mathrm{Al}}}.
$$

**Geometria:** a face de cada cubo é um quadrado, por isso $A=\ell\times\ell=\ell^2$. Trata-se de uma relação geométrica, não de uma fórmula física adicional.

---

## 5. TABELAS POR OBJETO E CONVERSÕES

### 5.1. Cubo de cobre (Cu)

| Grandeza | Símbolo | Dado e referência | Conversão/operação | Valor final |
|---|---|---|---|---|
| Aresta | $\ell_{\mathrm{Cu}}$ | $3,0\,\mathrm{cm}$ — ✅ **(1)** | $3,0/100$ | $0,030\,\mathrm m$ |
| Espessura atravessada | $\Delta x_{\mathrm{Cu}}$ | Uma aresta — ✅ **(1)** | $3,0/100$ | $0,030\,\mathrm m$ |
| Área de contacto | $A_{\mathrm{Cu}}$ | Face quadrada, ✅ **(1)** | 🟧 **[1]** | **A calcular** |
| Condutividade | $k_{\mathrm{Cu}}$ | $401\,\mathrm{W/(m\cdot K)}$ — ✅ **(2)** | Nenhuma | $401\,\mathrm{W/(m\cdot K)}$ |
| Resistência | $R_{\mathrm{Cu}}$ | Não fornecida | 🟧 **[2]** | **A calcular** |

### 5.2. Cubo de alumínio (Al)

| Grandeza | Símbolo | Dado e referência | Conversão/operação | Valor final |
|---|---|---|---|---|
| Aresta | $\ell_{\mathrm{Al}}$ | $3,0\,\mathrm{cm}$ — ✅ **(1)** | $3,0/100$ | $0,030\,\mathrm m$ |
| Espessura atravessada | $\Delta x_{\mathrm{Al}}$ | Uma aresta — ✅ **(1)** | $3,0/100$ | $0,030\,\mathrm m$ |
| Área de contacto | $A_{\mathrm{Al}}$ | Igual à do cobre — ✅ **(1)**, **(Z)** | Utilizará 🟧 **[1]** | **A calcular** |
| Condutividade | $k_{\mathrm{Al}}$ | $237\,\mathrm{W/(m\cdot K)}$ — ✅ **(3)** | Nenhuma | $237\,\mathrm{W/(m\cdot K)}$ |
| Resistência | $R_{\mathrm{Al}}$ | Não fornecida | 🟧 **[3]** | **A calcular** |

### 5.3. Regiões e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Face quente (cobre) | $T_q$ | $100\,^{\circ}\mathrm C$ — ✅ **(4)** | Nenhuma | $100\,^{\circ}\mathrm C$ |
| Face fria (alumínio) | $T_f$ | $20\,^{\circ}\mathrm C$ — ✅ **(5)** | Nenhuma | $20\,^{\circ}\mathrm C$ |
| Resistência equivalente | $R_{\mathrm{eq}}$ | Não fornecida | 🟧 **[4]** | **A calcular** |
| Diferença total | $\Delta T$ | A partir de ✅ **(4)** e **(5)** | 🟧 **[5]** | **A calcular** |
| Taxa total de calor | $q$ | Não fornecida | 🟧 **[6]** | **A calcular** |
| Temperatura da interface | $T_{\mathrm{Cu-Al}}$ | Não fornecida | 🟧 **[7]** | **A calcular** |

**Ordem de cálculo:** **[1]** área → **[2]** resistência Cu → **[3]** resistência Al → **[4]** resistência total (**a**) → **[5]** diferença de temperatura → **[6]** taxa (**b**) → **[7]** temperatura da interface (**c**).

---

## 6. RESOLUÇÃO — EM CADA CONTA, FÓRMULA PRIMEIRO

### ALÍNEA a) — Resistência térmica dos dois cubos

#### 🟧 [1] — Calcular a área da face de cada cubo

**Objetivo:** obter a área $A$ atravessada pelo calor. O enunciado dá a aresta, não a área.

**Relação geométrica original (face quadrada):**

$$
\boxed{A=\ell^2}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $A$ | m² | 🟧 **[1]** — a calcular |
| $\ell$ | m | $0,030\,\mathrm m$ — ✅ **(1)** convertido |

**Substituição e cálculo:**

$$
A=(0,030\,\mathrm m)^2
=(0,030)(0,030)\,\mathrm{m^2}
$$

$$
\boxed{[1]\quad A=0,0009\,\mathrm{m^2}=9,0\times10^{-4}\,\mathrm{m^2}}
$$

**Ligação:** esta área será utilizada tanto para Cu como para Al, sob **(Z)**.

#### 🟧 [2] — Calcular a resistência térmica do cobre

**Objetivo:** determinar a primeira resistência, $R_{\mathrm{Cu}}$.

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{\mathrm{Cu}}$ | K/W | 🟧 **[2]** — a calcular |
| $\Delta x_{\mathrm{Cu}}$ | m | $0,030$ — ✅ **(1)** convertido |
| $k_{\mathrm{Cu}}$ | W/(m·K) | $401$ — ✅ **(2)** |
| $A_{\mathrm{Cu}}$ | m² | $0,0009$ — 🟧 **[1]** |

**Substituição com unidades:**

$$
R_{\mathrm{Cu}}=
\frac{0,030\,\mathrm m}
{401\,\mathrm{W/(m\cdot K)}\times0,0009\,\mathrm{m^2}}
$$

**Cálculos:**

$$
401\times0,0009=0,3609
$$

$$
R_{\mathrm{Cu}}=\frac{0,030}{0,3609}
$$

$$
\boxed{[2]\quad R_{\mathrm{Cu}}=0,0831255\,\mathrm{K/W}}
$$

**Ligação:** falta calcular a resistência do alumínio [3].

#### 🟧 [3] — Calcular a resistência térmica do alumínio

**Objetivo:** determinar a segunda resistência, $R_{\mathrm{Al}}$.

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{\mathrm{Al}}$ | K/W | 🟧 **[3]** — a calcular |
| $\Delta x_{\mathrm{Al}}$ | m | $0,030$ — ✅ **(1)** convertido |
| $k_{\mathrm{Al}}$ | W/(m·K) | $237$ — ✅ **(3)** |
| $A_{\mathrm{Al}}$ | m² | $0,0009$ — 🟧 **[1]**, sob **(Z)** |

**Substituição com unidades:**

$$
R_{\mathrm{Al}}=
\frac{0,030\,\mathrm m}
{237\,\mathrm{W/(m\cdot K)}\times0,0009\,\mathrm{m^2}}
$$

**Cálculos:**

$$
237\times0,0009=0,2133
$$

$$
R_{\mathrm{Al}}=\frac{0,030}{0,2133}
$$

$$
\boxed{[3]\quad R_{\mathrm{Al}}=0,1406470\,\mathrm{K/W}}
$$

**Ligação:** já temos as duas resistências individuais; agora podemos associá-las em série.

#### 🟧 [4] — Calcular a resistência equivalente do sistema

**Objetivo:** responder à alínea **a)**.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação de série deduzida na secção 4.3, sob (X), (Y), (Z) e ✅ (6):**

$$
R_{\mathrm{eq}}=R_{\mathrm{Cu}}+R_{\mathrm{Al}}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{\mathrm{eq}}$ | K/W | 🟧 **[4]** — a calcular |
| $R_{\mathrm{Cu}}$ | K/W | $0,0831255$ — 🟧 **[2]** |
| $R_{\mathrm{Al}}$ | K/W | $0,1406470$ — 🟧 **[3]** |

**Substituição e cálculo** (utilizando internamente os valores não arredondados):

$$
R_{\mathrm{eq}}=0,0831255195+0,1406469761
$$

$$
\boxed{[4]\quad R_{\mathrm{eq}}=0,223772496\,\mathrm{K/W}}
$$

Em notação científica e arredondando como o professor:

$$
\boxed{\text{a)}\quad R_{\mathrm{eq}}\approx223,8\times10^{-3}\,\mathrm{K/W}}
$$

**Resposta da alínea a): $223,8\times10^{-3}\,\mathrm{K/W}$.** Coincide com o professor.

**Ligação:** calcularemos a diferença de temperatura [5] e depois a taxa de transferência [6].

---

### ALÍNEA b) — Taxa de transferência de calor em regime permanente

#### 🟧 [5] — Calcular a diferença de temperatura entre as faces

**Objetivo:** obter a diferença de temperatura que provoca a condução.

**Fórmula física de destino — `Formulário.pdf`, página 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

**Definição de diferença entre a face quente e a fria:**

$$
\Delta T=T_q-T_f
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta T$ | K | 🟧 **[5]** — a calcular |
| $T_q$ | °C | $100$ — ✅ **(4)** |
| $T_f$ | °C | $20$ — ✅ **(5)** |

**Substituição e cálculo:**

$$
\Delta T=100-20=80\,^{\circ}\mathrm C
$$

Como uma diferença de $80\,^{\circ}\mathrm C$ equivale a uma diferença de $80\,\mathrm K$:

$$
\boxed{[5]\quad\Delta T=80\,\mathrm K}
$$

**Ligação:** já temos $\Delta T$ e a resistência total [4].

#### 🟧 [6] — Calcular a taxa de transferência de calor

**Objetivo:** responder à alínea **b)**.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

**Relação deduzida:**

$$
\boxed{q=\frac{\Delta T}{R_{\mathrm{eq}}}}
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q$ | W | 🟧 **[6]** — a calcular |
| $\Delta T$ | K | $80$ — 🟧 **[5]** |
| $R_{\mathrm{eq}}$ | K/W | $0,223772496$ — 🟧 **[4]**, sem arredondamento prematuro |

**Substituição com unidades:**

$$
q=\frac{80\,\mathrm K}{0,223772496\,\mathrm{K/W}}
$$

**Cálculo:**

$$
\boxed{[6]\quad q=357,505956\,\mathrm W}
$$

Arredondando a uma casa decimal:

$$
\boxed{\text{b)}\quad q\approx357,5\,\mathrm W}
$$

**Resposta da alínea b): $357,5\,\mathrm W$.** Coincide com o professor.

**Interpretação:** atravessam o conjunto aproximadamente $357,5\,\mathrm J$ de energia térmica por segundo, da face a $100\,^{\circ}\mathrm C$ para a face a $20\,^{\circ}\mathrm C$.

> **Distinção:** o enunciado usa «fluxo de calor», mas a resposta em **W** identifica uma **taxa total de transferência de calor**. Uma **densidade de fluxo** teria unidade W/m²; não é o valor pedido pelo professor.

**Ligação:** com a taxa [6] e a resistência do cobre [2], determinaremos a queda de temperatura no cobre e a temperatura da interface [7].

---

### ALÍNEA c) — Temperatura na interface cobre–alumínio

#### 🟧 [7] — Calcular a temperatura de contacto entre os cubos

**Objetivo:** determinar $T_{\mathrm{Cu-Al}}$.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

Da relação deduzida $\Delta T=qR$, a queda de temperatura no cobre é:

$$
T_q-T_{\mathrm{Cu-Al}}=qR_{\mathrm{Cu}}.
$$

Isolando a temperatura desconhecida:

$$
\boxed{T_{\mathrm{Cu-Al}}=T_q-qR_{\mathrm{Cu}}}
$$

**Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $T_{\mathrm{Cu-Al}}$ | °C | 🟧 **[7]** — a calcular |
| $T_q$ | °C | $100$ — ✅ **(4)** |
| $q$ | W | $357,505956$ — 🟧 **[6]**, sem arredondar |
| $R_{\mathrm{Cu}}$ | K/W | $0,0831255195$ — 🟧 **[2]** |

**Substituição:**

$$
T_{\mathrm{Cu-Al}}=100\,^{\circ}\mathrm C
- (357,505956\,\mathrm W)(0,0831255195\,\mathrm{K/W})
$$

**Cálculos:**

$$
qR_{\mathrm{Cu}}\approx29,717868\,\mathrm K
$$

$$
T_{\mathrm{Cu-Al}}=100-29,717868
$$

$$
\boxed{[7]\quad T_{\mathrm{Cu-Al}}=70,282132\,^{\circ}\mathrm C}
$$

Arredondando a uma casa decimal:

$$
\boxed{\text{c)}\quad T_{\mathrm{Cu-Al}}\approx70,3\,^{\circ}\mathrm C}
$$

**Resposta da alínea c): $70,3\,^{\circ}\mathrm C$.** Coincide com o professor.

**Ligação:** já respondemos às três alíneas; falta verificar a coerência das temperaturas e das unidades.

---

## 7. VERIFICAÇÃO E INTERPRETAÇÃO

### 7.1. Verificação das unidades

Da fórmula original:

$$
R=\frac{\Delta x}{kA}
$$

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}
=\boxed{\mathrm{K/W}}
$$

Da relação derivada:

$$
q=\frac{\Delta T}{R}
$$

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\boxed{\mathrm W}
$$

E na queda de temperatura:

$$
[qR]=\mathrm W\times\mathrm{K/W}=\boxed{\mathrm K}
$$

### 7.2. Verificar a temperatura da interface pelo alumínio

Em vez de subtrair a queda de temperatura no cobre, podemos **somar a subida de temperatura a partir da face fria**, utilizando a mesma relação $\Delta T=qR$:

$$
T_{\mathrm{Cu-Al}}=T_f+qR_{\mathrm{Al}}
$$

$$
=20+(357,505956)(0,140646976)
$$

$$
\boxed{T_{\mathrm{Cu-Al}}\approx70,2821\,^{\circ}\mathrm C}
$$

O mesmo valor é obtido pelos dois lados. Além disso:

$$
100\,^{\circ}\mathrm C>70,3\,^{\circ}\mathrm C>20\,^{\circ}\mathrm C.
$$

Isto confirma a coerência com o sentido da transferência de calor no desenho.

**Interpretação:** a queda de temperatura é maior no alumínio do que no cobre porque, com **a mesma geometria** e menor condutividade, o alumínio oferece maior resistência térmica:

$$
R_{\mathrm{Al}}\approx0,14065\,\mathrm{K/W}
>
R_{\mathrm{Cu}}\approx0,08313\,\mathrm{K/W}.
$$

**Limite do modelo:** se existisse resistência de contacto significativa ou perda lateral de energia, as hipóteses **(X)** e **(Y)** deixariam de ser adequadas e os valores poderiam mudar.

---

## 8. RESUMO PARA O EXAME

| Pergunta | Resposta fundamentada |
|---|---|
| **Matéria?** | Condução térmica; o enunciado fornece **aresta**, **condutividades**, **temperaturas das faces** e pede **resistência, taxa de calor e temperatura da interface**. |
| **Fórmulas?** | $R=\Delta x/(kA)$ para as resistências; $q=kA\Delta T/\Delta x$ para a condução. Delas deduzimos $q=\Delta T/R$ e $R_{\mathrm{eq}}=R_{\mathrm{Cu}}+R_{\mathrm{Al}}$ em série. |
| **Hipóteses?** | (X) Condução unidimensional sem perdas laterais; (Y) contacto térmico perfeito; (Z) condutividades constantes e área comum. O regime permanente é ✅ **(6)**, explicitamente indicado. |
| **Alínea a)?** | 🟧 **[4]** $R_{\mathrm{eq}}=223,8\times10^{-3}\,\mathrm{K/W}$. |
| **Alínea b)?** | 🟧 **[6]** $q=357,5\,\mathrm W$. |
| **Alínea c)?** | 🟧 **[7]** $T_{\mathrm{Cu-Al}}=70,3\,^{\circ}\mathrm C$. |
| **O que memorizar?** | Em série, calcular as resistências individuais, somá-las, determinar $q=\Delta T/R_{\mathrm{eq}}$ e depois obter a temperatura da interface por $T_q-qR_{\mathrm{Cu}}$. |

**Conclusão:** os três resultados coincidem com os do professor. A imagem, os dados numerados, as hipóteses e as incógnitas **[1]–[7]** usam referências coerentes ao longo de toda a resolução.
