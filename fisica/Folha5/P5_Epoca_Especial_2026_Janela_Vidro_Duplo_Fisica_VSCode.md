![alt text](image-22.png)
![alt text](image-21.png)

**Leitura do esboço:** a janela tem uma placa de vidro exterior, uma caixa de ar e uma placa de vidro interior. O interior da sala está a `22 °C`, mais quente do que o exterior, a `−5 °C`; logo, o sentido líquido da transferência térmica é **do interior para o exterior**.

- **a)** Procuramos a resistência térmica equivalente, $R_{eq}=\ ?$ → 🟧 **[6]**.
- **b)** Procuramos a **energia** transferida **em um minuto**, $\Delta Q=\ ?$ → 🟧 **[9]**; antes será necessário calcular a **taxa** $q$ em watts.
- **c)** Procuramos a temperatura na posição central do ar, $T_{meio}=\ ?$ → 🟧 **[13]**. Esta última exige uma hipótese adicional sobre o perfil de temperatura.

> **Atenção:** as temperaturas de `−5 °C` e `22 °C` pertencem às **faces exteriores extremas** da janela, conforme o enunciado. Não são, necessariamente, as temperaturas nas faces dos vidros que estão em contacto com o ar central.

---

## 2. Fundamentação — Justificar a escolha das fórmulas com o enunciado

### 2.1. Excertos literais e associação imediata aos símbolos

| Excerto literal do enunciado | Significado físico: símbolo, valor e referência | Consequência para a fórmula |
|---|---|---|
| «painel de vidro duplo de 4,0 m × 3,0 m» | ✅ **(1)** Largura $L=4,0\,\mathrm m$; ✅ **(2)** altura $H=3,0\,\mathrm m$. | A área $A$ é **[1] — a calcular** por geometria; é necessária em $R=\Delta x/(kA)$ e $R=1/(hA)$. |
| «espessura de cada vidro é de 4,0 mm» | ✅ **(3)** $e_v=4,0\,\mathrm{mm}$, **por placa**. | Calcularemos a resistência de cada vidro por condução: $R_v=e_v/(k_vA)$. |
| «camada de ar entre vidros é de 3,0 cm» | ✅ **(4)** $e_a=3,0\,\mathrm{cm}$. | A espessura entra na parcela de **condução** do ar, $q_{cond}=k_a A\Delta T_a/e_a$. |
| «face do vidro exterior [...] −5 °C» | ✅ **(5)** $T_{ext}=-5\,^{\circ}\mathrm C$. | Uma das temperaturas-limite; permite determinar a diferença térmica total. |
| «face do vidro no interior da sala é de 22 °C» | ✅ **(6)** $T_{int}=22\,^{\circ}\mathrm C$. | A outra temperatura-limite; com **(5)** determina $\Delta T$. |
| «condutividade [...] do vidro, $k_{vidro}=0,93$» | ✅ **(7)** $k_v=0,93\,\mathrm{W/(m\cdot K)}$. | Permite obter $R_v$ por condução. |
| «condutividade [...] do ar, $k_{ar}=0,024$» | ✅ **(8)** $k_a=0,024\,\mathrm{W/(m\cdot K)}$. | Permite obter a parcela de condução na caixa de ar. |
| «coeficiente de transferência de calor por convecção, $h_{ar}=25$» | ✅ **(9)** $h_a=25\,\mathrm{W/(m^2\cdot K)}$. | Justifica usar $q_{conv}=h_aA\Delta T_a$ para a contribuição convectiva. |
| «resistência térmica equivalente» | Pede $R_{eq}$, não apenas a resistência dos vidros. | Obriga a combinar as resistências de todas as camadas. |
| «condução e convecção térmica» | São os dois mecanismos declarados pelo enunciado. | Utilizamos as fórmulas de ambos; a sua combinação exige a hipótese **(Y)**. |
| «energia térmica transferida [...] por minuto» | ✅ **(10)** Intervalo pretendido: $\Delta t=1\,\mathrm{min}$. | Converteremos para $60\,\mathrm s$ e usaremos $q=\Delta Q/\Delta t$. **$\Delta Q$ continua a calcular.** |
| «precisamente a meia distância entre os vidros um sensor de temperatura» | Pede $T_{meio}$, que é uma temperatura **no interior** do ar. | As fórmulas globais de condução/convecção não determinam sozinhas o perfil espacial. É preciso discutir a hipótese **(Z)**. |

