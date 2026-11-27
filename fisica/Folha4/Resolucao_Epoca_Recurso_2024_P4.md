![alt text](image-48.png)
![alt text](image-49.png)

A é a entrada ar–bloco e B é a saída bloco–ar pela face esquerda. As normais (tracejadas) são perpendiculares às respetivas faces. A seta vermelha acompanha o raio. O comprimento horizontal $L$ não é a distância percorrida $d$. O referencial local da onda é uma escolha: o seu eixo $x$ aponta de A para B, não é o eixo horizontal do desenho. As setas dos campos representam apenas um instante. A figura usa a geometria angular consistente com os resultados; as restantes dimensões são ilustrativas. A laranja estão as incógnitas e a ordem de cálculo.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de luz viaja no ar, entra num bloco retangular»; «$n_{ar}=1$» | ✅ (1) $n_{ar}=1$ (adimensional), em ambas as faces; duas interfaces perpendiculares, pela figura. | Lei de Snell nas duas faces; a geometria permite relacionar os ângulos internos. |
| «com um ângulo $\theta_1=46,0°$» | ✅ (2) $\theta_1=46,0^\circ$, relativamente à normal vertical, conforme a figura. | Ângulo de incidência na primeira aplicação de Snell. Não calcular o complementar. |
| «emerge com um ângulo $\theta_2=77,0°$, como se indica na figura.» | ✅ (3) $\theta_2=77,0^\circ$, relativamente à normal horizontal exterior. | Ângulo de refração na segunda aplicação de Snell. |
| «Determine o índice de refração do bloco retangular (n).» | a) 10%: $n$, a calcular [1]. | Combinar as duas equações de Snell com a geometria. |
| «o comprimento de onda do feixe de luz no bloco é 630 nm» | ✅ (4) $\lambda=630\ \mathrm{nm}$, dentro do bloco (não no ar). | Determinar a frequência pela velocidade no meio e o número de onda pela relação $k=2\pi/\lambda$. |
| «a intensidade máxima do campo elétrico E, tem o valor de 3,2 Vm⁻¹» | ✅ (5) $E_m=3,2\ \mathrm{V/m}$, amplitude do campo elétrico, não intensidade da radiação em W/m². | Relacionar as amplitudes dos campos no meio e escrever a onda magnética. |
| «escreva a equação de onda para a onda magnética, quando o feixe viaja no bloco.» | b) 11%: $B(x,t)$, a calcular [7], exige velocidade, frequência, frequência angular, número de onda e amplitude. | Modelo harmónico do formulário; a relação entre amplitudes deve usar a velocidade no material. |
| «(L = 75,0 cm)» | ✅ (6) $L=75,0\ \mathrm{cm}$, distância horizontal da face esquerda ao ponto A. | Trigonometria para determinar a hipotenusa $d$; não usar $L$ como distância percorrida. |
| «Quanto tempo demora o feixe a viajar dentro do bloco?» | c) 9%: $\Delta t$, a calcular [10]. | Definição de velocidade e percurso A–B. |

**Leitura dos ângulos:** $\theta_1$ e $\theta_2$ estão medidos às normais na figura. Designamos por $\alpha$ o ângulo do raio interno com a vertical e por $\beta$ o ângulo de incidência interno em B, medido com a horizontal. A geometria dá $\alpha+\beta=90^\circ$. Não são valores diretamente dados.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Bloco homogéneo, isotrópico e transparente; interfaces estacionárias; refração convencional. | O enunciado dá um só índice e representa raios retilíneos. | Snell, velocidade constante e propagação sem alteração da frequência. |
| (Y) | O raio percorre diretamente A–B, atingindo a face lateral antes do fundo. | É o percurso indicado na figura. | Geometria e tempo em c). |
| (Z) | O campo é descrito localmente por uma onda plana harmónica, com campos transversais em fase. | O enunciado fornece uma amplitude e um comprimento de onda; este é o modelo das aulas. | Equação magnética e dedução da relação de amplitudes. |
| (W) | Referencial cartesiano direto local, $x$ ao longo de A–B; escolhem-se $\hat y$ para E e $\hat z$ para B, e fase inicial $\varphi_0=0$. | Polarização e fase absoluta não são fornecidas. Podemos escolher eixos e origem temporal para uma equação representativa. | Escrever uma equação vetorial particular; a forma geral conserva $\varphi_0$. |

