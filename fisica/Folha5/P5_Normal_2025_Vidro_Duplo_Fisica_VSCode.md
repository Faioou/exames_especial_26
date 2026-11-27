![alt text](image-18.png)
![alt text](image-17.png)

## 1. ESBOÇO VISUAL — ANTES DE TUDO

![Esboço visual original da janela de vidro duplo, com as três incógnitas](Esquema_P5_Normal_2025_Vidro_Duplo.png)

**O que temos?** Duas placas de vidro, separadas por uma camada de ar que transmite calor por **condução** e **convecção**. A janela tem 5 m² e as temperaturas das faces exteriores são 20 °C e 11 °C.

**O que se pede?** No desenho estão identificados:

- **a)** $R_{\mathrm{janela}}=?$ — resistência térmica global **[5]**.
- **b)** $T_{\mathrm{ar,meio}}=?$ — temperatura a meia distância entre as placas **[10]**; as temperaturas nas interfaces também serão determinadas.
- **c)** $k_g=?$ — condutividade do novo gás, apenas com condução, que reduz a potência transferida em 30% **[14]**.

As setas de energia vão dos 20 °C para os 11 °C: esse sentido decorre dos dados de temperatura, não foi escolhido arbitrariamente.

---

## 2. FUNDAMENTAÇÃO — COMO O ENUNCIADO JUSTIFICA AS FÓRMULAS

### 2.1. Excertos literais e referências aos dados

| Excerto literal do enunciado | Significado físico, símbolos e dados | Consequência para a fórmula |
|---|---|---|
| «Numa janela de vidro duplo» | Identifica duas placas de vidro e uma caixa de ar. **Não justifica, isoladamente, qualquer fórmula.** | Precisamos de reconhecer as camadas e o caminho do calor. |
| «com 5 m²» | ✅ **(1)** Área $A=5,0\ \mathrm{m^2}$. | Área necessária em $R=\Delta x/(kA)$ e $q=hA\Delta T$. |
| «vidro de espessura 7 mm» | ✅ **(2)** Espessura $L_v=7\ \mathrm{mm}$, interpretada **por placa** sob **(X)**. | A espessura entra na resistência de cada placa de vidro. |
| «caixa de ar, entre os vidros de 2,0 cm» | ✅ **(3)** Espessura da caixa $L_a=2,0\ \mathrm{cm}$. | Entra na resistência da **condução** através do ar. |
| «condutividade térmica do vidro é 0,80 W/(m.K)» | ✅ **(4)** $k_v=0,80\ \mathrm{W/(m\cdot K)}$. | Com **(1)** e **(2)** permite calcular a resistência do vidro. |
| «e do ar 0,025 W/(m.K)» | ✅ **(5)** $k_a=0,025\ \mathrm{W/(m\cdot K)}$. | Com **(1)** e **(3)** permite calcular a resistência por condução no ar. |
| «coeficiente de transferência de calor do ar entre os vidros é de 10 W/(m².K)» | ✅ **(6)** $h=10\ \mathrm{W/(m^2\cdot K)}$. | O coeficiente $h$ justifica a fórmula da **convecção** $q=hA\Delta T$. |
| «resistência térmica [...] admitindo que o ar [...] está sujeito a condução e convecção» | Pede $R_{\mathrm{janela}}$ e exige **dois mecanismos na mesma caixa de ar**. | Calculamos condução e convecção no vão; no modelo **(Z)**, somamos as taxas, obtendo a resistência equivalente do ar. |
| «uma face [...] a 20 °C [...] o outro [...] a 11 °C» | ✅ **(7)** $T_H=20\ ^\circ\mathrm C$; ✅ **(8)** $T_C=11\ ^\circ\mathrm C$. | Permite calcular $\Delta T=T_H-T_C$, a taxa $q$, e depois as temperaturas nas interfaces. |
| «temperatura a meia distância na camada de ar» | Incógnita $T_{\mathrm{ar,meio}}$. | É necessário explicitar uma hipótese sobre o **perfil de temperatura no ar** — não basta conhecer $h$. |
| «substituir o ar por um gás [...] só transfira energia térmica por condução» | A nova caixa não tem parcela convectiva; geometria restante inalterada sob **(V)**. | Usaremos apenas $R_g=L_a/(k_gA)$ para o novo vão. |
| «redução do fluxo de calor em 30%» | ✅ **(9)** Redução relativa $f=30\%=0,30$. | A taxa pretendida será $q_{\mathrm{novo}}=(1-0,30)q_{\mathrm{inicial}}$, mantendo $\Delta T$. |

