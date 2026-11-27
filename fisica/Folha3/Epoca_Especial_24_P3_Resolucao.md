![alt text](image-35.png)
![alt text](image-34.png)

O esquema apresenta uma fronteira retilínea, a entrada A, a saída S e o ponto M de penetração máxima. O centro O está sobre a fronteira. A região azul representa o campo magnético, e a linha verde a trajetória do eletrão. As incógnitas são assinaladas a laranja, pela ordem de cálculo.

**Atenção:** o enunciado não fornece o sentido absoluto de $\vec B$. Para desenhar, escolheu-se o campo a sair da folha ($+z$), a velocidade inicial segundo $+x$ e a região magnética à direita. Esta escolha não é um dado do exercício. Invertendo o campo, a trajetória seria espelhada, sem alterar as intensidades procuradas.

No desenho, a força magnética inicial aponta para cima: $\hat x\times\hat z=-\hat y$, mas a carga do eletrão é negativa, invertendo esse sentido. A força aponta para o centro da trajetória, enquanto a velocidade é tangente a esta.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um eletrão entra numa região em que só existe campo magnético de valor 2,10 mT» | ✅ (1) $B=2,10\ \mathrm{mT}$. A partícula é um eletrão; não existe campo elétrico na região. | A força magnética sobre a carga em movimento é a força relevante. |
| «deslocando-se perpendicularmente ao limite linear da região» | ✅ (2) Velocidade inicial normal à fronteira (ângulo de $90^\circ$ com esta). | Permite localizar o centro do círculo sobre a fronteira; a profundidade máxima não é o diâmetro. |
| «A direção do campo é perpendicular à velocidade do eletrão» | ✅ (3) $\theta=90^\circ=\pi/2\ \mathrm{rad}$, entre $\vec v$ e $\vec B$. | O módulo do produto vetorial é $vB\sin\theta=vB$. A força não tem componente tangencial. |
| «$m_e=9,1\times10^{-31}$ kg» | ✅ (4) $m=9,1\times10^{-31}\ \mathrm{kg}$. | Necessário para relacionar a força magnética com a força centrípeta e calcular a energia cinética. |
| «$q_e=1,6\times10^{-19}$ C» | ✅ (5) Módulo da carga $\lvert q\rvert=1,6\times10^{-19}\ \mathrm C$. O eletrão tem carga negativa, pelo que $q=-\lvert q\rvert$. | O módulo entra na intensidade da força; o sinal determina o sentido. |
| «Qual a velocidade angular com que o eletrão viaja no campo?» | 🟧 [1] $\omega$ — a calcular. | Relacionar velocidade linear e raio com a velocidade angular. |
| «Determine o tempo que o eletrão leva para sair de região “ocupada pelo campo”, observando que a sua trajetória é um semicírculo.» | ✅ (6) Ângulo total percorrido $\Delta\varphi=180^\circ=\pi\ \mathrm{rad}$. 🟧 [3] $\Delta t$ — a calcular. | O tempo no campo é metade do período [2], não um período completo. |
| «Calcule a energia cinética do eletrão se a profundidade máxima de penetração no campo é de 3,50 cm.» | ✅ (7) $p=3,50\ \mathrm{cm}$. 🟧 [6] $E_C$ — a calcular. | A geometria determina o raio [4]; a relação entre velocidade linear e angular dá a velocidade [5], permitindo calcular a energia. |

### Referências às sebentas do professor

- `aula_6_7.pdf`, **página 2 do PDF, diapositivos 6 e 7**: força magnética sobre uma carga em movimento, módulo do produto vetorial, ângulo entre velocidade e campo, unidade tesla e regra da mão direita.
- `aula_6_7.pdf`, **página 2 do PDF, diapositivo 8**: a força magnética é perpendicular à velocidade; não altera o seu módulo nem a energia cinética, mas altera a direção do movimento. O desenho nesse diapositivo ajuda a interpretar a curvatura da trajetória.
- `1_aula inicial.pdf`, **página 10 do PDF, diapositivo 19**: prefixos mili ($10^{-3}$) e centi ($10^{-2}$).

