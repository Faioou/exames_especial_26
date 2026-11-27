# Época Normal 2025 — P.1 | Eletrostática

![Esboço visual](Esquema_Normal_2025_P1.png)

> **Objetivo:** calcular o potencial no centro de uma distribuição de quatro cargas, a força resultante sobre uma delas e o trabalho necessário para a deslocar até ao centro. Resolução em SI, com precisão conservada até ao resultado final.

## 1. Fundamentação a partir do enunciado

| Excerto literal do enunciado ou dado da figura | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Q1 = 6 µC» | ✅ (1) $Q_1=+6\,\mu\mathrm C$ | Contribui positivamente para o potencial em P; é a carga sobre a qual calculamos a força e o trabalho. |
| «Q2 = Q3 = 5 µC» | ✅ (2) $Q_2=+5\,\mu\mathrm C$; ✅ (3) $Q_3=+5\,\mu\mathrm C$ | Contribuições iguais para o potencial; as forças sobre Q1 são repulsivas. |
| «Q4 = -6 µC» | ✅ (4) $Q_4=-6\,\mu\mathrm C$ | Potencial negativo; força atrativa sobre Q1. |
| «colocadas à mesma distância de um determinado ponto» | ✅ (5) $r_{1P}=r_{2P}=r_{3P}=r_{4P}=R$ (valor a calcular) | O potencial de cada carga pode ser calculado com o mesmo denominador. |
| «O diâmetro do círculo, aonde se encontram as cargas é de 6 m» | ✅ (6) $D=6\,\mathrm m$ | O raio é metade do diâmetro; permite obter todas as distâncias pela geometria. |
| «Estão todas no mesmo plano» e ângulo reto em P na figura | ✅ (7) $\angle Q_1PQ_2=90^\circ$; Q1 e Q4 opostas; Q2 e Q3 opostas | As cargas estão nos vértices de um quadrado inscrito; as forças são coplanares. |
| «Determine o potencial elétrico no ponto P, devido às 4 cargas» | Incógnita 🟧 [2] $V(P)$, em V | Potencial de carga pontual e soma algébrica. |
| «força elétrica resultante sobre a carga Q1, devido às restantes cargas» | Incógnita 🟧 [7] $\vec F_R$, em N | Lei de Coulomb para cada par e soma vetorial das forças. |
| «trabalho necessário realizar sobre a carga Q1, para a levar do ponto aonde se encontra até ao ponto P» | Incógnitas 🟧 [10] $W_{\mathrm{el}}$, 🟧 [11] $W_{\mathrm{ext}}$, em J | Trabalho eletrostático a partir dos potenciais inicial e final, distinguindo o trabalho exterior e o da força elétrica. |

### Conceitos fundamentais

- **Potencial elétrico:** grandeza escalar, energia potencial por unidade de carga. Pode ser positivo, negativo ou nulo. Somam-se os valores com os seus sinais, sem decomposição vetorial.
- **Força elétrica:** grandeza vetorial; o módulo é não negativo. Cargas do mesmo sinal repelem-se e de sinais contrários atraem-se.
- **Trabalho elétrico:** energia transferida pela força elétrica durante um deslocamento. O campo eletrostático é conservativo; para cargas fontes fixas, o trabalho depende apenas das posições inicial e final.
- **Potencial externo à carga deslocada:** é o potencial gerado pelas outras cargas. Não se inclui a contribuição da própria carga pontual na sua posição.

**Sebenta consultada:** `2_3_aulas_cargas_campos_potencial.pdf`: página 5, diapositivos 9–10 (atração, repulsão e Coulomb); página 7, diapositivo 13 (sobreposição das forças); página 14, diapositivos 27–28 (energia potencial e trabalho); página 15, diapositivo 29 (potencial de carga pontual). As páginas referem-se à numeração do PDF.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Cargas pontuais, meio equivalente ao vácuo | O enunciado apresenta cargas em pontos sem indicar outro meio | Usar a constante de Coulomb do formulário |
| (Y) | Q2, Q3 e Q4 permanecem fixas; Q1 é deslocada apenas em c) | A configuração é prescrita e pede-se o trabalho para deslocar só Q1 | Calcular um campo conservativo de fontes fixas |
| (Z) | Para interpretar «trabalho necessário» como trabalho exterior, $\Delta E_c=0$ e não há outras forças que realizem trabalho | É a hipótese habitual de transporte controlado (por exemplo, quase estático); não é um dado explícito | Determinar univocamente o trabalho exterior; sem esta hipótese apenas o trabalho elétrico é determinado |
| (U) | Origem em P, eixo $+x$ de Q1 para Q4, eixo $+y$ de Q3 para Q2 | Os diâmetros perpendiculares permitem escolher estes eixos ortonormados | Simplificar componentes e indicar inequivocamente os sentidos |

