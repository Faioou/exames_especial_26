# Época Especial 2025 — P.1 — Eletrostática

![Esboço visual](Esquema_Especial_2025_P1.png)

**Matéria:** campo elétrico de cargas pontuais, sobreposição, potencial elétrico e trabalho eletrostático.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «duas cargas elétricas» | Duas fontes pontuais de campo. | Calcular as contribuições individuais e somá-las: vetorialmente no campo, algebricamente no potencial. |
| «uma Q1 = 3 µC, fixa no ponto de coordenadas (8,0)» | ✅ (1) $Q_1=+3\,\mu\mathrm C$; ✅ (2) $(x_1,y_1)=(8,0)\,\mathrm m$. | Campo e potencial de carga pontual; distância e orientação resultam das coordenadas. |
| «Q2 = 6 µC, fixa no ponto de (0,0)» | ✅ (3) $Q_2=+6\,\mu\mathrm C$; ✅ (4) $(x_2,y_2)=(0,0)\,\mathrm m$. | Campo de sentido afastado da carga positiva; potencial positivo. |
| «O sistema de eixos está em metros, e encontra-se no vácuo» | ✅ (5) coordenadas em m; meio: vácuo. | Não converter coordenadas em cm; aplicar a constante eletrostática do vácuo. |
| «considere k = 9×10⁹ Nm²C⁻²» | ✅ (6) $k=9\times10^9\,\mathrm{N\,m^2/C^2}$. | Usar exatamente a constante fornecida. |
| «a intensidade, direção e o sentido do campo elétrico num ponto A, de coordenadas (4,4)» | ✅ (7) $A=(4,4)\,\mathrm m$; $\vec E_A$ a calcular. | Distâncias, campos individuais, componentes, soma vetorial, módulo e ângulo. |
| «O potencial elétrico no ponto A» | $V_A$ a calcular. | Usar $V=kq/r$ para cada fonte; o potencial é escalar. |
| «trabalho realizado pela força elétrica resultante, que atua numa carga q = 0,4 µC» | ✅ (8) $q=+0,4\,\mu\mathrm C$; trabalho a calcular. | Usar trabalho da força elétrica, não o trabalho exterior. |
| «ao ser levada do ponto B (4,8) para o ponto A (4,4)» | ✅ (9) $B=(4,8)\,\mathrm m$; B inicial e A final. | Calcular $V_B$ e reutilizar $V_A$ na ordem inicial menos final. |

**Conceitos novos ou essenciais:** o campo elétrico é um vetor (tem módulo, direção e sentido). O potencial elétrico é um escalar e tem sinal, mas não direção. O trabalho mede a energia transferida pela força durante o deslocamento; pode ser negativo. O campo de uma carga pontual positiva aponta radialmente para fora dela.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | As cargas são pontuais, fixas e o meio é o vácuo. | O enunciado fornece coordenadas fixas e indica vácuo; não dá dimensões físicas das cargas. | Aplicar o campo e o potencial de cargas pontuais. |
| (Y) | Referência de potencial nulo no infinito. | É a convenção da expressão $V=kq/r$ para cargas isoladas. | Calcular os potenciais absolutos da alínea b). A diferença de potencial independe desta escolha. |
| (Z) | Na alínea c), $q$ é a carga móvel; não se inclui o seu próprio campo nem se alteram as posições de $Q_1,Q_2$. | As fontes são fixas e a terceira carga é introduzida apenas para calcular o trabalho. | Reutilizar o potencial de A e calcular o trabalho devido exclusivamente às fontes. |
| (U) | Eixos cartesianos com $+x$ para a direita e $+y$ para cima, ângulo contado de $+x$ no sentido anti-horário. | Convenção geométrica de acordo com as coordenadas fornecidas. | Indicar componentes, ângulo e sentido sem ambiguidade. |

A trajetória retilínea B→A no esquema é ilustrativa: não é obrigatório seguir esse caminho. O campo é eletrostático, mas **não é uniforme**. Não se pressupõe velocidade constante da carga móvel, nem se calcula trabalho de um agente exterior.

