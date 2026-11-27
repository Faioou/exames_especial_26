# Exercício 10 — Eletrostática: protão num campo elétrico uniforme

![Esboço visual](Esquema_Exercicio_10_Eletrostatica.png)

**Objetivo:** determinar a força resultante, a diferença de potencial entre A e B e a energia cinética do protão em B. O desenho não está à escala; o peso foi exagerado para ser visível. Escolhe-se $+x$ para a direita e $+y$ para cima, com gravidade terrestre para baixo.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado ou figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um protão é abandonado, a partir do repouso, no ponto A» | ✅ (1) $v_A=0\ \mathrm{m/s}$ | A energia cinética inicial é calculada com $E_C=mv^2/2$. |
| «campo elétrico uniforme de intensidade $8,0\times10^4$ V m⁻¹» | ✅ (2) $E=8,0\times10^4\ \mathrm{V/m}$; constante no espaço considerado | Permite usar a força elétrica $\vec F=q\vec E$ e a relação campo–tensão ao longo de uma linha de campo. |
| «$m_p=1,67\times10^{-27}$ kg» | ✅ (3) $m=1,67\times10^{-27}\ \mathrm{kg}$ | Necessária para obter o peso e a energia cinética. |
| «$q_p=1,60\times10^{-19}$ C» | ✅ (4) $q=+1,60\times10^{-19}\ \mathrm C$ | Carga positiva: a força elétrica tem o mesmo sentido do campo. |
| «$g=10$ m/s²» | ✅ (5) $g=10\ \mathrm{m/s^2}$ | A aceleração gravítica permite obter o peso pela segunda lei de Newton. Não se deve ignorar o peso na alínea a). |
| Figura: setas do campo da placa positiva para a negativa | ✅ (6) $\vec E$ horizontal, da esquerda para a direita | O campo tem sentido $+x$ no referencial escolhido. |
| Figura: «$d=0,50$ m» entre A e B, à mesma altura | ✅ (7) $d=0,50\ \mathrm m$; deslocamento horizontal no sentido de $\vec E$ | Permite calcular a diferença de potencial e o trabalho elétrico; o trabalho gravítico entre estes pontos é nulo se ambos forem efetivamente atingidos. |
| «O módulo resultante das forças que atuam no protão» | Incógnita da alínea a) | Soma vetorial da força elétrica e do peso; depois módulo por Pitágoras. |
| «A diferença de potencial elétrico entre os pontos A e B» | Incógnita da alínea b) | Relação entre campo uniforme e diferença de potencial. |
| «A energia cinética do protão quando atinge o ponto B» | Incógnita da alínea c) | Conservação da energia, utilizando o trabalho elétrico e a energia cinética inicial. |

**Conceitos novos.** Campo elétrico é uma grandeza vetorial que descreve a força por unidade de carga positiva. Potencial elétrico é escalar e representa energia potencial elétrica por unidade de carga. Energia cinética é a energia associada ao movimento. O peso é a força gravítica, não a massa.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Apenas força elétrica e gravítica; sem resistência do meio nem outras forças | O enunciado fornece campo, massa, carga e $g$, sem mencionar outras interações | Determinar a resultante e estudar a energia. |
| (Y) | Gravidade constante para baixo, perpendicular ao campo | Referencial horizontal/vertical escolhido de acordo com a figura; orientação de $g$ não explicitada no texto | Determinar as componentes e o módulo da resultante. |
| (Z) | Campo uniforme ao longo de AB, conforme enunciado; eletrostático | Campo representado por linhas paralelas e de sentido constante | Usar $E=|\Delta V|/d$ e trabalho conservativo. |
| (T) | Na alínea c), a trajetória horizontal é uma aproximação: despreza-se a gravidade no movimento; ou B representa a posição longitudinal de chegada | O peso é extremamente inferior à força elétrica (ver secção 6) | Compatibilizar a chegada a B com a libertação do protão do repouso. |
| (U) | Modelo clássico, não relativista | A energia obtida é muito pequena à escala relativista do protão | Aplicar a expressão clássica da energia cinética. |

**Limitação:** com gravidade perpendicular não nula e sem força adicional, o protão abandonado do repouso não atinge exatamente o ponto B à mesma altura de A. A resposta de exame é válida no modelo (T). Não se está a assumir que o peso é rigorosamente zero na alínea a).

