# Época Normal 2026 — P.1 | Eletrostática

![Esboço visual](Esquema_Normal_2026_P1.png)

## 1. Fundamentação a partir do enunciado

### Enunciado

> Duas cargas elétricas, estão fixas nos pontos A e D no vácuo, tal como se represente na figura. Os valores das cargas são: Q1 = −2,5 µC e Q2 = 5 µC. A constante eletrostática do vácuo é, k = 9 × 10⁹ N m² C⁻².
>
> a) (11%) a intensidade, direção e o sentido do campo elétrico no ponto C.
>
> b) (9%) o potencial elétrico no ponto B.
>
> c) (10%) o trabalho da força elétrica resultante que atua numa carga, q = 0,5 µC, ao ser levada de B para C.

| Excerto literal do enunciado / figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Duas cargas elétricas, estão fixas nos pontos A e D no vácuo» | Fontes pontuais fixas (modelo X); meio: vácuo | Campos e potenciais de cada fonte, seguidos de sobreposição; campo eletrostático conservativo |
| «Q1 = −2,5 µC» | ✅ (1) $Q_1=-2,5\,\mu\mathrm C$, em D (figura) | Campo aponta para D; potencial individual negativo |
| «Q2 = 5 µC» | ✅ (2) $Q_2=+5\,\mu\mathrm C$, em A (figura) | Campo afasta-se de A; potencial individual positivo |
| «k = 9 × 10⁹ N m² C⁻²» | ✅ (3) $k=9\times10^9\,\mathrm{N\,m^2/C^2}$ | Constante das expressões de campo e potencial de cargas pontuais; usar este valor, não outro arredondamento |
| Figura: AC «4,0 m» | ✅ (4) $AC=4,0\,\mathrm m$ | Distância de $Q_2$ a C |
| Figura: DC «3,0 m» | ✅ (5) $DC=3,0\,\mathrm m$ | Distância de $Q_1$ a C |
| Figura: CB «4,0 m» | ✅ (6) $CB=4,0\,\mathrm m$ | Permite obter AB e DB |
| Figura: ângulo reto em C | ✅ (7) $DC\perp AB$; $90^\circ$ | Campos em C perpendiculares; Pitágoras para DB |
| «intensidade, direção e o sentido do campo elétrico no ponto C» | 🟧 [3–6] campos individuais, resultante, módulo e ângulo a calcular | Campo pontual e soma vetorial |
| «potencial elétrico no ponto B» | 🟧 [7–8] potenciais individuais e total a calcular | $V=kq/r$, somado algebricamente |
| «q = 0,5 µC» | ✅ (8) $q=+0,5\,\mu\mathrm C$ | Carga de prova; intervém no trabalho, não nas alíneas a) e b) |
| «trabalho da força elétrica resultante ... de B para C» | 🟧 [9–11] potencial em C e trabalho a calcular; B inicial, C final | $W_{B\to C}=q(V_B-V_C)$; não usar campo constante |

**Conceitos novos / essenciais:** o campo elétrico é um vetor que indica a força por unidade de carga positiva; o potencial elétrico é um escalar que representa energia potencial por unidade de carga. Uma carga negativa cria um campo dirigido para si, mas o seu potencial é negativo em relação ao infinito. Distância é sempre positiva, mesmo quando uma coordenada é negativa.

## 2. Hipóteses e limitações

| Referência | Hipótese / convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas fontes pontuais, fixas, sem alteração durante a transferência de q | Enunciado fornece posições e cargas fixas; não fornece dimensões | Aplicar expressões de carga pontual e campo conservativo |
| (Y) | Potencial nulo no infinito | Referência implícita em $V=kq/r$ | Calcular potenciais absolutos; a diferença não depende desta escolha |
| (Z) | Referencial com origem em C, +x para a direita, +y para cima | Compatível com a figura e o ângulo reto | Dar componentes e ângulo sem ambiguidades |
| (U) | Carga de prova só é colocada em c); não altera as fontes | Enunciado separa as alíneas; fontes fixas | Excluir o campo e potencial próprios de q |
| (T) | Percurso B→C não atravessa fontes; segmento representado é ilustrativo | B e C situam-se à direita de A e abaixo de D | Trabalho elétrico depende só dos extremos |