Não precisamos de supor que o bloco é não magnético: a relação $E_m=vB_m$ é deduzida por Faraday para o modelo (Z), independentemente da permeabilidade. Não se pede a intensidade média da radiação. Interpretamos o tempo de viagem como tempo associado à velocidade de propagação usada no formulário; para um pulso num meio dispersivo seria necessária a velocidade de grupo, que não é fornecida. Não foi disponibilizada uma resolução oficial.

## 4. Fórmulas originais do formulário, símbolos e unidades SI

As páginas indicadas são as páginas físicas do PDF. A constante $c=3,0\times10^8\ \mathrm{m/s}$ consta do **Formulário, p. 2**, não do enunciado. Usar a calculadora em graus nas relações angulares. A fase da onda é expressa em radianos.

### Fundamentação nas sebentas (consultadas)

| Sebenta | Página PDF | Diapositivo | Conceito confirmado |
|---|---|---|---|
| Aulas_8_9.pdf | 3 | 9–10 | Onda harmónica, $k$, $\omega$, período e frequência. |
| Aulas_8_9.pdf | 5 | 18–19 | Campos transversais, em fase, equações harmónicas e parâmetros da onda. |
| Aulas_8_9.pdf | 5 | 20 | Vetor de Poynting e direção de transporte de energia. |
| Aulas_8_9.pdf | 8 | 29–30 | Ângulos com a normal e Lei de Snell. |
| Aulas_8_9.pdf | 8 | 31–32 | Aproximação/afastamento da normal, $v=f\lambda$, índice e conservação da frequência. |
| aula_6_7.pdf | 6 | 24–25 | Fluxo magnético e Lei de Faraday. |
| Aula 4_5.pdf | 3 | 9 | Força eletromotriz como trabalho por unidade de carga. |

### F1 — Lei de Snell (Formulário, p. 2)

$$ n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado} $$

Justificação: ✅ (1)–(3), interfaces da figura e pedido a); (X), (Y). Os ângulos medem-se a partir da normal.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n_1,n_2$ | Índices de refração | 1 (adimensional) |
| $\theta_{incidente},\theta_{refratado}$ | Ângulos com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n_{ar}$ | 1 | 1 | 1, (1) |
| $n$ | 1 | 1 | a calcular [1] |
| $\theta_1$ | rad | ° | 46,0°, (2) |
| $\theta_2$ | rad | ° | 77,0°, (3) |
| $\alpha,\beta$ | rad | ° | a calcular [8] / complementares; eliminados em [1] |

### F2 — Índice de refração (Formulário, p. 2)

$$ n=\frac{c}{v} $$

Justificação: resultado de a), (1), (4) e pedido b), c); (X). A velocidade no bloco é inferior a c.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $n$ | Índice | 1 |
| $c$ | Velocidade da luz no vácuo | m/s |
| $v$ | Velocidade da luz no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $n$ | 1 | 1 | a calcular [1] |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $v$ | m/s | m/s | a calcular [2] |

### F3 — Relação ondulatória, período e velocidade (Formulário, p. 1)

$$ c=\lambda f,\qquad f=\frac1T,\qquad v=\frac{dx}{dt} $$

