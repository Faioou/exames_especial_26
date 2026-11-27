![alt text](image-25.png)
![alt text](image-24.png)

**Física Aplicada — Temática 3: Campos magnéticos e Lei de Biot-Savart.**

O esquema mostra uma vista transversal do fio. A circunferência a tracejado representa todos os pontos situados à distância pedida, não uma trajetória de uma partícula. As setas azuis representam o campo exterior; as verdes, o campo criado pelo fio. Os pontos P e Q são candidatos a máximo e mínimo, que iremos demonstrar. As orientações absolutas foram escolhidas para facilitar a representação (W); não são dados do enunciado. Não está à escala.

## 1. Fundamentação exclusivamente a partir do enunciado

> Um fio retilíneo é colocado perpendicularmente à direção de um campo magnético de intensidade igual a $2,0\times10^{-5}\ \mathrm{T}$. Se uma corrente elétrica de $1,0\ \mathrm{A}$ percorre o fio qual o campo magnético resultante máximo e mínimo à distância de $1,0\ \mathrm{cm}$ do fio? Localize esses pontos.

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um fio retilíneo» | Geometria da fonte de campo magnético | Sugere a expressão do fio reto e longo do formulário, desde que se adote (X). |
| «colocado perpendicularmente à direção de um campo magnético» | ✅ (1) Ângulo entre o eixo do fio e o campo exterior: $90^\circ$ | O campo exterior está contido no plano transversal ao fio; pode alinhar-se com o campo circular do fio em certos pontos. |
| «intensidade igual a $2,0\times10^{-5}$ T» | ✅ (2) $B_0=2,0\times10^{-5}\ \mathrm{T}$, intensidade do campo exterior | É uma das contribuições para o campo resultante, não o campo do fio. |
| «uma corrente elétrica de 1,0 A percorre o fio» | ✅ (3) $I=1,0\ \mathrm{A}$ | A corrente é a fonte do segundo campo. A fórmula de Biot-Savart para fio longo depende de $I$. |
| «à distância de 1,0 cm do fio» | ✅ (4) $R=1,0\ \mathrm{cm}$ | É a distância perpendicular ao eixo do fio, que entra no denominador da expressão do seu campo. Converter [1]. |
| «campo magnético resultante máximo e mínimo» | 🟧 [3] $B_{\max}=?$; 🟧 [4] $B_{\min}=?$ | É necessário somar os dois campos vetorialmente e comparar as orientações possíveis. |
| «Localize esses pontos» | 🟧 [3] posição do máximo = ?; 🟧 [4] posição do mínimo = ? | A regra da mão direita determina onde os campos se reforçam e onde se opõem. |

### 1.1. Constante física do formulário

| Referência | Grandeza | Valor | Origem |
|---|---|---|---|
| (C1) | Permeabilidade magnética no vácuo, $\mu_0$ | $4\pi\times10^{-7}\ \mathrm{N/A^2}$ | `Formulário.pdf`, p. 2, Constantes Físicas. |

### 1.2. Conceitos das sebentas

- `aula_6_7.pdf`, p. 1, diapositivo 5: o campo magnético é uma grandeza vetorial. Tem intensidade, direção e sentido.
- `aula_6_7.pdf`, p. 4, diapositivos 14–15: linhas de campo magnético e Lei de Biot-Savart. A expressão integral soma as contribuições vetoriais dos elementos de corrente. A soma dos campos é uma aplicação da superposição (a expressão é linear nas contribuições das correntes).
- `aula_6_7.pdf`, p. 4, diapositivos 16–17: campo de um fio fino retilíneo percorrido por corrente; regra da mão direita e dedução para fio longo (infinito).
- `1_aula inicial.pdf`, p. 5, diapositivo 9: distinção entre grandezas escalares e vetoriais; p. 10, diapositivo 19: prefixos do SI.

