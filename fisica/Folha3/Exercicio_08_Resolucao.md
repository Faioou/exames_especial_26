![alt text](image-17.png)
![alt text](image-16.png)

*Figura 1 — Esquema original, sem escala. A espira circular é representada por uma elipse em perspetiva. O sentido do campo, o eixo de rotação e a orientação inicial são escolhas do modelo, não dados direcionais do enunciado. As incógnitas estão identificadas pela ordem de cálculo.*

**Matéria:** Temática 3 — Indução eletromagnética; fluxo magnético; leis de Faraday e de Lenz; lei de Ohm.

**Documentos utilizados:** `Formulário.pdf`, p. 1; `aula_6_7.pdf`, pp. 6–7 (diapositivos 24, 25 e 27); `Aula 4_5.pdf`, p. 2 (diapositivo 6); `1_aula inicial.pdf`, p. 10 (diapositivo 19, prefixos SI). Todas as páginas referem-se às páginas do PDF, contadas a partir de 1. As restantes relações são deduções matemáticas ou geométricas, identificadas como tal.

## 1. Fundamentação exclusivamente a partir do enunciado

| Excerto literal | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «A lei de Faraday está na base de uma revolução tecnológica profunda» | Indução eletromagnética: transformação de energia através da variação do fluxo magnético | Indica a matéria, mas a rotação da espira é que justifica a aplicação da lei de Faraday. |
| «uma espira circular de raio igual a 11,0 cm» | ✅ (1) $r=11,0\,\mathrm{cm}$; ✅ (2) $N=1$ (uma única espira) | A área atravessada pelo campo é a área do círculo; necessária para o fluxo magnético. |
| «e de resistência 10 Ω» | ✅ (3) $R=10\,\Omega$ | Permite relacionar a tensão induzida e a corrente pela lei de Ohm, no modelo resistivo. |
| «está mergulhada num campo magnético de intensidade B=0,63 T» | ✅ (4) $B=0,63\,\mathrm{T}$ | É a intensidade do campo externo que atravessa a superfície da espira. |
| «A espira roda com uma velocidade angular de 250 rad s⁻¹» | ✅ (5) $\omega=250\,\mathrm{rad/s}$ | A rotação pode variar o ângulo entre a normal da espira e o campo. Assim, pode variar o fluxo mesmo com $B$ constante. |
| «Qual a tensão e a corrente induzida?» | 🟧 [5] $V_\varepsilon(t)=?$; 🟧 [6] $i(t)=?$ | Determinar a f.e.m. por Faraday e a corrente por Ohm. Ambas dependem do tempo. |

Para organizar a resolução, designaremos por **a)** a tensão e por **b)** a corrente, embora o enunciado não as numere separadamente.

### Conceitos essenciais

- **Espira:** fio condutor fechado que delimita uma superfície. A área relevante é a área do círculo delimitado pelo fio, não a secção transversal do metal.
- **Fluxo magnético:** medida da componente do campo magnético que atravessa uma superfície. Depende da área, do campo e da orientação da superfície. Unidade: weber (Wb). Consultar `aula_6_7.pdf`, p. 6, diapositivo 24.
- **Normal à superfície** ($\hat n$): vetor unitário perpendicular ao plano da espira. O ângulo $\theta$ da expressão com cosseno é o ângulo entre o campo e essa normal, não entre o campo e o plano. O produto escalar com $d\vec A$ no diapositivo 24 fixa esta definição (a descrição textual do diapositivo 25 refere o plano, mas a expressão e o vetor área esclarecem a convenção correta).
- **Força eletromotriz (f.e.m.):** tensão induzida pela variação temporal do fluxo. Apesar do nome, não é uma força mecânica e mede-se em volts. Consultar `aula_6_7.pdf`, p. 6, diapositivo 25.
- **Velocidade angular:** indica a rapidez com que varia o ângulo de rotação. Não é a velocidade linear do fio.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Campo externo uniforme e constante no tempo; espira rígida | O enunciado dá um único valor de $B$ e um único raio. Não fornece variações espaciais ou temporais. | Retirar $B$ e $A$ da derivada temporal; usar a fórmula simplificada do fluxo. |
| (Y) | A espira roda em torno de um diâmetro perpendicular ao campo magnético, com velocidade angular constante | É a geometria usual de um gerador de corrente alternada e compatível com a rotação descrita. O eixo não é indicado explicitamente. | Permite que a normal rode no plano que contém o campo e que a projeção varie sinusoidalmente com amplitude máxima. |
| (Z) | Escolhemos $t=0$ quando a normal positiva está alinhada com $\vec B$, e o sentido de rotação representado no esquema | O instante inicial e a orientação não são fornecidos. É uma escolha de fase compatível com a expressão sinusoidal da resposta do professor. | Permite usar $\theta(t)=\omega t$ e obter a f.e.m. com seno e fase inicial nula. |
| (W) | Espira fechada, puramente resistiva, com resistência constante; autoindução e capacitâncias desprezáveis | Só é fornecida a resistência elétrica. Não há indutância nem capacidade especificadas. | Permite aplicar a lei de Ohm aos valores instantâneos, sem desfasamento entre f.e.m. e corrente. |

