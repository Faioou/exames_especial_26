# Época de Recurso 2024 — P.1 | Eletrostática

![Esboço visual](Esquema_Recurso_2024_P1.png)

> Física Aplicada — potencial elétrico, campo de cargas pontuais e trabalho. Resolução para estudo de exame. As setas do campo são proporcionais entre si; a seta laranja apenas indica o deslocamento, não a força.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «A carga Q1 = Q2 = + 5 μC» | ✅ (1) $Q_1=+5\,\mu\mathrm C$; ✅ (2) $Q_2=+5\,\mu\mathrm C$ | Cargas fontes positivas: geram potencial positivo e campo dirigido para fora de cada carga. |
| «Q3 = - 4 μC» | ✅ (3) $Q_3=-4\,\mu\mathrm C$ | Carga deslocada em c); o seu sinal entra na expressão do trabalho. |
| «A distância entre a Q1 e o ponto 2 são 3 m» | ✅ (4) $d_{12}=3\,\mathrm m$ (índice 1: fonte; índice 2: posição) | Distância para o potencial na posição 2 e cateto do triângulo à esquerda. |
| «a distância entre Q2 e o ponto 2 são 6 m» | ✅ (5) $d_{22}=6\,\mathrm m$ | Distância para o potencial na posição 2 e cateto do triângulo à direita. |
| «a distância entre o ponto 1 e o ponto 2 são 4 m» | ✅ (6) $h=4\,\mathrm m$ | Cateto vertical comum; com os ângulos retos da figura permite aplicar Pitágoras. |
| Figura: fontes sobre a horizontal; posição 1 acima de 2 | ✅ (7) alinhamento e perpendicularidade representados | Permite decompor os campos em componentes horizontais e verticais. |
| «potencial elétrico na posição 1, devido às cargas Q1 e Q2» | 🟧 [5] $V_1$ a calcular | Potencial de carga pontual $V=kQ/r$; soma escalar. |
| «vetor campo elétrico que está sujeito o ponto 1» | 🟧 [9] $\vec E_1$ e [10] módulo/ângulo a calcular | Campo de cada fonte $E=kQ/r^2$ e sobreposição vetorial. |
| «trabalho realizado sobre a carga Q3, para a deslocar da posição 1 para a posição 2» | 🟧 [13] $W_{1\to2}$ a calcular; inicial = 1, final = 2 | Trabalho elétrico através dos potenciais dos extremos. O agente que realiza o trabalho não é especificado. |

**Conceitos novos:** o potencial é uma grandeza escalar (energia potencial por unidade de carga); o campo elétrico é vetorial (força por unidade de carga positiva de prova). Uma carga negativa sofre força em sentido contrário ao campo. Não se devem somar os módulos dos campos como se fossem potenciais.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meio equivalente ao vácuo | Não é especificado outro meio. | Usar $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$ da p. 2 do formulário. |
| (Y) | Q1 e Q2 são pontuais e permanecem fixas | A figura apresenta posições definidas, sem movimento das fontes. | Aplicar expressões de carga pontual e conservar o campo durante c). |
| (Z) | Posição 2 na origem, $+x$ para a direita, $+y$ para cima | Escolha de referencial compatível com a figura. | Determinar sinais e ângulo do campo. |
| (U) | Potencial de referência nulo no infinito | Convenção da fórmula de carga pontual. | Calcular potenciais absolutos. |
| (T) | Q3 é a carga deslocada; não contribui com campo sobre si própria. | Só Q1 e Q2 são fontes representadas. | Interpretar b) e c). |
| (S) | Trajeto ilustrativo vertical sem atravessar as fontes | Os pontos 1 e 2 estão alinhados e separados das fontes. | A força eletrostática é conservativa; o trabalho depende apenas dos extremos. |
| (J) | Apenas para o trabalho exterior: variação de energia cinética nula e nenhum outro trabalho relevante | Hipótese adicional, não indicada no enunciado. | Permite identificar $W_{ext}=-W_e$. Sem ela, o trabalho exterior não é determinado univocamente. |

**Fontes consultadas:** `Formulário.pdf`, p. 1 (campo, potencial, trabalho, força e energia potencial) e p. 2 (constante de Coulomb); `2_3_aulas_cargas_campos_potencial.pdf`, p. 8, diapositivos 15–16 (campo e sobreposição); p. 14, diapositivos 27–28 (energia potencial, trabalho e agente exterior); p. 15, diapositivo 29 (potencial de carga pontual). A escolha de fórmulas decorre dos excertos acima, não da mera existência das fórmulas nas fontes.

