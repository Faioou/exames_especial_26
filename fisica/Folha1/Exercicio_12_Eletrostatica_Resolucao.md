# Exercício 12 — Eletrostática: potencial, força e trabalho

![Esboço visual](Esquema_Exercicio_12_Eletrostatica.png)

## 1. Fundamentação exclusivamente a partir do enunciado

> Duas cargas pontuais de +5,0 nC estão posicionadas no eixo do x. Uma na origem, e a outra no ponto x = 8,0 cm.
>
> a) Qual o potencial criado por estas cargas num ponto P, posicionado em x = 4,0 cm?
>
> b) Qual a força elétrica a que uma carga de +3,0 nC, está sujeita quando se encontra em x = −6,0 cm?
>
> c) Qual o trabalho realizado sobre a carga +3,0 nC, para a deslocar de x = −6,0 cm até ao ponto P(x = 4,0 cm)?

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Duas cargas pontuais de +5,0 nC» | ✅ (1) $Q_1=Q_2=+5,0\,\mathrm{nC}$ | Cargas pontuais: potencial de cada carga $V=kq/r$ e interação pela lei de Coulomb. Os potenciais somam-se algebricamente; as forças, vetorialmente. |
| «posicionadas no eixo do x. Uma na origem, e a outra no ponto x = 8,0 cm» | ✅ (2) $x_1=0$; ✅ (3) $x_2=8,0\,\mathrm{cm}$ | Distâncias calculadas pela diferença em módulo das coordenadas. Os sentidos das forças são colineares com o eixo. |
| «potencial criado por estas cargas num ponto P, posicionado em x = 4,0 cm» | ✅ (4) $x_P=4,0\,\mathrm{cm}$; incógnita $V_P$ | Aplicar potencial de uma carga pontual e sobreposição escalar. |
| «uma carga de +3,0 nC» | ✅ (5) $q_0=+3,0\,\mathrm{nC}$ | A força depende também da carga de prova; como todas são positivas, há repulsão. |
| «quando se encontra em x = −6,0 cm» | ✅ (6) $x_M=-6,0\,\mathrm{cm}$ | A lei de Coulomb é aplicada separadamente às duas cargas fontes no ponto M. |
| «trabalho realizado sobre a carga ... para a deslocar ... até ao ponto P» | M é o ponto inicial ✅ (6); P é o final ✅ (4); carga ✅ (5) | O trabalho elétrico é $q_0(V_M-V_P)$. Se a pergunta se referir ao trabalho exterior sem alteração de energia cinética, o sinal é contrário. |

**O que temos?** Duas cargas que criam potencial e campo; um ponto P a meio delas; uma terceira carga positiva inicialmente à esquerda de ambas, no ponto M. M é um nome que acrescentamos para simplificar a notação. Na alínea a), não existe carga de prova em P.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meio equivalente ao vácuo/ar; usar a constante de Coulomb do formulário | O meio não é especificado; é a aproximação usual destes exercícios | Potenciais e forças numéricos |
| (Y) | As cargas fontes são fixas e pontuais | O enunciado fornece posições determinadas | Sobreposição e campo eletrostático conservativo |
| (Z) | Potencial de referência nulo no infinito | Convenção da fórmula de potencial de carga pontual | Valores absolutos de potencial |
| (T) | Na alínea c), existe um caminho que não atravessa nenhuma carga fonte | M e P estão em lados opostos de $Q_1$; não é indicado que o percurso seja retilíneo | Trabalho eletrostático finito entre os extremos |
| (U) | Para interpretar o trabalho pedido como trabalho exterior, a energia cinética não varia e não há outros trabalhos | A alínea não indica velocidades nem outros agentes; é uma hipótese adicional, não um dado | Permite igualar o trabalho exterior à variação da energia potencial |

**Limitação:** se se impuser uma trajetória estritamente sobre o eixo x, a carga de prova teria de atravessar $Q_1$ em $x=0$. O modelo de cargas pontuais apresenta aí uma singularidade (distância nula). O desenho mostra um desvio possível, meramente ilustrativo. O trabalho elétrico entre os extremos independe do caminho admissível, pois a força eletrostática é conservativa.