## 3. Fórmulas autorizadas e unidades SI

**Fontes consultadas:** `Formulário.pdf`, p. 1; `2_3_aulas_cargas_campos_potencial.pdf`, p. 8 (diapositivos 15 e 16: campo e sobreposição), p. 14 (diapositivos 27 e 28: força conservativa, potencial escalar e trabalho), p. 15 (diapositivo 29: potencial de carga pontual). As relações geométricas são matemática, não fórmulas físicas adicionais.

### F1 — Campo elétrico de uma carga pontual (Formulário, p. 1)

Expressão original impressa:

$$|\vec E|=k\frac{q}{r^2}$$

Justificação: ✅ (1)–(7), hipótese (X). A letra $q$ nesta expressão representa a carga fonte, não a carga móvel da alínea c). Como se calcula o módulo, usa-se o valor absoluto da carga fonte; aqui ambas são positivas. A p. 8, diapositivos 15–16 da sebenta, esclarece que os campos são vetores radiais e que o campo total é a soma vetorial. Assim, após determinar as direções, obtemos a expressão vetorial por multiplicação pelo versor radial:

$$\vec E_i=|\vec E_i|\hat r_i,\qquad \vec E_A=\vec E_1+\vec E_2$$

Neste caso, $\hat r_i$ aponta da fonte positiva para A. A soma é uma aplicação do princípio de sobreposição explicitado na sebenta, não uma nova lei introduzida arbitrariamente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E_i,\vec E_A$ | Campo individual e total | N/C (ou V/m) |
| $k$ | Constante eletrostática | N·m²/C² |
| $q$ (na F1), $Q_i$ | Carga fonte | C |
| $r_i$ | Distância fonte–ponto | m |
| $\hat r_i$ | Versor radial (módulo 1) | adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1,Q_2$ | C | C | ✅ (1), (3), convertidos na secção 5 |
| $r_{1A},r_{2A}$ | m | m | a calcular [1] |
| $\hat r_i$ | 1 | 1 | a determinar pela geometria em [4] |
| $\vec E_i,\vec E_A$ | N/C | N/C | a calcular [2–5] |

### F2 — Potencial elétrico (Formulário, p. 1)

$$V=k\frac{q}{r}$$

Justificação: ✅ (1)–(7), (9); hipóteses (X), (Y). A sebenta, p. 14, diapositivo 28, identifica V como grandeza escalar; p. 15, diapositivo 29, apresenta o potencial de uma carga pontual. A soma dos potenciais resulta da linearidade da soma de campos e da diferença de potencial (integral do campo apresentada no diapositivo 29). Para duas fontes com a mesma referência:

$$V_P=k\frac{Q_1}{r_{1P}}+k\frac{Q_2}{r_{2P}}$$

O símbolo genérico $P$ aqui representa o ponto de observação, A ou B, e não um terceiro ponto do enunciado.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V,V_P$ | Potencial elétrico individual ou total | V = J/C |
| $k$ | Constante eletrostática | N·m²/C² |
| $q,Q_i$ | Carga fonte com sinal | C |
| $r,r_{iP}$ | Distância à carga fonte | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_A,V_B$ | V | V | a calcular [8], [10] |
| $k$ | N·m²/C² | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1,Q_2$ | C | C | ✅ (1), (3), convertidos na secção 5 |
| $r_{1A},r_{2A}$ | m | m | a calcular [1] |
| $r_{1B},r_{2B}$ | m | m | a calcular [9] |

### F3 — Trabalho da força elétrica (Formulário, p. 1)

Expressão original:

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (8), (9), hipóteses (X), (Z). O problema pede B→A, logo é necessário trocar a ordem dos pontos na expressão. A sebenta, p. 14, diapositivos 27 e 28, confirma que o trabalho eletrostático é o oposto da variação de energia potencial.

