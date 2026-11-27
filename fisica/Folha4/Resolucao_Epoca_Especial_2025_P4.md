![alt text](image-41.png)
![alt text](image-40.png)

## 1. Esboço e leitura do problema

O feixe vem do meio 1 (em baixo), incide na interface horizontal e passa para o meio 2 (em cima). A normal é a reta vertical tracejada. A alínea (b) descreve uma **nova situação de incidência**, distinta da figura original. O segundo painel mostra essa situação. O esquema não estabelece dimensões inexistentes no enunciado.

## 2. Fundamentação exclusivamente a partir do enunciado

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Um feixe de luz, não polarizada» | Luz inicial com direções de polarização aleatórias. | Na alínea (b), interessa a polarização por reflexão; não se aplica Malus sem um polarizador. |
| «com um comprimento de onda de 535×10⁻⁹ m» | ✅ (1) $\lambda_1=535\times10^{-9}\,\mathrm m$; comprimento de onda **no meio 1**. | Relação entre velocidade, frequência e comprimento de onda. |
| «propaga-se no meio 1 com uma velocidade de 1,75×10⁸ m/s» | ✅ (2) $v_1=1,75\times10^8\,\mathrm{m/s}$. | A velocidade não é a do vácuo; permite calcular a frequência e relacionar índices. |
| «e passa para o meio 2, como se mostra na figura» | ✅ (3) ângulo com a interface no meio 1: $\gamma_1=50^\circ$; ✅ (4) ângulo com a interface no meio 2: $\gamma_2=25^\circ$ (leitura direta da figura). | Refração; Lei de Snell com ângulos relativos à normal, a calcular. |
| «Determine a velocidade, a frequência e o comprimento de onda ... no meio 2» | $v_2, f_2, \lambda_2$: a calcular. | Snell, conservação da frequência e relação ondulatória. |
| «para que feixe refletido faça um ângulo de 90º com o refratado» | ✅ (5) ângulo entre os raios de saída $\delta=90^\circ$. | Lei da reflexão, geometria e Snell; deduzir Brewster. |
| «e este, quando viaje no meio 2 só o faça num eixo de polarização» | O texto parece referir-se ao raio refratado. | A condição de Brewster garante a polarização total do **refletido**, não geralmente a do transmitido; explicitar a limitação. |
| «intensidade de campo magnético máximo de 8,5×10⁻⁹ T» | ✅ (6) $B_{m2}=8,5\times10^{-9}\,\mathrm T$. A palavra intensidade refere-se aqui à amplitude magnética, em tesla. | Relacionar os campos e calcular a intensidade média em W/m². |
| «considerando que μ_meio2 ≅ μ₀» | ✅ (7) $\mu_2\simeq\mu_0$. | Permite usar a permeabilidade do vácuo na expressão da intensidade. Não implica $v_2=c$. |

**Conceitos da sebenta (Aulas_8_9.pdf):** página PDF 8, diapositivos 29–30, trata a reflexão e a refração; diapositivo 31 mostra o afastamento/aproximação à normal; diapositivo 32 define $n=c/v$, $v=f\lambda$ e afirma que a frequência se mantém ao atravessar a interface. Página PDF 9, diapositivo 33, relaciona os índices pela lei de Snell. Página 5, diapositivos 18–20: campos transversais, equações harmónicas, vetor de Poynting e intensidade média. Páginas 6–7, diapositivos 24–26: luz não polarizada, filtros e polarização por reflexão (Brewster). O diapositivo 26 apresenta uma representação simplificada da separação das polarizações e indica a tangente de Brewster; vamos deduzi-la do formulário, sem a tomar como fórmula de partida.

## 3. Hipóteses e limitações

| Referência | Hipótese / condição | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Meios homogéneos e isotrópicos, interface plana, estacionária; índice à frequência dada. | Modelo de refração da figura e da sebenta. | Snell, propagação retilínea e conservação da frequência. |
| (Y) | Os arcos de 50° e 25° são relativos à interface. | Os extremos dos arcos estão sobre a superfície; a normal está tracejada verticalmente. | Converter em ângulos de Snell. |
| (Z) | Na alínea b), mantém-se o par de meios e muda-se a direção incidente. | O enunciado pede um novo ângulo. Modelo de Brewster de dielétricos usuais. | Usar a mesma relação de velocidades/índices e a perpendicularidade pedida. |
| (W) | O campo da alínea c) é representado por uma onda plana harmónica local, transversal, com campos em fase e perdas desprezáveis. | É o modelo das equações e da intensidade média do formulário; é fornecida uma amplitude magnética. | Relacionar $E_{m2}$ com $B_{m2}$ e tomar a média harmónica. |
| (V) | Se a luz transmitida tiver polarizações aleatórias, $B_{m2}$ é entendido como amplitude harmónica representativa/equivalente. | A luz incidente é não polarizada; o problema não descreve as amplitudes de cada componente. | Interpretar o resultado numérico da alínea c). Um pico arbitrário de um sinal aleatório não basta para determinar a média. |

