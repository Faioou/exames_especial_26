![alt text](image-24.png)
![alt text](image-23.png)
O desenho representa:

- o **cubo**, inicialmente a **40 °C**, sobre uma tábua de madeira;
- o **ambiente** a **23 °C**;
- a **radiação líquida** do cubo para o ambiente (alínea **a**);
- o **contacto térmico** do cubo com a tábua e a mesa de metal por baixo (alíneas **b** e **c**);
- as incógnitas: **a)** $\Delta Q_{\mathrm{rad}}=?$; **b)** $R_{\mathrm{mad}}=?$; **c)** $T_{\mathrm{mad/metal}}=?$.

**Cuidado:** a figura mostra a área radiativa exposta como grandeza a justificar. Uma face do cubo está apoiada na madeira. A utilização da área total na conta de radiação será uma **aproximação de resolução**, não um facto geométrico.

---

## 2. FUNDAMENTAÇÃO FÍSICA A PARTIR DO ENUNCIADO

### 2.1. Excertos literais, grandezas e consequências

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «depois de algum tempo e de estabilizar a temperatura a 40 °C» | ✅ **(1)** Temperatura **inicial**, no momento da retirada da estufa: $t_C=40\ ^\circ\mathrm{C}$. | O formulário usa temperaturas absolutas na **radiação**; converteremos para K. **Não garante** que a temperatura continue a 40 °C durante 20 min. |
| «o recipiente tem a forma de um cubo, com área superficial de 0,30 m²» | ✅ **(2)** Área **total**: $A_{\mathrm{total}}=0,30\ \mathrm{m^2}$; geometria cúbica. | Permite calcular a área de **uma face**, necessária na resistência da tábua. Na radiação, é preciso decidir que área está efetivamente exposta. |
| «a emissividade do cubo ... é de 0,75» | ✅ **(3)** $\varepsilon=0,75$ (sem unidade). | Justifica usar a expressão de **troca líquida de radiação** do formulário, com a temperatura do ambiente. |
| «temperatura ambiente é de 23 °C» | ✅ **(4)** $t_{\mathrm{amb}}=23\ ^\circ\mathrm{C}$. | A temperatura envolvente é necessária em $q=\varepsilon\sigma A(T_C^4-T_{\mathrm{amb}}^4)$. |
| «durante 20 minutos» | ✅ **(5)** $\Delta t=20\ \mathrm{min}$. | O enunciado pede **energia** em certo intervalo de tempo, pelo que também usaremos $q=\Delta Q/\Delta t$. |
| «tábua de madeira ... 2,5 cm de espessura» | ✅ **(6)** $\Delta x_{\mathrm{mad}}=2,5\ \mathrm{cm}$. | Entra na resistência por condução $R=\Delta x/(kA)$. |
| «condutividade térmica de 0,13 W/(m.K)» | ✅ **(7)** $k_{\mathrm{mad}}=0,13\ \mathrm{W/(m\cdot K)}$. | Entra na resistência térmica da madeira. |
| «35% do calor do cubo ... transferido à tábua ... por contacto» | ✅ **(8)** Fração $f=0,35$. | Permite associar uma **parcela** da energia/taxa à condução, desde que se defina claramente o que é «calor do cubo». |
| «temperatura na interface tábua/mesa de metal» | Incógnita $T_{\mathrm{mad/metal}}=?$. | Após calcular a potência conduzida e a resistência da tábua, usaremos a relação derivada $\Delta T=qR$. |

**Porque escolhemos as fórmulas?** «Emissividade», «temperatura do cubo» e «temperatura ambiente», juntamente com «calor ... para o ambiente», fundamentam a **radiação líquida**. «Espessura», «condutividade», «contacto» e «resistência térmica» fundamentam a **condução através da madeira**. A simples referência a «cubo» e «tábua» não justifica, isoladamente, nenhuma fórmula.

### 2.2. Conceitos que convém compreender

**Radiação:** transferência de energia por ondas eletromagnéticas. Uma superfície quente emite radiação, mas também recebe radiação do ambiente; o que importa para a perda líquida é a **diferença entre as duas contribuições** (sebenta `Aula_10_11_12.pdf`, p. 6, diapositivos **22–23**).

**Condução:** transferência de energia através de um material em resultado de diferenças de temperatura. Na madeira, a espessura, a área de contacto e a condutividade determinam a resistência (sebenta, p. 7, diapositivos **25–27**).

