![alt text](image-29.png)
![alt text](image-28.png)

*Figura 1 — Esquema original, sem escala. A seta azul contínua representa a orientação convencional compatível com a resposta do professor; a seta tracejada representa outra orientação admissível pelo enunciado. O eixo $+z$ sai do plano $xy$ na representação.*

**Matéria:** Temática 3 — Campos magnéticos e força magnética (aulas 6 e 7 de Física Aplicada).

**Objetivo:** aprender a calcular a intensidade de uma força magnética, determinar a sua orientação tendo em conta o sinal da carga e obter a aceleração pela segunda lei de Newton.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Num aparelho de televisão, um eletrão desloca-se no tubo de raios catódicos em direção ao ecrã, segundo o eixo dos xx» | ✅ (1) Partícula com carga negativa; velocidade ao longo do eixo $x$. O sinal do eixo é escolhido em (X). | Há uma carga em movimento; em presença de campo magnético aplica-se a força magnética sobre uma partícula, não a força sobre um fio. |
| «com velocidade de 8,0×10⁶ m/s» | ✅ (2) $v=8,0\times10^6\,\mathrm{m/s}$ | É fornecido o módulo da velocidade que intervém no produto vetorial. |
| «sob ação de um campo magnético de 0,025 T» | ✅ (3) $B=0,025\,\mathrm T$ | Conhecemos o módulo do campo que atua na carga. |
| «O campo magnético faz um ângulo de 60° com o eixo dos xx, no plano xy.» | ✅ (4) Ângulo de $60^\circ$; $\vec B$ pertence ao plano $xy$. | Permite determinar o módulo do produto vetorial e a direção perpendicular ao plano. O lado do eixo $x$ não é especificado. |
| «mₑ = 9,1×10⁻³¹ kg» | ✅ (5) $m_e=9,1\times10^{-31}\,\mathrm{kg}$ | Conhecemos a massa necessária para aplicar a segunda lei de Newton. |
| «qₑ = 1.6×10⁻¹⁹ C» | ✅ (6) $\lvert q_e\rvert=1,6\times10^{-19}\,\mathrm C$. O valor positivo fornecido é o módulo da carga elementar. | Para o eletrão, a carga algébrica é negativa. O módulo determina a intensidade da força e o sinal determina a sua orientação. |
| «a) Calcule a intensidade da força magnética que atua no eletrão.» | 🟧 [1] $F_m=\lvert\vec F_m\rvert=?$ | Calcular o módulo da força magnética. |
| «b) Indique a direção e o sentido da força magnética.» | 🟧 [2] $\vec F_m$: direção e sentido = ? | Analisar o produto vetorial e o sinal negativo da carga. |
| «c) Determine o módulo da aceleração» | 🟧 [3] $a=\lvert\vec a\rvert=?$ | Aplicar a segunda lei de Newton à força resultante. |

### 1.2. Conceitos novos — o que distingue as grandezas?

- **Campo magnético** $\vec B$: grandeza vetorial que caracteriza o campo no ponto onde está o eletrão. Mede-se em tesla (T).
- **Força magnética** $\vec F_m$: força que atua numa partícula carregada em movimento devido ao campo magnético. Mede-se em newton (N).
- **Aceleração** $\vec a$: variação da velocidade por unidade de tempo. Pode existir mesmo que o módulo da velocidade seja constante, porque a sua direção pode mudar.
- **Intensidade ou módulo**: número não negativo. **Direção**: eixo ou reta segundo a qual atua o vetor. **Sentido**: uma das duas orientações nessa direção.