As páginas referem-se à numeração do PDF e os diapositivos aos números impressos nas apresentações. As fórmulas físicas utilizadas abaixo pertencem ao formulário; a soma e comparação de vetores são operações matemáticas.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Fio suficientemente longo e fino, com corrente estacionária; distância medida ao eixo, fora do condutor e longe das extremidades | O enunciado dá a corrente e a distância, mas não o comprimento nem a espessura do fio | Aplicar a expressão do fio reto e longo. Sem esta idealização, o campo do fio não está determinado. |
| (Y) | Meio homogéneo equivalente ao vácuo (ou ar), sem materiais magnéticos que alterem o campo | Não são indicados outros materiais | Usar $\mu_0$ e a superposição no modelo linear. |
| (Z) | Campo exterior uniforme na região analisada; sem outras contribuições relevantes | É fornecida uma única intensidade e uma direção perpendicular ao fio | Comparar os campos em todos os pontos a distância fixa. Sem uniformidade, os máximos e mínimos não ficam determinados. |
| (W) | Referencial cartesiano destro: corrente convencional no sentido $+z$ (sai da folha); campo exterior segundo $+y$ (para cima); origem no eixo do fio | Os sentidos absolutos não são dados, pelo que podemos escolher uma orientação ilustrativa compatível com (1) | Localizar P e Q em coordenadas e aplicar a regra da mão direita. Se os sentidos reais forem outros, roda-se ou inverte-se a representação de acordo com eles. |

Não se deve confundir (W), uma escolha de referencial, com (X)–(Z), hipóteses físicas. A resposta numérica é condicionada pelas hipóteses físicas. O sentido absoluto da corrente e do campo exterior não pode ser inferido do texto.

## 3. Fórmulas do formulário, significado e unidades SI

### 3.1. Campo magnético de um fio reto e longo

**Expressão original — `Formulário.pdf`, p. 1:**

$$
B=\frac{\mu_0}{4\pi}\frac{2I}{R}\qquad\text{(fio reto e longo)}
$$

**Justificação pelo enunciado:** fio retilíneo, corrente ✅ (3), distância ✅ (4). Hipóteses (X) e (Y). A sebenta das aulas 6 e 7, p. 4, diapositivos 16–17, confirma esta expressão e a orientação circular do campo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ (aqui $B_{\mathrm{fio}}$) | Intensidade do campo criado exclusivamente pelo fio | T |
| $\mu_0$ | Permeabilidade magnética no vácuo | N/A² (equivalente a T·m/A) |
| $I$ | Intensidade da corrente no fio | A |
| $R$ | Distância perpendicular ao eixo do fio | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $B_{\mathrm{fio}}$ | T | T | 🟧 [2] a calcular |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, (C1) |
| $I$ | A | A | $1,0$, ✅ (3) |
| $R$ | m | m | $1,0$ cm, ✅ (4); converter [1] |
| $\pi$ | — | — | Constante matemática, cancela-se na substituição |

A fórmula fornece apenas a intensidade. Para a direção e sentido, usar a regra da mão direita (aulas 6 e 7, diapositivo 16): polegar no sentido da corrente convencional, restantes dedos curvados no sentido das linhas de campo.

### 3.2. Superposição dos campos e extremos — relações vetoriais deduzidas

**Expressão de base do formulário — `Formulário.pdf`, p. 1, Lei de Biot-Savart (elemento de corrente):**

$$
\mathrm{d}\vec B=\frac{\mu_0}{4\pi}\frac{I\,\mathrm{d}\vec l\times\hat r}{r^2}
$$

