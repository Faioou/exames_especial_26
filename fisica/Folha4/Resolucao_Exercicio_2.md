![alt text](image-33.png)
![alt text](image-32.png)

*Figura 1 — Esquema original da onda, com os dados e as incógnitas por alínea. As amplitudes desenhadas têm escalas diferentes; o eixo espacial é z. O instante t = 0 é uma escolha de representação, não uma condição adicional.*

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1 Enunciado

> Uma onda polarizada pode ser expressa matematicamente com os campos elétrico e magnético representados da seguinte forma:

$$
\vec E=E_m\operatorname{sen}[(10^{14})t-kz]\,\hat x\quad\mathrm{NC^{-1}}
$$

$$
\vec B=10^{-6}\operatorname{sen}[(10^{14})t-kz]\,\hat y\quad\mathrm T
$$

> a) Qual a direção e sentido da propagação da onda eletromagnética?
>
> b) Qual o valor da amplitude $E_m$?
>
> c) Qual o comprimento de onda da radiação? A que zona do espectro corresponde?
>
> d) Qual a intensidade da onda eletromagnética?

Respostas fornecidas: (b) 300 V/m; (c) $1,89\times10^{-5}$ m, infravermelho; (d) 120 W/m².

### 1.2 Leitura física e identificação dos dados

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «Uma onda polarizada» | ✅ (1) Onda eletromagnética com polarização definida; as expressões indicam oscilação linear | Podemos usar as expressões harmónicas dos campos e a relação entre as amplitudes, sob (X) |
| Campo elétrico com fator $\hat x$ | ✅ (2) Direção de oscilação de $\vec E$: eixo x; $E_m$: a calcular | O produto vetorial com $\vec B$ determina a direção do transporte de energia; a relação $c=E_m/B_m$ permite determinar a amplitude |
| Campo magnético com fator $\hat y$ e coeficiente $10^{-6}$ | ✅ (3) $B_m=10^{-6}$ T; oscilação no eixo y | Permite calcular $E_m$ e, depois, a intensidade média |
| Fator comum «$(10^{14})t-kz$» | ✅ (4) $\omega=10^{14}$ rad/s; coordenada espacial z (m); $k$ não fornecido; campos em fase | Comparar com a forma $\omega t-kx$ do formulário (adaptada ao eixo z); usar $\omega=2\pi f$ e o vetor de Poynting |
| «direção e sentido da propagação» | 🟧 [1] Direção e sentido: a calcular | $\vec S=\vec E\times\vec B/\mu_0$ |
| «valor da amplitude $E_m$» | 🟧 [2] $E_m$: a calcular | $c=E_m/B_m$ |
| «comprimento de onda da radiação» | 🟧 [3] $f$ e 🟧 [4] $\lambda$: a calcular | $\omega=2\pi f$ e $c=\lambda f$ |
| «A que zona do espectro corresponde?» | 🟧 [5] Região espectral: a identificar | Comparar [4] com o espectro da sebenta, não com uma fórmula nova |
| «intensidade da onda eletromagnética» | 🟧 [6] $I$: a calcular | $I=E_mB_m/(2\mu_0)$, intensidade média de uma onda harmónica |

**Como interpretar a expressão de uma onda?** O coeficiente do seno é a amplitude, ou seja, o máximo módulo do campo. O argumento do seno é a fase, que depende da posição e do tempo. O coeficiente de t é a frequência angular (rad/s), não a frequência em Hz. Os versores $\hat x$ e $\hat y$ identificam os eixos de oscilação, não um sentido fixo: o seno pode ser positivo, negativo ou nulo.

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Propagação no vácuo, ou no ar aproximado como vácuo; $c=3,0\times10^8$ m/s e $\mu_0=4\pi\times10^{-7}$ N/A² | O meio não é indicado; é o modelo de onda eletromagnética do formulário e das aulas | Aplicar as relações de amplitudes, velocidade e intensidade do formulário às alíneas b), c) e d) |
| (Y) | Referencial cartesiano ortonormado e direto (regra da mão direita); $k$ é positivo | Convenção de versores e definição de número de onda do formulário | Identificar o sentido em a) |
| (Z) | Interpretar intensidade como média temporal | Os campos dados são sinusoidais; o formulário distingue $\vec S$ instantâneo de $I=|\vec S|_{\text{médio}}$ | Resolver d) sem escolher arbitrariamente t ou z |