$$W_{B\to A}=q(V_B-V_A)$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho da força elétrica | J |
| $q$ | Carga móvel, com sinal | C |
| $V_A,V_B$ | Potenciais nos pontos A e B | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{B\to A}$ | J | J | a calcular [11] |
| $q$ | C | C | ✅ (8), convertido na secção 5 |
| $V_B$ | V | V | a calcular [10] |
| $V_A$ | V | V | a calcular [8] |

### F4 — Energia potencial (Formulário, p. 1; verificação)

$$E_p=qV$$

Justificação: ✅ (8), (9), (Z), para verificar o sinal do trabalho. A p. 14, diapositivo 27, da sebenta estabelece $\Delta E_p=-W$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga móvel | C |
| $V$ | Potencial das fontes | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{p,A},E_{p,B}$ | J | J | a calcular na verificação |
| $q$ | C | C | ✅ (8), secção 5 |
| $V_A,V_B$ | V | V | a calcular [8], [10] |

## 4. Ordem das incógnitas

| Referência | Grandeza | Estado inicial | Alínea |
|---|---|---|---|
| 🟧 [1] | $r_{1A}=r_{2A}$ | a calcular | a) |
| 🟧 [2] | $E_1$ | a calcular | a) |
| 🟧 [3] | $E_2$ | a calcular | a) |
| 🟧 [4] | componentes dos dois campos | a calcular | a) |
| 🟧 [5] | $\vec E_A$ | a calcular | a) |
| 🟧 [6] | $|\vec E_A|$ | a calcular | a) |
| 🟧 [7] | $\theta$ e caracterização | a calcular | a) |
| 🟧 [8] | $V_A$ | a calcular | b) |
| 🟧 [9] | $r_{1B}=r_{2B}$ | a calcular | c) |
| 🟧 [10] | $V_B$ | a calcular | c) |
| 🟧 [11] | $W_{B\to A}$ | a calcular | c) |

## 5. Tabelas por objeto e conversões

### Carga fonte Q1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) +3 µC | $3\times10^{-6}\,\mathrm C$ | $+3\times10^{-6}\,\mathrm C$ |
| Posição | $(x_1,y_1)$ | ✅ (2) (8,0) m | nenhuma | (8,0) m |
| Distância a A | $r_{1A}$ | ✅ (2), (7) | Pitágoras [1] | a calcular |
| Campo em A | $\vec E_1$ | [1] | F1 [2], [4] | a calcular |

### Carga fonte Q2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (3) +6 µC | $6\times10^{-6}\,\mathrm C$ | $+6\times10^{-6}\,\mathrm C$ |
| Posição | $(x_2,y_2)$ | ✅ (4) (0,0) m | nenhuma | (0,0) m |
| Distância a A | $r_{2A}$ | ✅ (4), (7) | Pitágoras [1] | a calcular |
| Campo em A | $\vec E_2$ | [1] | F1 [3], [4] | a calcular |

### Ponto A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Posição | $(x_A,y_A)$ | ✅ (7) (4,4) m | nenhuma | (4,4) m |
| Campo total | $\vec E_A$ | [4] | soma vetorial [5] | a calcular |
| Potencial total | $V_A$ | [1], ✅ (1), (3), (6) | soma escalar [8] | a calcular |

### Ponto B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Posição | $(x_B,y_B)$ | ✅ (9) (4,8) m | nenhuma | (4,8) m |
| Distâncias | $r_{1B},r_{2B}$ | ✅ (2), (4), (9) | Pitágoras [9] | a calcular |
| Potencial | $V_B$ | [9] | F2 [10] | a calcular |

### Carga móvel e meio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga móvel | $q$ | ✅ (8) +0,4 µC | $0,4\times10^{-6}\,\mathrm C$ | $+4\times10^{-7}\,\mathrm C$ |
| Constante | $k$ | ✅ (6) | já no SI | $9\times10^9\,\mathrm{N\,m^2/C^2}$ |
| Meio | — | ✅ (5) vácuo | nenhuma | vácuo |
| Trabalho | $W_{B\to A}$ | [8], [10] | F3 [11] | a calcular |

**Conversão:** o prefixo micro (µ) significa $10^{-6}$. As coordenadas já estão em metros. Não converter µC em nC nem elevar as cargas ao quadrado nas fórmulas de campo ou potencial.