**Porque estas fórmulas e não outras?** «Vidro duplo» apenas identifica a configuração. As **espessuras**, **área**, **condutividades** e **pedido de resistência térmica** justificam $R=\Delta x/(kA)$. A presença explícita de **convecção** e de $h_a$ justifica $q=hA\Delta T$ e $R=1/(hA)$. O pedido de **energia por minuto** justifica $q=\Delta Q/\Delta t$.

### 2.2. Hipóteses físicas necessárias

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| **(X)** | Regime aproximadamente estacionário e condução unidimensional, perpendicular às placas; interfaces idealmente isotérmicas, sem resistências de contacto. | A pergunta apresenta temperaturas-limite e propriedades constantes, sem informação temporal. **Isto sugere, mas não prova, regime estacionário.** | Para representar a janela por resistências térmicas em série e a mesma taxa de calor a atravessar cada região. |
| **(Y)** | Na caixa de ar, a condução e a convecção são representadas como **duas contribuições em paralelo** entre as mesmas faces, sujeitas à mesma diferença de temperatura $\Delta T_a$; despreza-se a radiação. | São fornecidos $k_a$ e $h_a$ para a mesma região, sem dados suficientes para modelar o movimento real do ar. | Para escrever $q_a=q_{cond}+q_{conv}$ e obter $R_{a,eq}$ por associação em paralelo. |
| **(Z)** | A distribuição de temperatura no ar é tratada como aproximadamente **simétrica/linear no sentido da espessura**. | As placas de vidro são iguais e o modelo usa as mesmas condições nas duas faces do vão; é uma aproximação adicional. | Para estimar $T_{meio}$ como a média das temperaturas nas interfaces vidro/ar. **Não é consequência automática do coeficiente $h_a$.** |

**Facto, não hipótese:** cada vidro tem 4,0 mm, segundo a redação «espessura de cada vidro»; não estamos a dividir 4,0 mm por duas placas.

### 2.3. Confirmação nas sebentas

- `Aula_10_11_12.pdf`, **página 5, diapositivos 17–19**: condução térmica e grandezas $k$, $A$, $\Delta T$ e espessura.
- **Página 5, diapositivo 20**, e **página 6, diapositivo 21**: convecção térmica e coeficiente $h$.
- **Página 7, diapositivos 25–27**: resistência térmica e associações em série/paralelo.
- **Página 8, diapositivo 29**: exemplos de transferência por mais do que um mecanismo.

O modelo paralelo **(Y)** é uma interpretação simplificada da situação, não um valor ou uma condição diretamente demonstrados pelas sebentas.

---

## 3. Fórmulas originais do Formulário.pdf, SI e mapa das incógnitas

**Todas as fórmulas físicas seguintes constam da página 2 de `Formulário.pdf`.** As relações de série e paralelo serão **deduzidas**, não introduzidas como fórmulas físicas externas.

### 3.1. Resistência térmica por condução

**Fórmula original:**

$$
\boxed{R=\frac{\Delta x}{kA}}
$$

**Justificação:** espessuras **(3), (4)**, condutividades **(7), (8)** e área determinada por **(1), (2)**. Exige **(X)**.

**Unidades SI:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R$ | resistência térmica | $\mathrm{K/W}$ |
| $\Delta x$ | espessura | $\mathrm m$ |
| $k$ | condutividade térmica | $\mathrm{W/(m\cdot K)}$ |
| $A$ | área atravessada pelo calor | $\mathrm{m^2}$ |

**Unidades e valores neste exercício:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R$ | K/W | $R_v$ → 🟧 **[2]**, $R_{a,cond}$ → 🟧 **[3]**; ambos **a calcular**. |
| $\Delta x$ | m | Vidro: **(3)** convertido; ar: **(4)** convertido. |
| $k$ | W/(m·K) | Vidro: ✅ **(7)**; ar: ✅ **(8)**. |
| $A$ | m² | 🟧 **[1]**, a calcular com **(1)** e **(2)**. |

### 3.2. Resistência térmica por convecção

**Fórmula original:**

$$
\boxed{R=\frac{1}{hA}}
$$

**Justificação:** «convecção térmica» e $h_a$ **(9)**; requer o modelo **(Y)**.

**Unidades SI:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $R$ | resistência térmica convectiva | $\mathrm{K/W}$ |
| $h$ | coeficiente convectivo | $\mathrm{W/(m^2\cdot K)}$ |
| $A$ | área de troca | $\mathrm{m^2}$ |

