![alt text](image-1.png)

![alt text](image-2.png)

**Matéria:** transferência de calor por condução; resistências térmicas em série.

**Objetivos do enunciado:**

- **a)** Determinar a resistência térmica da parede composta, $R_{\mathrm{eq}}=\;?$
- **b)** Determinar a taxa de calor que atravessa **1 m²** da parede, $q=\;?$, e o fluxo por unidade de área, $q/A=\;?$.
- **c)** Calcular as temperaturas nas interfaces pedra–espuma, $T_{p-e}=\;?$, e espuma–madeira, $T_{e-m}=\;?$.


**Legenda das incógnitas no esboço:**

- **a) $R_{\mathrm{eq}}=?$ → 🟧 [4]** — resistência total da parede, por 1 m² de superfície.
- **b) $q=?$ → 🟧 [6]** — taxa de calor que atravessa a área escolhida de 1 m².
- **c) $T_{p-e}=?$ → 🟧 [7]** — temperatura na separação pedra–espuma.
- **c) $T_{e-m}=?$ → 🟧 [8]** — temperatura na separação espuma–madeira.

A seta aponta do **exterior (35 °C)** para o **interior (20 °C)**, pois o calor é transferido espontaneamente da região de temperatura mais alta para a de temperatura mais baixa. As larguras da figura são esquemáticas, não estão à escala.

> **Observação de leitura:** «Por metro quadrado» não significa que a parede tenha necessariamente 1 m² de área total. Significa que podemos **escolher convenientemente $A=1,0\,\mathrm{m^2}$** e calcular a transferência correspondente a essa superfície.

## 2. FUNDAMENTAÇÃO — Provar a escolha das fórmulas pelo enunciado

### 2.1. Excertos literais, dados e consequências

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «paredes de contacto com o exterior [...] pedra natural com 15 cm de espessura» | ✅ **(1)** $\Delta x_p=15\,\mathrm{cm}$; a pedra é a camada exterior. | A espessura é necessária para calcular a resistência **desta camada**. |
| «espuma de poliuretano com 5 cm de espessura» | ✅ **(2)** $\Delta x_e=5\,\mathrm{cm}$; a espuma está no meio. | Calcularemos a resistência da espuma. |
| «madeira com 2 cm de espessura» | ✅ **(3)** $\Delta x_m=2\,\mathrm{cm}$; a madeira fica no interior. | Calcularemos a resistência da madeira. |
| «$k_{\mathrm{pedra\ natural}}=3,5$» | ✅ **(4)** $k_p=3,5\,\mathrm{W/(m\cdot K)}$. | Fornece a condutividade da pedra. |
| «$k_{\mathrm{espuma\ poliuretano}}=0,025$» | ✅ **(5)** $k_e=0,025\,\mathrm{W/(m\cdot K)}$. | Fornece a condutividade da espuma. |
| «$k_{\mathrm{madeira\ leve}}=0,14$» | ✅ **(6)** $k_m=0,14\,\mathrm{W/(m\cdot K)}$. | Fornece a condutividade da madeira. |
| «35 °C no exterior» | ✅ **(7)** $T_{\mathrm{ext}}=35\,^{\circ}\mathrm C$. | É uma temperatura-limite necessária para calcular a diferença de temperatura. |
| «20 °C no interior» | ✅ **(8)** $T_{\mathrm{int}}=20\,^{\circ}\mathrm C$. | Permite calcular $\Delta T=T_{\mathrm{ext}}-T_{\mathrm{int}}$. |
| «resistência térmica da parede composta» | **Alínea a):** pede $R_{\mathrm{eq}}$. | **Este pedido**, combinado com as espessuras **(1)–(3)**, as condutividades **(4)–(6)** e a área, justifica **$R=\Delta x/(kA)$**. |
| «fluxo de calor em regime permanente, por metro quadrado de superfície» | ✅ **(9)** regime permanente **declarado**; ✅ **(10)** referência a **1 m²**. | Usaremos a fórmula de condução $q=kA\Delta T/\Delta x$ e o balanço das camadas. Escolha conveniente: $A=1\,\mathrm{m^2}$. |
| «temperatura nas interfaces» | **Alínea c):** pede $T_{p-e}$ e $T_{e-m}$. | Usaremos as quedas de temperatura associadas às resistências de cada camada. |