**Limitação:** a lei de Faraday aplica-se independentemente destas escolhas, mas o enunciado não determina por si só uma fase inicial nem a geometria do eixo. Se a espira rodasse em torno de um eixo paralelo ao campo, por exemplo, mantendo constante o ângulo entre a normal e o campo, o fluxo seria constante e não haveria f.e.m. induzida. Se a autoindução fosse relevante, seriam necessários outros dados para calcular a corrente. A solução abaixo é, portanto, condicionada a (X), (Y), (Z) e (W).

## 3. Fórmulas do formulário, símbolos e unidades SI

### 3.1. Fluxo magnético — Formulário.pdf, p. 1

Expressões originais:

$$
\Phi_m=\int \vec B\cdot d\vec A
\qquad ; \qquad
\Phi_m=N B A\cos\theta
$$

A primeira é a expressão integral para o fluxo através de uma superfície. A segunda, usada neste exercício, representa o fluxo concatenado para $N$ espiras iguais no campo uniforme, com a mesma orientação. Como $N=1$, ambas correspondem ao fluxo da única espira.

**Justificação pelo enunciado:** espira circular ✅ (1), uma espira ✅ (2), campo ✅ (4) e rotação ✅ (5). Hipóteses (X), (Y), (Z). Fundamentação: `aula_6_7.pdf`, p. 6, diapositivo 24.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\Phi_m$ | Fluxo magnético (ou fluxo concatenado na segunda expressão) | Wb = T·m² |
| $\vec B$, $B$ | Campo magnético e seu módulo | T |
| $d\vec A$ | Elemento vetorial de área, normal à superfície | m² |
| $A$ | Área delimitada pela espira | m² |
| $N$ | Número de espiras | Adimensional |
| $\theta$ | Ângulo entre $\vec B$ e a normal | rad |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Phi_m$ | Wb | Wb | 🟧 [4] a calcular |
| $B$ | T | T | 0,63 ✅ (4) |
| $d\vec A$ | m² | m² | Elemento diferencial; integrado na expressão simplificada, não necessário individualmente |
| $A$ | m² | m² | 🟧 [2] a calcular |
| $N$ | — | — | 1 ✅ (2) |
| $\theta$ | rad | rad | 🟧 [3] a determinar |

### 3.2. Lei de Faraday — Formulário.pdf, p. 1

Expressão original:

$$
\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}
$$

**Justificação pelo enunciado:** a espira roda ✅ (5) num campo magnético ✅ (4) e pede-se a tensão. Sob (X), (Y), (Z), é a orientação que varia, pelo que varia o fluxo. Fundamentação: `aula_6_7.pdf`, p. 6, diapositivo 25 (Faraday), e p. 7, diapositivo 27 (Lenz).

