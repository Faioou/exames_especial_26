![alt text](image-16.png)
![alt text](image-15.png)
---

## 1. Esboço visual — o que sabemos e o que procuramos?

No esboço acima, a transferência térmica ocorre **da esquerda (45 °C) para a direita (22 °C)**. Os materiais dispõem-se assim:

$$
\boxed{\text{Material 1}\;\longrightarrow\;(\text{Material 2}\parallel\text{Material 3})\;\longrightarrow\;\text{Material 4}}
$$

- **Material 1:** ocupa toda a área da parede e tem espessura **2,5 cm**.
- **Materiais 2 e 3:** dividem a região central em duas partes iguais, cada uma com espessura **7,5 cm**.
- **Material 4:** ocupa toda a área e tem espessura **5,0 cm**.
- A superfície esquerda está a **45 °C** e a direita está a **22 °C**.
- As temperaturas desconhecidas estão desenhadas **nas interfaces físicas correspondentes**: **T₁ = ?** entre 1 e o conjunto 2/3; **T₂ = ?** entre o conjunto 2/3 e 4.

**O que se pede no desenho:**

- **a)** resistência equivalente: **[7]** `R_eq = ?`;
- **b)** temperaturas das interfaces: **[8]** `T₁ = ?` e **[9]** `T₂ = ?`;
- **c)** taxa de calor que passa pelo **material 2**: **[10]** `q₂ = ?`.

A seta de calor para a direita é justificada pelos **45 °C > 22 °C**, não é uma direção inventada.

---

## 2. Fundamentação — excertos do enunciado e escolha das fórmulas

### 2.1. O que diz exatamente o enunciado?

| Excerto literal do enunciado | Significado físico e dados referenciados | Consequência para a fórmula |
|---|---|---|
| «parede constituída pelos seguintes materiais, como se mostra na figura» | Existem **quatro regiões** dispostas segundo o esquema. | **Não justifica, por si só, uma fórmula**: primeiro identificamos os caminhos de condução. |
| «área de contacto com a temperatura de 16 m²» | ✅ **(1)** Área total perpendicular ao calor: `A = 16 m²`. | É um dos dados necessários em `R = Δx/(kA)`. |
| «as secções 2 e 3 são iguais» | ✅ **(2)** As duas zonas centrais têm a mesma área; cada uma ocupa **metade** da área total. | Determinaremos `A₂ = A₃ = A/2`, sem atribuir ainda um número derivado. |
| Figura: «2,5 cm» | ✅ **(3)** Espessura do material 1: `Δx₁ = 2,5 cm`. | Entra na resistência de 1. |
| Figura: «7,5 cm» | ✅ **(4)** Espessura dos materiais 2 e 3: `Δx₂ = Δx₃ = 7,5 cm`. | Entra nas resistências de ambos os ramos em paralelo. |
| Figura: «5 cm» | ✅ **(5)** Espessura do material 4: `Δx₄ = 5,0 cm`. | Entra na resistência de 4. |
| «k₁ = 0,12 W/m°C» | ✅ **(6)** `k₁ = 0,12 W/(m·K)` (numericamente igual, porque há diferenças de temperatura). | Permite determinar `R₁`. |
| «k₂ = 0,75 W/m°C» | ✅ **(7)** `k₂ = 0,75 W/(m·K)`. | Permite determinar `R₂`. |
| «k₃ = 0,68 W/m°C» | ✅ **(8)** `k₃ = 0,68 W/(m·K)`. | Permite determinar `R₃`. |
| «k₄ = 0,142 W/m°C» | ✅ **(9)** `k₄ = 0,142 W/(m·K)`. | Permite determinar `R₄`. |
| Figura: «45 °C» | ✅ **(10)** `T_Q = 45 °C`, na face esquerda. | Uma das temperaturas para o cálculo de `ΔT`. |
| Figura: «22 °C» | ✅ **(11)** `T_F = 22 °C`, na face direita. | A outra temperatura para o cálculo de `ΔT`. |
| «o sistema se encontra já em regime permanente» | ✅ **(12)** Condição expressa, **não uma hipótese implícita**. | Justifica o balanço de potência, sem acumulação de calor nos materiais e nas interfaces. |
| «resistência térmica equivalente» | Incógnita: `R_eq = ?` — resposta da **a)**. | **O pedido de resistência + área + espessuras + condutividades justifica `R = Δx/(kA)`**. |
| «temperaturas T₁ e T₂ das interfaces» | Incógnitas na separação dos materiais — resposta da **b)**. | Relacionaremos a diferença de temperatura e a resistência de cada região. |
| «fluxo de calor ... através da secção 2» | Incógnita `q₂ = ?`, em **W** — resposta da **c)**. | Aplicaremos `q = kA ΔT/Δx` ou a sua forma deduzida `q = ΔT/R₂`. |