### 2.2. Conceitos novos

**Condução:** transferência de energia devido à agitação e interação microscópica das partículas; pode ocorrer num sólido ou num fluido.

**Convecção:** transferência de energia que envolve o movimento de um fluido, como o ar. Nesta questão é representada pelo coeficiente $h$ fornecido.

**Série:** o mesmo calor por segundo atravessa sucessivamente as duas placas de vidro e o vão central; somam-se as diferenças de temperatura e, por isso, as resistências equivalentes.

**Paralelo na caixa de ar:** no modelo simplificado **(Z)**, a condução e a convecção transportam energia entre as **mesmas duas superfícies**, à mesma diferença de temperatura. Assim, as **taxas** somam-se, não as resistências.

### 2.3. Hipóteses implícitas

| Ref. | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Cada uma das duas placas tem **7 mm** de espessura. | É a interpretação habitual da espessura de vidro numa janela dupla; o texto não explicita «cada placa». | Para determinar as duas resistências dos vidros. |
| **(Y)** | Transferência estacionária, unidimensional, com área comum, temperaturas uniformes nas faces e contactos ideais. | São dadas temperaturas de extremidade e propriedades constantes, sem informação temporal ou perdas laterais. | Para usar resistências planas e associá-las em série. |
| **(Z)** | Na caixa de ar, a condução e a convecção fornecidas são **contribuições adicionais** entre as mesmas duas faces, e $h$ descreve a troca convectiva entre essas faces. | O enunciado manda considerar os dois mecanismos e fornece $k_a$ e $h$. | Para escrever $q_a=q_{a,\mathrm{cond}}+q_{a,\mathrm{conv}}$. **Não é uma consequência automática de qualquer definição de $h$**. |
| **(W)** | Para calcular a temperatura **no meio** do vão, supõe-se um **perfil médio linear/simétrico** entre as duas faces internas do vidro. | É uma aproximação didática comum para um vão simétrico. | Para obter $T_{\mathrm{ar,meio}}=(T_L+T_R)/2$. A convecção real pode tornar o perfil não linear. |
| **(V)** | Na substituição por gás, conservam-se as duas placas, a área e as temperaturas de extremidade; no vão ocorre **só condução**. | É a comparação expressamente pedida na alínea c). | Para calcular $k_g$ impondo $q_{\mathrm{novo}}=0,70q_{\mathrm{inicial}}$. |

**Nota de rigor:** o enunciado **não garante** que a temperatura local do ar a meia distância seja 15,5 °C. Esse valor depende da hipótese **(W)**. Na realidade, a convecção exige conhecer o campo de velocidades, as condições de circulação e o perfil térmico para localizar temperaturas internas.

---

## 3. FÓRMULAS DO FORMULÁRIO, UNIDADES SI E MAPA DAS INCÓGNITAS

As fórmulas físicas seguintes aparecem no **`Formulário.pdf`, página 2**, e correspondem à matéria de **condução, convecção e resistência térmica**, na **`Aula_10_11_12.pdf`, páginas 5–7**.

### Fórmula A — Condução numa placa plana

**Original do formulário:**

$$
q_{\mathrm{cond}}=kA\frac{\Delta T}{\Delta x}
$$

**Justificada por:** espessuras **(2), (3)**, condutividades **(4), (5)**, área **(1)** e hipóteses **(Y)** e **(Z)** para a caixa de ar.

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q_{\mathrm{cond}}$ | taxa de transferência por condução | W |
| $k$ | condutividade | W/(m·K) |
| $A$ | área | m² |
| $\Delta T$ | diferença de temperatura | K |
| $\Delta x$ | espessura atravessada | m |

**Unidades e valores do exercício, depois:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q_{\mathrm{cond}}$ | W | A calcular se for necessário separar a contribuição da condução. |
| $k$ | W/(m·K) | ✅ **(4)** para vidro; ✅ **(5)** para ar; 🟧 **[14]** para o novo gás. |
| $A$ | m² | ✅ **(1)** $=5,0$. |
| $\Delta T$ | K | Para toda a janela: 🟧 **[6]**; para o vão: a calcular após as temperaturas internas. |
| $\Delta x$ | m | ✅ **(2)** ou **(3)**, após conversão. |

### Fórmula B — Resistência térmica por condução

**Original do formulário:**