Justificação: (4), (6), pedidos b), c); (X), (Y), (Z). No meio, durante um período T a fase avança um comprimento de onda. Com velocidade constante, integrar a última fórmula dá $v=\lambda/T$. Logo $v=\lambda f$, confirmado na sebenta p. 8, diap. 32. A mesma definição de velocidade dá $d=v\Delta t$ ao longo do raio.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c,v$ | Velocidades no vácuo e no meio | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |
| $T,t,dt$ | Período, tempo e diferencial | s |
| $x,dx,d$ | Coordenada, diferencial e percurso | m |
| $\Delta t$ | Tempo de viagem | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $v$ | m/s | m/s | a calcular [2] |
| $\lambda$ | m | m | $630\times10^{-9}$, (4) |
| $f$ | Hz | Hz | a calcular [3] |
| $T$ | s | s | auxiliar da dedução, não é necessário calcular |
| $x,dx,t,dt$ | m, m, s, s | SI | variáveis e diferenciais |
| $d$ | m | m | a calcular [9] |
| $\Delta t$ | s | s | a calcular [10] |

### F4 — Frequência angular (Formulário, p. 1)

$$ \omega=2\pi f $$

Justificação: (4) e pedido b), modelo harmónico (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $f$ | Frequência | Hz |
| $\omega$ | Frequência angular | rad/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $f$ | Hz | Hz | a calcular [3] |
| $\omega$ | rad/s | rad/s | a calcular [4] |

### F5 — Número de onda (Formulário, p. 1)

$$ k=\frac{2\pi}{\lambda} $$

Justificação: (4) e pedido b), modelo harmónico (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $k$ | Número de onda angular | rad/m |
| $\lambda$ | Comprimento de onda | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | rad/m | rad/m | a calcular [5] |
| $\lambda$ | m | m | $630\times10^{-9}$, (4) |

### F6 — Campos harmónicos (Formulário, p. 1)

$$ E=E_m\operatorname{sen}(\omega t-kx),\qquad B=B_m\operatorname{sen}(\omega t-kx),\qquad c=\frac{E_m}{B_m} $$

Justificação: (4), (5), pedido b); (Z), (W). A relação com c é válida no vácuo e não será aplicada diretamente no bloco. F7 permitirá deduzir a relação correta. A fase inicial nula é uma escolha; pode adicionar-se a mesma constante $\varphi_0$ às duas fases.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E,E_m$ | Campo elétrico e amplitude | V/m |
| $B,B_m$ | Campo magnético e amplitude | T |
| $\omega$ | Frequência angular | rad/s |
| $k$ | Número de onda | rad/m |
| $t$ | Tempo | s |
| $x$ | Coordenada local | m |
| $c$ | Velocidade no vácuo | m/s |
| $\varphi_0$ | Fase inicial (generalização) | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E_m$ | V/m | V/m | 3,2, (5) |
| $B_m$ | T | T | a calcular [6] |
| $E,B$ | V/m, T | SI | funções; B a determinar [7] |
| $\omega$ | rad/s | rad/s | a calcular [4] |
| $k$ | rad/m | rad/m | a calcular [5] |
| $x,t$ | m, s | m, s | variáveis |
| $c$ | m/s | m/s | constante; não usar como velocidade no bloco |
| $\varphi_0$ | rad | rad | indeterminada; 0 por (W) |

### F7 — Faraday, fluxo e trabalho por carga (Formulário, p. 1)

$$ \varepsilon_{induzida}=-\frac{d\Phi}{dt},\quad \Phi_m=\int\vec B\cdot d\vec A,\quad \mathcal E=\frac{E_{transformada}}{Q},\quad \vec F=q\vec E,\quad W=\vec F\cdot\vec d $$

