# Exercício 5 — Eletrostática: campo, potencial, força e trabalho elétrico

![Esboço visual](Esquema_Exercicio_05_Eletrostatica.png)

## 1. Fundamentação a partir do enunciado

| Excerto literal do enunciado ou dado da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «cargas elétricas (consideradas pontuais)» | Cargas fontes localizadas em pontos | Campo e potencial de cargas pontuais; sobreposição |
| «O valor de q é igual a 1,6×10⁻¹⁹ C» | ✅ (1) $q=1,6\times10^{-19}\,\mathrm C$ | Determina os módulos dos campos e os potenciais |
| Figura: «+q», «+2q», «+q» | ✅ (2) $Q_1=+q$ no canto superior esquerdo; ✅ (3) $Q_2=+2q$ no inferior esquerdo; ✅ (4) $Q_3=+q$ no inferior direito | Todas positivas: os campos afastam-se das fontes; os potenciais são positivos |
| «o quadrado tem de lado 5,0 mm» | ✅ (5) $L=5,0\,\mathrm{mm}=5,0\times10^{-3}\,\mathrm m$ (conversão: multiplicar por $10^{-3}$) | Distâncias obtidas por geometria |
| Figura: P na interseção das diagonais; A no vértice superior direito | ✅ (6) posições relativas P e A | P equidistante das três cargas; A não equidistante |
| «campo elétrico resultante no ponto P» | Incógnita vetorial | Campo de cada fonte e soma vetorial |
| «potencial elétrico resultante no ponto P» | Incógnita escalar | Potencial de cada fonte e soma algébrica |
| «uma carga elétrica igual a -100 q no ponto P» | ✅ (7) $q_0=-100q$ (C); valor numérico a calcular | Força elétrica $\vec F=q_0\vec E$; carga negativa inverte sentido |
| «trabalho realizado pela força elétrica quando a carga é deslocada do ponto P para o ponto A» | ✅ (8) início P, fim A | Trabalho a partir dos potenciais dos extremos; campo não uniforme |

**Conceitos novos.** Campo elétrico é uma grandeza vetorial que indica a força por unidade de carga positiva de prova. Potencial elétrico é a energia potencial por unidade de carga, uma grandeza escalar. Uma soma de campos pode ser nula sem que a soma de potenciais seja nula. Trabalho é transferência de energia por uma força durante um deslocamento.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas fontes fixas e pontuais; $q_0$ não altera a distribuição | O enunciado representa cargas pontuais em posições definidas | Aplicar sobreposição e manter os potenciais durante o deslocamento |
| (Y) | Meio equivalente ao vácuo | Meio não especificado; modelo habitual de eletrostática com a constante do formulário | Calcular numericamente os campos e potenciais; noutro meio os valores podem mudar |
| (Z) | P é o centro geométrico; eixos $+x$ para a direita e $+y$ para cima | P é representado no encontro das diagonais | Calcular distâncias, componentes e sentidos |
| (T) | Potencial de referência nulo no infinito | Convenção da expressão de potencial de carga pontual | Fixar os valores absolutos de potencial; o trabalho independe da referência |

Referências verificadas na sebenta `2_3_aulas_cargas_campos_potencial.pdf`: página PDF 8, diapositivos 15 e 16 (campo e sobreposição vetorial); página 14, diapositivos 27 e 28 (força conservativa, energia potencial e potencial escalar); página 15, diapositivo 29 (potencial de carga pontual). A constante $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$ é retirada da página 2 do `Formulário.pdf`. Não se substitui o valor de $q$ do enunciado pelo valor mais preciso da carga elementar do formulário.

## 3. Fórmulas do formulário e unidades SI

As fórmulas físicas de partida seguintes constam todas da página 1 do `Formulário.pdf`. As restantes relações são geometria, álgebra, conversões ou deduções por sobreposição.

### 3.1 Campo de uma carga pontual