**Sebenta consultada:** `2_3_aulas_cargas_campos_potencial.pdf`: página 5, diapositivos 9–10 (atração/repulsão e lei de Coulomb); página 7, diapositivo 13 (sobreposição de forças); página 14, diapositivos 27–28 (energia potencial, força conservativa e trabalho de agente exterior sem alteração da energia cinética); página 15, diapositivo 29 (potencial de carga pontual).

## 3. Fórmulas do formulário, símbolos e unidades

As expressões físicas usadas provêm do `Formulário.pdf`, página 1. A constante $k=8,99\times10^9\,\mathrm{N\,m^2/C^2}$ provém da página 2. Não se arredonda para $9,0\times10^9$ durante os cálculos principais.

### F1 — Potencial elétrico de uma carga pontual

$$V=k\frac{q}{r}$$

Justificação: ✅ (1) identifica cargas pontuais e ✅ (2), (3), (4), (6) identificam as posições. Hipóteses (X), (Y), (Z). O potencial é escalar: o seu sinal depende da carga fonte, não da direção do vetor posição.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $V$ | Potencial devido a uma carga | V = J/C |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q$ | Carga fonte com sinal | C |
| $r$ | Distância à carga, sempre positiva | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $V$ | V | V | a calcular [3], [9], [10] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q$ | C | C | ✅ (1), converter [1] |
| $r$ | m | m | a calcular [2], [5] |

Para várias cargas, somam-se os potenciais: $V_P=V_{1P}+V_{2P}$ e $V_M=V_{1M}+V_{2M}$. A relação decorre da aditividade da energia de interação e de $E_p=qV$ (formulário p. 1), dividindo a energia total pela mesma carga de prova não nula. Não é uma soma de vetores.

### F2 — Lei de Coulomb

$$|\vec F|=k\frac{q_1q_2}{r^2}$$

Expressão tal como escrita no formulário p. 1; para o módulo em geral toma-se $|q_1q_2|$. Aqui todas as cargas são positivas, pelo que o produto é positivo. Justificação: ✅ (1), (5), (6), (2), (3). Hipóteses (X), (Y). A direção é a reta que une cada par de cargas e o sentido resulta da repulsão (sebenta, p. 5).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\lvert\vec F\rvert$ | Intensidade da força | N |
| $k$ | Constante de Coulomb | N·m²/C² |
| $q_1$ | Carga fonte | C |
| $q_2$ | Carga de prova (aqui $q_0$) | C |
| $r$ | Distância entre cargas | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\lvert\vec F\rvert$ | N | N | a calcular [6], [7] |
| $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$, formulário p. 2 |
| $q_1$ | C | C | ✅ (1), [1] |
| $q_2$ | C | C | ✅ (5), [1] |
| $r$ | m | m | a calcular [5] |

A sobreposição vetorial (sebenta p. 7) é coerente com a soma de forças $\sum_i\vec F_i=m\vec a$ do formulário p. 1. Neste problema, ambas as forças apontam no sentido negativo de x, logo $\vec F_{\rm total}=-(F_1+F_2)\vec e_x$.

### F3 — Trabalho da força elétrica

$$W_{A\to B}=q(V_A-V_B)$$

Justificação: ✅ (5), (6), (4) e pedido de trabalho. Aqui substituímos A por M e B por P. Hipóteses (X), (Y), (T). Não se usa $W=\vec F\cdot\vec d$ com a força inicial, porque a força varia com a posição.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $W$ | Trabalho elétrico | J |
| $q$ | Carga deslocada | C |
| $V_A,V_B$ | Potenciais inicial e final | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $W$ | J | J | a calcular [12] |
| $q$ | C | C | ✅ (5), [1] |
| $V_A=V_M$ | V | V | a calcular [11] |
| $V_B=V_P$ | V | V | a calcular [4] |

### F4 — Energia potencial e trabalho exterior

$$E_p=qV$$

