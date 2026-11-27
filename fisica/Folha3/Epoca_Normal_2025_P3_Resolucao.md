![alt text](image-43.png)
![alt text](image-42.png)

*Esquema original. Vista transversal do solenoide: o campo sai da folha. As setas não estão à escala; a trajetória é ilustrativa. As referências [n] correspondem à ordem de cálculo. A versão JPEG é uma alternativa de visualização.*

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «partícula negativa ($q=-2,5\cdot e$)» | ✅ (1) $q=-2,5e$; carga em C; $e$ é a carga elementar positiva | A força magnética depende da carga e o sentido do produto vetorial inverte-se por $q<0$. |
| «num solenóide» | Geometria do gerador de campo | Justifica escolher a fórmula específica do solenoide. |
| «comprimento, l = 60 cm» | ✅ (2) $l=60\,\mathrm{cm}$ | Permite determinar o número de espiras por unidade de comprimento. |
| «possui 840 espiras» | ✅ (3) $N=840$ (contagem, adimensional) | Juntamente com o comprimento, determina $n$. |
| «corrente com intensidade, i = 22 A» | ✅ (4) $i=22\,\mathrm A$ | A corrente gera o campo magnético $B$. |
| «fica sujeita à gravidade» | A gravidade atua além da força magnética | A resultante é a soma vetorial das duas forças; é necessário conhecer ou escolher a direção da gravidade. |
| «lançada no solenóide com uma velocidade, v = 6450 m/s» | ✅ (5) $v_0=6450\,\mathrm{m/s}$, módulo inicial | Permite calcular a intensidade inicial da força magnética, se conhecida a orientação de $\vec v$ em relação a $\vec B$. |
| «possuir o dobro da massa do protão ($m_p=1,673\times10^{-27}$ kg)» | ✅ (6) $m=2m_p$, $m_p=1,673\times10^{-27}\,\mathrm{kg}$ | Determina a massa necessária para a gravidade, aceleração e raio. |
| «como se mostra na figura, de perfil»; símbolo $\odot\ B$ | ✅ (7) Campo segundo $+z$, saindo da folha; força magnética representada no plano $xy$ | Orienta o produto vetorial. A representação de uma trajetória transversal sugere movimento no plano $xy$. |
| «$\theta=25^\circ$, como mostra a figura» | ✅ (8) $\theta=25^\circ$ entre $\vec F_m$ e o semieixo $-x$; força para cima e esquerda | Permite decompor a força magnética em componentes para a alínea b) e projetar a gravidade na direção normal para c). |
| «A magnitude da resultante das forças, $F_R$» | 🟧 [7] $F_R=?$ | Soma vetorial da força magnética e da gravidade. |
| «A magnitude da aceleração, a» | 🟧 [9] $a=?$ | Segunda lei de Newton aplicada à resultante no ponto da figura. |
| «Qual o raio da trajetória no mesmo instante» | 🟧 [11] $R=?$ | A componente normal da força resultante, e não necessariamente o seu módulo total, determina o raio de curvatura local. |

### Constantes do formulário (não são dados numéricos do enunciado)

| Ref. | Constante | Valor e unidade | Origem |
|---|---|---|---|
| C1 | Carga elementar $e$ | $1,60217653\times10^{-19}\,\mathrm C$ | `Formulário.pdf`, p. 2 |
| C2 | Permeabilidade magnética do vácuo $\mu_0$ | $4\pi\times10^{-7}\,\mathrm{N/A^2}$ | `Formulário.pdf`, p. 2 |
| C3 | Módulo da aceleração gravítica $g$ | $9,81\,\mathrm{m/s^2}$ | `Formulário.pdf`, p. 2 |

**Distinção essencial:** $\theta=25^\circ$ não é o ângulo entre a velocidade e o campo magnético. É o ângulo da força magnética com o semieixo negativo de $x$. O ângulo entre $\vec v$ e $\vec B$ será designado por $\alpha$ e vale $90^\circ$ no modelo transversal adotado.

### Fundamentação nas sebentas

- `aula_6_7.pdf`, p. 1, diapositivos 4–5: o campo magnético é uma grandeza vetorial.
- `aula_6_7.pdf`, p. 2, diapositivos 6–7: força magnética sobre uma carga em movimento, módulo do produto vetorial, regra da mão direita e método do determinante. Diapositivo 8: a força magnética não tem componente na direção da velocidade e, isoladamente, não altera o seu módulo.
- `aula_6_7.pdf`, p. 5, diapositivo 19: campo magnético no solenoide e interpretação de $n=N/l$.
- `1_aula inicial.pdf`, p. 5, diapositivo 9: distinção entre grandezas escalares e vetoriais; p. 9, diapositivo 18: notação científica.

As expressões físicas de partida abaixo pertencem exclusivamente ao `Formulário.pdf`. As restantes relações são deduções algébricas, definições geométricas ou projeções vetoriais.

## 2. Hipóteses implícitas e limitações

