![alt text](image-43.png)
![alt text](image-42.png)

**Física Aplicada — Engenharia Informática | Resolução orientada para exame**

O desenho mostra uma secção da esfera centrada na fonte e, à direita, um exemplo de onda transversal ao longo de um raio. As cores distinguem a propagação, o campo elétrico e o campo magnético; as incógnitas estão assinaladas a laranja. A polarização e a fase ilustradas não são dados do enunciado. A escala do detalhe ondulatório não corresponde à escala da esfera.

## 1. Fundamentação exclusivamente a partir do enunciado

### 1.1 Enunciado

> P.4 - Uma fonte de luz, emite esfericamente ondas eletromagnéticas uniformes em todas as direções no ar. A fonte emite radiação eletromagnética com 75 W, com uma frequência de 1,60×10¹³ Hz e um comprimento de onda de 1,88×10⁻⁵ m.
>
> a) (9%) Calcule a intensidade da onda eletromagnética, para uma distância de 2,50 m da fonte de luz.
>
> b) (11%) Determine a magnitude dos campos elétrico e magnético para a distância de 2,5 m da fonte de luz.
>
> c) (10%) Escreva as expressões do campo elétrico e magnético em função do tempo (t) e distancia (x).

### 1.2 Interpretação literal

| Excerto literal do enunciado | Significado físico, símbolo e dados | Consequência para a escolha da fórmula |
|---|---|---|
| «emite esfericamente ondas eletromagnéticas uniformes em todas as direções» | ✅ (1) Emissão isotrópica; superfície esférica centrada na fonte | A área a uma distância fixa é a área de uma esfera. A potência distribui-se uniformemente por ela. |
| «no ar» | ✅ (2) Meio de propagação: ar. O formulário, p. 2, dá $n_{ar}=1$ | Permite usar a aproximação da propagação no vácuo do formulário. |
| «com 75 W» | ✅ (3) Potência irradiada $P=75\,\mathrm W$ | Potência por unidade de área permite determinar a intensidade média; não confundir W com W/m². |
| «frequência de 1,60×10¹³ Hz» | ✅ (4) $f=1{,}60\times10^{13}\,\mathrm{Hz}$ | Permite calcular a frequência angular e verificar a relação ondulatória. |
| «comprimento de onda de 1,88×10⁻⁵ m» | ✅ (5) $\lambda=1{,}88\times10^{-5}\,\mathrm m$ | Permite calcular o número de onda. Não é necessário calcular novamente o comprimento de onda. |
| «para uma distância de 2,50 m da fonte de luz» | ✅ (6) Raio de observação $r_0=2{,}50\,\mathrm m$ (em b), 2,5 m: mesmo valor) | Permite calcular a área da superfície esférica e as grandezas locais. |
| «Calcule a intensidade da onda eletromagnética» | 🟧 [2] $I_0$ a calcular | Usar potência dividida pela área, após calcular 🟧 [1] $A_0$. |
| «Determine a magnitude dos campos elétrico e magnético» | 🟧 [3] $E_{m0}$ e 🟧 [4] $B_{m0}$ a calcular | Relacionar intensidade média e amplitudes através do formulário; interpretar magnitude como amplitude no modelo harmónico. |
| «em função do tempo (t) e distancia (x)» | 🟧 [7] $\vec E(x,t)$ e 🟧 [8] $\vec B(x,t)$ a calcular; dependem de 🟧 [5] $\omega$ e 🟧 [6] $k$ | Usar as equações harmónicas do formulário; distinguir amplitudes locais das amplitudes variáveis de uma onda esférica. |

### 1.3 Conceitos novos e confirmação nas sebentas

| Documento | Página PDF / diapositivo | O que sustenta nesta resolução |
|---|---|---|
| Aulas_8_9.pdf | p. 3 / 9–10 | Onda harmónica, comprimento de onda, frequência, frequência angular e número de onda. |
| Aulas_8_9.pdf | p. 5 / 18 | Campos elétrico e magnético perpendiculares entre si e à direção de propagação, e em fase nas expressões da onda plana. |
| Aulas_8_9.pdf | p. 5 / 19 | Relações entre as amplitudes, velocidade, frequência e comprimento de onda. |
| Aulas_8_9.pdf | p. 5 / 20 | Vetor de Poynting e intensidade média em função das amplitudes. |
| Aulas_8_9.pdf | p. 6 / 21 | Intensidade de uma emissão esférica e área $4\pi r^2$. |
| Aulas_8_9.pdf | p. 6 / 24 | Polarização linear como direção de oscilação do campo elétrico. |
| Formulário.pdf | p. 1 | Todas as fórmulas físicas de cálculo usadas. |
| Formulário.pdf | p. 2 | $n_{ar}=1$; constantes $c$ e $\mu_0$. |

**Intensidade:** potência média que atravessa uma unidade de área perpendicular à propagação. **Amplitude:** módulo máximo do campo durante a oscilação, não o módulo instantâneo nem o valor eficaz. **Frequência angular:** ritmo de evolução da fase no tempo. **Número de onda:** ritmo de evolução da fase no espaço. O argumento de um seno deve ser adimensional (expresso em radianos).