**Potência térmica versus energia:** uma taxa de transferência $q$ em watts significa joules por segundo; a energia total $\Delta Q$ é medida em joules.

### 2.3. Hipóteses implícitas — SEM AS APRESENTAR COMO FACTOS

| Ref. | Hipótese | Porque é razoável neste exercício | Para que é necessária |
|---|---|---|---|
| **(X)** | O ambiente pode ser representado por um meio radiativo uniforme a 23 °C; usamos o modelo de troca líquida do formulário. | Só há uma temperatura ambiente e uma emissividade fornecidas. | Para a fórmula $q_{\mathrm{rad}}=\varepsilon\sigma A(T_C^4-T_{\mathrm{amb}}^4)$. |
| **(Y)** | A temperatura do cubo é aproximada por 40 °C durante os 20 min. | Não são fornecidos massa nem calor específico do cubo para modelar o arrefecimento. | Para substituir $\Delta Q=q\Delta t$ por um produto com $q$ constante. **Sem isto, a energia exata não é determinável.** |
| **(Z)** | Na conta principal de a), toma-se $A_{\mathrm{rad}}=0,30\ \mathrm{m^2}$ como aproximação habitual. | A área total fornecida é provavelmente a pretendida numa resolução escolar simplificada. | Para obter o resultado principal da alínea a). **Fisicamente, com uma face totalmente tapada, a área exposta seria 0,25 m²; veremos o efeito.** |
| **(W)** | O cubo está apoiado por uma face inteira e a área eficaz de condução na madeira coincide com essa face. | A figura verbal «colocado diretamente em cima» sugere apoio plano, mas não especifica a forma exata do contacto. | Para $A_{\mathrm{contacto}}=A_{\mathrm{total}}/6$. |
| **(V)** | Na tábua, a condução é unidimensional e aproximadamente estacionária; desprezam-se resistências de contacto e perdas laterais. | O exercício fornece espessura, condutividade e pede uma única temperatura de interface. | Para usar $R=\Delta x/(kA)$ e $\Delta T=qR$. |
| **(U)** | A face superior da madeira está a 40 °C durante o cálculo de c). | Não se fornece outra temperatura da zona cubo/madeira. | Para deduzir a temperatura na base da tábua. |
| **(T)** | Os 35% da alínea c) referem-se à potência térmica de referência calculada na alínea a). | A expressão «calor do cubo» não define completamente o balanço de todas as perdas. | Para escrever $q_{\mathrm{contacto}}=0,35\,q_{\mathrm{rad}}$. **É uma interpretação, não uma igualdade demonstrada pelo enunciado.** |

> **Limitação decisiva:** na realidade, um cubo retirado da estufa arrefece e uma face apoiada na tábua não irradia diretamente para o ambiente. A alínea c) também não fornece a temperatura da mesa de metal nem um balanço energético completo. Por isso, os resultados numéricos são **condicionados pelas hipóteses indicadas**.

---

## 3. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

### Fórmula 1 — Taxa líquida de perda por radiação

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{q=\varepsilon\sigma A\left(T_f^4-T_{\mathrm{viz}}^4\right)}
$$

**Justificação:** dados ✅ **(1)**, **(2)**, **(3)** e **(4)**; hipótese **(X)**; para usar uma taxa constante no tempo, acrescenta-se **(Y)** e, na conta principal, **(Z)**.

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa líquida de energia transferida | W = J/s |
| $\varepsilon$ | Emissividade | Sem unidade |
| $\sigma$ | Constante de Stefan-Boltzmann | W/(m²·K⁴) |
| $A$ | Área emissora/trocadora | m² |
| $T_f$ | Temperatura absoluta da superfície do cubo | K |
| $T_{\mathrm{viz}}$ | Temperatura absoluta do ambiente radiativo | K |

**Depois — unidades usadas, valores e referências**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q_{\mathrm{rad}}$ | W | 🟧 **[4]** — a calcular |
| $\varepsilon$ | Sem unidade | $0,75$ — ✅ **(3)** |
| $\sigma$ | W/(m²·K⁴) | $5,6697\times10^{-8}$ — constante do **formulário**, p. 2 |
| $A_{\mathrm{rad}}$ | m² | $0,30$ — ✅ **(2)** sob hipótese **(Z)** |
| $T_C$ | K | 🟧 **[2]** — converter de ✅ **(1)** |
| $T_{\mathrm{amb}}$ | K | 🟧 **[3]** — converter de ✅ **(4)** |