A sebenta `aula_6_7.pdf`, p. 2 (diapositivos 6–8), apresenta a força magnética, a regra da mão direita, o produto vetorial e a alteração da trajetória sem alteração da energia cinética. A definição de grandeza vetorial está em `1_aula inicial.pdf`, p. 5 (diapositivo 9).

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano destro; $+x$ aponta para o ecrã. | O eixo do movimento é dado, mas o sentido positivo do referencial não é desenhado. | Escrever $\vec v=v\hat e_x$ e definir $\hat e_x\times\hat e_y=\hat e_z$. |
| (Y) | Para a solução principal, $\vec B$ está a $+60^\circ$ de $+x$, com componente $B_y$ positiva. | É uma orientação possível e corresponde à solução indicada pelo professor. O enunciado, isoladamente, não a impõe. | Obter o sentido $-z$ na alínea b). A alternativa $B_y<0$ será analisada. |
| (Z) | No instante considerado, a força magnética é a única força relevante; desprezam-se outras forças. | O enunciado apenas especifica a ação de um campo magnético; não fornece um campo elétrico nem outras interações. | Identificar $\sum_i\vec F_i=\vec F_m$ na alínea c). Se existirem outras forças relevantes, a aceleração total não fica determinada. |

**Atenção:** a uniformidade espacial do campo não é necessária para determinar a força e a aceleração no instante em que se conhecem $\vec v$ e $\vec B$. Não se assume que a força permaneça constante ao longo de toda a trajetória.

O sinal negativo da carga **não é uma hipótese**: é uma propriedade física do eletrão identificado em ✅ (1). O valor positivo em ✅ (6) representa o módulo da sua carga. Utilizamos os valores aproximados do enunciado, em vez de os substituir pelas constantes mais precisas da p. 2 do formulário.

## 3. Fórmulas originais do formulário, fundamentação e unidades SI

### 3.1. Fórmula F1 — Força magnética sobre uma partícula

**Expressão original — `Formulário.pdf`, p. 1:**

$$
\boxed{\vec F_m=q\vec v\times\vec B}
$$

**Justificação pelo enunciado:** ✅ (1), (2), (3), (4) e (6) descrevem uma partícula carregada que se desloca com velocidade conhecida num campo magnético conhecido. O símbolo $\times$ representa um produto vetorial.

**Hipóteses:** nenhuma hipótese adicional para a intensidade; (X) e (Y) para exprimir a orientação na solução principal da alínea b).

Da definição matemática do módulo do produto vetorial, obtemos:

$$
|\vec v\times\vec B|=vB\sin\theta
$$

Como o módulo de um vetor multiplicado por um escalar $q$ é multiplicado por $|q|$:

$$
\boxed{F_m=|q|vB\sin\theta}
$$

Esta não é uma fórmula física nova: é a forma escalar da expressão original do formulário. Está também apresentada explicitamente na sebenta `aula_6_7.pdf`, p. 2, diapositivo 7.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ / $F_m$ | Vetor força magnética / respetivo módulo | N |
| $q$ / $\lvert q\rvert$ | Carga algébrica / módulo da carga | C |
| $\vec v$ / $v$ | Vetor velocidade / respetivo módulo | m/s |
| $\vec B$ / $B$ | Vetor campo magnético / respetivo módulo | T |
| $\theta$ | Ângulo entre os vetores velocidade e campo | rad |
| $\sin\theta$ | Fator trigonométrico | Adimensional |

### 3.2. Fórmula F2 — Segunda lei de Newton

**Expressão original — `Formulário.pdf`, p. 1:**

$$
\boxed{\sum_i\vec F_i=m\vec a}
$$

**Justificação pelo enunciado:** pede-se o módulo da aceleração na alínea c), conhece-se a massa ✅ (5) e será calculada a força magnética [1].

**Hipótese necessária:** (Z). Na ausência de outras forças relevantes, a força resultante é a força magnética. Por isso:

$$
\vec F_m=m\vec a\quad\Longrightarrow\quad \vec a=\frac{\vec F_m}{m}
$$

Como a massa é positiva, ao tomar os módulos:

$$
\boxed{a=\frac{F_m}{m}}
$$

