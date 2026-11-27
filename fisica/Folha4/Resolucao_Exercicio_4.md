![alt text](image-29.png)
![alt text](image-28.png)

O desenho representa a antena, o satélite e a distância radial entre ambos. À esquerda considera-se uma emissão uniforme numa esfera; à direita, uma emissão uniforme apenas no hemisfério superior. São dois modelos alternativos, não duas etapas da mesma propagação. Não se conhecem a polarização nem o diagrama de radiação real; por isso, não se inventa um sentido de oscilação para os campos.

Os índices S e H distinguem os dois modelos ao longo dos cálculos 🟧 [1] → [2] → [3]. A resposta pedida é a amplitude $E_m$ no local do satélite, e não o campo instantâneo.

## 2. Fundamentação exclusivamente a partir do enunciado

### 2.1. Leitura literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma estação de rádio na Terra imite uma onda eletromagnética» | A antena é a fonte de radiação. A palavra «imite» é interpretada como «emite». | O formulário relaciona a intensidade média da onda com as amplitudes dos campos elétrico e magnético. A posição na Terra não determina por si só a distribuição angular da potência. |
| «com uma dada frequência» | $f$: frequência não quantificada. | Não é necessário calcular $f$, $\lambda$, $\omega$ ou $k$: as relações entre intensidade e amplitudes não contêm essas grandezas. |
| «sendo a potência irradiada de 50 kW» | ✅ (1) $P=50\ \mathrm{kW}$, potência irradiada pela fonte. | Podemos relacionar potência e intensidade por $I=P/A$, sob hipóteses de potência média, uniformidade e ausência de perdas. |
| «Qual a amplitude do campo elétrico» | 🟧 [3] $E_m$ — a calcular. | Aplicar $I=E_mB_m/(2\mu_0)$ e $c=E_m/B_m$, de modo a eliminar $B_m$. |
| «detetada por satélite a 100 km da antena?» | ✅ (2) $r=100\ \mathrm{km}$, distância da fonte ao ponto de deteção. | É o raio da superfície de propagação idealizada; determinar a área 🟧 [1] e, em seguida, a intensidade local 🟧 [2]. |

**Potência e intensidade não são a mesma grandeza.** A potência é a energia emitida por unidade de tempo (W). A intensidade é a potência que atravessa uma unidade de área perpendicular à propagação (W/m²). Uma área maior, para a mesma potência uniformemente distribuída, implica menor intensidade.

### 2.2. Conceitos confirmados nas sebentas

| Documento | Página PDF | Diapositivo | Informação relevante |
|---|---:|---:|---|
| Aulas_8_9.pdf | 5 | 18 | Os campos elétrico e magnético das ondas eletromagnéticas planas são perpendiculares entre si e à direção de propagação. |
| Aulas_8_9.pdf | 5 | 19 | Relação entre as amplitudes dos campos no vácuo: $c=E_m/B_m$. |
| Aulas_8_9.pdf | 5 | 20 | Intensidade média da onda, através do vetor de Poynting; relação com as amplitudes dos campos. |
| Aulas_8_9.pdf | 6 | 21 | Para distribuição esférica uniforme, $I=P_{\text{média}}/(4\pi r^2)$; o denominador é a área da esfera. |
| Aulas_8_9.pdf | 6 | 22 | A antena produz ondas eletromagnéticas devido às cargas elétricas oscilantes. |
| Aulas_8_9.pdf | 6 | 23 | O diagrama de um dípolo oscilante mostra que a intensidade pode depender da direção. |
| 1_aula inicial.pdf | 10 | 19 | Prefixo quilo: $10^3$. |

O modelo esférico está explicitamente apresentado no diapositivo 21. O modelo hemisférico é uma hipótese geométrica alternativa, não uma regra de emissão de antenas estabelecida pela sebenta. O diapositivo 23 é uma razão adicional para não assumir que uma antena real emite uniformemente.