O formulário apresenta a contribuição de campo de um elemento de corrente; a notação diferencial explicita esse significado, conforme `aula_6_7.pdf`, p. 4, diapositivo 15. A soma (integração) dessas contribuições é vetorial e linear. Não é necessário calcular a integral neste exercício, pois já temos a expressão do fio longo. No modelo de superposição (Y), (Z), juntamos o campo exterior e o do fio.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\mathrm{d}\vec B$ | Contribuição elementar de campo | T |
| $\mu_0$ | Permeabilidade magnética no vácuo | N/A² |
| $I$ | Corrente | A |
| $\mathrm{d}\vec l$ | Elemento de comprimento orientado pela corrente | m |
| $\hat r$ | Versor dirigido do elemento até ao ponto de observação | Adimensional |
| $r$ | Distância do elemento ao ponto de observação (não confundir com $R$) | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\mathrm{d}\vec B$ | T | T | Contribuição elementar; não calculada isoladamente |
| $\mu_0$ | N/A² | N/A² | (C1) |
| $I$ | A | A | ✅ (3), $1,0$ |
| $\mathrm{d}\vec l$ | m | m | Elemento orientado; valor individual não necessário |
| $\hat r$ | — | — | Depende da posição do elemento; não necessário numericamente |
| $r$ | m | m | Varia ao longo do fio; não necessário numericamente |
| $\pi$ | — | — | Constante matemática |

**Relação deduzida por soma vetorial:**

$$
\vec B_{\mathrm{res}}=\vec B_0+\vec B_{\mathrm{fio}}
$$

**Justificação:** «campo magnético» exterior ✅ (1)–(2) e «corrente elétrica» ✅ (3) que cria outro campo na mesma região, à distância ✅ (4). Queremos o campo *resultante*. Para vetores de intensidades fixas, a desigualdade triangular da geometria dá:

$$
|B_0-B_{\mathrm{fio}}|\leq |\vec B_{\mathrm{res}}|\leq B_0+B_{\mathrm{fio}}.
$$

O limite superior é atingido quando ambos têm o mesmo sentido; o inferior, quando têm sentidos contrários. Isto é uma propriedade matemática da soma de vetores, não uma fórmula física adicional. A perpendicularidade ✅ (1) garante que ambas as orientações são possíveis na circunferência em redor do fio, como será demonstrado nos passos [3] e [4].

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec B_{\mathrm{res}}$ | Vetor campo magnético resultante | T |
| $\vec B_0$, $B_0$ | Campo exterior e sua intensidade | T |
| $\vec B_{\mathrm{fio}}$, $B_{\mathrm{fio}}$ | Campo do fio e sua intensidade | T |
| $B_{\max}$ | Maior intensidade do campo resultante | T |
| $B_{\min}$ | Menor intensidade do campo resultante | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec B_{\mathrm{res}}$ | T | T | a determinar nos pontos extremos |
| $B_0$ | T | T | $2,0\times10^{-5}$, ✅ (2); sentido $+y$ por (W) |
| $B_{\mathrm{fio}}$ | T | T | 🟧 [2] a calcular; sentido pela regra da mão direita |
| $B_{\max}$ | T | T | 🟧 [3] a calcular |
| $B_{\min}$ | T | T | 🟧 [4] a calcular |

## 4. Unidades e incógnitas por ordem de cálculo

| Ref. | Grandeza | Unidade escolhida | Estado inicial |
|---|---|---|---|
| 🟧 [1] | Distância $R$ | m | a calcular (conversão) |
| 🟧 [2] | Intensidade $B_{\mathrm{fio}}$ | T | a calcular |
| 🟧 [3] | $B_{\max}$ e localização | T; m | a calcular |
| 🟧 [4] | $B_{\min}$ e localização | T; m | a calcular |

## 5. Tabelas por objeto e região

### 5.1. Fio condutor

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Intensidade da corrente | $I$ | ✅ (3) 1,0 A | Já está no SI | 1,0 A |
| Sentido convencional | — | Não especificado | Escolha (W) | $+z$ |
| Campo produzido pelo fio | $B_{\mathrm{fio}}$ | [2] | Fórmula do fio longo | a calcular |