**Conceito novo — série e paralelo:** os materiais **1 e 4** são atravessados sucessivamente pela **taxa total** de calor; entre eles, o calor tem **dois caminhos**, passando por 2 e por 3. Na região em paralelo, os dois caminhos ligam as **mesmas interfaces**, pelo que a diferença de temperatura é a mesma em ambos, na aproximação adotada.

### 2.2. Hipóteses implícitas

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | A condução é aproximadamente unidimensional, perpendicular às faces, e desprezam-se perdas laterais. | O exercício fornece uma representação de parede plana e não indica fluxos laterais. | Para representar cada região por `R = Δx/(kA)`. |
| **(Y)** | As superfícies de separação 1–(2,3) e (2,3)–4 são aproximadamente **isotérmicas** (uma temperatura por interface). | É a aproximação de circuito térmico utilizada para materiais em paralelo. | Para admitir a mesma diferença `T₁ − T₂` nos materiais 2 e 3 e usar a associação em paralelo. |
| **(Z)** | Contactos térmicos ideais, condutividades constantes e ausência de geração de calor nas camadas. | O enunciado não fornece resistências de contacto, variações de `k` nem fontes térmicas internas. | Para somar as resistências e relacionar a queda de temperatura com o fluxo. |

**Importante:** o regime permanente ✅ **(12)** está declarado no enunciado. Já a isotermia exata das interfaces não é demonstrada: pertence ao **modelo térmico simplificado** que aplicaremos, em conformidade com os exemplos da sebenta.

---

## 3. Fórmulas do formulário, unidades SI e mapa das incógnitas

### Fórmula A — Resistência térmica por condução

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Porque se aplica?** Pedido de resistência térmica (alínea a), área ✅ (1), espessuras ✅ (3)–(5) e condutividades ✅ (6)–(9), admitindo **(X)** e **(Z)**.

**Primeiro — símbolos e unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `R` | resistência térmica | `K/W` |
| `Δx` | espessura na direção do calor | `m` |
| `k` | condutividade térmica | `W/(m·K)` |
| `A` | área perpendicular à direção do calor | `m²` |

**Depois — unidades e valores/referências do exercício**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| `R` | `K/W` | `K/W` | **[2]–[5]**: resistências individuais, **a calcular**; **[6]** paralelo; **[7]** total. |
| `Δx` | `m` | `m` | ✅ **(3)** 2,5 cm; ✅ **(4)** 7,5 cm; ✅ **(5)** 5,0 cm — converter antes do cálculo. |
| `k` | `W/(m·K)` | `W/(m·K)` | ✅ **(6)** 0,12; ✅ **(7)** 0,75; ✅ **(8)** 0,68; ✅ **(9)** 0,142. |
| `A` | `m²` | `m²` | ✅ **(1)** 16 m² para 1 e 4; **[1]** = a calcular para cada uma das zonas 2 e 3. |

### Fórmula B — Taxa de transferência de calor por condução

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Porque se aplica?** Temperaturas ✅ **(10)** e **(11)** e pedido de fluxo na **secção 2**; hipóteses **(X)**, **(Y)**, **(Z)** e regime permanente ✅ **(12)**.

**Primeiro — símbolos e unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | taxa de calor que atravessa uma região | `W = J/s` |
| `k` | condutividade térmica | `W/(m·K)` |
| `A` | área da região | `m²` |
| `ΔT` | diferença de temperatura entre as faces da região | `K` |
| `Δx` | espessura | `m` |