## 3. Fórmulas físicas do formulário e unidades SI

### F1 — Potencial de carga pontual (p. 1)

$$V=k\frac{q}{r}$$

Justificação: ✅ (1), (2), (4)–(7), pedido de potencial em a) e trabalho em c); hipóteses (X), (Y), (U), (T).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial devido a uma fonte | V |
| $k$ | Constante eletrostática | N·m²/C² |
| $q$ | Carga fonte, com sinal | C |
| $r$ | Distância da fonte ao ponto | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | [3–5], [11–12], a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2, (X) |
| $q$ | C | C | ✅ (1), (2): $+5\times10^{-6}$ cada |
| $r$ | m | m | [1–2] a calcular; ✅ (4), (5) em c) |

A soma $V_P=V_{Q_1}(P)+V_{Q_2}(P)$ decorre da sobreposição do campo e da linearidade da diferença de potencial, conforme p. 8 e p. 15 da sebenta, tomando a mesma referência (U). Não é soma de vetores.

### F2 — Módulo do campo de carga pontual (p. 1)

$$|\vec E|=k\frac{q}{r^2}$$

A expressão impressa é usada aqui diretamente porque ambas as fontes são positivas. Para uma carga negativa o módulo requer $|q|$, e o sentido é para a carga (sebenta p. 8, diap. 16).

Justificação: ✅ (1), (2), (4)–(7), pedido b); (X), (Y), (Z), (T).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C (ou V/m) |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte positiva | C |
| $r$ | Distância | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E$ | N/C | N/C | [6–7] a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q$ | C | C | $5\times10^{-6}$, ✅ (1), (2) |
| $r$ | m | m | [1–2], a calcular |

A direção é a reta fonte–ponto e, para fonte positiva, o sentido é para fora. Pela sebenta p. 8, diap. 15–16, o campo resultante é a soma vetorial dos campos. As componentes e os versores são operações geométricas, não fórmulas físicas adicionais.

### F3 — Trabalho da força elétrica (p. 1)

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (3), (4)–(6), pedido c); (X), (Y), (T), (S). Aqui as letras A e B da fórmula original correspondem às posições 1 e 2, respetivamente. A carga mantém o sinal negativo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho elétrico | J |
| $q$ | Carga deslocada | C |
| $V_A$ | Potencial inicial | V |
| $V_B$ | Potencial final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{1\to2}$ | J | J | [13], a calcular |
| $q$ | C | C | $-4\times10^{-6}$, ✅ (3) |
| $V_A$ | V | V | [5], a calcular |
| $V_B$ | V | V | [12], a calcular |

### F4 — Energia potencial elétrica (p. 1), para verificação

$$E_p=qV$$

Justificação: ✅ (3) e pedido c); (Y), (T), (U). A expressão F3 decorre da diferença $E_{p,i}-E_{p,f}$, como indica a sebenta p. 14, diap. 27–28.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial da carga deslocada | J |
| $q$ | Carga deslocada | C |
| $V$ | Potencial das fontes no ponto | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_p$ | J | J | a calcular na verificação |
| $q$ | C | C | $-4\times10^{-6}$, ✅ (3) |
| $V$ | V | V | [5] e [12], a calcular |

## 4. Unidades e cadeia de incógnitas

Todos os cálculos físicos são feitos em SI. $1\,\mu\mathrm C=10^{-6}\,\mathrm C$. As distâncias já estão em metros. Os resultados só serão arredondados no final.

| Referência | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| [1–2] | $r_1,r_2$ (até posição 1) | m | a calcular |
| [3–4] | $V_{Q_1}(1),V_{Q_2}(1)$ | V | a calcular |
| [5] | $V_1$ | V | a calcular (a) |
| [6–7] | $E_{Q_1},E_{Q_2}$ | N/C | a calcular |
| [8] | Componentes de ambos os campos | N/C | a calcular |
| [9] | $\vec E_{\rm total}(1)$ | N/C | a calcular |
| [10] | $\lVert\vec E\rVert,\theta$ | N/C, graus (ângulo SI: rad) | a calcular (b) |
| [11] | Potenciais individuais na posição 2 | V | a calcular |
| [12] | $V_2$ | V | a calcular |
| [13] | $W_e$ | J | a calcular (c) |

