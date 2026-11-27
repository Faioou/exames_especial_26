![alt text](image-5.png)
![alt text](image-4.png)

**Física Aplicada — Temática 3: Eletromagnetismo (aulas 6 e 7).**

## 1. Leitura do esboço visual

O corpo tem carga positiva e está simultaneamente sujeito a um campo elétrico e a um campo magnético. A figura original acima representa os vetores conhecidos em perspetiva, separadamente para facilitar a leitura; as escalas de grandezas com unidades diferentes não são comparáveis. As linhas tracejadas coloridas representam a composição dos vetores conhecidos. A origem é escolhida na posição inicial do corpo, sem necessidade de conhecer as suas coordenadas absolutas.

As incógnitas 🟧 [1] a [7] encontram-se na legenda inferior porque são todas grandezas relativas à mesma partícula e ao mesmo instante. Os seus sentidos ainda não são pressupostos. Não existe fio condutor, espira ou fonte especificada: os dois campos são fornecidos diretamente. A gravidade só é incluída na alínea c).

### Enunciado

> Um corpo de massa 0,3 kg e com uma carga de 3 C fica sujeito a um campo elétrico $\vec E=-\hat i-3\hat j\,(NC^{-1})$ e a um campo magnético $\vec B=\hat i-2\hat j+3\hat k\,(T)$.
>
> a) Sabendo que o corpo possui uma velocidade $\vec v=3\hat i\,(ms^{-1})$, qual a força magnética a que o corpo fica sujeito no instante inicial?
>
> b) Qual a força eletromagnética aplicada na partícula?
>
> c) Se considerasse o efeito da gravidade $\vec g=-10\hat k\,(ms^{-2})$, qual seria a aceleração do corpo?

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «massa 0,3 kg» | ✅ (1) $m=0,3\ \mathrm{kg}$ | Permite relacionar força resultante com aceleração na segunda lei de Newton, alínea c). |
| «carga de 3 C» | ✅ (2) $q=+3\ \mathrm C$; o número é positivo | A força elétrica depende da carga; a força magnética também. Não é a carga elementar. |
| «campo elétrico $\vec E=-\hat i-3\hat j$» | ✅ (3) $\vec E=(-1,-3,0)\ \mathrm{N/C}$ | Justifica a parcela $q\vec E$ da força eletromagnética. |
| «campo magnético $\vec B=\hat i-2\hat j+3\hat k$» | ✅ (4) $\vec B=(1,-2,3)\ \mathrm T$ | O campo já é dado; não se calcula por Biot-Savart. Participa na força magnética. |
| «velocidade $\vec v=3\hat i$» | ✅ (5) $\vec v=(3,0,0)\ \mathrm{m/s}$ | Uma carga em movimento num campo magnético está sujeita a $q\vec v\times\vec B$. |
| «força magnética […] no instante inicial» | 🟧 [2] $\vec F_m$ — a calcular | Usa-se a velocidade inicial e o campo nesse instante; calcula-se primeiro o produto vetorial [1]. |
| «força eletromagnética aplicada na partícula» | 🟧 [4] $\vec F_{em}$ — a calcular | Soma vetorial das forças elétrica [3] e magnética [2]. |
| «efeito da gravidade $\vec g=-10\hat k$» | ✅ (6) $\vec g=(0,0,-10)\ \mathrm{m/s^2}$ | A força gravítica [5] deve ser incluída na força total [6] da alínea c). |
| «qual seria a aceleração do corpo?» | 🟧 [7] $\vec a$ — a calcular | Segunda lei de Newton aplicada à força total. |

**Atenção:** os componentes omitidos nas expressões vetoriais são zero. Por exemplo, o campo elétrico não tem componente em $z$; a velocidade não tem componentes em $y$ nem em $z$. Os vetores já estão escritos nas unidades SI. Não são necessárias conversões numéricas.

### 2.1. Conceitos confirmados nas sebentas do professor

- **1_aula inicial.pdf**, p. 5 do PDF, diapositivo 9: uma grandeza vetorial tem intensidade, direção e sentido, além da unidade. Uma grandeza escalar tem valor e unidade.
- **2_3_aulas_cargas_campos_potencial.pdf**, p. 7, diapositivo 14, e p. 9, diapositivo 17: relação entre campo elétrico e força elétrica sobre uma carga; uma carga positiva sofre uma força elétrica no sentido do campo.
- **aula_6_7.pdf**, p. 2, diapositivos 6 e 7: a força magnética é perpendicular ao plano da velocidade e do campo magnético. O professor apresenta a regra da mão direita e o cálculo por determinante para determinar a orientação.
- **aula_6_7.pdf**, p. 2, diapositivo 8: a força magnética não altera a intensidade da velocidade por si só, pois é perpendicular à velocidade; pode alterar a trajetória.
- **aula_6_7.pdf**, p. 3, diapositivo 11: força de Lorentz, isto é, soma das parcelas elétrica e magnética.

