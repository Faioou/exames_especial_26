![alt text](image-33.png)
![alt text](image-32.png)

O desenho é esquemático, não está à escala. A corrente convencional e a velocidade inicial apontam para cima, tal como na figura do exame. O protão encontra-se à direita do fio, no ponto P. A linha tracejada representa a trajetória paralela pretendida na alínea c), não a trajetória que o protão seguiria sem compensação. Os sentidos dos campos e forças pedidos serão demonstrados, não presumidos.

**Referencial escolhido (X):** $+x$ para a direita, $+y$ para cima e $+z$ para fora da folha, numa base cartesiana destra. Os versores são $\hat e_x$, $\hat e_y$ e $\hat e_z$. O símbolo $\odot$ significa saída da folha; $\otimes$ significa entrada na folha.

### Enunciado do exame

> P.3 – Um fio reto e longo transporta uma corrente de 6,0 A. Num dado instante, um protão ($q=1,60217653\times10^{-19}$ C) viaja a 5,0 mm do fio e a uma velocidade de $1,75\times10^3$ m/s paralelo ao fio e na mesma direção da corrente. Tal como se representa na figura.
>
> a) (10%) Determine a intensidade, direção e sentido do campo magnético criado pelo fio no protão.
>
> b) (10%) Determine a intensidade, direção e sentido da força magnética que o campo magnético do fio exerce no protão.
>
> c) (10%) Determine a intensidade, direção e sentido do campo elétrico necessário para que o protão viaje sempre paralelo ao fio.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um fio reto e longo» | Geometria do condutor | Justifica a expressão do campo magnético de um fio retilíneo longo, com a aproximação (Y). |
| «transporta uma corrente de 6,0 A» | ✅ (1) $I=6,0\,\mathrm A$ | A corrente é a fonte do campo magnético; permite quantificá-lo. |
| «um protão ($q=1,60217653\times10^{-19}$ C)» | ✅ (2) $q=+1,60217653\times10^{-19}\,\mathrm C$ | Carga positiva; permite aplicar a força magnética sobre uma partícula e a força elétrica. O sinal positivo é essencial para o sentido das forças. |
| «viaja a 5,0 mm do fio» | ✅ (3) $R=5,0\,\mathrm{mm}$ | Distância perpendicular ao fio, necessária para calcular o campo. Converter para metros [1]. |
| «a uma velocidade de $1,75\times10^3$ m/s» | ✅ (4) $v=1,75\times10^3\,\mathrm{m/s}$ | A partícula está em movimento, pelo que pode sofrer força magnética. |
| «paralelo ao fio e na mesma direção da corrente»; figura do exame | ✅ (5) Corrente e velocidade para cima; protão à direita do fio | Permite deduzir o sentido de $\vec B$ pela regra da mão direita e o de $\vec F_m$ pelo produto vetorial. |
| «campo magnético criado pelo fio no protão» | 🟧 [2] $\vec B=$ a calcular | Fórmula do campo de um fio longo e regra da mão direita. |
| «força magnética que o campo magnético do fio exerce no protão» | 🟧 [4] $\vec F_m=$ a calcular | Produto vetorial $q\vec v\times\vec B$. |
| «campo elétrico necessário para que o protão viaje sempre paralelo ao fio» | 🟧 [6] $\vec E=$ a calcular | Força de Lorentz e segunda lei de Newton: a componente transversal da força resultante tem de ser nula. Para compensação total aplica-se (W). |

### Constante física — não fornecida pelo enunciado

| Ref. | Símbolo | Significado | Valor e origem |
|---|---|---|---|
| (C1) | $\mu_0$ | Permeabilidade magnética do vácuo | $4\pi\times10^{-7}\,\mathrm{N/A^2}$ — `Formulário.pdf`, p. 2, Constantes Físicas. |

A carga do protão, pelo contrário, é um dado direto ✅ (2). Não é necessário substituir por uma aproximação retirada das constantes do formulário.

### Conceitos a distinguir