O sinal menos traduz a lei de Lenz: a corrente induzida tende a contrariar a variação do fluxo que lhe deu origem, não necessariamente o próprio campo externo.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | Força eletromotriz induzida | V |
| $\Phi$ | Fluxo magnético concatenado; aqui $\Phi=\Phi_m$ | Wb |
| $t$ | Tempo | s |
| $d\Phi/dt$ | Taxa instantânea de variação do fluxo | Wb/s = V |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon_{\mathrm{induzida}}$ | V | V | 🟧 [5] a calcular |
| $\Phi$ | Wb | Wb | 🟧 [4] a calcular |
| $t$ | s | s | Variável independente; não foi dado um instante particular |
| $d\Phi/dt$ | Wb/s | Wb/s | A calcular por derivação em [5] |

**Notação:** neste exercício, $V_\varepsilon(t)$ designa a f.e.m. induzida em toda a espira. Não se confunde com uma diferença de potencial eletrostática entre dois pontos quaisquer do fio.

### 3.3. Lei de Ohm — Formulário.pdf, p. 1

Expressão original:

$$V=R I$$

**Justificação pelo enunciado:** a resistência é fornecida ✅ (3) e é pedida a corrente induzida. Aplicamos a relação a cada instante na aproximação (W), com a f.e.m. induzida a equilibrar a queda resistiva ao longo da espira. Fundamentação: `Aula 4_5.pdf`, p. 2, diapositivo 6.

| Símbolo | Significado | Unidade SI |
|---|---|---|
| $V$ | Tensão (queda resistiva orientada) | V |
| $R$ | Resistência elétrica | Ω = V/A |
| $I$ | Corrente elétrica; escreve-se $i(t)$ quando varia no tempo | A |

| Símbolo | SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $V$ | V | V | 🟧 [5] a calcular; igual à f.e.m. no modelo (W) |
| $R$ | Ω | Ω | 10 ✅ (3) |
| $I$ | A | A | 🟧 [6] a calcular |

### 3.4. Relações matemáticas auxiliares (não são novas leis físicas)

- Área de um círculo: $A=\pi r^2$, justificada por «espira circular» ✅ (1).
- Ângulo percorrido em rotação uniforme: $\theta(t)=\theta_0+\omega t$, pela proporcionalidade entre ângulo percorrido e tempo. Também é compatível com $\omega=2\pi f$ e $f=1/T$, ambas na p. 1 do formulário: durante um período percorrem-se $2\pi$ radianos, portanto $\omega=2\pi/T$; com velocidade angular constante, o ângulo percorrido em $t$ segundos é $(2\pi/T)t=\omega t$. Sob (Y) e (Z), $\theta_0=0$.
- Regra matemática de derivação: $d[\cos(u(t))]/dt=-\sin(u(t))\,du/dt$. Será aplicada à lei de Faraday.

## 4. Unidades escolhidas e cadeia de incógnitas

| Referência | Grandeza | Unidade SI | Estado antes da resolução |
|---|---|---|---|
| 🟧 [1] | Raio convertido $r$ | m | A calcular |
| 🟧 [2] | Área $A$ | m² | A calcular |
| 🟧 [3] | Ângulo $\theta(t)$ | rad | A determinar |
| 🟧 [4] | Fluxo $\Phi_m(t)$ | Wb | A calcular |
| 🟧 [5] | Tensão induzida $V_\varepsilon(t)$ | V | A calcular — resposta a) |
| 🟧 [6] | Corrente induzida $i(t)$ | A | A calcular — resposta b) |

## 5. Tabelas por objeto e região

### 5.1. Espira circular

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Raio | $r$ | 11,0 cm ✅ (1) | Converter para metros | A calcular [1] |
| Número de espiras | $N$ | Uma espira ✅ (2) | Nenhuma | 1 |
| Área delimitada | $A$ | Espira circular ✅ (1) | Geometria do círculo | A calcular [2] |
| Resistência | $R$ | 10 Ω ✅ (3) | Já está em SI | 10 Ω |
| Velocidade angular | $\omega$ | 250 rad/s ✅ (5) | Já está em SI | 250 rad/s |

### 5.2. Região magnética e orientação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Campo externo | $B$ | 0,63 T ✅ (4) | Já está em SI | 0,63 T |
| Ângulo inicial | $\theta_0$ | Escolha (Z) | Normal alinhada com o campo | 0 rad |
| Ângulo instantâneo | $\theta(t)$ | ✅ (5), (Y), (Z) | Rotação uniforme | A calcular [3] |
| Fluxo | $\Phi_m(t)$ | ✅ (2), ✅ (4), [2], [3] | Fórmula do fluxo | A calcular [4] |

