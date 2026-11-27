![alt text](image-35.png)
![alt text](image-34.png)

*Figura 1 — Esboço original. Azul: campo elétrico. Magenta: representação da orientação do campo magnético a demonstrar. Laranja: incógnitas. A projeção é oblíqua; as escalas dos campos são independentes. O corte em $t=0$ é apenas uma escolha gráfica, não uma restrição do problema.*

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1 Enunciado

> As componentes do campo elétrico de uma onda eletromagnética no vácuo são dadas por:

$$
E_x=0,\qquad E_y=30\cos[(2\pi\times10^8)t-2\pi x/3],\qquad E_z=0.
$$

> A unidade do campo é o V/m, do tempo o segundo e da coordenada espacial o metro.
>
> Determine:
>
> a) A frequência da oscilação e o comprimento de onda;
>
> b) A direção de propagação da onda;
>
> c) A direção do vetor campo magnético.

Resposta fornecida: (a) $1\times10^8$ Hz, 3 m.

### 1.2 Leitura física e identificação dos dados

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «onda eletromagnética no vácuo» | ✅ (1) Meio: vácuo. A constante $c=3,0\times10^8$ m/s vem do Formulário, p. 2, não do enunciado | Justifica $c=\lambda f$ e o modelo de campos transversais das aulas |
| «$E_x=0$» e «$E_z=0$» | ✅ (2) As componentes x e z do campo elétrico são nulas, em V/m | O campo elétrico só pode oscilar no eixo y; a perpendicularidade e o vetor de Poynting permitem identificar a direção de B |
| «$E_y=30\cos[\ldots]$» | ✅ (3) $E_m=30$ V/m; oscilação harmónica no eixo y | Comparar a equação dada com $E=E_m\operatorname{sen}(\omega t-kx)$ do formulário, considerando a diferença de fase entre seno e cosseno |
| «$(2\pi\times10^8)t$» | ✅ (4) $\omega=2\pi\times10^8$ rad/s, identificado por comparação da fase | Justifica $\omega=2\pi f$ para determinar a frequência |
| «$-2\pi x/3$» | ✅ (5) $k=2\pi/3$ rad/m e dependência espacial em x | Justifica $k=2\pi/\lambda$; o sinal relativo entre os termos temporal e espacial permite seguir uma fase constante |
| «A unidade do campo é o V/m, do tempo o segundo e da coordenada espacial o metro.» | ✅ (6) E em V/m, t em s, x em m | As unidades já estão no SI; a fase é expressa em radianos |
| «A frequência da oscilação e o comprimento de onda» | 🟧 [1] $f$: a calcular; 🟧 [2] $\lambda$: a calcular | Usar $\omega=2\pi f$ e $k=2\pi/\lambda$; verificar com $c=\lambda f$ |
| «A direção de propagação da onda» | 🟧 [3] Direção e sentido: a determinar | Interpretar a fase da expressão harmónica |
| «A direção do vetor campo magnético» | 🟧 [4] Direção e sentido instantâneo: a determinar | Aplicar a perpendicularidade e $\vec S=\vec E\times\vec B/\mu_0$ |

**Conceitos novos:** a amplitude é o valor máximo do módulo do campo; a frequência $f$ indica quantas oscilações ocorrem por segundo. A frequência angular $\omega$ mede a variação da fase por unidade de tempo. O número de onda $k$ mede a variação da fase por unidade de comprimento. A polarização linear indica o eixo segundo o qual o campo elétrico oscila, não o sentido de propagação.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese ou convenção | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Referencial cartesiano ortonormado direto (regra da mão direita) | Convenção de eixos usada no modelo das aulas | Determinar o eixo e os sentidos instantâneos de B |
| (Y) | Modelo de onda plana harmónica transversal, com campos em fase | A equação é harmónica, depende apenas de x e t e descreve propagação no vácuo; corresponde ao modelo da sebenta | Interpretar a fase e relacionar E, B e a propagação |

O vácuo é um dado explícito (1), não uma hipótese. O sinal de k é positivo por leitura de (5). Não é necessário assumir uma fase inicial nula: a expressão dada já fixa a fase do cosseno. O instante $t=0$ do desenho é uma escolha ilustrativa. Não são fornecidos um ponto ou instante específicos, pelo que não existe um sentido fixo do campo magnético durante toda a oscilação. A sua amplitude não é pedida.

### 2.1 Confirmação dos conceitos nas sebentas