| Ref. | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Solenoide ideal, de núcleo equivalente ao vácuo/ar; campo uniforme no interior, efeitos de extremidade desprezados | A geometria e os dados fornecidos permitem aplicar o modelo do diapositivo 19; não há diâmetro nem permeabilidade de um núcleo | Calcular $B=\mu_0ni$. Não é possível calcular a correção de um solenoide finito. |
| (Y) | Movimento transversal no plano $xy$, perpendicular ao campo $+z$ | Figura de perfil com trajetória e força nesse plano; não é indicada componente axial da velocidade | Usar $\alpha=90^\circ$ na força magnética. |
| (Z) | Eixo $y$ positivo para cima, gravidade para baixo ($\vec g=-g\vec e_y$), campo gravítico uniforme | Eixos apresentados na figura e orientação vertical habitual; módulo $g$ retirado do formulário | Calcular a força gravítica e a sua projeção. |
| (W) | Não há força elétrica nem outras forças relevantes sobre a partícula | Apenas são referidos campo magnético e gravidade; a fonte de corrente alimenta o solenoide | Aplicar a segunda lei de Newton a estas duas forças. |
| (V) | Para os resultados numéricos de b) e c), aproximar a velocidade local por $v_0$ | A gravidade é extremamente pequena em comparação com a força magnética; esta última, isoladamente, não modifica a rapidez | Obter uma aproximação numérica; a rapidez local exata não é fornecida. A aproximação será quantificada na verificação. |
| (U) | Movimento clássico; raio em c) interpretado como raio de curvatura instantâneo | A pergunta diz «no mesmo instante»; a gravidade pode produzir componente tangencial | Aplicar a expressão centrípeta à componente normal, sem impor uma circunferência exata a toda a trajetória. |

**Dados não especificados:** orientação inicial da velocidade no plano $xy$ (logo, ângulo inicial da força magnética com $-x$), posição de lançamento, altura percorrida, rapidez exata no ponto da alínea b) e dimensões transversais do solenoide. Por isso, a resultante inicial exata não é única; a solução numérica de a) será uma aproximação rigorosamente delimitada. Para b) e c), serão apresentadas expressões condicionadas à velocidade local e o resultado aproximado.

## 3. Fórmulas do formulário, símbolos e unidades

### 3.1. Campo magnético de um solenoide

**Original — Formulário.pdf, p. 1:**

$$B=\mu_0 n I$$

Justificação: «solenóide», ✅ (2), (3), (4); hipóteses (X) e (Y) para o uso posterior. Usamos $i$ como símbolo da corrente do enunciado; corresponde a $I$ no formulário. Pela definição de densidade linear de espiras (diapositivo 19), $n=N/l$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Módulo do campo magnético | T |
| $\mu_0$ | Permeabilidade do vácuo | N/A² |
| $n$ | Densidade linear de espiras | m⁻¹ |
| $I$ ou $i$ | Corrente no solenoide | A |
| $N$ | Número de espiras | 1 |
| $l$ | Comprimento | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $B$ | T | T | 🟧 [4] A calcular |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$ (C2) |
| $n$ | m⁻¹ | m⁻¹ | 🟧 [3] A calcular |
| $I$ | A | A | 22 ✅ (4) |
| $N$ | 1 | 1 | 840 ✅ (3) |
| $l$ | m | m | 60 cm ✅ (2), a converter |

### 3.2. Força magnética sobre uma partícula carregada

**Original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Justificação: ✅ (1), (5), (7), presença de campo magnético; (X), (Y). O módulo deduz-se da definição matemática de produto vetorial:

$$F_m=\lvert q\rvertvB\sin\alpha$$

O diapositivo 7 da sebenta confirma esta interpretação. $\alpha$ é o ângulo entre $\vec v$ e $\vec B$, não $\theta$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |
| $\alpha$ | Ângulo entre velocidade e campo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_m$ | N | N | 🟧 [5] A calcular |
| $q$ | C | C | 🟧 [1] A calcular de ✅ (1) e C1 |
| $v$ | m/s | m/s | 6450 inicialmente ✅ (5); localmente (V) |
| $B$ | T | T | 🟧 [4] A calcular |
| $\alpha$ | rad | ° | $90^\circ$ pela geometria e (Y) |

### 3.3. Segunda lei de Newton, gravidade e força resultante

**Original — Formulário.pdf, p. 1:**

$$\sum_i\vec F_i=m\vec a$$