**Unidades e valores:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R$ | K/W | $R_{a,conv}$ → 🟧 **[4]**, a calcular. |
| $h$ | W/(m²·K) | $25$ — ✅ **(9)**. |
| $A$ | m² | 🟧 **[1]**, a calcular. |

### 3.3. Taxas de transferência de calor por condução e convecção

**Fórmulas originais:**

$$
\boxed{q_{cond}=kA\frac{\Delta T}{\Delta x}}
$$

$$
\boxed{q_{conv}=hA\Delta T}
$$

**Justificação:** mecanismos explicitamente referidos; serão usados para demonstrar a combinação paralela **(Y)**.

**Unidades SI:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | taxa de calor | $\mathrm W$ |
| $k$ | condutividade | $\mathrm{W/(m\cdot K)}$ |
| $h$ | coeficiente convectivo | $\mathrm{W/(m^2\cdot K)}$ |
| $A$ | área | $\mathrm{m^2}$ |
| $\Delta T$ | diferença de temperatura | $\mathrm K$ |
| $\Delta x$ | espessura | $\mathrm m$ |

**Unidades e valores:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | W | 🟧 **[8]** — taxa total ainda a calcular; $q_{cond}$ e $q_{conv}$ do ar não são dadas. |
| $k$ | W/(m·K) | ✅ **(8)** para a contribuição de condução no ar. |
| $h$ | W/(m²·K) | ✅ **(9)** para a contribuição de convecção no ar. |
| $A$ | m² | 🟧 **[1]**. |
| $\Delta T$ | K | Diferença no ar **a determinar**; diferença total → 🟧 **[7]**. |
| $\Delta x$ | m | ✅ **(4)** convertido para o ar. |

### 3.4. Energia transferida num intervalo de tempo

**Fórmula original:**

$$
\boxed{q=\frac{\Delta Q}{\Delta t}}
$$

**Justificação:** «energia [...] por minuto», ✅ **(10)**.

**Unidades SI:**

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q$ | taxa de transferência de calor | $\mathrm W=\mathrm{J/s}$ |
| $\Delta Q$ | energia transferida | $\mathrm J$ |
| $\Delta t$ | intervalo de tempo | $\mathrm s$ |

**Unidades e valores:**

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $q$ | W | 🟧 **[8]** — a calcular. |
| $\Delta Q$ | J | 🟧 **[9]** — incógnita final da alínea b), a calcular. |
| $\Delta t$ | s | $1\,\mathrm{min}\times60\,\mathrm{s/min}=60\,\mathrm s$ — ✅ **(10)**. |

### 3.5. Dedução das associações, apenas com o formulário

Usando as duas fórmulas de condução,

$$
q=kA\frac{\Delta T}{\Delta x}, \qquad R=\frac{\Delta x}{kA},
$$

obtemos:

$$
\boxed{q=\frac{\Delta T}{R}}.
$$

**Em série**, sob **(X)**, a taxa $q$ é a mesma e as diferenças de temperatura somam-se:

$$
qR_{eq}=qR_1+qR_2+qR_3
\quad\Longrightarrow\quad
\boxed{R_{eq}=R_1+R_2+R_3}.
$$

**Na caixa de ar**, sob **(Y)**, a condução e a convecção atuam entre as mesmas faces e à mesma $\Delta T_a$:

$$
q_a=q_{cond}+q_{conv}
=\left(\frac{k_aA}{e_a}+h_aA\right)\Delta T_a.
$$

Comparando com $q_a=\Delta T_a/R_{a,eq}$:

$$
\boxed{\frac{1}{R_{a,eq}}=\frac{1}{R_{a,cond}}+\frac{1}{R_{a,conv}}}
$$

ou, equivalentemente,

$$
\boxed{R_{a,eq}=\frac{1}{A\left(k_a/e_a+h_a\right)}}.
$$

Esta expressão **não foi tomada como uma fórmula adicional do formulário**: foi demonstrada a partir das expressões de condução e convecção.

---

## 4. Tabelas de dados por objeto e conversões

### 4.1. Geometria do painel

| Grandeza | Símbolo | Dado/referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Largura | $L$ | ✅ (1): $4,0\,\mathrm m$ | Nenhuma | $4,0\,\mathrm m$ |
| Altura | $H$ | ✅ (2): $3,0\,\mathrm m$ | Nenhuma | $3,0\,\mathrm m$ |
| Área | $A$ | Não dada diretamente | $L\times H$ | 🟧 **[1]** — a calcular |

