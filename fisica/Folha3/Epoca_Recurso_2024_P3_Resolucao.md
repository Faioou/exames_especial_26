![alt text](image-45.png)
![alt text](image-44.png)

**Física Aplicada — Temática 3: Campo magnético e movimento de partículas carregadas.**

O esquema representa a partícula no plano $xz$, com o eixo $+x$ para a direita e $+z$ para cima. Nessa vista, $+y$ aponta para dentro da folha (⊗), de modo a preservar um referencial cartesiano destro. A fronteira da região magnética é ilustrativa, não fornecida pelo enunciado. A curvatura desenhada será justificada pelo produto vetorial na alínea a). Não se pretende antecipar valores das incógnitas.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Enunciado e interpretação

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula é lançada numa região do espaço aonde existe um campo magnético uniforme» | O campo tem o mesmo vetor em todos os pontos da região idealizada. | Uma carga em movimento num campo magnético sofre a força magnética do formulário. A uniformidade permite que o módulo da força permaneça constante se a rapidez e a perpendicularidade se mantiverem. |
| «$\vec B=5,5\times10^{-2}\vec e_y$ (T)» | ✅ (1) $\vec B=5,5\times10^{-2}\vec e_y\ \mathrm{T}$, direção $y$, sentido positivo. | Dá o vetor campo magnético e o seu módulo para calcular $q\vec v\times\vec B$. |
| «$\vec v=3,2\times10^5\vec e_x$ (m/s) perpendicular ao campo» | ✅ (2) $\vec v_0=3,2\times10^5\vec e_x\ \mathrm{m/s}$, direção $x$, sentido positivo. ✅ (3) $\vec v_0\perp\vec B$. | O produto vetorial permite obter a força. A perpendicularidade permite determinar o ângulo [1] e simplificar o seu módulo. |
| «A carga da partícula é $1,6\times10^{-19}$ C» | ✅ (4) $q=+1,6\times10^{-19}\ \mathrm C$. O valor é positivo, sem sinal negativo. | O sinal determina se a força tem o sentido do produto vetorial ou o contrário. |
| «a massa é de $1,6\times10^{-27}$ kg» | ✅ (5) $m=1,6\times10^{-27}\ \mathrm{kg}$. | Necessária na expressão da força centrípeta para relacionar força, rapidez e raio. Não é necessária na alínea a). |
| «a) (10%) A força magnética, $\vec F_m$, que atua na partícula, no momento em que entra no campo» | 🟧 [2] $\vec F_m$ = ? N, incluindo direção e sentido. | Escolher $\vec F_m=q\vec v\times\vec B$. |
| «b) (10%) Admitindo que a partícula descreve uma trajetória semicircular, qual o raio da trajetória?» | ✅ (6) Trajetória semicircular (condição expressa da alínea b). 🟧 [3] $R$ = ? m. | A força magnética desempenha o papel de força centrípeta no modelo em que é a única força relevante. |
| «c) (10%) Nas condições da alínea b, qual o tempo de permanência da partícula no campo?» | 🟧 [6] $\Delta t$ = ? s; mantém-se a condição ✅ (6). | As relações $\omega=v/R$, $\omega=2\pi f$ e $f=1/T$ permitem determinar o período e a duração de meia volta. |

### 1.2. Conceitos a reconhecer na sebenta

- **Campo magnético:** grandeza vetorial, com intensidade, direção e sentido. `aula_6_7.pdf`, p. 1, diapositivo 5.
- **Força magnética:** atua perpendicularmente ao plano definido pela velocidade e pelo campo; a sua intensidade depende da carga, rapidez, campo e ângulo. `aula_6_7.pdf`, p. 2, diapositivos 6 e 7.
- **Produto vetorial e regra da mão direita:** o diapositivo 7, p. 2 da mesma sebenta, mostra a orientação dos três dedos e refere o cálculo pelo determinante. Para uma carga negativa, o sentido obtido seria invertido; aqui a carga é positiva.
- **Rapidez constante:** o diapositivo 8, p. 2, explica que a força magnética não tem componente na direção da velocidade, não altera a energia cinética e pode mudar a direção do movimento.
- **Grandezas vetoriais e unidades SI:** `1_aula inicial.pdf`, p. 5, diapositivo 9. Uma intensidade não tem sinal negativo; uma componente de vetor pode ter.