Justificação: «fica sujeita à gravidade», «resultante das forças», «magnitude da aceleração» e ✅ (6), (8). Hipóteses (Z), (W), (V). Aplicando a segunda lei à gravidade isoladamente, deduz-se $\vec F_g=m\vec g$. A soma das forças na experiência é $\vec F_R=\vec F_m+\vec F_g$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Força individual | N |
| $\vec F_R$ | Soma vetorial das forças | N |
| $m$ | Massa da partícula | kg |
| $\vec a$ | Aceleração total | m/s² |
| $\vec g$ | Aceleração gravítica | m/s² |
| $\vec F_g$ | Força gravítica | N |
| $i$ | Índice das forças (não é a corrente nesta fórmula) | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [5] A calcular |
| $\vec F_g$ | N | N | 🟧 [6] A calcular |
| $\vec F_R$ | N | N | 🟧 [7], [8] A calcular, em dois instantes |
| $m$ | kg | kg | 🟧 [2] A calcular de ✅ (6) |
| $\vec a$ | m/s² | m/s² | 🟧 [9] A calcular |
| $\vec g$ | m/s² | m/s² | $-9,81\vec e_y$ (C3), (Z) |
| $i$ | 1 | 1 | Magnética e gravítica (W) |

### 3.4. Força centrípeta (componente normal da resultante)

**Original — Formulário.pdf, p. 1:**

$$F_c=m\frac{v^2}{R}$$

Justificação: «raio da trajetória no mesmo instante», ✅ (5), (6), (8), hipóteses (Y), (V), (U). A força centrípeta não é uma terceira força física. É a componente da resultante perpendicular à velocidade, dirigida para o centro local de curvatura. Neste exercício escreveremos $F_c=\lvert F_n\rvert$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da componente normal da resultante | N |
| $m$ | Massa | kg |
| $v$ | Rapidez instantânea | m/s |
| $R$ | Raio de curvatura | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_c$ | N | N | 🟧 [10] A calcular por projeção |
| $m$ | kg | kg | 🟧 [2] A calcular |
| $v$ | m/s | m/s | Rapidez local; aproximadamente 6450 ✅ (5), (V) |
| $R$ | m | m | 🟧 [11] A calcular |

## 4. Organização por objeto e região

### 4.1. Partícula negativa

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q$ | $-2,5e$ ✅ (1), C1 | Multiplicar por $e$ | 🟧 [1] A calcular |
| Massa | $m$ | $2m_p$ ✅ (6) | Multiplicar por 2 | 🟧 [2] A calcular |
| Rapidez inicial | $v_0$ | 6450 m/s ✅ (5) | Já no SI | 6450 m/s |
| Força magnética | $F_m$ | 🟧 [5] | Produto vetorial | A calcular |
| Força gravítica | $F_g$ | 🟧 [6] | $m g$ | A calcular |

### 4.2. Solenoide

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento | $l$ | 60 cm ✅ (2) | $60\times10^{-2}$ m | 0,60 m |
| Espiras | $N$ | 840 ✅ (3) | Contagem | 840 |
| Corrente | $I$ | 22 A ✅ (4) | Já no SI | 22 A |
| Densidade linear | $n$ | 🟧 [3] | $N/l$ | A calcular |
| Campo magnético | $B$ | 🟧 [4] | $\mu_0nI$ | A calcular |

### 4.3. Região e trajetória

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo velocidade–campo | $\alpha$ | (Y), ✅ (7) | Plano $xy$ perpendicular a $z$ | $90^\circ$ |
| Ângulo força–semieixo negativo | $\theta$ | ✅ (8) | Leitura da figura | $25^\circ$ |
| Aceleração gravítica | $\vec g$ | C3, (Z) | Orientar para $-y$ | $-9,81\vec e_y$ m/s² |
| Resultante inicial | $F_R$ | 🟧 [7] | Soma vetorial | A calcular |
| Resultante local | $F_R(25^\circ)$ | 🟧 [8] | Soma vetorial | A calcular |
| Aceleração local | $a$ | 🟧 [9] | $F_R/m$ | A calcular |
| Componente normal | $F_n$ | 🟧 [10] | Projeção vetorial | A calcular |
| Raio | $R$ | 🟧 [11] | $mv^2/\lvert F_n\rvert$ | A calcular |

## 5. Resolução sequencial

# Alínea a) — Magnitude da resultante das forças

### 🟧 [1] Determinar a carga em coulomb

**Objetivo:** obter a carga com o seu sinal para usar na força magnética.

**Relação:** $q=-2,5e$ (diretamente do enunciado, não uma nova lei física).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $q$ | C | A calcular [1] |
| $e$ | C | $1,60217653\times10^{-19}$, C1, formulário p. 2 |
| $-2,5$ | 1 | ✅ (1) |

**Substituição e cálculo:**

$$q=-2,5(1,60217653\times10^{-19}\,\mathrm C)$$

$$\boxed{q=-4,005441325\times10^{-19}\,\mathrm C}\quad[1]$$

O módulo é $\lvert q\rvert=4,005441325\times10^{-19}\,\mathrm C$. O sinal negativo inverte o sentido do produto vetorial. Este valor será utilizado em [5].

### 🟧 [2] Determinar a massa

**Relação do enunciado:** $m=2m_p$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $m$ | kg | A calcular [2] |
| $m_p$ | kg | $1,673\times10^{-27}$ ✅ (6) |
| 2 | 1 | «dobro» ✅ (6) |

