![alt text](image-14.png)
![alt text](image-13.png)
---

## 1. Esboço visual — O que temos, onde está e o que se pede?

O esboço acima representa a configuração em **Y**:

- **Barra de cobre (Cu):** extremidade livre a **80 °C**; o calor segue até à junção.
- **Barra de latão (L):** extremidade livre a **20 °C**; recebe parte do calor que chega à junção.
- **Barra de aço (Ac):** extremidade livre a **20 °C**; recebe a outra parte do calor.
- As três barras têm a **mesma área transversal**, mas **comprimentos e condutividades diferentes**.
- A posição gráfica do latão à esquerda e do aço à direita é **apenas uma escolha de representação**, uma vez que a figura do enunciado não identifica qual dos braços inclinados corresponde a cada material. A escolha não altera os resultados.

**Incógnitas mostradas na imagem:**

| Alínea | O que se pede | Referência de cálculo |
|---|---|---|
| **a)** | Resistência térmica de cada barra: $R_{\mathrm{Cu}}=?$, $R_{\mathrm{L}}=?$, $R_{\mathrm{Ac}}=?$ | **[2]**, **[3]**, **[4]** |
| **b)** | Temperatura da junção: $T_j=?$ | **[8]** |
| **c)** | Taxa de transferência de calor em cada barra: $q_{\mathrm{Cu}}=?$, $q_{\mathrm{L}}=?$, $q_{\mathrm{Ac}}=?$ | **[7]**, **[9]**, **[10]** |

O sentido das setas está **fundamentado nas temperaturas fornecidas**: a energia passa da extremidade quente do cobre para a junção e desta para as duas extremidades frias.

---

## 2. Fundamentação — Provar as fórmulas a partir do enunciado

### 2.1. Excertos literais, dados numerados e consequências

| Excerto literal do enunciado | Significado físico, símbolos e valores | Consequência para a fórmula |
|---|---|---|
| «três barras, uma de cobre, outra de latão e a outra de aço» | Identifica **três objetos distintos**. | **Não basta para escolher uma fórmula**; devemos estudar o que se pede e os restantes dados. |
| «tal como se representa na figura» | O cobre liga-se a uma **junção**, que se divide em dois ramos (latão e aço). | Permite modelar a associação **cobre em série com (latão e aço em paralelo)**, sob as hipóteses indicadas abaixo. |
| «área transversal de cada barra é de 3,50 cm²» | ✅ **(1)** $A_{\mathrm{Cu}}=A_{\mathrm{L}}=A_{\mathrm{Ac}}=3,50\ \mathrm{cm^2}$. | A área aparece na fórmula de resistência térmica $R=\Delta x/(kA)$. Será convertida em **[1]**. |
| «extremo livre da barra de cobre ... 80 °C» | ✅ **(2)** $T_H=80\ ^\circ\mathrm C$. | É a temperatura da extremidade quente. Entra em $\Delta T$ no cálculo da condução. |
| «extremos livres das barras de latão e de aço a 20 °C» | ✅ **(3)** $T_{\mathrm{L},f}=20\ ^\circ\mathrm C$; ✅ **(4)** $T_{\mathrm{Ac},f}=20\ ^\circ\mathrm C$. | As duas barras terminam à **mesma temperatura**. Sob a hipótese de junção isotérmica, terão a mesma diferença de temperatura e constituirão ramos em paralelo. |
| «não existem perdas de calor pelas superfícies laterais das barras» | ✅ **(5)** Não há transferência de calor pelas superfícies laterais. | Num regime estacionário, a taxa que chega à junção pelo cobre terá de sair pelos dois ramos: $q_{\mathrm{Cu}}=q_{\mathrm{L}}+q_{\mathrm{Ac}}$. |
| «cobre tem 15,0 cm» | ✅ **(6)** $L_{\mathrm{Cu}}=15,0\ \mathrm{cm}$. | É a espessura/comprimento de condução na fórmula $R=\Delta x/(kA)$. |
| «latão tem 20,0 cm» | ✅ **(7)** $L_{\mathrm{L}}=20,0\ \mathrm{cm}$. | Entra no cálculo da resistência do latão. |
| «aço tem 25,0 cm» | ✅ **(8)** $L_{\mathrm{Ac}}=25,0\ \mathrm{cm}$. | Entra no cálculo da resistência do aço. |
| «cobre = 401 W/(m·K)» | ✅ **(9)** $k_{\mathrm{Cu}}=401\ \mathrm{W/(m\cdot K)}$. | Entra no cálculo da resistência do cobre. |
| «latão = 109 W/(m·K)» | ✅ **(10)** $k_{\mathrm{L}}=109\ \mathrm{W/(m\cdot K)}$. | Entra no cálculo da resistência do latão. |
| «aço = 14 W/(m·K)» | ✅ **(11)** $k_{\mathrm{Ac}}=14\ \mathrm{W/(m\cdot K)}$. | Entra no cálculo da resistência do aço. |
| «Determine a resistência térmica de cada uma das barras» | Queremos três valores de $R$. | **Este pedido, associado à área (1), comprimentos (6)–(8) e condutividades (9)–(11), justifica $R=\Delta x/(kA)$.** |
| «temperatura do ponto de junção» | Incógnita $T_j$. | Será obtida a partir da **conservação do fluxo térmico na junção**, sob as hipóteses de regime estacionário e contacto ideal. |
| «fluxo de calor que passa em cada barra» | Incógnitas $q_{\mathrm{Cu}}$, $q_{\mathrm{L}}$, $q_{\mathrm{Ac}}$. | A condução térmica justifica $q=kA\Delta T/\Delta x$. Em cada ramo podemos usar a expressão deduzida $q=\Delta T/R$. |