- **Corrente elétrica:** fluxo de carga no fio. É a fonte do campo magnético.
- **Campo magnético:** grandeza vetorial, medida em tesla; existe no ponto P mesmo que não estivesse lá o protão.
- **Força magnética:** ação sobre uma carga em movimento no campo magnético. Depende da carga, da velocidade e do campo.
- **Campo elétrico:** produz força elétrica numa carga. Num protão, a força elétrica tem o mesmo sentido do campo.
- **Intensidade, direção e sentido:** intensidade é o módulo não negativo; direção é a orientação do eixo (por exemplo, $xx$); sentido distingue as duas possibilidades desse eixo (por exemplo, esquerda e direita).

## 3. Hipóteses implícitas e limitações

| Ref. | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial destro: $+x$ direita, $+y$ cima, $+z$ para fora da folha | A figura não apresenta eixos; escolhemos uma convenção para comunicar os sentidos | Escrever corretamente os vetores e o produto vetorial |
| (Y) | Fio fino e suficientemente longo relativamente a $R$; ponto exterior ao fio; meio equivalente ao vácuo | «fio reto e longo» e ausência de dados sobre a secção e o meio | Aplicar a expressão ideal do campo com $\mu_0$ |
| (Z) | Desprezar outras forças e campos não referidos | Exercício sobre interação eletromagnética; não há dados sobre outras interações | Usar apenas as forças elétrica e magnética na dinâmica |
| (W) | Corrente mantida constante; campo elétrico de compensação transversal mantido ao longo da trajetória pretendida, sem componente longitudinal | Interpretação habitual do problema de compensação, coerente com o modelo da sebenta | Manter a velocidade inicial constante e a distância ao fio, não apenas a direção instantânea |

**Limitação importante da alínea c):** «viaje sempre paralelo ao fio» implica diretamente aceleração transversal nula, mas não exige por si só aceleração longitudinal nula. A resposta de compensação total é obtida com (W). Se fossem admitidos campos elétricos variáveis e aceleração longitudinal, não haveria um único vetor de campo elétrico determinado por essa frase. Na secção 7 explica-se esta distinção. Não foi fornecida uma solução oficial do exame para comparar.

## 4. Fórmulas originais do formulário, unidades SI e aplicação

### 4.1. F1 — Campo magnético de um fio reto e longo

**Original: `Formulário.pdf`, p. 1**

$$B=\frac{\mu_0}{4\pi}\frac{2I}{R}\qquad\text{(fio reto e longo)}$$

Justificação: geometria «fio reto e longo», dados ✅ (1) e ✅ (3), hipóteses (Y). O sentido é determinado pela regra da mão direita da sebenta `aula_6_7.pdf`, p. 4, diapositivos 16 e 17. Nesses diapositivos é apresentada a expressão equivalente $\mu_0 I/(2\pi R)$, que resulta de simplificar a expressão original.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Módulo do campo magnético do fio | T |
| $\mu_0$ | Permeabilidade magnética do vácuo | $\mathrm{N/A^2}$ |
| $I$ | Intensidade de corrente | A |
| $R$ | Distância perpendicular ao fio | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $B$ | T | T | 🟧 [2] A calcular |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$ (C1) |
| $I$ | A | A | 6,0 ✅ (1) |
| $R$ | m | m | A converter de 5,0 mm ✅ (3), [1] |
| $\pi$ | — | — | Constante matemática; cancela-se |

### 4.2. F2 — Força magnética numa partícula carregada

**Original: `Formulário.pdf`, p. 1**

$$\vec F_m=q\vec v\times\vec B$$

A definição matemática do módulo de um produto vetorial permite deduzir:

$$F_m=|q|vB\sin\theta$$

Esta expressão escalar não é uma nova lei física: resulta da fórmula vetorial do formulário e encontra-se explicada em `aula_6_7.pdf`, p. 2, diapositivos 6 e 7. O ângulo $\theta$ é entre **a velocidade e o campo magnético**, não entre a velocidade e a corrente.