### 5.3. Conjunto elétrico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta fase |
|---|---|---|---|---|
| Tensão induzida | $V_\varepsilon(t)$ | [4], (X), (Y), (Z) | Lei de Faraday | A calcular [5] |
| Corrente induzida | $i(t)$ | [5], ✅ (3), (W) | Lei de Ohm | A calcular [6] |

---

## 6. Resolução — fórmula primeiro em cada conta

## Alínea a) — Tensão induzida na espira

### 🟧 [1] Converter o raio para o SI

**Objetivo:** obter o raio em metros para calcular a área em m².

**Relação de conversão (não é fórmula física):** $1\,\mathrm{cm}=10^{-2}\,\mathrm{m}$. Prefixos SI: `1_aula inicial.pdf`, p. 10, diapositivo 19.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $r$ original | m | cm | 11,0 ✅ (1) |
| $r$ convertido | m | m | A calcular [1] |

**Substituição e cálculo:**

$$r=11,0\,\mathrm{cm}\times\frac{10^{-2}\,\mathrm{m}}{1\,\mathrm{cm}}=11,0\times10^{-2}\,\mathrm{m}$$

**Resultado [1]:**

$$\boxed{r=0,110\,\mathrm{m}}$$

**Próximo passo:** usar este raio para determinar a área delimitada pela espira.

### 🟧 [2] Calcular a área da espira

**Objetivo:** obter a superfície através da qual se calcula o fluxo.

**Relação geométrica:**

$$A=\pi r^2$$

Não se trata de uma nova fórmula física. É a área de um círculo, justificada por ✅ (1).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A$ | m² | m² | A calcular [2] |
| $r$ | m | m | 0,110 [1] |
| $\pi$ | — | — | Constante matemática |

**Substituição:**

$$A=\pi(0,110\,\mathrm{m})^2$$

**Cálculos:**

$$A=\pi\times0,0121\,\mathrm{m^2}$$

**Resultado [2]:**

$$\boxed{A=0,0121\pi\,\mathrm{m^2}\approx0,0380132711\,\mathrm{m^2}}$$

Mantemos $0,0121\pi$ nos cálculos para evitar arredondamentos intermédios.

**Próximo passo:** determinar como varia a orientação da área ao longo do tempo.

### 🟧 [3] Determinar o ângulo instantâneo entre o campo e a normal

**Objetivo:** obter o ângulo necessário para calcular o fluxo em cada instante.

**Fórmulas originais de apoio — Formulário.pdf, p. 1:**

$$\omega=2\pi f\qquad ;\qquad f=\frac{1}{T}$$

Aqui $T$ representa o período de rotação (não a unidade tesla). Para uma rotação uniforme (Y), substituindo a segunda expressão na primeira:

$$\omega=\frac{2\pi}{T}$$

Durante $T$ segundos a espira roda $2\pi$ radianos. Pela proporcionalidade matemática, durante $t$ segundos roda $(2\pi/T)t=\omega t$. Somando a orientação inicial (Z):

$$\theta(t)=\theta_0+\omega t$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\theta(t)$ | rad | rad | A determinar [3] |
| $\theta_0$ | rad | rad | 0 (Z) |
| $\omega$ | rad/s | rad/s | 250 ✅ (5) |
| $t$ | s | s | Variável independente |
| $f$ | Hz | Hz | Não necessário numericamente; eliminado na dedução |
| $T$ | s | s | Não necessário numericamente; substituído por $2\pi/\omega$ |
| $\pi$ | — | — | Constante matemática |

**Substituição e cálculo:**

$$\theta(t)=0\,\mathrm{rad}+(250\,\mathrm{rad/s})t$$

**Resultado [3]:**

$$\boxed{\theta(t)=250t\quad(\mathrm{rad},\ t\ \text{em s})}$$