**Atenção à palavra «fluxo»:** a sebenta chama à grandeza $q$ **corrente térmica** ou **taxa de transferência de calor**, em **W**. O *fluxo por unidade de área* teria unidade **W/m²** e é outra grandeza. Aqui vamos calcular $q$ em W, como é usual nos exercícios da sebenta.

### 2.2. Conceitos necessários

**Condução térmica:** a energia passa ao longo de cada barra sólida devido à diferença de temperatura. A condução é apresentada na sebenta **`Aula_10_11_12.pdf`, página 5, diapositivos 17–19**.

**Resistência térmica:** mede a dificuldade à transferência de calor. Um material com maior resistência transporta menos energia por segundo **para a mesma diferença de temperatura**.

**Junção:** é o ponto onde as três barras se encontram. Em **regime estacionário**, se não houver perdas nem acumulação de energia na junção, a potência térmica que entra tem de ser igual à que sai.

**Associação em paralelo:** o latão e o aço partem da mesma junção e chegam a extremidades mantidas à mesma temperatura (20 °C). Sob as hipóteses seguintes, possuem a mesma queda térmica, mas **as taxas de calor são diferentes**. A associação em série/paralelo é explicada na sebenta **`Aula_10_11_12.pdf`, página 7, diapositivos 25 e 26**.

### 2.3. Hipóteses implícitas

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Existe **regime estacionário**: as temperaturas e taxas de calor já não variam com o tempo. | O exercício pede uma única temperatura da junção e taxas de condução, mas não fornece tempos nem propriedades de armazenamento energético. | Para escrever $q_{\mathrm{Cu}}=q_{\mathrm{L}}+q_{\mathrm{Ac}}$. **Não é um facto explicitamente declarado.** |
| **(Y)** | A junção é isotérmica e tem resistência de contacto desprezável. | Não são fornecidos detalhes nem resistências dos contactos entre metais. | Para atribuir uma só temperatura $T_j$ às três barras e associar os ramos. |
| **(Z)** | A condução é aproximadamente unidimensional ao longo de cada barra, com condutividade constante. | São dados os comprimentos, áreas transversais e condutividades constantes. | Para aplicar $q=kA\Delta T/\Delta x$ e $R=\Delta x/(kA)$ a cada barra. |
| **(W)** | As extremidades livres permanecem às temperaturas indicadas. | O problema fornece temperaturas para as extremidades, sem descrever evolução temporal. | Para utilizar 80 °C e 20 °C como condições de fronteira do modelo estacionário. |

**Não é hipótese:** «não existem perdas pelas superfícies laterais» é um **facto explicitamente imposto** pelo enunciado, ✅ **(5)**.

---

## 3. Fórmulas do formulário, unidades SI e mapa das incógnitas

### 3.1. Fórmula da resistência térmica por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** alínea a), área **(1)**, comprimentos **(6)–(8)** e condutividades **(9)–(11)**; hipótese **(Z)**.