$$
R_{\mathrm{cond}}=\frac{\Delta x}{kA}
$$

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R_{\mathrm{cond}}$ | resistência térmica | K/W |
| $\Delta x$ | espessura | m |
| $k$ | condutividade | W/(m·K) |
| $A$ | área | m² |

**Unidades e valores do exercício, depois:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{\mathrm{cond}}$ | K/W | 🟧 **[1]** placa de vidro; 🟧 **[2]** ar por condução; 🟧 **[13]** gás. |
| $\Delta x$ | m | ✅ **(2)** $7\ \mathrm{mm}$; ✅ **(3)** $2,0\ \mathrm{cm}$ — converter. |
| $k$ | W/(m·K) | ✅ **(4)**, **(5)** ou 🟧 **[14]**. |
| $A$ | m² | ✅ **(1)** $=5,0$. |

### Fórmula C — Convecção

**Original do formulário:**

$$
q_{\mathrm{conv}}=hA\Delta T
$$

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q_{\mathrm{conv}}$ | taxa de transferência por convecção | W |
| $h$ | coeficiente de convecção | W/(m²·K) |
| $A$ | área | m² |
| $\Delta T$ | diferença de temperatura entre as faces da caixa de ar | K |

**Unidades e valores do exercício, depois:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q_{\mathrm{conv}}$ | W | A calcular se necessário, sob **(Z)**. |
| $h$ | W/(m²·K) | ✅ **(6)** $=10$. |
| $A$ | m² | ✅ **(1)** $=5,0$. |
| $\Delta T$ | K | Incógnita entre as faces da caixa de ar; não confundir com os 9 K da janela completa. |

### Fórmula D — Resistência térmica por convecção

**Original do formulário:**

$$
R_{\mathrm{conv}}=\frac{1}{hA}
$$

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R_{\mathrm{conv}}$ | resistência térmica convectiva | K/W |
| $h$ | coeficiente convectivo | W/(m²·K) |
| $A$ | área | m² |

**Unidades e valores do exercício, depois:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R_{\mathrm{conv}}$ | K/W | 🟧 **[3]** — a calcular. |
| $h$ | W/(m²·K) | ✅ **(6)** $=10$. |
| $A$ | m² | ✅ **(1)** $=5,0$. |

### Relações deduzidas das fórmulas anteriores

**(i) Cada região:** dividindo a fórmula da condução ou da convecção pela resistência respetiva:

$$
q=\frac{\Delta T}{R}\qquad\Longleftrightarrow\qquad \Delta T=qR
$$

**(ii) Série:** em regime estacionário, a mesma taxa atravessa as camadas sucessivas; somando as diferenças de temperatura:

$$
R_{\mathrm{total}}=R_{v,1}+R_{a,\mathrm{eq}}+R_{v,2}
$$

**(iii) Condução e convecção em paralelo no vão:** sob **(Z)**, ambas atuam sobre a mesma diferença $\Delta T_a$:

$$
q_a=q_{a,\mathrm{cond}}+q_{a,\mathrm{conv}}
$$

$$
\frac{\Delta T_a}{R_{a,\mathrm{eq}}}=\frac{\Delta T_a}{R_{a,\mathrm{cond}}}+\frac{\Delta T_a}{R_{a,\mathrm{conv}}}
$$

Para $\Delta T_a\neq0$, simplificamos:

$$
\boxed{\frac{1}{R_{a,\mathrm{eq}}}=\frac{1}{R_{a,\mathrm{cond}}}+\frac{1}{R_{a,\mathrm{conv}}}}
$$

**(iv) Redução relativa:** da expressão «redução de 30%» **(9)**:

$$
q_{\mathrm{novo}}=(1-0,30)q_{\mathrm{inicial}}=0,70q_{\mathrm{inicial}}
$$

Esta última igualdade é apenas a aplicação da percentagem do enunciado, não uma lei física nova.

---

## 4. TABELAS POR OBJETO E CONVERSÕES

### 4.1. Vidro esquerdo (face quente)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Área | $A$ | ✅ **(1)** $5,0\ \mathrm{m^2}$ | — | $5,0\ \mathrm{m^2}$ |
| Espessura | $L_{v,1}$ | ✅ **(2)** $7\ \mathrm{mm}$, sob **(X)** | $7/1000$ | $0,007\ \mathrm m$ |
| Condutividade | $k_v$ | ✅ **(4)** $0,80\ \mathrm{W/(m\cdot K)}$ | — | $0,80\ \mathrm{W/(m\cdot K)}$ |
| Resistência | $R_{v,1}$ | Não fornecida | Aplicar fórmula B | 🟧 **[1]**, a calcular |

