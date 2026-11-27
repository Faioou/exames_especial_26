# Exercício 16 — Eletrostática: trabalho e energia potencial

![Esboço visual](Esquema_Exercicio_16_Eletrostatica.png)

**Temática 1 — Cargas elétricas, campo elétrico e potencial eletrostático (aulas 2 e 3).**

O esquema representa o movimento de A para B. A força elétrica aponta para a direita, embora a partícula se desloque para a esquerda e para baixo. Na alínea c), a seta gravítica é uma hipótese de interpretação, não um dado explícito. O desenho não representa as forças à escala.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou dado da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula carregada positivamente, com carga q = 3,0×10⁻¹⁵ C» | ✅ (1) $q=+3,0\times10^{-15}\ \mathrm C$ | A força sobre uma carga num campo elétrico é $\vec F_e=q\vec E$; como $q>0$, tem o mesmo sentido do campo. |
| «campo elétrico uniforme de intensidade E = 2,0×10³ V/m» | ✅ (2) $E=2,0\times10^3\ \mathrm{V/m}$, com as setas da figura para a direita | O campo é constante em módulo, direção e sentido; por isso, a força elétrica também é constante e pode usar-se o produto escalar com o deslocamento total. |
| Figura: «4,0 cm» entre B e C | ✅ (3) distância horizontal $BC=4,0\ \mathrm{cm}$; B está à esquerda de A | Determina a componente horizontal do deslocamento A→B que entra no trabalho elétrico. |
| Figura: «3,0 cm» entre A e C | ✅ (4) distância vertical $AC=3,0\ \mathrm{cm}$; B está abaixo de A | Determina a componente vertical do deslocamento. É perpendicular ao campo elétrico; pode contribuir para o trabalho gravítico se este for considerado. |
| «Calcule a intensidade da força elétrica que atua sobre a partícula no interior do campo elétrico» | 🟧 [1] $F_e$: a calcular | Procura-se o módulo da força elétrica, não a força resultante de todas as interações. |
| «Qual o trabalho realizado pela força elétrica, quando a partícula se desloca de A para B?» | 🟧 [4] $W_e$: a calcular, de A (inicial) para B (final) | A força é constante; usar $W=\vec F\cdot\vec d$. O trabalho tem sinal e não depende do comprimento da trajetória curva neste caso. |
| «Considere agora que a partícula tem de massa 200×10⁻¹² g» | ✅ (5) $m=200\times10^{-12}\ \mathrm g$ | A massa não afeta diretamente a energia potencial elétrica. A sua introdução sugere considerar também a interação gravítica, mas não a prova por si só. |
| «qual é a variação da energia potencial da partícula entre os pontos A e B?» | 🟧 [5] $\Delta U_e$ e, se se incluir gravidade, 🟧 [9] $\Delta U_g$, 🟧 [10] $\Delta U_{\rm total}$: a calcular | O trabalho de uma força conservativa é o oposto da variação da energia potencial associada. A expressão «energia potencial» não especifica se é apenas elétrica ou a soma elétrica e gravítica. |

**Respostas impressas:** a) $6,0\times10^{-12}\ \mathrm N$; b) $-2,4\times10^{-13}\ \mathrm J$; c) $1,8\times10^{-13}\ \mathrm J$. São referências para comparação final, não dados de entrada.

### 1.1 Conceitos necessários e fontes

