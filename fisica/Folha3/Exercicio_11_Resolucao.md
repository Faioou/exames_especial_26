![alt text](image-11.png)
![alt text](image-10.png)
## 1. Esboço visual — O que tenho? Onde? O que procuro?

O primário (azul) está ligado à fonte de corrente alternada (CA); o secundário (verde) alimenta os equipamentos da habitação. O núcleo permite o acoplamento magnético entre os enrolamentos, sem ligação elétrica direta entre os dois circuitos neste esquema.

- **Alínea a):** 🟧 [1] $N_P/N_S$ = ? — razão entre os números de espiras.
- **Alínea b):** 🟧 [2] $I_P$ = ? — corrente eficaz no primário; 🟧 [3] $I_S$ = ? — corrente eficaz no secundário.
- **Alínea c):** 🟧 [4] $R_S$ = ? — resistência equivalente da carga; 🟧 [5] $R_P$ = ? — resistência equivalente da carga vista do primário.

A representação é simbólica: o número de arcos desenhados não indica o número de espiras real. As correntes são alternadas e não lhes atribuímos um sentido instantâneo, pois o enunciado fornece valores eficazes. Não são fornecidos o material nem as dimensões do núcleo. A representação da habitação por uma resistência é uma **hipótese**, não um facto expresso no enunciado.

## 2. Fundamentação exclusivamente a partir do enunciado

**Matéria:** Temática 3 — Transformador ideal; Temática 2 — Lei de Ohm e potência elétrica.

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um transformador (ideal)» | Transformador sem perdas no modelo ideal | Permite aplicar a relação entre tensões e espiras, a relação entre correntes e espiras e a igualdade das potências. |
| «opera a 8,5 kV no circuito primário» | ✅ (1) $V_P=8,5\ \mathrm{kV}$ | Tensão de entrada, necessária à razão de espiras e ao cálculo da corrente e da resistência equivalente do primário. |
| «fornece uma tensão no circuito secundário de 120 V» | ✅ (2) $V_S=120\ \mathrm{V}$ | Tensão de saída, necessária à razão de espiras e aos cálculos no secundário. |
| «(valores eficazes)» | ✅ (3) Tensões eficazes (RMS), não valores máximos | Utilizamos tensões e correntes eficazes coerentes. Não é necessário converter para amplitudes. |
| «a uma série de equipamentos» | O secundário alimenta vários equipamentos; não indica o tipo de ligação entre eles | Podemos representar a instalação por uma carga equivalente no modelo resistivo. A palavra «série» significa aqui um conjunto de equipamentos; não prova uma associação elétrica em série. |
| «A taxa de consumo de energia numa habitação é 78 kW» | ✅ (4) $P_{cons}=78\ \mathrm{kW}$ | Uma taxa de consumo de energia é potência. O transformador ideal transmite esta potência sem perdas; permite utilizar $P=VI$ se a carga for resistiva. |
| «Qual a razão entre o número de espiras no primário e no secundário?» | 🟧 [1] $N_P/N_S$ = a calcular | Relação entre tensões e espiras do transformador ideal. |
| «Qual a corrente (eficaz) no circuito primário e secundário?» | 🟧 [2] $I_P$ e 🟧 [3] $I_S$ = a calcular | Igualdade de potências e expressão $P=VI$, no modelo resistivo. |
| «Qual a resistência da carga no circuito secundário e no primário?» | 🟧 [4] $R_S$ e 🟧 [5] $R_P$ = a calcular | Lei de Ohm aplicada à carga equivalente de cada lado, após determinar as correntes. |

### 2.1. Conceitos confirmados nas sebentas

As páginas indicadas são as páginas físicas dos PDF, não os números dos diapositivos.

| Documento | Localização | Conceito relevante |
|---|---|---|
| `aula_6_7.pdf` | p. 7, diapositivo 28 — Transformador Ideal | O professor representa o núcleo e os dois enrolamentos, relaciona as tensões com os números de espiras e estabelece a igualdade das potências. |
| `Aula 4_5.pdf` | p. 2, diapositivos 5 e 6 — Lei de Ohm e resistência num condutor | Relação entre tensão, corrente e resistência. |
| `Aula 4_5.pdf` | p. 2, diapositivo 8 — Efeito de Joule | Potência elétrica e potência dissipada num elemento resistivo; $P=VI$ e aplicação da Lei de Ohm. |
| `1_aula inicial.pdf` | p. 10, diapositivo 19 — Prefixos | O prefixo kilo (k) significa $10^3$. |