$$m=2(1,673\times10^{-27}\,\mathrm{kg})$$

$$\boxed{m=3,346\times10^{-27}\,\mathrm{kg}}\quad[2]$$

A massa é usada em [6], [9] e [11].

### 🟧 [3] Determinar a densidade linear de espiras

**Definição geométrica:** $n=N/l$, confirmada em `aula_6_7.pdf`, p. 5, diapositivo 19 (inserida na fórmula do solenoide).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $n$ | m⁻¹ | A calcular [3] |
| $N$ | 1 | 840 ✅ (3) |
| $l$ | m | 60 cm ✅ (2), converter por $1\,\mathrm{cm}=10^{-2}\,\mathrm m$ |

**Conversão e substituição:**

$$l=60\times10^{-2}\,\mathrm m=0,60\,\mathrm m$$

$$n=\frac{840}{0,60\,\mathrm m}$$

$$\boxed{n=1400\,\mathrm{m^{-1}}}\quad[3]$$

Há 1400 espiras por metro de comprimento. Este valor entra em [4].

### 🟧 [4] Calcular o campo magnético no interior do solenoide

**Fórmula original (Formulário.pdf, p. 1):**

$$B=\mu_0 n I$$

Justificação: ✅ (2)–(4), hipótese (X).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $B$ | T | A calcular [4] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, C2 |
| $n$ | m⁻¹ | 1400 [3] |
| $I$ | A | 22 ✅ (4) |

**Substituição e cálculo:**

$$B=(4\pi\times10^{-7}\,\mathrm{N/A^2})(1400\,\mathrm{m^{-1}})(22\,\mathrm A)$$

$$B=4\pi\times30800\times10^{-7}\,\mathrm T=0,03870442149\,\mathrm T$$

$$\boxed{B\approx3,87\times10^{-2}\,\mathrm T}\quad[4]$$

A figura dá o sentido: $\odot$ significa que o vetor sai da folha, segundo $+z$.

$$\vec B=0,03870442149\vec e_z\,\mathrm T$$

Usaremos o valor não arredondado em [5].

### 🟧 [5] Calcular a força magnética inicial

**Fórmula original (Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B$$

Da definição de módulo de produto vetorial:

$$F_m=\lvert q\rvertvB\sin\alpha$$

✅ (1), (5), (7); (X), (Y). Pela figura, o campo é perpendicular ao plano de movimento, logo $\alpha=90^\circ$ e $\sin90^\circ=1$. O ângulo de 25° não entra nesta conta.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_m$ | N | A calcular [5] |
| $\lvert q\rvert$ | C | $4,005441325\times10^{-19}$ [1] |
| $v$ | m/s | 6450 ✅ (5) |
| $B$ | T | 0,038704421492… [4] |
| $\alpha$ | ° | 90°, (Y), ✅ (7) |

**Substituição:**

$$F_m=(4,005441325\times10^{-19}\,\mathrm C)(6450\,\mathrm{m/s})(0,038704421492\ldots\,\mathrm T)\times 1$$

**Cálculos:**

$$F_m\approx9,999324660\times10^{-17}\,\mathrm N$$

$$\boxed{F_m\approx1,00\times10^{-16}\,\mathrm N}\quad[5]$$

Este valor representa apenas a intensidade da força magnética no lançamento. A direção instantânea dependerá da direção da velocidade. No ponto da figura, a força aponta para cima e para a esquerda; o produto vetorial para uma carga negativa será verificado na alínea b).

### 🟧 [6] Calcular a força gravítica