As páginas indicadas são as páginas físicas dos PDFs, não os números dos diapositivos. As fórmulas físicas de partida são exclusivamente as do Formulário.pdf. O determinante, a decomposição em componentes e a álgebra vetorial são ferramentas matemáticas, não novas leis físicas.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano ortonormado destro: $\hat i,\hat j,\hat k$ são versores de $+x,+y,+z$ | Notação vetorial habitual usada no enunciado | Fixar inequivocamente os sinais do produto vetorial. |
| (Y) | Os campos e a velocidade fornecidos são avaliados no instante inicial em que está o corpo | A alínea a) pede expressamente esse instante e b), c) não indicam outro | Utilizar os mesmos dados nas três alíneas, sem presumir que a velocidade permanece constante. |
| (Z) | Modelo de partícula de massa e carga dadas, sem outras forças externas além das indicadas | Não são referidos contactos, resistência do meio ou outras interações | Somar apenas as forças elétrica e magnética e, em c), a gravítica. |
| (W) | Aplicação da mecânica clássica, em referencial inercial; $\vec g$ é a aceleração que a gravidade produziria isoladamente | O formulário fornece a segunda lei de Newton e o enunciado dá $\vec g$ | Deduzir a força gravítica e determinar a aceleração instantânea. |

**Não se presume** que os campos sejam uniformes em todo o espaço ou que a aceleração seja constante ao longo do tempo. Só precisamos dos valores locais no instante considerado. A gravidade não pertence à força eletromagnética; na alínea c) acrescenta-se à força total. Não substituímos $g=10\ \mathrm{m/s^2}$ por $9,81$, porque o valor a utilizar vem diretamente do enunciado ✅ (6).

## 4. Fórmulas do formulário, símbolos, unidades e incógnitas

### 4.1. Fórmula 1 — Força magnética sobre uma carga em movimento

**Formulário.pdf, p. 1 — expressão original:**

$$
\boxed{\vec F_m=q\vec v\times\vec B}
$$

**Justificação:** «carga de 3 C» ✅ (2), «campo magnético» ✅ (4) e «velocidade» ✅ (5), juntamente com o pedido de força magnética. Aplicam-se (X), (Y) e o modelo de partícula (Z). A sebenta das aulas 6 e 7, p. 2, diapositivos 6–7, fundamenta a interpretação e o determinante.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$ | Força magnética | N |
| $q$ | Carga elétrica com sinal | C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$ | N | N | 🟧 [2] A calcular |
| $q$ | C | C | $+3$ ✅ (2) |
| $\vec v$ | m/s | m/s | $(3,0,0)$ ✅ (5) |
| $\vec B$ | T | T | $(1,-2,3)$ ✅ (4) |
| $\vec v\times\vec B$ | $(\mathrm{m/s})\,\mathrm T=\mathrm{N/C}$ | N/C | 🟧 [1] A calcular — produto matemático intermédio |

O símbolo $\times$ indica **produto vetorial**, que devolve outro vetor, e não a multiplicação habitual entre números. Uma simples multiplicação dos módulos perderia os sinais e as direções solicitadas.

### 4.2. Fórmula 2 — Força elétrica

**Formulário.pdf, p. 1 — expressão original:**

$$
\boxed{\vec F=q\vec E}
$$

Usaremos $\vec F_e$ para identificar inequivocamente essa força elétrica; é apenas uma mudança de notação.

**Justificação:** «carga de 3 C» ✅ (2) e «campo elétrico» ✅ (3). Necessária para a parcela elétrica da força eletromagnética da alínea b). Aplicam-se (X), (Y) e (Z). Sebenta 2_3_aulas_cargas_campos_potencial.pdf, p. 7, diapositivo 14.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_e$ | Força elétrica | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_e$ | N | N | 🟧 [3] A calcular |
| $q$ | C | C | $+3$ ✅ (2) |
| $\vec E$ | N/C | N/C | $(-1,-3,0)$ ✅ (3) |

### 4.3. Fórmula 3 — Força eletromagnética (força de Lorentz)

**Formulário.pdf, p. 1 — expressão original:**

$$
\boxed{\vec F_{em}=q\vec E+q\vec v\times\vec B}
$$