Justificação: (5), pedido de B no bloco, (Z), (W). A força elétrica realiza trabalho por carga ao longo de uma espira imaginária. F7 é usada para deduzir a relação de amplitudes, sem importar uma nova fórmula física.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\varepsilon,\mathcal E$ | Força eletromotriz | V |
| $\Phi,\Phi_m$ | Fluxo magnético | Wb |
| $\vec B$ | Campo magnético | T |
| $d\vec A$ | Elemento de área orientado | m² |
| $t,dt$ | Tempo e diferencial | s |
| $E_{transformada},W$ | Energia transformada/trabalho | J |
| $Q,q$ | Carga | C |
| $\vec F$ | Força elétrica | N |
| $\vec E$ | Campo elétrico | V/m |
| $\vec d$ | Deslocamento | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\varepsilon,\mathcal E$ | V | V | auxiliar simbólico, eliminado |
| $\Phi,\Phi_m$ | Wb | Wb | auxiliar simbólico, eliminado |
| $\vec B,\vec E$ | T, V/m | SI | campos de F6; B a determinar |
| $d\vec A,\vec d$ | m², m | SI | elementos geométricos auxiliares |
| $t,dt$ | s | s | variáveis |
| $E_{transformada},W,Q,q$ | J, J, C, C | SI | auxiliares simbólicos, eliminados |
| $\vec F$ | N | N | auxiliar simbólico, eliminado |

### Relações geométricas (não são leis físicas adicionais)

- $\alpha+\beta=90^\circ$ por perpendicularidade das normais.
- $\sin^2\alpha+\cos^2\alpha=1$ (identidade trigonométrica).
- $\sin\alpha=L/d$ (cateto oposto/hipotenusa).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\alpha,\beta$ | Ângulos internos | rad |
| $L$ | Projeção horizontal de A–B | m |
| $d$ | Comprimento do percurso A–B | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\alpha,\beta$ | rad | ° | a calcular [8] / complementar |
| $L$ | m | m | 0,750, (6), após conversão |
| $d$ | m | m | a calcular [9] |

## 5. Tabelas por objeto, material e região — conversões

### Ar e interface A (entrada)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice do ar | $n_{ar}$ | 1, (1) | Adimensional | 1 |
| Incidência | $\theta_1$ | 46,0°, (2) | Já com a normal | 46,0° |
| Ângulo refratado | $\alpha$ | a calcular [8] | Snell | a calcular |

### Bloco e onda interna

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice | $n$ | a calcular [1] | Duas aplicações de Snell | a calcular |
| Velocidade | $v$ | a calcular [2] | F2 | a calcular |
| Comprimento de onda | $\lambda$ | 630 nm, (4) | $630\times10^{-9}\ \mathrm m$ | $6,30\times10^{-7}\ \mathrm m$ |
| Amplitude elétrica | $E_m$ | 3,2 V/m, (5) | Já em SI | 3,2 V/m |
| Frequência | $f$ | a calcular [3] | F3 | a calcular |
| Frequência angular | $\omega$ | a calcular [4] | F4 | a calcular |
| Número de onda | $k$ | a calcular [5] | F5 | a calcular |
| Amplitude magnética | $B_m$ | a calcular [6] | Dedução de F7 | a calcular |
| Equação magnética | $B(x,t)$ | a calcular [7] | F6 | a calcular |

### Interface B (saída)

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice incidente | $n$ | a calcular [1] | Mesmo bloco | a calcular |
| Índice transmitido | $n_{ar}$ | 1, (1) | Mesmo ar | 1 |
| Incidência interna | $\beta$ | derivado de [8] | $90^\circ-\alpha$ | a calcular |
| Refração no ar | $\theta_2$ | 77,0°, (3) | Já com a normal | 77,0° |

### Percurso A–B

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Projeção horizontal | $L$ | 75,0 cm, (6) | $75,0\times10^{-2}\ \mathrm m$ | 0,750 m |
| Percurso efetivo | $d$ | a calcular [9] | Trigonometria | a calcular |
| Tempo | $\Delta t$ | a calcular [10] | F3 | a calcular |

## 6. Resolução — fórmula primeiro em cada conta

### Alínea a) (10%) — Índice de refração

#### 🟧 [1] Calcular o índice $n$

**Fórmula original — F1, Formulário p. 2:**

$$n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$$