## 2. Hipóteses implícitas e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Propagação sem absorção ou dispersão de potência entre a fonte e o ponto de observação; os 75 W são potência média irradiada. | Modelo elementar da emissão uniforme da sebenta, p. 6, diap. 21. O enunciado não quantifica perdas nem modulação de potência. | Usar a mesma potência média através de qualquer superfície esférica. |
| (Y) | Ar tratado como vácuo, com $v\approx c$ e permeabilidade $\mu\approx\mu_0$. | O formulário, p. 2, adota $n_{ar}=1$. | Aplicar as relações de amplitudes e intensidade do formulário. |
| (Z) | Onda harmónica transversal local, no campo de radiação, com campos em fase. | O enunciado dá uma frequência e um comprimento de onda, e solicita expressões dos campos. Modelo das aulas 8–9, p. 5. | Interpretar as magnitudes pedidas como amplitudes e usar as fórmulas harmónicas. |
| (W) | Escolher um raio de propagação como eixo $+x$ e, nesse raio, polarização linear segundo $y$, com campo magnético segundo $z$. Referencial cartesiano direto. | A emissão esférica não tem um eixo global único; a polarização não é indicada. Trata-se de uma escolha local exemplificativa, não de uma propriedade demonstrada da fonte. | Dar uma solução vetorial concreta para c). |
| (V) | Escolher fase inicial nula ($\varphi_0=0$) para a solução exemplar. | Não há informação de fase no enunciado; pode escolher-se uma referência temporal adequada. | Escrever as expressões harmónicas do formulário. Uma fase comum diferente também é admissível. |
| (U) | Na expressão com distância variável, estudar um raio no campo de radiação e usar a amplitude local correspondente a cada distância. | A potência é distribuída esfericamente (1). A 2,50 m, a distância é muito superior ao comprimento de onda. O tamanho da fonte não é fornecido. | Deduzir o fator $1/x$ sem tratar a onda esférica como uma onda plana global. |

**Factos:** emissão esférica uniforme, ar, potência, frequência, comprimento de onda e distância são dados. **Não determinados:** polarização real, fase absoluta, tamanho da fonte e eventuais perdas. Não se pode determinar um campo vetorial global único para todas as direções só com os dados disponíveis. A solução de c) é para um raio e um modelo harmónico escolhidos explicitamente.

## 3. Fórmulas originais do formulário, unidades SI e aplicação

Apenas as fórmulas físicas abaixo são usadas. A área esférica, as manipulações algébricas e as conversões são relações matemáticas, não novas leis físicas.

### F1 — Intensidade média da radiação

**Formulário.pdf, p. 1:**

$$I=\frac{P}{\text{área}}$$

Justificação: ✅ (1), (3), (6) e alínea a); hipótese (X). A sebenta, p. 6, diap. 21, identifica a área como $4\pi r^2$ para uma esfera.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$ | Intensidade média | W/m² |
| $P$ | Potência irradiada média | W |
| $A$ | Área atravessada pela potência | m² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_0$ | W/m² | W/m² | a calcular [2] |
| $P$ | W | W | 75; ✅ (3) |
| $A_0$ | m² | m² | a calcular [1], usando (1), (6) |

### F2 — Intensidade em função das amplitudes

**Formulário.pdf, p. 1:**

$$I=|\vec S|_{\text{médio}}=\frac{1}{2\mu_0}E_m B_m$$

Justificação: alínea b), emissão eletromagnética (1), meio (2), e intensidade obtida em [2]. Hipóteses (X), (Y), (Z). O fator 1/2 já corresponde à média de uma oscilação harmónica; não se deve dividir novamente por dois.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $I$, $|\vec S|_{\text{médio}}$ | Intensidade média, média do módulo do vetor de Poynting | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $E_m$ | Amplitude elétrica | V/m (ou N/C) |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $I_0=|\vec S|_{\text{médio}}$ no ponto Q | W/m² | W/m² | a calcular [2] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$; formulário p. 2 |
| $E_{m0}$ | V/m | V/m | a calcular [3] |
| $B_{m0}$ | T | T | a calcular [4]; eliminado algebricamente em [3] |

### F3 — Relação entre amplitudes

**Formulário.pdf, p. 1:**

$$c=\frac{E_m}{B_m}$$

Justificação: ✅ (2) e alínea b), hipóteses (Y), (Z). Permite combinar F2 e F3 em vez de tentar resolver uma equação com duas incógnitas.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade da luz no vácuo | m/s |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3{,}0\times10^8$; formulário p. 2 |
| $E_{m0}$ | V/m | V/m | a calcular [3] |
| $B_{m0}$ | T | T | a calcular [4] |

### F4 — Frequência angular

**Formulário.pdf, p. 1:**

$$\omega=2\pi f$$

