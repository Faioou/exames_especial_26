![alt text](image-53.png)
![alt text](image-52.png)

## 1. Fundamentação a partir do enunciado

**Matéria:** ondas eletromagnéticas, intensidade média, potência, refração.

O enunciado fornece as componentes magnéticas no ar:

$$B_x=B_y=0,\qquad B_z=25\sin\left[\frac{12}{5}\pi10^{10}t-80\pi x\right]\ \mathrm{mT}.$$

| Excerto literal | Significado físico, símbolo e dados | Consequência para a fórmula |
|---|---|---|
| «propaga-se no ar» | ✅ (1) meio: ar, $n_1=1$ pelo formulário p. 2 | Usar $c$ no ar e nas relações de amplitudes |
| «$B_x=0, B_y=0$» | ✅ (2) componentes nulas, em mT | Transversalidade e Poynting: direção de E |
| «$B_z=25$ sen [...] mT» | ✅ (3) $B_m=25$ mT | Converter mili para SI; relação das amplitudes |
| «$(12/5)\pi\times10^{10}t$» | ✅ (4) $\omega=(12/5)\pi10^{10}$ rad/s, por comparação | Frequência angular para calcular $f$ |
| «$-80\pi x$» | ✅ (5) $k=80\pi$ rad/m, por comparação | Número de onda para calcular $\lambda$; fase para sentido |
| «comprimento de onda e a frequência» | a) $\lambda,f$: a calcular | $k$ e $\omega$ fornecidos |
| «componentes do campo elétrico» | b) $E_x,E_y,E_z$: a calcular | Relação entre amplitudes, orientação e fase |
| «potência do feixe a 2,5 m de distância da fonte» | ✅ (6) $r_0=2,5$ m; $P$: a calcular | Intensidade por área; distância não determina área |
| «ângulo de 45° com a superfície» | ✅ (7) $a=45^\circ$ com a superfície | Converter para ângulo à normal |
| «ângulo de 65°, com a superfície» | ✅ (8) $b=65^\circ$ com a superfície | Converter para ângulo refratado à normal |
| «Com que velocidade se desloca o feixe na solução aquosa?» | c) $v_2$: a calcular | Snell e índice de refração |

A amplitude é o valor máximo do módulo do campo; o campo instantâneo varia. A frequência angular mede a variação temporal da fase, e o número de onda a variação espacial. A normal é perpendicular à superfície. A lei de Snell utiliza ângulos à normal.

## 2. Hipóteses e limitações

| Referência | Hipótese | Porque é razoável | Para que é necessária |
|---|---|---|---|
| (X) | Onda harmónica transversal local no ar, referencial cartesiano direto | Uma única fase e uma componente magnética | Determinar E e orientação; usar a aproximação $n_{ar}=1$ do formulário |
| (Y) | A amplitude dada representa o campo no ponto de observação a 2,5 m | Única amplitude indicada | Determinar a intensidade local |
| (Z) | Emissão esférica uniforme e sem perdas, apenas cenário condicional | Modelo da sebenta, não dado do exercício | Obter potência total com área esférica |
| (W) | Interface plana estacionária; meios homogéneos, isotrópicos e transparentes | Ângulos e velocidade bem definidos | Snell e índice |

**Limitação:** o enunciado não diz que a fonte irradia igualmente em todas as direções. Um feixe dirigido pode ter área transversal desconhecida. Além disso, a amplitude constante da equação descreve uma onda plana ou local; não uma onda esférica global. A solução esférica só se aplica se a amplitude for interpretada localmente, a 2,5 m. Não foi fornecida resolução oficial.

### Confirmação nas sebentas

| Documento | Página PDF / diapositivo | Conceito |
|---|---|---|
| Aulas_8_9.pdf | 3 / 9–10 | Onda harmónica, frequência, comprimento de onda |
| Aulas_8_9.pdf | 5 / 18–19 | Campos transversais em fase, equações E e B |
| Aulas_8_9.pdf | 5 / 20 | Poynting, intensidade média |
| Aulas_8_9.pdf | 6 / 21 | Intensidade para emissão esférica uniforme |
| Aulas_8_9.pdf | 6 / 23 | Exemplo de dependência angular de radiação |
| Aulas_8_9.pdf | 8 / 29–32 | Lei de Snell, ângulos à normal, índice e velocidade |
| 1_aula inicial.pdf | 10 / 19 | Prefixos mili, centi, giga |