**Valores e origem:** (1)–(3), hipóteses (X), (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_{ar}$ | 1 | 1, (1) |
| $n$ | 1 | a calcular [1] |
| $\theta_1$ | ° | 46,0, (2) |
| $\theta_2$ | ° | 77,0, (3) |
| $\alpha$ | ° | a calcular [8]; eliminado nesta dedução |
| $\beta$ | ° | complementar de $\alpha$; eliminado |

**Substituição e cálculos:** em A, $1\sin46^\circ=n\sin\alpha$. Em B, $n\sin\beta=1\sin77^\circ$. Como $\beta=90^\circ-\alpha$, então $\sin\beta=\cos\alpha$.

$$\sin\alpha=\frac{\sin46^\circ}{n},\qquad \cos\alpha=\frac{\sin77^\circ}{n}$$

Não conhecemos $\alpha$, mas podemos eliminá-lo elevando ambas as equações ao quadrado e somando:

$$\sin^2\alpha+\cos^2\alpha=\frac{\sin^246^\circ+\sin^277^\circ}{n^2}=1$$

$$n^2=\sin^246^\circ+\sin^277^\circ$$

$$n=\sqrt{0,5174497484\ldots+0,9493970231\ldots}=1,2111344977\ldots$$

Escolhemos a raiz positiva, apropriada ao índice de um material convencional (X).

**Resultado [1] e resposta a):**

$$\boxed{n\approx1,21}$$

É adimensional. O índice superior a 1 é coerente com o raio que se aproxima da normal na entrada. Usar [1] na alínea b) para determinar a velocidade. Não foi fornecida resposta oficial para comparação.

### Alínea b) (11%) — Equação da onda magnética

#### 🟧 [2] Calcular a velocidade no bloco

**Fórmula original F2, p. 2:** $n=c/v$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n$ | 1 | 1,2111344977…, [1] |
| $c$ | m/s | $3,0\times10^8$, formulário p. 2 |
| $v$ | m/s | a calcular [2] |

**Substituição e cálculos:**

$$v=\frac{c}{n}=\frac{3,0\times10^8\ \mathrm{m/s}}{1,2111344977\ldots}$$

**Resultado [2]:** $\boxed{v=2,477016389\ldots\times10^8\ \mathrm{m/s}}$. Usar [2] para calcular f e a amplitude magnética.

#### 🟧 [3] Calcular a frequência

**Fórmulas originais F3, p. 1:** $c=\lambda f$, $f=1/T$, $v=dx/dt$. Dedução da secção 4: $v=\lambda f$, como confirma a sebenta p. 8, diap. 32. Utilizar v, não c, pois (4) é o comprimento de onda **no bloco**.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v$ | m/s | $2,477016389\ldots\times10^8$, [2] |
| $\lambda$ | m | $630\times10^{-9}$, (4) |
| $f$ | Hz | a calcular [3] |
| $T$ | s | auxiliar eliminado, não necessita valor |
| $x,dx,t,dt$ | m, m, s, s | auxiliares da dedução |
| $c$ | m/s | $3,0\times10^8$, constante, não usada diretamente |

**Substituição e cálculos:**

$$f=\frac{v}{\lambda}=\frac{2,477016389\ldots\times10^8\ \mathrm{m/s}}{630\times10^{-9}\ \mathrm m}$$

**Resultado [3]:** $\boxed{f=3,931772046\ldots\times10^{14}\ \mathrm{Hz}}$. Passar para a frequência angular.

#### 🟧 [4] Calcular a frequência angular

**Fórmula original F4, p. 1:** $\omega=2\pi f$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $f$ | Hz | $3,931772046\ldots\times10^{14}$, [3] |
| $\omega$ | rad/s | a calcular [4] |

**Substituição e cálculos:**

$$\omega=2\pi(3,931772046\ldots\times10^{14}\ \mathrm{Hz})$$

**Resultado [4]:** $\boxed{\omega=2,470405235\ldots\times10^{15}\ \mathrm{rad/s}}$. Esta grandeza multiplica o tempo na fase.

#### 🟧 [5] Calcular o número de onda

