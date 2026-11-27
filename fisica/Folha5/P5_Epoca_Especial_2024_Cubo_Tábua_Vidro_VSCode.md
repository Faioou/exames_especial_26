![alt text](image-26.png)
![alt text](image-25.png)

# 1. Esboço visual — O que tenho e o que procuro?

A imagem mostra, de cima para baixo:

- Um **recipiente cúbico** que estava a **40 °C** ao ser retirado do forno.
- As **cinco faces expostas ao ambiente**, cuja temperatura é **25 °C**.
- A **face inferior do recipiente**, apoiada na madeira e não exposta diretamente ao ar do quarto.
- A **tábua de madeira**, com **2,0 cm** de espessura, apoiada numa **mesa de vidro**.

Incógnitas representadas:

- **a)** Energia perdida por radiação em 15 minutos: `ΔQ_rad = ?` **[6]**.
- **b)** Resistência térmica da madeira: `R_madeira = ?` **[7]**.
- **c)** Temperatura na interface tábua/vidro: `T_interface = ?` **[9]**.

O sentido **quente → frio** das setas da radiação e da condução é o sentido adotado no modelo; não se está a afirmar que conhecemos a temperatura da mesa.

---

# 2. Fundamentação física — Excertos literais do enunciado

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «atinge uma temperatura de 40 °C» | ✅ **(1)** `t_c = 40 °C`: temperatura inicial do recipiente ao sair do forno. | Para a **radiação térmica**, precisamos da temperatura absoluta do recipiente; converteremos para K. |
| «forma de um cubo, com uma área superficial de 0,24 m²» | ✅ **(2)** `A_total = 0,24 m²` e geometria cúbica. | A geometria permite obter a **área de uma face** e distinguir a área exposta da área de contacto. |
| «emissividade [...] de 0,80» | ✅ **(3)** `ε = 0,80`, sem unidade. | Em conjunto com a temperatura e a área, justifica a **lei de Stefan-Boltzmann para a troca líquida de radiação**. |
| «temperatura ambiente é de 25 °C» | ✅ **(4)** `t_amb = 25 °C`. | É a temperatura efetiva das superfícies envolventes **apenas sob hipótese**; entra na diferença das quartas potências da radiação. |
| «após 15 minutos» | ✅ **(5)** `Δt = 15 min`. | Justifica `q = ΔQ/Δt`, do formulário, depois de obtermos a taxa `q`. |
| «colocado diretamente em cima de uma tábua de madeira» | A face inferior toca na madeira. | A área de contacto é a de **uma face**; a face inferior não é uma das cinco faces radiantes diretamente expostas ao ambiente. |
| «espessura de 2,0 cm» | ✅ **(6)** `Δx = 2,0 cm` da madeira. | Faz parte de `R = Δx/(kA)`, da condução. |
| «condutividade térmica de 0,12 W/(m K)» | ✅ **(7)** `k_m = 0,12 W/(m·K)`. | Permite calcular a resistência térmica da tábua, juntamente com a espessura e a área de contacto. |
| «33% do calor [...] transferido à tábua de madeira exclusivamente por contacto» | ✅ **(8)** Fração `f = 0,33` de energia/potência atribuída ao contacto. | Podemos relacioná-la com a taxa de condução **se dissermos qual é a energia de referência dessa percentagem**. |
| «temperatura na interface tábua/mesa de vidro» | Incógnita da alínea c). | A partir de `q = kAΔT/Δx`, deduzimos `ΔT = qR`; para obter a temperatura inferior, precisamos ainda da temperatura superior da madeira. |

**Escolhas de fórmulas verdadeiramente justificadas:**

1. **Radiação**: emissividade **(3)**, temperaturas **(1)** e **(4)**, área **(2)** e energia perdida por unidade de tempo ⇒ `q = εσA(T_c⁴ − T_amb⁴)`.
2. **Energia durante 15 minutos**: o intervalo **(5)** ⇒ `q = ΔQ/Δt`.
3. **Resistência da tábua**: espessura **(6)**, condutividade **(7)**, área da face obtida de **(2)** ⇒ `R = Δx/(kA)`.
4. **Temperatura da interface**: percentagem **(8)**, potência atribuída ao contacto e resistência obtida ⇒ `q = kAΔT/Δx`, com `ΔT = qR` deduzida.

## 2.1. Hipóteses — Nunca confundir com factos

