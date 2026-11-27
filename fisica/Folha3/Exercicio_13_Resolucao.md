![alt text](image-7.png)
![alt text](image-6.png)

## 1. Esboço visual — O que tenho? Onde? O que procuro?

O esquema reproduz a posição relativa dos pontos A e P, o anteparo, a velocidade inicial e o campo magnético. A partícula entra pela abertura A, deslocando-se para cima, e acaba por atingir o anteparo em P, à esquerda de A.

- As cruzes representam um campo magnético que entra no plano da folha (sentido $-z$). O sentido positivo de $z$ sai da folha, num referencial cartesiano destro.
- A seta verde representa a velocidade inicial, conhecida, no sentido $+y$.
- O arco tracejado a laranja e o centro C representam a trajetória a demonstrar, não um dado explícito. A distância AP é medida em linha reta, não ao longo do arco.
- 🟧 [1] a [5] conduzem à resposta da alínea a); 🟧 [6] a [8] conduzem à resposta da alínea b).

## 2. Fundamentação exclusivamente a partir do enunciado

**Matéria:** Temática 3 — Campos magnéticos, força magnética e movimento circular. Primeiro identificamos as palavras que autorizam a escolha das fórmulas, antes de as escrevermos.

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma partícula de massa 2,0×10⁻⁸ kg» | ✅ (1) $m=2,0\times10^{-8}\ \mathrm{kg}$ | A massa permite relacionar a força responsável pela curvatura com a velocidade e o raio. |
| «é lançada perpendicularmente a um campo magnético» | ✅ (2) $\vec B=-4,0\times10^{-2}\hat e_z\ \mathrm{T}$; velocidade perpendicular ao campo | A força magnética é determinada pelo produto vetorial da velocidade e do campo. Como os vetores são perpendiculares, a força tem intensidade máxima para os módulos dados. |
| «com velocidade» $\vec v=50\hat e_y\ (m/s)$ | ✅ (3) $v=50\ \mathrm{m/s}$, sentido $+y$ | A velocidade intervém na força magnética, na força centrípeta e na velocidade angular. |
| «atingindo o anteparo no ponto P a 2,5 cm de A» | ✅ (4) $d=AP=2,5\ \mathrm{cm}$; P à esquerda de A e à mesma altura (figura) | Permite determinar geometricamente o raio, depois de justificar a trajetória circular. Não podemos identificar imediatamente $d$ com o raio. |
| «Tal como se indica na figura.» | ✅ (5) Abertura em A, anteparo horizontal, campo a entrar na folha; A e P alinhados horizontalmente | Permite determinar a direção da força inicial e a fração da circunferência efetivamente percorrida. |
| «A carga da partícula e indique o respetivo sinal.» | 🟧 [4] sinal de $q$ = a calcular; 🟧 [5] $q$ = a calcular | A intensidade da força permite obter o módulo da carga; o produto vetorial e a curvatura determinam o sinal. |
| «O intervalo de tempo que a partícula demora a atingir a posição P.» | 🟧 [8] $\Delta t$ = a calcular | As relações entre velocidade angular, frequência e período permitem calcular o tempo de voo. |

### Conceitos essenciais nas sebentas

| Fonte (página física do PDF) | Conceito confirmado |
|---|---|
| `aula_6_7.pdf`, p. 1, diapositivo 5 | O campo magnético é uma grandeza vetorial. |
| `aula_6_7.pdf`, p. 2, diapositivos 6 e 7 | A força magnética é perpendicular ao plano formado pela velocidade e pelo campo; o seu módulo resulta do produto vetorial. O sentido pode ser obtido pela regra da mão direita ou pelo determinante. |
| `aula_6_7.pdf`, p. 2, diapositivo 8 | A força magnética não altera a intensidade da velocidade, mas pode alterar a direção e a trajetória da partícula. |
| `Aulas_8_9.pdf`, p. 3, diapositivo 10 | A frequência e o período são grandezas inversas; período é o tempo de um ciclo completo. |
| `1_aula inicial.pdf`, p. 10, diapositivo 19 | Prefixo centi: $10^{-2}$; prefixo mili: $10^{-3}$. |