A matéria é magnetismo e dinâmica de uma partícula carregada, não campo magnético produzido pela partícula. Não é necessário calcular $B$ pela lei de Biot-Savart: o campo já é dado em ✅ (1).

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Apenas a força magnética é relevante durante a permanência no campo. | O enunciado fornece apenas o campo magnético e pede uma trajetória semicircular. Não diz explicitamente que a gravidade ou outros campos são nulos. | Identificar a força magnética com a força centrípeta, manter a rapidez e obter o tempo. Não é necessária para calcular a contribuição magnética isolada em a). |
| (Y) | Modelo clássico, partícula de massa e carga constantes. | É o modelo das fórmulas de dinâmica do formulário; a velocidade é muito inferior à da luz. | Aplicar $F_c=mv^2/R$ e as relações do movimento circular. |
| (Z) | A partícula sai da região após exatamente meia volta, sem interrupções. | A alínea c) remete para as condições da alínea b), que impõe a trajetória semicircular. | Relacionar o tempo de permanência com metade do período. |

**Escolha de representação (não é um dado adicional):** referencial destro com $+x$ para a direita, $+z$ para cima e $+y$ para dentro da folha. A fronteira reta desenhada permite visualizar uma meia volta; a sua posição real e geometria não são determinadas pelo texto. O pequeno fragmento de desenho no canto inferior direito da fotografia não identifica uma figura de P.3 e não foi usado como dado.

Se existirem outras forças relevantes, a alínea a) mantém-se válida para a força magnética inicial, mas o raio e o tempo das alíneas seguintes ficam condicionados. Não se deve inventar um campo elétrico nem confundir força magnética com força resultante sem justificar (X).

## 3. Fórmulas do formulário, símbolos e unidades

Todas as expressões físicas de partida abaixo estão na **página 1 de `Formulário.pdf` (2024/2025)**. As expressões adicionais são deduções algébricas ou relações matemáticas explicitamente identificadas. Usaremos $\vec e_x,\vec e_y,\vec e_z$ como versores unitários.

### 3.1. Fórmula F1 — Força magnética sobre uma carga em movimento

**Original do formulário, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

Justificação: ✅ (1), (2), (3) e (4) fornecem o campo, a velocidade, a perpendicularidade e a carga. Não precisamos da hipótese (X) para calcular esta força isolada. A geometria do produto vetorial dá a relação matemática $|\vec F_m|=|q|vB\sin\theta$, também apresentada no diapositivo 7 da sebenta, p. 2.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m=|\vec F_m|$ | Vetor força magnética e respetivo módulo | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$, $v$ | Velocidade e rapidez | m/s |
| $\vec B$, $B$ | Campo magnético e intensidade | T |
| $\theta$ | Ângulo entre os vetores velocidade e campo | rad |
| $\vec e_x,\vec e_y,\vec e_z$ | Versores cartesianos | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$, $F_m$ | N | N | 🟧 [2] A calcular |
| $q$ | C | C | $+1,6\times10^{-19}$ ✅ (4) |
| $\vec v$, $v$ | m/s | m/s | $3,2\times10^5\vec e_x$, módulo $3,2\times10^5$ ✅ (2) |
| $\vec B$, $B$ | T | T | $5,5\times10^{-2}\vec e_y$, módulo $5,5\times10^{-2}$ ✅ (1) |
| $\theta$ | rad | rad e graus | 🟧 [1] A determinar a partir de ✅ (3) |
| $\vec e_x,\vec e_y,\vec e_z$ | — | — | Versores do referencial destro escolhido |

### 3.2. Fórmula F2 — Força centrípeta

**Original do formulário, p. 1:**

$$
F_c=m\frac{v^2}{R}
$$