Justificação: ✅ (4) e equações solicitadas em c). Hipótese (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\omega$ | Frequência angular | rad/s |
| $f$ | Frequência de oscilação | Hz |
| $2\pi$ | Fase correspondente a um ciclo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | a calcular [5] |
| $f$ | Hz | Hz | $1{,}60\times10^{13}$; ✅ (4) |
| $2\pi$ | rad | rad | constante matemática, um ciclo |

### F5 — Número de onda

**Formulário.pdf, p. 1:**

$$k=\frac{2\pi}{\lambda}$$

Justificação: ✅ (5) e equações solicitadas em c). Hipótese (Z).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $k$ | Número de onda | rad/m (equivale a m⁻¹) |
| $\lambda$ | Comprimento de onda | m |
| $2\pi$ | Fase correspondente a um ciclo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $k$ | rad/m | rad/m | a calcular [6] |
| $\lambda$ | m | m | $1{,}88\times10^{-5}$; ✅ (5) |
| $2\pi$ | rad | rad | constante matemática |

### F6 — Expressão harmónica do campo elétrico

**Formulário.pdf, p. 1:**

$$E=E_m\sin(\omega t-kx)$$

Justificação: c), frequência (4), comprimento de onda (5) e amplitude obtida em [3]. Hipóteses (Y), (Z), (W), (V); se $x$ variar significativamente, também (X), (U), e amplitude variável deduzida de F1–F3.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $E$ | Componente elétrica instantânea | V/m |
| $E_m$ | Amplitude elétrica | V/m |
| $\omega$ | Frequência angular | rad/s |
| $t$ | Tempo | s |
| $k$ | Número de onda | rad/m |
| $x$ | Distância ao longo do raio escolhido | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $E(x,t)$ | V/m | V/m | a determinar [7] |
| $E_m$ | V/m | V/m | a calcular [3] a 2,50 m; para distância variável, deduzir $E_m(x)$ em [7] |
| $\omega$ | rad/s | rad/s | a calcular [5] |
| $t$ | s | s | variável independente |
| $k$ | rad/m | rad/m | a calcular [6] |
| $x$ | m | m | variável independente; ponto de referência $r_0=2{,}50$ m (6) |

### F7 — Expressão harmónica do campo magnético

**Formulário.pdf, p. 1:**

$$B=B_m\sin(\omega t-kx)$$

Justificação: c), frequência (4), comprimento de onda (5) e amplitude obtida em [4]. Hipóteses (Y), (Z), (W), (V); para distância variável, (X), (U).

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $B$ | Componente magnética instantânea | T |
| $B_m$ | Amplitude magnética | T |
| $\omega$ | Frequência angular | rad/s |
| $t$ | Tempo | s |
| $k$ | Número de onda | rad/m |
| $x$ | Distância ao longo do raio escolhido | m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $B(x,t)$ | T | T | a determinar [8] |
| $B_m$ | T | T | a calcular [4] a 2,50 m; para distância variável, deduzir $B_m(x)$ em [8] |
| $\omega$ | rad/s | rad/s | a calcular [5] |
| $t$ | s | s | variável independente |
| $k$ | rad/m | rad/m | a calcular [6] |
| $x$ | m | m | variável independente; referência (6) |

### F8 — Verificação ondulatória

**Formulário.pdf, p. 1:**

$$c=\lambda f$$

Justificação: ✅ (2), (4), (5). Hipótese (Y). Usada para verificar a coerência dos dados, não para substituir silenciosamente o comprimento de onda dado.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $c$ | Velocidade de propagação no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $c$ | m/s | m/s | $3{,}0\times10^8$; formulário p. 2; verificar produto |
| $\lambda$ | m | m | $1{,}88\times10^{-5}$; ✅ (5) |
| $f$ | Hz | Hz | $1{,}60\times10^{13}$; ✅ (4) |

### F9 — Sentido da propagação (verificação)

**Formulário.pdf, p. 1:**

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

Justificação: ✅ (1) e expressões de c). Hipóteses (Y), (Z), (W). A onda transporta energia radialmente para fora da fonte.

| Símbolo | Significado físico | Unidade SI |
|---|---|---|
| $\vec S$ | Vetor de Poynting, fluxo de energia por área | W/m² |
| $\vec E$ | Campo elétrico instantâneo | V/m |
| $\vec B$ | Campo magnético instantâneo | T |
| $\mu_0$ | Permeabilidade do vácuo | N/A² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
|---|---|---|---|
| $\vec S$ | W/m² | W/m² | sentido a verificar após [8] |
| $\vec E$ | V/m | V/m | expressão a determinar [7] |
| $\vec B$ | T | T | expressão a determinar [8] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$; formulário p. 2 |

## 4. Ordem de cálculo das incógnitas

| Referência | Alínea | Grandeza | Estado inicial |
|---|---|---|---|
| 🟧 [1] | a) | Área esférica $A_0$ | a calcular |
| 🟧 [2] | a) | Intensidade $I_0$ | a calcular |
| 🟧 [3] | b) | Amplitude elétrica $E_{m0}$ | a calcular |
| 🟧 [4] | b) | Amplitude magnética $B_{m0}$ | a calcular |
| 🟧 [5] | c) | Frequência angular $\omega$ | a calcular |
| 🟧 [6] | c) | Número de onda $k$ | a calcular |
| 🟧 [7] | c) | Campo elétrico $\vec E(x,t)$ | a determinar |
| 🟧 [8] | c) | Campo magnético $\vec B(x,t)$ | a determinar |