Justificação: ✅ (2), ✅ (4), ✅ (5) e campo [2], a determinar. Usam-se (X), (Y) para o campo calculado.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Vetor força magnética e respetivo módulo | N |
| $q$ | Carga algébrica da partícula | C |
| $\vec v$, $v$ | Velocidade e respetivo módulo | m/s |
| $\vec B$, $B$ | Campo magnético e respetivo módulo | T |
| $\theta$ | Ângulo entre $\vec v$ e $\vec B$ | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_m$, $F_m$ | N | N | 🟧 [4] A calcular |
| $q$ | C | C | $+1,60217653\times10^{-19}$ ✅ (2) |
| $\vec v$, $v$ | m/s | m/s | $1,75\times10^3$, para cima ✅ (4), (5) |
| $\vec B$, $B$ | T | T | 🟧 [2] A calcular |
| $\theta$ | rad | graus | 🟧 [3] A determinar |

### 4.3. F3 — Segunda lei de Newton

**Original: `Formulário.pdf`, p. 1**

$$\sum_i\vec F_i=m\vec a$$

Justificação: «viaje sempre paralelo ao fio», alínea c). Para manter a direção, a aceleração transversal deve ser nula. Com a compensação total (Z), (W), toda a aceleração é nula.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força aplicada | N |
| $\sum_i\vec F_i$ | Resultante das forças | N |
| $i$ | Índice das forças | Adimensional |
| $m$ | Massa do protão | kg |
| $\vec a$ | Aceleração | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_i$ | N | N | Forças magnética [4] e elétrica [5], a calcular |
| $\sum_i\vec F_i$ | N | N | Nula, condição (Z), (W) |
| $i$ | — | — | Duas forças no modelo |
| $m$ | kg | kg | $1,673\times10^{-27}$, formulário p. 2; não é necessário avaliar porque multiplica zero |
| $\vec a$ | m/s² | m/s² | $\vec 0$, condição (W) |

### 4.4. F4 — Força de Lorentz

**Original: `Formulário.pdf`, p. 1**

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Justificação: na alínea c) coexistem os campos elétrico e magnético. A compensação é estudada em `aula_6_7.pdf`, p. 3, diapositivos 11 e 12; o diapositivo 12 ilustra forças opostas na seleção de velocidade. Hipóteses (Z), (W).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga algébrica | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_{em}$ | N | N | $\vec 0$ sob (Z), (W) |
| $q$ | C | C | $+1,60217653\times10^{-19}$ ✅ (2) |
| $\vec E$ | N/C | N/C | 🟧 [6] A calcular |
| $\vec v$ | m/s | m/s | $1,75\times10^3\hat e_y$ ✅ (4), (5) e (X) |
| $\vec B$ | T | T | 🟧 [2] A calcular |

### 4.5. F5 — Força elétrica

**Original: `Formulário.pdf`, p. 1**

$$\vec F=q\vec E$$

Neste exercício denominamos esta força $\vec F_e$ para distingui-la da magnética. Justificação: ✅ (2) e a pergunta sobre o campo elétrico na alínea c). A força necessária resulta da compensação (Z), (W). A relação também consta de `2_3_aulas_cargas_campos_potencial.pdf`, p. 7, diapositivo 14 (campo elétrico de cargas pontuais).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga algébrica | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [5] A calcular |
| $q$ | C | C | $+1,60217653\times10^{-19}$ ✅ (2) |
| $\vec E$ | N/C | N/C | 🟧 [6] A calcular |

## 5. Unidades e incógnitas — tabelas por objeto e conjunto

### 5.1. Fio condutor

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Corrente | $I$ | ✅ (1) 6,0 A | Já no SI | 6,0 A |
| Orientação da corrente | — | ✅ (5) figura | Referencial (X) | $+y$ |
| Comprimento | — | «reto e longo» | Aproximação (Y) | Não quantificado, não necessário |

### 5.2. Protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Carga | $q$ | ✅ (2) positiva | Já no SI | $+1,60217653\times10^{-19}$ C |
| Rapidez | $v$ | ✅ (4) | Já no SI | $1,75\times10^3$ m/s |
| Velocidade | $\vec v$ | ✅ (4), (5) | Referencial (X) | $1,75\times10^3\hat e_y$ m/s |
| Força magnética | $\vec F_m$ | [4] | F2 | A calcular |
| Força elétrica necessária | $\vec F_e$ | [5] | F3, F4 | A calcular |