Justificação: ✅ (6) descreve uma trajetória semicircular, com massa ✅ (5) e rapidez inicial ✅ (2). Pelas hipóteses (X) e (Y) e pela perpendicularidade ✅ (3), a força magnética é a força resultante radial. A igualdade $F_c=F_m$ é uma identificação física, não uma força adicional. A rapidez mantém-se constante conforme a sebenta p. 2, diapositivo 8.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da força resultante radial (centrípeta) | N |
| $m$ | Massa da partícula | kg |
| $v$ | Rapidez | m/s |
| $R$ | Raio de curvatura da trajetória circular | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_c$ | N | N | Igual a $F_m$ [2], por (X); a calcular antes da aplicação |
| $m$ | kg | kg | $1,6\times10^{-27}$ ✅ (5) |
| $v$ | m/s | m/s | $3,2\times10^5$ ✅ (2), conservada por (X) |
| $R$ | m | m | 🟧 [3] A calcular |

### 3.3. Fórmula F3 — Velocidade angular

**Original do formulário, p. 1:**

$$
\omega=\frac{v}{R}
$$

Justificação: ✅ (2), ✅ (6) e o raio [3] permitem relacionar rapidez linear com a rapidez angular. Hipóteses (X) e (Y). A velocidade angular mede o ângulo percorrido por unidade de tempo, em rad/s.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Módulo da velocidade angular | rad/s |
| $v$ | Rapidez tangencial | m/s |
| $R$ | Raio da trajetória | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [4] A calcular |
| $v$ | m/s | m/s | $3,2\times10^5$ ✅ (2) e (X) |
| $R$ | m | m | 🟧 [3] A calcular em b) |

### 3.4. Fórmula F4 — Relação da velocidade angular com a frequência

**Original do formulário, p. 1:**

$$
\omega=2\pi f
$$

Justificação: a trajetória circular de ✅ (6), com (X) e (Y), tem uma velocidade angular constante [4]. Uma volta tem $2\pi$ radianos; a frequência corresponde ao número de voltas por segundo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Velocidade angular | rad/s |
| $f$ | Frequência de rotação | Hz = s$^{-1}$ |
| $2\pi$ | Ângulo de uma volta | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [4] A calcular |
| $f$ | Hz | Hz | Intermédio algébrico, será eliminado na combinação com F5 |
| $2\pi$ | rad | rad | Uma volta completa, geometria |

### 3.5. Fórmula F5 — Relação da frequência com o período

**Original do formulário, p. 1:**

$$
f=\frac{1}{T}
$$

Justificação: a alínea c) pede um tempo de permanência para uma fração de volta ✅ (6), sob (X), (Y) e (Z). O período $T$ é o tempo que seria necessário para uma volta completa à mesma velocidade angular; não é o tempo efetivo de permanência quando a partícula sai a meio.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $f$ | Frequência de rotação | Hz |
| $T$ | Período (tempo de uma volta) | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $f$ | Hz | Hz | Intermédio algébrico, eliminado ao combinar F4 e F5 |
| $T$ | s | s | 🟧 [5] A calcular |

**Relação geométrica:** uma semicircunferência é metade de uma circunferência, logo o tempo correspondente, com rapidez constante, é $\Delta t=T/2$. Não é uma fórmula física adicional retirada de outra fonte, mas uma consequência de ✅ (6), (X) e (Z).

## 4. Organização dos dados por objeto e conversões

### 4.1. Partícula carregada

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Carga | $q$ | ✅ (4) $1,6\times10^{-19}$ C | Já em SI, sinal positivo | $+1,6\times10^{-19}$ C |
| Massa | $m$ | ✅ (5) $1,6\times10^{-27}$ kg | Já em SI | $1,6\times10^{-27}$ kg |
| Velocidade inicial | $\vec v_0$ | ✅ (2) $3,2\times10^5\vec e_x$ m/s | Já em SI | $3,2\times10^5\vec e_x$ m/s |
| Força magnética inicial | $\vec F_m$ | Alínea a) | F1 | [2] A calcular |

### 4.2. Região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | ✅ (1) $5,5\times10^{-2}\vec e_y$ T | Já em tesla | $5,5\times10^{-2}\vec e_y$ T |
| Ângulo velocidade–campo | $\theta$ | ✅ (3) Perpendicularidade | Geometria | [1] A determinar |

### 4.3. Trajetória circular

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Forma | — | ✅ (6) Semicírculo | Leitura literal | Meia volta |
| Raio | $R$ | Alínea b) | F2 e F1 | [3] A calcular |
| Velocidade angular | $\omega$ | Derivado | F3 | [4] A calcular |
| Período | $T$ | Derivado | F4 + F5 | [5] A calcular |
| Tempo no campo | $\Delta t$ | Alínea c) | Meia volta | [6] A calcular |

