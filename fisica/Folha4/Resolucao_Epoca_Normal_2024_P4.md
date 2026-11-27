![alt text](image-45.png)
![alt text](image-44.png)

**Matéria:** Ótica geométrica — refração, comprimento de onda, frequência, velocidade e geometria do percurso luminoso.

O ponto A é a entrada em B, D é a entrada em C e F é o ponto onde o raio chega ao fundo. As setas representam o feixe transmitido pedido no enunciado; o esquema não pretende representar as componentes refletidas nem as dimensões reais.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de um laser helium-neon tem um comprimento de onda de 633 nm no ar» | ✅ (1) $\lambda_{ar}=633\,\mathrm{nm}$ | A relação entre velocidade, frequência e comprimento de onda permite calcular a frequência no ar. |
| «(considere nar = 1)» | ✅ (2) $n_{ar}=1$, sem unidade | Pelo índice de refração, a velocidade no ar é igual à constante $c$ no modelo do exercício. |
| «entra numa substância B com um índice de refração de 1,54» | ✅ (3) $n_B=1{,}54$, sem unidade | A mudança de meio permite usar a Lei de Snell; o índice permite determinar a velocidade em B. |
| «com um ângulo θ = 50° com a superfície B» | ✅ (4) $\theta=50^\circ$ com a superfície, não com a normal | A Lei de Snell exige o ângulo com a normal: primeiro é necessário determinar $i$ por complementaridade. |
| «passa para a substância C, com um índice 1,36» | ✅ (5) $n_C=1{,}36$, sem unidade | Segunda refração; o índice determina a velocidade em C e, juntamente com a frequência, o comprimento de onda. |
| «a substância C (líquido) encontra-se num recipiente, e que o feixe demora 1,95 ns a chegar ao fundo do recipiente» | ✅ (6) $\Delta t=1{,}95\,\mathrm{ns}$; percurso até ao fundo | A definição de velocidade permite determinar a distância percorrida durante esse tempo, se este for medido desde a entrada em C. |
| Figura do enunciado (sem excerto textual) | As duas interfaces representadas são horizontais e paralelas; o raio desloca-se para baixo e para a esquerda. | As normais são paralelas. O ângulo refratado em B é igual ao ângulo de incidência na interface B–C. |
| «O comprimento de onda do feixe quando viaja na substância B, e a sua frequência.» | Alínea a): $\lambda_B$ e $f_B$, a calcular. | Usar a relação ondulatória e a conservação da frequência. |
| «Qual o valor do ângulo do feixe refratado, e o comprimento de onda, nesta substância C?» | Alínea b): $\gamma$ e $\lambda_C$, a calcular. | Usar a Lei de Snell e a relação ondulatória. |
| «qual a profundidade do recipiente?» | Alínea c): $h$, a calcular. | A profundidade é a projeção vertical do percurso no líquido, se o fundo for horizontal. |

**Nota de leitura:** a figura é uma fonte geométrica, não um dado numérico adicional. Os 50° são explicitamente relativos à superfície. O ângulo de refração pedido na alínea b) é, por convenção, medido relativamente à normal.

### Conceitos novos e confirmação nas sebentas

| Fonte (página do PDF; diapositivo) | Informação utilizada |
|---|---|
| `Aulas_8_9.pdf`, p. 3; diap. 10 | Comprimento de onda: distância entre cristas consecutivas; frequência: número de oscilações por unidade de tempo. |
| `Aulas_8_9.pdf`, p. 8; diap. 29–30 | Refração: alteração da velocidade e da direção na mudança de meio. Os esquemas identificam os ângulos relativamente à normal. |
| `Aulas_8_9.pdf`, p. 8; diap. 31 | Ao passar para um índice maior, a luz aproxima-se da normal; para um índice menor, afasta-se. |
| `Aulas_8_9.pdf`, p. 8; diap. 32 | $v=c/n$, relação ondulatória $v=f\lambda$ e conservação da frequência; dedução de $\lambda_1n_1=\lambda_2n_2$. |
| `Aulas_8_9.pdf`, p. 9; diap. 33–35 | Lei de Snell e condição de reflexão interna total. |
| `1_aula inicial.pdf`, p. 10; diap. 19 | Prefixo nano: $10^{-9}$. |