### 5.2. Campo exterior e meio

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Intensidade do campo exterior | $B_0$ | ✅ (2) $2,0\times10^{-5}$ T | Já está no SI | $2,0\times10^{-5}$ T |
| Ângulo com o fio | — | ✅ (1) $90^\circ$ | Perpendicularidade | $90^\circ$ |
| Sentido do campo exterior | — | Não especificado | Escolha (W) | $+y$ |
| Permeabilidade | $\mu_0$ | (C1), (Y) | Já está no SI | $4\pi\times10^{-7}$ N/A² |

### 5.3. Circunferência de observação e conjunto dos campos

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Distância ao eixo | $R$ | ✅ (4) 1,0 cm | Multiplicar por $10^{-2}$ m/cm | a calcular [1] |
| Campo máximo | $B_{\max}$ | [3] | Soma de vetores paralelos | a calcular |
| Campo mínimo | $B_{\min}$ | [4] | Soma de vetores antiparalelos | a calcular |
| Posição dos extremos | P, Q | [3], [4] | Regra da mão direita e geometria | a calcular |

---

## 6. Resolução passo a passo

### 🟧 [1] Converter a distância ao fio

**Objetivo:** obter a distância no SI para aplicar a fórmula do fio longo.

**Relação de conversão (matemática):**

$$1\ \mathrm{cm}=10^{-2}\ \mathrm{m}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $R$ original | cm | 1,0, ✅ (4) |
| $R$ convertido | m | a calcular [1] |
| Fator de conversão | m/cm | $10^{-2}$, prefixo centi |

**Substituição e cálculo:**

$$
R=(1,0\ \mathrm{cm})\frac{10^{-2}\ \mathrm{m}}{1\ \mathrm{cm}}=1,0\times10^{-2}\ \mathrm{m}
$$

**Resultado [1]:**

$$\boxed{R=0,010\ \mathrm{m}}$$

Esta distância é comum a todos os pontos da circunferência de observação. Vamos calcular o campo que o fio cria nesses pontos.

### 🟧 [2] Calcular a intensidade do campo magnético criado pelo fio

**Objetivo:** determinar a segunda contribuição para o campo resultante.

**Fórmula original — `Formulário.pdf`, p. 1 (X), (Y):**

$$B_{\mathrm{fio}}=\frac{\mu_0}{4\pi}\frac{2I}{R}$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $B_{\mathrm{fio}}$ | T | a calcular [2] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, (C1) |
| $I$ | A | 1,0, ✅ (3) |
| $R$ | m | $1,0\times10^{-2}$, [1] |
| $\pi$ | — | Constante matemática |

**Substituição:**

$$
B_{\mathrm{fio}}=\frac{4\pi\times10^{-7}\ \mathrm{N/A^2}}{4\pi}
\frac{2(1,0\ \mathrm{A})}{1,0\times10^{-2}\ \mathrm{m}}
$$

**Cálculos:** cancelar $4\pi$ no primeiro fator e separar os coeficientes das potências de dez:

$$
\begin{aligned}
B_{\mathrm{fio}}&=10^{-7}\frac{2,0}{1,0\times10^{-2}}\ \mathrm{T}\\
&=\frac{2,0}{1,0}\times10^{-7-(-2)}\ \mathrm{T}\\
&=2,0\times10^{-5}\ \mathrm{T}.
\end{aligned}
$$

**Resultado [2]:**

$$\boxed{B_{\mathrm{fio}}=2,0\times10^{-5}\ \mathrm{T}}$$

É a intensidade em **qualquer** ponto à distância $R$ do eixo, no modelo do fio infinito. A direção e o sentido variam com a posição: o campo é tangente a circunferências centradas no fio.

**Atenção:** os dois campos têm a mesma intensidade, mas não necessariamente a mesma direção e sentido. Ainda não podemos afirmar que se anulam em todos os pontos.

### 🟧 [3] Campo resultante máximo e localização

**Objetivo:** descobrir onde os campos se reforçam ao máximo.