## 5. Tabelas por objeto e região — preparação e conversões

### Fonte de luz

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Potência irradiada | $P$ | 75 W, ✅ (3) | Já em SI | 75 W |
| Distribuição | — | Esférica uniforme, ✅ (1) | Não aplicável | Isotrópica |
| Frequência | $f$ | $1{,}60\times10^{13}$ Hz, ✅ (4) | Já em SI | $1{,}60\times10^{13}$ Hz |
| Comprimento de onda | $\lambda$ | $1{,}88\times10^{-5}$ m, ✅ (5) | Já em SI | $1{,}88\times10^{-5}$ m |

### Ar — meio de propagação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Índice do ar | $n_{ar}$ | Meio: ✅ (2); valor no formulário p. 2 | Aproximação (Y) | 1 |
| Velocidade | $c$ | Formulário p. 2 | Já em SI | $3{,}0\times10^8$ m/s |
| Permeabilidade | $\mu_0$ | Formulário p. 2 | Já em SI | $4\pi\times10^{-7}$ N/A² |

### Superfície esférica e ponto Q de observação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Raio | $r_0$ | 2,50 m, ✅ (6) | Já em SI | 2,50 m |
| Área | $A_0$ | [1] | Geometria da esfera | a calcular |
| Intensidade média | $I_0$ | [2] | F1 | a calcular |
| Amplitude elétrica | $E_{m0}$ | [3] | F2 e F3 | a calcular |
| Amplitude magnética | $B_{m0}$ | [4] | F3 | a calcular |

### Onda ao longo do raio escolhido

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final |
|---|---|---|---|---|
| Frequência angular | $\omega$ | [5], (4) | F4 | a calcular |
| Número de onda | $k$ | [6], (5) | F5 | a calcular |
| Coordenada radial | $x$ | Variável de c), (W) | Em metros | variável, $x>0$ |
| Tempo | $t$ | Variável de c) | Em segundos | variável |
| Campo elétrico | $\vec E(x,t)$ | [7] | F6 e, se necessário, F1–F3 | a determinar |
| Campo magnético | $\vec B(x,t)$ | [8] | F7 e F3 | a determinar |

## 6. Resolução detalhada

### Alínea a) — Intensidade da onda a 2,50 m (9%)

#### 🟧 [1] Calcular a área da superfície esférica

**Objetivo:** determinar a área por onde se distribui a potência da fonte a 2,50 m. Não é a área de um disco nem a de um hemisfério, porque ✅ (1) indica todas as direções.

**Relação geométrica** (confirmada em Aulas_8_9.pdf, p. 6, diap. 21):

$$A_0=4\pi r_0^2$$

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $A_0$ | m² | m² | a calcular [1] |
| $r_0$ | m | m | 2,50, ✅ (6) |
| $4\pi$ | 1 | 1 | constante geométrica |

**Substituição e cálculo:**

$$A_0=4\pi(2{,}50\,\mathrm m)^2=4\pi\times6{,}25\,\mathrm{m^2}$$

$$\boxed{A_0=25\pi\,\mathrm{m^2}\approx78{,}53981634\,\mathrm{m^2}}\quad[1]$$

**Ligação:** já podemos distribuir a potência por esta área.

#### 🟧 [2] Calcular a intensidade média

**Fórmula original (F1), formulário p. 1:**

$$I=\frac{P}{\text{área}}$$

Justificação: ✅ (1), (3), (6), hipótese (X).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $I_0$ | W/m² | W/m² | a calcular [2] |
| $P$ | W | W | 75, ✅ (3) |
| $A_0$ | m² | m² | $25\pi$, [1] |

**Substituição e cálculo:**

$$I_0=\frac{75\,\mathrm W}{25\pi\,\mathrm{m^2}}=0{,}9549296586\ldots\,\mathrm{W/m^2}$$

**Resposta da alínea a):**

$$\boxed{I_0\approx0{,}955\,\mathrm{W/m^2}}\quad[2]$$

A dois algarismos significativos: $0{,}95\,\mathrm{W/m^2}$. Não foi fornecida resposta oficial. O valor não arredondado é conservado nas contas seguintes.

**Ligação:** a intensidade média permite relacionar as amplitudes dos dois campos.

### Alínea b) — Magnitudes dos campos a 2,50 m (11%)

#### 🟧 [3] Calcular a amplitude do campo elétrico

**Fórmulas originais (F2, F3), formulário p. 1:**

$$I=\frac{E_mB_m}{2\mu_0}\qquad c=\frac{E_m}{B_m}$$