**Primeiro: unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica da barra | K/W |
| $\Delta x$ | Comprimento atravessado pelo calor | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área transversal | m² |

**Depois: unidades a utilizar, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $R$ | K/W | K/W | 🟧 **[2]** cobre, **[3]** latão, **[4]** aço — **a calcular**. |
| $\Delta x$ | m | m | ✅ **(6), (7), (8)** — converter cm em m. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(9), (10), (11)**, conforme o material. |
| $A$ | m² | m² | 🟧 **[1]** — converter ✅ **(1)** de cm² para m². |

### 3.2. Fórmula da taxa de transferência de calor por condução

**Fórmula original — `Formulário.pdf`, página 2:**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Justificação:** o enunciado dá temperaturas diferentes nas extremidades **(2)–(4)**, propriedades dos materiais **(6)–(11)** e pede o calor por unidade de tempo na alínea c); hipótese **(Z)**.

**Primeiro: unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W = J/s |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área transversal | m² |
| $\Delta T$ | Diferença de temperatura entre extremidades | K |
| $\Delta x$ | Comprimento da barra | m |

**Depois: unidades a utilizar, valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e referência |
|---|---|---|---|
| $q$ | W | W | 🟧 **[7]** cobre, **[9]** latão, **[10]** aço — **a calcular**. |
| $k$ | W/(m·K) | W/(m·K) | ✅ **(9), (10), (11)**. |
| $A$ | m² | m² | 🟧 **[1]**. |
| $\Delta T$ | K | K | Cobre: $(80-T_j)$ K; latão/aço: $(T_j-20)$ K; $T_j$ é **[8]**, a calcular. |
| $\Delta x$ | m | m | ✅ **(6), (7), (8)** após conversão. |

**Deduções permitidas a partir das duas fórmulas do formulário:**

$$
R=\frac{\Delta x}{kA}
\quad\Longrightarrow\quad
kA=\frac{\Delta x}{R}
$$

$$
q=kA\frac{\Delta T}{\Delta x}
=\frac{\Delta x}{R}\frac{\Delta T}{\Delta x}
$$

Logo:

$$
\boxed{q=\frac{\Delta T}{R}}
\qquad\text{e}\qquad
\boxed{\Delta T=qR}
$$

Não são novas leis físicas; são transformações algébricas das expressões originais.

### 3.3. Como se deduzem as resistências em paralelo e em série?

**Em paralelo**, sob **(X)** e **(Y)**, o latão e o aço têm a mesma diferença de temperatura $\Delta T_{\mathrm{ramos}}=T_j-20$:

$$
q_{\mathrm{L}}=\frac{\Delta T_{\mathrm{ramos}}}{R_{\mathrm{L}}}
\qquad
q_{\mathrm{Ac}}=\frac{\Delta T_{\mathrm{ramos}}}{R_{\mathrm{Ac}}}
$$

Como não há perdas laterais ✅ **(5)** e não há acumulação de energia na junção **(X)**:

$$
q_{\mathrm{Cu}}=q_{\mathrm{L}}+q_{\mathrm{Ac}}
$$

Chamando $R_{\parallel}$ à resistência equivalente dos dois ramos:

$$
\frac{\Delta T_{\mathrm{ramos}}}{R_{\parallel}}
=\frac{\Delta T_{\mathrm{ramos}}}{R_{\mathrm{L}}}
+\frac{\Delta T_{\mathrm{ramos}}}{R_{\mathrm{Ac}}}
$$

Para uma diferença de temperatura diferente de zero, simplificamos:

$$
\boxed{\frac{1}{R_{\parallel}}=\frac{1}{R_{\mathrm{L}}}+\frac{1}{R_{\mathrm{Ac}}}}
$$

**Em série**, a barra de cobre e o conjunto equivalente dos ramos são atravessados pela mesma taxa $q_{\mathrm{Cu}}$; as quedas de temperatura somam-se. Portanto:

$$
\boxed{R_{\mathrm{eq}}=R_{\mathrm{Cu}}+R_{\parallel}}
$$

Estas duas relações resultam das fórmulas originais e do balanço de energia; não foram introduzidas sem demonstração.

---

## 4. Tabelas por objeto e conversões

### 4.1. Dados comuns às três barras