| Referência | Hipótese | Porque é considerada | Para que é necessária |
|---|---|---|---|
| **(X)** | O recipiente mantém-se aproximadamente a **40 °C durante os 15 minutos**. | É a simplificação habitual para calcular a energia como potência constante × tempo, mas o enunciado não a garante. | Para a alínea a); sem massa e calor específico não podemos calcular o arrefecimento real. |
| **(Y)** | O meio radiativo envolvente equivale a superfícies a **25 °C**, e o fator geométrico de troca é aproximadamente 1. | O enunciado só fornece a temperatura ambiente. | Para usar a fórmula de troca líquida por radiação do formulário. |
| **(Z)** | Na alínea a), consideram-se **as cinco faces do cubo expostas ao ambiente**, com área igual por face. | A sexta face está apoiada na tábua. | Para determinar a área diretamente radiativa. |
| **(W)** | Na alínea c), a face superior da tábua tem a mesma temperatura do recipiente (**40 °C**) e a transferência através da madeira pode ser tratada como **estacionária e unidimensional**. | É uma aproximação de contacto térmico ideal, sem resistência de contacto; não é demonstrada pelo enunciado. | Para calcular a temperatura inferior da tábua por uma única queda de temperatura. |
| **(V)** | Como **interpretação de trabalho**, os **33%** da alínea c) são aplicados à **taxa radiativa calculada na alínea a)**. | Permite prosseguir numericamente, mas a expressão «33% do calor do recipiente» pode significar 33% da perda **total**, não 33% da perda radiativa. | Para obter uma resposta numérica condicional à alínea c). |

> **Limitação importante:** o enunciado não determina a **perda total** de energia do recipiente por todos os mecanismos (radiação, condução e eventualmente convecção), nem a temperatura efetiva da mesa. Apresentaremos a solução **sob (X)–(V)**, assinalando uma leitura alternativa da percentagem.

**Confirmação na sebenta:** `Aula_10_11_12.pdf`, **pág. 6 (diapositivos 22–24)**, para a radiação; **pág. 7 (diapositivos 25–28)**, para resistência térmica e condução. O diapositivo 22 lembra que a radiação se troca nos dois sentidos, sendo o saldo do corpo mais quente para o mais frio.

---

# 3. Fórmulas físicas do formulário, SI e mapa das incógnitas

## 3.1. Fórmula da troca líquida por radiação

**Expressão original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=\varepsilon\sigma A\left(T_f^4-T_{viz}^4\right)}
$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Taxa líquida de transferência de calor por radiação | W |
| `ε` | Emissividade | Sem unidade |
| `σ` | Constante de Stefan-Boltzmann | W/(m²·K⁴) |
| `A` | Área emissora exposta | m² |
| `T_f` | Temperatura absoluta do recipiente | K |
| `T_viz` | Temperatura radiativa envolvente | K |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| `q` | W | W | **[5]**, ainda a calcular |
| `ε` | — | — | `0,80` — ✅ **(3)** |
| `σ` | W/(m²·K⁴) | W/(m²·K⁴) | `5,6697×10⁻⁸` — constante do formulário, pág. 2 |
| `A` | m² | m² | **[2]**, a calcular a partir de **(2)** e **(Z)** |
| `T_f` | K | K | **[3]**, a converter de **(1)** |
| `T_viz` | K | K | **[4]**, a converter de **(4)**, sob **(Y)** |

## 3.2. Fórmula para a energia num intervalo de tempo

**Expressão original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Taxa de transferência de calor | W = J/s |
| `ΔQ` | Energia transferida | J |
| `Δt` | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| `q` | W | W | **[5]**, a calcular |
| `ΔQ` | J | J | **[6]**, incógnita final da alínea a) |
| `Δt` | s | s | ✅ **(5)**: `15 min × 60 s/min`, a converter na resolução |

## 3.3. Fórmula da resistência térmica por condução

**Expressão original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `R` | Resistência térmica | K/W |
| `Δx` | Espessura | m |
| `k` | Condutividade térmica | W/(m·K) |
| `A` | Área perpendicular à condução | m² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| `R` | K/W | K/W | **[7]**, incógnita final da alínea b) |
| `Δx` | m | m | ✅ **(6)**: `2,0 cm`, a converter |
| `k` | W/(m·K) | W/(m·K) | ✅ **(7)**: `0,12` |
| `A` | m² | m² | **[1]**, área da face do cubo, a calcular |

## 3.4. Fórmula da condução e queda de temperatura