### 5.3. Região entre o fio e o protão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Distância perpendicular | $R$ | ✅ (3) 5,0 mm | $1\,\mathrm{mm}=10^{-3}\,\mathrm m$ | A calcular [1] |
| Permeabilidade | $\mu_0$ | (C1), (Y) | Já no SI | $4\pi\times10^{-7}$ N/A² |
| Campo magnético | $\vec B$ | [2] | F1 e regra da mão direita | A calcular |
| Ângulo entre velocidade e campo | $\theta$ | [3] | Geometria vetorial | A determinar |
| Campo elétrico compensador | $\vec E$ | [6] | F5 | A calcular |

### 5.4. Cadeia de resolução

| Ref. | Grandeza | Utilização |
|---|---|---|
| 🟧 [1] | $R$ em metros | Preparar alínea a) |
| 🟧 [2] | $\vec B$ | Resposta a); entrada de b) |
| 🟧 [3] | $\theta$ | Preparar b) |
| 🟧 [4] | $\vec F_m$ | Resposta b); entrada de c) |
| 🟧 [5] | $\vec F_e$ | Preparar c) |
| 🟧 [6] | $\vec E$ | Resposta c) |

## 6. Resolução passo a passo

# Alínea a) — Campo magnético criado pelo fio no protão (10%)

### 🟧 [1] Converter a distância para o SI

**Objetivo:** obter $R$ em metros, antes de usar F1.

**Relação de conversão (não é uma nova fórmula física):** $1\,\mathrm{mm}=10^{-3}\,\mathrm m$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $R$ original | mm | 5,0 ✅ (3) |
| $R$ convertido | m | A calcular [1] |

**Substituição e cálculo:**

$$R=5,0\,\mathrm{mm}\times\frac{10^{-3}\,\mathrm m}{1\,\mathrm{mm}}$$

$$\boxed{R=5,0\times10^{-3}\,\mathrm m=0,0050\,\mathrm m}\tag{[1]}$$

A unidade mm cancela-se. O resultado representa a distância perpendicular entre o fio e o protão. Vamos usá-lo em F1.

### 🟧 [2] Calcular a intensidade, direção e sentido do campo magnético

**Objetivo:** determinar o vetor $\vec B$ criado pelo fio no ponto P.

**Fórmula original F1 — formulário p. 1:**

$$B=\frac{\mu_0}{4\pi}\frac{2I}{R}$$

Justificação: ✅ (1), ✅ (3), fio longo; hipótese (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $B$ | T | A calcular [2] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$ (C1) |
| $I$ | A | 6,0 ✅ (1) |
| $R$ | m | $5,0\times10^{-3}$ [1] |
| $\pi$ | — | Constante matemática; cancela-se |

**Substituição com unidades:**

$$B=\frac{4\pi\times10^{-7}\,\mathrm{N/A^2}}{4\pi}\frac{2\times6,0\,\mathrm A}{5,0\times10^{-3}\,\mathrm m}$$

**Cálculo:**

$$\frac{4\pi\times10^{-7}}{4\pi}=10^{-7}$$

$$B=10^{-7}\times\frac{12,0}{5,0\times10^{-3}}\,\mathrm T$$

$$B=\frac{12,0}{5,0}\times10^{-7-(-3)}\,\mathrm T$$

$$B=2,4\times10^{-4}\,\mathrm T=0,24\,\mathrm{mT}$$

A conversão final usa $1\,\mathrm{mT}=10^{-3}\,\mathrm T$.

#### Direção e sentido — regra da mão direita para o fio

A fórmula F1 dá somente o módulo. Para determinar a orientação, aplicamos a regra apresentada na sebenta `aula_6_7.pdf`, p. 4, diapositivo 16:

1. Polegar da mão direita na direção e sentido da corrente convencional, para cima ($+y$).
2. Os restantes dedos curvam-se à volta do fio, acompanhando as linhas de campo magnético circulares.
3. No lado direito do fio, onde está P, os dedos apontam para dentro da folha ($\otimes$).

A direção é perpendicular ao plano da figura, eixo $zz$. Pelo referencial (X), entrar na folha significa $-z$.

**Confirmação vetorial independente:** no segmento de fio, $d\vec l$ aponta segundo $+y$, enquanto o versor do segmento até P tem componente positiva em $x$ (e eventualmente componente em $y$). No produto vetorial da expressão de Biot-Savart apresentada no formulário, p. 1, e na sebenta, p. 4, diapositivos 15–17, a componente segundo $y$ dá produto nulo e $\hat e_y\times\hat e_x=-\hat e_z$. Todos os contributos têm o mesmo sentido, entrando na folha. Não é necessário integrar novamente, pois F1 já corresponde ao resultado para um fio longo.

**Resposta a) — 🟧 [2]:**