A orientação do referencial (U) é uma escolha matemática, não uma informação nova do enunciado. A força resultante é a mesma independentemente dessa escolha. O meio não é indicado; se a permissividade fosse diferente da do vácuo, os valores numéricos teriam de ser ajustados.

## 3. Fórmulas do formulário, justificação e unidades SI

### F1 — Potencial de uma carga pontual

**Formulário, p. 1:**

$$ V=k\frac{q}{r} $$

Justificação: ✅ (1)–(6) dão cargas pontuais a distâncias definidas e a alínea a) pede o potencial. A relação serve igualmente em c) com (Y). Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial devido a uma carga | V = J/C |
| $k$ | Constante eletrostática | N·m²/C² |
| $q$ | Carga fonte com sinal | C |
| $r$ | Distância da fonte ao ponto de observação | m |

Dedução por sobreposição escalar (sebenta, pp. 14–15): como $E_p=qV$ (formulário, p. 1), a soma das energias de interação de uma carga de prova com as fontes dá a soma dos potenciais, dividindo pela carga de prova não nula. Assim,

$$ V_{\mathrm{total}}=\sum_i k\frac{Q_i}{r_i}. $$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$ — formulário p. 2, (X) |
| $Q_i$ | C | C | ✅ (1)–(4), convertidos na secção 5 |
| $r_i$ | m | m | [1], [3] a calcular; $D$ de ✅ (6) |
| $V_i,V_{\mathrm{total}}$ | V | V | a calcular em [2], [8], [9] |

### F2 — Lei de Coulomb

**Formulário, p. 1 (notação impressa):**

$$ |\vec F|=k\frac{q_1q_2}{r^2}. $$

Como se trata de um módulo, interpretamos o numerador em valor absoluto quando as cargas têm sinais diferentes: $F=k|q_1q_2|/r^2$. Esta correção de notação é indispensável; os sinais determinam a atração ou repulsão, não um módulo negativo (sebenta, p. 5, diapositivos 9–10).

Justificação: a alínea b) pede a força entre cargas pontuais com magnitudes ✅ (1)–(4) e geometria ✅ (6)–(7). Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F=|\vec F|$ | Módulo da força elétrica | N |
| $q_1,q_2$ | Cargas do par em interação | C |
| $r$ | Distância entre as duas cargas | m |
| $k$ | Constante eletrostática | N·m²/C² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | N·m²/C² | N·m²/C² | $8{,}99\times10^9$, formulário p. 2 |
| $q_1$ | C | C | $Q_1$, ✅ (1) |
| $q_2$ | C | C | $Q_2$, $Q_3$ ou $Q_4$, ✅ (2)–(4) |
| $r$ | m | m | [3] a calcular ou $D=6$ m, ✅ (6) |
| $F$ | N | N | [4], [5], [6] a calcular |

### F3 — Sobreposição vetorial das forças

**Formulário, p. 1:**

$$ \sum_i\vec F_i=m\vec a. $$

O membro esquerdo é a força resultante; não é necessário conhecer a massa para somar as forças. Por definição, $\vec F_R=\sum_i\vec F_i$. A sebenta, p. 7, diapositivo 13, confirma especificamente esta soma para forças eletrostáticas.

Justificação: «força elétrica resultante sobre a carga Q1, devido às restantes cargas». Hipóteses (X), (Y), referencial (U).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Força individual | N |
| $m$ | Massa da partícula | kg |
| $\vec a$ | Aceleração | m/s² |
| $\vec F_R$ | Soma vetorial das forças | N |
| $\vec e_x,\vec e_y$ | Versores do referencial | 1 (adimensional) |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{21},\vec F_{31},\vec F_{41}$ | N | N | [4]–[6], a calcular |
| $\vec F_R$ | N | N | [7], a calcular |
| $m,\vec a$ | kg; m/s² | SI | não fornecidos; não necessários para a soma |
| $\vec e_x,\vec e_y$ | 1 | 1 | escolha (U) |