**Expressão original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Com** `R = Δx/(kA)`, podemos deduzir, sem introduzir uma nova lei física:

$$
\boxed{q=\frac{\Delta T}{R}\quad\Longrightarrow\quad\Delta T=qR}
$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| `q` | Potência térmica conduzida | W |
| `k` | Condutividade | W/(m·K) |
| `A` | Área de contacto | m² |
| `ΔT` | Diferença de temperatura | K |
| `Δx` | Espessura | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| `q_contacto` | W | W | **[8]**, a calcular com **(8)** sob **(V)** |
| `k` | W/(m·K) | W/(m·K) | ✅ **(7)**: `0,12` |
| `A` | m² | m² | **[1]**, a calcular |
| `Δx` | m | m | ✅ **(6)**: `0,020 m` após conversão |
| `ΔT` | K | K | A calcular a partir de **[8]** e **[7]**; entra em **[9]** |

---

# 4. Tabelas por objeto e conversões

## 4.1. Recipiente cúbico

| Grandeza | Símbolo | Dado / referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Área superficial total | `A_total` | `0,24 m²` — **(2)** | — | `0,24 m²` |
| Número de faces | `N` | Geometria de um cubo | 6 | `6` |
| Área de cada face | `A_face` | — | `A_total/6` | **[1]**, a calcular |
| Área radiativa para o quarto | `A_rad` | Face inferior apoiada na madeira | `5 A_face` — **(Z)** | **[2]**, a calcular |
| Temperatura inicial | `t_c` | `40 °C` — **(1)** | `40 + 273,15` | **[3]**, a calcular |
| Emissividade | `ε` | `0,80` — **(3)** | — | `0,80` |

## 4.2. Ambiente

| Grandeza | Símbolo | Dado / referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Temperatura ambiente | `t_amb` | `25 °C` — **(4)** | `25 + 273,15` | **[4]**, a calcular |
| Intervalo de tempo | `Δt` | `15 min` — **(5)** | `15 × 60` | `900 s` após a conversão |

## 4.3. Tábua de madeira

| Grandeza | Símbolo | Dado / referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Espessura | `Δx` | `2,0 cm` — **(6)** | `2,0/100` | `0,020 m` |
| Condutividade | `k_m` | `0,12 W/(m·K)` — **(7)** | — | `0,12 W/(m·K)` |
| Área de contacto | `A_contacto` | Uma face do cubo | Usar **[1]** | A calcular |
| Resistência térmica | `R_m` | — | `Δx/(k_m A_contacto)` | **[7]**, a calcular |

## 4.4. Mesa de vidro

| Grandeza | Símbolo | Dado / referência | Operação / conversão | Valor final |
|---|---|---|---|---|
| Temperatura da superfície | `T_mesa` | Não fornecida | Não determinável diretamente | **Desconhecida** |
| Resistência de contacto | `R_contacto` | Não fornecida | Não determinável diretamente | **Desconhecida** |
| Temperatura na interface tábua/vidro | `T_interface` | Pedida na alínea c) | Modelo sob **(W)** e **(V)** | **[9]**, a calcular |

---

# 5. Resolução matemática — Fórmula → valores → substituição → cálculo → resultado

## 🟧 [1] — Área da face do cubo

**Objetivo:** determinar a área de contacto do recipiente com a madeira e a área de uma face.

**Relação geométrica**, não uma fórmula física adicional:

$$
A_{total}=6A_{face}
$$

| Símbolo | Valor e origem |
|---|---|
| `A_total` | `0,24 m²` — ✅ **(2)** |
| `6` | Número de faces de um cubo |
| `A_face` | **[1]**, a calcular |

$$
A_{face}=\frac{A_{total}}{6}=\frac{0,24\ \mathrm{m^2}}{6}
$$

$$
\boxed{[1]\quad A_{face}=0,040\ \mathrm{m^2}}
$$

**Ligação:** Esta é a área que entra na resistência da tábua, na alínea b).

## 🟧 [2] — Área do cubo exposta diretamente ao ambiente

**Objetivo:** identificar a área de troca radiativa com o quarto.

**Relação geométrica:** uma face toca na madeira; restam cinco faces expostas sob **(Z)**.

| Símbolo | Valor e origem |
|---|---|
| `A_face` | `0,040 m²` — **[1]** |
| `5` | Faces expostas ao quarto, sob **(Z)** |
| `A_rad` | **[2]**, a calcular |

