![alt text](image-37.png)
![alt text](image-36.png)

**Matéria:** ótica geométrica — refração, Lei de Snell, velocidade da luz e reflexão interna total.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1. Leitura literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de luz viaja no ar» | Meio incidente: ar. Índice $n_{ar}=1$ (Formulário, p. 2; não é um número fornecido no texto). | Permite especializar a Lei de Snell no ponto A. |
| «incide sobre um bloco de um material, com um ângulo θ₁ = 35°» | ✅ (1) $\theta_1=35^\circ$, medido à face superior, conforme a figura. | Há refração na entrada. Antes de Snell, calcular o ângulo com a normal vertical. |
| «emerge do bloco de material com um ângulo θ₂ = 18°, como se indica na figura» | ✅ (2) $\theta_2=18^\circ$, medido à face lateral vertical. | Há refração na saída. Antes de Snell, calcular o ângulo com a normal horizontal. |
| «Determine o índice de refração do bloco de material.» | $n$ desconhecido. | Combinar Snell nas duas interfaces com a geometria das faces perpendiculares. |
| «X = 60 cm (ver figura)» | ✅ (3) $X=60\ \mathrm{cm}$, projeção horizontal entre a entrada A e a face direita. | Trigonometria para determinar a distância efetiva $d=AB$; não é a distância percorrida. |
| «quanto tempo demora o feixe a viajar dentro do bloco» | $t$ desconhecido; percurso A–B. | Obter $v$ por $n=c/v$; deduzir $t=d/v$ da definição de velocidade. |
| «se não resolveu a alínea (a) considere n = 1,33 — com uma penalização de 1/3» | ✅ (4) $n_{recurso}=1,33$, valor condicional apenas para b). | Não é o índice real determinado em a); não substitui o resultado [3] na resolução principal. |
| «Para o feixe de luz não emergir do bloco, qual o ângulo que θ₁ que deve ter?» | Novo ângulo exterior $\theta'_1$, com a face superior. | Usar ângulo crítico, Snell na entrada e condição de reflexão interna total na face B. |
| Figura: bloco retangular, normal vertical em A, normal horizontal em B | Faces perpendiculares; o mesmo raio retilíneo une A a B. | Os ângulos internos $\alpha$ e $\beta$ são complementares. |

As alíneas a), b) e c) valem 10% cada, conforme o enunciado. A imagem não contém uma solução oficial; o valor de recurso 1,33 não é uma resposta oficial à alínea a).

### 1.2. Como ler a figura

A normal é uma reta perpendicular à interface. Em A a interface é horizontal, portanto a normal é vertical. Em B a interface é vertical, portanto a normal é horizontal. O ângulo de incidência e o de refração são sempre medidos relativamente à normal local, tal como mostra o diapositivo 29 da sebenta.

Notação: $i_A$ é a incidência no ar em A; $\alpha$ é a refração dentro do bloco em A; $\beta$ é a incidência interna em B; $r_B$ é a refração no ar em B. As letras com plica referem-se à situação alterada da alínea c). $\theta_c$ é o ângulo crítico na interface bloco–ar. Não confundir $X$ (distância horizontal dada) com a coordenada genérica $x$ da fórmula da velocidade.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | O meio exterior à face lateral direita também é ar. | O raio começa no ar e a figura não assinala qualquer outro meio exterior. | Usar $n_{ar}=1$ nas duas interfaces e no ângulo crítico. |
| (Y) | Bloco homogéneo, isotrópico e faces planas perpendiculares, no modelo de ótica geométrica. | A figura apresenta um bloco retangular e um raio retilíneo dentro dele. | Usar um único $n$, ângulos complementares e velocidade constante. |
| (Z) | Percurso considerado em b) é A–B, sem reflexões adicionais. | O raio desenhado entra e sai diretamente pela face lateral. | Identificar $d$ e o tempo pedido. |
| (W) | Em c), a expressão «não emergir» refere-se à face lateral onde o raio originalmente sai, e o raio continua a atingir essa face. | É a interface de saída desenhada; não há altura nem largura total fornecidas. | Estabelecer reflexão interna total em B. Não garante que o raio fique para sempre no bloco. |

**Factos e dados indeterminados:** os ângulos e $X$ são dados, mas a altura do bloco, o índice do exterior lateral (assumido ar), o nome do material e o comportamento nas outras faces não são especificados. Não se pode garantir confinamento global num bloco finito com estes dados. O modelo de c) é local.

