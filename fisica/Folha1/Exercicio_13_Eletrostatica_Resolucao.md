# Exercício 13 — Eletrostática: potencial, campo e força elétrica

![Esboço visual](Esquema_Exercicio_13_Eletrostatica.png)

O desenho representa as três cargas exatamente nos vértices da figura. O ponto A é o centro do quadrado. Adotam-se os eixos $x$ para a direita e $y$ para cima. As setas do campo partem de A; os seus sentidos serão justificados na resolução. As etiquetas Q1, Q2 e Q3 são introduzidas apenas para distinguir as cargas.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado / figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «distribuição de cargas elétricas pontuais» | As fontes do campo são cargas localizadas, não placas nem distribuições contínuas. | Usar as expressões de potencial e campo de uma carga pontual, e sobreposição. |
| «O valor de q é igual a 3,2×10⁻¹⁹ C» | ✅ (1) $q=3,2\times10^{-19}\,\mathrm C$. | Determina a carga das fontes e, em c), da carga de prova. |
| Figura: «+q» no vértice inferior esquerdo | ✅ (2) $Q_1=+q$. | Potencial positivo; campo afastado de Q1. |
| Figura: «+q» no vértice superior direito | ✅ (3) $Q_2=+q$. | Potencial positivo; campo afastado de Q2. |
| Figura: «+2q» no vértice inferior direito | ✅ (4) $Q_3=+2q$. | Potencial positivo; campo afastado de Q3. |
| «o quadrado representado tem de lado 7,5 mm» | ✅ (5) $L=7,5\,\mathrm{mm}$. | Permite determinar a distância de cada carga ao centro, por geometria. |
| Figura: «A» sobre a diagonal, no centro | ✅ (6) posição de observação A, centro do quadrado (leitura geométrica da figura). | As três distâncias ao centro são iguais; duas fontes iguais estão diametralmente opostas. |
| «Qual o potencial elétrico resultante no ponto A?» | Incógnita da alínea a): $V_A$. | Usar $V=kq/r$ e somar os potenciais com os sinais das cargas. |
| «Qual o campo elétrico resultante no ponto A?» | Incógnita da alínea b): $\vec E_A$. | Usar o módulo $kq/r^2$ para cada carga e efetuar a soma vetorial. |
| «uma carga elétrica, no ponto A, igual a -150 q» | ✅ (7) $q_0=-150q$. | Usar $\vec F=q_0\vec E$; a força tem sentido oposto ao campo para carga negativa. |
| «qual a intensidade da força elétrica a que esta fica sujeita?» | Incógnita da alínea c): $|\vec F|$. | Calcular a força e extrair o seu módulo, que não pode ser negativo. |

### Conceitos indispensáveis

- **Potencial elétrico**: grandeza escalar que exprime energia potencial elétrica por unidade de carga (V = J/C). Não tem direção nem sentido. Para fontes positivas e referência de potencial nulo no infinito, os potenciais são positivos.
- **Campo elétrico**: grandeza vetorial que exprime a força elétrica por unidade de carga de prova positiva (N/C, equivalente a V/m). O campo de uma carga positiva aponta para fora da carga.
- **Força elétrica**: depende do campo e da carga sobre a qual atua. Uma carga negativa sofre força de sentido oposto ao campo.
- **Sobreposição**: os potenciais somam-se algebricamente; os campos somam-se vetorialmente. Campos que se anulam não implicam que os potenciais se anulem.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meio aproximado pelo vácuo e potencial zero no infinito. | O meio não é especificado e o formulário disponibiliza a constante de Coulomb no vácuo. | Aplicar diretamente as expressões do formulário e determinar um potencial absoluto. |
| (Y) | As três cargas permanecem fixas; não existem outras fontes relevantes. | O enunciado apresenta uma distribuição pontual e pede o campo que ela cria. | Sobreposição e utilização do mesmo campo na alínea c). |
| (Z) | A é o centro geométrico do quadrado. | A figura representa-o na interseção das diagonais (uma delas parcialmente desenhada). | Igualdade das distâncias e cancelamento dos campos das cargas opostas. Se A não fosse o centro, faltariam coordenadas. |