**Justificação:** «força eletromagnética», com uma carga ✅ (2) sujeita simultaneamente a um campo elétrico ✅ (3) e a um campo magnético ✅ (4), em movimento ✅ (5). Aplicam-se (X), (Y) e (Z). Sebenta aula_6_7.pdf, p. 3, diapositivo 11.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_{em}$ | Força eletromagnética resultante | N |
| $q$ | Carga elétrica | C |
| $\vec E$ | Campo elétrico | N/C |
| $\vec v$ | Velocidade | m/s |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_{em}$ | N | N | 🟧 [4] A calcular |
| $q$ | C | C | $+3$ ✅ (2) |
| $\vec E$ | N/C | N/C | $(-1,-3,0)$ ✅ (3) |
| $\vec v$ | m/s | m/s | $(3,0,0)$ ✅ (5) |
| $\vec B$ | T | T | $(1,-2,3)$ ✅ (4) |
| $q\vec E=\vec F_e$ | N | N | 🟧 [3] A calcular |
| $q\vec v\times\vec B=\vec F_m$ | N | N | 🟧 [2] A calcular |

### 4.4. Fórmula 4 — Segunda lei de Newton

**Formulário.pdf, p. 1 — expressão original:**

$$
\boxed{\sum_i\vec F_i=m\vec a}
$$

**Justificação:** «massa 0,3 kg» ✅ (1), «efeito da gravidade» ✅ (6) e pedido da aceleração na alínea c). Aplicam-se (X), (Y), (Z) e (W).

Se considerarmos isoladamente a gravidade, a aceleração será $\vec g$ por definição. Aplicando a mesma lei de Newton a esse caso, deduzimos $\vec F_g=m\vec g$. Não se introduz uma lei física adicional fora do formulário. Na presença das três forças, a soma vetorial será $\vec F_{total}=\vec F_{em}+\vec F_g$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_i$ | Cada força que atua no corpo | N |
| $i$ (índice) | Identifica cada força da soma; não é o versor $\hat i$ | — |
| $\sum_i\vec F_i=\vec F_{total}$ | Força total | N |
| $m$ | Massa | kg |
| $\vec a$ | Aceleração resultante | m/s² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $m$ | kg | kg | $0,3$ ✅ (1) |
| $\vec a$ | m/s² | m/s² | 🟧 [7] A calcular |
| $\vec g$ | m/s² | m/s² | $(0,0,-10)$ ✅ (6); usado na dedução |
| $\vec F_g$ | N | N | 🟧 [5] A calcular |
| $\vec F_{em}$ | N | N | 🟧 [4] A calcular |
| $\sum_i\vec F_i$ | N | N | 🟧 [6] A calcular |
| $i$ | — | — | Índice: elétrica, magnética, gravítica |

## 5. Tabelas por objeto, campos e sistema

### 5.1. Corpo (partícula)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Massa | $m$ | $0,3\ \mathrm{kg}$ ✅ (1) | Já em SI | $0,3\ \mathrm{kg}$ |
| Carga | $q$ | $3\ \mathrm C$ ✅ (2) | Identificar sinal positivo | $+3\ \mathrm C$ |
| Velocidade | $\vec v$ | $3\hat i\ \mathrm{m/s}$ ✅ (5) | Completar componentes nulas | $(3,0,0)\ \mathrm{m/s}$ |
| Aceleração | $\vec a$ | 🟧 [7] | Segunda lei de Newton | A calcular |

### 5.2. Região dos campos no instante inicial

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Campo elétrico | $\vec E$ | $-\hat i-3\hat j$ ✅ (3) | Acrescentar $E_z=0$ | $(-1,-3,0)\ \mathrm{N/C}$ |
| Campo magnético | $\vec B$ | $\hat i-2\hat j+3\hat k$ ✅ (4) | Já em SI | $(1,-2,3)\ \mathrm T$ |
| Aceleração gravítica | $\vec g$ | $-10\hat k$ ✅ (6) | Acrescentar $g_x=g_y=0$ | $(0,0,-10)\ \mathrm{m/s^2}$ |

### 5.3. Interações e sistema resultante

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Produto vetorial intermédio | $\vec v\times\vec B$ | 🟧 [1] | Determinante | A calcular |
| Força magnética | $\vec F_m$ | 🟧 [2] | Multiplicar [1] por $q$ | A calcular |
| Força elétrica | $\vec F_e$ | 🟧 [3] | Multiplicar $\vec E$ por $q$ | A calcular |
| Força eletromagnética | $\vec F_{em}$ | 🟧 [4] | Somar [2] e [3] | A calcular |
| Força gravítica | $\vec F_g$ | 🟧 [5] | Multiplicar $\vec g$ por $m$ | A calcular |
| Força total | $\vec F_{total}$ | 🟧 [6] | Somar [4] e [5] | A calcular |
| Aceleração | $\vec a$ | 🟧 [7] | Dividir [6] pela massa | A calcular |