**Expressão de base:** Lei de Biot-Savart do formulário, p. 1, e soma vetorial das contribuições (aulas 6 e 7, p. 4, diapositivo 15):

$$
\vec B_{\mathrm{res}}=\vec B_0+\vec B_{\mathrm{fio}}
$$

A propriedade matemática $|\vec B_0+\vec B_{\mathrm{fio}}|\le B_0+B_{\mathrm{fio}}$ demonstra que o maior módulo é atingido quando os dois vetores têm a mesma direção e o mesmo sentido.

**Localização geométrica (W):** imaginemos que olhamos para a secção transversal do fio, com corrente a sair da folha (símbolo ⊙). O polegar direito aponta para nós, e os dedos curvam-se no sentido anti-horário. Assim, à direita do fio (P), o campo criado pelo fio aponta para cima. O campo exterior também aponta para cima por (W). Os dois vetores são paralelos e concordantes.

Podemos escrever $\vec B_0=B_0\hat e_y$ e $\vec B_{\mathrm{fio}}(P)=B_{\mathrm{fio}}\hat e_y$. Logo, no ponto P:

$$B_{\max}=B_0+B_{\mathrm{fio}}.$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $B_{\max}$ | T | a calcular [3] |
| $B_0$ | T | $2,0\times10^{-5}$, ✅ (2) |
| $B_{\mathrm{fio}}$ | T | $2,0\times10^{-5}$, [2] |
| $R$ | m | 0,010, [1], para localizar P |
| $\hat e_y$ | — | Versor do eixo $y$, (W) |

**Substituição e cálculo:**

$$
\begin{aligned}
B_{\max}&=2,0\times10^{-5}\ \mathrm{T}+2,0\times10^{-5}\ \mathrm{T}\\
&=(2,0+2,0)\times10^{-5}\ \mathrm{T}\\
&=4,0\times10^{-5}\ \mathrm{T}.
\end{aligned}
$$

**Resultado [3] — campo máximo:**

$$\boxed{B_{\max}=4,0\times10^{-5}\ \mathrm{T}}$$

**Posição:** P, à direita do fio no esquema, a $1,0$ cm do eixo; coordenadas transversais $(x,y)=(+0,010,0)\ \mathrm{m}$. Direção e sentido do campo resultante: os do campo exterior (para cima na convenção W).

Em forma vetorial, nesta convenção:

$$\vec B_{\mathrm{res}}(P)=4,0\times10^{-5}\hat e_y\ \mathrm{T}.$$

**Comparação com o professor:** coincide com $B_{\max}=4,0\times10^{-5}\ \mathrm{T}$. O professor não indica coordenadas na resposta impressa; a localização foi demonstrada a partir da geometria, sem supor sentidos absolutos fornecidos pelo enunciado.

### 🟧 [4] Campo resultante mínimo e localização

**Objetivo:** descobrir onde os campos se contrariam ao máximo.

**Expressão de base:** Lei de Biot-Savart (formulário, p. 1) e soma vetorial (aulas 6 e 7, p. 4, diapositivo 15):

$$\vec B_{\mathrm{res}}=\vec B_0+\vec B_{\mathrm{fio}}$$

A propriedade matemática $|\vec B_0+\vec B_{\mathrm{fio}}|\geq |B_0-B_{\mathrm{fio}}|$ mostra que o menor módulo é atingido quando os dois campos têm a mesma direção mas sentidos contrários.

**Localização geométrica (W):** à esquerda do fio (Q), os dedos da mão direita apontam para baixo. O campo exterior continua a apontar para cima. Assim:

$$
\vec B_{\mathrm{fio}}(Q)=-B_{\mathrm{fio}}\hat e_y,\qquad
\vec B_0=B_0\hat e_y.
$$

$$B_{\min}=|B_0-B_{\mathrm{fio}}|.$$