$$
A_{rad}=5A_{face}=5\times0,040
$$

$$
\boxed{[2]\quad A_{rad}=0,200\ \mathrm{m^2}}
$$

**Ligação:** Utilizaremos esta área na fórmula radiativa.

## 🟧 [3] — Temperatura absoluta do recipiente

**Objetivo:** converter a temperatura do cubo para a unidade exigida pela lei de Stefan-Boltzmann do formulário.

**Fórmula de destino:** `q = εσA(T_f⁴ − T_viz⁴)`.

**Conversão de escala:**

$$
T(\mathrm K)=t({}^\circ\mathrm C)+273,15
$$

| Símbolo | Valor e origem |
|---|---|
| `t_c` | `40 °C` — ✅ **(1)** |
| `273,15` | Deslocamento entre as escalas Celsius e kelvin |
| `T_c` | **[3]**, a calcular |

$$
T_c=40+273,15
$$

$$
\boxed{[3]\quad T_c=313,15\ \mathrm K}
$$

## 🟧 [4] — Temperatura absoluta do ambiente

**Objetivo:** converter a temperatura efetiva envolvente para kelvin, sob **(Y)**.

**Fórmula de destino:** `q = εσA(T_f⁴ − T_viz⁴)`.

**Conversão:**

$$
T(\mathrm K)=t({}^\circ\mathrm C)+273,15
$$

| Símbolo | Valor e origem |
|---|---|
| `t_amb` | `25 °C` — ✅ **(4)** |
| `273,15` | Deslocamento entre escalas |
| `T_amb` | **[4]**, a calcular |

$$
T_{amb}=25+273,15
$$

$$
\boxed{[4]\quad T_{amb}=298,15\ \mathrm K}
$$

## 🟧 [5] — Taxa líquida de radiação emitida para o quarto

**Objetivo:** determinar a energia perdida **por segundo** pelas cinco faces expostas.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=\varepsilon\sigma A\left(T_f^4-T_{viz}^4\right)}
$$

| Símbolo | Valor e origem |
|---|---|
| `q_rad` | **[5]**, a calcular |
| `ε` | `0,80` — ✅ **(3)** |
| `σ` | `5,6697×10⁻⁸ W/(m²·K⁴)` — formulário |
| `A_rad` | `0,200 m²` — **[2]** |
| `T_c` | `313,15 K` — **[3]** |
| `T_amb` | `298,15 K` — **[4]** |

**Substituição:**

$$
q_{rad}=0,80\times\left(5,6697\times10^{-8}\right)\times0,200
\times\left(313,15^4-298,15^4\right)
$$

**Cálculos:**

$$
313,15^4\approx9,616337\times10^9
$$

$$
298,15^4\approx7,902041\times10^9
$$

$$
313,15^4-298,15^4\approx1,714296\times10^9\ \mathrm{K^4}
$$

$$
q_{rad}\approx0,80\times5,6697\times10^{-8}
\times0,200\times1,714296\times10^9
$$

$$
\boxed{[5]\quad q_{rad}\approx15,55\ \mathrm W}
$$

**Ligação:** Usaremos esta taxa no passo [6] e, **sob a hipótese (V)**, como referência na alínea c).

## 🟧 [6] — Alínea a): energia radiada durante 15 minutos

**Objetivo:** obter a energia perdida por radiação, admitindo temperatura aproximadamente constante **(X)**.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Isolamento:**

$$
\Delta Q=q\Delta t
$$

| Símbolo | Valor e origem |
|---|---|
| `ΔQ_rad` | **[6]**, a calcular |
| `q_rad` | `15,55127 W` — **[5]**, conservando precisão |
| `Δt` | `15 min` — ✅ **(5)**; `15 × 60 = 900 s` |

**Substituição:**

$$
\Delta Q_{rad}=15,55127\ \mathrm{J/s}\times900\ \mathrm s
$$

$$
\boxed{[6]\quad\Delta Q_{rad}\approx13\,996\ \mathrm J
\approx14,0\ \mathrm{kJ}}
$$

### Resposta da alínea a)

**Sob (X), (Y) e (Z), a perda por radiação para o quarto em 15 minutos é aproximadamente `14,0 kJ`.**

**Não é possível garantir que seja a perda total de calor do recipiente:** além da radiação, pode transferir calor por condução para a madeira e por convecção; a temperatura pode ainda variar ao longo do intervalo. Faltam dados para integrar essa evolução.