Não há conversões de unidades físicas a fazer nos dados iniciais: C, kg, m/s e T já são unidades SI. Não confundir o símbolo $T$ do período com a unidade tesla (T) do campo magnético.

**Ordem de cálculo:** 🟧 [1] ângulo → [2] força (a) → [3] raio (b) → [4] velocidade angular → [5] período → [6] tempo no campo (c).

---

## 5. Resolução detalhada

# Alínea a) — Força magnética inicial

## 🟧 [1] Determinar o ângulo entre a velocidade e o campo

**Objetivo:** determinar o ângulo da expressão do módulo da força magnética.

**Fórmula original F1 (Formulário, p. 1):**

$$
\vec F_m=q\vec v\times\vec B
$$

Da definição matemática do módulo do produto vetorial, $|\vec F_m|=|q|vB\sin\theta$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_m$ | A calcular | N | [2] |
| $q$ | $+1,6\times10^{-19}$ | C | ✅ (4) |
| $\vec v$ | $3,2\times10^5\vec e_x$ | m/s | ✅ (2) |
| $\vec B$ | $5,5\times10^{-2}\vec e_y$ | T | ✅ (1) |
| $\theta$ | A determinar | rad | [1], ✅ (3) |

**Substituição e raciocínio geométrico:** os versores $\vec e_x$ e $\vec e_y$ são perpendiculares. O enunciado diz expressamente que a velocidade é perpendicular ao campo.

$$
\theta=90^\circ=\frac{\pi}{2}\ \mathrm{rad}
$$

$$
\sin\theta=\sin90^\circ=1
$$

**Resultado [1]:** $\boxed{\theta=90^\circ=\pi/2\ \mathrm{rad}}$.

**Próximo passo:** calcular o vetor força e confirmar o seu módulo.

## 🟧 [2] Calcular a força magnética — módulo, direção e sentido

**Objetivo:** determinar o vetor força magnética no instante de entrada.

**Fórmula original F1 (Formulário, p. 1):**

$$
\vec F_m=q\vec v\times\vec B
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\vec F_m$, $F_m$ | A calcular | N | [2] |
| $q$ | $+1,6\times10^{-19}$ | C | ✅ (4) |
| $\vec v$ | $(3,2\times10^5;0;0)$ | m/s | ✅ (2) |
| $\vec B$ | $B_x=0$, $B_y=5,5\times10^{-2}$, $B_z=0$ | T | ✅ (1) |
| $\theta$ | $90^\circ$ | ° | [1] |
| $\vec e_x,\vec e_y,\vec e_z$ | Versores unitários | — | Referencial destro |

### Substituição e desenvolvimento do produto vetorial

$$
\vec F_m=(+1,6\times10^{-19}\ \mathrm C)\left[(3,2\times10^5\ \mathrm{m/s})\vec e_x\times(5,5\times10^{-2}\ \mathrm T)\vec e_y\right]
$$

O produto vetorial é diferente do produto escalar. Na base cartesiana destra, $\vec e_x\times\vec e_y=\vec e_z$. Para confirmar, usamos o determinante apresentado como método no diapositivo 7 da sebenta:

$$
\vec v\times\vec B=
\begin{vmatrix}
\vec e_x&\vec e_y&\vec e_z\\
3,2\times10^5&0&0\\
0&5,5\times10^{-2}&0
\end{vmatrix}
$$

$$
\begin{aligned}
\vec v\times\vec B={}&(0\cdot0-0\cdot5,5\times10^{-2})\vec e_x\\
&-(3,2\times10^5\cdot0-0\cdot0)\vec e_y\\
&+(3,2\times10^5\cdot5,5\times10^{-2}-0\cdot0)\vec e_z
\end{aligned}
$$

Os coeficientes nas direções $x$ e $y$ são nulos. O coeficiente em $z$ é positivo:

$$
\vec v\times\vec B=(3,2\cdot5,5)\times10^{5-2}\vec e_z\ \mathrm{(m/s)T}
=1,76\times10^4\vec e_z\ \mathrm{(m/s)T}
$$

