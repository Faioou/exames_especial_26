![alt text](image-12.png)
![alt text](image-11.png)

---

## 1. Esboço visual — O que temos? Onde? O que procuramos?

A imagem apresenta, da **esquerda (exterior frio)** para a **direita (interior quente)**:

1. **Isolante novo**, no exterior: condutividade `0,036 W/(m·K)` e espessura desconhecida.
2. **Parede original**, junto ao interior: condutividade `0,8 W/(m·K)` e espessura `20 cm`.
3. Temperatura junto à face exterior: `−7,5 °C`; junto à face interior: `22,5 °C`.
4. Calor a deslocar-se **do interior para o exterior**, porque `22,5 °C > −7,5 °C`.

**Incógnitas representadas no esboço:**

- **a)** espessura do isolante: $\Delta x_i=?$ **[3]**;
- **b)** taxa total de calor através da parede: $q=?$ **[8]**;
- **c)** temperatura da interface parede/isolante: $T_{p-i}=?$ **[9]**, e energia transferida em um dia: $\Delta Q=?$ **[11]**.

---

## 2. Fundamentação física — O enunciado prova por que razão escolhemos as fórmulas

### 2.1. Excertos literais, símbolos, dados e consequências

| Excerto literal do enunciado | Significado físico, símbolo e dado | Consequência para a fórmula |
|---|---|---|
| «parede exterior [...] espessura inicial de 20 cm» | ✅ **(1)** Espessura da parede original: $\Delta x_p=20\ \mathrm{cm}$. | Como a espessura é fornecida, entra em $R=\Delta x/(kA)$. |
| «condutividade térmica de 0,8 W/(m °C)» | ✅ **(2)** Condutividade da parede original: $k_p=0,8\ \mathrm{W/(m\cdot K)}$. | Permite calcular a resistência térmica da parede original juntamente com **(1)** e a área. |
| «aumentar a resistência térmica da parede em 30 %» | ✅ **(3)** Aumento relativo: $30\%=0,30$. | **Este pedido** justifica calcular a resistência inicial e impor $R_{\mathrm{novo}}=1,30R_p$. Não basta saber que existem dois materiais. |
| «material isolante de condutividade térmica 0,036 W/(m °C)» | ✅ **(4)** $k_i=0,036\ \mathrm{W/(m\cdot K)}$. | Com o aumento de **(3)**, permite isolar a espessura desconhecida do isolante. |
| «aplicar à parede no exterior» | O isolante fica do lado exterior da parede original. | Determina a ordem das camadas, necessária ao cálculo da temperatura na interface. |
| «no interior e exterior [...] 22,5 °C e −7,5 °C, respetivamente» | ✅ **(5)** $T_{\mathrm{int}}=22,5\ ^\circ\mathrm C$; ✅ **(6)** $T_{\mathrm{ext}}=-7,5\ ^\circ\mathrm C$. | A diferença de temperatura permite calcular a taxa de condução e o seu sentido. |
| «admitindo um regime estacionário» | ✅ **(7)** Regime estacionário é **condição explícita**. | Autoriza, com as hipóteses de modelo abaixo, igualar as taxas que atravessam as camadas e somar resistências em série. |
| «admitindo que a área da parede são 20 m²» | ✅ **(8)** $A=20\ \mathrm{m^2}$, fornecido na alínea b). | Entra no cálculo das resistências reais da parede e da taxa total de calor. **Não é necessário na alínea a)**. |
| «temperatura na zona da junção dos dois materiais» | Incógnita $T_{p-i}$ **[9]**. | Usaremos a queda de temperatura numa das camadas, por $\Delta T=qR$. |
| «que quantidade de calor passaria [...] num dia» | ✅ **(9)** Intervalo pedido: $\Delta t=1\ \mathrm{dia}$. | Justifica utilizar $q=\Delta Q/\Delta t$ e converter um dia em segundos. |

**Distinção importante:** O enunciado fala em aumentar a resistência térmica **em 30%**, não em «aumentar a espessura em 30%». A espessura necessária depende também das **duas condutividades**.

### 2.2. Conceitos novos