**Sebenta consultada:** `2_3_aulas_cargas_campos_potencial.pdf`, p. 9, diapositivo 17 (carga num campo uniforme); p. 14, diapositivos 27–28 (energia potencial, conservação e potencial); p. 15, diapositivo 29 (relação entre campo e diferença de potencial). A indicação da página refere-se à página do PDF.

## 3. Fórmulas do formulário e símbolos SI

Todas as expressões físicas de partida abaixo estão na **página 1 do Formulário.pdf**. As restantes relações são deduções algébricas, aplicações da segunda lei de Newton ou geometria.

### F1 — Força elétrica

$$\vec F=q\vec E$$

Justificação: ✅ (2), (4), (6); hipóteses (X), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F$ | Força elétrica | N |
| $q$ | Carga com sinal | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

### F2 — Segunda lei de Newton

$$\sum_i\vec F_i=m\vec a$$

Justificação: ✅ (3), (5), (6), pedido da resultante; (X), (Y). Aplicada à contribuição gravítica, a aceleração que esta força produziria isoladamente é $\vec g$, pelo que se deduz $\vec F_g=m\vec g$. A soma de forças é vetorial; o módulo de duas componentes ortogonais obtém-se por Pitágoras, não por uma soma de módulos.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Força resultante | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração | m/s² |
| $\vec g$ | Aceleração gravítica (na dedução) | m/s² |

### F3 — Campo uniforme e diferença de potencial

Expressão original:

$$|\vec E|=\frac{\Delta V}{d}$$

Aqui o numerador do formulário é entendido como **módulo** da diferença de potencial, conforme p. 15, diapositivo 29 da sebenta. Justificação: ✅ (2), (6), (7); (Z). O potencial diminui no sentido do campo; define-se $V_{AB}=V_A-V_B>0$, enquanto a variação de A para B é $V_B-V_A<0$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec E$ | Campo elétrico | V/m |
| $\Delta V$ | Módulo da diferença de potencial nesta expressão | V |
| $d$ | Distância na direção do campo | m |

### F4 — Energia cinética

$$E_C=\frac12mv^2$$

Justificação: ✅ (1), (3); (U).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_C$ | Energia cinética | J |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade | m/s |

### F5 — Trabalho da força elétrica

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (4), (6), (7); (Z). Não é necessário conhecer a trajetória para o trabalho elétrico entre dois pontos de um campo eletrostático.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho da força elétrica | J |
| $q$ | Carga com sinal | C |
| $V_A,V_B$ | Potenciais nos pontos A e B | V |

### F6 — Energia potencial elétrica

$$E_p=qV$$

Justificação: ✅ (4), (7); (Z). Subtraindo o valor inicial ao final, deduz-se $\Delta E_{p,e}=q(V_B-V_A)=-W_{A\to B}$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga | C |
| $V$ | Potencial elétrico | V |

### F7 — Conservação da energia mecânica

$$\Delta E_C=-\Delta E_P$$

Justificação: ✅ (1), (2), (4), (7); (X), (Z), (T), (U). O índice P representa a energia potencial total das forças conservativas consideradas. No modelo horizontal a contribuição gravítica é nula (ou desprezável quando se usa a aproximação de chegada longitudinal).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\Delta E_C$ | Energia cinética final menos inicial | J |
| $\Delta E_P$ | Energia potencial final menos inicial | J |

### F8 — Trabalho de uma força constante (verificação)

$$W=\vec F\cdot\vec d$$

Justificação: ✅ (2), (4), (6), (7); (X), (Y), (Z). O produto escalar seleciona apenas a componente de força ao longo do deslocamento.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho | J |
| $\vec F$ | Força constante | N |
| $\vec d$ | Vetor deslocamento | m |

## 4. Unidades escolhidas, dados e incógnitas