Não é necessário supor velocidade constante nem ausência de força exterior para determinar o trabalho **da força elétrica**. Não há dados para calcular trabalho exterior sem condições adicionais. O campo de cargas pontuais é não uniforme.

### Fontes consultadas (paginação física dos PDFs)

- `Formulário.pdf`, p. 1, primeiras duas linhas: módulo do campo de uma carga pontual, força elétrica, potencial, energia potencial e trabalho elétrico.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 8, diapositivos 15–16: módulo, sentido e sobreposição vetorial dos campos; p. 14, diapositivos 27–28: força conservativa, energia potencial e potencial escalar; p. 15, diapositivo 29: potencial de carga pontual e diferença de potencial num campo conservativo.
- Nota de rigor: a expressão do módulo do campo no formulário está impressa com $q$ sem barras de módulo. Para carga negativa, o módulo é calculado com $|q|$ e o sinal determina o sentido. O diapositivo 16 mostra a forma vetorial com carga assinada. Não se atribui um módulo negativo.

## 3. Fórmulas do formulário, símbolos SI e aplicação

### F1 — Campo de carga pontual (Formulário, p. 1)

$$|\vec E|=k\frac{q}{r^2}\quad\text{(expressão impressa)}$$

Aplicação rigorosa: $|\vec E_i|=k|Q_i|/r_i^2$; a direção é radial, para fora da carga positiva ou para a carga negativa. Justificação: ✅ (1–5), (7); (X), (Z). Sobreposição vetorial fundamentada no diapositivo 16, não uma nova lei física independente: $\vec E_C=\vec E_{1C}+\vec E_{2C}$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E_i$, $|\vec E_i|$ | Campo individual e módulo | N/C = V/m |
| $k$ | Constante eletrostática | N·m²/C² |
| $Q_i$ (q na fórmula) | Carga fonte | C |
| $r_i$ | Distância fonte–observação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | ✅ (3) $9\times10^9$ |
| $Q_1,Q_2$ | C | C | ✅ (1–2); conversão 🟧 [1] a calcular |
| $r_{1C}$ | m | m | ✅ (5) 3,0 |
| $r_{2C}$ | m | m | ✅ (4) 4,0 |
| $\vec E_{1C},\vec E_{2C}$ | N/C | N/C | 🟧 [3] a calcular |
| $\vec E_C$ | N/C | N/C | 🟧 [4] a calcular |

### F2 — Potencial de carga pontual (Formulário, p. 1)

$$V=k\frac{q}{r}$$

Justificação: ✅ (1–7), pedido de b) e necessidade de $V_C$ em c); (X), (Y), (U). A soma é algébrica, pois o potencial é escalar (sebenta p. 14, diapositivo 28). Também se deduz da superposição do campo e da linearidade da diferença de potencial (p. 15, diapositivo 29).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial individual | V = J/C |
| $k$ | Constante eletrostática | N·m²/C² |
| $q$ (aqui $Q_i$) | Carga fonte assinada | C |
| $r$ | Distância fonte–observação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | ✅ (3) $9\times10^9$ |
| $Q_1,Q_2$ | C | C | ✅ (1–2); [1] a calcular |
| $r_{1B},r_{2B}$ | m | m | [2] a calcular |
| $r_{1C},r_{2C}$ | m | m | ✅ (5), (4): 3,0; 4,0 |
| $V_{1B},V_{2B},V_B$ | V | V | [7–8] a calcular |
| $V_{1C},V_{2C},V_C$ | V | V | [9–10] a calcular |

### F3 — Trabalho da força elétrica (Formulário, p. 1)

$$W_{A\to B}=q(V_A-V_B)$$

