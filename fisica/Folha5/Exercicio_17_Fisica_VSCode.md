# Exercício 17 — Parede composta: condução em série e paralelo

> **Compatível com o VS Code:** abra este ficheiro `.md` e utilize **Ctrl+Shift+V** para pré-visualizar. As fórmulas usam `$...$` (em linha) e `$$...$$` (em destaque), reconhecidos pelo suporte matemático do Markdown do VS Code. O esboço é um bloco de texto copiável.
>
> **Convenções:** ✅ **(n)** = dado direto; **(X), (Y), (Z)** = hipótese; 🟧 **[n]** = resultado derivado, pela ordem de cálculo. Valores ainda não calculados surgem como **«a calcular»**.

## 1. Esboço visual — Dados e incógnitas

![alt text](image.png)
```text
       FACE QUENTE                   INTERFACE I                  INTERFACE II       FACE FRIA
       T_q = 370 °C                  T_(a-c) = ? [11]             T_(b-d) = ? [12]   T_f = -10 °C
             |                             |                             |               |
             v                             v                             v               v
      +-------------+-----------------------------+------------------------+
      |             |              b              |                        |
      |      a      |        k_b = 40 W/(m·K)      |          d             |
      | k_a = 175   |-----------------------------|       k_d = 80         |
      |             |              c              |                        |
      |             |        k_c = 50 W/(m·K)      |                        |
      +-------------+-----------------------------+------------------------+
          2,5 cm                  7,5 cm                    5,0 cm

           → sentido do calor: 370 °C para -10 °C (regime permanente)

      Secção transversal total: 1,5 m × 1,5 m
      a e d: secção total; b e c: metade da secção cada um.

      a) R_total = ? [8]        b) q_total = ? [10] (W)
      c) T_(a-c) = ? [11]       T_(b-d) = ? [12]

      CIRCUITO DE RESISTÊNCIAS:

                              +---- R_b [4] ----+
      370 °C -- R_a [3] ------+                 +------ R_d [7] --- -10 °C
                              +---- R_c [5] ----+

      b e c em paralelo; o conjunto está em série com a e d.
```

**O que procuramos?** **a)** Resistência térmica total [8]; **b)** taxa total de calor [10]; **c)** temperaturas das interfaces [11] e [12]. Os dois caminhos centrais estão em paralelo, enquanto a e d estão em série com esse conjunto.

## 2. Fundamentação — Excertos que justificam as fórmulas

| Excerto do enunciado | Significado físico, símbolos e dados | Consequência para as fórmulas |
|---|---|---|
| «Uma parede composta plana» | Identifica uma parede com vários materiais; **não basta para escolher a fórmula**. | É necessário conhecer espessuras, áreas, condutividades e o que se pergunta. |
| «1,5 m × 1,5 m × 15,0 cm» | ✅ **(1)** Área transversal a determinar a partir de 1,5 m × 1,5 m; espessura total de 15,0 cm. | É preciso obter a área $A$ para usar $R=\Delta x/(kA)$. |
| «Os materiais b e c têm exatamente as mesmas dimensões» + figura | ✅ **(2)** As secções de b e c são iguais e ocupam, juntas, toda a secção da parede. | Cada ramo central utiliza metade da área transversal. |
| Espessuras na figura: «2,5 cm; 7,5 cm; 5,0 cm» | ✅ **(3)** $\Delta x_a=2,5$ cm, $\Delta x_b=\Delta x_c=7,5$ cm, $\Delta x_d=5,0$ cm. | As espessuras entram em $R=\Delta x/(kA)$; converter para m. |
| «$k_a=175$» | ✅ **(4)** $k_a=175$ W/(m·K). | Permite calcular $R_a$. |
| «$k_b=40$» | ✅ **(5)** $k_b=40$ W/(m·K). | Permite calcular $R_b$. |
| «$k_c=50$» | ✅ **(6)** $k_c=50$ W/(m·K). | Permite calcular $R_c$. |
| «$k_d=80$» | ✅ **(7)** $k_d=80$ W/(m·K). | Permite calcular $R_d$. |
| Face esquerda «$T=370\,^{\circ}\mathrm C$» | ✅ **(8)** $T_q=370\,^{\circ}\mathrm C$. | É uma das temperaturas para determinar $\Delta T$ e as interfaces. |
| Face direita «$T=-10\,^{\circ}\mathrm C$» | ✅ **(9)** $T_f=-10\,^{\circ}\mathrm C$. | Permite calcular $\Delta T=T_q-T_f$. |
| «a) Qual a resistência térmica» | Incógnita $R_{\mathrm{total}}$. | **Este pedido, as espessuras (3), as condutividades (4)–(7) e as áreas** justificam $R=\Delta x/(kA)$. |
| «b) fluxo de calor, em regime permanente» | ✅ **(10)** Regime permanente é **explícito**; pede a taxa total $q$ em W. | Permite relacionar $q=\Delta T/R_{\mathrm{total}}$ com a diferença de temperaturas. |
| «c) temperatura nas interfaces, entre a-c e b-d» | Incógnitas $T_{a-c}$ e $T_{b-d}$. | Usaremos as quedas de temperatura $\Delta T=qR$ nas regiões a e d. |