## 5. Tabelas por objeto e conversões

### Carga fonte Q1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) +5 μC | $5\times10^{-6}$ C | $+5\times10^{-6}$ C |
| Posição | $(x_1,y_1)$ | ✅ (4), (7); (Z) | à esquerda da origem | $(-3,0)$ m |
| Distância a 1 | $r_1$ | ✅ (4), (6) | Pitágoras | a calcular [1] |
| Distância a 2 | $d_{12}$ | ✅ (4) | já SI | 3 m |

### Carga fonte Q2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (2) +5 μC | $5\times10^{-6}$ C | $+5\times10^{-6}$ C |
| Posição | $(x_2,y_2)$ | ✅ (5), (7); (Z) | à direita da origem | $(6,0)$ m |
| Distância a 1 | $r_2$ | ✅ (5), (6) | Pitágoras | a calcular [2] |
| Distância a 2 | $d_{22}$ | ✅ (5) | já SI | 6 m |

### Carga deslocada Q3

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_3$ | ✅ (3) −4 μC | $-4\times10^{-6}$ C | $-4\times10^{-6}$ C |
| Posição inicial | $P_1$ | ✅ (6), (7); (Z) | origem + 4 m vertical | $(0,4)$ m |
| Posição final | $P_2$ | (Z) | origem | $(0,0)$ m |
| Trabalho | $W_e$ | pedido c) | F3 | a calcular [13] |

### Conjunto das fontes e pontos de observação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Constante eletrostática | $k$ | Formulário p. 2; (X) | já SI | $8,99\times10^9$ N·m²/C² |
| Potencial inicial | $V_1$ | pedido a) | soma escalar | a calcular [5] |
| Campo inicial | $\vec E_{\rm total}(1)$ | pedido b) | soma vetorial | a calcular [9] |
| Potencial final | $V_2$ | pedido c) | soma escalar | a calcular [12] |

## 6. Resolução passo a passo

### Alínea a) — Potencial elétrico na posição 1

Primeiro são necessárias as duas distâncias. A posição 1 não fica à mesma distância das fontes, apesar de as cargas serem iguais.


#### 🟧 [1] Distância de Q1 à posição 1

**Fórmula original / relação geométrica:** $r_1^2=d_{12}^2+h^2$ (Pitágoras, geometria).

✅ (4), (6), (7); (Z).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_1$ | m | m | a calcular |
| $d_{12}$ | m | m | 3, ✅ (4) |
| $h$ | m | m | 4, ✅ (6) |

**Substituição e cálculos**

$$r_1=\sqrt{(3\,\mathrm m)^2+(4\,\mathrm m)^2}=\sqrt{25\,\mathrm m^2}=5\,\mathrm m$$

**Resultado:** $r_1=5\,\mathrm m$ [1].

**Ligação ao passo seguinte:** Calcular a distância à outra fonte.


#### 🟧 [2] Distância de Q2 à posição 1

**Fórmula original / relação geométrica:** $r_2^2=d_{22}^2+h^2$ (Pitágoras).

✅ (5), (6), (7); (Z).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_2$ | m | m | a calcular |
| $d_{22}$ | m | m | 6, ✅ (5) |
| $h$ | m | m | 4, ✅ (6) |

**Substituição e cálculos**

$$r_2=\sqrt{(6\,\mathrm m)^2+(4\,\mathrm m)^2}=\sqrt{52}\,\mathrm m\approx7,211103\,\mathrm m$$

**Resultado:** $r_2=\sqrt{52}\,\mathrm m$ [2].

**Ligação ao passo seguinte:** Usar as distâncias em F1.


#### 🟧 [3] Potencial criado por Q1 na posição 1

**Fórmula original / relação geométrica:** $V=kq/r$ (formulário p. 1, F1).

✅ (1), [1–2]; (X), (Y), (U).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{Q_1}(1)$ | V | V | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 (X) |
| $Q_1$ | C | C | $+5\times10^{-6}$, ✅ (1) |
| $r_1$ | m | m | 5 [1] |

**Substituição e cálculos**

$$V_{Q_1}(1)=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{5\,\mathrm m}=8990\,\mathrm V$$

**Resultado:** $V_{Q_1}(1)=8990\,\mathrm V$ [3] (positivo).

**Ligação ao passo seguinte:** Somar os potenciais após obter ambos.