Justificação: pedido de trabalho **sobre** a carga para a deslocar entre dois potenciais ✅ (4), (5), (6). Hipóteses (X), (Y), (T) e, para o trabalho exterior, (U).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_p$ | Energia potencial elétrica | J |
| $q$ | Carga de prova | C |
| $V$ | Potencial das fontes | V |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_p$ | J | J | variação a calcular [13] |
| $q$ | C | C | ✅ (5), [1] |
| $V$ | V | V | inicial [11], final [4] |

Dedução: $\Delta E_p=qV_P-qV_M=-W_{\rm elétrico}$. Pela definição de diferença de potencial da sebenta (p. 14, diapositivo 28), se a energia cinética não mudar e não houver outros trabalhos, $W_{\rm ext}=\Delta E_p$. Sem (U), não há informação suficiente para determinar univocamente o trabalho exterior.

## 4. Tabelas por objeto e conversões

### 🟧 [1] — Converter os dados para SI

Relações de unidades (não são novas fórmulas físicas): $1\,\mathrm{nC}=10^{-9}\,\mathrm C$; $1\,\mathrm{cm}=10^{-2}\,\mathrm m$.

#### Carga fonte 1

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_1$ | ✅ (1) +5,0 nC | $5,0\times10^{-9}$ C | $+5,0\times10^{-9}$ C [1] |
| Posição | $x_1$ | ✅ (2) 0 | $0\times10^{-2}$ m | 0 m [1] |
| Potencial em P | $V_{1P}$ | — | a calcular [3] | a calcular |
| Força em M | $\vec F_1$ | — | a calcular [6] | a calcular |

#### Carga fonte 2

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $Q_2$ | ✅ (1) +5,0 nC | $5,0\times10^{-9}$ C | $+5,0\times10^{-9}$ C [1] |
| Posição | $x_2$ | ✅ (3) 8,0 cm | $8,0\times10^{-2}$ m | 0,080 m [1] |
| Potencial em P | $V_{2P}$ | — | a calcular [3] | a calcular |
| Força em M | $\vec F_2$ | — | a calcular [7] | a calcular |

#### Carga de prova

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q_0$ | ✅ (5) +3,0 nC | $3,0\times10^{-9}$ C | $+3,0\times10^{-9}$ C [1] |
| Posição inicial | $x_M$ | ✅ (6) −6,0 cm | $-6,0\times10^{-2}$ m | −0,060 m [1] |
| Posição final | $x_P$ | ✅ (4) 4,0 cm | $4,0\times10^{-2}$ m | 0,040 m [1] |
| Força inicial | $\vec F$ | — | a calcular [8] | a calcular |
| Trabalho | $W$ | — | a calcular [12], [13] | a calcular |

#### Pontos de observação e conjunto de cargas

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potencial em P | $V_P$ | ✅ (4) | a calcular [4] | a calcular |
| Potencial em M | $V_M$ | ✅ (6) | a calcular [11] | a calcular |
| Constante de Coulomb | $k$ | Formulário p. 2 | já em SI | $8,99\times10^9\,\mathrm{N\,m^2/C^2}$ |

**Próximo passo:** usar as posições convertidas para determinar as distâncias.

## 5. Resolução da alínea a) — Potencial em P

### 🟧 [2] — Distâncias de P às cargas fontes

**Fórmula / relação:**

$$
r_{iP}=|x_P-x_i|
$$

Relação geométrica no eixo x, dados ✅ (2), (3), (4).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{1P},r_{2P}$ | m | m | a calcular |
| $x_P$ | m | m | 0,040 [1] |
| $x_1$ | m | m | 0 [1] |
| $x_2$ | m | m | 0,080 [1] |

**Substituição e cálculo:**

$$
\begin{aligned}r_{1P}&=|0,040-0|\,\mathrm m=0,040\,\mathrm m\\r_{2P}&=|0,040-0,080|\,\mathrm m=0,040\,\mathrm m\end{aligned}
$$

**Resultado [2]:** $r_{1P}=r_{2P}=0,040\,\mathrm m$. P está equidistante das fontes.

**Próximo passo:** Calcular o potencial individual.