As sebentas fundamentam os conceitos; as fórmulas físicas usadas abaixo são retiradas exclusivamente de `Formulário.pdf`, p. 1. As operações de geometria, conversão de unidades e álgebra são explicitamente identificadas como tal.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | O campo magnético é uniforme e constante no espaço e no tempo durante o voo. | O enunciado fornece um único vetor $\vec B$ e a figura representa cruzes regularmente distribuídas. | Garantir que a intensidade da força magnética é constante para uma velocidade de módulo constante. |
| (Y) | A força magnética é a única força relevante durante o voo; desprezam-se gravidade, campo elétrico e resistência do meio. | O enunciado só fornece um campo magnético e pede a carga com base na trajetória. Não afirma expressamente que as restantes forças sejam nulas. | Identificar a força magnética com a força centrípeta e obter uma resposta única. |
| (Z) | A partícula atinge P no primeiro reencontro com o anteparo, sem obstáculos adicionais. | A figura mostra um anteparo contínuo desde P até próximo da abertura A e o enunciado diz que a partícula o atinge em P. | Identificar o tempo de voo com meia volta, sem revoluções adicionais. |
| (W) | Referencial cartesiano destro, com $+x$ para a direita, $+y$ para cima e $+z$ a sair da folha. | É coerente com a figura e com o vetor $\vec B$ negativo em $z$. | Determinar corretamente o sinal do produto vetorial. |

**Limitação:** a resolução é a do modelo magnético ideal (X)–(Z). Se outras forças significativas existissem, os dados não bastariam para obter a mesma trajetória circular e a mesma carga. Não tomamos a resposta do professor como premissa.

## 4. Fórmulas do formulário, símbolos SI e unidades de aplicação

### 4.1. Força magnética sobre uma carga em movimento

**Expressão original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Justificação: «partícula», «lançada perpendicularmente a um campo magnético» ✅ (2) e «com velocidade» ✅ (3). Hipóteses (X) e (W); (Y) é necessária quando identificarmos esta força com a resultante.

O símbolo $\times$ é o produto vetorial. Pela sua definição matemática, o módulo da expressão é

$$F_m=|q|vB\sin\theta.$$

Não é uma nova fórmula física independente: é o módulo da expressão do formulário, também apresentado em `aula_6_7.pdf`, p. 2, diapositivo 7. O módulo $B$ é positivo; o sinal negativo da componente $B_z$ indica o sentido, não uma intensidade negativa.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec F_m$, $F_m$ | Vetor e módulo da força magnética | N |
| $q$, $|q|$ | Carga algébrica e módulo da carga | C |
| $\vec v$, $v$ | Velocidade e respetivo módulo | m/s |
| $\vec B$, $B$ | Campo magnético e respetivo módulo | T (tesla) |
| $\theta$ | Ângulo entre velocidade e campo | rad |
| $\hat e_x,\hat e_y,\hat e_z$ | Vetores unitários do referencial | Adimensionais |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec F_m$, $F_m$ | N | N | A eliminar na igualdade com a força centrípeta; sentido a estabelecer em [4] |
| $q$, $|q|$ | C | C | 🟧 [5] A calcular; sinal em [4] |
| $\vec v$, $v$ | m/s | m/s | $50\hat e_y$; módulo 50, ✅ (3) |
| $\vec B$, $B$ | T | T | $-4,0\times10^{-2}\hat e_z$; módulo $4,0\times10^{-2}$, ✅ (2) |
| $\theta$ | rad | ° (e rad) | 🟧 [3] A determinar |
| $\hat e_x,\hat e_y,\hat e_z$ | — | — | Base cartesiana (W) |

### 4.2. Força centrípeta

**Expressão original — Formulário.pdf, p. 1:**

$$F_c=m\frac{v^2}{R}$$