**Fórmula original F5, p. 1:** $k=2\pi/\lambda$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\lambda$ | m | $630\times10^{-9}$, (4) |
| $k$ | rad/m | a calcular [5] |

**Substituição e cálculos:**

$$k=\frac{2\pi}{630\times10^{-9}\ \mathrm m}$$

**Resultado [5]:** $\boxed{k=9,973310011\ldots\times10^6\ \mathrm{rad/m}}$. Esta grandeza multiplica a distância local x na fase.

#### 🟧 [6] Calcular a amplitude do campo magnético

**Fórmulas originais F6–F7, p. 1:**

$$E=E_m\operatorname{sen}(\omega t-kx),\quad B=B_m\operatorname{sen}(\omega t-kx),\quad c=\frac{E_m}{B_m}$$

$$\varepsilon=-\frac{d\Phi}{dt},\quad \Phi_m=\int\vec B\cdot d\vec A,\quad \mathcal E=\frac{E_{transformada}}{Q},\quad \vec F=q\vec E,\quad W=\vec F\cdot\vec d$$

**Valores e origem antes da dedução:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E_m$ | V/m | 3,2, (5) |
| $B_m$ | T | a calcular [6] |
| $v$ | m/s | $2,477016389\ldots\times10^8$, [2] |
| $\omega$ | rad/s | [4] |
| $k$ | rad/m | [5] |
| $c$ | m/s | constante do formulário; relação de vácuo não aplicada diretamente |
| $E,B,x,t$ | V/m, T, m, s | funções e variáveis (Z), (W) |
| $\varepsilon,\mathcal E,\Phi,\Phi_m$ | V, V, Wb, Wb | auxiliares, eliminados |
| $E_{transformada},W,Q,q,\vec F$ | J, J, C, C, N | auxiliares, eliminados |
| $d\vec A,\vec d,dx,dt$ | m², m, m, s | elementos de integração |
| $h,\ell$ | m | lados infinitesimais da espira imaginária; eliminados |

**Dedução a partir do formulário (não introduz uma nova lei):**

1. Escolher a onda ao longo de +x, E em y e B em z, como em (W). Tomar uma espira retangular imaginária no plano xy, de largura h ao longo de x e altura $\ell$ ao longo de y, orientada com normal +z. A força eletromotriz é o trabalho elétrico por carga: em cada elemento, $dW/q=\vec E\cdot d\vec d$, deduzido das expressões de força e trabalho do formulário. Os lados em x não contribuem pois são perpendiculares a E; os lados em y contribuem com sinais opostos. Assim, $\varepsilon=\ell[E(x+h,t)-E(x,t)]$.
2. Pelo fluxo magnético, $\Phi_m=\ell\int_x^{x+h}B(u,t)\,du$, em que u é uma coordenada auxiliar em metros. Pela Lei de Faraday, $\ell[E(x+h,t)-E(x,t)]=-\ell\int_x^{x+h}\partial B/\partial t\,du$. Dividindo por $\ell h$ e tomando o limite $h\to0$, resulta a relação diferencial deduzida $\partial E/\partial x=-\partial B/\partial t$.
3. Substituir as funções harmónicas de F6: $-kE_m\cos(\omega t-kx)=-\omega B_m\cos(\omega t-kx)$. Como esta identidade tem de valer em todos os pontos e instantes, as amplitudes satisfazem $kE_m=\omega B_m$. Não é necessário dividir por zero nos nós do cosseno.
4. Pela dedução de F3 e pelas fórmulas F4–F5, $\omega/k=2\pi f/(2\pi/\lambda)=f\lambda=v$.

$$\boxed{E_m=vB_m}$$

**Substituição e cálculos:**

$$B_m=\frac{E_m}{v}=\frac{3,2\ \mathrm{V/m}}{2,477016389\ldots\times10^8\ \mathrm{m/s}}$$

**Resultado [6]:**

$$\boxed{B_m=1,291876798\ldots\times10^{-8}\ \mathrm T}$$