Justificação: onda eletromagnética no ar ✅ (1), (2), resultado [2], hipóteses (X), (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $E_{m0}$ | V/m | V/m | a calcular [3] |
| $B_{m0}$ | T | T | a calcular [4]; será eliminado por substituição |
| $I_0$ | W/m² | W/m² | $75/(25\pi)$, [2] |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, formulário p. 2 |
| $c$ | m/s | m/s | $3{,}0\times10^8$, formulário p. 2 |

**Dedução antes da substituição numérica:**

Da relação entre amplitudes:

$$cB_{m0}=E_{m0}\quad\Longrightarrow\quad B_{m0}=\frac{E_{m0}}{c}$$

Substituímos na equação da intensidade:

$$I_0=\frac{E_{m0}(E_{m0}/c)}{2\mu_0}=\frac{E_{m0}^2}{2\mu_0c}$$

$$E_{m0}^2=2\mu_0cI_0\quad\Longrightarrow\quad E_{m0}=\sqrt{2\mu_0cI_0}$$

Escolhemos a raiz positiva porque a amplitude é um módulo máximo não negativo.

**Substituição e cálculo:**

$$E_{m0}=\sqrt{2(4\pi\times10^{-7}\,\mathrm{N/A^2})(3{,}0\times10^8\,\mathrm{m/s})\left(\frac{75}{25\pi}\,\mathrm{W/m^2}\right)}$$

Cancelando o fator $\pi$ e reunindo as potências de dez:

$$E_{m0}^2=\frac{2\times4\times3{,}0\times75}{25}\times10^{-7+8}\,\mathrm{(V/m)^2}$$

$$E_{m0}^2=720\,\mathrm{(V/m)^2}$$

$$\boxed{E_{m0}=26{,}83281573\ldots\,\mathrm{V/m}\approx26{,}8\,\mathrm{V/m}}\quad[3]$$

**Ligação:** já temos uma das amplitudes; F3 fornece a outra.

#### 🟧 [4] Calcular a amplitude do campo magnético

**Fórmula original (F3), formulário p. 1:**

$$c=\frac{E_m}{B_m}$$

Justificação: ✅ (2), resultado [3], hipóteses (Y), (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $B_{m0}$ | T | T | a calcular [4] |
| $E_{m0}$ | V/m | V/m | $26{,}83281573\ldots$, [3] |
| $c$ | m/s | m/s | $3{,}0\times10^8$, formulário p. 2 |

**Isolar, substituir e calcular:**

$$B_{m0}=\frac{E_{m0}}{c}=\frac{26{,}83281573\ldots\,\mathrm{V/m}}{3{,}0\times10^8\,\mathrm{m/s}}$$

$$\boxed{B_{m0}=8{,}944271910\ldots\times10^{-8}\,\mathrm T\approx8{,}94\times10^{-8}\,\mathrm T}\quad[4]$$

**Resposta da alínea b):**

$$\boxed{E_{m0}\approx26{,}8\,\mathrm{V/m};\qquad B_{m0}\approx8{,}94\times10^{-8}\,\mathrm T}$$

A dois algarismos significativos: $27\,\mathrm{V/m}$ e $8{,}9\times10^{-8}\,\mathrm T$. Não foi fornecida resposta oficial. Os resultados não são valores eficazes: são amplitudes.

**Ligação:** na alínea c) precisamos ainda de determinar os coeficientes de fase.

### Alínea c) — Expressões dos campos em função de t e x (10%)

#### 🟧 [5] Calcular a frequência angular

**Fórmula original (F4), formulário p. 1:**

$$\omega=2\pi f$$

Justificação: frequência dada ✅ (4), hipótese (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\omega$ | rad/s | rad/s | a calcular [5] |
| $f$ | Hz | Hz | $1{,}60\times10^{13}$, ✅ (4) |
| $2\pi$ | rad | rad | constante matemática |

**Substituição e cálculo:**

$$\omega=2\pi(1{,}60\times10^{13}\,\mathrm{s^{-1}})=3{,}20\pi\times10^{13}\,\mathrm{rad/s}$$

$$\boxed{\omega=1{,}005309649\ldots\times10^{14}\,\mathrm{rad/s}}\quad[5]$$

**Ligação:** a frequência angular multiplica o tempo na fase.

#### 🟧 [6] Calcular o número de onda

**Fórmula original (F5), formulário p. 1:**

$$k=\frac{2\pi}{\lambda}$$

Justificação: comprimento de onda dado ✅ (5), hipótese (Z).

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $k$ | rad/m | rad/m | a calcular [6] |
| $\lambda$ | m | m | $1{,}88\times10^{-5}$, ✅ (5) |
| $2\pi$ | rad | rad | constante matemática |

**Substituição e cálculo:**

$$k=\frac{2\pi}{1{,}88\times10^{-5}\,\mathrm m}=\frac{2\pi}{1{,}88}\times10^5\,\mathrm{rad/m}$$

$$\boxed{k=3{,}342119844\ldots\times10^5\,\mathrm{rad/m}}\quad[6]$$

Usamos o comprimento de onda diretamente fornecido, não o recalculamos. A verificação da pequena discrepância com $c=\lambda f$ está na secção 7.

**Ligação:** já temos as amplitudes e os dois coeficientes da fase necessários para as equações dos campos.

#### 🟧 [7] Escrever a expressão do campo elétrico

**Fórmulas originais (F6, F1, F2 e F3), formulário p. 1:**

$$E=E_m\sin(\omega t-kx)$$

$$I=\frac{P}{\text{área}},\qquad I=\frac{E_mB_m}{2\mu_0},\qquad c=\frac{E_m}{B_m}$$

Justificação: alínea c), ✅ (1)–(6), resultados [1]–[6]. Hipóteses (X), (Y), (Z), (W), (V), (U). Escolhe-se $+x$ para fora da fonte e $\hat y$ como direção de polarização elétrica. Esta orientação não é uma informação do enunciado.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec E(x,t)$ | V/m | V/m | a determinar [7] |
| $E_{m0}$ | V/m | V/m | $26{,}83281573\ldots$, [3] |
| $E_m(x)$ | V/m | V/m | amplitude a distância variável; a deduzir neste passo |
| $B_m(x)$ | T | T | eliminado por F3; determinado em [8] |
| $\omega$ | rad/s | rad/s | $3{,}20\pi\times10^{13}$, [5] |
| $k$ | rad/m | rad/m | $2\pi/(1{,}88\times10^{-5})$, [6] |
| $t$ | s | s | variável independente |
| $x$ | m | m | variável radial, $x>0$ |
| $r_0$ | m | m | 2,50, ✅ (6) |
| $I_0$ | W/m² | W/m² | $75/(25\pi)$, [2] |
| $I(x)$ | W/m² | W/m² | a deduzir neste passo |
| $A(x)$ | m² | m² | $4\pi x^2$ por geometria |
| $P$ | W | W | 75, ✅ (3) |
| $\mu_0$ | N/A² | N/A² | $4\pi\times10^{-7}$, formulário p. 2 |
| $c$ | m/s | m/s | $3{,}0\times10^8$, formulário p. 2 |
| $\hat y$ | 1 | 1 | vetor unitário, escolha (W) |