**Fórmula original (Formulário.pdf, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Aplicando a segunda lei à gravidade isoladamente, a aceleração que ela produziria é $\vec g$; portanto $\vec F_g=m\vec g$. Hipóteses (Z), (W).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_g$ | N | A calcular [6] |
| $m$ | kg | $3,346\times10^{-27}$ [2] |
| $\vec g$ | m/s² | $-9,81\vec e_y$ (C3), (Z) |

**Substituição e cálculo:**

$$\vec F_g=(3,346\times10^{-27}\,\mathrm{kg})(-9,81\vec e_y\,\mathrm{m/s^2})$$

$$\boxed{\vec F_g=-3,282426\times10^{-26}\vec e_y\,\mathrm N}\quad[6]$$

Designamos o módulo por $G=\lvert\vec F_g\rvert=3,282426\times10^{-26}\,\mathrm N$ (não confundir este $G$ com a constante de gravitação universal, que não é usada). A força gravítica aponta para baixo e será adicionada vetorialmente em [7].

### 🟧 [7] Determinar a magnitude da resultante inicial

**Fórmula original (Formulário.pdf, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

O lado esquerdo define a resultante: $\vec F_R=\vec F_m+\vec F_g$. Não podemos somar automaticamente os módulos: as direções podem ser diferentes. Seja $\theta_0$ o ângulo orientado da força magnética inicial, parametrizada por $-\cos\theta_0\vec e_x+\sin\theta_0\vec e_y$. A decomposição é uma relação trigonométrica, não uma nova lei física.

$$\vec F_R=-F_m\cos\theta_0\vec e_x+(F_m\sin\theta_0-G)\vec e_y$$

Pelo teorema de Pitágoras, e usando $\cos^2\theta_0+\sin^2\theta_0=1$:

$$F_R=\sqrt{F_m^2+G^2-2F_mG\sin\theta_0}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_R$ | N | A calcular [7] |
| $F_m$ | N | $9,999324660\times10^{-17}$ [5] |
| $G$ | N | $3,282426\times10^{-26}$ [6] |
| $\theta_0$ | ° | Não fornecido para o instante de lançamento |

**Substituição:**

$$F_R=\sqrt{(9,999324660\times10^{-17}\,\mathrm N)^2+(3,282426\times10^{-26}\,\mathrm N)^2-2(9,999324660\times10^{-17}\,\mathrm N)(3,282426\times10^{-26}\,\mathrm N)\sin\theta_0}$$

Sem o ângulo inicial, não existe um único valor exato. Contudo, pela desigualdade triangular dos vetores:

$$F_m-G\leq F_R\leq F_m+G$$

$$9,9993246569\times10^{-17}\,\mathrm N\lesssim F_R\lesssim9,9993246635\times10^{-17}\,\mathrm N$$

A comparação dos módulos mostra:

$$\frac{G}{F_m}=\frac{3,282426\times10^{-26}\,\mathrm N}{9,999324660\times10^{-17}\,\mathrm N}\approx3,28\times10^{-10}$$

Assim, independentemente do ângulo inicial, a diferença relativa entre a resultante e a força magnética não ultrapassa aproximadamente $3,28\times10^{-10}$. É legítimo arredondar a resultante à mesma ordem de grandeza da força magnética, sem afirmar que a gravidade é exatamente nula.

**Resposta final da alínea a):**

$$\boxed{F_R\approx1,00\times10^{-16}\,\mathrm N}\quad[7]$$

O valor exato depende do ângulo inicial não fornecido. Se o professor interpretar a figura como referente também à alínea a), pode usar o valor de [8], que coincide à precisão dos dados. Não foram fornecidas respostas oficiais para comparação.

# Alínea b) — Magnitude da aceleração para $\theta=25^\circ$

### 🟧 [8] Determinar a força resultante no ponto da figura

**Fórmulas originais (Formulário.pdf, p. 1):**

$$\vec F_m=q\vec v\times\vec B,\qquad \sum_i\vec F_i=m\vec a$$

Pela figura ✅ (8), a força magnética aponta para cima e esquerda. A projeção no eixo $x$ é negativa e a projeção no eixo $y$ é positiva:

$$F_{mx}=-F_m\cos25^\circ,\qquad F_{my}=F_m\sin25^\circ$$

A gravidade aponta segundo $-y$, pelo que:

$$\vec F_R=-F_m\cos25^\circ\vec e_x+(F_m\sin25^\circ-G)\vec e_y$$

Como a rapidez local $v_b$ não é fornecida, a força magnética local em rigor é $M_b=\lvert q\rvertv_bB$. Na aplicação numérica adotamos (V), $v_b\approx v_0$, logo $M_b\approx F_m$ de [5].

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_R(25^\circ)$ | N | A calcular [8] |
| $M_b$ | N | Aproximadamente $9,999324660\times10^{-17}$ [5], (V) |
| $F_{mx}, F_{my}$ | N | A calcular, componentes de $M_b$ |
| $G$ | N | $3,282426\times10^{-26}$ [6] |
| $\theta$ | ° | 25 ✅ (8) |

**Substituição e cálculos (sem arredondamento intermédio significativo):**

$$F_{Rx}=-(9,999324660\times10^{-17}\,\mathrm N)\cos25^\circ\approx-9,062465805\times10^{-17}\,\mathrm N$$

$$F_{Ry}=(9,999324660\times10^{-17}\,\mathrm N)\sin25^\circ-3,282426\times10^{-26}\,\mathrm N$$

$$F_{Ry}\approx4,225897203\times10^{-17}\,\mathrm N$$

O módulo de um vetor em duas dimensões é a raiz quadrada da soma dos quadrados das componentes (Pitágoras):

$$F_R=\sqrt{F_{Rx}^2+F_{Ry}^2}$$

$$F_R\approx\sqrt{(-9,062465805\times10^{-17}\,\mathrm N)^2+(4,225897203\times10^{-17}\,\mathrm N)^2}$$

$$\boxed{F_R(25^\circ)\approx9,999324659\times10^{-17}\,\mathrm N}\quad[8]$$

O sentido da força resultante é aproximadamente o mesmo da magnética, embora a sua componente $y$ seja reduzida pela gravidade.

**Confirmação da direção da velocidade:** no referencial destro, $\vec e_x\times\vec e_z=-\vec e_y$ e $\vec e_y\times\vec e_z=\vec e_x$. Para $q=-\lvert q\rvert$ e $\vec B=B\vec e_z$,