### F4 — Trabalho da força elétrica

**Formulário, p. 1:**

$$ W_{A\to B}=q(V_A-V_B). $$

Justificação: «levar [Q1] do ponto aonde se encontra até ao ponto P». Adaptamos A para a posição inicial de Q1 e B para P. Hipóteses (X), (Y). Os potenciais são gerados exclusivamente pelas outras três cargas.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W_{A\to B}$ | Trabalho da força elétrica | J |
| $q$ | Carga transportada, com sinal | C |
| $V_A,V_B$ | Potenciais inicial e final externos à carga | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | $Q_1$, ✅ (1) |
| $V_A$ | V | V | [8], a calcular |
| $V_B$ | V | V | [9], a calcular |
| $W_{A\to B}$ | J | J | [10], a calcular |

### F5 — Energia potencial e trabalho exterior

**Formulário, p. 1:**

$$ E_p=qV;\qquad \Delta E_c=-\Delta E_p. $$

A segunda igualdade aplica-se quando apenas a força conservativa elétrica realiza trabalho. Com um agente exterior, a sebenta (p. 14, diapositivos 27–28) distingue o trabalho exterior sem alteração da energia cinética. Pela conservação da energia, com (Z), o agente exterior compensa o trabalho elétrico: $W_{\mathrm{ext}}=\Delta E_p=-W_{\mathrm{el}}$. Em geral, se houver trabalho exterior e nenhuma outra contribuição, $W_{\mathrm{ext}}=\Delta E_c+\Delta E_p$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p,\Delta E_p$ | Energia potencial elétrica e sua variação | J |
| $E_c,\Delta E_c$ | Energia cinética e sua variação | J |
| $q$ | Carga deslocada | C |
| $V$ | Potencial externo | V |
| $W_{\mathrm{ext}},W_{\mathrm{el}}$ | Trabalhos exterior e elétrico | J |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $q$ | C | C | $Q_1$, ✅ (1) |
| $V_i,V_f$ | V | V | [8], [9], a calcular |
| $\Delta E_c$ | J | J | $0$ sob (Z); caso geral indeterminado |
| $W_{\mathrm{el}}$ | J | J | [10], a calcular |
| $\Delta E_p,W_{\mathrm{ext}}$ | J | J | [11], a calcular |

## 4. Grandezas e ordem de cálculo

| Referência | Grandeza | Unidade | Estado inicial |
|---|---|---|---|
| 🟧 [1] | $R$ | m | a calcular |
| 🟧 [2] | $V(P)$ devido às quatro cargas | V | a calcular — resposta a) |
| 🟧 [3] | $s=r_{12}=r_{13}$ | m | a calcular |
| 🟧 [4] | $\vec F_{21}$ | N | a calcular |
| 🟧 [5] | $\vec F_{31}$ | N | a calcular |
| 🟧 [6] | $\vec F_{41}$ | N | a calcular |
| 🟧 [7] | $\vec F_R$ e módulo | N | a calcular — resposta b) |
| 🟧 [8] | $V_{\mathrm{rest}}(Q_1)$ | V | a calcular |
| 🟧 [9] | $V_{\mathrm{rest}}(P)$ | V | a calcular |
| 🟧 [10] | $W_{\mathrm{el}}$ | J | a calcular |
| 🟧 [11] | $W_{\mathrm{ext}}$ | J | a calcular — resposta c), sob (Z) |

## 5. Tabelas por objeto e conversões

O prefixo micro significa $10^{-6}$. Não se altera o sinal da carga durante a conversão. As conversões de unidades são operações aritméticas, não fórmulas físicas adicionais.

### Carga Q1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) $+6\,\mu\mathrm C$ | $+6\times10^{-6}$ | $+6\times10^{-6}$ C |
| Posição | $\vec r_1$ | ✅ (5)–(7), (U) | $(-R,0)$ | a calcular [1] |

### Carga Q2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (2) $+5\,\mu\mathrm C$ | $+5\times10^{-6}$ | $+5\times10^{-6}$ C |
| Posição | $\vec r_2$ | ✅ (5)–(7), (U) | $(0,R)$ | a calcular [1] |