A normal é uma reta perpendicular à interface. A frequência é determinada pela fonte: não é recalculada como se o laser passasse a emitir uma frequência diferente. O índice de refração é uma grandeza adimensional que relaciona a velocidade no vácuo com a velocidade no meio.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meios homogéneos, isotrópicos, em repouso, com os índices indicados à frequência do laser; interfaces estacionárias e planas. | O enunciado dá um único índice por substância e mostra faces planas. | Velocidade constante em cada meio, refração de Snell e conservação de frequência. |
| (Y) | Os $1{,}95\,\mathrm{ns}$ contam-se desde a entrada em C até à chegada ao fundo. | A alínea c) descreve especificamente o recipiente com C; não fornece a espessura de B nem a distância anterior no ar. | Calcular exclusivamente o percurso no líquido. |
| (Z) | Fundo horizontal, paralelo à superfície superior de C; profundidade medida verticalmente desde a entrada em C. | É a interpretação geométrica habitual da profundidade de um líquido num recipiente; o fundo não aparece na figura. | Projetar o percurso na vertical. |
| (W) | O raio atinge o fundo diretamente, sem encontrar primeiro uma parede lateral. | O enunciado diz que chega ao fundo e não fornece outras dimensões. | Aplicar a geometria de um único segmento oblíquo. |

**Factos e hipóteses não são iguais.** As duas interfaces paralelas são observáveis na figura; $n_{ar}=1$ é dado expresso, não uma hipótese. Se o tempo fosse contado antes da entrada em C, ou o fundo tivesse outra geometria, a profundidade não seria determinada univocamente pelos dados fornecidos.

## 3. Fórmulas do formulário, justificação e unidades SI

As únicas fórmulas físicas de partida são as quatro expressões abaixo. As outras relações são deduções matemáticas, conversões ou geometria. A conservação de frequência é o conceito confirmado no diapositivo 32 da sebenta.

### F1 — Índice de refração (Formulário.pdf, p. 2)

$$n=\frac{c}{v}$$

Justificação: ✅ (2), (3), (5) fornecem os índices dos meios. Hipótese (X). Usaremos $v=c/n$ para determinar as velocidades. Para o ar, $n_{ar}=1$, logo $v_{ar}=c$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice de refração do meio | 1 (adimensional) |
| $c$ | Velocidade da luz no vácuo | m/s |
| $v$ | Velocidade da luz no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n$ | 1 | 1 | Ar: 1 (2); B: 1,54 (3); C: 1,36 (5) |
| $c$ | m/s | m/s | $3{,}0\times10^8$, constante do Formulário, p. 2 |
| $v$ | m/s | m/s | $v_{ar}=c$ pela F1 e (2); $v_B$ a calcular [2]; $v_C$ a calcular [8] |

### F2 — Relação ondulatória (Formulário.pdf, p. 1)

$$c=\lambda f$$

Justificação: ✅ (1) e (2) permitem determinar a frequência no ar. ✅ (3) e (5) permitem, pela F1, calcular as velocidades nos meios B e C. Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz = $\mathrm{s}^{-1}$ |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3{,}0\times10^8$ (Formulário, p. 2) |
| $\lambda$ | m | m; nm para a resposta | $\lambda_{ar}=633\,\mathrm{nm}$ (1); $\lambda_B$ a calcular [3]; $\lambda_C$ a calcular [7] |
| $f$ | Hz | Hz | A calcular [1]; comum aos três meios pela sebenta, p. 8, diap. 32 |

**Dedução para um meio material, sem usar $c$ como velocidade nesse meio:** na expressão original do formulário $c=\lambda f$, uma onda percorre um comprimento de onda durante um período. Pelo próprio formulário (p. 1), $f=1/T$ e $v=dx/dt$. Acompanhar uma crista num meio homogéneo dá $\Delta x=\lambda$ em $\Delta t=T$, pelo que $v=\lambda/T=\lambda f$. É precisamente a relação que a sebenta, p. 8, diap. 32, enuncia para qualquer onda.