As fórmulas físicas usadas abaixo são exclusivamente as da página 1 de `Formulário.pdf`. As restantes expressões são deduções algébricas, definições matemáticas, geometria ou conversões de unidades. Os valores de massa e carga são os do enunciado, e não os valores mais precisos da página 2 do formulário.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Campo magnético uniforme, constante na região. | É dado um único valor de campo e a trajetória é descrita como um semicírculo. A uniformidade não é explicitamente enunciada. | Usar um raio e uma velocidade angular constantes. |
| (Y) | A força magnética é a única força relevante; desprezam-se gravidade, colisões, efeitos de fronteira e perdas radiativas. | «só existe campo magnético» identifica o modelo eletromagnético; a trajetória semicircular idealizada é compatível com esta aproximação. | Igualar a intensidade da força magnética à força centrípeta e conservar o módulo de $\vec v$. |
| (Z) | Modelo clássico (não relativista), massa constante. | O formulário usa $F_c=mv^2/R$ e $E_C=mv^2/2$. A adequação da aproximação é verificada no final. | Calcular $\omega$, $v$ e $E_C$ com as fórmulas fornecidas. |
| (W) | Fronteira retilínea ideal e entrada perpendicular; região suficientemente extensa para permitir o semicírculo referido. | Geometria dada no enunciado. | Identificar a profundidade máxima como um raio e a duração como metade de um período. |
| (V) | Referencial destro escolhido apenas para o esboço: entrada para $+x$, campo para $+z$. | O sentido absoluto de $\vec B$ não é indicado. | Representar vetores sem atribuir ao enunciado um sentido que este não contém. Não é necessário para os módulos. |

O enunciado não fornece a velocidade inicial nem o raio nas alíneas a) e b). **Isso não impede a resolução:** ambos cancelam na dedução da velocidade angular. Na alínea c), a profundidade permite determinar o raio e só depois a velocidade.

## 4. Fórmulas do formulário, símbolos SI e tabelas de aplicação

### 4.1. Força magnética — Formulário.pdf, p. 1

$$\boxed{\vec F_m=q\vec v\times\vec B}$$

Justificação: ✅ (1), (3), (5) — carga em movimento num campo magnético perpendicular à velocidade. Hipóteses (X), (Y), (Z). Pela definição matemática de produto vetorial, e conforme o diapositivo 7 da sebenta:

$$F_m=\lvert q\rvertvB\sin\theta=\lvert q\rvertvB.$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Força magnética (vetor e módulo) | N |
| $q$, $\lvert q\rvert$ | Carga com sinal e respetivo módulo | C |
| $\vec v$, $v$ | Velocidade e respetivo módulo | m/s |
| $\vec B$, $B$ | Campo magnético e respetivo módulo | T |
| $\theta$ | Ângulo entre os vetores | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_m$ | N | N | A eliminar por igualdade com $F_c$ em [1] |
| $q$ | C | C | $-1,6\times10^{-19}$, ✅ (5), sinal do eletrão |
| $\lvert q\rvert$ | C | C | $1,6\times10^{-19}$, ✅ (5) |
| $v$ | m/s | m/s | A calcular [5]; cancela em [1] |
| $B$ | T | T | $2,10\ \mathrm{mT}$, ✅ (1), a converter |
| $\theta$ | rad | ° | $90^\circ$, ✅ (3) |

### 4.2. Força centrípeta — Formulário.pdf, p. 1

$$\boxed{F_c=m\frac{v^2}{R}}$$

Justificação: ✅ (6) indica trajetória semicircular e ✅ (4) fornece a massa. Hipóteses (X), (Y), (Z). A força centrípeta é a componente radial da força resultante, não uma força adicional. Aqui, é a própria força magnética que desempenha essa função.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da força centrípeta | N |
| $m$ | Massa da partícula | kg |
| $v$ | Módulo da velocidade | m/s |
| $R$ | Raio da trajetória | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $F_c$ | N | N | A eliminar, $F_c=F_m$ por (Y) |
| $m$ | kg | kg | $9,1\times10^{-31}$, ✅ (4) |
| $v$ | m/s | m/s | A calcular [5], não nulo; cancela em [1] |
| $R$ | m | m | A calcular [4], não nulo |

