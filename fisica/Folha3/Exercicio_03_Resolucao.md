![alt text](image-27.png)
![alt text](image-26.png)

**Física Aplicada — Temática 3: Campo magnético, força magnética e movimento circular.**

O esquema apresenta uma vista superior das duas cavidades semicilíndricas (os «D»). A trajetória verde é qualitativa: dentro de cada cavidade a partícula descreve uma semicircunferência e, ao atravessar a fenda, é acelerada pelo campo elétrico alternado. Os raios crescem sucessivamente. O número de voltas, a posição exata de saída e a amplitude da tensão não são fornecidos, pelo que não estão determinados pelo desenho. O símbolo ⊙ representa o campo magnético perpendicular ao plano, saindo deste na vista escolhida, de acordo com o campo vertical ascendente da figura original. O sentido de rotação desenhado pressupõe uma carga positiva (X).

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «a ação de campos magnéticos sobre cargas em movimento» | Uma partícula com carga não nula desloca-se num campo magnético. | Justifica a força magnética de Lorentz, $\vec F_m=q\vec v\times\vec B$. |
| «duas cavidades semicilíndricas (forma de “D”) onde atua um campo magnético uniforme» | Campo $B$ constante no espaço das cavidades. | Permite tratar a curvatura da trajetória através da força magnética. |
| «separadas por uma fenda estreita onde atua um campo elétrico alternado» | A fenda é a região de aceleração elétrica. | Justifica a distinção entre a força elétrica $q\vec E$ na fenda e a força magnética dentro dos D. |
| «seguem trajetórias circulares com velocidade constante» | Movimento circular uniforme em cada arco; constante em módulo, não em direção. A velocidade está no plano perpendicular ao campo, conforme a figura. ✅ (1) $\theta=90^\circ$ (geometria da figura). | A força magnética desempenha a função centrípeta: $F_m=F_c$ dentro de cada D. Utilizar $\omega=v/R$ e $F_c=mv^2/R$. |
| «Na fenda a partícula é acelerada pela ação do campo elétrico» | O módulo da velocidade aumenta entre arcos consecutivos. | O campo elétrico acelera; o magnético curva. Não existe uma velocidade única durante todo o percurso. |
| «sincronismo perfeito entre a frequência da tensão e a frequência do movimento de rotação da partícula» | ✅ (2) $f_{rot}=f_{tensao}$ (modelo de sincronismo indicado). | Podemos obter a velocidade angular do movimento a partir da frequência elétrica, usando $\omega=2\pi f$. Não se multiplica a frequência por dois por existirem duas travessias da fenda por volta. |
| «opera a uma frequência de 12 MHz» | ✅ (3) $f=12\ \mathrm{MHz}$ | Converter para Hz [1] e calcular $\omega$ [2]. |
| «o raio do “D” é de 53 cm» | ✅ (4) $R_D=53\ \mathrm{cm}$ | Determina o raio máximo disponível; permite calcular a velocidade final sob a hipótese (Z). |
| «pretende-se acelerar deutério (de massa igual a $3,34\times10^{-27}$ kg)» | ✅ (5) $m=3,34\times10^{-27}\ \mathrm{kg}$; a espécie é deutério, cuja carga efetiva não é explicitada. | A massa é necessária na força centrípeta. Para usar Lorentz, é preciso identificar a carga do ião (X). |
| «Qual a intensidade do campo magnético necessário no ciclotrão?» | 🟧 [3] $B=?$ | Igualar as intensidades das forças magnética e centrípeta e eliminar $v/R$ usando a velocidade angular. |
| «Qual a velocidade final conseguida?» | 🟧 [5] $v_f=?$ | Utilizar $\omega=v/R$ no último arco, de raio máximo (Z). |

### 1.1. Constantes físicas e identificação da partícula

