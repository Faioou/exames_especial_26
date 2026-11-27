![alt text](image-6.png)
![alt text](image-5.png)

**Leitura do esboço:** o calor flui da face a **100 °C** para a face a **20 °C**, atravessando sucessivamente o **material 1 (3 cm)**, o **material 2 (5 cm)** e o **material 3 (7 cm)**.

**Incógnitas pedidas, identificadas no desenho:**

- **a)** $R_1=?$ — **[1]**; $R_2=?$ — **[2]**; $R_3=?$ — **[3]**.
- **b)** $q=?$ — **[6]** (taxa total de calor **para 1 m² de área de referência**).
- **c)** Qual dos materiais apresenta o maior gradiente $|\Delta T/\Delta x|$? — **[10]**. Para fundamentar, calcularemos os gradientes **[7]**, **[8]** e **[9]**.

**Nota sobre as interfaces:** a imagem também assinala $T_{12}=?$ e $T_{23}=?$ apenas para localizar o contacto entre os materiais; **o exercício não pede essas temperaturas** e não precisamos de as calcular.

**Aviso decisivo:** o enunciado **não fornece a área da parede**. As respostas do professor em K/W e W correspondem a **adotar $A_{\mathrm{ref}}=1,0\,\mathrm{m^2}$**, escolha que explicitaremos como **(X)**. Sem indicar uma área, os valores fisicamente determináveis sem essa escolha são a **resistência térmica por unidade de área**, $RA=\Delta x/k$ (m²·K/W), e a **densidade de fluxo de calor**, $q/A$ (W/m²).

---

## 2. FUNDAMENTAÇÃO — Justificar as fórmulas pelo enunciado

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «Parede constituída por três materiais» | Identifica três camadas sucessivas. **Sozinho, não justifica uma fórmula.** | Exige perceber a disposição dos materiais, que neste caso é **em série**, e que grandezas se pedem. |
| «Temperaturas exteriores [...] 100 °C e 20 °C» | ✅ **(1)** $T_q=100\,^{\circ}\mathrm C$; ✅ **(2)** $T_f=20\,^{\circ}\mathrm C$. | Permite obter $\Delta T$ para a condução térmica; o calor flui do quente para o frio. |
| «Espessura de 3 cm» e «condutividade [...] 50» (primeiro material) | ✅ **(3)** $L_1=3\,\mathrm{cm}$; ✅ **(4)** $k_1=50\,\mathrm{W/(m\cdot K)}$. | Para calcular a resistência do material 1, precisamos de **espessura** e **condutividade** em $R=\Delta x/(kA)$. |
| «Material intermédio [...] 5 cm [...] 30» | ✅ **(5)** $L_2=5\,\mathrm{cm}$; ✅ **(6)** $k_2=30\,\mathrm{W/(m\cdot K)}$. | Permite aplicar a mesma fórmula ao material 2. |
| «Material [...] 20 °C [...] 7 cm [...] 15» | ✅ **(7)** $L_3=7\,\mathrm{cm}$; ✅ **(8)** $k_3=15\,\mathrm{W/(m\cdot K)}$. | Permite aplicar a mesma fórmula ao material 3. |
| «Resistência térmica de cada um dos materiais» — alínea a) | $R_1$, $R_2$, $R_3$ são as incógnitas. | **Esta pergunta, ligada às espessuras (3), (5), (7) e às condutividades (4), (6), (8), justifica $R=\Delta x/(kA)$.** |
| «Fluxo de calor [...] em regime permanente» — alínea b) | ✅ **(9)** Regime permanente **explicitamente dado**; $q$ é a taxa de transferência que o professor exprime em W. | Justifica $q=kA\Delta T/\Delta x$ e, para as camadas em série, a relação deduzida $q=\Delta T/R_{\mathrm{eq}}$. |
| «Qual dos materiais provoca o maior gradiente de temperatura» — alínea c) | Gradiente é a **variação de temperatura por unidade de comprimento** (K/m). | A própria fórmula $q=kA\Delta T/\Delta x$ permite obter $|\Delta T/\Delta x|=q/(kA)$; será maior no material com menor $k$ para o mesmo $q$ e a mesma área. |

**Conceitos novos, antes das contas:**

