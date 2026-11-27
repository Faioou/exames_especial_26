# Exercício 14 — Eletrostática: campo elétrico de duas cargas pontuais

![Esboço visual](Esquema_Exercicio_14_Eletrostatica.png)

Os eixos são os do enunciado: $+x$ para a direita e $+y$ para cima. As setas em A foram separadas verticalmente para facilitar a leitura, mas todas se aplicam em A. A força verde em B só existe na alínea c); a sua escala é independente da dos campos.

## 1. Fundamentação a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a fórmula |
|---|---|---|
| «Duas cargas pontuais Q₁ = 20 nC e Q₂ = −80 nC estão no vazio» | ✅ (1) $Q_1=+20\,\mathrm{nC}$; ✅ (2) $Q_2=-80\,\mathrm{nC}$; ✅ (3) meio: vazio | Campo de uma carga pontual; constante de Coulomb do vazio. Os sinais determinam os sentidos. |
| «Q₁ (0,0), Q₂ (100,0)» | ✅ (4) posição de Q₁: (0,0) cm; ✅ (5) posição de Q₂: (100,0) cm | Calcular distâncias e direções a partir das coordenadas. |
| «O campo elétrico criado pelas duas cargas em A, cujas coordenadas são (40, 0) cm.» | ✅ (6) A=(40,0) cm; campo total a calcular | Calcular os dois campos em A e somá-los vetorialmente. |
| «O campo elétrico criado pelas duas cargas em B, cujas coordenadas são (40,50) cm.» | ✅ (7) B=(40,50) cm; campo total a calcular | Novas distâncias; decomposição em componentes x e y. |
| «uma carga Q₃ = −15 nC» «colocada na posição B» «(Intensidade, direção e sentido)» | ✅ (8) $Q_3=-15\,\mathrm{nC}$; força a calcular | Aplicar a definição de força elétrica ao campo em B, mantendo o sinal negativo. |

**Sebenta consultada:** `2_3_aulas_cargas_campos_potencial.pdf`, p. 5, diapositivos 9–10 (atração/repulsão e lei de Coulomb); p. 7, diapositivo 14 (definição de campo); p. 8, diapositivos 15–16 (campo de cargas pontuais, sentido radial e sobreposição vetorial). O campo sai de uma carga positiva e aponta para uma negativa. O campo existe mesmo sem carga de prova; a força depende da carga que colocamos nesse ponto.

## 2. Hipóteses

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas fontes fixas e pontuais | Posições especificadas e problema eletrostático | Usar o campo de Coulomb |
| (Y) | Não há outros campos elétricos relevantes | Só duas fontes indicadas | Somar as duas contribuições |
| (Z) | Q₃ não altera as posições das fontes; exclui-se o seu campo próprio | Pede-se a força devida às cargas originais | Reutilizar o campo em B |

O meio (vazio) é dado, não uma hipótese. Não se procura força gravítica nem equilíbrio. O referencial é uma escolha de representação.

## 3. Fórmulas e unidades SI

### F1 — Campo de uma carga pontual (Formulário.pdf, p. 1)

Expressão original impressa:

$$|\vec E|=k\frac{q}{r^2}$$

O lado esquerdo é um módulo não negativo; por isso, para cargas negativas, deve entender-se $q$ no numerador como $\lvert q\rvert$ quando se calcula o módulo. O sinal é usado separadamente para estabelecer o sentido. Justificação: ✅ (1)–(7), (X), (Y).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $E$ | Módulo do campo elétrico | N/C = V/m |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte | C |
| $r$ | Distância fonte–ponto | m |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E$ | N/C | N/C | a calcular [3], [4], [9], [10] |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q$ | C | C | ✅ (1), (2), após conversão |
| $r$ | m | m | a calcular [1], [2], [7], [8] |

### F2 — Força elétrica (Formulário.pdf, p. 1)

$$\vec F=q\vec E$$

Justificação: ✅ (8), (X), (Y), (Z). Uma carga negativa sofre uma força no sentido contrário ao campo.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga sobre a qual atua a força | C |
| $\vec E$ | Campo elétrico externo | N/C |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F$ | N | N | a calcular [16] |
| $q$ | C | C | a converter [15], ✅ (8) |
| $\vec E$ | N/C | N/C | campo total em B, a calcular [13] |