| Ref. | Grandeza | Valor | Origem |
|---|---|---|---|
| (C1) | Carga elementar $e$ | $1,60217653\times10^{-19}\ \mathrm{C}$ | `Formulário.pdf`, p. 2, Constantes Físicas |
| (C2) | Velocidade da luz no vácuo $c$ | $3,0\times10^8\ \mathrm{m/s}$ | `Formulário.pdf`, p. 2, Constantes Físicas (apenas para avaliar a aproximação clássica) |

O deutério neutro possui um protão, um neutrão e um eletrão. Para ser acelerado e guiado por campos elétricos e magnéticos neste dispositivo, considera-se o **deuterão**, isto é, o núcleo do deutério (ião $D^+$), com um protão e um neutrão. A identificação da espécie e da carga é uma interpretação física do enunciado, não uma constante de carga específica do deutério fornecida pelo formulário. A sebenta `2_3_aulas_cargas_campos_potencial.pdf`, p. 3, diapositivo 5, estabelece a quantificação da carga em múltiplos da carga elementar. Assim, sob (X):

$$q=+e=+1,60217653\times10^{-19}\ \mathrm{C}.$$

Se a partícula fosse um átomo neutro ($q=0$), o modelo de força de Lorentz do formulário não permitiria a aceleração e a curvatura pretendidas. A massa do enunciado é utilizada diretamente; não a substituímos pela massa do protão nem pela soma de massas retiradas de outras fontes.

### 1.2. Confirmação dos conceitos nas sebentas

- `aula_6_7.pdf`, p. 2, diapositivos 6 e 7: força magnética sobre carga em movimento, módulo do produto vetorial e regra da mão direita.
- `aula_6_7.pdf`, p. 2, diapositivo 8: a força magnética não tem componente na direção da velocidade; não altera o seu módulo nem a energia cinética, mas pode alterar a direção e a trajetória.
- `aula_6_7.pdf`, p. 3, diapositivo 11: força eletromagnética (força de Lorentz), que distingue a parcela elétrica da magnética.
- `Aulas_8_9.pdf`, p. 3, diapositivo 10: significado de frequência e período. A relação entre velocidade angular e frequência está expressamente no formulário, p. 1.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixos do SI, nomeadamente mega e centi.

A descrição específica do ciclotrão e do sincronismo provém do próprio enunciado. A dedução a seguir combina as expressões existentes no formulário; não pressupõe que a sebenta apresente uma fórmula pronta para o ciclotrão. As páginas são as páginas dos PDFs e os diapositivos são os números impressos.

## 2. Hipóteses implícitas e limitações

| Ref. | Hipótese ou condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | A partícula é um deuterão, $q=+e$, e não um átomo neutro. | O texto exige uma partícula carregada de deutério capaz de ser acelerada eletricamente. | Determinar a carga necessária em $F_m$ e obter um valor numérico para $B$. |
| (Y) | Dentro dos D o campo elétrico é desprezável, o campo magnético é uniforme e perpendicular à velocidade; outras forças são desprezadas. A dinâmica é clássica, não relativista. | O texto separa as cavidades magnéticas da fenda elétrica e descreve arcos circulares com módulo de velocidade constante. | Igualar $F_m$ a $F_c$, utilizar as relações clássicas do formulário e obter frequência independente do raio. |
| (Z) | A velocidade final é a velocidade no último arco de raio igual ao raio do D: $R_f=R_D$. Fenda e folgas desprezáveis para o cálculo do raio útil. | O raio do D é o único limite geométrico fornecido e pretende-se a velocidade final conseguida. | Calcular a velocidade máxima ideal. Sem informação sobre a extração ou raio final efetivo, a velocidade final real não fica determinada. |
| (W) | Sincronismo fundamental mantido durante a aceleração: $f_{rot}=f_{tensao}=12\ \mathrm{MHz}$. | É uma condição expressamente indicada no texto; desprezam-se o tempo de trânsito na fenda e variações relativistas da frequência. | Relacionar a frequência fornecida com a velocidade angular dos arcos. |