Esta expressão é uma dedução algébrica da segunda lei de Newton, não uma fórmula independente.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada à partícula | N |
| $\sum_i\vec F_i$ | Soma vetorial das forças (resultante) | N |
| $i$ | Índice das forças | Adimensional |
| $m$ | Massa da partícula | kg |
| $\vec a$ / $a$ | Vetor aceleração / respetivo módulo | m/s² |
| $\vec F_m$ / $F_m$ | Vetor força magnética / respetivo módulo | N |

## 4. Unidades escolhidas e ordem das incógnitas

### 4.1. Aplicação da fórmula F1

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [2] A calcular após [1] |
| $F_m$ | N | N | 🟧 [1] A calcular |
| $q$ | C | C | $-1,6\times10^{-19}$, ✅ (1), (6) |
| $\lvert q\rvert$ | C | C | $1,6\times10^{-19}$, ✅ (6) |
| $\vec v$ | m/s | m/s | $8,0\times10^6\hat e_x$, ✅ (1), (2), (X) |
| $v$ | m/s | m/s | $8,0\times10^6$, ✅ (2) |
| $\vec B$ | T | T | No plano $xy$; módulo dado; orientação (Y) para o caso principal |
| $B$ | T | T | 0,025, ✅ (3) |
| $\theta$ | rad | ° | 60°, ✅ (4), (X), (Y); a alternativa tem o mesmo ângulo não orientado |
| $\sin\theta$ | — | — | $\sin60^\circ$, a avaliar em [1] |

### 4.2. Aplicação da fórmula F2

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_i$ | N | N | Força magnética apenas, (Z) |
| $\sum_i\vec F_i$ | N | N | $\vec F_m$, a calcular em [2], (Z) |
| $i$ | — | — | Índice das forças; uma força relevante |
| $m$ | kg | kg | $9,1\times10^{-31}$, ✅ (5) |
| $\vec F_m$ / $F_m$ | N | N | A calcular em [2] / [1] |
| $\vec a$ / $a$ | m/s² | m/s² | 🟧 [3] A calcular |

**Sequência de cálculo:**

1. 🟧 [1] Intensidade $F_m$ — resposta da alínea a).
2. 🟧 [2] Orientação de $\vec F_m$ — resposta da alínea b).
3. 🟧 [3] Módulo da aceleração $a$ — resposta da alínea c).

## 5. Tabelas por objeto e região — organização dos dados

### 5.1. Eletrão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m_e$ | ✅ (5) | Já em kg | $9,1\times10^{-31}\,\mathrm{kg}$ |
| Módulo da carga | $\lvert q_e\rvert$ | ✅ (6) | Já em C | $1,6\times10^{-19}\,\mathrm C$ |
| Carga algébrica | $q_e$ | ✅ (1), (6) | Colocar o sinal negativo do eletrão | $-1,6\times10^{-19}\,\mathrm C$ |
| Módulo da velocidade | $v$ | ✅ (2) | Já em m/s | $8,0\times10^6\,\mathrm{m/s}$ |
| Vetor velocidade | $\vec v$ | ✅ (1), (2), (X) | Orientar no eixo escolhido | $8,0\times10^6\hat e_x\,\mathrm{m/s}$ |
| Intensidade da força | $F_m$ | 🟧 [1] | F1 | A calcular |
| Orientação da força | $\vec F_m$ | 🟧 [2] | Produto vetorial | A calcular |
| Módulo da aceleração | $a$ | 🟧 [3] | F2 | A calcular |

### 5.2. Região magnética do tubo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Intensidade do campo magnético | $B$ | ✅ (3) | Já em T | $0,025\,\mathrm T=2,5\times10^{-2}\,\mathrm T$ |
| Ângulo | $\theta$ | ✅ (4), (X) | $60\times\pi/180$ | $\pi/3\,\mathrm{rad}$ (ou 60°) |
| Plano do campo | — | ✅ (4) | Leitura do enunciado | Plano $xy$; $B_z=0$ |
| Orientação do campo | $\vec B$ | (Y) | Escolha explícita de quadrante | $+60^\circ$ na solução principal; alternativa a $-60^\circ$ |