**Factos e limites:** não assumimos $n_1=1$ nem $n_2=1$; os meios não são identificados como ar. A permeabilidade aproximada de (7) é um dado, não uma hipótese. A velocidade no meio 2 deve ser calculada. Não se fornecem dados para quantificar o grau de polarização da luz transmitida ou coeficientes de reflexão; não se inventam esses valores.

## 4. Fórmulas do formulário, símbolos SI e unidades de aplicação

Usam-se apenas as leis físicas do **Formulário.pdf**, com relações adicionais deduzidas e distinguidas de geometria, trigonometria e definições. Páginas indicadas são as páginas do PDF.

### F1 — Índice de refração (p. 2)

$$n=\frac{c}{v}$$

Justificação: ✅ (2), passagem entre dois meios e pedido da alínea a); (X). Não se pode substituir $v$ por $c$ sem verificar o meio.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n$ | Índice de refração do meio | 1 (adimensional) |
| $c$ | Velocidade no vácuo | m/s |
| $v$ | Velocidade no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Auxiliares simbólicos; cancelam-se |
| $c$ | m/s | m/s | $3,0\times10^8$, constante do formulário p. 2 |
| $v_1$ | m/s | m/s | $1,75\times10^8$, (2) |
| $v_2$ | m/s | m/s | a calcular [3] |

### F2 — Lei de Snell (p. 2)

$$n_1\sin\theta_{\mathrm{incidente}}=n_2\sin\theta_{\mathrm{refratado}}$$

Justificação: (2), (3), (4), passagem entre meios; também (5) para Brewster. Hipóteses (X), (Y), (Z) na alínea b).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $n_1,n_2$ | Índices dos meios 1 e 2 | 1 |
| $\theta_{\mathrm{incidente}},\theta_{\mathrm{refratado}}$ | Ângulos com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $n_1,n_2$ | 1 | 1 | Simbólicos, F1 |
| $i,r$ | rad | ° | a calcular [1], [2] a partir de (3), (4) |
| $\theta_B,r_B$ | rad | ° | a calcular [7], [8], nova situação (5) |

### F3 — Relação ondulatória e definições de velocidade e frequência (p. 1)

$$c=\lambda f;\qquad v=\frac{dx}{dt};\qquad f=\frac1T$$

Justificação: (1), (2), pedido de frequência e comprimento de onda. (X). A primeira relação é escrita para o vácuo; para um meio material, durante um período $T$ a fase avança um comprimento de onda $\lambda$. Pela definição de velocidade, $v=\lambda/T$; pela definição de frequência, $f=1/T$. Logo $v=\lambda f$, também explicitamente indicada na sebenta, p. 8, diap. 32. Não se introduz uma nova lei física.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $c,v$ | Velocidades no vácuo e no meio | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |
| $x,t$ | Posição e tempo | m, s |
| $T$ | Período | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2; não é $v_1$ nem $v_2$ |
| $v_1,v_2$ | m/s | m/s | (2); a calcular [3] |
| $\lambda_1,\lambda_2$ | m | m | (1); a calcular [6] |
| $f_1,f_2$ | Hz | Hz | a calcular [4], [5] |
| $x,t,T$ | m, s, s | SI | Variáveis/auxiliar de dedução, eliminados |

### F4 — Lei da reflexão (p. 2)

$$\theta_{\mathrm{incidente}}=\theta_{\mathrm{refletido}}$$

Justificação: (5), raio refletido e refratado perpendiculares, (Z).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\theta_{\mathrm{incidente}},\theta_{\mathrm{refletido}}$ | Ângulos de incidência e reflexão com a normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta_B$ | rad | ° | a calcular [7] |
| $\theta_R$ | rad | ° | igual a $\theta_B$ pela lei; auxiliar |

### F5 — Campos harmónicos, relação de amplitudes e parâmetros (p. 1)