**Conceitos:** *Em série*, a mesma taxa de calor atravessa sucessivamente os elementos e as diferenças de temperatura somam-se. *Em paralelo*, os caminhos partilham a mesma diferença de temperatura e as taxas de calor somam-se. Na figura: **a — (b ∥ c) — d**.

**Sebenta:** `Aula_10_11_12.pdf`, diapositivos 25–27, sobre resistência térmica e associações em série/paralelo.

### Hipóteses implícitas

| Ref. | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Condução predominantemente perpendicular às faces, sem perdas laterais. | O enunciado fornece áreas, espessuras e condutividades para o modelo plano. | Permite calcular resistências unidimensionais. |
| **(Y)** | Cada interface entre a–(b,c) e (b,c)–d tem uma temperatura aproximadamente uniforme. | É a aproximação do circuito térmico de resistências. | Permite considerar b e c em paralelo com a mesma diferença de temperatura. |
| **(Z)** | Condutividades constantes e resistências de contacto desprezáveis. | Não são indicadas dependências térmicas nem resistências adicionais. | Permite usar $R=\Delta x/(kA)$ sem parcelas extra. |

**Não é hipótese implícita:** o regime permanente **(10)** foi explicitamente indicado na alínea b). As alíneas a) e c) usam o mesmo modelo de regime permanente para a parede.

## 3. Fórmulas do `Formulário.pdf`, página 2

### Fórmula 1 — Resistência por condução

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** «resistência térmica» + dados de espessura **(3)**, condutividade **(4)–(7)** e área calculável a partir de **(1) e (2)**; hipóteses **(X)** e **(Z)**.

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R$ | Resistência térmica | K/W |
| $\Delta x$ | Espessura da camada | m |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área perpendicular ao calor | m² |

**Unidades efetivamente usadas e valores/referências:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R$ | K/W | 🟧 **[3], [4], [5], [7]** — a calcular para a, b, c, d. |
| $\Delta x$ | m | ✅ **(3)**, após conversões de cm para m. |
| $k$ | W/(m·K) | ✅ **(4), (5), (6), (7)**, conforme o material. |
| $A$ | m² | 🟧 **[1]**, secção total; 🟧 **[2]**, metade para b/c — a calcular. |

### Fórmula 2 — Taxa de calor por condução

$$
\boxed{q=kA\frac{\Delta T}{\Delta x}}
$$

**Justificação:** «fluxo de calor em regime permanente» **(10)** e temperaturas exteriores **(8), (9)**; hipóteses **(X)–(Z)**.

**Unidades SI primeiro:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | Taxa de transferência de calor | W |
| $k$ | Condutividade térmica | W/(m·K) |
| $A$ | Área atravessada | m² |
| $\Delta T$ | Diferença de temperatura | K |
| $\Delta x$ | Espessura | m |

**Unidades efetivamente usadas e valores/referências:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | W | 🟧 **[10]** — a calcular. |
| $k$ | W/(m·K) | ✅ **(4)–(7)**, consoante a camada. |
| $A$ | m² | 🟧 **[1]** ou **[2]** — a calcular. |
| $\Delta T$ | K | 🟧 **[9]** — a calcular usando **(8)** e **(9)**. |
| $\Delta x$ | m | ✅ **(3)**, após conversão. |