## 3. Fórmulas originais do formulário e unidades SI

Todas as leis físicas a seguir constam do Formulário.pdf. As restantes relações são deduções algébricas, geométricas ou conversões. Os ângulos têm unidade SI radiano; usaremos graus na trigonometria (calculadora DEG) e radianos na fase harmónica.


### F1 — Equações harmónicas (p. 1)

$$E=E_m\sin(\omega t-kx),\quad B=B_m\sin(\omega t-kx)$$

**Justificação:** ✅ (2)–(5), (X): comparar com o enunciado e escrever E.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $E,B$ | Campos instantâneos | V/m, T |
| $E_m,B_m$ | Amplitudes | V/m, T |
| $\omega$ | Frequência angular | rad/s |
| $k$ | Número de onda | rad/m |
| $t,x$ | Tempo e posição | s, m |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $E,B$ | V/m, T | V/m, T | E a calcular [6]; B dado |
| $E_m,B_m$ | V/m, T | V/m, mT → T | E a calcular [5]; 25 mT ✅ (3) |
| $\omega$ | rad/s | rad/s | $(12/5)\pi10^{10}$ ✅ (4) |
| $k$ | rad/m | rad/m | $80\pi$ ✅ (5) |
| $t,x$ | s, m | s, m | variáveis |


### F2 — Número de onda (p. 1)

$$k=\frac{2\pi}{\lambda}$$

**Justificação:** ✅ (5), (X): coeficiente espacial conhecido.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $k$ | Número de onda | rad/m |
| $\lambda$ | Comprimento de onda | m |
| $2\pi$ | Ângulo de um ciclo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $k$ | rad/m | rad/m | $80\pi$ ✅ (5) |
| $\lambda$ | m | m | a calcular [1] |
| $2\pi$ | rad | rad | constante matemática |


### F3 — Frequência angular (p. 1)

$$\omega=2\pi f$$

**Justificação:** ✅ (4), (X): coeficiente temporal conhecido.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\omega$ | Frequência angular | rad/s |
| $f$ | Frequência | Hz |
| $2\pi$ | Ângulo de um ciclo | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\omega$ | rad/s | rad/s | $(12/5)\pi10^{10}$ ✅ (4) |
| $f$ | Hz | Hz | a calcular [2] |
| $2\pi$ | rad | rad | constante matemática |


### F4 — Relação ondulatória (p. 1)

$$c=\lambda f$$

**Justificação:** ✅ (1), (4), (5), (X): verificar coerência da onda no ar.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $c$ | Velocidade no vácuo | m/s |
| $\lambda$ | Comprimento de onda | m |
| $f$ | Frequência | Hz |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $c$ | m/s | m/s | $3,0\times10^8$, formulário p. 2 |
| $\lambda$ | m | m | a calcular [1] |
| $f$ | Hz | Hz | a calcular [2] |


### F5 — Vetor de Poynting (p. 1)

$$\vec S=\frac{1}{\mu_0}\vec E\times\vec B$$

**Justificação:** ✅ (1), (2), (5), (X): sentido de transporte de energia.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $\vec S$ | Fluxo instantâneo de energia | W/m² |
| $\mu_0$ | Permeabilidade magnética do vácuo | N/A² |
| $\vec E$ | Campo elétrico | V/m |
| $\vec B$ | Campo magnético | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\vec S$ | W/m² | W/m² | direção a calcular [4]; módulo não necessário |
| $\mu_0$ | N/A² | N/A² | $4\pi10^{-7}$ formulário p. 2 |
| $\vec E$ | V/m | V/m | a calcular [6] |
| $\vec B$ | T | T | direção z ✅ (2), (3); conversão [3] |


### F6 — Amplitudes (p. 1)

$$c=\frac{E_m}{B_m}$$

**Justificação:** ✅ (1), (3), (X): E é pedido e B é conhecido.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $c$ | Velocidade no vácuo | m/s |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $c$ | m/s | m/s | $3,0\times10^8$ formulário p. 2 |
| $E_m$ | V/m | V/m | a calcular [5] |
| $B_m$ | T | mT → T | 25 mT ✅ (3); [3] |


### F7 — Intensidade média (p. 1)

$$I=|\vec S|_{\mathrm{médio}}=\frac{E_mB_m}{2\mu_0}$$