Multiplicando pela carga positiva:

$$
\vec F_m=(1,6\times10^{-19})(1,76\times10^4)\vec e_z\ \mathrm N
$$

$$
\vec F_m=2,816\times10^{-15}\vec e_z\ \mathrm N
$$

### Confirmação independente do módulo

Partindo de F1, pela definição matemática do módulo do produto vetorial:

$$
F_m=|q|vB\sin\theta
$$

Usamos os mesmos valores da tabela de [2], incluindo [1]:

$$
F_m=(1,6\times10^{-19}\ \mathrm C)(3,2\times10^5\ \mathrm{m/s})(5,5\times10^{-2}\ \mathrm T)\sin90^\circ
$$

$$
F_m=(1,6\cdot3,2\cdot5,5)\times10^{-19+5-2}=28,16\times10^{-16}=2,816\times10^{-15}\ \mathrm N
$$

### Confirmação do sentido pela regra da mão direita

Indicador na direção de $\vec v$ ($+x$); médio na direção de $\vec B$ ($+y$); polegar no sentido $+z$. Como $q>0$, não invertemos o sentido. Na vista $xz$ do esquema, a força inicial aponta para cima, na direção do centro da trajetória, justificando a curvatura desenhada.

**Resultado [2] sem arredondamento intermédio:** $\vec F_m=+2,816\times10^{-15}\vec e_z\ \mathrm N$.

### Resposta final da alínea a)

$$
\boxed{\vec F_m\approx+2,8\times10^{-15}\vec e_z\ \mathrm N}
$$

| Propriedade | Resposta |
|---|---|
| Intensidade | $2,8\times10^{-15}$ N |
| Direção | Eixo $zz$ |
| Sentido | Positivo ($+z$) |
| Instante | Entrada no campo |

O enunciado fornecido não inclui soluções oficiais do professor. O módulo foi confirmado por dois métodos.

**Próximo passo:** utilizar o módulo não arredondado [2] para determinar o raio.

---

# Alínea b) — Raio da trajetória semicircular

## 🟧 [3] Calcular o raio

**Objetivo:** determinar o raio da trajetória circular admitida no enunciado.

**Fórmulas originais (Formulário, p. 1):**

$$
F_c=m\frac{v^2}{R},\qquad \vec F_m=q\vec v\times\vec B
$$

A força magnética é perpendicular à velocidade, não alterando a sua intensidade (`aula_6_7.pdf`, p. 2, diapositivo 8). Como o campo é uniforme, a velocidade começa perpendicular ao campo e permanece nesse plano (X). A força muda de direção acompanhando a trajetória e tem módulo constante. Nas condições (X) e (Y), a força magnética é a força centrípeta:

$$
F_c=F_m
$$

Não se somam $F_c$ e $F_m$: são duas designações para a mesma força neste modelo, uma indicando a função radial e outra a origem magnética.

**Isolar a incógnita:**

$$
F_m=m\frac{v^2}{R}\quad\Rightarrow\quad F_mR=mv^2\quad\Rightarrow\quad R=\frac{mv^2}{F_m}
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R$ | A calcular | m | [3] |
| $F_c$ | $2,816\times10^{-15}$ | N | Igual a [2] por (X) |
| $F_m$ | $2,816\times10^{-15}$ | N | [2], módulo sem arredondar |
| $m$ | $1,6\times10^{-27}$ | kg | ✅ (5) |
| $v$ | $3,2\times10^5$ | m/s | ✅ (2), rapidez constante por (X) |

### Substituição

$$
R=\frac{(1,6\times10^{-27}\ \mathrm{kg})(3,2\times10^5\ \mathrm{m/s})^2}{2,816\times10^{-15}\ \mathrm N}
$$

### Cálculos

$$
v^2=3,2^2\times10^{10}=10,24\times10^{10}=1,024\times10^{11}\ \mathrm{m^2/s^2}
$$

$$
mv^2=(1,6\cdot1,024)\times10^{-27+11}=1,6384\times10^{-16}\ \mathrm{kg\,m^2/s^2}
$$

$$
R=\frac{1,6384}{2,816}\times10^{-16-(-15)}\ \mathrm m
=0,58181818\ldots\times10^{-1}\ \mathrm m
$$