$$\boxed{\vec B=-2,4\times10^{-4}\,\hat e_z\,\mathrm T}\tag{[2]}$$

| Propriedade | Resultado |
|---|---|
| Intensidade | $2,4\times10^{-4}$ T = 0,24 mT |
| Direção | Eixo $zz$, perpendicular ao plano da figura |
| Sentido | Negativo, para dentro da folha ($\otimes$) |

O resultado [2] será utilizado na alínea b). Não existe resposta oficial visível no enunciado fornecido.

# Alínea b) — Força magnética exercida no protão (10%)

### 🟧 [3] Determinar o ângulo entre a velocidade e o campo

**Objetivo:** obter o ângulo necessário para o módulo do produto vetorial.

**Fórmula original F2 — formulário p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Da definição de produto vetorial, explicada na sebenta p. 2, diapositivo 7, $F_m=|q|vB\sin\theta$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec v$ | m/s | $1,75\times10^3\hat e_y$ ✅ (4), (5) |
| $\vec B$ | T | $-2,4\times10^{-4}\hat e_z$ [2] |
| $\theta$ | rad (escolhido: graus) | A determinar [3] |

**Raciocínio geométrico:** a velocidade está no plano da folha; o campo magnético entra perpendicularmente nesse plano. Os eixos $yy$ e $zz$ são perpendiculares. Não confundimos o ângulo velocidade–corrente (0°) com o ângulo velocidade–campo (90°).

$$\boxed{\theta=90^\circ=\frac{\pi}{2}\,\mathrm{rad};\qquad \sin\theta=1}\tag{[3]}$$

### 🟧 [4] Calcular a força magnética e demonstrar o seu sentido

**Objetivo:** calcular o módulo e o vetor da força magnética inicial.

**Fórmula original F2 — formulário p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

**Módulo deduzido matematicamente:** $F_m=|q|vB\sin\theta$.

Justificação: ✅ (2), ✅ (4), ✅ (5), [2], [3].

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_m$, $\vec F_m$ | N | A calcular [4] |
| $q$ | C | $+1,60217653\times10^{-19}$ ✅ (2) |
| $v$ | m/s | $1,75\times10^3$ ✅ (4) |
| $B$ | T | $2,4\times10^{-4}$ [2] |
| $\theta$ | ° | 90 [3] |

**Substituição:**

$$F_m=(1,60217653\times10^{-19}\,\mathrm C)(1,75\times10^3\,\mathrm{m/s})(2,4\times10^{-4}\,\mathrm T)\sin90^\circ$$

**Cálculo:**

$$F_m=(1,60217653\times1,75\times2,4)\times10^{-19+3-4}\,\mathrm N$$

$$F_m=6,729141426\times10^{-20}\,\mathrm N$$

Mantemos este valor durante os cálculos. Com dois algarismos significativos (os dados 6,0 A e 5,0 mm têm dois): $F_m\simeq6,7\times10^{-20}\,\mathrm N$.

#### Direção e sentido: produto vetorial

A ordem dos vetores é importante: primeiro $\vec v$, depois $\vec B$. O produto vetorial é perpendicular a ambos e o sinal da carga determina se o seu sentido se mantém ou se inverte.

No referencial destro (X):

$$\hat e_x\times\hat e_y=\hat e_z,\quad \hat e_y\times\hat e_z=\hat e_x,\quad \hat e_z\times\hat e_x=\hat e_y$$

Inverter a ordem inverte o sinal. Como $\vec v=v\hat e_y$ e $\vec B=-B\hat e_z$:

$$\vec F_m=q(v\hat e_y)\times(-B\hat e_z)=-qvB(\hat e_y\times\hat e_z)=-qvB\hat e_x$$

**Confirmação pelo determinante** (método matemático mencionado na sebenta, p. 2, diapositivo 7):

$$\vec v\times\vec B=\begin{vmatrix}\hat e_x&\hat e_y&\hat e_z\\0&1,75\times10^3&0\\0&0&-2,4\times10^{-4}\end{vmatrix}$$

$$\vec v\times\vec B=\left[(1,75\times10^3)(-2,4\times10^{-4})-0\right]\hat e_x-0\hat e_y+0\hat e_z$$

$$\vec v\times\vec B=-0,42\,\hat e_x\,\mathrm{T\,m/s}$$

Multiplicar pela carga positiva (✅ (2)) mantém o sentido negativo de $x$:

$$\vec F_m=(+1,60217653\times10^{-19}\,\mathrm C)(-0,42\hat e_x\,\mathrm{T\,m/s})$$

$$\vec F_m=-6,729141426\times10^{-20}\hat e_x\,\mathrm N$$

**Confirmação física:** pela regra da mão direita do produto vetorial, indicador segundo $\vec v$ (cima), médio segundo $\vec B$ (dentro da folha) e polegar segundo o produto (esquerda). A carga positiva não inverte o resultado. A força é dirigida para o fio.

**Resposta b) — 🟧 [4]:**

$$\boxed{\vec F_m\simeq-6,7\times10^{-20}\hat e_x\,\mathrm N}\tag{[4]}$$

| Propriedade | Resultado |
|---|---|
| Intensidade | $6,729141426\times10^{-20}$ N, aproximadamente $6,7\times10^{-20}$ N |
| Direção | Eixo $xx$ |
| Sentido | Negativo, para a esquerda, em direção ao fio |

Não existe resposta oficial visível. Usaremos o valor sem arredondamento de [4] na alínea c).

# Alínea c) — Campo elétrico para manter a trajetória paralela (10%)

### 🟧 [5] Determinar a força elétrica de compensação

**Objetivo:** anular o desvio provocado pela força magnética.

**Fórmulas originais F3 e F4 — formulário p. 1:**

$$\sum_i\vec F_i=m\vec a$$

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

**Dedução da condição de compensação:** usando F2 e F5 (também na p. 1), podemos identificar $\vec F_e=q\vec E$ e $\vec F_m=q\vec v\times\vec B$. Com (Z), $\sum_i\vec F_i=\vec F_{em}$. Para manter a velocidade inicial (W), $\vec a=\vec 0$; então:

$$\vec F_e+\vec F_m=m\vec 0=\vec 0$$

$$\vec F_e=-\vec F_m$$

Esta é uma consequência das fórmulas originais e da hipótese, não uma lei adicional a decorar.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\sum_i\vec F_i$, $\vec F_{em}$ | N | $\vec 0$ (Z), (W) |
| $i$ | — | Índice: força elétrica e magnética |
| $m$ | kg | $1,673\times10^{-27}$, formulário p. 2 (cancela a necessidade de cálculo ao multiplicar por zero) |
| $\vec a$ | m/s² | $\vec 0$ (W) |
| $q$ | C | $+1,60217653\times10^{-19}$ ✅ (2) |
| $\vec v$ | m/s | $1,75\times10^3\hat e_y$ ✅ (4), (5) |
| $\vec B$ | T | $-2,4\times10^{-4}\hat e_z$ [2] |
| $\vec F_m$ | N | $-6,729141426\times10^{-20}\hat e_x$ [4], sem arredondar |
| $\vec F_e$ | N | A calcular [5] |
| $\vec E$ | N/C | A calcular [6] |

**Substituição e cálculo:**

$$\vec F_e=-(-6,729141426\times10^{-20}\hat e_x\,\mathrm N)$$

$$\boxed{\vec F_e=+6,729141426\times10^{-20}\hat e_x\,\mathrm N}\tag{[5]}$$

A força elétrica precisa de apontar para a direita, afastando o protão do fio, para equilibrar a força magnética que aponta para a esquerda. Nenhuma das forças desaparece: a sua soma é que se anula.