**Porque estas fórmulas?** A indicação dos **materiais, por si só**, não demonstra qual a fórmula aplicável. É a combinação dos pedidos «resistência», «fluxo de calor» e «temperatura nas interfaces», com **espessuras, condutividades e temperaturas**, que justifica a condução através da parede.

**O que significa «em série»?** O calor atravessa sucessivamente **pedra → espuma → madeira**, sem caminhos alternativos no modelo adotado. Assim, em regime permanente e sem acumulação de energia, **a mesma taxa de calor atravessa as três camadas** e as resistências somam-se.

**Fonte de estudo:** `Aula_10_11_12.pdf`, diapositivos sobre condução e resistência térmica, particularmente 18 e 25–26.

### 2.2. Hipóteses implícitas

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Condução unidimensional, perpendicular às camadas, sem perdas laterais. | O enunciado descreve três camadas planas sucessivas e não dá dados sobre fluxo lateral. | Permite modelar cada material por $R=\Delta x/(kA)$. |
| **(Y)** | Mesma área de passagem e contacto térmico perfeito entre camadas; sem resistência adicional nas interfaces. | Não há dados sobre áreas diferentes nem resistências de contacto. | Permite somar as resistências em série e atribuir uma temperatura única a cada interface. |
| **(Z)** | Condutividades constantes; temperaturas indicadas são tomadas como temperaturas das faces extremas (resistências superficiais desprezadas). | Só há um valor de $k$ por material e não são fornecidos coeficientes de convecção superficial. | Permite usar diretamente os valores de $k$, 35 °C e 20 °C no modelo de condução. |

**Não é hipótese implícita:** o **regime permanente** está expressamente declarado na alínea b), ✅ **(9)**. Para calcular também as alíneas a) e c), adotamos o mesmo regime na análise global.

## 3. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

### 3.1. Resistência térmica por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** pedido da alínea a), espessuras ✅ **(1)–(3)**, condutividades ✅ **(4)–(6)** e escolha de área a partir de ✅ **(10)**. Exige **(X), (Y) e (Z)**.

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular ao fluxo | m² |

**Depois — unidades escolhidas e valores/referências**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $R$ | K/W | K/W | 🟧 **[1]** pedra, **[2]** espuma, **[3]** madeira, **[4]** total: **a calcular**. |
| $\Delta x$ | m | m | ✅ **(1)–(3)**, após conversões de cm para m. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(4)–(6)** conforme o material. |
| $A$ | m² | m² | **Escolha conveniente**: $A=1,0\,\mathrm{m^2}$ devido a ✅ **(10)**. |

### 3.2. Taxa de transferência de calor por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Justificação:** alínea b), temperaturas ✅ **(7)** e **(8)**, e regime permanente ✅ **(9)**. A equação também permite calcular as temperaturas pedidas na alínea c).

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W = J/s |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área de transferência | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |

**Depois — unidades escolhidas e valores/referências**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $q$ | W | W | 🟧 **[6]**, taxa para $A=1\,\mathrm{m^2}$: **a calcular**. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(4)–(6)**. |
| $A$ | m² | m² | Escolha conveniente $1,0\,\mathrm{m^2}$ — ✅ **(10)**. |
| $\Delta T$ | K | K | 🟧 **[5]**, a calcular por ✅ **(7)** e **(8)**; nas camadas, depende das interfaces. |
| $\Delta x$ | m | m | ✅ **(1)–(3)**, convertidos. |

**Dedução das relações que utilizaremos:** como $R=\Delta x/(kA)$,

$$
q=kA\frac{\Delta T}{\Delta x}
=\frac{\Delta T}{R}
\quad\Longrightarrow\quad
\boxed{\Delta T=qR}.
$$

Em série, sob **(X), (Y), (Z)** e ✅ **(9)**, as diferenças de temperatura somam-se e a taxa $q$ é a mesma:

$$
\Delta T_{\mathrm{total}}=qR_p+qR_e+qR_m
=q(R_p+R_e+R_m).
$$

Logo, dividindo por $q$ quando há transferência:

$$
\boxed{R_{\mathrm{eq}}=R_p+R_e+R_m}.
$$