- **Resistência térmica:** dificuldade oferecida por uma camada à passagem de calor; aumenta com a espessura e diminui com a condutividade e com a área.
- **Camadas em série:** o calor atravessa sucessivamente a parede original e o isolante; sob regime estacionário, sem perdas laterais, a **mesma potência térmica** atravessa as duas camadas.
- **Regime estacionário:** as temperaturas em cada ponto mantêm-se constantes ao longo do tempo, embora o calor continue a atravessar a parede.
- **Temperatura de interface:** temperatura na superfície comum entre parede original e isolante; é diferente das temperaturas das faces exteriores.

### 2.3. Hipóteses implícitas

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Condução aproximadamente unidimensional e perpendicular à parede, com a mesma área atravessada pelas duas camadas. | O problema fornece espessuras, condutividades e uma área única. | Aplicar a fórmula da resistência plana e somar as resistências. |
| **(Y)** | Contacto térmico ideal entre parede e isolante; resistências superficiais e perdas laterais desprezáveis. | Não foram fornecidos dados sobre contactos ou convecção nas superfícies. | Representar o sistema somente pelas duas resistências de condução. |
| **(Z)** | Condutividades constantes e temperatura uniforme em cada interface. | É dado um único valor de $k$ por material. | Aplicar as fórmulas diretamente e calcular uma só temperatura de interface. |

**Atenção:** O regime estacionário **(7)** e a posição exterior do isolamento são dados explícitos, não hipóteses inventadas.

**Fundamentação nas sebentas:** `Aula_10_11_12.pdf`, **página 5, diapositivos 17–18**, para condução e os fatores que afetam a transferência; **página 7, diapositivos 25–27**, para resistência térmica e associação em série. A escolha das fórmulas acima decorre dos **excertos do enunciado**, e não apenas da existência de uma parede.

---

## 3. Fórmulas do `Formulário.pdf`, unidades SI e mapa das incógnitas

### 3.1. Fórmula 1 — Resistência térmica por condução

**Fórmula original (`Formulário.pdf`, página 2):**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Porque a escolhemos?** Pela expressão «aumentar a resistência térmica» e pelos dados **(1)**, **(2)**, **(3)** e **(4)**. Exige **(X)**, **(Y)** e **(Z)** no modelo adotado.

**Primeiro — Unidades SI**

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $R$ | resistência térmica | `K/W` |
| $\Delta x$ | espessura | `m` |
| $k$ | condutividade térmica | `W/(m·K)` |
| $A$ | área perpendicular à passagem de calor | `m²` |

**Depois — Unidades escolhidas, valores e referências**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R$ | `K/W` | Na alínea a), a área é desconhecida e será cancelada. Na b), resistências **[4]**, **[5]** e **[6]** — a calcular. |
| $\Delta x_p$ | `m` | `0,20 m`, dado **(1)** convertido. |
| $\Delta x_i$ | `m` | 🟧 **[3]** — a calcular. |
| $k_p$ | `W/(m·K)` | `0,8`, dado **(2)**. |
| $k_i$ | `W/(m·K)` | `0,036`, dado **(4)**. |
| $A$ | `m²` | **a)** valor não fornecido, mas cancelável; **b–c)** `20 m²`, dado **(8)**. |

**Convenção útil para a alínea a):** Da fórmula original, multiplicamos ambos os membros por $A$:

$$
RA=\frac{\Delta x}{k}
$$

Chamaremos $\mathcal R=RA$ à **resistência térmica referida à área** (unidade `m²·K/W`). Esta expressão é apenas uma **transformação algébrica** da fórmula do formulário e evita inventar uma área na alínea a).

### 3.2. Fórmula 2 — Taxa de calor por condução

**Fórmula original (`Formulário.pdf`, página 2):**

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Porque a escolhemos?** A alínea b) pede o fluxo em regime estacionário **(7)**, e o enunciado fornece temperaturas **(5)–(6)**, espessuras e condutividades. Usamos **(X)**, **(Y)** e **(Z)**.