$$\vec F_m=\lvert q\rvertB(-v_y\vec e_x+v_x\vec e_y)$$

Assim, uma força para cima e esquerda exige $v_x>0$ e $v_y>0$. O versor tangente é $\vec t=\sin\theta\vec e_x+\cos\theta\vec e_y$. O versor normal orientado como a força magnética é $\vec n=-\cos\theta\vec e_x+\sin\theta\vec e_y$. São perpendiculares, como exige o produto vetorial. O símbolo $\vec n$ aqui é um versor geométrico, não a densidade de espiras $n$.

### 🟧 [9] Calcular a aceleração total

**Fórmula original (Formulário.pdf, p. 1):**

$$\sum_i\vec F_i=m\vec a$$

Isolando a aceleração e tomando módulos:

$$\vec a=\frac{\vec F_R}{m},\qquad a=\frac{F_R}{m}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $a$ | m/s² | A calcular [9] |
| $F_R$ | N | $9,999324659\times10^{-17}$ [8], (V) |
| $m$ | kg | $3,346\times10^{-27}$ [2] |

**Substituição e cálculos:**

$$a=\frac{9,999324659\times10^{-17}\,\mathrm N}{3,346\times10^{-27}\,\mathrm{kg}}$$

$$a=\frac{9,999324659}{3,346}\times10^{-17-(-27)}\,\mathrm{m/s^2}$$

$$a\approx2,988441321\times10^{10}\,\mathrm{m/s^2}$$

**Resposta final da alínea b):**

$$\boxed{a\approx2,99\times10^{10}\,\mathrm{m/s^2}}\quad[9]$$

A expressão condicionada à rapidez local exata é:

$$a(v_b)=\frac{\sqrt{(\lvert q\rvertv_bB)^2+G^2-2\lvert q\rvertv_bBG\sin25^\circ}}{m}$$

O módulo da aceleração não é a mesma coisa que a componente centrípeta. A próxima alínea requer a componente normal. Não há resposta oficial fornecida para comparação.

# Alínea c) — Raio da trajetória no mesmo instante

### 🟧 [10] Determinar a componente normal da força resultante

**Fórmulas originais (Formulário.pdf, p. 1):**

$$\sum_i\vec F_i=m\vec a,\qquad F_c=m\frac{v^2}{R}$$

A força magnética já é perpendicular à velocidade. A força gravítica, porém, não é necessariamente perpendicular. O raio depende apenas da força que altera a direção da velocidade; uma componente tangencial altera a rapidez.

A projeção escalar (geometria vetorial) sobre o versor normal definido em [8] é:

$$\vec n=-\cos25^\circ\vec e_x+\sin25^\circ\vec e_y$$

$$F_n=\vec F_R\cdot\vec n=(M_b\vec n-G\vec e_y)\cdot\vec n$$

Como $\vec n\cdot\vec n=1$ e $\vec e_y\cdot\vec n=\sin25^\circ$:

$$F_n=M_b-G\sin25^\circ$$

A gravidade reduz ligeiramente a componente centrípeta neste ponto, pois a sua projeção na normal aponta em sentido oposto ao da força magnética. A componente tangencial é $F_t=\vec F_R\cdot\vec t=-G\cos25^\circ$ e não é exatamente nula. Por isso, não se pode igualar rigorosamente $F_R$ a $F_c$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_n$ | N | A calcular [10] |
| $M_b$ | N | Aproximadamente $9,999324660\times10^{-17}$ [5], (V) |
| $G$ | N | $3,282426\times10^{-26}$ [6] |
| $\theta$ | ° | 25 ✅ (8) |
| $\vec n,\vec t$ | 1 | Versores normal e tangente, [8] |
| $F_t$ | N | Projeção tangencial, não entra no cálculo de $R$ |

**Substituição e cálculo:**

$$F_n=(9,999324660\times10^{-17}\,\mathrm N)-(3,282426\times10^{-26}\,\mathrm N)\sin25^\circ$$

$$\boxed{F_n\approx9,999324659\times10^{-17}\,\mathrm N}\quad[10]$$

O resultado é positivo: a normal escolhida corresponde à direção do centro de curvatura. Portanto $F_c=\lvert F_n\rvert$.

### 🟧 [11] Calcular o raio de curvatura

**Fórmula original (Formulário.pdf, p. 1):**

$$F_c=m\frac{v^2}{R}$$

Isolando a incógnita:

$$F_cR=mv^2\quad\Longrightarrow\quad R=\frac{mv^2}{F_c}$$

Com a componente normal de [10], temos a expressão geral local:

$$R(v_b)=\frac{mv_b^2}{\left|\lvert q\rvertv_bB-G\sin25^\circ\right|}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R$ | m | A calcular [11] |
| $m$ | kg | $3,346\times10^{-27}$ [2] |
| $v$ | m/s | Aproximadamente 6450 ✅ (5), hipótese (V) |
| $F_c=\lvert F_n\rvert$ | N | $9,999324659\times10^{-17}$ [10] |