## 3. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | A potência fornecida é a potência média efetivamente irradiada; desprezam-se perdas durante a propagação. | O enunciado dá a potência irradiada, não a potência elétrica consumida, e não fornece coeficientes de atenuação. | Relacionar a potência emitida com a intensidade no satélite. |
| (YS) | Modelo S: emissão radial, uniforme por toda a superfície esférica. | É o modelo de referência do diapositivo 21 da sebenta. | Usar $A_S=4\pi r^2$ e obter uma intensidade local igual à média espacial. |
| (YH) | Modelo H: toda a potência é irradiada uniformemente para o hemisfério superior; a Terra é idealizada como um plano local, sem emissão para baixo. | A fonte encontra-se na Terra. É uma idealização possível, mas não decorre obrigatoriamente dessa localização. | Usar apenas a área curva do hemisfério, $A_H=A_S/2$. |
| (Z) | No satélite, a radiação é aproximada por uma onda eletromagnética harmónica de campo distante, no vácuo ou ar tratado como vácuo. | O enunciado não fornece o meio, frequência numérica nem dimensões da antena. É o modelo das fórmulas de ondas eletromagnéticas do formulário. | Relacionar $E_m$, $B_m$, $I$, $c$ e $\mu_0$. |

(YS) e (YH) são **alternativas**, não hipóteses simultâneas. Não se sabe se a antena é isotrópica, se a Terra reflete ou absorve radiação, ou se o satélite está na direção de máxima emissão. Também não é possível confirmar rigorosamente o regime de campo distante sem frequência e dimensões da antena. Assim, o resultado real não é determinado de forma única. A resolução fornece valores condicionados aos dois modelos.

## 4. Fórmulas do formulário, unidades e incógnitas

### 4.1. Fórmula F1 — Intensidade média

**Original — Formulário.pdf, página 1:**

$$I=\frac{P}{\text{área}}=\frac{\text{Energia}}{\text{tempo}\times\text{área}}$$

O excerto ✅ (1) fornece a potência; ✅ (2) permite construir a superfície de propagação. Hipóteses: (X) e (YS) ou (YH). A igualdade com a intensidade local exige uniformidade no modelo escolhido.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média | W/m² |
| $P$ | Potência média irradiada | W |
| $A$ (área) | Área perpendicular à propagação, total da superfície idealizada | m² |
| Energia | Energia transportada | J |
| tempo | Intervalo de tempo | s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | W/m² | W/m² | 🟧 [2] a calcular |
| $P$ | W | W | ✅ (1), $50\times10^3\ \mathrm W$ |
| $A$ | m² | m² | 🟧 [1] a calcular |
| Energia | J | J | Não fornecida; não necessária porque se conhece $P$ |
| tempo | s | s | Não fornecido; não necessário porque se conhece $P$ |

### 4.2. Fórmula F2 — Intensidade e amplitudes

**Original — Formulário.pdf, página 1:**

$$I=\frac{1}{2\mu_0}E_mB_m$$