| Grandeza | Símbolo | Dado e referência | Conversão | Valor final |
|---|---|---|---|---|
| Área transversal | $A$ | ✅ **(1)** $3,50\ \mathrm{cm^2}$ | **[1]** converter cm² para m² | A calcular |
| Ausência de perdas laterais | — | ✅ **(5)** | Não há conversão | Condição física do balanço |
| Temperatura da junção | $T_j$ | Não fornecida | **[8]** | A calcular |

### 4.2. Barra de cobre

| Grandeza | Símbolo | Dado e referência | Conversão | Valor final |
|---|---|---|---|---|
| Comprimento | $L_{\mathrm{Cu}}$ | ✅ **(6)** $15,0\ \mathrm{cm}$ | $15,0/100$ | $0,150\ \mathrm m$ |
| Condutividade | $k_{\mathrm{Cu}}$ | ✅ **(9)** | Nenhuma | $401\ \mathrm{W/(m\cdot K)}$ |
| Temperatura na extremidade livre | $T_H$ | ✅ **(2)** | Usar diferença em K | $80\ ^\circ\mathrm C$ |
| Temperatura na junção | $T_j$ | Desconhecida | **[8]** | A calcular |
| Área | $A$ | ✅ **(1)** | **[1]** | A calcular |
| Resistência | $R_{\mathrm{Cu}}$ | Não fornecida | **[2]** | A calcular |
| Taxa de calor | $q_{\mathrm{Cu}}$ | Não fornecida | **[7]** | A calcular |

### 4.3. Barra de latão

| Grandeza | Símbolo | Dado e referência | Conversão | Valor final |
|---|---|---|---|---|
| Comprimento | $L_{\mathrm{L}}$ | ✅ **(7)** $20,0\ \mathrm{cm}$ | $20,0/100$ | $0,200\ \mathrm m$ |
| Condutividade | $k_{\mathrm{L}}$ | ✅ **(10)** | Nenhuma | $109\ \mathrm{W/(m\cdot K)}$ |
| Temperatura na extremidade livre | $T_{\mathrm{L},f}$ | ✅ **(3)** | Usar diferença em K | $20\ ^\circ\mathrm C$ |
| Temperatura na junção | $T_j$ | Desconhecida | **[8]** | A calcular |
| Área | $A$ | ✅ **(1)** | **[1]** | A calcular |
| Resistência | $R_{\mathrm{L}}$ | Não fornecida | **[3]** | A calcular |
| Taxa de calor | $q_{\mathrm{L}}$ | Não fornecida | **[9]** | A calcular |

### 4.4. Barra de aço

| Grandeza | Símbolo | Dado e referência | Conversão | Valor final |
|---|---|---|---|---|
| Comprimento | $L_{\mathrm{Ac}}$ | ✅ **(8)** $25,0\ \mathrm{cm}$ | $25,0/100$ | $0,250\ \mathrm m$ |
| Condutividade | $k_{\mathrm{Ac}}$ | ✅ **(11)** | Nenhuma | $14\ \mathrm{W/(m\cdot K)}$ |
| Temperatura na extremidade livre | $T_{\mathrm{Ac},f}$ | ✅ **(4)** | Usar diferença em K | $20\ ^\circ\mathrm C$ |
| Temperatura na junção | $T_j$ | Desconhecida | **[8]** | A calcular |
| Área | $A$ | ✅ **(1)** | **[1]** | A calcular |
| Resistência | $R_{\mathrm{Ac}}$ | Não fornecida | **[4]** | A calcular |
| Taxa de calor | $q_{\mathrm{Ac}}$ | Não fornecida | **[10]** | A calcular |

---

## 5. Resolução — fórmula original, valores, substituição, cálculo e ligação

### 🟧 [1] — Converter a área comum das barras para m²

**Objetivo:** converter ✅ **(1)** para a unidade SI utilizada em ambas as fórmulas do formulário.