**Cadeia de cálculo:** alínea a) [1] → [2]; alínea b) [3] → [4]; alínea c) [5] → [6] → [7].

## 6. Resolução passo a passo

# Alínea a) Força magnética no instante inicial

### 🟧 [1] Calcular o produto vetorial da velocidade com o campo magnético

**Objetivo:** determinar o vetor intermédio necessário para calcular a força magnética, sem perder os sinais das componentes.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

O produto vetorial está dentro da fórmula. Vamos calculá-lo primeiro. De acordo com a abordagem matemática indicada na sebenta aula_6_7.pdf, p. 2, diapositivo 7, podemos usar o determinante:

$$
\vec v\times\vec B=
\begin{vmatrix}
\hat i&\hat j&\hat k\\
v_x&v_y&v_z\\
B_x&B_y&B_z
\end{vmatrix}
$$

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | 🟧 [2] A calcular depois |
| $q$ | C | $+3$ ✅ (2); só usado no passo [2] |
| $\vec v$ | m/s | $(3,0,0)$ ✅ (5) |
| $\vec B$ | T | $(1,-2,3)$ ✅ (4) |
| $v_x$ | m/s | $3$ ✅ (5) |
| $v_y,v_z$ | m/s | $0,0$ ✅ (5), componentes omitidas |
| $B_x$ | T | $1$ ✅ (4) |
| $B_y$ | T | $-2$ ✅ (4) |
| $B_z$ | T | $3$ ✅ (4) |
| $\hat i,\hat j,\hat k$ | Adimensional | Versores do referencial (X) |
| $\vec v\times\vec B$ | $(\mathrm{m/s})\,\mathrm T$ | 🟧 [1] A calcular |

**3. Substituição**

Colocamos os números da velocidade na segunda linha e os do campo magnético na terceira. As unidades de cada linha são respetivamente m/s e T.

$$
\vec v\times\vec B=
\begin{vmatrix}
\hat i&\hat j&\hat k\\
3&0&0\\
1&-2&3
\end{vmatrix}\,(\mathrm{m/s})\,\mathrm T
$$

**4. Cálculos**

Ao desenvolver o determinante pela primeira linha, os sinais dos cofatores são **mais, menos, mais**. A componente de $\hat j$ tem um sinal negativo à frente do seu menor; não se deve esquecê-lo.

$$
\begin{aligned}
\vec v\times\vec B={}&[0\times3-0\times(-2)]\hat i\\
&-[3\times3-0\times1]\hat j\\
&+[3\times(-2)-0\times1]\hat k
\end{aligned}
$$

Os coeficientes anteriores multiplicam a unidade comum $(\mathrm{m/s})\,\mathrm T$.

| Componente | Operação | Resultado |
|---|---|---:|
| $x$ | $0\times3-0\times(-2)$ | $0$ |
| $y$ | $-(9-0)$ | $-9$ |
| $z$ | $-6-0$ | $-6$ |

**5. Resultado [1]**

$$
\boxed{\vec v\times\vec B=(-9\hat j-6\hat k)\,(\mathrm{m/s})\,\mathrm T}
$$

O produto tem componentes negativas em $y$ e $z$ e não tem componente em $x$. Ainda **não é uma força**, pois falta multiplicar pela carga. A sua unidade é equivalente a N/C, como se confirma pela relação de unidades do campo magnético apresentada na sebenta, p. 2, diapositivo 6.

**6. Ligação ao próximo passo:** utilizar [1] na fórmula da força magnética.

### 🟧 [2] Calcular a força magnética

**Objetivo:** obter a resposta vetorial da alínea a).

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\vec F_m=q\vec v\times\vec B
$$

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | 🟧 [2] A calcular |
| $q$ | C | $+3$ ✅ (2) |
| $\vec v$ | m/s | $(3,0,0)$ ✅ (5) |
| $\vec B$ | T | $(1,-2,3)$ ✅ (4) |
| $\vec v\times\vec B$ | N/C | $(0,-9,-6)$ 🟧 [1] |

**3. Substituição**

$$
\vec F_m=(+3\ \mathrm C)\left[(0\hat i-9\hat j-6\hat k)\ \mathrm{N/C}\right]
$$

**4. Cálculos**

Multiplicamos o escalar $+3$ por cada componente do vetor:

$$
\begin{aligned}
F_{m,x}&=3\times0=0\ \mathrm N\\
F_{m,y}&=3\times(-9)=-27\ \mathrm N\\
F_{m,z}&=3\times(-6)=-18\ \mathrm N
\end{aligned}
$$