### Dedução da associação em série e paralelo

Das duas fórmulas originais:

$$
q=kA\frac{\Delta T}{\Delta x},\qquad R=\frac{\Delta x}{kA}
$$

obtém-se:

$$
\boxed{q=\frac{\Delta T}{R}}\qquad\Leftrightarrow\qquad\Delta T=qR
$$

**Série:** $q$ igual nas camadas e quedas de temperatura somadas:

$$
\Delta T_{\mathrm{total}}=qR_1+qR_2+\cdots
\quad\Rightarrow\quad
\boxed{R_{\mathrm{série}}=R_1+R_2+\cdots}
$$

**Paralelo:** mesma $\Delta T$ nos ramos, com $q_{\mathrm{total}}=q_b+q_c$:

$$
\frac{\Delta T}{R_{bc}}=\frac{\Delta T}{R_b}+\frac{\Delta T}{R_c}
\quad\Rightarrow\quad
\boxed{\frac{1}{R_{bc}}=\frac{1}{R_b}+\frac{1}{R_c}}
$$

Para dois ramos:

$$
\boxed{R_{bc}=\frac{R_bR_c}{R_b+R_c}}
$$

As relações foram **deduzidas das fórmulas do formulário**, não introduzidas como fórmulas externas.

## 4. Tabelas por objeto e conversões

### Material a

| Grandeza | Símbolo | Dado/referência | Operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_a$ | 2,5 cm — **(3)** | $2,5/100$ | 0,025 m |
| Condutividade | $k_a$ | **(4)** | — | 175 W/(m·K) |
| Área | $A_a$ | **(1)** | 🟧 [1] | A calcular |
| Resistência | $R_a$ | — | 🟧 [3] | A calcular |

### Material b

| Grandeza | Símbolo | Dado/referência | Operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_b$ | 7,5 cm — **(3)** | $7,5/100$ | 0,075 m |
| Condutividade | $k_b$ | **(5)** | — | 40 W/(m·K) |
| Área | $A_b$ | **(2)** | 🟧 [2] | A calcular |
| Resistência | $R_b$ | — | 🟧 [4] | A calcular |

### Material c

| Grandeza | Símbolo | Dado/referência | Operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_c$ | 7,5 cm — **(3)** | $7,5/100$ | 0,075 m |
| Condutividade | $k_c$ | **(6)** | — | 50 W/(m·K) |
| Área | $A_c$ | **(2)** | 🟧 [2] | A calcular |
| Resistência | $R_c$ | — | 🟧 [5] | A calcular |

### Material d

| Grandeza | Símbolo | Dado/referência | Operação | Valor final |
|---|---|---|---|---|
| Espessura | $\Delta x_d$ | 5,0 cm — **(3)** | $5,0/100$ | 0,050 m |
| Condutividade | $k_d$ | **(7)** | — | 80 W/(m·K) |
| Área | $A_d$ | **(1)** | 🟧 [1] | A calcular |
| Resistência | $R_d$ | — | 🟧 [7] | A calcular |

### Regiões de temperatura

| Grandeza | Símbolo | Dado/referência | Valor final |
|---|---|---|---|
| Face quente | $T_q$ | 370 °C — **(8)** | 370 °C |
| Face fria | $T_f$ | −10 °C — **(9)** | −10 °C |
| Diferença total | $\Delta T$ | — | 🟧 [9] — a calcular |
| Interface a–c | $T_{a-c}$ | — | 🟧 [11] — a calcular |
| Interface b–d | $T_{b-d}$ | — | 🟧 [12] — a calcular |

## 5. Resolução — Fórmula e valores em cada passo

### Alínea a) — Resistência total

#### 🟧 [1] — Área da secção completa

**Objetivo:** Calcular a área atravessada pelo calor nos materiais a e d.

**Relação geométrica original:**

$$A=\text{altura}\times\text{largura}$$

| Símbolo | Valor e origem |
|---|---|
| $A$ | 🟧 [1] — a calcular |
| Altura | 1,5 m — **(1)** |
| Largura | 1,5 m — **(1)** |

$$
A=1,5\ \mathrm m\times1,5\ \mathrm m
\quad\Rightarrow\quad
\boxed{[1]\ A=2,25\ \mathrm{m^2}}
$$