**Parte A — expressão harmónica local (amplitude avaliada a 2,50 m).**

Substituindo [3], [5] e [6] em F6, obtemos a representação de onda plana local usada nas aulas:

$$\boxed{\vec E_{\text{local}}(x,t)\approx26{,}8\sin\left[(1{,}0053\times10^{14})t-(3{,}3421\times10^5)x\right]\hat y\ \mathrm{V/m}}$$

Os valores numéricos de $t$ e $x$ devem ser introduzidos em s e m, respetivamente. Os coeficientes têm unidades rad/s e rad/m. No ponto fixo a 2,50 m coloca-se $x=2{,}50$ m. Esta é uma boa aproximação numa pequena vizinhança de Q, mas a amplitude constante não descreve corretamente uma onda esférica a distâncias muito diferentes.

**Parte B — expressão para distância radial variável.**

A partir de F1, usando a área geométrica esférica:

$$I(x)=\frac{P}{4\pi x^2},\qquad I_0=\frac{P}{4\pi r_0^2}$$

Dividindo as duas igualdades, a potência cancela-se, assim como $4\pi$:

$$\frac{I(x)}{I_0}=\frac{r_0^2}{x^2}$$

Da dedução de F2 e F3 em [3]:

$$E_m(x)=\sqrt{2\mu_0cI(x)},\qquad E_{m0}=\sqrt{2\mu_0cI_0}$$

Dividindo, as constantes $2\mu_0c$ cancelam-se:

$$\frac{E_m(x)}{E_{m0}}=\sqrt{\frac{I(x)}{I_0}}=\frac{r_0}{x},\qquad x>0$$

Portanto, a amplitude diminui inversamente com a distância, resultado deduzido exclusivamente das fórmulas do formulário e da geometria.

$$E_m(x)=E_{m0}\frac{r_0}{x}=(26{,}83281573\ldots\,\mathrm{V/m})\frac{2{,}50\,\mathrm m}{x}$$

**Resultado [7] — campo elétrico radialmente variável (ao longo do raio escolhido):**

$$\boxed{\vec E(x,t)\approx\frac{67{,}08}{x}\sin\left[(1{,}0053\times10^{14})t-(3{,}3421\times10^5)x\right]\hat y\ \mathrm{V/m}}\quad[7]$$

Nesta escrita compacta, $x$ é o valor numérico da distância em metros; o numerador corresponde a $E_{m0}r_0\approx67{,}08\,\mathrm V$. Esta expressão não é válida na própria fonte, nem estabelece a polarização de todos os raios da esfera. A fase inicial foi escolhida nula; uma fase comum adicional $\varphi_0$ seria igualmente possível.

**Ligação:** o campo magnético deve manter a relação com o campo elétrico e a mesma fase.

#### 🟧 [8] Escrever a expressão do campo magnético

**Fórmulas originais (F7, F3), formulário p. 1:**

$$B=B_m\sin(\omega t-kx)\qquad c=\frac{E_m}{B_m}$$