### 4.3. Velocidade angular — Formulário.pdf, p. 1

$$\boxed{\omega=\frac{v}{R}}$$

Justificação: ✅ (6) indica movimento circular; a alínea a) pede velocidade angular. Aplicam-se (X), (Y), (Z). A velocidade angular mede quantos radianos são percorridos por segundo. A velocidade linear mede a distância percorrida sobre a trajetória por segundo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Módulo da velocidade angular | rad/s |
| $v$ | Módulo da velocidade linear | m/s |
| $R$ | Raio | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [1] A calcular |
| $v$ | m/s | m/s | 🟧 [5] A calcular |
| $R$ | m | m | 🟧 [4] A calcular |

### 4.4. Relação entre velocidade angular e frequência — Formulário.pdf, p. 1

$$\boxed{\omega=2\pi f}$$

Justificação: ✅ (6) — trajetória semicircular com rotação uniforme no modelo (X), (Y). Uma volta completa corresponde a $2\pi$ radianos.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Velocidade angular | rad/s |
| $f$ | Frequência de rotação | Hz ($\mathrm{s^{-1}}$) |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | A calcular [1] |
| $f$ | Hz | Hz | A eliminar pela fórmula seguinte |
| $\pi$ | — | — | Constante matemática |

### 4.5. Relação entre frequência e período — Formulário.pdf, p. 1

$$\boxed{f=\frac{1}{T}}$$

Justificação: ✅ (6) — para calcular o tempo de um semicírculo é conveniente determinar primeiro o período de uma volta completa. Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $f$ | Frequência | Hz |
| $T$ | Período de uma volta completa | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $f$ | Hz | Hz | A eliminar, substituindo $1/T$ |
| $T$ | s | s | 🟧 [2] A calcular |

Não confundir $T$ (período, em segundos) com $\mathrm T$ (símbolo da unidade tesla).

### 4.6. Energia cinética — Formulário.pdf, p. 1

$$\boxed{E_C=\frac12 mv^2}$$

Justificação: a alínea c) solicita energia cinética; ✅ (4) fornece a massa e ✅ (7) permite determinar a velocidade a partir do raio. Hipóteses (Y), (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E_C$ | Energia cinética | J |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade linear | m/s |
| $1/2$ | Fator numérico | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_C$ | J | J | 🟧 [6] A calcular |
| $m$ | kg | kg | $9,1\times10^{-31}$, ✅ (4) |
| $v$ | m/s | m/s | 🟧 [5] A calcular |
| $1/2$ | — | — | Constante da fórmula |

### 4.7. Relações geométricas e sequência de incógnitas

As relações $\Delta t=T/2$ (semicírculo com velocidade angular constante) e $R=p$ (entrada perpendicular à fronteira) são deduzidas abaixo, não são novas fórmulas físicas importadas.

| Ordem | Grandeza | Finalidade |
|---|---|---|
| 🟧 [1] | $\omega$ | Resposta a) |
| 🟧 [2] | $T$ | Período auxiliar |
| 🟧 [3] | $\Delta t$ | Resposta b) |
| 🟧 [4] | $R$ | Raio pela geometria |
| 🟧 [5] | $v$ | Velocidade linear |
| 🟧 [6] | $E_C$ | Resposta c) |

## 5. Tabelas por objeto e região — conversões

### 5.1. Eletrão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Massa | $m$ | ✅ (4) | Já está em SI | $9,1\times10^{-31}\ \mathrm{kg}$ |
| Módulo da carga | $\lvert q\rvert$ | ✅ (5) | Já está em SI | $1,6\times10^{-19}\ \mathrm C$ |
| Carga com sinal | $q$ | ✅ (5), eletrão | $q=-\lvert q\rvert$ | $-1,6\times10^{-19}\ \mathrm C$ |
| Velocidade | $v$ | Não dada | [5] | A calcular |
| Energia cinética | $E_C$ | Alínea c) | [6] | A calcular |