**Fórmula física que vai utilizar a área (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

A operação necessária neste passo é apenas uma conversão de área.

| Símbolo | Valor e origem |
|---|---|
| $A$ | **[1]**, a calcular em m² |
| $A_{\mathrm{inicial}}$ | $3,50\ \mathrm{cm^2}$ — ✅ **(1)** |
| Fator de conversão | $1\ \mathrm{cm}=10^{-2}\ \mathrm m$ — definição de centímetro |

Como a área envolve duas dimensões, o fator é **elevado ao quadrado**:

$$
1\ \mathrm{cm^2}=(10^{-2}\ \mathrm m)^2
=10^{-4}\ \mathrm{m^2}
$$

$$
A=3,50\times10^{-4}\ \mathrm{m^2}
$$

**Resultado [1]:**

$$
\boxed{A=3,50\times10^{-4}\ \mathrm{m^2}}
$$

**Ligação:** a mesma área será utilizada em **[2]**, **[3]** e **[4]**.

### 🟧 [2] — Resistência térmica da barra de cobre

**Objetivo:** calcular a primeira resposta da alínea a).

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{Cu}}$ | **[2]**, a calcular em K/W |
| $\Delta x=L_{\mathrm{Cu}}$ | $0,150\ \mathrm m$ — ✅ **(6)** convertido |
| $k=k_{\mathrm{Cu}}$ | $401\ \mathrm{W/(m\cdot K)}$ — ✅ **(9)** |
| $A$ | $3,50\times10^{-4}\ \mathrm{m^2}$ — **[1]** |

**Substituição com unidades:**

$$
R_{\mathrm{Cu}}=
\frac{0,150\ \mathrm m}
{401\ \mathrm{W/(m\cdot K)}\times3,50\times10^{-4}\ \mathrm{m^2}}
$$

**Cálculos:**

$$
401\times3,50\times10^{-4}=0,14035
$$

$$
R_{\mathrm{Cu}}=\frac{0,150}{0,14035}
$$

**Resultado [2]:**

$$
\boxed{R_{\mathrm{Cu}}=1,06876\ \mathrm{K/W}}
$$

**Ligação:** será usado na resistência equivalente **[6]** e para calcular a temperatura da junção **[8]**.

### 🟧 [3] — Resistência térmica da barra de latão

**Objetivo:** segunda resposta da alínea a).

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{L}}$ | **[3]**, a calcular em K/W |
| $\Delta x=L_{\mathrm{L}}$ | $0,200\ \mathrm m$ — ✅ **(7)** convertido |
| $k=k_{\mathrm{L}}$ | $109\ \mathrm{W/(m\cdot K)}$ — ✅ **(10)** |
| $A$ | $3,50\times10^{-4}\ \mathrm{m^2}$ — **[1]** |

**Substituição:**

$$
R_{\mathrm{L}}=\frac{0,200\ \mathrm m}
{109\ \mathrm{W/(m\cdot K)}\times3,50\times10^{-4}\ \mathrm{m^2}}
$$

**Cálculos:**

$$
109\times3,50\times10^{-4}=0,03815
$$

$$
R_{\mathrm{L}}=\frac{0,200}{0,03815}
$$

**Resultado [3]:**

$$
\boxed{R_{\mathrm{L}}=5,24246\ \mathrm{K/W}}
$$

**Ligação:** este valor entra na associação em paralelo **[5]** e no cálculo da taxa do latão **[9]**.

### 🟧 [4] — Resistência térmica da barra de aço

**Objetivo:** terceira resposta da alínea a).

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{Ac}}$ | **[4]**, a calcular em K/W |
| $\Delta x=L_{\mathrm{Ac}}$ | $0,250\ \mathrm m$ — ✅ **(8)** convertido |
| $k=k_{\mathrm{Ac}}$ | $14\ \mathrm{W/(m\cdot K)}$ — ✅ **(11)** |
| $A$ | $3,50\times10^{-4}\ \mathrm{m^2}$ — **[1]** |

**Substituição:**

$$
R_{\mathrm{Ac}}=\frac{0,250\ \mathrm m}
{14\ \mathrm{W/(m\cdot K)}\times3,50\times10^{-4}\ \mathrm{m^2}}
$$

**Cálculos:**

$$
14\times3,50\times10^{-4}=0,00490
$$

$$
R_{\mathrm{Ac}}=\frac{0,250}{0,00490}
$$

**Resultado [4]:**

$$
\boxed{R_{\mathrm{Ac}}=51,02041\ \mathrm{K/W}}
$$

**Ligação:** este valor entra no paralelo **[5]** e na taxa do aço **[10]**.

#### ✅ Resposta final — alínea a)

| Barra | Resistência térmica |
|---|---:|
| Cobre, **[2]** | **1,069 K/W** |
| Latão, **[3]** | **5,242 K/W** |
| Aço, **[4]** | **51,020 K/W** |