Todos os dados já estão em SI. Não há conversões necessárias. Usam-se as referências abaixo pela ordem de cálculo, sem arredondamentos intermédios.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v_A$ | m/s | m/s | 0, ✅ (1) |
| $E$ | V/m | V/m | $8,0\times10^4$, ✅ (2) |
| $m$ | kg | kg | $1,67\times10^{-27}$, ✅ (3) |
| $q$ | C | C | $+1,60\times10^{-19}$, ✅ (4) |
| $g$ | m/s² | m/s² | 10, ✅ (5) |
| $d$ | m | m | 0,50, ✅ (7) |
| $\vec F_e$ | N | N | a calcular 🟧 [1] |
| $\vec F_g$ | N | N | a calcular 🟧 [2] |
| $F_R$ | N | N | a calcular 🟧 [3] — resposta a) |
| $V_{AB}$ | V | V | a calcular 🟧 [4] — resposta b) |
| $E_{C,A}$ | J | J | a calcular 🟧 [5] |
| $W_e$ | J | J | a calcular 🟧 [6] |
| $\Delta E_{p,e}$ | J | J | a calcular 🟧 [7] |
| $E_{C,B}$ | J | J | a calcular 🟧 [8] — resposta c) |
| $V_A,V_B$ | V | V | valores individuais indeterminados; só a diferença é necessária |
| $v_B$ | m/s | m/s | não pedido; não necessário |

## 5. Tabelas por objeto e região

### Protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m$ | ✅ (3) | já em SI | $1,67\times10^{-27}\ \mathrm{kg}$ |
| Carga | $q$ | ✅ (4) | já em SI, positiva | $+1,60\times10^{-19}\ \mathrm C$ |
| Velocidade inicial | $v_A$ | ✅ (1) | repouso | $0\ \mathrm{m/s}$ |
| Força elétrica | $\vec F_e$ | ✅ (2), (4), (6) | F1 | a calcular [1] |
| Peso | $\vec F_g$ | ✅ (3), (5) | F2 e (Y) | a calcular [2] |
| Resultante | $F_R$ | [1], [2] | F2 e Pitágoras | a calcular [3] |

### Região entre placas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo elétrico | $\vec E$ | ✅ (2), (6) | direção $+x$ | $8,0\times10^4\vec e_x\ \mathrm{V/m}$ |
| Gravidade | $\vec g$ | ✅ (5), (Y) | direção $-y$ | $-10\vec e_y\ \mathrm{m/s^2}$ |
| Diferença de potencial AB | $V_{AB}$ | ✅ (2), (7) | F3 | a calcular [4] |

### Percurso e energia do protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Deslocamento AB | $\vec d$ | ✅ (7) | direção $+x$ | $0,50\vec e_x\ \mathrm m$ |
| Energia cinética inicial | $E_{C,A}$ | ✅ (1), (3) | F4 | a calcular [5] |
| Trabalho elétrico | $W_e$ | ✅ (4), [4] | F5 | a calcular [6] |
| Variação potencial elétrica | $\Delta E_{p,e}$ | ✅ (4), [4] | F6 | a calcular [7] |
| Energia cinética final | $E_{C,B}$ | [5], [7] | F7 | a calcular [8] |

## 6. Resolução — fórmula, valores, substituição e resultado

### Alínea a) — Módulo da força resultante

#### 🟧 [1] Força elétrica

**Objetivo:** calcular a força que o campo exerce sobre o protão.

**Fórmula original (F1, formulário p. 1):**

$$\vec F=q\vec E$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F=\vec F_e$ | N | N | a calcular [1] |
| $q$ | C | C | $+1,60\times10^{-19}$ ✅ (4) |
| $\vec E$ | N/C | V/m | $8,0\times10^4\vec e_x$ ✅ (2), (6) |

**Substituição e cálculo:**

$$\vec F_e=(+1,60\times10^{-19}\ \mathrm C)(8,0\times10^4\ \mathrm{N/C})\vec e_x$$

$$\vec F_e=12,8\times10^{-15}\vec e_x\ \mathrm N$$

**Resultado [1]:**

$$\boxed{\vec F_e=1,28\times10^{-14}\vec e_x\ \mathrm N}$$

A carga positiva sofre força no mesmo sentido do campo: horizontal, da esquerda para a direita. Segue-se o peso.

#### 🟧 [2] Força gravítica (peso)

**Objetivo:** obter a segunda força que atua sobre o protão.