## 3. Fórmulas originais do formulário, justificação e SI

Todas as fórmulas físicas usadas abaixo constam do `Formulário.pdf`. As identidades trigonométricas, conversões e relações geométricas não constituem novas leis físicas.

### F1 — Lei de Snell (Formulário, p. 2)

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

**Justificação:** o raio incide e emerge, excertos ✅ (1) e ✅ (2). Aplicação nas duas faces, sob (X), (Y). A notação $n_1,n_2$ refere-se aos meios de cada interface, não a valores fixos para todo o problema.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1$ | Índice do meio incidente | 1 (adimensional) |
| $n_2$ | Índice do meio transmitido | 1 |
| $\theta_{incidente}$ | Ângulo com a normal no meio incidente | rad |
| $\theta_{refractado}$ | Ângulo com a normal no meio transmitido | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_1$ | 1 | 1 | A: $n_{ar}=1$ (formulário); B: $n$ a calcular [3] |
| $n_2$ | 1 | 1 | A: $n$ a calcular [3]; B: $n_{ar}=1$ (X) |
| $\theta_{incidente}$ | rad | ° | A: $i_A$ a calcular [1]; B: $\beta$ a calcular [5] |
| $\theta_{refractado}$ | rad | ° | A: $\alpha$ a calcular [4]; B: $r_B$ a calcular [2] |

### F2 — Índice de refração (Formulário, p. 2)

$$n=\frac{c}{v}$$

**Justificação:** pede-se tempo de viagem, e o meio interior tem índice $n$ determinado em a). ✅ (3), (Y), (Z). A velocidade da luz no material não é necessariamente a do ar.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice do material | 1 |
| $c$ | Velocidade da luz no vácuo | m/s |
| $v$ | Velocidade da luz no material | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n$ | 1 | 1 | A calcular [3] |
| $c$ | m/s | m/s | $3,0\times10^8$ — constante, formulário p. 2 |
| $v$ | m/s | m/s | A calcular [7] |

### F3 — Definição de velocidade (Formulário, p. 1)

$$v=\frac{dx}{dt}$$

**Justificação:** «quanto tempo demora ... dentro do bloco», ✅ (3), (Y), (Z). Escolhemos uma coordenada $s$ orientada ao longo do raio, em vez da coordenada horizontal. Como $v$ é constante, a integração da expressão $ds=v\,dt$ entre A e B dá $d=vt$ e $t=d/v$.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $v$ | Velocidade ao longo do raio | m/s |
| $x$ (original), $s$ (adaptado) | Coordenada ao longo do raio | m |
| $t$ | Tempo | s |
| $d$ | Distância percorrida entre A e B | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $v$ | m/s | m/s | A calcular [7] |
| $x$ ou $s$ | m | m | Variável ao longo do raio, $s_A=0$, $s_B=d$ |
| $d$ | m | m | A calcular [6] |
| $t$ | s | s | A calcular [8] |

### F4 — Ângulo crítico (Formulário, p. 2)

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

**Justificação:** «Para o feixe de luz não emergir do bloco», associado a ✅ (1) e ✅ (2), (X), (Y), (W). Na face de saída, o meio incidente é o bloco e o transmitido é o ar. A fórmula só se aplica com $n_{incidente}>n_{transmitido}$. A reflexão interna total exige incidência superior ao ângulo crítico; na igualdade o raio refratado é tangente à interface.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{crítico}$ | Ângulo crítico relativo à normal | rad |
| $n_{transmitido}$ | Índice do meio exterior | 1 |
| $n_{incidente}$ | Índice do meio interior | 1 |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_{crítico}$ | rad | ° | A calcular [9] |
| $n_{transmitido}$ | 1 | 1 | $1$ — ar, formulário p. 2, (X) |
| $n_{incidente}$ | 1 | 1 | $n$ a calcular [3] |

### F5 — Lei da reflexão (Formulário, p. 2)

$$\theta_{incidente}=\theta_{reflectido}$$

**Justificação:** em c), a ausência de refração em B conduz à reflexão interna total, (W); esta lei justifica o raio refletido no esquema, não é necessária para calcular o limite.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\theta_{incidente}$ | Incidência interna relativa à normal | rad |
| $\theta_{reflectido}$ | Reflexão interna relativa à normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\theta_{incidente}$ | rad | ° | $\beta'$ — variável, sujeita à condição de c) |
| $\theta_{reflectido}$ | rad | ° | Igual a $\beta'$; não se exige valor numérico |