Original: $|\vec E|=k\dfrac{q}{r^2}$. Como as fontes são positivas, $q$ representa aqui a magnitude da carga fonte. Justificação: ✅ (1)–(6), alínea a); hipóteses (X), (Y), (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C = V/m |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte (na fórmula) | C |
| $r$ | Distância fonte–ponto | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_i$ | N/C | N/C | a calcular [2–3] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_1,Q_3$ | C | C | $1,6\times10^{-19}$, (1),(2),(4) |
| $Q_2$ | C | C | $2(1,6\times10^{-19})$, (1),(3) |
| $r$ | m | m | a calcular [1] |

Sobreposição: a soma vetorial $\vec E=\sum_i\vec E_i$ é fundamentada na sebenta p. 8 e decorre da soma das forças $\sum_i\vec F_i$ e de $\vec F=q_0\vec E$ (formulário p. 1), dividindo pela mesma carga de prova não nula. A carga de prova é apenas um recurso conceptual nesta dedução; não se coloca fisicamente em P na alínea a).

### 3.2 Potencial de uma carga pontual

Original: $V=k\dfrac{q}{r}$. Justificação: ✅ (1)–(6), alíneas b) e d); (X), (Y), (Z), (T).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V$ | Potencial elétrico | V = J/C |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte com sinal | C |
| $r$ | Distância fonte–ponto | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_i$ | V | V | a calcular [5], [10] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_1,Q_3$ | C | C | $1,6\times10^{-19}$, (1),(2),(4) |
| $Q_2$ | C | C | $2q$, (3) |
| $r$ | m | m | a calcular [1], [9] |

A soma dos potenciais é algébrica: $V=\sum_i V_i$. Deduz-se da aditividade do trabalho das forças e de $W=q_0(V_i-V_f)$, tomando o potencial nulo no infinito (T). O potencial não tem direção nem sentido.

### 3.3 Força elétrica

Original: $\vec F=q\vec E$. Justificação: ✅ (7) e campo da alínea a); (X), (Y), (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga que sofre a força | C |
| $\vec E$ | Campo produzido pelas outras cargas | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | a calcular [8] |
| $q_0$ | C | C | $-100q$, valor numérico a calcular [7] |
| $\vec E(P)$ | N/C | N/C | a calcular [4] |

### 3.4 Trabalho da força elétrica

Original: $W_{A\to B}=q(V_A-V_B)$. Aqui os extremos são P e A, não A e B. Justificação: ✅ (7),(8); (X),(Y),(T).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $W$ | Trabalho elétrico | J |
| $q$ | Carga deslocada, com sinal | C |
| $V_A,V_B$ | Potenciais inicial e final na fórmula original | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{P\to A}$ | J | J | a calcular [11] |
| $q_0$ | C | C | a calcular [7] |
| $V(P)$ | V | V | a calcular [6] |
| $V(A)$ | V | V | a calcular [10] |

## 4. Tabelas por objeto e região

As coordenadas são definidas pela geometria, com origem no vértice inferior esquerdo (X–Z). Os valores derivados ainda não calculados ficam em aberto.

### Carga fonte 1 — superior esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | (1),(2): +q | substituição | +1,6×10⁻¹⁹ C |
| Posição | $(x_1,y_1)$ | (5),(6) | $(0,L)$ | (0; 0,005) m |
| Distâncias | $r_{1P},r_{1A}$ | geometria | [1],[9] | a calcular |

### Carga fonte 2 — inferior esquerda

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | (1),(3): +2q | 2×1,6×10⁻¹⁹ | +3,2×10⁻¹⁹ C |
| Posição | $(x_2,y_2)$ | (Z) | origem | (0; 0) m |
| Distâncias | $r_{2P},r_{2A}$ | geometria | [1],[9] | a calcular |

### Carga fonte 3 — inferior direita

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_3$ | (1),(4): +q | substituição | +1,6×10⁻¹⁹ C |
| Posição | $(x_3,y_3)$ | (5),(6) | $(L,0)$ | (0,005; 0) m |
| Distâncias | $r_{3P},r_{3A}$ | geometria | [1],[9] | a calcular |

### Ponto P

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Posição | $(x_P,y_P)$ | (5),(6),(Z) | $(L/2,L/2)$ | (0,0025; 0,0025) m |
| Campo | $\vec E(P)$ | a) | soma [4] | a calcular |
| Potencial | $V(P)$ | b) | soma [6] | a calcular |