Justificação: temos massa ✅ (1), velocidade ✅ (3) e desvio até P ✅ (4), (5). A expressão será aplicável depois de justificarmos a trajetória circular por ação de um campo uniforme perpendicular à velocidade (X), (Y).

**Força centrípeta** não é uma força adicional que se soma à força magnética: é a designação da componente da força resultante que aponta para o centro e curva a trajetória. Neste modelo, a força magnética desempenha essa função.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $F_c$ | Módulo da força centrípeta | N |
| $m$ | Massa | kg |
| $v$ | Módulo da velocidade | m/s |
| $R$ | Raio da trajetória circular | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $F_c$ | N | N | A eliminar por igualdade com $F_m$ |
| $m$ | kg | kg | $2,0\times10^{-8}$, ✅ (1) |
| $v$ | m/s | m/s | 50, ✅ (3) |
| $R$ | m | m | 🟧 [2] A calcular a partir de ✅ (4), (5) |

### 4.3. Velocidade angular

**Expressão original — Formulário.pdf, p. 1:**

$$\omega=\frac{v}{R}$$

Justificação: o enunciado fornece a velocidade ✅ (3) e a geometria do percurso ✅ (4), (5). A velocidade angular mede o ângulo percorrido por unidade de tempo; hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Módulo da velocidade angular | rad/s |
| $v$ | Módulo da velocidade linear | m/s |
| $R$ | Raio | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [6] A calcular |
| $v$ | m/s | m/s | 50, ✅ (3) |
| $R$ | m | m | 🟧 [2] A calcular |

### 4.4. Relação entre velocidade angular e frequência

**Expressão original — Formulário.pdf, p. 1:**

$$\omega=2\pi f$$

Justificação: para obter o tempo de voo, a velocidade angular relaciona-se com a frequência do movimento circular, com base em ✅ (3), (4), (5) e hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Velocidade angular | rad/s |
| $f$ | Número de voltas por unidade de tempo | Hz |
| $2\pi$ | Ângulo correspondente a uma volta completa | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | 🟧 [6] A calcular |
| $f$ | Hz | Hz | A eliminar por substituição de $f=1/T$ |
| $2\pi$ | rad | rad | Uma volta completa (geometria) |

### 4.5. Relação entre frequência e período

**Expressão original — Formulário.pdf, p. 1:**

$$f=\frac{1}{T}$$

Justificação: «intervalo de tempo que a partícula demora a atingir a posição P» e a geometria ✅ (4), (5). Com (X), (Y), o período é constante; com (Z), o tempo pedido é a fração de um período correspondente ao primeiro impacto.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $f$ | Frequência | Hz |
| $T$ | Período de uma volta completa (não confundir com T, símbolo da unidade tesla) | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $f$ | Hz | Hz | A eliminar por substituição |
| $T$ | s | s | 🟧 [7] A calcular |

## 5. Tabelas por objeto e organização dos cálculos

### 5.1. Partícula

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Massa | $m$ | ✅ (1) | Já no SI | $2,0\times10^{-8}\ \mathrm{kg}$ |
| Velocidade inicial | $\vec v$ | ✅ (3) | Já no SI | $50\hat e_y\ \mathrm{m/s}$ |
| Carga e sinal | $q$ | Pergunta a) | Produto vetorial e igualdade das forças | [4], [5] A calcular |

### 5.2. Região do campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Campo magnético | $\vec B$ | ✅ (2) | Já no SI | $-4,0\times10^{-2}\hat e_z\ \mathrm{T}$ |
| Intensidade | $B$ | ✅ (2) | Módulo da componente $-4,0\times10^{-2}$ | $4,0\times10^{-2}\ \mathrm{T}$ |
| Ângulo entre os vetores | $\theta$ | ✅ (2), (3) | Geometria vetorial | [3] A determinar |