| Símbolo auxiliar | Significado físico | SI | Unidade escolhida | Valor/origem |
|---|---|---|---|---|
| $T$ | Período | s | s | Simbólico; $T=1/f$, não é necessário calculá-lo |
| $\Delta x$ | Deslocamento de uma crista ao longo do raio | m | m | Um comprimento de onda; relação geométrica |
| $\Delta t$ | Intervalo temporal de uma oscilação na dedução | s | s | $T$, não confundir com o tempo de percurso (6) |
| $v$ | Velocidade no meio | m/s | m/s | F1; [2] e [8] a calcular |
| $\lambda$ | Comprimento de onda | m | m | A calcular em B e C |
| $f$ | Frequência | Hz | Hz | A calcular [1] |

Como a frequência se conserva e $v=c/n$, podemos deduzir:

$$\lambda_j=\frac{c}{n_j f}\quad\Longrightarrow\quad n_j\lambda_j=\frac{c}{f}=\text{constante}.$$

Logo, $n_{ar}\lambda_{ar}=n_B\lambda_B=n_C\lambda_C$. Esta igualdade também aparece demonstrada na sebenta (p. 8, diap. 32). A expressão com $j$ representa qualquer um dos três meios, não uma nova lei física.

### F3 — Lei de Snell (Formulário.pdf, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

Justificação: ✅ (2), (3), (4), (5) e a figura fornecem duas interfaces e os índices. Hipótese (X). Os ângulos têm de ser medidos relativamente às normais, como na sebenta.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 |
| $n_2$ | Índice do meio refratado | 1 |
| $\theta_{incidente}$ | Ângulo entre a normal e o raio incidente | rad |
| $\theta_{refractado}$ | Ângulo entre a normal e o raio refratado | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1$ | 1 | 1 | Ar–B: 1 (2); B–C: 1,54 (3) |
| $n_2$ | 1 | 1 | Ar–B: 1,54 (3); B–C: 1,36 (5) |
| $\theta_{incidente}$ | rad | graus (calculadora DEG) | Ar–B: $i$ a calcular [4]; B–C: $\beta$ a calcular [5] |
| $\theta_{refractado}$ | rad | graus (DEG) | Ar–B: $\beta$ a calcular [5]; B–C: $\gamma$ a calcular [6] |

Usar graus de forma coerente nas funções trigonométricas; não introduzir graus numa calculadora configurada para radianos.

### F4 — Definição de velocidade (Formulário.pdf, p. 1)

$$v=\frac{dx}{dt}$$

Justificação: ✅ (6) dá o tempo de percurso e ✅ (5) permite obter a velocidade no líquido. Hipóteses (X), (Y), (W). Na fórmula original, $x$ é uma coordenada unidimensional. Escolhendo-a ao longo do feixe e integrando com velocidade constante, $dx=v\,dt$, resulta $s=v_C\Delta t$. A escolha de coordenada ao longo do raio não significa que $s$ seja a profundidade.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Velocidade de propagação | m/s |
| $x$ | Coordenada ao longo do percurso | m |
| $t$ | Tempo | s |
| $s=\Delta x$ | Distância percorrida no líquido | m |
| $\Delta t$ | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v$ | m/s | m/s | $v_C$ a calcular [8] |
| $x$ | m | m | Origem escolhida em D, coordenada final a calcular |
| $t$ | s | s | Origem escolhida no instante de entrada em C |
| $s$ | m | m | A calcular [9] |
| $\Delta t$ | s | s | 1,95 ns (6), conversão na tabela de C |

### G1 — Relações geométricas (não são novas fórmulas físicas)

$$i=90^\circ-\theta,\qquad h=s\cos\gamma.$$

A primeira resulta de a normal ser perpendicular à superfície. A segunda resulta da definição do cosseno no triângulo retângulo formado pelo percurso oblíquo e a projeção vertical. Hipóteses (Z), (W) na segunda relação.