Justificação: «onda eletromagnética» e «amplitude do campo elétrico», associados à potência ✅ (1) e distância ✅ (2), que permitem obter $I$ em [2]. Hipótese (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $E_m$ | Amplitude (valor máximo) do campo elétrico | V/m |
| $B_m$ | Amplitude (valor máximo) do campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | W/m² | W/m² | 🟧 [2] a calcular |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, constante do formulário, p. 2 |
| $E_m$ | V/m | V/m | 🟧 [3] a calcular |
| $B_m$ | T | T | Desconhecido auxiliar; a eliminar através de F3 |

O fator $1/2$ encontra-se já na fórmula da intensidade média da onda sinusoidal. Não se deve introduzir outro fator $1/2$ por se tratar de intensidade média.

### 4.3. Fórmula F3 — Relação entre amplitudes

**Original — Formulário.pdf, página 1:**

$$c=\frac{E_m}{B_m}$$

Justificação: o enunciado especifica uma onda eletromagnética e pede $E_m$; F2 contém também $B_m$, que não foi dado. A relação F3 permite eliminar essa grandeza. Hipótese (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $E_m$ | Amplitude do campo elétrico | V/m |
| $B_m$ | Amplitude do campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, constante do formulário, p. 2 |
| $E_m$ | V/m | V/m | 🟧 [3] a calcular |
| $B_m$ | T | T | Desconhecido auxiliar, eliminado algebricamente |

### 4.4. Relações geométricas — não são novas leis físicas

A superfície de uma esfera de raio $r$ tem área $4\pi r^2$, conforme a explicação geométrica do diapositivo 21. A superfície curva de um hemisfério é metade dessa área; não se inclui a base circular, porque estamos a calcular a superfície atravessada radialmente pela radiação.

$$A_S=4\pi r^2,\qquad A_H=\frac{A_S}{2}=2\pi r^2$$

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $A_S$ | Área da esfera | m² |
| $A_H$ | Área curva do hemisfério | m² |
| $r$ | Raio da superfície de propagação | m |
| $\pi$ | Constante matemática | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $r$ | m | m | ✅ (2), $100\times10^3\ \mathrm m$ |
| $A_S$ | m² | m² | 🟧 [1-S] a calcular, hipótese (YS) |
| $A_H$ | m² | m² | 🟧 [1-H] a calcular, hipótese (YH) |
| $\pi$ | 1 | 1 | Constante matemática (manter precisão) |

### 4.5. Cadeia das incógnitas

| Referência | Incógnita | Finalidade | Estado inicial |
|---|---|---|---|
| 🟧 [1] | $A_S$, $A_H$ | Áreas dos modelos alternativos | A calcular |
| 🟧 [2] | $I_S$, $I_H$ | Intensidades no satélite | A calcular |
| 🟧 [3] | $E_{m,S}$, $E_{m,H}$ | Amplitudes pedidas | A calcular |

Os sufixos S e H distinguem resultados condicionados dentro de cada passo, não novas etapas independentes.

## 5. Tabelas por objeto, região e conversões

### 5.1. Antena — fonte de radiação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência irradiada | $P$ | ✅ (1) 50 kW | $50\times1000\ \mathrm W$ | $5,0\times10^4\ \mathrm W$ |
| Frequência | $f$ | Não quantificada | Não necessária | Indeterminada |

### 5.2. Região de propagação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Distância radial | $r$ | ✅ (2) 100 km | $100\times1000\ \mathrm m$ | $1,0\times10^5\ \mathrm m$ |
| Velocidade da luz | $c$ | Formulário, p. 2, (Z) | Já em SI | $3,0\times10^8\ \mathrm{m/s}$ |
| Permeabilidade do vácuo | $\mu_0$ | Formulário, p. 2, (Z) | Já em SI | $4\pi\times10^{-7}\ \mathrm{N/A^2}$ |
| Área esférica | $A_S$ | ✅ (2), (YS) | Geometria da esfera | 🟧 [1-S] a calcular |
| Área hemisférica | $A_H$ | ✅ (2), (YH) | Metade da área esférica | 🟧 [1-H] a calcular |

### 5.3. Satélite — ponto de deteção

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Intensidade média | $I_S$, $I_H$ | ✅ (1), [1] | F1 | 🟧 [2] a calcular |
| Campo elétrico máximo | $E_{m,S}$, $E_{m,H}$ | [2], (Z) | F2 e F3 | 🟧 [3] a calcular |
| Campo magnético máximo | $B_m$ | Não fornecido | Eliminar usando F3 | Não necessário calcular |

## 6. Resolução — fórmula primeiro em cada conta

### 🟧 [1] Calcular a área da superfície de propagação

**Objetivo:** determinar a área pela qual se distribuem os 50 kW em cada modelo, à distância de 100 km.

**Fórmula geométrica original:** área de uma esfera, referida na sebenta, p. 6, diapositivo 21. O hemisfério corresponde a metade da área curva.

$$A_S=4\pi r^2,\qquad A_H=\frac{A_S}{2}$$

**Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $A_S$ | A calcular | m² | 🟧 [1-S], (YS) |
| $A_H$ | A calcular | m² | 🟧 [1-H], (YH) |
| $r$ | $1,0\times10^5$ | m | ✅ (2), conversão na secção 5 |
| $\pi$ | $\pi$ | 1 | Constante matemática |

**Substituição e cálculo — modelo S:**

$$\begin{aligned}A_S&=4\pi(1,0\times10^5\ \mathrm m)^2\\&=4\pi\times10^{10}\ \mathrm{m^2}\\&=1,2566370614\ldots\times10^{11}\ \mathrm{m^2}\end{aligned}$$

**Resultado [1-S]:** $A_S\approx1,25663706\times10^{11}\ \mathrm{m^2}$.

**Substituição e cálculo — modelo H:**

$$\begin{aligned}A_H&=\frac{4\pi\times10^{10}\ \mathrm{m^2}}{2}\\&=2\pi\times10^{10}\ \mathrm{m^2}\\&=6,2831853072\ldots\times10^{10}\ \mathrm{m^2}\end{aligned}$$

**Resultado [1-H]:** $A_H\approx6,28318531\times10^{10}\ \mathrm{m^2}$.

**Ligação:** o passo [2] divide a mesma potência por cada uma destas áreas. Conservamos as expressões exatas com $\pi$ nos cálculos.

### 🟧 [2] Calcular a intensidade da radiação no satélite

**Objetivo:** obter a potência recebida por unidade de área, não a potência total recebida pelo satélite (para esta última seria necessário conhecer a área efetiva do recetor).

**Fórmula original F1 — Formulário.pdf, p. 1:**

$$I=\frac{P}{\text{área}}=\frac{\text{Energia}}{\text{tempo}\times\text{área}}$$

Aplicação: usamos $I=P/A$, pois a potência média já é conhecida. Hipóteses (X), (YS) ou (YH).

**Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $I_S$, $I_H$ | A calcular | W/m² | 🟧 [2] |
| $P$ | $5,0\times10^4$ | W | ✅ (1) |
| $A_S$ | $4\pi\times10^{10}$ | m² | [1-S] |
| $A_H$ | $2\pi\times10^{10}$ | m² | [1-H] |
| Energia | Não fornecida | J | Não necessária; a potência é conhecida |
| tempo | Não fornecido | s | Não necessário; a potência é conhecida |

**Substituição e cálculo — modelo S:**

$$\begin{aligned}I_S&=\frac{5,0\times10^4\ \mathrm W}{4\pi\times10^{10}\ \mathrm{m^2}}\\&=\frac{5,0}{4\pi}\times10^{-6}\ \mathrm{W/m^2}\\&=3,9788735773\ldots\times10^{-7}\ \mathrm{W/m^2}\end{aligned}$$

**Resultado [2-S]:** $I_S\approx3,97887358\times10^{-7}\ \mathrm{W/m^2}$.

**Substituição e cálculo — modelo H:**

$$\begin{aligned}I_H&=\frac{5,0\times10^4\ \mathrm W}{2\pi\times10^{10}\ \mathrm{m^2}}\\&=\frac{5,0}{2\pi}\times10^{-6}\ \mathrm{W/m^2}\\&=7,9577471546\ldots\times10^{-7}\ \mathrm{W/m^2}\end{aligned}$$

**Resultado [2-H]:** $I_H\approx7,95774715\times10^{-7}\ \mathrm{W/m^2}$.

**Ligação:** já conhecemos a intensidade necessária para a fórmula F2. No modelo H, a intensidade é o dobro da do modelo S porque a área é metade e a potência total é a mesma.

### 🟧 [3] Calcular a amplitude do campo elétrico — resposta ao exercício

**Objetivo:** determinar $E_m$ a partir de [2], sem ter de conhecer $B_m$.

**Fórmulas originais F2 e F3 — Formulário.pdf, p. 1:**

$$I=\frac{1}{2\mu_0}E_mB_m$$

$$c=\frac{E_m}{B_m}$$

**Dedução algébrica (Z):**

A fórmula F3 permite escrever $B_m=E_m/c$ (não estamos a calcular $B_m$, apenas a isolá-lo simbolicamente). Substituímos em F2:

$$I=\frac{1}{2\mu_0}E_m\frac{E_m}{c}=\frac{E_m^2}{2\mu_0c}$$

Multiplicando ambos os membros por $2\mu_0c$:

$$E_m^2=2\mu_0cI$$

A amplitude é não negativa, pelo que usamos a raiz positiva:

$$\boxed{E_m=\sqrt{2\mu_0cI}}$$

Esta expressão é uma dedução das duas fórmulas do formulário, não uma fórmula física adicional introduzida de fora.

**Valores e origem:**

| Símbolo | Valor | Unidade | Origem |
|---|---|---|---|
| $E_{m,S}$, $E_{m,H}$ | A calcular | V/m | 🟧 [3], incógnitas pedidas |
| $I_S$ | $\frac{5}{4\pi}\times10^{-6}$ | W/m² | [2-S] |
| $I_H$ | $\frac{5}{2\pi}\times10^{-6}$ | W/m² | [2-H] |
| $\mu_0$ | $4\pi\times10^{-7}$ | N/A² | Formulário, p. 2 |
| $c$ | $3,0\times10^8$ | m/s | Formulário, p. 2 |
| $B_m$ | Desconhecido, eliminado | T | F3; não requer valor numérico |

**Substituição e cálculo — modelo S, esférico:**

$$E_{m,S}=\sqrt{2(4\pi\times10^{-7}\ \mathrm{N/A^2})(3,0\times10^8\ \mathrm{m/s})\left(\frac{5}{4\pi}\times10^{-6}\ \mathrm{W/m^2}\right)}$$

O fator $4\pi$ cancela-se. As unidades do radicando são $(\mathrm{V/m})^2$, conforme a verificação da secção 7.

$$\begin{aligned}E_{m,S}&=\sqrt{2\times3,0\times5\times10^{-7+8-6}}\ \mathrm{V/m}\\&=\sqrt{30\times10^{-5}}\ \mathrm{V/m}\\&=\sqrt{3,0\times10^{-4}}\ \mathrm{V/m}\\&=0,0173205080757\ldots\ \mathrm{V/m}\end{aligned}$$

**Resultado [3-S]:**

$$\boxed{E_{m,S}\approx1,73\times10^{-2}\ \mathrm{V/m}}$$

Este é o resultado condicionado à distribuição esférica uniforme (YS), diretamente apoiada pelo modelo do diapositivo 21.

**Substituição e cálculo — modelo H, hemisférico:**

$$E_{m,H}=\sqrt{2(4\pi\times10^{-7}\ \mathrm{N/A^2})(3,0\times10^8\ \mathrm{m/s})\left(\frac{5}{2\pi}\times10^{-6}\ \mathrm{W/m^2}\right)}$$

Neste caso $4\pi/(2\pi)=2$.

$$\begin{aligned}E_{m,H}&=\sqrt{2\times2\times3,0\times5\times10^{-7+8-6}}\ \mathrm{V/m}\\&=\sqrt{60\times10^{-5}}\ \mathrm{V/m}\\&=\sqrt{6,0\times10^{-4}}\ \mathrm{V/m}\\&=0,0244948974278\ldots\ \mathrm{V/m}\end{aligned}$$

**Resultado [3-H] — resposta compatível com o professor:**

$$\boxed{E_{m,H}\approx2,45\times10^{-2}\ \mathrm{V/m}}$$

**Ligação:** verificar por que razão as duas respostas diferem e se respeitam as unidades e as hipóteses iniciais.

### Resposta final e comparação com o professor

| Modelo | Amplitude calculada | Resposta do professor | Comparação |
|---|---|---|---|
| S — esfera uniforme | $1,73\times10^{-2}\ \mathrm{V/m}$ | $2,45\times10^{-2}\ \mathrm{V/m}$ | Não coincide; hipótese distinta |
| H — hemisfério uniforme | $2,45\times10^{-2}\ \mathrm{V/m}$ | $2,45\times10^{-2}\ \mathrm{V/m}$ | Coincide após arredondamento |

Para reproduzir a resposta indicada no enunciado, pode escrever-se no exame: «Admitindo que a potência média irradiada se distribui uniformemente pelo hemisfério superior, sem perdas, ...». A coincidência não prova que esse tenha sido efetivamente o raciocínio do professor; por exemplo, uma intensidade direcional duas vezes superior à do modelo isotrópico também produziria a mesma amplitude. O enunciado, isoladamente, não fixa a intensidade nessa direção.

## 7. Verificação e interpretação física

### 7.1. Verificação dimensional

Para a intensidade:

$$[I]=\frac{\mathrm W}{\mathrm{m^2}}$$

Para a amplitude elétrica deduzida, lembrando que $1\ \mathrm W=1\ \mathrm{N\,m/s}$ e $1\ \mathrm V=1\ \mathrm{W/A}$:

$$\begin{aligned}[\mu_0cI]&=\frac{\mathrm N}{\mathrm{A^2}}\frac{\mathrm m}{\mathrm s}\frac{\mathrm W}{\mathrm{m^2}}\\&=\frac{\mathrm{W^2}}{\mathrm{A^2m^2}}=\frac{\mathrm{V^2}}{\mathrm{m^2}}\end{aligned}$$

Logo, a raiz quadrada tem unidade V/m, como pretendido. O símbolo A nas unidades representa ampere; não é a variável de área.

### 7.2. Comparação física dos modelos

Da relação F1 e de [1], $I_H=2I_S$. Da relação deduzida em [3], segue-se $E_{m,H}=\sqrt{2}E_{m,S}$. Portanto, duplicar a intensidade não duplica a amplitude: multiplica-a por $\sqrt{2}$.

Substituindo geometricamente a área da esfera na fórmula deduzida em [3], observa-se que, para potência fixa e dentro do mesmo modelo, a intensidade diminui com o quadrado da distância e a amplitude é inversamente proporcional à distância. Isto é coerente com a propagação radial do desenho.

### 7.3. Limitações

- A resposta é uma amplitude, não um valor eficaz nem o campo num instante particular. A fase, a frequência numérica e a polarização não são fornecidas.
- O modelo H não é uma consequência obrigatória da presença da Terra. Uma antena real pode emitir de modo direcional, como exemplifica o diapositivo 23 da sebenta.
- A diferença entre os modelos não decorre de arredondamentos: é física e geométrica. Mantiveram-se as expressões exatas durante as contas; os resultados finais são apresentados com três algarismos significativos para comparação com o professor.
- Sem diagrama de radiação, direção do satélite e dados de atenuação, não se pode determinar um único valor real de $E_m$.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «onda eletromagnética», «potência irradiada», «amplitude do campo elétrico»: intensidade e campos das ondas eletromagnéticas. |
| Fórmulas? | $I=P/A$ porque se conhece a potência e se determina a área; $I=E_mB_m/(2\mu_0)$ e $c=E_m/B_m$ porque se pretende a amplitude elétrica. Todas na p. 1 do formulário. |
| Hipóteses? | (X) potência média e sem perdas; (YS) esfera ou (YH) hemisfério uniforme; (Z) onda harmónica no vácuo aproximada localmente. |
| Resposta? | Com (YH), $E_m=2,45\times10^{-2}\ \mathrm{V/m}$, coincidente com o professor; com (YS), $E_m=1,73\times10^{-2}\ \mathrm{V/m}$. |
| O que memorizar? | Converter kW e km para SI; distinguir potência de intensidade; identificar a área de propagação; eliminar $B_m$ algebricamente; não confundir amplitude com valor eficaz. |

**Método de exame:** dados e unidades → hipótese de distribuição da potência → área [1] → intensidade [2] → amplitude [3] → verificação e resposta condicionada.

## 9. Pré-visualização no VS Code

Manter `Resolucao_Exercicio_4.md` e `Esquema_Exercicio_4.png` na mesma pasta. Abrir o Markdown e usar `Ctrl + Shift + V`. As equações usam delimitadores `$...$` e `$$...$$`; a imagem usa um caminho relativo. Se necessário, ativar a renderização matemática nas definições do Markdown do VS Code.