**Ligação:** $A_a=A_d=2,25\ \mathrm{m^2}$.

#### 🟧 [2] — Área de cada ramo central

**Objetivo:** Calcular as secções iguais de b e c a partir de **(2)**.

**Relação geométrica:**

$$A_b=A_c=\frac{A}{2}$$

| Símbolo | Valor e origem |
|---|---|
| $A_b,A_c$ | 🟧 [2] — a calcular |
| $A$ | 2,25 m² — **[1]** |
| Divisor 2 | Duas regiões iguais — **(2)** |

$$
A_b=A_c=\frac{2,25}{2}
\quad\Rightarrow\quad
\boxed{[2]\ A_b=A_c=1,125\ \mathrm{m^2}}
$$

**Ligação:** Usaremos $1,125\ \mathrm{m^2}$ nos materiais b e c, não a área total.

#### 🟧 [3] — Resistência de a

**Fórmula original — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA}$$

| Símbolo | Valor e origem |
|---|---|
| $R_a$ | 🟧 [3] — a calcular |
| $\Delta x_a$ | 0,025 m — **(3)** convertido |
| $k_a$ | 175 W/(m·K) — **(4)** |
| $A_a$ | 2,25 m² — **[1]** |

$$
R_a=\frac{0,025}{175\times2,25}
=\boxed{[3]\ 6,34920635\times10^{-5}\ \mathrm{K/W}}
$$

**Ligação:** Esta resistência estará em série com o conjunto central.

#### 🟧 [4] — Resistência de b

**Fórmula original — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA}$$

| Símbolo | Valor e origem |
|---|---|
| $R_b$ | 🟧 [4] — a calcular |
| $\Delta x_b$ | 0,075 m — **(3)** convertido |
| $k_b$ | 40 W/(m·K) — **(5)** |
| $A_b$ | 1,125 m² — **[2]** |

$$
R_b=\frac{0,075}{40\times1,125}
=\boxed{[4]\ 1,66666667\times10^{-3}\ \mathrm{K/W}}
$$

#### 🟧 [5] — Resistência de c

**Fórmula original — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA}$$

| Símbolo | Valor e origem |
|---|---|
| $R_c$ | 🟧 [5] — a calcular |
| $\Delta x_c$ | 0,075 m — **(3)** convertido |
| $k_c$ | 50 W/(m·K) — **(6)** |
| $A_c$ | 1,125 m² — **[2]** |

$$
R_c=\frac{0,075}{50\times1,125}
=\boxed{[5]\ 1,33333333\times10^{-3}\ \mathrm{K/W}}
$$

**Ligação:** As resistências de b **[4]** e c **[5]** permitem determinar o paralelo equivalente.

#### 🟧 [6] — Resistência equivalente do paralelo b/c

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}$$

**Relação deduzida para paralelo, sob (Y):**

$$\frac{1}{R_{bc}}=\frac{1}{R_b}+\frac{1}{R_c}$$

| Símbolo | Valor e origem |
|---|---|
| $R_{bc}$ | 🟧 [6] — a calcular |
| $R_b$ | $0,00166666667\ \mathrm{K/W}$ — **[4]** |
| $R_c$ | $0,00133333333\ \mathrm{K/W}$ — **[5]** |

$$
\frac{1}{R_{bc}}=\frac{1}{0,00166666667}+\frac{1}{0,00133333333}
=600+750=1350\ \mathrm{W/K}
$$

$$
R_{bc}=\frac{1}{1350}
=\boxed{[6]\ 7,40740741\times10^{-4}\ \mathrm{K/W}}
$$

**Ligação:** O conjunto b/c pode agora ser tratado como uma só resistência entre a e d.

#### 🟧 [7] — Resistência de d

**Fórmula original — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA}$$

| Símbolo | Valor e origem |
|---|---|
| $R_d$ | 🟧 [7] — a calcular |
| $\Delta x_d$ | 0,050 m — **(3)** convertido |
| $k_d$ | 80 W/(m·K) — **(7)** |
| $A_d$ | 2,25 m² — **[1]** |

$$
R_d=\frac{0,050}{80\times2,25}
=\boxed{[7]\ 2,77777778\times10^{-4}\ \mathrm{K/W}}
$$

#### 🟧 [8] — Resistência térmica total (resposta a)

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}$$