## 6. Resolução detalhada

### Alínea a) — Intensidade, direção e sentido do campo em A (11%)

#### 🟧 [1] Distâncias de Q1 e Q2 a A

**Objetivo:** obter os denominadores da F1. Relação geométrica de Pitágoras, não uma fórmula física nova:

$$r_{iA}=\sqrt{(x_A-x_i)^2+(y_A-y_i)^2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $x_A,y_A$ | m | 4, 4, ✅ (7) |
| $x_1,y_1$ | m | 8, 0, ✅ (2) |
| $x_2,y_2$ | m | 0, 0, ✅ (4) |
| $r_{1A},r_{2A}$ | m | a calcular |

**Substituição e cálculos:**

$$r_{1A}=\sqrt{(4-8)^2+(4-0)^2}\,\mathrm m=\sqrt{16+16}\,\mathrm m$$

$$r_{2A}=\sqrt{(4-0)^2+(4-0)^2}\,\mathrm m=\sqrt{16+16}\,\mathrm m$$

**Resultado [1]:** $r_{1A}=r_{2A}=\sqrt{32}\,\mathrm m=4\sqrt2\,\mathrm m\approx5,656854\,\mathrm m$; ambos têm $r^2=32\,\mathrm{m^2}$.

A está na mediatriz do segmento que une as cargas. Distâncias iguais não implicam campos iguais: as cargas são diferentes. Prosseguir para a F1.

#### 🟧 [2] Campo de Q1 em A

**Fórmula original (Formulário, p. 1, F1):** $|\vec E|=kq/r^2$; ✅ (1), (6), (7), (X). Nesta fórmula $q$ é $Q_1$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_1=|\vec E_1|$ | N/C | a calcular |
| $k$ | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1$ | C | $3\times10^{-6}$, ✅ (1), secção 5 |
| $r_{1A}$ | m | $4\sqrt2$, [1] |

$$E_1=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(3\times10^{-6}\,\mathrm C)}{32\,\mathrm{m^2}}$$

$$E_1=\frac{27\times10^3}{32}\,\mathrm{N/C}=843,75\,\mathrm{N/C}$$

**Resultado [2]:** $E_1=843,75\,\mathrm{N/C}$. A carga Q1 é positiva e está à direita e abaixo de A; o campo aponta para cima e para a esquerda, afastando-se de Q1. Próximo: campo de Q2.

#### 🟧 [3] Campo de Q2 em A

**Fórmula original (Formulário, p. 1, F1):** $|\vec E|=kq/r^2$; ✅ (3), (6), (7), (X), agora com $Q_2$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_2=|\vec E_2|$ | N/C | a calcular |
| $k$ | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_2$ | C | $6\times10^{-6}$, ✅ (3), secção 5 |
| $r_{2A}$ | m | $4\sqrt2$, [1] |

$$E_2=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(6\times10^{-6}\,\mathrm C)}{32\,\mathrm{m^2}}$$

$$E_2=\frac{54\times10^3}{32}\,\mathrm{N/C}=1687,5\,\mathrm{N/C}$$

**Resultado [3]:** $E_2=1687,5\,\mathrm{N/C}$. Q2 é positiva e está abaixo e à esquerda de A; o seu campo aponta para cima e para a direita. É o dobro de $E_1$.

#### 🟧 [4] Decompor os dois campos em componentes cartesianas

**Fórmula de partida:** $|\vec E|=kq/r^2$ (Formulário, p. 1). A direção é dada pela geometria e pelo sinal positivo das cargas (sebenta, p. 8, diapositivo 16). Um versor tem módulo 1 e indica a direção sem modificar o módulo físico. Geometria:

$$\hat r_i=\frac{(x_A-x_i)\vec e_x+(y_A-y_i)\vec e_y}{r_{iA}},\qquad \vec E_i=E_i\hat r_i$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $(x_A,y_A)$ | m | (4,4), ✅ (7) |
| $(x_1,y_1)$ | m | (8,0), ✅ (2) |
| $(x_2,y_2)$ | m | (0,0), ✅ (4) |
| $r_{iA}$ | m | $4\sqrt2$, [1] |
| $E_1,E_2$ | N/C | 843,75 e 1687,5, [2], [3] |
| $\vec e_x,\vec e_y$ | 1 | versores dos eixos, (U) |
| $\hat r_i,\vec E_i$ | 1; N/C | a calcular |

$$\hat r_1=\frac{-4\vec e_x+4\vec e_y}{4\sqrt2}=\frac{-\vec e_x+\vec e_y}{\sqrt2}$$

$$\hat r_2=\frac{4\vec e_x+4\vec e_y}{4\sqrt2}=\frac{\vec e_x+\vec e_y}{\sqrt2}$$

As unidades m cancelam-se nos versores. Equivalentemente, as direções são $135^\circ$ e $45^\circ$ relativamente a $+x$, pois cada triângulo tem catetos iguais. Assim, as componentes têm módulo $E_i\cos45^\circ=E_i/\sqrt2$, com o sinal dado pelo quadrante.

$$\vec E_1=\frac{843,75}{\sqrt2}(-\vec e_x+\vec e_y)\,\mathrm{N/C}$$

$$\vec E_2=\frac{1687,5}{\sqrt2}(\vec e_x+\vec e_y)\,\mathrm{N/C}$$

**Resultado [4]:**

| Campo | Componente x (N/C) | Componente y (N/C) |
|---|---:|---:|
| $\vec E_1$ | −596,621347 | +596,621347 |
| $\vec E_2$ | +1193,242693 | +1193,242693 |

Próximo: somar as componentes da mesma direção. Não somar simplesmente os módulos, porque as setas não são paralelas.

#### 🟧 [5] Vetor campo resultante em A

**Fórmula de partida:** F1 (Formulário, p. 1), $|\vec E|=kq/r^2$ para cada fonte, e soma vetorial da sebenta, p. 8, diapositivos 15–16:

$$\vec E_A=\vec E_1+\vec E_2$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec E_1$ | N/C | $(-843,75\vec e_x+843,75\vec e_y)/\sqrt2$, [4] |
| $\vec E_2$ | N/C | $(1687,5\vec e_x+1687,5\vec e_y)/\sqrt2$, [4] |
| $\vec E_A$ | N/C | a calcular |

$$\vec E_A=\frac{-843,75+1687,5}{\sqrt2}\vec e_x+\frac{843,75+1687,5}{\sqrt2}\vec e_y\quad(\mathrm{N/C})$$

$$\boxed{\vec E_A=\frac{843,75}{\sqrt2}(\vec e_x+3\vec e_y)\,\mathrm{N/C}}$$

**Resultado [5]:** $\vec E_A\approx(596,621347\vec e_x+1789,864040\vec e_y)\,\mathrm{N/C}$.

A componente horizontal é positiva, porque Q2 produz o campo maior. As componentes verticais somam-se, pois ambas apontam para cima.

#### 🟧 [6] Intensidade do campo resultante

**Relação geométrica de Pitágoras aplicada às componentes obtidas da F1:**