Não há conversões obrigatórias de massa, carga, velocidade ou campo: estão todos em unidades SI. Se a calculadora estiver em modo DEG, usa-se 60°; se estiver em modo RAD, usa-se $\pi/3$. Nunca introduzir 60 no modo RAD.

---

## 6. Resolução — fórmula primeiro em cada conta

### Alínea a) — Intensidade da força magnética

#### 🟧 [1] Calcular o módulo da força magnética

**1. Objetivo:** determinar o tamanho da força magnética que atua no eletrão, sem ainda escolher o seu sentido.

**2. Fórmula original — `Formulário.pdf`, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

Aplicando a definição do módulo do produto vetorial (F1):

$$
F_m=|q|vB\sin\theta
$$

Justificação: ✅ (1), (2), (3), (4), (6). A escolha (X) fixa o eixo da velocidade; o seno do ângulo tem o mesmo módulo para ambas as orientações do campo descritas no esquema.

**3. Valores e origem:**

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\vec F_m$ | A calcular (N) | 🟧 [2], a seguir |
| $F_m$ | A calcular (N) | 🟧 [1] |
| $q$ | $-1,6\times10^{-19}\,\mathrm C$ | ✅ (1), (6) |
| $\lvert q\rvert$ | $1,6\times10^{-19}\,\mathrm C$ | ✅ (6) |
| $\vec v$ | $8,0\times10^6\hat e_x\,\mathrm{m/s}$ | ✅ (1), (2), (X) |
| $v$ | $8,0\times10^6\,\mathrm{m/s}$ | ✅ (2) |
| $\vec B$ | Plano $xy$, módulo conhecido | ✅ (3), (4) |
| $B$ | $2,5\times10^{-2}\,\mathrm T$ | ✅ (3) |
| $\theta$ | $60^\circ=\pi/3\,\mathrm{rad}$ | ✅ (4), (X) |
| $\sin\theta$ | $\sin60^\circ$ (adimensional) | Geometria; a avaliar |

**4. Substituição:**

$$
F_m=(1,6\times10^{-19}\,\mathrm C)(8,0\times10^6\,\mathrm{m/s})(2,5\times10^{-2}\,\mathrm T)\sin60^\circ
$$

**5. Cálculos:**

Pela trigonometria:

$$
\sin60^\circ=\frac{\sqrt3}{2}\approx0,8660254
$$

Agrupamos os coeficientes e as potências de dez:

$$
F_m=(1,6\times8,0\times2,5)\times10^{-19+6-2}\times\frac{\sqrt3}{2}\,\mathrm N
$$

$$
F_m=32\times10^{-15}\times\frac{\sqrt3}{2}\,\mathrm N
$$

$$
F_m=3,2\times10^{-14}\times\frac{\sqrt3}{2}\,\mathrm N
$$

$$
F_m=2,771281292\ldots\times10^{-14}\,\mathrm N
$$

**6. Resultado [1]:**

$$
\boxed{F_m\approx2,8\times10^{-14}\,\mathrm N}
$$

A intensidade da força é positiva. Não se introduz o sinal negativo da carga no módulo; esse sinal será utilizado para determinar o sentido na alínea b).

**7. Próximo passo:** descobrir a orientação da força no espaço. Conservaremos o valor não arredondado de [1] para a aceleração.

> **Resposta da alínea a):** $F_m=2,8\times10^{-14}\,\mathrm N$ (dois algarismos significativos). Coincide com o professor.

---

### Alínea b) — Direção e sentido da força magnética

#### 🟧 [2] Determinar a orientação de $\vec F_m$

**1. Objetivo:** distinguir a direção da força (eixo) do seu sentido (positivo ou negativo).

**2. Fórmula original — `Formulário.pdf`, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