### 🟧 [3] — Potenciais individuais em P

**Fórmula / relação:**

$$
V=k\frac{q}{r}
$$

F1, formulário p. 1, ✅ (1), (4), hipóteses (X), (Y), (Z). As cargas e distâncias são iguais.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{1P},V_{2P}$ | V | V | a calcular |
|  $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (formulário p. 2) |
| $Q_i$ | C | C | $+5,0\times10^{-9}$ ✅ (1), [1] |
| $r$ | m | m | 0,040 [2] |

**Substituição e cálculo:**

$$
\begin{aligned}V_{1P}=V_{2P}&=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5,0\times10^{-9}\,\mathrm C)}{0,040\,\mathrm m}\\&=\frac{44,95}{0,040}\,\mathrm V=1123,75\,\mathrm V\end{aligned}
$$

**Resultado [3]:** $V_{1P}=V_{2P}=+1123,75\,\mathrm V$.

**Próximo passo:** Somar os potenciais.

### 🟧 [4] — Potencial resultante em P

**Fórmula / relação:**

$$
V=k\frac{q}{r}\quad\Longrightarrow\quad V_P=V_{1P}+V_{2P}
$$

F1, formulário p. 1 e sobreposição escalar deduzida na secção 3. Hipóteses (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_P$ | V | V | a calcular |
| $V_{1P}$ | V | V | 1123,75 [3] |
| $V_{2P}$ | V | V | 1123,75 [3] |

**Substituição e cálculo:**

$$
V_P=1123,75\,\mathrm V+1123,75\,\mathrm V=2247,50\,\mathrm V
$$

**Resultado [4]:** $V_P=+2247,50\,\mathrm V\simeq 2,25\times10^3\,\mathrm V$.

**Próximo passo:** Guardar este valor sem arredondar para a alínea c).

**Resposta a):** $\boxed{V_P\simeq 2,25\times10^3\,\mathrm V}$. O professor indica $22,5\times10^2\,\mathrm V$, isto é, 2250 V, compatível com o arredondamento e com $k\simeq9,0\times10^9$. Embora os campos se anulem em P por simetria, os potenciais positivos não se anulam.

## 6. Resolução da alínea b) — Força sobre a carga de prova em M

### 🟧 [5] — Distâncias de M às fontes

**Fórmula / relação:**

$$
r_{iM}=|x_M-x_i|
$$

Geometria, ✅ (2), (3), (6).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r_{1M},r_{2M}$ | m | m | a calcular |
| $x_M$ | m | m | −0,060 [1] |
| $x_1$ | m | m | 0 [1] |
| $x_2$ | m | m | 0,080 [1] |

**Substituição e cálculo:**

$$
\begin{aligned}r_{1M}&=|-0,060-0|\,\mathrm m=0,060\,\mathrm m\\r_{2M}&=|-0,060-0,080|\,\mathrm m=0,140\,\mathrm m\end{aligned}
$$

**Resultado [5]:** $r_{1M}=0,060\,\mathrm m$, $r_{2M}=0,140\,\mathrm m$.

**Próximo passo:** Calcular cada força separadamente.

### 🟧 [6] — Força de Q1 sobre a carga de prova

**Fórmula / relação:**

$$
|\vec F|=k\frac{q_1q_2}{r^2}
$$

F2, formulário p. 1, ✅ (1), (5), (6), hipóteses (X), (Y). Ambas as cargas são positivas e a fonte está à direita de M: força repulsiva para a esquerda.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_1$ | N | N | a calcular |
|  $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (formulário p. 2) |
| $Q_i$ | C | C | $+5,0\times10^{-9}$ ✅ (1), [1] |
| $q_0$ | C | C | $+3,0\times10^{-9}$ ✅ (5), [1] |
| $r$ | m | m | 0,060 [5] |

**Substituição e cálculo:**

$$
\begin{aligned}F_1&=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5,0\times10^{-9}\,\mathrm C)(3,0\times10^{-9}\,\mathrm C)}{(0,060\,\mathrm m)^2}\\&=\frac{1,3485\times10^{-7}}{0,0036}\,\mathrm N=3,745833333\times10^{-5}\,\mathrm N\end{aligned}
$$