O módulo é obrigatório porque uma intensidade nunca é negativa.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $B_{\min}$ | T | a calcular [4] |
| $B_0$ | T | $2,0\times10^{-5}$, ✅ (2) |
| $B_{\mathrm{fio}}$ | T | $2,0\times10^{-5}$, [2] |
| $R$ | m | 0,010, [1], para localizar Q |
| $\hat e_y$ | — | Versor do eixo $y$, (W) |

**Substituição e cálculo:**

$$
\begin{aligned}
B_{\min}&=|2,0\times10^{-5}\ \mathrm{T}-2,0\times10^{-5}\ \mathrm{T}|\\
&=|2,0-2,0|\times10^{-5}\ \mathrm{T}\\
&=0\ \mathrm{T}.
\end{aligned}
$$

**Resultado [4] — campo mínimo:**

$$\boxed{B_{\min}=0\ \mathrm{T}}$$

**Posição:** Q, à esquerda do fio no esquema, a $1,0$ cm do eixo; coordenadas transversais $(x,y)=(-0,010,0)\ \mathrm{m}$.

$$\vec B_{\mathrm{res}}(Q)=\vec 0.$$

O vetor nulo não tem direção nem sentido definidos. Não quer dizer que o fio deixe de produzir campo ou que o campo exterior desapareça: são as duas contribuições que se anulam localmente.

**Comparação com o professor:** coincide com $B_{\min}=0\ \mathrm{T}$.

### Resposta completa à pergunta única do exercício

| Grandeza pedida | Resultado | Localização física |
|---|---|---|
| 🟧 [3] Máximo | $4,0\times10^{-5}\ \mathrm{T}$ | A 1,0 cm do eixo, onde o campo do fio tem a mesma direção e sentido do exterior. P no esquema. |
| 🟧 [4] Mínimo | $0\ \mathrm{T}$ | A 1,0 cm do eixo, no lado diametralmente oposto, onde os campos têm sentidos contrários. Q no esquema. |

Em três dimensões, para um fio ideal infinito e campo exterior uniforme, estas posições repetem-se em todas as secções transversais: os lugares geométricos são duas retas paralelas ao fio, cada uma à distância de 1,0 cm. Num plano transversal, correspondem aos dois pontos P e Q. Esta distinção evita interpretar os extremos como dois pontos únicos em todo o espaço.

---

## 7. Verificação e interpretação física

### 7.1. Verificação dimensional

Na fórmula do fio longo:

$$
[\mu_0][I]/[R]=\frac{\mathrm{N}}{\mathrm{A}^2}\frac{\mathrm{A}}{\mathrm{m}}=\frac{\mathrm{N}}{\mathrm{A\,m}}=\mathrm{T}.
$$

A soma de dois campos em teslas continua a ter unidade tesla. O resultado mínimo é uma intensidade não negativa.

### 7.2. Confirmação matemática independente dos extremos

Partimos da mesma relação vetorial deduzida da superposição (Lei de Biot-Savart, formulário, p. 1):

$$\vec B_{\mathrm{res}}=\vec B_0+\vec B_{\mathrm{fio}}.$$

Pelo produto escalar de um vetor por si próprio (geometria), se $\theta$ for o ângulo entre os dois campos:

$$
B_{\mathrm{res}}^2=B_0^2+B_{\mathrm{fio}}^2+2B_0B_{\mathrm{fio}}\cos\theta.
$$

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $B_{\mathrm{res}}$ | T | A verificar |
| $B_0$ | T | $2,0\times10^{-5}$, ✅ (2) |
| $B_{\mathrm{fio}}$ | T | $2,0\times10^{-5}$, [2] |
| $\theta$ | ° | Ângulo entre os campos; variável com a posição |

Substituindo as intensidades:

$$
B_{\mathrm{res}}^2=\big(8,0+8,0\cos\theta\big)\times10^{-10}\ \mathrm{T^2}.
$$