- **Condução térmica:** transferência de energia através do material devido a diferenças de temperatura.
- **Em série:** o calor atravessa **1 → 2 → 3**. Sob as condições indicadas adiante, a **mesma taxa de calor $q$** atravessa as três camadas, e as **quedas de temperatura somam-se**.
- **Gradiente de temperatura:** indica quão rapidamente a temperatura muda ao longo da espessura da parede. Não é apenas a diferença total de temperatura; divide-se pela espessura: $|\Delta T/\Delta x|$, em K/m.

**Conferência nas sebentas:** `Aula_10_11_12.pdf`, **diapositivo 18** (condução) e **diapositivos 25–27** (resistências térmicas e associação em série).

### Hipóteses e escolhas explícitas

| Referência | Hipótese ou escolha | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | **Escolher $A_{\mathrm{ref}}=1,0\,\mathrm{m^2}$**. **Não é dado do enunciado.** | A área real não foi fornecida; os resultados numéricos do professor pressupõem 1 m². | Para obter numericamente $R_i$ em K/W e $q$ em W, relativos a esse metro quadrado de parede. |
| **(Y)** | Camadas planas com a mesma área, condução unidimensional, sem perdas laterais, geração interna ou resistências de contacto relevantes. | Não se dão informações sobre perdas ou contactos adicionais; é o modelo habitual de uma parede composta em série. | Para usar $R=\Delta x/(kA)$, admitir a mesma taxa $q$ e somar as resistências. |
| **(Z)** | Condutividade constante em cada material. | O enunciado fornece um único $k$ para cada material. | Para utilizar diretamente os valores fornecidos. |

**Atenção:** o «regime permanente» é um **facto dado em (9)**, não uma hipótese implícita. Ausência de informação sobre a área não significa que a área verdadeira seja 1 m²: **(X) é uma escolha de referência**.

---

## 3. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

### Fórmula 1 — Resistência térmica por condução