Os índices A e B da expressão impressa representam genericamente o ponto inicial e o final. Neste exercício, o ponto inicial é B e o final C; portanto $W_{B\to C}=q(V_B-V_C)$. Justificação: ✅ (8) e pedido literal de c); (X), (U), (T). A força eletrostática é conservativa, como explicado na p. 14 da sebenta.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho elétrico | J |
| $q$ | Carga deslocada | C |
| $V_A,V_B$ (genéricos) | Potencial inicial e final | V |

| Símbolo na aplicação | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | ✅ (8); [1] a calcular |
| $V_B$ | V | V | [8] a calcular |
| $V_C$ | V | V | [10] a calcular |
| $W_{B\to C}$ | J | J | [11] a calcular |

### F4 — Energia potencial (Formulário, p. 1; usada na verificação)

$$E_p=qV$$

Justificação: ✅ (8), deslocamento entre pontos com potenciais distintos; (X), (Y), (U). A relação $W=-\Delta E_p$ é deduzida por subtração das energias e comparação com F3 (também explícita no diapositivo 27).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga deslocada | C |
| $V$ | Potencial das fontes no ponto | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | ✅ (8); [1] a calcular |
| $V_B,V_C$ | V | V | [8], [10] a calcular |
| $E_{p,B},E_{p,C}$ | J | J | a calcular na verificação |

### Relações matemáticas (não são fórmulas físicas adicionais)

Distâncias geométricas: $r_{1B}=\sqrt{DC^2+CB^2}$, $r_{2B}=AC+CB$. Soma de vetores em coordenadas cartesianas: componentes somam-se por eixo; módulo por Pitágoras, $|\vec E|=\sqrt{E_x^2+E_y^2}$; ângulo com +x, $\theta=\arctan(E_y/E_x)$ quando as duas componentes são positivas. O ângulo é adimensional em SI (rad), apresentado em graus para o exame.

## 4. Tabelas por objeto e conversões previstas

### Carga fonte Q1 — posição D

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) −2,5 µC | multiplicar por $10^{-6}$ C/µC | [1] a calcular |
| Posição | D | ✅ (5), (7); (Z) | origem em C | $(0,3)$ m |
| Distância a C | $r_{1C}$ | ✅ (5) 3,0 m | já em SI | 3,0 m |
| Distância a B | $r_{1B}$ | ✅ (5–7) | Pitágoras | [2] a calcular |
| Campo em C | $\vec E_{1C}$ | ✅ (1), (3), (5) | F1, sentido para D | [3] a calcular |
| Potencial em B e C | $V_{1B},V_{1C}$ | carga e distâncias | F2 | [7], [9] a calcular |

### Carga fonte Q2 — posição A

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (2) +5 µC | multiplicar por $10^{-6}$ C/µC | [1] a calcular |
| Posição | A | ✅ (4); (Z) | à esquerda de C | $(-4,0)$ m |
| Distância a C | $r_{2C}$ | ✅ (4) 4,0 m | já em SI | 4,0 m |
| Distância a B | $r_{2B}$ | ✅ (4), (6) | somar segmentos colineares | [2] a calcular |
| Campo em C | $\vec E_{2C}$ | ✅ (2–4) | F1, afasta-se de A | [3] a calcular |
| Potencial em B e C | $V_{2B},V_{2C}$ | carga e distâncias | F2 | [7], [9] a calcular |

### Pontos de observação e carga deslocada

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Posição C | C | (Z) | origem escolhida | $(0,0)$ m |
| Posição B | B | ✅ (6), (Z) | à direita de C | $(4,0)$ m |
| Carga de prova | $q$ | ✅ (8) +0,5 µC | multiplicar por $10^{-6}$ C/µC | [1] a calcular |
| Campo resultante | $\vec E_C$ | campos individuais | soma vetorial | [4–6] a calcular |
| Potenciais | $V_B,V_C$ | contribuições individuais | soma algébrica | [8], [10] a calcular |
| Trabalho | $W_{B\to C}$ | pedido c) | F3 | [11] a calcular |

## 5. Resolução sequencial

### 🟧 [1] — Converter as três cargas em coulomb