Escolha de referencial, não dado novo: origem em A, $+x$ para a direita e $+y$ para cima. O vértice superior esquerdo está vazio; o pequeno ponto da figura não tem carga indicada.

## 3. Fórmulas do formulário e unidades SI

**Fontes consultadas:** `Formulário.pdf`, p. 1 (expressões de eletrostática) e p. 2 (constante de Coulomb $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$); `2_3_aulas_cargas_campos_potencial.pdf`, p. 8, diapositivos 15–16 (campo pontual, versores e sobreposição), p. 9, diapositivo 17 (efeito do sinal da carga), p. 14, diapositivo 28 (potencial e diferença de potencial), e p. 15, diapositivo 29 (potencial de uma carga pontual e campo conservativo).

### F1 — Potencial elétrico de uma carga pontual

Expressão original, formulário, p. 1:

$$V=k\frac{q}{r}$$

Justificação: «cargas elétricas pontuais», ✅ (1)–(6), alínea a); hipóteses (X), (Y), (Z). Para várias cargas, a sobreposição escalar é consequência da linearidade da soma dos campos e da relação entre campo conservativo e diferença de potencial apresentada no diapositivo 29. Com a referência comum no infinito, $V_A=\sum_i V_i$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial devido a uma fonte | V (J/C) |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte, com sinal | C |
| $r$ | Distância fonte–ponto | m |

### F2 — Módulo do campo elétrico de uma carga pontual

Expressão original, formulário, p. 1:

$$|\vec E|=k\frac{q}{r^2}$$

O numerador representa o módulo da carga quando se calcula uma intensidade; aqui todas as fontes são positivas. Justificação: «cargas elétricas pontuais», ✅ (1)–(6), alínea b); hipóteses (X), (Y), (Z). O diapositivo 16 estabelece a soma vetorial $\vec E_A=\sum_i\vec E_i$. A direção de cada vetor é a reta fonte–A, e o sentido é de afastamento para cargas positivas.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | N/C (V/m) |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Módulo da carga fonte | C |
| $r$ | Distância fonte–ponto | m |

### F3 — Força elétrica sobre uma carga

Expressão original, formulário, p. 1:

$$\vec F=q\vec E$$

Justificação: ✅ (7) e alínea c), que introduzem a carga no campo previamente calculado; hipótese (Y). O produto por uma carga negativa inverte o sentido do vetor. Para a intensidade, deduz-se $|\vec F|=|q_0|\,|\vec E|$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga sobre a qual atua a força | C |
| $\vec E$ | Campo elétrico exterior nessa posição | N/C |

**Geometria e conversões (não são fórmulas físicas adicionais):** teorema de Pitágoras, diagonal de um quadrado, conversão mm → m, operações de vetores, módulo e trigonometria elementar.

## 4. Unidades escolhidas e cadeia de incógnitas

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q,Q_1,Q_2$ | C | C | $+3,2\times10^{-19}$, ✅ (1)–(3) |
| $L$ | m | m | a calcular [1], ✅ (5) |
| $Q_3$ | C | C | a calcular [2], ✅ (4) |
| $r$ | m | m | a calcular [3], geometria |
| $V_1,V_2$ | V | V | a calcular [4] |
| $V_3$ | V | V | a calcular [5] |
| $V_A$ | V | V | a calcular [6], resposta a) |
| $\vec E_1,\vec E_2$ | N/C | N/C | a calcular [7] |
| $\vec E_3$ | N/C | N/C | a calcular [8] |
| $\vec E_A$ e módulo | N/C | N/C | a calcular [9], resposta b) |
| $q_0$ | C | C | a calcular [10], ✅ (7) |
| $\vec F$ e módulo | N | N | a calcular [11], resposta c) |

## 5. Tabelas por objeto antes dos cálculos