**Limitação:** a frequência e o raio permitem calcular a velocidade máxima no modelo ideal, mas não a duração total da aceleração, o número de voltas nem a energia ganha em cada travessia da fenda: a tensão de aceleração e as condições iniciais não são dadas.

## 3. Fórmulas do formulário, significado e unidades SI

### 3.1. Força magnética — `Formulário.pdf`, p. 1

Expressão original:

$$\boxed{\vec F_m=q\vec v\times\vec B}$$

Justificação: «campos magnéticos sobre cargas em movimento», «campo magnético uniforme» e «trajetórias circulares», com (1), (X) e (Y). A definição matemática do módulo do produto vetorial dá:

$$F_m=\lvert q\rvertvB\sin\theta.$$

Com (1), $\theta=90^\circ$ e $\sin90^\circ=1$, logo $F_m=\lvert q\rvertvB$. Esta é uma relação deduzida da expressão original e confirmada em `aula_6_7.pdf`, p. 2, diapositivo 7.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Força magnética e respetivo módulo | N |
| $q$, $\lvert q\rvert$ | Carga da partícula e respetivo módulo | C |
| $\vec v$, $v$ | Velocidade e respetivo módulo | m/s |
| $\vec B$, $B$ | Campo magnético e respetivo módulo | T |
| $\theta$ | Ângulo entre velocidade e campo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_m$ | N | N | Não pedido isoladamente; cancela-se por igualdade com $F_c$. |
| $q$ | C | C | $+1,60217653\times10^{-19}$ (C1), (X) |
| $v$ | m/s | m/s | Velocidade local indeterminada na alínea a); simplificada na dedução. $v_f$ a calcular [5]. |
| $B$ | T | T | 🟧 [3] A calcular |
| $\theta$ | rad | ° | $90^\circ$ ✅ (1), (Y) |

### 3.2. Força centrípeta — `Formulário.pdf`, p. 1

Expressão original:

$$\boxed{F_c=m\frac{v^2}{R}}$$

Justificação: «trajetórias circulares» e massa ✅ (5), sob (Y). A força centrípeta designa a força resultante radial necessária para curvar a trajetória; **não é uma força adicional** à força magnética. É a própria força magnética que desempenha essa função dentro dos D.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da força centrípeta | N |
| $m$ | Massa da partícula | kg |
| $v$ | Módulo da velocidade no arco considerado | m/s |
| $R$ | Raio da trajetória naquele arco | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_c$ | N | N | Não pedido isoladamente; igual a $F_m$ em (Y). |
| $m$ | kg | kg | $3,34\times10^{-27}$ ✅ (5) |
| $v$ | m/s | m/s | Indeterminado na alínea a); simplificado na dedução. |
| $R$ | m | m | Raio local, indeterminado; o quociente $v/R$ será substituído por $\omega$. No último arco, $R_f$ a converter [4]. |

### 3.3. Velocidade angular e velocidade linear — `Formulário.pdf`, p. 1

Expressão original:

$$\boxed{\omega=\frac{v}{R}}$$

Justificação: «trajetórias circulares», «movimento de rotação» e raio do D ✅ (4). Aplicam-se (Y) e, no último arco, (Z). A velocidade angular mede a rapidez com que varia o ângulo; a velocidade linear mede a rapidez com que se percorre a trajetória em metros por segundo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Velocidade angular | rad/s |
| $v$ | Módulo da velocidade linear | m/s |
| $R$ | Raio da trajetória | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [2] A calcular |
| $v$ | m/s | m/s | Localmente indeterminado em a); 🟧 [5] $v_f$ a calcular em b). |
| $R$ | m | m | Raio local indeterminado em a); 🟧 [4] $R_f$ a converter em b), (Z). |

### 3.4. Relação entre velocidade angular e frequência — `Formulário.pdf`, p. 1

Expressão original:

$$\boxed{\omega=2\pi f}$$

Justificação: «sincronismo perfeito entre a frequência da tensão e a frequência do movimento de rotação» ✅ (2), «12 MHz» ✅ (3), condição (W). Uma volta corresponde a $2\pi$ radianos; a frequência indica o número de voltas equivalentes por segundo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Velocidade angular | rad/s |
| $f$ | Frequência de rotação | Hz = s$^{-1}$ |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [2] A calcular |
| $f$ | Hz | Hz | 12 MHz ✅ (3), converter [1]; (W) |
| $\pi$ | — | — | Constante matemática, conservar precisão |

### 3.5. Força eletromagnética de Lorentz — `Formulário.pdf`, p. 1 (interpretação)

Expressão original:

$$\boxed{\vec F_{em}=q\vec E+q\vec v\times\vec B}$$

Justificação: «Na fenda a partícula é acelerada pela ação do campo elétrico» e campo magnético nas cavidades. Aplica-se (Y): dentro dos D, $\vec E\approx\vec 0$; na fenda, o termo elétrico não é nulo durante a aceleração. A amplitude do campo elétrico não é necessária para as incógnitas pedidas.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C ou V/m |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | Não pedido; dentro dos D igual a $\vec F_m$ em (Y). |
| $q$ | C | C | $+e$ (C1), (X) |
| $\vec E$ | N/C | N/C | Aproximadamente zero nos D (Y); alternado na fenda, amplitude indeterminada. |
| $\vec v$ | m/s | m/s | Varia de arco para arco; $v_f$ a calcular [5]. |
| $\vec B$ | T | T | 🟧 [3] Módulo a calcular; direção perpendicular pela figura (1). |

## 4. Unidades escolhidas e cadeia de incógnitas

Utilizar exclusivamente unidades SI nos cálculos. As relações novas serão deduzidas algebricamente das fórmulas originais. Os prefixos SI são conversões, não novas fórmulas físicas.

| Ordem | Grandeza | Unidade escolhida | Alínea / finalidade | Estado inicial |
|---|---|---|---|---|
| 🟧 [1] | $f$ em Hz | Hz | a), conversão | A calcular |
| 🟧 [2] | $\omega$ | rad/s | a), frequência angular | A calcular |
| 🟧 [3] | $B$ | T | a), resposta | A calcular |
| 🟧 [4] | $R_f$ em m | m | b), conversão e hipótese do raio final | A calcular |
| 🟧 [5] | $v_f$ | m/s | b), resposta | A calcular |

## 5. Tabelas por objeto e região

### 5.1. Partícula — deuterão

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Massa | $m$ | ✅ (5) | Já no SI | $3,34\times10^{-27}\ \mathrm{kg}$ |
| Carga | $q$ | (C1), (X) | Identificação $q=+e$ | $+1,60217653\times10^{-19}\ \mathrm{C}$ |
| Ângulo entre velocidade e campo | $\theta$ | ✅ (1) | $90^\circ=\pi/2\ \mathrm{rad}$ | $90^\circ$ |
| Velocidade final | $v_f$ | 🟧 [5] | Relação $\omega=v/R$ | A calcular |

### 5.2. Cavidades D e região magnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Raio geométrico de cada D | $R_D$ | 53 cm ✅ (4) | Converter [4] | A calcular em m |
| Raio do último arco | $R_f$ | (Z) | Igual ao raio do D no modelo ideal | A calcular [4] |
| Campo magnético uniforme | $B$ | 🟧 [3] | Igualdade de forças e sincronismo | A calcular |
| Direção do campo | — | ✅ (1) | Leitura da figura | Perpendicular ao plano |