### Fórmula 2 — Energia e taxa de transferência de calor

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Justificação:** «quantidade de calor ... durante 20 minutos» e dado ✅ **(5)**; hipótese **(Y)** para multiplicação por taxa constante.

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W = J/s |
| $\Delta Q$ | Energia transferida | J |
| $\Delta t$ | Intervalo de tempo | s |

**Depois — unidades e referências**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | W | 🟧 **[4]** — a calcular |
| $\Delta Q$ | J | 🟧 **[5]** — resposta a), a calcular |
| $\Delta t$ | s | $1200\ \mathrm{s}$ — ✅ **(5)** convertido: $20\times60$ |

### Fórmula 3 — Resistência térmica da madeira

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** «resistência térmica», «espessura de 2,5 cm», «condutividade ... 0,13» e área de contacto obtida da geometria cúbica; hipóteses **(W)** e **(V)**.

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular à condução | m² |

**Depois — unidades e referências**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{\mathrm{mad}}$ | K/W | 🟧 **[6]** — resposta b), a calcular |
| $\Delta x_{\mathrm{mad}}$ | m | $0,025\ \mathrm m$ — ✅ **(6)** convertido |
| $k_{\mathrm{mad}}$ | W/(m·K) | $0,13$ — ✅ **(7)** |
| $A_{\mathrm{contacto}}$ | m² | 🟧 **[1]** — a calcular, sob **(W)** |

### Fórmula 4 — Taxa de condução

**Expressão original (`Formulário.pdf`, página 2):**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

Com a fórmula de resistência anterior, **deduzimos**:

$$
q=\frac{\Delta T}{R}\quad\Longrightarrow\quad\Delta T=qR
$$

**Primeiro — unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de condução | W |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular à condução | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |
| $R$ | Resistência térmica derivada | K/W |

**Depois — unidades e referências**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q_{\mathrm{contacto}}$ | W | 🟧 **[7]** — a calcular com ✅ **(8)** e **[4]**, sob **(T)** |
| $k_{\mathrm{mad}}$ | W/(m·K) | ✅ **(7)** |
| $A_{\mathrm{contacto}}$ | m² | 🟧 **[1]** |
| $\Delta T_{\mathrm{mad}}$ | K | 🟧 **[8]** — a calcular |
| $\Delta x_{\mathrm{mad}}$ | m | ✅ **(6)** convertido |
| $R_{\mathrm{mad}}$ | K/W | 🟧 **[6]** — a calcular |

---

## 4. TABELAS DE DADOS POR OBJETO E CONVERSÕES

### 4.1. Cubo

| Grandeza | Símbolo | Dado e referência | Conversão/operação | Valor final |
|---|---|---|---|---|
| Temperatura inicial | $t_C$ | $40\ ^\circ\mathrm C$ — ✅ **(1)** | $40+273,15$ | 🟧 **[2]**, a calcular |
| Área superficial total | $A_{\mathrm{total}}$ | $0,30\ \mathrm{m^2}$ — ✅ **(2)** | Nenhuma | $0,30\ \mathrm{m^2}$ |
| Área de uma face | $A_{\mathrm{face}}$ | Cubo, ✅ **(2)** | $A_{\mathrm{total}}/6$ | 🟧 **[1]**, a calcular |
| Emissividade | $\varepsilon$ | $0,75$ — ✅ **(3)** | Nenhuma | $0,75$ |
| Taxa de perda radiativa | $q_{\mathrm{rad}}$ | Não fornecida | Fórmula de radiação | 🟧 **[4]**, a calcular |
| Energia em 20 min | $\Delta Q$ | Não fornecida | $q\Delta t$ | 🟧 **[5]**, a calcular |

### 4.2. Ambiente

| Grandeza | Símbolo | Dado e referência | Conversão/operação | Valor final |
|---|---|---|---|---|
| Temperatura | $t_{\mathrm{amb}}$ | $23\ ^\circ\mathrm C$ — ✅ **(4)** | $23+273,15$ | 🟧 **[3]**, a calcular |
| Intervalo | $\Delta t$ | $20\ \mathrm{min}$ — ✅ **(5)** | $20\times60$ | $1200\ \mathrm s$ |

### 4.3. Tábua de madeira

