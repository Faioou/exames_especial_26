# Física Aplicada — Época de Recurso 2025 | P.1

![Esboço visual](Esquema_Recurso_2025_P1.png)

**Temática 1 — Cargas elétricas, campo elétrico e potencial eletrostático.**

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «duas cargas elétricas puntiformes» | Duas fontes pontuais de campo e potencial | Campo e potencial de carga pontual; sobreposição das contribuições. |
| «Q₁ = 3 μC, fixa no ponto de coordenadas (0,0)» | ✅ (1) $Q_1=+3\,\mu\mathrm C$; ✅ (2) $(x_1,y_1)=(0,0)\,\mathrm m$ | Campo afasta-se da carga positiva; coordenadas determinam a distância e direção. |
| «Q₂ = − 6 μC, fixa no ponto (0,8)» | ✅ (3) $Q_2=-6\,\mu\mathrm C$; ✅ (4) $(x_2,y_2)=(0,8)\,\mathrm m$ | Campo aponta para a carga negativa; potencial negativo. |
| «O sistema de eixos está em metros» | ✅ (5) coordenadas expressas em m | Não converter para centímetros; calcular distâncias por Pitágoras. |
| «encontra-se no vácuo, considere k = 9×10⁹ Nm²C⁻²» | ✅ (6) $k=9\times10^9\,\mathrm{N\,m^2/C^2}$ | Usar a constante dada, sem a substituir por outra aproximação. |
| «a intensidade, direção e o sentido do campo elétrico num ponto A, de coordenadas (4,3)» | ✅ (7) $A=(4,3)\,\mathrm m$; campo vetorial a calcular | Determinar os campos individuais, somar as componentes e encontrar o módulo e o ângulo. |
| «O potencial elétrico no ponto A de coordenadas (4,3)» | Mesmo ponto ✅ (7); potencial a calcular | $V=kQ/r$ para cada fonte e soma algébrica, não vetorial. |
| «trabalho realizado pela força elétrica resultante» | Trabalho eletrostático a calcular | Aplicar a expressão do formulário em função dos potenciais inicial e final; campo não uniforme. |
| «uma carga q = 0,4 μC, ao ser levada do ponto B (4,0) para A (4,3)» | ✅ (8) $q=+0,4\,\mu\mathrm C$; ✅ (9) $B=(4,0)\,\mathrm m$; ✅ (10) percurso $B\to A$ | Calcular também o potencial em B. A ordem dos pontos determina o sinal do trabalho. |

### Conceitos necessários (sebenta do professor)

- **Campo elétrico:** grandeza vetorial. A página 8, diapositivos 15 e 16, de `2_3_aulas_cargas_campos_potencial.pdf` apresenta o campo de uma carga pontual, os sentidos relativos aos sinais das cargas e o princípio de sobreposição.
- **Potencial elétrico:** grandeza escalar, em volts. Página 14, diapositivo 28, e página 15, diapositivo 29, da mesma sebenta. O potencial de referência de uma carga isolada é tomado como nulo no infinito.
- **Trabalho eletrostático:** a força elétrica é conservativa (página 14, diapositivo 27). O trabalho depende dos pontos inicial e final, não do percurso escolhido. O diapositivo 28 distingue-o do trabalho de um agente exterior.
- **Versor:** vetor de comprimento unitário que indica uma direção e um sentido; permite transformar um módulo em vetor.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas fontes fixas e pontuais; vácuo | Explicitamente indicado | Campo e potencial de cargas pontuais, com $k$ dado. |
| (Y) | Apenas as duas fontes indicadas produzem o campo considerado | O sistema contém apenas essas fontes | Sobreposição; não introduzir campos externos. |
| (Z) | A carga $q$ não altera as posições nem valores das fontes; não incluir o seu próprio campo | Fontes fixas; pede-se a força elétrica resultante sobre a carga deslocada | Trabalho devido ao campo das fontes. |
| (W) | Potencial de referência nulo no infinito | Convenção implícita em $V=kQ/r$ | Potenciais absolutos em A e B. |
| (H) | Referencial cartesiano usual: $+x$ para a direita, $+y$ para cima | Escolha gráfica compatível com as coordenadas | Indicar componentes, direção e sentido sem ambiguidades. |
| (J) | Percurso desenhado de B para A em linha reta, apenas ilustrativo | Não são especificados os pontos intermédios; a reta não atravessa as fontes | Esboço; o resultado do trabalho não depende desta escolha. |