A unidade resulta de $\mathrm C\times\mathrm{N/C}=\mathrm N$.

**5. Resultado [2]**

$$
\boxed{\vec F_m=(-27\hat j-18\hat k)\ \mathrm N}
$$

**Confirmação geométrica do sentido:** pela regra da mão direita para os versores de uma base destra (X), $\hat i\times\hat i=\vec0$, $\hat i\times\hat j=\hat k$ e $\hat i\times\hat k=-\hat j$. O produto vetorial é distributivo:

$$
\begin{aligned}
(3\hat i)\times(\hat i-2\hat j+3\hat k)
&=3(\hat i\times\hat i)-6(\hat i\times\hat j)+9(\hat i\times\hat k)\\
&=0-6\hat k-9\hat j.
\end{aligned}
$$

Como $q$ é positivo, o sentido não se inverte. A força está no plano $yz$, com componentes no sentido negativo de ambos os eixos. A componente $B_x$, apesar de existir, não contribui, pois é paralela à velocidade. Não se confunde o campo $\vec B$ com a força $\vec F_m$.

### Resposta final da alínea a)

$$
\boxed{\vec F_m=-27\hat j-18\hat k\quad(\mathrm N)}
$$

**Comparação com o professor:** coincide exatamente, incluindo os sinais e a ausência de componente em $x$.

**6. Ligação:** [2] será reutilizada na força eletromagnética da alínea b).

---

# Alínea b) Força eletromagnética aplicada na partícula

### 🟧 [3] Calcular a força elétrica

**Objetivo:** obter a segunda parcela da força de Lorentz.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\vec F=q\vec E\qquad(\text{aqui }\vec F=\vec F_e)
$$

Justifica-se por ✅ (2), ✅ (3) e (Y), (Z).

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_e$ | N | 🟧 [3] A calcular |
| $q$ | C | $+3$ ✅ (2) |
| $\vec E$ | N/C | $(-1,-3,0)$ ✅ (3) |

**3. Substituição**

$$
\vec F_e=(+3\ \mathrm C)\left[(-\hat i-3\hat j+0\hat k)\ \mathrm{N/C}\right]
$$

**4. Cálculos**

$$
\begin{aligned}
\vec F_e&=[3(-1)\hat i+3(-3)\hat j+3(0)\hat k]\ \mathrm N\\
&=(-3\hat i-9\hat j)\ \mathrm N
\end{aligned}
$$

**5. Resultado [3]**

$$
\boxed{\vec F_e=(-3\hat i-9\hat j)\ \mathrm N}
$$

Como a carga é positiva, a força elétrica tem o mesmo sentido do campo elétrico. Tem componentes negativas em $x$ e $y$ e nenhuma em $z$.

**6. Ligação:** já temos [2] e [3]; podemos calcular a força eletromagnética.

### 🟧 [4] Calcular a força eletromagnética

**Objetivo:** somar vetorialmente as forças elétrica e magnética.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\vec F_{em}=q\vec E+q\vec v\times\vec B
$$

Das fórmulas 1 e 2 do formulário e dos resultados [2] e [3], reconhecemos cada parcela:

$$
\boxed{\vec F_{em}=\vec F_e+\vec F_m}
$$

É uma substituição algébrica, não uma nova lei física. A gravidade não faz parte da força de Lorentz.

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_{em}$ | N | 🟧 [4] A calcular |
| $q$ | C | $+3$ ✅ (2), já incluído em [2] e [3] |
| $\vec E$ | N/C | $(-1,-3,0)$ ✅ (3) |
| $\vec v$ | m/s | $(3,0,0)$ ✅ (5) |
| $\vec B$ | T | $(1,-2,3)$ ✅ (4) |
| $\vec F_e=q\vec E$ | N | $(-3,-9,0)$ 🟧 [3] |
| $\vec F_m=q\vec v\times\vec B$ | N | $(0,-27,-18)$ 🟧 [2] |

**3. Substituição**

$$
\vec F_{em}=(-3\hat i-9\hat j+0\hat k)\ \mathrm N+(0\hat i-27\hat j-18\hat k)\ \mathrm N
$$

**4. Cálculos**

Somamos somente as componentes relativas ao mesmo eixo.

| Eixo | Força elétrica [3] | Força magnética [2] | Operação | Componente resultante |
|---|---:|---:|---|---:|
| $x$ | $-3\ \mathrm N$ | $0\ \mathrm N$ | $-3+0$ | $-3\ \mathrm N$ |
| $y$ | $-9\ \mathrm N$ | $-27\ \mathrm N$ | $-9-27$ | $-36\ \mathrm N$ |
| $z$ | $0\ \mathrm N$ | $-18\ \mathrm N$ | $0-18$ | $-18\ \mathrm N$ |