**Relação deduzida para série, sob (X)–(Z) e (10):**

$$R_{\mathrm{total}}=R_a+R_{bc}+R_d$$

| Símbolo | Valor e origem |
|---|---|
| $R_{\mathrm{total}}$ | 🟧 [8] — a calcular |
| $R_a$ | $0,0000634920635\ \mathrm{K/W}$ — **[3]** |
| $R_{bc}$ | $0,000740740741\ \mathrm{K/W}$ — **[6]** |
| $R_d$ | $0,000277777778\ \mathrm{K/W}$ — **[7]** |

$$
R_{\mathrm{total}}=0,0000634920635+0,000740740741+0,000277777778
$$

$$
\boxed{[8]\ R_{\mathrm{total}}=0,001082010582\ \mathrm{K/W}}
$$

**Resposta a), arredondada como o professor:**

$$
\boxed{R_{\mathrm{total}}\approx1,1\times10^{-3}\ \mathrm{K/W}}
$$

> **Cuidado:** vamos conservar $0,001082010582\ \mathrm{K/W}$ nas contas seguintes. Usar $0,0011$ como se fosse exato provoca uma diferença nos resultados.

### Alínea b) — Taxa total de transferência de calor

#### 🟧 [9] — Diferença de temperatura entre as faces

**Fórmula original de referência — `Formulário.pdf`, p. 2:**

$$q=kA\frac{\Delta T}{\Delta x}$$

**Definição da diferença positiva no sentido do calor:**

$$\Delta T=T_q-T_f$$

| Símbolo | Valor e origem |
|---|---|
| $\Delta T$ | 🟧 [9] — a calcular |
| $T_q$ | $370\,^{\circ}\mathrm C$ — **(8)** |
| $T_f$ | $-10\,^{\circ}\mathrm C$ — **(9)** |

$$
\Delta T=370-(-10)=\boxed{[9]\ 380\ \mathrm K}
$$

#### 🟧 [10] — Fluxo de calor (taxa, em W)

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}$$

**Relação deduzida para o conjunto:**

$$q=\frac{\Delta T}{R_{\mathrm{total}}}$$

| Símbolo | Valor e origem |
|---|---|
| $q$ | 🟧 [10] — a calcular |
| $\Delta T$ | 380 K — **[9]** |
| $R_{\mathrm{total}}$ | $0,001082010582\ \mathrm{K/W}$ — **[8]** |

$$
q=\frac{380\ \mathrm K}{0,001082010582\ \mathrm{K/W}}
=\boxed{[10]\ 351198,04\ \mathrm W}
$$

**Resposta b), mantendo precisão:**

$$
\boxed{q\approx351,20\times10^3\ \mathrm W}
$$

**Comparação com o professor:** usando prematuramente a resposta a) já arredondada,

$$
q_{\mathrm{prof}}\approx\frac{380}{0,0011}
=\boxed{345,45\times10^3\ \mathrm W}
$$

O professor apresenta **345,45 × 10³ W**. A diferença de cerca de 1,6% vem de usar $0,0011$ em vez da resistência total não arredondada; não devemos ajustar os dados para forçar essa coincidência.

### Alínea c) — Temperaturas das interfaces

**Premissa (Y):** no modelo de interfaces isotérmicas, a interface entre a e c tem a mesma temperatura que a interface entre a e b. Analogamente, b–d e c–d partilham a segunda temperatura de interface.

#### 🟧 [11] — Temperatura da interface a–c

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}$$

**Relação deduzida:** $\Delta T_a=qR_a$. Como $\Delta T_a=T_q-T_{a-c}$,

$$\boxed{T_{a-c}=T_q-qR_a}$$

| Símbolo | Valor e origem |
|---|---|
| $T_{a-c}$ | 🟧 [11] — a calcular |
| $T_q$ | 370 °C — **(8)** |
| $q$ | $351198,04\ \mathrm W$ — **[10]** |
| $R_a$ | $0,0000634920635\ \mathrm{K/W}$ — **[3]** |

$$
T_{a-c}=370-(351198,04\times0,0000634920635)
$$

$$
T_{a-c}=370-22,29829
=\boxed{[11]\ 347,70\,^{\circ}\mathrm C}
$$