### 4.2. Vidro exterior (lado frio)

| Grandeza | Símbolo | Dado/referência | Conversão | Valor final |
|---|---|---|---|---|
| Espessura | $e_v$ | ✅ (3): $4,0\,\mathrm{mm}$ | $4,0/1000$ | $0,0040\,\mathrm m$ |
| Condutividade | $k_v$ | ✅ (7) | Nenhuma | $0,93\,\mathrm{W/(m\cdot K)}$ |
| Área | $A$ | A partir de ✅ (1), (2) | 🟧 [1] | A calcular |
| Temperatura da face exterior | $T_{ext}$ | ✅ (5) | Não necessária | $-5\,^{\circ}\mathrm C$ |
| Resistência | $R_{v,ext}$ | Não fornecida | 🟧 [2] | A calcular |

### 4.3. Caixa de ar entre vidros

| Grandeza | Símbolo | Dado/referência | Conversão | Valor final |
|---|---|---|---|---|
| Espessura | $e_a$ | ✅ (4): $3,0\,\mathrm{cm}$ | $3,0/100$ | $0,030\,\mathrm m$ |
| Condutividade | $k_a$ | ✅ (8) | Nenhuma | $0,024\,\mathrm{W/(m\cdot K)}$ |
| Coeficiente de convecção | $h_a$ | ✅ (9) | Nenhuma | $25\,\mathrm{W/(m^2\cdot K)}$ |
| Área | $A$ | A partir de ✅ (1), (2) | 🟧 [1] | A calcular |
| Resistência de condução | $R_{a,cond}$ | Não fornecida | 🟧 [3] | A calcular |
| Resistência de convecção | $R_{a,conv}$ | Não fornecida | 🟧 [4] | A calcular |
| Resistência equivalente | $R_{a,eq}$ | Não fornecida | 🟧 [5], sob (Y) | A calcular |

### 4.4. Vidro interior (lado quente)

| Grandeza | Símbolo | Dado/referência | Conversão | Valor final |
|---|---|---|---|---|
| Espessura | $e_v$ | ✅ (3): $4,0\,\mathrm{mm}$ | $4,0/1000$ | $0,0040\,\mathrm m$ |
| Condutividade | $k_v$ | ✅ (7) | Nenhuma | $0,93\,\mathrm{W/(m\cdot K)}$ |
| Área | $A$ | A partir de ✅ (1), (2) | 🟧 [1] | A calcular |
| Temperatura da face na sala | $T_{int}$ | ✅ (6) | Não necessária | $22\,^{\circ}\mathrm C$ |
| Resistência | $R_{v,int}$ | Mesmos $e_v$, $k_v$ e $A$ | Utilizará 🟧 [2] | A calcular |

### 4.5. Intervalo de tempo

| Grandeza | Símbolo | Dado/referência | Operação | Valor final |
|---|---|---|---|---|
| Um minuto | $\Delta t$ | ✅ (10): $1\,\mathrm{min}$ | $1\times60$ | $60\,\mathrm s$ |
| Energia nesse minuto | $\Delta Q$ | Não fornecida | 🟧 [9] | A calcular |

---

## 5. Resolução — Fórmula, valores, substituição, resultado

### 🟧 [1] Calcular a área da janela

**Objetivo:** obter a área comum às três camadas.

**Relação geométrica:** área do retângulo = largura × altura (não é uma nova lei física).

$$
A=LH
$$

| Símbolo | Valor e origem |
|---|---|
| $A$ | 🟧 [1] — a calcular |
| $L$ | $4,0\,\mathrm m$ — ✅ (1) |
| $H$ | $3,0\,\mathrm m$ — ✅ (2) |

**Substituição:**

$$
A=(4,0\,\mathrm m)(3,0\,\mathrm m)
$$

**Resultado:**

$$
\boxed{[1]\quad A=12,0\,\mathrm{m^2}}
$$

**Ligação:** esta área é usada em todas as resistências seguintes.

### 🟧 [2] Calcular a resistência de uma placa de vidro

**Objetivo:** determinar $R_v$; como os vidros são iguais, o valor é válido para ambos.

**Fórmula original — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_v$ | 🟧 [2] — a calcular |
| $\Delta x=e_v$ | $0,0040\,\mathrm m$ — ✅ (3) convertido |
| $k_v$ | $0,93\,\mathrm{W/(m\cdot K)}$ — ✅ (7) |
| $A$ | $12,0\,\mathrm{m^2}$ — [1] |