### 4.2. Caixa de ar central

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Área | $A$ | ✅ **(1)** | — | $5,0\ \mathrm{m^2}$ |
| Espessura | $L_a$ | ✅ **(3)** $2,0\ \mathrm{cm}$ | $2,0/100$ | $0,020\ \mathrm m$ |
| Condutividade | $k_a$ | ✅ **(5)** | — | $0,025\ \mathrm{W/(m\cdot K)}$ |
| Coeficiente convectivo | $h$ | ✅ **(6)** | — | $10\ \mathrm{W/(m^2\cdot K)}$ |
| Resistência por condução | $R_{a,\mathrm{cond}}$ | — | Fórmula B | 🟧 **[2]**, a calcular |
| Resistência por convecção | $R_{a,\mathrm{conv}}$ | — | Fórmula D | 🟧 **[3]**, a calcular |
| Resistência equivalente | $R_{a,\mathrm{eq}}$ | — | Associação em paralelo | 🟧 **[4]**, a calcular |

### 4.3. Vidro direito (face fria)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Área | $A$ | ✅ **(1)** | — | $5,0\ \mathrm{m^2}$ |
| Espessura | $L_{v,2}$ | ✅ **(2)**, sob **(X)** | $7/1000$ | $0,007\ \mathrm m$ |
| Condutividade | $k_v$ | ✅ **(4)** | — | $0,80\ \mathrm{W/(m\cdot K)}$ |
| Resistência | $R_{v,2}$ | Mesmo vidro, área e espessura | Reutilizar 🟧 **[1]** | A calcular |

### 4.4. Faces exteriores e novo gás

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Temperatura exterior quente | $T_H$ | ✅ **(7)** | — | $20\ ^\circ\mathrm C$ |
| Temperatura exterior fria | $T_C$ | ✅ **(8)** | — | $11\ ^\circ\mathrm C$ |
| Diferença de temperatura total | $\Delta T$ | **(7), (8)** | Subtrair quente − fria | 🟧 **[6]**, a calcular |
| Redução pretendida | $f$ | ✅ **(9)** $30\%$ | $30/100$ | $0,30$ |
| Nova condutividade | $k_g$ | Não fornecida | Condução no vão, sob **(V)** | 🟧 **[14]**, a calcular |

---

## 5. RESOLUÇÃO — FÓRMULA PRIMEIRO EM CADA CONTA

### Alínea a) — Resistência térmica da janela dupla

### 🟧 [1] Resistência de **uma** placa de vidro

**Objetivo:** encontrar a resistência de uma das duas placas, que são idênticas sob **(X)**.

**Fórmula original, `Formulário.pdf`, pág. 2:**

$$
R_{\mathrm{cond}}=\frac{\Delta x}{kA}
$$

**Valores e origem:**

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_v$ | **a calcular**, K/W | 🟧 **[1]** |
| $\Delta x$ | $0,007\ \mathrm m$ | ✅ **(2)**, convertido; **(X)** |
| $k$ | $0,80\ \mathrm{W/(m\cdot K)}$ | ✅ **(4)** |
| $A$ | $5,0\ \mathrm{m^2}$ | ✅ **(1)** |

**Substituição com unidades:**

$$
R_v=\frac{0,007\ \mathrm m}{(0,80\ \mathrm{W/(m\cdot K)})(5,0\ \mathrm{m^2})}
$$

**Cálculo:**

$$
R_v=\frac{0,007}{4,0}=0,00175\ \mathrm{K/W}
$$

$$
\boxed{[1]\quad R_v=0,00175\ \mathrm{K/W}}
$$

**Ligação:** cada uma das duas placas tem esta resistência, sob **(X)**.

### 🟧 [2] Resistência da caixa de ar **por condução**

**Fórmula original, `Formulário.pdf`, pág. 2:**

$$
R_{\mathrm{cond}}=\frac{\Delta x}{kA}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{a,\mathrm{cond}}$ | a calcular, K/W | 🟧 **[2]** |
| $\Delta x$ | $0,020\ \mathrm m$ | ✅ **(3)**, convertido |
| $k$ | $0,025\ \mathrm{W/(m\cdot K)}$ | ✅ **(5)** |
| $A$ | $5,0\ \mathrm{m^2}$ | ✅ **(1)** |

**Substituição e cálculo:**

$$
R_{a,\mathrm{cond}}=\frac{0,020}{0,025\times5,0}
=\frac{0,020}{0,125}
$$