### Ponto A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Posição | $(x_A,y_A)$ | (5),(6) | $(L,L)$ | (0,005; 0,005) m |
| Potencial | $V(A)$ | d) | soma [10] | a calcular |

### Carga de prova

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_0$ | (7): −100q | [7] | a calcular |
| Força em P | $\vec F_e$ | c) | [8] | a calcular |
| Trabalho | $W$ | (8) | [11] | a calcular |

## 5. Resolução sequencial

### Alínea a) — Campo elétrico no ponto P

#### 🟧 [1] Distância comum das três fontes a P

**Objetivo:** obter a distância que entra na fórmula de campo e potencial.

**Relação geométrica (Pitágoras, não fórmula física):** $r=\sqrt{(L/2)^2+(L/2)^2}=L/\sqrt2$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $L$ | m | $0,0050$, ✅ (5) |
| $r$ | m | a calcular |

$$r=\sqrt{(0,0025\,\mathrm m)^2+(0,0025\,\mathrm m)^2}=\sqrt{1,25\times10^{-5}\,\mathrm{m^2}}=0,003535533906\,\mathrm m$$

**Resultado [1]:** $r_{1P}=r_{2P}=r_{3P}=r=3,535533906\times10^{-3}\,\mathrm m$. A diagonal faz 45° com os eixos. Usaremos esta distância sem arredondamento intermédio.

#### 🟧 [2] Campos das duas cargas de valor +q

**Fórmula original (formulário p. 1):** $|\vec E|=kq/r^2$, (X–Z).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_1,Q_3$ | C | $+1,6\times10^{-19}$, (1),(2),(4) |
| $r$ | m | [1], $0,003535533906$ |
| $E_1,E_3$ | N/C | a calcular |

$$E_1=E_3=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(1,6\times10^{-19}\,\mathrm C)}{1,25\times10^{-5}\,\mathrm{m^2}}=1,15072\times10^{-4}\,\mathrm{N/C}$$

Q1 está acima e à esquerda de P: o campo afasta-se dela, para baixo e para a direita. Q3 está abaixo e à direita: o campo aponta para cima e para a esquerda. Os dois vetores têm o mesmo módulo e sentidos opostos:

$$\vec E_1=\frac{1,15072\times10^{-4}}{\sqrt2}(\vec e_x-\vec e_y)\,\mathrm{N/C},\qquad \vec E_3=-\vec E_1$$

**Resultado [2]:** os módulos são iguais e os campos cancelam-se. Falta o campo de Q2.

#### 🟧 [3] Campo da carga +2q

**Fórmula original (p. 1):** $|\vec E|=kq/r^2$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_2$ | C | $2(1,6\times10^{-19})=3,2\times10^{-19}$, (1),(3) |
| $r$ | m | [1] |
| $E_2$ | N/C | a calcular |

$$E_2=\frac{(8,99\times10^9)(3,2\times10^{-19})}{1,25\times10^{-5}}\,\mathrm{N/C}=2,30144\times10^{-4}\,\mathrm{N/C}$$

Q2 é positiva e está abaixo e à esquerda de P; logo, o campo aponta para cima e para a direita, a 45° do semieixo positivo de x.

**Resultado [3]:** $\vec E_2=E_2(\vec e_x+\vec e_y)/\sqrt2$. Segue-se a soma.

#### 🟧 [4] Campo resultante — vetor e módulo

**Fórmula de partida (p. 1):** $\vec F=q\vec E$; dedução da sobreposição (secção 3.1, sebenta p. 8): $\vec E_P=\vec E_1+\vec E_2+\vec E_3$. Componentes por geometria: $E_x=E_2\cos45^\circ$, $E_y=E_2\sin45^\circ$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec E_1,\vec E_3$ | N/C | [2], opostos |
| $E_2$ | N/C | [3], $2,30144\times10^{-4}$ |
| $\theta$ | rad (SI), ° (escolha) | 45°, geometria do quadrado |
| $E_x,E_y,\vec E_P,\lvert\vec E_P\rvert$ | N/C | a calcular |