**Primeiro — Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | taxa de transferência de calor | `W = J/s` |
| $k$ | condutividade térmica | `W/(m·K)` |
| $A$ | área | `m²` |
| $\Delta T$ | diferença de temperatura | `K` |
| $\Delta x$ | espessura | `m` |

**Depois — Unidades e valores**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | `W` | 🟧 **[8]** — incógnita da alínea b). |
| $k$ | `W/(m·K)` | ✅ **(2)** ou **(4)**, conforme a camada. |
| $A$ | `m²` | ✅ **(8)**, `20 m²`. |
| $\Delta T$ | `K` | 🟧 **[7]** para a parede total; para cada camada, a calcular por $qR$. |
| $\Delta x$ | `m` | ✅ **(1)** convertido, ou 🟧 **[3]**. |

**Dedução da relação com a resistência:** Das duas fórmulas originais,

$$
R=\frac{\Delta x}{kA}
\quad\Longrightarrow\quad
kA=\frac{\Delta x}{R}
$$

Substituindo em $q=kA\Delta T/\Delta x$:

$$
q=\frac{\Delta x}{R}\frac{\Delta T}{\Delta x}
=\frac{\Delta T}{R}
$$

Logo, são **formas deduzidas**, não novas fórmulas físicas:

$$
\boxed{q=\frac{\Delta T}{R}}
\qquad\text{e}\qquad
\boxed{\Delta T=qR}
$$

**Dedução da associação em série:** Sob regime estacionário **(7)** e **(X)–(Z)**, a mesma taxa $q$ atravessa as duas camadas e as quedas de temperatura somam-se:

$$
\Delta T_{\mathrm{total}}=qR_p+qR_i
=q(R_p+R_i)
$$

Portanto:

$$
\boxed{R_{\mathrm{eq}}=R_p+R_i}
$$

### 3.3. Fórmula 3 — Energia transferida durante um intervalo

**Fórmula original (`Formulário.pdf`, página 2):**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Porque a escolhemos?** A alínea c) pede a **quantidade de calor** que atravessa a parede «num dia», dado **(9)**.

**Primeiro — Unidades SI**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | taxa de transferência de calor | `W = J/s` |
| $\Delta Q$ | energia transferida | `J` |
| $\Delta t$ | intervalo de tempo | `s` |

**Depois — Unidades e valores**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | `W` | 🟧 **[8]** — a calcular primeiro. |
| $\Delta Q$ | `J` | 🟧 **[11]** — incógnita final da alínea c). |
| $\Delta t$ | `s` | 🟧 **[10]** — converter **(9)**, um dia. |

Da fórmula original, isolando a energia:

$$
\boxed{\Delta Q=q\Delta t}
$$

---

## 4. Tabelas por objeto — dados e conversões antes dos valores derivados

### 4.1. Parede original (material existente)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_p$ | `20 cm` — **(1)** | `20/100` | `0,20 m` |
| Condutividade | $k_p$ | `0,8 W/(m·K)` — **(2)** | Nenhuma | `0,8 W/(m·K)` |
| Resistência referida à área | $\mathcal R_p$ | Não fornecida | 🟧 **[1]** | A calcular |
| Área real | $A$ | `20 m²` — **(8)**, apenas na b) | Nenhuma | `20 m²` |
| Resistência da parede, para 20 m² | $R_p$ | Não fornecida | 🟧 **[4]** | A calcular |

### 4.2. Isolante aplicado no exterior

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Condutividade | $k_i$ | `0,036 W/(m·K)` — **(4)** | Nenhuma | `0,036 W/(m·K)` |
| Aumento de resistência | `30%` | **(3)** | `30/100` | `0,30` |
| Resistência adicional referida à área | $\mathcal R_i$ | Não fornecida | 🟧 **[2]** | A calcular |
| Espessura | $\Delta x_i$ | Incógnita da alínea a) | 🟧 **[3]** | A calcular |
| Resistência para 20 m² | $R_i$ | Não fornecida | 🟧 **[5]** | A calcular |