**Espira:** uma volta do fio que constitui um enrolamento. A razão entre espiras não nos diz quantas espiras existem individualmente.

**Potência:** energia transferida por unidade de tempo. O formulário apresenta $P=\Delta E/\Delta t$ na p. 1. Os 78 kW já representam uma potência; não é necessário escolher um tempo nem calcular uma energia.

**Valor eficaz (RMS):** valor de tensão ou corrente alternada que, numa resistência, tem o mesmo efeito térmico que o correspondente valor contínuo. Não se deve dividir os valores dados por $\sqrt{2}$, pois já são eficazes.

**Resistência vista do primário:** resistência equivalente que a fonte «vê» à entrada do transformador devido à carga ligada ao secundário. Não é a resistência óhmica do fio do enrolamento primário; num transformador ideal, as perdas óhmicas dos enrolamentos são desprezadas.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Transformador ideal, sem perdas e com acoplamento magnético ideal — condição explícita | «transformador (ideal)» | Relações entre espiras, tensões e correntes; conservação da potência. |
| (Y) | Carga equivalente puramente resistiva (fator de potência unitário) | O exercício pede resistências e fornece potência em kW, mas não fornece dados reativos nem fator de potência. É a interpretação simplificada compatível com a matéria e com a solução dada. | Aplicar $P=VI$ aos valores eficazes e $V=RI$ para determinar as resistências. |
| (Z) | Os 78 kW são a potência total consumida pelos equipamentos alimentados pelo secundário, sem perdas adicionais relevantes nas ligações | A descrição liga a alimentação dos equipamentos ao consumo da habitação | Identificar $P_S=P_{cons}$ e a tensão da carga com $V_S$. |
| (W) | Regime de funcionamento convencional em CA, com grandezas eficazes coerentes | O enunciado especifica valores eficazes e refere um transformador | Usar as relações ideais com valores eficazes sem escolher uma fase ou um instante. |

**Limitação importante:** ser ideal não significa que um transformador transforme qualquer carga em carga puramente resistiva. Se os equipamentos apresentarem efeitos reativos e o fator de potência não for unitário, a potência ativa de 78 kW não basta para determinar as correntes eficazes ou as resistências equivalentes pretendidas. O enunciado não indica esse fator. Assim, a alínea a) é determinada independentemente da hipótese (Y), enquanto as respostas numéricas de b) e c) são condicionadas a essa hipótese. Não recorremos a fórmulas de impedância ou potência em CA que não estejam no formulário.

**Outros dados indeterminados:** os números absolutos de espiras, frequência, material e dimensões do núcleo, número e ligação dos equipamentos. Não são necessários para a resolução no modelo adotado.

## 4. Fórmulas do formulário, símbolos SI e tabelas de aplicação

Todas as fórmulas físicas utilizadas nos cálculos seguintes estão em `Formulário.pdf`, **página 1**. As relações adicionais são deduções algébricas dessas expressões.

### 4.1. F1 — Relação entre tensões e espiras

**Expressão original (p. 1):**

$$\frac{V_P}{V_S}=\frac{N_P}{N_S}$$

**Justificação:** transformador ideal (X), tensões conhecidas ✅ (1), ✅ (2) e eficazes ✅ (3), condições (W). A alínea a) pede precisamente o membro direito da expressão.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_P$ | Tensão eficaz do primário | V |
| $V_S$ | Tensão eficaz do secundário | V |
| $N_P$ | Número de espiras do primário | 1 (adimensional) |
| $N_S$ | Número de espiras do secundário | 1 (adimensional) |
| $n=N_P/N_S$ | Razão entre espiras (abreviatura algébrica) | 1 (adimensional) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_P$ | V | V | 8,5 kV, a converter, ✅ (1) |
| $V_S$ | V | V | 120, ✅ (2) |
| $N_P$ | 1 | 1 | Não fornecido individualmente |
| $N_S$ | 1 | 1 | Não fornecido individualmente |
| $n$ | 1 | 1 | 🟧 [1] a calcular |

### 4.2. F2 — Igualdade de potências no transformador ideal

**Expressão original (p. 1):**

$$P_P=P_S$$