A força magnética é perpendicular à velocidade e ao campo magnético, conforme o diapositivo 6 da p. 2 de `aula_6_7.pdf`. Como estes dois vetores pertencem ao plano $xy$ e não são paralelos, a força tem a direção do eixo $z$.

**3. Valores e origem:**

| Símbolo | Valor ou unidade | Origem |
|---|---|---|
| $\vec F_m$ | A calcular (N) | 🟧 [2] |
| $F_m$ | $2,771281292\ldots\times10^{-14}\,\mathrm N$ | 🟧 [1] |
| $q$ | $-1,6\times10^{-19}\,\mathrm C$ | ✅ (1), (6) |
| $\vec v$ | $8,0\times10^6\hat e_x\,\mathrm{m/s}$ | ✅ (1), (2), (X) |
| $\vec B$ | $B(\cos60^\circ\hat e_x+\sin60^\circ\hat e_y)$, em T | ✅ (3), (4), hipótese (Y) |
| $B$ | $2,5\times10^{-2}\,\mathrm T$ | ✅ (3) |
| $\theta$ | $60^\circ$ | ✅ (4), (X), (Y) |
| $\hat e_x,\hat e_y,\hat e_z$ | Versores, sem unidade | Base cartesiana destra (X) |

**4. Substituição — solução principal (X), (Y):**

A decomposição trigonométrica é uma relação geométrica, não uma fórmula física adicional. Na hipótese (Y), temos:

$$
\vec B=(2,5\times10^{-2}\,\mathrm T)(\cos60^\circ\hat e_x+\sin60^\circ\hat e_y)
$$

Substituindo na fórmula original:

$$
\begin{aligned}
\vec F_m={}&(-1,6\times10^{-19}\,\mathrm C)\\
&\times\left[(8,0\times10^6\,\mathrm{m/s})\hat e_x\right.\\
&\left.\quad\times(2,5\times10^{-2}\,\mathrm T)(\cos60^\circ\hat e_x+\sin60^\circ\hat e_y)\right]
\end{aligned}
$$

**5. Cálculos e demonstração do sentido:**

O produto vetorial é distributivo. Usamos as identidades matemáticas da base destra:

$$
\hat e_x\times\hat e_x=\vec 0,\qquad \hat e_x\times\hat e_y=\hat e_z
$$

A componente de $\vec B$ paralela à velocidade não contribui para a força magnética:

$$
\begin{aligned}
\hat e_x\times(\cos60^\circ\hat e_x+\sin60^\circ\hat e_y)
&=\cos60^\circ(\hat e_x\times\hat e_x)+\sin60^\circ(\hat e_x\times\hat e_y)\\
&=\cos60^\circ\vec 0+\sin60^\circ\hat e_z\\
&=\sin60^\circ\hat e_z
\end{aligned}
$$

Logo:

$$
\vec F_m=(-1,6\times10^{-19})(8,0\times10^6)(2,5\times10^{-2})\sin60^\circ\hat e_z\,\mathrm N
$$

$$
\vec F_m=-2,771281292\ldots\times10^{-14}\hat e_z\,\mathrm N
$$

**Confirmação pela regra da mão direita:** conforme o diapositivo 7, p. 2 da sebenta `aula_6_7.pdf`, orientar o indicador no sentido da velocidade e o dedo médio na direção do campo (componente transversal positiva em $y$). O polegar dá o sentido de $\vec v\times\vec B$, isto é, $+z$. Mas a carga do eletrão é negativa: o sentido da força é o contrário, $-z$.

A regra da mão direita determina primeiro o produto vetorial. Não determina diretamente a força de uma carga negativa sem a inversão de sentido.

**6. Resultado [2] — solução principal:**

$$
\boxed{\vec F_m\approx-2,8\times10^{-14}\hat e_z\,\mathrm N}
$$

- Direção: eixo $zz$ (perpendicular ao plano $xy$).
- Sentido: negativo ($-z$). É para dentro do plano na vista do esquema. Se se escolher $+z$ fisicamente para cima, então $-z$ é para baixo, como na resposta do professor.