**Sobreposição:** a sebenta p. 8 confirma que os campos se somam vetorialmente. Dedução a partir de F2: para uma mesma carga de prova $q_0\ne0$, a soma das forças dá $q_0\vec E=q_0\vec E_1+q_0\vec E_2$. Cancelando $q_0$, obtém-se $\vec E=\vec E_1+\vec E_2$. As restantes relações utilizadas são geometria e álgebra, não novas fórmulas físicas: Pitágoras, normalização de vetores e trigonometria.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $q_0$ | Carga de prova auxiliar (cancelada) | C |
| $\Delta x,\Delta y,r$ | Projeções e distância | m |
| $\hat u$ | Versor (vetor de módulo 1) | adimensional |
| $\theta$ | Ângulo | rad (comunicado em graus) |

## 4. Tabelas por objeto — conversões

### Carga Q₁

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) +20 nC | $20\times10^{-9}$ C | $2{,}0\times10^{-8}$ C |
| Posição | $(x_1,y_1)$ | ✅ (4) (0,0) cm | $\times10^{-2}$ | (0,0) m |

### Carga Q₂

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (2) −80 nC | $-80\times10^{-9}$ C | $-8{,}0\times10^{-8}$ C |
| Posição | $(x_2,y_2)$ | ✅ (5) (100,0) cm | $100\times10^{-2}$ | (1,0;0) m |

### Ponto A

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Posição | $(x_A,y_A)$ | ✅ (6) (40,0) cm | $40\times10^{-2}$ | (0,40;0) m |
| Campo total | $\vec E_A$ | pedido a) | soma vetorial | a calcular [5] |

### Ponto B

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Posição | $(x_B,y_B)$ | ✅ (7) (40,50) cm | $(40,50)\times10^{-2}$ | (0,40;0,50) m |
| Campo total | $\vec E_B$ | pedido b) | soma vetorial | a calcular [13] |

### Carga de prova Q₃ (alínea c))

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Carga | $Q_3$ | ✅ (8) −15 nC | converter em c) | a calcular [15] |
| Força | $\vec F$ | pedido c) | F2 | a calcular [16] |

### Região de vazio

| Grandeza | Símbolo | Dado | Operação | Valor final |
|---|---|---|---|---|
| Constante de Coulomb | $k$ | ✅ (3) vazio; formulário p. 2 | nenhuma | $8{,}99\times10^9\,\mathrm{N\,m^2/C^2}$ |

## 5. Resolução — a) Campo em A

### 🟧 [1] Distância Q₁–A

**Objetivo:** distância para F1. Geometria: $r_{1A}=|x_A-x_1|$. Mesma ordenada.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{1A}$ | m | m | a calcular |
| $x_A$ | m | m | 0,40 ✅ (6) |
| $x_1$ | m | m | 0 ✅ (4) |

$$r_{1A}=|0{,}40-0|\,\mathrm m=\boxed{0{,}40\,\mathrm m}\quad[1]$$

Utilizar em [3].

### 🟧 [2] Distância Q₂–A

**Objetivo:** segunda distância para F1. Geometria: $r_{2A}=|x_A-x_2|$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{2A}$ | m | m | a calcular |
| $x_A$ | m | m | 0,40 ✅ (6) |
| $x_2$ | m | m | 1,00 ✅ (5) |

$$r_{2A}=|0{,}40-1{,}00|\,\mathrm m=\boxed{0{,}60\,\mathrm m}\quad[2]$$

Utilizar em [4].

### 🟧 [3] Campo de Q₁ em A

**F1 (formulário p. 1):** $|\vec E|=kq/r^2$, usando módulo da carga. ✅ (1), (3), (4), (6); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{1A}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $\lvert Q_1\rvert$ | C | C | $20\times10^{-9}$ ✅ (1) |
| $r_{1A}$ | m | m | 0,40 [1] |

$$E_{1A}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})(20\times10^{-9}\,\mathrm C)}{(0{,}40\,\mathrm m)^2}=\frac{179{,}8}{0{,}16}\,\mathrm{N/C}$$
$$\boxed{\vec E_{1A}=1123{,}75\vec e_x\,\mathrm{N/C}}\quad[3]$$