Não é necessário supor velocidade constante da carga, nem conhecer o tempo de deslocamento. Pede-se o trabalho **da força elétrica**, não o trabalho exterior.

## 3. Fórmulas do formulário e unidades SI

### F1 — Campo elétrico de uma carga pontual

**Original:** `Formulário.pdf`, página 1: $|\vec E|=kq/r^2$.

O formulário imprime $q$ sem módulo no numerador. Como o membro esquerdo é um módulo, a aplicação a uma carga negativa exige $|Q|$. O sinal é incorporado no sentido do vetor, como mostra a sebenta, página 8, diapositivo 16.

$$
E_i=k\frac{|Q_i|}{r_i^2},\qquad \vec E_i=k\frac{Q_i}{r_i^2}\hat r_i
$$

A segunda expressão é a forma vetorial da primeira: $\hat r_i$ aponta **da fonte para o ponto de observação**, pelo que $Q_i<0$ inverte esse sentido. A sobreposição indicada no diapositivo 16 dá $\vec E_A=\vec E_{1A}+\vec E_{2A}$.

Justificação: ✅ (1)–(7); hipóteses (X), (Y), (H).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_i,\vec E_i$ | Módulo e vetor campo individual | N/C (V/m) |
| $k$ | Constante eletrostática | N·m²/C² |
| $Q_i$ | Carga fonte com sinal | C |
| $r_i$ | Distância positiva da fonte ao ponto | m |
| $\hat r_i$ | Versor da fonte ao ponto | 1 (adimensional) |
| $\vec E_A$ | Campo resultante em A | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $9\times10^9$, ✅ (6) |
| $Q_1,Q_2$ | C | C | a calcular 🟧 [1] a partir de ✅ (1), (3) |
| $r_{1A},r_{2A}$ | m | m | a calcular 🟧 [2], [3] |
| $\hat r_1,\hat r_2$ | 1 | 1 | a calcular nos passos [4], [5] |
| $\vec E_{1A},\vec E_{2A}$ | N/C | N/C | a calcular [4], [5] |
| $\vec E_A$ | N/C | N/C | a calcular [6] e caracterizar [7] |

### F2 — Potencial de uma carga pontual

**Original:** `Formulário.pdf`, página 1: $V=kq/r$.

$$V_i=k\frac{Q_i}{r_i}$$

Por sobreposição dos campos e pela relação linear entre campo e diferença de potencial (sebenta, página 15, diapositivo 29), tomando todos os potenciais nulos no infinito, $V=V_1+V_2$. Os sinais das cargas são conservados.

Justificação: ✅ (1)–(7), (9); hipóteses (X), (Y), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V_i,V$ | Potencial individual e total | V = J/C |
| $k$ | Constante eletrostática | N·m²/C² |
| $Q_i$ | Carga fonte com sinal | C |
| $r_i$ | Distância à fonte | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $9\times10^9$ ✅ (6) |
| $Q_i$ | C | C | a calcular [1] |
| $r_{1A},r_{2A}$ | m | m | a calcular [2], [3] |
| $r_{1B},r_{2B}$ | m | m | a calcular [10] |
| $V_{1A},V_{2A},V_A$ | V | V | a calcular [8], [9] |
| $V_{1B},V_{2B},V_B$ | V | V | a calcular [11] |

### F3 — Trabalho da força elétrica

**Original:** `Formulário.pdf`, página 1: $W_{A\to B}=q(V_A-V_B)$.

Aqui o movimento começa em B e termina em A. Trocando os nomes dos pontos na expressão original:

$$W_{B\to A}=q(V_B-V_A)$$