Justificação: alínea c), ✅ (2), (4), (5), (6), resultados [4], [5], [6], [7]; hipóteses (Y), (Z), (W), (V), (U). A direção magnética é $\hat z$ para garantir que $\hat y\times\hat z=\hat x$.

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem |
|---|---|---|---|
| $\vec B(x,t)$ | T | T | a determinar [8] |
| $B_{m0}$ | T | T | $8{,}944271910\ldots\times10^{-8}$, [4] |
| $B_m(x)$ | T | T | amplitude a distância variável; a deduzir |
| $E_m(x)$ | V/m | V/m | $E_{m0}r_0/x$, [7] |
| $c$ | m/s | m/s | $3{,}0\times10^8$, formulário p. 2 |
| $r_0$ | m | m | 2,50, ✅ (6) |
| $\omega$ | rad/s | rad/s | $3{,}20\pi\times10^{13}$, [5] |
| $k$ | rad/m | rad/m | $2\pi/(1{,}88\times10^{-5})$, [6] |
| $t$ | s | s | variável independente |
| $x$ | m | m | variável radial, $x>0$ |
| $\hat z$ | 1 | 1 | vetor unitário, escolha (W) |

**Parte A — expressão harmónica local:**

$$\boxed{\vec B_{\text{local}}(x,t)\approx8{,}94\times10^{-8}\sin\left[(1{,}0053\times10^{14})t-(3{,}3421\times10^5)x\right]\hat z\ \mathrm T}$$

**Parte B — expressão para distância radial variável:**

Isolando $B_m(x)$ em F3 e substituindo [7]:

$$B_m(x)=\frac{E_m(x)}{c}=\frac{E_{m0}}{c}\frac{r_0}{x}=B_{m0}\frac{r_0}{x}$$

$$B_m(x)=(8{,}944271910\ldots\times10^{-8}\,\mathrm T)\frac{2{,}50\,\mathrm m}{x}$$

**Resultado [8]:**

$$\boxed{\vec B(x,t)\approx\frac{2{,}236\times10^{-7}}{x}\sin\left[(1{,}0053\times10^{14})t-(3{,}3421\times10^5)x\right]\hat z\ \mathrm T}\quad[8]$$

O numerador tem unidade T·m; nesta escrita, $x$ é o valor numérico da distância em m. O campo magnético oscila em fase com o elétrico: ambos mudam de sentido simultaneamente.

**Resposta da alínea c):** a solução harmónica local com as amplitudes calculadas em b), tal como nas equações do formulário, é

$$\begin{aligned}
\vec E_{\text{local}}(x,t)&\approx26{,}8\sin(\omega t-kx)\hat y\ \mathrm{V/m},\\
\vec B_{\text{local}}(x,t)&\approx8{,}94\times10^{-8}\sin(\omega t-kx)\hat z\ \mathrm T,
\end{aligned}$$

com $\omega=3{,}20\pi\times10^{13}\,\mathrm{rad/s}$ e $k=2\pi/(1{,}88\times10^{-5})\,\mathrm{rad/m}$. Para descrever a variação da distância à fonte, multiplicam-se as duas amplitudes locais por $r_0/x$, como demonstrado em [7] e [8]. Não há solução oficial fornecida para distinguir a interpretação esperada em exame. A expressão esférica deduzida é mais abrangente e reduz-se à local em $x=r_0$.

## 7. Verificação e interpretação física

### 7.1 Coerência entre frequência, comprimento de onda e velocidade

**Fórmula original (F8), formulário p. 1:** $c=\lambda f$.

| Símbolo | SI | Valor usado e origem |
|---|---|---|
| $\lambda$ | m | $1{,}88\times10^{-5}$, ✅ (5) |
| $f$ | Hz | $1{,}60\times10^{13}$, ✅ (4) |
| $c$ | m/s | $3{,}0\times10^8$ do formulário, para comparação |

$$\lambda f=(1{,}88\times10^{-5}\,\mathrm m)(1{,}60\times10^{13}\,\mathrm{s^{-1}})=3{,}008\times10^8\,\mathrm{m/s}$$

A diferença relativa ao valor do formulário é cerca de 0,267%. É compatível com a precisão limitada dos dados. Por exemplo, usando $c$ e $f$ obtém-se $\lambda=c/f=1{,}875\times10^{-5}\,\mathrm m$, que arredonda para $1{,}88\times10^{-5}\,\mathrm m$. Se se impuser a igualdade exata com $c=3{,}0\times10^8$, o número de onda seria $k\approx3{,}35103\times10^5\,\mathrm{rad/m}$. Na resolução principal foi usado o $\lambda$ dado, sem o substituir silenciosamente. As equações numéricas são, portanto, aproximações com a precisão dos dados.

### 7.2 Coerência das amplitudes e conservação da potência

**Fórmulas originais (F1, F2, F3), formulário p. 1:**

$$I=\frac{P}{A},\qquad I=\frac{E_mB_m}{2\mu_0},\qquad c=\frac{E_m}{B_m}$$

| Símbolo | SI | Valor usado e origem |
|---|---|---|
| $A_0$ | m² | $25\pi$, [1] |
| $P$ | W | 75, ✅ (3) |
| $I_0$ | W/m² | $75/(25\pi)$, [2] |
| $E_{m0}$ | V/m | $26{,}83281573\ldots$, [3] |
| $B_{m0}$ | T | $8{,}944271910\ldots\times10^{-8}$, [4] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2 |
| $c$ | m/s | $3{,}0\times10^8$, formulário p. 2 |