| Documento | Página PDF | Diapositivo | Informação relevante |
|---|---:|---:|---|
| Aulas_8_9.pdf | 3 | 9–10 | Ondas harmónicas, frequência, comprimento de onda e número de onda |
| Aulas_8_9.pdf | 5 | 18 | E e B são perpendiculares entre si e à direção de propagação; os campos harmónicos estão em fase |
| Aulas_8_9.pdf | 5 | 19 | Expressões dos campos, $c=\lambda f$, $\omega=2\pi f$ e $k=2\pi/\lambda$ |
| Aulas_8_9.pdf | 5 | 20 | Vetor de Poynting e direção de transporte da energia; figura com E segundo y, B segundo z e propagação segundo x |
| Aulas_8_9.pdf | 6 | 24 | Polarização linear e oscilação do campo elétrico |

As páginas acima são as páginas do PDF, não os números dos diapositivos. As fórmulas são escolhidas pelos dados e pedidos do enunciado, e não simplesmente porque constam da sebenta.

## 3. Fórmulas originais do formulário, símbolos e SI

### 3.1 Forma harmónica do campo elétrico — Formulário, p. 1

$$E=E_m\operatorname{sen}(\omega t-kx)$$

**Justificação:** (2), (3), (4), (5), (6) e modelo (Y). A equação dada tem um cosseno em vez de um seno. A identidade trigonométrica $\cos u=\operatorname{sen}(u+\pi/2)$ mostra que isso corresponde a um desfasamento constante, sem alterar os coeficientes de t ou x.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E$ | Componente oscilante do campo elétrico | V/m |
| $E_m$ | Amplitude elétrica | V/m |
| $\omega$ | Frequência angular | rad/s |
| $t$ | Tempo | s |
| $k$ | Número de onda angular | rad/m (equivalente a m⁻¹) |
| $x$ | Posição | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E$ | V/m | V/m | $E_y$ de (3), depende de x e t |
| $E_m$ | V/m | V/m | 30, (3) |
| $\omega$ | rad/s | rad/s | $2\pi\times10^8$, (4) |
| $t$ | s | s | variável, (6) |
| $k$ | rad/m | rad/m | $2\pi/3$, (5) |
| $x$ | m | m | variável, (6) |

### 3.2 Frequência angular — Formulário, p. 1

$$\omega=2\pi f$$

**Justificação:** (4) fornece a frequência angular e a alínea a) pede a frequência. Modelo (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Frequência angular | rad/s |
| $f$ | Frequência | Hz = s⁻¹ |
| $2\pi$ | Ângulo de um ciclo completo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | $2\pi\times10^8$, (4) |
| $f$ | Hz | Hz | a calcular [1] |
| $2\pi$ | rad | rad | constante matemática |

### 3.3 Número de onda — Formulário, p. 1

$$k=\frac{2\pi}{\lambda}$$

**Justificação:** (5) fornece o número de onda; a alínea a) pede o comprimento de onda. Modelo (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $k$ | Número de onda angular | rad/m |
| $\lambda$ | Comprimento de onda | m |
| $2\pi$ | Variação de fase de um ciclo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | rad/m | rad/m | $2\pi/3$, (5) |
| $\lambda$ | m | m | a calcular [2] |
| $2\pi$ | rad | rad | constante matemática |

### 3.4 Velocidade da luz — Formulário, p. 1

$$c=\lambda f$$

**Justificação:** (1) estabelece o vácuo; (4) e (5) identificam os parâmetros da onda. Permite verificar a coerência de [1] e [2]. Modelo (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, Formulário, p. 2 |
| $\lambda$ | m | m | a calcular [2] |
| $f$ | Hz | Hz | a calcular [1] |

### 3.5 Forma harmónica do campo magnético — Formulário, p. 1

$$B=B_m\operatorname{sen}(\omega t-kx)$$

**Justificação:** (1) e (3) descrevem uma onda eletromagnética harmónica no vácuo; pede-se a direção de B. A sebenta, diapositivo 18, representa os campos em fase, sob (Y); ambos devem ter o mesmo desfasamento constante quando se muda de seno para cosseno.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Componente oscilante do campo magnético | T |
| $B_m$ | Amplitude magnética | T |
| $\omega$ | Frequência angular | rad/s |
| $t$ | Tempo | s |
| $k$ | Número de onda | rad/m |
| $x$ | Posição | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $B$ | T | T | depende de x e t; direção a determinar [4] |
| $B_m$ | T | T | não fornecido; não é pedido |
| $\omega$ | rad/s | rad/s | $2\pi\times10^8$, (4) |
| $t$ | s | s | variável (6) |
| $k$ | rad/m | rad/m | $2\pi/3$, (5) |
| $x$ | m | m | variável (6) |

### 3.6 Vetor de Poynting — Formulário, p. 1

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

**Justificação:** as componentes (2), (3) estabelecem o eixo de E; (5) permite determinar a propagação. A alínea c) pede a direção de B. Aplicamos (X) e (Y) para identificar a orientação compatível com o transporte de energia.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec S$ | Fluxo instantâneo de energia por área | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $\vec E$ | Campo elétrico | V/m |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec S$ | W/m² | W/m² | direção a determinar [3]; módulo não pedido |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, Formulário, p. 2; constante positiva |
| $\vec E$ | V/m | V/m | $30\cos[(2\pi\times10^8)t-2\pi x/3]\hat y$, (2)–(5) |
| $\vec B$ | T | T | direção a determinar [4]; amplitude não pedida |

## 4. Dados organizados por objeto, grandezas e conversões

### 4.1 Meio: vácuo

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Velocidade da luz | $c$ | Formulário, p. 2; aplicável por (1) | já SI | $3,0\times10^8$ m/s |
| Permeabilidade | $\mu_0$ | Formulário, p. 2 | já SI | $4\pi\times10^{-7}$ N/A² |

### 4.2 Campo elétrico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Componentes nulas | $E_x,E_z$ | (2) | nenhuma | 0 V/m |
| Amplitude | $E_m$ | (3) | leitura do coeficiente do cosseno | 30 V/m |
| Direção de oscilação | $\vec E$ | (2), (3) | ler componente não nula | eixo y |

### 4.3 Onda eletromagnética

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência angular | $\omega$ | (4) | leitura do coeficiente de t | $2\pi\times10^8$ rad/s |
| Número de onda | $k$ | (5) | leitura do módulo do coeficiente de x | $2\pi/3$ rad/m |
| Frequência | $f$ | alínea a) | [1] | a calcular |
| Comprimento de onda | $\lambda$ | alínea a) | [2] | a calcular |
| Propagação | direção/sentido | alínea b) | [3] | a determinar |