### 3.1. Fundamentação nas sebentas do professor

| Documento | Página PDF | Diapositivo | Informação efetivamente utilizada |
|---|---|---|---|
| Aulas_8_9.pdf | 8 | 29 | Figura com normal e ângulos; lei da reflexão; alteração da velocidade e direção na refração. |
| Aulas_8_9.pdf | 8 | 30 | Lei de Snell e dependência dos meios. |
| Aulas_8_9.pdf | 8 | 31 | Aproximação à normal quando aumenta $n$; afastamento quando diminui $n$. |
| Aulas_8_9.pdf | 8 | 32 | $v=c/n$ e significado das grandezas. |
| Aulas_8_9.pdf | 9 | 33 | Forma da Lei de Snell em índices. |
| Aulas_8_9.pdf | 9 | 34–35 | Diagrama de reflexão interna total; incidência crítica e refração a 90°; condição $n_1>n_2$. |
| 1_aula inicial.pdf | 10 | 19 | Prefixos centi ($10^{-2}$) e nano ($10^{-9}$). |
| Formulário.pdf | 2 | — | $c=3,0\times10^8$ m/s; $n_{ar}=1$. |

## 4. Unidades escolhidas e cadeia das incógnitas

Trabalhamos em SI para distâncias, velocidades e tempos; nos cálculos trigonométricos usamos graus, por serem as unidades do enunciado. A calculadora deve estar em modo DEG. Os ângulos em graus podem ser convertidos para radianos pela relação geométrica $180^\circ=\pi\ \mathrm{rad}$. Índices são adimensionais.

| Referência | Alínea | Grandeza | Unidade escolhida | Estado antes dos cálculos |
|---|---|---|---|---|
| 🟧 [1] | a) | $i_A$ | ° | A calcular |
| 🟧 [2] | a) | $r_B$ | ° | A calcular |
| 🟧 [3] | a) | $n$ | 1 | A calcular |
| 🟧 [4] | b) | $\alpha$ | ° | A calcular |
| 🟧 [5] | b) | $\beta$ | ° | A calcular |
| 🟧 [6] | b) | $d$ | m | A calcular |
| 🟧 [7] | b) | $v$ | m/s | A calcular |
| 🟧 [8] | b) | $t$ | s | A calcular |
| 🟧 [9] | c) | $\theta_c$ | ° | A calcular |
| 🟧 [10] | c) | Limite e condição de $\theta'_1$ | ° | A calcular |

## 5. Tabelas por objeto e região — preparação dos dados

### 5.1. Ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n_{ar}$ | Formulário p. 2, (X) | Sem conversão | 1 |
| Velocidade no vácuo | $c$ | Formulário p. 2 | Sem conversão | $3,0\times10^8\ \mathrm{m/s}$ |

### 5.2. Bloco

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n$ | a) | — | A calcular [3] |
| Distância horizontal | $X$ | ✅ (3) 60 cm | $60\times10^{-2}\ \mathrm m$ | $0,60\ \mathrm m$ |
| Comprimento do percurso | $d$ | (Z) | — | A calcular [6] |
| Velocidade | $v$ | b) | — | A calcular [7] |
| Tempo | $t$ | b) | — | A calcular [8] |
| Índice alternativo | $n_{recurso}$ | ✅ (4) 1,33 | Sem conversão; só para b) se necessário | 1,33 |

### 5.3. Interface A — ar → bloco

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo com a face | $\theta_1$ | ✅ (1) 35° | Sem conversão | 35° |
| Incidência com normal | $i_A$ | Geometria | — | A calcular [1] |
| Refração com normal | $\alpha$ | Snell | — | A calcular [4] |
| Novo ângulo com a face | $\theta'_1$ | c) | — | A calcular [10] |

### 5.4. Interface B — bloco → ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Ângulo de saída com face | $\theta_2$ | ✅ (2) 18° | Sem conversão | 18° |
| Refração com normal | $r_B$ | Geometria | — | A calcular [2] |
| Incidência interna | $\beta$ | Geometria | — | A calcular [5] |
| Ângulo crítico | $\theta_c$ | F4 | — | A calcular [9] |

## 6. Resolução — alínea a) (10%)

### 🟧 [1] Determinar o ângulo de incidência em A