**Limitação do enunciado — outra orientação admissível:** o enunciado não fornece uma figura nem indica se o campo está do lado positivo ou negativo do eixo $y$. Se a orientação fosse $-60^\circ$ relativamente a $+x$, ainda faria um ângulo não orientado de 60° com a velocidade:

$$
\vec B=B(\cos60^\circ\hat e_x-\sin60^\circ\hat e_y)
$$

Da mesma fórmula F1, com os mesmos valores de [1] e com $B_y<0$:

$$
\vec v\times\vec B=-vB\sin60^\circ\hat e_z
$$

Multiplicando pela carga negativa:

$$
\vec F_m=+|q|vB\sin60^\circ\hat e_z=+2,771281292\ldots\times10^{-14}\hat e_z\,\mathrm N
$$

A direção e o módulo não mudam, mas o sentido é invertido. Se o ângulo se referir ao eixo como reta não orientada, também pode haver orientação longitudinal oposta; a força continua a depender apenas do sinal da componente transversal. Assim, o sentido absoluto não pode ser deduzido unicamente do texto.

**7. Próximo passo:** usar a intensidade da força [1] e a massa dada para calcular a intensidade da aceleração; o seu módulo é independente da escolha entre os dois sentidos do campo.

> **Resposta da alínea b):** direção do eixo $zz$ e sentido $-z$ (para baixo na convenção do professor), sob (X) e (Y). Coincide com o professor nessa convenção. Sem a orientação transversal do campo, também é possível o sentido $+z$.

---

### Alínea c) — Módulo da aceleração

#### 🟧 [3] Calcular o módulo da aceleração

**1. Objetivo:** determinar quanto varia a velocidade, vetorialmente, por unidade de tempo no instante considerado.

**2. Fórmula original — `Formulário.pdf`, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

Justificação: ✅ (5) fornece a massa, a alínea c) pede a aceleração e conhecemos a força magnética de [1] e [2]. Pela hipótese (Z), desprezamos outras forças, portanto:

$$
\vec F_m=m\vec a
$$

Isolamos a incógnita:

$$
\vec a=\frac{\vec F_m}{m}\quad\Longrightarrow\quad a=\frac{F_m}{m}
$$

**3. Valores e origem:**

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\vec F_i$ | Força magnética apenas (N) | (Z) |
| $\sum_i\vec F_i$ | $\vec F_m$ (N) | (Z), [2] |
| $i$ | Índice das forças, sem unidade | Uma força relevante, (Z) |
| $\vec F_m$ | $-2,771281292\ldots\times10^{-14}\hat e_z\,\mathrm N$ | 🟧 [2], (X), (Y) |
| $F_m$ | $2,771281292\ldots\times10^{-14}\,\mathrm N$ | 🟧 [1], antes do arredondamento |
| $m$ | $9,1\times10^{-31}\,\mathrm{kg}$ | ✅ (5) |
| $\vec a$ / $a$ | A calcular (m/s²) | 🟧 [3] |

**4. Substituição:**

$$
a=\frac{2,771281292\ldots\times10^{-14}\,\mathrm N}{9,1\times10^{-31}\,\mathrm{kg}}
$$

**5. Cálculos:**

Separando os coeficientes e os expoentes:

$$
a=\frac{2,771281292\ldots}{9,1}\times10^{-14-(-31)}\,\mathrm{m/s^2}
$$

$$
a=0,3045364057\ldots\times10^{17}\,\mathrm{m/s^2}
$$

$$
a=3,045364057\ldots\times10^{16}\,\mathrm{m/s^2}
$$

**6. Resultado [3]:**

$$
\boxed{a\approx3,0\times10^{16}\,\mathrm{m/s^2}}
$$

O resultado a dois algarismos significativos é $3,0\times10^{16}$, pois o terceiro algarismo significativo (4) não obriga a arredondar para cima. A três algarismos significativos, obtém-se $3,05\times10^{16}$.