O campo magnético é transversal à direção de propagação. Usar [4], [5] e [6] na equação da onda.

#### 🟧 [7] Escrever a equação da onda magnética

**Fórmula original F6, p. 1:** $B=B_m\operatorname{sen}(\omega t-kx)$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $B_m$ | T | $1,291876798\ldots\times10^{-8}$, [6] |
| $\omega$ | rad/s | $2,470405235\ldots\times10^{15}$, [4] |
| $k$ | rad/m | $9,973310011\ldots\times10^6$, [5] |
| $t$ | s | variável |
| $x$ | m | variável ao longo de A–B, (W) |
| $B$ | T | a determinar [7] |
| $\varphi_0$ | rad | fase arbitrária; 0 por (W) |

**Substituição e resultado [7] — resposta da alínea b):**

$$\boxed{B(x,t)=1,29\times10^{-8}\sin\left(2,47\times10^{15}t-9,97\times10^6x\right)\ \mathrm T}$$

Os coeficientes são arredondados para apresentação; a amplitude de 3,2 V/m tem dois algarismos significativos, pelo que $1,3\times10^{-8}$ T é também adequado. A equação fornece a componente magnética com sinal, não o módulo instantâneo (que seria o valor absoluto). No referencial escolhido, $\vec B=B(x,t)\hat z$. A forma geral admite $+\varphi_0$ na fase e outra orientação transversal compatível com E. Não é possível determinar a polarização absoluta nem a fase inicial a partir do enunciado. Não foi dada uma resposta oficial. Na alínea c), reutilizar [1] e [2].

### Alínea c) (9%) — Tempo de propagação dentro do bloco

#### 🟧 [8] Calcular o ângulo interno $\alpha$

**Fórmula original F1, p. 2:** $n_1\sin\theta_{incidente}=n_2\sin\theta_{refratado}$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_1=n_{ar}$ | 1 | 1, (1) |
| $n_2=n$ | 1 | 1,2111344977…, [1] |
| $\theta_1$ | ° | 46,0°, (2) |
| $\alpha$ | ° | a calcular [8] |

**Substituição e cálculos:**

$$\alpha=\arcsin\left(\frac{n_{ar}\sin\theta_1}{n}\right)=\arcsin\left(\frac{1\sin46^\circ}{1,2111344977\ldots}\right)$$

**Resultado [8]:** $\boxed{\alpha=36,43702025\ldots^\circ}$. O arco-seno é a função inversa do seno (não $1/\sin$). O cateto horizontal L está oposto a este ângulo; usar [8] em [9].

#### 🟧 [9] Calcular a distância percorrida

**Relação geométrica:** $\sin\alpha=L/d$. A hipotenusa é o segmento A–B. Hipótese (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\alpha$ | ° | 36,43702025…, [8] |
| $L$ | m | 0,750, (6), convertido na secção 5 |
| $d$ | m | a calcular [9] |

**Substituição e cálculos:**

$$d=\frac{L}{\sin\alpha}=\frac{0,750\ \mathrm m}{\sin36,43702025\ldots^\circ}$$

**Resultado [9]:** $\boxed{d=1,262756312\ldots\ \mathrm m}$. Como esperado, d é maior do que L. Usar [9] e [2] para obter o tempo.

#### 🟧 [10] Calcular o tempo de viagem

**Fórmula original F3, p. 1:** $v=dx/dt$. Com a velocidade constante (X) e x medido ao longo do raio, integrar dá $d=v\Delta t$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v$ | m/s | $2,477016389\ldots\times10^8$, [2] |
| $d$ | m | 1,262756312…, [9] |
| $\Delta t$ | s | a calcular [10] |
| $x,dx,t,dt$ | m, m, s, s | variáveis e diferenciais da dedução |

**Substituição e cálculos:**

$$\Delta t=\frac{d}{v}=\frac{1,262756312\ldots\ \mathrm m}{2,477016389\ldots\times10^8\ \mathrm{m/s}}=5,097892438\ldots\times10^{-9}\ \mathrm s$$

Como 1 ns = $10^{-9}$ s, temos 5,097892438… ns.

**Resultado [10] e resposta c):**