**Outra aproximação possível:** usando toda a área de `0,24 m²` como se as seis faces radi­assem para o quarto, obter-se-ia `ΔQ_rad ≈ 16,80 kJ`. Este número **não corresponde às cinco faces realmente expostas**, pelo que só é aplicável se essa simplificação for expressamente assumida.

---

## 🟧 [7] — Alínea b): resistência térmica da tábua de madeira

**Objetivo:** calcular a resistência oferecida pela madeira à passagem de calor do cubo para a mesa.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| `R_m` | **[7]**, a calcular |
| `Δx` | `2,0 cm ÷ 100 = 0,020 m` — ✅ **(6)** |
| `k_m` | `0,12 W/(m·K)` — ✅ **(7)** |
| `A_contacto` | `0,040 m²` — **[1]** |

**Substituição:**

$$
R_m=\frac{0,020\ \mathrm m}{0,12\ \mathrm{W/(m\cdot K)}\times0,040\ \mathrm{m^2}}
$$

**Cálculos:**

$$
0,12\times0,040=0,0048
$$

$$
R_m=\frac{0,020}{0,0048}
$$

$$
\boxed{[7]\quad R_m\approx4,17\ \mathrm{K/W}}
$$

### Resposta da alínea b)

**A resistência térmica da tábua é aproximadamente `4,17 K/W`, para a área de contacto de uma face do cubo.**

> Este valor é apenas a resistência **da madeira** no modelo de condução unidimensional. Não inclui resistências de contacto nem a resistência térmica da mesa de vidro.

---

## 🟧 [8] — Potência térmica atribuída ao contacto com a tábua

**Objetivo:** converter a percentagem **(8)** numa taxa, mantendo a interpretação **(V)** identificada na fundamentação.

Não se trata de uma nova fórmula física; é a aplicação da percentagem do enunciado a uma taxa conhecida:

$$
q_{contacto}=f\,q_{referencia}
$$

A taxa térmica de referência foi calculada pela fórmula radiativa original `q = εσA(T_f⁴ − T_viz⁴)`, do formulário.

| Símbolo | Valor e origem |
|---|---|
| `q_contacto` | **[8]**, a calcular |
| `f` | `0,33` — ✅ **(8)** |
| `q_referencia` | `15,55127 W` — **[5]**, apenas sob **(V)** |

**Substituição:**

$$
q_{contacto}=0,33\times15,55127
$$

$$
\boxed{[8]\quad q_{contacto}\approx5,13\ \mathrm W}
$$

**Ligação:** Esta potência, combinada com a resistência da madeira **[7]**, permite obter a queda de temperatura.

---

## 🟧 [9] — Alínea c): temperatura na interface tábua/mesa de vidro

**Objetivo:** determinar a temperatura na face inferior da tábua, sob a hipótese de contacto térmico ideal e condução estacionária **(W)**.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

**Dedução:**

$$
q=\frac{\Delta T}{R}
\quad\Longrightarrow\quad
\Delta T=qR
$$

Sob **(W)**, a temperatura na face superior da madeira é `40 °C` e, tomando o sentido para baixo como sentido positivo da perda térmica:

$$
T_{superior}-T_{interface}=q_{contacto}R_m
$$

**Isolamento da incógnita:**

$$
\boxed{T_{interface}=T_{superior}-q_{contacto}R_m}
$$

| Símbolo | Valor e origem |
|---|---|
| `T_interface` | **[9]**, a calcular |
| `T_superior` | `40 °C` — ✅ **(1)**, sob **(W)** |
| `q_contacto` | `5,13192 W` — **[8]** |
| `R_m` | `4,16667 K/W` — **[7]** |

**Substituição:**

$$
T_{interface}=40\ ^\circ\mathrm C
-\left(5,13192\ \mathrm W\right)
\left(4,16667\ \mathrm{K/W}\right)
$$

**Cálculo:**

$$
\Delta T_m\approx21,383\ \mathrm K
$$

$$
T_{interface}=40-21,383
$$

$$
\boxed{[9]\quad T_{interface}\approx18,62\ ^\circ\mathrm C}
$$

### Resposta da alínea c)

**O valor `18,62 °C` é apenas o resultado algébrico condicionado a (V) e (W), e NÃO uma temperatura fisicamente comprovada pelo enunciado.**