- **Campo elétrico:** grandeza vetorial que indica a força elétrica por unidade de carga positiva. A força sobre uma carga negativa teria o sentido oposto. Sebenta `2_3_aulas_cargas_campos_potencial.pdf`, página 7, diapositivo 14 (definição $\vec E=\vec F_e/q_0$); página 11, diapositivo 22 (linhas de campo).
- **Trabalho de uma força:** transferência de energia associada à atuação de uma força durante um deslocamento. O sinal resulta da projeção do deslocamento na direção da força. Formulário, página 1, $W=\vec F\cdot\vec d$.
- **Energia potencial elétrica:** energia associada à posição de uma carga num campo elétrico. A força elétrica é conservativa: $\Delta U=U_f-U_i=-W$. Sebenta, página 14, diapositivo 27. O diapositivo 28 da mesma página relaciona trabalho, potencial elétrico e energia potencial.
- **Energia potencial gravítica:** para a interpretação alternativa da alínea c), estende-se o mesmo princípio de energia potencial às forças conservativas, agora à gravidade uniforme. O formulário não apresenta uma fórmula autónoma $U_g=mgh$; será deduzida a variação necessária usando a segunda lei de Newton e o trabalho de uma força constante. O valor de $g$ não consta do enunciado.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano: $+x$ para a direita e $+y$ para cima. A→B é o percurso pedido. | É uma escolha geométrica compatível com a figura. | Determinar sinais das componentes e dos trabalhos. |
| (Y) | Partícula com carga constante; campo elétrico prescrito, uniforme e independente da partícula. | A uniformidade está explícita; a constância da carga é o modelo usual da partícula. | Força elétrica constante e cálculo do trabalho através do deslocamento total. |
| (Z) | Para a interpretação de energia potencial total em c), inclui-se gravidade uniforme vertical para baixo, com $g=10\ \mathrm{m/s^2}$ como aproximação. | A massa e a diferença de altura são fornecidas, embora a gravidade e $g$ não sejam explicitamente indicados. | Permite calcular uma contribuição gravítica numérica. O resultado é condicionado a esta hipótese. |
| (T) | Em c), os únicos contributos de energia potencial considerados no modelo total são o elétrico e o gravítico. | Não são identificadas outras interações conservativas. | Somar as duas variações de energia potencial. |

**Importante:** a) e b) pedem exclusivamente a força elétrica e o seu trabalho, pelo que não exigem desprezar a gravidade para serem válidas. Em c), a resposta estritamente elétrica é determinada pelos dados; a resposta total depende de (Z) e (T). O esquema assume que a vertical da página representa a vertical física somente para a interpretação gravítica.

## 3. Fórmulas do formulário, unidades SI e aplicação

As expressões físicas de partida abaixo foram conferidas na **página 1 do `Formulário.pdf`**. As restantes relações são deduções algébricas, geométricas ou a aplicação do princípio de energia potencial a uma força conservativa, como indicado em cada passo.

### F1 — Força elétrica

$$\vec F=q\vec E$$

Justificação: ✅ (1), ✅ (2), (X), (Y). A carga e o campo elétrico são dados. Sebenta, p. 7, diap. 14.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | A calcular [1] |
| $q$ | C | C | $+3,0\times10^{-15}$, ✅ (1) |
| $\vec E$ | N/C | V/m | $2,0\times10^3\vec e_x$, ✅ (2), (X) |

### F2 — Trabalho de uma força constante

$$W=\vec F\cdot\vec d$$

Justificação: ✅ (2), (3), (4), pedido de trabalho A→B; (X), (Y) para a força elétrica, (Z) para a força gravítica. O ponto central é que o produto escalar seleciona apenas o deslocamento paralelo à força.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho (com sinal) | J |
| $\vec F$ | Força constante | N |
| $\vec d$ | Deslocamento final menos inicial | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_e,W_g$ | J | J | A calcular [4], [8] |
| $\vec F_e,\vec F_g$ | N | N | A calcular [1], [7] |
| $\vec d=\Delta x\vec e_x+\Delta y\vec e_y$ | m | m | A calcular [2], [3] a partir de ✅ (3), (4) |

O produto escalar em componentes é uma identidade matemática: $\vec F\cdot\vec d=F_x\Delta x+F_y\Delta y$ neste plano.

### F3 — Energia potencial elétrica e trabalho elétrico

Expressões originais do formulário:

$$E_p=qV\qquad W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (1), ✅ (2), pedido de energia potencial entre A e B; (X), (Y). O campo elétrico é conservativo (sebenta, p. 14, diap. 27–28).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ (aqui $U_e$) | Energia potencial elétrica | J |
| $q$ | Carga | C |
| $V,V_A,V_B$ | Potencial elétrico no ponto indicado | V |
| $W_{A\to B}$ | Trabalho da força elétrica | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $U_e(A),U_e(B)$ | J | J | Individuais indeterminadas, dependem da referência |
| $q$ | C | C | ✅ (1), $+3,0\times10^{-15}$ |
| $V_A,V_B$ | V | V | Não fornecidos; cancelam-se como potenciais individuais |
| $W_e$ | J | J | A calcular [4] |
| $\Delta U_e$ | J | J | A calcular [5] |

Dedução que será usada: $\Delta U_e=q(V_B-V_A)=-q(V_A-V_B)=-W_e$. A relação coincide com a sebenta, diapositivo 27. Não se necessita do valor absoluto de cada potencial.

### F4 — Segunda lei de Newton (para a interpretação gravítica)

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (5), (Z). Para caracterizar isoladamente a força gravítica considera-se a aceleração de queda livre $\vec a=\vec g$; desta forma, a força gravítica é $\vec F_g=m\vec g$. Isto não significa que a aceleração total da partícula seja $\vec g$, pois o campo elétrico também atua.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\sum_i\vec F_i$ | Soma vetorial das forças | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $\vec g$ | Aceleração de queda livre | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_g$ | N | N | A calcular [7] |
| $m$ | kg | kg | A converter [6], ✅ (5) |
| $\vec a$ (queda livre isolada), $\vec g$ | m/s² | m/s² | $-10\vec e_y$, hipótese (Z), não dado |

### F5 — Variação de energia potencial total

O formulário, p. 1, apresenta também:

$$\Delta E_C=-\Delta E_P$$

Esta é a conservação da energia mecânica no modelo de forças conservativas. A sebenta, p. 14, diap. 27, demonstra $\Delta U=-W$ para a força elétrica. Aplicando o mesmo conceito de energia potencial à gravidade uniforme, $\Delta U_g=-W_g$. Se ambas as interações forem consideradas, o trabalho total é a soma dos trabalhos; portanto $\Delta U_{\rm total}=\Delta U_e+\Delta U_g$. Não se assume que o trabalho elétrico sozinho seja o trabalho total.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Delta E_C$ | Variação da energia cinética | J |
| $\Delta E_P$ | Variação da energia potencial total no sistema conservativo | J |
| $W_g$ | Trabalho gravítico | J |
| $\Delta U_g,\Delta U_e,\Delta U_{\rm total}$ | Variações de energia potencial gravítica, elétrica e total | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Delta E_C$ | J | J | Não pedida; não se necessita de velocidade |
| $\Delta E_P=\Delta U_{\rm total}$ | J | J | A calcular [10] sob (Z), (T) |
| $W_g$ | J | J | A calcular [8] |
| $\Delta U_g$ | J | J | A calcular [9] |
| $\Delta U_e$ | J | J | A calcular [5] |

## 4. Tabelas por objeto e região — dados antes dos cálculos

### Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Carga | $q$ | ✅ (1) $+3,0\times10^{-15}$ C | Já em SI | $+3,0\times10^{-15}$ C |
| Massa (só c) | $m$ | ✅ (5) $200\times10^{-12}$ g | Multiplicar por $10^{-3}$ kg/g | A calcular [6] |
| Força elétrica | $\vec F_e$ | ✅ (1), (2) | F1 | A calcular [1] |
| Força gravítica | $\vec F_g$ | ✅ (5), (Z) | F4 | A calcular [7] |

### Região do campo elétrico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Módulo | $E$ | ✅ (2) $2,0\times10^3$ V/m | $1\ \mathrm{V/m}=1\ \mathrm{N/C}$ | $2,0\times10^3$ N/C |
| Direção e sentido | $\vec E$ | ✅ (2), figura | (X): direita é $+x$ | $2,0\times10^3\vec e_x$ N/C |
| Uniformidade | — | ✅ (2) | Campo constante | Mesmo vetor em A e B |