O modelo harmónico, os campos em fase e a sua dependência de z são dados pelas próprias equações, e não hipóteses adicionais. O enunciado não fornece um meio material, uma distância à fonte ou uma potência total. Não é necessário conhecer essas últimas duas grandezas. Se (X) não fosse adotada, não se poderia obter univocamente os resultados numéricos b), c) e d) com as informações disponíveis; a direção de propagação indicada pelas equações mantém-se.

### 2.1 Confirmação dos conceitos nas sebentas

| Documento | Página PDF | Diapositivo | Informação relevante |
|---|---:|---:|---|
| Aulas_8_9.pdf | 1 | 4 | A luz e as ondas rádio são ondas eletromagnéticas |
| Aulas_8_9.pdf | 2 | 5 | Espectro eletromagnético: o infravermelho (IR) situa-se entre o visível e as micro-ondas |
| Aulas_8_9.pdf | 3 | 9–10 | Onda harmónica, comprimento de onda e frequência |
| Aulas_8_9.pdf | 5 | 18 | Os campos de ondas planas são perpendiculares entre si e à direção de propagação |
| Aulas_8_9.pdf | 5 | 19 | Equações harmónicas de E e B; relações entre c, f, $\lambda$, $\omega$, k e amplitudes |
| Aulas_8_9.pdf | 5 | 20 | Vetor de Poynting e intensidade média |
| Aulas_8_9.pdf | 6 | 24 | Polarização associada à direção de oscilação de E |
| 1_aula inicial.pdf | 10 | 19 | Prefixo micro: $10^{-6}$ |

A figura do diapositivo 18 mostra os campos ortogonais e a propagação perpendicular a ambos. A figura do diapositivo 5 permite classificar a radiação, após calcular o comprimento de onda. As fórmulas usadas a seguir são as do Formulário.pdf, não fórmulas novas retiradas da internet.

## 3. Fórmulas do formulário, símbolos e unidades

### F1 — Expressões harmónicas (Formulário.pdf, p. 1)

$$E=E_m\operatorname{sen}(\omega t-kx),\qquad B=B_m\operatorname{sen}(\omega t-kx)$$

**Justificação:** ✅ (1), (2), (3), (4). As expressões dadas são precisamente desta forma, mas com a coordenada z no argumento. Adaptar a coordenada ao eixo indicado não altera a lei física. (Y) para a interpretação dos eixos; (X) para as relações no vácuo.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E,E_m$ | Componente instantânea e amplitude elétrica | V/m (equivalente a N/C) |
| $B,B_m$ | Componente instantânea e amplitude magnética | T |
| $\omega$ | Frequência angular | rad/s |
| $t$ | Tempo | s |
| $k$ | Número de onda | m⁻¹ (rad/m) |
| $x$ (aqui $z$) | Coordenada de propagação | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E$ | V/m | V/m | Expressão dada, depende de t e z ✅ (2) |
| $E_m$ | V/m | V/m | A calcular 🟧 [2] |
| $B$ | T | T | Expressão dada ✅ (3) |
| $B_m$ | T | T | $10^{-6}$ ✅ (3) |
| $\omega$ | rad/s | rad/s | $10^{14}$ ✅ (4) |
| $t$ | s | s | Variável livre, sem valor numérico ✅ (4) |
| $k$ | m⁻¹ | m⁻¹ | Não dado; não é preciso calculá-lo para as respostas |
| $z$ | m | m | Variável livre ✅ (4) |

### F2 — Vetor de Poynting (Formulário.pdf, p. 1)

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

**Justificação:** ✅ (2), (3), (4), alínea a). O vetor de Poynting indica o fluxo de energia e a direção e sentido de propagação. Hipóteses (X), (Y).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec S$ | Vetor de Poynting instantâneo | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $\vec E$ | Campo elétrico instantâneo | V/m |
| $\vec B$ | Campo magnético instantâneo | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec S$ | W/m² | W/m² | Direção e sentido a calcular 🟧 [1] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, Formulário.pdf p. 2, (X) |
| $\vec E$ | V/m | V/m | $E_m\operatorname{sen}(10^{14}t-kz)\hat x$, ✅ (2), (4); $E_m$ ainda a calcular |
| $\vec B$ | T | T | $10^{-6}\operatorname{sen}(10^{14}t-kz)\hat y$, ✅ (3), (4) |

### F3 — Relação entre amplitudes (Formulário.pdf, p. 1)

$$c=\frac{E_m}{B_m}$$

**Justificação:** ✅ (2), (3), alínea b). Conhecemos $B_m$ e queremos $E_m$. Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, Formulário.pdf p. 2, (X) |
| $E_m$ | V/m | V/m | A calcular 🟧 [2] |
| $B_m$ | T | T | $10^{-6}$, ✅ (3) |