**Notação:** $T$ representa temperatura; $k$ representa **condutividade térmica**. O índice $e$ nas grandezas do material designa **espuma**, enquanto «ext» designa **exterior**.

## 4. TABELAS POR OBJETO — DADOS E CONVERSÕES

### 4.1. Pedra natural (exterior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_p$ | 15 cm — ✅ (1) | $15/100$ | $0,15\,\mathrm m$ |
| Condutividade | $k_p$ | 3,5 W/(m·K) — ✅ (4) | Sem conversão | $3,5\,\mathrm{W/(m\cdot K)}$ |
| Área | $A$ | Por m² — ✅ (10) | Escolher $1,0\,\mathrm{m^2}$ | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_p$ | Não fornecida | 🟧 [1] — a calcular | **? K/W** |

### 4.2. Espuma de poliuretano (meio)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_e$ | 5 cm — ✅ (2) | $5/100$ | $0,05\,\mathrm m$ |
| Condutividade | $k_e$ | 0,025 W/(m·K) — ✅ (5) | Sem conversão | $0,025\,\mathrm{W/(m\cdot K)}$ |
| Área | $A$ | Por m² — ✅ (10) | Escolher $1,0\,\mathrm{m^2}$ | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_e$ | Não fornecida | 🟧 [2] — a calcular | **? K/W** |

### 4.3. Madeira (interior)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_m$ | 2 cm — ✅ (3) | $2/100$ | $0,02\,\mathrm m$ |
| Condutividade | $k_m$ | 0,14 W/(m·K) — ✅ (6) | Sem conversão | $0,14\,\mathrm{W/(m\cdot K)}$ |
| Área | $A$ | Por m² — ✅ (10) | Escolher $1,0\,\mathrm{m^2}$ | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_m$ | Não fornecida | 🟧 [3] — a calcular | **? K/W** |

### 4.4. Regiões exterior e interior

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Temperatura exterior | $T_{\mathrm{ext}}$ | 35 °C — ✅ (7) | Dado direto | $35\,^{\circ}\mathrm C$ |
| Temperatura interior | $T_{\mathrm{int}}$ | 20 °C — ✅ (8) | Dado direto | $20\,^{\circ}\mathrm C$ |
| Diferença total | $\Delta T$ | Não fornecida | 🟧 [5] — a calcular | **? K** |
| Interface pedra–espuma | $T_{p-e}$ | Não fornecida | 🟧 [7] — a calcular | **? °C** |
| Interface espuma–madeira | $T_{e-m}$ | Não fornecida | 🟧 [8] — a calcular | **? °C** |

A escolha de $A=1\,\mathrm{m^2}$ permite expressar a **resistência da área escolhida em K/W**. Por unidade de área, a resistência equivalente pode também ser expressa em $\mathrm{m^2\cdot K/W}$.

## 5. RESOLUÇÃO MATEMÁTICA — FÓRMULA PRIMEIRO EM CADA CÁLCULO

### Alínea a) — Resistência térmica equivalente

#### 🟧 [1] Resistência térmica da pedra natural

**Objetivo:** calcular a resistência da camada exterior.

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $R_p$ | 🟧 [1] — a calcular, K/W |
| $\Delta x_p$ | $0,15\,\mathrm m$ — ✅ (1), convertido |
| $k_p$ | $3,5\,\mathrm{W/(m\cdot K)}$ — ✅ (4) |
| $A$ | $1,0\,\mathrm{m^2}$ — escolha conveniente, ✅ (10) |

**Substituição:**