$$E=E_m\sin(\omega t-kx);\qquad B=B_m\sin(\omega t-kx)$$
$$c=\frac{E_m}{B_m};\qquad \omega=2\pi f;\qquad k=\frac{2\pi}{\lambda}$$

Justificação: (6), (7), pedido de intensidade média; (W), (V). A relação com $c$ está escrita para o vácuo. No meio 2, a relação correspondente é deduzida abaixo por Faraday, em vez de impor indevidamente a velocidade do vácuo.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $E,E_m$ | Campo elétrico instantâneo e amplitude | V/m |
| $B,B_m$ | Campo magnético instantâneo e amplitude | T |
| $c$ | Velocidade no vácuo | m/s |
| $\omega,k$ | Frequência angular e número de onda | rad/s, rad/m |
| $t,x$ | Tempo e coordenada na direção de propagação | s, m |
| $f,\lambda$ | Frequência e comprimento de onda | Hz, m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E,E_{m2}$ | V/m | V/m | variável; amplitude a calcular [9] |
| $B,B_{m2}$ | T | T | variável; $8,5\times10^{-9}$ (6) |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2; só no vácuo |
| $\omega,k,t,x$ | rad/s, rad/m, s, m | SI | simbólicos na dedução |
| $f,\lambda$ | Hz, m | SI | a calcular [5], [6] |

### F6 — Lei de Faraday, fluxo, trabalho e f.e.m. (p. 1)

$$\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi_m}{dt};\qquad \Phi_m=\int\vec B\cdot d\vec A$$
$$\vec F=q\vec E;\qquad W=\vec F\cdot\vec d;\qquad \mathcal E=\frac{E_{\mathrm{transformada}}}{Q}$$

Justificação: a alínea c) fornece a amplitude magnética (6) no meio material, cuja velocidade é pedida em a). É preciso justificar a relação entre amplitudes quando a velocidade não é $c$. As equações de Faraday e fluxo estão no formulário, e a sua interpretação na sebenta aula_6_7.pdf, p. 6, diapositivos 24–25. A definição de f.e.m. como trabalho por carga é explicada em Aula 4_5.pdf, p. 3, diap. 9. Hipóteses (W), (V).

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\varepsilon_{\mathrm{induzida}},\mathcal E$ | f.e.m. induzida | V |
| $\Phi_m$ | Fluxo magnético | Wb |
| $\vec B,d\vec A$ | Campo e elemento orientado de área | T, m² |
| $t$ | Tempo | s |
| $\vec F,q,\vec E$ | Força, carga de prova, campo elétrico | N, C, V/m |
| $W,\vec d$ | Trabalho, deslocamento | J, m |
| $E_{\mathrm{transformada}},Q$ | Energia transferida, carga | J, C |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon_{\mathrm{induzida}},\mathcal E,\Phi_m$ | V, V, Wb | SI | simbólicos, cancelados na dedução |
| $B,E$ | T, V/m | SI | funções harmónicas F5 |
| $dA,t,\vec d$ | m², s, m | SI | elementos geométricos/variáveis, não fornecidos nem necessários numericamente |
| $\vec F,q,W,E_{\mathrm{transformada}},Q$ | N, C, J, J, C | SI | auxiliares da definição de circulação por carga, eliminados |

### F7 — Vetor de Poynting e intensidade média (p. 1)

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B;\qquad I=|\vec S|_{\mathrm{médio}}=\frac{E_mB_m}{2\mu_0}$$

Justificação: (6), (7) e pedido de intensidade média na alínea c); (W), (V). O meio 2 tem $\mu_2\simeq\mu_0$, pelo que a expressão do formulário pode ser usada com essa aproximação.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\vec S,I$ | Fluxo de energia por área e intensidade média | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $\vec E,E_m$ | Campo elétrico e amplitude | V/m |
| $\vec B,B_m$ | Campo magnético e amplitude | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec S,I_2$ | W/m² | W/m² | variável; intensidade a calcular [10] |
| $\mu_0,\mu_2$ | N/A² | N/A² | $4\pi\times10^{-7}$, formulário p. 2; aproximação (7) |
| $\vec E,E_{m2}$ | V/m | V/m | variável; amplitude a calcular [9] |
| $\vec B,B_{m2}$ | T | T | variável; amplitude (6) |

## 5. Tabelas por meio e interface