| Grandeza | Símbolo | Dado e referência | Conversão/operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_{\mathrm{mad}}$ | $2,5\ \mathrm{cm}$ — ✅ **(6)** | $2,5/100$ | $0,025\ \mathrm m$ |
| Condutividade | $k_{\mathrm{mad}}$ | $0,13\ \mathrm{W/(m\cdot K)}$ — ✅ **(7)** | Nenhuma | $0,13\ \mathrm{W/(m\cdot K)}$ |
| Área de contacto | $A_{\mathrm{contacto}}$ | Não fornecida diretamente | Igual à face do cubo, sob **(W)** | 🟧 **[1]** |
| Resistência | $R_{\mathrm{mad}}$ | Não fornecida | Fórmula do formulário | 🟧 **[6]** |
| Parcela transferida por contacto | $f$ | $35\%$ — ✅ **(8)** | $35/100$ | $0,35$ |

### 4.4. Mesa de metal e interface

| Grandeza | Símbolo | Dado e referência | Operação | Valor final |
|---|---|---|---|---|
| Temperatura do metal | $T_{\mathrm{metal}}$ | Não fornecida | Não é possível conhecê-la diretamente | **Indeterminada** |
| Temperatura na interface tábua/metal | $t_{\mathrm{int}}$ | Não fornecida | Depende das hipóteses **(V), (U), (T)** | 🟧 **[9]**, a calcular condicionalmente |

---

## 5. RESOLUÇÃO — FÓRMULA, VALORES, SUBSTITUIÇÃO, CÁLCULO E LIGAÇÃO

### 🟧 [1] — Calcular a área de uma face do cubo

**Objetivo:** obter a área de contacto com a tábua, necessária na alínea b).

**Relação geométrica:** a área superficial de um cubo é a soma das áreas das suas seis faces iguais (não é uma fórmula física nova).

$$
A_{\mathrm{total}}=6A_{\mathrm{face}}
$$

**Valores e origem:** $A_{\mathrm{total}}=0,30\ \mathrm{m^2}$, ✅ **(2)**; número de faces $=6$, por definição geométrica de cubo; $A_{\mathrm{face}}$ **a calcular**.

**Substituição e cálculo:**

$$
A_{\mathrm{face}}=\frac{0,30\ \mathrm{m^2}}{6}
$$

$$
\boxed{[1]\quad A_{\mathrm{face}}=0,050\ \mathrm{m^2}}
$$

**Ligação:** sob **(W)**, $A_{\mathrm{contacto}}=0,050\ \mathrm{m^2}$ na resistência da madeira.

### 🟧 [2] — Converter a temperatura do cubo para kelvin

**Objetivo:** preparar o valor para a fórmula de radiação do formulário.

**Fórmula física de destino (Formulário, p. 2):** $q=\varepsilon\sigma A(T_f^4-T_{\mathrm{viz}}^4)$.

**Conversão de escala:** $T(\mathrm K)=t(^\circ\mathrm C)+273,15$.

| Símbolo | Valor e origem |
|---|---|
| $T_C$ | 🟧 [2] — a calcular |
| $t_C$ | $40\ ^\circ\mathrm C$ — ✅ **(1)** |
| Deslocamento da escala | $273,15$ — definição da escala kelvin |

$$
T_C=40+273,15
$$

$$
\boxed{[2]\quad T_C=313,15\ \mathrm K}
$$

**Ligação:** será elevado à quarta potência em **[4]**.

### 🟧 [3] — Converter a temperatura do ambiente para kelvin

**Objetivo:** obter a temperatura absoluta envolvente.

**Fórmula física de destino (Formulário, p. 2):** $q=\varepsilon\sigma A(T_f^4-T_{\mathrm{viz}}^4)$.

**Conversão:** $T(\mathrm K)=t(^\circ\mathrm C)+273,15$.

| Símbolo | Valor e origem |
|---|---|
| $T_{\mathrm{amb}}$ | 🟧 [3] — a calcular |
| $t_{\mathrm{amb}}$ | $23\ ^\circ\mathrm C$ — ✅ **(4)** |
| Deslocamento da escala | $273,15$ |

$$
T_{\mathrm{amb}}=23+273,15
$$

$$
\boxed{[3]\quad T_{\mathrm{amb}}=296,15\ \mathrm K}
$$

**Ligação:** já podemos calcular a taxa líquida de radiação.