### Carga Q1 — vértice inferior esquerdo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1), (2) | Já em SI | $+3,2\times10^{-19}$ C |
| Distância a A | $r_1$ | ✅ (5), (6) | Metade da diagonal | a calcular [3] |
| Potencial | $V_1$ | F1 | Substituir | a calcular [4] |
| Campo | $\vec E_1$ | F2 | Módulo e direção | a calcular [7] |

### Carga Q2 — vértice superior direito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (1), (3) | Já em SI | $+3,2\times10^{-19}$ C |
| Distância a A | $r_2$ | ✅ (5), (6) | Metade da diagonal | a calcular [3] |
| Potencial | $V_2$ | F1 | Igual ao de Q1 | a calcular [4] |
| Campo | $\vec E_2$ | F2 | Módulo e direção | a calcular [7] |

### Carga Q3 — vértice inferior direito

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_3$ | ✅ (4) | Multiplicar q por 2 | a calcular [2] |
| Distância a A | $r_3$ | ✅ (5), (6) | Metade da diagonal | a calcular [3] |
| Potencial | $V_3$ | F1 | Substituir | a calcular [5] |
| Campo | $\vec E_3$ | F2 | Módulo e direção | a calcular [8] |

### Ponto A e carga de prova

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Lado do quadrado | $L$ | ✅ (5) | mm para m | a calcular [1] |
| Potencial resultante | $V_A$ | alínea a) | Soma escalar | a calcular [6] |
| Campo resultante | $\vec E_A$ | alínea b) | Soma vetorial | a calcular [9] |
| Carga de prova | $q_0$ | ✅ (7) | Multiplicar q por −150 | a calcular [10] |
| Força elétrica | $\vec F$ | alínea c) | F3 | a calcular [11] |

## 6. Resolução sequencial

## Alínea a) — Potencial elétrico resultante em A

### 🟧 [1] — Converter o lado do quadrado

**Fórmula / relação de partida:**

$$
1\ \mathrm{mm}=10^{-3}\ \mathrm m
$$

Conversão SI; ✅ (5).

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $L$ | Lado | m | mm → m | 7,5 mm; ✅ (5); em m: a calcular |

**Substituição e cálculos:**

$$
L=7,5\ \mathrm{mm}\frac{10^{-3}\ \mathrm m}{1\ \mathrm{mm}}
$$

**Resultado [1]:**

$$
L=7,5\times10^{-3}\ \mathrm m
$$

Utilizaremos este comprimento para determinar a distância ao centro.

### 🟧 [2] — Determinar a carga Q3

**Fórmula / relação de partida:**

$$
Q_3=2q
$$

Relação dada na figura, ✅ (1), (4).

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $q$ | Carga de referência | C | C | $3,2\times10^{-19}$; ✅ (1) |
| $Q_3$ | Carga inferior direita | C | C | a calcular |

**Substituição e cálculos:**

$$
Q_3=2(3,2\times10^{-19}\ \mathrm C)
$$

**Resultado [2]:**

$$
Q_3=+6,4\times10^{-19}\ \mathrm C
$$

Agora as três cargas estão expressas em coulomb.

### 🟧 [3] — Determinar a distância comum ao centro

**Fórmula / relação de partida:**

$$
r=\sqrt{(L/2)^2+(L/2)^2}=\frac{L}{\sqrt2}
$$

Pitágoras, geometria do quadrado; ✅ (5), (6), hipótese (Z). Cada cateto é metade de um lado, não o lado inteiro. As três distâncias são iguais.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $L$ | Lado | m | m | $7,5\times10^{-3}$ [1] |
| $r$ | Distância fonte–A | m | m | a calcular |

**Substituição e cálculos:**

$$
r=\sqrt{(3,75\times10^{-3}\ \mathrm m)^2+(3,75\times10^{-3}\ \mathrm m)^2}=\frac{7,5\times10^{-3}\ \mathrm m}{\sqrt2}
$$

**Resultado [3]:**

$$
r_1=r_2=r_3=r=5,3033008589\times10^{-3}\ \mathrm m
$$

Conservamos a expressão exata $L/\sqrt2$ nos cálculos seguintes.

### 🟧 [4] — Potencial devido às cargas Q1 e Q2

**Fórmula / relação de partida:**