| Símbolo | Significado físico | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|---|
| $\theta$ | Ângulo com a superfície | rad | ° | 50° (4) |
| $i$ | Ângulo com a normal | rad | ° | A calcular [4] |
| $\gamma$ | Ângulo do raio em C com a vertical | rad | ° | A calcular [6] |
| $s$ | Hipotenusa: percurso do laser em C | m | m | A calcular [9] |
| $h$ | Cateto adjacente: profundidade vertical | m | m | A calcular [10] |

## 4. Unidades, incógnitas e tabelas por meio físico

### Ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_{ar}$ | 633 nm (1) | $633\times10^{-9}\,\mathrm m$ | $6{,}33\times10^{-7}\,\mathrm m$ |
| Índice | $n_{ar}$ | 1 (2) | Sem conversão | 1 |
| Velocidade | $v_{ar}$ | F1 e (2) | $v_{ar}=c/1$ | $3{,}0\times10^8\,\mathrm{m/s}$ |
| Frequência | $f$ | Alínea a) | F2 | A calcular [1] |

### Substância B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_B$ | 1,54 (3) | Sem conversão | 1,54 |
| Velocidade | $v_B$ | F1 | $c/n_B$ | A calcular [2] |
| Frequência | $f_B$ | Sebenta, diap. 32 | Igual a $f$ | A calcular [1] |
| Comprimento de onda | $\lambda_B$ | Alínea a) | $v_B/f$ | A calcular [3] |
| Ângulo com a normal | $\beta$ | F3 | Aplicar Snell em A | A calcular [5] |

### Interface ar–B (A)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo com a superfície | $\theta$ | 50° (4) | Manter graus | 50° |
| Ângulo de incidência com a normal | $i$ | (4), figura | $90^\circ-\theta$ | A calcular [4] |
| Ângulo refratado | $\beta$ | F3 | Snell | A calcular [5] |

### Interface B–C (D)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo incidente | $\beta$ | Normais paralelas | Igual ao ângulo refratado em A | A calcular [5] |
| Ângulo refratado | $\gamma$ | Alínea b) | Snell | A calcular [6] |

### Substância C e recipiente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_C$ | 1,36 (5) | Sem conversão | 1,36 |
| Frequência | $f_C$ | Sebenta, diap. 32 | Igual a $f$ | A calcular [1] |
| Comprimento de onda | $\lambda_C$ | Alínea b) | Relação deduzida de F1/F2 | A calcular [7] |
| Tempo | $\Delta t$ | 1,95 ns (6) | $1{,}95\times10^{-9}\,\mathrm s$ | $1{,}95\times10^{-9}\,\mathrm s$ |
| Velocidade | $v_C$ | F1 | $c/n_C$ | A calcular [8] |
| Percurso oblíquo | $s$ | F4 | $v_C\Delta t$ | A calcular [9] |
| Profundidade | $h$ | Alínea c) | $s\cos\gamma$ | A calcular [10] |

## 5. Resolução sequencial

### Alínea a) — Comprimento de onda em B e frequência (8%)

#### 🟧 [1] Calcular a frequência comum aos três meios