### Percurso e geometria

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Distância horizontal | $BC$ | ✅ (3) 4,0 cm | Converter cm em m e atribuir sinal a $\Delta x$ | A calcular [2] |
| Distância vertical | $AC$ | ✅ (4) 3,0 cm | Converter cm em m e atribuir sinal a $\Delta y$ | A calcular [3] |
| Deslocamento | $\vec d$ | A inicial, B final | Componentes final − inicial | A calcular [2], [3] |
| Trabalho elétrico | $W_e$ | A→B | F2 | A calcular [4] |

### Região gravítica e energia (alínea c, interpretação condicionada)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Aceleração gravítica | $\vec g$ | Não dada; (Z) | Escolha aproximada para a Terra | $-10\vec e_y$ m/s², hipótese |
| Trabalho gravítico | $W_g$ | (Z) | F2 | A calcular [8] |
| Variação elétrica | $\Delta U_e$ | F3 | Oposto de [4] | A calcular [5] |
| Variação gravítica | $\Delta U_g$ | (Z) | Oposto de [8] | A calcular [9] |
| Variação total | $\Delta U_{\rm total}$ | (T) | Soma das duas contribuições | A calcular [10] |

---

## 5. Resolução sequencial

### Alínea a) — Intensidade da força elétrica

#### 🟧 [1] Calcular a força elétrica

**Objetivo:** determinar módulo, direção e sentido da força que atua na carga.

**Fórmula original (F1, Formulário, p. 1):**

$$\vec F=q\vec E$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\vec F_e$ | N | A calcular [1] |
| $q$ | C | $+3,0\times10^{-15}$, ✅ (1) |
| $\vec E$ | N/C | $2,0\times10^3\vec e_x$, ✅ (2), (X), (Y) |

**Substituição:**

$$\vec F_e=(+3,0\times10^{-15}\ \mathrm C)(2,0\times10^3\ \mathrm{N/C})\vec e_x$$

**Cálculo:**

$$\vec F_e=(3,0\times2,0)\times10^{-15+3}\vec e_x\ \mathrm N$$

**Resultado [1]:**

$$\boxed{\vec F_e=+6,0\times10^{-12}\vec e_x\ \mathrm N}$$

A direção é horizontal e o sentido é para a direita, porque a carga é positiva. Não se confunde o sentido da força com o sentido do movimento: uma partícula pode deslocar-se contra uma força que a trava nessa componente.

**Resposta da alínea a):** $\boxed{F_e=6,0\times10^{-12}\ \mathrm N}$ — coincide com o professor. Este vetor será usado na alínea b).

### Alínea b) — Trabalho da força elétrica de A para B

#### 🟧 [2] Calcular a componente horizontal do deslocamento

**Objetivo:** determinar a distância projetada sobre a direção da força, com sinal.

**Relação geométrica e conversão:**

$$\Delta x=x_B-x_A,\qquad 1\ \mathrm{cm}=10^{-2}\ \mathrm m$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $x_A,x_B$ | m | Coordenadas absolutas não dadas; escolher $x_A=0$ e B à esquerda (X) |
| $BC$ | cm | 4,0, ✅ (3) |
| $\Delta x$ | m | A calcular [2] |

**Substituição e cálculo:**

$$\Delta x=-(4,0\ \mathrm{cm})\left(\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}\right)-0\ \mathrm m$$

**Resultado [2]:** $\boxed{\Delta x=-4,0\times10^{-2}\ \mathrm m}$.

O sinal negativo não pertence à distância $BC$ (que é positiva); pertence à componente do deslocamento. Falta a componente vertical.

#### 🟧 [3] Calcular a componente vertical do deslocamento

**Objetivo:** completar o vetor deslocamento e identificar a componente perpendicular ao campo.

**Relação geométrica e conversão:**