### Meio 1 — incidente

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes da resolução |
|---|---|---|---|---|
| Comprimento de onda | $\lambda_1$ | (1) | já em m | $535\times10^{-9}$ m |
| Velocidade | $v_1$ | (2) | já em SI | $1,75\times10^8$ m/s |
| Frequência | $f_1$ | — | F3 | a calcular [4] |
| Índice | $n_1$ | — | F1 | simbólico, cancela-se |
| Polarização | — | texto | nenhuma | não polarizada |

### Interface

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes da resolução |
|---|---|---|---|---|
| Ângulo com superfície, incidência | $\gamma_1$ | (3) | mantido em graus | 50° |
| Ângulo com superfície, refração | $\gamma_2$ | (4) | mantido em graus | 25° |
| Ângulo com normal, incidência | $i$ | — | complementar de (3) | a calcular [1] |
| Ângulo com normal, refração | $r$ | — | complementar de (4) | a calcular [2] |
| Separação dos raios, nova situação | $\delta$ | (5) | mantido em graus | 90° |
| Incidência de Brewster | $\theta_B$ | — | F2, F4 | a calcular [7] |
| Refração de Brewster | $r_B$ | — | geometria | a calcular [8] |

### Meio 2 — transmitido

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes da resolução |
|---|---|---|---|---|
| Velocidade | $v_2$ | — | F1 + F2 | a calcular [3] |
| Frequência | $f_2$ | — | conservação na interface | a calcular [5] |
| Comprimento de onda | $\lambda_2$ | — | F3 | a calcular [6] |
| Índice | $n_2$ | — | F1 | simbólico, cancela-se |
| Amplitude magnética | $B_{m2}$ | (6) | já em SI | $8,5\times10^{-9}$ T |
| Permeabilidade | $\mu_2$ | (7) | constante p. 2 | $\simeq4\pi\times10^{-7}$ N/A² |
| Amplitude elétrica | $E_{m2}$ | — | F5 + F6 | a calcular [9] |
| Intensidade média | $I_2$ | — | F7 | a calcular [10] |

**Unidades:** todos os dados de comprimento, velocidade e campo já estão em SI. Usa-se graus na calculadora (modo DEG) para a geometria e as funções trigonométricas; o radiano é a unidade SI de ângulo. As frequências são em Hz, não em rad/s. As constantes são do formulário, não dados diretos do enunciado.

## 6. Resolução sequencial

### Alínea a) (11%) — velocidade, frequência e comprimento de onda no meio 2

#### 🟧 [1] Ângulo de incidência com a normal

**Relação geométrica:** $i=90^\circ-\gamma_1$ (normal perpendicular à interface, (Y)).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $90^\circ$ | ° | perpendicularidade geométrica |
| $\gamma_1$ | ° | 50°, (3) |
| $i$ | ° | a calcular [1] |

Substituição e cálculo:

$$i=90^\circ-50^\circ=40^\circ$$

**Resultado [1]:** $\boxed{i=40^\circ}$. Usar em Snell.

#### 🟧 [2] Ângulo de refração com a normal

**Relação geométrica:** $r=90^\circ-\gamma_2$ (Y).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $90^\circ$ | ° | perpendicularidade geométrica |
| $\gamma_2$ | ° | 25°, (4) |
| $r$ | ° | a calcular [2] |

$$r=90^\circ-25^\circ=65^\circ$$

**Resultado [2]:** $\boxed{r=65^\circ}$. O raio afasta-se da normal no meio 2; esperamos velocidade maior.

#### 🟧 [3] Velocidade no meio 2

**Fórmulas originais:** Snell e índice, formulário p. 2 (F1, F2):

$$n_1\sin i=n_2\sin r;\qquad n=\frac{c}{v}$$

Dedução: substituímos $n_1=c/v_1$ e $n_2=c/v_2$:

$$\frac{c}{v_1}\sin i=\frac{c}{v_2}\sin r$$
$$\frac{\sin i}{v_1}=\frac{\sin r}{v_2}\quad\Longrightarrow\quad v_2=v_1\frac{\sin r}{\sin i}$$

O $c$ cancela-se; não é preciso saber os índices absolutos.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $n_1,n_2$ | 1 | auxiliares substituídos por F1 |
| $c$ | m/s | constante do formulário p. 2, cancela-se |
| $i$ | ° | 40°, [1] |
| $r$ | ° | 65°, [2] |
| $v_1$ | m/s | $1,75\times10^8$, (2) |
| $v_2$ | m/s | a calcular [3] |

Substituição:

$$v_2=(1,75\times10^8\,\mathrm{m/s})\frac{\sin65^\circ}{\sin40^\circ}$$
$$v_2=(1,75\times10^8\,\mathrm{m/s})\frac{0,906307787\ldots}{0,642787610\ldots}$$

**Resultado [3]:**

$$\boxed{v_2=2,4674380828\ldots\times10^8\,\mathrm{m/s}}$$

Usaremos a velocidade em [6] e [9], sem arredondar. A velocidade aumentou, de acordo com o afastamento da normal.

#### 🟧 [4] Frequência no meio 1

**Fórmulas originais (F3, formulário p. 1):** $c=\lambda f$, $v=dx/dt$, $f=1/T$. No meio material deduzimos $v=\lambda/T=\lambda f$, como explicado em F3; (X).

Isolamos $f_1=v_1/\lambda_1$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v_1$ | m/s | $1,75\times10^8$, (2) |
| $\lambda_1$ | m | $535\times10^{-9}$, (1) |
| $f_1$ | Hz | a calcular [4] |
| $x,t,T,c$ | m, s, s, m/s | auxiliares da dedução; não necessários na substituição |

$$f_1=\frac{1,75\times10^8\,\mathrm{m/s}}{535\times10^{-9}\,\mathrm m}=\frac{1,75}{535}\times10^{17}\,\mathrm{s^{-1}}$$

**Resultado [4]:**

$$\boxed{f_1=3,2710280374\ldots\times10^{14}\,\mathrm{Hz}}$$

A frequência é o número de oscilações por segundo; precisamos dela para [5].

#### 🟧 [5] Frequência no meio 2

**Fundamentação:** Aulas_8_9.pdf, p. 8, diap. 32: a frequência permanece a mesma ao passar de um meio para outro (X). É uma condição física apresentada na sebenta, não uma fórmula exterior.

$$f_2=f_1$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $f_1$ | Hz | [4] |
| $f_2$ | Hz | a calcular [5] |

$$f_2=3,2710280374\ldots\times10^{14}\,\mathrm{Hz}$$

**Resultado [5]:** $\boxed{f_2=f_1\simeq3,27\times10^{14}\,\mathrm{Hz}}$. Usar [6].

#### 🟧 [6] Comprimento de onda no meio 2

**Fórmulas originais (F3, formulário p. 1):** $c=\lambda f$, $v=dx/dt$, $f=1/T$. Relação deduzida para o meio material: $v_2=\lambda_2 f_2$ (F3, X).

$$\lambda_2=\frac{v_2}{f_2}$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $v_2$ | m/s | [3], sem arredondamento |
| $f_2$ | Hz | [5], sem arredondamento |
| $\lambda_2$ | m | a calcular [6] |
| $c,x,t,T$ | m/s, m, s, s | auxiliares da relação F3, eliminados |

$$\lambda_2=\frac{2,4674380828\ldots\times10^8\,\mathrm{m/s}}{3,2710280374\ldots\times10^{14}\,\mathrm{Hz}}$$
$$\lambda_2=7,5433107104\ldots\times10^{-7}\,\mathrm m$$

**Resultado [6]:** $\boxed{\lambda_2\simeq7,54\times10^{-7}\,\mathrm m}$. Conversão: $7,5433107104\ldots\times10^{-7}\,\mathrm m\times10^9\,\mathrm{nm/m}=754,331071\ldots\,\mathrm{nm}$.

**Resposta da alínea a):**

$$\boxed{v_2\simeq2,47\times10^8\,\mathrm{m/s};\quad f_2\simeq3,27\times10^{14}\,\mathrm{Hz}}$$
$$\boxed{\lambda_2\simeq7,54\times10^{-7}\,\mathrm m\;(754\,\mathrm{nm})}$$

Não foi fornecida correção oficial. Os três resultados são coerentes entre si e com a figura.

### Alínea b) (9%) — Ângulo de Brewster

#### 🟧 [7] Ângulo de incidência para raios refletido e refratado perpendiculares

**Fórmulas originais:** formulário p. 2 (F4, F2, F1):

$$\theta_{\mathrm{incidente}}=\theta_{\mathrm{refletido}};\qquad n_1\sin\theta_{\mathrm{incidente}}=n_2\sin\theta_{\mathrm{refratado}};\qquad n=\frac{c}{v}$$

Na nova situação, designamos a incidência por $\theta_B$, a reflexão por $\theta_R$ e a refração por $r_B$.