$$
V=k\frac{q}{r}
$$

F1, formulário p. 1; ✅ (1)–(3), (5), (6); (X), (Y), (Z). Como ambas têm carga e distância iguais, têm o mesmo potencial.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $k$ | Constante de Coulomb | N·m²/C² | N·m²/C² | $8,99\times10^9$; formulário p. 2 |
| $Q_1,Q_2$ | Cargas fontes | C | C | $+3,2\times10^{-19}$; ✅ (1)–(3) |
| $r$ | Distância | m | m | [3] |
| $V_1,V_2$ | Potenciais | V | V | a calcular |

**Substituição e cálculos:**

$$
V_1=V_2=\frac{(8,99\times10^9\ \mathrm{N\,m^2/C^2})(3,2\times10^{-19}\ \mathrm C)}{5,3033008589\times10^{-3}\ \mathrm m}=\frac{2,8768\times10^{-9}}{5,3033008589\times10^{-3}}\ \mathrm V
$$

**Resultado [4]:**

$$
V_1=V_2=+5,4245461016\times10^{-7}\ \mathrm V
$$

Estes potenciais não se anulam, apesar de as cargas estarem em vértices opostos.

### 🟧 [5] — Potencial devido à carga Q3

**Fórmula / relação de partida:**

$$
V=k\frac{q}{r}
$$

F1, formulário p. 1; ✅ (4)–(6); (X), (Y), (Z). O potencial é proporcional à carga à mesma distância.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $k$ | Constante | N·m²/C² | N·m²/C² | $8,99\times10^9$; formulário p. 2 |
| $Q_3$ | Carga fonte | C | C | $+6,4\times10^{-19}$ [2] |
| $r$ | Distância | m | m | [3] |
| $V_3$ | Potencial | V | V | a calcular |

**Substituição e cálculos:**

$$
V_3=\frac{(8,99\times10^9)(6,4\times10^{-19})}{5,3033008589\times10^{-3}}\ \mathrm V=2V_1
$$

**Resultado [5]:**

$$
V_3=+1,0849092203\times10^{-6}\ \mathrm V
$$

Temos os três potenciais; somamos algebricamente.

### 🟧 [6] — Potencial resultante em A

**Fórmula / relação de partida:**

$$
V_A=V_1+V_2+V_3,\qquad V_i=k\frac{Q_i}{r_i}
$$

F1, formulário p. 1, e sobreposição escalar deduzida na secção 3; hipóteses (X), (Y).

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $V_1,V_2$ | Potenciais individuais | V | V | $+5,4245461016\times10^{-7}$ cada [4] |
| $V_3$ | Potencial individual | V | V | $+1,0849092203\times10^{-6}$ [5] |
| $V_A$ | Potencial total | V | V | a calcular |

**Substituição e cálculos:**

$$
V_A=(5,4245461016\times10^{-7}+5,4245461016\times10^{-7}+1,0849092203\times10^{-6})\ \mathrm V
$$

**Resultado [6]:**

$$
\boxed{V_A=+2,1698184407\times10^{-6}\ \mathrm V\approx 2,17\times10^{-6}\ \mathrm V}
$$

**Resposta a):** coincide com o professor. Todos os contributos são positivos. Passamos à soma vetorial do campo, que é uma operação diferente.

## Alínea b) — Campo elétrico resultante em A

### 🟧 [7] — Campos de Q1 e Q2: módulos e sentidos

**Fórmula / relação de partida:**

$$
|\vec E|=k\frac{q}{r^2}
$$

F2, formulário p. 1; ✅ (1)–(3), (5), (6); (X), (Y), (Z). Como Q1 e Q2 são positivas, os campos afastam-se delas. Q1 está em baixo e à esquerda de A, logo o seu campo aponta para cima e para a direita. Q2 está em cima e à direita, logo o seu campo aponta para baixo e para a esquerda. Ambas as diagonais fazem 45° com os eixos.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $k$ | Constante | N·m²/C² | N·m²/C² | $8,99\times10^9$; formulário p. 2 |
| $Q_1,Q_2$ | Carga fonte | C | C | $3,2\times10^{-19}$; ✅ (1)–(3) |
| $r$ | Distância | m | m | [3] |
| $E_1,E_2$ | Módulos | N/C | N/C | a calcular |
| $\vec E_1,\vec E_2$ | Vetores | N/C | N/C | a calcular |