$$
\boxed{[2]\quad R_{a,\mathrm{cond}}=0,160\ \mathrm{K/W}}
$$

**Ligação:** há também convecção no mesmo vão; falta determinar essa resistência.

### 🟧 [3] Resistência da caixa de ar **por convecção**

**Fórmula original, `Formulário.pdf`, pág. 2:**

$$
R_{\mathrm{conv}}=\frac{1}{hA}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{a,\mathrm{conv}}$ | a calcular, K/W | 🟧 **[3]** |
| $h$ | $10\ \mathrm{W/(m^2\cdot K)}$ | ✅ **(6)** |
| $A$ | $5,0\ \mathrm{m^2}$ | ✅ **(1)** |

**Substituição e cálculo:**

$$
R_{a,\mathrm{conv}}=\frac{1}{(10)(5,0)}
$$

$$
\boxed{[3]\quad R_{a,\mathrm{conv}}=0,0200\ \mathrm{K/W}}
$$

**Ligação:** combinamos os dois processos que ocorrem simultaneamente entre as faces do vão.

### 🟧 [4] Resistência equivalente da **caixa de ar**

**Fórmulas originais que justificam a associação, `Formulário.pdf`, pág. 2:**

$$
q_{\mathrm{cond}}=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
q_{\mathrm{conv}}=hA\Delta T
$$

Como sob **(Z)** as duas contribuições têm a mesma diferença de temperatura, somam-se as taxas e obtém-se a **relação deduzida**:

$$
\frac{1}{R_{a,\mathrm{eq}}}=
\frac{1}{R_{a,\mathrm{cond}}}+\frac{1}{R_{a,\mathrm{conv}}}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{a,\mathrm{eq}}$ | a calcular, K/W | 🟧 **[4]** |
| $R_{a,\mathrm{cond}}$ | $0,160\ \mathrm{K/W}$ | 🟧 **[2]** |
| $R_{a,\mathrm{conv}}$ | $0,0200\ \mathrm{K/W}$ | 🟧 **[3]** |

**Substituição:**

$$
\frac{1}{R_{a,\mathrm{eq}}}=\frac{1}{0,160}+\frac{1}{0,0200}
$$

**Cálculo:**

$$
\frac{1}{R_{a,\mathrm{eq}}}=6,25+50,00=56,25\ \mathrm{W/K}
$$

$$
\boxed{[4]\quad R_{a,\mathrm{eq}}=\frac{1}{56,25}=0,0177778\ \mathrm{K/W}}
$$

**Ligação:** o conjunto da janela equivale agora a **vidro + vão equivalente + vidro**, em série.

### 🟧 [5] Resistência total da janela — **resposta da alínea a)**