**Interpretação:** em $t=0$, a normal é paralela ao campo; à medida que a espira roda, altera-se a componente do campo perpendicular ao plano da espira. Não se está a afirmar que o próprio campo externo roda.

**Próximo passo:** substituir a orientação instantânea na expressão do fluxo.

### 🟧 [4] Calcular o fluxo magnético em função do tempo

**Objetivo:** obter a função que será derivada na lei de Faraday.

**Fórmula original — Formulário.pdf, p. 1:**

$$\Phi_m=N B A\cos\theta$$

Justificação: ✅ (1), ✅ (2), ✅ (4), ✅ (5); hipóteses (X), (Y), (Z). Ver `aula_6_7.pdf`, p. 6, diapositivo 24.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\Phi_m(t)$ | Wb | Wb | A calcular [4] |
| $N$ | — | — | 1 ✅ (2) |
| $B$ | T | T | 0,63 ✅ (4) |
| $A$ | m² | m² | $0,0121\pi$ [2] |
| $\theta(t)$ | rad | rad | $250t$ [3] |
| $t$ | s | s | Variável |

**Substituição:**

$$\Phi_m(t)=1\times(0,63\,\mathrm{T})(0,0121\pi\,\mathrm{m^2})\cos(250t)$$

**Cálculos:**

$$0,63\times0,0121\pi=0,007623\pi\approx0,0239483608$$

Como $1\,\mathrm{T\,m^2}=1\,\mathrm{Wb}$:

**Resultado [4]:**

$$\boxed{\Phi_m(t)=0,007623\pi\cos(250t)\,\mathrm{Wb}}$$

$$\Phi_m(t)\approx0,0239483608\cos(250t)\,\mathrm{Wb}$$

**Interpretação:** o fluxo é máximo positivo quando a normal está alinhada com o campo; é zero quando a normal é perpendicular ao campo. O campo $B$ não tem de variar para que exista indução: a rotação varia o cosseno.

**Próximo passo:** calcular a taxa instantânea de variação deste fluxo.

### 🟧 [5] Calcular a tensão induzida pela lei de Faraday

**Objetivo:** obter a f.e.m. instantânea, a incógnita da alínea a).

**Fórmula original — Formulário.pdf, p. 1:**

$$\varepsilon_{\mathrm{induzida}}=-\frac{d\Phi}{dt}$$

Justificação: o fluxo [4] varia no tempo devido à rotação ✅ (5), no campo ✅ (4), com (X), (Y) e (Z). Ver `aula_6_7.pdf`, p. 6, diapositivo 25, e p. 7, diapositivo 27.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\varepsilon_{\mathrm{induzida}}=V_\varepsilon(t)$ | V | V | A calcular [5] |
| $\Phi$ | Wb | Wb | $0,007623\pi\cos(250t)$ [4] |
| $t$ | s | s | Variável independente |
| $d\Phi/dt$ | Wb/s | Wb/s | A calcular por derivação |
| $\omega$ (dentro da função) | rad/s | rad/s | 250 ✅ (5) |

**Substituição:**

$$V_\varepsilon(t)=-\frac{d}{dt}\left[0,007623\pi\cos(250t)\,\mathrm{Wb}\right]$$

**Cálculo da derivada, passo a passo:**

1. O coeficiente $0,007623\pi\,\mathrm{Wb}$ é constante, pelo que sai da derivada.
2. A derivada do cosseno é menos o seno, mas temos uma função composta: o argumento é $250t$.
3. Pela regra da cadeia, multiplica-se pela derivada do argumento, que vale $250\,\mathrm{s^{-1}}$ (radiano adimensional).

$$\frac{d}{dt}\cos(250t)=-\sin(250t)\frac{d(250t)}{dt}=-250\sin(250t)$$

$$V_\varepsilon(t)=-0,007623\pi\left[-250\sin(250t)\right]\,\mathrm{Wb/s}$$

Os dois sinais negativos anulam-se: um pertence à lei de Faraday e o outro à derivada do cosseno.

$$V_\varepsilon(t)=1,90575\pi\sin(250t)\,\mathrm{V}$$

$$1,90575\pi\approx5,9870902$$

**Resultado [5] — resposta da alínea a):**