**Resultado [6]:** $\vec F_1=-3,745833333\times10^{-5}\vec e_x\,\mathrm N$.

**Próximo passo:** Calcular a segunda força.

### 🟧 [7] — Força de Q2 sobre a carga de prova

**Fórmula / relação:**

$$
|\vec F|=k\frac{q_1q_2}{r^2}
$$

F2, formulário p. 1, ✅ (1), (5), (6), hipóteses (X), (Y). Ambas as cargas são positivas e a fonte está à direita de M: força repulsiva para a esquerda.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_2$ | N | N | a calcular |
|  $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (formulário p. 2) |
| $Q_i$ | C | C | $+5,0\times10^{-9}$ ✅ (1), [1] |
| $q_0$ | C | C | $+3,0\times10^{-9}$ ✅ (5), [1] |
| $r$ | m | m | 0,140 [5] |

**Substituição e cálculo:**

$$
\begin{aligned}F_2&=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5,0\times10^{-9}\,\mathrm C)(3,0\times10^{-9}\,\mathrm C)}{(0,140\,\mathrm m)^2}\\&=\frac{1,3485\times10^{-7}}{0,0196}\,\mathrm N=0,6880102041\times10^{-5}\,\mathrm N\end{aligned}
$$

**Resultado [7]:** $\vec F_2=-0,6880102041\times10^{-5}\vec e_x\,\mathrm N$.

**Próximo passo:** Somar vetorialmente as duas forças.

### 🟧 [8] — Força elétrica total

**Fórmula / relação:**

$$
\sum_i\vec F_i=m\vec a\quad\Longrightarrow\quad\vec F_{\rm total}=\vec F_1+\vec F_2
$$

Formulário p. 1 (soma de forças) e sebenta p. 7 (sobreposição). ✅ (1), (5), (6), hipóteses (X), (Y). Não precisamos de massa nem aceleração para somar as forças já calculadas.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_{\rm total}$ | N | N | a calcular |
| $\vec F_1$ | N | N | $-3,745833333\times10^{-5}\vec e_x$ [6] |
| $\vec F_2$ | N | N | $-0,6880102041\times10^{-5}\vec e_x$ [7] |
| $m,\vec a$ | kg; m/s² | — | não fornecidos; não usados na soma |

**Substituição e cálculo:**

$$
\begin{aligned}\vec F_{\rm total}&=(-3,745833333-0,6880102041)\times10^{-5}\vec e_x\,\mathrm N\\&=-4,433843537\times10^{-5}\vec e_x\,\mathrm N\end{aligned}
$$

**Resultado [8]:** $|\vec F_{\rm total}|=4,433843537\times10^{-5}\,\mathrm N$; direção eixo x, sentido negativo.

**Próximo passo:** Calcular o potencial inicial para o trabalho.

**Resposta b):** $\boxed{\vec F\simeq-4,43\times10^{-5}\vec e_x\,\mathrm N}$. O professor apresenta $4,44\times10^{-5}\,\mathrm N$, sentido negativo de x; usando $k=9,0\times10^9$, obtém-se $4,4387755\times10^{-5}\,\mathrm N$, que arredonda para o valor impresso. A diferença é de cerca de 0,11% antes de arredondar.

## 7. Resolução da alínea c) — Trabalho para deslocar a carga de M para P

### 🟧 [9] — Potencial em M devido a Q1

**Fórmula / relação:**

$$
V=k\frac{q}{r}
$$

F1, formulário p. 1, ✅ (1), (6), hipóteses (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{1M}$ | V | V | a calcular |
|  $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (formulário p. 2) |
| $Q_i$ | C | C | $+5,0\times10^{-9}$ ✅ (1), [1] |
| $r$ | m | m | 0,060 [5] |

**Substituição e cálculo:**

$$
V_{1M}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5,0\times10^{-9}\,\mathrm C)}{0,060\,\mathrm m}=749,1666667\,\mathrm V
$$

**Resultado [9]:** $V_{1M}=+749,1666667\,\mathrm V$.