$$\Delta y=y_B-y_A,\qquad 1\ \mathrm{cm}=10^{-2}\ \mathrm m$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $y_A,y_B$ | m | Coordenadas absolutas não dadas; escolher $y_A=0$ e B abaixo (X) |
| $AC$ | cm | 3,0, ✅ (4) |
| $\Delta y$ | m | A calcular [3] |

**Substituição e cálculo:**

$$\Delta y=-(3,0\ \mathrm{cm})\left(\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}\right)-0\ \mathrm m$$

**Resultado [3]:** $\boxed{\Delta y=-3,0\times10^{-2}\ \mathrm m}$.

Com [2] e [3], o deslocamento é $\vec d=(-0,040\vec e_x-0,030\vec e_y)\ \mathrm m$. O comprimento do percurso curvo não é necessário para o trabalho de uma força constante.

#### 🟧 [4] Calcular o trabalho elétrico

**Objetivo:** aplicar o produto escalar, preservando o sinal do trabalho.

**Fórmula original (F2, Formulário, p. 1):**

$$W=\vec F\cdot\vec d$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $W_e$ | J | A calcular [4] |
| $\vec F_e$ | N | $6,0\times10^{-12}\vec e_x$, [1] |
| $\vec d$ | m | $-0,040\vec e_x-0,030\vec e_y$, [2], [3] |

**Substituição:**

$$W_e=(6,0\times10^{-12}\vec e_x\ \mathrm N)\cdot[(-0,040\vec e_x-0,030\vec e_y)\ \mathrm m]$$

**Cálculo:** como $\vec e_x\cdot\vec e_x=1$ e $\vec e_x\cdot\vec e_y=0$,

$$W_e=[(6,0\times10^{-12})(-4,0\times10^{-2})+0(-3,0\times10^{-2})]\ \mathrm{N\,m}$$

$$W_e=-24,0\times10^{-14}\ \mathrm J=-2,4\times10^{-13}\ \mathrm J$$

**Resultado [4] e resposta da alínea b):**

$$\boxed{W_e=-2,4\times10^{-13}\ \mathrm J}$$

Coincide com o professor. A força elétrica realiza trabalho negativo, porque a componente horizontal do deslocamento é contrária à força. A componente vertical não contribui. Este valor permite calcular diretamente a energia potencial elétrica em c).

### Alínea c) — Variação da energia potencial

#### 🟧 [5] Calcular a variação da energia potencial elétrica

**Objetivo:** determinar a resposta inequívoca se «energia potencial» se refere à energia potencial elétrica.

**Fórmulas originais (F3, Formulário, p. 1):**

$$E_p=qV,\qquad W_{A\to B}=q(V_A-V_B)$$

**Dedução:** pela definição de variação final menos inicial,

$$\Delta U_e=U_e(B)-U_e(A)=qV_B-qV_A=-q(V_A-V_B)=-W_e$$

Esta relação está confirmada diretamente na sebenta, p. 14, diap. 27 e 28.

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\Delta U_e$ | J | A calcular [5] |
| $U_e(A),U_e(B)$ | J | Indeterminadas individualmente; só a diferença é necessária |
| $q$ | C | $+3,0\times10^{-15}$, ✅ (1) |
| $V_A,V_B$ | V | Individuais indeterminados; a combinação $q(V_A-V_B)$ é [4] |
| $W_e$ | J | $-2,4\times10^{-13}$, [4] |

**Substituição e cálculo:**

$$\Delta U_e=-(-2,4\times10^{-13}\ \mathrm J)$$

**Resultado [5]:** $\boxed{\Delta U_e=+2,4\times10^{-13}\ \mathrm J}$.

A energia potencial elétrica aumenta porque a força elétrica realiza trabalho negativo. A massa não altera este resultado. Para interpretar a resposta impressa, investigamos agora a contribuição gravítica sob a hipótese (Z).

#### 🟧 [6] Converter a massa em quilogramas

**Objetivo:** aplicar o SI na segunda lei de Newton.