Justificação: ✅ (8)–(10), campo eletrostático conservativo; hipóteses (X), (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{B\to A}$ | Trabalho da força elétrica | J |
| $q$ | Carga deslocada, com sinal | C |
| $V_B$ | Potencial inicial | V |
| $V_A$ | Potencial final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | a calcular [1], ✅ (8) |
| $V_B$ | V | V | a calcular [11] |
| $V_A$ | V | V | a calcular [9] |
| $W_{B\to A}$ | J | J | a calcular [12] |

### F4 — Energia potencial (verificação)

**Original:** `Formulário.pdf`, página 1: $E_p=qV$.

De F3 e F4 deduz-se $W_{B\to A}=-\Delta E_p$, com $\Delta E_p=E_{p,A}-E_{p,B}$. A energia potencial diminui quando o trabalho elétrico é positivo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga deslocada | C |
| $V$ | Potencial no ponto | V |
| $\Delta E_p$ | Variação da energia potencial | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | a calcular [1] |
| $V_A,V_B$ | V | V | a calcular [9], [11] |
| $E_{p,A},E_{p,B},\Delta E_p$ | J | J | a calcular na verificação |

### Relações matemáticas (não são novas fórmulas físicas)

Para um ponto $(x,y)$ e uma fonte $(x_i,y_i)$, a diferença de coordenadas é $(\Delta x_i,\Delta y_i)=(x-x_i,y-y_i)$. Pelo teorema de Pitágoras, $r_i=\sqrt{\Delta x_i^2+\Delta y_i^2}$ e o versor é $(\Delta x_i\vec e_x+\Delta y_i\vec e_y)/r_i$. O módulo da resultante é $\sqrt{E_x^2+E_y^2}$; no primeiro quadrante, $\theta=\arctan(E_y/E_x)$. O ângulo mede-se a partir do semieixo positivo de x, no sentido anti-horário. Coordenadas e distâncias em m; versores adimensionais; componentes em N/C; ângulo em rad no SI, apresentado também em graus.

## 4. Tabelas por objeto — dados e conversões planeadas

### Carga fonte Q₁

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | +3 μC ✅ (1) | Multiplicar por $10^{-6}$ | a calcular [1] |
| Posição | $(x_1,y_1)$ | (0,0) m ✅ (2), (5) | Já SI | (0,0) m |
| Distância a A | $r_{1A}$ | ✅ (2), (7) | Pitágoras | a calcular [2] |
| Distância a B | $r_{1B}$ | ✅ (2), (9) | Pitágoras | a calcular [10] |

### Carga fonte Q₂

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | −6 μC ✅ (3) | Multiplicar por $10^{-6}$ | a calcular [1] |
| Posição | $(x_2,y_2)$ | (0,8) m ✅ (4), (5) | Já SI | (0,8) m |
| Distância a A | $r_{2A}$ | ✅ (4), (7) | Pitágoras | a calcular [3] |
| Distância a B | $r_{2B}$ | ✅ (4), (9) | Pitágoras | a calcular [10] |

### Carga deslocada (alínea c)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q$ | +0,4 μC ✅ (8) | Multiplicar por $10^{-6}$ | a calcular [1] |
| Ponto inicial | B | (4,0) m ✅ (9) | Já SI | (4,0) m |
| Ponto final | A | (4,3) m ✅ (7) | Já SI | (4,3) m |
| Trabalho | $W_{B\to A}$ | pedido ✅ (10) | F3 | a calcular [12] |

### Meio e pontos de observação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Constante de Coulomb | $k$ | ✅ (6) | Já SI | $9\times10^9$ N·m²/C² |
| Campo em A | $\vec E_A$ | pedido na a) | Soma vetorial | a calcular [6–7] |
| Potencial em A | $V_A$ | pedido na b) | Soma escalar | a calcular [9] |
| Potencial em B | $V_B$ | necessário em c) | Soma escalar | a calcular [11] |

## 5. Resolução sequencial

### Alínea a) — Intensidade, direção e sentido do campo elétrico em A

#### 🟧 [1] Converter as cargas para coulomb

**Conversão:** $1\,\mu\mathrm C=10^{-6}\,\mathrm C$ (prefixo SI micro).

| Símbolo | Valor original | Unidade escolhida | Origem |
|---|---|---|---|
| $Q_1$ | +3 μC | C | ✅ (1) |
| $Q_2$ | −6 μC | C | ✅ (3) |
| $q$ | +0,4 μC | C | ✅ (8), para c) |

$$Q_1=3\times10^{-6}\,\mathrm C,\qquad Q_2=-6\times10^{-6}\,\mathrm C$$
$$q=0,4\times10^{-6}=4\times10^{-7}\,\mathrm C$$

**Resultado [1]:** cargas convertidas, com os sinais preservados. A carga $q$ só será usada em c). Seguem-se as distâncias às fontes.

#### 🟧 [2] Distância da carga Q₁ ao ponto A

