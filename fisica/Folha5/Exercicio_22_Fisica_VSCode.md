![alt text](image-10.png)
![alt text](image-9.png)
No esboço estão representadas as três situações do enunciado:

- **alínea a)** o estudante, com a pele a `37 °C`, nu num quarto a `22 °C`, perdendo energia por **radiação**;
- **alínea b)** a tábua de madeira, com espessura `2,5 cm`, área de contacto `0,80 m²` e condutividade `0,13 W/(m·K)`;
- **alínea c)** a condução de calor do corpo para a tábua e a temperatura pedida na interface **tábua/chão**.

As incógnitas a determinar são:

- **a)** `ΔQ = ?`
- **b)** `R_tábua = ?`
- **c)** `T_tábua/chão = ?`

---

## 2. Fundamentação física a partir do enunciado

### 2.1. Excertos, significado físico e consequência para a fórmula

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «quarto que se encontra a 22 °C» | ✅ **(1)** Temperatura do meio envolvente: `T_q = 22 °C`. | Na radiação líquida, a pele emite e também recebe radiação do quarto. |
| «temperatura da pele ... 37 °C» | ✅ **(2)** Temperatura da pele: `T_p = 37 °C`. | Entra na fórmula da radiação. |
| «emissividade da pele seja 0,90» | ✅ **(3)** `ε = 0,90`. | Permite usar a fórmula da radiação térmica. |
| «área superficial de 1,85 m²» | ✅ **(4)** `A = 1,85 m²`. | Entra na fórmula da radiação. |
| «num quarto de hora» | ✅ **(5)** `Δt = 15 min`. | Teremos de converter para segundos para usar `ΔQ = qΔt`. |
| «espessura de 2,5 cm» | ✅ **(6)** `Δx = 2,5 cm`. | Entra em `R = Δx/(kA)`. |
| «condutividade térmica de 0,13 W/(m·K)» | ✅ **(7)** `k = 0,13 W/(m·K)`. | Entra em `R = Δx/(kA)`. |
| «área de contacto é 0,80 m²» | ✅ **(8)** `A_c = 0,80 m²`. | É a área a usar na resistência da tábua. |
| «45% do calor produzido pelo corpo ... for transferido à tábua exclusivamente por contacto» | ✅ **(9)** Apenas `45%` da potência térmica do corpo vai para a tábua. | Permite calcular a potência conduzida na alínea c). |
| «temperatura na interface tábua/chão» | Incógnita final da alínea c). | Usaremos a queda de temperatura ao longo da tábua. |

### 2.2. O que está implícito e que precisamos de assumir

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Na alínea a), a perda de calor considerada é apenas por **radiação**. | O enunciado fornece emissividade, área e temperaturas, que são precisamente as grandezas relevantes na radiação. | Para usar a lei de Stefan-Boltzmann. |
| **(Y)** | O quarto comporta-se como um meio envolvente aproximadamente uniforme a `22 °C`. | É dada uma única temperatura do quarto. | Para representar a radiação líquida da pele para o ambiente. |
| **(Z)** | Na alínea c), a potência térmica do corpo é a mesma potência perdida na alínea a), nas condições anteriormente referidas. | O enunciado manda usar «as condições referidas anteriormente». | Para obter a potência que chega à tábua. |
| **(W)** | Na alínea c), despreza-se a resistência de contacto entre pele e tábua; assim, a face superior da tábua fica aproximadamente a `37 °C`. | O enunciado não fornece resistência de contacto nem outra temperatura de contacto. | Para calcular a temperatura na interface tábua/chão. |
| **(V)** | Na alínea c), o calor atravessa a tábua em regime estacionário e aproximadamente em uma dimensão. | A tábua é descrita por espessura, condutividade e área de contacto. | Para aplicar `R = Δx/(kA)` e `q = ΔT/R`. |

### 2.3. Ligação à matéria das sebentas

- Na sebenta **`Aula_10_11_12.pdf`**, na parte da **radiação térmica**, usa-se a lei de **Stefan-Boltzmann**.
- Na mesma sebenta, na parte da **condução térmica**, usa-se a resistência térmica de uma placa e a relação entre fluxo de calor e diferença de temperatura.

---

## 3. Fórmulas do formulário, unidades SI e mapa das incógnitas

### Fórmula 1 — Potência radiada por uma superfície

**Expressão original do `Formulário.pdf`:**

$$
P = \varepsilon \sigma A T^4
$$

Esta é a potência emitida por uma superfície a temperatura `T`.