Por reflexão, $\theta_R=\theta_B$. Os raios refletido e refratado fazem 90° entre si (5); pela geometria do segundo painel:

$$\theta_R+90^\circ+r_B=180^\circ\quad\Longrightarrow\quad r_B=90^\circ-\theta_B$$

Aplicando Snell:

$$n_1\sin\theta_B=n_2\sin(90^\circ-\theta_B)=n_2\cos\theta_B$$

Dividindo por $n_1\cos\theta_B$ (ângulo agudo):

$$\tan\theta_B=\frac{n_2}{n_1}=\frac{c/v_2}{c/v_1}=\frac{v_1}{v_2}$$

Deduzimos assim a expressão de Brewster (também ilustrada no diapositivo 26, p. 7):

$$\theta_B=\tan^{-1}\left(\frac{v_1}{v_2}\right)$$

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\theta_B$ | ° | a calcular [7] |
| $\theta_R$ | ° | igual a $\theta_B$, F4 |
| $r_B$ | ° | complementar, a calcular [8] |
| $\delta$ | ° | 90°, (5) |
| $n_1,n_2$ | 1 | substituídos, F1 |
| $c$ | m/s | constante, cancela-se |
| $v_1$ | m/s | $1,75\times10^8$, (2) |
| $v_2$ | m/s | [3], sem arredondamento |

$$\theta_B=\tan^{-1}\left(\frac{1,75\times10^8\,\mathrm{m/s}}{2,4674380828\ldots\times10^8\,\mathrm{m/s}}\right)$$
$$\theta_B=\tan^{-1}\left(\frac{\sin40^\circ}{\sin65^\circ}\right)$$

**Resultado [7]:** $\boxed{\theta_B=35,3457013386\ldots^\circ}$, relativamente à normal. O arco relativamente à superfície é o complementar; [8] permite verificá-lo.

#### 🟧 [8] Ângulo de refração na situação de Brewster

**Relação geométrica:** $r_B=90^\circ-\theta_B$ (dedução em [7], (5), (Z)).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $90^\circ$ | ° | (5) e geometria |
| $\theta_B$ | ° | [7] |
| $r_B$ | ° | a calcular [8] |

$$r_B=90^\circ-35,3457013386\ldots^\circ$$

**Resultado [8]:** $\boxed{r_B=54,6542986614\ldots^\circ}$. O ângulo de incidência medido com a superfície também é este complementar.

**Resposta da alínea b):** $\boxed{\theta_B\simeq35,35^\circ\text{ com a normal}}$ (ou cerca de 54,65° com a superfície). O ângulo de refração é aproximadamente 54,65° com a normal.

**Atenção à redação da alínea:** o ângulo de Brewster determina a situação em que o raio refletido é linearmente polarizado perpendicularmente ao plano de incidência. O diapositivo 26 (p. 7) apresenta uma representação simplificada com polarizações preferenciais da luz refletida e transmitida. A condição geométrica, só por si, não garante que o raio refratado tenha uma única componente. O exercício 9 desta matéria explica expressamente a polarização total do refletido. No modelo dielétrico usual, a componente paralela não se reflete neste ângulo e é transmitida; parte da componente perpendicular também pode ser transmitida. Assim, o refratado é geralmente parcialmente polarizado. Não se pode garantir a condição literal de polarização total no meio 2 sem condições adicionais (por exemplo, um filtro ideal), não dadas. Não calculamos um grau de polarização inexistente nos dados. A resposta acima satisfaz a condição angular pedida. Não existe correção oficial fornecida.

### Alínea c) (10%) — Intensidade média no meio 2

#### 🟧 [9] Amplitude do campo elétrico no meio 2

**Fórmulas originais:** formulário p. 1 (F5 e F6): $c=E_m/B_m$ (vácuo), $E=E_m\sin(\omega t-kx)$, $B=B_m\sin(\omega t-kx)$, $\omega=2\pi f$, $k=2\pi/\lambda$; $\varepsilon_{\mathrm{induzida}}=-d\Phi_m/dt$, $\Phi_m=\int\vec B\cdot d\vec A$; $\vec F=q\vec E$, $W=\vec F\cdot\vec d$, $\mathcal E=E_{\mathrm{transformada}}/Q$.

O valor $B_{m2}$ foi dado no **meio 2**, cuja velocidade foi calculada em [3]. O facto de $\mu_2\simeq\mu_0$ não implica que a velocidade nesse meio seja $c$. Não se pode aplicar literalmente $c=E_m/B_m$ ao meio 2.