**Fórmula/relação geométrica:** $i_A+\theta_1=90^\circ$ (normal perpendicular à superfície; figura, diapositivo 29).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $i_A$ | ° | A calcular [1] |
| $\theta_1$ | ° | 35° ✅ (1) |
| Ângulo reto | ° | 90° — geometria |

Substituição e cálculo:

$$i_A=90^\circ-35^\circ$$

**Resultado [1]:** $\boxed{i_A=55^\circ}$. Usaremos este ângulo na Lei de Snell em A.

### 🟧 [2] Determinar o ângulo de refração em B

**Relação geométrica:** $r_B+\theta_2=90^\circ$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $r_B$ | ° | A calcular [2] |
| $\theta_2$ | ° | 18° ✅ (2) |
| Ângulo reto | ° | 90° — geometria |

$$r_B=90^\circ-18^\circ$$

**Resultado [2]:** $\boxed{r_B=72^\circ}$. Usaremos este ângulo na Lei de Snell em B.

### 🟧 [3] Calcular o índice de refração do bloco

**Fórmula original (F1, formulário p. 2):**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$$

Aplicamos a mesma lei duas vezes, devido aos excertos ✅ (1) e ✅ (2), sob (X), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 — formulário p. 2, (X) |
| $n$ | 1 | A calcular [3] |
| $i_A$ | ° | 55° [1] |
| $r_B$ | ° | 72° [2] |
| $\alpha$ | ° | A calcular [4]; incógnita auxiliar a eliminar |
| $\beta$ | ° | A calcular [5]; incógnita auxiliar a eliminar |

**Substituição na interface A (ar → bloco):**

$$1\sin55^\circ=n\sin\alpha$$

$$\sin\alpha=\frac{\sin55^\circ}{n}\tag{A}$$

**Substituição na interface B (bloco → ar):**

$$n\sin\beta=1\sin72^\circ$$

As duas normais são perpendiculares e o raio não muda de direção entre A e B. Logo $\alpha+\beta=90^\circ$. Como $\sin(90^\circ-\alpha)=\cos\alpha$:

$$n\cos\alpha=\sin72^\circ$$

$$\cos\alpha=\frac{\sin72^\circ}{n}\tag{B}$$

Não conhecemos ainda os ângulos internos. Para eliminá-los usamos a identidade trigonométrica $\sin^2\alpha+\cos^2\alpha=1$.

$$\left(\frac{\sin55^\circ}{n}\right)^2+\left(\frac{\sin72^\circ}{n}\right)^2=1$$

$$n^2=\sin^255^\circ+\sin^272^\circ$$

$$n=\sqrt{\sin^255^\circ+\sin^272^\circ}$$

$$n=\sqrt{0,6710100717\ldots+0,9045084972\ldots}=1,2551966256\ldots$$

Escolhe-se a raiz positiva, pois o índice é positivo neste modelo. Guardamos o valor não arredondado para as próximas contas.

**Resultado [3] / resposta da alínea a):** $\boxed{n\approx1,26}$ (adimensional; valor de cálculo $1,2551966256\ldots$).

**Ligação:** o índice permite obter a refração interior e a velocidade em b).

**Comparação com o professor:** não foi fornecida uma resposta oficial. O 1,33 do texto é um valor de recurso exclusivamente para b), não a solução de a).

## 7. Resolução — alínea b) (10%)

### 🟧 [4] Determinar o ângulo interno em A

**Fórmula original:** F1, $n_1\sin\theta_{incidente}=n_2\sin\theta_{refractado}$ (formulário p. 2; ✅ (1), (X), (Y)).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 — formulário p. 2 |
| $n$ | 1 | $1,2551966256\ldots$ [3] |
| $i_A$ | ° | 55° [1] |
| $\alpha$ | ° | A calcular [4] |

$$\alpha=\sin^{-1}\left(\frac{n_{ar}\sin i_A}{n}\right)$$

$$\alpha=\sin^{-1}\left(\frac{1\sin55^\circ}{1,2551966256\ldots}\right)$$

**Resultado [4]:** $\boxed{\alpha=40,73856498\ldots^\circ}$.

O ângulo diminui relativamente aos 55° de incidência, coerente com a passagem para o índice maior. É o ângulo entre AB e a vertical.

### 🟧 [5] Determinar o ângulo de incidência interno em B