**Depois — unidades e valores/referências**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| `q` | `W` | `W` | `q_total` — auxiliar, a determinar na etapa **[8]**; `q₂` — **[10]**, a calcular. |
| `k` | `W/(m·K)` | `W/(m·K)` | ✅ **(6)–(9)**; para `q₂`, usar ✅ **(7)**. |
| `A` | `m²` | `m²` | ✅ **(1)** ou **[1]**, conforme a região. |
| `ΔT` | `K` | `K` | Total: `45 − 22` a efetuar; nos ramos 2/3: `T₁ − T₂`, ainda desconhecida. |
| `Δx` | `m` | `m` | ✅ **(3)–(5)**, depois de converter. |

### Como deduzimos série, paralelo e queda de temperatura?

**Apenas a partir das fórmulas físicas anteriores**, do formulário:

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Como `1/R = kA/Δx`:

$$
\boxed{q=\frac{\Delta T}{R}}
\quad\Longrightarrow\quad
\boxed{\Delta T=qR}
$$

**Em série**, sob ✅ **(12)**, **(X)** e **(Z)**, passa a mesma taxa `q` e as quedas de temperatura somam-se:

$$
\Delta T_{\mathrm{total}}=qR_1+qR_{\parallel}+qR_4
$$

Dividindo por `q` (quando `q ≠ 0`):

$$
\boxed{R_{\mathrm{eq}}=R_1+R_{\parallel}+R_4}
$$

**Em paralelo**, sob **(Y)**, os dois ramos têm a mesma queda `T₁ − T₂` e as taxas de calor somam-se:

$$
q_{\mathrm{total}}=q_2+q_3
$$

$$
\frac{T_1-T_2}{R_{\parallel}}
=\frac{T_1-T_2}{R_2}+\frac{T_1-T_2}{R_3}
$$

Simplificando a diferença de temperatura, quando é não nula:

$$
\boxed{\frac{1}{R_{\parallel}}=\frac{1}{R_2}+\frac{1}{R_3}}
$$

Ou, isolando a resistência equivalente:

$$
\boxed{R_{\parallel}=\frac{R_2R_3}{R_2+R_3}}
$$

Estas relações de associação constam da **matéria da sebenta**, `Aula_10_11_12.pdf`, página 7, diapositivos 25–26. Não são novas fórmulas físicas introduzidas sem dedução.

---

## 4. Tabelas por objeto — dados e conversões

### Objeto 1 — Material 1 (esquerda)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final para as fórmulas |
|---|---|---|---|---|
| Espessura | `Δx₁` | 2,5 cm ✅ **(3)** | `2,5 / 100` | **0,025 m** |
| Condutividade | `k₁` | 0,12 W/(m·K) ✅ **(6)** | Nenhuma | **0,12 W/(m·K)** |
| Área | `A₁` | 16 m² ✅ **(1)** | Nenhuma | **16 m²** |
| Resistência | `R₁` | Não fornecida | **[2]** | **a calcular** |

### Objeto 2 — Material 2 (ramo superior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final para as fórmulas |
|---|---|---|---|---|
| Espessura | `Δx₂` | 7,5 cm ✅ **(4)** | `7,5 / 100` | **0,075 m** |
| Condutividade | `k₂` | 0,75 W/(m·K) ✅ **(7)** | Nenhuma | **0,75 W/(m·K)** |
| Área | `A₂` | Metade dos 16 m² ✅ **(1), (2)** | **[1]** | **a calcular** |
| Resistência | `R₂` | Não fornecida | **[3]** | **a calcular** |

### Objeto 3 — Material 3 (ramo inferior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final para as fórmulas |
|---|---|---|---|---|
| Espessura | `Δx₃` | 7,5 cm ✅ **(4)** | `7,5 / 100` | **0,075 m** |
| Condutividade | `k₃` | 0,68 W/(m·K) ✅ **(8)** | Nenhuma | **0,68 W/(m·K)** |
| Área | `A₃` | Metade dos 16 m² ✅ **(1), (2)** | **[1]** | **a calcular** |
| Resistência | `R₃` | Não fornecida | **[4]** | **a calcular** |