**Geometria:** $r_{1A}=\sqrt{(x_A-x_1)^2+(y_A-y_1)^2}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $x_A,y_A$ | 4; 3 | m | ✅ (7) |
| $x_1,y_1$ | 0; 0 | m | ✅ (2) |
| $r_{1A}$ | a calcular | m | distância |

$$r_{1A}=\sqrt{(4-0)^2+(3-0)^2}\,\mathrm m=\sqrt{16+9}\,\mathrm m$$

**Resultado [2]:** $r_{1A}=5\,\mathrm m$. Será utilizado no campo e potencial de Q₁.

#### 🟧 [3] Distância da carga Q₂ ao ponto A

**Geometria:** $r_{2A}=\sqrt{(x_A-x_2)^2+(y_A-y_2)^2}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $x_A,y_A$ | 4; 3 | m | ✅ (7) |
| $x_2,y_2$ | 0; 8 | m | ✅ (4) |
| $r_{2A}$ | a calcular | m | distância |

$$r_{2A}=\sqrt{(4-0)^2+(3-8)^2}\,\mathrm m=\sqrt{16+25}\,\mathrm m$$

**Resultado [3]:** $r_{2A}=\sqrt{41}\,\mathrm m\approx6,403124\,\mathrm m$. O sinal negativo de $3-8$ indica orientação, não uma distância negativa.

#### 🟧 [4] Campo elétrico de Q₁ em A

**Fórmula original (F1, formulário p. 1):** $|\vec E|=kq/r^2$. Para módulo, $E_{1A}=k|Q_1|/r_{1A}^2$; direção obtida pelo versor, conforme diapositivo 16.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $k$ | $9\times10^9$ | N·m²/C² | ✅ (6) |
| $Q_1$ | $3\times10^{-6}$ | C | [1] |
| $r_{1A}$ | 5 | m | [2] |
| $\Delta x_1,\Delta y_1$ | 4; 3 | m | ✅ (2), (7) |
| $E_{1A},\vec E_{1A}$ | a calcular | N/C | F1 |
| $\hat r_1$ | a calcular | 1 | geometria |

$$E_{1A}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(3\times10^{-6}\,\mathrm C)}{(5\,\mathrm m)^2}=\frac{27000}{25}\,\mathrm{N/C}=1080\,\mathrm{N/C}$$

Q₁ é positiva. O campo aponta de Q₁ para A (para cima e para a direita). O versor é:

$$\hat r_1=\frac{4\vec e_x+3\vec e_y}{5}=0,8\vec e_x+0,6\vec e_y$$

$$\vec E_{1A}=1080(0,8\vec e_x+0,6\vec e_y)\,\mathrm{N/C}$$

**Resultado [4]:** $\boxed{\vec E_{1A}=(864\vec e_x+648\vec e_y)\,\mathrm{N/C}}$.

#### 🟧 [5] Campo elétrico de Q₂ em A

**Fórmula original (F1, formulário p. 1):** $|\vec E|=kq/r^2$; para módulo, usar $|Q_2|$. O sinal negativo inverte o versor da fonte para A.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $k$ | $9\times10^9$ | N·m²/C² | ✅ (6) |
| $Q_2$ | $-6\times10^{-6}$ | C | [1] |
| $r_{2A}$ | $\sqrt{41}$ | m | [3] |
| $\Delta x_2,\Delta y_2$ | 4; −5 | m | ✅ (4), (7) |
| $E_{2A},\vec E_{2A}$ | a calcular | N/C | F1 |
| $\hat r_2$ | a calcular | 1 | geometria |

$$E_{2A}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(6\times10^{-6}\,\mathrm C)}{(\sqrt{41}\,\mathrm m)^2}=\frac{54000}{41}\,\mathrm{N/C}\approx1317,073171\,\mathrm{N/C}$$

O versor da fonte para A é $(4\vec e_x-5\vec e_y)/\sqrt{41}$. Mas Q₂ é negativa, portanto o campo aponta **de A para Q₂** (esquerda e cima), isto é, no sentido oposto a esse versor.

$$\vec E_{2A}=-\frac{54000}{41}\frac{4\vec e_x-5\vec e_y}{\sqrt{41}}\,\mathrm{N/C}$$

$$\vec E_{2A}=\left(-\frac{216000}{41\sqrt{41}}\vec e_x+\frac{270000}{41\sqrt{41}}\vec e_y\right)\mathrm{N/C}$$