### 4.3. Conjunto das duas camadas (parede reconstruída)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Temperatura interior | $T_{\mathrm{int}}$ | `22,5 °C` — **(5)** | Sem conversão para diferença | `22,5 °C` |
| Temperatura exterior | $T_{\mathrm{ext}}$ | `−7,5 °C` — **(6)** | Sem conversão para diferença | `−7,5 °C` |
| Área | $A$ | `20 m²` — **(8)** | Nenhuma | `20 m²` |
| Resistência total | $R_{\mathrm{eq}}$ | Não fornecida | 🟧 **[6]** | A calcular |
| Diferença de temperatura | $\Delta T$ | Não fornecida | 🟧 **[7]** | A calcular |
| Taxa de calor | $q$ | Não fornecida | 🟧 **[8]** | A calcular |
| Temperatura da interface | $T_{p-i}$ | Não fornecida | 🟧 **[9]** | A calcular |
| Intervalo | $\Delta t$ | `1 dia` — **(9)** | 🟧 **[10]** | A calcular |
| Energia transferida | $\Delta Q$ | Não fornecida | 🟧 **[11]** | A calcular |

---

## 5. Resolução — cada cálculo começa pela fórmula e mostra a origem de todos os valores

## Alínea a) — Espessura necessária do isolante

### 🟧 [1] — Resistência térmica da parede original referida à área

**Objetivo:** conhecer a resistência original sem precisar de inventar uma área, ainda não fornecida nesta alínea.