### 5.3. Anteparo e trajetória

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Distância entre A e P | $d$ | 2,5 cm ✅ (4) | Converter para metros | [1] A calcular |
| Raio | $R$ | ✅ (4), (5) | Geometria circular | [2] A calcular |
| Velocidade angular | $\omega$ | ✅ (3), [2] | Fórmula do formulário | [6] A calcular |
| Período | $T$ | [6] | Combinar duas fórmulas do formulário | [7] A calcular |
| Tempo de voo | $\Delta t$ | Pergunta b), ✅ (5) | Fração do período | [8] A calcular |

**Ordem:** [1] distância SI → [2] raio → [3] ângulo → [4] sinal → [5] carga (a) → [6] velocidade angular → [7] período → [8] tempo de voo (b).

---

## 6. Resolução da alínea a) — Carga da partícula e respetivo sinal

### 🟧 [1] Converter a distância AP para metros

**Objetivo:** trabalhar em unidades SI.

**Relação de conversão (não é uma fórmula física):**

$$1\ \mathrm{cm}=10^{-2}\ \mathrm m$$

Fonte: `1_aula inicial.pdf`, p. 10, diapositivo 19 (prefixo centi).

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $d$ (original) | cm | 2,5 | ✅ (4) |
| $d$ (convertido) | m | A calcular | 🟧 [1] |
| Fator de conversão | m/cm | $10^{-2}$ | Definição do prefixo |

**Substituição e cálculos:**

$$d=2,5\ \mathrm{cm}\times\frac{10^{-2}\ \mathrm m}{1\ \mathrm{cm}}=2,5\times10^{-2}\ \mathrm m$$

**Resultado [1]:**

$$\boxed{d=0,025\ \mathrm m}$$

**Próximo passo:** distinguir a distância AP do raio da trajetória.

### 🟧 [2] Demonstrar a trajetória semicircular e calcular o raio

**Objetivo:** obter o raio necessário para a expressão da força centrípeta.

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B,\qquad F_c=m\frac{v^2}{R}$$

Da primeira expressão, a força é perpendicular à velocidade e ao campo. Com (X), (Y) e a perpendicularidade inicial, a força permanece no plano $xy$ e perpendicular à velocidade durante o voo. Não altera o módulo da velocidade (sebenta `aula_6_7.pdf`, p. 2, diapositivo 8). Como $B$, $|q|$ e $v$ são constantes, o módulo da força magnética também é constante. Uma força resultante de módulo constante, sempre perpendicular à velocidade, produz neste plano uma trajetória circular de raio constante: na expressão de $F_c$, tanto $m$ como $v$ e $F_c$ são constantes.

**Geometria do círculo:**

1. Em A, a velocidade é vertical para cima, portanto a tangente à circunferência é vertical.
2. O raio perpendicular a essa tangente é horizontal: o centro C está sobre a reta AP.
3. Como A e P são dois pontos distintos da circunferência e a reta que os une passa pelo centro, AP é um **diâmetro**.
4. O arco acima do anteparo corresponde a meia circunferência (180°), e C fica a meio de AP. A direção para o centro, em A, é para a esquerda. Não é uma hipótese sobre o sinal da carga; resulta da geometria.

Relação geométrica (não é uma fórmula física adicional):

$$d=2R\quad\Longrightarrow\quad R=\frac d2$$

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $d$ | m | $2,5\times10^{-2}$ | 🟧 [1] |
| $R$ | m | A calcular | 🟧 [2] |
| 2 | — | 2 | Diâmetro = dois raios |

**Substituição:**

$$R=\frac{2,5\times10^{-2}\ \mathrm m}{2}$$

**Cálculos:**

$$R=1,25\times10^{-2}\ \mathrm m$$

**Resultado [2]:**

$$\boxed{R=0,0125\ \mathrm m=1,25\ \mathrm{cm}}$$

Mantemos todos os algarismos durante os cálculos seguintes. **Próximo passo:** obter o ângulo entre os vetores.

### 🟧 [3] Determinar o ângulo entre velocidade e campo magnético

**Objetivo:** determinar o fator trigonométrico da intensidade da força.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

O módulo do produto vetorial é $F_m=|q|vB\sin\theta$.