**Relação geométrica:** $\alpha+\beta=90^\circ$ (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\alpha$ | ° | $40,73856498\ldots$ [4] |
| $\beta$ | ° | A calcular [5] |
| Ângulo reto | ° | 90° — geometria |

$$\beta=90^\circ-40,73856498\ldots^\circ$$

**Resultado [5]:** $\boxed{\beta=49,26143502\ldots^\circ}$. A geometria permite calcular a projeção horizontal do percurso e mais tarde verificar a reflexão total.

### 🟧 [6] Calcular a distância percorrida dentro do bloco

**Relação geométrica:** $\sin\alpha=X/d$. A projeção horizontal $X$ é o cateto oposto a $\alpha$, pois este ângulo é medido com a vertical; $d$ é a hipotenusa. Equivalentemente $\cos\beta=X/d$. Dados ✅ (3), (Y), (Z).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $X$ | m | $60\times10^{-2}=0,60$ ✅ (3), secção 5.2 |
| $\alpha$ | ° | $40,73856498\ldots$ [4] |
| $\beta$ | ° | $49,26143502\ldots$ [5] (alternativa) |
| $d$ | m | A calcular [6] |

$$d=\frac{X}{\sin\alpha}=\frac{0,60\ \mathrm m}{\sin(40,73856498\ldots^\circ)}$$

**Resultado [6]:** $\boxed{d=0,9193872866\ldots\ \mathrm m}$. É maior do que a projeção de 60 cm, como deve ser. Precisamos agora da velocidade.

### 🟧 [7] Calcular a velocidade no material

**Fórmula original:** F2, $n=c/v$ (formulário p. 2; (Y)).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n$ | 1 | $1,2551966256\ldots$ [3] |
| $c$ | m/s | $3,0\times10^8$ — formulário p. 2 |
| $v$ | m/s | A calcular [7] |

$$v=\frac{c}{n}=\frac{3,0\times10^8\ \mathrm{m/s}}{1,2551966256\ldots}$$

**Resultado [7]:** $\boxed{v=2,3900637867\ldots\times10^8\ \mathrm{m/s}}$. É inferior a $c$, coerente com $n>1$.

### 🟧 [8] Calcular o tempo de viagem A–B

**Fórmula original:** F3, $v=dx/dt$ (formulário p. 1). Sob (Y), (Z), e tomando a coordenada ao longo do raio, $v=ds/dt$ constante. Integrando entre A e B, $d=vt$, logo $t=d/v$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $s$ | m | Coordenada ao longo de AB, entre 0 e $d$ |
| $d$ | m | $0,9193872866\ldots$ [6] |
| $v$ | m/s | $2,3900637867\ldots\times10^8$ [7] |
| $t$ | s | A calcular [8] |

$$t=\frac{0,9193872866\ldots\ \mathrm m}{2,3900637867\ldots\times10^8\ \mathrm{m/s}}$$

$$t=3,8467060659\ldots\times10^{-9}\ \mathrm s$$

A unidade verifica-se: $\mathrm m/(\mathrm{m/s})=\mathrm s$. Como $1\ \mathrm{ns}=10^{-9}\ \mathrm s$, o tempo corresponde a cerca de 3,85 ns.

**Resultado [8] / resposta da alínea b):** $\boxed{t\approx3,85\times10^{-9}\ \mathrm s}$ (ou $3,8\times10^{-9}\ \mathrm s$ a dois algarismos significativos).

**Comparação com o professor:** resposta oficial não fornecida. O resultado corresponde ao índice calculado em a), sem arredondamento intermédio.

> Nota sobre a alternativa expressamente permitida: se não tiver resolvido a), poderá usar ✅ (4), $n=1,33$, com a penalização indicada no enunciado. Pela mesma F1, $\alpha_{recurso}=\arcsin(\sin55^\circ/1,33)\approx38,0^\circ$; pela geometria $d_{recurso}=0,60/\sin\alpha_{recurso}$; pela F2 $v_{recurso}=c/1,33$; pela F3 $t_{recurso}=d_{recurso}/v_{recurso}=0,60(1,33)^2/(c\sin55^\circ)\approx4,32\times10^{-9}\ \mathrm s$. Este é um cálculo alternativo exclusivamente para b); não satisfaz necessariamente o ângulo de saída dado na alínea a). Não o usamos em c).

## 8. Resolução — alínea c) (10%)