$$\vec E_P=\underbrace{(\vec E_1+\vec E_3)}_{\vec 0}+\vec E_2=\vec E_2$$

$$E_x=E_y=\frac{2,30144\times10^{-4}\,\mathrm{N/C}}{\sqrt2}=1,627363830\times10^{-4}\,\mathrm{N/C}$$

$$|\vec E_P|=\sqrt{E_x^2+E_y^2}=2,30144\times10^{-4}\,\mathrm{N/C}$$

**Resposta a) [4]:**

$$\boxed{\vec E_P\simeq (1,6\vec e_x+1,6\vec e_y)\times10^{-4}\,\mathrm{N/C}}$$

$$\boxed{|\vec E_P|\simeq2,3\times10^{-4}\,\mathrm{N/C}}$$

Direção: diagonal Q2–A; sentido de P para A (45° com +x). O resultado coincide com o professor. A representação encontra-se no painel esquerdo do esquema. Na próxima alínea, a soma é escalar, não vetorial.

### Alínea b) — Potencial elétrico em P

#### 🟧 [5] Potenciais individuais

**Fórmula original (p. 1):** $V=kq/r$; (X–Z),(T).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_1,Q_3$ | C | $+1,6\times10^{-19}$, (1),(2),(4) |
| $Q_2$ | C | $+3,2\times10^{-19}$, (1),(3) |
| $r$ | m | [1] |
| $V_{1P},V_{2P},V_{3P}$ | V | a calcular |

$$V_{1P}=V_{3P}=\frac{(8,99\times10^9)(1,6\times10^{-19})}{0,003535533906}\,\mathrm V=4,068409576\times10^{-7}\,\mathrm V$$

$$V_{2P}=\frac{(8,99\times10^9)(3,2\times10^{-19})}{0,003535533906}\,\mathrm V=8,136819152\times10^{-7}\,\mathrm V$$

**Resultado [5]:** os três potenciais são positivos, apesar de dois campos serem opostos. Segue-se a soma.

#### 🟧 [6] Potencial total em P

**Fórmula de partida (p. 1):** $V=kq/r$; sobreposição escalar deduzida na secção 3.2: $V(P)=V_{1P}+V_{2P}+V_{3P}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $V_{1P},V_{3P}$ | V | [5], $4,068409576\times10^{-7}$ cada |
| $V_{2P}$ | V | [5], $8,136819152\times10^{-7}$ |
| $V(P)$ | V | a calcular |

$$V(P)=(4,068409576+8,136819152+4,068409576)\times10^{-7}\,\mathrm V=1,627363830\times10^{-6}\,\mathrm V$$

**Resposta b) [6]:** $\boxed{V(P)\simeq1,63\times10^{-6}\,\mathrm V}$ (ou $1,6\times10^{-6}\,\mathrm V$ a dois algarismos significativos). O professor indica $1,62\times10^{-6}$ V; a diferença é pequena, compatível com truncamento ou arredondamentos intermédios, cuja origem exata não conhecemos. Guardar [6] para o trabalho.

### Alínea c) — Força elétrica sobre a carga de prova

#### 🟧 [7] Valor da carga de prova

**Relação algébrica dada pelo enunciado:** $q_0=-100q$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q$ | C | $1,6\times10^{-19}$, (1) |
| $-100$ | 1 | (7), fator sem unidade |
| $q_0$ | C | a calcular |

$$q_0=-100(1,6\times10^{-19}\,\mathrm C)=-1,6\times10^{-17}\,\mathrm C$$

**Resultado [7]:** carga negativa, a usar com o sinal na fórmula vetorial.

#### 🟧 [8] Força elétrica em P — vetor e intensidade

**Fórmula original (p. 1):** $\vec F=q\vec E$. Aqui $q=q_0$; (X–Z).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q_0$ | C | [7], $-1,6\times10^{-17}$ |
| $\vec E_P$ | N/C | [4], $1,627363830\times10^{-4}(\vec e_x+\vec e_y)$ |
| $\vec F_e,\lvert\vec F_e\rvert$ | N | a calcular |