**Substituição e cálculos:**

$$
E_1=E_2=\frac{(8,99\times10^9)(3,2\times10^{-19})}{(5,3033008589\times10^{-3})^2}\ \mathrm{N/C}=\frac{2,8768\times10^{-9}}{2,8125\times10^{-5}}\ \mathrm{N/C}
$$

**Resultado [7]:**

$$
\begin{aligned}E_1=E_2&=1,0228622222\times10^{-4}\ \mathrm{N/C}\\\vec E_1&=\frac{E_1}{\sqrt2}(\vec e_x+\vec e_y)\\\vec E_2&=-\frac{E_1}{\sqrt2}(\vec e_x+\vec e_y)\end{aligned}
$$

O versor $\vec e_x$ aponta para a direita e $\vec e_y$ para cima. A decomposição usa $\cos45^\circ=\sin45^\circ=1/\sqrt2$. Os dois campos são iguais em módulo e opostos em sentido; calcularemos o terceiro.

### 🟧 [8] — Campo da carga Q3

**Fórmula / relação de partida:**

$$
|\vec E|=k\frac{q}{r^2}
$$

F2, formulário p. 1; ✅ (4)–(6); (X), (Y), (Z). A fonte Q3 é positiva e situa-se em baixo e à direita de A. Portanto, o campo em A aponta para cima e para a esquerda.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $k$ | Constante | N·m²/C² | N·m²/C² | $8,99\times10^9$; formulário p. 2 |
| $Q_3$ | Carga fonte | C | C | $6,4\times10^{-19}$ [2] |
| $r$ | Distância | m | m | [3] |
| $E_3$ | Módulo | N/C | N/C | a calcular |
| $\vec E_3$ | Vetor | N/C | N/C | a calcular |

**Substituição e cálculos:**

$$
\begin{aligned}E_3&=\frac{(8,99\times10^9)(6,4\times10^{-19})}{(5,3033008589\times10^{-3})^2}\ \mathrm{N/C}\\&=2,0457244444\times10^{-4}\ \mathrm{N/C}\\E_{3x}&=-E_3\cos45^\circ\\E_{3y}&=+E_3\sin45^\circ\end{aligned}
$$

**Resultado [8]:**

$$
\vec E_3=\frac{2,0457244444\times10^{-4}}{\sqrt2}(-\vec e_x+\vec e_y)\ \mathrm{N/C}
$$

Este campo está no segundo quadrante. Agora aplicamos sobreposição vetorial.

### 🟧 [9] — Campo resultante: componentes, intensidade, direção e sentido

**Fórmula / relação de partida:**

$$
\vec E_A=\vec E_1+\vec E_2+\vec E_3,\qquad |\vec E_A|=\sqrt{E_{Ax}^2+E_{Ay}^2}
$$

Sobreposição do diapositivo 16, p. 8, deduzida a partir de F2 e do princípio de sobreposição; (X), (Y), (Z). O módulo resulta de Pitágoras.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $\vec E_1,\vec E_2$ | Campos opostos | N/C | N/C | [7] |
| $\vec E_3$ | Campo da terceira carga | N/C | N/C | [8] |
| $\vec E_A$ | Campo resultante | N/C | N/C | a calcular |
| $E_{Ax},E_{Ay}$ | Componentes | N/C | N/C | a calcular |
| $|\vec E_A|$ | Módulo | N/C | N/C | a calcular |

**Substituição e cálculos:**

$$
\begin{aligned}\vec E_A&=\frac{E_1}{\sqrt2}(\vec e_x+\vec e_y)-\frac{E_1}{\sqrt2}(\vec e_x+\vec e_y)+\vec E_3\\&=\vec 0+\vec E_3\\&=(-1,44655\times10^{-4}\vec e_x+1,44655\times10^{-4}\vec e_y)\ \mathrm{N/C}\\|\vec E_A|&=\sqrt{2\left(\frac{2,0457244444\times10^{-4}}{\sqrt2}\right)^2}\ \mathrm{N/C}\end{aligned}
$$