| Símbolo | Unidade | Valor ou informação | Origem |
|---|---|---|---|
| $\vec v$ | m/s | $50\hat e_y$ | ✅ (3) |
| $\vec B$ | T | $-4,0\times10^{-2}\hat e_z$ | ✅ (2) |
| $\theta$ | ° (rad) | A determinar | 🟧 [3] |

**Aplicação geométrica:** a velocidade é paralela ao eixo $y$ e o campo é paralelo ao eixo $z$. Os eixos são perpendiculares. O sinal negativo do campo não altera a perpendicularidade.

**Resultado [3]:**

$$\boxed{\theta=90^\circ=\frac{\pi}{2}\ \mathrm{rad},\qquad\sin\theta=1}$$

Logo, $F_m=|q|vB$. **Próximo passo:** determinar o sinal da carga pelo sentido da curvatura.

### 🟧 [4] Determinar o sinal da carga elétrica

**Objetivo:** descobrir se a partícula é positiva ou negativa sem recorrer à resposta do professor.

**Fórmula original — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B$$

Hipóteses (Y), (W). A força magnética tem de apontar para o centro C da circunferência, à esquerda de A, como demonstrado em [2].

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec F_m$ | N | Intensidade ainda desconhecida; direção $x$, sentido $-x$, geometria [2] e hipótese (Y) |
| $q$ | C | Sinal a determinar [4]; módulo a calcular [5] |
| $\vec v$ | m/s | $50\hat e_y$, ✅ (3) |
| $\vec B$ | T | $-4,0\times10^{-2}\hat e_z$, ✅ (2) |
| $\hat e_x,\hat e_y,\hat e_z$ | — | Base cartesiana destra (W) |

**Substituição:**

$$\vec F_m=q(50\hat e_y\ \mathrm{m/s})\times(-4,0\times10^{-2}\hat e_z\ \mathrm T)$$

**Cálculos — produto vetorial:**

Na base destra, o ciclo é $x\to y\to z\to x$. Assim, $\hat e_y\times\hat e_z=\hat e_x$. A inversão da ordem dos vetores inverte o sentido.

$$\vec v\times\vec B=50(-4,0\times10^{-2})(\hat e_y\times\hat e_z)\ \mathrm{T\,m/s}$$

$$\vec v\times\vec B=-2,0\hat e_x\ \mathrm{T\,m/s}$$

$$\vec F_m=q(-2,0\hat e_x\ \mathrm{N/C})$$

Se $q>0$, a força aponta para $-x$ (esquerda). Se $q<0$, a força aponta para $+x$ (direita). Se $q=0$, não existe força magnética e, no modelo, a partícula segue em linha reta sem atingir P.

**Confirmação pela regra da mão direita:** indicador para cima (velocidade), médio para dentro da folha (campo), polegar para a esquerda (produto vetorial). Para uma carga positiva, conserva-se esse sentido; para uma carga negativa, inverte-se. Fonte: `aula_6_7.pdf`, p. 2, diapositivo 7.

**Resultado [4]:**

$$\boxed{q>0\quad\text{(carga positiva)}}$$

**Próximo passo:** calcular o módulo da carga usando a curvatura conhecida.

### 🟧 [5] Calcular o valor da carga

**Objetivo:** encontrar o valor algébrico de $q$.

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\vec F_m=q\vec v\times\vec B,\qquad F_c=m\frac{v^2}{R}$$

**Dedução da expressão de cálculo:** pela hipótese (Y), a força magnética é a força responsável pela curvatura, não existem duas forças distintas a somar. Assim, em módulo,

$$F_m=F_c$$

$$|q|vB\sin\theta=m\frac{v^2}{R}$$

Com [3], $\sin\theta=1$:

$$|q|vB=m\frac{v^2}{R}$$

Dividindo por $vB$ (ambos não nulos):

$$|q|=\frac{mv^2}{RvB}=\frac{mv}{RB}$$

Como [4] demonstrou que a carga é positiva, $q=|q|$. A expressão seguinte foi deduzida, não memorizada como fórmula nova:

$$q=\frac{mv}{RB}$$