### 🟧 [4] — Calcular a taxa de energia perdida por radiação

**Objetivo:** obter a potência radiativa de referência, ainda não a energia de 20 minutos.

**Fórmula original (Formulário, p. 2):**

$$
\boxed{q=\varepsilon\sigma A(T_f^4-T_{\mathrm{viz}}^4)}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{rad}}$ | 🟧 [4] — a calcular |
| $\varepsilon$ | $0,75$ — ✅ **(3)** |
| $\sigma$ | $5,6697\times10^{-8}\ \mathrm{W/(m^2\cdot K^4)}$ — formulário, p. 2 |
| $A_{\mathrm{rad}}$ | $0,30\ \mathrm{m^2}$ — ✅ **(2)**, sob **(Z)** |
| $T_C$ | $313,15\ \mathrm K$ — **[2]** |
| $T_{\mathrm{amb}}$ | $296,15\ \mathrm K$ — **[3]** |

**Substituição:**

$$
q_{\mathrm{rad}}=0,75(5,6697\times10^{-8})(0,30)
\left[(313,15)^4-(296,15)^4\right]\ \mathrm W
$$

**Cálculos:**

$$
(313,15)^4-(296,15)^4\approx1,9242\times10^9\ \mathrm{K^4}
$$

$$
q_{\mathrm{rad}}\approx24,5467\ \mathrm W
$$

$$
\boxed{[4]\quad q_{\mathrm{rad}}\approx24,55\ \mathrm W}
$$

**Ligação:** multiplicaremos esta taxa pelo tempo de 20 minutos.

### 🟧 [5] — Alínea a): energia perdida em 20 minutos

**Objetivo:** determinar a energia térmica, em joules, perdida no intervalo especificado.

**Fórmula original (Formulário, p. 2):**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Isolamento algébrico:** $\Delta Q=q\Delta t$.

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $\Delta Q$ | 🟧 [5] — a calcular |
| $q_{\mathrm{rad}}$ | $24,5467\ \mathrm W$ — **[4]** |
| $\Delta t$ | $1200\ \mathrm s$ — ✅ **(5)** convertido |

**Substituição:**

$$
\Delta Q_{\mathrm{rad}}=(24,5467\ \mathrm{J/s})(1200\ \mathrm s)
$$

**Cálculo:**

$$
\boxed{[5]\quad\Delta Q_{\mathrm{rad}}\approx2,9456\times10^4\ \mathrm J}
$$

**Resposta da alínea a), no modelo simplificado (X), (Y), (Z):**

$$
\boxed{\Delta Q_{\mathrm{rad}}\approx29,46\ \mathrm{kJ}}
$$

**Limite da resposta:** não representa necessariamente a energia **total** perdida pelo cubo, porque o enunciado não quantifica todas as formas de troca; e também não é o valor exato se o cubo arrefecer ao longo dos 20 minutos.

### 🟧 [6] — Alínea b): resistência térmica da tábua de madeira

**Objetivo:** determinar a resistência oferecida pela tábua à condução entre o cubo e a mesa.

**Fórmula original (Formulário, p. 2):**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{mad}}$ | 🟧 [6] — a calcular |
| $\Delta x_{\mathrm{mad}}$ | $0,025\ \mathrm m$ — ✅ **(6)**, após $2,5/100$ |
| $k_{\mathrm{mad}}$ | $0,13\ \mathrm{W/(m\cdot K)}$ — ✅ **(7)** |
| $A_{\mathrm{contacto}}$ | $0,050\ \mathrm{m^2}$ — **[1]**, sob **(W)** |

**Substituição:**

$$
R_{\mathrm{mad}}=\frac{0,025\ \mathrm m}{(0,13\ \mathrm{W/(m\cdot K)})(0,050\ \mathrm{m^2})}
$$

**Cálculo:**

$$
R_{\mathrm{mad}}=\frac{0,025}{0,0065}
$$

$$
\boxed{[6]\quad R_{\mathrm{mad}}\approx3,846\ \mathrm{K/W}}
$$

**Resposta da alínea b):**

$$
\boxed{R_{\mathrm{mad}}\approx3,85\ \mathrm{K/W}}
$$

**Ligação:** podemos calcular uma diferença de temperatura na tábua se conhecermos a potência efetivamente conduzida.

### 🟧 [7] — Calcular a potência transferida por contacto