Q₁ é positiva: o campo em A afasta-se de Q₁, para +x. Guardar para [5].

### 🟧 [4] Campo de Q₂ em A

**F1 (formulário p. 1):** $|\vec E|=kq/r^2$, usando módulo da carga. ✅ (2), (3), (5), (6); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{2A}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $\lvert Q_2\rvert$ | C | C | $80\times10^{-9}$ ✅ (2) |
| $r_{2A}$ | m | m | 0,60 [2] |

$$E_{2A}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})(80\times10^{-9}\,\mathrm C)}{(0{,}60\,\mathrm m)^2}=\frac{719{,}2}{0{,}36}\,\mathrm{N/C}$$
$$\boxed{\vec E_{2A}=1997{,}777777\ldots\vec e_x\,\mathrm{N/C}}\quad[4]$$

Q₂ é negativa: o campo em A aponta para Q₂, também para +x. Não se subtraem módulos apenas porque as cargas têm sinais diferentes.

### 🟧 [5] Campo resultante em A

**F2 original (p. 1):** $\vec F=q\vec E$. Sobreposição deduzida na secção 3, sebenta p. 8: $\vec E_A=\vec E_{1A}+\vec E_{2A}$. ✅ (1), (2), (6); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_A$ | N/C | N/C | a calcular |
| $\vec E_{1A}$ | N/C | N/C | $1123{,}75\vec e_x$ [3] |
| $\vec E_{2A}$ | N/C | N/C | $1997{,}777777\ldots\vec e_x$ [4] |

$$\vec E_A=(1123{,}75+1997{,}777777\ldots)\vec e_x\,\mathrm{N/C}$$
$$\boxed{\vec E_A=3121{,}527777\ldots\vec e_x\,\mathrm{N/C}}\quad[5]$$

**Resposta a):** $\vec E_A\simeq3122\vec e_x\,\mathrm{V/m}$, horizontal para a direita. O professor indica 3125 V/m, obtido exatamente com $k=9\times10^9$. Mantemos a constante do formulário.

## 6. Resolução — b) Campo em B

### 🟧 [6] Altura comum

**Objetivo:** projeção vertical dos dois triângulos. Geometria: $h=y_B-y_1=y_B-y_2$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $h$ | m | m | a calcular |
| $y_B$ | m | m | 0,50 ✅ (7) |
| $y_1,y_2$ | m | m | 0 ✅ (4), (5) |

$$h=(0{,}50-0)\,\mathrm m=\boxed{0{,}50\,\mathrm m}\quad[6]$$

Usar nas duas hipotenusas.

### 🟧 [7] Distância Q1–B

**Objetivo:** distância para F1. Pitágoras: $r_{1B}=\sqrt{r_{1A}^2+h^2}$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{1B}$ | m | m | a calcular |
| $r_{1A}$ | m | m | 0,40 [1] |
| $h$ | m | m | 0,50 [6] |

$$r_{1B}=\sqrt{(0{,}40\,\mathrm m)^2+(0{,}50\,\mathrm m)^2}=\sqrt{0{,}41}\,\mathrm m=\boxed{0{,}6403124237\ldots\,\mathrm m}\quad[7]$$

Usar em [9].

### 🟧 [8] Distância Q2–B

**Objetivo:** distância para F1. Pitágoras: $r_{2B}=\sqrt{r_{2A}^2+h^2}$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{2B}$ | m | m | a calcular |
| $r_{2A}$ | m | m | 0,60 [2] |
| $h$ | m | m | 0,50 [6] |

$$r_{2B}=\sqrt{(0{,}60\,\mathrm m)^2+(0{,}50\,\mathrm m)^2}=\sqrt{0{,}61}\,\mathrm m=\boxed{0{,}7810249676\ldots\,\mathrm m}\quad[8]$$

Usar em [10].

### 🟧 [9] Módulo do campo de Q1 em B

**F1 (formulário p. 1):** $|\vec E|=kq/r^2$, usando módulo da carga. ✅ (1), (3), (7); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{1B}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $\lvert Q_1\rvert$ | C | C | $20\times10^{-9}$ ✅ (1) |
| $r_{1B}$ | m | m | $\sqrt{0{,}41}$ [7] |