Se quisermos indicar também o vetor, embora a alínea só peça o módulo, pela hipótese (Y):

$$
\vec a\approx-3,045364057\times10^{16}\hat e_z\,\mathrm{m/s^2}
$$

**Comparação com a resposta do professor:** o professor indica $3,1\times10^{16}\,\mathrm{m/s^2}$. É possível reproduzir esse resultado se se usar a força já arredondada de [1]. Esta é uma verificação da origem provável da diferença, não um novo resultado a usar:

Fórmula original: $\sum_i\vec F_i=m\vec a$; sob (Z), $a=F_m/m$.

| Símbolo | Valor e unidade | Origem |
|---|---|---|
| $\sum_i\vec F_i$ | $\vec F_m$ (N) | (Z) |
| $F_m$ | $2,8\times10^{-14}\,\mathrm N$ | 🟧 [1], já arredondado |
| $m$ | $9,1\times10^{-31}\,\mathrm{kg}$ | ✅ (5) |
| $a$ | A recalcular (m/s²) | Comparação |

$$
a_{\mathrm{arred}}=\frac{2,8\times10^{-14}}{9,1\times10^{-31}}\,\mathrm{m/s^2}=3,076923077\ldots\times10^{16}\,\mathrm{m/s^2}\approx3,1\times10^{16}\,\mathrm{m/s^2}
$$

A diferença é pequena e explica-se pelo arredondamento intermédio. Não há necessidade de alterar a fórmula nem os dados para fazer coincidir as respostas.

**7. Próximo passo:** verificar as unidades, a coerência dos vetores e a precisão.

> **Resposta da alínea c):** $a=3,045364057\ldots\times10^{16}\,\mathrm{m/s^2}$, ou $3,0\times10^{16}\,\mathrm{m/s^2}$ a dois algarismos significativos. O resultado $3,1\times10^{16}$ do professor é compatível com o arredondamento intermédio demonstrado.

---

## 7. Verificação e interpretação física

### 7.1. Unidades

A sebenta `aula_6_7.pdf`, p. 2, diapositivo 6, identifica a unidade tesla:

$$
1\,\mathrm T=1\,\frac{\mathrm N}{\mathrm C\cdot\mathrm{m/s}}
$$

| Grandeza | Verificação | Conclusão |
|---|---|---|
| Força magnética | $\mathrm C\,(\mathrm{m/s})\,[\mathrm N/(\mathrm C\cdot\mathrm{m/s})]$ | N, correta |
| Aceleração | $\mathrm N/\mathrm{kg}=(\mathrm{kg\,m/s^2})/\mathrm{kg}$ | m/s², correta |
| Seno | Razão trigonométrica | Adimensional |

### 7.2. Sentidos e grandezas

| Grandeza | Direção / sentido no caso principal | Verificação |
|---|---|---|
| $\vec v$ | $+x$ | (X) |
| $\vec B$ | Plano $xy$, a +60° | (Y) |
| $\vec v\times\vec B$ | $+z$ | Regra da mão direita |
| $\vec F_m$ | $-z$ | Carga negativa |
| $\vec a$ | $-z$ | Massa positiva, (Z) |

A força é perpendicular à velocidade e ao campo. A aceleração tem o mesmo sentido da força resultante; não tem necessariamente o sentido da velocidade. É por isso que o eletrão pode mudar a trajetória mesmo que o módulo da velocidade permaneça constante. O diapositivo 8 da p. 2 da sebenta `aula_6_7.pdf` explica precisamente essa propriedade da força magnética.

A ordem de grandeza da aceleração é muito elevada porque a massa do eletrão é extremamente pequena, ainda que a força também seja pequena em newton. A solução não exige calcular um raio nem uma trajetória completa; não se devem acrescentar hipóteses de movimento circular, dado que existe uma componente da velocidade paralela ao campo.