**Justificação:** ✅ (1), (3), (6), (X), (Y): onda harmónica; intensidade local.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $I$ | Intensidade média | W/m² |
| $\vec S$ | Vetor de Poynting | W/m² |
| $E_m$ | Amplitude elétrica | V/m |
| $B_m$ | Amplitude magnética | T |
| $\mu_0$ | Permeabilidade do vácuo | N/A² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $I$ | W/m² | W/m² | a calcular [7] |
| $\vec S$ | W/m² | W/m² | média I; não calcular cada instante |
| $E_m$ | V/m | V/m | a calcular [5] |
| $B_m$ | T | T | a converter [3] |
| $\mu_0$ | N/A² | N/A² | $4\pi10^{-7}$ formulário p. 2 |


### F8 — Potência por área (p. 1)

$$I=\frac{P}{\text{área}}$$

**Justificação:** ✅ (6), (Y), (Z): intensidade uniforme na área escolhida.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $I$ | Intensidade média | W/m² |
| $P$ | Potência média | W |
| $A$ | Área atravessada | m² |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $I$ | W/m² | W/m² | a calcular [7] |
| $P$ | W | W | a calcular condicionalmente [9] |
| $A$ | m² | m² | indeterminada; cenário esférico [8] |


### F9 — Lei de Snell (p. 2)

$$n_1\sin\theta_{\mathrm{incidente}}=n_2\sin\theta_{\mathrm{refratado}}$$

**Justificação:** ✅ (1), (7), (8), (W): refração numa interface.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $n_1,n_2$ | Índices de refração | 1 |
| $\theta_i,\theta_r$ | Ângulos à normal | rad |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $n_1,n_2$ | 1 | 1 | ar: 1; solução: desconhecido, eliminado por F10 |
| $\theta_i,\theta_r$ | rad | ° | a calcular [10], [11] a partir de ✅ (7), (8) |


### F10 — Índice de refração (p. 2)

$$n=\frac{c}{v}$$

**Justificação:** ✅ (1), (7), (8), (W): ligar índices e velocidades.

| Símbolo | Significado físico | Unidade SI |
| --- | --- | --- |
| $n$ | Índice de refração | 1 |
| $c$ | Velocidade no vácuo | m/s |
| $v$ | Velocidade no meio | m/s |

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $n$ | 1 | 1 | ar: 1; solução: desconhecido, eliminado |
| $c$ | m/s | m/s | $3,0\times10^8$ formulário p. 2 |
| $v$ | m/s | m/s | ar: c; solução: a calcular [12] |


## 4. Cadeia de unidades e incógnitas

| Alínea | Referências | Incógnitas (a calcular) |
|---|---|---|
| a | 🟧 [1] → [2] | $\lambda$ (m), $f$ (Hz) |
| b | 🟧 [3] → [4] → [5] → [6] | $B_m$ (T), direção de E, $E_m$ (V/m), componentes elétricas (V/m) |
| b | 🟧 [7] → [8] → [9] | $I$ (W/m²), $A$ (m², condicional), $P$ (W, condicional) |
| c | 🟧 [10] → [11] → [12] | $i,r$ (°), $v_2$ (m/s) |

## 5. Tabelas por objeto e região

### Campo magnético no ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Componentes nulas | $B_x,B_y$ | ✅ (2) 0 mT | 0 mT = 0 T | 0 T |
| Amplitude | $B_m$ | ✅ (3) 25 mT | ×10⁻³ em [3] | a calcular |
| Frequência angular | $\omega$ | ✅ (4) | sem conversão | $(12/5)\pi10^{10}$ rad/s |
| Número de onda | $k$ | ✅ (5) | sem conversão | $80\pi$ rad/m |

### Onda e campo elétrico no ar

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Comprimento de onda | $\lambda$ | ✅ (5) | F2 | a calcular [1] |
| Frequência | $f$ | ✅ (4) | F3 | a calcular [2] |
| Direção e amplitude | $E_m,\vec E$ | ✅ (2), (3) | F5, F6 | a calcular [4], [5] |
| Componentes | $E_x,E_y,E_z$ | ✅ (2)–(5) | F1 | a calcular [6] |

### Fonte e ponto de observação

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Distância | $r_0$ | ✅ (6) | sem conversão | 2,5 m |
| Intensidade | $I$ | ✅ (3) | F7 | a calcular [7] |
| Área | $A$ | não indicada | geometria se (Z) | a calcular [8] condicional |
| Potência | $P$ | alínea b) | F8 | a calcular [9] condicional |