#### 🟧 [4] Potencial criado por Q2 na posição 1

**Fórmula original / relação geométrica:** $V=kq/r$ (formulário p. 1, F1).

✅ (2), [1–2]; (X), (Y), (U).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{Q_2}(1)$ | V | V | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 (X) |
| $Q_2$ | C | C | $+5\times10^{-6}$, ✅ (2) |
| $r_2$ | m | m | $\sqrt{52}$ [2] |

**Substituição e cálculos**

$$V_{Q_2}(1)=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{\sqrt{52}\,\mathrm m}=6233,443455\,\mathrm V$$

**Resultado:** $V_{Q_2}(1)=6233,443455\,\mathrm V$ [4] (positivo).

**Ligação ao passo seguinte:** Somar os potenciais após obter ambos.


#### 🟧 [5] Potencial resultante na posição 1

**Fórmula original / relação geométrica:** $V=kq/r$ (formulário p. 1); por sobreposição escalar $V_1=V_{Q_1}(1)+V_{Q_2}(1)$.

✅ (1), (2); (Y), (U), conforme fundamentação F1.

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_1$ | V | V | a calcular |
| $V_{Q_1}(1)$ | V | V | 8990 [3] |
| $V_{Q_2}(1)$ | V | V | 6233,443455 [4] |

**Substituição e cálculos**

$$V_1=8990\,\mathrm V+6233,443455\,\mathrm V=15223,443455\,\mathrm V$$

**Resultado:** $V_1=15223,443455\,\mathrm V$ [5].

**Ligação ao passo seguinte:** Reutilizar o potencial na alínea c).


**Resposta a):** $\boxed{V_1\approx+1,52\times10^4\,\mathrm V}$.

O potencial é positivo, uma vez que as duas fontes são positivas. Não foram fornecidas soluções oficiais para comparação.

### Alínea b) — Intensidade, direção e sentido do campo elétrico na posição 1

A carga Q1 está à esquerda e abaixo de P1, portanto o seu campo aponta para cima e para a direita. Q2 está à direita e abaixo, portanto o seu campo aponta para cima e para a esquerda. As componentes verticais somam-se, enquanto as horizontais têm sinais opostos.


#### 🟧 [6] Módulo do campo de Q1

**Fórmula original / relação geométrica:** $|\vec E|=kq/r^2$ (formulário p. 1, F2).

✅ (1), [1–2]; (X), (Y), (T).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{Q_1}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 (X) |
| $Q_1$ | C | C | $+5\times10^{-6}$, ✅ (1) |
| $r_1$ | m | m | 5 [1] |

**Substituição e cálculos**

$$E_{Q_1}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{25\,\mathrm m^2}=1798\,\mathrm{N/C}$$

**Resultado:** $E_{Q_1}=1798\,\mathrm{N/C}$ [6].

**Ligação ao passo seguinte:** Determinar as componentes cartesianas dos dois campos.


#### 🟧 [7] Módulo do campo de Q2

**Fórmula original / relação geométrica:** $|\vec E|=kq/r^2$ (formulário p. 1, F2).

✅ (2), [1–2]; (X), (Y), (T).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{Q_2}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 (X) |
| $Q_2$ | C | C | $+5\times10^{-6}$, ✅ (2) |
| $r_2$ | m | m | $\sqrt{52}$ [2] |

**Substituição e cálculos**

$$E_{Q_2}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{52\,\mathrm m^2}=864,423077\,\mathrm{N/C}$$

**Resultado:** $E_{Q_2}=864,423077\,\mathrm{N/C}$ [7].

**Ligação ao passo seguinte:** Determinar as componentes cartesianas dos dois campos.


#### 🟧 [8] Componentes cartesianas dos campos

**Fórmula original / relação geométrica:** $|\vec E|=kq/r^2$ (p. 1); geometricamente $\vec E=E\hat u$, com $\hat u=\vec r/r$ para fontes positivas.

✅ (1), (2), (4)–(7); (Z). Os versores indicam direção e sentido, têm módulo 1 e não têm unidade. A sebenta p. 8, diap. 16, confirma a representação vetorial.

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec r_1$ | m | m | $(3,4)$, ✅ (4), (6), (Z) |
| $\vec r_2$ | m | m | $(-6,4)$, ✅ (5), (6), (Z) |
| $r_1$ | m | m | 5 [1] |
| $r_2$ | m | m | $\sqrt{52}$ [2] |
| $E_{Q_1}$ | N/C | N/C | 1798 [6] |
| $E_{Q_2}$ | N/C | N/C | 864,423077 [7] |
| $\hat u_1,\hat u_2$ | 1 | 1 | a calcular |
| $E_{1x},E_{1y},E_{2x},E_{2y}$ | N/C | N/C | a calcular |