**Relação de conversão:** $1\,\mu\mathrm C=10^{-6}\,\mathrm C$ (prefixo micro).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $Q_1$ | C | ✅ (1) −2,5 µC |
| $Q_2$ | C | ✅ (2) +5 µC |
| $q$ | C | ✅ (8) +0,5 µC |
| Valores convertidos | C | a calcular |

$$Q_1=-2,5\times10^{-6}\,\mathrm C$$
$$Q_2=5\times10^{-6}\,\mathrm C$$
$$q=0,5\times10^{-6}\,\mathrm C=5,0\times10^{-7}\,\mathrm C$$

**Resultado [1]:** as três cargas acima estão em SI. O sinal é conservado. Próximo passo: estabelecer as distâncias.

### 🟧 [2] — Distâncias das fontes ao ponto B

**Relação geométrica:** teorema de Pitágoras e adição de segmentos colineares.

$$r_{1B}=DB=\sqrt{DC^2+CB^2},\qquad r_{2B}=AB=AC+CB$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $DC$ | m | 3,0 ✅ (5) |
| $CB$ | m | 4,0 ✅ (6) |
| $AC$ | m | 4,0 ✅ (4) |
| $r_{1B},r_{2B}$ | m | a calcular |

$$r_{1B}=\sqrt{(3,0\,\mathrm m)^2+(4,0\,\mathrm m)^2}=\sqrt{25\,\mathrm{m^2}}=5,0\,\mathrm m$$
$$r_{2B}=4,0\,\mathrm m+4,0\,\mathrm m=8,0\,\mathrm m$$

**Resultado [2]:** $r_{1B}=5,0\,\mathrm m$ e $r_{2B}=8,0\,\mathrm m$. Guardar para b). As distâncias a C já são dadas: 3 m e 4 m.

---

## Alínea a) — Campo elétrico em C

### 🟧 [3] — Calcular os campos individuais em C

**Fórmula original (F1, Formulário p. 1):** $|\vec E|=kq/r^2$. Para o módulo utiliza-se $|Q_i|$, conforme nota de rigor na secção 3.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$, ✅ (3) |
| $Q_1$ | C | $-2,5\times10^{-6}$, [1] |
| $Q_2$ | C | $+5\times10^{-6}$, [1] |
| $r_{1C}$ | m | 3,0 ✅ (5) |
| $r_{2C}$ | m | 4,0 ✅ (4) |
| $|\vec E_{1C}|,|\vec E_{2C}|$ | N/C | a calcular |

#### Campo devido a Q1 (negativa, em D)

$$|\vec E_{1C}|=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(2,5\times10^{-6}\,\mathrm C)}{(3,0\,\mathrm m)^2}$$
$$=\frac{22,5\times10^3}{9}\,\mathrm{N/C}=2500\,\mathrm{N/C}$$

O campo de uma carga negativa aponta **para a carga**. De C para D, deslocamo-nos verticalmente para cima. Logo:

$$\boxed{\vec E_{1C}=2500\,\vec e_y\ \mathrm{N/C}}$$

#### Campo devido a Q2 (positiva, em A)

$$|\vec E_{2C}|=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{(4,0\,\mathrm m)^2}$$
$$=\frac{45\times10^3}{16}\,\mathrm{N/C}=2812,5\,\mathrm{N/C}$$

O campo de uma carga positiva aponta **para fora da carga**. A encontra-se à esquerda de C. Logo, o campo em C aponta para a direita:

$$\boxed{\vec E_{2C}=2812,5\,\vec e_x\ \mathrm{N/C}}$$

**Resultado [3]:** dois campos perpendiculares, um para cima e outro para a direita. Os versores $\vec e_x,\vec e_y$ são vetores unitários sem unidade que identificam as direções dos eixos. Próximo: somar os vetores.

### 🟧 [4] — Vetor campo resultante

**Fórmula de origem:** F1 (p. 1 do formulário) aplicada individualmente; princípio de sobreposição, sebenta p. 8, diapositivos 15–16:

$$\vec E_C=\vec E_{1C}+\vec E_{2C}$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\vec E_{1C}$ | N/C | $0\vec e_x+2500\vec e_y$, [3] |
| $\vec E_{2C}$ | N/C | $2812,5\vec e_x+0\vec e_y$, [3] |
| $\vec E_C$ | N/C | a calcular |

$$\vec E_C=(0+2812,5)\vec e_x+(2500+0)\vec e_y$$
$$\boxed{\vec E_C=(2812,5\vec e_x+2500\vec e_y)\,\mathrm{N/C}}$$

**Resultado [4]:** o vetor aponta para o primeiro quadrante. Nenhum dos campos se anula porque são perpendiculares. Próximo: determinar o módulo e o ângulo.

### 🟧 [5] — Intensidade do campo resultante

**Relação geométrica:** Pitágoras aplicado às componentes perpendiculares de [4].

$$|\vec E_C|=\sqrt{E_x^2+E_y^2}$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $E_x$ | N/C | 2812,5 [4] |
| $E_y$ | N/C | 2500 [4] |
| $|\vec E_C|$ | N/C | a calcular |

$$|\vec E_C|=\sqrt{(2812,5\,\mathrm{N/C})^2+(2500\,\mathrm{N/C})^2}$$
$$=\sqrt{7\,910\,156,25+6\,250\,000}\,\mathrm{N/C}$$
$$=\sqrt{14\,160\,156,25}\,\mathrm{N/C}=3762,9983\,\mathrm{N/C}$$

**Resultado [5]:** $|\vec E_C|\approx3,76\times10^3\,\mathrm{N/C}$. Próximo: direção.

### 🟧 [6] — Direção e sentido

**Relação trigonométrica:** no triângulo das componentes, com ângulo contado a partir de +x, o cateto oposto é $E_y$ e o adjacente $E_x$. Ambos são positivos.

$$\tan\theta=\frac{E_y}{E_x},\qquad\theta=\arctan\left(\frac{E_y}{E_x}\right)$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_y$ | N/C | N/C | 2500 [4] |
| $E_x$ | N/C | N/C | 2812,5 [4] |
| $\theta$ | rad | graus | a calcular |

$$\theta=\arctan\left(\frac{2500}{2812,5}\right)=\arctan\left(\frac89\right)$$
$$\theta=0,726642\,\mathrm{rad}\approx41,63^\circ$$

**Resultado [6]:** $\theta\approx41,6^\circ$, medido de +x para +y. Em calculadora, usar modo DEG para obter graus.

### Resposta da alínea a)

$$\boxed{\vec E_C=(2,8125\times10^3\vec e_x+2,500\times10^3\vec e_y)\,\mathrm{N/C}}$$
$$\boxed{|\vec E_C|\approx3,76\times10^3\,\mathrm{N/C},\quad\theta\approx41,6^\circ}$$

Direção: reta que faz 41,6° com o semieixo positivo de x. Sentido: para cima e para a direita (primeiro quadrante). Não foi fornecida solução oficial; verifica-se abaixo.

---

## Alínea b) — Potencial elétrico em B

### 🟧 [7] — Potencial criado por cada fonte em B

**Fórmula original (F2, Formulário p. 1):**

$$V=k\frac{q}{r}$$

Desta vez **não se retira o sinal da carga**, porque o potencial é escalar e pode ser negativo. As distâncias são [2].

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (3) |
| $Q_1$ | C | $-2,5\times10^{-6}$ [1] |
| $Q_2$ | C | $5\times10^{-6}$ [1] |
| $r_{1B}$ | m | 5,0 [2] |
| $r_{2B}$ | m | 8,0 [2] |
| $V_{1B},V_{2B}$ | V | a calcular |

$$V_{1B}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(-2,5\times10^{-6}\,\mathrm C)}{5,0\,\mathrm m}=-\frac{22500}{5}\,\mathrm V=-4500\,\mathrm V$$
$$V_{2B}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{8,0\,\mathrm m}=\frac{45000}{8}\,\mathrm V=5625\,\mathrm V$$

**Resultado [7]:** $V_{1B}=-4500\,\mathrm V$ e $V_{2B}=5625\,\mathrm V$. Próximo: somar algebricamente.