### 🟧 [6] Calcular o campo elétrico necessário

**Objetivo:** determinar o campo que produz a força elétrica [5].

**Fórmula original F5 — formulário p. 1:**

$$\vec F_e=q\vec E$$

Justificação: protão com carga positiva ✅ (2), compensação da força [5], (Z), (W).

**Isolamento algébrico da incógnita:** como $q\neq0$, dividimos ambos os membros por $q$.

$$\vec E=\frac{\vec F_e}{q}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec E$ | N/C | A calcular [6] |
| $\vec F_e$ | N | $+6,729141426\times10^{-20}\hat e_x$ [5] |
| $q$ | C | $+1,60217653\times10^{-19}$ ✅ (2) |

**Substituição:**

$$\vec E=\frac{+6,729141426\times10^{-20}\hat e_x\,\mathrm N}{+1,60217653\times10^{-19}\,\mathrm C}$$

**Cálculo:**

$$\vec E=\frac{6,729141426}{1,60217653}\times10^{-20-(-19)}\hat e_x\,\mathrm{N/C}$$

$$\vec E=4,2\times10^{-1}\hat e_x\,\mathrm{N/C}$$

Uma carga positiva sofre força elétrica no mesmo sentido do campo elétrico. Portanto o campo aponta para a direita.

**Resposta c) — 🟧 [6]:**

$$\boxed{\vec E=+0,42\hat e_x\,\mathrm{N/C}}\tag{[6]}$$

| Propriedade | Resultado |
|---|---|
| Intensidade | 0,42 N/C (ou 0,42 V/m) |
| Direção | Eixo $xx$ |
| Sentido | Positivo, para a direita, afastando-se do fio |

Resposta no modelo de compensação total (Z), (W). Não existe resposta oficial visível para comparação.

## 7. Verificação e interpretação física

### 7.1. Verificação independente da alínea c)

Partimos de F4, formulário p. 1:

$$\vec F_{em}=q\vec E+q\vec v\times\vec B$$

Com (Z), (W), igualamos a zero e colocamos $q$ em evidência:

$$q(\vec E+\vec v\times\vec B)=\vec 0$$

Como $q\neq0$:

$$\vec E=-\vec v\times\vec B$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | $\vec 0$ (Z), (W) |
| $q$ | C | ✅ (2), não nulo; simplifica-se |
| $\vec E$ | N/C | [6], a confirmar |
| $\vec v$ | m/s | $1,75\times10^3\hat e_y$ ✅ (4), (5) |
| $\vec B$ | T | $-2,4\times10^{-4}\hat e_z$ [2] |

$$\vec E=-\left[(1,75\times10^3\hat e_y)\times(-2,4\times10^{-4}\hat e_z)\right]$$

$$\vec E=+(1,75\times10^3)(2,4\times10^{-4})\hat e_x\,\mathrm{T\,m/s}=+0,42\hat e_x\,\mathrm{N/C}$$

Confirma [6]. A carga não aparece no resultado da compensação porque ambas as forças são proporcionais à mesma carga.

### 7.2. Verificação dimensional e de sinais

| Grandeza | Operação dimensional | Unidade final |
|---|---|---|
| Campo do fio | $(\mathrm{N/A^2})\,\mathrm A/\mathrm m$ | $\mathrm{N/(A\,m)}=\mathrm T$ |
| Força magnética | $\mathrm C\,(\mathrm{m/s})\,\mathrm T$ | N, pois $\mathrm{C/s}=\mathrm A$ |
| Campo elétrico | $\mathrm N/\mathrm C$ | N/C |

| Vetor | Sentido confirmado |
|---|---|
| Corrente do fio e velocidade inicial | Para cima, $+y$ |
| $\vec B$ | Dentro da folha, $-z$ |
| $\vec F_m$ | Para a esquerda, $-x$ |
| $\vec F_e$ e $\vec E$ | Para a direita, $+x$ |

A soma das forças elétrica e magnética é nula:

$$\vec F_{em}=(-6,729141426+6,729141426)\times10^{-20}\hat e_x\,\mathrm N=\vec0$$