### 7.3. Conferência numérica e arredondamentos

| Alínea | Resultado obtido | Resultado do professor | Conclusão |
|---|---|---|---|
| a) | $2,8\times10^{-14}\,\mathrm N$ | $2,8\times10^{-14}\,\mathrm N$ | Coincide |
| b) | Eixo $zz$, sentido $-z$ com (X), (Y) | Eixo $zz$, para baixo | Coincide sob a hipótese indicada |
| c) | $3,045364057\ldots\times10^{16}\,\mathrm{m/s^2}$ | $3,1\times10^{16}\,\mathrm{m/s^2}$ | Compatível com arredondamento intermédio |

## 8. Resumo para o exame

### Matéria? (excertos do enunciado)

- «eletrão desloca-se» + «campo magnético»: força magnética sobre uma partícula carregada em movimento.
- «ângulo de 60°» + «plano xy»: módulo do produto vetorial e orientação perpendicular ao plano.
- «mₑ» + «módulo da aceleração»: segunda lei de Newton.

### Fórmulas? (apenas as originais do formulário)

| Fórmula original, p. 1 | Quando usar |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga em movimento num campo magnético; deduzir o módulo $F_m=|q|vB\sin\theta$ |
| $\sum_i\vec F_i=m\vec a$ | Quando é pedida a aceleração e se conhece a força resultante; sob (Z), deduzir $a=F_m/m$ |

### Hipóteses?

(X) Referencial destro, movimento para $+x$. (Y) Componente $B_y$ positiva para reproduzir a orientação convencional do professor; sem esse dado, o sentido é indeterminado. (Z) Outras forças desprezáveis, para que a força magnética seja a resultante.

### Respostas por alínea?

- **a)** 🟧 [1] $F_m\approx2,8\times10^{-14}\,\mathrm N$.
- **b)** 🟧 [2] Direção $zz$; sentido $-z$ sob (X), (Y). A alternativa $+z$ é admissível se $B_y<0$.
- **c)** 🟧 [3] $a\approx3,04536\times10^{16}\,\mathrm{m/s^2}$; a dois algarismos significativos, $3,0\times10^{16}\,\mathrm{m/s^2}$. O professor obtém $3,1\times10^{16}$ com arredondamento intermédio.

### O que memorizar?

1. O módulo de um vetor nunca é negativo. O sinal da carga determina a orientação da força, não torna o seu módulo negativo.
2. O ângulo da força magnética é o ângulo entre a velocidade e o campo magnético. Utiliza-se o seno, não o cosseno.
3. A regra da mão direita dá a orientação de $\vec v\times\vec B$. Para o eletrão, inverter o sentido.
4. A força é perpendicular ao plano formado pelos vetores velocidade e campo. A aceleração acompanha a força resultante.
5. Conservar os algarismos dos cálculos intermédios e arredondar no final. Identificar sempre hipóteses que o enunciado não fixa.

## 9. Fontes e visualização no VS Code

- `Formulário.pdf`, p. 1: força magnética e segunda lei de Newton; p. 2: constantes físicas (consultadas, mas não usadas em substituição dos dados do enunciado).
- `aula_6_7.pdf`, p. 2, diapositivos 6, 7 e 8: vetor força magnética, módulo, regra da mão direita, produto vetorial e alteração da trajetória.
- `1_aula inicial.pdf`, p. 5, diapositivo 9: grandezas escalares e vetoriais.
- Enunciado e resposta do professor, exercício 2, imagem fornecida.

As páginas são páginas do PDF, e os números dos diapositivos são os impressos na sebenta.

Para visualizar, extraia o ZIP mantendo o Markdown e `Esquema_Exercicio_02.png` na mesma pasta. Abra o Markdown no VS Code e pressione **Ctrl + Shift + V**. As expressões utilizam `$...$` e `$$...$$`, compatíveis com a pré-visualização Markdown com suporte de matemática ativado.