**Valores e origens:**

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $q$, $|q|$ | C | A calcular; positivo | 🟧 [5], [4] |
| $m$ | kg | $2,0\times10^{-8}$ | ✅ (1) |
| $v$ | m/s | 50 | ✅ (3); um fator $v$ cancela |
| $B$ | T | $4,0\times10^{-2}$ | Módulo de ✅ (2) |
| $R$ | m | $1,25\times10^{-2}$ | 🟧 [2] |
| $\theta$ | ° | 90 | 🟧 [3]; seno igual a 1 |
| $F_m,F_c$ | N | Iguais em módulo | Hipótese (Y); eliminados na igualdade |

**Substituição:**

$$q=\frac{(2,0\times10^{-8}\ \mathrm{kg})(50\ \mathrm{m/s})}{(1,25\times10^{-2}\ \mathrm m)(4,0\times10^{-2}\ \mathrm T)}$$

**Cálculos:**

Numerador:

$$2,0\times10^{-8}\times50=100\times10^{-8}=1,0\times10^{-6}$$

Denominador:

$$1,25\times10^{-2}\times4,0\times10^{-2}=5,0\times10^{-4}$$

Divisão:

$$q=\frac{1,0\times10^{-6}}{5,0\times10^{-4}}\ \mathrm C$$

$$q=0,2\times10^{-6-(-4)}\ \mathrm C=0,2\times10^{-2}\ \mathrm C$$

$$q=2,0\times10^{-3}\ \mathrm C$$

**Resultado [5] — Resposta final da alínea a):**

$$\boxed{q=+2,0\times10^{-3}\ \mathrm C=+2,0\ \mathrm{mC}}$$

A carga é positiva porque a força magnética desvia a partícula para a esquerda. **Comparação:** coincide com a resposta do professor, $2,0\times10^{-3}\ \mathrm C$ ($q>0$).

---

## 7. Resolução da alínea b) — Intervalo de tempo até atingir P

### 🟧 [6] Calcular a velocidade angular

**Objetivo:** saber quantos radianos a partícula percorre por segundo.

**Fórmula original — Formulário.pdf, p. 1:**

$$\omega=\frac vR$$

Usa-se porque conhecemos a velocidade linear ✅ (3) e o raio [2], e o movimento é circular uniforme, hipóteses (X), (Y).

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $\omega$ | rad/s | A calcular | 🟧 [6] |
| $v$ | m/s | 50 | ✅ (3) |
| $R$ | m | $1,25\times10^{-2}$ | 🟧 [2] |

**Substituição e cálculos:**

$$\omega=\frac{50\ \mathrm{m/s}}{1,25\times10^{-2}\ \mathrm m}=\frac{50}{1,25}\times10^2\ \mathrm{rad/s}$$

$$\omega=40\times10^2\ \mathrm{rad/s}$$

**Resultado [6]:**

$$\boxed{\omega=4,0\times10^3\ \mathrm{rad/s}}$$

**Próximo passo:** calcular o tempo que corresponderia a uma volta completa, ainda que a partícula atinja o anteparo antes de a completar.

### 🟧 [7] Calcular o período do movimento circular

**Objetivo:** obter o período $T$ (tempo de uma volta completa).

**Fórmulas originais — Formulário.pdf, p. 1:**

$$\omega=2\pi f,\qquad f=\frac1T$$

**Dedução por substituição:**

$$\omega=2\pi\frac1T=\frac{2\pi}{T}$$

Multiplicamos os dois membros por $T$ e dividimos por $\omega$:

$$T=\frac{2\pi}{\omega}$$

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $T$ | s | A calcular | 🟧 [7] |
| $\omega$ | rad/s | $4,0\times10^3$ | 🟧 [6] |
| $f$ | Hz | Não precisa de cálculo numérico | Eliminada por $f=1/T$ |
| $2\pi$ | rad | $2\pi$ | Ângulo de uma volta completa |

**Substituição:**