**Substituição:**

$$R\approx\frac{(3,346\times10^{-27}\,\mathrm{kg})(6450\,\mathrm{m/s})^2}{9,999324659\times10^{-17}\,\mathrm N}$$

**Cálculo:**

$$6450^2=41602500$$

$$R\approx\frac{1,39201965\times10^{-19}\,\mathrm{kg\,m^2/s^2}}{9,999324659\times10^{-17}\,\mathrm N}$$

$$R\approx1,392113665\times10^{-3}\,\mathrm m$$

$$1\,\mathrm m=10^3\,\mathrm{mm}\quad\Longrightarrow\quad R\approx1,3921\,\mathrm{mm}$$

**Resposta final da alínea c):**

$$\boxed{R\approx1,39\times10^{-3}\,\mathrm m\;\;(1,39\,\mathrm{mm})}\quad[11]$$

O raio é o da trajetória da partícula, não o raio físico da cavidade do solenoide, que não é fornecido. Não há resposta oficial para comparação.

## 6. Verificação e interpretação física

### 6.1. Unidades e sinais

| Grandeza | Verificação dimensional | Conclusão |
|---|---|---|
| $n$ | $1/\mathrm m$ | m⁻¹ |
| $B$ | $(\mathrm{N/A^2})(1/\mathrm m)\mathrm A$ | N/(A·m) = T |
| $F_m$ | $\mathrm C\cdot\mathrm{m/s}\cdot\mathrm T$ | N, pois C/s = A |
| $F_g$ | $\mathrm{kg}\cdot\mathrm{m/s^2}$ | N |
| $a$ | $\mathrm N/\mathrm{kg}$ | m/s² |
| $R$ | $(\mathrm{kg\,m^2/s^2})/\mathrm N$ | m |

O campo magnético sai da folha ($+z$). A carga é negativa, pelo que o sentido de $\vec v\times\vec B$ é invertido. A força magnética no ponto representado aponta para cima e esquerda, compatível com velocidade tangente para cima e direita. A gravidade aponta para baixo, reduzindo a projeção vertical da resultante e a sua componente normal neste ponto.

### 6.2. Confirmação independente do raio no limite de gravidade desprezável

Igualando apenas no modelo magnético a força magnética ao módulo da força centrípeta (as duas fórmulas estão no formulário, p. 1):

$$\lvert q\rvertvB=m\frac{v^2}{R}$$

Como $v\ne0$:

$$R=\frac{mv}{\lvert q\rvertB}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R$ | m | A confirmar [11] |
| $m$ | kg | $3,346\times10^{-27}$ [2] |
| $v$ | m/s | 6450 ✅ (5), (V) |
| $\lvert q\rvert$ | C | $4,005441325\times10^{-19}$ [1] |
| $B$ | T | $0,038704421492\ldots$ [4] |

$$R\approx\frac{(3,346\times10^{-27})(6450)}{(4,005441325\times10^{-19})(0,038704421492\ldots)}\,\mathrm m=1,392113665\times10^{-3}\,\mathrm m$$

Coincide com [11] à precisão utilizada. Esta dedução não é uma fórmula adicional a memorizar.

### 6.3. Até que ponto é legítimo usar a rapidez inicial em b) e c)?

A sebenta (p. 2, diapositivo 8) afirma que a força magnética isolada não altera a rapidez. Aqui existe também gravidade, pelo que essa afirmação, por si só, não prova que a rapidez total seja constante.

Pode quantificar-se a aproximação sem introduzir uma nova lei física. Das duas fórmulas originais do formulário (p. 1), $\sum_i\vec F_i=m\vec a$ e $\vec F_m=q\vec v\times\vec B$, resulta:

$$m\vec a=q\vec v\times\vec B+m\vec g$$

No modelo uniforme (X), (Y), (Z), introduzimos por conveniência um vetor constante $\vec u_*=u_*\vec e_x$ que satisfaça $q\vec u_*\times\vec B+m\vec g=\vec 0$. Com $q<0$, $\vec B=B\vec e_z$ e $\vec g=-g\vec e_y$, a condição dá $\lvert q\rvertBu_*=mg=G$. Logo $u_*=G/(\lvert q\rvertB)$. Esta velocidade auxiliar é apenas uma dedução de compensação vetorial.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $u_*$ | m/s | A estimar para verificar (V) |
| $G$ | N | $3,282426\times10^{-26}$ [6] |
| $\lvert q\rvert$ | C | $4,005441325\times10^{-19}$ [1] |
| $B$ | T | $0,038704421492\ldots$ [4] |

$$u_*=\frac{3,282426\times10^{-26}\,\mathrm N}{(4,005441325\times10^{-19}\,\mathrm C)(0,038704421492\ldots\,\mathrm T)}\approx2,12\times10^{-6}\,\mathrm{m/s}$$