**Resultado [5]:** $\boxed{\vec E_{2A}\approx(-822,769087\vec e_x+1028,461359\vec e_y)\,\mathrm{N/C}}$.

#### 🟧 [6] Somar vetorialmente os campos

**Fórmula de base:** F1 (formulário p. 1); princípio de sobreposição explicitado na sebenta p. 8, diapositivos 15–16:

$$\vec E_A=\vec E_{1A}+\vec E_{2A}$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec E_{1A}$ | $(864;648)$ | N/C | [4] |
| $\vec E_{2A}$ | $(-822,769087;1028,461359)$ | N/C | [5] |
| $E_{Ax},E_{Ay},\vec E_A$ | a calcular | N/C | sobreposição |

$$E_{Ax}=(864-822,769087)\,\mathrm{N/C}=41,230913\,\mathrm{N/C}$$
$$E_{Ay}=(648+1028,461359)\,\mathrm{N/C}=1676,461359\,\mathrm{N/C}$$

**Resultado [6]:**

$$\boxed{\vec E_A\approx(41,230913\vec e_x+1676,461359\vec e_y)\,\mathrm{N/C}}$$

Ambas as componentes são positivas. As componentes horizontais quase se anulam, enquanto as verticais se reforçam. A resultante aponta quase na vertical, mas ligeiramente para a direita.

#### 🟧 [7] Intensidade, direção e sentido do campo resultante

**Geometria vetorial:** $E_A=\sqrt{E_{Ax}^2+E_{Ay}^2}$ e, no primeiro quadrante, $\tan\theta=E_{Ay}/E_{Ax}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $E_{Ax}$ | 41,230913 | N/C | [6] |
| $E_{Ay}$ | 1676,461359 | N/C | [6] |
| $E_A$ | a calcular | N/C | Pitágoras |
| $\theta$ | a calcular | rad; apresentar em ° | trigonometria |

$$E_A=\sqrt{(41,230913\,\mathrm{N/C})^2+(1676,461359\,\mathrm{N/C})^2}\approx1676,968299\,\mathrm{N/C}$$

$$\theta=\arctan\left(\frac{1676,461359}{41,230913}\right)\approx1,54621\,\mathrm{rad}=88,59115^\circ$$

> **Resposta a) — [7]:** intensidade $\boxed{1,68\times10^3\,\mathrm{N/C}}$; direção de aproximadamente $88,59^\circ$ relativamente ao semieixo positivo de x; sentido para cima e ligeiramente para a direita (primeiro quadrante). Equivalentemente, faz $1,41^\circ$ com a vertical positiva, para a direita.

Não foi fornecida resposta oficial. Verificação independente na secção 6. Conservar as distâncias [2–3] para a alínea b).

### Alínea b) — Potencial elétrico em A

#### 🟧 [8] Calcular os dois potenciais individuais

**Fórmula original (F2, formulário p. 1):** $V=kq/r$. Usar o sinal das cargas, não o seu módulo.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $k$ | $9\times10^9$ | N·m²/C² | ✅ (6) |
| $Q_1,Q_2$ | $3\times10^{-6};-6\times10^{-6}$ | C | [1] |
| $r_{1A},r_{2A}$ | $5;\sqrt{41}$ | m | [2], [3] |
| $V_{1A},V_{2A}$ | a calcular | V | F2 |

$$V_{1A}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(3\times10^{-6}\,\mathrm C)}{5\,\mathrm m}=5400\,\mathrm V$$

$$V_{2A}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(-6\times10^{-6}\,\mathrm C)}{\sqrt{41}\,\mathrm m}=-\frac{54000}{\sqrt{41}}\,\mathrm V\approx-8433,383142\,\mathrm V$$

**Resultado [8]:** $V_{1A}=5400\,\mathrm V$, $V_{2A}\approx-8433,383142\,\mathrm V$. Um é positivo e o outro negativo.

#### 🟧 [9] Potencial total em A

**Fórmula de base (F2, formulário p. 1):** $V=kq/r$; da sobreposição escalar, $V_A=V_{1A}+V_{2A}$ (hipótese W).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $V_{1A}$ | 5400 | V | [8] |
| $V_{2A}$ | −8433,383142 | V | [8] |
| $V_A$ | a calcular | V | soma algébrica |

$$V_A=\left(5400-\frac{54000}{\sqrt{41}}\right)\mathrm V\approx-3033,383142\,\mathrm V$$