### Interface ar–solução

| Grandeza | Símbolo | Dado e referência | Operação/conversão | Valor final nesta etapa |
|---|---|---|---|---|
| Índice do ar | $n_1$ | ✅ (1); formulário p. 2 | nenhuma | 1 |
| Ângulo com superfície | $a$ | ✅ (7) | 90° − a em [10] | 45° |
| Ângulo com superfície | $b$ | ✅ (8) | 90° − b em [11] | 65° |
| Velocidade na solução | $v_2$ | alínea c) | F9 e F10 | a calcular [12] |

## 6. Resolução

### Alínea a) (9%) — Comprimento de onda e frequência


### 🟧 [1] — Comprimento de onda

**1. Fórmula e justificação:** $k=2\pi/\lambda$ (F2, p. 1), ✅ (5), (X). Isolar $\lambda=2\pi/k$.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $k$ | rad/m | rad/m | $80\pi$ ✅ (5) |
| $2\pi$ | rad | rad | um ciclo |
| $\lambda$ | m | m | a calcular [1] |

**3. Substituição e 4. cálculos**

$$\lambda=\frac{2\pi\ \mathrm{rad}}{80\pi\ \mathrm{rad/m}}=\frac{2}{80}\ \mathrm m=0,025\ \mathrm m.$$ 

**5. Resultado**

$$\boxed{\lambda=2,5\times10^{-2}\ \mathrm m=2,5\ \mathrm{cm}}$$

**6. Ligação:** Usar o coeficiente temporal para determinar f.


### 🟧 [2] — Frequência

**1. Fórmula e justificação:** $\omega=2\pi f$ (F3, p. 1), ✅ (4), (X). Isolar $f=\omega/(2\pi)$.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\omega$ | rad/s | rad/s | $(12/5)\pi10^{10}$ ✅ (4) |
| $2\pi$ | rad | rad | um ciclo |
| $f$ | Hz | Hz | a calcular [2] |

**3. Substituição e 4. cálculos**

$$f=\frac{(12/5)\pi10^{10}\ \mathrm{rad/s}}{2\pi\ \mathrm{rad}}=\frac65\times10^{10}\ \mathrm{Hz}.$$ 

**5. Resultado**

$$\boxed{f=1,2\times10^{10}\ \mathrm{Hz}=12\ \mathrm{GHz}}$$

**6. Ligação:** Os dois resultados caracterizam a mesma onda.


**Resposta a):** $\lambda=0,025$ m e $f=1,2\times10^{10}$ Hz. Não foi fornecida solução oficial.

### Alínea b) (11%) — Componentes elétricas e potência


### 🟧 [3] — Converter a amplitude magnética

**1. Fórmula e justificação:** Prefixo mili = 10⁻³ (1_aula inicial.pdf, p. 10, diap. 19), ✅ (3).

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $B_m$ | T | mT → T | 25 mT ✅ (3); a converter |

**3. Substituição e 4. cálculos**

$$B_m=25\ \mathrm{mT}\times\frac{10^{-3}\ \mathrm T}{1\ \mathrm{mT}}=25\times10^{-3}\ \mathrm T.$$ 

**5. Resultado**

$$\boxed{B_m=0,025\ \mathrm T}$$

**6. Ligação:** Usar a direção do campo magnético para determinar a direção de E.


### 🟧 [4] — Direção de propagação e de E

**1. Fórmula e justificação:** $\vec S=(1/\mu_0)\vec E\times\vec B$ (F5, p. 1) e F1 (p. 1), ✅ (2), (4), (5), (X). Acompanhar um ponto de fase constante.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $\omega$ | rad/s | rad/s | $(12/5)\pi10^{10}$ ✅ (4) |
| $k$ | rad/m | rad/m | $80\pi$ ✅ (5) |
| $x,t$ | m, s | m, s | variáveis |
| $\vec B$ | T | T | eixo z ✅ (2); [3] |
| $\vec E$ | V/m | V/m | direção a calcular [4], amplitude [5] |
| $\mu_0$ | N/A² | N/A² | $4\pi10^{-7}$ formulário p. 2 |
| $\vec S$ | W/m² | W/m² | direção a determinar; módulo não necessário |

**3. Substituição e 4. cálculos**