### Carga Q3

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_3$ | ✅ (3) $+5\,\mu\mathrm C$ | $+5\times10^{-6}$ | $+5\times10^{-6}$ C |
| Posição | $\vec r_3$ | ✅ (5)–(7), (U) | $(0,-R)$ | a calcular [1] |

### Carga Q4

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_4$ | ✅ (4) $-6\,\mu\mathrm C$ | $-6\times10^{-6}$ | $-6\times10^{-6}$ C |
| Posição | $\vec r_4$ | ✅ (5)–(7), (U) | $(R,0)$ | a calcular [1] |

### Círculo e meio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Diâmetro | $D$ | ✅ (6) 6 m | já em SI | 6 m |
| Raio | $R$ | ✅ (5)–(6) | geometria: metade do diâmetro | a calcular [1] |
| Ângulo central | $\phi$ | ✅ (7) 90° | $90\pi/180$ | $\pi/2$ rad |
| Constante | $k$ | formulário p. 2, (X) | já em SI | $8{,}99\times10^9$ N·m²/C² |

## 6. Resolução

## Alínea a) — Potencial elétrico no ponto P

### 🟧 [1] Calcular o raio do círculo

**Fórmula:** relação geométrica, $R=D/2$, pois um diâmetro contém dois raios.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $D$ | 6, ✅ (6) | m |
| $R$ | a calcular | m |
| $2$ | razão geométrica entre diâmetro e raio | 1 |

**Substituição e cálculo:**

$$ R=\frac{6\,\mathrm m}{2}=3\,\mathrm m. $$

**Resultado [1]:** $\boxed{R=3\,\mathrm m}$. Todas as cargas distam 3 m de P. As coordenadas no referencial (U), em metros, são Q1 $(-3,0)$, Q2 $(0,3)$, Q3 $(0,-3)$, Q4 $(3,0)$ e P $(0,0)$.

**Próximo passo:** aplicar a expressão do potencial às quatro cargas.

### 🟧 [2] Calcular o potencial resultante em P

**Fórmula original (formulário, p. 1):** $V=kq/r$. Pela sobreposição escalar (F1),

$$ V(P)=\frac{kQ_1}{R}+\frac{kQ_2}{R}+\frac{kQ_3}{R}+\frac{kQ_4}{R}. $$

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $Q_2$ | $+5\times10^{-6}$, ✅ (2) | C |
| $Q_3$ | $+5\times10^{-6}$, ✅ (3) | C |
| $Q_4$ | $-6\times10^{-6}$, ✅ (4) | C |
| $R$ | 3, [1] | m |
| $V(P)$ | a calcular | V |

**Substituição:**

$$ V(P)=\frac{8{,}99\times10^9\,\mathrm{N\,m^2/C^2}}{3\,\mathrm m}(6+5+5-6)\times10^{-6}\,\mathrm C. $$

**Cálculo:**

$$ V(P)=\frac{8{,}99\times10^9\times10\times10^{-6}}{3}\,\mathrm V=29966{,}6667\,\mathrm V. $$

As contribuições de Q1 e Q4 são iguais e opostas e anulam-se no potencial; as de Q2 e Q3 são positivas e somam-se. Atenção: isto é uma soma de escalares, não uma conclusão sobre o campo elétrico.

**Resultado [2] — resposta a):**

$$ \boxed{V(P)\approx 3{,}00\times10^4\,\mathrm V=30{,}0\,\mathrm{kV}}. $$

Não há resposta oficial fornecida para comparar.

**Próximo passo:** determinar as distâncias entre Q1 e as outras cargas, que não são todas iguais ao raio.

## Alínea b) — Força resultante sobre Q1

### 🟧 [3] Distâncias de Q1 a Q2 e a Q3

**Fórmula:** teorema de Pitágoras (geometria). Os triângulos Q1–P–Q2 e Q1–P–Q3 são retângulos em P, com dois catetos de comprimento $R$ (✅ (7)). Logo,

$$ s^2=R^2+R^2=2R^2. $$

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $R$ | 3, [1] | m |
| $s=r_{12}=r_{13}$ | a calcular | m |
| $r_{14}=D$ | 6, ✅ (6) | m |

**Substituição e cálculo:**