**Objetivo:** aplicar os 35% do enunciado à potência de referência do cubo, de acordo com a hipótese **(T)**.

**Fórmula física do formulário relacionada:** $q=\Delta Q/\Delta t$ (p. 2). A aplicação da percentagem é apenas uma **operação aritmética**, não uma fórmula física nova.

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{contacto}}$ | 🟧 [7] — a calcular |
| $f$ | $0,35$ — ✅ **(8)** convertido de 35% |
| $q_{\mathrm{rad}}$ | $24,5467\ \mathrm W$ — **[4]**, sob **(T)** |

**Substituição:**

$$
q_{\mathrm{contacto}}=0,35\times24,5467
$$

**Cálculo:**

$$
\boxed{[7]\quad q_{\mathrm{contacto}}\approx8,5913\ \mathrm W}
$$

**Ligação:** podemos agora obter a queda de temperatura na madeira.

### 🟧 [8] — Calcular a queda de temperatura através da madeira

**Objetivo:** determinar quantos kelvin a temperatura desce do topo para a base da tábua.

**Fórmulas originais (Formulário, p. 2):**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

**Dedução:** substituindo $kA/\Delta x=1/R$:

$$
q=\frac{\Delta T}{R}\quad\Longrightarrow\quad\Delta T=qR
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $\Delta T_{\mathrm{mad}}$ | 🟧 [8] — a calcular |
| $q_{\mathrm{contacto}}$ | $8,5913\ \mathrm W$ — **[7]** |
| $R_{\mathrm{mad}}$ | $3,8461538\ \mathrm{K/W}$ — **[6]** sem arredondamento prematuro |

**Substituição:**

$$
\Delta T_{\mathrm{mad}}=(8,5913\ \mathrm W)(3,8461538\ \mathrm{K/W})
$$

**Cálculo:**

$$
\boxed{[8]\quad\Delta T_{\mathrm{mad}}\approx33,04\ \mathrm K}
$$

**Ligação:** precisamos agora da temperatura da face superior para obter a temperatura na face inferior da tábua.

### 🟧 [9] — Alínea c): temperatura na interface tábua/mesa de metal

**Objetivo:** obter a temperatura no contacto entre a madeira e a mesa.

**Fórmulas físicas de origem (Formulário, p. 2):**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

**Relação derivada:** $\Delta T_{\mathrm{mad}}=q_{\mathrm{contacto}}R_{\mathrm{mad}}$.

Pela hipótese **(U)**, o topo da madeira está a $40\ ^\circ\mathrm C$. Como a condução líquida é **para baixo**, a base é mais fria:

$$
T_{\mathrm{topo}}-T_{\mathrm{mad/metal}}=\Delta T_{\mathrm{mad}}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $T_{\mathrm{mad/metal}}$ | 🟧 [9] — a calcular |
| $T_{\mathrm{topo}}$ | $40\ ^\circ\mathrm C$ — ✅ **(1)**, **hipótese (U)** |
| $\Delta T_{\mathrm{mad}}$ | $33,0436\ \mathrm K$ — **[8]** não arredondado |

**Substituição:**

$$
T_{\mathrm{mad/metal}}=40-33,0436
$$

**Cálculo:**

$$
\boxed{[9]\quad T_{\mathrm{mad/metal}}\approx6,96\ ^\circ\mathrm C}
$$

**Resposta da alínea c), *somente sob as hipóteses* (V), (U) e (T), além de (X), (Y), (Z) usadas anteriormente:**

$$
\boxed{T_{\mathrm{mad/metal}}\approx7,0\ ^\circ\mathrm C}
$$

**Atenção física essencial:** este resultado é **inferior à temperatura ambiente de 23 °C**. O enunciado não afirma que a mesa de metal está fria ou que funciona como um dissipador ativo. Sem condições térmicas adicionais na mesa e sem o balanço energético temporal, **não é possível garantir esta temperatura em regime estacionário real**. O número é consequência do conjunto de aproximações, não uma previsão física demonstrada.

---

## 6. VERIFICAÇÕES, INTERPRETAÇÃO E ALTERNATIVA FÍSICA

### 6.1. Verificação de unidades

Para a radiação:

$$
[q]=\frac{\mathrm W}{\mathrm{m^2\cdot K^4}}\,\mathrm{m^2}\,\mathrm{K^4}=\mathrm W
$$

Para a energia:

$$
[\Delta Q]=\mathrm{W\cdot s}=\mathrm J
$$

Para a resistência:

$$
[R]=\frac{\mathrm m}{[\mathrm{W/(m\cdot K)}]\,\mathrm{m^2}}=\mathrm{K/W}
$$

Para a diferença de temperatura:

$$
[\Delta T]=\mathrm W\times\mathrm{K/W}=\mathrm K
$$

### 6.2. E se só as cinco faces livres irradiarem para o ambiente?

O cubo está apoiado na tábua. Se o contacto cobrir inteiramente a face inferior, **uma face não vê diretamente o ambiente**. Geometricamente:

$$
A_{\mathrm{exp}}=A_{\mathrm{total}}-A_{\mathrm{face}}=0,30-0,05=0,25\ \mathrm{m^2}
$$

Aplicando a **mesma fórmula original do formulário** com as temperaturas constantes:

$$
q_{\mathrm{rad,5faces}}=0,75\,(5,6697\times10^{-8})\,(0,25)\left[(313,15)^4-(296,15)^4\right]
$$

$$
\boxed{q_{\mathrm{rad,5faces}}\approx20,46\ \mathrm W}
$$

Usando $q=\Delta Q/\Delta t$ com $\Delta t=1200\ \mathrm s$:

$$
\boxed{\Delta Q_{\mathrm{5faces}}\approx24,55\ \mathrm{kJ}}
$$

Se, **além disso**, a percentagem de 35% for aplicada a esta potência radiativa de referência, a mesma relação de condução do formulário dá:

$$
q_{\mathrm{contacto,5faces}}=0,35\times20,4556\approx7,1595\ \mathrm W
$$

$$
T_{\mathrm{mad/metal,5faces}}=40-(7,1595)(3,84615)
$$

$$
\boxed{T_{\mathrm{mad/metal,5faces}}\approx12,46\ ^\circ\mathrm C}
$$

Estes resultados **não devem ser confundidos com os da convenção de área total**. São respostas a uma hipótese de área diferente, mais compatível com o facto de o cubo estar em contacto com a tábua.

### 6.3. O que os dados não permitem determinar rigorosamente?

1. **A energia exata em 20 minutos:** falta a evolução da temperatura do cubo, ou informação sobre a sua capacidade térmica e as demais perdas.
2. **A interpretação exata dos 35%:** a expressão «calor do cubo» não especifica se é 35% da perda total, da perda radiativa ou de outra referência. Se for **35% do calor total**, a potência de contacto não é automaticamente $0,35q_{\mathrm{rad}}$.
3. **A temperatura efetiva da interface madeira/metal:** falta a condição térmica na mesa de metal ou uma hipótese explícita que assegure o perfil estacionário.

Por isso, não existe uma **resposta numérica única e demonstrada** para todas as alíneas sem hipóteses adicionais.

---

## 7. RESUMO PARA O EXAME

| Questão | Ideia essencial |
|---|---|
| **Matéria?** | Radiação térmica, energia transferida por unidade de tempo e condução térmica. |
| **Porque estas fórmulas?** | «Emissividade» e temperaturas → radiação líquida; «durante 20 minutos» → $q=\Delta Q/\Delta t$; «espessura», «condutividade» e «resistência» → $R=\Delta x/(kA)$. |
| **Hipóteses?** | Ambiente radiativo uniforme; cubo a 40 °C durante o intervalo; área radiativa escolhida; contacto por uma face; condução estacionária na madeira; interpretação da fração de 35%. |
| **a)** | **29,46 kJ**, usando área total e temperatura constante. Se apenas cinco faces irradiam: **24,55 kJ**. |
| **b)** | **$3,85\ \mathrm{K/W}$**, para contacto pela face inteira. |
| **c)** | **$7,0\ ^\circ\mathrm C$**, no modelo simplificado com área total e 35% de $q_{\mathrm{rad}}$; **não é uma temperatura física garantida** pelo enunciado. Com cinco faces na radiação e a mesma convenção percentual: **12,46 °C**. |
| **O que memorizar?** | Identificar a área realmente envolvida em **cada mecanismo**, distinguir **energia (J)** de **taxa (W)** e não substituir hipóteses por factos. |

**Regra final:** A fórmula vem do formulário, a escolha vem de um excerto do enunciado, os valores vêm dos dados referenciados e os resultados que dependem de hipóteses são identificados como condicionados.