### F4 — Frequência angular (Formulário.pdf, p. 1)

$$\omega=2\pi f$$

**Justificação:** ✅ (4) dá $\omega$, não f; é necessário conhecer f para a alínea c). Não requer uma hipótese adicional sobre o meio.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Frequência angular | rad/s |
| $f$ | Frequência de oscilação | Hz |
| $2\pi$ | Ângulo de um ciclo completo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | $10^{14}$, ✅ (4) |
| $f$ | Hz | Hz | A calcular 🟧 [3] |
| $2\pi$ | rad | rad | Constante geométrica: uma oscilação completa |

### F5 — Relação ondulatória (Formulário.pdf, p. 1)

$$c=\lambda f$$

**Justificação:** ✅ (4), alínea c). Depois de calcular f por F4, podemos calcular $\lambda$. Hipótese (X).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade de propagação no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3,0\times10^8$, Formulário.pdf p. 2, (X) |
| $\lambda$ | m | m | A calcular 🟧 [4] |
| $f$ | Hz | Hz | A calcular 🟧 [3] |

### F6 — Intensidade média (Formulário.pdf, p. 1)

$$I=|\vec S|_{\mathrm{médio}}=\frac{1}{2\mu_0}E_mB_m$$

**Justificação:** ✅ (2), (3), (4), alínea d). Temos uma onda harmónica com campos em fase e precisamos da intensidade média. Hipóteses (X), (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média (potência por unidade de área) | W/m² |
| $\vec S$ | Vetor de Poynting | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |
| $1/2$ | Fator de média temporal da onda sinusoidal | Adimensional |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I$ | W/m² | W/m² | A calcular 🟧 [6] |
| $\vec S$ | W/m² | W/m² | Vetor instantâneo; sentido a obter em [1] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, Formulário.pdf p. 2, (X) |
| $E_m$ | V/m | V/m | A calcular 🟧 [2] |
| $B_m$ | T | T | $10^{-6}$, ✅ (3) |
| $1/2$ | 1 | 1 | Fator já presente na fórmula original |

## 4. Tabelas por objeto, região ou grandeza física

### 4.1 Campo elétrico

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Direção de oscilação | $\hat x$ | ✅ (2) | Ler o versor | Eixo x |
| Amplitude | $E_m$ | Não fornecida | F3 | A calcular [2] |
| Unidade | — | N/C, ✅ (2) | N/C = V/m (unidades equivalentes) | V/m |

### 4.2 Campo magnético

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Direção de oscilação | $\hat y$ | ✅ (3) | Ler o versor | Eixo y |
| Amplitude | $B_m$ | $10^{-6}$ T, ✅ (3) | Já em SI | $10^{-6}$ T |

### 4.3 Onda e meio de propagação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final antes dos cálculos |
|---|---|---|---|---|
| Frequência angular | $\omega$ | $10^{14}$ rad/s, ✅ (4) | Já em SI | $10^{14}$ rad/s |
| Coordenada | $z$ | ✅ (4) | Variável | m |
| Tempo | $t$ | ✅ (4) | Variável | s |
| Velocidade | $c$ | Formulário p. 2, (X) | Constante | $3,0\times10^8$ m/s |
| Permeabilidade | $\mu_0$ | Formulário p. 2, (X) | Constante | $4\pi\times10^{-7}$ N/A² |
| Direção e sentido | — | Alínea a) | F2 | A calcular [1] |
| Frequência | $f$ | Não fornecida | F4 | A calcular [3] |
| Comprimento de onda | $\lambda$ | Alínea c) | F5 | A calcular [4] |
| Zona espectral | — | Alínea c) | Sebenta, p. 2 | A identificar [5] |
| Intensidade | $I$ | Alínea d) | F6 | A calcular [6] |

Não há conversões numéricas obrigatórias antes dos cálculos: os dados já estão em unidades SI. A conversão para micrómetros será útil depois de determinar [4].

## 5. Resolução detalhada

## Alínea a) — Direção e sentido da propagação

### 🟧 [1] Determinar a direção e o sentido da onda

**Objetivo:** descobrir para onde se transporta a energia da onda, a partir dos campos dados.

**Fórmula original — F2, Formulário.pdf, p. 1:**

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

Justificação: ✅ (2), (3), (4); (X), (Y). O símbolo $\times$ indica produto vetorial, cujo resultado é perpendicular aos dois vetores iniciais.