$$\boxed{V_\varepsilon(t)\approx5,98709\sin(250t)\,\mathrm{V}}$$

Com arredondamento a dois algarismos significativos:

$$\boxed{V_\varepsilon(t)\approx6,0\sin(250t)\,\mathrm{V}}$$

O valor 6,0 V é a amplitude (valor de pico), não uma tensão constante nem um valor eficaz. O sinal varia com o tempo, em relação à orientação positiva da espira escolhida pela regra da mão direita associada à normal.

**Comparação com o professor:** $V_\varepsilon(t)=6\,\mathrm{sen}(250t)\,\mathrm{V}$. Coincide após arredondamento e com a escolha de fase (Z).

**Próximo passo:** determinar a corrente que esta f.e.m. produz na resistência da espira.

---

## Alínea b) — Corrente induzida na espira

### 🟧 [6] Calcular a corrente elétrica instantânea

**Objetivo:** obter a intensidade algébrica da corrente em função do tempo, utilizando a resistência da espira.

**Fórmula original — Formulário.pdf, p. 1:**

$$V=RI$$

Justificação: a resistência é conhecida ✅ (3) e a f.e.m. foi calculada em [5]. Sob (W), a f.e.m. equilibra a queda resistiva instantânea. A lei de Ohm encontra-se também em `Aula 4_5.pdf`, p. 2, diapositivo 6.

Adaptamos a notação à dependência temporal e isolamos a incógnita:

$$V_\varepsilon(t)=R i(t)$$

$$i(t)=\frac{V_\varepsilon(t)}{R}$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $i(t)$ | A | A | A calcular [6] |
| $V_\varepsilon(t)$ | V | V | $1,90575\pi\sin(250t)$ [5], sem arredondar |
| $R$ | Ω | Ω | 10 ✅ (3) |
| $t$ | s | s | Variável independente |

**Substituição:**

$$i(t)=\frac{1,90575\pi\sin(250t)\,\mathrm{V}}{10\,\Omega}$$

**Cálculos:**

$$i(t)=0,190575\pi\sin(250t)\,\mathrm{A}$$

$$0,190575\pi\approx0,5987090$$

**Resultado [6] — resposta da alínea b):**

$$\boxed{i(t)\approx0,598709\sin(250t)\,\mathrm{A}}$$

Com arredondamento a dois algarismos significativos:

$$\boxed{i(t)\approx0,60\sin(250t)\,\mathrm{A}}$$

A corrente é alternada: o seu sinal indica o sentido relativamente à circulação positiva escolhida. No modelo resistivo, tensão e corrente passam por zero e atingem os máximos nos mesmos instantes; estão em fase.

**Comparação com o professor:** $i(t)=0,6\,\mathrm{sen}(250t)\,\mathrm{A}$. Coincide após arredondamento, sob (W).

---

## 7. Verificação e interpretação física

### 7.1. Unidades e sinais

| Grandeza | Verificação dimensional | Conclusão |
|---|---|---|
| Área | m² | Correta |
| Ângulo | (rad/s) × s = rad | Correta; usar radianos nas funções trigonométricas |
| Fluxo | T × m² = Wb | Correta |
| Tensão induzida | Wb/s = V | Correta |
| Corrente | V/Ω = A | Correta |

### 7.2. Coerência com a orientação da espira

Usando as funções já obtidas [3]–[6], podemos prever os valores em quatro orientações. A tabela compara valores aproximados e não introduz novos dados.

| Ângulo $250t$ | Fluxo (Wb) | Tensão (V) | Corrente (A) | Interpretação |
|---|---:|---:|---:|---|
| $0$ | +0,02395 | 0 | 0 | Fluxo máximo, taxa de variação nula |
| $\pi/2$ | 0 | +6,0 | +0,60 | Fluxo a diminuir mais rapidamente |
| $\pi$ | −0,02395 | 0 | 0 | Fluxo mínimo, taxa de variação nula |
| $3\pi/2$ | 0 | −6,0 | −0,60 | Fluxo a aumentar mais rapidamente |