**Fórmula original (F2, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Para a contribuição isolada da gravidade, $\vec a=\vec g$, logo $\vec F_g=m\vec g$. Não se está a afirmar que a aceleração total é $\vec g$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_g$ | N | N | a calcular [2] |
| $m$ | kg | kg | $1,67\times10^{-27}$ ✅ (3) |
| $\vec a=\vec g$ | m/s² | m/s² | $-10\vec e_y$ ✅ (5), (Y) |

**Substituição e cálculo:**

$$\vec F_g=(1,67\times10^{-27}\ \mathrm{kg})(-10\ \mathrm{m/s^2})\vec e_y$$

**Resultado [2]:**

$$\boxed{\vec F_g=-1,67\times10^{-26}\vec e_y\ \mathrm N}$$

O peso aponta verticalmente para baixo. As duas forças são perpendiculares por (Y); podemos determinar o módulo por Pitágoras.

#### 🟧 [3] Força resultante

**Objetivo:** somar as forças e calcular o módulo pedido.

**Fórmula original (F2, formulário p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Pela definição da soma, $\vec F_R=\vec F_e+\vec F_g$. Por geometria cartesiana, $F_R=\sqrt{F_{R,x}^2+F_{R,y}^2}$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_R$ e $F_R$ | N | N | a calcular [3] |
| $\vec F_e$ | N | N | $1,28\times10^{-14}\vec e_x$, [1] |
| $\vec F_g$ | N | N | $-1,67\times10^{-26}\vec e_y$, [2] |
| $F_{R,x},F_{R,y}$ | N | N | componentes a obter da soma |
| $m$ | kg | kg | ✅ (3); não é necessário dividir pela massa |
| $\vec a$ | m/s² | m/s² | não pedido; membro direito não utilizado |

**Substituição:**

$$\vec F_R=(1,28\times10^{-14}\vec e_x-1,67\times10^{-26}\vec e_y)\ \mathrm N$$

$$F_R=\sqrt{(1,28\times10^{-14}\ \mathrm N)^2+(-1,67\times10^{-26}\ \mathrm N)^2}$$

**Cálculos:**

$$F_R=\sqrt{1,6384\times10^{-28}+2,7889\times10^{-52}}\ \mathrm N\simeq1,28\times10^{-14}\ \mathrm N$$

A razão entre os módulos das forças é $1,67\times10^{-26}/(1,28\times10^{-14})=1,3046875\times10^{-12}$. A força gravítica é cerca de doze ordens de grandeza inferior à elétrica. A resultante aponta quase horizontalmente para a direita, ligeiramente para baixo.

**Resultado [3] — resposta a):**

$$\boxed{F_R\simeq1,3\times10^{-14}\ \mathrm N}$$

**Professor:** $1,3\times10^{-14}\ \mathrm N$. Coincide após arredondamento. Prosseguimos para uma grandeza do campo, a diferença de potencial, que não depende da massa nem da carga do protão.

---

### Alínea b) — Diferença de potencial entre A e B

#### 🟧 [4] Diferença de potencial

**Objetivo:** obter $V_A-V_B$ com o campo uniforme e a distância na direção do campo.

**Fórmula original (F3, formulário p. 1):**

$$|\vec E|=\frac{\Delta V}{d}$$

A sebenta (p. 15, diap. 29) confirma que o numerador é o módulo da diferença. Como B se encontra no sentido do campo, tem potencial inferior ao de A. Assim, $V_{AB}=V_A-V_B=Ed$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $|\vec E|$ | V/m | V/m | $8,0\times10^4$ ✅ (2) |
| $d$ | m | m | 0,50 ✅ (7) |
| $\Delta V=V_{AB}$ | V | V | a calcular [4] |
| $V_A,V_B$ | V | V | individuais indeterminados, diferença suficiente |

**Substituição e cálculo:**

$$V_{AB}=(8,0\times10^4\ \mathrm{V/m})(0,50\ \mathrm m)=4,0\times10^4\ \mathrm V$$

**Resultado [4] — resposta b):**

$$\boxed{V_A-V_B=4,0\times10^4\ \mathrm V=40\ \mathrm{kV}}$$

A **variação** do potencial de A para B é, ao contrário, $V_B-V_A=-4,0\times10^4\ \mathrm V$. O professor apresenta o módulo positivo, que coincide com $V_{AB}$. Esta diferença permitirá obter o trabalho sobre o protão.

---

### Alínea c) — Energia cinética em B

#### 🟧 [5] Energia cinética inicial

**Objetivo:** determinar a energia de movimento no ponto de partida.

**Fórmula original (F4, formulário p. 1):**