**Fórmulas originais, `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Pela associação em série deduzida, sob **(Y)**:

$$
R_{\mathrm{janela}}=R_{v,1}+R_{a,\mathrm{eq}}+R_{v,2}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{\mathrm{janela}}$ | a calcular, K/W | 🟧 **[5]** |
| $R_{v,1}$ | $0,00175\ \mathrm{K/W}$ | 🟧 **[1]**, **(X)** |
| $R_{a,\mathrm{eq}}$ | $0,0177778\ \mathrm{K/W}$ | 🟧 **[4]** |
| $R_{v,2}$ | $0,00175\ \mathrm{K/W}$ | 🟧 **[1]**, **(X)** |

**Substituição e cálculo:**

$$
R_{\mathrm{janela}}=0,00175+0,0177778+0,00175
$$

$$
\boxed{[5]\quad R_{\mathrm{janela}}\approx0,02128\ \mathrm{K/W}}
$$

**RESPOSTA — ALÍNEA a):**

$$
\boxed{R_{\mathrm{janela}}\approx2,13\times10^{-2}\ \mathrm{K/W}}
$$

Este resultado **pressupõe** que o $h=10$ representa uma contribuição convectiva **adicional** à condução no vão. Se o coeficiente $h$ já incluísse a condução, somar ambas as contribuições duplicaria parte do fenómeno; o enunciado não esclarece essa convenção além de pedir os dois processos.

---

### Alínea b) — Temperatura a meia distância da camada de ar

### 🟧 [6] Diferença de temperatura total da janela

**Fórmula original onde a diferença será utilizada, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

A diferença é identificada a partir das temperaturas fornecidas, no sentido quente → frio:

$$
\Delta T=T_H-T_C
$$

| Símbolo | Valor | Origem |
|---|---|---|
| $\Delta T$ | a calcular, K | 🟧 **[6]** |
| $T_H$ | $20\ ^\circ\mathrm C$ | ✅ **(7)** |
| $T_C$ | $11\ ^\circ\mathrm C$ | ✅ **(8)** |

**Substituição e cálculo:**

$$
\Delta T=20-11=9\ ^\circ\mathrm C
$$

Uma diferença de $9\ ^\circ\mathrm C$ corresponde a **9 K**:

$$
\boxed{[6]\quad\Delta T=9\ \mathrm K}
$$

### 🟧 [7] Taxa de calor através da janela inicial

**Fórmula original, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

Com a resistência de condução $R=\Delta x/(kA)$, deduzimos $q=\Delta T/R$; para o conjunto equivalente, sob **(Y)**:

$$
q_{\mathrm{inicial}}=\frac{\Delta T}{R_{\mathrm{janela}}}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $q_{\mathrm{inicial}}$ | a calcular, W | 🟧 **[7]** |
| $\Delta T$ | $9\ \mathrm K$ | 🟧 **[6]** |
| $R_{\mathrm{janela}}$ | $0,02127778\ \mathrm{K/W}$, não arredondado | 🟧 **[5]** |

**Substituição e cálculo:**

$$
q_{\mathrm{inicial}}=\frac{9\ \mathrm K}{0,02127778\ \mathrm{K/W}}
$$

$$
\boxed{[7]\quad q_{\mathrm{inicial}}\approx422,98\ \mathrm W}
$$

**Ligação:** a mesma taxa atravessa cada placa de vidro, em regime estacionário **(Y)**. Podemos calcular as quedas térmicas e as temperaturas das faces do vão.

### 🟧 [8] Temperatura na interface vidro quente/ar

**Fórmulas originais, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad;\qquad
R=\frac{\Delta x}{kA}
$$

Relação deduzida para a placa quente:

$$
T_L=T_H-q_{\mathrm{inicial}}R_v
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $T_L$ | a calcular, °C | 🟧 **[8]** |
| $T_H$ | $20\ ^\circ\mathrm C$ | ✅ **(7)** |
| $q_{\mathrm{inicial}}$ | $422,9765\ \mathrm W$ | 🟧 **[7]** |
| $R_v$ | $0,00175\ \mathrm{K/W}$ | 🟧 **[1]** |

**Substituição e cálculo:**

$$
T_L=20-(422,9765\times0,00175)
$$

$$
T_L=20-0,74021
$$

$$
\boxed{[8]\quad T_L\approx19,260\ ^\circ\mathrm C}
$$

### 🟧 [9] Temperatura na interface ar/vidro frio

**Fórmulas originais, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad;\qquad
R=\frac{\Delta x}{kA}
$$

Relação deduzida para a placa fria:

$$
T_R=T_C+q_{\mathrm{inicial}}R_v
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $T_R$ | a calcular, °C | 🟧 **[9]** |
| $T_C$ | $11\ ^\circ\mathrm C$ | ✅ **(8)** |
| $q_{\mathrm{inicial}}$ | $422,9765\ \mathrm W$ | 🟧 **[7]** |
| $R_v$ | $0,00175\ \mathrm{K/W}$ | 🟧 **[1]** |

**Substituição e cálculo:**

$$
T_R=11+(422,9765\times0,00175)
$$

$$
\boxed{[9]\quad T_R\approx11,740\ ^\circ\mathrm C}
$$

**Verificação local:** a queda de temperatura na caixa de ar é aproximadamente:

$$
T_L-T_R=19,25979-11,74021\approx7,51958\ \mathrm K
$$

Pode verificar-se também $q_{\mathrm{inicial}}R_{a,\mathrm{eq}}\approx7,51958\ \mathrm K$, coerente com **[4]** e **[7]**.

### 🟧 [10] Temperatura a meia distância na caixa de ar — **resposta da alínea b)**

**Fórmula física de referência, `Formulário.pdf`, pág. 2:**

$$
q_{\mathrm{cond}}=kA\frac{\Delta T}{\Delta x}
$$

Para condução unidimensional com $k$ constante, uma mesma taxa de condução ao longo da espessura corresponde a uma variação linear de temperatura. **Na presença de convecção**, esse perfil não decorre automaticamente do formulário. Portanto, **só sob a hipótese adicional (W)** aproximamos a temperatura no plano médio pela média das temperaturas das duas faces do vão:

$$
T_{\mathrm{ar,meio}}=\frac{T_L+T_R}{2}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $T_{\mathrm{ar,meio}}$ | a calcular, °C | 🟧 **[10]**, hipótese **(W)** |
| $T_L$ | $19,25979\ ^\circ\mathrm C$ | 🟧 **[8]** |
| $T_R$ | $11,74021\ ^\circ\mathrm C$ | 🟧 **[9]** |

**Substituição e cálculo:**

$$
T_{\mathrm{ar,meio}}=\frac{19,25979+11,74021}{2}
=\frac{31,00000}{2}
$$

$$
\boxed{[10]\quad T_{\mathrm{ar,meio}}\approx15,5\ ^\circ\mathrm C}
$$

**RESPOSTA — ALÍNEA b), condicionada à hipótese (W):**

$$
\boxed{T_{\mathrm{ar,meio}}\approx15,5\ ^\circ\mathrm C}
$$

**Limitação essencial:** a temperatura espacial exata a meia distância **não é determinada pelos dados do enunciado** quando há circulação convectiva. Os $15,5\ ^\circ\mathrm C$ são a resposta do **modelo simétrico/linear**, não uma previsão exata para qualquer movimento do ar.

---

### Alínea c) — Substituir o ar por um gás que só transfere calor por condução

### 🟧 [11] Taxa de calor desejada após redução de 30%

**Fórmula física de referência, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

O enunciado exige apenas uma **alteração percentual da taxa** **(9)**, mantidas as temperaturas e dimensões sob **(V)**:

$$
q_{\mathrm{novo}}=(1-f)q_{\mathrm{inicial}}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $q_{\mathrm{novo}}$ | a calcular, W | 🟧 **[11]** |
| $f$ | $0,30$ | ✅ **(9)** |
| $q_{\mathrm{inicial}}$ | $422,9765\ \mathrm W$ | 🟧 **[7]** |

**Substituição e cálculo:**

$$
q_{\mathrm{novo}}=(1-0,30)\times422,9765
$$

$$
\boxed{[11]\quad q_{\mathrm{novo}}\approx296,08\ \mathrm W}
$$

### 🟧 [12] Nova resistência térmica total necessária

**Fórmulas originais, `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad;\qquad
R=\frac{\Delta x}{kA}
$$