**Substituição e cálculos**

Os vetores deslocamento partem de cada fonte e terminam no ponto 1. Subtraem-se as coordenadas final − inicial:

$$\vec r_1=(0-(-3))\vec e_x+(4-0)\vec e_y=(3\vec e_x+4\vec e_y)\,\mathrm m$$

$$\vec r_2=(0-6)\vec e_x+(4-0)\vec e_y=(-6\vec e_x+4\vec e_y)\,\mathrm m$$

$$\hat u_1=\frac35\vec e_x+\frac45\vec e_y,\qquad \hat u_2=-\frac6{\sqrt{52}}\vec e_x+\frac4{\sqrt{52}}\vec e_y$$

$$\vec E_{Q_1}=1798\left(\frac35\vec e_x+\frac45\vec e_y\right)\mathrm{N/C}=(1078,8\vec e_x+1438,4\vec e_y)\,\mathrm{N/C}$$

$$\vec E_{Q_2}=864,423077\left(-\frac6{\sqrt{52}}\vec e_x+\frac4{\sqrt{52}}\vec e_y\right)\mathrm{N/C}$$

$$\vec E_{Q_2}=(-719,243476\vec e_x+479,495650\vec e_y)\,\mathrm{N/C}$$

**Resultado:** Componentes anteriores [8]. Ambas as componentes verticais são positivas; a componente horizontal de Q2 é negativa.

**Ligação ao passo seguinte:** Somar componente a componente.


#### 🟧 [9] Vetor campo resultante

**Fórmula original / relação geométrica:** $|\vec E|=kq/r^2$ (p. 1) e sobreposição $\vec E_{\rm total}=\vec E_{Q_1}+\vec E_{Q_2}$, explicitada na sebenta p. 8.

✅ (1), (2), (7); (Y), (Z).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_{Q_1}$ | N/C | N/C | $(1078,8;1438,4)$ [8] |
| $\vec E_{Q_2}$ | N/C | N/C | $(-719,243476;479,495650)$ [8] |
| $\vec E_{\rm total}$ | N/C | N/C | a calcular |

**Substituição e cálculos**

$$E_x=1078,8-719,243476=359,556524\,\mathrm{N/C}$$

$$E_y=1438,4+479,495650=1917,895650\,\mathrm{N/C}$$

$$\vec E_{\rm total}=(359,556524\vec e_x+1917,895650\vec e_y)\,\mathrm{N/C}$$

**Resultado:** $\vec E_{\rm total}$ acima [9], primeiro quadrante.

**Ligação ao passo seguinte:** Calcular o módulo e o ângulo.


#### 🟧 [10] Intensidade e direção do campo resultante

**Fórmula original / relação geométrica:** $E=\sqrt{E_x^2+E_y^2}$ e $\tan\theta=E_y/E_x$ (geometria e trigonometria).

[9]; (Z). Ambas as componentes são positivas, logo a arctangente devolve o ângulo correto no primeiro quadrante.

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_x$ | N/C | N/C | 359,556524 [9] |
| $E_y$ | N/C | N/C | 1917,895650 [9] |
| $E$ | N/C | N/C | a calcular |
| $\theta$ | rad | graus | a calcular; medido de +x no sentido anti-horário |

**Substituição e cálculos**

$$E=\sqrt{(359,556524\,\mathrm{N/C})^2+(1917,895650\,\mathrm{N/C})^2}\approx1951,308438\,\mathrm{N/C}$$

$$\theta=\arctan\left(\frac{1917,895650}{359,556524}\right)\approx79,381756^\circ$$

O quociente das componentes é adimensional. A resultante faz ainda $90^\circ-79,381756^\circ=10,618244^\circ$ com a vertical positiva, para a direita.

**Resultado:** $E\approx1951,31\,\mathrm{N/C}$ e $\theta\approx79,38^\circ$ [10].

**Ligação ao passo seguinte:** O campo é não uniforme; para o trabalho deve usar-se a diferença de potencial.


**Resposta b):**