> **Resposta b) — [9]:** $\boxed{V_A\approx-3,03\times10^3\,\mathrm V}$.

O potencial é negativo relativamente à referência no infinito. Não tem direção nem sentido, por ser uma grandeza escalar. Não foi fornecida resposta oficial. Guardar este valor para c).

### Alínea c) — Trabalho da força elétrica ao deslocar q de B para A

#### 🟧 [10] Distâncias das fontes ao ponto B

**Geometria:** $r_{iB}=\sqrt{(x_B-x_i)^2+(y_B-y_i)^2}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $x_B,y_B$ | 4; 0 | m | ✅ (9) |
| $x_1,y_1$ | 0; 0 | m | ✅ (2) |
| $x_2,y_2$ | 0; 8 | m | ✅ (4) |
| $r_{1B},r_{2B}$ | a calcular | m | Pitágoras |

$$r_{1B}=\sqrt{(4-0)^2+(0-0)^2}\,\mathrm m=4\,\mathrm m$$
$$r_{2B}=\sqrt{(4-0)^2+(0-8)^2}\,\mathrm m=\sqrt{80}\,\mathrm m=4\sqrt5\,\mathrm m$$

**Resultado [10]:** $r_{1B}=4\,\mathrm m$ e $r_{2B}=\sqrt{80}\,\mathrm m\approx8,944272\,\mathrm m$. Seguem-se os potenciais em B.

#### 🟧 [11] Potencial total em B

**Fórmula original (F2, formulário p. 1):** $V=kq/r$; sobreposição $V_B=V_{1B}+V_{2B}$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $k$ | $9\times10^9$ | N·m²/C² | ✅ (6) |
| $Q_1,Q_2$ | $3\times10^{-6};-6\times10^{-6}$ | C | [1] |
| $r_{1B},r_{2B}$ | $4;\sqrt{80}$ | m | [10] |
| $V_{1B},V_{2B},V_B$ | a calcular | V | F2 |

$$V_{1B}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(3\times10^{-6}\,\mathrm C)}{4\,\mathrm m}=6750\,\mathrm V$$
$$V_{2B}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(-6\times10^{-6}\,\mathrm C)}{\sqrt{80}\,\mathrm m}\approx-6037,383539\,\mathrm V$$
$$V_B=\left(6750-\frac{54000}{\sqrt{80}}\right)\mathrm V\approx712,616461\,\mathrm V$$

**Resultado [11]:** $V_B\approx712,616461\,\mathrm V$ (positivo). Agora conhecemos os potenciais inicial e final.

#### 🟧 [12] Trabalho da força elétrica

**Fórmula original (F3, formulário p. 1):** $W_{A\to B}=q(V_A-V_B)$. Adaptada ao sentido pedido: $W_{B\to A}=q(V_B-V_A)$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $q$ | $4\times10^{-7}$ | C | [1], ✅ (8) |
| $V_B$ | 712,616461 | V | [11], ponto inicial |
| $V_A$ | −3033,383142 | V | [9], ponto final |
| $W_{B\to A}$ | a calcular | J | F3 |

$$W_{B\to A}=(4\times10^{-7}\,\mathrm C)[712,616461-(-3033,383142)]\,\mathrm V$$

$$W_{B\to A}=(4\times10^{-7})(3745,999603)\,\mathrm{C\,V}=1,498399841\times10^{-3}\,\mathrm J$$

> **Resposta c) — [12]:** $\boxed{W_{B\to A}\approx+1,50\times10^{-3}\,\mathrm J=+1,50\,\mathrm{mJ}}$.

O trabalho é positivo: uma carga positiva passa para um potencial inferior, logo a sua energia potencial elétrica diminui. Não se pede o trabalho de um agente exterior. Não foi fornecida resposta oficial.

**Atenção:** não aplicar $W=\vec F_A\cdot\vec d$ com a força em A como se fosse constante durante o percurso. As distâncias às fontes variam e o campo não é uniforme.

## 6. Verificação e interpretação

### Verificação independente do módulo do campo

A partir de F1 e da geometria, os campos individuais fazem entre si um ângulo cujo cosseno é o produto escalar dos versores dos campos: $(4\cdot(-4)+3\cdot5)/(5\sqrt{41})=-1/(5\sqrt{41})$. Desenvolvendo o quadrado do módulo da soma vetorial:

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $E_{1A}$ | 1080 | N/C | [4] |
| $E_{2A}$ | $54000/41$ | N/C | [5] |
| $\cos\phi$ | $-1/(5\sqrt{41})$ | 1 | geometria dos vetores [4–5] |
| $E_A$ | a verificar | N/C | [7] |