### Objeto 4 — Material 4 (direita)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final para as fórmulas |
|---|---|---|---|---|
| Espessura | `Δx₄` | 5,0 cm ✅ **(5)** | `5,0 / 100` | **0,050 m** |
| Condutividade | `k₄` | 0,142 W/(m·K) ✅ **(9)** | Nenhuma | **0,142 W/(m·K)** |
| Área | `A₄` | 16 m² ✅ **(1)** | Nenhuma | **16 m²** |
| Resistência | `R₄` | Não fornecida | **[5]** | **a calcular** |

### Regiões — Faces exteriores e interfaces

| Região | Símbolo | Dado e referência | Operação | Valor |
|---|---|---|---|---|
| Face esquerda | `T_Q` | 45 °C ✅ **(10)** | Nenhuma | 45 °C |
| Face direita | `T_F` | 22 °C ✅ **(11)** | Nenhuma | 22 °C |
| Interface à esquerda dos ramos 2 e 3 | `T₁` | Não fornecida | **[8]** | **a calcular** |
| Interface à direita dos ramos 2 e 3 | `T₂` | Não fornecida | **[9]** | **a calcular** |

**Não substituímos ainda valores de resistência nem temperaturas de interface.** Vamos calculá-los pela ordem numerada.

---

## 5. Resolução matemática — fórmula primeiro em cada etapa

## Alínea a) — Resistência térmica equivalente

### 🟧 [1] — Área das secções 2 e 3

**Objetivo:** descobrir a área de cada ramo central, necessária às resistências 2 e 3.

**Relação geométrica**, justificada por ✅ **(1)** e **(2)**:

$$
A_2=A_3=\frac{A}{2}
$$

**Valores e origem**

| Símbolo | Valor e origem |
|---|---|
| `A₂`, `A₃` | 🟧 **[1]** — a calcular |
| `A` | 16 m² — ✅ **(1)** |
| `2` | duas secções iguais — ✅ **(2)** |

**Substituição:**

$$
A_2=A_3=\frac{16\;\mathrm{m^2}}{2}
$$

**Cálculo e resultado:**

$$
\boxed{[1]\quad A_2=A_3=8,00\;\mathrm{m^2}}
$$

**Ligação:** usaremos `8 m²` em **[3]** e **[4]**; os materiais 1 e 4 continuam a ter `16 m²`.

### 🟧 [2] — Resistência do material 1

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R₁` | K/W | 🟧 **[2]** — a calcular |
| `Δx₁` | m | 0,025 — ✅ **(3)** convertido |
| `k₁` | W/(m·K) | 0,12 — ✅ **(6)** |
| `A₁` | m² | 16 — ✅ **(1)** |

**Substituição:**

$$
R_1=\frac{0,025\;\mathrm m}{0,12\;\mathrm{W/(m\cdot K)}\times16\;\mathrm{m^2}}
$$

**Cálculo:**

$$
R_1=\frac{0,025}{1,92}
$$

$$
\boxed{[2]\quad R_1=0,01302083\;\mathrm{K/W}}
$$

**Ligação:** utilizaremos esta resistência na soma total e na queda de temperatura até à interface `T₁`.

### 🟧 [3] — Resistência do material 2

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R₂` | K/W | 🟧 **[3]** — a calcular |
| `Δx₂` | m | 0,075 — ✅ **(4)** convertido |
| `k₂` | W/(m·K) | 0,75 — ✅ **(7)** |
| `A₂` | m² | 8 — **[1]** |

**Substituição:**

$$
R_2=\frac{0,075\;\mathrm m}{0,75\;\mathrm{W/(m\cdot K)}\times8\;\mathrm{m^2}}
$$

**Cálculo:**

$$
R_2=\frac{0,075}{6}
$$

$$
\boxed{[3]\quad R_2=0,01250000\;\mathrm{K/W}}
$$

**Ligação:** `R₂` fará parte da associação paralela com o material 3 e será usado para o fluxo da alínea c).