Por F3, sendo a massa positiva, a aceleração é nula. A velocidade permanece constante e a distância ao fio não varia. O campo do fio permanece igual ao longo dessa linha no modelo de fio infinito e corrente constante. É assim que se garante a condição «sempre paralelo», não apenas num instante.

### 7.3. Limites da interpretação

Sem campo elétrico compensador, o protão desvia-se inicialmente para o fio. O campo magnético não é uniforme em todo o espaço: a intensidade depende de $R$, como mostra F1. Não podemos afirmar que a trajetória sem compensação seria uma circunferência perfeita de raio fixo.

Se a alínea c) for lida literalmente, permitindo variar a rapidez, basta anular as componentes transversais da força a cada instante. Enquanto a velocidade se mantiver segundo o fio, a condição transversal de F4 é $E_x(t)=v_y(t)B$ (com $B$ a intensidade positiva do campo que entra na folha) e $E_z=0$. Uma componente longitudinal $E_y(t)$ poderia alterar $v_y(t)$; nesse caso o campo transversal também teria de se ajustar para que o movimento continuasse paralelo. O problema não fornece dados para determinar essa evolução. Com um campo compensador constante e a corrente constante, a solução de compensação total aqui calculada é a adequada.

## 8. Resumo para o exame

| Pergunta | O que reconhecer |
|---|---|
| Matéria? | «fio reto e longo» → campo de um fio; «protão» e «velocidade» → força magnética; «sempre paralelo» → compensação de forças e Lorentz. |
| Fórmulas? | F1: campo de fio longo; F2: produto vetorial; F3: segunda lei de Newton; F4: força de Lorentz; F5: força elétrica. Todas na p. 1 do formulário. |
| Hipóteses? | (X) referencial; (Y) fio ideal e meio; (Z) outras forças desprezáveis; (W) compensação total mantida. |
| O que memorizar? | Regra da mão direita para o fio; ordem do produto vetorial; sinal da carga; distinção entre módulo, direção e sentido; converter mm em m antes de calcular. |

### Respostas por alínea

| Alínea | Intensidade | Direção | Sentido |
|---|---|---|---|
| a) [2] $\vec B$ | $2,4\times10^{-4}$ T = 0,24 mT | $zz$ | Dentro da folha, $-z$ |
| b) [4] $\vec F_m$ | $6,7\times10^{-20}$ N | $xx$ | Para o fio, $-x$ |
| c) [6] $\vec E$ | 0,42 N/C | $xx$ | Para longe do fio, $+x$ |

O valor não arredondado de [4] é $6,729141426\times10^{-20}$ N. As respostas usam dois algarismos significativos, sem arredondamento nos cálculos intermédios. As três alíneas valem 10% cada segundo o enunciado. Não foi apresentada uma chave oficial da época normal de 2026; a validação foi feita pelas próprias equações e pela orientação vetorial.

### Fontes consultadas

- `Formulário.pdf`, p. 1: campo de fio reto e longo, força magnética, força de Lorentz, força elétrica e segunda lei de Newton; p. 2: constantes físicas.
- `aula_6_7.pdf`, p. 2 (diapositivos 6–8): produto vetorial, regra da mão direita e efeito da força magnética na trajetória; p. 3 (diapositivos 11–12): Lorentz e compensação; p. 4 (diapositivos 15–17): Biot-Savart, linhas circulares e fio longo.
- `2_3_aulas_cargas_campos_potencial.pdf`, p. 7 (diapositivo 14): definição de campo elétrico pela força por unidade de carga.
- Enunciado P.3 da época normal de 2026, imagem fornecida pelo aluno.

## 9. Pré-visualização no VS Code

Mantenha `Epoca_Normal_26_P3_Resolucao.md` e `Esquema_P3.png` na mesma pasta. Extraia o ZIP antes de abrir o Markdown. Abra o ficheiro e use **Ctrl + Shift + V**. O esquema usa caminho relativo e as equações usam delimitadores Markdown/LaTeX `$...$` e `$$...$$`. Se as equações não aparecerem, confirme que a opção Markdown › Math: Enabled está ativa na sua versão do VS Code. A pré-visualização local não foi testada diretamente na instalação do aluno.