$$E_A=\sqrt{1080^2+(54000/41)^2+2(1080)(54000/41)\left(-\frac{1}{5\sqrt{41}}\right)}\,\mathrm{N/C}\approx1676,9683\,\mathrm{N/C}$$

Confirma [7]. Os sinais das componentes [6] confirmam o primeiro quadrante; não confundir o ângulo da resultante com o ângulo de um dos campos individuais.

### Verificação pela energia potencial

**Fórmula original (F4, formulário p. 1):** $E_p=qV$; de F3, $W=-\Delta E_p$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $q$ | $4\times10^{-7}$ | C | [1] |
| $V_B$ | 712,616461 | V | [11] |
| $V_A$ | −3033,383142 | V | [9] |
| $E_{p,B},E_{p,A},\Delta E_p$ | a verificar | J | F4 |

$$E_{p,B}=(4\times10^{-7})(712,616461)\,\mathrm J\approx2,85046584\times10^{-4}\,\mathrm J$$
$$E_{p,A}=(4\times10^{-7})(-3033,383142)\,\mathrm J\approx-1,21335326\times10^{-3}\,\mathrm J$$
$$\Delta E_p=E_{p,A}-E_{p,B}\approx-1,49839984\times10^{-3}\,\mathrm J$$
$$W_{B\to A}=-\Delta E_p\approx+1,49839984\times10^{-3}\,\mathrm J$$

Confirma [12]. A verificação de energia não exige que a carga tenha sido deslocada a velocidade constante.

### Unidades, sinais e coerência física

- Campo: $(\mathrm{N\,m^2/C^2})\mathrm C/\mathrm{m^2}=\mathrm{N/C}$.
- Potencial: $(\mathrm{N\,m^2/C^2})\mathrm C/\mathrm m=\mathrm{N\,m/C}=\mathrm{J/C}=\mathrm V$.
- Trabalho: $\mathrm C\,\mathrm V=\mathrm J$.
- Q₂ tem maior módulo que Q₁, mas está mais longe de A. O campo resultante é quase vertical, sem cancelamento completo da componente horizontal.
- Potencial em A negativo, em B positivo; para $q>0$ o trabalho de B para A é positivo.
- O segmento ilustrado não atravessa nenhuma fonte pontual, evitando singularidades do modelo.

## 7. Resumo para o exame

| Pergunta | Resposta / estratégia |
|---|---|
| Matéria? | «cargas elétricas puntiformes», «campo elétrico», «potencial elétrico», «trabalho realizado pela força elétrica» — eletrostática. |
| Fórmulas? | F1 para campos de cargas pontuais; F2 para potenciais; F3 para trabalho entre os pontos; F4 para verificação. Todas na p. 1 do formulário. |
| Hipóteses? | Fontes pontuais fixas no vácuo; sobreposição; referência de potencial no infinito; carga deslocada não altera as fontes. |
| a) | $\vec E_A\approx(41,23\vec e_x+1676,46\vec e_y)\,\mathrm{N/C}$; $E_A\approx1,68\times10^3\,\mathrm{N/C}$; $88,59^\circ$ com +x, para cima e direita. |
| b) | $V_A\approx-3,03\times10^3\,\mathrm V$. |
| c) | $W_{B\to A}\approx+1,50\times10^{-3}\,\mathrm J$. |
| O que memorizar? | Distância é sempre positiva; o sinal de Q determina o sentido do campo e o sinal do potencial; campos somam-se vetorialmente, potenciais algebricamente; trabalho elétrico = carga × (potencial inicial − final). Não arredondar componentes antes de calcular a resultante. |

**Fontes consultadas:** `Formulário.pdf`, p. 1; `2_3_aulas_cargas_campos_potencial.pdf`, p. 8 (diapositivos 15–16), p. 14 (27–28) e p. 15 (29). Não foram fornecidas soluções oficiais deste exame.

**Visualização no VS Code:** extrair o ZIP para uma pasta, abrir este ficheiro Markdown e pressionar `Ctrl + Shift + V`. O PNG tem caminho relativo e deve permanecer junto do Markdown. O JPEG é fornecido como alternativa para abrir diretamente.