**Justificação:** «transformador (ideal)», condição (X); consumo de potência ✅ (4) e condição (Z). A potência entregue à carga é a potência recebida pelo primário, porque não há perdas no modelo. A igualdade é de potências médias no regime considerado (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P_P$ | Potência recebida no primário | W |
| $P_S$ | Potência entregue pelo secundário | W |
| $P_{cons}$ | Potência consumida pela habitação (notação adotada) | W |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P_{cons}$ | W | W | 78 kW, a converter, ✅ (4) |
| $P_S$ | W | W | Igual a $P_{cons}$ por (Z) |
| $P_P$ | W | W | Igual a $P_S$ por (X); valor numérico obtido após conversão de ✅ (4) |

### 4.3. F3 — Potência elétrica

**Expressão original (p. 1):**

$$P=VI$$

**Justificação:** o enunciado fornece uma potência ✅ (4) e as tensões ✅ (1), ✅ (2), pedindo correntes eficazes. A aplicação aos valores eficazes pressupõe a carga puramente resistiva (Y), condições (X), (Z), (W) e F2.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $P$ | Potência elétrica | W |
| $V$ | Tensão eficaz | V |
| $I$ | Corrente eficaz | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $P_P$ | W | W | Igual a $P_S$ (F2), ✅ (4) |
| $P_S$ | W | W | Potência da habitação, ✅ (4), (Z) |
| $V_P$ | V | V | 8,5 kV, a converter, ✅ (1) |
| $V_S$ | V | V | 120, ✅ (2) |
| $I_P$ | A | A | 🟧 [2] a calcular |
| $I_S$ | A | A | 🟧 [3] a calcular |

### 4.4. F4 — Lei de Ohm

**Expressão original (p. 1):**

$$V=RI$$

**Justificação:** a alínea c) pede a resistência da carga; as tensões ✅ (1), ✅ (2) e as correntes a obter em b) permitem determiná-la. Aplicável ao modelo equivalente resistivo (Y), com (X), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Tensão eficaz | V |
| $R$ | Resistência equivalente | $\Omega$ |
| $I$ | Corrente eficaz | A |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V_S$ | V | V | 120, ✅ (2) |
| $I_S$ | A | A | 🟧 [3] a calcular |
| $R_S$ | Ω | Ω | 🟧 [4] a calcular |
| $V_P$ | V | V | 8,5 kV, a converter, ✅ (1) |
| $I_P$ | A | A | 🟧 [2] a calcular |
| $R_P$ | Ω | Ω | 🟧 [5] a calcular |

### 4.5. F5 — Relação entre correntes e espiras (para verificação)

**Expressão original (p. 1):**

$$\frac{i_P}{i_S}=\frac{N_S}{N_P}$$

O formulário usa $i$ minúsculo; usamos $I$ maiúsculo para representar o valor eficaz. A relação aplica-se aos valores eficazes em condições ideais (X), (W). Justificação: o enunciado refere um transformador ideal e pede a razão de espiras e as correntes. Podemos verificar se os resultados obtidos por F1, F2 e F3 respeitam também F5.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $i_P$, $I_P$ | Corrente no primário; $I_P$ eficaz | A |
| $i_S$, $I_S$ | Corrente no secundário; $I_S$ eficaz | A |
| $N_P$ | Número de espiras do primário | 1 |
| $N_S$ | Número de espiras do secundário | 1 |
| $n=N_P/N_S$ | Razão de espiras | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_P$ | A | A | 🟧 [2] a calcular |
| $I_S$ | A | A | 🟧 [3] a calcular |
| $N_P$ | 1 | 1 | Indeterminado individualmente |
| $N_S$ | 1 | 1 | Indeterminado individualmente |
| $n$ | 1 | 1 | 🟧 [1] a calcular |

## 5. Tabelas por objeto e conversões

Primeiro convertemos apenas os dados conhecidos para SI. As conversões não representam novas incógnitas; conservam as referências ✅ (1) e ✅ (4). Mantemos a precisão até à resposta final.

**Relação de conversão:** $1\ \mathrm{kV}=10^3\ \mathrm{V}$ e $1\ \mathrm{kW}=10^3\ \mathrm{W}$ (prefixo kilo, `1_aula inicial.pdf`, p. 10, diap. 19).

### 5.1. Primário

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão eficaz | $V_P$ | 8,5 kV ✅ (1) | $8,5\times1000\ \mathrm{V}$ | 8500 V |
| Corrente eficaz | $I_P$ | 🟧 [2] | F3, em b) | A calcular |
| Número de espiras | $N_P$ | Não fornecido | Não necessário individualmente | Indeterminado |
| Resistência equivalente | $R_P$ | 🟧 [5] | F4, em c) | A calcular |