Como $-1\leq\cos\theta\leq1$, obtemos:

- Em P, $\theta=0^\circ$: $B_{\mathrm{res}}=\sqrt{16,0\times10^{-10}}\ \mathrm{T}=4,0\times10^{-5}\ \mathrm{T}$, confirma [3].
- Em Q, $\theta=180^\circ$: $B_{\mathrm{res}}=\sqrt{0}\ \mathrm{T}=0\ \mathrm{T}$, confirma [4].

Não existe outro ponto com intensidade superior ao máximo ou inferior ao mínimo neste modelo. Este método é uma verificação matemática, não uma nova fórmula física a memorizar.

### 7.3. Verificação da localização sem depender do desenho

O fio é perpendicular ao campo exterior. As linhas do campo do fio são tangentes a circunferências no plano transversal. Uma tangente paralela à direção do campo exterior ocorre precisamente nos dois pontos opostos cujo raio é perpendicular ao campo exterior. A regra da mão direita permite decidir qual deles é o máximo.

| Posição no esquema (W) | Campo exterior | Campo do fio | Consequência |
|---|---|---|---|
| P (direita) | para cima | para cima | Reforço máximo |
| Q (esquerda) | para cima | para baixo | Cancelamento total |

Se invertermos apenas a corrente, mantendo o campo exterior, P e Q trocam de função. As intensidades extremas não mudam. Por isso não se deve escrever «máximo sempre à direita» sem mencionar a convenção adotada.

### 7.4. Limitações do modelo

A fórmula do formulário é para um fio reto e longo. O enunciado apenas diz retilíneo, pelo que (X) é essencial. Um fio finito perto de uma extremidade ou um campo exterior variável podem produzir resultados distintos; faltam dados para resolver esses casos. A anulação exata é uma consequência da igualdade das intensidades no modelo ideal e não garante a anulação num dispositivo real com tolerâncias e campos adicionais.

## 8. Resumo para o exame

| Pergunta de revisão | Resposta |
|---|---|
| **Matéria?** | Campo magnético de fio retilíneo; «campo magnético resultante» implica soma vetorial. |
| **Fórmulas?** | Formulário, p. 1: $B=\frac{\mu_0}{4\pi}\frac{2I}{R}$, porque temos corrente e distância a um fio longo; a soma vetorial decorre da superposição das contribuições de Biot-Savart. |
| **Hipóteses?** | Fio longo e fino, corrente estacionária (X), meio aproximadamente vácuo (Y), campo exterior uniforme e ausência de outras contribuições (Z). Referencial ilustrativo (W). |
| **Respostas?** | [3] $B_{\max}=4,0\times10^{-5}$ T, onde os campos se reforçam; [4] $B_{\min}=0$ T, no lado diametralmente oposto. |
| **O que memorizar?** | Converter cm em m; regra da mão direita; o campo do fio é tangencial, não radial; somar vetores, não sempre os módulos; verificar as hipóteses. |

**Estratégia de exame:** identificar a fonte de cada campo → calcular o campo do fio → aplicar a regra da mão direita → procurar alinhamento e oposição → calcular e localizar os extremos.

## 9. Referências e utilização no VS Code

- `Formulário.pdf`, p. 1: Biot-Savart e campo de fio reto e longo; p. 2: permeabilidade magnética no vácuo.
- `aula_6_7.pdf`, p. 1, diapositivo 5; p. 4, diapositivos 14–17: natureza vetorial, linhas de campo, Biot-Savart e fio retilíneo.
- `1_aula inicial.pdf`, p. 5, diapositivo 9; p. 10, diapositivo 19: grandezas vetoriais e prefixos SI.

Extrair os dois ficheiros do ZIP para a mesma pasta, abrir o Markdown no VS Code e pressionar `Ctrl + Shift + V`. O esquema é referenciado por caminho relativo; manter o nome do PNG. As equações estão em LaTeX Markdown.