$$
R_p=\frac{0,15\,\mathrm m}{3,5\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
$$

**Cálculo e resultado:**

$$
\boxed{[1]\quad R_p=0,0428571429\,\mathrm{K/W}}
$$

**Próximo passo:** calcular a resistência da espuma.

#### 🟧 [2] Resistência térmica da espuma de poliuretano

**Objetivo:** calcular a resistência da camada central.

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $R_e$ | 🟧 [2] — a calcular, K/W |
| $\Delta x_e$ | $0,05\,\mathrm m$ — ✅ (2), convertido |
| $k_e$ | $0,025\,\mathrm{W/(m\cdot K)}$ — ✅ (5) |
| $A$ | $1,0\,\mathrm{m^2}$ — escolha conveniente, ✅ (10) |

**Substituição:**

$$
R_e=\frac{0,05\,\mathrm m}{0,025\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
$$

**Cálculo e resultado:**

$$
\boxed{[2]\quad R_e=2,000000\,\mathrm{K/W}}
$$

**Interpretação:** a espuma, apesar de mais fina do que a pedra, oferece muito mais resistência porque a sua condutividade térmica é muito menor.

**Próximo passo:** calcular a resistência da madeira.

#### 🟧 [3] Resistência térmica da madeira

**Objetivo:** calcular a resistência da camada interior.

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $R_m$ | 🟧 [3] — a calcular, K/W |
| $\Delta x_m$ | $0,02\,\mathrm m$ — ✅ (3), convertido |
| $k_m$ | $0,14\,\mathrm{W/(m\cdot K)}$ — ✅ (6) |
| $A$ | $1,0\,\mathrm{m^2}$ — escolha conveniente, ✅ (10) |

**Substituição:**

$$
R_m=\frac{0,02\,\mathrm m}{0,14\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
$$

**Cálculo e resultado:**

$$
\boxed{[3]\quad R_m=0,1428571429\,\mathrm{K/W}}
$$

**Próximo passo:** somar as três resistências da parede.

#### 🟧 [4] Resistência equivalente da parede — RESPOSTA DA ALÍNEA a)

**Objetivo:** encontrar $R_{\mathrm{eq}}$ das três camadas em série.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Delas deduzimos, para camadas em série sob **(X), (Y), (Z)**:

$$
\boxed{R_{\mathrm{eq}}=R_p+R_e+R_m}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $R_{\mathrm{eq}}$ | 🟧 [4] — a calcular, K/W |
| $R_p$ | $0,0428571429\,\mathrm{K/W}$ — [1] |
| $R_e$ | $2,000000\,\mathrm{K/W}$ — [2] |
| $R_m$ | $0,1428571429\,\mathrm{K/W}$ — [3] |

**Substituição e cálculo (sem arredondar antecipadamente):**

$$
R_{\mathrm{eq}}=0,0428571429+2,000000+0,1428571429
$$

$$
\boxed{[4]\quad R_{\mathrm{eq}}=2,1857142857\,\mathrm{K/W}}
$$

**Resposta a):** para 1 m² de parede, $R_{\mathrm{eq}}\approx2,19\,\mathrm{K/W}$ pelo arredondamento habitual às centésimas. A solução do professor indica **2,18 K/W**, valor compatível com uma aproximação por defeito; o enunciado não permite confirmar como foi arredondado. **O valor calculado sem arredondamento não é 2,18.**

**Próximo passo:** usar a resistência [4] e a diferença de temperaturas para calcular o fluxo de calor.

### Alínea b) — Taxa de transferência de calor por metro quadrado

#### 🟧 [5] Diferença de temperatura entre as faces da parede

**Objetivo:** encontrar a diferença positiva entre a face mais quente e a mais fria.

**Fórmula física original de referência — `Formulário.pdf`, página 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

Na aplicação a toda a parede, a diferença de temperatura é $\Delta T=T_{\mathrm{ext}}-T_{\mathrm{int}}$.

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $\Delta T$ | 🟧 [5] — a calcular, K |
| $T_{\mathrm{ext}}$ | $35\,^{\circ}\mathrm C$ — ✅ (7) |
| $T_{\mathrm{int}}$ | $20\,^{\circ}\mathrm C$ — ✅ (8) |

**Substituição e cálculo:**

$$
\Delta T=35-20=15\,^{\circ}\mathrm C
$$

Uma **diferença** de 15 °C corresponde a uma diferença de 15 K:

$$
\boxed{[5]\quad\Delta T=15\,\mathrm K}
$$

**Próximo passo:** calcular a taxa de calor usando a resistência equivalente.

#### 🟧 [6] Calcular a taxa de calor — RESPOSTA DA ALÍNEA b)

**Objetivo:** calcular a energia térmica que atravessa 1 m² de parede em cada segundo.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

**Relação deduzida:**

$$
\boxed{q=\frac{\Delta T}{R_{\mathrm{eq}}}}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $q$ | 🟧 [6] — a calcular, W |
| $\Delta T$ | $15\,\mathrm K$ — [5] |
| $R_{\mathrm{eq}}$ | $2,1857142857\,\mathrm{K/W}$ — [4] |

**Substituição e cálculo:**

$$
q=\frac{15\,\mathrm K}{2,1857142857\,\mathrm{K/W}}
$$

$$
\boxed{[6]\quad q\approx6,862745\,\mathrm W}
$$

Como escolhemos $A=1,0\,\mathrm{m^2}$, o fluxo por unidade de área é:

$$
\frac{q}{A}=\frac{6,862745\,\mathrm W}{1,0\,\mathrm{m^2}}
\approx6,86\,\mathrm{W/m^2}.
$$

**Resposta b):** **6,86 W** a atravessar **1 m²**, ou **6,86 W/m²** como densidade de fluxo térmico, conservando a precisão.

**Como se obtêm os 6,88 W do professor?** Se utilizarmos na etapa seguinte o valor aproximado $R_{\mathrm{eq}}=2,18\,\mathrm{K/W}$ apresentado na solução:

$$
q_{\mathrm{prof}}=\frac{15}{2,18}=6,88073\,\mathrm W
\approx\boxed{6,88\,\mathrm W}.
$$

**Não são resultados rigorosamente iguais:** a diferença vem de utilizar **2,18** em vez de **2,185714...**. Para não propagar erros, manteremos o valor de [6] com precisão nas temperaturas das interfaces.

### Alínea c) — Temperaturas nas interfaces

#### 🟧 [7] Temperatura na interface pedra–espuma

**Objetivo:** encontrar a temperatura depois de o calor atravessar a pedra.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Usando $\Delta T_p=qR_p$, sob **(X), (Y), (Z)** e o regime ✅ **(9)**:

$$
T_{\mathrm{ext}}-T_{p-e}=qR_p
$$

Isolando a incógnita:

$$
\boxed{T_{p-e}=T_{\mathrm{ext}}-qR_p}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $T_{p-e}$ | 🟧 [7] — a calcular, °C |
| $T_{\mathrm{ext}}$ | $35\,^{\circ}\mathrm C$ — ✅ (7) |
| $q$ | $6,862745\,\mathrm W$ — [6] |
| $R_p$ | $0,0428571429\,\mathrm{K/W}$ — [1] |

**Substituição e cálculo:**

$$
T_{p-e}=35-6,862745\times0,0428571429
$$

$$
T_{p-e}=35-0,29411765
$$

$$
\boxed{[7]\quad T_{p-e}\approx34,70588\,^{\circ}\mathrm C}
$$

**Resultado para o professor:** $\boxed{T_{p-e}\approx34,7\,^{\circ}\mathrm C}$.

**Ligação:** falta calcular a temperatura na interface espuma–madeira.

#### 🟧 [8] Temperatura na interface espuma–madeira — RESPOSTA FINAL DA ALÍNEA c)

**Objetivo:** encontrar a temperatura antes de o calor atravessar a madeira.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Na madeira, $T_{e-m}-T_{\mathrm{int}}=qR_m$; logo:

$$
\boxed{T_{e-m}=T_{\mathrm{int}}+qR_m}
$$

**Valores e origem:**

| Símbolo | Valor e referência |
|---|---|
| $T_{e-m}$ | 🟧 [8] — a calcular, °C |
| $T_{\mathrm{int}}$ | $20\,^{\circ}\mathrm C$ — ✅ (8) |
| $q$ | $6,862745\,\mathrm W$ — [6] |
| $R_m$ | $0,1428571429\,\mathrm{K/W}$ — [3] |

**Substituição e cálculo:**

$$
T_{e-m}=20+6,862745\times0,1428571429
$$

$$
T_{e-m}=20+0,98039216
$$

$$
\boxed{[8]\quad T_{e-m}\approx20,98039\,^{\circ}\mathrm C}
$$

**Resultado para o professor:** $\boxed{T_{e-m}\approx20,98\,^{\circ}\mathrm C}$.

**Verificação alternativa pela espuma:**

$$
T_{e-m}=T_{p-e}-qR_e
\approx34,705882-6,862745\times2
=20,980392\,^{\circ}\mathrm C.
$$

Obtemos a mesma temperatura, confirmando a coerência do cálculo.

## 6. VERIFICAÇÃO FÍSICA E COMPARAÇÃO COM O PROFESSOR

### 6.1. Unidades

Pela fórmula $R=\Delta x/(kA)$:

$$
[R]=\frac{\mathrm m}{[\mathrm{W/(m\cdot K)}]\,\mathrm{m^2}}
=\mathrm{K/W}.
$$

Pela relação derivada $q=\Delta T/R$:

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W.
$$

### 6.2. Sentido e temperaturas

Os resultados respeitam a ordem de temperaturas do esboço:

$$
35\,^{\circ}\mathrm C
>34,70588\,^{\circ}\mathrm C
>20,98039\,^{\circ}\mathrm C
>20\,^{\circ}\mathrm C.
$$

As três quedas somam os 15 K totais:

$$
\underbrace{qR_p}_{\approx0,29412\,\mathrm K}
+\underbrace{qR_e}_{\approx13,72549\,\mathrm K}
+\underbrace{qR_m}_{\approx0,98039\,\mathrm K}
=15\,\mathrm K.
$$

A **espuma de poliuretano** é responsável pela maior parte da queda de temperatura, por apresentar a maior resistência térmica: 2,0 K/W de um total de aproximadamente 2,1857 K/W.

### 6.3. Comparação final

| Alínea | Cálculo sem arredondamento prematuro | Resposta do professor | Observação |
|---|---:|---:|---|
| **a)** Resistência para 1 m² | $2,185714\,\mathrm{K/W}$ (≈ **2,19 K/W** às centésimas) | **2,18 K/W** | O valor indicado é compatível com aproximação por defeito; a razão exata não está documentada. |
| **b)** Taxa de calor em 1 m² | **6,86 W** (ou 6,86 W/m²) | **6,88 W** | Reproduz-se usando 2,18 K/W no denominador. |
| **c)** Pedra–espuma | **34,7 °C** | **34,7 °C** | Coincide ao arredondar. |
| **c)** Espuma–madeira | **20,98 °C** | **20,98 °C** | Coincide ao arredondar. |