Escolhemos a fase zero, uma passagem por zero do seno (não uma crista):

$$(12/5)\pi10^{10}t-80\pi x=0$$
$$x=\frac{(12/5)\pi10^{10}\ \mathrm{rad/s}}{80\pi\ \mathrm{rad/m}}t=(3,0\times10^8\ \mathrm{m/s})t.$$

Quando t aumenta, x aumenta: sentido +x. Pela sebenta (p. 5, diap. 18), E é perpendicular a B e à propagação. B oscila segundo z; E deve oscilar segundo y. Num instante em que $B_z>0$, a regra da mão direita exige:

$$\hat y\times\hat z=\hat x.$$

E aponta então para +y. Quando B aponta para −z, E aponta para −y. Os campos estão em fase; a energia continua a propagar-se no sentido +x.

**5. Resultado**

$$\boxed{\text{Propagação: }+x;\quad \vec E\text{ oscila segundo }y\text{ em fase com }B_z.}$$

**6. Ligação:** Agora sabemos a orientação e fase; falta a amplitude elétrica.


### 🟧 [5] — Amplitude elétrica

**1. Fórmula e justificação:** $c=E_m/B_m$ (F6, p. 1), ✅ (1), (3), (X). Isolar $E_m=cB_m$.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $c$ | m/s | m/s | $3,0\times10^8$ formulário p. 2 |
| $B_m$ | T | T | 0,025 [3] |
| $E_m$ | V/m | V/m | a calcular [5] |

**3. Substituição e 4. cálculos**

$$E_m=(3,0\times10^8\ \mathrm{m/s})(25\times10^{-3}\ \mathrm T)$$
$$E_m=75\times10^5\ \mathrm{V/m}=7,5\times10^6\ \mathrm{V/m}.$$

**5. Resultado**

$$\boxed{E_m=7,5\times10^6\ \mathrm{V/m}}$$

**6. Ligação:** Valor máximo, não o valor em todos os instantes.


### 🟧 [6] — Componentes elétricas

**1. Fórmula e justificação:** $E=E_m\sin(\omega t-kx)$ (F1, p. 1), ✅ (2), (4), (5), (X), [4], [5].

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $E_m$ | V/m | V/m | $7,5\times10^6$ [5] |
| $\omega$ | rad/s | rad/s | $(12/5)\pi10^{10}$ ✅ (4) |
| $k$ | rad/m | rad/m | $80\pi$ ✅ (5) |
| $x,t$ | m, s | m, s | variáveis |
| $E_x,E_y,E_z$ | V/m | V/m | a calcular [6] |

**3. Substituição e 4. cálculos**

Pela orientação [4], $E_x=E_z=0$. Os campos estão em fase, logo não introduzimos uma fase arbitrária:

$$E_y=(7,5\times10^6)\sin\left[\frac{12}{5}\pi10^{10}t-80\pi x\right]\ \mathrm{V/m}.$$

**5. Resultado**

$$\boxed{\begin{aligned}E_x&=0\\E_y&=7,5\times10^6\sin\left[\frac{12}{5}\pi10^{10}t-80\pi x\right]\ \mathrm{V/m}\\E_z&=0\end{aligned}}$$

**6. Ligação:** Calcular a intensidade média a partir das amplitudes.


### 🟧 [7] — Intensidade média

**1. Fórmula e justificação:** $I=|\vec S|_{\mathrm{médio}}=E_mB_m/(2\mu_0)$ (F7, p. 1), ✅ (1), (3), (6), (X), (Y). O fator 1/2 é a média temporal de uma onda harmónica, não perda de potência.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $I$ | W/m² | W/m² | a calcular [7] |
| $\vec S$ | W/m² | W/m² | média I |
| $E_m$ | V/m | V/m | $7,5\times10^6$ [5] |
| $B_m$ | T | T | 0,025 [3] |
| $\mu_0$ | N/A² | N/A² | $4\pi10^{-7}$ formulário p. 2 |

**3. Substituição e 4. cálculos**

$$I=\frac{(7,5\times10^6\ \mathrm{V/m})(25\times10^{-3}\ \mathrm T)}{2(4\pi\times10^{-7}\ \mathrm{N/A^2})}$$
$$I=\frac{1,875\times10^5}{8\pi\times10^{-7}}\ \mathrm{W/m^2}=7,460387957\ldots\times10^{10}\ \mathrm{W/m^2}.$$