$$\vec F_e=(-1,6\times10^{-17}\,\mathrm C)(1,627363830\times10^{-4}\,\mathrm{N/C})(\vec e_x+\vec e_y)$$

$$\vec F_e=-2,603782128\times10^{-21}(\vec e_x+\vec e_y)\,\mathrm N$$

O módulo é sempre positivo; da mesma expressão vetorial resulta $|\vec F_e|=|q_0||\vec E_P|$:

$$|\vec F_e|=(1,6\times10^{-17}\,\mathrm C)(2,30144\times10^{-4}\,\mathrm{N/C})=3,682304\times10^{-21}\,\mathrm N$$

**Resposta c) [8]:**

$$\boxed{\vec F_e\simeq(-2,6\vec e_x-2,6\vec e_y)\times10^{-21}\,\mathrm N}$$

$$\boxed{|\vec F_e|\simeq3,68\times10^{-21}\,\mathrm N}$$

Direção: diagonal Q2–A; sentido de P para Q2, para baixo e para a esquerda (225° medidos no sentido anti-horário desde +x). Coincide com o professor. Representação no painel central do esquema. O campo não muda de sentido por se introduzir a carga negativa; é a força que muda. Para calcular o trabalho não se deve multiplicar esta força inicial pela distância, pois o campo varia ao longo do percurso.

### Alínea d) — Trabalho da força elétrica de P para A

#### 🟧 [9] Distâncias de cada fonte ao ponto A

**Relações geométricas:** dois lados e uma diagonal do quadrado. $r_{1A}=r_{3A}=L$, $r_{2A}=\sqrt{L^2+L^2}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $L$ | m | (5), $0,0050$ |
| $r_{1A},r_{2A},r_{3A}$ | m | a calcular |

$$r_{1A}=r_{3A}=0,0050\,\mathrm m$$

$$r_{2A}=\sqrt{(0,0050\,\mathrm m)^2+(0,0050\,\mathrm m)^2}=0,007071067812\,\mathrm m$$

**Resultado [9]:** $r_{1A}=r_{3A}=5,0$ mm; $r_{2A}=7,071067812$ mm. Estas distâncias são diferentes das distâncias a P.

#### 🟧 [10] Potencial resultante em A

**Fórmula original (p. 1):** $V=kq/r$, com soma escalar (secção 3.2).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $Q_1,Q_3$ | C | $1,6\times10^{-19}$, (1),(2),(4) |
| $Q_2$ | C | $3,2\times10^{-19}$, (1),(3) |
| $r_{1A},r_{3A}$ | m | [9], $0,0050$ |
| $r_{2A}$ | m | [9], $0,007071067812$ |
| $V_{1A},V_{2A},V_{3A},V(A)$ | V | a calcular |

$$V_{1A}=V_{3A}=\frac{(8,99\times10^9)(1,6\times10^{-19})}{0,0050}\,\mathrm V=2,8768\times10^{-7}\,\mathrm V$$

$$V_{2A}=\frac{(8,99\times10^9)(3,2\times10^{-19})}{0,007071067812}\,\mathrm V=4,068409576\times10^{-7}\,\mathrm V$$

$$V(A)=(2,8768+4,068409576+2,8768)\times10^{-7}\,\mathrm V=9,822009576\times10^{-7}\,\mathrm V$$

**Resultado [10]:** $V(A)=9,822009576\times10^{-7}\,\mathrm V$. O potencial de A é inferior ao de P. Usar os dois na fórmula do trabalho.

#### 🟧 [11] Trabalho realizado pela força elétrica

**Fórmula original (p. 1):** $W_{A\to B}=q(V_A-V_B)$. Adaptando os nomes dos pontos: $W_{P\to A}=q_0[V(P)-V(A)]$. (X),(Y),(T).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q_0$ | C | [7], $-1,6\times10^{-17}$ |
| $V(P)$ | V | [6], $1,627363830\times10^{-6}$ |
| $V(A)$ | V | [10], $9,822009576\times10^{-7}$ |
| $W_{P\to A}$ | J | a calcular |