**5. Resultado [4]**

$$
\boxed{\vec F_{em}=(-3\hat i-36\hat j-18\hat k)\ \mathrm N}
$$

A força eletromagnética tem componentes negativas nos três eixos. Em $y$, as duas forças reforçam-se; não se anulam.

### Resposta final da alínea b)

$$
\boxed{\vec F_{em}=-3\hat i-36\hat j-18\hat k\quad(\mathrm N)}
$$

**Comparação com o professor:** coincide exatamente.

**6. Ligação:** na alínea c), adicionaremos a força gravítica à força eletromagnética [4].

---

# Alínea c) Aceleração do corpo considerando a gravidade

### 🟧 [5] Calcular a força gravítica (peso)

**Objetivo:** transformar a aceleração gravítica fornecida numa força, antes de a somar às forças elétricas e magnéticas. Não podemos somar diretamente newtons a m/s².

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

Considerando, para identificar a contribuição gravítica, apenas a gravidade (W), $\sum_i\vec F_i=\vec F_g$ e $\vec a=\vec g$. Por definição de $\vec g$, deduzimos:

$$
\boxed{\vec F_g=m\vec g}
$$

Esta dedução usa exclusivamente a segunda lei de Newton; não necessita da lei da gravitação universal, da massa da Terra nem de distâncias.

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\sum_i\vec F_i=\vec F_g$ (gravidade isolada) | N | 🟧 [5] A calcular |
| $i$ | — | Índice da única força nesta dedução |
| $m$ | kg | $0,3$ ✅ (1) |
| $\vec a=\vec g$ (gravidade isolada) | m/s² | $(0,0,-10)$ ✅ (6), (W) |

**3. Substituição**

$$
\vec F_g=(0,3\ \mathrm{kg})(-10\hat k\ \mathrm{m/s^2})
$$

**4. Cálculos**

$$
\vec F_g=0,3\times(-10)\hat k\ \mathrm{kg\,m/s^2}
$$

$$
\vec F_g=-3\hat k\ \mathrm N
$$

**5. Resultado [5]**

$$
\boxed{\vec F_g=-3\hat k\ \mathrm N}
$$

O peso atua exclusivamente no sentido negativo do eixo $z$. A sua intensidade é positiva (3 N), embora a componente seja negativa.

**6. Ligação:** somar o peso [5] à força eletromagnética [4].

### 🟧 [6] Calcular a força total incluindo a gravidade

**Objetivo:** determinar o vetor de força resultante de todas as interações consideradas.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

A soma do primeiro membro, segundo (Z), inclui a força elétrica, a força magnética e a gravítica. As duas primeiras já estão incluídas em [4].

$$
\vec F_{total}=\vec F_e+\vec F_m+\vec F_g
=\vec F_{em}+\vec F_g
$$

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\sum_i\vec F_i=\vec F_{total}$ | N | 🟧 [6] A calcular |
| $i$ | — | Índice das forças elétrica, magnética e gravítica |
| $\vec F_e$ | N | $(-3,-9,0)$ 🟧 [3] |
| $\vec F_m$ | N | $(0,-27,-18)$ 🟧 [2] |
| $\vec F_{em}$ | N | $(-3,-36,-18)$ 🟧 [4] |
| $\vec F_g$ | N | $(0,0,-3)$ 🟧 [5] |
| $m$ | kg | $0,3$ ✅ (1), a usar no próximo passo |
| $\vec a$ | m/s² | 🟧 [7] A calcular depois |

**3. Substituição**

$$
\vec F_{total}=(-3\hat i-36\hat j-18\hat k)\ \mathrm N+(0\hat i+0\hat j-3\hat k)\ \mathrm N
$$

**4. Cálculos**

$$
\begin{aligned}
\vec F_{total}&=[(-3+0)\hat i+(-36+0)\hat j+(-18-3)\hat k]\ \mathrm N\\
&=(-3\hat i-36\hat j-21\hat k)\ \mathrm N
\end{aligned}
$$

**5. Resultado [6]**

$$
\boxed{\vec F_{total}=(-3\hat i-36\hat j-21\hat k)\ \mathrm N}
$$

A gravidade altera apenas a componente em $z$, de $-18$ N para $-21$ N. As outras mantêm-se.

**6. Ligação:** a força total [6] permite calcular a aceleração pela segunda lei de Newton.

### 🟧 [7] Calcular a aceleração resultante

**Objetivo:** obter a aceleração vetorial do corpo considerando as três forças.

**1. Fórmula original — Formulário.pdf, p. 1:**