### 5.3. Fenda e sistema de tensão alternada

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Frequência da tensão | $f$ | 12 MHz ✅ (3) | Multiplicar pelo fator mega [1] | A calcular em Hz |
| Frequência da partícula | $f_{rot}$ | ✅ (2), (W) | Igual à da tensão | A calcular [1] |
| Velocidade angular | $\omega$ | 🟧 [2] | $2\pi f$ | A calcular |
| Campo elétrico na fenda | $\vec E$ | Alternado, enunciado | Amplitude não fornecida | Indeterminado; não necessário |

---

## 6. Resolução — alínea a) Intensidade do campo magnético

### 🟧 [1] Converter a frequência para Hz

**Objetivo:** colocar a frequência fornecida na unidade SI antes de aplicar a relação de velocidade angular.

**Relação de conversão (prefixos SI):**

$$1\ \mathrm{MHz}=10^6\ \mathrm{Hz}.$$

| Símbolo/grandeza | Unidade | Valor e origem |
|---|---|---|
| $f$ original | MHz | 12 ✅ (3) |
| Fator mega | Hz/MHz | $10^6$, `1_aula inicial.pdf`, p. 10, diap. 19 |
| $f$ no SI | Hz | A calcular [1] |

**Substituição e cálculo:**

$$f=12\ \mathrm{MHz}\times\frac{10^6\ \mathrm{Hz}}{1\ \mathrm{MHz}}=12\times10^6\ \mathrm{Hz}.$$

**Resultado [1]:**

$$\boxed{f=1,2\times10^7\ \mathrm{Hz}}$$

Pelo sincronismo (W), esta é também a frequência de rotação da partícula no modelo adotado. Utilizá-la em [2].

### 🟧 [2] Calcular a velocidade angular

**Objetivo:** relacionar a frequência de rotação com a rapidez angular, que permitirá eliminar a velocidade e o raio locais.

**Fórmula original — Formulário, p. 1:**

$$\omega=2\pi f.$$

Justificação: ✅ (2), ✅ (3), resultado [1] e (W).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $\omega$ | rad/s | A calcular [2] |
| $f$ | Hz | $12\times10^6$ [1] |
| $\pi$ | — | Constante matemática |

**Substituição:**

$$\omega=2\pi\times(12\times10^6\ \mathrm{s^{-1}}).$$

**Cálculos:**

$$\omega=24\pi\times10^6\ \mathrm{rad/s}$$

$$\omega=75\,398\,223,686155\ldots\ \mathrm{rad/s}.$$

**Resultado [2]:**

$$\boxed{\omega\approx7,53982237\times10^7\ \mathrm{rad/s}}$$

Conservar $24\pi\times10^6$ nos cálculos seguintes. A velocidade angular é a mesma em cada arco no modelo ideal, embora a velocidade linear aumente na fenda.

### 🟧 [3] Determinar a intensidade do campo magnético

**Objetivo:** descobrir que campo magnético produz a curvatura e a frequência de rotação exigidas.

**Fórmulas originais — Formulário, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

$$F_c=m\frac{v^2}{R}$$

$$\omega=\frac{v}{R}.$$

Justificação: movimento circular, ✅ (1), massa ✅ (5), frequência ✅ (2)–(3); hipóteses (X), (Y), (W).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $B$ | T | A calcular [3] |
| $F_m$ | N | Não calculada separadamente; igual a $F_c$ em (Y). |
| $F_c$ | N | Não calculada separadamente; igual a $F_m$. |
| $q$ | C | $+1,60217653\times10^{-19}$ (C1), (X) |
| $m$ | kg | $3,34\times10^{-27}$ ✅ (5) |
| $v$ | m/s | Velocidade local não nula; cancela-se um fator $v$. |
| $R$ | m | Raio local não nulo; substitui-se $v/R$ por $\omega$. |
| $\theta$ | rad (ou °) | $90^\circ=\pi/2$ ✅ (1) |
| $\omega$ | rad/s | $24\pi\times10^6$ [2] |

**Dedução algébrica antes da substituição numérica:**

Dentro de cada D, desprezando a força elétrica e as outras forças, a força magnética é radial e aponta para o centro do arco. O módulo do produto vetorial é:

$$F_m=\lvert q\rvertvB\sin\theta=\lvert q\rvertvB\sin90^\circ=\lvert q\rvertvB.$$

Para o movimento circular, é necessário que essa mesma força tenha o módulo da força centrípeta:

$$F_m=F_c.$$

Não se somam estas duas forças: são duas descrições da mesma força no presente modelo.

$$\lvert q\rvertvB=m\frac{v^2}{R}.$$

Dividimos ambos os membros por $v$ (nos arcos, $v\neq0$):

$$\lvert q\rvertB=m\frac{v}{R}.$$

Como $\omega=v/R$:

$$\lvert q\rvertB=m\omega.$$

Isolando $B$ (e $\lvert q\rvert\neq0$):

$$\boxed{B=\frac{m\omega}{\lvert q\rvert}}.$$

Esta **não é uma nova fórmula física introduzida de fora do formulário**. É o resultado da combinação das três expressões originais, nas condições descritas. Também podemos escrever $B=2\pi mf/\lvert q\rvert$ substituindo a fórmula $\omega=2\pi f$.

**Substituição:**

$$B=\frac{(3,34\times10^{-27}\ \mathrm{kg})(24\pi\times10^6\ \mathrm{rad/s})}{1,60217653\times10^{-19}\ \mathrm{C}}.$$

**Cálculos:**

$$B=\frac{3,34\times24\pi}{1,60217653}\times10^{-27+6-(-19)}\ \frac{\mathrm{kg}}{\mathrm{C\,s}}$$

$$B=\frac{3,34\times24\pi}{1,60217653}\times10^{-2}\ \mathrm{T}$$

$$B=1,571799751\ldots\ \mathrm{T}.$$

O radiano é adimensional. A unidade $\mathrm{kg/(C\,s)}$ é equivalente a tesla (ver secção 8).

**Resultado [3] — resposta final da alínea a):**

$$\boxed{B\approx1,6\ \mathrm{T}}$$

**Comparação com o professor:** coincide com $B\simeq1,6\ \mathrm{T}$.

O raio de 53 cm não entra nesta alínea: foi eliminado através da relação $v/R=\omega$. A massa, a carga e a frequência determinam o campo necessário. O valor do raio será utilizado na alínea b).

---

## 7. Resolução — alínea b) Velocidade final conseguida

### 🟧 [4] Converter o raio do D e identificar o raio final

**Objetivo:** obter o raio máximo do movimento em metros. Pela hipótese (Z), o último arco útil tem o raio do D.

**Relação de conversão (prefixos SI):**

$$1\ \mathrm{cm}=10^{-2}\ \mathrm{m}.$$

| Símbolo/grandeza | Unidade | Valor e origem |
|---|---|---|
| $R_D$ | cm | 53 ✅ (4) |
| Fator centi | m/cm | $10^{-2}$, `1_aula inicial.pdf`, p. 10, diap. 19 |
| $R_f$ | m | A calcular [4], $R_f=R_D$ por (Z) |

**Substituição e cálculo:**

$$R_f=R_D=53\ \mathrm{cm}\times\frac{10^{-2}\ \mathrm{m}}{1\ \mathrm{cm}}=53\times10^{-2}\ \mathrm{m}.$$

**Resultado [4]:**

$$\boxed{R_f=0,53\ \mathrm{m}}$$

Este é o raio máximo ideal, e não o diâmetro. Não se divide 53 cm por dois.

### 🟧 [5] Calcular a velocidade linear final

**Objetivo:** determinar o módulo da velocidade no último arco.

**Fórmula original — Formulário, p. 1:**

$$\omega=\frac{v}{R}.$$

Isolamos a velocidade:

$$v=\omega R.$$

No último arco, com (Z): $v_f=\omega R_f$.