### 4.4 Campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Direção | $\vec B$ | alínea c) | [4] | a determinar |
| Amplitude | $B_m$ | não fornecida | não é necessária à resolução | não pedida |

Não há conversões de dados para SI: o próprio enunciado (6) fornece essas unidades.

## 5. Resolução — Alínea a)

### 🟧 [1] Calcular a frequência da oscilação

**Fórmula original — Formulário, p. 1:**

$$\omega=2\pi f$$

Por (4), a frequência angular está no coeficiente de t. Isolamos f:

$$f=\frac{\omega}{2\pi}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\omega$ | rad/s | $2\pi\times10^8$ (4) |
| $2\pi$ | rad | um ciclo completo |
| $f$ | Hz | a calcular [1] |

**Substituição e cálculo:**

$$f=\frac{2\pi\times10^8\ \mathrm{rad/s}}{2\pi\ \mathrm{rad}}=10^8\ \mathrm{s^{-1}}$$

**Resultado [1]:**

$$\boxed{f=1\times10^8\ \mathrm{Hz}=100\ \mathrm{MHz}}$$

A conversão para MHz usa $1\ \mathrm{MHz}=10^6\ \mathrm{Hz}$ (1_aula inicial.pdf, p. 10, diapositivo 19). A onda realiza 100 milhões de oscilações por segundo. Seguimos para [2].

### 🟧 [2] Calcular o comprimento de onda

**Fórmula original — Formulário, p. 1:**

$$k=\frac{2\pi}{\lambda}$$

O coeficiente de x em (5) é $-2\pi/3$. O sinal menos faz parte da fase; o número de onda k é positivo. Isolamos $\lambda$:

$$\lambda=\frac{2\pi}{k}$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $k$ | rad/m | $2\pi/3$ (5) |
| $2\pi$ | rad | uma oscilação espacial completa |
| $\lambda$ | m | a calcular [2] |

**Substituição e cálculo:**

$$\lambda=\frac{2\pi\ \mathrm{rad}}{(2\pi/3)\ \mathrm{rad/m}}=\frac{2\pi\times3}{2\pi}\ \mathrm{m}$$

**Resultado [2]:**

$$\boxed{\lambda=3\ \mathrm{m}}$$

O comprimento de onda é a distância entre dois pontos consecutivos que se encontram na mesma fase, por exemplo duas cristas. Podemos confirmar usando [1].