**Resultado [9]:**

$$
\boxed{|\vec E_A|=2,0457244444\times10^{-4}\ \mathrm{N/C}\approx2,05\times10^{-4}\ \mathrm{N/C}}
$$

**Resposta b):** o módulo coincide com o professor. Direção da diagonal que une Q3 ao vértice vazio; sentido para cima e para a esquerda, a 135° do semieixo positivo de x (ou 45° acima do semieixo negativo). O vetor é o indicado no cálculo. O campo de Q1 e Q2 anulou-se, não os seus potenciais.

## Alínea c) — Intensidade da força elétrica sobre a carga de prova

### 🟧 [10] — Calcular a carga de prova com o sinal correto

**Fórmula / relação de partida:**

$$
q_0=-150q
$$

Relação literal do enunciado, ✅ (1), (7).

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $q$ | Carga de referência | C | C | $3,2\times10^{-19}$; ✅ (1) |
| $q_0$ | Carga de prova | C | C | a calcular |

**Substituição e cálculos:**

$$
q_0=-150(3,2\times10^{-19}\ \mathrm C)=-480\times10^{-19}\ \mathrm C
$$

**Resultado [10]:**

$$
q_0=-4,8\times10^{-17}\ \mathrm C
$$

O sinal negativo é decisivo para a direção da força, mas não torna a intensidade negativa.

### 🟧 [11] — Calcular a força elétrica e o respetivo módulo

**Fórmula / relação de partida:**

$$
\vec F=q\vec E,\qquad |\vec F|=|q_0|\,|\vec E_A|
$$

F3, formulário p. 1; ✅ (7), hipótese (Y). O campo utilizado é apenas o criado pelas três fontes; não se inclui o campo próprio da carga de prova.

**Valores e origem:**

| Símbolo | Significado | Unidade SI | Unidade escolhida | Valor e origem |
| --- | --- | --- | --- | --- |
| $q_0$ | Carga de prova | C | C | $-4,8\times10^{-17}$ [10] |
| $\vec E_A$ | Campo exterior | N/C | N/C | [9] |
| $|\vec E_A|$ | Módulo do campo | N/C | N/C | $2,0457244444\times10^{-4}$ [9] |
| $\vec F$ | Força | N | N | a calcular |
| $|\vec F|$ | Intensidade | N | N | a calcular |

**Substituição e cálculos:**

$$
\begin{aligned}\vec F&=(-4,8\times10^{-17}\ \mathrm C)\frac{2,0457244444\times10^{-4}\ \mathrm{N/C}}{\sqrt2}(-\vec e_x+\vec e_y)\\&=(+6,94342\times10^{-21}\vec e_x-6,94342\times10^{-21}\vec e_y)\ \mathrm N\\|\vec F|&=(4,8\times10^{-17}\ \mathrm C)(2,0457244444\times10^{-4}\ \mathrm{N/C})\end{aligned}
$$

**Resultado [11]:**

$$
\boxed{|\vec F|=9,8194773333\times10^{-21}\ \mathrm N\approx9,82\times10^{-21}\ \mathrm N}
$$

**Resposta c):** intensidade $9,82\times10^{-21}\,\mathrm N$; direção da diagonal A–Q3, sentido para baixo e para a direita (atração pela carga positiva Q3). O professor indica $9,83\times10^{-21}\,\mathrm N$, compatível com arredondar previamente o campo a $2,05\times10^{-4}\,\mathrm{N/C}$ (produto $9,84\times10^{-21}$ N) ou usar $k=9,0\times10^9$ (produto $9,8304\times10^{-21}$ N). A segunda aproximação explica diretamente o valor impresso. Não alteramos a constante do formulário.

## 7. Verificação e interpretação

### Verificação independente por simetria e carga total