**Original, `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** a alínea a) pede resistências; temos espessuras ✅ **(3), (5), (7)** e condutividades ✅ **(4), (6), (8)**. É necessária a área, que assumimos como referência **(X)**.

**Primeiro — símbolos e unidades SI:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura na direção do calor | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular à condução | m² |

**Depois — unidades e valores do exercício:**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $R$ | K/W | K/W | 🟧 **[1]** para o material 1, **[2]** para 2, **[3]** para 3: **a calcular**. |
| $\Delta x$ | m | m | ✅ **(3)**, **(5)** ou **(7)**, após converter cm em m. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(4)** $50$; ✅ **(6)** $30$; ✅ **(8)** $15$. |
| $A$ | m² | m² | $1,0\,\mathrm{m^2}$ — escolha de referência **(X)**, **não dado direto**. |

### Fórmula 2 — Taxa de transferência de calor por condução

**Original, `Formulário.pdf`, página 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Justificação:** «fluxo de calor em regime permanente» ✅ **(9)**, temperaturas ✅ **(1)** e **(2)**, espessuras e condutividades, com as hipóteses **(X), (Y), (Z)**.

**Primeiro — símbolos e unidades SI:**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W = J/s |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área atravessada pelo calor | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura da camada | m |

**Depois — unidades e valores do exercício:**

| Símbolo | Unidade SI | Unidade utilizada | Valor e origem |
|---|---|---|---|
| $q$ | W | W | 🟧 **[6]** — **a calcular** para 1 m². |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(4)**, **(6)** ou **(8)**. |
| $A$ | m² | m² | $1,0\,\mathrm{m^2}$ — **(X)**. |
| $\Delta T$ | K | K | 🟧 **[5]** — diferença entre ✅ **(1)** e **(2)**; a calcular. |
| $\Delta x$ | m | m | ✅ **(3)**, **(5)** ou **(7)**, convertidos. |

### Relação em série — Dedução a partir do formulário

Das duas fórmulas originais:

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

Como $kA=\Delta x/R$, temos:

$$
q=\frac{\Delta x}{R}\frac{\Delta T}{\Delta x}
=\frac{\Delta T}{R}
\quad\Longrightarrow\quad
\boxed{\Delta T=qR}.
$$

Para as três camadas em série, sob **(Y)** e em regime permanente **(9)**, as quedas de temperatura somam-se e $q$ é comum:

$$
qR_{\mathrm{eq}}=qR_1+qR_2+qR_3.
$$

Assim:

$$
\boxed{R_{\mathrm{eq}}=R_1+R_2+R_3},\qquad
\boxed{q=\frac{\Delta T_{\mathrm{total}}}{R_{\mathrm{eq}}}}.
$$

**Gradiente:** isolando $\Delta T/\Delta x$ na expressão original da condução:

$$
q=kA\frac{\Delta T}{\Delta x}
\quad\Longrightarrow\quad
\boxed{g=\left|\frac{\Delta T}{\Delta x}\right|=\frac{q}{kA}}.
$$

| Símbolo | Significado | Unidade SI | Valor / referência |
|---|---|---|---|
| $g$ | Módulo do gradiente térmico | K/m | 🟧 **[7]**, **[8]**, **[9]** — a calcular. |
| $q$ | Taxa de calor | W | 🟧 **[6]** — a calcular. |
| $k$ | Condutividade | W/(m·K) | ✅ **(4)**, **(6)**, **(8)**. |
| $A$ | Área | m² | $1,0\,\mathrm{m^2}$ — **(X)**. |

---

## 4. TABELAS POR OBJETO E CONVERSÕES

### Objeto 1 — Material da face a 100 °C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $L_1$ | $3\,\mathrm{cm}$ — ✅ **(3)** | $3/100$ | $0,030\,\mathrm m$ |
| Condutividade | $k_1$ | $50\,\mathrm{W/(m\cdot K)}$ — ✅ **(4)** | Não necessária | $50\,\mathrm{W/(m\cdot K)}$ |
| Área de referência | $A$ | Não indicada | Escolha **(X)** | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_1$ | Não fornecida | 🟧 **[1]** | **A calcular** |

### Objeto 2 — Material intermédio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $L_2$ | $5\,\mathrm{cm}$ — ✅ **(5)** | $5/100$ | $0,050\,\mathrm m$ |
| Condutividade | $k_2$ | $30\,\mathrm{W/(m\cdot K)}$ — ✅ **(6)** | Não necessária | $30\,\mathrm{W/(m\cdot K)}$ |
| Área de referência | $A$ | Não indicada | Escolha **(X)** | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_2$ | Não fornecida | 🟧 **[2]** | **A calcular** |

### Objeto 3 — Material da face a 20 °C

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $L_3$ | $7\,\mathrm{cm}$ — ✅ **(7)** | $7/100$ | $0,070\,\mathrm m$ |
| Condutividade | $k_3$ | $15\,\mathrm{W/(m\cdot K)}$ — ✅ **(8)** | Não necessária | $15\,\mathrm{W/(m\cdot K)}$ |
| Área de referência | $A$ | Não indicada | Escolha **(X)** | $1,0\,\mathrm{m^2}$ |
| Resistência | $R_3$ | Não fornecida | 🟧 **[3]** | **A calcular** |

### Regiões — Faces e conjunto

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Temperatura quente | $T_q$ | $100\,^{\circ}\mathrm C$ — ✅ **(1)** | Nenhuma | $100\,^{\circ}\mathrm C$ |
| Temperatura fria | $T_f$ | $20\,^{\circ}\mathrm C$ — ✅ **(2)** | Nenhuma | $20\,^{\circ}\mathrm C$ |
| Resistência equivalente | $R_{\mathrm{eq}}$ | Não fornecida | 🟧 **[4]** | **A calcular** |
| Diferença total | $\Delta T$ | Não fornecida | 🟧 **[5]** | **A calcular** |
| Taxa de calor para 1 m² | $q$ | Não fornecida | 🟧 **[6]** | **A calcular** |

---

## 5. RESOLUÇÃO MATEMÁTICA — FÓRMULA PRIMEIRO EM CADA PASSO

### Alínea a) — Resistência térmica de cada material

#### 🟧 [1] — Resistência do material 1

**Objetivo:** Calcular a resistência do material da face quente.

**Fórmula original — `Formulário.pdf`, página 2:**

$$\boxed{R=\frac{\Delta x}{kA}}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $R_1$ | K/W | **[1]**, a calcular |
| $\Delta x=L_1$ | m | $0,030$ — ✅ **(3)** convertido |
| $k=k_1$ | W/(m·K) | $50$ — ✅ **(4)** |
| $A$ | m² | $1,0$ — **(X)** |

**Substituição com unidades:**

$$
R_1=\frac{0,030\,\mathrm m}{50\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}.
$$

**Cálculos:**

$$
R_1=\frac{0,030}{50}=0,000600\,\mathrm{K/W}.
$$

$$\boxed{[1]\quad R_1=6,00\times10^{-4}\,\mathrm{K/W}}$$

**Ligação:** Falta calcular as resistências dos materiais 2 e 3.

#### 🟧 [2] — Resistência do material 2

**Fórmula original — `Formulário.pdf`, página 2:**

$$\boxed{R=\frac{\Delta x}{kA}}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $R_2$ | K/W | **[2]**, a calcular |
| $\Delta x=L_2$ | m | $0,050$ — ✅ **(5)** convertido |
| $k=k_2$ | W/(m·K) | $30$ — ✅ **(6)** |
| $A$ | m² | $1,0$ — **(X)** |

**Substituição e cálculos:**

$$
R_2=\frac{0,050\,\mathrm m}{30\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
=0,0016666667\,\mathrm{K/W}.
$$

$$\boxed{[2]\quad R_2\approx16,67\times10^{-4}\,\mathrm{K/W}}$$

**Ligação:** Falta calcular $R_3$.

#### 🟧 [3] — Resistência do material 3

**Fórmula original — `Formulário.pdf`, página 2:**

$$\boxed{R=\frac{\Delta x}{kA}}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $R_3$ | K/W | **[3]**, a calcular |
| $\Delta x=L_3$ | m | $0,070$ — ✅ **(7)** convertido |
| $k=k_3$ | W/(m·K) | $15$ — ✅ **(8)** |
| $A$ | m² | $1,0$ — **(X)** |

**Substituição e cálculos:**

$$
R_3=\frac{0,070\,\mathrm m}{15\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
=0,0046666667\,\mathrm{K/W}.
$$

$$\boxed{[3]\quad R_3\approx46,67\times10^{-4}\,\mathrm{K/W}}$$

**Resposta da alínea a)** — resultados correspondentes aos do professor para uma área de referência de **1,0 m²**:

$$
\boxed{R_1=6,00\times10^{-4}\,\mathrm{K/W}}
$$
$$
\boxed{R_2\approx16,67\times10^{-4}\,\mathrm{K/W}}
$$
$$
\boxed{R_3\approx46,67\times10^{-4}\,\mathrm{K/W}}
$$

O material 3 apresenta a maior resistência neste modelo.

---

### Alínea b) — Fluxo de calor em regime permanente

#### 🟧 [4] — Calcular a resistência equivalente da parede

**Objetivo:** Somar as resistências em série; é uma etapa necessária antes de calcular o fluxo.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

**Relação deduzida anteriormente**, sob **(Y)** e regime permanente ✅ **(9)**:

$$R_{\mathrm{eq}}=R_1+R_2+R_3.$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $R_{\mathrm{eq}}$ | K/W | **[4]**, a calcular |
| $R_1$ | K/W | $0,0006000000$ — **[1]** |
| $R_2$ | K/W | $0,0016666667$ — **[2]**, valor não arredondado |
| $R_3$ | K/W | $0,0046666667$ — **[3]**, valor não arredondado |

**Substituição e cálculos:**

$$
R_{\mathrm{eq}}=0,0006+0,0016666667+0,0046666667.
$$

$$\boxed{[4]\quad R_{\mathrm{eq}}\approx0,0069333333\,\mathrm{K/W}}$$

**Ligação:** Com a resistência equivalente, já só falta a diferença entre as temperaturas das extremidades.

#### 🟧 [5] — Calcular a diferença total de temperatura

**Objetivo:** Determinar a diferença de temperatura responsável pela transferência de calor.

**Fórmula física de destino — `Formulário.pdf`, página 2:**

$$\boxed{q=kA\frac{\Delta T}{\Delta x}}$$

A diferença entre as duas faces (valor absoluto) é:

$$\Delta T=T_q-T_f.$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\Delta T$ | K | **[5]**, a calcular |
| $T_q$ | °C | $100$ — ✅ **(1)** |
| $T_f$ | °C | $20$ — ✅ **(2)** |

**Substituição e cálculos:**

$$
\Delta T=100-20=80\,^{\circ}\mathrm C\quad\text{(diferença)}.
$$

Uma diferença de $80\,^{\circ}\mathrm C$ equivale a $80\,\mathrm K$:

$$\boxed{[5]\quad\Delta T=80\,\mathrm K}$$

**Ligação:** Vamos substituir [4] e [5] na relação deduzida para $q$.

#### 🟧 [6] — Calcular a taxa de calor para 1 m² de parede

**Objetivo:** Responder à alínea b), sob a escolha **(X)**.

**Fórmulas originais — `Formulário.pdf`, página 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

Deduziu-se:

$$\boxed{q=\frac{\Delta T}{R_{\mathrm{eq}}}}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $q$ | W | **[6]**, a calcular |
| $\Delta T$ | K | $80$ — **[5]** |
| $R_{\mathrm{eq}}$ | K/W | $0,0069333333$ — **[4]** |

**Substituição:**

$$
q=\frac{80\,\mathrm K}{0,0069333333\,\mathrm{K/W}}.
$$

**Cálculos:**

$$
q\approx11538,46\,\mathrm W
=11,53846\times10^3\,\mathrm W.
$$

$$\boxed{[6]\quad q\approx11,54\times10^3\,\mathrm W\quad\text{(para 1 m²)}}$$

**Resposta do professor:** $11,53\times10^3\,\mathrm W$. O valor rigorosamente calculado é aproximadamente $11,538\times10^3\,\mathrm W$; arredondando a duas casas decimais no fator, fica **11,54**, não **11,53**. A diferença é de apenas **8,46 W**, aproximadamente **0,07%**, compatível com truncamento ou pequenas diferenças de arredondamento na solução, mas **não devemos alterar a conta para forçar uma coincidência exata**.

**Nota de física importante:** sem a área real da parede, **não há um valor único em W para a parede inteira**. O resultado independente da área é a densidade de fluxo:

$$
\boxed{\frac qA\approx11538,46\,\mathrm{W/m^2}}.
$$

Tomámos **$A=1,0\,\mathrm{m^2}$ como referência**, de modo que a potência para esse metro quadrado tem o mesmo valor numérico.

---

### Alínea c) — Qual o maior gradiente de temperatura?

**Conceito:** o gradiente não é a queda total de temperatura. É **a queda por metro de espessura**, em K/m.

**Fórmula original — `Formulário.pdf`, página 2:**

$$\boxed{q=kA\frac{\Delta T}{\Delta x}}$$

Isolando a magnitude do gradiente:

$$\boxed{g=\left|\frac{\Delta T}{\Delta x}\right|=\frac{q}{kA}}$$

Usamos a mesma potência **[6]** e a mesma área **(X)** em todas as camadas, sob **(Y)**. Por isso, o gradiente é **inversamente proporcional à condutividade $k$**.

#### 🟧 [7] — Gradiente no material 1

**Fórmula original e transformação:**

$$q=kA\frac{\Delta T}{\Delta x}\quad\Longrightarrow\quad g=\frac{q}{kA}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $g_1$ | K/m | **[7]**, a calcular |
| $q$ | W | $11538,46$ — **[6]** |
| $k_1$ | W/(m·K) | $50$ — ✅ **(4)** |
| $A$ | m² | $1,0$ — **(X)** |

$$
g_1=\frac{11538,46\,\mathrm W}{50\,\mathrm{W/(m\cdot K)}\times1,0\,\mathrm{m^2}}
\approx230,77\,\mathrm{K/m}.
$$

$$\boxed{[7]\quad g_1\approx230,77\,\mathrm{K/m}}$$

#### 🟧 [8] — Gradiente no material 2

**Fórmula original e transformação:**

$$q=kA\frac{\Delta T}{\Delta x}\quad\Longrightarrow\quad g=\frac{q}{kA}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $g_2$ | K/m | **[8]**, a calcular |
| $q$ | W | $11538,46$ — **[6]** |
| $k_2$ | W/(m·K) | $30$ — ✅ **(6)** |
| $A$ | m² | $1,0$ — **(X)** |

$$
g_2=\frac{11538,46}{30\times1,0}
\approx384,62\,\mathrm{K/m}.
$$

$$\boxed{[8]\quad g_2\approx384,62\,\mathrm{K/m}}$$

#### 🟧 [9] — Gradiente no material 3

**Fórmula original e transformação:**

$$q=kA\frac{\Delta T}{\Delta x}\quad\Longrightarrow\quad g=\frac{q}{kA}.$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $g_3$ | K/m | **[9]**, a calcular |
| $q$ | W | $11538,46$ — **[6]** |
| $k_3$ | W/(m·K) | $15$ — ✅ **(8)** |
| $A$ | m² | $1,0$ — **(X)** |

$$
g_3=\frac{11538,46}{15\times1,0}
\approx769,23\,\mathrm{K/m}.
$$

$$\boxed{[9]\quad g_3\approx769,23\,\mathrm{K/m}}$$

#### 🟧 [10] — Identificar o maior gradiente (resposta da alínea c)

**Fórmula física original de referência, página 2:** $q=kA\,\Delta T/\Delta x$.

**Comparação de valores calculados:**

| Material | $k$ (W/(m·K)) e origem | $g$ (K/m) e origem |
|---|---:|---:|
| 1 | $50$ — **(4)** | $230,77$ — **[7]** |
| 2 | $30$ — **(6)** | $384,62$ — **[8]** |
| 3 | $15$ — **(8)** | **$769,23$ — [9]** |

$$
\boxed{[10]\quad\text{O material 3 apresenta o maior gradiente de temperatura.}}
$$

**Justificação física:** a taxa de calor e a área de passagem são as mesmas nas três camadas, mas o material 3 tem a **menor condutividade térmica** ($15\,\mathrm{W/(m\cdot K)}$). Pela relação $g=q/(kA)$, isso implica o **maior gradiente térmico**. **Coincide com a resposta do professor.**

---

## 6. VERIFICAÇÃO E INTERPRETAÇÃO

### 6.1. Unidades

Da fórmula $R=\Delta x/(kA)$:

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\,\mathrm{m^2}}=\mathrm{K/W}.
$$

Da relação $q=\Delta T/R_{\mathrm{eq}}$:

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W.
$$

Para o gradiente:

$$
[g]=\frac{\mathrm W}{\mathrm{W/(m\cdot K)}\,\mathrm{m^2}}=\mathrm{K/m}.
$$

### 6.2. Coerência térmica

A diferença total é $80\,\mathrm K$. Com a taxa não arredondada **[6]**, cada camada tem uma queda de temperatura dada por $\Delta T_i=qR_i$ (deduzida do formulário):

$$
\Delta T_1\approx6,92\,\mathrm K\quad\text{(de [6] e [1])},
$$
$$
\Delta T_2\approx19,23\,\mathrm K\quad\text{(de [6] e [2])},
$$
$$
\Delta T_3\approx53,85\,\mathrm K\quad\text{(de [6] e [3])}.
$$

As quedas somam aproximadamente $6,92+19,23+53,85=80,00\,\mathrm K$, confirmando a coerência do cálculo. Também podemos verificar que $g_iL_i=\Delta T_i$, utilizando as espessuras convertidas das tabelas.

**Atenção à área:** os valores $R_i$ em K/W e $q$ em W da solução do professor dependem da referência de 1 m². Para outra área real, cada resistência seria inversamente proporcional à área e a potência total seria diretamente proporcional a ela. **O gradiente e a densidade de fluxo mantêm-se**, no modelo proposto.

---

## 7. RESUMO PARA O EXAME

| Pergunta | Resposta fundamentada |
|---|---|
| **Matéria?** | Condução térmica em **três camadas em série**: espessuras, condutividades e duas temperaturas exteriores. |
| **Fórmulas?** | $R=\Delta x/(kA)$, porque se pedem resistências e se dão espessura e condutividade; $q=kA\Delta T/\Delta x$, porque se pede a taxa de calor e se dão as temperaturas. As relações de série e gradiente foram **deduzidas** dessas fórmulas. |
| **Hipóteses?** | **(X)** referência de **1 m²** (área não dada); **(Y)** condução unidimensional ideal em série; **(Z)** condutividades constantes. O regime permanente é dado **(9)**. |
| **Alínea a)?** | **[1]** $R_1=6,00\times10^{-4}$; **[2]** $R_2\approx16,67\times10^{-4}$; **[3]** $R_3\approx46,67\times10^{-4}\,\mathrm{K/W}$, para 1 m². |
| **Alínea b)?** | **[6]** $q\approx11,54\times10^3\,\mathrm W$ por 1 m². O professor indica $11,53\times10^3\,\mathrm W$, valor muito próximo. |
| **Alínea c)?** | **[10]** **Material 3**, porque tem o menor $k$ e, com $q$ e $A$ comuns, $g=q/(kA)$ é máximo. |
| **O que memorizar?** | Em série somam-se resistências; a mesma taxa atravessa as camadas; o gradiente é a queda de temperatura por espessura, **não** a queda total. Nunca atribuir uma área não fornecida sem identificar a escolha. |

**REGRA FINAL:** cada dado tem a sua origem ✅ **(n)**, cada hipótese é explicitada por **(X), (Y), (Z)** e cada resultado é obtido na ordem 🟧 **[1] → [10]**, sempre com a fórmula original antes das contas.