$$W_{P\to A}=(-1,6\times10^{-17}\,\mathrm C)[1,627363830\times10^{-6}-9,822009576\times10^{-7}]\,\mathrm V$$

$$=(-1,6\times10^{-17})(6,451628728\times10^{-7})\,\mathrm J=-1,032260596\times10^{-23}\,\mathrm J$$

**Resposta d) [11]:** $\boxed{W_{P\to A}\simeq-1,03\times10^{-23}\,\mathrm J}$. A força elétrica realiza trabalho negativo: a carga negativa desloca-se para um potencial menor, aumentando a sua energia potencial. O professor indica $-1,04\times10^{-23}$ J; diferença inferior a 1%, compatível com aproximações numéricas, mas sem confirmação da origem. Para efetuar o deslocamento a velocidade constante, um agente externo teria de realizar trabalho positivo de igual módulo; não é o trabalho pedido.

## 6. Verificação e interpretação

- **Simetria:** os campos Q1 e Q3 têm sentidos contrários e módulos iguais. A resultante coincide com o campo de Q2. Os seus potenciais, em contrapartida, são iguais e positivos.
- **Unidades:** $kq/r^2$ dá N/C; $kq/r$ dá N·m/C = V; $qE$ dá N; $q\Delta V$ dá C·V = J.
- **Sinais:** a carga de prova negativa sofre força oposta ao campo. O trabalho usa potencial inicial menos potencial final, e não a variação final menos inicial.
- **Verificação pela energia potencial:** fórmula original $E_p=qV$ (formulário p. 1), $E_p(P)=(-1,6\times10^{-17})(1,627363830\times10^{-6})=-2,603782128\times10^{-23}\,\mathrm J$; $E_p(A)=(-1,6\times10^{-17})(9,822009576\times10^{-7})=-1,571521532\times10^{-23}\,\mathrm J$. Logo $\Delta E_p=E_p(A)-E_p(P)=+1,032260596\times10^{-23}\,\mathrm J$ e $W=-\Delta E_p$, em acordo com [11]. Esta relação decorre do caráter conservativo da força (sebenta p. 14).
- **Modelo:** o caminho P–A não passa por nenhuma carga fonte; o trabalho depende apenas dos extremos. Não se pode aplicar $W=\vec F\cdot\vec d$ com a força inicial como se fosse constante, porque as distâncias às cargas mudam.
- Os resultados conservam algarismos adicionais apenas para permitir comparação com a solução impressa. Com dois algarismos significativos, b) $1,6\times10^{-6}$ V, c) $3,7\times10^{-21}$ N e d) $-1,0\times10^{-23}$ J.

## 7. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «cargas pontuais», «campo elétrico resultante», «potencial elétrico», «trabalho» |
| Fórmulas? | Campo de carga pontual, potencial de carga pontual, força elétrica e trabalho por diferença de potencial; todas no formulário p. 1 |
| Hipóteses? | Cargas fixas, meio equivalente ao vácuo, P no centro, referência no infinito |
| a) | [4] $\vec E_P\simeq1,6\times10^{-4}(\vec e_x+\vec e_y)$ N/C; módulo $2,3\times10^{-4}$ N/C |
| b) | [6] $1,63\times10^{-6}$ V |
| c) | [8] $\vec F_e\simeq-2,6\times10^{-21}(\vec e_x+\vec e_y)$ N; módulo $3,68\times10^{-21}$ N |
| d) | [11] $-1,03\times10^{-23}$ J |
| O que memorizar? | Campo é vetor, potencial é escalar; uma carga negativa inverte o sentido da força; trabalho elétrico = carga vezes potencial inicial menos final. |

## 8. Entrega e visualização

Extrair o ZIP para uma pasta, mantendo este Markdown e o PNG juntos. No VS Code, abrir o Markdown e usar `Ctrl + Shift + V`. A versão JPEG é uma alternativa para abrir a imagem separadamente. A integridade dos ficheiros e os caminhos relativos foram verificados; a pré-visualização na instalação local do VS Code não foi testada.