$$\boxed{\Delta t\approx5,10\times10^{-9}\ \mathrm s=5,10\ \mathrm{ns}}$$

Não foi fornecida uma resposta oficial. O tempo corresponde ao caminho interno A–B, não ao trajeto no ar.

## 7. Verificação física e dimensional

| Teste | Verificação | Interpretação |
|---|---|---|
| Índice e velocidade | $n>1$ e $v<c$ | Coerentes com o modelo de material convencional. |
| Entrada | $36,437^\circ<46^\circ$ | Raio aproxima-se da normal ao entrar. |
| Saída | $\beta=90^\circ-\alpha=53,563^\circ<77^\circ$ | Raio afasta-se da normal ao sair. |
| Snell em B | $n\cos\alpha=\sin77^\circ$ | A identidade confirma a saída indicada. |
| Onda | $\omega/k=2,477016389\ldots\times10^8$ m/s | Velocidade igual a [2], fase $\omega t-kx$ avança para +x. |
| Campos | $v B_m=3,2$ V/m | Amplitude coerente com o dado (5). |
| Unidades do campo magnético | $(\mathrm{V/m})/(\mathrm{m/s})=\mathrm{V\,s/m^2}=\mathrm T$ | Compatibilidade dimensional. |
| Tempo | $\mathrm m/(\mathrm{m/s})=\mathrm s$ | Unidade correta; valor positivo. |
| Geometria | $1,2628\ \mathrm m>0,750\ \mathrm m$ | O raio é inclinado. |

**Erro a evitar:** se usar $B_m=E_m/c$, obterá $1,07\times10^{-8}$ T, valor que não corresponde à velocidade no bloco. A diferença é física, não um mero arredondamento. O formulário apresenta a razão com c para o vácuo; a dedução de [6] fundamenta a adaptação ao material. De igual modo, a frequência calculada com c e com o comprimento de onda *no bloco* estaria incorreta.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | «entra num bloco retangular», «emerge» → refração; «comprimento de onda», «campo elétrico», «equação de onda» → ondas eletromagnéticas; «quanto tempo» → velocidade e geometria. |
| **Fórmulas?** | Snell (p. 2), $n=c/v$ (p. 2), $f=1/T$, $v=dx/dt$, $\omega=2\pi f$, $k=2\pi/\lambda$, equações harmónicas e Faraday (p. 1). |
| **Hipóteses?** | (X)–(W): bloco homogéneo, percurso A–B, onda harmónica transversal, referencial local e fase escolhidos. |
| **a) 10%** | $n\approx1,21$. |
| **b) 11%** | $B(x,t)=1,29\times10^{-8}\sin(2,47\times10^{15}t-9,97\times10^6x)$ T (fase inicial escolhida nula, x em m e t em s). |
| **c) 9%** | $\Delta t\approx5,10$ ns. |
| **O que memorizar?** | Ângulos de Snell são medidos às normais. As normais perpendiculares permitem somar os quadrados do seno e cosseno. Usar a velocidade do meio para $f$ e $B_m$. Converter unidades antes da substituição. L não é d. |

**Cadeia de cálculo:** [1] índice → [2] velocidade → [3] frequência → [4] frequência angular → [5] número de onda → [6] amplitude magnética → [7] equação magnética → [8] ângulo interno → [9] percurso → [10] tempo.

## 9. Entrega para VS Code

Extrair o ZIP mantendo este Markdown e `Esquema_Epoca_Recurso_2024_P4.png` na mesma pasta. Abrir o ficheiro `.md` no VS Code e premir `Ctrl + Shift + V` para pré-visualizar. Os delimitadores matemáticos são `$...$` e `$$...$$`. A verificação foi feita ao ficheiro e ao caminho relativo, não na instalação local do VS Code.