**Valores e origem:**

| Símbolo | Unidade | Valor e origem |
|---|---|---|
| $\vec S$ | W/m² | Direção e sentido a calcular [1] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2, (X) |
| $\vec E$ | V/m | $E_m\operatorname{sen}(10^{14}t-kz)\hat x$, ✅ (2), (4) |
| $\vec B$ | T | $10^{-6}\operatorname{sen}(10^{14}t-kz)\hat y$, ✅ (3), (4) |
| $E_m$ | V/m | A calcular [2]; amplitude positiva |
| $t,z,k$ | s, m, m⁻¹ | Variáveis/parâmetro da fase, ✅ (4) |
| $\hat x,\hat y,\hat z$ | 1 | Versores do referencial (Y) |

**Substituição e cálculos:**

$$\begin{aligned}
\vec S &=\frac{1}{\mu_0}[E_m\operatorname{sen}(10^{14}t-kz)\hat x]\times[10^{-6}\operatorname{sen}(10^{14}t-kz)\hat y]\\
&=\frac{E_m(10^{-6}\,\mathrm T)}{\mu_0}\operatorname{sen}^2(10^{14}t-kz)(\hat x\times\hat y).
\end{aligned}$$

Pela regra da mão direita, num referencial direto:

$$\hat x\times\hat y=\hat z.$$

Logo:

$$\vec S=\frac{E_m(10^{-6}\,\mathrm T)}{\mu_0}\operatorname{sen}^2(10^{14}t-kz)\hat z.$$

O fator escalar é não negativo: $E_m$ e $\mu_0$ são positivos, e o quadrado do seno nunca é negativo. Nos instantes em que o seno é nulo, $\vec S=0$; isso não significa que a onda passe a propagar-se no sentido contrário. Quando os campos invertem simultaneamente o sentido, o produto vetorial mantém o sentido +z.

**Resultado [1] e resposta da alínea a):**

$$\boxed{\text{Direção: eixo z; sentido: positivo (+z).}}$$

A polarização é linear segundo x. A resposta fornecida não apresenta resultado para a alínea a); a nossa conclusão resulta diretamente do formulário e do referencial (Y).

**Próximo passo:** calcular a amplitude elétrica, que ainda não é conhecida.

## Alínea b) — Amplitude do campo elétrico

### 🟧 [2] Calcular $E_m$

**Fórmula original — F3, Formulário.pdf, p. 1:**

$$c=\frac{E_m}{B_m}$$

Justificação: ✅ (2), (3); (X). A expressão de B fornece a amplitude magnética, não o valor instantâneo.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $c$ | m/s | $3,0\times10^8$, formulário p. 2, (X) |
| $B_m$ | T | $10^{-6}$, ✅ (3) |
| $E_m$ | V/m | A calcular [2] |

**Isolar a incógnita e substituir:**

$$E_m=cB_m$$

$$E_m=(3,0\times10^8\,\mathrm{m/s})(10^{-6}\,\mathrm T)$$

**Cálculos:**

$$E_m=3,0\times10^{8-6}\,\mathrm{V/m}=3,0\times10^2\,\mathrm{V/m}$$

A unidade é coerente: $\mathrm T\cdot\mathrm{m/s}=\mathrm{V/m}$.

**Resultado [2] e resposta da alínea b):**

$$\boxed{E_m=300\,\mathrm{V/m}}$$

Coincide com o professor. É o máximo módulo do campo elétrico; o valor instantâneo varia sinusoidalmente entre −300 e +300 V/m na direção x.

**Próximo passo:** extrair a frequência a partir da frequência angular para obter o comprimento de onda.

## Alínea c) — Comprimento de onda e região espectral

### 🟧 [3] Calcular a frequência $f$

**Fórmula original — F4, Formulário.pdf, p. 1:**

$$\omega=2\pi f$$

Justificação: ✅ (4). Comparando a fase fornecida com F1, $\omega=10^{14}$ rad/s. Cada ciclo completo corresponde a $2\pi$ radianos.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $\omega$ | rad/s | $10^{14}$, ✅ (4) |
| $2\pi$ | rad | Constante geométrica de uma oscilação |
| $f$ | Hz | A calcular [3] |

**Substituição:**

$$f=\frac{\omega}{2\pi}=\frac{10^{14}\,\mathrm{rad/s}}{2\pi\,\mathrm{rad}}$$

**Cálculos e resultado [3]:**

$$\boxed{f=1,59154943091895\ldots\times10^{13}\,\mathrm{Hz}}$$