Como a distância é comum, a soma algébrica dos potenciais pode ser calculada diretamente pela F1:

$$V_A=\frac{k(Q_1+Q_2+Q_3)}r=\frac{k(4q)}r=2,16981844\times10^{-6}\ \mathrm V.$$

Isto é uma simplificação algébrica **do potencial neste ponto**, não a substituição física da distribuição por uma carga pontual no centro. Para o campo, essa soma de cargas não serve, porque os vetores têm diferentes direções.

Para a força, verificamos com a lei de Coulomb (formulário p. 1: $|\vec F|=kq_1q_2/r^2$, usando módulos para intensidade). As atrações por Q1 e Q2 têm módulos iguais, direções coincidentes e sentidos opostos. A força restante é a atração por Q3:

$$|\vec F_3|=\frac{(8,99\times10^9)(4,8\times10^{-17})(6,4\times10^{-19})}{2,8125\times10^{-5}}\ \mathrm N=9,81947733\times10^{-21}\ \mathrm N.$$

O resultado e o sentido coincidem com [11].

### Verificação dimensional

- Potencial: $(\mathrm{N\,m^2/C^2})(\mathrm C)/\mathrm m=\mathrm{N\,m/C}=\mathrm{J/C}=\mathrm V$.
- Campo: $(\mathrm{N\,m^2/C^2})(\mathrm C)/\mathrm{m^2}=\mathrm{N/C}$.
- Força: $\mathrm C\times\mathrm{N/C}=\mathrm N$.

### Comparação com a solução impressa

| Alínea | Resultado calculado (constante do formulário) | Professor | Avaliação |
|---|---|---|---|
| a) | $2,17\times10^{-6}$ V | $2,17\times10^{-6}$ V | Coincide |
| b) | $2,05\times10^{-4}$ N/C | $2,05\times10^{-4}$ N/C | Coincide |
| c) | $9,82\times10^{-21}$ N | $9,83\times10^{-21}$ N | Diferença explicável por $k\approx9,0\times10^9$ |

Foram mantidos algarismos de guarda e apresentadas três cifras significativas para facilitar a comparação com o professor. Se for exigido o critério estrito de duas cifras significativas dos dados, as respostas são, respetivamente, $2,2\times10^{-6}$ V, $2,0\times10^{-4}$ N/C e $9,8\times10^{-21}$ N.

## 8. Resumo para o exame

**Matéria?** Eletrostática: «cargas elétricas pontuais», «potencial elétrico resultante», «campo elétrico resultante» e força sobre uma carga.

**Fórmulas?** $V=kq/r$ para potencial; $|\vec E|=k|q|/r^2$ para intensidade de campo; $\vec F=q_0\vec E$ para força. Todas partem da página 1 do formulário. As regras de sobreposição e os sentidos são fundamentados na sebenta.

**Hipóteses?** (X) meio aproximado pelo vácuo e referência no infinito; (Y) cargas fixas; (Z) A no centro do quadrado.

**Respostas por alínea?**

- a) $V_A=2,17\times10^{-6}\ \mathrm V$.
- b) $\vec E_A\approx(-1,45\vec e_x+1,45\vec e_y)\times10^{-4}\ \mathrm{N/C}$; módulo $2,05\times10^{-4}\ \mathrm{N/C}$, sentido superior esquerdo.
- c) $|\vec F|=9,82\times10^{-21}\ \mathrm N$, sentido inferior direito.

**O que memorizar?** Identificar a distância fonte–observador antes de escolher a fórmula. No centro do quadrado é metade da diagonal, $L/\sqrt2$. O potencial é escalar; o campo é vetorial. Cargas positivas em vértices opostos, iguais e equidistantes, criam campos que se anulam mas potenciais que se adicionam. Uma carga de prova negativa inverte o sentido da força. Nunca arredondar prematuramente os cálculos intermédios.

---

**VS Code:** extrair o ZIP para uma pasta, manter a imagem ao lado deste Markdown e abrir a pré-visualização com Ctrl + Shift + V (matemática Markdown ativada). A imagem JPEG é uma alternativa de visualização.