**Porquê a ressalva?** O ambiente está a `25 °C`, mas o modelo prevê uma superfície da mesa a `18,62 °C`. Se a mesa tiver permanecido à temperatura ambiente e não houver um mecanismo de arrefecimento suplementar, este resultado não representa uma solução estacionária plausível. Faltam a temperatura da mesa e as condições de contacto/transferência.

**Outra leitura de «33% do calor»:** se os `33%` forem da **perda total do recipiente**, e se os restantes `67%` forem exclusivamente por radiação, então, sob estas **duas hipóteses adicionais**:

$$
q_{contacto}=\frac{0,33}{0,67}\,q_{rad}
\approx7,66\ \mathrm W
$$

$$
T_{interface}=40-7,66\times4,16667
\approx8,09\ ^\circ\mathrm C
$$

Esta alternativa mostra a ambiguidade: **sem definir a base dos 33% e a condição da mesa, não há uma resposta única rigorosamente sustentada para a alínea c)**.

---

# 6. Verificação e interpretação

## 6.1. Unidades SI

**Radiação:**

$$
[q]=\frac{\mathrm W}{\mathrm{m^2K^4}}
\times\mathrm{m^2}\times\mathrm{K^4}
=\mathrm W
$$

**Energia:**

$$
[\Delta Q]=[q][\Delta t]=\mathrm{W\cdot s}=\mathrm J
$$

**Resistência:**

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}=\mathrm{K/W}
$$

**Diferença de temperatura:**

$$
[\Delta T]=[q][R]=\mathrm W\times\mathrm{K/W}=\mathrm K
$$

## 6.2. Sinais e sentido físico

- O recipiente está inicialmente a `40 °C`, acima do ambiente a `25 °C`: a perda **líquida por radiação** tem sinal positivo se definida do recipiente para o meio envolvente.
- A face inferior do cubo não integra as cinco faces expostas ao ambiente, embora possa trocar energia com a madeira.
- O cálculo da resistência da madeira é positivo e independente da temperatura da mesa.
- O cálculo da temperatura inferior depende de uma potência de contacto **não determinada de modo inequívoco** pelo enunciado e de condições de fronteira não fornecidas.

## 6.3. O que podemos afirmar com segurança?

| Alínea | Resultado | Condição de validade |
|---|---|---|
| **a)** | `ΔQ_rad ≈ 14,0 kJ` | Radiação pelas cinco faces expostas; temperatura do cubo mantida aproximadamente constante durante 15 min; ambiente radiativo a 25 °C. |
| **b)** | `R_madeira ≈ 4,17 K/W` | Área de contacto igual à de uma face; condução unidimensional. |
| **c)** | `T_interface ≈ 18,62 °C` | **Valor algébrico meramente condicionado**: 33% da potência radiativa calculada e face superior da madeira a 40 °C. Sem essas hipóteses, indeterminado. |

---

# 7. Resumo para o exame

**Matéria:** radiação líquida entre um corpo e o ambiente; energia transferida num intervalo; resistência térmica por condução.

**Como escolher as fórmulas pelo enunciado:**

- «Emissividade», «temperatura» e «energia perdida» ⇒ fórmula radiativa do formulário.
- «15 minutos» ⇒ fórmula `q = ΔQ/Δt`.
- «Espessura», «condutividade» e «tábua» ⇒ `R = Δx/(kA)`.
- «33%» e «temperatura na interface» ⇒ calcular a potência atribuída ao contacto e, **apenas com condições de fronteira justificadas**, utilizar a queda `ΔT = qR`.

**Fórmulas físicas do `Formulário.pdf`, página 2:**

$$
\boxed{q=\varepsilon\sigma A\left(T_f^4-T_{viz}^4\right)}
$$

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Hipóteses:** **(X)** temperatura do recipiente constante, **(Y)** ambiente radiativo equivalente a 25 °C, **(Z)** cinco faces expostas, **(W)** condução estacionária e contacto ideal, **(V)** interpretação dos 33%.

**Respostas condicionadas:** a) `14,0 kJ` (radiação pelas cinco faces); b) `4,17 K/W`; c) `18,62 °C` (modelo algébrico, com insuficiência de dados físicos para a temperatura real).

**O que memorizar:** nunca utilizar automaticamente a área superficial **total** de um objeto quando parte dela está em contacto com outro material; nunca confundir potência radiativa com a **perda total**; e nunca calcular uma temperatura de interface sem indicar a potência que atravessa a camada e as condições de fronteira assumidas.