Manter o valor sem arredondamento nos cálculos seguintes. Esta é a quantidade de ciclos por segundo.

**Próximo passo:** aplicar a relação ondulatória usando [3].

### 🟧 [4] Calcular o comprimento de onda $\lambda$

**Fórmula original — F5, Formulário.pdf, p. 1:**

$$c=\lambda f$$

Justificação: ✅ (4), frequência [3] e pedido da alínea c). Hipótese (X).

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $c$ | m/s | $3,0\times10^8$, formulário p. 2, (X) |
| $f$ | Hz | $10^{14}/(2\pi)$, [3] |
| $\lambda$ | m | A calcular [4] |

**Isolar e substituir:**

$$\lambda=\frac{c}{f}=\frac{3,0\times10^8\,\mathrm{m/s}}{10^{14}/(2\pi)\,\mathrm{s^{-1}}}$$

**Cálculos:**

$$\lambda=3,0\times2\pi\times10^{8-14}\,\mathrm m=6\pi\times10^{-6}\,\mathrm m$$

**Resultado [4]:**

$$\boxed{\lambda=1,884955592153875\ldots\times10^{-5}\,\mathrm m}$$

A unidade é metro, pois $(\mathrm{m/s})/\mathrm{s^{-1}}=\mathrm m$.

**Próximo passo:** identificar a região do espectro através de [4].

### 🟧 [5] Identificar a região espectral

**Relação utilizada:** conversão de unidades (não é uma nova fórmula física), e leitura do espectro da sebenta Aulas_8_9.pdf, p. 2, diapositivo 5.

$$1\,\mu\mathrm m=10^{-6}\,\mathrm m$$

| Símbolo/grandeza | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\lambda$ | m | µm | $6\pi\times10^{-6}$ m, [4] |
| Fator de conversão | — | m/µm | $10^{-6}$, 1_aula inicial.pdf p. 10, diap. 19 |
| Zona espectral | — | — | A identificar [5] pelo diapositivo 5 |

**Substituição e cálculo:**

$$\lambda=\frac{6\pi\times10^{-6}\,\mathrm m}{10^{-6}\,\mathrm{m/\mu m}}=6\pi\,\mu\mathrm m\approx18,85\,\mu\mathrm m$$

O espectro da sebenta coloca o visível aproximadamente entre 400 e 700 nm. O comprimento obtido é muito superior a 700 nm (= 0,7 µm) e encontra-se na região IR indicada no gráfico, antes das micro-ondas.

**Resultado [5] e resposta da alínea c):**

$$\boxed{\lambda\approx1,88\times10^{-5}\,\mathrm m\quad\text{— infravermelho (IR)}}$$

O professor apresenta $1,89\times10^{-5}$ m, também infravermelho. Mantendo a precisão, o arredondamento a três algarismos significativos é 1,88; se se usar antecipadamente $f\approx1,59\times10^{13}$ Hz, então $\lambda\approx1,88679\times10^{-5}$ m, que arredonda a 1,89. A diferença é compatível com arredondamento intermédio; não é uma alteração da física. A dois algarismos significativos, ambos dão $1,9\times10^{-5}$ m.

**Próximo passo:** utilizar as amplitudes conhecidas para determinar a intensidade média.

## Alínea d) — Intensidade da onda eletromagnética

### 🟧 [6] Calcular $I$

**Fórmula original — F6, Formulário.pdf, p. 1:**

$$I=|\vec S|_{\mathrm{médio}}=\frac{1}{2\mu_0}E_mB_m$$

Justificação: ✅ (2), (3), (4), resultado [2]; hipóteses (X), (Z). O fator 1/2 já está no formulário e representa a média temporal dos campos harmónicos em fase; não devemos voltar a dividir por 2.

| Símbolo | Unidade escolhida | Valor e origem |
|---|---|---|
| $I$ | W/m² | A calcular [6] |
| $\vec S$ | W/m² | Vetor de Poynting, direção determinada em [1]; média dada pela fórmula |
| $E_m$ | V/m | 300, [2] |
| $B_m$ | T | $10^{-6}$, ✅ (3) |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2, (X) |
| $1/2$ | 1 | Fator da fórmula original |

**Substituição:**

$$I=\frac{(300\,\mathrm{V/m})(10^{-6}\,\mathrm T)}{2(4\pi\times10^{-7}\,\mathrm{N/A^2})}$$

**Cálculos:**

$$I=\frac{3\times10^{-4}}{8\pi\times10^{-7}}\,\mathrm{W/m^2}$$