**Dedução para o meio material (W, V), a partir das fórmulas do formulário:**

1. Escolhemos um referencial local em que a propagação é segundo $+x$, $\vec E$ segundo $y$ e $\vec B$ segundo $z$. São perpendiculares e em fase (Aulas_8_9.pdf, p. 5, diap. 18–20). Esta escolha serve apenas à demonstração; o enunciado não especifica uma orientação absoluta.
2. Consideramos um pequeno retângulo fixo no plano $xy$, de lados $dx$ e $h$. Pela força elétrica, trabalho e f.e.m. por carga do formulário, a circulação elétrica no seu contorno é a f.e.m. induzida. Percorrendo-o no sentido anti-horário visto de $+z$, os lados horizontais não contribuem; os verticais dão $h[E(x+dx,t)-E(x,t)]$.
3. Pelo fluxo e Faraday, $h[E(x+dx,t)-E(x,t)]=-\partial_t\int_x^{x+dx} B(u,t)h\,du$. Dividindo por $h\,dx$ e tomando o limite de um retângulo infinitesimal, resulta $\partial E/\partial x=-\partial B/\partial t$.
4. Substituindo as duas equações harmónicas do formulário, obtém-se $-kE_m\cos(\omega t-kx)=-\omega B_m\cos(\omega t-kx)$. Como a igualdade vale em todos os instantes, igualam-se os coeficientes: $kE_m=\omega B_m$.
5. Das definições de $k$ e $\omega$, $\omega/k=(2\pi f)/(2\pi/\lambda)=\lambda f=v$ (F3). Logo:

$$\frac{E_m}{B_m}=\frac{\omega}{k}=v$$

Esta é uma dedução, não uma nova fórmula física importada. O caso $v=c$ recupera a expressão original do formulário.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $E,E_m,B,B_m$ | V/m, V/m, T, T | funções/amplitudes F5; no meio 2, $E_{m2}$ a calcular; $B_{m2}$ dado (6) |
| $\omega,k,x,t,f,\lambda$ | rad/s, rad/m, m, s, Hz, m | simbólicos; $f_2$ [5], $\lambda_2$ [6], cancelam-se em $v$ |
| $c$ | m/s | constante no vácuo; não usada como velocidade do meio |
| $v_2$ | m/s | [3], sem arredondamento |
| $dx,h,u,dA$ | m, m, m, m² | variáveis geométricas auxiliares da dedução; eliminadas |
| $\varepsilon_{\mathrm{induzida}},\Phi_m,\mathcal E$ | V, Wb, V | auxiliares da dedução F6 |
| $\vec F,q,W,\vec d,E_{\mathrm{transformada}},Q$ | N, C, J, m, J, C | auxiliares da dedução da circulação; eliminados |

Isolando $E_{m2}$ e substituindo:

$$E_{m2}=v_2B_{m2}$$
$$E_{m2}=(2,4674380828\ldots\times10^8\,\mathrm{m/s})(8,5\times10^{-9}\,\mathrm T)$$
$$E_{m2}=(2,4674380828\ldots\times8,5)\times10^{-1}\,\mathrm{V/m}$$

**Resultado [9]:** $\boxed{E_{m2}=2,0973223704\ldots\,\mathrm{V/m}}$. É a amplitude, não o valor eficaz nem o valor instantâneo. Usar em [10].

#### 🟧 [10] Intensidade média da onda no meio 2

**Fórmulas originais:** formulário p. 1 (F7):

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B;\qquad I=|\vec S|_{\mathrm{médio}}=\frac{E_mB_m}{2\mu_0}$$

O enunciado pede média, não valor máximo de $\vec S$. O fator $1/2$ corresponde à média temporal de $\sin^2$ para a onda harmónica. A aproximação (7) permite utilizar $\mu_0$ no meio 2; hipóteses (W), (V).

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec S$ | W/m² | variável instantânea, média pretendida |
| $\vec E,\vec B$ | V/m, T | variáveis instantâneas, substituídas pelas amplitudes |
| $I_2$ | W/m² | a calcular [10] |
| $E_{m2}$ | V/m | [9], sem arredondamento |
| $B_{m2}$ | T | $8,5\times10^{-9}$, (6) |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2; (7) |