$$ s=\sqrt{(3\,\mathrm m)^2+(3\,\mathrm m)^2}=\sqrt{18\,\mathrm{m^2}}=3\sqrt2\,\mathrm m. $$

**Resultado [3]:** $\boxed{s=3\sqrt2\,\mathrm m\approx4{,}24264\,\mathrm m}$; $s^2=18\,\mathrm{m^2}$. A distância Q1–Q4 é o diâmetro de 6 m. Conservamos a expressão exata para os cálculos seguintes.

### 🟧 [4] Força exercida por Q2 sobre Q1

**Fórmula original (formulário, p. 1):** $|\vec F|=kq_1q_2/r^2$; em módulo, $F_{21}=k|Q_1Q_2|/s^2$ (F2).

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $Q_2$ | $+5\times10^{-6}$, ✅ (2) | C |
| $s^2$ | 18, [3] | m² |
| $F_{21}$ | a calcular | N |

**Substituição:**

$$ F_{21}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})|(+6\times10^{-6}\,\mathrm C)(+5\times10^{-6}\,\mathrm C)|}{18\,\mathrm{m^2}}. $$

**Cálculo:**

$$ F_{21}=\frac{8{,}99\times30\times10^{-3}}{18}\,\mathrm N=0{,}0149833333\,\mathrm N. $$

**Sentido e componentes:** como ambas as cargas são positivas, Q2 repele Q1. A força aponta de Q2 para Q1 (para a esquerda no desenho). No referencial (U), esse vetor tem componentes negativas em ambos os eixos. O vetor de Q2 para Q1 é $(-R,-R)$; dividindo pelo seu comprimento $R\sqrt2$, obtemos o versor $(-1/\sqrt2,-1/\sqrt2)$.

$$ \vec F_{21}=-\frac{F_{21}}{\sqrt2}\vec e_x-\frac{F_{21}}{\sqrt2}\vec e_y. $$

**Resultado [4]:** $\boxed{\vec F_{21}\approx(-0{,}0105948\vec e_x-0{,}0105948\vec e_y)\,\mathrm N}$. Próximo passo: calcular a força de Q3.

### 🟧 [5] Força exercida por Q3 sobre Q1

**Fórmula original (formulário, p. 1):** $|\vec F|=kq_1q_2/r^2$; aplicando F2, $F_{31}=k|Q_1Q_3|/s^2$.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $Q_3$ | $+5\times10^{-6}$, ✅ (3) | C |
| $s^2$ | 18, [3] | m² |
| $F_{31}$ | a calcular | N |

**Substituição e cálculo:**

$$ F_{31}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})|(6\times10^{-6}\,\mathrm C)(5\times10^{-6}\,\mathrm C)|}{18\,\mathrm{m^2}}=0{,}0149833333\,\mathrm N. $$

É igual ao módulo anterior porque a carga e a distância são iguais. Mas o sentido é diferente: Q3 repele Q1 para cima no desenho. O vetor Q3–Q1, orientado de Q3 para Q1, tem componentes $(-R,+R)$, logo o versor é $(-1/\sqrt2,+1/\sqrt2)$.

$$ \vec F_{31}=-\frac{F_{31}}{\sqrt2}\vec e_x+\frac{F_{31}}{\sqrt2}\vec e_y. $$

**Resultado [5]:** $\boxed{\vec F_{31}\approx(-0{,}0105948\vec e_x+0{,}0105948\vec e_y)\,\mathrm N}$. Próximo passo: força de Q4.

### 🟧 [6] Força exercida por Q4 sobre Q1

**Fórmula original (formulário, p. 1):** $|\vec F|=kq_1q_2/r^2$; em módulo, $F_{41}=k|Q_1Q_4|/D^2$.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $Q_4$ | $-6\times10^{-6}$, ✅ (4) | C |
| $D$ | 6, ✅ (6) | m |
| $F_{41}$ | a calcular | N |

**Substituição e cálculo:**

$$ F_{41}=\frac{(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})|(6\times10^{-6}\,\mathrm C)(-6\times10^{-6}\,\mathrm C)|}{(6\,\mathrm m)^2} $$

$$ F_{41}=\frac{8{,}99\times36\times10^{-3}}{36}\,\mathrm N=8{,}99\times10^{-3}\,\mathrm N. $$