O aço oferece a maior resistência à condução, mas isso **não significa** que receba a maior parte do calor: na associação em paralelo, será precisamente o ramo com **menor taxa de transferência** para a mesma diferença de temperatura.

---

## Alínea b) — Temperatura do ponto de junção

### 🟧 [5] — Resistência equivalente dos ramos de latão e aço

**Objetivo:** substituir os dois ramos que saem da junção por uma resistência equivalente.

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Deduziu-se anteriormente, sob **(X)** e **(Y)**:

$$
\frac{1}{R_{\parallel}}
=\frac{1}{R_{\mathrm{L}}}+\frac{1}{R_{\mathrm{Ac}}}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $R_{\parallel}$ | **[5]**, a calcular em K/W |
| $R_{\mathrm{L}}$ | $5,24246\ \mathrm{K/W}$ — **[3]** |
| $R_{\mathrm{Ac}}$ | $51,02041\ \mathrm{K/W}$ — **[4]** |

Isolamos a incógnita:

$$
R_{\parallel}=
\frac{R_{\mathrm{L}}R_{\mathrm{Ac}}}
{R_{\mathrm{L}}+R_{\mathrm{Ac}}}
$$

**Substituição:**

$$
R_{\parallel}=\frac{5,24246\times51,02041}{5,24246+51,02041}
$$

**Cálculo** (mantendo internamente os valores não arredondados):

$$
\boxed{[5]\quad R_{\parallel}=4,75398\ \mathrm{K/W}}
$$

**Ligação:** esta resistência equivalente fica em série com a barra de cobre.

### 🟧 [6] — Resistência equivalente do sistema completo

**Objetivo:** calcular a resistência que relaciona o extremo quente (80 °C) com as extremidades frias (20 °C).

**Fórmulas originais — `Formulário.pdf`, pág. 2:**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Pela soma em série deduzida, sob **(X)** e **(Y)**:

$$
R_{\mathrm{eq}}=R_{\mathrm{Cu}}+R_{\parallel}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{eq}}$ | **[6]**, a calcular em K/W |
| $R_{\mathrm{Cu}}$ | $1,06876\ \mathrm{K/W}$ — **[2]** |
| $R_{\parallel}$ | $4,75398\ \mathrm{K/W}$ — **[5]** |

**Substituição:**

$$
R_{\mathrm{eq}}=1,06876+4,75398
$$

**Cálculo:**

$$
\boxed{[6]\quad R_{\mathrm{eq}}=5,82274\ \mathrm{K/W}}
$$

**Ligação:** já podemos calcular a taxa de calor que atravessa o cobre.

### 🟧 [7] — Taxa de transferência de calor pelo cobre

**Objetivo:** determinar a taxa total que chega à junção, necessária para obter $T_j$.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

Com $R=\Delta x/(kA)$, já deduzimos:

$$
q=\frac{\Delta T}{R}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{Cu}}$ | **[7]**, a calcular em W |
| $T_H$ | $80\ ^\circ\mathrm C$ — ✅ **(2)** |
| $T_f$ | $20\ ^\circ\mathrm C$ — ✅ **(3)** e **(4)** |
| $\Delta T_{\mathrm{total}}$ | A calcular: $T_H-T_f$ |
| $R_{\mathrm{eq}}$ | $5,82274\ \mathrm{K/W}$ — **[6]** |

**Diferença de temperatura** (valor calculado neste passo):

$$
\Delta T_{\mathrm{total}}=80-20=60\ \mathrm K
$$

Como se trata de uma **diferença de temperatura**, $60\ ^\circ\mathrm C$ de diferença e $60\ \mathrm K$ são numericamente equivalentes.

**Substituição:**

$$
q_{\mathrm{Cu}}=\frac{60\ \mathrm K}{5,82274\ \mathrm{K/W}}
$$

**Cálculo** (sem arredondamento prematuro):

$$
\boxed{[7]\quad q_{\mathrm{Cu}}=10,30443\ \mathrm W}
$$

**Ligação:** a taxa total através do cobre permite calcular a queda de temperatura nesta barra e, portanto, a temperatura da junção.

### 🟧 [8] — Temperatura da junção

**Objetivo:** obter a resposta pedida na alínea b).

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

Usando $R=\Delta x/(kA)$, a expressão já deduzida é:

$$
\Delta T=qR
$$

No cobre, o lado quente está a 80 °C e a outra extremidade está à temperatura desconhecida $T_j$:

$$
80-T_j=q_{\mathrm{Cu}}R_{\mathrm{Cu}}
$$

Isolando a incógnita:

$$
\boxed{T_j=80-q_{\mathrm{Cu}}R_{\mathrm{Cu}}}
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $T_j$ | **[8]**, a calcular em °C |
| $T_H$ | $80\ ^\circ\mathrm C$ — ✅ **(2)** |
| $q_{\mathrm{Cu}}$ | $10,30443\ \mathrm W$ — **[7]** |
| $R_{\mathrm{Cu}}$ | $1,06876\ \mathrm{K/W}$ — **[2]** |

**Substituição:**

$$
T_j=80-(10,30443\times1,06876)
$$

**Cálculo:**

$$
q_{\mathrm{Cu}}R_{\mathrm{Cu}}\approx11,01293\ \mathrm K
$$

$$
T_j=80-11,01293
$$

$$
\boxed{[8]\quad T_j=68,98707\ ^\circ\mathrm C}
$$

#### ✅ Resposta final — alínea b)

$$
\boxed{T_j\approx69,0\ ^\circ\mathrm C}
$$

**Interpretação:** $20 < 68,99 < 80$. A temperatura da junção está entre a temperatura quente do cobre e as temperaturas frias das outras duas barras, como exige o sentido físico da condução.

---

## Alínea c) — Fluxo de calor em cada barra

### 🟧 [9] — Taxa de calor no latão

**Objetivo:** calcular a potência térmica que sai da junção pelo latão.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

Com a resistência já calculada:

$$
q_{\mathrm{L}}=\frac{T_j-T_{\mathrm{L},f}}{R_{\mathrm{L}}}
$$

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{L}}$ | **[9]**, a calcular em W |
| $T_j$ | $68,98707\ ^\circ\mathrm C$ — **[8]** |
| $T_{\mathrm{L},f}$ | $20\ ^\circ\mathrm C$ — ✅ **(3)** |
| $\Delta T_{\mathrm{L}}$ | $(68,98707-20)\ \mathrm K$ — deduzido dos dois valores anteriores |
| $R_{\mathrm{L}}$ | $5,24246\ \mathrm{K/W}$ — **[3]** |

**Substituição:**

$$
q_{\mathrm{L}}=\frac{68,98707-20}{5,24246}
$$

**Cálculo:**

$$
\boxed{[9]\quad q_{\mathrm{L}}=9,34428\ \mathrm W}
$$

**Ligação:** falta calcular o calor que sai pelo segundo ramo, de aço, e conferir a soma.

### 🟧 [10] — Taxa de calor no aço

**Objetivo:** calcular a potência térmica que sai da junção pelo aço.

**Fórmula original — `Formulário.pdf`, pág. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

A expressão deduzida é:

$$
q_{\mathrm{Ac}}=\frac{T_j-T_{\mathrm{Ac},f}}{R_{\mathrm{Ac}}}
$$

| Símbolo | Valor e origem |
|---|---|
| $q_{\mathrm{Ac}}$ | **[10]**, a calcular em W |
| $T_j$ | $68,98707\ ^\circ\mathrm C$ — **[8]** |
| $T_{\mathrm{Ac},f}$ | $20\ ^\circ\mathrm C$ — ✅ **(4)** |
| $\Delta T_{\mathrm{Ac}}$ | $(68,98707-20)\ \mathrm K$ — deduzido dos dois valores anteriores |
| $R_{\mathrm{Ac}}$ | $51,02041\ \mathrm{K/W}$ — **[4]** |

**Substituição:**

$$
q_{\mathrm{Ac}}=\frac{68,98707-20}{51,02041}
$$

**Cálculo:**

$$
\boxed{[10]\quad q_{\mathrm{Ac}}=0,96015\ \mathrm W}
$$

#### ✅ Resposta final — alínea c)

| Barra | Taxa de transferência de calor | Sentido físico |
|---|---:|---|
| **Cobre**, **[7]** | **10,304 W** | Da extremidade a 80 °C para a junção |
| **Latão**, **[9]** | **9,344 W** | Da junção para a extremidade a 20 °C |
| **Aço**, **[10]** | **0,960 W** | Da junção para a extremidade a 20 °C |