$$
R=0,058181818\ldots\ \mathrm m
$$

**Resultado [3] para os cálculos seguintes:** $R=0,058181818\ldots\ \mathrm m$.

### Resposta final da alínea b)

$$
\boxed{R\approx5,8\times10^{-2}\ \mathrm m}
$$

Equivale a cerca de $5,8\ \mathrm{cm}$, pois $1\ \mathrm m=100\ \mathrm{cm}$. O semicírculo tem o mesmo raio que a circunferência da qual faz parte; não se divide este raio por dois por se tratar de meia volta.

Não foram fornecidas respostas oficiais do professor para comparação. A resposta será novamente confirmada na secção de verificação.

**Próximo passo:** utilizar o raio e a rapidez para obter a velocidade angular e o tempo de meia volta.

---

# Alínea c) — Tempo de permanência no campo

## 🟧 [4] Determinar a velocidade angular

**Objetivo:** descobrir quantos radianos são percorridos por segundo.

**Fórmula original F3 (Formulário, p. 1):**

$$
\omega=\frac{v}{R}
$$

Justificação: movimento circular uniforme em (X) e (Y), com raio [3] e rapidez ✅ (2).

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\omega$ | A calcular | rad/s | [4] |
| $v$ | $3,2\times10^5$ | m/s | ✅ (2), conservada por (X) |
| $R$ | $0,058181818\ldots$ | m | [3] |

**Substituição:**

$$
\omega=\frac{3,2\times10^5\ \mathrm{m/s}}{0,058181818\ldots\ \mathrm m}
$$

**Cálculo:**

$$
\omega=\frac{3,2\times10^5}{5,8181818\ldots\times10^{-2}}=5,5\times10^6\ \mathrm{rad/s}
$$

**Resultado [4]:** $\boxed{\omega=5,5\times10^6\ \mathrm{rad/s}}$.

O radiano é uma unidade angular adimensional; mantém-se escrito para distinguir a velocidade angular de uma frequência de voltas por segundo.

**Próximo passo:** calcular o período de uma volta completa.

## 🟧 [5] Determinar o período de rotação

**Objetivo:** calcular o tempo de uma volta completa para depois obter o de meia volta. A partícula não precisa de completar fisicamente a volta dentro do campo; o período é uma referência do movimento circular uniforme.

**Fórmulas originais F4 e F5 (Formulário, p. 1):**

$$
\omega=2\pi f,\qquad f=\frac{1}{T}
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $T$ | A calcular | s | [5] |
| $\omega$ | $5,5\times10^6$ | rad/s | [4] |
| $f$ | Não calculado separadamente; eliminado na dedução | Hz | F5 |
| $2\pi$ | Ângulo de uma volta | rad | Geometria |

**Dedução algébrica:** substituímos F5 em F4, sem recorrer a uma nova fórmula física:

$$
\omega=2\pi\frac{1}{T}=\frac{2\pi}{T}
$$

$$
\omega T=2\pi\quad\Rightarrow\quad T=\frac{2\pi}{\omega}
$$

**Substituição:**

$$
T=\frac{2\pi\ \mathrm{rad}}{5,5\times10^6\ \mathrm{rad/s}}
$$

**Cálculo:**

$$
T=1,1423973286\ldots\times10^{-6}\ \mathrm s
$$

**Resultado [5]:** $T=1,1423973286\ldots\times10^{-6}\ \mathrm s$.

**Próximo passo:** a condição semicircular indica que a partícula permanece no campo apenas metade deste período.

## 🟧 [6] Calcular o tempo de permanência correspondente a meia volta

**Objetivo:** responder à alínea c), sem confundir o período com o tempo pedido.

**Fórmulas originais F4 e F5 (Formulário, p. 1):**

$$
\omega=2\pi f,\qquad f=\frac{1}{T}
$$

Em [5] deduzimos $T=2\pi/\omega$. Como a rapidez angular é constante, o tempo é proporcional ao ângulo percorrido. Uma volta completa tem $2\pi$ radianos; um semicírculo tem $\pi$ radianos. Assim, por geometria e pela condição (Z):

$$
\frac{\Delta t}{T}=\frac{\pi}{2\pi}=\frac12
$$