As cargas têm sinais contrários, por isso atraem-se: a força sobre Q1 aponta para Q4, isto é, no sentido $+x$ escolhido.

**Resultado [6]:** $\boxed{\vec F_{41}=+0{,}00899\vec e_x\,\mathrm N}$. Próximo passo: somar as três forças vetorialmente.

### 🟧 [7] Força elétrica resultante

**Fórmula original (formulário, p. 1):** $\sum_i\vec F_i=m\vec a$. Usamos apenas a soma do membro esquerdo (F3), confirmada pela sebenta p. 7, diapositivo 13.

$$ \vec F_R=\vec F_{21}+\vec F_{31}+\vec F_{41}. $$

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $F_{21}$ | 0,0149833333, [4] | N |
| $F_{31}$ | 0,0149833333, [5] | N |
| $F_{41}$ | 0,00899, [6] | N |
| $\vec e_x,\vec e_y$ | versores, (U) | 1 |
| $F_{Rx},F_{Ry},|\vec F_R|$ | a calcular | N |
| $m,\vec a$ | não fornecidos; não utilizados | kg; m/s² |

**Substituição em cada eixo:**

$$ F_{Rx}=\left(-\frac{0{,}0149833333}{\sqrt2}-\frac{0{,}0149833333}{\sqrt2}+0{,}00899\right)\mathrm N $$

$$ F_{Ry}=\left(-\frac{0{,}0149833333}{\sqrt2}+\frac{0{,}0149833333}{\sqrt2}\right)\mathrm N. $$

**Cálculo:**

$$ F_{Rx}=(-0{,}0211896332+0{,}00899)\,\mathrm N=-0{,}0121996332\,\mathrm N $$

$$ F_{Ry}=0\,\mathrm N. $$

O módulo é obtido por Pitágoras: $|\vec F_R|=\sqrt{F_{Rx}^2+F_{Ry}^2}=0{,}0121996332\,\mathrm N$.

**Resultado [7] — resposta b):**

$$ \boxed{\vec F_R\approx-1{,}22\times10^{-2}\vec e_x\,\mathrm N;\quad |\vec F_R|\approx1{,}22\times10^{-2}\,\mathrm N}. $$

Direção: diâmetro Q1–Q4. Sentido: de P para Q1, para fora do círculo (superior esquerdo na figura). O ângulo é $180^\circ$ com o semieixo positivo $x$ escolhido. Se forem usados eixos horizontais e verticais do papel, com as diagonais idealmente a 45°, a mesma força tem componentes aproximadamente $(-8{,}63\vec e_X+8{,}63\vec e_Y)\times10^{-3}\,\mathrm N$.

Não há resposta oficial fornecida para comparar.

**Próximo passo:** determinar os potenciais externos à carga Q1 no início e no fim do deslocamento. Não se reutiliza diretamente [2].

## Alínea c) — Trabalho necessário para levar Q1 até P

### 🟧 [8] Potencial inicial devido às restantes cargas

**Fórmula original (formulário, p. 1):** $V=kq/r$ (F1). Pela sobreposição escalar,

$$ V_i=V_{\mathrm{rest}}(Q_1)=k\left(\frac{Q_2}{s}+\frac{Q_3}{s}+\frac{Q_4}{D}\right). $$

**Por que não incluir Q1?** A carga que se desloca é Q1. Só as outras cargas realizam força elétrica sobre ela. O potencial da própria Q1 na sua posição seria singular no modelo pontual; não representa energia de interação com as restantes cargas.

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_2,Q_3$ | $+5\times10^{-6}$ cada, ✅ (2)–(3) | C |
| $Q_4$ | $-6\times10^{-6}$, ✅ (4) | C |
| $s$ | $3\sqrt2$, [3] | m |
| $D$ | 6, ✅ (6) | m |
| $V_i$ | a calcular | V |

**Substituição:**

$$ V_i=(8{,}99\times10^9\,\mathrm{N\,m^2/C^2})\left(\frac{5\times10^{-6}\,\mathrm C}{3\sqrt2\,\mathrm m}+\frac{5\times10^{-6}\,\mathrm C}{3\sqrt2\,\mathrm m}-\frac{6\times10^{-6}\,\mathrm C}{6\,\mathrm m}\right). $$

**Cálculo:**