### 5.2. Região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Campo magnético | $B$ | ✅ (1) | $2,10\times10^{-3}\ \mathrm T$ | $0,00210\ \mathrm T$ |
| Ângulo entre campo e velocidade | $\theta$ | ✅ (3) | $90^\circ\times\pi/180^\circ$ | $\pi/2\ \mathrm{rad}$ |
| Campo elétrico | $\vec E$ | Só existe campo magnético | Não atua campo elétrico | $\vec0$ no modelo |

### 5.3. Fronteira e trajetória

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Profundidade máxima | $p$ | ✅ (7), $3,50\ \mathrm{cm}$ | $3,50\times10^{-2}\ \mathrm m$ | $0,0350\ \mathrm m$ |
| Ângulo percorrido | $\Delta\varphi$ | ✅ (6), semicírculo | $180^\circ\times\pi/180^\circ$ | $\pi\ \mathrm{rad}$ |
| Raio | $R$ | Geometria (W) | [4] | A calcular |
| Velocidade angular | $\omega$ | Alínea a) | [1] | A calcular |
| Período | $T$ | Auxiliar | [2] | A calcular |
| Duração no campo | $\Delta t$ | Alínea b) | [3] | A calcular |

## 6. Resolução passo a passo

### Alínea a) Qual a velocidade angular com que o eletrão viaja no campo?

#### 🟧 [1] Determinar $\omega$ sem conhecer $v$ nem $R$

**Objetivo:** deduzir a velocidade angular usando apenas a carga, a massa e o campo magnético.

**1.º — Fórmulas originais** (`Formulário.pdf`, p. 1):

$$\vec F_m=q\vec v\times\vec B,\qquad F_c=m\frac{v^2}{R},\qquad \omega=\frac vR$$

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_m,F_c$ | N | A eliminar por igualdade física, (Y) |
| $q$ | C | $-1,6\times10^{-19}$, eletrão, ✅ (5) |
| $\lvert q\rvert$ | C | $1,6\times10^{-19}$, ✅ (5) |
| $B$ | T | $2,10\times10^{-3}$, ✅ (1), conversão da secção 5 |
| $\theta$ | rad | $\pi/2$, ✅ (3) |
| $m$ | kg | $9,1\times10^{-31}$, ✅ (4) |
| $v$ | m/s | A calcular [5]; não nulo, cancela |
| $R$ | m | A calcular [4]; não nulo |
| $\omega$ | rad/s | A calcular [1] |

**3.º — Dedução antes da substituição:**

A força magnética é perpendicular à velocidade (sebenta, p. 2, diapositivo 8). Por isso muda a sua direção, mas não o seu módulo. Como a trajetória é circular e não existe outra força relevante (Y), a força magnética é a força centrípeta.

$$F_m=\lvert q\rvertvB\sin90^\circ=\lvert q\rvertvB$$

$$F_m=F_c\quad\Rightarrow\quad \lvert q\rvertvB=m\frac{v^2}{R}$$

Dividimos ambos os membros por $v$, o que é permitido porque o eletrão está em movimento ($v>0$):

$$\lvert q\rvertB=m\frac vR$$

Como $v/R=\omega$ (formulário),

$$\lvert q\rvertB=m\omega\quad\Rightarrow\quad \boxed{\omega=\frac{\lvert q\rvertB}{m}}$$

Esta expressão é deduzida das três fórmulas originais. O sinal da carga determina o sentido da rotação, não o módulo de $\omega$.

**4.º — Substituição e cálculos:**

$$\omega=\frac{(1,6\times10^{-19}\ \mathrm C)(2,10\times10^{-3}\ \mathrm T)}{9,1\times10^{-31}\ \mathrm{kg}}$$

$$\omega=\frac{3,36}{9,1}\times10^{-19-3+31}\ \mathrm{s^{-1}}$$

$$\omega=0,369230769\times10^9=3,692307692\times10^8\ \mathrm{rad/s}$$

A unidade radiano identifica o ângulo e é dimensionalmente adimensional.

**5.º — Resultado [1] e resposta da alínea a):**

$$\boxed{\omega\approx3,7\times10^8\ \mathrm{rad/s}}$$

Com três algarismos significativos: $3,69\times10^8\ \mathrm{rad/s}$. Usaremos o valor não arredondado nos passos seguintes. O sentido absoluto de rotação não é determinável sem o sentido de $\vec B$, mas não é necessário para responder.