Como a pele **emite** radiação mas também **recebe** radiação do quarto, e pela informação das sebentas sobre troca líquida por radiação, usamos:

$$
q_{rad} = \varepsilon \sigma A \left(T_p^4 - T_q^4\right)
$$

#### Unidades SI

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q_rad` | taxa líquida de transferência de calor por radiação | `W` |
| `ε` | emissividade | sem unidade |
| `σ` | constante de Stefan-Boltzmann | `W/(m²·K⁴)` |
| `A` | área superficial | `m²` |
| `T` | temperatura absoluta | `K` |

#### Unidades e valores a usar

| Símbolo | Unidade a utilizar | Valor e origem |
|---|---|---|
| `q_rad` | `W` | 🟧 **[3]** — a calcular |
| `ε` | — | `0,90`, dado **(3)** |
| `σ` | `W/(m²·K⁴)` | constante do formulário |
| `A` | `m²` | `1,85`, dado **(4)** |
| `T_p` | `K` | 🟧 **[1]** — converter de **(2)** |
| `T_q` | `K` | 🟧 **[2]** — converter de **(1)** |

---

### Fórmula 2 — Energia transferida num intervalo de tempo

**Expressão original do `Formulário.pdf`:**

$$
q = \frac{\Delta Q}{\Delta t}
$$

Daqui deduzimos:

$$
\Delta Q = q\,\Delta t
$$

#### Unidades SI

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | taxa de transferência de calor | `W = J/s` |
| `ΔQ` | energia transferida | `J` |
| `Δt` | intervalo de tempo | `s` |

#### Unidades e valores a usar

| Símbolo | Unidade a utilizar | Valor e origem |
|---|---|---|
| `ΔQ` | `J` | 🟧 **[4]** — a calcular |
| `q` | `W` | valor vindo de **[3]** |
| `Δt` | `s` | 🟧 **[2b]** — converter de **(5)** |

---

### Fórmula 3 — Resistência térmica por condução

**Expressão original do `Formulário.pdf`:**

$$
R = \frac{\Delta x}{kA}
$$

#### Unidades SI

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `R` | resistência térmica | `K/W` |
| `Δx` | espessura | `m` |
| `k` | condutividade térmica | `W/(m·K)` |
| `A` | área de contacto | `m²` |

#### Unidades e valores a usar

| Símbolo | Unidade a utilizar | Valor e origem |
|---|---|---|
| `R_tábua` | `K/W` | 🟧 **[5]** — a calcular |
| `Δx` | `m` | `0,025`, vindo de **(6)** |
| `k` | `W/(m·K)` | `0,13`, dado **(7)** |
| `A_c` | `m²` | `0,80`, dado **(8)** |

---

### Fórmula 4 — Relação entre fluxo e queda de temperatura na tábua

Da fórmula do formulário

$$
q = kA\frac{\Delta T}{\Delta x}
$$

com

$$
R = \frac{\Delta x}{kA}
$$

podemos deduzir:

$$
q = \frac{\Delta T}{R}
qquad \Rightarrow \qquad
\Delta T = qR
$$

#### Unidades SI

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | taxa de transferência de calor | `W` |
| `ΔT` | diferença de temperatura | `K` |
| `R` | resistência térmica | `K/W` |

#### Unidades e valores a usar

| Símbolo | Unidade a utilizar | Valor e origem |
|---|---|---|
| `q_contacto` | `W` | 🟧 **[6]** — a calcular a partir de **[3]** e **(9)** |
| `R_tábua` | `K/W` | valor vindo de **[5]** |
| `ΔT_tábua` | `K` | 🟧 **[7]** — a calcular |

---

## 4. Tabelas por objeto

### 4.1. Corpo do estudante — radiação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Temperatura da pele | `T_p` | `37 °C` — **(2)** | `+273,15` | 🟧 **[1]** |
| Temperatura do quarto | `T_q` | `22 °C` — **(1)** | `+273,15` | 🟧 **[2]** |
| Emissividade | `ε` | `0,90` — **(3)** | — | `0,90` |
| Área superficial | `A` | `1,85 m²` — **(4)** | — | `1,85 m²` |
| Intervalo de tempo | `Δt` | `15 min` — **(5)** | `×60` | 🟧 **[2b]** |

### 4.2. Tábua de madeira

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | `Δx` | `2,5 cm` — **(6)** | `/100` | `0,025 m` |
| Condutividade | `k` | `0,13 W/(m·K)` — **(7)** | — | `0,13 W/(m·K)` |
| Área de contacto | `A_c` | `0,80 m²` — **(8)** | — | `0,80 m²` |
| Resistência térmica | `R_tábua` | a calcular | fórmula do formulário | 🟧 **[5]** |

---

## 5. Resolução

### 🟧 [1] Converter a temperatura da pele para kelvin

**Objetivo:** preparar `T_p` para a fórmula de Stefan-Boltzmann.

$$
T(K) = t(°C) + 273,15
$$

Substituição:

$$
T_p = 37 + 273,15
$$

$$
\boxed{[1]\; T_p = 310,15\;K}
$$

---

### 🟧 [2] Converter a temperatura do quarto para kelvin

**Objetivo:** preparar `T_q` para a fórmula de Stefan-Boltzmann.

$$
T_q = 22 + 273,15
$$

$$
\boxed{[2]\; T_q = 295,15\;K}
$$

Além disso, convertendo o tempo:

$$
\Delta t = 15\times60
$$

$$
\boxed{[2b]\; \Delta t = 900\;s}
$$

---

### 🟧 [3] Calcular a taxa líquida de perda de calor por radiação

**Objetivo:** obter a potência térmica perdida pelo estudante nas condições da alínea a).

**Fórmula original do formulário:**

$$
P = \varepsilon \sigma A T^4
$$

**Adaptação com base na sebenta para troca líquida com o ambiente:**

$$
q_{rad} = \varepsilon \sigma A \left(T_p^4 - T_q^4\right)
$$

**Valores e origem**

| Símbolo | Valor |
|---|---|
| `ε` | `0,90` — **(3)** |
| `σ` | `5,67×10^{-8} W/(m²·K⁴)` — formulário |
| `A` | `1,85 m²` — **(4)** |
| `T_p` | `310,15 K` — **[1]** |
| `T_q` | `295,15 K` — **[2]** |

**Substituição:**

$$
q_{rad} = 0,90\times 5,67\times10^{-8}\times1,85\times\left(310,15^4-295,15^4\right)
$$

**Cálculo:**

$$
q_{rad} \approx 157,12\;W
$$

$$
\boxed{[3]\; q_{rad} \approx 157,12\;W}
$$

---

### 🟧 [4] Alínea a) — quantidade de calor perdida em 15 minutos

**Objetivo:** calcular a energia perdida num quarto de hora.

**Fórmula original do formulário:**

$$
q = \frac{\Delta Q}{\Delta t}
$$

**Isolando a energia:**

$$
\Delta Q = q\,\Delta t
$$

**Valores e origem**

| Símbolo | Valor |
|---|---|
| `q` | `157,12 W` — **[3]** |
| `Δt` | `900 s` — **[2b]** |

**Substituição:**

$$
\Delta Q = 157,12\times900
$$

**Cálculo:**

$$
\Delta Q \approx 141409,9\;J
$$

$$
\boxed{[4]\; \Delta Q \approx 1,4140\times10^5\;J}
$$

**Resultado da alínea a):**

$$
\boxed{\Delta Q \approx 141,40\times10^3\;J}
$$

Coincide com a resposta do professor.

---

### 🟧 [5] Alínea b) — resistência térmica da tábua

**Objetivo:** determinar a resistência oferecida pela tábua à transferência de calor.

**Fórmula original do formulário:**

$$
R = \frac{\Delta x}{kA}
$$

**Valores e origem**

| Símbolo | Valor |
|---|---|
| `Δx` | `0,025 m` — **(6)** convertido |
| `k` | `0,13 W/(m·K)` — **(7)** |
| `A_c` | `0,80 m²` — **(8)** |

**Substituição:**

$$
R_{tábua} = \frac{0,025}{0,13\times0,80}
$$

**Cálculo:**

$$
R_{tábua} = \frac{0,025}{0,104} \approx 0,24038\;K/W
$$

$$
\boxed{[5]\; R_{tábua} \approx 0,240\;K/W}
$$

**Resultado da alínea b):**

$$
\boxed{R_{tábua} \approx 0,240\;K/W}
$$

Coincide com a resposta do professor.

---

### 🟧 [6] Alínea c) — potência térmica transferida para a tábua

**Objetivo:** calcular a potência que chega à tábua por contacto.

O enunciado diz que **45%** do calor produzido pelo corpo, nas condições anteriormente referidas, é transferido para a tábua.

Pela hipótese **(Z)**, tomamos como potência térmica do corpo a potência obtida na alínea a):

$$
q_{corpo} = q_{rad} \approx 157,12\;W
$$

Logo:

$$
q_{contacto} = 0,45\,q_{corpo}
$$

**Substituição:**

$$
q_{contacto} = 0,45\times157,12
$$

**Cálculo:**

$$
q_{contacto} \approx 70,70\;W
$$

$$
\boxed{[6]\; q_{contacto} \approx 70,70\;W}
$$

---

### 🟧 [7] Calcular a queda de temperatura na tábua

**Objetivo:** usar a potência conduzida e a resistência da tábua para obter a queda de temperatura entre as suas faces.

Da condução térmica, a partir das fórmulas do formulário:

$$
q = \frac{\Delta T}{R}
\qquad\Rightarrow\qquad
\Delta T = qR
$$

**Valores e origem**

| Símbolo | Valor |
|---|---|
| `q_contacto` | `70,70 W` — **[6]** |
| `R_tábua` | `0,24038 K/W` — **[5]** |

**Substituição:**

$$
\Delta T_{tábua} = 70,70\times0,24038
$$

**Cálculo:**

$$
\Delta T_{tábua} \approx 16,99\;K
$$

$$
\boxed{[7]\; \Delta T_{tábua} \approx 17,0\;K}
$$

---

### 🟧 [8] Alínea c) — temperatura na interface tábua/chão

**Objetivo:** determinar a temperatura da face inferior da tábua, em contacto com o chão.

Pela hipótese **(W)**, a face superior da tábua está aproximadamente à temperatura da pele:

$$
T_{sup} \approx 37\;°C
$$

A temperatura na interface tábua/chão será então:

$$
T_{t/c} = T_{sup} - \Delta T_{tábua}
$$

**Substituição:**

$$
T_{t/c} = 37 - 16,99
$$

**Cálculo:**

$$
T_{t/c} \approx 20,01\;°C
$$

$$
\boxed{[8]\; T_{t/c} \approx 20,0\;°C}
$$

**Resultado da alínea c):**

$$
\boxed{T_{tábua/chão} \approx 20,0\;°C}
$$

Coincide com a resposta do professor.

---

## 6. Verificação e interpretação

### Verificação das unidades

Na radiação líquida:

$$
[q] = 1\times \frac{W}{m^2K^4}\times m^2\times K^4 = W
$$

Na energia perdida:

$$
[\Delta Q] = W\times s = J
$$

Na resistência térmica:

$$
[R] = \frac{m}{(W/(m\cdot K))\,m^2} = K/W
$$

Na queda de temperatura:

$$
[\Delta T] = W\times K/W = K
$$

Tudo está coerente.

### Interpretação física

- A perda de energia da alínea a) é elevada porque a pele está mais quente do que o quarto e o corpo tem uma área superficial grande.
- A tábua oferece uma resistência moderada à passagem de calor: `0,240 K/W`.
- Na alínea c), a queda de temperatura ao longo da tábua é de cerca de `17 °C`; por isso, partindo de `37 °C` no topo, a base da tábua fica a cerca de `20 °C`.

Isto mostra que a maior parte do arrefecimento por contacto acontece **ao longo da tábua**.

---

## 7. Resumo para o exame

### Matéria
- radiação térmica;
- energia transferida num intervalo de tempo;
- condução térmica e resistência térmica.

### Fórmulas usadas

**Do formulário:**

$$
P = \varepsilon\sigma AT^4
$$

$$
q = \frac{\Delta Q}{\Delta t}
$$

$$
R = \frac{\Delta x}{kA}
$$

$$
q = kA\frac{\Delta T}{\Delta x}
$$

**Deduções usadas com apoio da sebenta:**

$$
q_{rad} = \varepsilon\sigma A\left(T_p^4-T_q^4\right)
$$

$$
\Delta Q = q\,\Delta t
$$

$$
q = \frac{\Delta T}{R}
qquad ; \qquad
\Delta T = qR
$$

### Hipóteses principais
- **(X)** a perda na alínea a) é tratada como radiação;
- **(Y)** o quarto é uniforme a `22 °C`;
- **(Z)** a potência do corpo na alínea c) é a mesma da alínea a);
- **(W)** a face superior da tábua fica aproximadamente a `37 °C`;
- **(V)** condução unidimensional na tábua.

### Respostas finais
- **a)** `ΔQ ≈ 141,40×10^3 J`
- **b)** `R_tábua ≈ 0,240 K/W`
- **c)** `T_tábua/chão ≈ 20,0 °C`

### O que memorizar
Se o exercício der **emissividade, área e temperaturas**, estamos no tema da **radiação térmica**. Se der **espessura, condutividade e área de contacto**, estamos no tema da **condução** e devemos usar a resistência térmica.