**Nota:** O enunciado diz «por metro quadrado». A grandeza estritamente definida **por unidade de área** é $q/A$, em W/m². A unidade W da solução do professor é coerente se interpretarmos $q$ como a potência que atravessa **a área escolhida de 1 m²**.

## 7. RESUMO PARA O EXAME

- **Matéria?** Condução térmica através de três camadas planas em série.
- **Porquê estas fórmulas?** Pedem-se resistência, fluxo e temperaturas das interfaces, e são fornecidas espessuras, condutividades e temperaturas. Assim, $R=\Delta x/(kA)$ e $q=kA\Delta T/\Delta x$ (`Formulário.pdf`, p. 2).
- **Hipóteses?** **(X)** condução unidimensional, **(Y)** área comum e contacto perfeito, **(Z)** condutividades constantes e faces com temperaturas indicadas. Regime permanente ✅ **(9)** é explícito.
- **Respostas?** **a)** $R_{\mathrm{eq}}=2,185714\,\mathrm{K/W}$ (professor: 2,18); **b)** $q=6,862745\,\mathrm W$ para 1 m² (professor: 6,88); **c)** $T_{p-e}=34,7\,^{\circ}\mathrm C$ e $T_{e-m}=20,98\,^{\circ}\mathrm C$.
- **O que memorizar?** Em camadas em série, a **taxa de calor é a mesma**, as **resistências somam-se** e a **queda de temperatura em cada camada** é $qR_i$. Não arredondar os valores intermédios antes de terminar o exercício.

---

### Compatibilidade com o VS Code

Este documento utiliza **Markdown convencional** com matemática LaTeX em `$...$` e `$$...$$`. No VS Code, abra o ficheiro e utilize **Ctrl + Shift + V** para a pré-visualização.

**Imagem incorporada:** `![...](./Esquema_Exercicio_18.png)`. Para que apareça, mantenha o ficheiro Markdown e a imagem **na mesma pasta**. O ficheiro ZIP disponibilizado juntamente com o Markdown já contém os dois ficheiros organizados dessa forma.