Relação deduzida para o sistema equivalente, sob **(V)**:

$$
R_{\mathrm{total,novo}}=\frac{\Delta T}{q_{\mathrm{novo}}}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{\mathrm{total,novo}}$ | a calcular, K/W | 🟧 **[12]** |
| $\Delta T$ | $9\ \mathrm K$ | 🟧 **[6]**, sob **(V)** |
| $q_{\mathrm{novo}}$ | $296,0836\ \mathrm W$ | 🟧 **[11]** |

**Substituição e cálculo:**

$$
R_{\mathrm{total,novo}}=\frac{9}{296,0836}
$$

$$
\boxed{[12]\quad R_{\mathrm{total,novo}}\approx0,0303968\ \mathrm{K/W}}
$$

### 🟧 [13] Resistência que o novo gás tem de oferecer

**Fórmulas originais do formulário, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad;\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Pela associação em série deduzida, **as duas placas não mudam** e a nova resistência do vão é apenas a que falta:

$$
R_{\mathrm{gás}}=R_{\mathrm{total,novo}}-2R_v
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $R_{\mathrm{gás}}$ | a calcular, K/W | 🟧 **[13]** |
| $R_{\mathrm{total,novo}}$ | $0,0303968\ \mathrm{K/W}$ | 🟧 **[12]** |
| $R_v$ | $0,00175\ \mathrm{K/W}$ | 🟧 **[1]** |

**Substituição e cálculo:**

$$
R_{\mathrm{gás}}=0,0303968-2(0,00175)
$$

$$
\boxed{[13]\quad R_{\mathrm{gás}}\approx0,0268968\ \mathrm{K/W}}
$$

### 🟧 [14] Condutividade térmica do gás — **resposta da alínea c)**