**5. Resultado**

$$\boxed{I\approx7,46\times10^{10}\ \mathrm{W/m^2}}$$

**6. Ligação:** Intensidade não é potência: falta uma área de propagação.


### 🟧 [8] — Área no cenário esférico uniforme

**1. Fórmula e justificação:** Geometria: $A=4\pi r_0^2$ (sebenta p. 6, diap. 21). ✅ (6), apenas hipótese (Z).

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $A$ | m² | m² | a calcular [8], condicional |
| $r_0$ | m | m | 2,5 ✅ (6) |

**3. Substituição e 4. cálculos**

$$A=4\pi(2,5\ \mathrm m)^2=25\pi\ \mathrm{m^2}=78,53981634\ldots\ \mathrm{m^2}.$$ 

**5. Resultado**

$$\boxed{A_{\rm esf}=25\pi\ \mathrm{m^2}}$$

**6. Ligação:** A área só é válida para uma esfera; não é a área de qualquer feixe.


### 🟧 [9] — Potência no cenário esférico uniforme

**1. Fórmula e justificação:** $I=P/\text{área}$ (F8, p. 1), ✅ (6), (Y), (Z). Isolar $P=IA$.

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $I$ | W/m² | W/m² | $7,460387957\ldots\times10^{10}$ [7] |
| $A$ | m² | m² | $25\pi$ [8], condicional |
| $P$ | W | W | a calcular [9], condicional |

**3. Substituição e 4. cálculos**

$$P=\left(\frac{1,875\times10^5}{8\pi\times10^{-7}}\ \mathrm{W/m^2}\right)(25\pi\ \mathrm{m^2})$$
$$P=\frac{1,875\times25}{8}\times10^{12}\ \mathrm W=5,859375\times10^{12}\ \mathrm W.$$

**5. Resultado**

$$\boxed{P_{\rm esf}\approx5,86\times10^{12}\ \mathrm W\quad\text{(condicional)}}$$

**6. Ligação:** Para a refração não precisamos desta hipótese.


**Resposta b):** $E_x=E_z=0$; $E_y=7,5\times10^6\sin[(12/5)\pi10^{10}t-80\pi x]$ V/m. A potência **não é determinada de forma única** pelo enunciado. Se a intensidade for uniforme sobre uma esfera de raio 2,5 m, $P\approx5,86\times10^{12}$ W. Para um feixe de secção A e intensidade uniforme, $P=IA=(7,460387957\ldots\times10^{10}\ \mathrm{W/m^2})A$. Sem uniformidade, a intensidade num ponto não determina a média espacial. Não foi fornecida solução oficial.

### Alínea c) (10%) — Velocidade na solução aquosa


### 🟧 [10] — Ângulo incidente à normal

**1. Fórmula e justificação:** Geometria: $i=90^\circ-a$. ✅ (7), (W).

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $a$ | rad | ° | 45° ✅ (7) |
| $i$ | rad | ° | a calcular [10] |
| $90^\circ$ | rad | ° | ângulo reto |

**3. Substituição e 4. cálculos**

$$i=90^\circ-45^\circ=45^\circ.$$ 

**5. Resultado**

$$\boxed{i=45^\circ}$$

**6. Ligação:** 45° é o seu próprio complemento; 65° não é.


### 🟧 [11] — Ângulo refratado à normal

**1. Fórmula e justificação:** Geometria: $r=90^\circ-b$. ✅ (8), (W).

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $b$ | rad | ° | 65° ✅ (8) |
| $r$ | rad | ° | a calcular [11] |
| $90^\circ$ | rad | ° | ângulo reto |

**3. Substituição e 4. cálculos**

$$r=90^\circ-65^\circ=25^\circ.$$ 

**5. Resultado**

$$\boxed{r=25^\circ}$$

**6. Ligação:** O raio aproxima-se da normal; a velocidade deverá diminuir.


### 🟧 [12] — Velocidade na solução

**1. Fórmula e justificação:** $n_1\sin i=n_2\sin r$ (F9, p. 2) e $n=c/v$ (F10, p. 2), ✅ (1), (7), (8), (W).

**2. Valores e origem**