### 5.2. Secundário

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Tensão eficaz | $V_S$ | 120 V ✅ (2) | Já em SI | 120 V |
| Corrente eficaz | $I_S$ | 🟧 [3] | F3, em b) | A calcular |
| Número de espiras | $N_S$ | Não fornecido | Não necessário individualmente | Indeterminado |

### 5.3. Habitação — carga equivalente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência consumida | $P_{cons}$ | 78 kW ✅ (4) | $78\times1000\ \mathrm{W}$ | 78 000 W |
| Tensão da carga | $V_S$ | ✅ (2), (Z) | Identificação com tensão secundária | 120 V |
| Corrente na carga | $I_S$ | 🟧 [3], (Z) | F3, em b) | A calcular |
| Resistência equivalente | $R_S$ | 🟧 [4], (Y) | F4, em c) | A calcular |

### 5.4. Conjunto — transformador ideal

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Razão de espiras | $n=N_P/N_S$ | 🟧 [1] | F1, em a) | A calcular |
| Potência secundária | $P_S$ | ✅ (4), (Z) | $P_S=P_{cons}=78\,000\ \mathrm W$ | 78 000 W |
| Potência primária | $P_P$ | (X), F2 | $P_P=P_S=78\,000\ \mathrm W$ | 78 000 W |

A sequência é: 🟧 [1] razão de espiras → 🟧 [2] corrente primária → 🟧 [3] corrente secundária → 🟧 [4] resistência secundária → 🟧 [5] resistência primária.

## 6. Resolução — fórmula primeiro em cada conta

### Alínea a) Qual a razão entre o número de espiras no primário e no secundário?

#### 🟧 [1] Calcular a razão de espiras

**Objetivo:** saber quantas vezes o número de espiras do primário é maior do que o do secundário. Não se pedem os números absolutos de espiras.

**1. Fórmula original — F1, Formulário.pdf, p. 1:**

$$\frac{V_P}{V_S}=\frac{N_P}{N_S}$$

Justificação: ✅ (1), ✅ (2), ✅ (3), transformador ideal (X), (W). Isolamos a razão pedida, que já aparece na igualdade:

$$n=\frac{N_P}{N_S}=\frac{V_P}{V_S}$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $V_P$ | V | 8500 | ✅ (1), conversão da secção 5.1 |
| $V_S$ | V | 120 | ✅ (2) |
| $N_P$ | 1 | Não fornecido | Enunciado |
| $N_S$ | 1 | Não fornecido | Enunciado |
| $n$ | 1 | A calcular | 🟧 [1] |

**3. Substituição:**

$$n=\frac{8500\ \mathrm V}{120\ \mathrm V}$$

**4. Cálculos:**

$$n=\frac{850}{12}=\frac{425}{6}=70,833333\ldots$$

A unidade volt cancela-se: $\mathrm{V/V}=1$.

**5. Resultado [1]:**

$$\boxed{\frac{N_P}{N_S}\approx70,83\approx71}$$

É uma razão adimensional. O primário tem aproximadamente 71 vezes o número de espiras do secundário. Como a tensão diminui, trata-se de um transformador **abaixador de tensão**.

**Resposta da alínea a):** $N_P/N_S\approx71$. Coincide com o professor por arredondamento à unidade. A razão não arredondada será conservada na verificação.

**6. Próximo passo:** determinar as correntes a partir das potências e das tensões.

---

### Alínea b) Qual a corrente eficaz no circuito primário e secundário?

#### 🟧 [2] Calcular a corrente eficaz no primário

**Objetivo:** determinar a intensidade eficaz da corrente fornecida pela fonte ao primário.

**1. Fórmulas originais — F2 e F3, Formulário.pdf, p. 1:**

$$P_P=P_S$$

$$P=VI$$

Justificação: ✅ (1), ✅ (3), ✅ (4) e hipóteses (X), (Y), (Z), (W).

O secundário entrega à habitação a potência consumida, logo $P_S=P_{cons}$. Pela idealidade, $P_P=P_S$. Podemos escrever $P_P=P_{cons}$.

Aplicando F3 ao primário:

$$P_P=V_PI_P$$

Dividimos os dois membros por $V_P$, que não é nulo:

$$I_P=\frac{P_P}{V_P}$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $P_{cons}$ | W | 78 000 | ✅ (4), conversão da secção 5.3 |
| $P_S$ | W | 78 000 | Igual a $P_{cons}$ por (Z) |
| $P_P$ | W | 78 000 | Igual a $P_S$ por F2, (X) |
| $V_P$ | V | 8500 | ✅ (1), secção 5.1 |
| $I_P$ | A | A calcular | 🟧 [2] |

**3. Substituição:**

$$I_P=\frac{78\,000\ \mathrm W}{8500\ \mathrm V}$$

**4. Cálculos:**

$$I_P=\frac{780}{85}\ \mathrm A=\frac{156}{17}\ \mathrm A$$

$$I_P=9,176470588\ldots\ \mathrm A$$

Como $\mathrm{W=V\,A}$, a unidade $\mathrm{W/V}$ é o ampere.

**5. Resultado [2]:**

$$\boxed{I_P\approx9,2\ \mathrm A}$$

Conservamos $156/17\ \mathrm A$ para a alínea c). O valor é eficaz, não indica um sentido instantâneo da corrente.

**6. Próximo passo:** calcular a corrente do secundário com a mesma potência, mas uma tensão diferente.

#### 🟧 [3] Calcular a corrente eficaz no secundário

**Objetivo:** determinar a corrente eficaz que atravessa a instalação alimentada pelo transformador.

**1. Fórmula original — F3, Formulário.pdf, p. 1:**

$$P=VI$$

Justificação: ✅ (2), ✅ (3), ✅ (4); condições (Y), (Z), (W). No secundário:

$$P_S=V_SI_S\quad\Rightarrow\quad I_S=\frac{P_S}{V_S}$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $P_S$ | W | 78 000 | ✅ (4), secção 5.4, (Z) |
| $V_S$ | V | 120 | ✅ (2) |
| $I_S$ | A | A calcular | 🟧 [3] |

**3. Substituição:**

$$I_S=\frac{78\,000\ \mathrm W}{120\ \mathrm V}$$

**4. Cálculos:**

$$I_S=\frac{7800}{12}\ \mathrm A=650\ \mathrm A$$

**5. Resultado [3]:**

$$\boxed{I_S=650\ \mathrm A}$$

A corrente secundária é maior porque, no modelo ideal resistivo, a mesma potência é entregue a uma tensão inferior.

**Resposta da alínea b), condicionada a (Y):** $\boxed{I_P\approx9,2\ \mathrm A;\quad I_S=650\ \mathrm A}$. Ambos os resultados coincidem com os do professor.

**6. Próximo passo:** usar as correntes e as tensões de cada circuito na Lei de Ohm.

---

### Alínea c) Qual a resistência da carga no circuito secundário e no primário?

#### 🟧 [4] Calcular a resistência equivalente do secundário

**Objetivo:** determinar o valor da resistência única equivalente a todos os equipamentos no modelo resistivo (Y). Não estamos a calcular a resistência do fio do secundário.

**1. Fórmula original — F4, Formulário.pdf, p. 1:**

$$V=RI$$

Justificação: ✅ (2), resultado [3] e hipóteses (Y), (Z), (W). Aplicamos a Lei de Ohm à carga:

$$V_S=R_SI_S$$

Dividimos por $I_S\neq0$:

$$R_S=\frac{V_S}{I_S}$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $V_S$ | V | 120 | ✅ (2) |
| $I_S$ | A | 650 | 🟧 [3] |
| $R_S$ | Ω | A calcular | 🟧 [4] |

**3. Substituição:**

$$R_S=\frac{120\ \mathrm V}{650\ \mathrm A}$$

**4. Cálculos:**

$$R_S=\frac{12}{65}\ \Omega=0,1846153846\ldots\ \Omega$$

Como $\mathrm{V/A}=\Omega$, a unidade é o ohm.

**5. Resultado [4]:**

$$\boxed{R_S\approx0,18\ \Omega}$$

Esta resistência equivalente é pequena porque a instalação, no modelo, consome uma corrente elevada a 120 V.

**6. Próximo passo:** determinar a resistência equivalente que a fonte vê no primário.

#### 🟧 [5] Calcular a resistência equivalente do primário

**Objetivo:** saber qual resistência equivalente, se ligada diretamente à fonte, produziria a mesma relação entre tensão e corrente na entrada do transformador ideal com carga resistiva.

**1. Fórmula original — F4, Formulário.pdf, p. 1:**