**Fórmula original, `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
$$

Isolamos a condutividade, pois **o novo gás transmite energia apenas por condução** (**V**):

$$
k_g=\frac{L_a}{R_{\mathrm{gás}}A}
$$

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $k_g$ | a calcular, W/(m·K) | 🟧 **[14]** |
| $L_a$ | $0,020\ \mathrm m$ | ✅ **(3)**, convertido |
| $R_{\mathrm{gás}}$ | $0,0268968\ \mathrm{K/W}$ | 🟧 **[13]** |
| $A$ | $5,0\ \mathrm{m^2}$ | ✅ **(1)** |

**Substituição e cálculo:**

$$
k_g=\frac{0,020}{(0,0268968)(5,0)}
$$

$$
k_g\approx0,148716\ \mathrm{W/(m\cdot K)}
$$

$$
\boxed{[14]\quad k_g\approx0,149\ \mathrm{W/(m\cdot K)}}
$$

**RESPOSTA — ALÍNEA c):**

$$
\boxed{k_g\approx0,149\ \mathrm{W/(m\cdot K)}}
$$

**Porque este resultado é superior ao $k_a=0,025$ do ar?** O novo gás tem de reduzir a transferência **relativamente ao vão inicial que tinha condução + convecção**, e não relativamente à condução isolada do ar. Sob **(Z)**, a condutividade equivalente do vão inicial seria $k_{\mathrm{eq,inicial}}=k_a+hL_a=0,025+10(0,020)=0,225\ \mathrm{W/(m\cdot K)}$. Assim, $0,149<0,225$: o gás novo apresenta menor transferência global mesmo tendo $k_g>k_a$.

---

## 6. VERIFICAÇÃO FÍSICA, UNIDADES E LIMITAÇÕES

### Unidades

**Resistência térmica por condução:**

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}=\mathrm{K/W}
$$

**Resistência térmica por convecção:**

$$
[R_{\mathrm{conv}}]=\frac{1}{\mathrm{W/(m^2\cdot K)}\times\mathrm{m^2}}=\mathrm{K/W}
$$

**Taxa de calor:**

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W
$$

**Condutividade do novo gás:**

$$
[k_g]=\frac{\mathrm m}{\mathrm{(K/W)}\times\mathrm{m^2}}=\mathrm{W/(m\cdot K)}
$$

### Sentidos e coerência

- $20\ ^\circ\mathrm C>11\ ^\circ\mathrm C$: a transferência líquida ocorre da face quente para a fria.
- Sob o modelo: $20>19,260>15,5>11,740>11$, coerente com a direção do calor.
- O novo gás eleva a resistência global de $0,0212778$ para $0,0303968\ \mathrm{K/W}$; por isso, a potência desce de $422,98$ para $296,08\ \mathrm W$.
- A redução é $\left(1-296,08/422,98\right)\times100\%\approx30\%$.

### Limitações assumidas

1. **A espessura de 7 mm por placa** depende de **(X)**.
2. **Condução + convecção como contribuições paralelas** depende de **(Z)** e da interpretação de $h$ como contribuição adicional.
3. **Temperatura a meio do vão:** não existe solução espacial exata com os dados fornecidos. Os $15,5\ ^\circ\mathrm C$ dependem expressamente de **(W)**.
4. Não foram consideradas radiação entre placas, resistências de contacto ou efeitos de borda, por ausência de dados e para manter o modelo pedido.

---

## 7. RESUMO PARA O EXAME

| Pergunta | Síntese |
|---|---|
| **Matéria?** | Condução e convecção; resistência térmica; associação em série e paralelo. |
| **Excertos decisivos?** | «condução e convecção», espessuras, $k_v$, $k_a$, $h$, temperaturas, «redução [...] 30%». |
| **Fórmulas do formulário?** | $q=kA\Delta T/\Delta x$, $R=\Delta x/(kA)$, $q=hA\Delta T$, $R_{\mathrm{conv}}=1/(hA)$. |
| **Hipóteses?** | **(X)** duas placas de 7 mm; **(Y)** regime estacionário; **(Z)** contribuições paralelas no ar; **(W)** perfil linear/simétrico para b); **(V)** gás só com condução para c). |
| **Resposta a)?** | **[5]** $R_{\mathrm{janela}}\approx0,02128\ \mathrm{K/W}$. |
| **Resposta b)?** | **[10]** $T_{\mathrm{ar,meio}}\approx15,5\ ^\circ\mathrm C$ **apenas sob (W)**. |
| **Resposta c)?** | **[14]** $k_g\approx0,149\ \mathrm{W/(m\cdot K)}$. |
| **O que memorizar?** | Em série, resistências somam-se; em paralelo, somam-se **taxas** (ou inversos das resistências); a convecção no ar impede determinar automaticamente uma temperatura exata no meio da caixa. |

**Regra final:** Cada dado foi identificado por ✅ **(n)**, cada hipótese por uma letra e cada resultado foi obtido na ordem 🟧 **[1] → [14]**, sempre a partir das fórmulas do formulário.