**Ligação:** conhecida $\omega$, é possível determinar o período e o tempo no campo sem conhecer o raio. Não foi fornecida resposta oficial para comparação.

### Alínea b) Tempo para sair da região magnética

#### 🟧 [2] Determinar o período $T$

**Objetivo:** calcular quanto tempo duraria uma volta completa, como etapa auxiliar (o eletrão só percorre metade).

**1.º — Fórmulas originais** (`Formulário.pdf`, p. 1):

$$\omega=2\pi f,\qquad f=\frac1T$$

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\omega$ | rad/s | $3,692307692\times10^8$, [1] |
| $f$ | Hz | A eliminar pela substituição $f=1/T$ |
| $T$ | s | A calcular [2] |
| $\pi$ | — | Constante matemática |

**3.º — Dedução:**

$$\omega=\frac{2\pi}{T}\quad\Rightarrow\quad T=\frac{2\pi}{\omega}$$

Válido para a rotação uniforme do modelo (X), (Y).

**4.º — Substituição e cálculos:**

$$T=\frac{2\pi\ \mathrm{rad}}{3,692307692\times10^8\ \mathrm{rad/s}}$$

$$T=1,701696021\times10^{-8}\ \mathrm s$$

**5.º — Resultado [2]:**

$$\boxed{T\approx1,70\times10^{-8}\ \mathrm s}$$

Este seria o tempo de uma volta completa, se o campo se prolongasse por toda a circunferência.

**Ligação:** o exercício pede apenas um semicírculo, logo falta determinar metade deste tempo.

#### 🟧 [3] Determinar o tempo efetivo no campo

**Objetivo:** calcular a duração entre a entrada A e a saída S.

**1.º — Relação geométrica deduzida das fórmulas do formulário:**

Partindo de $\omega=2\pi f$ e $f=1/T$ (p. 1), uma volta completa de $2\pi$ radianos demora $T$. A velocidade angular é constante (X), (Y); portanto, percorrer metade do ângulo demora metade do tempo:

$$\frac{\Delta t}{T}=\frac{\pi}{2\pi}=\frac12\quad\Rightarrow\quad\Delta t=\frac T2$$

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\Delta t$ | s | A calcular [3] |
| $T$ | s | $1,701696021\times10^{-8}$, [2] |
| $\Delta\varphi$ | rad | $\pi$, semicírculo ✅ (6) |
| $2\pi$ | rad | Ângulo de uma volta completa, geometria |

**3.º — Substituição e cálculos:**

$$\Delta t=\frac{1,701696021\times10^{-8}\ \mathrm s}{2}$$

$$\Delta t=8,508480104\times10^{-9}\ \mathrm s$$

**4.º — Resultado [3] e resposta da alínea b):**

$$\boxed{\Delta t\approx8,5\times10^{-9}\ \mathrm s}$$

Isto corresponde aproximadamente a $8,5\ \mathrm{ns}$. O valor com três algarismos significativos é $8,51\times10^{-9}\ \mathrm s$.

**Ligação:** na alínea c), a profundidade máxima fornece o raio; com a velocidade angular [1] determinaremos a velocidade linear. Não foi fornecida resposta oficial.

### Alínea c) Energia cinética para uma profundidade máxima de 3,50 cm

#### 🟧 [4] Determinar o raio $R$ da trajetória

**Objetivo:** interpretar a profundidade máxima e não a confundir com o comprimento do semicírculo ou com o diâmetro.

**1.º — Relação geométrica:**

O eletrão entra perpendicularmente à fronteira (✅ (2)). A velocidade na entrada A é tangente à circunferência e o raio OA é perpendicular a essa tangente. Assim, OA é paralelo à fronteira; como A pertence à fronteira, o centro O também pertence a esta.

Na figura, M é o ponto mais afastado da fronteira, e OM é perpendicular a esta. A distância de M à fronteira é precisamente OM, ou seja, um raio. A distância AS, medida ao longo da fronteira, seria o diâmetro $2R$, mas **não é a profundidade máxima**.

$$R=p$$