**Substituição:**

$$
R_v=\frac{0,0040\,\mathrm m}{0,93\,\mathrm{W/(m\cdot K)}\times12,0\,\mathrm{m^2}}
$$

**Cálculo:**

$$
R_v=\frac{0,0040}{11,16}
$$

$$
\boxed{[2]\quad R_v=0,000358423\,\mathrm{K/W}}
$$

**Ligação:** há **duas** resistências deste valor, uma de cada lado do ar.

### 🟧 [3] Calcular a resistência de condução da caixa de ar

**Objetivo:** determinar a contribuição de condução através dos 3,0 cm de ar.

**Fórmula original — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{a,cond}$ | 🟧 [3] — a calcular |
| $e_a$ | $0,030\,\mathrm m$ — ✅ (4) convertido |
| $k_a$ | $0,024\,\mathrm{W/(m\cdot K)}$ — ✅ (8) |
| $A$ | $12,0\,\mathrm{m^2}$ — [1] |

**Substituição:**

$$
R_{a,cond}=\frac{0,030}{0,024\times12,0}
$$

**Cálculo:**

$$
R_{a,cond}=\frac{0,030}{0,288}
$$

$$
\boxed{[3]\quad R_{a,cond}=0,104167\,\mathrm{K/W}}
$$

**Ligação:** ainda falta incluir a contribuição da convecção indicada expressamente no enunciado.

### 🟧 [4] Calcular a resistência convectiva da caixa de ar

**Objetivo:** determinar a contribuição de convecção.

**Fórmula original — `Formulário.pdf`, p. 2:**

$$
R=\frac{1}{hA}
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{a,conv}$ | 🟧 [4] — a calcular |
| $h_a$ | $25\,\mathrm{W/(m^2\cdot K)}$ — ✅ (9) |
| $A$ | $12,0\,\mathrm{m^2}$ — [1] |

**Substituição:**

$$
R_{a,conv}=\frac{1}{25\times12,0}
$$

**Cálculo:**

$$
\boxed{[4]\quad R_{a,conv}=0,00333333\,\mathrm{K/W}}
$$

**Ligação:** no modelo **(Y)**, as contribuições convectiva e condutiva do ar funcionam em paralelo.

### 🟧 [5] Calcular a resistência equivalente da camada de ar

**Objetivo:** combinar condução e convecção na **mesma região**.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
q=kA\frac{\Delta T}{\Delta x},\qquad q=hA\Delta T.
$$

Pela dedução do ponto 3.5 e pela hipótese **(Y)**:

$$
\frac1{R_{a,eq}}=\frac1{R_{a,cond}}+\frac1{R_{a,conv}}.
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{a,eq}$ | 🟧 [5] — a calcular |
| $R_{a,cond}$ | $0,104167\,\mathrm{K/W}$ — [3] |
| $R_{a,conv}$ | $0,00333333\,\mathrm{K/W}$ — [4] |

**Substituição e cálculo, sem arredondar valores intermédios:**

$$
\frac1{R_{a,eq}}=\frac{0,024\times12,0}{0,030}+25\times12,0
$$

$$
\frac1{R_{a,eq}}=9,6+300=309,6\,\mathrm{W/K}
$$

$$
R_{a,eq}=\frac1{309,6}
$$

$$
\boxed{[5]\quad R_{a,eq}=0,003229974\,\mathrm{K/W}}
$$

**Ligação:** podemos agora juntar em **série** os dois vidros e o conjunto equivalente do ar.

### 🟧 [6] ALÍNEA a) — Resistência equivalente do painel

**Objetivo:** obter a resistência da janela completa.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

Sob **(X)**, a associação em série deduzida dá:

$$
R_{eq}=R_{v,ext}+R_{a,eq}+R_{v,int}=2R_v+R_{a,eq}.
$$

| Símbolo | Valor e origem |
|---|---|
| $R_{eq}$ | 🟧 [6] — a calcular |
| $R_{v,ext}$ | $0,000358423\,\mathrm{K/W}$ — [2] |
| $R_{a,eq}$ | $0,003229974\,\mathrm{K/W}$ — [5] |
| $R_{v,int}$ | $0,000358423\,\mathrm{K/W}$ — [2] |

**Substituição:**