**Próximo passo:** Calcular o outro potencial.

### 🟧 [10] — Potencial em M devido a Q2

**Fórmula / relação:**

$$
V=k\frac{q}{r}
$$

F1, formulário p. 1, ✅ (1), (6), hipóteses (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_{2M}$ | V | V | a calcular |
|  $k$ | N·m²/C² | N·m²/C² | $8,99\times10^9$ (formulário p. 2) |
| $Q_i$ | C | C | $+5,0\times10^{-9}$ ✅ (1), [1] |
| $r$ | m | m | 0,140 [5] |

**Substituição e cálculo:**

$$
V_{2M}=\frac{(8,99\times10^9\,\mathrm{N\,m^2/C^2})(5,0\times10^{-9}\,\mathrm C)}{0,140\,\mathrm m}=321,0714286\,\mathrm V
$$

**Resultado [10]:** $V_{2M}=+321,0714286\,\mathrm V$.

**Próximo passo:** Somar os potenciais em M.

### 🟧 [11] — Potencial resultante em M

**Fórmula / relação:**

$$
V=k\frac{q}{r}\quad\Longrightarrow\quad V_M=V_{1M}+V_{2M}
$$

F1, formulário p. 1, sobreposição escalar; (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V_M$ | V | V | a calcular |
| $V_{1M}$ | V | V | 749,1666667 [9] |
| $V_{2M}$ | V | V | 321,0714286 [10] |

**Substituição e cálculo:**

$$
V_M=749,1666667\,\mathrm V+321,0714286\,\mathrm V=1070,2380953\,\mathrm V
$$

**Resultado [11]:** $V_M=1070,238095\,\mathrm V$.

**Próximo passo:** Determinar o trabalho da força elétrica.

### 🟧 [12] — Trabalho realizado pela força elétrica

**Fórmula / relação:**

$$
W_{A\to B}=q(V_A-V_B)
$$

F3, formulário p. 1, ✅ (4), (5), (6); hipóteses (X), (Y), (T). A é M e B é P.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{\rm elétrico}$ | J | J | a calcular |
| $q_0$ | C | C | $+3,0\times10^{-9}$ ✅ (5), [1] |
| $V_A=V_M$ | V | V | 1070,238095 [11] |
| $V_B=V_P$ | V | V | 2247,50 [4] |

**Substituição e cálculo:**

$$
\begin{aligned}W_{\rm elétrico}&=(3,0\times10^{-9}\,\mathrm C)(1070,238095-2247,50)\,\mathrm V\\&=(3,0\times10^{-9})(-1177,261905)\,\mathrm J\\&=-3,531785714\times10^{-6}\,\mathrm J\end{aligned}
$$

**Resultado [12]:** $W_{\rm elétrico}\simeq-3,53\times10^{-6}\,\mathrm J$. O campo realiza trabalho líquido negativo.

**Próximo passo:** Determinar o trabalho exterior, se for esse o sentido da pergunta.

### 🟧 [13] — Trabalho exterior para deslocar a carga

**Fórmula / relação:**

$$
E_p=qV\quad\Longrightarrow\quad W_{\rm ext}=\Delta E_p=q_0(V_P-V_M)
$$

F4, formulário p. 1 e definição de diferença de potencial na sebenta p. 14, diap. 28. ✅ (4), (5), (6). Hipóteses (X), (Y), (T), **(U)**: sem alteração de energia cinética nem outros trabalhos.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $W_{\rm ext},\Delta E_p$ | J | J | a calcular |
| $q_0$ | C | C | $+3,0\times10^{-9}$ ✅ (5), [1] |
| $V_P$ | V | V | 2247,50 [4] |
| $V_M$ | V | V | 1070,238095 [11] |

**Substituição e cálculo:**

$$
\begin{aligned}W_{\rm ext}&=(3,0\times10^{-9}\,\mathrm C)(2247,50-1070,238095)\,\mathrm V\\&=+3,531785714\times10^{-6}\,\mathrm J\end{aligned}
$$

**Resultado [13]:** $W_{\rm ext}\simeq+3,53\times10^{-6}\,\mathrm J$. O agente exterior fornece energia potencial à carga.

**Próximo passo:** Comparar com a resposta e verificar as hipóteses.

**Resposta c):**

$$\boxed{W_{\rm ext}\simeq+3,5\times10^{-6}\,\mathrm J\quad\text{(sem variação de energia cinética)}}$$

$$\boxed{W_{\rm elétrico}\simeq-3,5\times10^{-6}\,\mathrm J}$$

O professor indica $+3,5\times10^{-6}\,\mathrm J$, o que é compatível com o trabalho exterior, não com o trabalho da força elétrica. A expressão «para a deslocar» permite essa leitura, mas não estabelece explicitamente a condição (U). Se a energia cinética variar, o trabalho exterior não é determinado apenas pelos potenciais. Não se deve mudar arbitrariamente o sinal da expressão do formulário.

## 8. Verificação e interpretação

- **Unidades:** $[kq/r]=\mathrm{N\,m/C}=\mathrm V$; $[kQq/r^2]=\mathrm N$; $[qV]=\mathrm{C\,V}=\mathrm J$.
- **Simetria em P:** as duas fontes positivas e iguais estão à mesma distância. Os campos têm sentidos opostos, portanto o campo em P é nulo, mas o potencial não: é a soma de dois escalares positivos.
- **Sentidos em M:** as duas cargas positivas repelem a carga de prova positiva; ambas as forças apontam para $-x$. A força da fonte mais próxima tem maior módulo. A razão $F_1/F_2=(0,140/0,060)^2\simeq5,44$ confirma que a primeira força é maior que a segunda.
- **Verificação alternativa de b):** do formulário p. 1, $|\vec E|=kq/r^2$ e $\vec F=q\vec E$. Em M, $\vec E=-[8,99\times10^9(5,0\times10^{-9})(1/0,060^2+1/0,140^2)]\vec e_x\,\mathrm{N/C}$. Multiplicando por $+3,0\times10^{-9}\,\mathrm C$, recupera-se $-4,433843537\times10^{-5}\vec e_x\,\mathrm N$.
- **Energia:** $V_P>V_M$ e $q_0>0$ implicam $\Delta E_p>0$. Como $W_{\rm elétrico}=-\Delta E_p$, o trabalho elétrico é negativo. Sob (U), a soma dos trabalhos elétrico e exterior é zero, coerente com energia cinética inalterada.
- **Caminho:** a fórmula de trabalho usa apenas os extremos para caminhos que não cruzam as singularidades. Não aplicar a expressão de força constante ao deslocamento total de 10 cm.