**Conversão:** $1\ \mathrm g=10^{-3}\ \mathrm{kg}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $m$ (dado) | g | $200\times10^{-12}$, ✅ (5) |
| $m$ (SI) | kg | A calcular [6] |

**Substituição e cálculo:**

$$m=(200\times10^{-12}\ \mathrm g)\frac{10^{-3}\ \mathrm{kg}}{1\ \mathrm g}=200\times10^{-15}\ \mathrm{kg}$$

**Resultado [6]:** $\boxed{m=2,0\times10^{-13}\ \mathrm{kg}}$.

A conversão de gramas para quilogramas acrescenta o fator $10^{-3}$. Usaremos a massa para calcular a força gravítica.

#### 🟧 [7] Calcular a força gravítica (hipótese Z)

**Objetivo:** obter o vetor peso sem introduzir uma fórmula física não deduzida do formulário.

**Fórmula original (F4, Formulário, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Para a queda livre isolada, a única força é a gravítica e a aceleração é $\vec g$. Daí $\vec F_g=m\vec g$. Por (Z), $\vec g=-10\vec e_y\ \mathrm{m/s^2}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\sum_i\vec F_i=\vec F_g$ (queda livre isolada) | N | A calcular [7] |
| $m$ | kg | $2,0\times10^{-13}$, [6] |
| $\vec a=\vec g$ (queda livre isolada) | m/s² | $-10\vec e_y$, hipótese (Z) |

**Substituição e cálculo:**

$$\vec F_g=(2,0\times10^{-13}\ \mathrm{kg})(-10\vec e_y\ \mathrm{m/s^2})$$

**Resultado [7]:** $\boxed{\vec F_g=-2,0\times10^{-12}\vec e_y\ \mathrm N}$.

O peso aponta para baixo. A sua componente é paralela à descida de A para B.

#### 🟧 [8] Calcular o trabalho gravítico de A para B

**Objetivo:** determinar a contribuição da gravidade para o trabalho total.

**Fórmula original (F2, Formulário, p. 1):**

$$W=\vec F\cdot\vec d$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $W_g$ | J | A calcular [8] |
| $\vec F_g$ | N | $-2,0\times10^{-12}\vec e_y$, [7], (Z) |
| $\vec d$ | m | $-0,040\vec e_x-0,030\vec e_y$, [2], [3] |

**Substituição:**

$$W_g=(-2,0\times10^{-12}\vec e_y\ \mathrm N)\cdot[(-0,040\vec e_x-0,030\vec e_y)\ \mathrm m]$$

**Cálculo:**

$$W_g=[0(-0,040)+(-2,0\times10^{-12})(-3,0\times10^{-2})]\ \mathrm{N\,m}$$

**Resultado [8]:** $\boxed{W_g=+6,0\times10^{-14}\ \mathrm J}$.

O trabalho gravítico é positivo porque o peso e a descida têm o mesmo sentido. Usaremos o seu oposto para obter a variação de energia potencial gravítica.

#### 🟧 [9] Calcular a variação de energia potencial gravítica

**Objetivo:** identificar a perda de energia potencial devido à descida.

**Fórmula original de conservação (F5, Formulário, p. 1):**

$$\Delta E_C=-\Delta E_P$$

A relação trabalho–energia potencial para uma força conservativa, explicada para a força elétrica na sebenta (p. 14, diap. 27), é aqui aplicada à gravidade uniforme: $\Delta U_g=-W_g$. Trata-se do princípio geral da energia potencial, e não da aplicação da expressão elétrica $qV$ à gravidade.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta E_C$ | J | Não é pedida; não é necessário calcular |
| $\Delta E_P$ | J | Variação de energia potencial no sistema conservativo |
| $\Delta U_g$ | J | A calcular [9] |
| $W_g$ | J | $+6,0\times10^{-14}$, [8], (Z) |

**Substituição e cálculo:**

$$\Delta U_g=-(+6,0\times10^{-14}\ \mathrm J)$$

**Resultado [9]:** $\boxed{\Delta U_g=-6,0\times10^{-14}\ \mathrm J}$.

A partícula perde energia potencial gravítica porque passa para uma altura inferior.

#### 🟧 [10] Calcular a variação total de energia potencial

**Objetivo:** somar as duas contribuições conservativas, de acordo com (Z), (T).

**Fórmulas de partida (Formulário, p. 1):**

$$W=\vec F\cdot\vec d,\qquad \Delta E_C=-\Delta E_P$$

Pela linearidade do produto escalar, o trabalho da soma das forças é a soma dos trabalhos. Aplicando $\Delta U=-W$ às duas forças conservativas, obtém-se:

$$\Delta U_{\rm total}=-(W_e+W_g)=\Delta U_e+\Delta U_g$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F=\vec F_e+\vec F_g$ | N | Componentes [1], [7]; não é necessário calcular módulo |
| $\vec d$ | m | [2], [3] |
| $W_e,W_g$ | J | $-2,4\times10^{-13}$ [4]; $+6,0\times10^{-14}$ [8] |
| $\Delta E_C$ | J | Não pedida |
| $\Delta E_P=\Delta U_{\rm total}$ | J | A calcular [10] |
| $\Delta U_e$ | J | $+2,4\times10^{-13}$, [5] |
| $\Delta U_g$ | J | $-6,0\times10^{-14}$, [9] |

**Substituição:**

$$\Delta U_{\rm total}=2,4\times10^{-13}\ \mathrm J-6,0\times10^{-14}\ \mathrm J$$

**Cálculo:**

$$\Delta U_{\rm total}=(2,4-0,60)\times10^{-13}\ \mathrm J$$

**Resultado [10]:**

$$\boxed{\Delta U_{\rm total}=+1,8\times10^{-13}\ \mathrm J}$$

**Resposta da alínea c):**