Trata-se de geometria, não de uma nova fórmula física. Aplica-se (W).

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R$ | m | A calcular [4] |
| $p$ | m | $3,50\ \mathrm{cm}$, ✅ (7), convertido na secção 5 |

**3.º — Substituição e cálculo:**

$$R=p=3,50\times10^{-2}\ \mathrm m$$

**4.º — Resultado [4]:**

$$\boxed{R=0,0350\ \mathrm m}$$

**Ligação:** conhecemos agora o raio e a velocidade angular [1].

#### 🟧 [5] Determinar a velocidade linear $v$

**Objetivo:** calcular o módulo da velocidade para utilizar na energia cinética.

**1.º — Fórmula original** (`Formulário.pdf`, p. 1):

$$\omega=\frac vR$$

Isolando $v$:

$$v=\omega R$$

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v$ | m/s | A calcular [5] |
| $\omega$ | rad/s | $3,692307692\times10^8$, [1] |
| $R$ | m | $3,50\times10^{-2}$, [4] |

**3.º — Substituição e cálculos:**

$$v=(3,692307692\times10^8\ \mathrm{rad/s})(3,50\times10^{-2}\ \mathrm m)$$

$$v=12,923076922\times10^{8-2}\ \mathrm{m/s}$$

$$v=1,292307692\times10^7\ \mathrm{m/s}$$

O radiano é adimensional. A força magnética não altera este módulo (sebenta p. 2, diapositivo 8; hipóteses X, Y).

**4.º — Resultado [5]:**

$$\boxed{v\approx1,29\times10^7\ \mathrm{m/s}}$$

**Ligação:** já podemos calcular a energia cinética.

#### 🟧 [6] Determinar a energia cinética $E_C$

**Objetivo:** responder à última alínea com a energia em joules.

**1.º — Fórmula original** (`Formulário.pdf`, p. 1):

$$E_C=\frac12 mv^2$$

**2.º — Valores e origens:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_C$ | J | A calcular [6] |
| $m$ | kg | $9,1\times10^{-31}$, ✅ (4) |
| $v$ | m/s | $1,292307692\times10^7$, [5] |
| $1/2$ | — | Fator da fórmula |

**3.º — Substituição e cálculos:**

$$E_C=\frac12(9,1\times10^{-31}\ \mathrm{kg})(1,292307692\times10^7\ \mathrm{m/s})^2$$

$$E_C=\frac12\times9,1\times(1,292307692)^2\times10^{-31+14}\ \mathrm{kg\,m^2/s^2}$$

$$E_C\approx7,598769231\times10^{-17}\ \mathrm J$$

**4.º — Resultado [6] e resposta da alínea c):**

$$\boxed{E_C\approx7,6\times10^{-17}\ \mathrm J}$$

Com três algarismos significativos: $7,60\times10^{-17}\ \mathrm J$. A energia cinética é a mesma na entrada, no ponto de penetração máxima e na saída, porque a força magnética não altera o módulo da velocidade (Y).

Não foi fornecida resposta oficial para comparação.

## 7. Verificação e interpretação

### 7.1. Unidades e sinais

| Grandeza | Verificação dimensional | Resultado |
|---|---|---|
| $\omega$ | $[\lvert q\rvertB/m]=\mathrm{C\,T/kg}=\mathrm{s^{-1}}$ (usando $\mathrm T=\mathrm{N/(C\,m/s)}$) | rad/s |
| $T,\Delta t$ | $\mathrm{rad/(rad/s)}$ | s |
| $R$ | Conversão centímetro → metro | m |
| $v$ | $\mathrm{rad/s}\times\mathrm m$ | m/s |
| $E_C$ | $\mathrm{kg\,m^2/s^2}$ | J |

Todas as intensidades, tempos e a energia são positivos. O sinal negativo da carga do eletrão só determina o sentido da força e da curvatura. Não se deve usar uma carga negativa num cálculo do módulo da velocidade angular.

### 7.2. Confirmação alternativa do tempo