### 🟧 [8] — Potencial total em B

**Fórmula de origem:** F2 (p. 1), aplicada às duas fontes, com sobreposição escalar (sebenta p. 14–15, diapositivos 28–29).

$$V_B=V_{1B}+V_{2B}$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $V_{1B}$ | V | −4500 [7] |
| $V_{2B}$ | V | +5625 [7] |
| $V_B$ | V | a calcular |

$$V_B=-4500\,\mathrm V+5625\,\mathrm V=1125\,\mathrm V$$

### Resposta da alínea b)

$$\boxed{V_B=1125\,\mathrm V=1,125\,\mathrm{kV}}\qquad\text{[8]}$$

O potencial é positivo porque a contribuição positiva é maior em módulo. Não tem direção nem sentido. Guardar o valor para c). Não foi fornecida solução oficial.

---

## Alínea c) — Trabalho da força elétrica resultante de B para C

### 🟧 [9] — Potenciais individuais em C

**Fórmula original (F2, Formulário p. 1):** $V=kq/r$.

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $k$ | N·m²/C² | $9\times10^9$ ✅ (3) |
| $Q_1$ | C | $-2,5\times10^{-6}$ [1] |
| $Q_2$ | C | $5\times10^{-6}$ [1] |
| $r_{1C}$ | m | 3,0 ✅ (5) |
| $r_{2C}$ | m | 4,0 ✅ (4) |
| $V_{1C},V_{2C}$ | V | a calcular |