$$I_0 A_0=\frac{75}{25\pi}\,\mathrm{W/m^2}\times25\pi\,\mathrm{m^2}=75\,\mathrm W$$

$$\frac{E_{m0}}{B_{m0}}=\frac{26{,}83281573\ldots}{8{,}944271910\ldots\times10^{-8}}\,\mathrm{m/s}=3{,}0\times10^8\,\mathrm{m/s}$$

$$\frac{E_{m0}B_{m0}}{2\mu_0}\approx0{,}95492966\,\mathrm{W/m^2}$$

As três relações estão satisfeitas. A 2,50 m, o fator $r_0/x=1$, pelo que as expressões esféricas reproduzem as amplitudes de b). Ao duplicar a distância, a intensidade fica reduzida a um quarto e as amplitudes a metade, por [7]–[8].

### 7.3 Sentido de propagação e sinais

**Fórmula original (F9), formulário p. 1:**

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

| Símbolo | SI | Valor usado e origem |
|---|---|---|
| $\vec S$ | W/m² | sentido a verificar |
| $\vec E$ | V/m | $E_m(x)\sin(\omega t-kx)\hat y$, [7] |
| $\vec B$ | T | $B_m(x)\sin(\omega t-kx)\hat z$, [8] |
| $\mu_0$ | N/A² | $4\pi\times10^{-7}$, formulário p. 2 |

$$\vec S=\frac{E_m(x)B_m(x)}{\mu_0}\sin^2(\omega t-kx)(\hat y\times\hat z)$$

Como $\hat y\times\hat z=\hat x$ e $\sin^2$ nunca é negativo, o transporte de energia ocorre no sentido radial positivo, como no desenho, exceto nos instantes em que os campos são nulos. As expressões de fase também mostram que uma fase fixa se desloca para valores crescentes de $x$. Os campos não apontam permanentemente para $+y$ e $+z$; os seus sentidos alternam em fase.

### 7.4 Unidades e precisão

- $P/A$: W/m².
- $2\mu_0cI$: $(\mathrm{V/m})^2$, pois N·m = J, W = J/s e V = W/A. A raiz tem unidade V/m.
- $E_m/c$: V·s/m² = T.
- $\omega t$ e $kx$: radianos, de dimensão 1.
- $r_0/x$: adimensional, não altera a unidade dos campos.
- Foram exibidos três algarismos significativos nos resultados para facilitar a verificação. O dado de potência tem dois algarismos significativos; a distância em a) tem três e em b) tem dois. A resposta com dois é igualmente adequada. Não se arredondaram os valores intermédios utilizados.

## 8. Resumo para o exame

| Pergunta | Resposta |
|---|---|
| Matéria? | «ondas eletromagnéticas», «esfericamente», «intensidade», «campos elétrico e magnético», «tempo e distancia». |
| Fórmulas? | $I=P/A$ para intensidade; $I=E_mB_m/(2\mu_0)$ e $c=E_m/B_m$ para amplitudes; $\omega=2\pi f$ e $k=2\pi/\lambda$ para os coeficientes da fase; equações harmónicas do formulário p. 1. |
| Hipóteses? | Sem perdas; ar aproximado ao vácuo; onda harmónica local; polarização e fase escolhidas; amplitude radial variável quando se descreve a onda esférica. |
| a) — 9% | $I_0\approx0{,}955\,\mathrm{W/m^2}$ |
| b) — 11% | $E_{m0}\approx26{,}8\,\mathrm{V/m}$; $B_{m0}\approx8{,}94\times10^{-8}\,\mathrm T$ |
| c) — 10% | $\omega\approx1{,}0053\times10^{14}\,\mathrm{rad/s}$; $k\approx3{,}3421\times10^5\,\mathrm{rad/m}$. Equações harmónicas em [7] e [8]; para distância variável, fator $r_0/x$. |

**O que memorizar?** Identificar se a emissão é uniforme; calcular a área antes da intensidade; não confundir amplitude com valor instantâneo ou eficaz; usar $\omega$ e $k$ na fase; distinguir direção de polarização de direção de propagação; numa onda esférica sem perdas, a amplitude não é globalmente constante. As direções e a fase não fornecidas devem ser identificadas como escolhas.

**Fontes utilizadas:** Formulário.pdf (2024/2025), pp. 1–2; Aulas_8_9.pdf (2024/2025), pp. 3, 5 e 6, diapositivos indicados na secção 1.3. Não foi fornecida resolução oficial da Época Especial 2026, pelo que a verificação foi independente.

## 9. Utilização no VS Code

Extrair o ZIP mantendo os dois ficheiros na mesma pasta. Abrir este Markdown e premir `Ctrl + Shift + V`. As expressões usam delimitadores `$...$` e `$$...$$` e a imagem usa caminho relativo. O PNG, a referência e o ZIP foram verificados; a pré-visualização na instalação do utilizador do VS Code não foi executada.