**Comparação:** usando $q=345454,55\ \mathrm W$ e $R_a\approx0,0000635\ \mathrm{K/W}$, obtém-se **348,06 °C**, como o professor.

#### 🟧 [12] — Temperatura da interface b–d

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}$$

**Relação deduzida:** $\Delta T_d=qR_d$. Como $\Delta T_d=T_{b-d}-T_f$,

$$\boxed{T_{b-d}=T_f+qR_d}$$

| Símbolo | Valor e origem |
|---|---|
| $T_{b-d}$ | 🟧 [12] — a calcular |
| $T_f$ | −10 °C — **(9)** |
| $q$ | $351198,04\ \mathrm W$ — **[10]** |
| $R_d$ | $0,000277777778\ \mathrm{K/W}$ — **[7]** |

$$
T_{b-d}=-10+(351198,04\times0,000277777778)
$$

$$
T_{b-d}=-10+97,55501
=\boxed{[12]\ 87,56\,^{\circ}\mathrm C}
$$

**Comparação:** com $q=345454,55\ \mathrm W$ e $R_d\approx0,000278\ \mathrm{K/W}$, obtém-se $86,03636\,^{\circ}\mathrm C$, ou **86,04 °C** por arredondamento convencional a duas casas. O professor indica **86,03 °C**, uma diferença de 0,01 °C compatível com truncagem ou arredondamentos diferentes, mas não uma igualdade exata dos resultados não arredondados.

## 6. Verificação e interpretação

**Unidades:**

$$
[R]=\frac{\mathrm m}{\mathrm{W/(m\cdot K)}\times\mathrm{m^2}}=\mathrm{K/W}
$$

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W
$$

**Quedas térmicas sem arredondamento intermédio:**

| Região | Cálculo | Queda de temperatura |
|---|---|---|
| a | $370-347,70171$ | $22,29829\ \mathrm K$ |
| b/c | $347,70171-87,55501$ | $260,14670\ \mathrm K$ |
| d | $87,55501-(-10)$ | $97,55501\ \mathrm K$ |
| **Total** | Soma das três quedas | **380 K** |

As temperaturas descem na direção do calor:

$$370>347,70>87,56>-10$$

A soma das quedas é 380 K, concordando com as temperaturas das extremidades.

### Comparação global com a solução do professor

| Alínea | Professor | Cálculo sem arredondamento intermédio |
|---|---|---|
| **a)** Resistência total | $1,1\times10^{-3}\ \mathrm{K/W}$ | $1,08201\times10^{-3}\ \mathrm{K/W}$ |
| **b)** Taxa de calor | $345,45\times10^3\ \mathrm W$ | $351,20\times10^3\ \mathrm W$ |
| **c)** Interface a–c | $348,06\,^{\circ}\mathrm C$ | $347,70\,^{\circ}\mathrm C$ |
| **c)** Interface b–d | $86,03\,^{\circ}\mathrm C$ | $87,56\,^{\circ}\mathrm C$ |

**Interpretação:** o professor parece propagar valores arredondados da resistência total e das resistências individuais. Para obter a solução numericamente mais consistente com os dados originais, deve-se **conservar a precisão até à resposta final**.

## 7. Resumo para o exame

- **Matéria:** condução térmica; resistências em série e paralelo.
- **Fórmulas:** $R=\Delta x/(kA)$ e $q=kA\Delta T/\Delta x$; série e paralelo deduzidos dessas expressões.
- **Hipóteses:** (X) condução perpendicular; (Y) interfaces isotérmicas; (Z) condutividades constantes e contactos ideais. Regime permanente dado explicitamente **(10)**.
- **Respostas:** **a)** $R_{\mathrm{total}}\approx1,08201\times10^{-3}\ \mathrm{K/W}$; **b)** $q\approx351,20\times10^3\ \mathrm W$; **c)** $T_{a-c}\approx347,70\,^{\circ}\mathrm C$, $T_{b-d}\approx87,56\,^{\circ}\mathrm C$.
- **Memorizar:** identificar primeiro quais os materiais em série e em paralelo; calcular cada $R$ com a área correta; obter $R_{\mathrm{total}}$; calcular $q=\Delta T/R_{\mathrm{total}}$; recuperar as temperaturas pelas quedas $\Delta T=qR$.