$$
R_{eq}=2\times\frac{0,0040}{0,93\times12,0}+\frac{1}{309,6}
$$

**Cálculo:**

$$
R_{eq}=2(0,00035842294)+0,00322997416
$$

$$
\boxed{[6]\quad R_{eq}=0,003946820\,\mathrm{K/W}}
$$

**Resposta da alínea a):**

$$
\boxed{R_{eq}\approx3,95\times10^{-3}\,\mathrm{K/W}}
$$

Este resultado depende das hipóteses **(X)** e **(Y)**.

---

### 🟧 [7] Calcular a diferença de temperatura entre as faces extremas

**Objetivo:** determinar a diferença térmica total para a condução em regime estacionário.

**Fórmula original de referência — `Formulário.pdf`, p. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}.
$$

Aqui, $\Delta T$ designa a diferença entre temperatura quente e fria:

$$
\Delta T=T_{int}-T_{ext}.
$$

| Símbolo | Valor e origem |
|---|---|
| $\Delta T$ | 🟧 [7] — a calcular |
| $T_{int}$ | $22\,^{\circ}\mathrm C$ — ✅ (6) |
| $T_{ext}$ | $-5\,^{\circ}\mathrm C$ — ✅ (5) |

**Substituição:**

$$
\Delta T=22-(-5)
$$

**Cálculo:**

$$
\boxed{[7]\quad\Delta T=27\,\mathrm K}
$$

Uma diferença de $27\,^{\circ}\mathrm C$ corresponde a **$27\,\mathrm K$**.

**Ligação:** com $\Delta T$ e $R_{eq}$ podemos calcular $q$.

### 🟧 [8] Calcular a taxa de transferência de calor

**Objetivo:** obter a energia transferida por segundo antes de calcular a energia por minuto.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

Da dedução $q=\Delta T/R$:

$$
q=\frac{\Delta T}{R_{eq}}.
$$

| Símbolo | Valor e origem |
|---|---|
| $q$ | 🟧 [8] — a calcular |
| $\Delta T$ | $27\,\mathrm K$ — [7] |
| $R_{eq}$ | $0,003946820\,\mathrm{K/W}$ — [6] |

**Substituição:**

$$
q=\frac{27\,\mathrm K}{0,003946820\,\mathrm{K/W}}
$$

**Cálculo:**

$$
\boxed{[8]\quad q=6840,95\,\mathrm W}
$$

**Ligação:** $1\,\mathrm W=1\,\mathrm{J/s}$. Falta multiplicar a taxa pelo tempo de 60 segundos.

### 🟧 [9] ALÍNEA b) — Energia térmica transferida por minuto

**Objetivo:** calcular a **energia**, não apenas a taxa de transferência.

**Fórmula original — `Formulário.pdf`, p. 2:**

$$
q=\frac{\Delta Q}{\Delta t}
$$

**Isolamento:**

$$
\Delta Q=q\Delta t.
$$

| Símbolo | Valor e origem |
|---|---|
| $\Delta Q$ | 🟧 [9] — a calcular |
| $q$ | $6840,95\,\mathrm W=6840,95\,\mathrm{J/s}$ — [8] |
| $\Delta t$ | $1\,\mathrm{min}=60\,\mathrm s$ — ✅ (10) |

**Substituição:**

$$
\Delta Q=6840,95037\,\mathrm{J/s}\times60\,\mathrm s
$$

**Cálculo:**

$$
\boxed{[9]\quad\Delta Q=410457\,\mathrm J}
$$

**Resposta da alínea b):**

$$
\boxed{\Delta Q\approx4,10\times10^5\,\mathrm J\quad\text{em um minuto}}
$$

Também corresponde a cerca de $410\,\mathrm{kJ}$, mas a unidade SI principal é o joule.

---

### 🟧 [10] Calcular a diferença de temperatura em uma placa de vidro

**Objetivo:** chegar às temperaturas das duas faces que limitam a caixa de ar.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

Da dedução, em cada vidro:

$$
\Delta T_v=qR_v.
$$

| Símbolo | Valor e origem |
|---|---|
| $\Delta T_v$ | 🟧 [10] — a calcular |
| $q$ | $6840,95037\,\mathrm W$ — [8] |
| $R_v$ | $0,00035842294\,\mathrm{K/W}$ — [2] |

**Substituição:**

$$
\Delta T_v=6840,95037\times0,00035842294
$$

**Cálculo:**