$$
\Delta t=\frac{T}{2}
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\Delta t$ | A calcular | s | [6] |
| $T$ | $1,1423973286\ldots\times10^{-6}$ | s | [5] |
| $\pi$ | Ângulo de meia volta | rad | ✅ (6), geometria |
| $2\pi$ | Ângulo de volta completa | rad | Geometria |
| $\omega$ | $5,5\times10^6$ | rad/s | [4], já incorporado em [5] |
| $f$ | Eliminado na dedução de [5] | Hz | F5 |

**Substituição e cálculos:**

$$
\Delta t=\frac{1,1423973286\ldots\times10^{-6}\ \mathrm s}{2}
$$

$$
\Delta t=0,5711986643\ldots\times10^{-6}\ \mathrm s
=5,711986643\ldots\times10^{-7}\ \mathrm s
$$

**Resultado [6]:** $\Delta t=5,711986643\ldots\times10^{-7}\ \mathrm s$.

### Resposta final da alínea c)

$$
\boxed{\Delta t\approx5,7\times10^{-7}\ \mathrm s}
$$

Equivale a cerca de $0,57\ \mu\mathrm s$ (microssegundos), dado que $1\ \mu\mathrm s=10^{-6}\ \mathrm s$. A partícula percorre meia volta, não uma volta completa.

Não foram fornecidas respostas oficiais do professor para comparação. O valor será confirmado abaixo por um segundo método.

---

## 6. Verificação e interpretação física

### 6.1. Verificação dimensional

| Grandeza | Operação dimensional | Unidade resultante |
|---|---|---|
| $F_m$ | $\mathrm{C\,(m/s)\,T}$; $1\ \mathrm T=1\ \mathrm{N/(C\,m/s)}$ (sebenta p. 2, diap. 6) | N |
| $R$ | $\mathrm{kg\,m^2/s^2}/\mathrm N=\mathrm{kg\,m^2/s^2}/(\mathrm{kg\,m/s^2})$ | m |
| $\omega$ | $(\mathrm{m/s})/\mathrm m$ | rad/s |
| $T$, $\Delta t$ | $\mathrm{rad}/(\mathrm{rad/s})$ | s |

### 6.2. Verificação independente do raio

Partindo de F2 e F1 (Formulário, p. 1), com (X), (Y) e [1]:

$$
m\frac{v^2}{R}=|q|vB\sin90^\circ=|q|vB
$$

Como $v\ne0$, podemos cancelar um fator $v$ e deduzir:

$$
R=\frac{mv}{|q|B}
$$

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $R$ | A confirmar | m | [3] |
| $m$ | $1,6\times10^{-27}$ | kg | ✅ (5) |
| $v$ | $3,2\times10^5$ | m/s | ✅ (2) |
| $|q|$ | $1,6\times10^{-19}$ | C | ✅ (4) |
| $B$ | $5,5\times10^{-2}$ | T | ✅ (1) |
| $F_c$, $F_m$ | Iguais por (X), eliminados | N | [2] |
| $\sin\theta$ | 1 | — | [1] |

$$
R=\frac{1,6\times10^{-27}\cdot3,2\times10^5}{1,6\times10^{-19}\cdot5,5\times10^{-2}}\ \mathrm m
=0,058181818\ldots\ \mathrm m
$$

Confirma [3]. Cancelar numericamente os dois coeficientes $1,6$ é legítimo, mantendo a diferença das potências de dez; massa e carga não são grandezas iguais.

### 6.3. Verificação do tempo por comprimento do arco

A partir da relação do formulário $v=dx/dt$ (p. 1), aplicada localmente à distância percorrida ao longo da trajetória (coordenada de arco $s$), obtemos $v=ds/dt$. Com rapidez constante (X), a distância de arco percorrida é $\Delta s=v\Delta t$. Pela geometria, o comprimento de uma semicircunferência é $\pi R$.

Logo, $v\Delta t=\pi R$, de onde $\Delta t=\pi R/v$.

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $\Delta t$ | A confirmar | s | [6] |
| $R$ | $0,058181818\ldots$ | m | [3] |
| $v$ | $3,2\times10^5$ | m/s | ✅ (2), constante por (X) |
| $\pi$ | Constante matemática | — | Geometria do semicírculo |
| $\Delta s$ | $\pi R$ | m | Comprimento do arco, eliminado por substituição |