$$E_C=\frac12mv^2$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{C,A}$ | J | J | a calcular [5] |
| $m$ | kg | kg | $1,67\times10^{-27}$ ✅ (3) |
| $v_A$ | m/s | m/s | 0 ✅ (1) |

**Substituição e cálculo:**

$$E_{C,A}=\frac12(1,67\times10^{-27}\ \mathrm{kg})(0\ \mathrm{m/s})^2=0\ \mathrm J$$

**Resultado [5]:** $\boxed{E_{C,A}=0\ \mathrm J}$. O protão parte sem energia cinética. Vamos calcular a energia transferida pela força elétrica.

#### 🟧 [6] Trabalho da força elétrica

**Fórmula original (F5, formulário p. 1):**

$$W_{A\to B}=q(V_A-V_B)$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_e$ | J | J | a calcular [6] |
| $q$ | C | C | $+1,60\times10^{-19}$ ✅ (4) |
| $V_A,V_B$ | V | V | individuais indeterminados |
| $V_A-V_B$ | V | V | $+4,0\times10^4$, [4] |

**Substituição e cálculo:**

$$W_e=(1,60\times10^{-19}\ \mathrm C)(4,0\times10^4\ \mathrm V)$$

$$W_e=6,40\times10^{-15}\ \mathrm{C\cdot V}$$

Como $1\ \mathrm{C\cdot V}=1\ \mathrm J$, o **resultado [6]** é

$$\boxed{W_e=+6,4\times10^{-15}\ \mathrm J}$$

O trabalho é positivo porque a força elétrica e o deslocamento apontam no mesmo sentido. Segue-se a variação da energia potencial.

#### 🟧 [7] Variação da energia potencial elétrica

**Fórmula original (F6, formulário p. 1):**

$$E_p=qV$$

Subtraindo a energia inicial da final, $\Delta E_{p,e}=qV_B-qV_A=q(V_B-V_A)$. A p. 14, diapositivo 27 da sebenta confirma que esta variação é o simétrico do trabalho elétrico.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Delta E_{p,e}$ | J | J | a calcular [7] |
| $q$ | C | C | $+1,60\times10^{-19}$ ✅ (4) |
| $V_A,V_B$ | V | V | individuais indeterminados |
| $V_B-V_A$ | V | V | $-4,0\times10^4$, [4] com sinal invertido |

**Substituição e cálculo:**

$$\Delta E_{p,e}=(1,60\times10^{-19}\ \mathrm C)(-4,0\times10^4\ \mathrm V)=-6,4\times10^{-15}\ \mathrm J$$

**Resultado [7]:** $\boxed{\Delta E_{p,e}=-6,4\times10^{-15}\ \mathrm J}$. A energia potencial diminui; a energia cinética aumenta na mesma quantidade, no modelo indicado.

#### 🟧 [8] Energia cinética final

**Fórmula original (F7, formulário p. 1):**

$$\Delta E_C=-\Delta E_P$$

Como $\Delta E_C=E_{C,B}-E_{C,A}$ e, no modelo (T), $\Delta E_P=\Delta E_{p,e}$, deduzimos

$$E_{C,B}=E_{C,A}-\Delta E_{p,e}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{C,B}$ | J | J | a calcular [8] |
| $E_{C,A}$ | J | J | 0, [5] |
| $\Delta E_C$ | J | J | a calcular pela diferença |
| $\Delta E_P$ | J | J | $-6,4\times10^{-15}$, [7], (T) |

**Substituição e cálculo:**

$$E_{C,B}=0\ \mathrm J-(-6,4\times10^{-15}\ \mathrm J)$$

**Resultado [8] — resposta c):**

$$\boxed{E_{C,B}=6,4\times10^{-15}\ \mathrm J}$$

**Professor:** $6,4\times10^{-15}\ \mathrm J$. Coincide no modelo de trajetória horizontal aproximada.

## 7. Verificação e interpretação física

### Verificação independente por produto escalar

**Fórmula original (F8, formulário p. 1):**

$$W=\vec F\cdot\vec d$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W$ | J | J | a verificar [6] |
| $\vec F$ | N | N | $1,28\times10^{-14}\vec e_x$, [1] |
| $\vec d$ | m | m | $0,50\vec e_x$ ✅ (7) |