$$I=\frac{3}{8\pi}\times10^3\,\mathrm{W/m^2}=119,3662073189\ldots\,\mathrm{W/m^2}$$

**Resultado [6] e resposta da alínea d):**

$$\boxed{I\approx1,2\times10^2\,\mathrm{W/m^2}=120\,\mathrm{W/m^2}}$$

Coincide com a resposta do professor a dois algarismos significativos. Esta grandeza representa a potência média que atravessa, perpendicularmente à propagação, cada unidade de área. Não é a potência total nem o máximo instantâneo.

## 6. Verificação e interpretação física

| Verificação | Resultado |
|---|---|
| Perpendicularidade | E oscila em x e B em y; ambos são perpendiculares à propagação z |
| Sentido | O produto vetorial dos campos em fase aponta para +z, salvo quando é nulo |
| Velocidade e amplitudes | $300/(10^{-6})=3,0\times10^8$ m/s, igual a c no formulário |
| Relação ondulatória | $\lambda f=(6\pi\times10^{-6})(10^{14}/(2\pi))=3,0\times10^8$ m/s |
| Espectro | 18,85 µm é infravermelho, conforme a figura da sebenta p. 2 |
| Intensidade | Positiva e obtida com o fator 1/2 apropriado à média de uma sinusoidal |

Verificação dimensional da intensidade: usando $\mathrm T=\mathrm{N/(A\,m)}$ e $\mu_0$ em N/A², as unidades de $E_mB_m/\mu_0$ são $(\mathrm{V/m})\mathrm{A/m}=\mathrm{W/m^2}$.

A expressão da fase também confirma o sentido: mantendo $10^{14}t-kz$ constante e com k positivo, aumentar t exige aumentar z. Logo a fase desloca-se no sentido +z. É uma verificação algébrica das equações dadas, não uma nova fórmula física.

No modelo real, se a onda estiver num meio material com velocidade ou permeabilidade diferentes das do vácuo, é necessário conhecer essas propriedades para calcular as amplitudes e a intensidade com rigor. O desenho não impõe escala comum aos dois campos.

### Comparação com o professor

| Alínea | Resultado calculado | Professor | Observação |
|---|---|---|---|
| a) | Eixo z, sentido +z | Não apresentado | Demonstrado por Poynting e confirmado pela fase |
| b) | 300 V/m | 300 V/m | Coincide |
| c) | $1,88495559\ldots\times10^{-5}$ m; IR | $1,89\times10^{-5}$ m; IR | Pequena diferença compatível com arredondamento de f |
| d) | 119,366… W/m² ≈ 120 W/m² | 120 W/m² | Coincide a dois algarismos significativos |

## 7. Resumo para o exame

| Pergunta | O que deve reconhecer |
|---|---|
| **Matéria?** | «onda polarizada», equações sinusoidais dos campos, «direção e sentido», «comprimento de onda» e «intensidade»: ondas eletromagnéticas |
| **Fórmulas?** | Poynting para o sentido; $c=E_m/B_m$ para a amplitude; $\omega=2\pi f$ para a frequência; $c=\lambda f$ para o comprimento de onda; $I=E_mB_m/(2\mu_0)$ para a intensidade média (todas na p. 1) |
| **Hipóteses?** | Vácuo/ar aproximado (X), referencial direto (Y), intensidade média (Z) |
| **Resposta a)?** | Eixo z, sentido positivo |
| **Resposta b)?** | $E_m=300$ V/m |
| **Resposta c)?** | $\lambda\approx1,88\times10^{-5}$ m = 18,85 µm; infravermelho |
| **Resposta d)?** | $I\approx120$ W/m² |
| **O que memorizar?** | Identificar $\omega$ como coeficiente de t; nunca confundir $\omega$ com f. Os versores dos campos indicam a oscilação; o produto vetorial dá a propagação. O fator 1/2 da intensidade já é a média temporal. Não arredondar a meio da cadeia. |

**Cadeia de resolução:** [1] sentido por Poynting → [2] amplitude elétrica → [3] frequência → [4] comprimento de onda → [5] região espectral → [6] intensidade média.

**Visualização no VS Code:** extrair o ZIP mantendo este Markdown e `Esquema_Exercicio_2.png` na mesma pasta; abrir o Markdown e premir `Ctrl + Shift + V`. A pré-visualização efetiva depende da configuração de suporte a matemática do VS Code. Os ficheiros e os delimitadores foram verificados, mas não a instalação local do editor.