**Atenção:** não é quando o fluxo é maior que a f.e.m. é maior. É quando a sua taxa de variação tem maior módulo. Isto decorre diretamente da lei de Faraday.

### 7.3. Verificação do valor máximo pela dedução direta

Partindo exclusivamente das expressões do formulário (p. 1), substituímos $\Phi_m=N B A\cos(\omega t)$ na lei de Faraday:

$$V_\varepsilon(t)=-\frac{d}{dt}[N B A\cos(\omega t)]=N B A\omega\sin(\omega t)$$

A amplitude, para a geometria (Y), é o coeficiente do seno:

$$V_{\mathrm{pico}}=N B A\omega=1\times0,63\times0,0121\pi\times250=1,90575\pi\,\mathrm{V}$$

$$V_{\mathrm{pico}}\approx5,98709\,\mathrm{V}$$

E pela lei de Ohm:

$$i_{\mathrm{pico}}=\frac{V_{\mathrm{pico}}}{R}\approx0,598709\,\mathrm{A}$$

Os resultados confirmam [5] e [6]. Esta expressão de amplitude é uma **dedução**, não uma nova fórmula física do formulário.

### 7.4. E se a orientação inicial fosse outra?

Mantendo (X), (Y) e (W), mas sem fixar a fase inicial (Z), a mesma dedução daria:

$$V_\varepsilon(t)=N B A\omega\sin(\omega t+\theta_0)$$

$$i(t)=\frac{N B A\omega}{R}\sin(\omega t+\theta_0)$$

Neste caso as amplitudes são iguais às já calculadas, mas os valores instantâneos dependem de $\theta_0$. Sem saber a orientação inicial, não há uma função temporal única. A escolha $\theta_0=0$ reproduz a resposta do professor. Se também não se fixar a geometria do eixo, a amplitude pode ser diferente, como explicado nas hipóteses.

---

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| **Matéria?** | Indução eletromagnética. Identificar «lei de Faraday», «espira circular», «campo magnético», «roda» e «tensão e corrente induzida». |
| **Fórmulas?** | Fluxo $\Phi_m=N B A\cos\theta$; Faraday $\varepsilon=-d\Phi/dt$; Ohm $V=RI$. Todas na p. 1 do formulário. A rotação justifica a variação de fluxo; a resistência permite obter a corrente. |
| **Hipóteses?** | (X) campo uniforme e constante e espira rígida; (Y) rotação uniforme em torno de um diâmetro perpendicular ao campo; (Z) fase inicial nula; (W) circuito resistivo. |
| **Resposta a)** | 🟧 [5] $V_\varepsilon(t)\approx6,0\sin(250t)\,\mathrm{V}$ |
| **Resposta b)** | 🟧 [6] $i(t)\approx0,60\sin(250t)\,\mathrm{A}$ |
| **Professor?** | Ambos os resultados coincidem após arredondamento e nas hipóteses indicadas. |

### O que memorizar?

1. Converter centímetros para metros antes de elevar o raio ao quadrado.
2. O ângulo do fluxo é medido entre o campo e a normal à espira.
3. Um campo constante pode induzir f.e.m. se a orientação da espira variar.
4. A lei de Faraday envolve uma derivada temporal: derivar o cosseno e multiplicar pela velocidade angular pela regra da cadeia. Não esquecer o sinal negativo de Lenz.
5. A lei de Ohm dá a corrente instantânea no modelo resistivo. O coeficiente do seno é o valor de pico, não o eficaz.
6. Se não forem dadas as condições iniciais, explicitar a fase escolhida e o eixo de rotação.

**Cadeia para resolver no exame:** raio [1] → área [2] → ângulo [3] → fluxo [4] → tensão [5] → corrente [6].

## 9. Consulta dos ficheiros

Guardar este Markdown e `Esquema_Exercicio_08.png` na mesma pasta. Abrir o Markdown no VS Code e pressionar `Ctrl + Shift + V`. Para a imagem funcionar, preservar o nome e o caminho relativo. A imagem está em PNG RGB e foi aberta e verificada no ambiente de preparação; a pré-visualização do VS Code ou do ChatGPT no dispositivo do utilizador não pode ser testada aqui.