Justificação: movimento circular e sincronismo ✅ (2), frequência ✅ (3) e raio ✅ (4); hipóteses (Y), (Z), (W).

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $v_f$ | m/s | A calcular [5] |
| $\omega$ | rad/s | $24\pi\times10^6$ [2] |
| $R_f$ | m | $0,53$ [4] |

**Substituição:**

$$v_f=(24\pi\times10^6\ \mathrm{rad/s})(0,53\ \mathrm{m}).$$

**Cálculos:**

$$v_f=12,72\pi\times10^6\ \mathrm{m/s}$$

$$v_f=39\,961\,058,553662\ldots\ \mathrm{m/s}$$

$$v_f=3,996105855\ldots\times10^7\ \mathrm{m/s}.$$

**Resultado [5] — resposta final da alínea b):**

$$\boxed{v_f\approx4,0\times10^7\ \mathrm{m/s}}$$

**Comparação com o professor:** o resultado fornecido é $3,99\times10^7\ \mathrm{m/s}$. O valor obtido com precisão integral é $3,9961\ldots\times10^7$. A diferença é cerca de 0,15%, compatível com truncagem ou arredondamentos intermédios. A três algarismos significativos, o arredondamento correto do nosso cálculo é $4,00\times10^7\ \mathrm{m/s}$; a dois, $4,0\times10^7\ \mathrm{m/s}$, de acordo com os dados 12 MHz e 53 cm. Não se altera artificialmente o cálculo para reproduzir a última casa do professor.

A direção instantânea da velocidade é tangente à trajetória no ponto de saída. A posição e o sentido absolutos da extração não são pedidos nem suficientemente especificados pelo enunciado. O módulo acima é o máximo ideal com o raio útil adotado.

---

## 8. Verificação e interpretação física

### 8.1. Unidades

| Expressão | Verificação dimensional | Resultado |
|---|---|---|
| $\omega=2\pi f$ | $\mathrm{s^{-1}}$; radiano adimensional | rad/s |
| $B=m\omega/\lvert q\rvert$ | $\mathrm{kg/(C\,s)}=\mathrm{N/(C\,m/s)}$ | T |
| $v_f=\omega R_f$ | $\mathrm{s^{-1}\,m}$ | m/s |

A equivalência da unidade tesla é também apresentada em `aula_6_7.pdf`, p. 2, diapositivo 6.

### 8.2. Confirmação cruzada das duas respostas

A partir das mesmas fórmulas originais, a igualdade $\lvert q\rvertvB=mv^2/R$ permite obter, para $v\neq0$:

$$v=\frac{\lvert q\rvertBR}{m}.$$

| Símbolo | Unidade SI | Valor e origem |
|---|---|---|
| $v$ | m/s | Verificar [5] |
| $q$ | C | $+1,60217653\times10^{-19}$ (C1), (X) |
| $B$ | T | $1,571799751\ldots$ [3], não arredondado |
| $R$ | m | 0,53 [4], (Z) |
| $m$ | kg | $3,34\times10^{-27}$ ✅ (5) |

Substituindo:

$$v=\frac{(1,60217653\times10^{-19}\ \mathrm{C})(1,571799751\ldots\ \mathrm{T})(0,53\ \mathrm{m})}{3,34\times10^{-27}\ \mathrm{kg}}$$

$$v\approx3,996105855\times10^7\ \mathrm{m/s}.$$

Reproduz [5]. Trata-se de uma confirmação algébrica e numérica cruzada, não de uma lei física independente.

### 8.3. Sentidos, aceleração e conservação da energia

No desenho, o campo magnético sai do plano e o deuterão tem carga positiva. Por exemplo, quando a velocidade aponta para a direita, a regra da mão direita aplicada a $\vec v\times\vec B$ dá uma força para baixo, como exige uma rotação horária. Em cada arco, a força aponta para o respetivo centro. A sebenta `aula_6_7.pdf`, p. 2, diapositivos 7–8, sustenta esta interpretação.