$$
\Delta t=\frac{\pi(0,058181818\ldots\ \mathrm m)}{3,2\times10^5\ \mathrm{m/s}}
=5,711986643\ldots\times10^{-7}\ \mathrm s
$$

Confirma [6]. Atenção: o diâmetro $2R$ não é a distância percorrida pela partícula; é a distância em linha reta entre as extremidades do arco.

### 6.4. Sinais, sentidos e validade do modelo

- Carga positiva: $\vec F_m$ tem o sentido de $\vec v\times\vec B$, logo inicialmente $+z$.
- No plano $xz$ do esquema, a força inicial aponta para o centro O, a velocidade é tangente e o campo entra na folha. Os vetores não são desenhados à escala.
- Durante o movimento a força muda de direção; o seu módulo não muda sob (X), mas não se deve dizer que o vetor força é constante.
- A força magnética é perpendicular à velocidade e não altera a energia cinética (sebenta, p. 2, diap. 8). O movimento circular é uniforme quanto à rapidez, não quanto ao vetor velocidade.
- O formulário indica $c=3,0\times10^8\ \mathrm{m/s}$ na p. 2. Como $v/c=(3,2\times10^5)/(3,0\times10^8)\approx0,00107$, o modelo clássico é adequado para a precisão pedida.
- Os dados têm dois algarismos significativos. Mantivemos os resultados intermédios sem arredondamento e arredondámos as respostas finais para dois algarismos significativos.

## 7. Resumo para o exame

| Matéria? Excerto do enunciado | Fórmula de partida (p. 1 do formulário) | O que justifica a escolha? |
|---|---|---|
| «partícula», «campo magnético uniforme», «velocidade» | $\vec F_m=q\vec v\times\vec B$ | Carga em movimento num campo magnético conhecido |
| «perpendicular ao campo» | Módulo do produto vetorial deduzido de F1 | $\sin90^\circ=1$; verificar orientação pela mão direita |
| «trajetória semicircular», «massa» | $F_c=mv^2/R$ | Trajetória circular; por (X), $F_c=F_m$ |
| «tempo de permanência», «nas condições da alínea b» | $\omega=v/R$, $\omega=2\pi f$, $f=1/T$ | Rapidez angular constante; meia volta dura metade do período |

**Hipóteses:** (X) força magnética como única força relevante; (Y) dinâmica clássica; (Z) permanência durante exatamente meia volta.

| Alínea | Resposta final | Referência |
|---|---|---|
| a) | $\vec F_m=+2,8\times10^{-15}\vec e_z\ \mathrm N$ (eixo $zz$, sentido positivo) | [2] |
| b) | $R=5,8\times10^{-2}\ \mathrm m$ | [3] |
| c) | $\Delta t=5,7\times10^{-7}\ \mathrm s$ | [6] |

**O que memorizar?** A regra da mão direita e a inversão do sentido para cargas negativas; a força magnética é perpendicular à velocidade; a igualdade entre força magnética e centrípeta só vale quando a força magnética desempenha sozinha essa função; o período corresponde a uma volta completa, pelo que a meia volta dura $T/2$. As relações $R=mv/(|q|B)$ e $\Delta t=\pi R/v$ podem ser deduzidas das fórmulas originais, sem as decorar como fórmulas independentes.

**Fontes de estudo utilizadas:** `Formulário.pdf`, p. 1 (força magnética, centrípeta, velocidade angular, frequência e período) e p. 2 (constante $c$); `aula_6_7.pdf`, pp. 1–2, diapositivos 5–8; `1_aula inicial.pdf`, p. 5, diapositivo 9. Páginas referidas à numeração do PDF, não à do diapositivo.

## 8. Visualização no VS Code

O esquema PNG original tem um caminho relativo no início deste Markdown. Existe igualmente uma versão JPEG alternativa no ZIP. Extraia os ficheiros para a mesma pasta e abra este `.md` no VS Code. Utilize `Ctrl + Shift + V` para abrir a pré-visualização Markdown (com suporte para matemática LaTeX ativado). A apresentação da imagem e das fórmulas depende do visualizador instalado.