O novo ângulo de entrada não é necessariamente 35°. Usamos $\theta'_1$ para distingui-lo de ✅ (1). O meio e o índice não mudam. O novo ângulo interno $\alpha'$ e a nova incidência lateral $\beta'$ dependem de $\theta'_1$. A expressão «não emergir» é interpretada como não haver raio refratado na face B (W).

### 🟧 [9] Calcular o ângulo crítico na face B

**Fórmula original:** F4, formulário p. 2.

$$\theta_{crítico}=\sin^{-1}\left(\frac{n_{transmitido}}{n_{incidente}}\right)$$

Condições: (X), (Y), (W); o bloco tem $n>1$ [3] e o ar tem índice 1, logo a passagem de índice maior para menor é possível e existe ângulo crítico.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{transmitido}=n_{ar}$ | 1 | 1 — formulário p. 2, (X) |
| $n_{incidente}=n$ | 1 | $1,2551966256\ldots$ [3] |
| $\theta_c$ | ° | A calcular [9] |

$$\theta_c=\sin^{-1}\left(\frac{1}{1,2551966256\ldots}\right)$$

**Resultado [9]:** $\boxed{\theta_c=52,81497673\ldots^\circ}$.

Na situação original, $\beta=49,2614^\circ<\theta_c$ ([5] e [9]): existe raio refratado, de acordo com a figura. Para a nova situação precisamos de $\beta'>\theta_c$ (sebenta p. 9, diapositivos 34–35).

### 🟧 [10] Determinar a condição para o novo ângulo de entrada

**Fórmulas originais:** F1, Lei de Snell, e F4, ângulo crítico (ambas formulário p. 2); (X), (Y), (W). Relações geométricas: $i'_A=90^\circ-\theta'_1$ e $\alpha'+\beta'=90^\circ$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1 — formulário p. 2 |
| $n$ | 1 | $1,2551966256\ldots$ [3] |
| $\theta_c$ | ° | $52,81497673\ldots$ [9] |
| $i'_A$ | ° | $90^\circ-\theta'_1$, variável |
| $\alpha'$ | ° | Ângulo interno, variável auxiliar a eliminar |
| $\beta'$ | ° | Incidência lateral, variável auxiliar a eliminar |
| $\theta'_1$ | ° | A calcular [10], condição pedida |

**1.º — Encontrar a situação-limite na face B.**

Quando $\beta'=\theta_c$, o raio refratado faz 90° com a normal e é tangente à face lateral. Pela geometria, nesta situação:

$$\alpha'_{lim}=90^\circ-52,81497673\ldots^\circ=37,18502327\ldots^\circ$$

**2.º — Aplicar Snell em A para a situação-limite.**

$$n_{ar}\sin i'_A=n\sin\alpha'$$

$$1\sin(90^\circ-\theta'_{1,lim})=1,2551966256\ldots\sin37,18502327\ldots^\circ$$

$$\cos\theta'_{1,lim}=n\cos\theta_c$$

Pela F4, $\sin\theta_c=1/n$, portanto, usando trigonometria e o facto de $\theta_c$ ser agudo:

$$n\cos\theta_c=n\sqrt{1-\sin^2\theta_c}=\sqrt{n^2-1}$$

$$\theta'_{1,lim}=\cos^{-1}\left(\sqrt{n^2-1}\right)$$

$$\theta'_{1,lim}=\cos^{-1}\left(\sqrt{(1,2551966256\ldots)^2-1}\right)$$

$$\theta'_{1,lim}=40,65648251\ldots^\circ$$

**3.º — Escolher o sentido correto da desigualdade (essencial em exame).**

Na face lateral é necessário $\beta'>\theta_c$, logo $\alpha'<90^\circ-\theta_c$. Pela Lei de Snell, isso equivale a uma incidência $i'_A$ menor do que o seu limite. Como o ângulo pedido é o complementar de $i'_A$, deve ser **maior**, e não menor, do que o seu próprio limite.

Equivalentemente, $\cos\theta'_1<\sqrt{n^2-1}$; o cosseno diminui quando o ângulo aumenta entre 0° e 90°.

**Resultado [10] / resposta da alínea c):**