$$ V_i=8{,}99\times10^9\left(\frac{10\times10^{-6}}{3\sqrt2}-10^{-6}\right)\mathrm V=12199{,}63321\,\mathrm V. $$

**Resultado [8]:** $\boxed{V_i\approx12199{,}63\,\mathrm V}$. Próximo passo: potencial externo em P.

### 🟧 [9] Potencial final devido às restantes cargas

**Fórmula original (formulário, p. 1):** $V=kq/r$ (F1). Em P, as restantes fontes estão à distância R, [1].

$$ V_f=V_{\mathrm{rest}}(P)=k\frac{Q_2+Q_3+Q_4}{R}. $$

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $k$ | $8{,}99\times10^9$, formulário p. 2 | N·m²/C² |
| $Q_2,Q_3$ | $+5\times10^{-6}$ cada, ✅ (2)–(3) | C |
| $Q_4$ | $-6\times10^{-6}$, ✅ (4) | C |
| $R$ | 3, [1] | m |
| $V_f$ | a calcular | V |

**Substituição e cálculo:**

$$ V_f=\frac{8{,}99\times10^9\,\mathrm{N\,m^2/C^2}}{3\,\mathrm m}(5+5-6)\times10^{-6}\,\mathrm C $$

$$ V_f=\frac{8{,}99\times10^9\times4\times10^{-6}}{3}\,\mathrm V=11986{,}66667\,\mathrm V. $$

**Resultado [9]:** $\boxed{V_f\approx11986{,}67\,\mathrm V}$. É ligeiramente menor do que o potencial inicial. Próximo passo: calcular o trabalho elétrico usando a diferença, sem arredondar prematuramente os dois valores.

### 🟧 [10] Trabalho da força elétrica

**Fórmula original (formulário, p. 1):** $W_{A\to B}=q(V_A-V_B)$ (F4).

$$ W_{\mathrm{el},i\to f}=Q_1(V_i-V_f). $$

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $V_i$ | 12199,63321, [8] | V |
| $V_f$ | 11986,66667, [9] | V |
| $W_{\mathrm{el}}$ | a calcular | J |

**Substituição:**

$$ W_{\mathrm{el}}=(6\times10^{-6}\,\mathrm C)(12199{,}63321-11986{,}66667)\,\mathrm V. $$

**Cálculo:**

$$ W_{\mathrm{el}}=6\times10^{-6}\times212{,}96654\,\mathrm J=0{,}00127779926\,\mathrm J. $$

**Resultado [10]:** $\boxed{W_{\mathrm{el}}\approx+1{,}28\times10^{-3}\,\mathrm J}$.

O sinal positivo indica que, no percurso completo, a força elétrica fornece energia à carga. Isto não significa que a força aponte para P em todos os instantes. Em Q1, a força resultante inicial aponta para fora (alínea b); durante o movimento as forças mudam de módulo e direção. Não podemos usar a força inicial multiplicada pela distância total.

**Próximo passo:** interpretar o trabalho necessário de um agente exterior.

### 🟧 [11] Trabalho necessário de um agente exterior

**Fórmulas de origem (formulário, p. 1):** $E_p=qV$ e $W_{A\to B}=q(V_A-V_B)$. Sob (Z) e com base na sebenta p. 14, diapositivos 27–28, a energia cinética não varia, pelo que $W_{\mathrm{ext}}=\Delta E_p=-W_{\mathrm{el}}$ (dedução F5).

| Símbolo | Valor e origem | Unidade |
|---|---|---|
| $Q_1$ | $+6\times10^{-6}$, ✅ (1) | C |
| $V_i$ | 12199,63321, [8] | V |
| $V_f$ | 11986,66667, [9] | V |
| $\Delta E_c$ | 0, hipótese (Z) | J |
| $W_{\mathrm{el}}$ | $+0{,}00127779926$, [10] | J |
| $\Delta E_p,W_{\mathrm{ext}}$ | a calcular | J |

**Substituição e cálculo:**

$$ \Delta E_p=(6\times10^{-6}\,\mathrm C)(11986{,}66667-12199{,}63321)\,\mathrm V $$

$$ \Delta E_p=-0{,}00127779926\,\mathrm J. $$

$$ W_{\mathrm{ext}}=0\,\mathrm J-0{,}00127779926\,\mathrm J. $$