**Fórmula original (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

Multiplicamos por $A$, obtendo a transformação algébrica $\mathcal R=RA=\Delta x/k$.

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\mathcal R_p$ | `m²·K/W` | 🟧 **[1]** — a calcular |
| $\Delta x_p$ | `m` | `0,20` — **(1)** convertido |
| $k_p$ | `W/(m·K)` | `0,8` — **(2)** |

**Substituição:**

$$
\mathcal R_p=\frac{0,20\ \mathrm m}{0,8\ \mathrm{W/(m\cdot K)}}
$$

**Cálculo e resultado:**

$$
\boxed{[1]\quad\mathcal R_p=0,25\ \mathrm{m^2\cdot K/W}}
$$

**Próximo passo:** o enunciado exige aumentar esta resistência em 30%.

### 🟧 [2] — Resistência adicional que o isolante tem de proporcionar

**Objetivo:** transformar «aumentar em 30%» numa resistência adicional.

**Fórmula física de origem (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

Pela soma em série anteriormente deduzida e pelo pedido **(3)**:

$$
R_{\mathrm{novo}}=R_p+R_i=1,30R_p
$$

Logo:

$$
R_i=(1,30-1)R_p=0,30R_p
$$

Como a área é a mesma nas duas camadas **(X)**, também $\mathcal R_i=0,30\mathcal R_p$.

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\mathcal R_i$ | `m²·K/W` | 🟧 **[2]** — a calcular |
| Percentagem | sem unidade | `0,30` — **(3)** |
| $\mathcal R_p$ | `m²·K/W` | `0,25` — **[1]** |

**Substituição:**

$$
\mathcal R_i=0,30\times0,25\ \mathrm{m^2\cdot K/W}
$$

**Resultado:**

$$
\boxed{[2]\quad\mathcal R_i=0,075\ \mathrm{m^2\cdot K/W}}
$$

**Próximo passo:** relacionar a resistência adicional com a condutividade do isolante **(4)** para obter a espessura.

### 🟧 [3] — Espessura do isolante (resposta da alínea a)

**Objetivo:** descobrir a espessura $\Delta x_i$.

**Fórmula original (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

Da transformação $\mathcal R_i=\Delta x_i/k_i$, isolamos:

$$
\Delta x_i=k_i\mathcal R_i
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta x_i$ | `m` | 🟧 **[3]** — a calcular |
| $k_i$ | `W/(m·K)` | `0,036` — **(4)** |
| $\mathcal R_i$ | `m²·K/W` | `0,075` — **[2]** |

**Substituição:**

$$
\Delta x_i=0,036\ \frac{\mathrm W}{\mathrm{m\cdot K}}\times0,075\ \frac{\mathrm{m^2\cdot K}}{\mathrm W}
$$

**Cálculo:**

$$
\Delta x_i=0,00270\ \mathrm m
$$

Conversão para milímetros:

$$
0,00270\ \mathrm m\times1000\ \frac{\mathrm{mm}}{\mathrm m}=2,70\ \mathrm{mm}
$$

**Resposta da alínea a):**

$$
\boxed{[3]\quad\Delta x_i=2,7\ \mathrm{mm}=0,27\ \mathrm{cm}}
$$

**Interpretação:** a espessura do isolamento **não aumenta 30% em relação aos 20 cm**. Basta uma camada relativamente fina porque o isolante tem condutividade muito menor do que a parede original.

---

## Alínea b) — Taxa de calor que atravessa a parede, em regime estacionário

Agora podemos usar a área ✅ **(8)**: $A=20\ \mathrm{m^2}$.

### 🟧 [4] — Resistência real da parede original para 20 m²

**Fórmula original (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_p$ | `K/W` | 🟧 **[4]** — a calcular |
| $\Delta x_p$ | `m` | `0,20` — **(1)** |
| $k_p$ | `W/(m·K)` | `0,8` — **(2)** |
| $A$ | `m²` | `20` — **(8)** |

**Substituição e cálculo:**

$$
R_p=\frac{0,20}{0,8\times20}=\frac{0,20}{16}
$$

$$
\boxed{[4]\quad R_p=0,01250\ \mathrm{K/W}}
$$

### 🟧 [5] — Resistência real do isolante para 20 m²

**Fórmula original (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_i$ | `K/W` | 🟧 **[5]** — a calcular |
| $\Delta x_i$ | `m` | `0,00270` — **[3]** |
| $k_i$ | `W/(m·K)` | `0,036` — **(4)** |
| $A$ | `m²` | `20` — **(8)** |

**Substituição e cálculo:**

$$
R_i=\frac{0,00270}{0,036\times20}=\frac{0,00270}{0,72}
$$

$$
\boxed{[5]\quad R_i=0,00375\ \mathrm{K/W}}
$$

### 🟧 [6] — Resistência equivalente das duas camadas

**Fórmulas originais (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

A relação de série, **deduzida na secção 3** e válida sob **(X)–(Z)** e regime estacionário **(7)**, é:

$$
R_{\mathrm{eq}}=R_p+R_i
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R_{\mathrm{eq}}$ | `K/W` | 🟧 **[6]** — a calcular |
| $R_p$ | `K/W` | `0,01250` — **[4]** |
| $R_i$ | `K/W` | `0,00375` — **[5]** |

**Substituição e cálculo:**

$$
R_{\mathrm{eq}}=0,01250+0,00375
$$

$$
\boxed{[6]\quad R_{\mathrm{eq}}=0,01625\ \mathrm{K/W}}
$$

**Verificação dos 30% da alínea a):**

$$
\frac{R_i}{R_p}=\frac{0,00375}{0,01250}=0,30=30\%
$$

### 🟧 [7] — Diferença de temperatura entre as faces

**Objetivo:** determinar o valor de $\Delta T$ a usar na lei da condução.

**Fórmula original de referência (`Formulário.pdf`, pág. 2):**

$$
q=kA\frac{\Delta T}{\Delta x}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta T$ | `K` | 🟧 **[7]** — a calcular |
| $T_{\mathrm{int}}$ | `°C` | `22,5` — **(5)** |
| $T_{\mathrm{ext}}$ | `°C` | `−7,5` — **(6)** |

**Substituição e cálculo:**

$$
\Delta T=T_{\mathrm{int}}-T_{\mathrm{ext}}=22,5-(-7,5)
$$

$$
\boxed{[7]\quad\Delta T=30,0\ \mathrm K}
$$

**Nota:** uma diferença de `30 °C` corresponde numericamente a `30 K`. Não devemos confundir este cálculo de diferença com uma conversão de temperatura absoluta.

### 🟧 [8] — Taxa total de transferência de calor (resposta da alínea b)

**Objetivo:** calcular a energia que atravessa os $20\ \mathrm{m^2}$ de parede por segundo.

**Fórmulas originais (`Formulário.pdf`, pág. 2):**

$$
R=\frac{\Delta x}{kA}
\qquad\text{e}\qquad
q=kA\frac{\Delta T}{\Delta x}
$$

Relação deduzida:

$$
q=\frac{\Delta T}{R_{\mathrm{eq}}}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q$ | `W` | 🟧 **[8]** — a calcular |
| $\Delta T$ | `K` | `30,0` — **[7]** |
| $R_{\mathrm{eq}}$ | `K/W` | `0,01625` — **[6]** |

**Substituição com unidades:**

$$
q=\frac{30,0\ \mathrm K}{0,01625\ \mathrm{K/W}}
$$

**Cálculo:**

$$
q=1846,153846\ldots\ \mathrm W
$$

**Resposta da alínea b):**

$$
\boxed{[8]\quad q\approx1,85\times10^3\ \mathrm W=1,85\ \mathrm{kW}}
$$

O calor passa **do interior a 22,5 °C para o exterior a −7,5 °C**. O sinal positivo é a **magnitude** da taxa nesse sentido, representado pela seta no esboço.

---

## Alínea c) — Temperatura da interface e energia transferida num dia

### 🟧 [9] — Temperatura na interface parede original/isolante

**Objetivo:** obter a temperatura da junção entre a parede original e o isolamento colocado no exterior.

**Fórmulas originais (`Formulário.pdf`, pág. 2):**

$$
q=kA\frac{\Delta T}{\Delta x}
\qquad\text{e}\qquad
R=\frac{\Delta x}{kA}
$$

Da secção 3, $\Delta T=qR$. O calor sai do interior, atravessando **primeiro a parede original**:

$$
T_{\mathrm{int}}-T_{p-i}=qR_p
$$

Isolando:

$$
\boxed{T_{p-i}=T_{\mathrm{int}}-qR_p}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $T_{p-i}$ | `°C` | 🟧 **[9]** — a calcular |
| $T_{\mathrm{int}}$ | `°C` | `22,5` — **(5)** |
| $q$ | `W` | `1846,153846...` — **[8]** |
| $R_p$ | `K/W` | `0,01250` — **[4]** |

**Substituição:**

$$
T_{p-i}=22,5-(1846,153846\ldots\times0,01250)
$$

**Cálculos:**

$$
qR_p=23,076923\ldots\ \mathrm K
$$

$$
T_{p-i}=22,5-23,076923\ldots
$$

**Primeira resposta da alínea c):**

$$
\boxed{[9]\quad T_{p-i}\approx-0,58\ ^\circ\mathrm C}
$$

**Verificação pela face exterior:**

$$
T_{p-i}=T_{\mathrm{ext}}+qR_i
$$

$$
T_{p-i}=-7,5+(1846,153846\ldots\times0,00375)
=-0,576923\ldots\ ^\circ\mathrm C
$$

As duas abordagens dão o mesmo resultado. A temperatura na interface está entre as temperaturas das faces, como deve acontecer neste modelo.

### 🟧 [10] — Converter um dia em segundos

**Objetivo:** preparar a unidade de tempo exigida pela fórmula $q=\Delta Q/\Delta t$.

**Fórmula original de destino (`Formulário.pdf`, pág. 2):**

$$
q=\frac{\Delta Q}{\Delta t}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta t$ | `s` | 🟧 **[10]** — a calcular |
| Intervalo pedido | `dia` | `1 dia` — **(9)** |
| Conversão | — | `1 dia = 24 h`, `1 h = 3600 s` |

**Substituição e cálculo:**

$$
\Delta t=1\ \mathrm{dia}\times\frac{24\ \mathrm h}{1\ \mathrm{dia}}\times\frac{3600\ \mathrm s}{1\ \mathrm h}
$$

$$
\boxed{[10]\quad\Delta t=86400\ \mathrm s}
$$

### 🟧 [11] — Quantidade de calor que atravessa a parede num dia

**Objetivo:** determinar a energia transferida ao longo de 24 horas.

**Fórmula original (`Formulário.pdf`, pág. 2):**

$$
q=\frac{\Delta Q}{\Delta t}
$$

Isolando a energia:

$$
\boxed{\Delta Q=q\Delta t}
$$

**Valores e origem**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta Q$ | `J` | 🟧 **[11]** — a calcular |
| $q$ | `W = J/s` | `1846,153846...` — **[8]** |
| $\Delta t$ | `s` | `86400` — **[10]** |

**Substituição com unidades:**

$$
\Delta Q=1846,153846\ldots\ \frac{\mathrm J}{\mathrm s}\times86400\ \mathrm s
$$

**Cálculo:**

$$
\Delta Q=159507692,3\ldots\ \mathrm J
$$

**Segunda resposta da alínea c):**

$$
\boxed{[11]\quad\Delta Q\approx1,60\times10^8\ \mathrm J}
$$

Isto corresponde aproximadamente a **159,5 MJ** de energia transferida em um dia.

---

## 6. Verificação final e interpretação física

### 6.1. Verificar unidades

**Resistência térmica:**

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}=\mathrm{K/W}
$$