$$W_e=(1,28\times10^{-14}\ \mathrm N)(0,50\ \mathrm m)(\vec e_x\cdot\vec e_x)=6,4\times10^{-15}\ \mathrm J$$

Coincide com [6]. O produto escalar dos versores iguais é 1.

Para o peso, a mesma fórmula F8 dá:

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_g$ | J | J | a verificar |
| $\vec F_g$ | N | N | $-1,67\times10^{-26}\vec e_y$, [2] |
| $\vec d$ | m | m | $0,50\vec e_x$ ✅ (7) |

$$W_g=(-1,67\times10^{-26}\ \mathrm N)(0,50\ \mathrm m)(\vec e_y\cdot\vec e_x)=0\ \mathrm J$$

Esta igualdade é exata para os dois pontos da figura, porque têm a mesma altura. Não prova que a trajetória livre seja horizontal.

### A subtileza da chegada a B

Pela segunda lei de Newton (F2), a aceleração total é constante e paralela à força resultante. Como o protão parte do repouso, a velocidade e o deslocamento são paralelos a essa aceleração (integração temporal de uma aceleração constante). Assim, a razão das componentes do deslocamento é igual à razão das componentes da força:

$$\frac{\Delta y}{\Delta x}=\frac{F_{R,y}}{F_{R,x}}=-1,3046875\times10^{-12}$$

Quando $\Delta x=0,50\ \mathrm m$, a posição real estará aproximadamente $6,52\times10^{-13}\ \mathrm m$ abaixo do ponto B. Esta é uma dedução do movimento sob força constante, não uma nova fórmula física de partida. O trabalho gravítico nesse deslocamento real, por F8, é cerca de $1,09\times10^{-38}\ \mathrm J$, irrelevante face ao trabalho elétrico [6]. Logo, a resposta da alínea c) é fisicamente uma excelente aproximação para a chegada à abcissa de B. Se se exigir a chegada exata ao ponto B com gravidade presente, sem restrição ou força adicional, tal chegada não ocorre no modelo (X), (Y).

**Unidades:** $\mathrm{C\cdot N/C=N}$; $\mathrm{kg\cdot m/s^2=N}$; $\mathrm{(V/m)\cdot m=V}$; $\mathrm{C\cdot V=J}$; $\mathrm{N\cdot m=J}$. Os sinais da força, da diferença de potencial, do trabalho e da variação de energia estão de acordo com o esquema.

## 8. Resumo para o exame

| Pergunta | Resumo |
|---|---|
| Matéria? | Campo elétrico uniforme, força elétrica e gravítica, potencial e energia. |
| Fórmulas? | $\vec F=q\vec E$ (carga em campo); $\sum_i\vec F_i=m\vec a$ (resultante e peso); $E=\Delta V/d$ (campo uniforme e distância ao longo do campo); $E_C=mv^2/2$ (repouso); $W=q(V_A-V_B)$ e $E_p=qV$ (energia elétrica); $\Delta E_C=-\Delta E_P$ (conservação). Todas na p. 1. |
| Hipóteses? | (X) forças elétrica e gravítica; (Y) gravidade perpendicular; (Z) campo eletrostático uniforme; (T) aproximação de trajetória horizontal; (U) modelo clássico. |
| a) | $F_R\simeq1,3\times10^{-14}\ \mathrm N$, [3]. |
| b) | $V_{AB}=+4,0\times10^4\ \mathrm V$, [4]. |
| c) | $E_{C,B}=6,4\times10^{-15}\ \mathrm J$, [8], sob (T). |
| O que memorizar? | Uma carga positiva sofre força no sentido do campo; uma negativa no sentido oposto. O potencial diminui no sentido do campo. Somar forças vetorialmente. Distinguir $V_A-V_B$ de $V_B-V_A$. O trabalho elétrico positivo corresponde a uma diminuição da energia potencial elétrica. |

**Fontes locais:** `Formulário.pdf`, p. 1; `2_3_aulas_cargas_campos_potencial.pdf`, p. 9 (diap. 17), p. 14 (diap. 27–28), p. 15 (diap. 29).

**Visualização:** manter o PNG na mesma pasta do Markdown; abrir o ficheiro no VS Code e pressionar `Ctrl + Shift + V` (pré-visualização Markdown com suporte de matemática). O JPEG é uma alternativa para abrir diretamente.