$$V_{1C}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(-2,5\times10^{-6}\,\mathrm C)}{3,0\,\mathrm m}=-7500\,\mathrm V$$
$$V_{2C}=\frac{(9\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{4,0\,\mathrm m}=11250\,\mathrm V$$

**Resultado [9]:** $V_{1C}=-7500\,\mathrm V$, $V_{2C}=11250\,\mathrm V$. Próximo: potencial total em C.

### 🟧 [10] — Potencial total em C

**Fórmula de origem:** F2 (p. 1) e sobreposição escalar, tal como em [8].

$$V_C=V_{1C}+V_{2C}$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $V_{1C}$ | V | −7500 [9] |
| $V_{2C}$ | V | +11250 [9] |
| $V_C$ | V | a calcular |

$$V_C=-7500\,\mathrm V+11250\,\mathrm V=3750\,\mathrm V$$

**Resultado [10]:** $V_C=3750\,\mathrm V$. C está a potencial superior a B. Próximo: aplicar a expressão do trabalho.

### 🟧 [11] — Trabalho da força elétrica no deslocamento B→C

**Fórmula original (F3, Formulário p. 1):**

$$W_{A\to B}=q(V_A-V_B)$$

Adaptação aos pontos efetivamente pedidos: B é inicial, C é final.

$$W_{B\to C}=q(V_B-V_C)$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $q$ | C | $+5,0\times10^{-7}$ [1] |
| $V_B$ | V | 1125 [8] |
| $V_C$ | V | 3750 [10] |
| $W_{B\to C}$ | J | a calcular |

$$W_{B\to C}=(5,0\times10^{-7}\,\mathrm C)(1125\,\mathrm V-3750\,\mathrm V)$$
$$=(5,0\times10^{-7}\,\mathrm C)(-2625\,\mathrm V)$$
$$=-13125\times10^{-7}\,\mathrm J=-1,3125\times10^{-3}\,\mathrm J$$

A unidade é joule, pois $1\,\mathrm{C\,V}=1\,\mathrm J$.

### Resposta da alínea c)

$$\boxed{W_{B\to C}=-1,3125\times10^{-3}\,\mathrm J\approx-1,31\,\mathrm{mJ}}\qquad\text{[11]}$$

O trabalho elétrico é **negativo**: uma carga positiva ganha energia potencial ao deslocar-se de B para C. Se fosse pedido o trabalho de um agente exterior, com energia cinética constante e sem outras forças a realizar trabalho, seria positivo e de igual módulo. Não é esse o pedido. Não se deve multiplicar o campo calculado em C pelo comprimento BC: o campo varia ao longo do percurso. Não foi fornecida solução oficial.

## 6. Verificação e interpretação física

**Campo:** a forma vetorial da sebenta (p. 8, diapositivo 16), deduzida de F1 com a direção radial, dá $\vec E_i=kQ_i\hat r_i/r_i^2$. Para Q1 o versor fonte→C é $-\vec e_y$, pelo que a carga negativa troca o sentido para +y. Para Q2 o versor é $+\vec e_x$. Confirma [4]. O módulo resultante é maior que cada módulo individual e menor que a sua soma; o ângulo é menor que 45°, pois $E_x>E_y$.

**Unidades:** $[kQ/r^2]=\mathrm{N/C}$; $[kQ/r]=\mathrm{N\,m/C}=\mathrm V$; $[qV]=\mathrm J$.

**Trabalho pela energia potencial:** fórmula original F4, p. 1, $E_p=qV$; relação $W=-\Delta E_p$ obtida por diferença (diapositivo 27).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $q$ | C | $5,0\times10^{-7}$ [1] |
| $V_B$ | V | 1125 [8] |
| $V_C$ | V | 3750 [10] |
| $E_{p,B},E_{p,C},\Delta E_p$ | J | a calcular nesta verificação |

$$E_{p,B}=(5,0\times10^{-7}\,\mathrm C)(1125\,\mathrm V)=5,625\times10^{-4}\,\mathrm J$$
$$E_{p,C}=(5,0\times10^{-7}\,\mathrm C)(3750\,\mathrm V)=1,875\times10^{-3}\,\mathrm J$$
$$\Delta E_p=E_{p,C}-E_{p,B}=1,3125\times10^{-3}\,\mathrm J$$
$$W=-\Delta E_p=-1,3125\times10^{-3}\,\mathrm J$$

Confirma o resultado [11]. O potencial não é campo, e trabalho negativo não significa energia potencial negativa; significa aumento da energia potencial elétrica. O percurso representado não atravessa nenhuma carga fonte.

## 7. Resumo para o exame

| Pergunta | O que recordar |
|---|---|
| Matéria? | «cargas elétricas ... fixas ... no vácuo»: eletrostática de cargas pontuais; «campo» vetorial, «potencial» escalar, «trabalho» conservativo |
| Fórmulas? | Formulário p. 1: $|E|=k|Q|/r^2$ (módulo corrigido), $V=kQ/r$, $W=q(V_i-V_f)$, $E_p=qV$ |
| Hipóteses? | Fontes pontuais fixas, vácuo, referência no infinito, carga de prova sem alterar fontes, eixos definidos |
| a) | $\vec E_C=(2812,5\vec e_x+2500\vec e_y)\,\mathrm{N/C}$; módulo $3,76\times10^3\,\mathrm{N/C}$; 41,6° acima de +x |
| b) | $V_B=1125\,\mathrm V$ |
| c) | $W_{B\to C}=-1,3125\times10^{-3}\,\mathrm J$ |
| O que memorizar? | Campo: módulo positivo, sentido conforme sinal da fonte. Potencial: manter sinal da fonte. Trabalho: potencial inicial menos final. Não confundir coordenada com distância nem usar campo uniforme quando são cargas pontuais. |

Conservar os valores intermédios sem arredondar. Os valores destacados são apresentados com algarismos adicionais para facilitar a conferência; com dois algarismos significativos, os módulos finais são aproximadamente $3,8\times10^3\,\mathrm{N/C}$, $1,1\times10^3\,\mathrm V$ e $-1,3\times10^{-3}\,\mathrm J$.

## 8. Pré-visualização no VS Code

Extrair o ZIP para uma pasta, manter o Markdown e o PNG juntos e abrir o ficheiro `.md`. Pressionar `Ctrl + Shift + V`. Se necessário, ativar a opção `markdown.math.enabled`. A imagem usa caminho relativo; o JPEG é alternativa para abertura direta. Não foi possível testar a instalação local do VS Code.