A força magnética não aumenta o módulo da velocidade dentro de cada D; altera a direção do movimento. É a parcela elétrica da força de Lorentz que permite aumentar a velocidade na fenda. O campo elétrico tem de inverter o seu sentido entre travessias sucessivas para acelerar a partícula em ambas. No sincronismo fundamental indicado, uma meia-volta corresponde a metade de um período da tensão: por isso não é preciso duplicar a frequência do gerador.

Quando a velocidade aumenta de um arco para o seguinte, o raio aumenta também, mantendo-se $v/R=\omega$ no modelo clássico. A trajetória global é uma sequência de arcos crescentes e não uma única circunferência de raio fixo.

### 8.4. Limite do modelo clássico

Compare-se a velocidade final [5] com a velocidade da luz (C2), apenas como comparação de grandezas na mesma unidade:

$$\frac{v_f}{c}=\frac{3,996105855\times10^7\ \mathrm{m/s}}{3,0\times10^8\ \mathrm{m/s}}\approx0,133.$$

O valor representa aproximadamente 13,3% de $c$. É inferior à velocidade da luz, mas não é desprezável face a esta; efeitos relativistas podem tornar-se relevantes para a precisão do sincronismo num ciclotrão real. As fórmulas clássicas do formulário não incluem essa correção, pelo que não a introduzimos. Os resultados são os do modelo ideal de exame, condicionados por (X)–(W).

## 9. Resumo para o exame

| Pergunta | O que identificar |
|---|---|
| **Matéria?** | «Campo magnético uniforme», «trajetórias circulares», «sincronismo perfeito» e «frequência de 12 MHz»: força magnética, força centrípeta e movimento circular. |
| **Fórmulas?** | $\vec F_m=q\vec v\times\vec B$ e $F_c=mv^2/R$ porque a força magnética curva a trajetória; $\omega=v/R$ e $\omega=2\pi f$ porque existe rotação sincronizada. Todas no formulário, p. 1. |
| **Hipóteses?** | Deuterão $q=+e$ (X), movimento clássico sem outras forças nos D (Y), raio final igual ao do D (Z), sincronismo fundamental (W). |
| **Alínea a)** | 🟧 [3] $B\approx1,6\ \mathrm{T}$ — coincide com o professor. |
| **Alínea b)** | 🟧 [5] $v_f\approx4,0\times10^7\ \mathrm{m/s}$ — diferença de arredondamento/truncagem relativamente a $3,99\times10^7$. |

**O que memorizar?**

1. Reconhecer que a força magnética é perpendicular à velocidade e, neste caso, desempenha a função centrípeta.
2. Igualar $\lvert q\rvertvB=mv^2/R$ apenas quando o campo magnético é a força radial resultante e a velocidade é perpendicular a ele.
3. Usar $v/R=\omega$ e $\omega=2\pi f$ para deduzir $B=m\omega/\lvert q\rvert$; não é necessário decorar esta expressão derivada.
4. Converter MHz para Hz e cm para m antes de substituir.
5. Não confundir frequência angular (rad/s) com frequência (Hz), velocidade linear (m/s) nem raio (m).
6. O campo magnético curva; o campo elétrico na fenda acelera. A velocidade final é obtida no raio máximo útil, não no início.

## 10. Ficheiros e visualização no VS Code

O PNG `Esquema_Exercicio_03.png` deve permanecer na mesma pasta que este Markdown. Extraia o ZIP completo e abra o `.md` no VS Code. Pressione `Ctrl + Shift + V` para a pré-visualização (com o suporte de matemática Markdown/KaTeX ativado). O esquema utiliza caminho relativo e as equações utilizam delimitadores `$...$` e `$$...$$`.

A integridade dos ficheiros, a abertura do PNG e a correspondência entre os nomes no ZIP podem ser verificadas localmente. A interface da instalação do VS Code e a pré-visualização do ChatGPT no computador do aluno não foram testadas diretamente.