**Taxa de calor:**

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W
$$

**Queda de temperatura:**

$$
[\Delta T]=\mathrm W\times\mathrm{K/W}=\mathrm K
$$

**Energia transferida:**

$$
[\Delta Q]=\mathrm{J/s}\times\mathrm s=\mathrm J
$$

### 6.2. Verificar as quedas de temperatura

| Camada | Cálculo com valores não arredondados | Queda de temperatura |
|---|---|---|
| Parede original | $qR_p$ | $23,076923\ldots\ \mathrm K$ |
| Isolante | $qR_i$ | $6,923077\ldots\ \mathrm K$ |
| **Total** | $q(R_p+R_i)$ | **$30,0\ \mathrm K$** |

A soma reproduz exatamente $22,5-(-7,5)=30,0\ \mathrm K$.

### 6.3. O que significam os resultados?

1. **2,7 mm de isolamento** bastam para aumentar em **30%** a resistência à condução da parede original, **no modelo idealizado dado**. É diferente de exigir um isolamento suficiente para cumprir normas atuais de desempenho térmico.
2. **1,85 kW** é a taxa total de energia que atravessa os **20 m²** de parede nas condições da alínea b).
3. A interface está perto de **−0,58 °C** porque, apesar do isolamento exterior, o aumento de resistência pedido é apenas de 30%.
4. Num dia, a transferência total é de aproximadamente **$1,60\times10^8$ J**. Isto é uma energia, não uma potência.