$$
\boxed{[10]\quad\Delta T_v=2,451954\,\mathrm K}
$$

**Ligação:** as duas placas são iguais, logo a queda de temperatura através de cada uma é igual sob **(X)**.

### 🟧 [11] Calcular a temperatura da interface vidro exterior/ar

**Objetivo:** determinar a temperatura da **face interior da placa de vidro exterior**, que toca na caixa de ar.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

A temperatura aumenta da face exterior fria ($-5\,^{\circ}\mathrm C$) para a interface com o ar:

$$
T_1=T_{ext}+\Delta T_v.
$$

| Símbolo | Valor e origem |
|---|---|
| $T_1$ | 🟧 [11] — a calcular |
| $T_{ext}$ | $-5\,^{\circ}\mathrm C$ — ✅ (5) |
| $\Delta T_v$ | $2,451954\,\mathrm K$ — [10] |

**Substituição e cálculo:**

$$
T_1=-5+2,451954
$$

$$
\boxed{[11]\quad T_1=-2,548046\,^{\circ}\mathrm C}
$$

**Ligação:** esta é a temperatura da face **fria** da caixa de ar.

### 🟧 [12] Calcular a temperatura da interface ar/vidro interior

**Objetivo:** determinar a temperatura da **face exterior da placa de vidro interior**, junto ao ar.

**Fórmulas originais — `Formulário.pdf`, p. 2:**

$$
R=\frac{\Delta x}{kA},\qquad q=kA\frac{\Delta T}{\Delta x}.
$$

A partir da face da sala a $22\,^{\circ}\mathrm C$, a temperatura desce $\Delta T_v$ até à interface com o ar:

$$
T_2=T_{int}-\Delta T_v.
$$

| Símbolo | Valor e origem |
|---|---|
| $T_2$ | 🟧 [12] — a calcular |
| $T_{int}$ | $22\,^{\circ}\mathrm C$ — ✅ (6) |
| $\Delta T_v$ | $2,451954\,\mathrm K$ — [10] |

**Substituição e cálculo:**

$$
T_2=22-2,451954
$$

$$
\boxed{[12]\quad T_2=19,548046\,^{\circ}\mathrm C}
$$

**Ligação:** temos agora as temperaturas-limite do ar, mas ainda precisamos de uma hipótese para determinar a temperatura num **ponto interior** dessa camada.

### 🟧 [13] ALÍNEA c) — Temperatura a meia distância na caixa de ar

**Objetivo:** estimar a temperatura indicada pelo sensor a metade dos $3,0\,\mathrm{cm}$ de ar.

**Fórmula original de condução — `Formulário.pdf`, p. 2:**

$$
q=kA\frac{\Delta T}{\Delta x}.
$$

Esta fórmula permite um **perfil linear de temperatura** numa camada plana de condutividade constante, **se o transporte for representado por condução unidimensional estacionária**. A convecção real pode alterar esse perfil. Por isso, para este passo acrescentamos explicitamente a hipótese **(Z)**: **perfil aproximadamente simétrico/linear no ar**.

Pela relação geométrica da média num perfil linear:

$$
T_{meio}=\frac{T_1+T_2}{2}.
$$

**Valores e origem:**

| Símbolo | Valor e origem |
|---|---|
| $T_{meio}$ | 🟧 [13] — incógnita final, a calcular |
| $T_1$ | $-2,548046\,^{\circ}\mathrm C$ — [11] |
| $T_2$ | $19,548046\,^{\circ}\mathrm C$ — [12] |
| Posição | $e_a/2=0,030/2=0,015\,\mathrm m$ — ✅ (4) |
| Hipótese | **(Z)** — perfil simétrico/linear |

**Substituição:**

$$
T_{meio}=\frac{-2,548046+19,548046}{2}
$$

**Cálculo:**

$$
T_{meio}=\frac{17,000000}{2}
$$

$$
\boxed{[13]\quad T_{meio}=8,5\,^{\circ}\mathrm C}
$$

**Resposta da alínea c), condicionada à hipótese (Z):**

$$
\boxed{T_{meio}\approx8,5\,^{\circ}\mathrm C}
$$

> **Limitação essencial:** com convecção, as temperaturas das faces e o valor do coeficiente $h_a$ **não bastam para determinar rigorosamente a temperatura num ponto a meia distância**. O resultado de $8,5\,^{\circ}\mathrm C$ é o valor do **modelo simétrico/linear assumido**, não uma previsão demonstrada para o ar real em movimento.