$$
\sum_i\vec F_i=m\vec a
$$

Como a massa é positiva e não nula, podemos dividir ambos os membros por $m$:

$$
\boxed{\vec a=\frac{\sum_i\vec F_i}{m}=\frac{\vec F_{total}}{m}}
$$

**2. Valores e origens**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec a$ | m/s² | 🟧 [7] A calcular |
| $\sum_i\vec F_i=\vec F_{total}$ | N | $(-3,-36,-21)$ 🟧 [6] |
| $i$ | — | Índice das três forças, já somadas em [6] |
| $m$ | kg | $0,3$ ✅ (1) |

**3. Substituição**

$$
\vec a=\frac{(-3\hat i-36\hat j-21\hat k)\ \mathrm N}{0,3\ \mathrm{kg}}
$$

**4. Cálculos**

Dividimos cada componente pela mesma massa. A unidade comum é $\mathrm{N/kg}=\mathrm{m/s^2}$.

$$
\begin{aligned}
a_x&=\frac{-3}{0,3}=-10\ \mathrm{m/s^2}\\
a_y&=\frac{-36}{0,3}=-120\ \mathrm{m/s^2}\\
a_z&=\frac{-21}{0,3}=-70\ \mathrm{m/s^2}
\end{aligned}
$$

**5. Resultado [7]**

$$
\boxed{\vec a=(-10\hat i-120\hat j-70\hat k)\ \mathrm{m/s^2}}
$$

### Resposta final da alínea c)

$$
\boxed{\vec a=-10\hat i-120\hat j-70\hat k\quad(\mathrm{m/s^2})}
$$

**Comparação com o professor:** coincide exatamente nas três componentes. Não houve necessidade de arredondamentos intermédios.

**6. Ligação:** verificar as unidades, os sinais e a consistência física dos resultados.

---

## 7. Verificação e interpretação física

### 7.1. Unidades e consistência dimensional

| Grandeza | Verificação | Unidade final |
|---|---|---|
| Produto [1] | $\mathrm{T\,m/s}=\mathrm{N/C}$ | N/C |
| Força magnética [2] | $\mathrm{C\,m\,T/s}=\mathrm N$ | N |
| Força elétrica [3] | $\mathrm C\,(\mathrm{N/C})=\mathrm N$ | N |
| Força eletromagnética [4] | N + N | N |
| Peso [5] | $\mathrm{kg\,m/s^2}=\mathrm N$ | N |
| Força total [6] | N + N | N |
| Aceleração [7] | $\mathrm{N/kg}=\mathrm{m/s^2}$ | m/s² |

A equivalência $1\ \mathrm T=1\ \mathrm N/(\mathrm{C\,m/s})$ é apresentada na sebenta aula_6_7.pdf, p. 2, diapositivo 6. As operações são dimensionalmente coerentes.

### 7.2. Verificação da perpendicularidade da força magnética

Pela propriedade matemática do produto escalar, dois vetores não nulos são perpendiculares se o seu produto escalar for zero. A sebenta aula_6_7.pdf, p. 2, diapositivos 6 e 8, estabelece a perpendicularidade física. Usamos os vetores do enunciado ✅ (4), ✅ (5) e o resultado [2].

$$
\vec v\cdot\vec F_m=3(0)+0(-27)+0(-18)=0\ \mathrm{N\,m/s}
$$

$$
\vec B\cdot\vec F_m=1(0)+(-2)(-27)+3(-18)=54-54=0\ \mathrm{T\,N}
$$

A força é efetivamente perpendicular a ambos os vetores. Esta verificação matemática confirma a orientação, mas a escolha do sentido negativo de $y$ e $z$ resulta do produto vetorial calculado em [1] e confirmado em [2].

### 7.3. Verificação independente da aceleração

Fórmula original — Formulário.pdf, p. 1:

$$
\sum_i\vec F_i=m\vec a
$$

Dividindo a soma de forças por $m$ e substituindo $\vec F_g=m\vec g$ conforme a dedução [5]:

$$
\vec a=\frac{\vec F_{em}}{m}+\vec g
$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec a$ | m/s² | A confirmar, 🟧 [7] |
| $\vec F_{em}$ | N | $(-3,-36,-18)$ 🟧 [4] |
| $m$ | kg | $0,3$ ✅ (1) |
| $\vec g$ | m/s² | $(0,0,-10)$ ✅ (6) |

$$
\begin{aligned}
\vec a&=\frac{(-3\hat i-36\hat j-18\hat k)\ \mathrm N}{0,3\ \mathrm{kg}}-10\hat k\ \mathrm{m/s^2}\\
&=(-10\hat i-120\hat j-60\hat k-10\hat k)\ \mathrm{m/s^2}\\
&=(-10\hat i-120\hat j-70\hat k)\ \mathrm{m/s^2}.
\end{aligned}
$$