- Se a energia potencial pedida for **exclusivamente elétrica**, $\boxed{\Delta U_e=+2,4\times10^{-13}\ \mathrm J}$ [5].
- Se incluir apenas a contribuição **gravítica**, $\boxed{\Delta U_g=-6,0\times10^{-14}\ \mathrm J}$ [9], sob (Z).
- Se for a **energia potencial total elétrica e gravítica**, $\boxed{\Delta U_{\rm total}=+1,8\times10^{-13}\ \mathrm J}$ [10], sob (Z), (T). Esta interpretação coincide com o professor. Com $g=9,81\ \mathrm{m/s^2}$ em vez de 10, a soma seria $1,8114\times10^{-13}\ \mathrm J$, que também arredonda para $1,8\times10^{-13}\ \mathrm J$.

O enunciado não fornece explicitamente a gravidade nem o seu valor. Não se pode afirmar que a resposta total seja a única interpretação literal. A introdução da massa e o resultado impresso tornam-na a interpretação provável do professor.

---

## 6. Verificação e interpretação física

### 6.1 Unidades e sinais

| Verificação | Resultado |
|---|---|
| Força elétrica | $\mathrm C\cdot\mathrm{N/C}=\mathrm N$ |
| Força gravítica | $\mathrm{kg\,m/s^2}=\mathrm N$ |
| Trabalho | $\mathrm{N\,m}=\mathrm J$ |
| Energia potencial | $\mathrm{C\,V}=\mathrm J$ |
| A→B horizontal | $\Delta x<0$, força elétrica para $+x$: $W_e<0$, $\Delta U_e>0$ |
| A→B vertical | $\Delta y<0$, peso para $-y$ na hipótese (Z): $W_g>0$, $\Delta U_g<0$ |

### 6.2 Verificação independente do trabalho elétrico pela diferença de potencial

O formulário, p. 1, contém $|\vec E|=\Delta V/d$ (relação de módulos para uma diferença de potencial ao longo do campo uniforme). O diapositivo 28 da sebenta, p. 14, permite fixar o sinal; para uma carga positiva, o potencial diminui no sentido do campo.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $|\vec E|$ | V/m | V/m | $2,0\times10^3$, ✅ (2) |
| $d$ | m | m | Projeção em módulo $|\Delta x|=0,040$, [2] |
| $\Delta V$ | V | V | A determinar nesta verificação |
| $V_B-V_A$ | V | V | A determinar nesta verificação; B fica contra o sentido do campo |