**Resultado [11] — resposta c):**

$$ \boxed{W_{\mathrm{ext}}\approx-1{,}28\times10^{-3}\,\mathrm J\quad(\Delta E_c=0)}. $$

O agente exterior retira, em termos líquidos, cerca de 1,28 mJ de energia à carga. Se o exercício pretender o trabalho realizado pela força elétrica, a resposta é [10], positiva. Sem indicar a variação de energia cinética, o trabalho exterior não possui um valor único: $W_{\mathrm{ext}}=\Delta E_c-W_{\mathrm{el}}$. A palavra «necessário» não obriga a que o trabalho tenha sinal positivo.

Não há resposta oficial fornecida para comparar.

## 7. Verificação e interpretação física

### Unidades

- Potencial: $(\mathrm{N\,m^2/C^2})\mathrm C/\mathrm m=\mathrm{N\,m/C}=\mathrm V$.
- Coulomb: $(\mathrm{N\,m^2/C^2})\mathrm{C^2}/\mathrm{m^2}=\mathrm N$.
- Trabalho: $\mathrm C\,\mathrm V=\mathrm J$.

### Verificação independente da força pela geometria

As forças [4] e [5] são perpendiculares e têm o mesmo módulo. A sua resultante tem módulo $\sqrt2 F_{21}=0{,}0211896332\,\mathrm N$, sentido de P para Q1 (bissetriz). A força de Q4 tem módulo $0{,}00899\,\mathrm N$ e sentido oposto. Subtraindo os módulos, obtemos $0{,}0121996332\,\mathrm N$, como em [7].

### Verificação do potencial externo e trabalho

A alínea a) inclui Q1, cuja contribuição no centro original é $kQ_1/R=17980\,\mathrm V$. Retirando-a de [2], $29966{,}6667-17980=11986{,}6667\,\mathrm V$, exatamente [9].

Pela fórmula $E_p=qV$ (formulário, p. 1), $E_{p,i}=0{,}07319779926\,\mathrm J$ e $E_{p,f}=0{,}07192\,\mathrm J$. A diferença final menos inicial é negativa e o trabalho elétrico é positivo. Sob (Z), $W_{\mathrm{el}}+W_{\mathrm{ext}}=0$, coerente com a conservação de energia.

O movimento não atravessa nenhuma das três fontes fixas se Q1 seguir o segmento até P. A força elétrica não é uniforme durante o movimento, pelo que a fórmula de trabalho em função dos potenciais é a escolha apropriada. Não confundir a diferença entre os potenciais externo inicial e final com o potencial total calculado na alínea a).

## 8. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| Matéria? | Eletrostática: «potencial elétrico», «força elétrica resultante», «trabalho». |
| Fórmulas? | $V=kq/r$; $|\vec F|=k|q_1q_2|/r^2$; soma vetorial; $W=q(V_i-V_f)$; $E_p=qV$. Formulário p. 1. |
| Hipóteses? | (X) vácuo aproximado e cargas pontuais; (Y) fontes fixas; (Z) $\Delta E_c=0$ apenas para o trabalho exterior; (U) eixos escolhidos nos diâmetros. |
| a) | $V(P)\approx30{,}0\,\mathrm{kV}$. |
| b) | $\vec F_R\approx-1{,}22\times10^{-2}\vec e_x\,\mathrm N$; módulo $1{,}22\times10^{-2}\,\mathrm N$, de P para Q1. |
| c) | $W_{\mathrm{ext}}\approx-1{,}28\times10^{-3}\,\mathrm J$ (sob Z); $W_{\mathrm{el}}\approx+1{,}28\times10^{-3}\,\mathrm J$. |
| O que memorizar? | Potencial soma-se com sinais; força soma-se por componentes; distância entre cargas não é necessariamente o raio; nunca incluir a própria carga no potencial usado para calcular o trabalho sobre ela; distinguir trabalho elétrico e exterior. |

**Referências de estudo:** `Formulário.pdf`, pp. 1–2; `2_3_aulas_cargas_campos_potencial.pdf`, pp. 5, 7, 14–15 (diapositivos 9, 10, 13, 27, 28, 29). Os valores numéricos mantêm dígitos intermédios para evitar erros de arredondamento; o enunciado não fornece solução oficial.