Confirma-se [7]. A gravidade contribui com $-10\ \mathrm{m/s^2}$ em $z$, e não com $-10\ \mathrm N$.

### 7.4. Interpretação física e limites

A força magnética, isoladamente, não alteraria a intensidade da velocidade no instante considerado. Contudo, a força elétrica tem uma componente negativa em $x$, oposta à velocidade inicial positiva em $x$. A aceleração total também tem componente negativa em $x$. Logo, no instante inicial, a rapidez diminui e as componentes transversais da aceleração desviam a trajetória. Não podemos concluir que o movimento posterior tenha aceleração constante: a força magnética depende da velocidade, que pode mudar. Não foi pedido o módulo de cada força nem o módulo da aceleração, mas sim os vetores; as respostas do professor também são vetoriais.

## 8. Resumo para o exame

### Matéria?

| Expressão-chave do enunciado | Matéria a identificar |
|---|---|
| «carga», «velocidade» e «campo magnético» | Força magnética sobre uma carga em movimento |
| «campo elétrico» e «força eletromagnética» | Força elétrica e força de Lorentz |
| «gravidade», «massa» e «aceleração» | Força gravítica e segunda lei de Newton |

### Fórmulas? Onde procurar?

| Fórmula original (Formulário.pdf, p. 1) | Justificação neste exercício |
|---|---|
| $\vec F_m=q\vec v\times\vec B$ | Carga em movimento num campo magnético |
| $\vec F=q\vec E$ | Carga num campo elétrico |
| $\vec F_{em}=q\vec E+q\vec v\times\vec B$ | Presença simultânea dos dois campos |
| $\sum_i\vec F_i=m\vec a$ | Aceleração sob várias forças; permite deduzir o peso |

### Hipóteses?

(X) Referencial cartesiano destro; (Y) avaliação no instante inicial; (Z) só forças indicadas; (W) mecânica clássica e interpretação de $\vec g$ como aceleração gravítica. Nenhuma hipótese de velocidade constante, equilíbrio ou campos globalmente uniformes.

### Respostas por alínea

| Alínea | Resposta obtida | Comparação com o professor |
|---|---|---|
| a) 🟧 [2] | $\vec F_m=(-27\hat j-18\hat k)\ \mathrm N$ | Coincide |
| b) 🟧 [4] | $\vec F_{em}=(-3\hat i-36\hat j-18\hat k)\ \mathrm N$ | Coincide |
| c) 🟧 [7] | $\vec a=(-10\hat i-120\hat j-70\hat k)\ \mathrm{m/s^2}$ | Coincide |

### O que memorizar?

1. Produto vetorial: escrever a velocidade na segunda linha, o campo magnético na terceira e respeitar os sinais $+,-,+$ do desenvolvimento pela primeira linha.
2. Em referencial destro: $\hat i\times\hat j=\hat k$, $\hat j\times\hat k=\hat i$, $\hat k\times\hat i=\hat j$; inverter a ordem inverte o sinal. O produto de um versor por si próprio é zero.
3. A carga positiva conserva o sentido do vetor multiplicado; a negativa inverte-o.
4. Somar forças por componentes do mesmo eixo, nunca simplesmente somar os seus módulos.
5. A gravidade não pertence à força eletromagnética. Para obter a aceleração total, incluir o peso quando pedido e dividir a força total pela massa.
6. Usar o valor de $\vec g$ do enunciado. Não substituir por uma constante diferente sem justificação.

## 9. Fontes e utilização no VS Code

- **Formulário.pdf**, p. 1: fórmulas originais de força elétrica, magnética, de Lorentz e segunda lei de Newton.
- **aula_6_7.pdf**, p. 2 (diapositivos 6–8) e p. 3 (diapositivo 11): força magnética, produto vetorial, regra da mão direita e força de Lorentz.
- **2_3_aulas_cargas_campos_potencial.pdf**, p. 7 (diapositivo 14) e p. 9 (diapositivo 17): campo e força elétrica.
- **1_aula inicial.pdf**, p. 5 (diapositivo 9): grandezas escalares e vetoriais.

Extrair o ZIP e manter `Exercicio_14_Resolucao.md` e `Esquema_Exercicio.png` na mesma pasta. Abrir o Markdown no VS Code e usar **Ctrl + Shift + V**. A imagem usa um caminho relativo e as equações estão escritas em LaTeX com `$...$` e `$$...$$`. A pré-visualização depende do suporte matemático do VS Code (opção `markdown.math.enabled`).