Pelas relações da página 1 do formulário, $\omega=v/R$ e $\omega=2\pi f=2\pi/T$. Para meia volta a extensão geométrica do arco é $s=\pi R$. A duração, a velocidade constante, é $\Delta t=s/v$ (dedução cinemática por distância percorrida a velocidade constante, sem confundir deslocamento vetorial com comprimento do arco).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $s$ | m | $\pi R$, geometria de semicírculo |
| $R$ | m | $0,0350$, [4] |
| $v$ | m/s | $1,292307692\times10^7$, [5] |
| $\Delta t$ | s | A confirmar [3] |

$$\Delta t=\frac{\pi(0,0350\ \mathrm m)}{1,292307692\times10^7\ \mathrm{m/s}}=8,508480104\times10^{-9}\ \mathrm s$$

Coincide com [3]. Esta confirmação só usa o raio conhecido na alínea c); a resolução original de b) não depende desse dado.

### 7.3. Confirmação da geometria e do modelo

- A entrada e a saída estão na mesma fronteira e a velocidade de saída tem sentido contrário à de entrada; o módulo permanece constante.
- A profundidade máxima é $R=3,50\ \mathrm{cm}$; a separação entre entrada e saída seria $2R=7,00\ \mathrm{cm}$.
- A velocidade calculada é cerca de 4,3% da velocidade da luz: $v/c\approx0,0431$, usando $c=3,0\times10^8\ \mathrm{m/s}$, constante do formulário, p. 2. O modelo clássico é adequado à precisão dos dados, embora não seja uma descrição relativista exata.
- O período calculado é um auxiliar matemático; o eletrão não completa efetivamente uma volta dentro da região.
- Sem informação sobre o sentido absoluto do campo, a orientação específica do esquema é apenas uma escolha; as respostas escalares são independentes dela.

### 7.4. Precisão e comparação

Massa e carga são fornecidas com dois algarismos significativos, pelo que as respostas finais destacadas usam dois. Foram conservados algarismos adicionais ao longo da resolução, e também indicados valores com três algarismos para facilitar a comparação. O enunciado não apresenta soluções oficiais.

## 8. Resumo para o exame

**Matéria?** «Só existe campo magnético», «campo é perpendicular à velocidade», «trajetória é um semicírculo» — força magnética sobre uma partícula, movimento circular uniforme e energia cinética.

**Fórmulas?** Todas na p. 1 do formulário:

| Fórmula original | Porque usar |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga em movimento no campo magnético |
| $F_c=mv^2/R$ | Trajetória circular |
| $\omega=v/R$ | Velocidade angular e relação com a velocidade linear |
| $\omega=2\pi f$ e $f=1/T$ | Período a partir de $\omega$ |
| $E_C=mv^2/2$ | Energia cinética |

**Hipóteses?** Campo uniforme e constante (X); força magnética como única força relevante (Y); modelo clássico (Z); geometria semicircular com entrada perpendicular (W). A orientação dos eixos (V) é apenas ilustrativa.

**Respostas por alínea:**

| Alínea | Resposta (2 algarismos significativos) | Valor com 3 algarismos significativos |
|---|---|---|
| a) [1] | $\omega=3,7\times10^8\ \mathrm{rad/s}$ | $3,69\times10^8\ \mathrm{rad/s}$ |
| b) [3] | $\Delta t=8,5\times10^{-9}\ \mathrm s$ | $8,51\times10^{-9}\ \mathrm s$ |
| c) [6] | $E_C=7,6\times10^{-17}\ \mathrm J$ | $7,60\times10^{-17}\ \mathrm J$ |

**O que memorizar?** A força magnética não aumenta o módulo da velocidade. Se for a única força e a velocidade for perpendicular ao campo uniforme, ela funciona como força centrípeta. Igualar os módulos permite deduzir $\omega=\lvert q\rvertB/m$. Um semicírculo demora $T/2$. Na geometria deste exercício, a profundidade máxima é um raio, não o diâmetro. Não confundir velocidade angular (rad/s) com velocidade linear (m/s).

---

**Pré-visualização no VS Code:** manter este ficheiro e `Esquema_Especial_24_P3.png` na mesma pasta. Abrir o Markdown e pressionar `Ctrl + Shift + V`. As equações utilizam delimitadores `$...$` e `$$...$$`. O ZIP contém o Markdown e o PNG com os nomes necessários.