---

## 6. Verificação e interpretação física

### 6.1. Unidades de resistência, taxa e energia

**Resistência térmica:**

$$
[R]=\frac{\mathrm m}{[\mathrm{W/(m\cdot K)}]\,\mathrm{m^2}}=\mathrm{K/W}.
$$

**Taxa de calor:**

$$
[q]=\frac{\mathrm K}{\mathrm{K/W}}=\mathrm W.
$$

**Energia em um minuto:**

$$
[\Delta Q]=\mathrm{J/s}\times\mathrm s=\mathrm J.
$$

### 6.2. Sentido físico e coerência das temperaturas

Da direita para a esquerda (sentido de saída de calor):

$$
22\,^{\circ}\mathrm C
> 19,548\,^{\circ}\mathrm C
> 8,5\,^{\circ}\mathrm C
> -2,548\,^{\circ}\mathrm C
> -5\,^{\circ}\mathrm C.
$$

Isto confirma que o calor flui da face mais quente para a mais fria.

A queda de temperatura no ar é:

$$
\Delta T_a=T_2-T_1=19,548046-(-2,548046)=22,096092\,\mathrm K.
$$

Somando as quedas:

$$
2,451954+22,096092+2,451954=27,000000\,\mathrm K.
$$

Corresponde a **[7]**.

### 6.3. Conferir a combinação da condução e convecção no ar

Sob **(Y)**, a contribuição da condução no vão é:

$$
q_{cond}=\frac{k_aA}{e_a}\Delta T_a
=\frac{0,024\times12}{0,030}\times22,096092
\approx212,12\,\mathrm W.
$$

A contribuição da convecção é:

$$
q_{conv}=h_aA\Delta T_a
=25\times12\times22,096092
\approx6628,83\,\mathrm W.
$$

As duas contribuições somam-se:

$$
q_a=q_{cond}+q_{conv}\approx212,12+6628,83
=6840,95\,\mathrm W,
$$

que coincide com **[8]**. Assim, os cálculos são internamente coerentes **dentro do modelo assumido**.

### 6.4. O que fica determinado e o que depende de hipóteses

- Com as hipóteses **(X)** e **(Y)**, o exercício fornece os valores numéricos das alíneas **a)** e **b)**.
- A alínea **c)** não fica rigorosamente determinada pelo coeficiente de convecção isoladamente. O valor indicado é **condicional a (Z)**.
- Uma previsão rigorosa do perfil real de temperatura no ar exigiria informação sobre circulação do ar, orientação da janela, condições nas superfícies e um modelo de convecção mais detalhado, que o enunciado não fornece.

---

## 7. Resumo para o exame

| Questão | Resposta |
|---|---|
| **Matéria?** | Condução e convecção térmicas; resistências em série e em paralelo; taxa de transferência e energia. |
| **Fórmulas?** | $R=\Delta x/(kA)$, $R=1/(hA)$, $q=kA\Delta T/\Delta x$, $q=hA\Delta T$, $q=\Delta Q/\Delta t$, todas de `Formulário.pdf`, p. 2. |
| **Hipóteses?** | **(X)** estacionário/unidimensional; **(Y)** condução e convecção do ar combinadas em paralelo; **(Z)** perfil simétrico/linear no ar. |
| **Alínea a)** | 🟧 **[6]** $R_{eq}\approx3,95\times10^{-3}\,\mathrm{K/W}$. |
| **Alínea b)** | 🟧 **[9]** $\Delta Q\approx4,10\times10^5\,\mathrm J$ em um minuto. |
| **Alínea c)** | 🟧 **[13]** $T_{meio}\approx8,5\,^{\circ}\mathrm C$ **sob (Z)**. |

**O que memorizar:**

1. Para camadas sucessivas, as resistências **em série** somam-se.
2. Quando duas contribuições de calor ligam as **mesmas faces**, à mesma diferença térmica, as **taxas** somam-se; as resistências equivalentes podem ser combinadas em paralelo **se o modelo físico o justificar**.
3. **Potência** em watts não é **energia** em joules: para um minuto, multiplicar a taxa por `60 s`.
4. Uma resistência equivalente determina a **taxa global**, mas **não garante o perfil de temperatura no interior de um fluido com convecção**.

**Critério central:** cada fórmula foi justificada por palavras e valores do enunciado; cada resultado tem origem e referência; as hipóteses estão separadas dos dados demonstrados.