$$E_{1B}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})(20\times10^{-9}\,\mathrm C)}{0{,}41\,\mathrm{m^2}}=\boxed{438{,}5365853659\ldots\,\mathrm{N/C}}\quad[9]$$

Sentido: para cima e direita, afastando-se de Q₁.

### 🟧 [10] Módulo do campo de Q2 em B

**F1 (formulário p. 1):** $|\vec E|=kq/r^2$, usando módulo da carga. ✅ (2), (3), (7); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{2B}$ | N/C | N/C | a calcular |
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $\lvert Q_2\rvert$ | C | C | $80\times10^{-9}$ ✅ (2) |
| $r_{2B}$ | m | m | $\sqrt{0{,}61}$ [8] |

$$E_{2B}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})(80\times10^{-9}\,\mathrm C)}{0{,}61\,\mathrm{m^2}}=\boxed{1179{,}016393443\ldots\,\mathrm{N/C}}\quad[10]$$

Sentido: para baixo e direita, apontando para Q₂. Agora decompor os vetores.

### 🟧 [11] Componentes do campo de Q₁ em B

**F1 original (p. 1):** $|\vec E|=kq/r^2$, aplicada em [9]. Geometria: o versor no sentido do campo é $\hat u_1=(r_{1A}\vec e_x+h\vec e_y)/r_{1B}$. Dividir pela distância produz um vetor de módulo 1. Assim $\vec E_{1B}=E_{1B}\hat u_1$. ✅ (1), (4), (7); (X).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_{1B}$ | N/C | N/C | a calcular |
| $E_{1B}$ | N/C | N/C | 438,536585… [9] |
| $r_{1A}$ | m | m | 0,40 [1] |
| $h$ | m | m | 0,50 [6] |
| $r_{1B}$ | m | m | $\sqrt{0{,}41}$ [7] |
| $\hat u_1$ | 1 | 1 | a calcular; m/m cancela |

$$\vec E_{1B}=(438{,}536585\ldots\,\mathrm{N/C})\left(\frac{0{,}40\,\mathrm m}{\sqrt{0{,}41}\,\mathrm m}\vec e_x+\frac{0{,}50\,\mathrm m}{\sqrt{0{,}41}\,\mathrm m}\vec e_y\right)$$
$$\boxed{\vec E_{1B}=(273{,}951633\ldots\vec e_x+342{,}439541\ldots\vec e_y)\,\mathrm{N/C}}\quad[11]$$

Ambas as componentes positivas. As razões dos catetos pela hipotenusa são o cosseno e o seno do ângulo com +x.

### 🟧 [12] Componentes do campo de Q₂ em B

**F1 original (p. 1):** $|\vec E|=kq/r^2$, aplicada em [10]. Geometria: como Q₂ é negativa, o sentido é de B para Q₂, com projeções $+r_{2A}$ e $-h$. Assim $\hat u_2=(r_{2A}\vec e_x-h\vec e_y)/r_{2B}$ e $\vec E_{2B}=E_{2B}\hat u_2$. ✅ (2), (5), (7); (X).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_{2B}$ | N/C | N/C | a calcular |
| $E_{2B}$ | N/C | N/C | 1179,016393… [10] |
| $r_{2A}$ | m | m | 0,60 [2] |
| $h$ | m | m | 0,50 [6] |
| $r_{2B}$ | m | m | $\sqrt{0{,}61}$ [8] |
| $\hat u_2$ | 1 | 1 | a calcular; m/m cancela |

$$\vec E_{2B}=(1179{,}016393\ldots\,\mathrm{N/C})\left(\frac{0{,}60\,\mathrm m}{\sqrt{0{,}61}\,\mathrm m}\vec e_x-\frac{0{,}50\,\mathrm m}{\sqrt{0{,}61}\,\mathrm m}\vec e_y\right)$$
$$\boxed{\vec E_{2B}=(905{,}745482\ldots\vec e_x-754{,}787902\ldots\vec e_y)\,\mathrm{N/C}}\quad[12]$$

Componente x positiva, y negativa. Somar agora por eixo.

### 🟧 [13] Campo resultante em B