$$I_2\simeq\frac{E_{m2}B_{m2}}{2\mu_0}$$
$$I_2\simeq\frac{(2,0973223704\ldots\,\mathrm{V/m})(8,5\times10^{-9}\,\mathrm T)}{2(4\pi\times10^{-7}\,\mathrm{N/A^2})}$$
$$I_2\simeq\frac{17,827240148\ldots}{8\pi}\times10^{-2}\,\mathrm{W/m^2}$$
$$I_2\simeq0,0070932334783\ldots\,\mathrm{W/m^2}$$

**Resposta da alínea c) [10]:**

$$\boxed{I_2\simeq7,09\times10^{-3}\,\mathrm{W/m^2}}$$

Com dois algarismos significativos, coerentes com $B_{m2}$: $7,1\times10^{-3}\,\mathrm{W/m^2}$. A resposta é condicionada ao modelo harmónico representativo. Não foi fornecida a resolução oficial. Se se aplicasse diretamente $c=E_m/B_m$, obter-se-ia aproximadamente $8,62\times10^{-3}\,\mathrm{W/m^2}$, mas isso corresponderia a assumir a velocidade do vácuo e contrariaria a velocidade [3]; não é o resultado físico adotado.

## 7. Verificação e interpretação

| Aspeto | Verificação |
|---|---|
| Direções dos raios | $i=40^\circ$, $r=65^\circ$: afastamento da normal. |
| Velocidades | $v_1<v_2<c$: meio 2 tem menor índice de refração, em conformidade com Snell. |
| Frequência | Igual em ambos os meios, conforme diapositivo 32. |
| Comprimento de onda | $\lambda_2>\lambda_1$, coerente com o aumento de velocidade e frequência constante. |
| Ângulo de Brewster | $35,3457\ldots^\circ+54,6543\ldots^\circ=90^\circ$; a incidência e reflexão são iguais. |
| Campos | $E_{m2}/B_{m2}=v_2$, não $c$; amplitudes positivas. |
| Intensidade | $I_2>0$ e unidade correta. Como $\mathrm T=\mathrm{N/(A\,m)}$, $((\mathrm{V/m})\,\mathrm T)/(\mathrm{N/A^2})=\mathrm{VA/m^2}=\mathrm{W/m^2}$. |
| Polarização | A perpendicularidade dos raios não significa que ambos estejam totalmente polarizados; a condição garante a polarização total do refletido no modelo dielétrico. |

A hipótese de onda harmónica na alínea c) não permite identificar a forma temporal de um feixe aleatório real; o dado de amplitude magnética é interpretado no sentido do formulário. Não foi assumida a conservação da intensidade entre meios (parte da energia pode ser refletida).

## 8. Resumo para o exame

**Matéria?** Refração («passa para o meio 2»), conservação da frequência («comprimento de onda ... velocidade»), Brewster («ângulo de 90º»), intensidade média («campo magnético máximo»).

**Fórmulas?** Snell e $n=c/v$ (p. 2) para a velocidade; relação ondulatória deduzida de F3 (p. 1) para a frequência e comprimento de onda; Snell, reflexão e geometria para Brewster (p. 2); Faraday, equações dos campos e Poynting (p. 1) para a amplitude elétrica e intensidade no meio material.

**Hipóteses?** (X)–(V) na tabela inicial; atenção especial à interpretação do campo máximo numa onda não polarizada e ao facto de $\mu_2\simeq\mu_0$ não implicar $v_2=c$.

| Alínea | Resposta final |
|---|---|
| a) 11% | $v_2\simeq2,47\times10^8$ m/s; $f_2\simeq3,27\times10^{14}$ Hz; $\lambda_2\simeq7,54\times10^{-7}$ m |
| b) 9% | $\theta_B\simeq35,35^\circ$ com a normal; o refletido fica totalmente polarizado; a polarização total do refratado não é garantida |
| c) 10% | $I_2\simeq7,09\times10^{-3}$ W/m², no modelo harmónico |

**O que memorizar?** Os ângulos de Snell medem-se à normal; a frequência conserva-se na refração; quanto mais rapidamente se propaga a onda, maior é o comprimento de onda à mesma frequência; Brewster resulta de Snell e da perpendicularidade entre raios de saída; o fator $1/2$ corresponde à intensidade média harmónica; usar a velocidade do meio para relacionar os campos.

**VS Code:** manter este Markdown e `Esquema_Epoca_Especial_2025_P4.png` na mesma pasta. Abrir o Markdown e premir `Ctrl + Shift + V` para a pré-visualização com suporte de matemática.