Definindo $\vec w=\vec v-\vec u_*$, a equação fica $m\vec a=q\vec w\times\vec B$. Como $\vec u_*$ é constante, a aceleração de $\vec w$ é a mesma de $\vec v$. A força do lado direito é perpendicular a $\vec w$; pelo mesmo argumento geométrico do diapositivo 8, $|\vec w|$ é constante. Pela desigualdade triangular, a diferença entre a rapidez inicial e a rapidez num instante posterior é no máximo $2u_*$:

$$|v_b-v_0|\le 2u_*\approx4,24\times10^{-6}\,\mathrm{m/s}$$

Face a 6450 m/s, a diferença relativa é inferior a $7\times10^{-10}$. Portanto, no modelo uniforme adotado, a hipótese (V) é numericamente muito segura. Sem conhecer a orientação inicial e a fase do movimento, não é possível obter a rapidez local exata. Esta verificação é complementar e não é necessária para resolver o exercício em exame à precisão habitual.

### 6.4. Coerência com o modelo e a figura

- A força gravítica foi considerada em todas as alíneas, não arbitrariamente eliminada. Em b) e c) foram usadas as projeções corretas.
- O movimento não é rigorosamente circular uniforme com gravidade. O raio de c) é local; a curva desenhada é apenas ilustrativa.
- O solenoide ideal é uma hipótese: o enunciado não fornece a geometria necessária a uma correção de extremidade.
- O modelo clássico é coerente com a rapidez inicial (6450 m/s é muito inferior à constante $c=3,0\times10^8\,\mathrm{m/s}$ do formulário, p. 2).
- Mantivemos os valores intermédios com precisão suficiente. Os resultados podem ser apresentados a dois algarismos significativos: $1,0\times10^{-16}$ N, $3,0\times10^{10}$ m/s² e $1,4\times10^{-3}$ m.

## 7. Resumo para o exame

| Pergunta | Como reconhecer pelo enunciado | Fórmula do formulário ou dedução |
|---|---|---|
| Matéria? | «solenóide», «partícula negativa», «gravidade», «raio» | Campo magnético, força magnética, segunda lei de Newton, movimento curvilíneo |
| Campo magnético? | Comprimento, espiras, corrente | $B=\mu_0nI$, com $n=N/l$ (definição) |
| Força sobre a carga? | Carga em movimento num campo $B$ | $\vec F_m=q\vec v\times\vec B$ |
| Resultante com gravidade? | «fica sujeita à gravidade» | $\sum_i\vec F_i=m\vec a$, deduzindo $\vec F_g=m\vec g$ |
| Aceleração? | «magnitude da aceleração» | $a=F_R/m$ (deduzida) |
| Raio? | «raio da trajetória no mesmo instante» | $F_c=mv^2/R$; projetar primeiro a resultante na normal |

### Respostas por alínea

| Alínea | Resultado | Observação |
|---|---|---|
| a) [7] | $F_R\approx1,00\times10^{-16}\,\mathrm N$ | Ângulo inicial não especificado; aproximação com erro delimitado |
| b) [9] | $a\approx2,99\times10^{10}\,\mathrm{m/s^2}$ | Para $\theta=25^\circ$, usando a rapidez inicial como aproximação verificada |
| c) [11] | $R\approx1,39\times10^{-3}\,\mathrm m$ | Raio de curvatura, calculado a partir da componente normal |

**Hipóteses a recordar:** solenoide ideal (X), movimento transversal (Y), gravidade para baixo (Z), só duas forças (W), rapidez local aproximada pela inicial (V) e raio de curvatura clássico (U).

**O que memorizar:**

- Distinguir $N$ (número de espiras) de $n$ (espiras por metro) e converter centímetros para metros.
- A força magnética tem módulo $\lvert q\rvertvB\sin\alpha$; uma carga negativa inverte o sentido do produto vetorial. Não confundir $\alpha$ com o ângulo de 25° da figura.
- Somar forças como vetores, nunca somar módulos sem verificar as direções.
- Na segunda lei de Newton, o módulo total da força determina o módulo total da aceleração. Na fórmula centrípeta, apenas entra a componente perpendicular à velocidade.
- Não afirmar que uma força é nula só por ser muito menor do que outra; demonstrar o erro da aproximação.

### Consulta e pré-visualização no VS Code

Fontes do projeto: `Formulário.pdf` (pp. 1–2), `aula_6_7.pdf` (pp. 1, 2 e 5), `1_aula inicial.pdf` (pp. 5 e 9). Não há soluções oficiais anexadas a este enunciado. Não foram utilizadas fontes externas.

Extraia o ZIP, mantenha o Markdown e `Esquema_Normal_2025_P3.png` na mesma pasta e abra o Markdown no VS Code. Pressione `Ctrl + Shift + V`. A imagem JPEG incluída pode ser aberta diretamente caso haja um problema no visualizador. As equações usam delimitadores `$...$` e `$$...$$`.