**Fórmula original:** $c=\lambda f$ (Formulário, p. 1); F1, p. 2, dá $v_{ar}=c$ por (2). A frequência não se altera nas interfaces, conforme a sebenta, p. 8, diap. 32; hipótese (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $f$ | Hz | Hz | A calcular [1] |
| $c=v_{ar}$ | m/s | m/s | $3{,}0\times10^8$, constante; F1, (2) |
| $\lambda_{ar}$ | m | m | $633\times10^{-9}$, (1) convertido |

Isolar $f$ e substituir:

$$f=\frac{c}{\lambda_{ar}}=\frac{3{,}0\times10^8\,\mathrm{m/s}}{633\times10^{-9}\,\mathrm m}$$

$$f=\frac{3{,}0}{633}\times10^{17}\,\mathrm{s}^{-1}=4{,}73933649289\ldots\times10^{14}\,\mathrm{Hz}$$

**Resultado [1]:** $f_B=f_C=f_{ar}\approx4{,}74\times10^{14}\,\mathrm{Hz}$. Esta é a frequência da luz em B e C. Vamos agora obter a velocidade em B.

#### 🟧 [2] Calcular a velocidade no meio B

**Fórmula original:** $n=c/v$ (Formulário, p. 2), justificada por (3) e (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v_B$ | m/s | m/s | A calcular [2] |
| $c$ | m/s | m/s | $3{,}0\times10^8$, Formulário p. 2 |
| $n_B$ | 1 | 1 | 1,54 (3) |

$$n_B=\frac{c}{v_B}\Rightarrow v_B=\frac{c}{n_B}$$

$$v_B=\frac{3{,}0\times10^8\,\mathrm{m/s}}{1{,}54}=1{,}94805194805\ldots\times10^8\,\mathrm{m/s}$$

**Resultado [2]:** $v_B\approx1{,}94805\times10^8\,\mathrm{m/s}$. É inferior à velocidade no ar. Usar [1] e [2] para calcular $\lambda_B$.

#### 🟧 [3] Calcular o comprimento de onda em B

**Fórmula original:** $c=\lambda f$ (Formulário, p. 1). Para B, utilizar a dedução de F2: $v_B=\lambda_B f_B$. Justificação: (1), (3), (X), [1], [2].

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\lambda_B$ | m | m; nm | A calcular [3] |
| $v_B$ | m/s | m/s | $3{,}0\times10^8/1{,}54$, [2] |
| $f_B$ | Hz | Hz | $3{,}0\times10^8/(633\times10^{-9})$, [1] |

$$\lambda_B=\frac{v_B}{f_B}=\frac{(3{,}0\times10^8/1{,}54)\,\mathrm{m/s}}{[3{,}0\times10^8/(633\times10^{-9})]\,\mathrm{s}^{-1}}$$

$$\lambda_B=\frac{633\times10^{-9}}{1{,}54}\,\mathrm m=4{,}11038961039\ldots\times10^{-7}\,\mathrm m$$

Conversão: $4{,}11038961039\times10^{-7}\,\mathrm m\times10^9\,\mathrm{nm/m}=411{,}038961039\,\mathrm{nm}$.

**Resultado [3]:** $\lambda_B\approx411\,\mathrm{nm}$. A frequência é a mesma, mas o comprimento de onda diminui porque a velocidade diminuiu. A seguir, vamos estudar os ângulos.

> **Resposta da alínea a) (8%):** $\boxed{\lambda_B\approx411\,\mathrm{nm};\quad f_B\approx4{,}74\times10^{14}\,\mathrm{Hz}}$.
>
> Não foi apresentada solução oficial; os resultados são verificados na secção 6.

### Alínea b) — Ângulo de refração e comprimento de onda em C (11%)

#### 🟧 [4] Converter o ângulo dado para o ângulo de incidência

**Relação geométrica G1:** $i+\theta=90^\circ$. A normal é perpendicular à superfície. Justificação: (4), figura.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $i$ | rad | ° | A calcular [4] |
| $\theta$ | rad | ° | 50° (4) |
| Ângulo reto | rad | ° | 90°, geometria |

$$i=90^\circ-50^\circ=40^\circ$$

**Resultado [4]:** $i=40^\circ$. Este é o ângulo a introduzir na Lei de Snell em A.

#### 🟧 [5] Calcular o ângulo refratado em B

**Fórmula original:** $n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$ (Formulário, p. 2). Aplicação ar–B, (2), (3), [4], (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1=n_{ar}$ | 1 | 1 | 1 (2) |
| $n_2=n_B$ | 1 | 1 | 1,54 (3) |
| $\theta_{incidente}=i$ | rad | ° | 40°, [4] |
| $\theta_{refractado}=\beta$ | rad | ° | A calcular [5] |

$$n_{ar}\sin i=n_B\sin\beta\Rightarrow \sin\beta=\frac{n_{ar}\sin i}{n_B}$$

$$\beta=\arcsin\left(\frac{1\sin40^\circ}{1{,}54}\right)=\arcsin(0{,}4173945517\ldots)$$

**Resultado [5]:** $\beta\approx24{,}67020359^\circ$. O raio aproxima-se da normal, como previsto pela sebenta. As interfaces são paralelas, logo o ângulo de incidência em D é também $\beta$. Não se deve fazer $90^\circ-\beta$ nesta segunda interface: as normais são paralelas, não perpendiculares.

#### 🟧 [6] Calcular o ângulo refratado em C

**Fórmula original:** $n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$ (Formulário, p. 2). Aplicação B–C, (3), (5), [5], (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1=n_B$ | 1 | 1 | 1,54 (3) |
| $n_2=n_C$ | 1 | 1 | 1,36 (5) |
| $\theta_{incidente}=\beta$ | rad | ° | $24{,}67020359\ldots^\circ$, [5] |
| $\theta_{refractado}=\gamma$ | rad | ° | A calcular [6] |

$$n_B\sin\beta=n_C\sin\gamma\Rightarrow\sin\gamma=\frac{n_B\sin\beta}{n_C}$$

$$\gamma=\arcsin\left(\frac{1{,}54\sin\beta}{1{,}36}\right)$$

Como de [5] se sabe que $n_B\sin\beta=n_{ar}\sin i$, substituímos a expressão exata para evitar arredondamento:

$$\gamma=\arcsin\left(\frac{\sin40^\circ}{1{,}36}\right)=\arcsin(0{,}4726379483\ldots)$$

**Resultado [6]:** $\gamma=28{,}20566817\ldots^\circ\approx28{,}2^\circ$. Como $n_C<n_B$, o raio afasta-se da normal. O ângulo com a superfície seria $90^\circ-\gamma\approx61{,}8^\circ$, mas o ângulo de refração pedido é o relativo à normal.

**Atalho para exame:** para interfaces paralelas, as duas aplicações da Lei de Snell permitem cancelar $n_B\sin\beta$ e obter diretamente $n_{ar}\sin i=n_C\sin\gamma$. Isto não constitui outra lei física, mas uma dedução da F3.

#### 🟧 [7] Calcular o comprimento de onda em C

**Fórmulas originais:** $c=\lambda f$ (Formulário, p. 1) e $n=c/v$ (p. 2). Aplicar a relação deduzida na F2, $n_{ar}\lambda_{ar}=n_C\lambda_C$, confirmada no diap. 32. Justificação: (1), (2), (5), (X), frequência constante [1].

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_{ar}$ | 1 | 1 | 1 (2) |
| $n_C$ | 1 | 1 | 1,36 (5) |
| $\lambda_{ar}$ | m | m | $633\times10^{-9}$ (1) |
| $\lambda_C$ | m | m; nm | A calcular [7] |
| $c$ | m/s | m/s | $3{,}0\times10^8$, constante; cancelado na dedução |
| $f$ | Hz | Hz | [1]; igual nos três meios, cancelado na dedução |
| $v_{ar},v_C$ | m/s | m/s | $v_{ar}=c$; $v_C$ a calcular [8], eliminada por $v_C=c/n_C$ |

$$\lambda_C=\frac{n_{ar}\lambda_{ar}}{n_C}=\frac{1\times633\times10^{-9}\,\mathrm m}{1{,}36}$$

$$\lambda_C=4{,}65441176471\ldots\times10^{-7}\,\mathrm m=465{,}441176471\ldots\,\mathrm{nm}$$

**Resultado [7]:** $\lambda_C\approx465\,\mathrm{nm}$. O comprimento de onda aumentou relativamente a B. A seguir, calcularemos o percurso no líquido e a sua projeção vertical.

> **Resposta da alínea b) (11%):** $\boxed{\gamma\approx28{,}2^\circ;\quad\lambda_C\approx465\,\mathrm{nm}}$.
>
> O ângulo é medido com a normal. Não foi apresentada solução oficial.

### Alínea c) — Profundidade do recipiente (11%)

#### 🟧 [8] Calcular a velocidade da luz em C

**Fórmula original:** $n=c/v$ (Formulário, p. 2). Justificação: (5), (X). É necessária para converter o tempo de viagem em distância.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v_C$ | m/s | m/s | A calcular [8] |
| $n_C$ | 1 | 1 | 1,36 (5) |
| $c$ | m/s | m/s | $3{,}0\times10^8$, Formulário p. 2 |

$$v_C=\frac{c}{n_C}=\frac{3{,}0\times10^8\,\mathrm{m/s}}{1{,}36}$$

**Resultado [8]:** $v_C=2{,}20588235294\ldots\times10^8\,\mathrm{m/s}$. Usaremos esta velocidade com o tempo (6).

#### 🟧 [9] Calcular a distância percorrida dentro do líquido

**Fórmula original:** $v=dx/dt$ (Formulário, p. 1). Com velocidade constante ao longo do raio, a F4 dá $s=v_C\Delta t$. Justificação: (6), [8], (X), (Y), (W).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $v_C$ | m/s | m/s | $3{,}0\times10^8/1{,}36$, [8] |
| $\Delta t$ | s | s | $1{,}95\times10^{-9}$ (6), convertido de ns |
| $s=\Delta x$ | m | m | A calcular [9] |
| $x_D,x_F$ | m | m | Origem em D: $x_D=0$; $x_F=s$ a calcular |
| $t_D,t_F$ | s | s | Origem em D: $t_D=0$; $t_F=\Delta t$ |

$$s=v_C\Delta t=\left(\frac{3{,}0\times10^8}{1{,}36}\,\mathrm{m/s}\right)(1{,}95\times10^{-9}\,\mathrm s)$$

$$s=\frac{3{,}0\times1{,}95}{1{,}36}\times10^{8-9}\,\mathrm m=0{,}430147058824\ldots\,\mathrm m$$

**Resultado [9]:** $s\approx0{,}430\,\mathrm m$. São cerca de 43,0 cm ao longo do raio. Este comprimento não é a profundidade: é a hipotenusa do triângulo.

#### 🟧 [10] Calcular a profundidade vertical

**Relação geométrica G1:** $\cos\gamma=h/s$. Justificação: a normal é vertical, o ângulo [6] é medido relativamente a essa normal, e o fundo é horizontal (Z), (W). A profundidade é o cateto adjacente; o percurso [9] é a hipotenusa.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $h$ | m | m; cm | A calcular [10] |
| $s$ | m | m | $0{,}430147058824\ldots$, [9] |
| $\gamma$ | rad | ° | $28{,}20566817\ldots^\circ$, [6] |

$$h=s\cos\gamma$$

$$h=(0{,}430147058824\ldots\,\mathrm m)\cos(28{,}20566817\ldots^\circ)$$

$$h=0{,}430147058824\ldots\times0{,}881256699\ldots\,\mathrm m=0{,}379069977215\ldots\,\mathrm m$$

Converter para centímetros:

$$h=0{,}379069977215\ldots\,\mathrm m\times100\,\mathrm{cm/m}=37{,}9069977215\ldots\,\mathrm{cm}$$

**Resultado [10]:** $h\approx0{,}379\,\mathrm m=37{,}9\,\mathrm{cm}$. A profundidade é menor do que o percurso inclinado, de acordo com o desenho.

> **Resposta da alínea c) (11%):** $\boxed{h\approx0{,}379\,\mathrm m\approx37{,}9\,\mathrm{cm}}$.
>
> Resultado condicionado às hipóteses (Y), (Z), (W). Não foi apresentada solução oficial.

## 6. Verificação e interpretação física

| Verificação | Operação ou argumento | Conclusão |
|---|---|---|
| Dimensão da frequência | $(\mathrm{m/s})/\mathrm m=\mathrm{s}^{-1}$ | Hz, correto |
| Dimensão dos comprimentos de onda | $(\mathrm{m/s})/\mathrm{s}^{-1}=\mathrm m$ | Correto |
| Índices e velocidades | $n_B>n_C>n_{ar}$ implica $v_B<v_C<v_{ar}$ | Coerente com F1 |
| Comprimentos de onda | $411<465<633$ nm | Frequência constante e velocidades crescentes de B para C e ar |
| Frequência em C | $v_C/\lambda_C$ usando [8] e [7] | $4{,}73933649\ldots\times10^{14}$ Hz, igual a [1] |
| Snell em ambas as interfaces | $1\sin40^\circ=1{,}54\sin\beta=1{,}36\sin\gamma$ | Mesmo valor: aproximadamente 0,642788 |
| Ângulos | $40^\circ>24{,}67^\circ$, depois $28{,}21^\circ>24{,}67^\circ$ | Aproximação à normal em B, afastamento em C |
| Possibilidade de refração B–C | Em [6], $\sin\gamma\approx0{,}473<1$ | Há solução refratada, não ocorre reflexão interna total para este raio |
| Dimensão do percurso | $(\mathrm{m/s})\mathrm s=\mathrm m$ | Correto |
| Profundidade | $h/s=\cos\gamma<1$ | $0{,}379<0{,}430$ m, coerente com a geometria |
| Tempo recuperado | $s/v_C$ utilizando [9] e [8] | $1{,}95\times10^{-9}$ s, conforme (6) |

**Precisão:** foram conservadas expressões exatas e casas decimais intermédias. As respostas principais apresentam cerca de três algarismos significativos para estudo; se for aplicada estritamente a precisão de $c=3{,}0\times10^8$, as grandezas dependentes dessa constante podem ser arredondadas a dois algarismos significativos ($f\approx4{,}7\times10^{14}$ Hz e $h\approx0{,}38$ m). Os comprimentos de onda deduzidos pela razão dos índices não dependem do arredondamento de $c$.

**Não confundir:** mudar de comprimento de onda dentro de um material não significa que o laser mude de frequência. O índice, a velocidade e o comprimento de onda dependem do meio. A frequência é preservada neste modelo de interfaces estacionárias. Não se determinou o percurso no ar nem em B porque as dimensões não foram fornecidas e não são necessárias na interpretação de tempo adotada.

## 7. Resumo para o exame

| Pergunta | O que deve recordar |
|---|---|
| Matéria? | «comprimento de onda», «índice de refração», «ângulo ... com a superfície», «demora ... a chegar ao fundo»: ótica, ondas e geometria. |
| Fórmulas? | F1, $n=c/v$ (p. 2); F2, $c=\lambda f$ (p. 1), deduzindo $v=\lambda f$; F3, Lei de Snell (p. 2); F4, $v=dx/dt$ (p. 1). |
| Hipóteses? | Meios homogéneos, tempo em C, fundo horizontal e percurso direto até ao fundo. |
| Alínea a) — 8% | $\lambda_B\approx411\,\mathrm{nm}$; $f_B\approx4{,}74\times10^{14}\,\mathrm{Hz}$. |
| Alínea b) — 11% | $\gamma\approx28{,}2^\circ$ com a normal; $\lambda_C\approx465\,\mathrm{nm}$. |
| Alínea c) — 11% | $h\approx0{,}379\,\mathrm m=37{,}9\,\mathrm{cm}$. |
| O que memorizar? | A frequência conserva-se. Para faces paralelas, as normais são paralelas. Snell usa ângulos com a normal. Profundidade é a projeção vertical da distância percorrida. |

**Método de exame:** primeiro ler os ângulos e reconhecer as interfaces; depois identificar os índices e calcular a frequência; aplicar Snell; por fim, converter o tempo, calcular a distância e projetá-la na vertical. Não usar diretamente 50° em Snell nem confundir $s$ com $h$.

**Fontes internas:** `Formulário.pdf`, pp. 1–2; `Aulas_8_9.pdf`, pp. 3, 8–9; `1_aula inicial.pdf`, p. 10. As páginas referidas são páginas do PDF, e não o número do diapositivo.

## 8. Pré-visualização no VS Code

Extrair o ZIP, mantendo o ficheiro Markdown e `Esquema_Epoca_Normal_2024_P4.png` na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V` para utilizar a pré-visualização com suporte para LaTeX. Não mudar o nome do PNG sem atualizar o caminho da imagem.