---

## 6. Verificação e interpretação

### 6.1. Verificação dimensional

Da fórmula original:

$$
R=\frac{\Delta x}{kA}
$$

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}
=\boxed{\mathrm{K/W}}
$$

Da fórmula deduzida $q=\Delta T/R$:

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\boxed{\mathrm W}
$$

As unidades estão corretas.

### 6.2. Verificação da conservação da energia na junção

Sob a hipótese **(X)** e sem perdas laterais, ✅ **(5)**:

$$
q_{\mathrm{Cu}}\stackrel{?}{=}q_{\mathrm{L}}+q_{\mathrm{Ac}}
$$

Substituindo os valores calculados:

$$
10,30443\ \mathrm W
\stackrel{?}{=}9,34428\ \mathrm W+0,96015\ \mathrm W
$$

$$
\boxed{10,30443\ \mathrm W=10,30443\ \mathrm W}
$$

A igualdade confirma que **o calor que chega pelo cobre sai integralmente pelos outros dois ramos**.

### 6.3. Verificação das temperaturas

$$
80\ ^\circ\mathrm C>68,99\ ^\circ\mathrm C>20\ ^\circ\mathrm C
$$

Isto confirma os sentidos das setas na imagem: do quente para o frio.

### 6.4. Porque o aço transporta muito menos calor?

O latão e o aço têm **a mesma diferença de temperatura** entre a junção e as extremidades frias, mas resistências muito diferentes:

$$
R_{\mathrm{L}}\approx5,24\ \mathrm{K/W},
\qquad
R_{\mathrm{Ac}}\approx51,02\ \mathrm{K/W}
$$

Por $q=\Delta T/R$, para a mesma $\Delta T$, **quanto maior a resistência, menor a taxa de calor**. Por isso o ramo de aço transporta apenas cerca de $0,96\ \mathrm W$.

### 6.5. Limitação do resultado

O enunciado **não declara expressamente o regime estacionário** nem fornece resistências de contacto na junção. Os resultados são os do modelo usual de condução estacionária com junção ideal, identificados pelas hipóteses **(X)** e **(Y)**. Sem essas condições, não seria possível determinar a temperatura da junção apenas com estes dados.

---

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Condução térmica e junção de três barras; um ramo em série com dois ramos em paralelo. |
| **Porquê estas fórmulas?** | O pedido de resistências, associado à área, comprimento e condutividade, justifica $R=\Delta x/(kA)$; as temperaturas e o pedido de fluxos justificam $q=kA\Delta T/\Delta x$. |
| **Hipóteses?** | **(X)** estacionariedade; **(Y)** junção isotérmica sem resistência de contacto; **(Z)** condução unidimensional; **(W)** extremidades mantidas a 80 °C e 20 °C. |
| **Alínea a)?** | $R_{\mathrm{Cu}}\approx1,069\ \mathrm{K/W}$; $R_{\mathrm{L}}\approx5,242\ \mathrm{K/W}$; $R_{\mathrm{Ac}}\approx51,020\ \mathrm{K/W}$. |
| **Alínea b)?** | $T_j\approx69,0\ ^\circ\mathrm C$. |
| **Alínea c)?** | $q_{\mathrm{Cu}}\approx10,304\ \mathrm W$; $q_{\mathrm{L}}\approx9,344\ \mathrm W$; $q_{\mathrm{Ac}}\approx0,960\ \mathrm W$. |
| **O que memorizar?** | Numa junção estacionária sem perdas, **a potência térmica que entra é igual à soma das potências que saem**. Os ramos em paralelo têm a mesma temperatura na junção e nas extremidades frias. |

### Fontes utilizadas

- **`Formulário.pdf`, página 2:** condução térmica $q=kA\Delta T/\Delta x$ e resistência térmica $R=\Delta x/(kA)$.
- **`Aula_10_11_12.pdf`, página 5, diapositivos 17–19:** condução térmica, área, espessura, condutividade e fluxo de calor.
- **`Aula_10_11_12.pdf`, página 7, diapositivos 25–26:** resistência térmica e analogia elétrica em série/paralelo.

**Regra central aplicada:** nenhuma fórmula sem justificação no enunciado; nenhum resultado sem cálculo e referência; nenhuma hipótese tratada como facto.