**Limitação do modelo:** Os cálculos não incluem resistências superficiais de convecção, pontes térmicas, humidade nem outras camadas. Estas exclusões são hipóteses de modelação, não factos físicos acerca do edifício.

---

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Condução térmica; resistência térmica em série; taxa de transferência de calor; energia num intervalo de tempo. |
| **Porque escolhi estas fórmulas?** | «Resistência [...] 30%» e dados de espessura/condutividade justificam $R=\Delta x/(kA)$; temperaturas justificam $q=kA\Delta T/\Delta x$; «num dia» justifica $q=\Delta Q/\Delta t$. |
| **Hipóteses?** | **(X)** condução unidimensional, **(Y)** contacto ideal e ausência de outras resistências, **(Z)** condutividades constantes. O regime estacionário é **dado explícito (7)**. |
| **Alínea a)** | **[3]** $\Delta x_i=2,7\ \mathrm{mm}$. |
| **Alínea b)** | **[8]** $q\approx1,85\times10^3\ \mathrm W$. |
| **Alínea c) — temperatura** | **[9]** $T_{p-i}\approx-0,58\ ^\circ\mathrm C$. |
| **Alínea c) — energia** | **[11]** $\Delta Q\approx1,60\times10^8\ \mathrm J$. |
| **O que memorizar?** | Primeiro relacionar o aumento percentual da resistência com a camada adicionada; depois somar resistências em série, calcular $q=\Delta T/R$, obter a temperatura na interface por $\Delta T=qR$ e a energia por $\Delta Q=q\Delta t$. |

> **Regra essencial:** Não confundir **aumento percentual da resistência**, **espessura acrescentada**, **taxa de transferência de calor** e **energia total transferida**. Cada grandeza tem um significado e uma unidade próprios.