## 9. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «cargas pontuais», «potencial», «força elétrica», «trabalho»: eletrostática. |
| Fórmulas? | Formulário p. 1: potencial $V=kq/r$; Coulomb; $W=q(V_i-V_f)$; $E_p=qV$. |
| Hipóteses? | (X) vácuo/ar; (Y) fontes fixas; (Z) referência no infinito; (T) caminho admissível; (U) energia cinética constante para o trabalho exterior. |
| a) | $V_P\simeq2,25\times10^3\,\mathrm V$ |
| b) | $F\simeq4,43\times10^{-5}\,\mathrm N$, segundo x negativo; $4,44\times10^{-5}\,\mathrm N$ se $k=9,0\times10^9$. |
| c) | Trabalho elétrico $-3,5\times10^{-6}\,\mathrm J$; trabalho exterior $+3,5\times10^{-6}\,\mathrm J$ sob (U). |

**O que memorizar:** potencial é escalar; força é vetor; distância é sempre positiva, coordenada pode ser negativa; cargas do mesmo sinal repelem-se; trabalho da força elétrica é carga vezes potencial inicial menos potencial final. O trabalho exterior não é automaticamente igual ao trabalho elétrico.

**Fontes:** Formulário.pdf, pp. 1–2; 2_3_aulas_cargas_campos_potencial.pdf, pp. 5, 7, 14–15, diapositivos 9–10, 13, 27–29. Paginação física dos PDFs.