**Verificação independente — fórmula original, Formulário, p. 1:**

$$c=\lambda f$$

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $c$ | m/s | $3,0\times10^8$, Formulário p. 2, (1) |
| $f$ | Hz | $10^8$, [1] |
| $\lambda$ | m | 3, [2]; a verificar |

$$\lambda=\frac{c}{f}=\frac{3,0\times10^8\ \mathrm{m/s}}{10^8\ \mathrm{s^{-1}}}=3\ \mathrm{m}$$

**Resposta da alínea a):** $\boxed{f=10^8\ \mathrm{Hz};\quad \lambda=3\ \mathrm m}$. Ambos os resultados coincidem com a resposta do professor. Os parâmetros permitem agora analisar a propagação.

## 6. Resolução — Alínea b)

### 🟧 [3] Determinar a direção e o sentido de propagação

**Fórmula original — Formulário, p. 1:**

$$E=E_m\operatorname{sen}(\omega t-kx)$$

A equação do enunciado está em cosseno. Pela identidade trigonométrica $\cos u=\operatorname{sen}(u+\pi/2)$, podemos identificar a fase variável $\omega t-kx$ sem alterar a forma de propagação. A fase adicional constante não modifica a direção. Aplicamos (Y).

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $E$ | V/m | $E_y$ de (3), variável |
| $E_m$ | V/m | 30 (3) |
| $\omega$ | rad/s | $2\pi\times10^8$ (4) |
| $k$ | rad/m | $2\pi/3$ (5) |
| $t$ | s | variável (6) |
| $x$ | m | variável (6) |
| Direção/sentido | — | a determinar [3] |

**Substituição e raciocínio:**

$$\omega t-kx=(2\pi\times10^8)t-\frac{2\pi}{3}x$$

Para acompanhar uma mesma crista, escolhemos fase zero. Esta é uma escolha conveniente da crista, não uma condição inicial inventada. O cosseno nessa fase vale 1.

$$\begin{aligned}(2\pi\times10^8)t-\frac{2\pi}{3}x&=0\\
\frac{2\pi}{3}x&=(2\pi\times10^8)t\\
x&=\frac{2\pi\times10^8\ \mathrm{rad/s}}{(2\pi/3)\ \mathrm{rad/m}}t\\
x&=(3\times10^8\ \mathrm{m/s})t.\end{aligned}$$

Quando t aumenta, x aumenta. Logo, a crista avança para valores crescentes de x. A equação não depende de y nem de z. A mesma conclusão vale para qualquer fase constante, não apenas para a crista escolhida.

**Resultado [3] e resposta da alínea b):**

$$\boxed{\text{Direção: eixo x; sentido: positivo }(+x)}$$

O campo elétrico oscila em y, mas a onda propaga-se em x. O professor não forneceu resposta para b); a análise da fase fundamenta esta conclusão. Usamos [3] para identificar B em [4].

## 7. Resolução — Alínea c)

### 🟧 [4] Determinar a direção do vetor campo magnético

**Fórmulas originais — Formulário, p. 1:**

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

$$B=B_m\operatorname{sen}(\omega t-kx)$$

**Valores e origem:**

| Símbolo | Unidade | Valor e referência |
|---|---|---|
| $\vec S$ | W/m² | direção +x, [3]; módulo não pedido |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, Formulário p. 2, positiva |
| $\vec E$ | V/m | direção y, $E_y$ de (2)–(5) |
| $\vec B$ | T | direção a determinar [4] |
| $B$ | T | componente instantânea, variável |
| $B_m$ | T | amplitude positiva; não fornecida nem pedida |
| $\omega$ | rad/s | $2\pi\times10^8$, (4) |
| $k$ | rad/m | $2\pi/3$, (5) |
| $t$ | s | variável (6) |
| $x$ | m | variável (6) |

**Substituição e raciocínio:**

Segundo a sebenta (Aulas_8_9.pdf, p. 5, diap. 18), os campos elétrico e magnético são perpendiculares entre si e à propagação. Como E está no eixo y e a propagação está no eixo x, B só pode oscilar no eixo z.

Para determinar a orientação em cada instante, usamos o produto vetorial do formulário. A regra da mão direita no referencial (X) fornece:

$$\hat y\times\hat z=\hat x$$

$$\hat y\times(-\hat z)=-\hat x$$

Escolhemos um instante em que o cosseno seja positivo, por exemplo $x=0$ e $t=0$. Esta é uma escolha de verificação, não uma restrição da resposta.

$$\vec E(0,0)=30\hat y\ \mathrm{V/m}$$