### 🟧 [4] — Resistência do material 3

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R₃` | K/W | 🟧 **[4]** — a calcular |
| `Δx₃` | m | 0,075 — ✅ **(4)** convertido |
| `k₃` | W/(m·K) | 0,68 — ✅ **(8)** |
| `A₃` | m² | 8 — **[1]** |

**Substituição:**

$$
R_3=\frac{0,075\;\mathrm m}{0,68\;\mathrm{W/(m\cdot K)}\times8\;\mathrm{m^2}}
$$

**Cálculo:**

$$
R_3=\frac{0,075}{5,44}
$$

$$
\boxed{[4]\quad R_3=0,01378676\;\mathrm{K/W}}
$$

**Ligação:** já temos as resistências dos dois ramos paralelos.

### 🟧 [5] — Resistência do material 4

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R₄` | K/W | 🟧 **[5]** — a calcular |
| `Δx₄` | m | 0,050 — ✅ **(5)** convertido |
| `k₄` | W/(m·K) | 0,142 — ✅ **(9)** |
| `A₄` | m² | 16 — ✅ **(1)** |

**Substituição:**

$$
R_4=\frac{0,050\;\mathrm m}{0,142\;\mathrm{W/(m\cdot K)}\times16\;\mathrm{m^2}}
$$

**Cálculo:**

$$
R_4=\frac{0,050}{2,272}
$$

$$
\boxed{[5]\quad R_4=0,02200704\;\mathrm{K/W}}
$$

**Ligação:** esta resistência será somada às restantes e permitirá também determinar `T₂`.

### 🟧 [6] — Resistência equivalente dos ramos 2 e 3

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação deduzida para o paralelo**, sob **(Y)** e ✅ **(12)**:

$$
\boxed{R_{\parallel}=\frac{R_2R_3}{R_2+R_3}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R_parallel` | K/W | 🟧 **[6]** — a calcular |
| `R₂` | K/W | 0,01250000 — **[3]** |
| `R₃` | K/W | 0,0137867647 — **[4]** |

**Substituição:**

$$
R_{\parallel}=\frac{0,0125\times0,0137867647}{0,0125+0,0137867647}
$$

**Cálculo** (conservando as casas decimais internamente):

$$
\boxed{[6]\quad R_{\parallel}=0,00655594\;\mathrm{K/W}}
$$

**Ligação:** substituiremos os dois ramos por esta resistência equivalente para calcular a resistência total da parede.

### 🟧 [7] — Resistência térmica equivalente de toda a parede

**Objetivo:** responder à alínea **a)**.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação deduzida para a associação em série**, sob **(X)**, **(Y)**, **(Z)** e ✅ **(12)**:

$$
\boxed{R_{\mathrm{eq}}=R_1+R_{\parallel}+R_4}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `R_eq` | K/W | 🟧 **[7]** — a calcular |
| `R₁` | K/W | 0,0130208333 — **[2]** |
| `R_parallel` | K/W | 0,0065559441 — **[6]** |
| `R₄` | K/W | 0,0220070423 — **[5]** |

**Substituição:**

$$
R_{\mathrm{eq}}=0,0130208333+0,0065559441+0,0220070423
$$

**Cálculo:**

$$
\boxed{[7]\quad R_{\mathrm{eq}}=0,04158382\;\mathrm{K/W}}
$$

**Resposta final da alínea a):**

$$
\boxed{R_{\mathrm{eq}}\approx4,158\times10^{-2}\;\mathrm{K/W}}
$$

**Ligação:** vamos utilizar **[7]** para descobrir a taxa térmica total e as temperaturas das interfaces.

---

## Alínea b) — Temperaturas T₁ e T₂ nas interfaces

### 🟧 [8] — Temperatura da interface T₁ (à esquerda dos ramos 2 e 3)

**Objetivo:** descobrir a temperatura após o calor atravessar o material 1.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação deduzida:**

$$
q=\frac{\Delta T}{R}
$$

Primeiro estabelecemos, pelo regime permanente ✅ **(12)**, a taxa **total** de calor:

$$
q_{\mathrm{total}}=\frac{T_Q-T_F}{R_{\mathrm{eq}}}
$$

**Valores e origem do subcálculo de [8]**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `q_total` | W | **a calcular neste passo [8]** |
| `T_Q` | °C | 45 — ✅ **(10)** |
| `T_F` | °C | 22 — ✅ **(11)** |
| `R_eq` | K/W | 0,0415838196 — **[7]** |

**Substituição:**

$$
q_{\mathrm{total}}=\frac{(45-22)\;\mathrm K}{0,0415838196\;\mathrm{K/W}}
$$

**Cálculos:**

$$
\Delta T_{\mathrm{total}}=45-22=23\;\mathrm K
$$

$$
\boxed{q_{\mathrm{total}}=553,10\;\mathrm W\quad\text{(subcálculo de [8])}}
$$

A queda de temperatura no material 1, pela relação deduzida `ΔT = qR`, é:

$$
T_Q-T_1=q_{\mathrm{total}}R_1
$$

Isolamos `T₁`:

$$
\boxed{T_1=T_Q-q_{\mathrm{total}}R_1}
$$

**Valores e origem para T₁**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `T₁` | °C | 🟧 **[8]** — a calcular |
| `T_Q` | °C | 45 — ✅ **(10)** |
| `q_total` | W | 553,099744 — subcálculo deste passo **[8]** |
| `R₁` | K/W | 0,0130208333 — **[2]** |

**Substituição e cálculo:**

$$
T_1=45-(553,099744\times0,0130208333)
$$

$$
T_1=45-7,20181958
$$

$$
\boxed{[8]\quad T_1=37,79818\;^\circ\mathrm C}
$$

**Ligação:** esta é a temperatura que os materiais 2 e 3 partilham na extremidade esquerda, sob **(Y)**.

### 🟧 [9] — Temperatura da interface T₂ (à direita dos ramos 2 e 3)

**Objetivo:** determinar a temperatura imediatamente **antes** do material 4.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Relação deduzida:

$$
\Delta T=qR
$$

A temperatura cai ao longo do material 4, da interface `T₂` até à face fria `T_F`:

$$
T_2-T_F=q_{\mathrm{total}}R_4
$$

Isolando:

$$
\boxed{T_2=T_F+q_{\mathrm{total}}R_4}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `T₂` | °C | 🟧 **[9]** — a calcular |
| `T_F` | °C | 22 — ✅ **(11)** |
| `q_total` | W | 553,099744 — subcálculo de **[8]** |
| `R₄` | K/W | 0,0220070423 — **[5]** |

**Substituição e cálculo:**

$$
T_2=22+(553,099744\times0,0220070423)
$$

$$
T_2=22+12,17208944
$$

$$
\boxed{[9]\quad T_2=34,17209\;^\circ\mathrm C}
$$

**Respostas finais da alínea b):**

$$
\boxed{T_1\approx37,80\;^\circ\mathrm C}
$$

$$
\boxed{T_2\approx34,17\;^\circ\mathrm C}
$$

**Ligação:** a diferença `T₁ − T₂` é a queda térmica dos ramos paralelos, incluindo o material 2.

---

## Alínea c) — Taxa de calor através da secção 2

### 🟧 [10] — Calcular q₂

**Objetivo:** determinar **apenas a taxa que passa no material 2**, não a taxa total da parede.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

Usando `R₂ = Δx₂/(k₂A₂)`, também da página 2, deduzimos:

$$
\boxed{q_2=\frac{T_1-T_2}{R_2}}
$$

A hipótese **(Y)** é essencial: a mesma diferença de temperatura `T₁ − T₂` atua nos materiais 2 e 3.

**Valores e origem — todos os símbolos da fórmula original**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| `q₂` | W | 🟧 **[10]** — a calcular |
| `k₂` | W/(m·K) | 0,75 — ✅ **(7)** |
| `A₂` | m² | 8,00 — **[1]** |
| `ΔT₂` | K | `T₁ − T₂`, resultados **[8]** e **[9]** |
| `Δx₂` | m | 0,075 — ✅ **(4)** convertido |
| `R₂` | K/W | 0,0125 — **[3]**, na forma equivalente deduzida |

**Primeiro, calcular a diferença entre as interfaces:**

$$
\Delta T_2=T_1-T_2
$$

$$
\Delta T_2=37,79818042-34,17208944
$$

$$
\Delta T_2=3,62609098\;\mathrm K
$$

**Substituição na fórmula original:**

$$
q_2=0,75\;\frac{\mathrm W}{\mathrm{m\cdot K}}
\times8,00\;\mathrm{m^2}
\times\frac{3,62609098\;\mathrm K}{0,075\;\mathrm m}
$$

**Cálculo:**

$$
q_2=\frac{0,75\times8\times3,62609098}{0,075}
$$

$$
\boxed{[10]\quad q_2=290,08728\;\mathrm W}
$$

**Resposta final da alínea c):**

$$
\boxed{q_2\approx290,09\;\mathrm W}
$$

Isto significa que a secção 2 transporta aproximadamente **290,09 joules por segundo**, dentro do modelo adotado.

---

## 6. Verificação e interpretação física

### 6.1. Unidades da resistência

A partir da fórmula original:

$$
R=\frac{\Delta x}{kA}
$$

$$
[R]=\frac{\mathrm m}{\left(\mathrm{W/(m\cdot K)}\right)\mathrm{m^2}}=\boxed{\mathrm{K/W}}
$$

### 6.2. Unidades da taxa de transferência

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\boxed{\mathrm W}
$$

O **fluxo** da alínea c) é uma **taxa de calor em W**. Se pedissem fluxo *por unidade de área*, a unidade seria W/m².

### 6.3. Conservação da taxa de calor na junção

Para verificar o ramo 3, utilizamos apenas a relação deduzida da condução:

$$
q_3=\frac{T_1-T_2}{R_3}
$$

Substituindo **[8]**, **[9]** e **[4]**:

$$
q_3=\frac{3,62609098}{0,0137867647}
\approx263,01247\;\mathrm W
$$

Então:

$$
q_2+q_3\approx290,08728+263,01247
$$

$$
\boxed{q_2+q_3\approx553,09975\;\mathrm W=q_{\mathrm{total}}}
$$

**Confirmação:** a taxa que entra nos ramos paralelos é igual à soma das taxas que passam por 2 e por 3, como exige o regime permanente ✅ **(12)**, com as hipóteses do modelo.

### 6.4. Ordem correta das temperaturas

$$
45\;^\circ\mathrm C
>37,80\;^\circ\mathrm C
>34,17\;^\circ\mathrm C
>22\;^\circ\mathrm C
$$

As temperaturas diminuem no sentido da transferência de calor, em conformidade com o esboço.

### 6.5. Comprovar a queda total de temperatura

$$
\Delta T_1\approx7,20182\;\mathrm K
$$

$$
\Delta T_{2\parallel3}\approx3,62609\;\mathrm K
$$

$$
\Delta T_4\approx12,17209\;\mathrm K
$$

$$
7,20182+3,62609+12,17209=23,00000\;\mathrm K
$$

Esta soma coincide com `45 − 22 = 23 K`.

**Limitação:** a representação por uma temperatura única em cada interface depende da hipótese **(Y)**; sem ela, a condução real nesta geometria pode envolver componentes bidimensionais, para as quais não temos dados de temperatura espacial suficientes.

---

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Condução térmica e resistências em série/paralelo, identificadas pelos pedidos de resistência, temperaturas das interfaces e fluxo na secção 2. |
| **Fórmulas?** | `R = Δx/(kA)` e `q = kAΔT/Δx`, ambas do `Formulário.pdf`, pág. 2. A partir delas deduzimos `q = ΔT/R`, associação em série e paralelo. |
| **Hipóteses?** | Condução unidimensional **(X)**, interfaces isotérmicas **(Y)** e contactos ideais **(Z)**. O regime permanente é **dado**, ✅ **(12)**. |
| **Resposta a)** | **[7]** `R_eq ≈ 0,04158 K/W`. |
| **Resposta b)** | **[8]** `T₁ ≈ 37,80 °C`; **[9]** `T₂ ≈ 34,17 °C`. |
| **Resposta c)** | **[10]** `q₂ ≈ 290,09 W`. |

### O que memorizar?

1. Ver primeiro o **esquema das camadas**: aqui **1 — (2 em paralelo com 3) — 4**.
2. Os materiais **1 e 4** usam a **área total**; os materiais **2 e 3** usam **metade da área**.
3. Calcular cada resistência **antes** da equivalente; não colocar os quatro materiais todos em série.
4. Em regime permanente, a taxa total atravessa 1 e 4, mas **divide-se** pelos materiais 2 e 3.
5. Para a alínea c), calcular **`q₂`**, e não confundir com **`q_total`**.

**REGRA CENTRAL:** Nenhum valor aparece antes de ser calculado, cada fórmula é escolhida a partir do enunciado e todas as hipóteses são identificadas separadamente dos dados.