$$T=\frac{2\pi\ \mathrm{rad}}{4,0\times10^3\ \mathrm{rad/s}}$$

**Cálculos:**

$$T=\frac{2\pi}{4,0}\times10^{-3}\ \mathrm s=1,57079632679\times10^{-3}\ \mathrm s$$

**Resultado [7]:**

$$\boxed{T\approx1,57079632679\times10^{-3}\ \mathrm s}$$

Este é o período teórico de uma volta completa. **Próximo passo:** determinar a fração de período efetivamente percorrida.

### 🟧 [8] Calcular o intervalo de tempo entre A e P

**Objetivo:** obter o tempo de voo pedido.

**Fórmulas de origem — Formulário.pdf, p. 1:** $\omega=2\pi f$ e $f=1/T$, das quais deduzimos [7].

**Relação geométrica e temporal:** uma volta inteira corresponde a $2\pi$ rad e ao tempo $T$. O arco AP corresponde a $\pi$ rad (meia volta), como demonstrado em [2]. Como a velocidade angular é constante (X), (Y), e se trata do primeiro impacto (Z), o tempo é proporcional à fração de volta:

$$\frac{\Delta t}{T}=\frac{\pi}{2\pi}=\frac12\quad\Longrightarrow\quad\Delta t=\frac T2$$

| Símbolo | Unidade | Valor | Origem |
|---|---|---|---|
| $\Delta t$ | s | A calcular | 🟧 [8] |
| $T$ | s | $1,57079632679\times10^{-3}$ | 🟧 [7] |
| $\pi$ | rad | $\pi$ | Ângulo do arco AP [2] |
| $2\pi$ | rad | $2\pi$ | Uma volta completa |

**Substituição e cálculos:**

$$\Delta t=\frac{1,57079632679\times10^{-3}\ \mathrm s}{2}$$

$$\Delta t=0,785398163395\times10^{-3}\ \mathrm s$$

$$\Delta t=7,85398163395\times10^{-4}\ \mathrm s$$

**Resultado [8] — Resposta final da alínea b):**

$$\boxed{\Delta t\approx7,85\times10^{-4}\ \mathrm s\approx0,785\ \mathrm{ms}}$$

O professor apresenta $8\times10^{-4}\ \mathrm s$ (0,8 ms). **Coincide por arredondamento a um algarismo significativo.** A velocidade é escrita como 50 m/s, sem indicação inequívoca do número de algarismos significativos; a resposta a dois algarismos significativos seria $7,9\times10^{-4}\ \mathrm s$. Não se trata de uma divergência física.

---

## 8. Verificação e interpretação física

### 8.1. Verificação dimensional

| Grandeza | Operação dimensional | Unidade final |
|---|---|---|
| Carga $q$ | $\mathrm{kg\,m/s}/(\mathrm{m\,T})$; usando $1\ \mathrm T=1\ \mathrm{N}/(\mathrm{C\,m/s})$, conforme `aula_6_7.pdf`, p. 2, diapositivo 6 | C |
| Velocidade angular $\omega$ | $(\mathrm{m/s})/\mathrm m$ (radiano adimensional) | rad/s |
| Período $T$ | rad/(rad/s) | s |
| Tempo $\Delta t$ | s/2 | s |

### 8.2. Verificação independente da igualdade das forças

Fórmulas do formulário, p. 1: $\vec F_m=q\vec v\times\vec B$ e $F_c=mv^2/R$. Com [3], $F_m=|q|vB$.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $F_m,F_c$ | N | Valores de controlo a calcular |
| $q$ | C | $+2,0\times10^{-3}$ [5] |
| $v$ | m/s | 50 ✅ (3) |
| $B$ | T | $4,0\times10^{-2}$ ✅ (2) |
| $\theta$ | ° | 90 [3] |
| $m$ | kg | $2,0\times10^{-8}$ ✅ (1) |
| $R$ | m | $1,25\times10^{-2}$ [2] |

$$F_m=(2,0\times10^{-3}\ \mathrm C)(50\ \mathrm{m/s})(4,0\times10^{-2}\ \mathrm T)=4,0\times10^{-3}\ \mathrm N$$