$$|\vec E_A|=\sqrt{E_{Ax}^2+E_{Ay}^2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_{Ax}$ | N/C | $843,75/\sqrt2$, [5] |
| $E_{Ay}$ | N/C | $3(843,75/\sqrt2)$, [5] |
| $|\vec E_A|$ | N/C | a calcular |

$$|\vec E_A|=\sqrt{\left(\frac{843,75}{\sqrt2}\right)^2+\left(\frac{3\times843,75}{\sqrt2}\right)^2}\,\mathrm{N/C}$$

$$|\vec E_A|=843,75\sqrt5\,\mathrm{N/C}\approx1886,682356\,\mathrm{N/C}$$

**Resultado [6]:** $|\vec E_A|\approx1,89\times10^3\,\mathrm{N/C}$. Segue-se a determinação da orientação.

#### 🟧 [7] Direção e sentido

**Relação trigonométrica (geometria):** no primeiro quadrante, $\tan\theta=E_{Ay}/E_{Ax}$, em que $\theta$ é o ângulo contado de $+x$ no sentido anti-horário.

| Símbolo | Unidade SI / escolhida | Valor e origem |
|---|---|---|
| $E_{Ax}$ | N/C | $843,75/\sqrt2$, [5] |
| $E_{Ay}$ | N/C | $3(843,75/\sqrt2)$, [5] |
| $\theta$ | rad / grau | a calcular |

$$\theta=\tan^{-1}\left(\frac{3\times843,75/\sqrt2}{843,75/\sqrt2}\right)=\tan^{-1}(3)$$

$$\theta=1,249046\,\mathrm{rad}=71,565051^\circ$$

As unidades de campo cancelam-se no quociente. Ambos os componentes positivos confirmam o primeiro quadrante. A função inversa da tangente deve ser interpretada de acordo com o quadrante, e não isoladamente.

**Resposta final da alínea a) — [7], reunindo [5] e [6]:**

$$\boxed{\vec E_A\approx(5,97\times10^2\vec e_x+1,79\times10^3\vec e_y)\,\mathrm{N/C}}$$

$$\boxed{|\vec E_A|\approx1,89\times10^3\,\mathrm{N/C},\quad \theta\approx71,6^\circ}$$

Direção: oblíqua, formando 71,6° com o semieixo positivo x (ou 18,4° com o semieixo positivo y). Sentido: para cima e para a direita. Não foi fornecida resposta oficial para comparação.

### Alínea b) — Potencial elétrico em A (9%)

#### 🟧 [8] Somar os potenciais das duas fontes

**Fórmula original (Formulário, p. 1, F2):** $V=kq/r$. ✅ (1), (3), (6), (7), (X), (Y). O potencial é escalar: somar os valores com sinal, sem seno ou cosseno.

$$V_A=k\frac{Q_1}{r_{1A}}+k\frac{Q_2}{r_{2A}}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1$ | C | $+3\times10^{-6}$, ✅ (1), secção 5 |
| $Q_2$ | C | $+6\times10^{-6}$, ✅ (3), secção 5 |
| $r_{1A},r_{2A}$ | m | $4\sqrt2$, [1] |
| $V_{1A},V_{2A},V_A$ | V | a calcular |

$$V_{1A}=\frac{(9\times10^9)(3\times10^{-6})}{4\sqrt2}\,\mathrm V=\frac{27000}{4\sqrt2}\,\mathrm V\approx4772,970773\,\mathrm V$$

$$V_{2A}=\frac{(9\times10^9)(6\times10^{-6})}{4\sqrt2}\,\mathrm V=\frac{54000}{4\sqrt2}\,\mathrm V\approx9545,941546\,\mathrm V$$

A unidade é $\mathrm{(N\,m^2/C^2)\,C/m=N\,m/C=J/C=V}$.

$$V_A=\frac{27000+54000}{4\sqrt2}\,\mathrm V=\frac{81000}{4\sqrt2}\,\mathrm V$$

**Resposta final da alínea b) — [8]:**

$$\boxed{V_A\approx1,43\times10^4\,\mathrm V=14,3\,\mathrm{kV}}$$

Guardar $V_A=14318,912319\ldots\,\mathrm V$ para a alínea c). O sinal positivo é coerente com as duas fontes positivas, relativamente ao infinito. Não foi fornecida resposta oficial para comparação.

### Alínea c) — Trabalho da força elétrica de B para A (10%)

#### 🟧 [9] Distâncias de Q1 e Q2 a B

**Objetivo:** determinar o potencial inicial, que não é o potencial de A. Relação geométrica:

$$r_{iB}=\sqrt{(x_B-x_i)^2+(y_B-y_i)^2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $x_B,y_B$ | m | 4, 8, ✅ (9) |
| $x_1,y_1$ | m | 8, 0, ✅ (2) |
| $x_2,y_2$ | m | 0, 0, ✅ (4) |
| $r_{1B},r_{2B}$ | m | a calcular |

$$r_{1B}=\sqrt{(4-8)^2+(8-0)^2}\,\mathrm m=\sqrt{16+64}\,\mathrm m$$

$$r_{2B}=\sqrt{(4-0)^2+(8-0)^2}\,\mathrm m=\sqrt{16+64}\,\mathrm m$$

**Resultado [9]:** $r_{1B}=r_{2B}=\sqrt{80}\,\mathrm m=4\sqrt5\,\mathrm m\approx8,944272\,\mathrm m$. B está mais longe das duas fontes do que A.

#### 🟧 [10] Potencial em B

**Fórmula original (Formulário, p. 1, F2):** $V=kq/r$. ✅ (1), (3), (6), (9); (X), (Y), (Z).

$$V_B=k\frac{Q_1}{r_{1B}}+k\frac{Q_2}{r_{2B}}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1$ | C | $3\times10^{-6}$, ✅ (1) |
| $Q_2$ | C | $6\times10^{-6}$, ✅ (3) |
| $r_{1B},r_{2B}$ | m | $4\sqrt5$, [9] |
| $V_{1B},V_{2B},V_B$ | V | a calcular |

$$V_{1B}=\frac{(9\times10^9)(3\times10^{-6})}{4\sqrt5}\,\mathrm V\approx3018,691770\,\mathrm V$$

$$V_{2B}=\frac{(9\times10^9)(6\times10^{-6})}{4\sqrt5}\,\mathrm V\approx6037,383539\,\mathrm V$$

$$V_B=\frac{81000}{4\sqrt5}\,\mathrm V$$

**Resultado [10]:** $V_B=9056,075309\ldots\,\mathrm V\approx9,06\,\mathrm{kV}$.

B tem potencial menor do que A. Prosseguir para o trabalho, sem arredondar os potenciais.

#### 🟧 [11] Trabalho da força elétrica resultante

**Fórmula original (Formulário, p. 1, F3):**

$$W_{A\to B}=q(V_A-V_B)$$

**Adaptação justificada por ✅ (9):** B é inicial, A é final. A força é conservativa (sebenta, p. 14, diapositivo 27); só interessam os potenciais dos extremos.

$$W_{B\to A}=q(V_B-V_A)$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $W_{B\to A}$ | J | a calcular |
| $q$ | C | $+4\times10^{-7}$, ✅ (8), secção 5 |
| $V_B$ | V | $81000/(4\sqrt5)$, [10] |
| $V_A$ | V | $81000/(4\sqrt2)$, [8] |

$$W_{B\to A}=(4\times10^{-7}\,\mathrm C)\left(\frac{81000}{4\sqrt5}-\frac{81000}{4\sqrt2}\right)\mathrm V$$

$$W_{B\to A}=(4\times10^{-7})(9056,075309-14318,912319)\,\mathrm{C\,V}$$

$$W_{B\to A}=(4\times10^{-7})(-5262,837010)\,\mathrm J=-0,002105134804\,\mathrm J$$

**Resposta final da alínea c) — [11]:**

$$\boxed{W_{B\to A}\approx-2,11\times10^{-3}\,\mathrm J=-2,11\,\mathrm{mJ}}$$

O trabalho é negativo: a carga positiva aproxima-se de duas cargas também positivas, contra a componente vertical da força elétrica. A energia potencial aumenta. Se um agente exterior a deslocasse sem variar a energia cinética e sem outras forças relevantes, o trabalho exterior seria positivo e de igual módulo. Mas não foi isso que foi pedido. Não foi fornecida resposta oficial para comparação.

## 7. Verificação e interpretação física

### 7.1 Campo elétrico — verificação geométrica independente

Os campos individuais têm direções perpendiculares (135° e 45°); logo, pela geometria de Pitágoras:

$$|\vec E_A|=\sqrt{E_1^2+E_2^2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_1$ | N/C | 843,75, [2] |
| $E_2$ | N/C | 1687,5, [3] |
| $|\vec E_A|$ | N/C | a verificar [6] |

$$|\vec E_A|=\sqrt{843,75^2+1687,5^2}\,\mathrm{N/C}=1886,682356\,\mathrm{N/C}$$

Confirma [6]. A resultante fica entre os dois vetores e mais perto da direção de Q2 (45°), porque o seu módulo é maior. O ângulo 71,6° é coerente.

### 7.2 Trabalho — verificação pela energia potencial

**Fórmula original F4 (Formulário, p. 1):** $E_p=qV$. A relação entre energia potencial e trabalho é também expressa na sebenta, p. 14, diapositivo 27. Pode ser deduzida da F3:

$$\Delta E_p=E_{p,A}-E_{p,B}=q(V_A-V_B)=-W_{B\to A}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q$ | C | $4\times10^{-7}$, ✅ (8) |
| $V_A,V_B$ | V | [8], [10] |
| $E_{p,A},E_{p,B},\Delta E_p$ | J | a calcular para verificar [11] |
| $W_{B\to A}$ | J | [11], a verificar |

$$E_{p,A}=4\times10^{-7}\times14318,912319\,\mathrm J\approx0,005727565\,\mathrm J$$

$$E_{p,B}=4\times10^{-7}\times9056,075309\,\mathrm J\approx0,003622430\,\mathrm J$$

$$\Delta E_p\approx+0,002105135\,\mathrm J\quad\Rightarrow\quad W_{B\to A}\approx-0,002105135\,\mathrm J$$

Confirma [11]. A unidade C·V = J. O campo não é uniforme, pelo que não se pode usar $W=\vec F\cdot\vec d$ com a força calculada em A como se esta fosse constante em todo o percurso. A diferença de potencial é o método apropriado.

### 7.3 Controlo de coerência

- Distâncias: $r_{iA}<r_{iB}$, ambas positivas.
- Campo: $E_2=2E_1$ e ambas as contribuições verticais são positivas; a componente horizontal não se anula.
- Potencial: $V_A>V_B>0$, porque ambas as cargas fontes são positivas e A está mais perto.
- Trabalho: a carga móvel é positiva e desloca-se para potencial mais elevado; a energia potencial aumenta e o trabalho elétrico é negativo.
- As percentagens das alíneas são 11%, 9% e 10%, totalizando 30% da prova.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «duas cargas elétricas», «campo elétrico», «potencial elétrico», «trabalho realizado pela força elétrica» — eletrostática. |
| Fórmulas? | F1 para campo de fonte pontual; F2 para potencial de fonte pontual; F3 para trabalho entre dois pontos; F4 para verificação. Todas no Formulário, p. 1. |
| Hipóteses? | (X), (Y), (Z), (U): fontes pontuais fixas no vácuo, referência no infinito, carga móvel distinta, eixos definidos. |
| a) | $\vec E_A\approx(597\vec e_x+1790\vec e_y)\,\mathrm{N/C}$; módulo $1,89\times10^3\,\mathrm{N/C}$, direção 71,6° de +x, para cima e direita. |
| b) | $V_A\approx1,43\times10^4\,\mathrm V$. |
| c) | $W_{B\to A}\approx-2,11\times10^{-3}\,\mathrm J$. |
| O que memorizar? | Campo: somar componentes, usar $r^2$ e respeitar sentidos; potencial: somar escalares com sinal, usar $r$; trabalho elétrico: carga vezes potencial inicial menos potencial final. Converter µC em C. |

**Estratégia de exame:** primeiro desenho e coordenadas, depois distâncias, depois campos individuais e componentes. Só depois somar e caracterizar a resultante. Para trabalho, escrever claramente o ponto inicial e o ponto final antes de substituir.

## 9. Pré-visualização no VS Code

Extrair o ZIP numa pasta, manter o Markdown e `Esquema_Especial_2025_P1.png` juntos e abrir o Markdown com `Ctrl + Shift + V`. O ficheiro JPEG é alternativa para abrir o desenho num visualizador de imagens. As equações usam delimitadores Markdown/LaTeX `$...$` e `$$...$$`.