| Símbolo | Unidade SI | Unidade escolhida | Valor e origem/referência |
| --- | --- | --- | --- |
| $i$ | rad | ° | 45° [10] |
| $r$ | rad | ° | 25° [11] |
| $n_1$ | 1 | 1 | 1, ar; formulário p. 2 |
| $n_2$ | 1 | 1 | desconhecido, eliminado |
| $c$ | m/s | m/s | $3,0\times10^8$ formulário p. 2; cancela |
| $v_1$ | m/s | m/s | $c/n_1=3,0\times10^8$ |
| $v_2$ | m/s | m/s | a calcular [12] |

**3. Substituição e 4. cálculos**

Substituir primeiro os índices:

$$\frac{c}{v_1}\sin i=\frac{c}{v_2}\sin r$$
$$\frac{\sin i}{v_1}=\frac{\sin r}{v_2}\quad\Rightarrow\quad v_2=v_1\frac{\sin r}{\sin i}.$$

A relação obtida coincide com a apresentada na sebenta p. 8, diap. 30. Substituir (calculadora DEG):

$$v_2=(3,0\times10^8\ \mathrm{m/s})\frac{\sin25^\circ}{\sin45^\circ}$$
$$v_2=(3,0\times10^8\ \mathrm{m/s})\frac{0,4226182617\ldots}{0,7071067812\ldots}$$
$$v_2=1,79301743238\ldots\times10^8\ \mathrm{m/s}.$$

**5. Resultado**

$$\boxed{v_2\approx1,79\times10^8\ \mathrm{m/s}}$$

**6. Ligação:** A velocidade diminuiu, como antecipado.


**Resposta c):** $v_2\approx1,79\times10^8$ m/s (ou $1,8\times10^8$ m/s a dois algarismos significativos). Não foi fornecida solução oficial.

## 7. Verificação e interpretação

- F4, p. 1: $\lambda f=(0,025\ \mathrm m)(1,2\times10^{10}\ \mathrm{Hz})=3,0\times10^8\ \mathrm{m/s}$, coerente com a velocidade no ar e com a fase em [4].
- F5, p. 1: $\hat y\times\hat z=\hat x$. O produto dos senos é um quadrado; o fluxo não inverte sentido quando ambos os campos mudam de sinal. Quando ambos são nulos, o fluxo instantâneo é nulo.
- Unidades: $[cB_m]=(\mathrm{m/s})\mathrm T=\mathrm{V/m}$, pois T = N/(A·m), A = C/s. Na F7, $[(E_mB_m)/\mu_0]=\mathrm{W/m^2}$; em F8, W/m² × m² = W.
- Os 25 mT são um valor magnético elevado para muitos feixes comuns, mas não devemos alterar a unidade do enunciado para obter números menores.
- Refração: $25^\circ<45^\circ$ e $v_2<v_1$; pela F10, o índice da solução é superior ao do ar. O raio aproxima-se da normal (sebenta p. 8, diap. 31). Não presumimos água pura.
- A geometria esférica só é válida sob (Z); sem área/distribuição não se obtém uma potência única. Não confundir intensidade local com potência total.
- Manter precisão até ao fim; os resultados são apresentados com algarismos adicionais para estudo.

## 8. Resumo para o exame

| Pergunta | Resumo |
|---|---|
| Matéria? | «componentes magnéticas», «potência», «feixe refratado»: onda harmónica, Poynting, Snell. |
| Fórmulas? | F1–F8, p. 1: interpretar a equação, calcular $\lambda,f,E,I,P$; F9–F10, p. 2: refração e velocidade. |
| Hipóteses? | (X) onda transversal local; (Y) amplitude no ponto; (Z) esfera apenas condicional; (W) interface plana estacionária. |
| a) | $\lambda=0,025$ m; $f=1,2\times10^{10}$ Hz. |
| b) | $E_x=E_z=0$, $E_y=7,5\times10^6\sin[(12/5)\pi10^{10}t-80\pi x]$ V/m; potência indeterminada sem área/distribuição; esfera uniforme: $5,86\times10^{12}$ W. |
| c) | $v_2\approx1,79\times10^8$ m/s. |
| Memorizar | Coeficientes de t e x; conversão mT → T; regra da mão direita; intensidade não é potência; Snell sempre à normal. |

## 9. Entrega para VS Code

Extrair o ZIP com este Markdown e o PNG na mesma pasta. Abrir o Markdown e premir Ctrl + Shift + V. O caminho da imagem é relativo e as equações usam `$...$` e `$$...$$`. Verificação programática da estrutura e dos ficheiros; não foi executado o VS Code do utilizador.