$$|V_B-V_A|=(2,0\times10^3\ \mathrm{V/m})(0,040\ \mathrm m)=80\ \mathrm V$$

Como B está contra o sentido do campo, $V_B-V_A=+80\ \mathrm V$.

**Fórmula original:** $W_{A\to B}=q(V_A-V_B)$ (Formulário, p. 1).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $W_{A\to B}$ | J | A verificar [4] |
| $q$ | C | $+3,0\times10^{-15}$, ✅ (1) |
| $V_A,V_B$ | V | Individuais não dados; $V_A-V_B=-80\ \mathrm V$, verificação acima |

$$W_{A\to B}=(3,0\times10^{-15}\ \mathrm C)(-80\ \mathrm V)=-2,4\times10^{-13}\ \mathrm J$$

Confirma [4] e, pelo seu oposto, [5].

### 6.3 Verificação energética da interpretação total

Pelo formulário, p. 1, $\Delta E_C=-\Delta E_P$, quando a energia mecânica do sistema conservativo se mantém. Em (Z), (T), $\Delta E_P=+1,8\times10^{-13}\ \mathrm J$ [10]; daí $\Delta E_C=-1,8\times10^{-13}\ \mathrm J$. O mesmo valor é obtido somando o trabalho elétrico [4] e o gravítico [8]. A energia cinética diminui no modelo; não é necessário conhecer as velocidades para determinar a sua variação, mas não se pode afirmar os seus valores absolutos.

### 6.4 Comparação com o professor

| Alínea | Resultado calculado | Professor | Comparação |
|---|---|---|---|
| a | $6,0\times10^{-12}$ N | $6,0\times10^{-12}$ N | Coincide |
| b | $-2,4\times10^{-13}$ J | $-2,4\times10^{-13}$ J | Coincide |
| c | Elétrica: $+2,4\times10^{-13}$ J; total: $+1,8\times10^{-13}$ J sob (Z), (T) | $1,8\times10^{-13}$ J | Coincide com a interpretação total, não com a exclusivamente elétrica |

## 7. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| **Matéria?** | Campo uniforme, força elétrica, trabalho de uma força constante, energia potencial elétrica e eventual contribuição gravítica. |
| **Fórmulas?** | $\vec F=q\vec E$ (carga e campo); $W=\vec F\cdot\vec d$ (força constante); $E_p=qV$ e $W_{A\to B}=q(V_A-V_B)$ (energia elétrica). Segunda lei de Newton para a força gravítica, quando pertinente. Todas de partida na p. 1 do formulário. |
| **Hipóteses?** | (X) eixos; (Y) carga e campo constantes; (Z) gravidade vertical para baixo com $g=10$ m/s² apenas na interpretação total; (T) soma das duas energias potenciais. |
| **Respostas?** | a) [1]; b) [4]; c) [5] se elétrica, [10] se total. |
| **O que memorizar?** | O deslocamento é final − inicial. Trabalho é produto escalar, não força vezes comprimento da trajetória. Trabalho negativo implica aumento da energia potencial associada; trabalho positivo implica diminuição. Nunca adicionar gravidade sem identificar a hipótese. |

**Para estudar:** página 1 do `Formulário.pdf`; página 7 (diap. 14), página 11 (diap. 22) e página 14 (diap. 27–28) da sebenta `2_3_aulas_cargas_campos_potencial.pdf`.

## 8. Visualização no VS Code

Extraia o ZIP mantendo o Markdown e o PNG na mesma pasta. Abra este Markdown e use `Ctrl + Shift + V`. A imagem é referenciada por caminho relativo. A abertura dos ficheiros e a integridade do arquivo foram verificadas; a pré-visualização na instalação do utilizador não pode ser testada diretamente.