$$V=RI$$

Justificação: ✅ (1), resultado [2] e hipóteses (X), (Y), (Z), (W). Para o circuito equivalente visto do primário:

$$V_P=R_PI_P\quad\Rightarrow\quad R_P=\frac{V_P}{I_P}$$

**2. Valores e origem:**

| Símbolo | Unidade SI | Valor | Origem |
|---|---|---|---|
| $V_P$ | V | 8500 | ✅ (1), secção 5.1 |
| $I_P$ | A | $156/17=9,176470588\ldots$ | 🟧 [2], sem arredondamento |
| $R_P$ | Ω | A calcular | 🟧 [5] |

**3. Substituição:**

$$R_P=\frac{8500\ \mathrm V}{(156/17)\ \mathrm A}$$

**4. Cálculos:**

$$R_P=8500\times\frac{17}{156}\ \Omega$$

$$R_P=\frac{144\,500}{156}\ \Omega=926,28205128\ldots\ \Omega$$

Arredondando a dois algarismos significativos:

$$R_P\approx9,3\times10^2\ \Omega$$

**5. Resultado [5]:**

$$\boxed{R_P\approx930\ \Omega}$$

**Resposta da alínea c), condicionada a (Y):** $\boxed{R_S\approx0,18\ \Omega;\quad R_P\approx930\ \Omega}$. Coincide com o professor após arredondamento. Na solução fornecida, o professor escreve primeiro $R_P$ e depois $R_S$; aqui seguimos a ordem em que as resistências são pedidas no enunciado.

**6. Próximo passo:** verificar que as relações ideais e as unidades são coerentes com os resultados, usando os valores não arredondados.

## 7. Verificação e interpretação física

### 7.1. Relação entre correntes e espiras

**Fórmula original F5 (Formulário.pdf, p. 1):**

$$\frac{i_P}{i_S}=\frac{N_S}{N_P}$$

Com valores eficazes e não nulos, podemos inverter os dois membros:

$$\frac{I_S}{I_P}=\frac{N_P}{N_S}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $I_S$ | A | 650, [3] |
| $I_P$ | A | $156/17$, [2] |
| $N_P$, $N_S$ | 1 | Individuais indeterminados |
| $n$ | 1 | $425/6$, [1] |

$$\frac{I_S}{I_P}=\frac{650\ \mathrm A}{(156/17)\ \mathrm A}=\frac{11\,050}{156}=70,833333\ldots$$

Confirma [1]. A corrente aumenta na mesma razão em que a tensão diminui.

### 7.2. Conservação da potência

**Fórmulas originais F3 e F2 (Formulário.pdf, p. 1):**

$$P=VI\qquad P_P=P_S$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $V_P$ | V | 8500, ✅ (1) |
| $I_P$ | A | $156/17$, [2] |
| $V_S$ | V | 120, ✅ (2) |
| $I_S$ | A | 650, [3] |
| $P_P$, $P_S$ | W | A confirmar, ✅ (4), (X), (Z) |

$$P_P=8500\times\frac{156}{17}\ \mathrm{V\,A}=78\,000\ \mathrm W$$

$$P_S=120\times650\ \mathrm{V\,A}=78\,000\ \mathrm W$$

Logo, $P_P=P_S$, como exige o modelo ideal resistivo. O transformador não cria energia.

### 7.3. Porque é que as resistências são tão diferentes?

A partir da Lei de Ohm F4 e das relações F1 e F5 (todas na p. 1 do formulário), podemos deduzir, sem acrescentar uma nova lei física:

$$R_P=\frac{V_P}{I_P},\qquad R_S=\frac{V_S}{I_S}$$

Dividindo as duas igualdades:

$$\frac{R_P}{R_S}=\frac{V_P/I_P}{V_S/I_S}=\frac{V_P}{V_S}\frac{I_S}{I_P}$$

Como F1 e F5 estabelecem que cada um dos dois fatores é $N_P/N_S$:

$$\frac{R_P}{R_S}=\left(\frac{N_P}{N_S}\right)^2$$

$$\boxed{R_P=\left(\frac{N_P}{N_S}\right)^2R_S}$$

Esta é uma dedução para a carga resistiva equivalente, não uma expressão adicional a procurar no formulário.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $N_P$, $N_S$ | 1 | Não fornecidos individualmente |
| $n=N_P/N_S$ | 1 | $425/6$, [1] |
| $R_S$ | Ω | $12/65$, [4] |
| $R_P$ | Ω | A confirmar, [5] |