Como a energia se propaga em +x [3], B tem de apontar para +z nesse instante. No modelo de campos em fase (Y), podemos escrever a orientação instantânea sem calcular a amplitude:

$$\vec B(x,t)=B_m\cos\left[(2\pi\times10^8)t-\frac{2\pi x}{3}\right]\hat z.$$

Isto resulta da forma harmónica do campo magnético do formulário, substituindo o seno por um cosseno com o mesmo desfasamento que E. Denotamos a fase por $u=(2\pi\times10^8)t-2\pi x/3$. Substituindo no vetor de Poynting:

$$\begin{aligned}\vec S&=\frac{1}{\mu_0}(E_m\cos u\,\hat y)\times(B_m\cos u\,\hat z)\\
&=\frac{E_m B_m}{\mu_0}\cos^2u\,\hat x.\end{aligned}$$

O fator $\cos^2u$ é não negativo. Portanto, sempre que os campos não sejam nulos, o vetor de Poynting aponta em +x, mesmo quando ambos invertem de sentido.

**Resultado [4] e resposta da alínea c):**

$$\boxed{\text{O campo magnético oscila segundo o eixo z.}}$$

| Sinal do cosseno | Campo elétrico | Campo magnético | Poynting |
|---|---|---|---|
| Positivo | +y | +z | +x |
| Negativo | −y | −z | +x |
| Zero | nulo | nulo | nulo |

Não é rigoroso afirmar que B aponta sempre para +z: trata-se de um campo oscilante. O professor não indicou uma resposta para c); a perpendicularidade e o produto vetorial justificam o resultado. Não precisamos do valor numérico de $B_m$ para responder.

## 8. Verificação e interpretação

- **Unidades:** em [1], (rad/s)/rad = s⁻¹ = Hz; em [2], rad/(rad/m) = m. A razão $\omega/k$ em [3] tem unidade m/s.
- **Fase:** os dois termos $\omega t$ e $kx$ são ângulos em radianos, podendo ser subtraídos.
- **Velocidade:** $\lambda f=3\times10^8$ m/s, igual a c no formulário.
- **Direções:** E segundo y; B segundo z; propagação em +x. São três direções perpendiculares, de acordo com o esquema e o diapositivo 18.
- **Sentido:** a fase constante avança para x crescente; $\hat y\times\hat z=\hat x$, confirmando a coerência com o transporte de energia.
- **Modelo:** a representação de uma onda plana é apropriada para a expressão dada. O desenho mostra um instante e não implica que E ou B tenham um sentido fixo.

| Alínea | Resultado calculado | Resposta do professor | Comparação |
|---|---|---|---|
| a) | $f=10^8$ Hz; $\lambda=3$ m | $10^8$ Hz; 3 m | coincide |
| b) | eixo x, sentido +x | não apresentada | demonstrado pela fase |
| c) | eixo z (sentido alternante) | não apresentada | demonstrado pelo vetor de Poynting |

## 9. Resumo para o exame

**Matéria?** «onda eletromagnética no vácuo», «componentes do campo elétrico», «frequência», «comprimento de onda», «direção de propagação», «direção do vetor campo magnético».

**Fórmulas?** Todas da página 1 do Formulário: $E=E_m\operatorname{sen}(\omega t-kx)$ e a expressão correspondente de B para interpretar a fase; $\omega=2\pi f$ porque conhecemos o coeficiente de t; $k=2\pi/\lambda$ porque conhecemos o coeficiente de x; $c=\lambda f$ porque a propagação é no vácuo; $\vec S=\vec E\times\vec B/\mu_0$ porque procuramos a orientação dos campos.

**Hipóteses?** Referencial direto (X) e modelo de onda plana transversal com campos em fase (Y). O vácuo é dado, não hipótese.

**Respostas por alínea?** a) [1] $10^8$ Hz e [2] 3 m; b) [3] eixo x, sentido positivo; c) [4] eixo z, alternando entre +z e −z quando os campos oscilam.

**O que memorizar?**

1. Coeficiente de t = frequência angular, não frequência.
2. Coeficiente espacial em módulo = número de onda; o sinal da fase determina o sentido de propagação.
3. Seno e cosseno descrevem a mesma forma harmónica com uma diferença de fase.
4. O eixo de oscilação de E não é o eixo de propagação.
5. Para encontrar B, garantir que E, B e propagação são perpendiculares e que o produto E × B aponta no sentido da propagação.
6. Não confundir direção (eixo) com sentido instantâneo (+ ou −).