**F2 original (p. 1):** $\vec F=q\vec E$. Sobreposição deduzida na secção 3: $\vec E_B=\vec E_{1B}+\vec E_{2B}$. ✅ (1), (2), (7); (X), (Y).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E_B$ | N/C | N/C | a calcular |
| $\vec E_{1B}$ | N/C | N/C | $273{,}951633\vec e_x+342{,}439541\vec e_y$ [11] |
| $\vec E_{2B}$ | N/C | N/C | $905{,}745482\vec e_x-754{,}787902\vec e_y$ [12] |
| $E_{Bx},E_{By}$ | N/C | N/C | a calcular |

$$E_{Bx}=(273{,}951633\ldots+905{,}745482\ldots)\,\mathrm{N/C}=1179{,}697115\ldots\,\mathrm{N/C}$$
$$E_{By}=(342{,}439541\ldots-754{,}787902\ldots)\,\mathrm{N/C}=-412{,}348361\ldots\,\mathrm{N/C}$$
$$\boxed{\vec E_B=(1179{,}697115\ldots\vec e_x-412{,}348361\ldots\vec e_y)\,\mathrm{N/C}}\quad[13]$$

A resultante aponta para a direita e para baixo (quarto quadrante).

### 🟧 [14] Módulo do campo em B

**Objetivo:** intensidade do campo. Pitágoras: $E_B=\sqrt{E_{Bx}^2+E_{By}^2}$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_B$ | N/C | N/C | a calcular |
| $E_{Bx}$ | N/C | N/C | 1179,697115… [13] |
| $E_{By}$ | N/C | N/C | −412,348361… [13] |

$$E_B=\sqrt{(1179{,}697115\ldots)^2+(-412{,}348361\ldots)^2}\,\mathrm{N/C}$$
$$\boxed{E_B=1249{,}686543\ldots\,\mathrm{N/C}}\quad[14]$$

**Resposta b):** $\vec E_B\simeq(1180\vec e_x-412\vec e_y)\,\mathrm{V/m}$, módulo $1{,}25\times10^3\,\mathrm{V/m}$. O professor indica $(1181\vec e_x-412\vec e_y)\,\mathrm{V/m}$, compatível com $k=9\times10^9$ e arredondamento. Reutilizar [13] e [14] em c).

## 7. Resolução — c) Força sobre Q₃ em B

### 🟧 [15] Converter a carga de prova

**Conversão:** $1\,\mathrm{nC}=10^{-9}\,\mathrm C$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $Q_3$ | C | nC → C | −15 nC ✅ (8); a converter |

$$Q_3=-15\times10^{-9}\,\mathrm C=\boxed{-1{,}5\times10^{-8}\,\mathrm C}\quad[15]$$

Manter o sinal negativo em F2.

### 🟧 [16] Vetor força elétrica

**F2 (formulário p. 1):** $\vec F=q\vec E$. ✅ (8), campo [13]; (X), (Y), (Z).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F$ | N | N | a calcular |
| $q$ | C | C | $-1{,}5\times10^{-8}$ [15] |
| $\vec E$ | N/C | N/C | $1179{,}697115\vec e_x-412{,}348361\vec e_y$ [13] |

$$\vec F=(-1{,}5\times10^{-8}\,\mathrm C)(1179{,}697115\ldots\vec e_x-412{,}348361\ldots\vec e_y)\,\mathrm{N/C}$$
$$\boxed{\vec F=(-1{,}769545673\ldots\times10^{-5}\vec e_x+6{,}185225411\ldots\times10^{-6}\vec e_y)\,\mathrm N}\quad[16]$$

Multiplicar por uma carga negativa inverte ambas as componentes: esquerda e cima, segundo quadrante. O campo e a força têm a mesma direção, mas sentidos opostos.

### 🟧 [17] Intensidade da força

**F2 original (p. 1):** $\vec F=q\vec E$. Tomando módulos: $F=|q|E$. ✅ (8), [14]; (Z).

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F$ | N | N | a calcular |
| $\lvert q\rvert$ | C | C | $1{,}5\times10^{-8}$ [15] |
| $E$ | N/C | N/C | 1249,686543… [14] |

$$F=(1{,}5\times10^{-8}\,\mathrm C)(1249{,}686543\ldots\,\mathrm{N/C})$$
$$\boxed{F=1{,}874529814\ldots\times10^{-5}\,\mathrm N}\quad[17]$$