$$\boxed{\vec E_{\rm total}\approx(3,60\times10^2\vec e_x+1,92\times10^3\vec e_y)\,\mathrm{N/C}}$$

$$\boxed{|\vec E_{\rm total}|\approx1,95\times10^3\,\mathrm{N/C},\quad \theta\approx79,4^\circ}$$

Direção: reta que faz 79,4° com o semieixo positivo de x; sentido: para cima e para a direita. Não há solução oficial disponível para comparação.

### Alínea c) — Trabalho sobre Q3 da posição 1 para a posição 2

O potencial inicial [5] já é conhecido. Precisamos do potencial final, devido às mesmas fontes. O trabalho eletrostático não depende da trajetória, como explicado na sebenta p. 14, diap. 27. Não se pode usar diretamente o produto da força inicial pelo deslocamento: o campo muda ao longo do percurso.


#### 🟧 [11] Potenciais individuais na posição 2

**Fórmula original / relação geométrica:** $V=kq/r$ (formulário p. 1, F1).

✅ (1), (2), (4), (5); (X), (Y), (U).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{Q_1}(2),V_{Q_2}(2)$ | V | V | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 (X) |
| $Q_1,Q_2$ | C | C | $+5\times10^{-6}$ cada, ✅ (1), (2) |
| $d_{12}$ | m | m | 3, ✅ (4) |
| $d_{22}$ | m | m | 6, ✅ (5) |

**Substituição e cálculos**

$$V_{Q_1}(2)=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{3\,\mathrm m}=14983,333333\,\mathrm V$$

$$V_{Q_2}(2)=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5\times10^{-6}\,\mathrm C)}{6\,\mathrm m}=7491,666667\,\mathrm V$$

**Resultado:** $V_{Q_1}(2)\approx14983,333333\,\mathrm V$, $V_{Q_2}(2)\approx7491,666667\,\mathrm V$ [11].

**Ligação ao passo seguinte:** Somar os potenciais.


#### 🟧 [12] Potencial resultante na posição 2

**Fórmula original / relação geométrica:** $V=kq/r$ (p. 1); soma escalar $V_2=V_{Q_1}(2)+V_{Q_2}(2)$.

✅ (1), (2); (Y), (U).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_2$ | V | V | a calcular |
| $V_{Q_1}(2)$ | V | V | 14983,333333 [11] |
| $V_{Q_2}(2)$ | V | V | 7491,666667 [11] |

**Substituição e cálculos**

$$V_2=14983,333333\,\mathrm V+7491,666667\,\mathrm V=22475\,\mathrm V$$

**Resultado:** $V_2=22475\,\mathrm V$ [12].

**Ligação ao passo seguinte:** Calcular o trabalho conservando o sinal da carga.


#### 🟧 [13] Trabalho da força elétrica

**Fórmula original / relação geométrica:** $W_{A\to B}=q(V_A-V_B)$ (formulário p. 1, F3).

✅ (3), [5], [12]; (Y), (T), (S). A = posição 1 (inicial), B = posição 2 (final).

**Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_e$ | J | J | a calcular |
| $q=Q_3$ | C | C | $-4\times10^{-6}$, ✅ (3) |
| $V_A=V_1$ | V | V | 15223,443455 [5] |
| $V_B=V_2$ | V | V | 22475 [12] |

**Substituição e cálculos**

$$W_e=(-4\times10^{-6}\,\mathrm C)(15223,443455-22475)\,\mathrm V$$

$$W_e=(-4\times10^{-6}\,\mathrm C)(-7251,556545\,\mathrm V)=+0,02900622618\,\mathrm J$$

A variação de potencial (final − inicial) é positiva, mas o fator $V_i-V_f$ na fórmula é negativo. Como a carga é negativa, o produto é positivo.

**Resultado:** $W_e\approx+2,90\times10^{-2}\,\mathrm J$ [13].

**Ligação ao passo seguinte:** Interpretar o agente que realiza o trabalho e verificar pela energia potencial.


**Resposta c):** se se pretende o trabalho da força elétrica,

$$\boxed{W_e=+2,90\times10^{-2}\,\mathrm J}$$

Se «trabalho realizado sobre a carga ... para a deslocar» designa o trabalho de um agente exterior, o enunciado não fornece a variação da energia cinética. No caso de deslocamento controlado sem variação de energia cinética e sem outros trabalhos relevantes (J), o agente exterior compensa o trabalho elétrico:

$$\boxed{W_{ext}=-2,90\times10^{-2}\,\mathrm J\quad\text{(hipótese J)}}$$

A distinção está expressamente indicada na sebenta, p. 14, diap. 28. Sem (J), não é possível determinar univocamente o trabalho exterior. Não foi fornecida resposta oficial para comparação.

## 7. Verificação e interpretação física

### Verificação dimensional

- F1: $(\mathrm{N\,m^2/C^2})\,\mathrm C/\mathrm m=\mathrm{N\,m/C}=\mathrm V$.
- F2: $(\mathrm{N\,m^2/C^2})\,\mathrm C/\mathrm m^2=\mathrm{N/C}$.
- F3: $\mathrm C\,\mathrm V=\mathrm J$.
- Os versores têm módulo unitário; as distâncias são positivas.

### Verificação do campo por geometria

As duas cargas têm o mesmo valor, mas Q1 está mais próxima. Os campos apontam para cima, e a maior componente horizontal positiva de Q1 supera a componente negativa de Q2. O vetor resultante deve estar no primeiro quadrante, próximo da vertical, tal como no esquema. A fórmula geométrica do versor garante que cada campo tem módulo igual ao calculado em [6] e [7].

### Verificação independente do trabalho (F4, formulário p. 1)

$$E_p=qV$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $q$ | C | C | $-4\times10^{-6}$, ✅ (3) |
| $V_i$ | V | V | 15223,443455 [5] |
| $V_f$ | V | V | 22475 [12] |
| $E_{p,i},E_{p,f}$ | J | J | a calcular para verificação |

$$E_{p,i}=(-4\times10^{-6}\,\mathrm C)(15223,443455\,\mathrm V)=-0,060893774\,\mathrm J$$

$$E_{p,f}=(-4\times10^{-6}\,\mathrm C)(22475\,\mathrm V)=-0,089900000\,\mathrm J$$

Pela expressão do trabalho F3, substituindo $E_p=qV$, deduz-se $W_e=E_{p,i}-E_{p,f}$, em concordância com a p. 14, diap. 27, da sebenta:

$$W_e=-0,060893774-(-0,089900000)=+0,029006226\,\mathrm J$$

Confirma [13]. A energia potencial da carga negativa diminui quando o potencial aumenta. A força elétrica favorece energeticamente o deslocamento; isto não significa que uma carga livre siga exatamente o trajeto vertical, pois o campo possui também componente horizontal.

**Precisão:** se o professor arredondar $k$ a $9,0\times10^9$, os resultados escalam pelo fator $9,0/8,99$ (exceto o ângulo), ficando aproximadamente $15240,38\,\mathrm V$, $1953,48\,\mathrm{N/C}$ e $0,02903849\,\mathrm J$. Não se alterou o valor do formulário para obter coincidências artificiais.

## 8. Resumo para o exame

| Pergunta | O que reconhecer |
|---|---|
| Matéria? | «potencial elétrico», «vetor campo elétrico», «trabalho» → eletrostática de cargas pontuais. |
| Fórmulas? | Formulário p. 1: $V=kq/r$, $E=kq/r^2$ para fontes positivas, $W=q(V_i-V_f)$ e $E_p=qV$. |
| Hipóteses? | Fontes fixas, vácuo aproximado, referência no infinito, eixos escolhidos, força conservativa. |
| a) | $V_1\approx+1,52\times10^4\,\mathrm V$ |
| b) | $\vec E\approx(3,60\times10^2\vec e_x+1,92\times10^3\vec e_y)\,\mathrm{N/C}$; módulo $1,95\times10^3\,\mathrm{N/C}$; $79,4^\circ$ com +x, acima e à direita. |
| c) | $W_e\approx+2,90\times10^{-2}\,\mathrm J$; $W_{ext}\approx-2,90\times10^{-2}\,\mathrm J$ apenas com (J). |

**O que memorizar:** distância não é coordenada; potencial é escalar e campo é vetor; primeiro decompor cada campo, só depois somar; usar sempre a ordem inicial − final na expressão do trabalho elétrico e conservar o sinal da carga. Para trabalho exterior, confirmar a hipótese de energia cinética constante.

---

Pré-visualização VS Code: extrair o ZIP mantendo o PNG na mesma pasta do Markdown; abrir o `.md` e usar `Ctrl + Shift + V`. Equações delimitadas com `$` e `$$`. O JPEG é uma alternativa para abrir o esquema isoladamente.