$$\boxed{\theta'_1>\theta'_{1,lim},\qquad \theta'_{1,lim}\approx40,66^\circ}$$

Ou, em termos do ângulo medido à normal em A, $i'_A<49,34351749\ldots^\circ$. Na igualdade há o caso crítico; acima do limite de $\theta'_1$ há reflexão interna total em B, desde que o raio atinja essa face. Para um raio que efetivamente avance até à direita, $\theta'_1<90^\circ$; a incidência normal (90° com a face) dá um raio vertical que não atinge a face lateral direita. A altura do bloco não é dada, pelo que não se sabe para que ângulos o raio poderá atingir primeiro a face inferior. Não se garante ausência de saída por outra face.

**Comparação com o professor:** não existe resposta oficial visível para c). A condição foi deduzida independentemente, usando o índice de a).

## 9. Verificação e interpretação física

| Verificação | Conclusão |
|---|---|
| Índice | $n=1,2552\ldots>1$, adimensional. |
| Entrada A | $\alpha\approx40,74^\circ<55^\circ$: aproximação à normal quando aumenta o índice. |
| Saída B | $r_B=72^\circ>\beta\approx49,26^\circ$: afastamento da normal quando diminui o índice. |
| Snell nas duas faces | $n\sin\alpha=\sin55^\circ$ e $n\cos\alpha=\sin72^\circ$, como exigido. |
| Distância | $d\approx0,9194\ \mathrm m>X=0,60\ \mathrm m$. |
| Velocidade | $v\approx2,39\times10^8\ \mathrm{m/s}<c$. |
| Tempo | Positivo; dimensão de segundos; ordem dos nanossegundos, adequada a uma distância inferior a 1 m. |
| Condição original | $\beta<\theta_c$; há refração em B. |
| Condição alterada | Se $\theta'_1$ aumentar para além do limiar, $\beta'$ aumenta e pode ocorrer reflexão total em B. |

**Teste algébrico adicional de b):** juntando as relações já deduzidas, $d=Xn/\sin i_A$ e $v=c/n$, pelo que $t=Xn^2/(c\sin i_A)$. Substituindo [1], [3], ✅ (3) e a constante do formulário, $t=0,60(1,2551966256\ldots)^2/(3,0\times10^8\sin55^\circ)=3,846706\ldots\times10^{-9}$ s, confirmando [8].

**Modelo versus realidade:** o resultado de c) é um limiar local da face lateral; um bloco real de dimensões finitas pode deixar sair o raio por outra face. Não foram introduzidas condições não indicadas para coincidir com um resultado oficial. As dimensões verticais no esboço são ilustrativas, não medidas a partir da figura. O painel de c) apresenta um raio ilustrativo acima do limiar, não um novo dado do problema.

## 10. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «incide», «emerge», «índice de refração», «tempo», «não emergir»: ótica geométrica, refração, velocidade e reflexão interna total. |
| Fórmulas? | Lei de Snell nas duas interfaces, $n=c/v$, velocidade constante deduzida de $v=dx/dt$, ângulo crítico. Todas do formulário p. 1–2. |
| Hipóteses? | (X) exterior ar; (Y) bloco homogéneo com faces perpendiculares; (Z) percurso direto A–B; (W) reflexão total na face lateral, desde que atingida. |
| a) | $n\approx1,26$ [3]. |
| b) | $t\approx3,85\times10^{-9}\ \mathrm s$ [8]. |
| c) | $\theta'_1>\theta'_{1,lim}\approx40,66^\circ$ [10], para a face lateral B. |

**O que memorizar?**

1. Desenhar a normal em cada interface e converter os ângulos medidos à face nos seus complementares.
2. Em faces perpendiculares, os ângulos internos com as normais somam 90°. Aplicar Snell em cada interface.
3. Não confundir projeção horizontal com percurso real; usar a geometria antes de calcular tempo.
4. O ângulo crítico é medido à normal no meio de índice maior. A reflexão total em sentido estrito corresponde a incidência superior a esse ângulo.
5. Se a incógnita é um ângulo medido à face, verificar o sentido da desigualdade, que se inverte ao passar para o complementar.
6. Não confundir o valor de recurso indicado na prova com o resultado calculado.

## 11. Pré-visualização no VS Code

Manter este ficheiro e `Esquema_Epoca_Normal_2026_P4.png` na mesma pasta. Abrir o Markdown e usar `Ctrl + Shift + V`. As equações estão delimitadas por `$...$` e `$$...$$` (suporte de matemática Markdown deve estar ativo). A estrutura e a referência relativa serão verificadas no pacote; a pré-visualização na instalação local do VS Code não foi executada.