Falta especificar o ângulo.

### 🟧 [18] Direção e sentido

**Geometria:** $\tan\theta=|F_y|/|F_x|$, sendo $\theta$ o ângulo agudo acima do semieixo negativo de x. O ângulo polar $\phi=180^\circ-\theta$.

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_x$ | N | N | $-1{,}769545673\times10^{-5}$ [16] |
| $F_y$ | N | N | $+6{,}185225411\times10^{-6}$ [16] |
| $\theta$ | rad | graus | a calcular |
| $\phi$ | rad | graus | a calcular |

$$\theta=\arctan\left(\frac{6{,}185225411\ldots\times10^{-6}\,\mathrm N}{1{,}769545673\ldots\times10^{-5}\,\mathrm N}\right)$$
$$\boxed{\theta=19{,}26643457\ldots^\circ\simeq19{,}3^\circ}\quad[18]$$
$$\phi=180^\circ-\theta=160{,}73356543\ldots^\circ$$

**Resposta c):** intensidade $1{,}87\times10^{-5}\,\mathrm N$; direção oblíqua, $19{,}3^\circ$ acima de −x (ou $160{,}7^\circ$ a partir de +x, no sentido anti-horário); sentido para a esquerda e para cima. O módulo coincide com o professor. O ângulo impresso de $19{,}8^\circ$ não coincide com o cálculo nem com as próprias componentes impressas em b), pois $\arctan(412/1181)\simeq19{,}2^\circ$. A constante $k$ cancela no quociente, pelo que a sua aproximação não explica essa diferença. Possível gralha ou aproximação não indicada.

## 8. Verificação e interpretação

- Unidades: $k|q|/r^2$ dá N/C; $qE$ dá N. N/C e V/m são equivalentes, pois V=J/C e J=N·m.
- Em A os dois campos apontam para +x. Em B os dois campos têm componente x positiva, enquanto as componentes y se compensam parcialmente. A resultante é para baixo e direita; a força negativa é para cima e esquerda.
- Teste de módulo: $\sqrt{F_x^2+F_y^2}=1{,}8745298\times10^{-5}$ N, consistente com [17].
- Verificação independente pela lei de Coulomb (formulário p. 1, $|\vec F|=kq_1q_2/r^2$, interpretando o produto no módulo). Q₁ atrai Q₃, com módulo $k|Q_1Q_3|/r_{1B}^2=6{,}57804878\times10^{-6}$ N. Q₂ repele Q₃, com módulo $k|Q_2Q_3|/r_{2B}^2=1{,}76852459\times10^{-5}$ N. Projetando a primeira para baixo e esquerda e a segunda para cima e esquerda, a soma dá $(-1{,}76954567\times10^{-5};+6{,}18522541\times10^{-6})$ N, igual a [16].
- A carga de prova não é fonte do campo calculado em A ou B. No modelo, o campo depende apenas das cargas fontes fixas.

## 9. Resumo para o exame

| Questão | Resposta |
|---|---|
| Matéria? | «cargas pontuais», «campo elétrico», «força» → eletrostática e sobreposição |
| Fórmulas? | Campo de Coulomb e $\vec F=q\vec E$, formulário p. 1; constante p. 2; sobreposição deduzida e confirmada na sebenta p. 8 |
| Hipóteses? | (X) fontes fixas e pontuais; (Y) apenas campos dados; (Z) carga de prova sem alteração das fontes |
| a) | $\vec E_A\simeq3122\vec e_x$ V/m |
| b) | $\vec E_B\simeq(1180\vec e_x-412\vec e_y)$ V/m; módulo $1{,}25\times10^3$ V/m |
| c) | $F\simeq1{,}87\times10^{-5}$ N; $19{,}3^\circ$ acima de −x, esquerda e cima |
| O que memorizar? | Converter nC e cm; distância ao quadrado; campo sai da carga positiva e aponta para a negativa; somar componentes; força de carga negativa inverte o campo; verificar o quadrante antes de calcular ângulos. |

**Entrega:** extrair o ZIP mantendo o Markdown e o PNG na mesma pasta. No VS Code usar `Ctrl + Shift + V`. A versão JPEG é uma alternativa. A pré-visualização na instalação local não foi testada.