$$R_P=\left(\frac{425}{6}\right)^2\frac{12}{65}\ \Omega=926,28205128\ldots\ \Omega$$

Confirma [5] por outro caminho algébrico. É a carga refletida para a entrada que apresenta uma resistência equivalente muito maior, não uma perda nos fios.

### 7.4. Unidades e coerência física

| Grandeza | Verificação dimensional | Interpretação |
|---|---|---|
| Razão de espiras | $\mathrm{V/V}=1$ | Adimensional e superior a 1; o transformador abaixa a tensão. |
| Correntes | $\mathrm{W/V=A}$ | Valores eficazes positivos; não são sentidos de circulação. |
| Resistências | $\mathrm{V/A}=\Omega$ | Ambas positivas; $R_P>R_S$ como previsto pela transformação da carga. |
| Potência | $\mathrm{V\,A=W}$ no modelo resistivo | Igual nos dois circuitos, sem perdas no modelo. |

A potência de 78 kW e os 650 A são elevados para uma habitação convencional, mas são dados/resultados do exercício. Não se altera a potência fornecida no enunciado para obter valores domésticos mais habituais. Em instalações reais, há limites de corrente, perdas e possíveis cargas não resistivas.

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| **Matéria?** | «transformador (ideal)», «circuito primário», «secundário», «taxa de consumo de energia», «resistência da carga». Temática 3 e Temática 2. |
| **Fórmulas?** | F1: $V_P/V_S=N_P/N_S$ para espiras; F2: $P_P=P_S$ por idealidade; F3: $P=VI$ para correntes sob (Y); F4: $V=RI$ para resistências; F5: $i_P/i_S=N_S/N_P$ para verificar. Todas na p. 1 do formulário. |
| **Hipóteses?** | (X) idealidade explícita; (Y) carga resistiva implícita; (Z) toda a potência consumida vem do secundário; (W) valores eficazes coerentes em CA. |

### Respostas por alínea

| Alínea | Referência | Resultado antes do arredondamento | Resposta final | Professor |
|---|---|---|---|---|
| a) | 🟧 [1] | $425/6$ | $N_P/N_S\approx71$ | 71 |
| b) | 🟧 [2] | $156/17\ \mathrm A$ | $I_P\approx9,2\ \mathrm A$ | 9,2 A |
| b) | 🟧 [3] | 650 A | $I_S=650\ \mathrm A$ | 650 A |
| c) | 🟧 [4] | $12/65\ \Omega$ | $R_S\approx0,18\ \Omega$ | 0,18 Ω |
| c) | 🟧 [5] | $144500/156\ \Omega$ | $R_P\approx930\ \Omega$ | 930 Ω |

Os resultados b) e c) são condicionados à carga resistiva; a alínea a) não depende dessa hipótese.

### O que memorizar?

- Ler com atenção qual é o numerador da razão pedida: primário sobre secundário, e não o inverso.
- Converter kV em V e kW em W multiplicando por $10^3$. Não confundir kW (potência) com kWh (energia).
- No transformador ideal a potência conserva-se. Uma tensão mais baixa implica corrente mais elevada para a mesma potência no modelo resistivo.
- A idealidade do transformador não prova que a carga seja resistiva. Para usar diretamente $P=VI$ com valores eficazes, explicitar a hipótese correspondente.
- A resistência equivalente vista do primário não é a resistência do fio do enrolamento.
- Conservar os valores não arredondados nos cálculos intermédios. A resposta da alínea c) utiliza a corrente [2] exata, não 9,2 A.

## 9. Referências e abertura no VS Code

- `Formulário.pdf`, p. 1 — expressões de Lei de Ohm, potência e transformador ideal.
- `aula_6_7.pdf`, p. 7, diap. 28 — Transformador Ideal.
- `Aula 4_5.pdf`, p. 2, diap. 5, 6 e 8 — Lei de Ohm, resistência e potência.
- `1_aula inicial.pdf`, p. 10, diap. 19 — prefixos SI.

Extrair o ZIP para uma pasta, mantendo o ficheiro Markdown e `Esquema_Exercicio.png` lado a lado. Abrir o Markdown no VS Code e pressionar **Ctrl + Shift + V**. As equações estão escritas em LaTeX com delimitadores `$...$` e `$$...$$` para a pré-visualização Markdown com matemática ativada.