$$F_c=\frac{(2,0\times10^{-8}\ \mathrm{kg})(50\ \mathrm{m/s})^2}{1,25\times10^{-2}\ \mathrm m}=4,0\times10^{-3}\ \mathrm N$$

Ambas coincidem, como exigido pelo modelo. Em A a força aponta para a esquerda; no topo do arco aponta para baixo; em P, imediatamente antes do impacto, aponta para a direita. A velocidade é tangente: em A aponta para cima; em P aponta para baixo. O módulo da velocidade continua a ser 50 m/s até ao impacto, no modelo ideal.

### 8.3. Verificação do tempo por geometria do arco

A circunferência tem comprimento geométrico $2\pi R$; o arco AP tem metade desse comprimento. A definição de velocidade no formulário, p. 1, $v=dx/dt$, aplicada à coordenada de comprimento percorrido ao longo da trajetória a velocidade constante, permite escrever $s=v\Delta t$. Não se trata do deslocamento retilíneo AP.

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $s$ | m | A calcular: comprimento do arco |
| $R$ | m | $1,25\times10^{-2}$ [2] |
| $v$ | m/s | 50 ✅ (3) |
| $\Delta t$ | s | A confirmar [8] |
| $\pi$ | — | Constante geométrica |

$$s=\pi R=\pi(1,25\times10^{-2}\ \mathrm m)\approx0,03926990817\ \mathrm m$$

$$\Delta t=\frac{s}{v}=\frac{0,03926990817\ \mathrm m}{50\ \mathrm{m/s}}\approx7,853981634\times10^{-4}\ \mathrm s$$

O resultado confirma [8]. O percurso de aproximadamente 3,93 cm é maior do que a distância direta AP de 2,5 cm, como esperado.

---

## 9. Resumo para o exame

| Pergunta | O que identificar e recordar |
|---|---|
| **Matéria?** | «Campo magnético», «perpendicularmente», «velocidade» e impacto em P: força magnética e movimento circular uniforme. |
| **Fórmulas?** | $\vec F_m=q\vec v\times\vec B$ e $F_c=mv^2/R$, porque a força magnética é responsável pela curvatura; $\omega=v/R$, $\omega=2\pi f$ e $f=1/T$ para calcular o tempo. Todas na p. 1 do formulário. |
| **Hipóteses?** | Campo uniforme (X), outras forças desprezáveis (Y), primeiro impacto (Z), referencial destro (W). |
| **O que memorizar?** | A força magnética não altera a intensidade da velocidade; o sentido depende do sinal da carga. O raio é perpendicular à tangente. O tempo é proporcional à fração de volta no movimento circular uniforme. |

| Alínea | Resultado | Resposta do professor |
|---|---|---|
| a) | $q=+2,0\times10^{-3}\ \mathrm C$, carga positiva | Coincide |
| b) | $\Delta t\approx7,85\times10^{-4}\ \mathrm s$ | $8\times10^{-4}\ \mathrm s$, coincide após arredondamento |

**Erros a evitar:** utilizar AP como raio; calcular a carga usando a componente negativa do campo em vez do seu módulo; escolher o sinal da carga apenas pela intensidade da força; confundir o comprimento do arco com a distância AP; usar um período completo quando a partícula só percorre meia volta.

### Ficheiros e consulta

- `Formulário.pdf`, p. 1: expressões físicas usadas.
- `aula_6_7.pdf`, pp. 1–2, diapositivos 5–8: campo, produto vetorial e propriedades da força magnética.
- `Aulas_8_9.pdf`, p. 3, diapositivo 10: frequência e período.
- `1_aula inicial.pdf`, p. 10, diapositivo 19: prefixos SI.

Para visualizar: extrair o ZIP mantendo `Esquema_Exercicio.png` na mesma pasta deste Markdown e abrir a pré-visualização no VS Code (`Ctrl + Shift + V`). As equações utilizam `$...$` e `$$...$$`.
